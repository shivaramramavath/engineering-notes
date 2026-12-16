# ClickHouse (Component Deep Dive)

> Column-oriented OLAP database built for sub-second analytical aggregations over billions of rows, using MergeTree immutable parts, sparse primary indexes, and vectorized execution—while trading away fast single-row mutations and high-concurrency point lookups.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage / Analytics (OLAP) |
| **Level** | Advanced |
| **Prerequisites** | [Data Storage](../02-data-storage/README.md), [Distributed Systems Theory](../04-distributed-systems-theory/README.md) |
| **Time to Read** | 25–35 minutes |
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

Row-oriented OLTP databases (PostgreSQL, MySQL) store all columns of a row contiguously on disk. Reading `SUM(revenue)` across 1 billion rows forces the engine to load every column (names, JSON blobs, timestamps) into page cache, saturating disk I/O and CPU.

**ClickHouse** is an open-source, shared-nothing **columnar OLAP DBMS** designed to scan and aggregate billions of rows in milliseconds. It solves three core problems:
- **I/O amplification:** Queries read *only* the referenced columns, compressed 5x–15x via type-specific codecs (LZ4, ZSTD, Delta, Gorilla).
- **Ingestion throughput without locking:** Writes append immutable sorted **data parts** (`MergeTree`) in the background, sustaining millions of rows/sec per node.
- **CPU efficiency:** Vectorized execution processes column arrays in tight SIMD-friendly loops rather than row-by-row volcano iterators.

---

## 2. How It Works Inside

ClickHouse's storage heart is the **MergeTree** engine family (and `ReplicatedMergeTree` coordinated via ClickHouse Keeper or ZooKeeper).

```mermaid
flowchart LR
    Ingest["Batch Insert (10k-100k rows)"] --> Part1["Immutable Part A (Sorted by ORDER BY)"]
    Ingest --> Part2["Immutable Part B (Sorted by ORDER BY)"]
    Part1 --> Merger["Background Merge Thread"]
    Part2 --> Merger
    Merger --> Merged["Larger Sorted Part C"]
    Query["SELECT ... WHERE ts >= T"] --> PK["Sparse Primary Index (1 mark / 8,192 rows)"]
    PK --> Granules["Read Matching Column Granules (.bin)"]
    Granules --> Vec["Vectorized SIMD Execution"]
```

**Legend:**
- **Immutable Parts:** Every `INSERT` creates a new directory (part) containing per-column `.bin` files, mark files (`.mrk2`), and a sparse `primary.idx`.
- **Granules (8,192 rows default):** The smallest unit of data read into memory; the sparse primary index stores **one entry per granule** (not per row), keeping the entire primary index in RAM.
- **Background Merges:** Asynchronous threads compact small parts into larger sorted parts, applying engine-specific logic (`ReplacingMergeTree` deduplication, `SummingMergeTree` pre-aggregation, `TTL` expiration).

### Query Execution Pipeline
1. **Partition pruning:** Drops entire partitions (e.g., `toYYYYMM(ts)`) before opening files.
2. **Primary key binary search:** Uses `primary.idx` in RAM to find the range of granules matching the `ORDER BY` prefix.
3. **Data skipping indexes (optional):** Bloom filters or min-max indexes skip granules on non-PK columns.
4. **Vectorized scan & aggregation:** Streams compressed blocks from NVMe/S3, decompresses into CPU L1/L2-sized vectors, and aggregates in parallel across all cores.

---

## 3. Key Configuration & Design Decisions

| Decision | Options & Guidance | Impact |
| :--- | :--- | :--- |
| **`ORDER BY` (Sorting Key)** | Lowest-to-highest cardinality filter columns first (e.g., `(tenant_id, event_type, ts)`) | Determines granule pruning; wrong order causes full-partition scans |
| **`PARTITION BY`** | Coarse buckets (`toYYYYMM(ts)` or `toYYYYMMDD(ts)`); keep `< 1,000` partitions/table | Too many partitions explode part counts and Keeper metadata |
| **Index Granularity** | Default `8192` rows; lower (`1024–4096`) only for needle-in-haystack point lookups | Smaller granularity increases `primary.idx` RAM and `.mrk2` overhead |
| **Compression Codec** | `LZ4` (default, fast) vs `ZSTD(1–3)` (smaller) vs `Delta + ZSTD` (monotonic timestamps) | `ZSTD` saves 30–50% disk at ~2x CPU decode cost |
| **Mutation Strategy** | Avoid `ALTER TABLE ... UPDATE/DELETE`; use `ReplacingMergeTree` + `FINAL` or partition drops | Synchronous mutations rewrite entire parts across all replicas |

