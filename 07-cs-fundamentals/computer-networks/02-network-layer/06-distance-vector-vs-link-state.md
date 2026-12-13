# Distance Vector vs Link State

> **Summary:** Distance Vector routing shares reachability vectors with immediate neighbors (Bellman-Ford), whereas Link State routing floods topology updates to all routers so each independently computes shortest paths (Dijkstra's SPF).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Routing Fundamentals](./05-routing-fundamentals.md) |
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
Dynamic Interior Gateway Protocols (IGPs) fall into two main algorithmic families:
- **Distance Vector (DV):** Each router maintains a vector of `(destination, distance, next-hop)` and periodically exchanges its routing table **only with directly connected neighbors**, updating costs via the **Bellman-Ford algorithm** ("routing by rumor").
- **Link State (LS):** Each router discovers its local links, floods **Link State Advertisements (LSAs)** to **all routers** in the area to build an identical **Link State Database (LSDB)**, and runs **Dijkstra's Shortest Path First (SPF)** algorithm locally.

## 2. Why It Exists
Manual static routes fail to adapt when links go down or topologies grow. Two fundamental algorithmic approaches evolved: a simple, low-memory neighbor-rumor approach (Distance Vector) and a faster-converging, loop-free full-map approach (Link State).

## 3. Intuition & Analogy
- **Distance Vector ("Asking Locals for Directions"):** You stand at an intersection and ask your immediate neighbors, *"How far is the airport from you?"* You don't have a map of the city; you just trust your neighbor's claimed distance plus 1 block. If a bridge collapses, bad rumors can bounce back and forth ("counting to infinity").
- **Link State ("Everyone Has the Same GPS Map"):** Every intersection broadcasts its own road status to everyone in the city. Every driver builds the exact same complete city map and computes their own shortest route independently.

## 4. How It Works

```mermaid
flowchart LR
    subgraph DV["Distance Vector (Bellman-Ford)"]
        A1[Router A] <-->|"Full/Partial Table<br/>Neighbors Only"| B1[Router B]
        B1 <-->|"Neighbors Only"| C1[Router C]
    end
    subgraph LS["Link State (Dijkstra SPF)"]
        A2[Router A] -->|"Flood LSAs to All"| LSDB["Identical LSDB<br/>on Every Router"]
        B2[Router B] -->|"Flood LSAs to All"| LSDB
        C2[Router C] -->|"Flood LSAs to All"| LSDB
        LSDB --> SPF["Run SPF Locally"]
    end
```

### Key Loop-Prevention Mechanisms in Distance Vector
Because DV routers lack a full topology map, link failures can cause **count-to-infinity** loops. Mitigations include:
1. **Split Horizon:** Never advertise a route back out the same interface from which it was learned.
2. **Poison Reverse:** Advertise a learned route back out the source interface with an **infinite metric** (e.g., `16` in RIP).
3. **Hold-Down Timers & Triggered Updates:** Ignore worse metrics briefly after a link failure and flood failure updates immediately instead of waiting for periodic timers.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Bellman-Ford Algorithm** | Iterative DV relaxation: $D_x(y) = \min_v \{ c(x, v) + D_v(y) \}$. |
| **Dijkstra's SPF Algorithm** | Greedy graph algorithm computing the shortest-path tree from a source to all nodes in $O(E \log V)$. |
| **Count-to-Infinity** | Slow DV convergence failure where two routers increment a dead route's metric toward $\infty$ in a loop. |
| **Split Horizon** | Rule forbidding advertising a route back to the neighbor that taught it. |
| **Poison Reverse** | Advertising a route back to its source neighbor with metric $=\infty$ (unreachable). |
| **LSDB (Link State Database)** | Synchronized topology graph identical on all routers in a Link State area. |
| **LSA (Link State Advertisement)** | Packet describing a router's directly attached links and costs. |
| **Convergence Time** | Time for all routers to agree on a new loop-free topology after a link change. |

## 6. Worked Example / Numerical

### Count-to-Infinity Scenario (Without Split Horizon)
Consider linear topology `A --- B --- C`, where link `B–C` has cost 1 and `A–B` has cost 1. Initially:
- `B` reaches `C` directly (cost `1`).
- `A` reaches `C` via `B` (cost `2`).

Now link `B–C` **fails**:
1. `B` marks `C` unreachable, *but* `A` sends its periodic update: *"I can reach C in 2!"*
2. `B` doesn't know `A`'s path goes through `B`, so `B` updates: `C via A, cost = 2 + 1 = 3`.
3. `B` tells `A`: *"I can reach C in 3!"* -> `A` updates: `C via B, cost = 3 + 1 = 4`.
4. This repeats (`5, 6, 7...`) until reaching RIP's infinity (`16`)—wasting bandwidth and looping packets!
5. **With Split Horizon:** `A` never advertises `C` back to `B` (because `A` learned `C` from `B`), so `B` immediately knows `C` is unreachable.

## 7. Advantages, Disadvantages & Trade-Offs
- **Distance Vector:**
  - *Pros:* Tiny memory/CPU footprint, trivial to configure on small networks.
  - *Cons:* Slow convergence, vulnerable to count-to-infinity loops, limited visibility.
- **Link State:**
  - *Pros:* Fast convergence (triggered LSA flooding), loop-free SPF trees, supports hierarchical areas and rich metrics (bandwidth).
  - *Cons:* Higher RAM (stores full LSDB) and CPU (runs Dijkstra SPF); requires careful area design in massive topologies.

## 8. Comparison Table
| Dimension | Distance Vector | Link State |
| :--- | :--- | :--- |
| **Algorithm** | Bellman-Ford | Dijkstra's SPF |
| **Information Shared** | Routing table (vectors of costs) | Topology (links & states via LSAs) |
| **Who Receives Updates** | Immediate neighbors only | Flooded to all routers in the area |
| **Network View** | Partial ("routing by rumor") | Complete topology map (LSDB) |
| **Convergence Speed** | Slow | Fast |
| **Loop Risk** | Prone to count-to-infinity | Loop-free once LSDBs synchronize |
| **CPU & RAM Usage** | Low | Higher (LSDB + SPF calculation) |
| **Examples** | RIP | OSPF, IS-IS |

## 9. Real-World Usage
- **Link State (OSPF, IS-IS):** Dominates enterprise campuses, data centers, and ISP internal backbones because fast convergence and loop-free paths are essential.
- **Distance Vector (RIP):** Mostly legacy or tiny edge deployments today.
- **Path Vector (BGP):** An evolved cousin of Distance Vector for the global Internet—instead of just a distance, it carries the full **AS_PATH** list to prevent loops across Autonomous Systems.

## 10. Common Misconceptions
- **"Split horizon prevents ALL Distance Vector loops."** False—split horizon stops **2-node** loops (`A <-> B`), but **3-node** loops (`A -> B -> C -> A`) can still suffer count-to-infinity without hold-down timers or path-vector tracking.
- **"Link State routers flood their entire routing table every 30 seconds."** False—they flood small **incremental LSAs** only when a link state changes (plus a slow refresh like every 30 minutes in OSPF).

## 11. Quick Revision
- **Distance Vector** = Bellman-Ford, shares routing vectors with **neighbors only**, low CPU/RAM, slow convergence.
- **Link State** = Dijkstra's SPF, floods LSAs to **all routers** in an area to build an identical **LSDB**, fast convergence, loop-free.
- **Count-to-infinity** happens in DV when stale rumors bounce between neighbors after a link dies.
- **Split horizon** (don't advertise back to sender) and **poison reverse** (advertise back with $\infty$) mitigate 2-node DV loops.
- **Path Vector (BGP)** extends DV by carrying the full `AS_PATH` so any loop is detected immediately.
- **1-Minute Spoken Interview Answer:** "Distance Vector protocols like RIP use Bellman-Ford: routers only share their known destination costs with immediate neighbors—often called routing by rumor—which uses minimal CPU and memory but converges slowly and risks count-to-infinity loops. Link State protocols like OSPF use Dijkstra's SPF: every router floods its local link states to all routers in the area so everyone builds an identical topology map (LSDB) and computes loop-free shortest paths independently, yielding much faster convergence at the cost of higher CPU and RAM."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the core difference between Distance Vector and Link State routing?</summary>

- **Concise Answer (2–5 sentences):** Distance Vector routers share *what they know* (a table of destination costs) only with immediate neighbors using Bellman-Ford. Link State routers share *who they are connected to* (LSAs) with every router in the area so each builds a complete topology graph (LSDB) and runs Dijkstra's SPF locally.
- **Go Deeper:** Link State converges much faster and avoids count-to-infinity, while Distance Vector requires less memory and CPU.
- **Likely Follow-Up:** *Give one real protocol example of each.* RIP for Distance Vector; OSPF and IS-IS for Link State.
- **Common Trap:** Saying Link State routers send their routing tables to every router—they send *Link State Advertisements* (topology), not routing tables.
</details>

<details>
<summary>2. [Basic] Explain the "count-to-infinity" problem.</summary>

- **Concise Answer (2–5 sentences):** Count-to-infinity occurs in Distance Vector networks when a link fails and neighbors keep advertising stale paths to each other, incrementing the hop count by 1 on each exchange until it hits the protocol's "infinity" threshold (e.g., `16` in RIP). During this time, packets loop and convergence stalls.
- **Go Deeper:** It happens because Router B cannot tell whether Router A's advertised path to C actually passes through Router B itself.
- **Likely Follow-Up:** *Why did RIP set infinity to 16 instead of 1,000?* A small infinity (`16`) forces count-to-infinity to terminate quickly, though it limits RIP to networks of at most 15 hops.
- **Common Trap:** Thinking count-to-infinity happens in Link State protocols like OSPF.
</details>

<details>
<summary>3. [Intermediate] How do Split Horizon and Poison Reverse differ?</summary>

- **Concise Answer (2–5 sentences):** Both prevent 2-node routing loops in Distance Vector. **Split Horizon** omits a route when sending updates back out the interface it was learned on. **Poison Reverse** explicitly includes that route in the update back out the source interface, but sets its metric to **infinity** (unreachable).
- **Go Deeper:** Poison reverse is more explicit—it actively tells the neighbor "do not use me for this route"—at the cost of slightly larger update packets.
- **Likely Follow-Up:** *Do they solve 3-router loops?* No—in a triangle `A-B-C`, stale updates can still circulate around the 3-node cycle.
- **Common Trap:** Thinking Poison Reverse and Split Horizon can be enabled simultaneously in a contradictory way—Poison Reverse is simply Split Horizon *with* poisoned metric.
</details>

<details>
<summary>4. [Intermediate] Why does Link State routing require more memory and CPU than Distance Vector?</summary>

- **Concise Answer (2–5 sentences):** Every Link State router must store the entire area's Link State Database (all routers and links) in RAM and run Dijkstra's Shortest Path First ($O(E \log V)$) whenever a topology change occurs. Distance Vector routers only store neighbor vectors and perform simple additions.
- **Go Deeper:** To keep LSDB size and SPF CPU bounded in huge networks, OSPF divides networks into **areas** (with Area 0 as the backbone), summarizing routes between areas.
- **Likely Follow-Up:** *How do modern routers minimize SPF recalculation overhead?* Using **Incremental SPF (iSPF)** and SPF throttling timers so flapping links don't trigger constant full-graph runs.
- **Common Trap:** Thinking Link State floods the whole LSDB on every packet—it only floods when links change.
</details>

<details>
<summary>5. [Intermediate] Can two Link State routers in the same area have different LSDBs?</summary>

- **Concise Answer (2–5 sentences):** In steady state, **no**—every router in the same Link State area must have an identical LSDB. If their LSDBs differed, they could compute inconsistent shortest-path trees, creating routing loops.
- **Go Deeper:** Brief transient differences occur during LSA flooding right after a link change, which is why micro-loops can exist for milliseconds until all routers finish SPF.
- **Likely Follow-Up:** *Do routers in DIFFERENT OSPF areas share the same LSDB?* No—each area has its own LSDB; Area Border Routers (ABRs) maintain one LSDB per attached area.
- **Common Trap:** Confusing the **LSDB** (identical across all routers in an area) with the **Routing Table** (unique per router, since each router computes SPF from its own root!).
</details>

<details>
<summary>6. [Advanced] Where does BGP fit: Distance Vector, Link State, or something else?</summary>

- **Concise Answer (2–5 sentences):** BGP is a **Path Vector** protocol—an evolution of Distance Vector. Instead of exchanging just a hop count, BGP advertises the complete sequence of Autonomous Systems (`AS_PATH`) a route traversed. If a router sees its own ASN in `AS_PATH`, it immediately rejects the route, eliminating count-to-infinity loops at Internet scale.
- **Go Deeper:** BGP couldn't use Link State globally because ISPs will not expose their internal physical topology to competitors, and running SPF across ~75,000+ Autonomous Systems would never scale.
- **Likely Follow-Up:** *What does BGP optimize for if not shortest physical distance?* Business/peering policy (Local Preference, shortest AS_PATH, MED).
- **Common Trap:** Calling BGP a Link State protocol.
</details>

<details>
<summary>7. [Advanced] Why does OSPF use Hello packets if LSAs already describe links?</summary>

- **Concise Answer (2–5 sentences):** LSAs describe topology, but routers still need a fast liveness heartbeat to detect when a neighbor silently dies (e.g., fiber cut without link-down signal) and to discover new neighbors on multi-access Ethernet segments. Hello packets (default 10s, dead interval 40s in OSPF) handle neighbor discovery, liveness, and DR/BDR election.
- **Go Deeper:** For sub-second failure detection without overwhelming the control plane with 100ms Hellos, networks pair OSPF/BGP with **BFD (Bidirectional Forwarding Detection)**.
- **Likely Follow-Up:** *What happens when a Hello dead timer expires?* The router removes the adjacency, generates a new LSA excluding that neighbor, and floods it so the area reconverges.
- **Common Trap:** Thinking Hello packets carry routing tables or LSAs.
</details>

<details>
<summary>8. [Advanced] What is a "micro-loop" in Link State routing, and how does it happen?</summary>

- **Concise Answer (2–5 sentences):** Even though Link State is loop-free once all LSDBs match, routers don't receive flooded LSAs and finish SPF at the exact same microsecond. If Router A updates its FIB before Router B after a link failure, A may temporarily forward packets to B while B still points to A—creating a brief **micro-loop** until B finishes SPF.
- **Go Deeper:** Techniques like **Loop-Free Alternates (LFA)** and ordered FIB updates mitigate micro-loops in carrier networks.
- **Likely Follow-Up:** *How long do micro-loops typically last?* Milliseconds—just long enough for LSA propagation and SPF/FIB update on the slowest neighbor.
- **Common Trap:** Claiming Link State protocols can *never* experience even a transient loop.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** In a 4-router ring `A-B-C-D` running a Distance Vector protocol, `D` advertises network `N` with cost `1` to `A` and `C`. `A` advertises `N` (cost `2`) to `B`. What cost does `B` record for `N` via `A` if link `A-B` has cost `1`?
   - **Solution:** $D_B(N) = c(B, A) + D_A(N) = 1 + 2 = \mathbf{3}$.

2. **Problem:** A Link State area has 50 routers. When one link on Router R12 goes down, does R12 send its entire routing table to its neighbors?
   - **Solution:** **No.** R12 generates a new **LSA** describing only its own updated link states and floods that LSA to all routers in the area; each router updates its LSDB and runs SPF locally.

## 14. Further Reading
- [RFC 2328: OSPF Version 2](https://datatracker.ietf.org/doc/html/rfc2328)
- [RFC 2453: RIP Version 2](https://datatracker.ietf.org/doc/html/rfc2453)

---
**Navigation:** [Previous: Routing Fundamentals](./05-routing-fundamentals.md) | [Module Index](./README.md) | [Next: RIP, OSPF, and BGP](./07-rip-ospf-bgp.md)
