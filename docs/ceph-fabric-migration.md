# Migrating the Ceph cluster network off the Thunderbolt mesh

**Status:** planned, no purchase required
**Decision date:** 2026-12-10
**Chosen path:** spare ports on the existing **USW Flex 2.5G 8**, on a dedicated
VLAN, reaching the idle 2.5G `eth0` port on each node

## What this is

Retire the direct-attach Thunderbolt mesh that carries Ceph replication. Move the
cluster network onto the `eth0` NIC each node already has and is not using, patched
into three spare ports on the UniFi switch you already own, in a VLAN that is not
trunched anywhere.

**No hardware purchase. No rack space. Three Cat6 cables.**

## Why this beats buying a switch

The earlier candidates were a MikroTik CRS305 (10G SFP+, ~$210 with DACs) and a
UniFi USW-Flex-XG (~$220). Both are now rejected — see the bottom of this file.
The decisive advantages here are not cost:

1. **The 2.5G negotiation risk disappears.** The Flex XG plan hinged on whether
   its 10GBASE-T ports support NBASE-T; if they did not, `eth0` would have fallen
   back to 1G and the plan would have failed. The Flex 2.5G 8 is natively 2.5G,
   so a 2.5G link to `eth0` (driver `igc`) is guaranteed, not a gamble.
2. **Already adopted and already monitored.** `unpoller` scrapes this switch
   today. Nothing to add.
3. **No 10" rack constraint**, no PoE budget question, no DAC/transceiver
   compatibility gamble.

## Why 2.5G is enough

| metric | peak over 7d | share of a 2.5G link |
|---|---|---|
| client writes into OSDs | 42.2 MB/s | 14% |
| same, with replication (~2x) | ~84 MB/s | **29%** |
| client reads out of OSDs | 10.4 MB/s | 4% |
| recovery / backfill | 2.0 MB/s | <1% |

Percentages are against **294 MB/s**, the TCP goodput of a 2.5 Gb/s link at the
1500-byte MTU this plan uses — not the 312 MB/s line rate.

The Thunderbolt mesh being replaced was measured at **1.7% utilisation** of its
20 Gb/s. The headroom given up has never been touched.

Ceph VLAN traffic never crosses the switch's uplink, so it does not contend with
LAN traffic for uplink bandwidth — only for backplane, which an 8-port 2.5G
switch has in abundance.

## The one real trade-off: failure domain

A dedicated switch or the Thunderbolt mesh fails independently of the LAN. A
shared switch does not. If the Flex 2.5G 8 dies, Ceph's cluster network dies with
whatever else is on it.

**This is not a regression.** The Thunderbolt mesh has exactly the same property —
it fails, cluster network goes, public network stays — and it has *already failed
once*, during the Talos 1.14.1 upgrade, when ThunderboltIP dropped and 25 of 33
PGs stopped peering. A switch is dramatically more reliable than a three-leg
direct-attach mesh.

Worth knowing which case you are in: **check in the controller whether the nodes'
`eth1` (the active `bond0` member) is also on this switch.** If it is, the switch
is already a single point of failure for the cluster and this changes nothing. If
it is not, a switch failure gives you cluster-network-down with public-network-up,
which is the OSD-flapping scenario — Ceph detects it via heartbeats on both
networks and marks OSDs down, but it is messy. Either way it is better than today.

## What this does NOT fix

`network.provider: host` and `addressRanges` stay, because `addressRanges`
requires host or multus networking. **The mon failover deadlock remains** — Rook
still cannot replace a mon on a 3-node, 3-mon, host-networked cluster. The alert
added in PR #2286 is the compensating control and must stay.

## Bill of materials

| item | qty | note |
|---|---|---|
| Cat6 patch cable | 3 | node `eth0` to the switch |

**Nothing else.** Every node already has `eth0`: driver `igc`, 2.5G capable,
`carrier=0` today. Both 10G SFP+ ports (`eth2`/`eth3`, Intel X710) stay idle and
remain available if a 10G fabric is ever wanted.

## Pre-flight check

- [ ] **Three spare ports on the USW Flex 2.5G 8.** `unpoller` is not exposing
      per-port metrics in the current config, so confirm in the controller UI.
      Four spare would be better — the fourth is where a 4th node goes, which is
      the other route to fixing the mon failover deadlock.

## Port and VLAN plan

- Create a dedicated network/VLAN for Ceph (e.g. `ceph`, VLAN 69).
- Assign the three chosen ports an **access** port profile in that VLAN, untagged.
- Do **not** add that VLAN to the uplink profile. Cluster traffic then never
  leaves the switch.

Using *access* ports rather than tagged trunks means **no VLAN configuration is
needed on the Talos side at all** — `eth0` just gets an address, untagged. This is
the simplest possible node-side change.

## Design

Keep the existing cluster subnet, `169.254.255.0/24`, and move it from
`thunderbolt0`/`thunderbolt1` onto the idle 2.5G NIC.

