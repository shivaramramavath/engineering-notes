# Apache Cassandra & ScyllaDB (Component Deep Dive)

> Masterless, Dynamo-style wide-column databases combining consistent-hashing rings, tunable quorum consistency (`R + W > N`), and LSM-tree storage—with **ScyllaDB (2026.x)** re-architecting Cassandra in C++ using a **Seastar shard-per-core** shared-nothing engine and DynamoDB-compatible **Alternator** APIs.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage / Distributed NoSQL (AP / Tunable) |
| **Level** | Advanced |
| **Prerequisites** | [Data Storage](../02-data-storage/README.md), [Distributed Systems Theory](../04-distributed-systems-theory/README.md) |
| **Time to Read** | 30–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & The Problem It Solves](#1-what-it-is--the-problem-it-solves)
2. [How It Works Inside](#2-how-it-works-inside)
3. [Key Configuration & Design Decisions](#3-key-configuration--design-decisions)
4. [Scaling Behaviour (Where It Scales & Where It Stops)](#4-scaling-behaviour-where-it-scales--where-it-stops)
5. [Failure Modes & How to Survive Them](#5-failure-modes--how-to-survive-them)
6. [Behaviour Under Traffic Spikes](#6-behaviour-under-traffic-spikes)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Typical Technologies, Monitoring Signals & Cost Notes](#9-typical-technologies-monitoring-signals--cost-notes)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & The Problem It Solves

Single-primary relational databases hit a write ceiling and suffer failover downtime when a primary node or AZ fails.

**Apache Cassandra** (inspired by Amazon Dynamo + Google Bigtable) is a **masterless, peer-to-peer distributed wide-column store**. Every node is identical—any node can coordinate a read or write, and nodes can be added linearly without downtime.
- **ScyllaDB (2026.x):** A drop-in C++ replacement for Cassandra built on the **Seastar** asynchronous **shard-per-core** framework. Each CPU core owns its own RAM, NVMe I/O queues, and network buffers with zero shared locks and **zero JVM Garbage Collection pauses**—delivering 5x–10x lower p99 latency and higher throughput per node. ScyllaDB also supports Amazon DynamoDB APIs natively via **Alternator** + **Alternator Streams** (CDC).

---

## 2. How It Works Inside

```mermaid
flowchart LR
    Client["Client (Token-Aware Driver)"] -->|"CQL / Alternator"| Coord["Coordinator Node"]
    Coord -->|"Murmur3(PK) -> Ring"| N1["Replica 1 (CommitLog -> Memtable -> SSTable)"]
    Coord -->|"Async/Quorum"| N2["Replica 2"]
    Coord -->|"Async/Quorum"| N3["Replica 3"]
    N1 -.->|"Background"| Comp["Compaction (STCS / LCS / TWCS)"]
```

**Legend:** Token-aware drivers route requests directly to a replica owning `Murmur3(partition_key)`. Writes append sequentially to a `CommitLog` and an in-memory `Memtable`, flushing to immutable `SSTable` files on disk.

### Core Mechanics
1. **Consistent Hashing & Vnodes:** Partition keys are hashed (`Murmur3`) onto a 64-bit token ring. Each physical node owns multiple virtual nodes (vnodes) or tablets (ScyllaDB Tablets) for even load distribution and fast rebalancing.
2. **Tunable Consistency (`R + W > N`):**
   - For `RF = 3`, `LOCAL_QUORUM` (`W = 2, R = 2`) gives strong consistency within a datacenter while surviving 1 node outage.
   - `ONE` / `LOCAL_ONE` maximizes availability and lowers latency at the cost of stale reads.
3. **LSM-Tree Write Path:**
   - Writes never do random disk seeks: append to **CommitLog** + insert into **Memtable** $\rightarrow$ ACK!
   - When full, Memtables flush to immutable **SSTables** (with Bloom filters + partition index/summary).
   - **Reads** check Memtable + Bloom filters across relevant SSTables and merge results (last-write-wins via timestamp).
4. **Compaction Strategies:**
   - **STCS (Size-Tiered):** Good for write-heavy workloads, but requires **50% free disk space** headroom for major/large compactions.
   - **LCS (Leveled):** Keeps read amplification low (90% of reads hit 1 SSTable) and needs only ~10–20% disk headroom, at higher write/I/O cost.
   - **TWCS (Time-Window):** Ideal for time-series/TTL data; drops entire expired time-window SSTables with zero compaction overhead.
5. **ScyllaDB Shard-Per-Core (Seastar):** Pins 1 thread per physical core; cross-core communication uses lockless SPSC queues, and ScyllaDB manages its own user-space I/O scheduler and cache instead of relying on the Linux page cache.

---

## 3. Key Configuration & Design Decisions

| Decision / Parameter | Recommended Practice | Why It Matters |
| :--- | :--- | :--- |
| **Data Modeling** | **Query-first** (1 table per query pattern) | No server-side `JOIN`s; partition key determines node placement, clustering key determines sort order on disk. |
| **Partition Size** | Keep partitions `< 100 MB` (`< 100k` rows) | Huge partitions cause OOM/GC pauses (Cassandra) and slow repairs/compactions. Use **bucketing** `(tenant_id, YYYY-MM-DD)`. |
| **Consistency Level** | `LOCAL_QUORUM` (R & W) with `RF = 3` | Balances strong local consistency with multi-AZ fault tolerance. |
| **Compaction Strategy** | `TWCS` (time-series), `LCS` (read-heavy), `STCS` (default write-heavy) | Picking the wrong strategy causes either 10x read amplification or disk-full failures. |
| **Tombstone Grace** | Tune `gc_grace_seconds` (default 10 days) | Must exceed your repair interval to avoid **zombie data** resurrection, but lower values reclaim deleted space sooner. |

### Sizing & Capacity Math (Worked Example)
Suppose we store **50 TB** of raw user-activity data with **Replication Factor = 3** using **STCS** compaction:
- **Replicated data:** $50\text{ TB} \times 3 = \mathbf{150\text{ TB}}$.
- **Disk headroom (STCS needs ~50% free space for large compactions):** $150\text{ TB} \times 2 = \mathbf{300\text{ TB}}$ total NVMe provisioned.
- **Node count (using 8 TB NVMe nodes, e.g. `i3en` / `i4i`):** $300\text{ TB} / 8\text{ TB} \approx 37.5 \rightarrow \mathbf{39\text{ nodes}}$ (multiple of 3 across 3 AZs = 13 nodes/AZ).
- *(With ScyllaDB + `LCS` or `TWCS`, 20% headroom suffices: $150 \times 1.25 = 187.5\text{ TB}$, plus ScyllaDB's higher CPU efficiency often cuts node count by 3x–5x compared to JVM Cassandra).*

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Write & Storage Scaling:** Scales **linearly** across hundreds or thousands of nodes (Apple, Netflix, Discord run multi-thousand-node clusters).
- **Multi-Region Active-Active:** Built-in asynchronous cross-DC replication (`NETWORK_TOPOLOGY_STRATEGY`) lets users read/write locally (`LOCAL_QUORUM`) in US and EU simultaneously.
- **Where It Stops:**
  1. **Hot Partition:** All writes/reads for `(celebrity_id)` hit the exact same 3 replica nodes—adding 100 nodes does nothing.
  2. **Deletes / Queue-like Patterns:** Deleting rows creates **Tombstones** (markers). Scanning across 100,000 tombstones to find 10 live rows causes severe read timeouts (`TombstoneOverwhelmingException`).
  3. **Full-Table Scans / Unindexed `ALLOW FILTERING`:** Scatters queries to every node in the ring, destroying cluster latency.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Mechanism | Mitigation |
| :--- | :--- | :--- |
| **Tombstone Storm** | Using Cassandra as a queue (frequent `DELETE`s or short TTLs without `TWCS`) piles up millions of tombstones; reads stall scanning dead cells. | Never use Cassandra/Scylla as a job queue; use **TWCS** for TTL time-series data and run periodic repairs. |
| **JVM GC Pauses (Cassandra)** | Large Memtables or wide-partition reads trigger Stop-The-World GC pauses, causing node gossip timeouts and cascading coordinator retries. | Use **ScyllaDB** (C++, zero GC) or tune Cassandra G1GC/ZGC with bounded partition sizes. |
| **Anti-Entropy Repair Overload** | Running full `nodetool repair` saturates disk/network with Merkle tree streaming, spiking p99 latency. | Use **incremental / sub-range repairs** (Cassandra Reaper) or **ScyllaDB Manager** with bandwidth throttling. |
| **Zombie Data Resurrection** | A node is down longer than `gc_grace_seconds` (10 days), misses a `DELETE` tombstone, and rejoins—resurrecting deleted rows on read repair. | Never let a dead node stay offline `> gc_grace_seconds` without replacing/re-bootstrapping it. |

---

## 6. Behaviour Under Traffic Spikes

- **10x Write Spike:** LSM-tree sequential `CommitLog` + `Memtable` absorbs 10x write bursts effortlessly at sub-millisecond server latency—until **compaction** falls behind and pending SSTables accumulate.
- **100x Spike / Hot-Partition Stampede:**
  - **Symptom:** A viral partition (`partition_key = "live_event_1"`) hammers 3 nodes at 100x QPS; compaction backs up; coordinator queues fill; speculative retries amplify load 2x–3x.
  - **Defense:**
    1. **Write-Time Bucketing / Salting:** Split hot partitions across $K$ buckets: `(event_id, bucket_0..9)` and scatter-gather on read.
    2. **Token-Aware + Rack-Aware Drivers:** Eliminate extra coordinator hops and cross-AZ traffic.
    3. **ScyllaDB Workload Prioritization & Admission Control:** Built-in I/O scheduler separates compaction I/O from live CQL queries and sheds excess requests cleanly instead of OOMing.
    4. **L1 Cache (Redis/Memcached):** Put a read-through cache in front of hot read partitions (e.g., Discord's read-coalescing data services in front of ScyllaDB).

---

## 7. Trade-Offs & Alternatives

| Dimension | Apache Cassandra | ScyllaDB (2026.x) | Amazon DynamoDB |
| :--- | :--- | :--- | :--- |
| **Runtime & Tail Latency** | JVM (GC pauses under heavy load) | C++ Seastar shard-per-core (`< 2 ms` p99) | Fully managed serverless |
| **Operational Overhead** | High (GC tuning, compaction, repairs) | Medium (automated I/O tuning, Tablets) | Zero (AWS-managed) |
| **APIs** | CQL | CQL + **Alternator** (DynamoDB) + Streams | DynamoDB API + Streams |
| **Cost at Scale** | Moderate (high node count) | **Lowest** at sustained high QPS/TB | Expensive at steady high throughput |

---

## 8. When to Use (and When NOT to Use)

- **Use Cassandra / ScyllaDB when:** You need massive, linearly scalable **write throughput**, **multi-region active-active** availability, predictable single-digit-ms key-range reads (messaging history, IoT/time-series, user activity feeds, feature stores), and zero single points of failure.
- **Do NOT use Cassandra / ScyllaDB when:**
  - You need **ad-hoc SQL queries, joins, or ACID multi-row transactions** (use PostgreSQL/MySQL/CockroachDB).
  - Your dataset is small (`< 1 TB`) and fits comfortably on a single Postgres/MySQL primary.
  - Your workload is **delete-heavy / queue-like** (use Kafka, RabbitMQ, or SQS).

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** Apache Cassandra 5.0 (SAI indexes, Accord), ScyllaDB 2026.x (`Alternator`, Tablets), Cassandra Reaper, DataStax Astra.
- **Golden Monitoring Signals:**
  - `PendingCompactions` & `SSTablesPerRead` (if > 4–5, compaction is falling behind).
  - `TombstonesScanned` per read (alert if > 1,000).
  - `DroppedMutations` / `ReadTimeouts` / `WriteTimeouts`.
  - Disk utilization (keep `< 50%` for STCS, `< 80%` for LCS/TWCS).
  - `Hints` count (accumulating hints indicate unreachable replicas).
- **Cost Notes:** ScyllaDB's shard-per-core C++ engine typically replaces a 30-node JVM Cassandra cluster with 5–8 ScyllaDB nodes, cutting cloud compute/licensing and cross-AZ costs dramatically.

---

## 10. Interview Questions

<details>
<summary>1. Why can't you do arbitrary `WHERE` queries or `JOIN`s in Cassandra/ScyllaDB?</summary>

Data is physically partitioned across nodes by `Murmur3(partition_key)` and sorted on disk by `clustering_key`. Filtering on an unindexed non-partition column would require scattering the query to **every node and every SSTable** in the cluster, destroying latency and throughput. Instead, you **denormalize** and design one table per query pattern.
</details>

<details>
<summary>2. What is a "Tombstone" in Cassandra, and how does it cause production outages?</summary>

Because SSTables are **immutable**, `DELETE` (or TTL expiration) cannot erase bytes in place—it writes a **tombstone** marker. On reads, Cassandra must read and merge tombstones with live cells until compaction permanently purges them (after `gc_grace_seconds`). If a workload deletes millions of rows in one partition, reads scan millions of tombstones and time out.
</details>

<details>
<summary>3. How does ScyllaDB achieve 5x–10x lower p99 latency than Apache Cassandra on the same hardware?</summary>

ScyllaDB is written in C++ on the **Seastar** **shard-per-core** framework: each CPU core runs an isolated event loop owning its own memory, network queues, and NVMe I/O—eliminating JVM Garbage Collection pauses, cross-thread lock contention, and OS page-cache thrashing.
</details>

<details>
<summary>4. With `RF = 3` and `LOCAL_QUORUM` (`W=2, R=2`), what happens if 2 of 3 replicas in an AZ go down?</summary>

Writes and reads with `LOCAL_QUORUM` **fail immediately** with `UnavailableException` because only 1 replica is reachable (cannot reach quorum of 2). This is the CAP theorem in action: `LOCAL_QUORUM` chooses consistency over availability when > 1 replica is lost. (If availability is paramount, clients can downgrade to `LOCAL_ONE` or `EACH_QUORUM` depending on topology).
</details>

<details>
<summary>5. How do you model a chat/messaging inbox in Cassandra/ScyllaDB to avoid unbounded partition growth?</summary>

Never key solely by `(channel_id)`—a busy channel will exceed the 100 MB partition limit. Instead, **bucket by time**: `PRIMARY KEY ((channel_id, bucket_month), message_id)` with `CLUSTERING ORDER BY (message_id DESC)`. Each month (or 10-day bucket) creates a fresh bounded partition while keeping recent messages contiguous on disk.
</details>

---

## 11. Further Reading
- [Apache Cassandra Documentation](https://cassandra.apache.org/doc/latest/)
- [ScyllaDB Architecture & Seastar](https://www.scylladb.com/product/technology/)
- [Dynamo Paper (DeCandia et al., SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)

---

**Navigation:** [Prev: 07 RabbitMQ & NATS](./07-rabbitmq-and-nats.md) | [Module Index](./README.md) | [Next: 09 Elasticsearch & OpenSearch](./09-elasticsearch-and-opensearch.md)
