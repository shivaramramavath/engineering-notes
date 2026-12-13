# Network Topologies

> **Summary:** Network topology defines the physical cabling layout and logical data-flow structure of interconnected nodes, governing fault tolerance, cabling cost, and routing complexity.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | [Networks and Types](./00-networks-and-types.md) |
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
A **network topology** is the geometric arrangement of nodes (hosts, switches, routers) and links in a network. It is analyzed at two levels:
- **Physical topology:** How cables, fibers, and wireless links are physically wired or positioned.
- **Logical topology:** How data frames actually travel between nodes regardless of physical wiring (e.g., Ethernet wired in a physical star can behave as a logical bus when using a hub, or point-to-point links when using a switch).

The six classic topologies are **Bus**, **Star**, **Ring**, **Mesh** (full and partial), **Tree (Hierarchical)**, and **Hybrid** (such as modern **Leaf-Spine / Clos** fabrics).

## 2. Why It Exists
Choosing a topology directly determines:
1. **Fault tolerance:** Whether a single cable cut or node failure partitions the network.
2. **Cost & cabling complexity:** How many physical links and NIC ports are required as $N$ nodes grow.
3. **Contention & bandwidth:** Whether nodes share a single collision domain or get dedicated point-to-point bandwidth.
4. **Hop count & latency:** How many intermediate hops a packet must traverse between any two endpoints.

## 3. Intuition & Analogy
Consider how cities connect roads:
- **Bus:** One main highway with every house having a driveway onto it—cheap to build, but one accident blocks everyone.
- **Star:** Every house connects to one central roundabout—easy to add a house, but if the roundabout floods, no one can reach anyone else.
- **Ring:** A one-way circular loop—predictable order, but a roadblock breaks the circle unless there is a second reverse lane.
- **Full Mesh:** A direct road from every house to every other house—zero detours and extreme resilience, but impossibly expensive as the neighborhood grows.

## 4. How It Works
```mermaid
flowchart TB
    subgraph Star["Star Topology"]
        S_Hub(("Central Switch"))
        S_A["A"] --- S_Hub
        S_B["B"] --- S_Hub
        S_C["C"] --- S_Hub
        S_D["D"] --- S_Hub
    end
    subgraph Ring["Ring Topology"]
        R_A["A"] --> R_B["B"]
        R_B --> R_C["C"]
        R_C --> R_D["D"]
        R_D --> R_A
    end
    subgraph Mesh["Full Mesh (4 Nodes)"]
        M_A["A"] --- M_B["B"]
        M_A --- M_C["C"]
        M_A --- M_D["D"]
        M_B --- M_C
        M_B --- M_D
        M_C --- M_D
    end
```

- **Bus:** All nodes tap into a single shared backbone cable terminated at both ends to prevent signal reflection. Only one node can transmit at a time without collision.
- **Star:** Every node connects via a dedicated point-to-point link to a central switch or hub. The central switch forwards frames only to the destination port.
- **Ring:** Each node connects to exactly two neighbors, forming a closed loop. Data (often controlled by a circulating token) passes hop-by-hop around the ring.
- **Full Mesh:** Every node has a dedicated link to every other node, giving $N(N-1)/2$ links and $N-1$ ports per node.
- **Tree / Hierarchical:** Multiple star networks connected to a root/core hierarchy (Core -> Distribution -> Access).
- **Leaf-Spine (Clos):** Every leaf switch connects to every spine switch (a bipartite full mesh), guaranteeing predictable 2-hop east-west paths in data centers.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Physical Topology** | Actual spatial layout of cables, hardware ports, and devices. |
| **Logical Topology** | Path that signals or frames take through the network. |
| **Single Point of Failure (SPOF)** | A single component whose failure brings down the entire network or isolates segments. |
| **Full Mesh** | Topology where every pair of $N$ nodes is directly connected, requiring $N(N-1)/2$ links. |
| **Partial Mesh** | Topology where only critical or high-traffic nodes have redundant direct links. |
| **Leaf-Spine (Clos)** | Modern two-tier data center topology where every leaf switch connects to every spine switch. |
| **Collision Domain** | Network segment where simultaneous transmissions collide (e.g., Bus or Hub-based Star). |

## 6. Worked Example / Numerical
**Problem:** You are connecting $N = 10$ core routers. Compare the number of point-to-point links and interfaces per router required for:
1. A **Full Mesh**
2. A **Ring**
3. A **Star** (using 1 central switch/router + 10 edge routers, i.e. 10 radial links)

Also compute how many links are needed if the Full Mesh grows from $N = 10$ to $N = 20$ routers.

