# Key-Value Stores

> Key-value stores trade rich query languages and joins for predictable sub-millisecond to single-digit-millisecond point lookups and linear horizontal scaling via consistent hashing, LSM-trees, and tunable quorums.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [Back-of-the-Envelope Estimation](../00-foundations/03-back-of-the-envelope-estimation.md), [Document Databases](./01-document-databases.md) |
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
- **Plain-English Definition:** A key-value (KV) store is a distributed hash table (`PUT(key, value)`, `GET(key)`, `DELETE(key)`) where the database treats the value as an opaque blob and routes every request directly to the node(s) owning `hash(key)`.
- **Formal Precision:** Inspired by Amazon's **Dynamo (2007)** paper, modern persistent KV stores (DynamoDB, RocksDB/TiKV, etcd, Redis 8) combine **consistent hashing** (or range partitioning), **sloppy/strict quorums** (`N, R, W`), and **LSM-trees + Bloom filters** (or in-memory hash/skip lists) to deliver bounded latency at massive scale.
- **Why It Exists:** When 99% of your traffic is `GET/PUT` by primary key (sessions, shopping carts, feature flags, metadata, user state), SQL parsing, query planning, and secondary-index maintenance are pure overhead.

---

## 2. Intuition & Mental Model
Think of a **coat-check room with numbered tickets arranged in a circle**:
- You hand over a coat (`value`) and get a ticket (`key`). The attendant hashes the ticket number onto a **ring** of lockers (`0` to `2^32 - 1`).
- **Consistent Hashing + Virtual Nodes (vnodes):** Each physical server owns many small slices ("vnodes") around the ring. If one server dies or a new server joins, only `1/N` of the coats move—not the entire room.
- **Quorum (`R + W > N`):** To survive a server outage without losing data, every coat is copied to `N = 3` consecutive lockers on the ring. Writing to `W = 2` and reading from `R = 2` guarantees at least one overlapping locker has the latest version.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    C[Client] --> Coord[Coordinator / Router]
    Coord --> N1[Node A: Vnode 1]
    Coord --> N2[Node B: Vnode 2]
    Coord --> N3[Node C: Vnode 3]
    N1 --> Mem[WAL + Memtable]
    Mem --> SST[(Immutable SSTables + Bloom Filter)]
```

*Legend:* `Coordinator` = hashes key and fans out to `N` replicas; `Memtable` = in-memory sorted buffer; `SSTables` = immutable sorted disk files checked via Bloom filters.

1. **Routing:** Client or stateless router hashes the key (`Murmur3` / `MD5`) to find the partition owner and its `N - 1` clockwise replicas.
2. **Write Path (LSM-Tree):** Node appends to an on-disk **WAL** (durability) and inserts into an in-memory **Memtable** (fast sequential speed). When the Memtable fills, it flushes as an immutable **SSTable** to NVMe.
3. **Read Path:** Check Memtable -> Check **Bloom filters** in RAM (skips SSTables that definitely don't contain the key) -> Read matching SSTable block -> Reconcile versions across `R` replicas (last-write-wins or vector clocks + read repair).

---

## 4. Worked Math / Estimation / Simulation
Consider sizing **Bloom filters** in RAM for a **1 billion key** LSM-based KV cluster targeting a `1%` (`p = 0.01`) false-positive rate (avoiding wasted NVMe seeks on missing keys):
- **Bits per Key:**
  $$\frac{m}{n} = -\frac{\ln(p)}{(\ln 2)^2} = -\frac{\ln(0.01)}{0.4805} \approx 9.59\text{ bits/key}$$
- **Optimal Hash Functions (`k`):**
  $$k = \frac{m}{n} \ln 2 \approx 6.6\ (\text{use } 7\text{ hashes})$$
- **Total Cluster Bloom RAM:**
  $$\text{RAM} = \frac{10^9 \times 9.59\text{ bits}}{8 \times 1024^3} = 1.12\text{ GB}$$
  With just `1.12 GB` of RAM across the cluster, `99%` of negative SSTable disk lookups are eliminated before touching NVMe!
- **Quorum Availability vs Consistency:** With `N = 3, W = 2, R = 2`, `R + W = 4 > 3` gives strong quorum overlap while tolerating 1 node failure. Lowering to `W = 1, R = 1` maximizes availability/latency during partitions at the cost of stale reads.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Scale | Topology | Storage & Routing | What Saturates First |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | Single-node Redis 8 / RocksDB or 3-node managed KV | In-memory or single-disk LSM | RAM capacity (in-memory) or single-node NIC/CPU |
| **10x** | 6–12 node consistent-hashing ring (`RF = 3`) | Vnodes (e.g., 16–64 per node) for even balance; Bloom filters in RAM | Compaction disk I/O during heavy writes, network serialization |
| **100x** | Multi-rack / Multi-AZ partitioned cluster (e.g., DynamoDB / TiKV) | Rack-aware replica placement, read-only cache tier in front for hot keys | **Hot-key partition** (1 key = 1M QPS), cross-AZ replication bandwidth |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Hot-Key / Celebrity Spike** | 1 node hits 100% CPU/NIC; 99 nodes idle | Consistent hashing maps `key="config"` to 1 partition | Add local/edge cache (`singleflight`) or key salting (`key#0..key#9` for reads) |
| **Compaction Storm** | P99 read/write latency spikes 10x | Heavy sustained writes trigger overlapping SSTable compactions | Rate-limit compaction I/O, separate WAL/data NVMe, use tiered/leveled tuning |
| **Hinted Handoff Overflow** | Disk fills on surviving nodes during outage | Dead node's missed writes accumulate as hints for hours | Cap hint window (e.g., 3 hours), fall back to anti-entropy Merkle tree repair |
| **Sloppy Quorum Split-Brain** | Concurrent conflicting writes, lost updates | Network partition lets two sides accept `W=1` writes | Use strict quorum + Raft/Paxos per partition (e.g., etcd/TiKV) when strong consistency is required |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **In-Memory KV (Redis 8 / Valkey)** | Sub-ms latency (`<1 ms`), rich data structures (sets, JSON, vectors) | Costly RAM per GB; persistence is async RDB/AOF by default | Sessions, rate limiters, leaderboards, hot caches |
| **Persistent Disk KV (DynamoDB / RocksDB)** | Cheap TB-scale NVMe/SSD storage, predictable single-digit ms latency | No complex queries/joins; hot-partition limits | Shopping carts, user preferences, high-volume metadata |
| **Consistent-CP KV (etcd / TiKV)** | Linearizable reads/writes via Raft | Higher write latency (consensus RTT), lower write throughput | Distributed locks, service discovery, cluster metadata |

