# OLAP & Columnar Stores

> Column-oriented storage engines (ClickHouse, Apache Parquet, DuckDB, Snowflake) that accelerate analytical aggregations by 10x–100x over row stores via column pruning, high compression, and vectorized SIMD execution.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [Object Storage & Blobs](./09-object-storage-and-blobs.md) (recommended), [Choosing a Database](./11-choosing-a-database.md) |
| **Time to Read** | 20–25 minutes |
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
- **Plain-English Definition:** Instead of storing all fields of one record together on disk (row-oriented, like PostgreSQL), a **columnar store** stores all values of a single column contiguously together. **OLAP (Online Analytical Processing)** engines read only the columns a query touches and process batches of values in CPU registers at once.
- **Why It Exists:** Analytical queries (`SUM(revenue)`, `COUNT(DISTINCT user_id)`, `GROUP BY country`) scan millions or billions of rows across only 2–5 columns out of 50–200. Row stores waste 90%+ of disk I/O and CPU cache lines loading unneeded columns. Columnar stores eliminate that wasted I/O and turn uniform column arrays into compression and SIMD goldmines.

---

## 2. Intuition & Mental Model
Imagine a 10,000-page spreadsheet of customer orders with 50 columns.
- **Row Store (OLTP):** You print every row on its own index card. Great when someone asks: *"Give me order #48219"* (1 card). Terrible when someone asks: *"What is the average order total in France?"*—you must flip through all 10,000 cards and ignore 48 of the 50 fields on every card.
- **Columnar Store (OLAP):** You keep 50 separate notebooks—one notebook for `order_total`, one for `country`, one for `created_at`. To compute France's average order total, you open **only 2 notebooks**, and because `country` repeats `"FR"`, `"US"`, `"DE"` millions of times, you can write `"FR x 400,000"` instead of writing `"FR"` 400,000 times.

> **Core Invariant:** OLAP optimizes **bytes scanned per query** and **CPU cycles per row**, trading away cheap single-row point updates (`UPDATE ... WHERE id = 123`).

---

## 3. How It Works Inside

```mermaid
flowchart LR
    Q["SQL Query: SELECT country, SUM(amount) WHERE dt >= '2026-01-01'"] --> P["Zone Map / Granule Pruning"]
    P -->|"Skip 95% of row groups"| C1["Read Column: dt"]
    P -->|"Skip 95% of row groups"| C2["Read Column: country"]
    P -->|"Skip 95% of row groups"| C3["Read Column: amount"]
    C1 --> V["Vectorized SIMD Filter + Hash Agg (4096 rows/batch)"]
    C2 --> V
    C3 --> V
    V --> R["Result"]
```
*Legend: Columnar execution pipeline combining metadata pruning (min/max zone maps), late materialization, and vectorized CPU execution.*

### Key Mechanisms
1. **Columnar File Formats (Apache Parquet / ORC):**
   - Data is split into **Row Groups** (e.g., 64–256 MB uncompressed), each containing **Column Chunks**, subdivided into **Pages** (~1 MB).
   - **Footer metadata** stores min/max statistics, null counts, and byte offsets per column chunk, enabling **predicate pushdown** (skipping entire row groups without reading them).
2. **Column-Specific Compression & Encoding:**
   - **Dictionary Encoding:** Maps repeated strings (`"US"`, `"android"`) to compact integer IDs.
   - **Run-Length Encoding (RLE) & Delta Encoding:** Sorted timestamps or low-cardinality columns compress 10x–50x (`t0, +1, +1, +2...`).
   - **General-purpose compression (ZSTD / LZ4):** Applied on top of encoded pages.
3. **Sparse Primary Indexes / Granules (ClickHouse `MergeTree`):**
   - Unlike B-Trees (which index every row), ClickHouse sorts data by an `ORDER BY` key and stores **1 index mark per 8,192 rows** (a *granule*). The sparse index fits entirely in RAM even for petabyte tables.
4. **Vectorized Execution & Late Materialization:**
   - Instead of the Volcano/tuple-at-a-time model (1 virtual function call per row), vectorized engines process **vectors of 1,024–4,096 values** in tight loops, keeping data in L1/L2 CPU cache and using **SIMD** (AVX2/AVX-512) instructions.
   - **Late materialization:** Filter on `dt` and `country` first to produce a bitmask of matching row positions, and only decompress `amount` for rows that passed.

---

## 4. Worked Math / Estimation / Simulation