**Solution:**
1. **Full Mesh ($N = 10$):**
   $$\text{Links} = \frac{N(N-1)}{2} = \frac{10 \times 9}{2} = 45\,\text{links}$$
   $$\text{Ports per router} = N - 1 = 9\,\text{ports}$$
2. **Ring ($N = 10$):**
   $$\text{Links} = N = 10\,\text{links}, \quad \text{Ports per router} = 2$$
3. **Star ($N = 10$ edge routers to 1 hub):**
   $$\text{Links} = N = 10\,\text{links}, \quad \text{Ports on edge} = 1, \quad \text{Ports on hub} = 10$$
4. **Scaling Full Mesh to $N = 20$:**
   $$\text{Links} = \frac{20 \times 19}{2} = 190\,\text{links}$$
   Doubling the nodes more than quadruples the link count ($O(N^2)$ growth), which is why large networks use **partial mesh** or **leaf-spine** instead of full mesh.

## 7. Advantages, Disadvantages & Trade-Offs
| Topology | Advantages | Disadvantages |
| :--- | :--- | :--- |
| **Bus** | Minimal cabling; easy to add taps. | Backbone break kills entire network; shared collision domain; hard to troubleshoot. |
| **Star** | Easy to add/remove nodes; single cable cut only affects one host. | Central switch is a SPOF (unless stacked/redundant); higher cable length than bus. |
| **Ring** | Equal access fairness (with token passing); no collisions. | Unidirectional ring fails on one cut; adding/removing a node disrupts the loop. |
| **Full Mesh** | Maximum fault tolerance; zero intermediate hops; dedicated bandwidth. | $O(N^2)$ cabling and port explosion; unscalable beyond small core clusters. |
| **Tree / Leaf-Spine** | Scales horizontally; predictable latency; multipath redundancy (ECMP). | Higher cabling cost than simple star; requires loop-prevention or L3 routing. |

## 8. Comparison Table
| Topology | Links for $N$ Nodes | Ports per Node | Fault Tolerance | Cabling Cost | Typical Modern Use |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bus** | 1 shared trunk | 1 | Very Low (trunk SPOF) | Lowest | Legacy 10BASE2/5, CAN bus (cars) |
| **Star** | $N$ (to 1 hub) | 1 (hub needs $N$) | Moderate (link-safe, hub SPOF) | Moderate | Office/Home Ethernet LANs |
| **Ring** | $N$ | 2 | Low (single) / High (dual ring) | Low | SONET/SDH, Metro fiber rings |
| **Full Mesh** | $N(N-1)/2$ | $N-1$ | Highest | Very High ($O(N^2)$) | Small WAN cores, SANs, iBGP |
| **Tree** | $N-1$ (spanning tree) | Variable | Moderate (root SPOF) | Moderate | Campus access/distribution |
| **Leaf-Spine** | $L \times S$ | $S$ (leaf), $L$ (spine) | High (no single spine SPOF) | High | Cloud & AI data centers |

## 9. Real-World Usage
- **Enterprise & Home LANs:** Physical **Star** (every wall jack runs back to a wiring-closet Ethernet switch) arranged in a **Tree** across floors.
- **Cloud Data Centers:** **Leaf-Spine (Clos)** topology replaces traditional 3-tier trees because server-to-server ("east-west") traffic dominates over user-to-server ("north-south") traffic.
- **Carrier Backbones:** **Partial Mesh** and **Dual-Ring** (for automatic <50 ms optical protection switching) connect cities.
- **Automotive / Industrial:** **Bus** topology (CAN bus) remains standard inside vehicles because minimal wiring weight matters.

## 10. Common Misconceptions
1. **"Physical topology and logical topology are always the same."**
   - *Correction:* An Ethernet **hub** wired in a physical star still operates as a **logical bus** (every frame is flooded to all ports, creating one collision domain).
2. **"Wi-Fi has no topology."**
   - *Correction:* Standard infrastructure Wi-Fi is a **logical star** centered on the Access Point (AP), while ad-hoc/mesh Wi-Fi forms a **partial mesh**.
3. **"Full mesh is always the best topology because it is most reliable."**
   - *Correction:* Full mesh is $O(N^2)$ in links and ports, making it physically and financially impossible for 1,000+ nodes.

