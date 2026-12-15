# Wide-Column Stores

> Wide-column stores (Bigtable, Cassandra, ScyllaDB) combine a distributed hash ring with sorted per-partition SSTables, delivering linear horizontal write scaling and fast range scans within a partition—provided you design tables around your exact query patterns.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [Key-Value Stores](./02-key-value-stores.md), [Back-of-the-Envelope Estimation](../00-foundations/03-back-of-the-envelope-estimation.md) |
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
- **Plain-English Definition:** A wide-column store is a two-level map: `PartitionKey -> (ClusteringKey -> Columns)`. The **partition key** hashes you to a specific node/replica set, and the **clustering key** keeps rows sorted on disk inside that partition for fast range slices.
- **Formal Precision:** Originating with Google's **Bigtable (2006)** paper (`(row, column, timestamp) -> value`), open-source engines like **Apache Cassandra** and **ScyllaDB** (a C++ shard-per-core rewrite compatible with Cassandra CQL and DynamoDB `Alternator`) use leaderless ring topologies, LSM-tree SSTables, and tunable consistency (`ONE`, `LOCAL_QUORUM`, `ALL`).
- **Why It Exists:** Pure KV stores cannot scan "the last 50 messages in chat room X," while RDBMSs struggle to absorb 500k+ sustained writes/sec across multi-DC clusters without complex manual sharding. Wide-column stores give you both sorted range scans *within* a partition and leaderless linear write scaling.

---

## 2. Intuition & Mental Model
Think of a **library of sorted filing drawers**:
- **Partition Key (`room_id`)** picks which **drawer** (and which 3 server copies) holds your data.
- **Clustering Key (`message_timestamp DESC`)** keeps every folder inside that drawer **pre-sorted** from newest to oldest.
- Opening one drawer and grabbing the top 50 folders is `O(1)` seek + sequential read. Asking "find all folders across *all* drawers mentioning `Alice`" forces you to open every drawer in every building (a full cluster scatter-gather).

---

## 3. How It Works Inside

```mermaid
flowchart LR
    Client[CQL / Alternator Client] --> Coord[Coordinator Node]
    Coord --> R1[Replica 1: CommitLog + Memtable]
    Coord --> R2[Replica 2: CommitLog + Memtable]
    Coord --> R3[Replica 3: CommitLog + Memtable]
    R1 -->|Flush| SST1[(Sorted SSTables + Tombstones)]
    SST1 -->|Compaction| SST2[(Merged SSTables)]
```

*Legend:* `Coordinator` = any node (or token-aware driver) routing by `hash(partition_key)`; `CommitLog` = sequential WAL; `SSTables` = immutable sorted files merged by background compaction.

1. **Bigtable vs Cassandra/ScyllaDB:** Bigtable uses a single-master metadata architecture (`Chubby` + Tablet Servers on GFS/Colossus) with strong single-row consistency. Cassandra/ScyllaDB use a **leaderless** gossip ring where any node can coordinate a write.
2. **Write Path:** Append to `CommitLog` (sequential disk write) + write to `Memtable` (in-memory skip list/tree). Zero random reads on write!
3. **Deletes as Tombstones:** Because SSTables are immutable, `DELETE` does not erase bytes immediately—it writes a **tombstone** marker with a timestamp. Old data and tombstones are only reclaimed during **compaction** after `gc_grace_seconds`.
4. **ScyllaDB Architecture:** Eliminates JVM GC pauses by running in C++ on Seastar's **shard-per-core** shared-nothing model (one thread pinned per CPU core, async DMA I/O, own memory & cache), cutting tail-latency spikes dramatically compared to JVM Cassandra.

---

## 4. Worked Math / Estimation / Simulation
Consider a **10-node** Cassandra/ScyllaDB cluster with Replication Factor `RF = 3` absorbing **50,000 logical writes/sec**:
- **Per-Node Replica Write Load:**
  $$\text{Replica Writes/s/Node} = \frac{50{,}000 \times 3}{10} = 15{,}000\text{ writes/s/node}$$
  Because writes are sequential (`CommitLog` + `Memtable`), modern NVMe nodes handle this easily—until compaction falls behind.