### Row Store vs. Columnar Scan I/O (1 Billion Rows)
Assumptions:
- Table: `1,000,000,000` (`1B`) rows, `50` columns, average `16 B` per column = `800 B/row`.
- Total uncompressed table size: `1e9 * 800 B = 800 GB` (`0.80 TB`).
- Query touches `3` columns (`dt`, `country`, `amount`).
- NVMe sequential read bandwidth: `3.0 GB/s`.

Step-by-step comparison:
1. **Row-oriented full scan:**
   - Must read all `50` columns: `800 GB`.
   - Scan time at `3.0 GB/s`: `800 / 3.0 = 266.67 s` (`~4.4 min`).
2. **Columnar scan (uncompressed 3 columns):**
   - Reads only `3` columns: `1e9 * 3 * 16 B = 48.0 GB`.
3. **Columnar scan with 6x encoding + ZSTD compression:**
   - Bytes read from disk: `48.0 GB / 6.0 = 8.0 GB`.
   - Scan time at `3.0 GB/s`: `8.0 / 3.0 = 2.67 s`.
   - **Total I/O reduction:** `800 GB / 8.0 GB = 100.0x` (before even counting zone-map pruning!).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Normal):** Hot partitions fit in OS page cache / local NVMe SSDs; background merges keep part counts low (`< 50` parts per partition); queries finish in `< 500 ms`.
- **10x (Dashboard / Ingestion Spike):**
  - Concurrent analytical queries saturate **CPU and memory bandwidth** (decompression + hash aggregation).
  - High-frequency small `INSERT`s create hundreds of small unmerged parts ("Too many parts" in ClickHouse), degrading read latency because queries must merge-read across many files.
  - **Adaptation:** Batch inserts (`10k–100k` rows per insert or via Kafka), add read replicas, and enable query-result caching / materialized views.
- **100x (Viral Real-Time Analytics / Multi-Tenant Surge):**
  - Local NVMe IOPS and network egress saturate; large `GROUP BY` hash tables spill to disk and OOM queries.
  - **Adaptation:** Separate compute from storage (e.g., Parquet on S3 + stateless query workers like Trino/Spark/Snowflake/ClickHouse Cloud), enforce **per-tenant concurrency queues**, and pre-aggregate hot rollups into **incremental materialized views**.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Small-insert storm ("Too many parts")** | Ingestion fails with `Too many parts`; read p99 spikes 10x | Clients send 1-row `INSERT`s at 5,000 RPS instead of batching | Buffer in Kafka / async batching (`>= 10k` rows or `1–5 s` flush); use async inserts |
| **OOM on high-cardinality `GROUP BY`** | Query killed mid-execution; cascading retries | Hash table for `GROUP BY user_id, url` exceeds `max_memory_usage` | Enable external disk spill (`max_bytes_before_external_group_by`), use `HyperLogLog` (`uniqCombined`) for distinct counts |
| **Cold S3 scan storm (100x concurrent dashboards)** | Queries time out waiting on S3 GETs | Every dashboard refresh scans unpruned Parquet files on object storage | Partition by `dt`, sort by high-selectivity filter keys, cache hot columns on local NVMe, pre-aggregate in materialized views |
| **Stale/unbounded mutations (`ALTER UPDATE/DELETE`)** | Disk fills up; merge queue backs up for hours | Row-level updates rewrite entire immutable parts | Model as **append-only** event logs + `ReplacingMergeTree` or time-based TTL drops |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **ClickHouse / Apache Pinot / Druid** | Sub-second OLAP at petabyte scale; sparse index + vectorized SIMD | Weak point-updates/transactions; operational tuning for merges | Real-time user-facing analytics, observability, logs, metrics |
| **Parquet on S3 + Trino / DuckDB / Spark** | Decoupled compute/storage; cheap object storage; open format | Higher cold-scan latency (`1–10 s`); needs compaction jobs | Data lakes, ad-hoc BI, ML feature pipelines, batch ETL |
| **Row-Oriented OLTP (PostgreSQL / MySQL)** | Fast point lookups & ACID transactions | Scans 10x–100x more I/O on wide analytical queries | Transactional workloads (`< 100M` rows or indexed lookups) |

---

## 8. When to Use (and When NOT to Use)
- **Use when:**
  - Queries aggregate (`SUM`, `COUNT`, `AVG`, `quantile`) over millions/billions of rows.
  - Data is append-heavy (events, telemetry, clickstreams, financial ledgers) and queries touch a subset of columns.