### Worked Sizing Math
Assume **10 billion log rows**, average **1 KiB/row raw**, **8,192 rows/granule**, and **64 B per primary-index mark**:
- **Number of granules (marks):** $\lceil 10^{10} / 8{,}192 \rceil = 1{,}220{,}704$ marks.
- **Primary index RAM:** $1{,}220{,}704 \times 64\text{ B} \approx 74.5\text{ MiB}$ (easily fits in RAM).
- **Storage footprint:** $10^{10} \times 1\text{ KiB} = 9.31\text{ TiB}$ raw; at **10x** columnar compression, **0.93 TiB** on disk (plus ~2x–3x replica factor = **1.9–2.8 TiB** cluster-wide).

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Vertical scaling (very strong):** ClickHouse saturates 64–128 CPU cores, NVMe RAID, and 100 Gbps NICs on a single node via lock-free parallel pipelines.
- **Horizontal scaling:**
  - **Sharding** (`Distributed` table) scales write throughput and storage linearly across shards.
  - **Replication** (`ReplicatedMergeTree`) scales read QPS linearly across replicas.
- **Where it stops:**
  - **High-QPS point queries (>10k–50k QPS):** Even with granule pruning, reading an 8,192-row granule per lookup wastes CPU/IOPS compared to Redis or DynamoDB.
  - **High-concurrency small `INSERT`s:** More than ~5–10 inserts/sec per table creates thousands of tiny parts, triggering `Too many parts (300)` errors.
  - **Cross-shard `JOIN`s:** Distributed joins broadcast or shuffle large tables over the network, exhausting RAM (`Memory limit exceeded`).

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Root Cause | Mitigation |
| :--- | :--- | :--- |
| **`Too many parts` (Write Rejection)** | Client sends 1-row or micro-batch inserts faster than background merges can compact | Batch inserts to **10k–100k rows** (or buffer via Kafka / ClickHouse `async_insert=1`) |
| **OOM on `GROUP BY` / `JOIN`** | High-cardinality `GROUP BY` hash table exceeds `max_memory_usage` | Set `max_bytes_before_external_group_by` to spill to disk; cap `max_concurrent_queries` |
| **Keeper / ZooKeeper Lag** | Excessive parts or >100k tables/partitions overwhelm Raft metadata | Coarsen `PARTITION BY`; use dedicated **ClickHouse Keeper** nodes on NVMe |
| **Replication Queue Stall** | Replica falls behind on fetches/merges after disk full or network blip | Monitor `system.replication_queue`; isolate storage I/O and keep 20–30% disk headroom for merges |

---

## 6. Behaviour Under Traffic Spikes

- **10x Ingestion Spike:**
  - If batched (e.g., via Kafka consumer or `async_insert`), ClickHouse absorbs 10x rows/sec smoothly until disk write bandwidth or background merge CPU saturates.
  - If unbatched (10x more HTTP `INSERT` requests/sec), part count crosses the `parts_to_delay_insert` (default 150) and `parts_to_throw_insert` (default 300) thresholds within seconds, failing writes with `HTTP 500 / Code 252`.
- **100x Query Spike (Flash Crowd / Dashboard Storm):**
  - ClickHouse is **CPU- and memory-bound** on analytical scans, not connection-bound. 100x concurrent heavy queries thrash CPU caches, cause OOM kills, and trigger client **retry storms** that amplify load further.
  - **Surviving 10x/100x:**
    1. Put a **query-result cache** (`use_query_cache = 1` or Redis) in front of repeated dashboard queries.
    2. Enforce `max_concurrent_queries` and per-user `max_execution_time` + `max_memory_usage` quotas.
    3. Use **materialized views** (`AggregatingMergeTree`) to pre-aggregate hot rollups so dashboards scan thousands of rows instead of billions.
    4. Separate **ingestion replicas** from **ad-hoc query replicas** so heavy user queries never starve background merges.

---

## 7. Trade-Offs & Alternatives

| Engine | Strengths | Weaknesses vs ClickHouse |
| :--- | :--- | :--- |
| **ClickHouse** | Fastest raw scan/aggregation, simple operational model, strong SQL | Weak ACID transactions, poor row-level updates, limited cross-shard joins |
| **Apache Druid** | Built-in Kafka ingestion, high-concurrency sub-second slice-and-dice | Heavier JVM/ZooKeeper footprint; weaker ad-hoc SQL & joins |
| **Apache Pinot** | Optimized for high-QPS user-facing analytics (star-tree indexes) | More moving parts (Controller, Broker, Server, Helix/ZK) |
| **DuckDB** | Zero-ops embedded OLAP, reads Parquet/S3 directly | Single-node only; not a multi-tenant concurrent serving cluster |

