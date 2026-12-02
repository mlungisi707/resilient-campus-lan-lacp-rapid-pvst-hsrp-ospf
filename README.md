<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=230&section=header&text=RESILIENT%20CAMPUS%20LAN&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=LACP%20%C2%B7%20RAPID%20PVST%2B%20%C2%B7%20HSRP%20%C2%B7%20OSPFV2&descSize=20&descAlignY=60" width="100%" alt="banner"/>

![Platform](https://img.shields.io/badge/Platform-Ping%20My%20Network-0A66C2?style=for-the-badge)
![LACP](https://img.shields.io/badge/LACP-Every%20Switch%20Link-2EA44F?style=for-the-badge)
![STP](https://img.shields.io/badge/STP-Rapid%20PVST%2B%20Root%20Bridge-8957E5?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-PortFast%20%2B%20BPDU%20Guard-D73A49?style=for-the-badge)
![Gateway](https://img.shields.io/badge/Gateway-HSRP%20Virtual%20IP-F08C00?style=for-the-badge)
![Routing](https://img.shields.io/badge/Routing-OSPFv2%20Area%200-0E8A6D?style=for-the-badge)
![Evidence](https://img.shields.io/badge/Evidence-24%20Screenshots%20%2B%20Video-1F6FEB?style=for-the-badge)

**A three-switch campus LAN with LACP on every switch pair, a deliberate root bridge, a virtual gateway and a rogue-switch test, where every claim is backed by a screenshot.**

</div>

---

## 📑 Contents

1. [Network design](#-01--network-design)
2. [Switching foundation](#-02--switching-foundation)
3. [Spanning tree](#-03--spanning-tree)
4. [Routing and gateway redundancy](#-04--routing-and-gateway-redundancy)
5. [Access protection and the rogue switch](#-05--access-protection-and-the-rogue-switch)
6. [Failover tests](#-06--failover-tests)
7. [Troubleshooting matrix](#-07--troubleshooting-matrix)
8. [Design decisions and notes](#-08--design-decisions-and-notes)
9. [Repository structure](#-repository-structure)

---

## 🎯 At a glance

| Skill | What was built | Proof |
|---|---|---|
| LACP EtherChannel | Three bundles, two cables each, one on every switch pair | Figures 02, 03, 04 |
| Hardened trunks | Unused native VLAN 99, allowed-VLAN lists, router link limited to VLANs 10 and 20 | Figures 02, 03, 04 |
| Rapid PVST+ | Switch-B root, Switch-A backup root, one bundle deliberately blocked | Figures 05, 06 |
| Router-on-a-stick and OSPFv2 | Two routers, two VLANs, learned loopback routes over both VLANs | Figures 07, 09 |
| HSRP | Virtual gateways on both VLANs, preempt, tested failover | Figures 07, 19, 20, 21, 22 |
| PortFast and BPDU Guard | Edge-port defaults, rogue switch steals the root, guard shuts it in milliseconds | Figures 10, 11, 12 |
| Failure measurement | Member cable, whole bundle and router failure with a ping running | Figures 13 to 21 and the demo video |

---

## 🧭 01 · Network design

![Section](https://img.shields.io/badge/Triangle%20%C2%B7%20LACP%20Bundles%20%C2%B7%20Virtual%20Gateway-0A66C2?style=for-the-badge)

**What it is.** Three Layer 2 switches in a triangle. Every pair of switches is joined by **two cables bundled into one LACP Port-channel**. Two routers give inter-VLAN routing and share a virtual gateway. Four PCs sit on two VLANs, one VLAN per switch. A rogue switch is added only for the last test.

**Environment:** Ping My Network, with 3 x L2 switches, 2 x routers and 4 x PCs, plus 1 x rogue switch.

<p align="center">
  <img src="images/01-topology.png" alt="Campus LAN topology" width="95%">
</p>
<p align="center"><em>Figure 01 · Ten nodes: three switches in a triangle with a two-cable bundle on every pair, two routers, four PCs and the rogue switch used in the last test.</em></p>

### Cabling

| Link | End A | End B | Role |
|---|---|---|---|
| 1 | Switch-A Fa0/1 | Switch-B Fa0/1 | Po1 member |
| 2 | Switch-A Fa0/2 | Switch-B Fa0/2 | Po1 member |
| 3 | Switch-A Fa0/3 | Switch-C Fa0/1 | Po2 member |
| 4 | Switch-A Fa0/4 | Switch-C Fa0/2 | Po2 member |
| 5 | Switch-B Fa0/3 | Switch-C Fa0/3 | Po3 member |
| 6 | Switch-B Fa0/4 | Switch-C Fa0/4 | Po3 member |
| 7 | Router-1 G0/0 | Switch-B Gi0/1 | Trunk, VLANs 10 and 20 |
| 8 | Router-2 G0/0 | Switch-C Gi0/1 | Trunk, VLANs 10 and 20 |
| 9 | PC-A | Switch-A Fa0/10 | VLAN 10 access |
| 10 | PC-B | Switch-A Fa0/11 | VLAN 10 access |
| 11 | PC-C | Switch-C Fa0/10 | VLAN 20 access |
| 12 | PC-D | Switch-C Fa0/11 | VLAN 20 access |
| 13 | Rogue-Switch Fa0/1 | Switch-A Fa0/12 | Test only, VLAN 10 access |

### Addressing

| VLAN | Subnet | Virtual gateway (HSRP) | Router-1 | Router-2 | Hosts |
|---|---|---|---|---|---|
| 10 | 10.10.10.0/24 | 10.10.10.1 | 10.10.10.2 | 10.10.10.3 | PC-A .11, PC-B .12 |
| 20 | 10.20.20.0/24 | 10.20.20.1 | 10.20.20.2 | 10.20.20.3 | PC-C .11, PC-D .12 |

Loopback0 on Router-1 is `172.16.1.1/24` and on Router-2 is `172.16.2.1/24`. OSPF router IDs are `1.1.1.1` and `2.2.2.2`. VLAN 99 is the unused native VLAN.

---

## 🧱 02 · Switching foundation

![Section](https://img.shields.io/badge/VLANs%20%C2%B7%20Hardened%20Trunks%20%C2%B7%20LACP-0E8A6D?style=for-the-badge)

**What it is.** VLANs 10 (USERS-10), 20 (USERS-20) and 99 (NATIVE-UNUSED) exist on all three switches. The three bundles use LACP in `active` mode on both ends. Every switch-to-switch trunk is 802.1Q with native VLAN 99 and allows VLANs 10, 20 and 99. The router links allow only VLANs 10 and 20.

> **The one tricky idea:** both user VLANs are allowed on **every** trunk, including the spare bundle Po2. If a bundle fails, any other bundle can carry the VLANs. If the allowed list were shorter, the backup path would be useless.

<p align="center">
  <img src="images/02-lacp-bundles-switch-a.png" alt="Switch-A bundles and trunks" width="95%">
</p>
<p align="center"><em>Figure 02 · Switch-A: Po1(SU) and Po2(SU) are LACP bundles with both member ports (P). Both trunks use native VLAN 99 and allow VLANs 10, 20 and 99.</em></p>

<p align="center">
  <img src="images/03-lacp-bundles-switch-c.png" alt="Switch-C bundles and trunks" width="95%">
</p>
<p align="center"><em>Figure 03 · Switch-C: Po2(SU) and Po3(SU), all four ports bundled (P). Under "forwarding state" Po2 shows none: STP is blocking that bundle at this end, while Po3 forwards 10, 20 and 99.</em></p>

<p align="center">
  <img src="images/04-router-trunk-switch-b.png" alt="Switch-B bundles and router trunk" width="95%">
</p>
<p align="center"><em>Figure 04 · Switch-B: Po1 and Po3 are bundled and trunking. The router link Gi0/1 allows only VLANs 10 and 20 with native VLAN 99, while the two bundles allow 10, 20 and 99.</em></p>

---

## 🌳 03 · Spanning tree

![Section](https://img.shields.io/badge/Rapid%20PVST%2B%20%C2%B7%20Root%20Bridge%20%C2%B7%20Blocked%20Bundle-2EA44F?style=for-the-badge)

**What it is.** All switches run Rapid PVST+. Priorities are set on purpose so the root is not left to the lowest MAC address:

| Switch | Priority (VLANs 10 and 20) | Role |
|---|---|---|
| Switch-B | 4096 | Root bridge, next to Router-1 |
| Switch-A | 8192 | Backup root |
| Switch-C | 32768 (default) | Everything else |

The evidence figures show VLAN 10. VLAN 20 uses the same priority command (see `configs/`).

<p align="center">
  <img src="images/05-root-bridge-switch-b.png" alt="Switch-B is the root bridge" width="95%">
</p>
<p align="center"><em>Figure 05 · Switch-B, VLAN 10: "This bridge is the root", priority 4106 (4096 + VLAN 10). Gi0/1, Po1 and Po3 are all Desg FWD, and Gi0/1 shows P2p Edge (PortFast trunk).</em></p>

<p align="center">
  <img src="images/06-stp-blocked-po2-switch-c.png" alt="Switch-C blocks Po2" width="95%">
</p>
<p align="center"><em>Figure 06 · Switch-C, VLAN 10: the root (priority 4106) is reached through Po3 at cost 12. Po3 is Root FWD and Po2 is Altn BLK. This is the normal state before any failure, captured after the rogue-switch test.</em></p>

> **Why Po2 is the blocked one:** Po2 and Po3 cost the same (12), so the better bridge ID wins the tie. Switch-A (8192) beats Switch-C (32768), so Switch-C blocks its end of Po2 and keeps it as the spare path.

---

## 🔀 04 · Routing and gateway redundancy

![Section](https://img.shields.io/badge/Router--on--a--Stick%20%C2%B7%20HSRP%20%C2%B7%20OSPFv2-8957E5?style=for-the-badge)

**What it is.** Each router has one trunk and two sub-interfaces (`.10` for VLAN 10, `.20` for VLAN 20). Both routers run OSPFv2 in area 0 over both VLANs and advertise their own loopback network, so each one has a real learned route. HSRP gives each VLAN a **virtual gateway** that belongs to no interface: Router-1 (priority 110, preempt) is Active and Router-2 is Standby.

<p align="center">
  <img src="images/07-ospf-hsrp-router-1.png" alt="Router-1 HSRP and OSPF" width="95%">
</p>
<p align="center"><em>Figure 07 · Router-1: HSRP groups 10 and 20 at priority 110 with preempt (P), Active local, standby 10.10.10.3 and 10.20.20.3, virtual IPs 10.10.10.1 and 10.20.20.1. OSPF neighbor 2.2.2.2 is FULL/BDR on both sub-interfaces, and Router-2's network 172.16.2.0/24 is learned over both VLANs. Router-2's Standby state is in Figure 23.</em></p>

<p align="center">
  <img src="images/08-pc-a-gateway-ping.png" alt="PC-A static address and gateway ping" width="95%">
</p>
<p align="center"><em>Figure 08 · PC-A: static 10.10.10.11/24 with gateway 10.10.10.1. The gateway answers all four pings with TTL=255, the default of a Cisco router. The first reply is slower because of ARP.</em></p>

<p align="center">
  <img src="images/09-end-to-end-pings-tracert.png" alt="End to end pings and tracert from PC-A" width="95%">
</p>
<p align="center"><em>Figure 09 · From PC-A: PC-B answers with TTL=128 (same VLAN, no router). PC-C and PC-D answer with TTL=127, one less, because one router hop crossed from VLAN 10 to VLAN 20. Router-2's loopback 172.16.2.1 answers with TTL=255, and tracert shows Router-1 (10.10.10.2) as the first hop.</em></p>

> **Why the loopback ping shows TTL=255:** the request goes PC-A, Router-1, Router-2. Router-2 sits on VLAN 10 as well, so it answers PC-A directly and the reply crosses no router. The request and the reply take different paths.

---

## 🔐 05 · Access protection and the rogue switch

![Section](https://img.shields.io/badge/PortFast%20%C2%B7%20BPDU%20Guard%20%C2%B7%20Rogue%20Switch-D73A49?style=for-the-badge)

**What it is.** PortFast and BPDU Guard are set as global defaults, so every access port goes straight to forwarding and shuts down if a BPDU ever arrives on it. To prove the defence, the guard was turned **off** on one port on purpose, a rogue switch with priority 0 was plugged in to show the damage, and then the guard was turned back on.

<p align="center">
  <img src="images/10-portfast-bpduguard-switch-a.png" alt="PortFast and BPDU Guard on Switch-A" width="95%">
</p>
<p align="center"><em>Figure 10 · Switch-A, Fa0/10: "The port is in the portfast mode by default" and "Bpdu guard is enabled by default". The summary shows rapid-pvst, PortFast edge default and BPDU Guard default enabled, with VLANs 10, 20 and 99 active.</em></p>

### Before and after

**Attack, guard off.**

<p align="center">
  <img src="images/11-rogue-attack-root-stolen.png" alt="Rogue switch steals the root" width="95%">
</p>
<p align="center"><em>Figure 11 · Switch-C during the attack: the root is now priority 10 (the rogue's 0 + VLAN 10), reached through Po2 at cost 31 (12 for Po2 + 19 for the FastEthernet link to the rogue). Po3 flipped to Altn BLK. One extra switch rewrote the tree.</em></p>

**Defence, guard on.**

<p align="center">
  <img src="images/12-bpduguard-err-disabled.png" alt="BPDU Guard disables the port" width="95%">
</p>
<p align="center"><em>Figure 12 · Switch-A: the guard was re-enabled and Fa0/12 was bounced. The link came up at 20:19:47.151 and BPDU Guard disabled the port at 20:19:47.177, 26 ms later. "Fa0/12 err-disabled bpduguard". Figure 06 shows the root back at priority 4106 afterwards.</em></p>

---

## 🔥 06 · Failover tests

![Section](https://img.shields.io/badge/Member%20Link%20%C2%B7%20Bundle%20Failure%20%C2%B7%20Router%20Failure-F08C00?style=for-the-badge)

**Method.** PC-A pings PC-C or PC-D once per second with `ping -w 1000`, and the output is filtered to show only failed replies. Each `Request timed out` is about one second without connection. Resolution is one second, so `Lost = 1` means an outage shorter than two seconds.

| Test | What failed | Result | Evidence |
|---|---|---|---|
| Member cable | Switch-A Fa0/2 shut, Po1 stays up on Fa0/1 | 0 of 60 pings lost | Figures 13, 14 |
| Whole bundle | Switch-A Fa0/1 and Fa0/2 shut together, Po1 down | Run 1: 1 of 90 lost. Run 2: 1 of 35 lost. Run 3 (demo video): 1 of 35 lost | Figures 15 to 18 |
| Router | Router-1 g0/0 shut, HSRP fails over | 0 of 60 lost, gateway MAC unchanged | Figures 19 to 22 |

**Demo video:** [Watch the failover test](https://youtu.be/UTkLoW68VhA)

### Member cable

<p align="center">
  <img src="images/13-member-cable-down-switch-a.png" alt="Switch-A with one Po1 member down" width="95%">
</p>
<p align="center"><em>Figure 13 · Switch-A with Fa0/2 shut: Po1 stays (SU) with Fa0/1 (P) and Fa0/2 (D). Po2 is untouched.</em></p>

<p align="center">
  <img src="images/14-member-cable-down-ping.png" alt="Ping during the member cable failure" width="95%">
</p>
<p align="center"><em>Figure 14 · PC-A to PC-C during that test: Sent = 60, Received = 60, Lost = 0. The command prints only failed replies and none appeared.</em></p>

### Whole bundle

<p align="center">
  <img src="images/15-po1-shutdown-switch-a.png" alt="Po1 shut down on Switch-A" width="95%">
</p>
<p align="center"><em>Figure 15 · Po1 failure, run 2: shutdown on Fa0/1 and Fa0/2 takes both members and Port-channel1 down at 20:00:25.</em></p>

<p align="center">
  <img src="images/16-po1-failure-stp-switch-c.png" alt="Switch-C opens Po2" width="95%">
</p>
<p align="center"><em>Figure 16 · Switch-C while Po1 was down (run 1): Po2 moved from Altn BLK (Figure 06) to Desg FWD, and Po3 stays Root FWD. STP opened the spare bundle.</em></p>

<p align="center">
  <img src="images/17-po1-failure-ping-run-1.png" alt="Ping during the Po1 failure, run 1" width="95%">
</p>
<p align="center"><em>Figure 17 · Po1 failure, run 1: 90 pings to PC-C, one Request timed out, Lost = 1.</em></p>

<p align="center">
  <img src="images/18-po1-failure-ping-run-2.png" alt="Ping during the Po1 failure, run 2" width="95%">
</p>
<p align="center"><em>Figure 18 · Run 2: 35 pings to PC-D, Lost = 1. A third run, in the demo video, also lost 1 of 35.</em></p>

### Router

<p align="center">
  <img src="images/19-router-1-shutdown-log.png" alt="Router-1 shutdown log" width="95%">
</p>
<p align="center"><em>Figure 19 · Router-1 shutdown on g0/0: both HSRP groups go Active to Init at 20:05:48 and its OSPF adjacencies drop.</em></p>

<p align="center">
  <img src="images/20-hsrp-failover-router-2.png" alt="Router-2 takes over" width="95%">
</p>
<p align="center"><em>Figure 20 · Router-2: Active local for both groups, standby unknown. Its OSPF neighbor 1.1.1.1 only drops later with "Dead timer expired" at 20:06:28, about 39 seconds after Router-1's shutdown (both routers share one clock).</em></p>

<p align="center">
  <img src="images/21-hsrp-failover-pc-a.png" alt="PC-A after the router failure" width="95%">
</p>
<p align="center"><em>Figure 21 · PC-A: 60 pings to PC-C with Lost = 0, and the ARP entry for the gateway is still 00-00-0c-07-ac-0a, HSRP's virtual MAC (group 10 = 0a). The PC never noticed the router change.</em></p>

<p align="center">
  <img src="images/22-router-1-preempt-restored.png" alt="Router-1 active again" width="95%">
</p>
<p align="center"><em>Figure 22 · After no shutdown, Router-1 is Active again on both groups with priority 110 and preempt.</em></p>

---

## 🧰 07 · Troubleshooting matrix

![Section](https://img.shields.io/badge/Symptoms%20%C2%B7%20Causes%20%C2%B7%20Evidence-57606A?style=for-the-badge)

| Symptom | Likely cause | How it was tested | Result | Evidence |
|---|---|---|---|---|
| Router-2 briefly became HSRP Active at first boot | The router-facing trunk was a normal STP port and waited for STP timers before forwarding | Added `spanning-tree portfast trunk`, then bounced Router-2 g0/0 | No Active flap, OSPF FULL about 1 second after link up | Figures 23, 24 |
| Po2 forwards nothing on Switch-C | STP blocks one bundle in a triangle | Compared costs and bridge IDs | Expected: costs tie at 12 and Switch-A wins on bridge ID | Figures 03, 06 |
| Loopback ping shows TTL 255 after crossing a router | Router-2 answers directly on VLAN 10, so the reply crosses no router | Checked the OSPF route (two paths) and tracert | Expected, not a fault | Figures 07, 09 |
| First ping reply is slow (27 ms) | ARP resolution | Repeated the ping | Later replies under 1 ms | Figure 08 |
| Router-2 keeps the OSPF neighbor for about 39 seconds after Router-1 is shut | Default OSPF dead interval is 40 seconds, while HSRP was told straight away | Compared the log times on both routers | Expected defaults. Tune the timers or use BFD in production | Figures 19, 20 |
| A rogue switch becomes the root bridge | BPDU Guard was disabled on Fa0/12 on purpose | Re-enabled the guard and bounced the port | Fa0/12 err-disabled, root back at 4106 | Figures 06, 11, 12 |

<p align="center">
  <img src="images/23-hsrp-flap-router-2-before.png" alt="Router-2 HSRP flap at first boot" width="95%">
</p>
<p align="center"><em>Figure 23 · Before: Router-2 declared itself Active on both groups at 08:49:04, gave the role back at 08:49:14 and 08:49:16, and was Standby by 08:49:26. OSPF reached FULL at 08:49:21. The final show standby brief shows Standby with Active 10.10.10.2 and 10.20.20.2.</em></p>

<p align="center">
  <img src="images/24-portfast-trunk-fix-router-2.png" alt="Router-2 bounce after the portfast trunk fix" width="95%">
</p>
<p align="center"><em>Figure 24 · After: with spanning-tree portfast trunk on the router-facing ports, a shutdown and no shutdown of Router-2 g0/0 brings the link up at 08:59:11, OSPF to FULL at 08:59:13 and HSRP Speak to Standby at 08:59:31, with no Standby to Active step. The comparison is a first bring-up against a bounce, so it is close but not identical.</em></p>

---

## 📝 08 · Design decisions and notes

![Section](https://img.shields.io/badge/Design%20Decisions%20%C2%B7%20Honest%20Limits%20%C2%B7%20Simulator%20Notes-0969DA?style=for-the-badge)

**Design decisions**

- **LACP on every switch pair.** Two cables between the same two switches are bundled, so one cable can fail without STP noticing. Two cables going to two different switches cannot be bundled on ordinary switches, which is why STP still blocks one whole bundle in the triangle.
- **Switch-B as root, Switch-A as backup root.** Switch-B sits next to Router-1, the Active gateway, so traffic takes the short path. The root is chosen on purpose and not by lowest MAC address.
- **One VLAN per switch.** VLAN 10 lives on Switch-A and VLAN 20 on Switch-C, so a VLAN never spans two access switches. Both VLANs are still allowed on every trunk so the spare bundle can carry them.
- **Unused native VLAN 99.** Untagged traffic on a trunk lands in a VLAN nobody uses.
- **HSRP virtual gateways.** The PCs point at an address that belongs to no interface. If Router-1 dies, Router-2 answers the same address and the PCs change nothing.
- **Loopbacks in OSPF.** Each router advertises a network of its own, so the routing table holds real learned routes instead of only connected ones.
- **PortFast trunk on router-facing ports.** A router does not speak RSTP, so a normal port waits for the old STP timers.
- **BPDU Guard as a global default.** Every access port is protected without remembering to configure it one by one.

**Notes on the simulator**

- **FastEthernet between switches.** Ping My Network L2 switches have Fa0/1 to Fa0/24 and only two Gigabit ports. In real enterprises, Gigabit (or faster) is used between network devices and FastEthernet only for end-user devices. Here the bundles use FastEthernet ports because the simulator leaves no other choice.
- **Resolution is one second.** `Lost = 1` means an outage shorter than two seconds. That is consistent with the one-to-two-second figure usually quoted for Rapid PVST+, but it comes from a simulator and not from hardware.
- **Graceful router failure.** The Router-1 test is an interface shutdown, which makes the router announce that it is leaving, so Router-2 takes over at once. A silent failure, such as a crash or a pulled cable, would wait for the HSRP hold time (10 seconds by default). That case was not tested.
- **MAC addresses change on restart.** The lab was restarted between sessions. Figures 05, 06 and 11 come from the same session, so their addresses match. The other figures show no MAC addresses that need comparing.
- **Clocks.** The PC shows its own time and each device logs its own clock. Times are only compared between devices that share a clock, such as the two routers.
- **Single runs.** The member-cable test and the router test were each run once for the figures. The bundle test has three runs.

---

## 📂 Repository structure

```
resilient-campus-lan-lacp-rapid-pvst-hsrp-ospf/
├── README.md
├── configs/
│   ├── switch-a.txt
│   ├── switch-b.txt
│   ├── switch-c.txt
│   ├── router-1.txt
│   ├── router-2.txt
│   ├── rogue-switch.txt
│   └── pcs.md
└── images/
    ├── 01-topology.png
    ├── 02-lacp-bundles-switch-a.png
    ├── 03-lacp-bundles-switch-c.png
    ├── 04-router-trunk-switch-b.png
    ├── 05-root-bridge-switch-b.png
    ├── 06-stp-blocked-po2-switch-c.png
    ├── 07-ospf-hsrp-router-1.png
    ├── 08-pc-a-gateway-ping.png
    ├── 09-end-to-end-pings-tracert.png
    ├── 10-portfast-bpduguard-switch-a.png
    ├── 11-rogue-attack-root-stolen.png
    ├── 12-bpduguard-err-disabled.png
    ├── 13-member-cable-down-switch-a.png
    ├── 14-member-cable-down-ping.png
    ├── 15-po1-shutdown-switch-a.png
    ├── 16-po1-failure-stp-switch-c.png
    ├── 17-po1-failure-ping-run-1.png
    ├── 18-po1-failure-ping-run-2.png
    ├── 19-router-1-shutdown-log.png
    ├── 20-hsrp-failover-router-2.png
    ├── 21-hsrp-failover-pc-a.png
    ├── 22-router-1-preempt-restored.png
    ├── 23-hsrp-flap-router-2-before.png
    └── 24-portfast-trunk-fix-router-2.png
```

---

<div align="center">

Built and documented by [@mlungisi707](https://github.com/mlungisi707)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" alt="footer"/>

</div>