**The Rook HelmRelease does not change at all.** `addressRanges.cluster:
["169.254.255.0/24"]` stays exactly as written, and because each node keeps the
same host address, every OSD's `cluster_addr` is unchanged too. Ceph never
notices: the cutover is purely a change of which interface carries those
addresses. No OSD restart is required by the migration itself.

### MTU: stay at 1500

Jumbo frames are **not** enabled on this network, and this plan does not enable
them. MTU on the new cluster network is the default **1500** — the same as
`bond0` and `bond0.21` already use.

This costs nothing that matters:

| | 1500 | 9000 |
|---|---|---|
| frame goodput | 94.1% | 99.0% |
| packets/sec at the measured 42 MB/s peak | ~30,500 | ~4,900 |

A ~5% efficiency difference against a link that is 86% idle at peak, and 30k pps
is nothing for an `igc` NIC. Against that, enabling jumbo frames in UniFi is a
**global, site-wide** setting — there is no per-VLAN or per-port MTU — so it would
reprovision every switch in the site and raise the MTU on all LAN traffic to buy
an improvement measurement says is unnecessary.

Dropping from the Thunderbolt mesh's 65520 to 1500 changes nothing outside Ceph
replication. Verified: Cilium runs `routing-mode: native` with its devices on
`bond0`/`bond0.21`, and `cilium_host` is already at MTU 1500 on all three nodes.
The 65520 is used by the Ceph cluster network and nothing else.

### Interface naming: alias by MAC, do not write `eth0`

`eth0` and `eth1` are kernel names and can swap if PCI enumeration shifts — which
is exactly why every other link in this repo is selected by alias or MAC. Add a
`LinkAliasConfig` for the Ceph NIC rather than hardcoding `eth0`, matching the
existing `bond0-m0` pattern:

| node | Ceph NIC MAC (`eth0` today) | bond0 member (`eth1`) | host address |
|---|---|---|---|
| alpha | `58:47:ca:7a:b4:e4` | `58:47:ca:7a:b4:e5` | 169.254.255.101 |
| bravo | `58:47:ca:7a:c4:c0` | `58:47:ca:7a:c4:c1` | 169.254.255.102 |
| charlie | `58:47:ca:7a:c3:dc` | `58:47:ca:7a:c3:dd` | 169.254.255.103 |

The Ceph NIC MAC is one lower than the bond member on every node.

### Why this cannot be a simple move

The Thunderbolt mesh is **not a shared segment**. Each node holds its address as a
`/32` on both Thunderbolt links, with explicit `/32` host routes to each peer:

```yaml
# talos/patches/node/alpha/01-network.yaml
name: ethSel0
addresses: [169.254.255.101/32]
routes:
  - destination: 169.254.255.102/32   # bravo, via this Thunderbolt leg
```

So "remove the address from Thunderbolt, add it to `eth0`, reboot" **partitions
the node it is applied to.** The moment bravo comes up without its Thunderbolt
address, alpha and charlie still hold `169.254.255.102/32 via ethSelX` and keep
sending replication into a link where nobody answers. That is precisely the
Talos 1.14.1 failure — 25 of 33 PGs stopped peering.

The fix is to **dual-home, then withdraw routes.** Add the host address to the
Ceph NIC as a `/24` while leaving the Thunderbolt config completely intact. The
`/32` host routes are longer-prefix matches than the `/24` connected route, so
Linux keeps sending every byte of replication over Thunderbolt regardless of
metric. The add step is therefore a **no-op for Ceph** and carries no risk at all.
Only removing the `/32` routes moves traffic.

This also means the half-migrated state is safe. If alpha has dropped its `/32`s
and bravo has not, alpha→bravo goes via the switch and bravo→alpha via
Thunderbolt. Asymmetric, but both directions reach, there is no stateful firewall
in the path, and `rp_filter` is **0 on every interface on all three nodes**
(verified; not managed in this repo, so check it has not changed before starting).

## Sequence

Each step is independently verifiable and reversible. Do not proceed past a
failed check.

### 0. Before touching anything

- [ ] `kubectl rook-ceph ceph status` — confirm **HEALTH_OK, 3/3 mons, 3/3 OSDs up**.
      Do not start from a degraded cluster.
- [ ] Record `kubectl rook-ceph ceph osd dump | grep cluster_addr` so the
      before/after comparison in step 5 is meaningful.
- [ ] Re-verify `rp_filter` is still 0, per the note above.
- [ ] Confirm PR #2286 is merged. If a mon drops during this work, that alert is
      what tells you it is not coming back by itself.

### 1. Configure the switch

- [ ] Create the Ceph VLAN and the access port profile.
- [ ] Apply it to the three chosen ports. Confirm the VLAN is **not** on the
      uplink.
- [ ] Leave MTU alone. Do not enable jumbo frames.

### 2. Cable the nodes and confirm 2.5G

- [ ] Cat6 from each node's Ceph NIC to its assigned port.
- [ ] Confirm per node that the link is up at 2500:
      `cat /sys/class/net/eth0/speed` and `.../carrier`.
      Read from sysfs, **not** `talosctl get links` — that table shifts columns
      when a link has no alias, which previously made a recovered mesh look dead.