## 11. Quick Revision
- **Physical topology** = cable layout; **Logical topology** = how frames flow.
- **Bus:** 1 shared cable, cheap, trunk is SPOF, single collision domain.
- **Star:** Nodes connect to a central switch; isolates cable faults, central switch is SPOF.
- **Ring:** Closed loop; $N$ links, 2 ports/node; dual rings survive single cuts.
- **Full Mesh:** $N(N-1)/2$ links; highest reliability, $O(N^2)$ cost.
- **Leaf-Spine:** Data center standard for low, uniform east-west latency and multipath redundancy.
- **1-Minute Spoken Interview Answer:** "Network topology describes both the physical cabling layout and the logical path data takes. Traditional topologies include Bus, Star, Ring, Mesh, and Tree. In modern enterprise LANs, we use a physical Star—where every host connects to a central switch—arranged into a hierarchical Tree across floors, which isolates single cable failures and eliminates shared collision domains. For small WAN cores where reliability is paramount, we use a Mesh, though a Full Mesh scales at $N(N-1)/2$ links and becomes too expensive at scale, so we use a Partial Mesh instead. Finally, modern cloud data centers use a Leaf-Spine Clos topology so that any server can reach any other server in a fixed, low-latency hop count with built-in multipath redundancy."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How many links and ports per node are needed for a full mesh of N nodes?</summary>

- **Concise Answer (2–5 sentences):** A full mesh of $N$ nodes requires $N(N-1)/2$ bidirectional links, and each node needs $N-1$ network interfaces (ports). Because link count grows quadratically ($O(N^2)$), full mesh is only practical for small numbers of core nodes.
- **Go Deeper:** Each of the $N$ nodes connects to the remaining $N-1$ nodes, giving $N(N-1)$ directed connections; dividing by 2 avoids double-counting each bidirectional link.
- **Likely Follow-Up:** *How many links for 6 nodes?* $6 \times 5 / 2 = 15$ links.
- **Common Trap:** Forgetting to divide by 2 and answering $N(N-1)$.
</details>

<details>
<summary>2. [Basic] What is the difference between physical topology and logical topology?</summary>

- **Concise Answer (2–5 sentences):** Physical topology is the actual geometric layout of cables and hardware devices, whereas logical topology is the path data signals or frames follow between nodes. For instance, devices wired in a physical star to a repeater hub share a logical bus because every frame is broadcast to all ports.
- **Go Deeper:** Similarly, Token Ring (IEEE 802.5) was often wired in a physical star to a Multistation Access Unit (MAU) while passing tokens in a logical ring.
- **Likely Follow-Up:** *Does an Ethernet switch change the logical topology compared to a hub?* Yes—a switch creates dedicated point-to-point logical paths per port pair rather than a shared bus.
- **Common Trap:** Assuming star-wired cabling automatically guarantees point-to-point isolation regardless of whether the central box is a hub or a switch.
</details>

<details>
<summary>3. [Basic] Why did Ethernet move from Bus topology to Star topology?</summary>

- **Concise Answer (2–5 sentences):** Bus topology suffered from a single point of failure—a single loose terminator or cut coaxial cable took down the entire network—and all hosts shared one collision domain. Star topology with twisted-pair cabling and switches isolates cable faults to a single host and gives each port dedicated full-duplex bandwidth.
- **Go Deeper:** Troubleshooting a broken coax bus required physically walking the cable with a time-domain reflectometer, whereas a switch port LED immediately identifies a bad drop.
- **Likely Follow-Up:** *What happens if the central switch fails in a star?* All hosts on that switch lose connectivity, which is mitigated in critical environments using redundant switches and dual-homed servers.
- **Common Trap:** Saying Bus topology was abandoned only because of speed; fault isolation and manageability were equally decisive.
</details>

<details>
<summary>4. [Intermediate] How does a Dual-Ring topology survive a cable cut?</summary>

- **Concise Answer (2–5 sentences):** A dual-ring topology uses two counter-rotating rings (primary and secondary). If a cable cut or node failure breaks the primary ring, the adjacent nodes wrap traffic onto the secondary ring, reforming a single continuous loop around the break.
- **Go Deeper:** This self-healing wrapping mechanism is used in SONET/SDH and Resilient Packet Ring (RPR) metro networks, often achieving sub-50 ms recovery.
- **Likely Follow-Up:** *What happens if two separate cables are cut?* The ring splits into two disconnected islands.
- **Common Trap:** Thinking both rings carry independent traffic at 100% capacity during normal operation without reserving capacity for failover.
</details>

<details>
<summary>5. [Intermediate] Why do modern data centers prefer Leaf-Spine over traditional 3-tier Tree topologies?</summary>

