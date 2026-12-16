# MySQL InnoDB & Vitess (Component Deep Dive)

> Clustered B+Tree OLTP storage engine (InnoDB) paired with YouTube-born horizontal sharding middleware (**Vitess**)—delivering single-hop primary-key lookups, in-place MVCC via Undo Logs, and zero-downtime online resharding (`VTGate` / `VTTablet`) across thousands of MySQL shards.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage / Relational OLTP |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [Data Storage](../02-data-storage/README.md), [PostgreSQL Internals & Scaling](./04-postgresql-internals-and-scaling.md) |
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

**MySQL (InnoDB)** is the world's most widely deployed open-source OLTP engine, powering massive web-scale workloads (Meta/Facebook, Uber, Shopify, YouTube). Unlike PostgreSQL's heap + vacuum model, InnoDB stores table rows **clustered directly inside the Primary Key B+Tree** and updates rows in place using an **Undo Log**.

When a single MySQL primary hits its write ceiling, **Vitess** (graduated CNCF project built at YouTube) turns thousands of independent MySQL instances into a **single horizontally sharded database**—providing connection pooling, query-safety guardrails, routing (`VTGate`), and live resharding (`VReplication`).

---

## 2. How It Works Inside

```mermaid
flowchart LR
    App["App Services"] -->|"MySQL / gRPC"| VTG["VTGate (Stateless Router)"]
    VTG -->|"Vindex Hash/Range"| VTT1["VTTablet (Shard 0)"]
    VTG -->|"Vindex Hash/Range"| VTT2["VTTablet (Shard 1)"]
    VTT1 -->|"Pooled Conns"| Inno["InnoDB Engine (Buffer Pool + B+Tree)"]
    Inno -->|"WAL"| Redo["Redo Log + Doublewrite"]
    Inno -->|"MVCC"| Undo["Undo Log"]
    Inno -->|"Replication"| Bin["Binlog -> Replicas"]
```

**Legend:** `VTGate` parses SQL and routes queries using Vindexes (sharding keys) to the right `VTTablet` sidecar. `VTTablet` enforces connection pooling, row limits, and timeouts in front of `InnoDB`.

### InnoDB Internals
1. **Clustered Primary Key B+Tree (16 KB Pages):**
   - Table rows live inside the **leaf pages of the Primary Key B+Tree**. A primary-key lookup is a single B+Tree traversal—no extra heap fetch!
   - **Secondary Indexes** store `(secondary_col, primary_key)`. Looking up a non-indexed column via a secondary index requires a **double lookup** (secondary B+Tree $\rightarrow$ PK B+Tree), unless covered by a covering index.
2. **Buffer Pool & Change Buffer:**
   - **Buffer Pool** caches 16 KB data and index pages (typically 70–80% of RAM, since InnoDB uses `O_DIRECT` to bypass the OS page cache).
   - **Change Buffer** buffers non-unique secondary index writes in RAM when the target leaf page isn't in the Buffer Pool, merging them lazily to avoid random disk I/O.
3. **Redo Log, Undo Log & Doublewrite Buffer:**
   - **Redo Log:** Physical/physiological WAL ensuring `COMMIT` durability (`innodb_flush_log_at_trx_commit = 1`).
   - **Undo Log:** Stores before-images for `ROLLBACK` and MVCC consistent reads (no `VACUUM` needed; background purge threads clean up old undo records).
   - **Doublewrite Buffer:** Writes 16 KB pages sequentially to a staging area before flushing to data files, preventing torn 16 KB pages (4 KB OS blocks) on power loss.
4. **Vitess (`VTGate` + `VTTablet`):**
   - **VTGate:** Stateless proxy speaking MySQL protocol; routes single-shard queries or scatters-gathers cross-shard queries.
   - **VTTablet:** Runs alongside each `mysqld`—manages connection pools, kills runaway queries, enforces `LIMIT`, and streams binlog events for **online resharding** (split/merge shards with near-zero downtime).

---

## 3. Key Configuration & Design Decisions

| Parameter / Choice | Recommended Setting | Why It Matters |
| :--- | :--- | :--- |
| **`innodb_buffer_pool_size`** | `70%–80%` of host RAM (with `O_DIRECT`) | Minimizes disk reads; InnoDB manages its own cache rather than relying on OS page cache. |
| **`innodb_flush_log_at_trx_commit`** | `1` (strict ACID); `2` (flush to OS cache/sec) | `1` guarantees zero committed data loss on crash; `2` boosts write TPS at risk of 1s loss on OS crash. |
| **`sync_binlog`** | `1` (with `innodb_flush_log_at_trx_commit = 1`) | Ensures Redo Log and Binlog stay crash-consistent for replication. |
| **Primary Key Design** | Monotonic `BIGINT` / `uuidv7` | Prevents random B+Tree page splits, fragmentation, and inflated secondary indexes (every secondary index embeds the PK!). |
| **Vitess Vindex** | High-cardinality `xxhash` or `unicode_loose_md5` | Distributes writes evenly across shards; co-locate tenant tables with the same Vindex for local joins. |