Nothing is addressed yet, so this step cannot affect Ceph.

### 3. Dual-home all three nodes (safe, no traffic moves)

For each node, add the alias and a `LinkConfig` carrying the **same** host address
as a `/24`, and leave the Thunderbolt stanzas untouched:

```yaml
---
apiVersion: v1alpha1
kind: LinkAliasConfig
name: cephNic
selector:
  match: glob("58:47:ca:7a:b4:e4", mac(link.hardware_addr)) && glob("igc", link.driver)
---
apiVersion: v1alpha1
kind: LinkConfig
name: cephNic
mtu: 1500
addresses:
  - address: 169.254.255.101/24   # alpha; .102 bravo, .103 charlie
```

- [ ] Apply to one node at a time. Network-only changes usually apply live; if
      Talos reports a reboot is required, reboot that node and wait for
      `HEALTH_OK` before the next.
- [ ] Confirm replication has **not** moved: `ip route get 169.254.255.102` from
      alpha must still resolve via the Thunderbolt link. If it resolves via the
      Ceph NIC, the `/32` routes are missing — stop and fix that first.
- [ ] Confirm the new path works anyway, before relying on it. From each node,
      ping the peer's address forced out of the new NIC:
      `ping -I <ceph-nic> 169.254.255.102`. All six directions must succeed.

bravo first, as the node with known storage faults: if anything behaves oddly it
is better found there while the other two are untouched.

### 4. Cut over by withdrawing the `/32` routes

- [ ] One node at a time, remove the two `destination: 169.254.255.10x/32` route
      entries from that node's Thunderbolt `LinkConfig` stanzas. **Keep the
      Thunderbolt addresses.**
- [ ] After each node: `ip route get` for both peers now resolves via the Ceph
      NIC, and `HEALTH_OK` holds.
- [ ] If an OSD flaps — marked down by peers while believing itself up — put that
      node's `/32` routes back. Traffic returns to Thunderbolt immediately.

Transient `PG_DEGRADED` should not appear at all in this step, because no process
restarts and no address changes. If it does, something in the switch VLAN is
wrong; roll back that node.

### 5. Verify replication actually moved

Do not skip this. The cluster reports healthy whether or not traffic is on the new
fabric, because the public network can absorb 42 MB/s without complaint.

- [ ] Watch per-port throughput on the three ports in the controller under write
      load. Flat counters mean replication never moved.
- [ ] `kubectl rook-ceph ceph osd dump | grep cluster_addr` — addresses should be
      **identical to step 0**. That is the expected result, not a failure: the
      point of reusing the subnet is that Ceph's view does not change.

### 6. Only now, retire the Thunderbolt config

- [ ] Remove the `ethSel0`/`ethSel1` address stanzas.
- [ ] Unplug the cables last, after a `HEALTH_OK` has survived a full scrub
      interval.

## Rollback

- **Before step 4:** nothing to undo. The added addresses carry no traffic.
- **During step 4:** restore the removed `/32` routes on the affected node.
  Traffic returns to Thunderbolt without a restart.
- **After step 6:** restore the Thunderbolt stanzas from git and re-cable.

Because the Rook config is never touched and the host addresses never change,
every rollback is a Talos config revert.

## Rejected options

**UniFi USW-Flex-XG (~$220).** 4x 10 GbE RJ45, fits a 10" rack, PoE powered.
Rejected once the existing Flex 2.5G 8 was identified as having spare ports: the
Flex XG costs money, consumes rack space, and carries an unverified NBASE-T
dependency that the native-2.5G switch does not.

**MikroTik CRS305 + SFP+ DACs on `eth2` (~$210).** Gives a real 10G fabric on the
idle X710 ports. Rejected as 10G headroom that measurement says is not needed, at
a cost, with an Intel DAC-compatibility gamble and a MikroTik L2MTU trap. Still
the right answer if a 10G fabric is ever genuinely required.

**10GBASE-T SFP+ modules to reach the X710 ports from an RJ45 switch.** Intel does
not support third-party SFP+ modules on the X710; ~2.5W draw against a ~1.5W cage
budget; ~$150 for three; may not link at all.

**LACP two ports for 20 Gb.** LACP hashes per-flow, so a single TCP connection
never exceeds one member link, and with 3 OSDs there are only about three peer
pairs to hash across. It optimises a measured 1.7% utilisation.

**Enabling jumbo frames for the Ceph VLAN.** UniFi has no per-VLAN or per-port
MTU — Jumbo Frames is a single site-wide toggle that reprovisions every switch.
It would buy roughly 5% frame efficiency on a link that is 86% idle at peak. Not
worth a site-wide change; see the MTU table above.

**Moving the primary network onto the new fabric and dropping host networking.**
The only thing that actually fixes the mon failover deadlock. Deferred: at 2.5G on
a shared switch this would put all pod and NAS traffic across the uplink, making
it a bottleneck for north-south traffic. Revisit only on a dedicated 10G fabric.
