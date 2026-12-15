# Relational Databases & When They Win

> Relational databases (RDBMS) remain the default choice for systems of record because ACID transactions, declarative SQL, and mature indexing solve 90% of consistency bugs before they happen—and modern engines like PostgreSQL 18 and Vitess-sharded MySQL scale far beyond single-node limits.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [SQL Fundamentals](../../01-languages/sql/README.md), [Back-of-the-Envelope Estimation](../00-foundations/03-back-of-the-envelope-estimation.md) |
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
- **Plain-English Definition:** A relational database stores structured data in tables with typed columns, enforces constraints (foreign keys, unique indexes, check rules), and lets applications read and mutate multiple rows atomically via SQL.
- **Formal Precision:** Built on Codd's relational model, an RDBMS guarantees **ACID** properties (**Atomicity**, **Consistency**, **Isolation**, **Durability**) using a Write-Ahead Log (WAL), Multi-Version Concurrency Control (MVCC), and B+Tree/Hash/GIN indexes.
- **Why It Exists:** Without database-enforced invariants and atomic multi-row transactions, application code must manually handle partial writes, race conditions, and orphaned references—bugs that only surface under concurrent load.

---

## 2. Intuition & Mental Model
Think of an RDBMS as a **double-entry bank ledger with a strict notary**:
- Every change is first written to an append-only **notary log (WAL)** before the bank tells the customer "confirmed."
- **MVCC** gives every reader a consistent snapshot of the ledger at the moment their query started, so readers never block writers and writers never block readers.
- **PostgreSQL 18** upgrades this engine with:
  - **Asynchronous I/O (AIO / `io_uring`-style):** Overlapping multiple disk reads instead of waiting sequentially, delivering up to **3x faster** cold sequential and bitmap heap scans.
  - **Native `uuidv7()`:** Time-ordered 128-bit UUIDs that append to the right edge of B-trees instead of causing random page splits across the entire index.
  - **B-tree Skip Scan:** Efficiently uses a composite index `(a, b)` even when the query filters only on `b` (when `a` has low cardinality).
- **MySQL + Vitess** takes a battle-tested single-node engine (InnoDB) and places a stateless proxy/routing layer (`VTGate` + `VTTablet`) in front so thousands of app servers share pooled connections across dozens of horizontal shards.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    App[App Pods] --> Pool[PgBouncer / VTGate]
    Pool --> Primary[(Primary RDBMS)]
    Primary -->|WAL Stream| Rep1[(Read Replica 1)]
    Primary -->|WAL Stream| Rep2[(Read Replica 2)]
    Primary -->|fsync| WAL[(Write-Ahead Log)]
    Primary -->|Async Flush| Disk[(Heap / InnoDB Pages)]