- **Partition Size Guardrail:** Keeping partitions under `~100 MB` (or `< 100,000` rows) avoids compaction memory spikes and repair timeouts. If a chat room receives `1,000` messages/day at `500 B` each (`500 KB/day`), a single unbounded partition hits `100 MB` in `~200 days`—so we **bucket** the partition key as `(room_id, year_month)` to cap every partition at `~15 MB`.
- **Quorum Latency (`LOCAL_QUORUM`):** With `RF = 3`, `LOCAL_QUORUM = floor(3/2) + 1 = 2` replicas in the local DC. The coordinator returns as soon as the **fastest 2 of 3** replicas ack, masking a slow/GC-paused 3rd node.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Scale | Cluster & Data Model | Read/Write Path | What Saturates First |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 3 nodes (`RF=3`), `LOCAL_QUORUM` | Query-first table design; 1 table per access pattern | JVM GC pauses (Cassandra) or unbucketed large partitions |
| **10x** | 10–30 nodes, token-aware drivers | Time-bucketing partition keys; `LeveledCompaction` for read-heavy, `TimeWindowCompaction` for TTL time-series | Disk compaction I/O bandwidth, repair CPU/network overhead |
| **100x** | Multi-DC rings (100+ nodes) or ScyllaDB NVMe clusters | Rack/AZ-aware `NetworkTopologyStrategy`; separate analytical Spark/Presto reads | **Tombstone storms**, hot partitions, cross-DC repair bandwidth |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Tombstone Storm** | Read timeouts (`ReadTimeoutException`) on small result sets | Scanning a partition with 100k+ deleted/TTL-expired rows before finding 10 live rows | Use `TWCS` + TTL instead of `DELETE`, avoid `null` inserts (which create tombstones), set `tombstone_failure_threshold` |
| **Hot Partition Spike** | 1–3 nodes (replicas of hot key) at 100% CPU; others idle | Viral user/event hashes to one partition | Add time/hash bucket to partition key (`(tenant, bucket)`), cache hot reads in Redis |
| **Compaction Backlog** | Disk fills to 90%+, read latency degrades 5x–10x | Sustained write spike outpaces SSTable compaction | Keep disk utilization `< 50%` (for Size-Tiered Compaction), throttle ingestion or scale out nodes |
| **Repair / Streaming Overload** | Node P99 latency spikes during anti-entropy repair | Full-range Merkle tree repair saturates disk and NIC | Use incremental/sub-range repair during off-peak hours; cap streaming throughput |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **ScyllaDB** | No JVM GC pauses, shard-per-core C++, DynamoDB + CQL APIs | Higher per-core memory/NVMe tuning discipline | Ultra-low P99 latency at `100k–1M+` ops/s |
| **Apache Cassandra** | Mature ecosystem, battle-tested multi-DC leaderless | JVM GC tuning, operational complexity of compactions/repairs | Massive write-heavy workloads, multi-DC active-active |
| **Google Bigtable / HBase** | Strong single-row consistency, automatic tablet splitting | Single-master metadata bottleneck/operational footprint | Internal GCP/Hadoop ecosystems, wide sparse analytics |
| **PostgreSQL / Vitess** | Full SQL, joins, ACID transactions | Lower raw unsharded write ceiling, schema rigidity | Complex relational integrity & ad-hoc queries |

---

## 8. When to Use (and When NOT to Use)
- **Use a Wide-Column Store when:** You have massive write throughput (`50k–1M+` writes/s), predictable query patterns keyed by `(partition_key, clustering_key)`, multi-DC active-active availability requirements, or time-ordered per-entity feeds.
- **Do NOT use a Wide-Column Store when:** You need ad-hoc `WHERE` filters on arbitrary columns, multi-row ACID joins, frequent `UPDATE`/`DELETE` mutations (tombstone overhead), or small datasets (`< 1 TB`) where a single Postgres node is simpler and cheaper.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between a Partition Key and a Clustering Key?</summary>