### Sizing & Capacity Math (Worked Example)
How many rows fit in a **3-level InnoDB B+Tree** (16 KB pages, 8-byte `BIGINT` PK, ~100 B row + ~20 B header = 120 B/row)?
- **Leaf page capacity:** $\approx 16{,}000\text{ B} / 120\text{ B} \approx 133$ rows (at ~90% fill $\approx \mathbf{120\text{ rows/leaf}}$).
- **Internal node fanout:** `(8 B key + 6 B pointer + overhead) ≈ 20 B/entry` $\rightarrow$ $(16{,}384 - 128) / 20 \approx \mathbf{812\text{ pointers/node}}$.
- **3-level tree capacity:** $812 \times 812 \times 120 \approx \mathbf{79.1\text{ million rows}}$ in just **3 page reads** (and levels 1–2 stay pinned in Buffer Pool, so **1 NVMe read** if cold!).

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Vertical Scaling:** InnoDB's thread-pool / multi-threaded engine handles **100k+ point-lookup QPS** on modern NVMe servers.
- **Horizontal Scaling via Vitess:**
  - **Read Scaling:** `VTGate` routes `READ` queries to replica tablets (`@replica` / `@rdonly` for batch).
  - **Write Scaling:** Sharding across $N$ keyspaces/shards scales writes linearly—Shopify, Slack, and GitHub run hundreds/thousands of MySQL shards behind Vitess.
- **Where It Stops:**
  1. **Cross-Shard Joins & Distributed Transactions:** `2PC` across shards adds latency and failure modes; schemas must be designed around the **sharding key (Vindex)** so 95%+ of queries hit 1 shard.
  2. **Huge `ALTER TABLE` on Live Shards:** Native DDL locks or slows replication; use **Online DDL** (`gh-ost` or Vitess `VReplication` online DDL).
  3. **Hot Tenant / Celebrity Shard:** A single massive tenant sharing one Vindex value still bottlenecks one shard's primary.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Mechanism | Mitigation |
| :--- | :--- | :--- |
| **Replication Lag & Semi-Sync Stalls** | Heavy writes or single-threaded replica applier cause replicas to fall behind, serving stale reads. | Enable `slave_parallel_workers` (`LOGICAL_CLOCK` / `WRITESET`); monitor `Seconds_Behind_Master`. |
| **History List Length (Undo Bloat)** | A long-running `SELECT` holds an old MVCC read view, preventing purge threads from freeing Undo Log pages—degrading all queries. | Enforce query timeouts in `VTTablet` (`queryserver-config-query-timeout`) and alert on `History list length > 100k`. |
| **Deadlock / Lock-Wait Storms** | Concurrent updates lock overlapping B+Tree gap/next-key ranges, causing lock-wait pileups. | Keep transactions short, update rows in consistent order, and use `READ COMMITTED` where gap locks aren't needed. |
| **Connection Storm** | 10k app threads connect directly to `mysqld`, burning RAM per thread and thrashing InnoDB mutexes. | Route through **Vitess `VTTablet`** (built-in connection pooling + query consolidation) or ProxySQL. |

---

## 6. Behaviour Under Traffic Spikes

- **10x Load:** `VTTablet` pools connections and consolidates identical concurrent `SELECT`s (**query consolidation**), while `Buffer Pool` serves hot PK lookups from RAM at `< 1 ms`.
- **100x Spike / Bad Query Storm:**
  - **Symptom:** A missing index triggers a full-table scan across 10 shards, saturating CPU and Buffer Pool LRU.
  - **Defense (Vitess Guardrails):**
    1. **Row-limit & Timeout Enforcement:** `VTTablet` automatically injects `LIMIT` caps and kills queries exceeding `query-timeout` (e.g., 5s).
    2. **Buffer Pool Scan Resistance:** InnoDB uses a midpoint insertion LRU (`innodb_old_blocks_pct = 37`), preventing one-off table scans from evicting hot working-set pages.
    3. **Hot-Row / Cache Layer:** Put Memcached/Redis in front of hot PKs; `VTTablet` **query consolidation** coalesces duplicate in-flight misses on the same row.
    4. **Shard Split:** If one shard approaches CPU/disk saturation, Vitess `Reshard` splits it into 2 shards online without app downtime.

---

## 7. Trade-Offs & Alternatives

| Dimension | MySQL InnoDB | MySQL + Vitess | PostgreSQL |
| :--- | :--- | :--- | :--- |
| **PK Lookup Speed** | Fastest (Clustered B+Tree) | Fast (1 extra hop via `VTGate`) | Extra heap fetch (unless index-only) |
| **Secondary Index Cost** | Higher (embeds PK; double lookup) | Same per shard | Direct heap TID pointer |
| **Horizontal Write Scaling** | Manual sharding | **Built-in** (`VTGate` + online resharding) | Manual / Citus |
| **SQL Richness** | Good (improving in 8.0/8.4) | Subset (cross-shard SQL limits) | Richest (CTEs, GIS, `pgvector`) |