---

## 8. When to Use (and When NOT to Use)
- **Use a Key-Value Store when:** Access patterns are strictly by primary key (`GET/PUT/DELETE`), throughput exceeds single-node RDBMS limits, or predictable single-digit millisecond latency is required at scale.
- **Do NOT use a Key-Value Store when:** You need ad-hoc queries on non-key attributes, multi-key ACID joins, or aggregations (`GROUP BY`, `SUM`)—use an RDBMS or OLAP engine instead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does consistent hashing use virtual nodes (vnodes) instead of 1 point per server?</summary>

- **Concise Answer:** With only 1 point per server, key distribution is uneven and removing 1 node dumps 100% of its load onto its single clockwise neighbor. Vnodes spread each node's data across dozens of small ranges, balancing load and parallelizing recovery across the whole cluster.
- **Go Deeper:** Vnodes also let heterogeneous hardware hold proportional capacity (e.g., a 2x larger machine gets 2x vnodes).
- **Common Trap:** Using too many vnodes (e.g., 1,000+ per node) bloats cluster gossip/metadata and increases the blast radius of simultaneous node failures.
</details>

<details>
<summary>2. [Intermediate] How do you handle a single "hot key" receiving 200,000 QPS in a sharded KV store?</summary>

- **Concise Answer:** Consistent hashing cannot split a single key across nodes—you must absorb reads in a stateless app-local cache / Redis cluster with request coalescing, or salt the key (`key#1..N`) for writes/reads.
- **Go Deeper:** For read-heavy hot keys, a 1-second local in-memory cache on app servers cuts 200k QPS down to `N_app_servers` QPS. For hot counters, shard the counter into `K` sub-keys and sum them on read.
- **Common Trap:** Saying "just add more KV nodes"—adding nodes does zero good when all traffic hashes to the same key.
</details>

<details>
<summary>3. [Intermediate] What is the difference between Dynamo's sloppy quorum and Raft's strict quorum?</summary>

- **Concise Answer:** Sloppy quorum (`N, R, W`) allows writes to land on healthy fallback nodes during a partition (prioritizing Availability over Consistency), whereas Raft requires a strict majority of the fixed replica group (prioritizing Consistency).
- **Go Deeper:** DynamoDB itself moved away from sloppy-quorum eventual consistency toward Paxos-backed leader replication per partition to eliminate conflicting sibling versions.
- **Common Trap:** Assuming `R + W > N` guarantees linearizability—under sloppy quorum or concurrent writes without consensus, you can still read stale or conflicting values.
</details>

<details>
<summary>4. [Advanced] Why do LSM-tree KV stores need Bloom filters?</summary>

- **Concise Answer:** Because a key might exist in any of dozens of immutable SSTables on disk, checking each SSTable's index on NVMe would cause severe read amplification; a RAM-resident Bloom filter rules out non-existent keys in nanoseconds.
- **Go Deeper:** At `~10 bits/key`, a Bloom filter gives a `1%` false-positive rate, meaning 99 out of 100 SSTables without the key are skipped with zero disk I/O.
- **Common Trap:** Assuming Bloom filters help range scans (`key >= A AND key <= B`)—standard Bloom filters only test exact key membership (range filters use prefix/ribbon filters).
</details>

<details>
<summary>5. [Advanced] What is "hinted handoff" and when can it hurt cluster stability?</summary>

- **Concise Answer:** When a replica node is temporarily down, another node accepts its writes locally as "hints" and replays them when the node recovers. During a prolonged outage, storing gigabytes of hints can exhaust disk and cause a replay storm on recovery.
- **Go Deeper:** Production clusters cap hint retention (e.g., 3 hours) and throttle hint replay bandwidth so recovering nodes aren't knocked back offline.
- **Common Trap:** Treating hinted handoff as a replacement for anti-entropy repair (Merkle trees)—hints can be lost if the hint-holding node also crashes.
</details>

---

## 10. Further Reading
- [Dynamo: Amazon's Highly Available Key-Value Store (SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [RocksDB Architecture & LSM-Tree Docs](https://rocksdb.org/)
- [Redis 8 Documentation](https://redis.io/)

---

**Navigation:** [Prev: 01 Document Databases](./01-document-databases.md) | [Module Index](./README.md) | [Next: 03 Wide-Column Stores](./03-wide-column-stores.md)