- **Concise Answer (2–5 sentences):** Traditional 3-tier trees (Access-Aggregation-Core) optimize for north-south client-to-server traffic and rely on Spanning Tree Protocol (STP), which blocks redundant links to prevent loops. Leaf-Spine uses Layer 3 Equal-Cost Multi-Path (ECMP) routing so all links are active, giving every server pair predictable 2-hop east-west latency.
- **Go Deeper:** In microservice and distributed storage workloads, 70–80% of traffic is east-west (server-to-server). Blocking 50% of uplinks with STP wastes expensive fabric capacity.
- **Likely Follow-Up:** *How many hops between two servers on different leaf switches?* Leaf 1 -> Spine -> Leaf 2 (3 switch hops, 2 fabric links up/down).
- **Common Trap:** Thinking Leaf-Spine uses STP to manage loops; modern Leaf-Spine fabrics run L3 BGP/OSPF with ECMP.
</details>

<details>
<summary>6. [Intermediate] Why is a Partial Mesh preferred over a Full Mesh in WANs?</summary>

- **Concise Answer (2–5 sentences):** A partial mesh places direct links only between high-traffic or critical sites while routing lower-volume pairs through intermediate hops. This provides redundant alternate paths to survive link failures without paying the $O(N^2)$ cost of a full mesh.
- **Go Deeper:** Designing a partial mesh is an optimization problem balancing link cost, maximum hop count (latency SLA), and $k$-connectivity (e.g., ensuring at least 2 disjoint paths between every node pair).
- **Likely Follow-Up:** *What is the minimum connectivity needed to survive any single link failure?* 2-edge connectivity (every node has degree $\ge 2$ with no bridge edges, like a ring or 2-connected mesh).
- **Common Trap:** Assuming a partial mesh has no redundancy; a well-designed partial mesh still guarantees multiple disjoint paths.
</details>

<details>
<summary>7. [Advanced] In a Leaf-Spine fabric with L leaf switches and S spine switches, how does ECMP scale bandwidth?</summary>

- **Concise Answer (2–5 sentences):** Each leaf switch has $S$ uplinks (one to each spine), so its total uplink bandwidth scales linearly with the number of spine switches $S$. ECMP hashes flow 5-tuples across all $S$ equal-cost paths simultaneously, utilizing 100% of fabric capacity without loops.
- **Go Deeper:** Adding another spine switch increases bisection bandwidth without changing the hop count. Note that hash polarization or elephant flows (one massive TCP flow) can still cause uneven link utilization because ECMP hashes per flow, not per packet (to avoid packet reordering).
- **Likely Follow-Up:** *Why not spray packets round-robin across spines?* Per-packet spraying causes out-of-order delivery, triggering spurious TCP duplicate ACKs and fast retransmits.
- **Common Trap:** Assuming ECMP balances bandwidth perfectly per packet; it balances per flow.
</details>

<details>
<summary>8. [Advanced] Why does iBGP traditionally require a full-mesh logical topology among routers in an AS?</summary>

- **Concise Answer (2–5 sentences):** To prevent routing loops, Internal BGP (iBGP) forbids a router from re-advertising routes learned from one iBGP peer to another iBGP peer. Consequently, every iBGP router must peer directly with every other iBGP router in a logical full mesh unless Route Reflectors or Confederations are deployed.
- **Go Deeper:** This is a classic example where the *logical* protocol topology is a full mesh even though the *physical* fiber topology underneath is a partial mesh.
- **Likely Follow-Up:** *How do Route Reflectors solve the $O(N^2)$ iBGP scaling problem?* They turn the logical full mesh into a hub-and-spoke (star) or hierarchical tree of peering sessions.
- **Common Trap:** Confusing physical cabling mesh with logical BGP peering mesh.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A data center deploys a Leaf-Spine topology with 16 leaf switches and 4 spine switches. Every leaf connects to every spine with one 100 Gbps link.
   - (a) How many inter-switch links are in the fabric?
   - (b) What is the total uplink bandwidth per leaf switch?
   - **Solution:**
     - (a) $16 \times 4 = 64$ links.
     - (b) $4 \times 100\,\text{Gbps} = 400\,\text{Gbps}$.

2. **Problem:** A small office has 7 computers. How many links are saved by using a Star topology (with 1 central switch) instead of a Full Mesh?
   - **Solution:** Full Mesh = $7 \times 6 / 2 = 21$ links. Star = $7$ links. Saved = $21 - 7 = 14$ links.

## 14. Further Reading
- [Cisco — Data Center Leaf-Spine Architecture White Paper](https://www.cisco.com/c/en/us/products/collateral/switches/nexus-7000-series-switches/white-paper-c11-737022.html)
- [Cloudflare — What is a Network Topology?](https://www.cloudflare.com/learning/network-layer/what-is-a-network-topology/)

---
**Navigation:** [Previous: Networks and Types](./00-networks-and-types.md) | [Module Index](./README.md) | [Next: OSI vs TCP/IP Models](./02-osi-vs-tcp-ip.md)
