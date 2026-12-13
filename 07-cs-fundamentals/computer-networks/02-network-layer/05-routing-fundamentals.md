# Routing Fundamentals

> **Summary:** Routing is the network-layer process of selecting paths across interconnected networks using routing tables (control plane) and forwarding packets hop-by-hop via Longest Prefix Match (data plane).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [IPv4 Addressing and CIDR](./00-ipv4-addressing-and-cidr.md), [IP Header and Fragmentation](./03-ip-header-and-fragmentation.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
**Routing** is the Layer 3 mechanism by which routers learn network reachability and choose paths between subnets. It consists of two distinct functions:
- **Control Plane (Routing):** Building and maintaining the Routing Information Base (**RIB**) via connected interfaces, static routes, or dynamic routing protocols (OSPF, BGP, RIP).
- **Data Plane (Forwarding):** Looking up each incoming packet's destination IP in the Forwarding Information Base (**FIB**) using **Longest Prefix Match (LPM)** and switching it to the outgoing interface/next hop.

## 2. Why It Exists
Layer 2 switches only forward frames within a single broadcast domain using flat MAC addresses—this cannot scale to billions of hosts or isolate broadcast storms. Routers connect distinct IP subnets, contain broadcasts at Layer 3 boundaries, and adapt automatically when links fail.

## 3. Intuition & Analogy
Think of **city highway signs vs. driving a car**:
- **Control Plane (Routing):** Highway engineers surveying roads, updating maps, and posting directional signs (*"Airport -> Exit 12"*).
- **Data Plane (Forwarding):** A driver arriving at an intersection, glancing at the most specific sign (*"Terminal B"* beats *"Airport"* beats *"All Other Destinations"*), and turning onto the exit ramp.

## 4. How It Works

```mermaid
flowchart TD
    Pkt["Incoming Packet<br/>Dst IP: 10.20.1.55"] --> Dec["Check & Decrement TTL<br/>(If 0 -> Drop + ICMP Type 11)"]
    Dec --> LPM{"FIB Lookup:<br/>Longest Prefix Match"}
    LPM -->|"10.20.1.0/24 -> eth1"| Rewrite["Rewrite L2 Header<br/>(New Src/Dst MAC via ARP)<br/>Recompute IPv4 Checksum"]
    Rewrite --> Out["Transmit out eth1"]
    LPM -->|"No match (no 0.0.0.0/0)"| Drop["Drop + ICMP Net Unreachable"]
```

### Route Selection Tie-Breakers (RIB -> FIB)
When multiple sources advertise the **exact same prefix** (e.g., `10.1.0.0/16` learned via both OSPF and Static):
1. **Longest Prefix Match (LPM)** always wins first across *different* prefix lengths (`/24` beats `/16`).
2. **Administrative Distance (AD):** If prefix lengths are equal, the router trusts the source with the **lowest AD**:
   - Connected Interface: `0`
   - Static Route: `1`
   - eBGP: `20`
   - OSPF: `110`
   - RIP: `120`
   - iBGP: `200`
3. **Metric:** If learned from the *same* protocol (same AD), the **lowest metric** (e.g., OSPF cost, RIP hop count) wins. Equal-cost routes enable **ECMP**.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **RIB (Routing Information Base)** | Control-plane routing table holding all learned routes from all protocols. |
| **FIB (Forwarding Information Base)** | Optimized data-plane lookup table derived from best RIB routes (often in hardware TCAM). |
| **Longest Prefix Match (LPM)** | Rule selecting the matching route with the most network bits (`/n`). |
| **Administrative Distance (AD)** | Trustworthiness rank (`0–255`, lower is preferred) used to pick between different routing sources for the same prefix. |
| **Metric** | Protocol-specific path cost (hops, bandwidth cost, delay) used to compare routes within the *same* protocol. |
| **Default Route (`0.0.0.0/0`)** | Catch-all route used when no more-specific prefix matches. |
| **Next Hop** | The IP address of the adjacent router (or directly connected interface) to which the packet is forwarded. |
| **ECMP (Equal-Cost Multi-Path)** | Load-balancing traffic across multiple best paths with identical AD and metric. |

## 6. Worked Example / Numerical
A router's RIB/FIB contains these entries:
1. `0.0.0.0/0` via `192.0.2.1` (Static, AD 1)
2. `10.0.0.0/8` via `10.0.0.2` (BGP, AD 20)
3. `10.50.0.0/16` via `10.0.0.6` (OSPF, AD 110, Metric 20)
4. `10.50.12.0/24` via `10.0.0.10` (OSPF, AD 110, Metric 50)
5. `10.50.12.0/24` via `10.0.0.14` (RIP, AD 120, Metric 1)

**Where is a packet to `10.50.12.99` forwarded?**
- Step 1 (**LPM across prefixes**): `10.50.12.99` matches `/0`, `/8`, `/16`, and `/24`. Longest prefix is `/24`, so entries 4 and 5 are candidates. (Notice AD 1 on `0.0.0.0/0` does **not** beat `/24` because LPM happens before AD!)
- Step 2 (**AD for identical `/24` prefix**): Entry 4 (OSPF, AD `110`) beats Entry 5 (RIP, AD `120`).
- **Result:** Forwarded to next hop **`10.0.0.10`**.

## 7. Advantages, Disadvantages & Trade-Offs
- **Static Routing:**
  - *Pros:* Zero CPU/bandwidth overhead, predictable, simple for small topologies or default routes.
  - *Cons:* No automatic failover unless paired with health checks (e.g., IP SLA); manual scaling pain.
- **Dynamic Routing:**
  - *Pros:* Automatic topology discovery, failover/reconvergence, scalable to thousands of prefixes.
  - *Cons:* Control-plane CPU/memory and bandwidth overhead; misconfigurations can propagate loops or blackholes.

## 8. Comparison Table
| Aspect | Static Routing | Dynamic Routing |
| :--- | :--- | :--- |
| **Configuration** | Manual per router | Automated via protocol (OSPF/BGP/RIP) |
| **Failover** | Manual (unless tracked) | Automatic reconvergence |
| **Overhead** | Zero control-plane traffic | Periodic hellos/updates & SPF/BGP computation |
| **Scalability** | Small networks / stub sites | Large enterprises, ISPs, data centers |
| **Security** | No protocol neighbor spoofing | Requires neighbor authentication (MD5/HMAC/TCP-AO) |

## 9. Real-World Usage
- **Stub / Home Networks:** A single static default route (`0.0.0.0/0`) pointing to the ISP gateway.
- **Enterprise & Cloud:** Dynamic routing inside the campus/DC (OSPF or eBGP) plus BGP at the WAN/cloud edge (AWS Direct Connect / Transit Gateway).
- **Host Routing Table:** Every Linux/Windows/macOS machine has a local FIB (`ip route` / `route print`) with loopback, connected subnet, and default gateway routes.

## 10. Common Misconceptions
- **"Lower Administrative Distance beats a longer prefix."** False—**LPM always wins first.** A static route (`AD=1`) for `0.0.0.0/0` will never beat an OSPF route (`AD=110`) for `10.50.12.0/24`. AD only breaks ties for the **exact same prefix**.
- **"Routers change the source and destination IP addresses at every hop."** False—unless NAT is configured, **IP addresses stay identical end-to-end**; only the **Layer 2 MAC addresses** (and IP TTL/checksum) change at every hop.

## 11. Quick Revision
- Control plane builds the **RIB**; data plane forwards packets using the **FIB**.
- Tie-breaking order: **1. Longest Prefix Match** -> **2. Lowest Administrative Distance** -> **3. Lowest Metric**.
- Standard ADs: Connected (`0`), Static (`1`), eBGP (`20`), OSPF (`110`), RIP (`120`), iBGP (`200`).
- At each hop, a router decrements TTL, rewrites L2 src/dst MACs, and recomputes the IPv4 header checksum; src/dst IPs remain unchanged (absent NAT).
- Asymmetric routing means forward and return traffic take different paths (valid at L3, but can break stateful firewalls).
- **1-Minute Spoken Interview Answer:** "Routing separates the control plane—building the RIB via static routes or dynamic protocols like OSPF and BGP—from the data plane, which forwards packets at line rate using the FIB. For each packet, a router performs Longest Prefix Match to pick the most specific matching route; if multiple sources advertise the exact same prefix, it picks the lowest Administrative Distance, then the lowest protocol metric. At each hop, the IP addresses stay unchanged end-to-end while TTL is decremented and Layer 2 MAC headers are rewritten."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What happens to Layer 2 and Layer 3 headers as a packet crosses a router?</summary>

- **Concise Answer (2–5 sentences):** At Layer 3, the source and destination IP addresses remain unchanged (unless NAT is performed), while `TTL` is decremented by 1 and the IPv4 header checksum is recomputed. At Layer 2, the router strips the incoming Ethernet header and builds a brand-new Layer 2 header with its outgoing interface's MAC as the source MAC and the next hop's MAC (resolved via ARP/NDP) as the destination MAC.
- **Go Deeper:** This is why MAC addresses only have local Layer 2 significance, whereas IP addresses have end-to-end Layer 3 significance.
- **Likely Follow-Up:** *What if the destination IP is on a directly connected subnet?* Then the next-hop MAC is the final destination host's MAC, not another router's MAC.
- **Common Trap:** Saying the router replaces the source IP with its own IP.
</details>

<details>
<summary>2. [Basic] What is the difference between Administrative Distance (AD) and a Routing Metric?</summary>

- **Concise Answer (2–5 sentences):** **Administrative Distance** ranks the trustworthiness of *different* routing sources (e.g., Static `1` vs. OSPF `110` vs. RIP `120`) when they advertise the exact same prefix. A **Metric** compares paths learned within the *same* routing protocol (e.g., OSPF cost `10` vs. `20`). Lower values are preferred in both cases.
- **Go Deeper:** You cannot meaningfully compare a RIP metric (2 hops) to an OSPF metric (cost 100), which is why AD exists to choose the protocol first.
- **Likely Follow-Up:** *Does AD apply across different prefix lengths like `/24` vs `/16`?* No—Longest Prefix Match always takes precedence over AD.
- **Common Trap:** Mixing up AD and Metric or thinking higher AD is better.
</details>

<details>
<summary>3. [Basic] What is a default route (`0.0.0.0/0`), and when is it used?</summary>

- **Concise Answer (2–5 sentences):** `0.0.0.0/0` (or `::/0` in IPv6) matches every possible IP address with a prefix length of 0. Because Longest Prefix Match prefers any more-specific route first, the default route acts as the "gateway of last resort" when no specific entry matches the destination IP.
- **Go Deeper:** Core Internet routers in the **Default-Free Zone (DFZ)** do *not* carry a default route—they carry the full global BGP table (~950k+ IPv4 prefixes) and drop unroutable destinations.
- **Likely Follow-Up:** *What happens if a router has no match AND no default route?* It drops the packet and sends an ICMP *Network Unreachable* (Type 3 Code 0) message back to the source.
- **Common Trap:** Thinking `0.0.0.0/0` overrides other routes if it has a low Administrative Distance.
</details>

<details>
<summary>4. [Intermediate] Explain the difference between the RIB and the FIB.</summary>

- **Concise Answer (2–5 sentences):** The **RIB** (Routing Information Base) is the control-plane database storing all routes learned from connected interfaces, static configs, and dynamic protocols. The router selects the best route per prefix from the RIB and compiles them into the **FIB** (Forwarding Information Base), which is optimized for fast data-plane packet lookup (often in hardware TCAM).
- **Go Deeper:** In modern routers, the RIB lives in main CPU RAM while the FIB is pushed to line-card ASICs so packet forwarding never touches the control-plane CPU.
- **Likely Follow-Up:** *What happens if the control plane crashes briefly while the FIB remains intact?* With **Non-Stop Forwarding (NSF) / Graceful Restart**, the data plane keeps forwarding packets using the existing FIB while the control plane restarts.
- **Common Trap:** Treating "routing table" and "forwarding table" as identical data structures.
</details>

<details>
<summary>5. [Intermediate] What is asymmetric routing, and why can it break stateful firewalls?</summary>

- **Concise Answer (2–5 sentences):** Asymmetric routing occurs when packets from A to B travel over Path 1, while return packets from B to A travel over Path 2. Normal stateless routers handle this fine, but a **stateful firewall** sitting only on Path 1 sees the outbound `SYN` and never sees the `SYN-ACK` (or sees `ACK` packets for an unknown flow) and drops the connection.
- **Go Deeper:** On the public Internet, asymmetric routing is the norm due to differing ISP BGP policies ("hot-potato routing").
- **Likely Follow-Up:** *How do enterprises handle firewalls with redundant paths?* By synchronizing connection state between HA firewall pairs or ensuring symmetric routing via BGP/OSPF metrics.
- **Common Trap:** Thinking asymmetric routing is a bug—it is normal at Layer 3 unless stateful middleboxes are in the path.
</details>

<details>
<summary>6. [Intermediate] What is a routing loop, and how does IP mitigate its damage?</summary>

- **Concise Answer (2–5 sentences):** A routing loop occurs when Router A thinks the best path to X is via Router B, and Router B thinks the best path to X is via Router A, causing packets to bounce back and forth indefinitely. IP prevents permanent congestion by decrementing `TTL` at every hop and dropping the packet once `TTL = 0`.
- **Go Deeper:** Loops commonly occur temporarily during slow distance-vector convergence or due to misconfigured static routes.
- **Likely Follow-Up:** *How do dynamic routing protocols prevent loops from forming in the first place?* Distance vector uses split horizon / poison reverse; link-state computes loop-free SPF trees from a synchronized LSDB; BGP checks its own ASN in `AS_PATH`.
- **Common Trap:** Thinking `TTL` prevents routing loops from *occurring*—TTL only stops packets from looping *forever* once a loop exists.
</details>

<details>
<summary>7. [Advanced] What is Equal-Cost Multi-Path (ECMP) routing, and how does it avoid TCP packet reordering?</summary>

- **Concise Answer (2–5 sentences):** ECMP installs multiple next hops with identical AD and metric into the FIB to share load across parallel links. To prevent out-of-order TCP delivery, routers use **per-flow hashing** (hashing the 5-tuple: Src IP, Dst IP, Protocol, Src Port, Dst Port) rather than per-packet round-robin, keeping all packets of a given TCP flow on the same physical path.
- **Go Deeper:** Per-packet load balancing would cause severe out-of-order arrivals across links with slightly different latencies, triggering false TCP duplicate ACKs and fast retransmits.
- **Likely Follow-Up:** *What is a limitation of 5-tuple ECMP?* "Elephant flows" (one huge backup transfer) still saturate only a single link because all its packets hash to the same bucket.
- **Common Trap:** Assuming ECMP alternates packets 1, 2, 3, 4 round-robin across links.
</details>

<details>
<summary>8. [Advanced] What is a "blackhole" or Null0 route, and why would an engineer intentionally configure one?</summary>

- **Concise Answer (2–5 sentences):** A Null0 (blackhole) route silently discards matching packets without sending ICMP Unreachable replies. Engineers intentionally configure `Null0` routes for **aggregated summary prefixes** (to drop traffic for unused sub-blocks instead of looping it back to a default route) and for **Remotely Triggered Black Hole (RTBH)** DDoS mitigation.
- **Go Deeper:** Without a `Null0` summary route on an ABR, a packet for an unused IP inside `10.1.0.0/20` might match a default route back to the core, which sends it back to the ABR—creating a loop until TTL expires.
- **Likely Follow-Up:** *Does a Null0 route generate an ICMP Unreachable?* Usually no (unlike `reject`/`unreachable` routes), which prevents ICMP amplification during DDoS filtering.
- **Common Trap:** Thinking `Null0` is only a misconfiguration.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** A router has these routes: `0.0.0.0/0` (Static, AD 1), `192.168.0.0/16` (BGP, AD 20), `192.168.4.0/24` (OSPF, AD 110), and `192.168.4.0/24` (Connected, AD 0). Which route is chosen for `192.168.4.55`?
   - **Solution:** LPM narrows to `/24`. Between OSPF (AD 110) and Connected (AD 0), **Connected (`AD = 0`)** wins.

2. **Problem:** Host A (`10.1.1.10`) sends a packet to Host B (`10.2.2.20`) through Router R1. At the moment the packet leaves R1 toward Host B, what are the Source IP, Destination IP, Source MAC, and Destination MAC?
   - **Solution:** `Src IP = 10.1.1.10`, `Dst IP = 10.2.2.20` (unchanged); `Src MAC = R1's outgoing interface MAC`, `Dst MAC = Host B's MAC` (if B is directly connected to R1, otherwise next-hop router's MAC).

## 14. Further Reading
- [RFC 1812: Requirements for IP Version 4 Routers](https://datatracker.ietf.org/doc/html/rfc1812)
- [Cloudflare Learning: What is Routing?](https://www.cloudflare.com/learning/network-layer/what-is-routing/)

---
**Navigation:** [Previous: ICMP, Ping, and Traceroute](./04-icmp-ping-and-traceroute.md) | [Module Index](./README.md) | [Next: Distance Vector vs Link State](./06-distance-vector-vs-link-state.md)