---

## 8. When to Use (and When NOT to Use)

- **Use MySQL InnoDB when:** You have an OLTP workload dominated by primary-key lookups, high-concurrency updates (in-place MVCC without `VACUUM`), and proven operational tooling.
- **Add Vitess when:** You outgrow a single MySQL primary (write IOPS, > 2–4 TB per node, or need zero-downtime shard splitting).
- **Do NOT use MySQL/Vitess when:** You need rich analytical aggregations over billions of rows (use ClickHouse), schemaless/wide-column multi-DC active-active writes (use Cassandra/ScyllaDB), or complex Postgres-specific extensions (`PostGIS`, `pgvector`).

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** MySQL 8.0 / 8.4 LTS, Vitess (`VTGate`, `VTTablet`, `VTOrc`), ProxySQL, `gh-ost`, PlanetScale.
- **Golden Monitoring Signals:**
  - `Innodb_buffer_pool_read_requests` vs `Innodb_buffer_pool_reads` (cache hit ratio `> 99%`).
  - `Innodb_history_list_length` (Undo Log purge backlog).
  - `Threads_running` (should stay near vCPU count; spikes indicate lock contention).
  - `Seconds_Behind_Master` / Vitess `ReplicationLag`.
  - `Innodb_row_lock_waits` & `Innodb_deadlocks`.
- **Cost Notes:** Using `BIGINT` or `uuidv7` PKs instead of random `VARCHAR(36)` UUIDs shrinks every secondary index and keeps Buffer Pool RAM requirements 2x–3x smaller.

---

## 10. Interview Questions

<details>
<summary>1. What is a Clustered Index in InnoDB, and why does choosing a random UUID as Primary Key hurt performance?</summary>

In InnoDB, the table's actual row data is stored inside the **leaf pages of the Primary Key B+Tree**. Every **secondary index** stores `(secondary_col, primary_key)` rather than a physical row pointer. A random `uuidv4` PK causes: (1) random B+Tree page splits and 50% page fill fragmentation, (2) poor Buffer Pool hit rate, and (3) bloated secondary indexes because every secondary index entry embeds the 16–36 byte PK. Use `BIGINT` or `uuidv7` instead.
</details>

<details>
<summary>2. How do Redo Log, Undo Log, and Doublewrite Buffer work together in InnoDB?</summary>

- **Redo Log** is the sequential WAL guaranteeing durability (`COMMIT` only `fsync`s Redo, not random 16 KB data pages).
- **Undo Log** stores pre-modification row images for `ROLLBACK` and MVCC snapshot reads.
- **Doublewrite Buffer** writes dirty 16 KB pages sequentially before overwriting data files, protecting against torn pages if the OS crashes mid-write of a 16 KB page across four 4 KB disk blocks.
</details>

<details>
<summary>3. How does Vitess scale MySQL horizontally without requiring application code to manage shard maps?</summary>

Vitess places stateless **`VTGate`** proxies in front of the app. Apps send standard SQL to `VTGate`, which uses **Vindexes** (sharding functions on columns like `tenant_id` or `user_id`) to route queries to the right **`VTTablet`** sidecar. When a shard gets too big, Vitess **`VReplication`** copies data in the background, catches up via binlog streaming, and atomically flips `VTGate` routing to the new split shards.
</details>

<details>
<summary>4. What happens during a traffic spike when 500 concurrent requests query the exact same uncached row in Vitess?</summary>

`VTTablet` includes **query consolidation**: if 500 identical `SELECT` queries arrive simultaneously for the same row, `VTTablet` sends **1 query** to `mysqld` and shares the result with all 500 callers, preventing a stampede on InnoDB's Buffer Pool and threads.
</details>

<details>
<summary>5. Why does a long-running `SELECT` in MySQL hurt write performance across the whole database?</summary>

Under `REPEATABLE READ`, a long-running `SELECT` holds an open MVCC read view. InnoDB cannot purge **Undo Log** records created after that snapshot began, causing the **History List Length** to grow into the millions—bloating Undo tablespaces and slowing down every subsequent MVCC visibility check.
</details>

---

## 11. Further Reading
- [MySQL 8.4 InnoDB Architecture Docs](https://dev.mysql.com/doc/refman/8.4/en/innodb-architecture.html)
- [Vitess Official Documentation](https://vitess.io/docs/)
- [Data Storage Fundamentals](../02-data-storage/README.md)

---

**Navigation:** [Prev: 04 PostgreSQL Internals & Scaling](./04-postgresql-internals-and-scaling.md) | [Module Index](./README.md) | [Next: 06 Apache Kafka](./06-apache-kafka.md)
