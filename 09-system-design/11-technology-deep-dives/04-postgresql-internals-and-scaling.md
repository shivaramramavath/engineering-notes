# PostgreSQL Internals & Scaling (Component Deep Dive)

> MVCC-based relational OLTP database using append-only heap tuples, Write-Ahead Logging (WAL), and process-per-connection concurrency—now enhanced in **PostgreSQL 18** with Asynchronous I/O (AIO), native `uuidv7()`, and B-tree skip scans—scaling via PgBouncer, read replicas, partitioning, and Citus/logical sharding.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage / Relational OLTP |
| **Level** | Intermediate / Advanced |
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

Applications need strict **ACID transactions**, complex joins, secondary indexes, JSONB flexibility, and rich constraints without sacrificing concurrent read/write throughput.

**PostgreSQL** solves this with **Multi-Version Concurrency Control (MVCC)**: readers never block writers, and writers never block readers. Instead of overwriting rows in place, PostgreSQL appends new row versions (tuples) to 8 KB heap pages and protects durability via an append-only **Write-Ahead Log (WAL)**.

### What's New in PostgreSQL 18 (Verified 2026)
- **Asynchronous I/O (AIO / `io_uring`-style):** Up to **3x faster** cold sequential scans, bitmap heap scans, and `VACUUM` by issuing concurrent I/O requests instead of blocking on synchronous `pread()` calls.
- **Native `uuidv7()`:** Time-ordered 128-bit UUIDs eliminate random B-tree page splits and cache thrashing caused by `uuidv4()`.
- **B-Tree Skip Scan:** Allows composite indexes `(a, b)` to satisfy queries filtering only on `b` when `a` has low cardinality.
- **Virtual Generated Columns, Temporal Constraints, & Native OAuth 2.0:** Lighter schemas and modern auth integration out of the box.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    App["App / Microservices"] -->|"Short-Lived Conns"| Pool["PgBouncer (Transaction Pool)"]
    Pool -->|"Pooled Conns"| PG["Postgres Backend Processes"]
    PG -->|"Read/Write 8KB Pages"| SB["Shared Buffers + OS Page Cache"]
    PG -->|"fsync Commit"| WAL["WAL Segments"]
    SB -->|"PG 18 AIO / Checkpointer"| Disk["NVMe Storage (Heap + B-Tree)"]
    WAL -->|"Streaming Replication"| Rep["Read Replicas"]