- **Concise Answer:** The Partition Key is hashed to determine *which nodes* store the data; the Clustering Key determines the *sorted physical order* of rows inside that partition on disk.
- **Go Deeper:** A query must always supply the full Partition Key (via `=`) to avoid a full-cluster scan, and can then perform efficient range queries (`>`, `<`, `ORDER BY`) on the Clustering Key.
- **Common Trap:** Putting a high-cardinality unique ID as the *only* column in the primary key when you actually need range scans—then every partition has 1 row and you lose clustering benefits.
</details>

<details>
<summary>2. [Intermediate] Why do deletes in Cassandra/ScyllaDB actually slow down reads?</summary>

- **Concise Answer:** Deletes write a **tombstone** marker into a new SSTable rather than erasing old SSTables in place. Subsequent reads must scan and discard all those tombstones until compaction finally purges them.
- **Go Deeper:** Even inserting `null` for a column creates a cell-level tombstone! Queue-like patterns ("insert then delete") are an anti-pattern in LSM wide-column stores.
- **Common Trap:** Using Cassandra as a job queue—it accumulates millions of tombstones and eventually times out on `SELECT * LIMIT 10`.
</details>

<details>
<summary>3. [Intermediate] Why is disk usage kept below 50% with Size-Tiered Compaction Strategy (STCS)?</summary>

- **Concise Answer:** STCS merges several similarly sized SSTables into one giant SSTable, requiring temporary free disk space equal to the size of the largest SSTables being merged—up to 50% of disk capacity.
- **Go Deeper:** `LeveledCompactionStrategy` (LCS) keeps SSTables in fixed-size chunks (e.g., 160 MB), needing only ~10% headroom, at the cost of higher write amplification.
- **Common Trap:** Filling a Cassandra node to 85% disk—compaction fails, SSTables pile up, and reads degrade to scanning hundreds of files.
</details>

<details>
<summary>4. [Advanced] How does ScyllaDB eliminate Cassandra's tail-latency spikes?</summary>

- **Concise Answer:** ScyllaDB is written in C++ using the Seastar framework with a shared-nothing **shard-per-core** architecture, eliminating JVM garbage collection pauses and cross-thread lock contention.
- **Go Deeper:** Each CPU core owns its own memory slice, NVMe I/O queues, and network connections, communicating via lock-free message passing—delivering consistent sub-millisecond to single-digit-millisecond P99 latency even under compaction.
- **Common Trap:** Assuming ScyllaDB eliminates data-modeling mistakes—a hot partition or tombstone storm still saturates the owning core.
</details>

<details>
<summary>5. [Advanced] How do you design a Discord/Slack message table in Cassandra to avoid unbounded partitions?</summary>

- **Concise Answer:** Use a composite partition key `(channel_id, bucket)` where `bucket` is a time window (e.g., `YYYY-MM` or fixed 10-day window), and `message_id` (Snowflake/TimeUUID) as the clustering key `DESC`.
- **Go Deeper:** Recent messages always hit the current bucket; scrolling further back queries `bucket - 1` sequentially without ever letting any partition grow past `~50–100 MB`.
- **Common Trap:** Partitioning by `channel_id` alone—a popular channel with 10M messages becomes a multi-GB hot partition that breaks compaction and node repair.
</details>

---

## 10. Further Reading
- [Bigtable: A Distributed Storage System for Structured Data (OSDI 2006)](https://static.googleusercontent.com/media/research.google.com/en//archive/bigtable-osdi06.pdf)
- [Apache Cassandra Architecture Docs](https://cassandra.apache.org/doc/latest/cassandra/architecture/overview.html)
- [ScyllaDB Architecture (Shard-per-Core)](https://www.scylladb.com/)

---

**Navigation:** [Prev: 02 Key-Value Stores](./02-key-value-stores.md) | [Module Index](./README.md) | [Next: 04 Graph Databases](./04-graph-databases.md)