- **Do NOT use when:**
  - You need high-concurrency single-row `UPDATE`/`DELETE` with strict ACID transactions (use OLTP).
  - Queries routinely fetch all 50+ columns for a single primary key (`SELECT * FROM users WHERE id = ?`).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why are columnar databases 10x–100x faster than row stores for analytical queries?</summary>

- **Concise Answer:** Three reasons: (1) **Column pruning** (only read the 2–5 columns needed), (2) **Higher compression** (homogeneous data in a column compresses 5x–10x better via RLE/dictionary encoding), and (3) **Vectorized CPU execution** (SIMD instructions over contiguous arrays in L1/L2 cache).
- **Go Deeper:** Row stores also suffer from tuple-at-a-time Volcano iterator overhead and poor CPU cache utilization when skipping unused fields in wide rows.
- **Common Trap:** Saying "columnar stores are faster for all queries." For `SELECT * WHERE id = 123`, a row store needs 1 disk seek; a columnar store must seek into 50 separate column files!
</details>

<details>
<summary>2. [Intermediate] How does ClickHouse's sparse primary index work, and why doesn't it use a B+Tree?</summary>

- **Concise Answer:** Data is sorted on disk by the `ORDER BY` key and divided into **granules** (default 8,192 rows). The primary index stores only the key of the *first row* of each granule.
- **Go Deeper:** For a 10-billion-row table, a dense B+Tree index would require billions of entries (tens/hundreds of GBs). A sparse index needs only `10B / 8,192 ≈ 1.22M` entries—easily fitting in a few dozen MB of RAM.
- **Common Trap:** Assuming a sparse index gives `O(1)` single-row lookup without reading extra data. A granule lookup still reads and decompresses the full 8,192-row block.
</details>

<details>
<summary>3. [Intermediate] What happens if you send 10,000 single-row INSERTs per second directly to ClickHouse or Parquet-on-S3?</summary>

- **Concise Answer:** Each insert creates a tiny immutable part/file. Metadata explodes, read queries must open thousands of files, and background compaction falls behind ("Too many parts" / small-file problem).
- **Go Deeper:** Always batch writes (e.g., micro-batches of 10k–100k rows every 1–5 seconds via Kafka or ClickHouse async inserts) and run periodic compaction for Parquet data lakes.
- **Common Trap:** Treating an OLAP store like PostgreSQL for row-by-row streaming inserts without buffering.
</details>

<details>
<summary>4. [Advanced] How do you handle `UPDATE` and `DELETE` in an immutable columnar store?</summary>

- **Concise Answer:** Avoid in-place updates. Instead, append a new versioned row (e.g., with a `version` timestamp or `is_deleted` flag) and deduplicate at query time or asynchronously during background merges (`ReplacingMergeTree`, Iceberg/Delta Lake delete vectors).
- **Go Deeper:** Open table formats like **Apache Iceberg** and **Delta Lake** use Copy-on-Write (rewrite affected Parquet files) or Merge-on-Read (write small positional/equality delete files merged at read time).
- **Common Trap:** Running synchronous `ALTER TABLE UPDATE` per user request; this triggers massive background part rewrites and saturates disk I/O.
</details>

<details>
<summary>5. [Advanced] Your real-time analytics dashboard suddenly gets 50x traffic during a live event. Queries start timing out and crashing with OOM. How do you stabilize it?</summary>

- **Concise Answer:** (1) Put a short-TTL query cache (e.g., 5–30 s) in front of identical dashboard queries, (2) pre-aggregate raw events into **incremental materialized views** so queries scan thousands of rolled-up rows instead of billions of raw rows, and (3) enforce per-user concurrency limits and load shedding for ad-hoc queries.
- **Go Deeper:** If using approximate metrics (unique visitors), switch `COUNT(DISTINCT)` to **HyperLogLog** to bound memory to a few KB per group.
- **Common Trap:** Simply scaling CPU without fixing the scan amplification; 50x concurrent full-table scans will still saturate memory bandwidth.
</details>

---

## 10. Further Reading
- [ClickHouse Architecture & MergeTree](https://clickhouse.com/docs/en/engines/table-engines/mergetree-family/mergetree)
- [Apache Parquet File Format](https://parquet.apache.org/docs/file-format/)
- [DuckDB Vectorized Execution](https://duckdb.org/why_duckdb)

---

**Navigation:** [Prev: Vector Databases](./07-vector-databases.md) | [Module Index](./README.md) | [Next: Object Storage & Blobs](./09-object-storage-and-blobs.md)
