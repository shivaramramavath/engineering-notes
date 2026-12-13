# Network Devices

> **Summary:** Network devices operate at distinct OSI layers—repeaters and hubs at Layer 1, bridges and switches at Layer 2, routers at Layer 3, and gateways/firewalls/load balancers up to Layer 7—to segment collision domains, broadcast domains, and security boundaries.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | [OSI vs TCP/IP Models](./02-osi-vs-tcp-ip.md), [Encapsulation and Layering](./03-encapsulation-and-layering.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–20 min |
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
Network infrastructure devices forward, filter, or transform traffic based on the highest OSI layer they inspect:
- **Layer 1 (Physical):** **Repeater** (2-port signal regenerator) and **Hub** (multi-port repeater that floods electrical signals to all ports).
- **Layer 2 (Data Link):** **Bridge** (software-based, few ports) and **Switch** (ASIC hardware-based, many ports) that forward frames using MAC address tables; **Wireless Access Point (AP)** bridging Wi-Fi to Ethernet.
- **Layer 3 (Network):** **Router** (forwards IP packets across distinct subnets using routing tables) and **Layer 3 Switch** (hardware-accelerated IP routing).
- **Layers 4–7 (Transport–Application):** **Stateful Firewall**, **NAT Gateway**, **Load Balancer / Reverse Proxy**, and **Protocol Gateway**.

## 2. Why It Exists
Connecting 10,000 computers onto one shared wire fails immediately due to electrical attenuation, collisions, and broadcast storms. Distinct network devices exist to:
1. **Regenerate signals (L1):** Extend physical cable reach.
2. **Isolate collision domains (L2):** Give each port dedicated bandwidth by learning MAC locations.
3. **Isolate broadcast domains (L3):** Prevent ARP/DHCP broadcasts from flooding the entire enterprise or Internet, and interconnect heterogeneous networks.
4. **Enforce policy & scale (L4–L7):** Filter threats, translate private IPs (NAT), and distribute traffic across backend servers.

## 3. Intuition & Analogy
Imagine an **apartment building and city mail system**:
- **Hub (L1):** A megaphone in the lobby—every announcement is shouted to every apartment simultaneously, and two people shouting at once collide.
- **Switch (L2):** A building mailroom clerk who learns which apartment each resident lives in and places letters directly into their private mailbox.
- **Router (L3):** The city post office sorting hub that reads the street/city ZIP code and sends mail between *different* buildings and neighborhoods.
- **Firewall / L7 Proxy (L4–L7):** Building security checking visitor IDs and inspecting packages before allowing them inside.

## 4. How It Works
```mermaid
flowchart LR
    subgraph CD1["Collision Domain 1"]
        H1["PC 1"] --- Hub["L1 Hub"]
        H2["PC 2"] --- Hub
    end
    subgraph BD1["Broadcast Domain 1 (Subnet A)"]
        Hub --- SW1["L2 Switch"]
        H3["PC 3 (Own Collision Domain)"] --- SW1
        H4["PC 4 (Own Collision Domain)"] --- SW1
    end
    SW1 --- R["L3 Router"]
    subgraph BD2["Broadcast Domain 2 (Subnet B)"]
        R --- SW2["L2 Switch"]
        H5["Server 1"] --- SW2
    end
```

1. **Hub (L1):** Receives a bit on port 1 -> amplifies and repeats it out ports 2, 3, ..., $N$. All ports share **1 collision domain** and **1 broadcast domain**.
2. **Switch (L2):** Reads the source MAC to populate its **MAC address table** (`MAC -> Port`), then looks up the destination MAC:
   - Known unicast -> forwards *only* to that port (each port is its **own collision domain**).
   - Unknown unicast or broadcast (`FF:FF:FF:FF:FF:FF`) -> floods to all ports in the same VLAN (**1 broadcast domain**).
3. **Router (L3):** Terminates Layer 2 broadcasts at its interface. Inspects destination IP, performs **longest prefix match** in its routing table, decrements TTL, and forwards out the next-hop interface. Each router interface defines a separate **broadcast domain** (and separate collision domain).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Collision Domain** | Set of devices whose frames can collide on the wire if transmitted simultaneously. |
| **Broadcast Domain** | Set of devices that receive Layer 2 broadcast frames (`FF:FF:FF:FF:FF:FF`) sent by any member. |
| **Hub** | Obsolete Layer 1 multi-port repeater; half-duplex, shared collision domain. |
| **Switch** | Layer 2 hardware forwarder using CAM/MAC tables; full-duplex, per-port collision domain. |
| **Router** | Layer 3 device that interconnects IP subnets and breaks up broadcast domains. |
| **Gateway** | Broad term for a default L3 exit router, or an L7 protocol/application translator. |
| **Modem** | Modulator-Demodulator converting digital bits to/from analog carrier signals (DSL, Cable DOCSIS). |

## 6. Worked Example / Numerical
**Problem:** Count the **collision domains** and **broadcast domains** in the following topology:
- A **Router** has 2 Ethernet interfaces (`eth0` and `eth1`).
- `eth0` connects to a **24-port Switch** with 10 PCs plugged into 10 ports, and a **4-port Hub** plugged into 1 port (with 3 PCs attached to the hub).
- `eth1` connects directly to **1 Server**.

**Solution:**
1. **Broadcast Domains:**
   Routers separate broadcast domains (one per active routed interface).
   - `eth0` side (the switch, 10 PCs, hub, and 3 hub PCs) = **1 broadcast domain**.
   - `eth1` side (link to Server) = **1 broadcast domain**.
   - **Total Broadcast Domains = 2**.
2. **Collision Domains:**
   Every switch port and router port creates its own collision domain; a hub merges all its attached links into *one* collision domain.
   - `eth1` link (Router <-> Server) = **1 collision domain**.
   - On the switch:
     - Router `eth0` <-> Switch uplink = **1**
     - 10 PCs directly on switch = **10**
     - Switch port <-> Hub + 3 PCs on hub = **1** (all share the hub's collision domain)
   - **Total Collision Domains = $1 + 1 + 10 + 1 = 13$**.

## 7. Advantages, Disadvantages & Trade-Offs
| Device | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Hub (L1)** | Zero configuration; cheap (historically). | Half-duplex only; 100% shared bandwidth; collisions degrade throughput severely under load. |
| **Switch (L2)** | Wire-speed ASIC forwarding; full-duplex; isolates collisions; plug-and-play MAC learning. | Does not stop Layer 2 broadcast storms (ARP/STP loops) unless segmented by VLANs or routers. |
| **Router (L3)** | Stops broadcast storms; connects disparate media (Ethernet to Fiber/WAN); enforces IP ACLs/policies. | Higher cost per port and slightly higher processing latency than pure L2 switching (though L3 switches narrow this gap). |

## 8. Comparison Table
| Device | OSI Layer | Address Used | Breaks Collision Domain? | Breaks Broadcast Domain? | Forwarding Method |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Repeater / Hub** | L1 (Physical) | None | No | No | Electrical/optical bit flooding |
| **Bridge / Switch** | L2 (Data Link) | MAC Address | Yes (per port) | No (unless VLANs + L3) | ASIC MAC table lookup |
| **Router** | L3 (Network) | IP Address | Yes (per port) | Yes (per interface) | Routing table (Longest Prefix Match) |
| **L4 Load Balancer** | L3–L4 | IP + TCP/UDP Port | Yes | Yes | NAT / DSR connection mapping |
| **L7 Proxy / WAF** | L7 (Application) | URL, Host, Headers | Yes | Yes | Terminates TCP/TLS, parses HTTP |

## 9. Real-World Usage
- **Home "Wi-Fi Router":** A consumer home router is actually **4 devices in one plastic box**: a Modem (if built-in), an L3 Router (with NAT + DHCP), an L2 4-port Ethernet Switch, and a Wireless Access Point (AP).
- **Enterprise Campus:** L2 Access Switches connect user desks; L3 Distribution/Core Switches route between VLANs; Edge Firewalls & Routers connect to ISPs.
- **Hubs Today:** Virtually extinct in production—replaced entirely by switches (and only seen in legacy lab setups or passive network taps).

## 10. Common Misconceptions
1. **"A switch breaks up broadcast domains."**
   - *Correction:* By default, all ports on a switch belong to **one broadcast domain** (VLAN 1). Only a **router** (or L3 switch routing between VLANs) separates broadcast domains.
2. **"A Wireless Access Point (AP) is a Layer 3 router."**
   - *Correction:* A pure AP is a **Layer 2 bridge** between 802.11 Wi-Fi frames and 802.3 Ethernet frames.
3. **"A Layer 3 switch is completely different from a router."**
   - *Correction:* An L3 switch performs IP routing just like a router, using custom ASICs for wire-speed LAN/campus routing, whereas traditional WAN routers offer richer WAN interfaces, deep queuing buffers, NAT, and full Internet BGP scale.

## 11. Quick Revision
- **Hub (L1):** Multi-port repeater; 1 collision domain, 1 broadcast domain; obsolete.
- **Switch (L2):** Forwards by MAC; breaks **collision domains** (1 per port), keeps **1 broadcast domain** (per VLAN).
- **Router (L3):** Forwards by IP; breaks both **collision** and **broadcast** domains.
- **Home router** = Router + NAT + Switch + AP (+ sometimes Modem).
- **1-Minute Spoken Interview Answer:** "Network devices are classified by the highest OSI layer they inspect to make forwarding decisions. A Layer 1 hub simply repeats electrical bits to every port, leaving all devices in a single collision domain and a single broadcast domain. A Layer 2 switch learns MAC addresses in hardware to forward frames only to the target port, giving every port its own collision domain while still sharing one broadcast domain. A Layer 3 router inspects IP addresses to forward packets between different networks, breaking up both collision and broadcast domains so broadcasts like ARP don't flood across subnets."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a Hub, a Switch, and a Router?</summary>

- **Concise Answer (2–5 sentences):** A hub (Layer 1) blindly repeats incoming bits to every port, sharing one collision domain. A switch (Layer 2) inspects MAC addresses to forward frames only to the destination port, isolating collision domains. A router (Layer 3) inspects IP addresses to forward packets between different subnets, isolating broadcast domains as well.
- **Go Deeper:** Switches support full-duplex communication (sending and receiving simultaneously without collisions), whereas hubs force half-duplex CSMA/CD.
- **Likely Follow-Up:** *Does a switch ever flood frames to all ports like a hub?* Yes—for broadcast frames, multicast (without IGMP snooping), and unknown unicast MACs not yet in its MAC table.
- **Common Trap:** Saying a switch routes by IP address or stops broadcasts.
</details>

<details>
<summary>2. [Basic] Define "collision domain" and "broadcast domain" and state which devices separate them.</summary>

- **Concise Answer (2–5 sentences):** A collision domain is a network segment where simultaneous transmissions collide on shared media; bridges and switches separate collision domains (one per port). A broadcast domain is the set of devices that receive Layer 2 broadcast frames; routers (and VLANs) separate broadcast domains.
- **Go Deeper:** Every router interface separates *both* a collision domain and a broadcast domain.
- **Likely Follow-Up:** *If you plug 12 PCs into a 12-port switch, how many collision and broadcast domains are there?* 12 collision domains and 1 broadcast domain (assuming a single VLAN).
- **Common Trap:** Answering "12 broadcast domains" for a 12-port switch.
</details>

<details>
<summary>3. [Basic] What is the difference between a Bridge and a Switch?</summary>

- **Concise Answer (2–5 sentences):** Both operate at Layer 2 using MAC address tables to filter and forward frames. Bridges historically had 2–4 ports and forwarded frames in software (CPU), whereas switches have dozens of ports and forward frames at wire speed in hardware ASICs.
- **Go Deeper:** Modern switches are essentially "multi-port hardware bridges" and still use bridge protocols like Spanning Tree Protocol (STP) and Bridge IDs.
- **Likely Follow-Up:** *Why does STP still call switches "bridges" (Root Bridge, BPDU)?* Because STP was standardized when Layer 2 forwarding devices were called bridges.
- **Common Trap:** Thinking bridges operate at Layer 3.
</details>

<details>
<summary>4. [Intermediate] How does a switch build its MAC address table, and what happens if two hosts have the same MAC?</summary>

- **Concise Answer (2–5 sentences):** A switch builds its MAC table dynamically by inspecting the *source* MAC address of every incoming frame and recording `(Source MAC, Ingress Port, VLAN)` with an aging timer (typically 300 seconds). If two ports send frames with the same MAC, the table continuously flaps between ports, causing intermittent packet loss.
- **Go Deeper:** Notice the distinction: switches learn from the **source** MAC and forward based on the **destination** MAC.
- **Likely Follow-Up:** *How do switches prevent MAC spoofing or CAM table overflow attacks?* Using Port Security (limiting max MACs per port) and Dynamic ARP Inspection.
- **Common Trap:** Saying a switch learns MAC addresses from the *destination* MAC field.
</details>

<details>
<summary>5. [Intermediate] Why is a Layer 3 Switch faster than a traditional Router for inter-VLAN routing?</summary>

- **Concise Answer (2–5 sentences):** A Layer 3 switch performs longest-prefix-match IP lookups in dedicated hardware ASICs (TCAM), achieving line-rate forwarding at millions of packets per second. Traditional software-based routers process packets on a general-purpose CPU, which bottlenecks at high LAN speeds.
- **Go Deeper:** Note that modern carrier routers also use custom NPUs/ASICs, so the practical difference today is feature set (NAT, BGP scale, deep buffers, WAN interfaces on routers vs dense high-speed Ethernet ports on L3 switches).
- **Likely Follow-Up:** *Can an L3 switch replace an enterprise Internet border firewall/router?* Usually no—L3 switches typically lack stateful firewalling, NAT, and massive buffers for full BGP tables.
- **Common Trap:** Assuming an L3 switch doesn't decrement IP TTL or rewrite MAC addresses; it performs full L3 routing semantics.
</details>

<details>
<summary>6. [Intermediate] What is a "router-on-a-stick" versus using an L3 switch?</summary>

- **Concise Answer (2–5 sentences):** Router-on-a-stick routes traffic between multiple VLANs over a single physical trunk link to an external router, using logical subinterfaces (`eth0.10`, `eth0.20`). Traffic between VLANs must traverse that single link twice (up and back down), creating a bottleneck that an L3 switch avoids by routing internally on its backplane.
- **Go Deeper:** Router-on-a-stick is useful in small branch offices to save router ports, but scales poorly for high east-west inter-VLAN traffic.
- **Likely Follow-Up:** *What encapsulation is required on the trunk link?* IEEE 802.1Q VLAN tagging.
- **Common Trap:** Forgetting that bandwidth is halved for inter-VLAN flows on a single-arm trunk.
</details>

<details>
<summary>7. [Advanced] Why do modern full-duplex Ethernet switches never experience collisions?</summary>

- **Concise Answer (2–5 sentences):** Twisted-pair and fiber Ethernet links use separate physical wire pairs (or wavelengths) for transmit and receive, and each switch port connects point-to-point to a single NIC. Because transmit and receive paths are physically independent and never shared, CSMA/CD is disabled and simultaneous bidirectional transmission never collides.
- **Go Deeper:** If two hosts try to send to the *same* destination port simultaneously, the switch buffers one frame in its egress queue rather than colliding on the wire.
- **Likely Follow-Up:** *What happens if one side is accidentally forced to half-duplex while the switch is full-duplex (duplex mismatch)?* The half-duplex side sees late collisions and drops frames while the full-duplex side doesn't back off, crippling throughput.
- **Common Trap:** Saying collisions still happen inside the switch fabric; switches queue/buffer contended frames instead of colliding.
</details>

<details>
<summary>8. [Advanced] Compare a Stateful Firewall, a Stateless Packet Filter (ACL), and a Web Application Firewall (WAF).</summary>

- **Concise Answer (2–5 sentences):** A stateless ACL inspects each packet in isolation by IP/port/protocol without tracking connections. A stateful firewall (L3–L4) tracks TCP/UDP connection state tables so return traffic for allowed outbound flows is automatically permitted. A WAF (L7) terminates HTTP/TLS and inspects payloads for SQL injection, XSS, and application-layer abuse.
- **Go Deeper:** Stateless ACLs are fast enough to run in switch ASICs at wire speed, whereas stateful firewalls and WAFs require connection tracking memory and CPU/NPU inspection.
- **Likely Follow-Up:** *Why can't a stateless ACL easily allow outbound web browsing without opening huge port ranges?* Because clients use random ephemeral source ports, so allowing return traffic statelessly would mean allowing all inbound traffic to ports 1024–65535.
- **Common Trap:** Thinking a stateful L4 firewall inspects HTTP URLs or blocks SQL injection.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A network has 3 switches connected in a chain (`SW1 -- SW2 -- SW3`). Each switch has 5 PCs attached. `SW2` is also connected to a Router (`R1`), which connects to `SW4` (with 4 PCs). Count the total collision domains and broadcast domains.
   - **Solution:**
     - **Broadcast Domains:** 2 (one on each side of `R1`).
     - **Collision Domains:**
       - `SW1` PCs (5) + `SW1-SW2` link (1) + `SW2` PCs (5) + `SW2-SW3` link (1) + `SW3` PCs (5) + `SW2-R1` link (1) + `R1-SW4` link (1) + `SW4` PCs (4) = **23 collision domains**.

2. **Problem:** A home user complains that Wi-Fi devices cannot ping wired PCs on the same home router, even though both can reach the Internet. Which device function is misconfigured?
   - **Solution:** Layer 2 bridging / "AP Isolation" (or Guest Wi-Fi VLAN separation) between the Wireless Access Point module and the internal L2 Switch module.

## 14. Further Reading
- [IEEE 802.1D — Media Access Control (MAC) Bridges](https://standards.ieee.org/ieee/802.1D/2202/)
- [Cloudflare — What is a Router vs a Switch?](https://www.cloudflare.com/learning/network-layer/what-is-a-router/)

---
**Navigation:** [Previous: Delays, Throughput, and Bandwidth](./05-delays-throughput-and-bandwidth.md) | [Module Index](./README.md) | Next: —
