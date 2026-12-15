# Database Internals

> Under-the-hood storage engine mechanics: B-Trees vs. LSM-Trees, Write-Ahead Logging (WAL), compaction strategies, MVCC snapshots & vacuuming, and buffer pool management under 10x–100x load.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Advanced |
| **Prerequisites** | [Transactions & Isolation](./14-transactions-and-isolation.md), [Indexing Strategies](./13-indexing-strategies.md) |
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
- **Plain-English Definition:** Every database storage engine sits on top of five core subsystems: (1) an **on-disk index/layout** (B-Tree or LSM-Tree), (2) a **Write-Ahead Log (WAL)** for crash recovery, (3) a **Buffer Pool** caching hot disk pages in RAM, (4) **MVCC** for non-blocking concurrent reads/writes, and (5) **Compaction / Vacuum** to reclaim dead space.
- **Why It Exists:** Understanding internals explains *why* a database suddenly stalls during a checkpoint, *why* compaction steals IOPS during a traffic spike, and *why* PostgreSQL (`B-Tree`) and RocksDB/Cassandra (`LSM-Tree`) behave differently under write bursts.

---

## 2. Intuition & Mental Model
Compare two ways to run a busy warehouse ledger:
- **B-Tree (In-Place Update):** A giant binder with fixed-size numbered pages (`8–16 KB`). To update a record, you flip to its exact page, erase/overwrite the slot, and occasionally split a full page in half. Fast to read (always one path down the tree), slower for random writes (updating scattered pages).
- **LSM-Tree (Log-Structured Merge-Tree):** A stack of **append-only** notepads. New writes go straight into a fast RAM notepad (**MemTable**) + sequential **WAL**. When full, the MemTable flushes as an immutable sorted file (**SSTable**) on disk. Periodically, a background clerk merges overlapping SSTables (**Compaction**) and throws away overwritten/deleted entries.

> **Core Invariant (RUM Conjecture):** Every storage engine trades off **Read Overhead**, **Update/Write Overhead**, and **Memory/Space Overhead**—you can optimize two, never all three simultaneously.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    W["Write"] -->|"1. Append Sequential"| WAL["WAL (Disk)"]
    W -->|"2. Insert Sorted"| MEM["MemTable (RAM)"]
    MEM -->|"Flush when full"| L0["L0 SSTables (Immutable)"]
    L0 -->|"Compaction"| L1["L1..Ln SSTables (Leveled/Tiered)"]
    R["Read"] --> MEM
    R -->|"Bloom Filter check"| L0
    R -->|"Bloom Filter check"| L1