```

*Legend:* `Pool` = connection pooler / shard router; `WAL` = durable append-only log; `Disk` = B+Tree data pages flushed asynchronously.

1. **Write Path:** Client sends `COMMIT` -> Engine acquires row locks (without blocking readers) -> Writes redo/undo records to **WAL** and `fsync`s to NVMe -> Updates in-memory **Buffer Pool / Shared Buffers** (dirty pages flushed lazily by background checkpointer) -> Streams WAL bytes to replicas.
2. **Read Path:** Planner picks an index scan, skip scan, or sequential scan -> Checks in-memory Buffer Pool first (`~100 ns` RAM) -> On miss, issues **AIO** batch reads to NVMe (`~20–150 us`).
3. **Vitess Horizontal Sharding:** `VTGate` parses SQL, inspects the **Vindex** (sharding key), routes single-shard queries to one `VTTablet` (which pools connections to its local MySQL `mysqld`), and scatter-gathers cross-shard queries with strict row/timeout guardrails.

---

## 4. Worked Math / Estimation / Simulation
Consider a **10 TB** transactional dataset growing under heavy write load:
- **Shard Sizing (Vitess / Citus):** Keeping each shard under `~320 GB` ensures fast backups, index rebuilds, and replica recovery:
  $$\text{Shards} = \lceil \frac{10 \times 1024\text{ GB}}{320\text{ GB}} \rceil = 32\text{ shards}\ (320.0\text{ GB/shard})$$
- **Connection Storm Math:** Suppose `500` stateless app pods each open a pool of `20` DB connections:
  $$\text{Raw Connections} = 500 \times 20 = 10{,}000\text{ connections}$$
  In PostgreSQL, each backend process consumes `~10 MB` RAM plus context-switch overhead (`10,000 * 10 MB = 97.7 GB` RAM wasted just on idle processes!). Placing **PgBouncer** (transaction pooling) or **Vitess `VTTablet`** in front multiplexes those `10,000` app connections onto `~100` active DB connections.
- **`uuidv4` vs `uuidv7()` B-Tree Locality:** Random `uuidv4` inserts scatter across all leaf pages of a `100 GB` index, forcing constant cache misses and `50%` page-fill fragmentation. Monotonic `uuidv7()` inserts hit only the rightmost hot leaf pages, keeping the active index working set in RAM.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Scale | Architecture | Read/Write Strategy | What Saturates First |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 1 Primary + 1 Standby (Multi-AZ) | All reads/writes on Primary; standby for HA failover | Unindexed queries, missing connection pool |
| **10x** | Primary + Read Replicas + PgBouncer | Route analytical/read-heavy queries to replicas; partition large tables by time/tenant | Primary write IOPS, WAL replication lag, vacuum/autovacuum CPU |
| **100x** | Sharded (Vitess for MySQL, Citus/app-sharding for Postgres) | Shard by `tenant_id` / `user_id`; CQRS to offload search & analytics | Cross-shard joins/2PC, hot-tenant shards, schema migration locks |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Connection Storm** | `FATAL: sorry, too many clients already`, CPU 100% | Lambda/K8s scale-out opens thousands of connections simultaneously | Use PgBouncer (transaction mode) or Vitess `VTTablet`; cap `max_connections` |
| **Replication Lag Spike** | Users read stale data immediately after writing | Heavy write batch or long-running analytical query on replica | Read-your-own-writes routing (sticky to primary for `N` seconds), separate analytics replica |
| **Lock Contention (Hot Row)** | P99 latency spikes to seconds; thread pools exhaust | Flash crowd updates same counter/inventory row in one transaction | Shard hot counters, use async queue/batching, set `lock_timeout` and `statement_timeout` |
| **Autovacuum / TXID Wraparound** | Sudden write stalls or read-only lockup in Postgres | Long-idle transactions prevent dead tuple cleanup | Monitor `xid` age, kill idle-in-transaction sessions, tune `autovacuum_vacuum_cost_limit` |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **PostgreSQL 18** | Rich SQL, AIO, `uuidv7()`, skip scan, JSONB, extensions (PostGIS, pgvector) | Process-per-connection overhead, manual sharding or Citus | Default system of record, complex queries, mixed relational + JSON |
| **MySQL + Vitess** | Proven horizontal sharding, built-in connection pooling, online DDL | Weaker SQL feature set than Postgres, operational complexity of Vitess | High-scale OLTP (`>10 TB` or `>50k` write QPS) needing elastic sharding |
| **NoSQL (KV / Document)** | Native horizontal sharding, schema flexibility | No multi-row ACID joins, eventual consistency trade-offs | Massive key-value throughput or unstructured payloads |

---

## 8. When to Use (and When NOT to Use)
- **Use an RDBMS when:** You need ACID transactions (payments, inventory, bookings), relational integrity (foreign keys), or flexible ad-hoc queries on structured data.
- **Do NOT use a single-node RDBMS when:** You have `>50k–100k` sustained writes/sec without sharding, store multi-PB append-only logs/telemetry (use TSDB/Object Store), or require multi-region active-active writes with sub-10ms local latency (consider CockroachDB/Spanner or leaderless KV).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why not just use NoSQL for everything so we don't have to worry about sharding later?</summary>

- **Concise Answer:** Relational databases handle 95% of workloads cleanly on a single vertical primary + read replicas, and ACID transactions prevent subtle data-corruption bugs that are far more expensive to fix than adding a cache or sharding later.
- **Go Deeper:** Moving from a single RDBMS to sharded RDBMS (Vitess/Citus) or extracting one hot table to KV is well-understood; retrofitting transactions onto an eventually consistent store is painful.
- **Common Trap:** Assuming a relational DB "can't scale." Instagram, GitHub, and Slack scaled MySQL/Postgres to billions of users using read replicas, caching, and sharding.
</details>

<details>
<summary>2. [Intermediate] Why does PostgreSQL 18's native `uuidv7()` matter for write performance?</summary>

- **Concise Answer:** `uuidv4` is completely random, causing every insert into a large B-tree index to hit a random page (cache misses + page splits). `uuidv7()` embeds a millisecond timestamp in the leading bits, making inserts append-mostly at the right edge of the B-tree.
- **Go Deeper:** Sequential inserts keep B-tree leaf pages packed near 90–100% and keep the hot index pages resident in `shared_buffers`, reducing WAL volume and random disk I/O.
- **Common Trap:** Exposing sequential `BIGINT` IDs externally leaks business volume/enumeration; `uuidv7()` gives B-tree locality without easy enumeration (though the timestamp prefix is visible).
</details>

<details>
<summary>3. [Intermediate] How does Vitess scale MySQL without rewriting application SQL?</summary>

- **Concise Answer:** Vitess puts stateless `VTGate` routers in front of `VTTablet` sidecars (one per MySQL instance). Apps talk standard MySQL protocol to `VTGate`, which routes queries using a Vindex and pools connections via `VTTablet`.
- **Go Deeper:** `VTTablet` enforces query timeouts, row limits, and online schema migrations (`VReplication`) so a bad query or resharding operation doesn't take down the shard.
- **Common Trap:** Thinking Vitess magically makes cross-shard `JOIN`s fast—cross-shard scatter-gather still adds latency and should be minimized by choosing the right shard key.
</details>

<details>
<summary>4. [Advanced] What happens during a serverless/K8s traffic spike if you connect directly to PostgreSQL?</summary>

- **Concise Answer:** Thousands of new pods/lambdas open TCP connections simultaneously, exhausting `max_connections`, burning ~10 MB RAM per process, and causing severe context-switching and lock contention.
- **Go Deeper:** Even with fast queries, the OS scheduler thrashes across thousands of `postgres` backend processes. Transaction-mode pooling (PgBouncer) caps active backends to `~2–4x` CPU cores while queuing excess requests cleanly.
- **Common Trap:** Raising `max_connections` to 5,000 instead of adding a pooler—this makes throughput *worse* under load.
</details>

<details>
<summary>5. [Advanced] How does PostgreSQL 18 Asynchronous I/O (AIO) change cold-read behaviour?</summary>

- **Concise Answer:** Previously, Postgres relied on synchronous `pread()` plus OS read-ahead heuristics, stalling a worker on each missing 8 KB page. AIO lets a single backend submit many non-blocking disk reads in parallel, speeding up cold sequential and bitmap scans up to 3x.
- **Go Deeper:** This is especially impactful on cloud NVMe/EBS volumes where per-request I/O latency is `~100–500 us` but queue depth parallelism unlocks much higher IOPS.
- **Common Trap:** Assuming AIO fixes missing indexes—scanning 100M rows 3x faster is still slower than an index lookup returning 10 rows.
</details>

---

## 10. Further Reading
- [PostgreSQL Documentation & Release Notes](https://www.postgresql.org/)
- [Vitess Architecture Documentation](https://vitess.io/docs/)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Module Index](./README.md) | [Next: 01 Document Databases](./01-document-databases.md)
