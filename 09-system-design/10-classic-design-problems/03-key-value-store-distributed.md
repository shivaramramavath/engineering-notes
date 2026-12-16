# Distributed Key-Value Store (Classic System Design Problem)

> Design a Dynamo/Cassandra-inspired distributed key-value store holding `100 TB` logical (`300 TB` physical at `RF=3`) and serving `1.5M ops/sec` peak with tunable consistency (`N/W/R` quorums), LSM-tree storage, hinted handoff, and Merkle-tree anti-entropy.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [Data Storage & LSM-Trees](../02-data-storage/README.md), [Distributed Systems & Quorums](../04-distributed-systems-theory/README.md), [Consistent Hashing](../06-scalability-and-patterns/README.md) |
| **Time to Read** | 30–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Storage Choices](#4-data-model--storage-choices)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & Abuse Prevention](#12-security--abuse-prevention)
13. [Observability & SLOs](#13-observability--slos)
14. [Cost & Efficiency](#14-cost--efficiency)
15. [Trade-Offs & Alternatives](#15-trade-offs--alternatives)
16. [Curveball Follow-Up Questions](#16-curveball-follow-up-questions)
17. [Strong vs Weak Interview Answer](#17-strong-vs-weak-interview-answer)
18. [Further Reading](#18-further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
1. **`put(key, value, context?)`:** Insert or update a key-value pair (values up to `1 MB`, typical `1 KB`).
2. **`get(key) -> (value, context)`:** Retrieve value(s) and causal version context.
3. **`delete(key)`:** Remove a key (using tombstones so deleted data doesn't resurrect).

### Non-Functional Requirements
- **High Availability & Partition Tolerance (AP by default, tunable to CP):** Writes must succeed even during node failures (`sloppy quorum`), or enforce strong consistency (`W + R > N`).
- **Low Latency:** `p99 <= 10 ms` for single-key reads/writes within a region.
- **Scale:** `100 TB` logical data, `500K ops/sec` avg (`1.5M ops/sec` peak), `80:20` read:write.
- **Linear Horizontal Scalability:** Add/remove nodes with minimal data movement.

### Key Clarifying Questions to Ask
- *AP (Dynamo/Cassandra) or CP (etcd/Spanner/TiKV)?* Classic KV design targets **tunable AP/CP** (`N=3`, configurable `W` and `R`).
- *Do we need range scans or secondary indexes?* Out of scope for pure hash-partitioned KV (mention that range scans would require ordered partitioning or Raft-based range splits).

---

## 2. Capacity Estimation (Worked Math)

Assumptions: `100 TB` logical data, Replication Factor `RF = 3`, avg item `1 KB` (`100B` keys), `500K ops/sec` avg (`3x` peak = `1.5M ops/sec`), `10 bits/key` Bloom filter.

| Metric | Formula | Value |
| :--- | :--- | :--- |
| **Total Logical Keys** | `100 TB / 1 KB` | **`1.0 x 10^11`** (`100B` keys) |
| **Physical Storage (RF = 3)** | `100 TB * 3` | **`300 TB`** (provision `~450 TB` for compaction headroom) |
| **Peak Throughput (3x)** | `500,000 * 3` | **`1,500,000 ops/sec`** (`1.5M/s`) |
| **10x / 100x Spike** | `1.5M * 10` / `* 100` | **`15M ops/sec`** / **`150M ops/sec`** |
| **Peak Network Bandwidth** | `1,500,000 * 1 KB * 8 bits` | **`12.29 Gbps`** (client-facing; `3x` internal with RF=3) |
| **Bloom Filter RAM (Cluster-Wide)** | `100B keys * 10 bits / 8` | **`0.12 TB` (`125 GB`)** per replica set (`375 GB` total) |
| **Node Count (4 TB NVMe/node)** | `450 TB / 4 TB` | **`~113 storage nodes`** (~`15K ops/sec/node` at peak) |

---

## 3. API Design

| Operation | Signature | Notes |
| :--- | :--- | :--- |
| **Put** | `put(key: bytes, value: bytes, context?: VectorClock, W?: int, ttl?: int)` | Returns `200 OK` with new `context` |
| **Get** | `get(key: bytes, R?: int) -> { values: [(bytes, VectorClock)] }` | May return siblings if concurrent writes occurred |
| **Delete** | `delete(key: bytes, context?: VectorClock, W?: int)` | Writes a **tombstone** with timestamp/clock |

---

## 4. Data Model & Storage Choices

### On-Node Storage Engine: **LSM-Tree** (Log-Structured Merge-Tree, e.g., RocksDB / ScyllaDB SSTables)
1. **Write Path:** Append to **Commit Log (WAL)** on disk (sequential I/O, `fsync` or group commit) + insert into in-memory **MemTable** (SkipList/RB-tree). Returns immediately (`< 1 ms`).
2. **Flush:** When MemTable hits `64–128 MB`, flush as an immutable **SSTable** (Sorted String Table) to NVMe.
3. **Compaction:** Background threads merge SSTables (Leveled or Size-Tiered compaction) to purge overwritten keys and expired **tombstones** (after `gc_grace_seconds`).
4. **Read Path:** Check MemTable -> check **Bloom Filters** (`10 bits/key`, `< 1%` false positive) to skip SSTables that definitely don't contain `key` -> binary search SSTable index -> read block.

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    C["Client"] --> Coord["Coordinator Node"]
    Coord -->|Consistent Hash Ring| N1["Replica Node A"]
    Coord -->|Async / Quorum| N2["Replica Node B"]
    Coord -->|Async / Quorum| N3["Replica Node C"]
    N1 --> Mem1["WAL + MemTable"] --> SST1[("SSTables + Bloom")]
    N1 -.->|Gossip| N2
    N2 -.->|Merkle Anti-Entropy| N3
```

*Legend: Solid arrows = client/quorum data path; dashed arrows = background gossip & anti-entropy repair.*

### Quorum Write & Read Flow (`N=3, W=2, R=2`)
1. Client sends `put(k, v)` to any **Coordinator Node** (or smart client routes directly to primary replica).
2. Coordinator hashes `k` onto the **Consistent Hash Ring** (with virtual nodes) to find the `N=3` preference-list nodes (`A, B, C`).
3. Coordinator sends write to `A, B, C` in parallel; once `W=2` acks arrive, it returns `200 OK` to the client.
4. On `get(k)`, Coordinator queries `R=2` (or all `N=3` for speculative retry), compares **Vector Clocks / timestamps**, returns newest value, and triggers **Read Repair** asynchronously if any replica returned stale data.

---

## 6. Deep Dives (Hardest Parts)

### A. Partitioning with Consistent Hashing & Virtual Nodes (vnodes)
- Map nodes and keys onto a `[0, 2^64 - 1]` ring using `MurmurHash3` / `xxHash`.
- **Virtual Nodes:** Each physical node owns `128–256` vnodes spread around the ring.
  - *Why?* Prevents skewed data distribution, spreads re-balancing load across *all* healthy nodes when a node dies, and lets heterogeneous hardware take proportional vnodes.

### B. Conflict Resolution: Last-Write-Wins (LWW) vs Vector Clocks
- **LWW (Cassandra):** Attach wall-clock timestamp; highest wins. Simple, *but* NTP skew can silently drop newer writes!
- **Vector Clocks / Dotted Version Vectors (Dynamo/Riak):** Track causal history `[(node_id, counter), ...]`. Concurrent writes produce **siblings** resolved by the client on read (e.g., shopping cart union).

### C. Handling Temporary & Permanent Failures
1. **Gossip Protocol (Failure Detection):** Every `1 s`, nodes gossip membership + heartbeat counters to 3 random peers (`O(log N)` convergence). Uses **Phi Accrual Failure Detector** instead of binary timeouts.
2. **Temporary Failure -> Hinted Handoff:** If node `C` is unreachable during a write, Coordinator writes to a healthy fallback `D` with a `hint` header (`target=C`). When `C` recovers, `D` replays the hints.
3. **Read Path -> Read Repair:** On `get(k)` with `R >= 2`, if `B` returns an older version than `A`, Coordinator asynchronously writes `A`'s version to `B`.
4. **Permanent / Long Outage -> Merkle Tree Anti-Entropy:** Nodes exchange **Merkle Trees** (hash trees of key ranges) per vnode. Only divergent sub-ranges are streamed, avoiding full-table scans.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Stage | Throughput | Architecture Changes |
| :--- | :--- | :--- |
| **1x (Baseline)** | `1.5M ops/sec` | ~115 nodes (`RF=3`), `256` vnodes/node, `N=3, W=2, R=2`, smart token-aware client driver. |
| **10x** | `15M ops/sec` | Scale to ~1,000 nodes; add **write-through / read-through Redis/Memcached** tier in front for hot keys; switch to C++/Rust engine (ScyllaDB shard-per-core architecture) to avoid JVM GC pauses. |
| **100x** | `150M ops/sec` | Edge caching + regional read-only replicas; **request coalescing** on hot keys; partition-aware batching. |
| **Multi-Region** | Global | **Local Quorum (`LOCAL_QUORUM`)** per region (`W=2, R=2` in local DC) + async cross-region replication (`Each_Quorum` only for critical metadata). |

---

## 8. Bottlenecks & Hot Spots

1. **Hot Partition Key:** One key (`"config:global"`) receives `500K QPS`, saturating the `N=3` nodes owning its vnode.
   - *Mitigation:* Put an **L1/Redis cache** in front of the KV store, or **salt the key** (`config:global#0..9`) for read-heavy/write-sharded keys.
2. **LSM Compaction Storm:** Heavy write burst fills L0 SSTables faster than compaction drains them -> read latency spikes (must check dozens of L0 files) and write stalls.
   - *Mitigation:* Rate-limit compaction I/O separately from client reads, or use **Tiered + Leveled** hybrid compaction on NVMe.
3. **Tombstone Accumulation:** Deleting millions of keys creates tombstones that slow down reads until `gc_grace_seconds` expires.
   - *Mitigation:* Use native **TTL** instead of explicit deletes where possible, and trigger manual compaction on tombstone-heavy ranges.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

| Scenario | What Breaks First | Mitigation & Graceful Degradation |
| :--- | :--- | :--- |
| **10x Read Spike (Zipfian)** | Replica CPU & NVMe IOPS on hot vnodes | **Speculative retries** (hedge read to 2nd replica after `p95` latency); **read-through cache** absorbs hot keys. |
| **10x Write Spike** | MemTable flush & L0 compaction backlog | **Write-back / async batching** at coordinator; shed low-priority writes; temporarily drop `W=2` -> `W=1` (sloppy quorum) if latency > SLO. |
| **100x Spike / Retry Storm** | Coordinator thread pools & gossip congested | **Token-aware clients** bypass coordinator hop; **load shedding** with `503 + Retry-After` jitter; isolate gossip on dedicated NIC/QoS queue. |

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Recovery |
| :--- | :--- | :--- | :--- |
| **1 Storage Node Down** | `3/N` of cluster vnodes lose 1 replica | Phi Accrual Gossip (`~5–10 s`) | `W=2, R=2` still succeeds; **Hinted Handoff** buffers missed writes; replaced node syncs via **Merkle trees**. |
| **Network Partition (Split Brain)** | Cluster splits into 2 halves | Gossip unreachable | With `W+R > N`, minority side rejects writes (CP); with **Sloppy Quorum**, both sides accept writes and merge via Vector Clocks/LWW (AP). |
| **Disk Full on Node** | Writes fail on that node | Disk > 85% alert | Node stops accepting hints/writes; operators add nodes or trigger tombstone compaction. |

---

## 11. Consistency & Correctness Choices

| Config (`N=3`) | `W + R > N`? | Behavior | Use Case |
| :--- | :--- | :--- | :--- |
| `W=2, R=2` | **Yes (`4 > 3`)** | Strong quorum consistency (with LWW/Vector Clocks) + tolerates 1 node down | User profiles, balances |
| `W=1, R=1` | No (`2 <= 3`) | Lowest latency, highest availability, eventual consistency | Session cache, view counters |
| `W=3, R=1` | **Yes (`4 > 3`)** | Fast reads, slow writes (breaks if 1 node down) | Read-heavy config |

---

## 12. Security & Abuse Prevention

1. **Encryption:** TLS 1.3 for client-to-node and inter-node replication; AES-256-GCM at rest for SSTables and WAL.
2. **Value Size & Key Bombs:** Enforce hard limits (`key <= 4 KB`, `value <= 1 MB`) at coordinator to prevent OOM during MemTable/network serialization.

---

## 13. Observability & SLOs

| SLI | SLO Target | Alert Threshold |
| :--- | :--- | :--- |
| Single-Key `get`/`put` (`p99`) | `<= 10 ms` | `> 20 ms` over 5 min |
| Availability (`W=2, R=2`) | `99.99%` | `< 99.95%` |
| Pending Compaction Tasks / L0 Files | `< 8` L0 SSTables | `> 16` L0 SSTables (write stall imminent) |
| Hinted Handoff Queue Size | `< 1 GB` / node | `> 10 GB` (indicates prolonged node outage) |

---

## 14. Cost & Efficiency

- **Dominant Cost:** NVMe SSD storage (`300–450 TB`) and inter-AZ network replication (`RF=3` triples cross-AZ traffic if replicas aren't rack/AZ-aware).
- **Optimization:** Use **ZSTD/LZ4** block compression on SSTables (typically `2x–3x` savings), **Bloom filters** to avoid wasted NVMe reads, and **shard-per-core** (C++/Seastar) to maximize CPU efficiency.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Option | Alternative | Why Chosen |
| :--- | :--- | :--- | :--- |
| **Storage Engine** | LSM-Tree (RocksDB/SSTable) | B-Tree (InnoDB/LMDB) | Sequential WAL + MemTable absorbs heavy writes without random disk seeks. |
| **Replication Model** | Leaderless Quorum (`N/W/R`) | Raft / Multi-Raft (TiKV/etcd) | Higher write availability during partial failures (no leader election pause); Raft is better if strict linearizability/transactions are required. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Even with `W + R > N`, can you still get stale reads in a Dynamo-style store?</summary>

- **Yes!** Three reasons: (a) **Sloppy Quorum** writes to a fallback node `D`, so a read from `A, B` misses `D`; (b) **Concurrent writes** with LWW where clocks are skewed; (c) **Read before write completes** (non-linearizable partial quorum). If strict linearizability is required, use **Paxos/Raft** (e.g., etcd, TiKV, Spanner).
</details>

<details>
<summary>2. What is the "Zombie Data" (resurrection) bug with tombstones, and how do you prevent it?</summary>

- If node `C` was down during `delete(k)` and misses the tombstone, and `gc_grace_seconds` (e.g., 10 days) expires so `A` and `B` purge the tombstone, then when `C` comes back online, Merkle anti-entropy sees `C` has `k` and `A/B` don't—**resurrecting the deleted key!**
- **Fix:** Never bring a node back online after `> gc_grace_seconds` without wiping and re-bootstrapping it, and run periodic anti-entropy repairs more frequently than `gc_grace_seconds`.
</details>

<details>
<summary>3. Why use `Phi Accrual Failure Detector` instead of a fixed `5 s` heartbeat timeout?</summary>

- A fixed timeout either triggers false positives during GC/network jitter or reacts too slowly to real crashes. Phi Accrual tracks the distribution of recent heartbeat inter-arrival times and outputs a continuous suspicion score `Phi` (`Phi > 8` = likely dead), adapting automatically to network conditions.
</details>

<details>
<summary>4. How do you prevent a hot key from taking down a storage node?</summary>

- Storage nodes are poor at absorbing `500K QPS` on one key. Add an **in-memory read cache** (Redis/Memcached) or **client-side local cache** with short TTL, and use **key salting** for write-heavy counters.
</details>

<details>
<summary>5. How does Read Repair work without slowing down the client?</summary>

- Coordinator reads from all `N=3` replicas (or `R=2` + digest from the 3rd). It returns the newest value to the client **immediately** after `R` responses, then asynchronously pushes the winning version to any stale replica in the background.
</details>

---

## 17. Strong vs Weak Interview Answer

| Dimension | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Partitioning** | "Use `hash(key) % N`." | Explains why modulo breaks on node add/remove, uses **Consistent Hashing + Virtual Nodes** for even load and fast rebalance. |
| **Storage** | "Store keys in a SQL table or hash map." | Explains **LSM-Tree** (WAL -> MemTable -> SSTable -> Compaction + **Bloom Filters** + Tombstones). |
| **Failures & Consistency** | "Replicate to 3 nodes." | Explains `N/W/R` quorums, **Hinted Handoff**, **Read Repair**, **Merkle Trees**, and **Vector Clocks vs LWW**. |

---

## 18. Further Reading
- [Dynamo: Amazon's Highly Available Key-value Store (DeCandia et al., SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Apache Cassandra Architecture Documentation](https://cassandra.apache.org/doc/latest/cassandra/architecture/)
- [ScyllaDB Architecture (Shard-per-Core)](https://www.scylladb.com/product/technology/)

---

**Navigation:** [Prev: 02 Unique ID Generator](./02-unique-id-generator-snowflake-uuidv7.md) | [Module Index](./README.md) | [Next: 04 Multi-Channel Notification System](./04-notification-system-multi-channel.md)
