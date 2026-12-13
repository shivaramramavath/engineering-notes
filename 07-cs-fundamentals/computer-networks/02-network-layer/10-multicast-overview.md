# Multicast Overview

> **Summary:** Multicast delivers a single packet stream from one source to an interested group of receivers (`224.0.0.0/4` in IPv4, `ff00::/8` in IPv6) using IGMP/MLD for host group membership and PIM for router distribution trees.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [IPv4 Addressing and CIDR](./00-ipv4-addressing-and-cidr.md), [Routing Fundamentals](./05-routing-fundamentals.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20–30 min |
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
**IP Multicast** is a one-to-many (or many-to-many) delivery model where a sender transmits **one copy** of each packet to a **multicast group address** (`224.0.0.0 – 239.255.255.255` / `224.0.0.0/4` in IPv4; `ff00::/8` in IPv6), and routers replicate the packet only along branches leading to subscribed receivers.

## 2. Why It Exists
Consider streaming a live 10 Mbps video feed (or stock market ticks) to 1,000 subscribers:
- **Unicast** forces the sender to transmit 1,000 separate copies ($10\text{ Gbps}$ at the source!).
- **Broadcast** sends 1 copy, but floods every host on the LAN (wasting CPU/battery on uninterested devices) and cannot cross routers.
- **Multicast** sends **1 copy** from the source, and routers replicate it only where paths branch toward interested receivers.

## 3. Intuition & Analogy
Think of **cable TV / radio channels**:
- **Unicast** is calling 1,000 friends individually on the phone to read the news.
- **Broadcast** is blasting a megaphone to the entire city whether they want to listen or not.
- **Multicast** is tuning into `98.5 FM`—the station broadcasts one signal, and only listeners who explicitly tune their radio to `98.5` (IGMP Join) receive it.

## 4. How It Works

```mermaid
flowchart TD
    S["Source (10.0.1.10)<br/>Sends 1 stream to 239.1.1.1"] --> R1["Router 1"]
    R1 -->|"Replicates only to<br/>subscribed branches"| R2["Router 2"]
    R1 -.->|"Pruned (No receivers)"| R3["Router 3"]
    R2 -->|"IGMP Join 239.1.1.1"| H1["Receiver A"]
    R2 -->|"IGMP Join 239.1.1.1"| H2["Receiver B"]
    R3 -.->|"Receives nothing"| H3["Uninterested Host"]
```

### Two Protocol Layers in Multicast
1. **Host-to-Router Membership:**
   - **IGMP (Internet Group Management Protocol)** in IPv4 (`Protocol 2`) and **MLD (Multicast Listener Discovery)** in IPv6 (part of ICMPv6).
   - Hosts send **IGMP Join** (`Membership Report`) to subscribe to a group and **Leave** when finished; **IGMP Snooping** on Layer 2 switches prevents flooding multicast to all switch ports.
2. **Router-to-Router Distribution:**
   - **PIM (Protocol Independent Multicast):** Builds loop-free distribution trees using **Reverse Path Forwarding (RPF)** checks (verifying the packet arrived on the interface leading back to the source) and **PIM-Sparse Mode (PIM-SM)** with a **Rendezvous Point (RP)**.

### Important IPv4 Multicast Ranges
| Range | Scope | Examples |
| :--- | :--- | :--- |
| `224.0.0.0/24` | Link-local control (TTL = 1, never routed) | `224.0.0.1` (All Hosts), `224.0.0.5/6` (OSPF), `224.0.0.9` (RIPv2), `224.0.0.251` (mDNS) |
| `224.0.1.0 – 238.255.255.255` | Globally scoped / SSM (`232.0.0.0/8`) | Internet/WAN multicast |
| `239.0.0.0/8` | Administratively scoped (private, like RFC 1918) | Enterprise IPTV, financial market data |

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Unicast / Broadcast / Multicast / Anycast** | 1-to-1 / 1-to-all (LAN) / 1-to-subscribed-group / 1-to-nearest. |
| **IGMP / MLD** | Protocols for hosts to join/leave multicast groups on a local subnet (IPv4 / IPv6). |
| **IGMP Snooping** | Switch feature inspecting IGMP messages to forward multicast only to ports with active listeners. |
| **PIM-SM (Sparse Mode)** | Most common multicast routing protocol; builds shared trees via a Rendezvous Point (RP) before switching to shortest-path trees. |
| **RPF (Reverse Path Forwarding)** | Loop-prevention check ensuring a multicast packet arrived on the interface pointing back toward the source. |
| **Multicast MAC Mapping** | IPv4 multicast maps the low **23 bits** of the IP into MAC prefix `01:00:5e:xx:xx:xx`. |

## 6. Worked Example / Numerical
**Bandwidth Savings Calculation:**
A financial exchange streams a **20 Mbps** market-data feed to **500 trading servers** across 5 racks (100 servers per rack):
- **With Unicast:** Source NIC must send $500 \times 20\text{ Mbps} = \mathbf{10,000\text{ Mbps} (10\text{ Gbps})}$.
- **With Multicast:**
  - Source NIC sends **1 stream** = $\mathbf{20\text{ Mbps}}$ (a **99.8% reduction** at the source!).
  - Core-to-rack uplinks carry **20 Mbps** each (1 copy per rack), and each access switch replicates to its 100 local ports.

**IPv4-to-MAC Multicast Mapping:**
Map `239.1.2.3` (`11101111.00000001.00000010.00000011`) to its Ethernet multicast MAC:
- Take the lower **23 bits**: `0000001.00000010.00000011` = `01:02:03`
- Prepend `01:00:5e`: **`01:00:5e:01:02:03`**.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Massive bandwidth and CPU savings for 1-to-many real-time streams.
  - Receivers join/leave dynamically without the sender tracking a subscriber list.
- **Disadvantages & Trade-Offs:**
  - **UDP-only (no TCP):** Multicast has no built-in congestion control or ACK/retransmission (loss recovery must happen at the app layer).
  - **Not supported on the public Internet:** ISPs block/disable inter-domain multicast due to billing, state, and abuse complexity; modern Internet video uses unicast HTTP/CDN/DASH/HLS instead.
  - **Operational complexity:** Requires PIM, RPs, and IGMP snooping across every hop.

## 8. Comparison Table
| Delivery Mode | Addressing | Router Forwarding | Transport | Typical Use |
| :--- | :--- | :--- | :--- | :--- |
| **Unicast** | Single host IP | 1-to-1 shortest path | TCP / UDP / QUIC | Web, APIs, SSH |
| **Broadcast** | `255.255.255.255` / subnet | **Dropped by routers** | UDP | ARP, DHCPv4 |
| **Multicast** | `224.0.0.0/4` / `ff00::/8` | Replicated along PIM tree | UDP | IPTV, stock feeds, OSPF/mDNS |
| **Anycast** | Shared unicast IP | Routed to **nearest** BGP node | TCP / UDP | DNS root servers, CDNs (`1.1.1.1`) |

## 9. Real-World Usage
- **LAN Control & Discovery:** OSPF (`224.0.0.5/6`), VRRP (`224.0.0.18`), mDNS/Bonjour (`224.0.0.251`), IPv6 NDP (`ff02::...`).
- **Financial Trading Floors:** Low-latency market data feeds over private L2/L3 multicast networks.
- **Enterprise IPTV / Imaging:** Corporate town-hall video broadcasts and PXE multicast OS imaging.

## 10. Common Misconceptions
- **"YouTube and Netflix use IP multicast over the Internet."** False—public Internet streaming uses **unicast HTTP/HTTPS** (HLS/DASH) delivered via **CDNs** and **Anycast**, because ISP-wide multicast isn't enabled globally.
- **"Anycast is the same as Multicast."** False—**Multicast** delivers a packet to *all* members of a group; **Anycast** routes a standard unicast IP to the *single nearest* server (via BGP).
- **"TCP works over multicast."** False—TCP is strictly 1-to-1 stateful unicast; multicast uses UDP.

## 11. Quick Revision
- IPv4 multicast = `224.0.0.0/4` (`224.0.0.0 – 239.255.255.255`); IPv6 = `ff00::/8`.
- **IGMP** (IPv4) / **MLD** (IPv6) manage host group joins/leaves on the local LAN.
- **IGMP Snooping** stops Layer 2 switches from flooding multicast to uninterested ports.
- **PIM** builds router distribution trees using **RPF** checks for loop prevention.
- **Anycast** != **Multicast** (nearest one vs. all subscribed).
- Public Internet video uses **CDNs + unicast HTTP**, not global IP multicast.
- **1-Minute Spoken Interview Answer:** "IP multicast sends a single packet stream to a group address—`224.0.0.0/4` in IPv4 or `ff00::/8` in IPv6—so routers replicate traffic only along paths with interested receivers, saving massive bandwidth over unicast. Hosts join groups using IGMP or MLD, switches prevent LAN flooding with IGMP snooping, and routers build loop-free trees with PIM and Reverse Path Forwarding. Because multicast is UDP-only and lacks global ISP support, it's mainly used for local control protocols like OSPF/mDNS and private enterprise IPTV or financial feeds, while public streaming relies on CDNs."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare Unicast, Broadcast, Multicast, and Anycast.</summary>

- **Concise Answer (2–5 sentences):** **Unicast** is 1-to-1 delivery to a single host. **Broadcast** is 1-to-all within a local subnet (stopped by routers). **Multicast** is 1-to-many delivery only to hosts that subscribed to a group (`224/4` or `ff00::/8`). **Anycast** assigns the same unicast IP to multiple geographically distributed servers so BGP routes each client to the single nearest instance.
- **Go Deeper:** Anycast is widely used by DNS (`8.8.8.8`, `1.1.1.1`) and CDNs for low latency and DDoS absorption.
- **Likely Follow-Up:** *Does IPv6 have broadcast?* No—IPv6 replaced broadcast with multicast (`ff02::1` for all nodes).
- **Common Trap:** Confusing Anycast (1-to-nearest) with Multicast (1-to-group).
</details>

<details>
<summary>2. [Basic] What is the role of IGMP, and why is IGMP Snooping important on switches?</summary>

- **Concise Answer (2–5 sentences):** **IGMP** lets IPv4 hosts tell their local router which multicast groups they want to join or leave. By default, a Layer 2 switch treats multicast frames like broadcasts and floods them out every port; **IGMP Snooping** lets the switch listen to IGMP Joins and forward multicast traffic *only* to ports with active receivers.
- **Go Deeper:** Without IGMP Snooping, a 20 Mbps multicast video stream would saturate every 100 Mbps access port on the switch, even ports connected to printers or phones.
- **Likely Follow-Up:** *What is the IPv6 equivalent of IGMP?* **MLD (Multicast Listener Discovery)**, carried inside ICMPv6.
- **Common Trap:** Thinking IGMP routes multicast packets between different routers—IGMP is strictly host-to-local-router; **PIM** routes between routers.
</details>

<details>
<summary>3. [Intermediate] Why can't you use TCP with IP Multicast?</summary>

- **Concise Answer (2–5 sentences):** TCP requires a 1-to-1 stateful 3-way handshake, sequence-number tracking, per-receiver ACKs, and congestion control tailored to a single path. In multicast, one sender talks to potentially thousands of receivers with different loss rates and RTTs, which would cause an **ACK implosion** at the sender. Therefore, multicast uses **UDP**.
- **Go Deeper:** Applications needing reliable multicast (like financial data or file distribution) add sequence numbers and NACK-based recovery or Forward Error Correction (FEC) at the application layer.
- **Likely Follow-Up:** *How do you handle a slow receiver in multicast?* Either drop/rebuffer at the receiver or use layered codecs (different multicast groups for base vs. HD video layers).
- **Common Trap:** Assuming you can just open a TCP socket to `239.1.1.1`.
</details>

<details>
<summary>4. [Intermediate] Explain Reverse Path Forwarding (RPF) in multicast routing.</summary>

- **Concise Answer (2–5 sentences):** Because multicast routers replicate packets outward, loops would cause exponential packet storms. **RPF** prevents loops by checking the packet's **source IP** against the router's unicast routing table: the router only accepts and forwards the multicast packet if it arrived on the interface it would use to reach that source IP. Otherwise, it drops the packet.
- **Go Deeper:** RPF uses the unicast RIB—this is why PIM is called *Protocol Independent* Multicast (it works with OSPF, BGP, or static routes).
- **Likely Follow-Up:** *What happens in asymmetric routing if multicast arrives on a non-RPF interface?* RPF drops it unless static mroutes or symmetric routing fix the path.
- **Common Trap:** Thinking RPF checks the *destination* multicast address instead of the *source* IP.
</details>

<details>
<summary>5. [Intermediate] Why does public Internet video (Netflix, YouTube) use CDNs instead of IP Multicast?</summary>

- **Concise Answer (2–5 sentences):** Public Internet multicast never gained universal ISP adoption because it requires complex cross-AS PIM/MSDP state, lacks built-in congestion control, and breaks on-demand/time-shifted viewing (everyone pauses and seeks independently). Unicast HTTP streaming (HLS/DASH) over **CDNs** works through NATs/firewalls, adapts bitrate per user, and scales effortlessly.
- **Go Deeper:** Even for live events, CDNs replicate streams across edge PoPs using unicast, achieving multicast-like core savings without requiring ISP multicast support.
- **Likely Follow-Up:** *Where IS multicast still heavily used?* Inside private networks: financial market data, enterprise IPTV, and LAN control protocols (OSPF, mDNS).
- **Common Trap:** Claiming Netflix uses IP multicast to millions of homes.
</details>

<details>
<summary>6. [Intermediate] Why do two different IPv4 multicast addresses sometimes map to the same Layer 2 MAC address?</summary>

- **Concise Answer (2–5 sentences):** An IPv4 multicast address has 28 variable bits (`224.0.0.0/4` fixes the first 4 bits), but the Ethernet multicast MAC format (`01:00:5e:...`) only embeds the **lowest 23 bits** of the IP. Five bits are discarded, meaning $2^5 = 32$ different IPv4 multicast groups map to each multicast MAC address.
- **Go Deeper:** The host NIC accepts the frame based on the MAC, and the OS kernel's IP layer filters out any unwanted IPv4 group.
- **Likely Follow-Up:** *How should engineers avoid MAC overlap in `239.x.x.x`?* Keep the upper 5 variable bits identical (e.g., use `239.1.x.x` rather than mixing `239.1.1.1` and `239.129.1.1`).
- **Common Trap:** Thinking IPv4 multicast-to-MAC mapping is 1-to-1.
</details>

<details>
<summary>7. [Advanced] Compare PIM-SM (Sparse Mode) and PIM-SSM (Source-Specific Multicast).</summary>

- **Concise Answer (2–5 sentences):** **PIM-SM** (`(*, G)`) lets receivers join a group without knowing the sender's IP, relying on a **Rendezvous Point (RP)** to meet sources before switching to a shortest-path tree. **PIM-SSM** (`(S, G)`, using `232.0.0.0/8` + IGMPv3) requires the receiver to specify both the exact source IP and group IP, eliminating the RP completely.
- **Go Deeper:** SSM is simpler, more secure (prevents random sources from injecting traffic into a group), and preferred for 1-to-many broadcasts like IPTV.
- **Likely Follow-Up:** *Which IGMP version is required for SSM?* **IGMPv3** (or MLDv2 in IPv6), because IGMPv1/v2 cannot specify a source IP filter.
- **Common Trap:** Thinking all multicast requires a Rendezvous Point.
</details>

<details>
<summary>8. [Advanced] Why does `224.0.0.0/24` multicast traffic never cross a router?</summary>

- **Concise Answer (2–5 sentences):** `224.0.0.0/24` is reserved for **link-local control protocols** (like OSPF `224.0.0.5`, RIPv2 `224.0.0.9`, and mDNS `224.0.0.251`). Routers send these packets with `TTL = 1` and are prohibited from forwarding `224.0.0.0/24` across Layer 3 boundaries.
- **Go Deeper:** This is why mDNS (`.local` printer/AirPlay discovery) works on one home subnet but fails across enterprise VLANs without an mDNS reflector/gateway.
- **Likely Follow-Up:** *What is the IPv6 equivalent of `224.0.0.0/24`?* Link-local multicast **`ff02::/16`**.
- **Common Trap:** Trying to enable PIM to route mDNS `224.0.0.251` across subnets.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** Convert IPv4 multicast address `224.130.10.5` into its Ethernet multicast MAC address.
   - **Solution:**
     - `224` = `11100000`, `130` = `10000010` (low 7 bits = `0000010` = `0x02`), `10` = `0x0a`, `5` = `0x05`.
     - MAC = **`01:00:5e:02:0a:05`**.

2. **Problem:** A live 15 Mbps training video is streamed to 200 employees in 4 branch offices (50 per office). Compare total WAN bandwidth leaving HQ for Unicast vs. Multicast.
   - **Solution:**
     - **Unicast:** $200 \times 15\text{ Mbps} = \mathbf{3,000\text{ Mbps} (3\text{ Gbps})}$.
     - **Multicast:** $4 \times 15\text{ Mbps} = \mathbf{60\text{ Mbps}}$ (1 stream per branch WAN link; **98% savings**).

## 14. Further Reading
- [RFC 3376: Internet Group Management Protocol, Version 3 (IGMPv3)](https://datatracker.ietf.org/doc/html/rfc3376)
- [RFC 7761: Protocol Independent Multicast - Sparse Mode (PIM-SM)](https://datatracker.ietf.org/doc/html/rfc7761)
- [RFC 5771: IANA Guidelines for IPv4 Multicast Address Assignments](https://datatracker.ietf.org/doc/html/rfc5771)

---
**Navigation:** [Previous: DHCP](./09-dhcp.md) | [Module Index](./README.md) | Next: —
