# RIP, OSPF, and BGP

> **Summary:** RIP (Distance Vector, hop count) and OSPF (Link State, bandwidth cost) are Interior Gateway Protocols (IGPs) used inside an Autonomous System, whereas BGP-4 (RFC 4271, Path Vector) is the Exterior Gateway Protocol (EGP) that glues Autonomous Systems together across the global Internet.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Distance Vector vs Link State](./06-distance-vector-vs-link-state.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 30–40 min |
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
Internet routing is divided hierarchically into two scopes:
- **IGPs (Interior Gateway Protocols)** route *inside* a single Autonomous System (AS):
  - **RIPv2 (Routing Information Protocol, RFC 2453):** Distance Vector protocol using hop count (max 15 hops; 16 = unreachable) over UDP port 520.
  - **OSPF (Open Shortest Path First, RFC 2328 / RFC 5340):** Link State protocol using bandwidth-based cost and Dijkstra's SPF over IP Protocol 89, organized into hierarchical **areas** around **Area 0 (backbone)**.
- **EGP (Exterior Gateway Protocol)** routes *between* different Autonomous Systems:
  - **BGP-4 (Border Gateway Protocol, RFC 4271):** Path Vector protocol running over **TCP port 179** that exchanges CIDR prefixes and rich policy attributes (`AS_PATH`, `LOCAL_PREF`, `MED`) between ASes.

## 2. Why It Exists
No single routing protocol works at both LAN/campus and global Internet scales:
- **RIP** was designed for tiny, simple networks where configuration simplicity mattered more than bandwidth metrics.
- **OSPF** was built for large enterprise/ISP internal networks needing fast convergence, VLSM, and bandwidth-aware path selection.
- **BGP-4 (RFC 4271)** was built for the global Internet, where competing ISPs and enterprises need **policy-based routing** (business relationships, transit vs. peering) and loop prevention without revealing internal topologies.

## 3. Intuition & Analogy
- **RIP:** Navigating by counting traffic lights (*"3 lights is better than 4, even if those 3 lights are on a dirt road"*).
- **OSPF:** Navigating inside a city with a live GPS map that weights highways faster than alleys (`Reference Bandwidth / Link Bandwidth`).
- **BGP:** International airline alliances—airlines don't just pick the shortest geographic flight; they route based on commercial agreements, partner hubs (`AS_PATH`), and preferred carriers (`LOCAL_PREF`), never flying through an airport they already visited.

## 4. How It Works

```mermaid
flowchart LR
    subgraph AS100["AS 100 (Enterprise - OSPF Area 0)"]
        R1[Core R1] ---|OSPF Cost 10| R2[Edge R2]
    end
    subgraph AS200["AS 200 (ISP A)"]
        R3[ISP Edge R3]
    end
    subgraph AS300["AS 300 (ISP B)"]
        R4[ISP Edge R4]
    end
    R2 <-->|"eBGP (TCP 179)<br/>AS_PATH: 200 300"| R3
    R3 <-->|"eBGP (TCP 179)"| R4
```

### Protocol Mechanics
- **RIPv2:** Broadcasts/multicasts (`224.0.0.9`) routing table every 30s; invalidates route after 180s; supports CIDR/VLSM (unlike classful RIPv1).
- **OSPF:** Uses multicast `224.0.0.5` (AllSPFRouters) and `224.0.0.6` (AllDRouters) directly over IP (`Protocol 89`). Elects a **DR/BDR** (Designated / Backup Designated Router) on multi-access Ethernet segments to avoid $O(N^2)$ neighbor adjacencies. All non-backbone areas must connect to **Area 0**.
- **BGP-4 (RFC 4271):**
  - **eBGP** (between different ASes, AD `20`, TTL defaults to `1`); **iBGP** (inside the same AS, AD `200`, requires full mesh or Route Reflectors because iBGP won't re-advertise iBGP-learned routes to another iBGP peer).
  - **BGP Best-Path Selection (simplified top criteria):** Highest `Weight` (vendor) -> Highest `LOCAL_PREF` -> Locally originated -> Shortest `AS_PATH` -> Lowest `Origin` -> Lowest `MED` -> eBGP over iBGP -> Lowest IGP metric to next hop.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Autonomous System (AS)** | Collection of IP prefixes under a single administrative domain, identified by an **ASN** (16-bit or 32-bit). |
| **IGP vs. EGP** | Interior (intra-AS: RIP, OSPF, IS-IS) vs. Exterior (inter-AS: BGP-4). |
| **OSPF Area 0** | Mandatory backbone area to which all other OSPF areas connect. |
| **DR / BDR** | Designated / Backup Designated Router elected on broadcast networks to reduce OSPF LSA flooding from $O(N^2)$ to $O(N)$. |
| **eBGP vs. iBGP** | External BGP (between different ASes) vs. Internal BGP (within the same AS). |
| **`AS_PATH`** | Well-known mandatory BGP attribute listing ASNs traversed; used for loop detection and path length comparison. |
| **`LOCAL_PREF`** | BGP attribute (higher wins) shared within an AS to choose the preferred exit router for outbound traffic. |
| **`MED` (Multi-Exit Discriminator)** | Optional BGP attribute (lower wins) hinting to a neighboring AS which entry point to prefer. |

## 6. Worked Example / Numerical

### OSPF Cost Calculation
OSPF computes interface cost as:
$$\text{Cost} = \max\left(1, \left\lfloor \frac{\text{Reference Bandwidth}}{\text{Interface Bandwidth}} \right\rfloor\right)$$
With the classic default reference bandwidth of **100 Mbps** ($10^8$ bps):
- **10 Mbps Ethernet:** $100 / 10 = \mathbf{10}$
- **100 Mbps FastEthernet:** $100 / 100 = \mathbf{1}$
- **1 Gbps GigabitEthernet:** $100 / 1000 = 0.1 \implies \mathbf{1}$ *(Problem! 1G and 10G both get cost 1!)*
- **Fix:** Raise reference bandwidth (e.g., to **100 Gbps** = `100,000` Mbps), giving 100M = `1000`, 1G = `100`, 10G = `10`, 100G = `1`.

### BGP Path Selection Example
Router R1 in `AS 100` learns `203.0.113.0/24` from two peers:
- **Peer A:** `LOCAL_PREF = 100`, `AS_PATH = 200 400` (length 2), `MED = 10`
- **Peer B:** `LOCAL_PREF = 150`, `AS_PATH = 300 500 400` (length 3), `MED = 50`

**Which path wins?** **Peer B** wins immediately at `LOCAL_PREF` (`150 > 100`), even though Peer A has a shorter `AS_PATH` and lower `MED`!

## 7. Advantages, Disadvantages & Trade-Offs
- **RIP:** Trivial to set up, but 15-hop limit, slow convergence, and hop-count blindness make it unsuitable for modern enterprise/ISP cores.
- **OSPF:** Fast convergence, bandwidth-aware, vendor-neutral (open standard), but complex multi-area rules and CPU/RAM cost for SPF.
- **BGP:** Scales to ~950k+ global IPv4 routes and gives full policy control, but converges much slower than IGPs and is vulnerable to route leaks/hijacks without RPKI/IRR filtering.

## 8. Comparison Table
| Feature | RIPv2 | OSPF | BGP-4 (RFC 4271) |
| :--- | :--- | :--- | :--- |
| **Scope** | IGP (intra-AS) | IGP (intra-AS) | EGP (inter-AS) |
| **Type** | Distance Vector | Link State | Path Vector |
| **Algorithm** | Bellman-Ford | Dijkstra's SPF | Policy-based best-path |
| **Transport / Protocol** | UDP Port 520 | IP Protocol 89 | TCP Port 179 |
| **Metric** | Hop count (max 15) | Bandwidth-based Cost | Attributes (`LOCAL_PREF`, `AS_PATH`, `MED`, etc.) |
| **Default AD** | 120 | 110 | eBGP: 20 / iBGP: 200 |
| **Convergence** | Slow (minutes) | Fast (seconds) | Slow (seconds to minutes) |

## 9. Real-World Usage
- **Global Internet Backbone:** Every ISP, CDN, and cloud provider runs **BGP-4 (RFC 4271)** to exchange reachability at Internet Exchange Points (IXPs).
- **Cloud Hybrid Networking:** AWS Direct Connect and Azure ExpressRoute use **eBGP** to exchange VPC/VNet prefixes with on-premises routers.
- **Data Centers & Campuses:** Use **OSPF** (or IS-IS, or eBGP in large CLOS fabrics) internally for sub-second failover.

## 10. Common Misconceptions
- **"BGP always picks the path with the shortest `AS_PATH`."** False—`LOCAL_PREF` (and vendor `Weight`) are evaluated *before* `AS_PATH`.
- **"BGP uses UDP or runs directly over IP."** False—BGP runs over **TCP port 179** so it inherits reliable, ordered delivery of massive routing tables without reinventing ACKs.
- **"OSPF uses TCP or UDP."** False—OSPF encapsulates directly in IP (**Protocol 89**) and implements its own LSA acknowledgments.

## 11. Quick Revision
- **RIPv2** (UDP 520, AD 120): Distance Vector, hop count (max 15), slow convergence.
- **OSPF** (IP Protocol 89, AD 110): Link State (SPF), bandwidth cost, hierarchical areas connecting to Area 0, DR/BDR on broadcast links.
- **BGP-4 (RFC 4271)** (TCP 179, eBGP AD 20 / iBGP AD 200): Path Vector, policy-driven (`LOCAL_PREF` -> `AS_PATH` -> `MED`), `AS_PATH` loop prevention.
- Always adjust OSPF reference bandwidth above 100 Mbps so 1G/10G/100G links have distinct costs.
- iBGP split-horizon rule requires full-mesh iBGP or Route Reflectors.
- **1-Minute Spoken Interview Answer:** "RIP, OSPF, and BGP serve different scales. RIP is a legacy Distance Vector IGP using hop count (max 15) over UDP 520. OSPF is a Link State IGP over IP Protocol 89 that uses Dijkstra's SPF and bandwidth-based costs across hierarchical areas anchored to Area 0, giving fast convergence inside an organization. BGP-4, defined in RFC 4271, is the Path Vector EGP over TCP port 179 that connects Autonomous Systems on the global Internet, choosing routes via business policies like `LOCAL_PREF` and `AS_PATH` while using `AS_PATH` to prevent inter-AS loops."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why does BGP run over TCP (port 179) while OSPF runs directly over IP (protocol 89)?</summary>

- **Concise Answer (2–5 sentences):** BGP exchanges hundreds of thousands of prefixes across multi-hop/inter-AS links, so using TCP gives it reliable, ordered, flow-controlled delivery for free. OSPF operates strictly between adjacent neighbors within a single AS, where lightweight, low-overhead control directly over IP Protocol 89 (with its own simple LSA ACKs) enables faster convergence.
- **Go Deeper:** Because BGP uses TCP, it can also peer across multiple hops (`ebgp-multihop`) or use TCP MD5/TCP-AO for neighbor authentication.
- **Likely Follow-Up:** *Does RIP use TCP or UDP?* RIP uses **UDP port 520** and relies on periodic 30-second broadcasts to recover from lost updates.
- **Common Trap:** Saying BGP uses UDP or runs directly over IP.
</details>

<details>
<summary>2. [Basic] Why is RIP limited to 15 hops?</summary>

- **Concise Answer (2–5 sentences):** RIP defines metric `16` as infinity (unreachable) to cap the duration of count-to-infinity loops. While `16` bounds convergence time, it restricts RIP networks to a maximum diameter of 15 router hops.
- **Go Deeper:** Increasing the limit to 255 would allow larger networks, but count-to-infinity loops would take 16x longer to resolve.
- **Likely Follow-Up:** *What is the main difference between RIPv1 and RIPv2?* RIPv1 is classful (no subnet mask in updates, uses broadcast), whereas RIPv2 is classless (supports VLSM/CIDR, uses multicast `224.0.0.9`, and supports authentication).
- **Common Trap:** Saying 15 hops is a hardware limit of IPv4 TTL.
</details>

<details>
<summary>3. [Intermediate] Why must all OSPF non-backbone areas connect to Area 0?</summary>

- **Concise Answer (2–5 sentences):** OSPF enforces a hub-and-spoke area hierarchy around **Area 0 (backbone)** to prevent inter-area routing loops. Area Border Routers (ABRs) advertise summary routes only into and out of Area 0, ensuring inter-area traffic follows a predictable loop-free path (`Area X -> Area 0 -> Area Y`).
- **Go Deeper:** If Area 1 and Area 2 exchanged routes directly without Area 0, inter-area routing becomes a Distance Vector problem at the area level, risking loops.
- **Likely Follow-Up:** *What if a physical link to Area 0 is temporarily unavailable for an area?* You can bridge it logically using an **OSPF Virtual Link** through a transit area (temporary workaround).
- **Common Trap:** Thinking Area 0 is just a naming convention with no loop-prevention role.
</details>

<details>
<summary>4. [Intermediate] What is the role of OSPF DR and BDR on an Ethernet segment?</summary>

- **Concise Answer (2–5 sentences):** On a broadcast segment with $N$ routers, full-mesh adjacencies would require $N(N-1)/2$ relationships and massive duplicate LSA flooding. Electing a **Designated Router (DR)** and **Backup DR (BDR)** reduces adjacencies to $O(N)$—every router peers only with the DR and BDR.
- **Go Deeper:** Non-DR routers (`DROTHER`) send updates to `224.0.0.6` (AllDRouters), and the DR floods them to `224.0.0.5` (AllSPFRouters).
- **Likely Follow-Up:** *Is DR/BDR election needed on a point-to-point serial or `/31` link?* No—there are only 2 routers, so point-to-point links skip DR/BDR election for faster adjacency.
- **Common Trap:** Thinking the DR is a data-plane gateway—data packets still go directly between routers on the LAN; the DR only coordinates *control-plane* LSAs.
</details>

<details>
<summary>5. [Intermediate] Explain the difference between `LOCAL_PREF` and `MED` in BGP.</summary>

- **Concise Answer (2–5 sentences):** **`LOCAL_PREF`** is shared only internally (iBGP) to tell your own AS which exit router to prefer for **outbound** traffic (higher wins). **`MED`** (Multi-Exit Discriminator) is sent externally (eBGP) to a neighboring AS as a hint for which entry link to prefer for **inbound** traffic (lower wins).
- **Go Deeper:** `LOCAL_PREF` is evaluated near the top of BGP best-path selection and is authoritative inside your AS, whereas `MED` is evaluated much later and neighboring ASes may ignore it.
- **Likely Follow-Up:** *How can you influence inbound traffic when a neighbor ignores MED?* By using **AS_PATH prepending** (adding your own ASN multiple times to make a path look longer).
- **Common Trap:** Mixing up "higher wins" (`LOCAL_PREF`) and "lower wins" (`MED`).
</details>

<details>
<summary>6. [Intermediate] Why does iBGP require a full mesh (or Route Reflectors), and why doesn't eBGP?</summary>

- **Concise Answer (2–5 sentences):** Because iBGP peers share the same ASN, `AS_PATH` cannot detect loops *inside* an AS. To prevent internal loops, iBGP enforces a split-horizon rule: a router **never re-advertises iBGP-learned routes to another iBGP peer**. Consequently, every iBGP router must peer with every other iBGP router (full mesh), unless Route Reflectors or Confederations are used.
- **Go Deeper:** In a 100-router AS, full mesh requires $100 \times 99 / 2 = 4,950$ sessions; Route Reflectors reduce this dramatically.
- **Likely Follow-Up:** *Does iBGP change the `AS_PATH` or `NEXT_HOP` attribute by default?* No—iBGP leaves `AS_PATH` and `NEXT_HOP` unchanged (often requiring `next-hop-self` on edge routers).
- **Common Trap:** Thinking iBGP behaves just like OSPF/RIP when propagating routes inside an AS.
</details>

<details>
<summary>7. [Advanced] What is BGP hijacking / route leaking, and how does RPKI help mitigate it?</summary>

- **Concise Answer (2–5 sentences):** Because classic BGP-4 (RFC 4271) operates on trust, an AS can accidentally or maliciously announce a prefix it doesn't own (hijack) or re-advertise provider routes to peers (route leak), diverting global traffic. **RPKI (Resource Public Key Infrastructure)** lets prefix owners cryptographically sign **Route Origin Authorizations (ROAs)** binding a prefix to its legitimate origin ASN so peers can drop invalid announcements.
- **Go Deeper:** RPKI Route Origin Validation (ROV) verifies the *origin* AS, while **BGPsec** (still slowly adopted) aims to cryptographically sign the entire `AS_PATH`.
- **Likely Follow-Up:** *Why do more-specific hijacks (e.g., announcing `/24` when the owner announces `/22`) succeed so easily?* Because of Longest Prefix Match—every router globally prefers `/24` over `/22`.
- **Common Trap:** Thinking BGP-4 has built-in cryptographic verification of prefix ownership.
</details>

<details>
<summary>8. [Advanced] Why do modern massive data centers (CLOS/leaf-spine fabrics) often run eBGP instead of OSPF?</summary>

- **Concise Answer (2–5 sentences):** In large leaf-spine fabrics with hundreds of switches, OSPF's LSA flooding and SPF recalculation can create blast-radius issues during link flaps, whereas eBGP offers strict fault isolation, predictable hop-by-hop ECMP, simple policy filtering, and zero dependence on an underlying IGP.
- **Go Deeper:** This pattern (RFC 7938) assigns unique private ASNs to spines/leaves and uses eBGP with `BFD` for sub-second failover.
- **Likely Follow-Up:** *Is OSPF still used in enterprise campuses?* Yes—for typical enterprise campuses, OSPF remains simpler to operate than per-switch ASN management.
- **Common Trap:** Assuming BGP is *only* used on the public Internet.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** OSPF has a reference bandwidth of `1000 Mbps`. Calculate the OSPF cost of a `100 Mbps` link, a `1 Gbps` link, and a `10 Gbps` link.
   - **Solution:**
     - `100 Mbps`: $1000 / 100 = \mathbf{10}$
     - `1 Gbps`: $1000 / 1000 = \mathbf{1}$
     - `10 Gbps`: $\max(1, \lfloor 1000 / 10000 \rfloor) = \mathbf{1}$ (need `10,000+` reference bandwidth to distinguish 1G vs 10G!).

2. **Problem:** A BGP router in `AS 65001` receives an update with `AS_PATH = 65002 65001 65003`. What does it do?
   - **Solution:** It sees its own ASN (`65001`) in `AS_PATH` and **immediately drops/rejects** the route to prevent an inter-AS routing loop.

## 14. Further Reading
- [RFC 4271: A Border Gateway Protocol 4 (BGP-4)](https://datatracker.ietf.org/doc/html/rfc4271)
- [RFC 2328: OSPF Version 2](https://datatracker.ietf.org/doc/html/rfc2328)
- [RFC 2453: RIP Version 2](https://datatracker.ietf.org/doc/html/rfc2453)

---
**Navigation:** [Previous: Distance Vector vs Link State](./06-distance-vector-vs-link-state.md) | [Module Index](./README.md) | [Next: IPv6](./08-ipv6.md)
