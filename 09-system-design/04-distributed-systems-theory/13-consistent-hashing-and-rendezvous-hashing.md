# Consistent Hashing & Rendezvous Hashing

> Minimizing key remapping when nodes join or leave ($\sim 1/N$ instead of $\sim 100\%$), balancing skew with virtual nodes, and why **consistent hashing alone fails against 100x viral hot-key spikes**.

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory / Storage / Caching |
| **Level** | Intermediate |
| **Prerequisites** | [12-gossip-protocols-and-failure-detectors.md](./12-gossip-protocols-and-failure-detectors.md), [03-request-coalescing-and-single-flight.md](../07-reliability-and-unexpected-traffic/03-request-coalescing-and-single-flight.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists

With naive modulo hashing (`server = hash(key) % N`), changing $N \to N+1$ remaps roughly **$\frac{N}{N+1}$** (over `90%` for `N=10`) of all keys! In a caching cluster, this triggers a **cache-miss stampede** against the backing database.

- **Consistent Hashing (Karger et al., 1997):** Maps both servers and keys onto a circular hash ring $[0, 2^{32}-1]$ (or $[0, 2^{64}-1]$). A key is owned by the first server clockwise from `hash(key)`. Adding or removing 1 node out of $N$ only remaps **$\sim 1/N$** of the keys.
- **Virtual Nodes (Vnodes):** Instead of placing each physical server once on the ring, each server is placed $V$ times (`node_A#0 .. node_A#V-1`). This slashes load variance and supports heterogeneous hardware (beefier nodes get more vnodes).
- **Rendezvous Hashing (Highest Random Weight — HRW):** Computes `score(key, node) = hash(key + node_id)` for every live node and picks the node with the **highest score**. Requires **zero ring state**, achieves exact $1/N$ minimal disruption, and trivially handles weighted capacities.

---

## 2. Intuition & Mental Model

- **Consistent Hashing Ring:** Think of a clock face (`0` to `12`). Three servers sit at `2`, `6`, and `10`. Any key hashing to `3` walks clockwise and lands on `6`. If server `6` crashes, *only* keys between `2` and `6` walk further to `10`—keys between `6` and `2` don't move at all.
- **Rendezvous Hashing:** Think of a lottery for each key: every server draws a deterministic random ticket number based on `(key, server_id)`. The server with the highest ticket wins. If the winner leaves, only *that* server's keys hold a new draw among the remaining servers; nobody else's winner changes!

---

## 3. How It Works Inside

```mermaid
flowchart LR
    K["Key: user_42 -> hash=0x4A"] --> Ring{"Ring Lookup: Binary Search O(log(N*V))"}
    Ring --> V1["0x51 -> Node B (vnode #17)"]
    Ring --> V2["0x9F -> Node C (vnode #04)"]
    Ring --> V3["0xE2 -> Node A (vnode #88)"]
    K -.->|"Alt: HRW O(N)"| HRW["max(hash(K, Node_i)) -> Node B"]
```

*Legend: Consistent hashing uses a sorted array/BST of $N \cdot V$ ring points (`O(log(N*V))` lookup); Rendezvous hashing evaluates $N$ hashes per key (`O(N)` lookup) with zero ring metadata.*

### Key Properties
1. **Replica Placement:** For replication factor $RF=3$ (Dynamo/Cassandra), walk clockwise from `hash(key)` and pick the first 3 **distinct physical nodes** (skipping duplicate vnodes of the same host or same rack/AZ).
2. **Bounded Load Consistent Hashing:** Caps each server's max load at $(1 + \epsilon) \times \text{avg}$; if a node exceeds its cap, the lookup walks clockwise to the next node—preventing cascading overload when a shard gets hot.

---

## 4. Worked Math / Estimation / Simulation

### A. Virtual Nodes vs. Load Skew (Simulation, Illustrative)
Simulating `100,000` MD5-hashed keys across `N = 10` nodes (`mean = 10,000` keys/node):

| Vnodes per Node ($V$) | Min Keys on a Node | Max Keys on a Node | Std Dev | Coefficient of Variation (CV) |
| :--- | :--- | :--- | :--- | :--- |
| `1` | `1,377` | `28,319` | `7,654.4` | `76.54%` (severe skew!) |
| `10` | `3,463` | `14,535` | `3,219.7` | `32.20%` |
| `50` | `8,268` | `12,114` | `1,351.1` | `13.51%` |
| `100` | `8,057` | `12,052` | `1,192.4` | `11.92%` |
| `200` | `8,992` | `10,954` | `717.5` | `7.18%` |

### B. Minimal Key Movement on Scale-Out (`10 -> 11` Nodes, `V = 100`)
- Simulated keys moved: `9,515 / 100,000` = **`9.52%`** (theoretical $1/11 = \mathbf{9.09\%}$).
- Contrast with `hash(key) % N`: `~90.9%` of keys would move!

### C. Lookup Cost Comparison
- **Consistent Hashing (`N=1,000`, `V=200`):** `200,000` ring entries (`~3.2 MB` sorted array); binary search takes `~18` comparisons (`~100 ns` in L2/L3 cache).
- **Rendezvous Hashing (`N=1,000`):** `1,000` hash evaluations per lookup (`~5–15 us`—too slow for `1M RPS` per-packet routing unless $N \le 50$ or using hierarchical HRW).
- **Maglev Hashing (Google, NSDI 2016):** Precomputes a fixed lookup table (e.g., `65,537` slots) for **$O(1)$ array-index lookup** with minimal disruption—ideal for L4 load balancers.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (`10` nodes, `10k RPS`):** Consistent hashing with `100–200` vnodes keeps load within `±12%`; HRW is equally fast (`10` hashes).
- **10x (`100` nodes, `100k RPS`):**
  - **What saturates first:** Ring rebuild time and memory if `V` is too large, or **cascading rebalance** if a node flaps.
  - **Adaptation:** Keep $V \approx 100–200$; use **Maglev** at L4 load balancers for $O(1)$ routing; decouple *routing* from *data migration* so transient blips don't trigger shard moves.
- **100x (`1,000` nodes or `1M RPS` on a single viral key):**
  - **What saturates first:** **Consistent hashing does NOT solve hot keys!** If `celebrity_live_stream` receives `500,000 RPS`, all `500,000` requests hash to the *exact same vnode* and crush that 1 physical server!
  - **Adaptation:** Combine consistent hashing with:
    1. **Key Salting / Replication:** `hash(key + "#" + rand(0..K-1))` spreads reads across $K$ nodes.
    2. **Local L1 / Edge Caching + [Request Coalescing / Single-Flight](../07-reliability-and-unexpected-traffic/03-request-coalescing-and-single-flight.md)** so only 1 miss hits the shard.
    3. **Bounded-Load Consistent Hashing** so overloaded nodes spill excess traffic clockwise.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Viral Hot Key (100x Skew)** | 1 shard at 100% CPU while 99 shards sit at 5% CPU | Consistent hashing maps a single key deterministically to 1 primary node | **Key salting** (`key#0..K`), L1 in-memory cache, and single-flight coalescing |
| **Cascading Node Overload** | Node A dies -> its adjacent clockwise neighbor B gets 2x load -> B dies -> C dies | With `V=1`, 100% of A's load dumps onto 1 neighbor B | Use **100–200 vnodes** so A's load spreads evenly across *all* remaining nodes |
| **Split-Brain Ring View** | Clients route `key_X` to Node A while other clients route `key_X` to Node B | Gossip membership lag during node join/leave | Versioned ring epochs; return `MOVED` / `ASK` redirects (Redis Cluster style) or use read-repair/quorums |
| **Correlated Rack Failure** | All 3 replicas of a key go down together | Clockwise walk placed 3 replicas on 3 nodes in the *same* rack/AZ | Enforce **rack/AZ-aware replica placement** when walking the ring |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Consistent Hashing + Vnodes** | $O(\log(NV))$ lookup; $\sim 1/N$ movement; smooths load | Needs ring state synchronization; `N*V` memory | Distributed caches (Memcached), Dynamo/Cassandra storage rings |
| **Rendezvous Hashing (HRW)** | Zero ring state; exact $1/N$ movement; easy weighted nodes | $O(N)$ lookup cost per request | Small-to-medium $N$ (`<= 50–100` shards/backends), client-side routing |
| **Maglev Hashing** | $O(1)$ lookup table; very uniform distribution | Table rebuild takes milliseconds on node change | High-PPS L4 load balancers (Google Maglev, Envoy) |
| **Centralized Partition Directory** | Explicit control over hot-key placement; can split/move single shards | Requires consensus coordinator (ZooKeeper/etcd/KRaft) + client cache | Databases with range-split shards (Spanner, CockroachDB, TiKV) |

---

## 8. When to Use (and When NOT to Use)

**Use Consistent / Rendezvous Hashing when:**
- You have a large, dynamic fleet of stateless caches or hash-partitioned KV nodes and want minimal disruption on scale-out/in.
- You want decentralized routing without a central shard-map lookup on every request.

**Do NOT use hash-ring partitioning when:**
- You need **range queries** (`WHERE created_at BETWEEN t1 AND t2`)—hashing destroys key ordering; use range partitioning (Spanner/Bigtable) instead.
- A few **hot keys** dominate `> 10%` of total traffic—you need key salting, L1 caching, or dynamic shard splitting.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is `hash(key) % N` bad for a distributed cache, and how does consistent hashing fix it?</summary>

- **Concise Answer:** `hash(key) % N` remaps $\sim \frac{N}{N+1}$ (over 90% for `N=10`) of keys when `N` changes, causing a massive cache-miss storm. Consistent hashing remaps only $\sim \frac{1}{N}$ of keys.
- **Go Deeper:** On a ring, adding a node only steals a slice of keys from its immediate clockwise neighbor(s), leaving all other keys untouched.
- **Common Trap:** Thinking consistent hashing eliminates *all* cache misses on node loss—the lost node's keys still miss unless replicated.
</details>

<details>
<summary>2. [Intermediate] Why do production systems add Virtual Nodes (vnodes) to a consistent hash ring?</summary>

- **Concise Answer:** To eliminate key-distribution skew (from `CV = 76.5%` down to `~7–12%` at `100–200` vnodes) and prevent cascading overload when a single node fails.
- **Go Deeper:** Without vnodes, 1 dead node dumps 100% of its traffic onto 1 neighbor. With 200 vnodes, its load is scattered across 200 slices owned by many different physical nodes. Vnodes also let you assign proportional capacity to larger machines.
- **Common Trap:** Setting `vnodes` too high (e.g., `10,000` per node), which bloats the ring memory and slows down ring rebuilds and gossip.
</details>

<details>
<summary>3. [Intermediate] When would you pick Rendezvous Hashing (HRW) over a Consistent Hashing ring?</summary>

- **Concise Answer:** When $N$ is small (`<= 50–100` nodes) and you want **zero ring metadata** and exact uniform distribution.
- **Go Deeper:** HRW computes `hash(key, node_i)` for all live nodes and picks the max. There's no ring to build or balance with vnodes, and weighted nodes are trivial. Its $O(N)$ CPU cost only becomes a bottleneck at large $N$.
- **Common Trap:** Using HRW for a 5,000-node cluster at 1M RPS without noticing the `5,000` hashes per request CPU burn.
</details>

<details>
<summary>4. [Curveball] A celebrity posts a viral video and 500,000 users/sec request `video:999`. You use consistent hashing with 200 vnodes. Why does one server still melt down?</summary>

- **Concise Answer:** Because `video:999` is **one key**—regardless of vnodes, `hash("video:999")` lands on a single point on the ring owned by **one** physical server.
- **Go Deeper:** Vnodes balance *many keys* across servers, not *traffic to a single key*. Fix hot keys with **key salting** (`video:999#0..9` for reads), **L1 in-process caching**, **CDN/edge caching**, and **request coalescing**.
- **Common Trap:** Suggesting "add more vnodes" to fix a hot-key spike—that does nothing for a single key!
</details>

<details>
<summary>5. [Advanced] How does Google's Maglev hashing improve on standard consistent hashing for L4 load balancers?</summary>

- **Concise Answer:** Maglev builds a fixed-size permutation lookup table (e.g., `65,537` entries) so packet routing is an **$O(1)$ array lookup** with near-perfect uniformity and minimal connection disruption on backend changes.
- **Go Deeper:** At 10M+ packets/sec in a software load balancer, even a binary search over `200,000` vnodes hurts CPU cache locality. Maglev trades a few milliseconds of offline table-build time for a single L1/L2-cached array index.
- **Common Trap:** Assuming Maglev is zero-cost on node churn—rebuilding the table takes compute, though connection tracking tables preserve existing flows.
</details>

---

## 10. Further Reading
- [Karger et al., "Consistent Hashing and Random Trees" (STOC 1997)](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf)
- [Eisenbud et al., "Maglev: A Fast and Reliable Software Network Load Balancer" (NSDI 2016)](https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/)
- [Request Coalescing & Single-Flight](../07-reliability-and-unexpected-traffic/03-request-coalescing-and-single-flight.md)

---

**Navigation:** [Prev: Gossip Protocols & Failure Detectors](./12-gossip-protocols-and-failure-detectors.md) | [Module Index](./README.md) | [Next: Merkle Trees & Anti-Entropy](./14-merkle-trees-and-anti-entropy.md)