```

**Legend:** `PgBouncer` multiplexes thousands of app connections onto tens of Postgres OS processes. Writes update 8 KB pages in `Shared Buffers` and append records to the `WAL` before returning `COMMIT`. Background `Checkpointer` and `Autovacuum` flush dirty pages and reclaim dead tuples.

### Core Mechanics
1. **MVCC & Heap Tuples (`xmin`, `xmax`, `ctid`):**
   - Every row version stores `xmin` (creating transaction ID) and `xmax` (deleting/updating XID).
   - An `UPDATE` writes a **new tuple** and marks the old tuple's `xmax`. If no indexed column changed and the same 8 KB page has free space, a **HOT (Heap-Only Tuple)** update avoids updating indexes.
2. **WAL & Full-Page Writes (FPW):**
   - On `COMMIT`, only the sequential WAL record must `fsync` (not random heap pages). After a checkpoint, the first modification to any page writes the full 8 KB page image to WAL (`full_page_writes = on`) to prevent torn-page corruption on crash.
3. **Process-Per-Connection & PgBouncer:**
   - Each Postgres backend is a separate OS process (~5–10 MB RAM + snapshot/proc-array overhead). At 2,000+ active connections, context switching and `ProcArray` lock contention degrade throughput—making **PgBouncer** (in `transaction` pooling mode) mandatory at scale.

---

## 3. Key Configuration & Design Decisions

| Parameter / Choice | Recommended Setting | Why It Matters |
| :--- | :--- | :--- |
| **`shared_buffers`** | `25%` of host RAM (e.g., 16–64 GB) | Postgres relies on *both* `shared_buffers` and OS page cache; > 40% often causes double-buffering overhead. |
| **`max_connections` + PgBouncer** | Postgres `100–300`; PgBouncer `5,000+` | Keeps Postgres backend count near `2x–4x vCPU` while serving thousands of app pods. |
| **`io_method` (PG 18)** | `io_uring` or `worker` | Enables Asynchronous I/O for 2x–3x faster cold scans and vacuuming on NVMe. |
| **Primary Keys** | `BIGINT` identity or **`uuidv7()`** | Monotonic inserts append to the rightmost B-tree leaf page; `uuidv4()` causes random page splits and WAL bloat. |
| **`checkpoint_timeout` / `max_wal_size`** | `15–30 min` / `16–64 GB` | Longer intervals reduce Full-Page Write (FPW) amplification during heavy write bursts. |

### Sizing & Capacity Math (Worked Example)
Suppose a workload runs **10,000 TPS** (each transaction writes **400 B** of WAL on average, including FPW amortization):
- **WAL generation rate:** $10{,}000 \times 400\text{ B/s} = 4\text{ MB/s}$.
- **WAL volume per hour:** $4\text{ MB/s} \times 3{,}600\text{ s} \approx 13.4\text{ GiB/hour}$.
- **Replication bandwidth (2 replicas):** $2 \times 4\text{ MB/s} = 8\text{ MB/s}$ steady state (spikes 3x–5x during checkpoints/bulk loads).
- **Connection pool sizing:** On a **32-vCPU** NVMe primary, optimal active Postgres connections $\approx 2 \times 32 = 64$ (max `~150`). PgBouncer multiplexes `5,000` app connections onto `100` server connections (`pool_mode = transaction`).

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Vertical Scaling:** Scales smoothly to 64–128 vCPUs and TB-scale NVMe arrays (especially with PG 18 AIO).
- **Read Scaling:** Add asynchronous **streaming read replicas** (typically 2–10+).
- **Partitioning (Single Node):** Declarative range/hash partitioning keeps hot B-tree indexes in RAM and makes dropping old data (`DROP TABLE` partition) instant instead of expensive `DELETE` + `VACUUM`.
- **Where It Stops:**
  1. **Single-Primary Write Ceiling:** All writes hit one primary node (~20k–80k OLTP TPS depending on row size, index count, and fsync latency).
  2. **Replication Lag:** Heavy `UPDATE`/`DELETE` batches or `ALTER TABLE` locks can lag replicas by seconds/minutes.
  3. **Distributed Sharding:** Requires **Citus** (Postgres extension), **Vitess-style app sharding**, or moving to CockroachDB/Spanner if multi-region active-active writes are needed.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Mechanism | Mitigation |
| :--- | :--- | :--- |
| **Table / Index Bloat & XID Wraparound** | Long-running transactions (`IDLE IN TRANSACTION`) prevent `VACUUM` from reclaiming dead tuples; if XIDs approach 2B, Postgres shuts down to prevent wraparound data loss. | Set `idle_in_transaction_session_timeout = '30s'`, `statement_timeout`, and tune `autovacuum_vacuum_cost_limit` higher on hot tables. |
| **Connection Exhaustion** | App pod autoscaling opens 2,000 connections directly to Postgres, exhausting `max_connections` and thrashing CPU. | Always place **PgBouncer** (or RDS Proxy) in front of Postgres in `transaction` mode. |
| **Checkpoint I/O Storm** | Too-small `max_wal_size` triggers frequent checkpoints, flooding NVMe queues and spiking p99 write latency. | Increase `max_wal_size` and set `checkpoint_completion_target = 0.9` to spread dirty-page writes evenly. |
| **Lock Queue Pile-Up** | An `ALTER TABLE ... ADD COLUMN` (or `ACCESS EXCLUSIVE` lock) waits behind a long `SELECT`, blocking *all* subsequent `SELECT`s behind it. | Set `lock_timeout = '2s'` on all migrations and retry with backoff; use `CREATE INDEX CONCURRENTLY`. |

---

## 6. Behaviour Under Traffic Spikes

- **10x Read Spike:** Handled by read replicas + Redis/Valkey cache. If cache misses hit Postgres, PG 18 **AIO** accelerates cold disk scans, while `PgBouncer` queues excess requests rather than crashing Postgres with 5,000 processes.
- **100x Spike / Retry Storm:**
  - **Symptom:** Slow queries exceed `statement_timeout` $\rightarrow$ clients retry $\rightarrow$ connection pool queues saturate $\rightarrow$ DB CPU hits 100% on lock/buffer-pin contention.
  - **Defense:**
    1. **Strict Timeouts:** `statement_timeout = '5s'` and PgBouncer `query_wait_timeout = '2s'` fail fast instead of building a 60-second backlog.
    2. **Load Shedding at App/Pooler:** Reject low-priority queries before they reach Postgres.
    3. **Read-Replica Circuit Breaker:** If replica lag exceeds SLA (e.g., `> 5s`), shed non-critical reads or route briefly to cache.
- **Hot-Row Contention (`UPDATE counters SET n = n + 1 WHERE id = 1`):** Serializes all concurrent transactions on one row lock. Fix by **sharding the counter** into $N$ sub-rows (`id = 1, slot = rand(0..99)`) and summing on read, or buffering in Redis/Kafka.

---

## 7. Trade-Offs & Alternatives

| Dimension | PostgreSQL (18) | MySQL (InnoDB) | CockroachDB / Spanner |
| :--- | :--- | :--- | :--- |
| **Storage Layout** | Append-only Heap + Secondary Indexes | Clustered PK B+Tree + Secondary Indexes | Distributed Raft KV (Pebble/LSM) |
| **Updates** | MVCC dead tuples (needs `VACUUM`) | In-place update + Undo Log | MVCC + Raft consensus |
| **SQL & Extensibility** | Richest SQL, CTEs, JSONB, `pgvector`, PostGIS | Simpler SQL, fast PK point lookups | Postgres-wire, global transactions |
| **Horizontal Write Scaling** | Single primary (unless Citus/sharded) | Single primary (unless Vitess) | Native multi-node Raft sharding |

---

## 8. When to Use (and When NOT to Use)

- **Use PostgreSQL when:** You need a rock-solid, feature-rich ACID OLTP database with complex queries, JSONB, geospatial (`PostGIS`), or vector search (`pgvector`) and your write volume fits on a single beefy primary (or partitioned/Citus cluster).
- **Do NOT use PostgreSQL when:**
  - You need multi-terabyte/petabyte **high-velocity append-only time-series/analytics** (use ClickHouse).
  - You need **multi-region active-active writes** with zero-downtime horizontal write scaling out of the box (use Spanner/CockroachDB or MySQL + Vitess).
  - You have an extreme **update-heavy key-value workload** where `VACUUM` cannot keep up (consider ScyllaDB/DynamoDB or InnoDB).

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** PostgreSQL 18, PgBouncer, Patroni (HA failover), Citus, AWS RDS/Aurora, Neon, Supabase.
- **Golden Monitoring Signals:**
  - `pg_stat_activity` (active vs `idle in transaction` vs waiting on locks).
  - `pg_stat_user_tables.n_dead_tup` & oldest `backend_xmin` (bloat & XID wraparound age).
  - `pg_stat_replication.replay_lag` (replica lag in bytes/seconds).
  - `pg_stat_bgwriter` / `pg_stat_io` (checkpoint sync time, buffer hit ratio `> 99%`).
  - WAL generation rate (`pg_current_wal_lsn()`).
- **Cost Notes:** Managed Postgres storage IOPS and cross-AZ replication bandwidth dominate at scale. Use `uuidv7()` instead of `uuidv4()` to cut random IOPS and WAL volume by 2x–4x on insert-heavy tables.

---

## 10. Interview Questions

<details>
<summary>1. Why does PostgreSQL need `VACUUM`, whereas MySQL InnoDB does not?</summary>

PostgreSQL implements MVCC by writing **new tuple versions directly into the heap** and leaving old versions (`xmax` set) in place until no active snapshot can see them. Without `VACUUM`, dead tuples accumulate (table/index bloat) and 32-bit transaction IDs (`XID`) eventually wrap around. InnoDB updates rows **in place** and stores old versions in a separate **Undo Log** that is purged automatically.
</details>

<details>
<summary>2. Why is `uuidv7()` in PostgreSQL 18 a huge deal compared to `uuidv4()`?</summary>

`uuidv4()` is completely random, so every `INSERT` lands on a random B-tree leaf page. Once the index exceeds RAM, every insert causes a random disk read + dirty page write + Full-Page Write in WAL—collapsing insert throughput by 5x–10x. `uuidv7()` embeds a 48-bit millisecond timestamp prefix, making inserts monotonic and keeping the active B-tree pages hot in `shared_buffers`.
</details>

<details>
<summary>3. Why do you put PgBouncer in front of PostgreSQL, and what breaks in `transaction` pooling mode?</summary>

Each Postgres connection forks/spawns a separate OS process (~5–10 MB RAM + `ProcArray` snapshot overhead), so 3,000 direct connections thrash CPU and RAM. PgBouncer in `transaction` mode multiplexes thousands of client connections onto ~50–150 backend processes, assigning a backend only for the duration of a transaction. **What breaks:** session-level features like `SET` variables, temporary tables, `LISTEN/NOTIFY`, and older unnamed prepared statements (though modern PgBouncer supports protocol-level named prepared statements).
</details>

<details>
<summary>4. A migration `ALTER TABLE users ADD COLUMN bio TEXT DEFAULT ''` takes 10 ms in staging, but brings down production for 5 minutes. Why?</summary>

`ALTER TABLE` requires an `ACCESS EXCLUSIVE` lock. Even if the metadata change itself takes 1 ms (in modern Postgres), if a long-running analytics `SELECT` or `idle in transaction` session holds an `ACCESS SHARE` lock on `users`, the `ALTER TABLE` blocks waiting for it—and **every new `SELECT`/`INSERT` queues up behind the `ALTER TABLE`**, causing a total outage. Fix: always set `SET lock_timeout = '2s'` before DDL and retry with exponential backoff.
</details>

<details>
<summary>5. How does PostgreSQL 18's Asynchronous I/O (AIO) improve performance under a cold-cache spike?</summary>

Previously, Postgres relied on synchronous `pread()` calls, stalling a backend process on each 8 KB page read when data wasn't in `shared_buffers` or OS page cache (relying loosely on OS `readahead`). PG 18's AIO (`io_uring` / worker-based) submits batches of non-blocking I/O requests concurrently to NVMe queues, delivering up to **3x faster** cold sequential scans, bitmap heap scans, and `VACUUM`.
</details>

---

## 11. Further Reading
- [PostgreSQL 18 Release Notes & Documentation](https://www.postgresql.org/docs/)
- [PgBouncer Documentation](https://www.pgbouncer.org/)
- [Data Storage Fundamentals](../02-data-storage/README.md)

---

**Navigation:** [Prev: 03 Memcached](./03-memcached.md) | [Module Index](./README.md) | [Next: 05 MySQL InnoDB & Vitess](./05-mysql-innodb-and-vitess.md)
