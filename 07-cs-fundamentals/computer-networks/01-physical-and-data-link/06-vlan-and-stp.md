# VLANs (802.1Q) and Spanning Tree Protocol (STP)

> **Summary:** VLANs (IEEE 802.1Q) logically partition one physical switch fabric into isolated Layer 2 broadcast domains, while Spanning Tree Protocol (STP) eliminates Layer 2 forwarding loops by blocking redundant links into a loop-free tree.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Ethernet and Switching](./05-ethernet-and-switching.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
Two foundational enterprise Layer 2 mechanisms solve segmentation and redundancy:
1. **VLAN (Virtual LAN, IEEE 802.1Q):** Logically splits switches into separate broadcast domains by inserting a **4-byte 802.1Q tag** (containing a 12-bit **VLAN ID**, `1–4094`) into Ethernet frames on **trunk** links, while **access** ports belong to a single untagged VLAN.
2. **STP (Spanning Tree Protocol, IEEE 802.1D / RSTP 802.1w):** Prevents catastrophic Layer 2 loops in redundant switch topologies by electing a **Root Bridge** and placing redundant ports into a **Blocking/Discarding** state until a primary link fails.

## 2. Why It Exists
- **Why VLANs exist:** Without VLANs, separating Engineering, Finance, and Guest Wi-Fi requires buying separate physical switches and cabling, or letting everyone share one giant broadcast domain.
- **Why STP exists:** Ethernet headers have **no TTL (Time-To-Live)** field! If two switches are connected by redundant links for high availability, a single ARP broadcast circulates infinitely around the loop, doubling every microsecond until the entire network collapses (**broadcast storm**) and MAC tables thrash.

## 3. Intuition & Analogy
- **VLANs:** Like **color-coded mailbags** sharing the same delivery truck (**trunk link**): blue bags (VLAN 10) and red bags (VLAN 20) ride together between buildings, but only get delivered to blue or red offices (**access ports**), never crossing over without going through a router.
- **STP:** Like **closing one emergency bridge** in a circular island road network: traffic flows cleanly without cars driving in endless circles, and if the main bridge collapses, traffic cones are lifted on the backup bridge automatically.

## 4. How It Works
```text
Standard Ethernet: [ Dst MAC | Src MAC | EtherType (2B) | Payload | FCS ]
802.1Q Tagged:     [ Dst MAC | Src MAC | TPID=0x8100 (2B) | PCP/DEI/VID (2B) | EtherType | Payload | FCS ]
                                         |<------ 4-Byte 802.1Q Tag ------->|
```

```mermaid
flowchart TB
    Root["SW1 (Root Bridge)<br/>Priority 4096"]
    SW2["SW2<br/>Priority 32768"]
    SW3["SW3<br/>Priority 32768"]

    Root <-->|"DP <---> RP (Forwarding)"| SW2
    Root <-->|"DP <---> RP (Forwarding)"| SW3
    SW2 <-.->|"DP <---X---> BLK (Blocked by STP!)"| SW3
```

### STP Election & Port Roles (4 Steps)
1. **Elect 1 Root Bridge:** Switch with the lowest **Bridge ID** (`Priority [default 32768] + MAC Address`) wins via **BPDUs** (Bridge Protocol Data Units).
2. **Elect 1 Root Port (RP) per non-root switch:** Port with the lowest cumulative path cost to the Root Bridge (tie-breakers: lowest sender Bridge ID, then lowest sender Port ID).
3. **Elect 1 Designated Port (DP) per link segment:** Port on each link with the lowest cost to the Root Bridge (all ports on the Root Bridge are DPs).
4. **Block remaining ports:** Any port that is neither RP nor DP becomes **Blocking / Alternate (Discarding)**—preventing loops while listening for BPDUs for failover.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Access Port** | Switch port assigned to a single VLAN; sends/receives standard untagged Ethernet frames to end hosts. |
| **Trunk Port** | Inter-switch (or switch-to-router) port carrying traffic for multiple VLANs using 4-byte 802.1Q tags. |
| **Native VLAN** | The single VLAN (default VLAN 1) whose frames are sent *untagged* on an 802.1Q trunk. |
| **BPDU** | Bridge Protocol Data Unit; Layer 2 control message exchanged every 2s by switches to build/maintain STP. |
| **Root Bridge** | Central reference switch in STP (lowest Bridge ID); all its ports are Forwarding (Designated). |
| **Broadcast Storm** | Infinite amplification of broadcast/unknown-unicast frames around an unblocked L2 loop. |
| **RSTP (802.1w)** | Rapid Spanning Tree Protocol; cuts STP convergence from ~30–50s down to <1–2s. |

## 6. Worked Example / Numerical
**Problem:** Three switches form a triangle (`SW1—SW2`, `SW1—SW3`, `SW2—SW3`) using 1 Gbps links (STP path cost = `4` per 1G link).
- `SW1`: Priority `4096`, MAC `00:00:00:00:00:01`
- `SW2`: Priority `32768`, MAC `00:00:00:00:00:02`
- `SW3`: Priority `32768`, MAC `00:00:00:00:00:03`
Determine: (1) Root Bridge, (2) Root Ports on `SW2` and `SW3`, (3) Which port is **Blocked**?

**Solution:**
1. **Root Bridge:** `SW1` has the lowest Bridge ID (`4096` < `32768`) $\implies$ **`SW1` is Root Bridge**. Both of `SW1`'s ports are **Designated Ports (Forwarding)**.
2. **Root Ports:**
   - `SW2` direct path to `SW1` = cost `4` (via `SW3` = `4 + 4 = 8`). $\implies$ `SW2`'s port to `SW1` is **Root Port (Forwarding)**.
   - `SW3` direct path to `SW1` = cost `4`. $\implies$ `SW3`'s port to `SW1` is **Root Port (Forwarding)**.
3. **Link `SW2—SW3` (Designated vs Blocked):**
   Both `SW2` and `SW3` advertise root path cost `4`. Tie-breaker is **lowest sender Bridge ID**:
   - `SW2` (`32768:...:02`) < `SW3` (`32768:...:03`).
   - Therefore, `SW2`'s port toward `SW3` becomes **Designated Port (Forwarding)**, and **`SW3`'s port toward `SW2` becomes Blocked**.
   - If the `SW1—SW3` link is cut, `SW3` unblocks its port to `SW2` and reaches `SW1` via `SW3 -> SW2 -> SW1` (cost `8`).

## 7. Advantages, Disadvantages & Trade-Offs
| Technology | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **VLANs (802.1Q)** | Isolates broadcast domains, improves security, and decouples logical groups from physical wiring. | Requires L3 routing (router-on-a-stick or L3 switch) for inter-VLAN communication; limited to 4,094 VLANs (solved at cloud scale by VXLAN's 16M VNIs). |
| **STP / RSTP** | Plug-and-play loop prevention with automatic link failover. | Wastes 50%+ of redundant uplink bandwidth on blocked links; classic STP takes 30–50s to converge (RSTP improves to ~1s); single L2 failure can still impact the whole domain. |

## 8. Comparison Table
| Protocol | Standard | Convergence Time | Blocked Ports? | Load Balancing? | Modern Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Classic STP** | IEEE 802.1D | 30–50 seconds | Yes | No (1 tree for all VLANs) | Obsolete |
| **RSTP** | IEEE 802.1w | < 1–2 seconds | Yes | No (1 tree) | Standard on L2 access |
| **PVST+ / MSTP** | Cisco / 802.1s | < 1–2 seconds | Yes (per VLAN/instance) | Partial (different roots per VLAN) | Common in campus L2 |
| **L3 ECMP (Leaf-Spine)** | BGP / OSPF | Sub-second | No (all links active!) | Full per-flow ECMP | Cloud data center standard |

## 9. Real-World Usage
- **Enterprise Access Networks:** Separate VLANs for Corporate Wi-Fi, VoIP Phones, IoT/Cameras, and Guest Wi-Fi run over shared 802.1Q trunks to distribution L3 switches, with **RSTP + BPDU Guard** on user ports.
- **Cloud Multi-Tenancy (VXLAN):** Public clouds outgrew 4,094 VLANs and use **VXLAN** (24-bit VNI = 16.7 million logical L2 segments) tunneled over L3 Leaf-Spine fabrics.
- **Data Center Trend:** Modern fabrics replace STP between racks with **L3 ECMP** or **MLAG/vPC** (Multi-Chassis Link Aggregation) so no uplink sits idle.

## 10. Common Misconceptions
1. **"Devices in different VLANs on the same switch can ping each other directly at Layer 2."**
   - *Correction:* VLANs are separate Layer 2 broadcast domains (and normally separate IP subnets). Traffic between VLAN 10 and VLAN 20 **must** pass through a Layer 3 router or L3 switch.
2. **"STP load-balances traffic across redundant links."**
   - *Correction:* STP deliberately **blocks** redundant links—giving failover redundancy, *not* active-active load balancing (unless using Link Aggregation/LACP on parallel links between the same two switches, or MSTP/PVST+ across VLANs).
3. **"A switch port in STP Blocking state still forwards user data."**
   - *Correction:* A Blocked/Discarding port drops all user data frames and only listens to BPDUs.

## 11. Quick Revision
- **VLAN (802.1Q):** Adds a 4-byte tag (`TPID 0x8100` + 12-bit VID `1–4094`) on **trunks**; **access** ports are untagged.
- Inter-VLAN traffic requires **Layer 3 routing**.
- **STP** prevents Ethernet broadcast storms (since L2 frames have no TTL) by electing a **Root Bridge** (lowest Bridge ID) and blocking redundant paths.
- **RSTP (802.1w)** converges in ~1s vs 30–50s for classic 802.1D.
- **1-Minute Spoken Interview Answer:** "VLANs use IEEE 802.1Q's 4-byte frame tag to partition physical switches into isolated Layer 2 broadcast domains—keeping access ports untagged while carrying multiple VLANs across trunk links, with inter-VLAN traffic routed at Layer 3. Whenever switches have redundant links for high availability, Spanning Tree Protocol prevents catastrophic broadcast storms—which happen because Ethernet frames lack a TTL—by electing a Root Bridge with the lowest Bridge ID, finding shortest-cost Root Ports, and placing redundant paths into a Blocking state until a link fails. In modern data centers, we often replace STP with Layer 3 Leaf-Spine ECMP so every link stays active."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is a VLAN, and what is the difference between an Access port and a Trunk port?</summary>

- **Concise Answer (2–5 sentences):** A VLAN (Virtual LAN) logically segments switches into separate Layer 2 broadcast domains. An Access port connects to an end host and carries traffic for a single VLAN using standard untagged frames, whereas a Trunk port connects switches (or a switch to a router/hypervisor) and carries multiple VLANs simultaneously using 4-byte IEEE 802.1Q tags.
- **Go Deeper:** The 12-bit VLAN ID supports 4,096 values (`0` and `4095` reserved, `1–4094` usable).
- **Likely Follow-Up:** *What happens if you plug a normal laptop into a Trunk port?* It only understands untagged frames (the Native VLAN) and drops tagged frames unless configured with a VLAN-aware NIC.
- **Common Trap:** Confusing VLANs (Layer 2 broadcast isolation) with IP subnets (Layer 3 addressing)—though they normally map 1-to-1.
</details>

<details>
<summary>2. [Basic] Why does Ethernet need Spanning Tree Protocol (STP) while IP networks don't?</summary>

- **Concise Answer (2–5 sentences):** IP packets have an 8-bit TTL (Time-To-Live) field that routers decrement at every hop, dropping the packet if it hits 0 during a routing loop. Ethernet frames have **no TTL**, so a single broadcast or unknown unicast frame in a Layer 2 loop circulates forever, multiplying until all switch CPUs and links saturate in a broadcast storm.
- **Go Deeper:** Loops also cause MAC address table flapping, as the same source MAC keeps arriving on alternating ports.
- **Likely Follow-Up:** *How does STP stop the loop?* By logically blocking redundant ports so the active L2 topology is a loop-free tree.
- **Common Trap:** Saying STP detects and drops individual looping packets; STP prevents loops *topologically* beforehand.
</details>

<details>
<summary>3. [Basic] How does STP choose the Root Bridge?</summary>

- **Concise Answer (2–5 sentences):** Switches exchange BPDUs and elect the switch with the **lowest Bridge ID**, which consists of a 16-bit Bridge Priority (default `32768`, configurable in multiples of `4096`) followed by the switch's 48-bit base MAC address.
- **Go Deeper:** In production, engineers always manually set a core switch's priority to `4096` or `0` so an old, slow access switch with a low MAC address doesn't accidentally become the Root Bridge!
- **Likely Follow-Up:** *What happens if a new switch with Priority `0` is plugged in?* It preempts the election and becomes the new Root Bridge, causing a brief topology reconvergence.
- **Common Trap:** Thinking the *highest* Bridge ID wins (it's always the **lowest**).
</details>

<details>
<summary>4. [Intermediate] What is the Native VLAN, and why is it a security risk if misconfigured?</summary>

- **Concise Answer (2–5 sentences):** The Native VLAN (default VLAN 1) is the one VLAN sent *untagged* across an 802.1Q trunk link. If the two ends of a trunk disagree on the Native VLAN, traffic leaks across VLANs; worse, leaving VLAN 1 as native enables **VLAN hopping** (double-tagging) attacks.
- **Go Deeper:** Best practice is to set the Native VLAN on trunks to an unused dummy VLAN (e.g., VLAN 999) or enforce tagging of all VLANs (`vlan dot1q tag native`).
- **Likely Follow-Up:** *How does a double-tagging attack work?* An attacker on VLAN 1 sends a frame with two 802.1Q tags (outer=1, inner=20); the first switch strips the native outer tag and forwards the inner VLAN 20 frame across the trunk.
- **Common Trap:** Assuming Native VLAN frames are tagged with `VID=1`; they have **no** 802.1Q header on the wire.
</details>

<details>
<summary>5. [Intermediate] Why is Classic STP (802.1D) convergence so slow (30–50 seconds), and how does RSTP (802.1w) fix it?</summary>

- **Concise Answer (2–5 sentences):** Classic 802.1D relies on passive timers: up to 20s Max Age to notice a lost BPDU, plus 15s Listening + 15s Learning before Forwarding. RSTP (802.1w) uses active **Proposal/Agreement** handshakes between neighboring switches and pre-computes Alternate/Backup ports, converging in under 1–2 seconds.
- **Go Deeper:** RSTP also introduces **Edge Ports** (`PortFast`) for end hosts so laptops get immediate link-up forwarding without waiting 30 seconds.
- **Likely Follow-Up:** *What happens if someone accidentally plugs another switch into a `PortFast`/Edge port?* Without **BPDU Guard** (which immediately shuts down the port on receiving a BPDU), it can create a temporary L2 loop.
- **Common Trap:** Claiming RSTP eliminates blocked ports; RSTP still blocks redundant paths—it just fails over much faster.
</details>

<details>
<summary>6. [Intermediate] How can you use two parallel cables between two switches WITHOUT STP blocking one of them?</summary>

- **Concise Answer (2–5 sentences):** Bundle the parallel physical links into a single logical interface using **Link Aggregation (LACP, IEEE 802.3ad / EtherChannel)**. STP sees the entire bundle as one logical link, so all physical cables stay active and forward traffic using flow-based hashing.
- **Go Deeper:** Across *two separate* switches (dual-homed server or leaf-to-spine), vendors use **MLAG / vPC** to present two physical switches as one logical LACP peer.
- **Likely Follow-Up:** *Does a 2x 1Gbps LACP bundle give a single TCP flow 2 Gbps?* No—LACP hashes per flow (to avoid packet reordering), so one TCP stream maxes out at 1 Gbps while multiple flows aggregate to 2 Gbps.
- **Common Trap:** Plugging two cables between two switches without LACP and expecting 2x bandwidth—STP will simply block one cable.
</details>

<details>
<summary>7. [Advanced] Why did cloud data centers move away from STP + VLANs toward VXLAN + L3 Leaf-Spine?</summary>

- **Concise Answer (2–5 sentences):** STP wastes up to 50% of expensive data center uplinks in Blocked state, risks catastrophic fabric-wide broadcast storms, and 802.1Q caps out at 4,094 VLANs—far too few for multi-tenant clouds. VXLAN encapsulates L2 frames inside L3 UDP packets (16.7 million VNIs) over an all-active L3 ECMP Leaf-Spine fabric.
- **Go Deeper:** BGP EVPN serves as the control plane for VXLAN, distributing MAC/IP reachability without L2 flooding.
- **Likely Follow-Up:** *What happens to MTU when VXLAN is used?* VXLAN adds 50 bytes of outer headers (Ethernet + IP + UDP + VXLAN), requiring Jumbo Frames (e.g., MTU 1600+ or 9000) on the underlay fabric.
- **Common Trap:** Thinking VXLAN replaces Ethernet; VXLAN tunnels Ethernet frames *over* an IP underlay.
</details>

<details>
<summary>8. [Basic] What is the difference between an access port and a trunk port on an 802.1Q switch?</summary>

- **Concise Answer (2–5 sentences):** An **access port** belongs to a single VLAN and connects end-host devices (laptops, printers); the switch strips the 802.1Q tag before sending frames out and tags incoming untagged frames with the port's PVID. A **trunk port** carries traffic for multiple VLANs simultaneously between switches or routers, keeping the 4-byte 802.1Q VLAN tag intact so the receiver knows which VLAN each frame belongs to.
- **Go Deeper:** On a trunk port, one VLAN can be configured as the **Native VLAN** (sent untagged); security best practice sets the native VLAN to an unused ID or enforces tagging to avoid VLAN hopping.
- **Likely Follow-Up:** *What happens if two connected switches disagree on the native VLAN of a trunk?* Traffic in Switch A's native VLAN arrives untagged at Switch B and gets silently placed into Switch B's native VLAN, causing cross-VLAN leakage.
- **Common Trap:** Expecting an ordinary laptop NIC without VLAN subinterfaces to understand 802.1Q-tagged frames on an access port.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A frame with 1,500-byte IPv4 payload is sent across an 802.1Q trunk. What is the total Ethernet frame size (excluding Preamble/SFD and IFG)?
   - **Solution:** $14\,\text{(Eth)} + 4\,\text{(802.1Q)} + 1500 + 4\,\text{(FCS)} = 1522\,\text{bytes}$.

2. **Problem:** Switch A (Priority `8192`, MAC `aa:aa:...`) and Switch B (Priority `4096`, MAC `bb:bb:...`) are connected by two 10G links (no LACP). Which switch is the Root Bridge?
   - **Solution:** **Switch B**, because Priority `4096` < `8192` (MAC address is only compared if priorities are tied).

## 14. Further Reading
- [IEEE 802.1Q — Bridges and Bridged Networks (VLANs)](https://standards.ieee.org/standard/802_1Q-2022.html)
- [Cisco — Understanding Rapid Spanning Tree Protocol (802.1w)](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/24062-146.html)

---
**Navigation:** [Previous: Ethernet and Switching](./05-ethernet-and-switching.md) | [Module Index](./README.md) | [Next: Address Resolution Protocol (ARP)](./07-arp.md)
