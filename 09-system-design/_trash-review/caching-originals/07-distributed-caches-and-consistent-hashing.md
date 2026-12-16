# Distributed Caches & Consistent Hashing

> Naive `hash(key) % N` sharding remaps almost every key when a cache node joins or crashes—causing a cluster-wide cold-cache stampede. Consistent hashing with virtual nodes bounds remapping to `1/N` (`9.09%` for 11 nodes).

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Intermediate |
| **Prerequisites** | [Why & Where to Cache](./00-why-and-where-to-cache.md), [Cache Stampede & Thundering Herd](./04-cache-stampede-and-thundering-herd.md) |
| **Time to Read** | 25 minutes |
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
- **Plain-English Definition:** **Consistent hashing** is a partitioning scheme that maps both cache servers and cache keys onto a circular hash ring so that adding or removing a server only moves the keys belonging to that one server, leaving `~ (N-1)/N` of the cache intact.
- **Formal Precision:** Given a hash space $[0, 2^{32}-1]$ arranged as a ring $\mathbb{Z}_{2^{32}}$, each physical node $i$ is assigned $V$ **virtual nodes (vnodes)** at positions $h(\text{node}_i \# v)$. A key $k$ is routed to the first vnode clockwise from $h(k)$ (found in $O(\log(N \cdot V))$ via binary search).
- **Why It Exists:** With modular hashing (`hash(k) % N`), changing $N$ from `10` to `11` changes the modulo for `~91%` of all keys, triggering an instant 91% cache-miss storm against the origin database.

---

## 2. Intuition & Mental Model
- **Modular Hashing (`% N`):** Numbering 10 mailboxes `0..9`. When you add mailbox #10 (`N=11`), you re-sort almost every house's mail into a completely different box.
- **Consistent Hashing Ring:** A clock face (`0` to `360°`). Each server stands at a few positions around the clock. Every key lands on the clock and walks clockwise to the nearest server. If Server C leaves, only the keys between Server B and Server C walk a bit farther to Server D—everyone else's keys stay put!
- **Virtual Nodes (Vnodes):** Instead of Server A standing at *one* spot on the clock (which might leave huge gaps if there are only 10 servers), Server A puts **100–200 little flags** around the clock. That guarantees even key distribution and spreads any failed server's load evenly across *all* remaining servers instead of dumping it onto just one neighbor.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    K[Key k: hash_k = 140] -->|Walk Clockwise| V2[Vnode: Node B #12 at 180]
    subgraph Ring[Hash Ring: 0 to 2^32 - 1]
        V1[Node A #4 at 50] --> V2
        V2 --> V3[Node C #9 at 270]
        V3 --> V1
    end
```

*Legend: Keys and virtual nodes share the same circular hash space; a key is owned by the next virtual node clockwise.*

### Consistent Hashing vs. Redis Cluster Hash Slots
- **Client-Side Consistent Hashing (Memcached / Twemproxy / Mcrouter):**
  - The client or proxy maintains the ring of nodes and routes `GET k` directly to the owning node (`O(1)` hop).
- **Fixed Hash Slots (Redis Cluster — 16,384 slots):**
  - Redis Cluster maps `CRC16(k) % 16384` to a fixed `16,384` virtual buckets, and assigns contiguous/explicit slot ranges to shards (`Node 1: 0..5460`, etc.).
  - Adding a node migrates `16384 / N` slots explicitly with zero ring-collision math, and supports `MOVED` / `ASK` redirects.

---

## 4. Worked Math / Estimation / Simulation

### Key Remapping: Modular Hashing vs. Consistent Hashing (10 -> 11 Nodes)
Suppose you have **10 cache nodes** holding `10M` keys and scale out by adding **1 node** (`N = 10 -> 11`).
- **Modular Hashing (`hash(k) % N`):** Almost every key's remainder changes (`10/11 ≈ 90.91%` of keys remap -> `~9.09M` instant cache misses!).
- **Consistent Hashing:** Only `1 / N_new` of keys move to the new node.

From `E:\Learning\SD-scratch\sim_results.json`:
- `consistent_hash_1_of_11_remap_pct`: **`9.09%`** (`1 / 11 = 9.09%`, leaving **90.91%** of keys untouched!).

### Virtual Nodes (Vnode) Variance Math
With $V$ vnodes per physical node, the standard deviation of load across nodes scales as $\approx 1 / \sqrt{V}$:
- `V = 1` (no vnodes): Worst-case node can hold `2x–3x` average keys!
- `V = 150–200`: Load imbalance drops to `< 5–10%`, and if 1 node dies, its `1/N` traffic is split evenly across `N - 1` survivors instead of doubling 1 neighbor's load.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x Load:** 3–5 cache nodes with `150` vnodes each; minimal memory/CPU imbalance.
- **10x Load:**
  - **What saturates first:** Aggregate cluster RAM or network egress; adding nodes with consistent hashing smoothly sheds `1/N` of keys per new node.
  - **Adaptation:** Use **heterogeneous weights** (give a 2x-RAM node `2x` vnodes) and **connection pooling / sidecar proxies** (Mcrouter, Envoy) so `M` app pods don't open `M * N` TCP connections.
- **100x Load:**
  - **What saturates first:** Ring-topology **gossip/config drift** during rolling restarts (Pod A thinks Node 5 is dead while Pod B thinks Node 5 is alive -> **split-brain cache misses**), plus **cascading node OOM** if 1 dead node's load pushes survivors over `100%` CPU/RAM.
  - **Adaptation:** Maintain `20–30%` headroom per shard so losing 1 node in a 10-node cluster (`+11%` load per survivor) never triggers a domino collapse, and use **consistent topology config** (Consul/etcd/Redis Cluster gossip) with **bounded-load consistent hashing** (redirect if a node's load exceeds `1.25x` average).

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Cascading Domino Collapse** | 1 node crashes -> remaining nodes hit 100% CPU/RAM and crash one by one | Cluster ran at `90%+` utilization with zero headroom | Size cluster at `<= 70%` utilization; use vnodes so dead node's load spreads across all `N-1` survivors |
| **Topology Split-Brain** | Sudden 20% miss rate & stale reads during deploy | Clients disagree on which nodes are in the ring | Use centralized ring config or Redis Cluster `MOVED` redirects; drain nodes gracefully |
| **Cascading Misses on Scale-Out** | Adding 5 nodes at once during a spike causes a `5/15 = 33%` miss storm! | New nodes start empty and immediately steal keys from existing nodes | Add nodes gradually (1 at a time), or warm new nodes / use **shadow reads** before cutover |
| **Hot-Key Skew on Ring** | 1 shard at 100% CPU while others at 10% | Consistent hashing balances *keys*, not *traffic* | Combine with [L1 in-process cache or key salting](./05-hot-keys-and-hot-partitions.md) |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Consistent Hashing + Vnodes** | Minimal remapping (`1/N`); stateless client routing; heterogeneous weights | No built-in replication/failover; ring drift if clients disagree | Stateless Memcached / CDN PoP routing |
| **Rendezvous (HRW) Hashing** | Zero ring metadata; simple `argmax(hash(k, node))`; `1/N` remapping | `O(N)` per lookup (slow if `N > 1000`, fast for `N <= 100`) | Small-to-medium clusters (`< 100` nodes) where simplicity wins |
| **Redis Cluster (16,384 Slots)** | Built-in primary/replica failover, `MOVED` redirects, atomic slot migration | Requires cluster-aware clients; multi-key ops require `{hash_tag}` | Stateful/replicated Redis/Valkey clusters |
| **Modular Hashing (`% N`)** | `O(1)` math; zero metadata | `~90%+` remapping on any node count change | Static, fixed-size pools that never resize or fail over |

---

## 8. When to Use (and When NOT to Use)
- **Use Consistent Hashing with Vnodes** (or **Redis Cluster slots**) for any multi-node distributed cache where nodes may be added, removed, or fail.
- **Use Hash Tags (`{user_id}:profile`, `{user_id}:prefs`)** when you need multi-key operations (`MGET`, Lua scripts) to land on the same shard.
- **Do NOT add 10 empty cache nodes simultaneously during a live traffic spike**—that instantly invalidates a huge fraction of your cache (`10 / N_new`) and can crash your DB.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does adding 1 node to a 10-node `% N` cache cause ~91% misses, whereas consistent hashing only causes ~9.09%?</summary>

- **Concise Answer:** Changing `hash(k) % 10` to `hash(k) % 11` changes the target bucket for `10/11` (`90.91%`) of integers; consistent hashing only reassigns the `1/11` (`9.09%`) slice of the ring immediately preceding the new node.
- **Go Deeper:** Preserving `90.91%` of cached keys during scale-out prevents a self-inflicted DB stampede when you add capacity.
- **Common Trap:** Thinking consistent hashing moves *zero* keys—it still moves `1/N_new` keys, which is the theoretical minimum for balanced partitioning.
</details>

<details>
<summary>2. [Intermediate] What problem do Virtual Nodes (vnodes) solve on a consistent hash ring?</summary>

- **Concise Answer:** Vnodes fix **uneven key distribution** (especially with small `N`) and **uneven failover load** when a node dies.
- **Go Deeper:** Without vnodes (`V=1`), a random hash might place two nodes close together, leaving one node owning 30% of the ring and another owning 2%. Worse, if a node dies, 100% of its keys shift to a *single* clockwise neighbor, doubling its load. With `150–200` vnodes per node, a dead node's keys scatter evenly across all `N-1` survivors.
- **Common Trap:** Setting `V` too high (e.g., `100,000` per node), which bloats client ring memory and slows down binary search. `100–200` vnodes per node is the standard sweet spot.
</details>

<details>
<summary>3. [Intermediate] You use Redis Cluster (`CRC16(key) % 16384`). Why does `MGET user:1 user:2` fail with `CROSSSLOT`?</summary>

- **Concise Answer:** `user:1` and `user:2` hash to different slots on different shards, and Redis Cluster forbids multi-key commands across slots.
- **Go Deeper:** To co-locate related keys on the same shard, wrap the shared entity ID in **hash tags**: `{user:1}:profile` and `{user:1}:settings`—Redis only hashes the substring inside `{...}`.
- **Common Trap:** Putting `{global}` as a hash tag on every key, which forces 100% of your cluster's data onto a single shard!
</details>

<details>
<summary>4. [Advanced] What is Rendezvous (Highest Random Weight) Hashing, and when is it better than a consistent hash ring?</summary>

- **Concise Answer:** Rendezvous hashing computes `score = hash(key, node_i)` for every node and picks the node with the highest score—achieving the same `1/N` minimal remapping with zero ring/vnode state.
- **Go Deeper:** For `N <= 50` cache nodes, computing 50 fast hashes (e.g., `xxHash`) takes `< 1 us`, avoids vnode imbalance completely, and guarantees every client with the same node list computes the exact same placement.
- **Common Trap:** Using Rendezvous hashing for `N = 10,000` nodes, where `O(N)` per key lookup becomes too slow.
</details>

<details>
<summary>5. [Advanced / Spike] During a 20x traffic spike, your ops team doubles the Memcached cluster from 10 to 20 nodes at once to "add capacity." Seconds later, the origin DB crashes. Why?</summary>

- **Concise Answer:** Doubling the cluster instantaneously remapped `50%` of all keys (`10 / 20`) to brand-new empty nodes, creating a massive 50% cache-miss storm straight into the DB.
- **Go Deeper:** Scale out **one node at a time** (or use **warm-up / dual-read** where new nodes check old owners on a miss before falling back to DB, or **consistent hashing with bounded loads**).
- **Common Trap:** Assuming adding cache nodes during a spike is always safe—empty cache nodes *steal* traffic from warm nodes.
</details>

---

## 10. Further Reading
- [Chord: A Scalable Peer-to-Peer Lookup Service (Stoica et al., SIGCOMM 2001)](https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf)
- [Redis Cluster Specification (Hash Slots & Resharding)](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)

---

**Navigation:** [Prev: 06 Cache Consistency & Versioned Keys](./06-cache-consistency-and-versioned-keys.md) | [Module Index](./README.md) | [Next: 08 Caching Pitfalls](./08-caching-pitfalls.md)