```
*Legend: LSM-Tree write and read paths (RocksDB, Cassandra, ScyllaDB). Writes are purely sequential; reads check MemTable + Bloom filters across SSTable levels.*

### Five Core Subsystems
1. **Write-Ahead Log (WAL) & Checkpoints:**
   - Every modification is appended sequentially to the WAL (`fsync`) *before* dirtying pages or acknowledging commit—guaranteeing **Durability** on crash.
   - Periodically, a **checkpoint** flushes dirty pages from the buffer pool to data files so WAL replay after a crash stays bounded (seconds, not hours).
2. **B-Tree vs. LSM-Tree:**
   - **B-Tree (PostgreSQL, MySQL InnoDB):** Mutates fixed-size pages in place. Predictable read latency (`O(log N)`), lower space amplification, but random writes dirty entire 8–16 KB pages (plus WAL full-page writes after checkpoints).
   - **LSM-Tree (RocksDB, Cassandra, ScyllaDB, Pebble):** Converts random writes into sequential MemTable + WAL appends (`~10x` higher write throughput). Reads may check multiple SSTable levels unless filtered by per-SSTable **Bloom filters** in RAM.
3. **Compaction (LSM) vs. Vacuum (B-Tree MVCC):**
   - **Size-Tiered Compaction (STCS):** Merges similarly sized SSTables. Low write amplification, high **space amplification** (needs up to `50%` free disk for major compaction).
   - **Leveled Compaction (LCS):** Keeps non-overlapping key ranges per level (`L1, L2...` each `10x` larger). Low space amplification (`~1.1x`) and fast reads, higher **write amplification**.
   - **PostgreSQL `VACUUM`:** Because PostgreSQL stores old row versions inline in the heap (`append-only MVCC`), `autovacuum` must periodically mark dead tuples reusable and prevent **Transaction ID (XID) wraparound**.
4. **MVCC (Multi-Version Concurrency Control):**
   - Readers never block writers and writers never block readers: each transaction sees a consistent snapshot of row versions (`xmin`/`xmax` in PostgreSQL, undo-log rollbacks in InnoDB, timestamped cells in LSMs).
5. **Buffer Pool & OS Page Cache:**
   - Databases maintain an in-memory cache of hot disk pages (`shared_buffers` / `innodb_buffer_pool_size`) using Clock-Sweep or LRU-K eviction so repeated hot reads hit RAM (`~100 ns`) instead of NVMe (`~100 us`).

---

## 4. Worked Math / Estimation / Simulation

### LSM-Tree Leveled Compaction Write Amplification & Bloom Filter Read Cost
Assumptions:
- Leveled compaction with size ratio `T = 10` per level and `L = 4` levels (`L1` through `L4`).
- Bloom filter: `10 bits/key` in RAM per SSTable.

Calculations (`E:\Learning\SD-scratch\storage_part2_calc.py`):
1. **Write Amplification (`WA`):**
   - Each level `L_i` is `10x` larger than `L_{i-1}`. Merging `1 GB` from `L_{i-1}` into `10 GB` of `L_i` rewrites up to `T = 10` times per level.
   - Across `L = 4` levels: `WA ≈ T * L = 10 * 4 = 40x` (compared to `~4x–10x` for Size-Tiered, or `1x` page-level + WAL for sequential B-Tree appends, vs `100x+` for 100-byte random B-Tree updates on 16 KB pages!).
2. **Bloom Filter False-Positive Rate (`FPR`):**
   - `FPR = e^(-10 * (ln 2)^2) = 0.00819` (**`0.82%`**).
   - Without Bloom filters, a negative point lookup checks `4` L0 files + `4` levels = `8` disk seeks. With a `0.82%` Bloom filter, `99%+` of non-existent SSTable lookups are skipped in RAM (`< 100 ns`).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Normal):** Working set fits in buffer pool (`> 99%` cache hit ratio); compaction/vacuum keeps pace quietly in the background; WAL flushes cleanly.
- **10x (Write / Traffic Spike):**
  - **LSM-Tree:** MemTables fill faster than compaction can drain `L0` $\rightarrow$ `L0` file count piles up $\rightarrow$ **write stalls** (database intentionally throttles writes to avoid OOM/unbounded read degradation).
  - **B-Tree (PostgreSQL):** Rapid `UPDATE`/`DELETE` churn outpaces `autovacuum` $\rightarrow$ **table/index bloat** doubles disk size and slows scans; checkpoints saturate NVMe write bandwidth.
  - **Adaptation:** Rate-limit compaction/checkpoint I/O (`checkpoint_completion_target = 0.9`), allocate dedicated NVMe IOPS headroom (`>= 2x` steady-state), and tune `autovacuum_vacuum_cost_limit`.
- **100x (Sustained Hyper-Growth):**
  - Single-node buffer pool, WAL `fsync` mutex, and compaction CPU saturate completely.
  - **Adaptation:** Partition/shard horizontally across nodes (each node gets its own independent WAL, buffer pool, and compaction threads) and offload cold/analytical history to object storage.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **LSM Write Stall (`L0` backlog)** | Write p99 spikes from `2 ms` to `500 ms+` or times out | Write rate exceeds background compaction throughput; `L0` hits hard limit | Increase compaction threads, use local NVMe, shed/queue burst writes in Kafka |
| **PostgreSQL Checkpoint Storm** | Periodic 10–30 s latency spikes every 5 minutes | Dirty buffer pool pages flush all at once, saturating EBS IOPS | Increase `max_wal_size`, set `checkpoint_completion_target = 0.9` to smooth writes |
| **Autovacuum Fall-Behind / XID Wraparound** | Table bloats 5x; DB refuses all writes to prevent wraparound | Long-running txn (`idle in transaction`) blocks dead-tuple cleanup | Kill idle txns (`idle_in_transaction_session_timeout`), tune aggressive `autovacuum` |
| **Buffer Pool Cold-Start after Failover** | New primary hits 100% disk IOPS and `50 ms` p99 for 30 min | Empty RAM buffer pool after failover/restart | Use `pg_prewarm` / InnoDB buffer pool dump & restore; keep standby warm |

---

## 7. Trade-Offs & Alternatives

| Engine Architecture | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **B-Tree (PostgreSQL / InnoDB)** | Predictable fast reads, low space amp, mature ACID/SQL | Random write amp on 8–16 KB pages; vacuum/undo overhead | Read-heavy/balanced OLTP, complex queries |
| **LSM-Tree (RocksDB / ScyllaDB)** | Massive sequential write throughput, high compression | Compaction CPU/IO spikes, write stalls, Bloom-filter RAM cost | Write-heavy KV, time-series, wide-column, message logs |
| **Append-Only Columnar (`MergeTree`)** | Extreme analytical scan speed + compression | Poor single-row updates | OLAP, telemetry, observability |

---

## 8. When to Use (and When NOT to Use)
- **Choose B-Tree engines** when reads dominate (`> 70%`), point/range read latency predictability is paramount, and you need rich SQL/ACID.
- **Choose LSM-Tree engines** when write rates are extreme (`50k+` writes/s per cluster), data is append/time-series heavy, and you have fast local NVMe SSDs for compaction.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does a database need a Write-Ahead Log (WAL) if it already writes to B-Tree or SSTable files?</summary>

- **Concise Answer:** Modifying B-Tree pages in RAM is fast, and flushing random dirty pages to disk on every commit is slow and non-atomic. Appending sequentially to a WAL (`fsync`) guarantees crash recovery (**Durability**) at sequential disk speed while deferring random page writes to background checkpoints.
- **Go Deeper:** For LSM-Trees, the WAL protects the in-memory **MemTable**—if power fails before the MemTable flushes to an SSTable, the WAL replays it on reboot.
- **Common Trap:** Turning off `fsync` or `synchronous_commit` without realizing a power loss can lose committed transactions.
</details>

<details>
<summary>2. [Intermediate] Explain the core read/write trade-off between B-Trees and LSM-Trees.</summary>

- **Concise Answer:** **B-Trees** optimize **reads** (one deterministic path down the tree, in-place page updates) at the cost of random write I/O. **LSM-Trees** optimize **writes** (purely sequential MemTable + WAL appends) at the cost of checking multiple SSTables on reads and running background compaction.
- **Go Deeper:** Bloom filters eliminate `99%+` of unnecessary SSTable disk seeks on point reads, but range scans in LSM-Trees still merge-iterate across multiple levels.
- **Common Trap:** Claiming LSM-Trees have zero write amplification—they eliminate *random* disk seeks on the foreground write path, but background **compaction** still incurs `10x–40x` sequential write amplification!
</details>

<details>
<summary>3. [Intermediate] How does PostgreSQL's MVCC differ from MySQL InnoDB's MVCC, and what operational pain does each create?</summary>

- **Concise Answer:** **PostgreSQL** appends new row versions directly into the main heap table (`xmin`/`xmax`), requiring **`VACUUM`** to clean dead tuples and risking table bloat. **InnoDB** updates rows in place and moves old versions to a separate **Undo Log**, making updates fast when row size fits—but long transactions bloat the Undo Log.
- **Go Deeper:** PostgreSQL's inline MVCC means even updating *one unindexed column* creates a new tuple version (though `HOT` updates avoid touching indexes if space exists on the same page).
- **Common Trap:** Disabling `autovacuum` in PostgreSQL to "save CPU"—the table will bloat uncontrollably and eventually shut down on XID wraparound.
</details>

<details>
<summary>4. [Advanced] During a 10x write burst, your RocksDB/Cassandra cluster suddenly freezes writes for 3 seconds at a time. What is happening?</summary>

- **Concise Answer:** An **LSM write stall**: foreground writes are filling MemTables and flushing `L0` SSTables faster than background compaction can merge `L0 -> L1`. Once `L0` hits its file-count limit, the engine intentionally stalls writers to protect read latency and prevent OOM.
- **Go Deeper:** Fix by increasing compaction threads/IOPS, sizing MemTables appropriately, switching from Leveled to Size-Tiered compaction (if write-heavy), or buffering spikes in Kafka.
- **Common Trap:** Increasing `L0` stall thresholds to infinity—read latency will collapse and memory will OOM from open file handles and Bloom filters.
</details>

<details>
<summary>5. [Advanced] Why does a database failover to a brand-new replica often cause an immediate cascading outage even though the new primary has identical hardware?</summary>

- **Concise Answer:** **Cold buffer pool!** The old primary served `99%` of reads from RAM (`100 ns`); the freshly promoted/restarted node has an empty buffer pool, forcing every query to hit disk (`100 us–1 ms` NVMe or EBS), saturating IOPS and timing out clients (who then retry).
- **Go Deeper:** Always promote a **warm standby** that has been serving read traffic (or replay hot pages with `pg_prewarm` / InnoDB buffer pool preload), and shed non-critical traffic immediately after failover.
- **Common Trap:** Assuming identical CPU/RAM specs on a cold standby means identical throughput at `t = 0` after promotion.
</details>

---

## 10. Further Reading
- [Database Internals (Alex Petrov)](https://www.databass.dev/)
- [RocksDB Compaction & Tuning](https://github.com/facebook/rocksdb/wiki/Compaction)
- [PostgreSQL 18 MVCC & Vacuum](https://www.postgresql.org/docs/18/routine-vacuuming.html)

---

**Navigation:** [Prev: Transactions & Isolation](./14-transactions-and-isolation.md) | [Module Index](./README.md) | [Next: Caching](../03-caching/README.md)