---

## 8. When to Use (and When NOT to Use)

**Use ClickHouse when:**
- Ingesting append-heavy event/log/metric/telemetry streams at 100k–10M+ rows/sec.
- Running analytical `GROUP BY`, funnel, time-series, and observability queries over billions of rows.
- You can tolerate eventual deduplication (`ReplacingMergeTree`) and batched writes.

**Do NOT use ClickHouse when:**
- You need ACID multi-row transactions, frequent `UPDATE`/`DELETE` by primary key, or foreign-key integrity (use PostgreSQL/CockroachDB).
- You need >50k QPS single-row key-value lookups at `< 5 ms` p99 (use Redis/DynamoDB/Cassandra).

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** ClickHouse Server, ClickHouse Keeper (C++ Raft replacement for ZooKeeper), `chproxy` (HTTP proxy/caching), Vector/FluentBit/Kafka Connect for batched ingestion.
- **Key Metrics:**
  - `PartsCount` / `MaxPartCountForPartition` (alert > 150)
  - `BackgroundMergesAndMutationsPoolTask` (merge saturation)
  - `MemoryTracking` vs `max_server_memory_usage`
  - `ReplicationQueueSize` and `AbsoluteDelay` (replica lag)
  - `QueryMemoryLimitExceeded` rate
- **Cost Notes:** 10x compression + NVMe (or S3-backed `Zero-Copy` / SharedMergeTree) makes ClickHouse 5x–10x cheaper per TB than Elasticsearch/OpenSearch for log and event analytics.

---

## 10. Interview Questions

<details>
<summary>1. Why does ClickHouse fail if you send 1,000 single-row INSERTs per second, and how do you fix it?</summary>

Each `INSERT` creates an immutable part directory with column files, marks, and a primary index. Background merge threads cannot compact 1,000 tiny parts/sec fast enough, hitting `parts_to_throw_insert` (300 parts in a partition). Fix by batching 10k–100k rows per `INSERT`, buffering in Kafka, or enabling `async_insert=1` so the server buffers small inserts in memory before flushing parts.
</details>

<details>
<summary>2. How does ClickHouse's sparse primary index work, and why isn't it unique?</summary>

Data within each part is sorted by `ORDER BY`, and the primary index (`primary.idx`) stores only **1 entry every 8,192 rows** (one granule). Because it's sparse, it stays in RAM even for tens of billions of rows, and it does **not** enforce uniqueness—multiple rows can share the same `ORDER BY` key.
</details>

<details>
<summary>3. How do you handle updates and deletes (e.g., GDPR deletion or mutable order status) in ClickHouse?</summary>

Avoid frequent `ALTER TABLE ... UPDATE/DELETE` (heavyweight part rewrites). Instead: (1) use `ReplacingMergeTree(version_col)` and append a new row with a higher version (query with `FINAL` or `argMax`), (2) use lightweight deletes (`DELETE FROM ...` which marks a `_row_exists` mask), or (3) partition by tenant/date and `DROP PARTITION`.
</details>

<details>
<summary>4. What happens during a 100x dashboard query spike, and how do you protect the cluster?</summary>

100x concurrent scans exhaust CPU and `max_memory_usage`, causing OOMs and client retry storms. Protect by enabling ClickHouse `query_cache`, pre-aggregating hot metrics with `MaterializedView` + `AggregatingMergeTree`, enforcing `max_concurrent_queries` and per-query timeouts, and isolating ad-hoc queries onto dedicated read replicas.
</details>

<details>
<summary>5. Why is column order in `ORDER BY (a, b, c)` critical?</summary>

ClickHouse binary-searches `primary.idx` on the prefix of `ORDER BY`. Putting a high-cardinality column like `user_id` first prevents pruning when queries filter only on `tenant_id` or `timestamp`. Always place low-cardinality, frequently filtered columns first, followed by timestamp.
</details>

---

## 11. Further Reading

- ClickHouse Documentation — MergeTree Engine & Sparse Primary Indexes: https://clickhouse.com/docs/en/engines/table-engines/mergetree-family/mergetree
- ClickHouse Blog — Async Inserts & High-Throughput Ingestion: https://clickhouse.com/blog/

---

**Navigation:** [Prev: Elasticsearch & OpenSearch](./09-elasticsearch-and-opensearch.md) | [Module Index](./README.md) | [Next: S3 & MinIO Object Storage](./11-s3-and-minio-object-storage.md)
