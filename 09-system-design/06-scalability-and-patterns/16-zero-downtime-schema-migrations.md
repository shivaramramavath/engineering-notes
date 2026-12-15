# Zero-Downtime Schema Migrations (System Design Pattern)

> Evolving relational database schemas on multi-hundred-gigabyte tables under live 10x traffic using Expand-Contract, dual-writes, and throttled backfills—without table locks or outages.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Data Engineering & Operations |
| **Level** | Intermediate |
| **Prerequisites** | [15 — Feature Flags, Canary & Blue-Green](./15-feature-flags-canary-and-blue-green.md), [SD_FACTS](../SD_FACTS.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow](#4-step-by-step-flow)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem
In a running distributed system, application servers (`v1` and `v2`) and the database cannot all update atomically in the exact same millisecond. Naive DDL commands cause instant production outages:
- **Table Locks:** A blocking `ALTER TABLE` or `CREATE INDEX` (without `CONCURRENTLY` / `ALGORITHM=INPLACE`) acquires an `ACCESS EXCLUSIVE` lock, queuing all reads and writes until connection pools exhaust.
- **Rolling Deploy Skew:** Dropping or renaming a column breaks `v1` pods that are still serving traffic during a rolling deploy or Blue-Green rollback window.
- **Backfill Replication Lag:** Updating `500M` rows in a single transaction bloats WAL/binlogs, saturates disk IOPS, and pushes read replicas minutes behind.

---

## 2. Forces & Constraints
- **Backward Compatibility:** Every schema change must be compatible with **both `vN` and `vN+1`** application code simultaneously.
- **Lock-Queue Pileup:** Even a fast metadata lock waits behind any long-running `SELECT`—and while it waits, *all* subsequent `SELECT`/`INSERT` queries queue behind the DDL lock!
- **IOPS & Replication Budget:** Backfilling historical rows must stay well below normal write IOPS and replication lag thresholds.

---

## 3. The Pattern & Diagram

```mermaid
flowchart LR
    P1["1. Expand: Add nullable col / new index CONCURRENTLY"] --> P2["2. Dual-Write + Throttled Backfill"]
    P2 --> P3["3. Switch Reads to New Col & Verify Parity"]
    P3 --> P4["4. Contract: Stop Old Writes & Drop Old Col"]
```

*Legend:* **Expand-Contract (Parallel Change)** splits breaking schema edits into 4 independent, backward-compatible phases deployed across separate releases.

---

## 4. Step-by-Step Flow
Suppose we want to rename or split `full_name` into `given_name` and `family_name` on a `500M`-row `users` table:
1. **Phase 1 — Expand (Schema):**
   - Add nullable columns `given_name`, `family_name` (instant metadata-only operation in PostgreSQL 11+ and MySQL 8+ `INSTANT`).
   - Set a short `lock_timeout` (e.g., `2s`) with retry + exponential backoff so DDL never piles up behind a slow analytics query.
2. **Phase 2 — Dual-Write + Throttled Backfill:**
   - Deploy app `v2`: writes to **both** `full_name` and `(given_name, family_name)`; still reads from `full_name`.
   - Run a **throttled background backfill** (e.g., batches of `5,000` rows by primary key range, sleeping or pausing automatically if replica lag `> 100 ms`).
3. **Phase 3 — Switch Reads & Verify:**
   - Deploy app `v3` (behind a feature flag): reads from `(given_name, family_name)` with fallback/shadow-compare against `full_name` to verify `100%` parity.
4. **Phase 4 — Contract (Cleanup):**
   - Deploy app `v4`: stop writing `full_name`.
   - After the rollback window passes, drop `full_name` (and add `NOT NULL` via `NOT VALID` + `VALIDATE CONSTRAINT` to avoid full-table exclusive locks).

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### Lock-Outage vs. Throttled Backfill Math
Consider a `users` table with **`500M` rows** (`100 GB` heap + `40 GB` indexes) serving `5,000 QPS`:
- **Naive Blocking Rewrite / Non-Concurrent Index:** At `200 MB/s` disk I/O, a `100 GB` rewrite takes **`500 s` (`8.3 minutes`)** under an `ACCESS EXCLUSIVE` lock. At `5,000 QPS`, **`2,500,000` queries fail or stall**, exhausting every upstream connection pool.
- **Throttled Backfill (`20,000 rows/sec` cap):**

$$\text{Backfill Duration} = \frac{500,000,000\text{ rows}}{20,000\text{ rows/s}} = \mathbf{25,000\text{ s}} \approx \mathbf{6.94\text{ hours}}$$

- **WAL / Binlog Amplification:** At `300 B` WAL per updated row, `500M` rows generate **`139.7 GB` of extra WAL** (`5.72 MB/s` sustained)—easily absorbed by modern NVMe and cross-AZ links without lagging replicas.

### Behaviour Under Unexpected Traffic (1x → 10x → 100x)
- **1x:** Backfill runs steadily at `20,000 rows/s` with `< 20 ms` replica lag.
- **10x (Sudden Traffic Spike Mid-Backfill):** Replica lag or DB CPU crosses threshold (`> 60%` CPU or `> 100 ms` lag). An **adaptive backfill controller** automatically throttles backfill to `0 rows/s` until the spike subsides—zero impact on live user traffic!
- **100x (Flash Crowd):** Because Phase 1–3 are completely backward-compatible, **emergency rollback** of app code or feature flags works instantaneously without touching the database schema.

---

## 6. Where It Breaks
1. **PostgreSQL `lock_timeout` Omission:** Even `ALTER TABLE ADD COLUMN` (metadata-only) needs a brief `ACCESS EXCLUSIVE` lock. If a `10-minute` reporting query is running, `ALTER TABLE` waits—and **blocks all new `SELECT`/`INSERT` queries behind it**, causing an immediate outage. **Fix:** Always wrap DDL in `SET lock_timeout = '2s';` and retry in a loop.
2. **PostgreSQL Autovacuum Bloat During Backfill:** Updating `500M` rows creates `500M` dead tuples! If autovacuum can't keep up, table size doubles and index scans slow down. **Fix:** Run manual `VACUUM` between backfill chunks or pace backfill to autovacuum speed.
3. **Out-of-Order Dual Writes:** Concurrent updates from `v1` and `v2` or backfill overwriting newer dual-writes. **Fix:** Backfill only `WHERE new_col IS NULL` (or use `updated_at` / DB triggers during transition).

---

## 7. Variants & Combining with Other Patterns
- **Online Schema Change Tools (`gh-ost` / `pt-osc`):** For MySQL engines or column-type changes requiring a shadow table copy, tools like GitHub's `gh-ost` create a shadow table, stream binlog changes, and cut over atomically with automatic replication-lag throttling.
- **PostgreSQL `CREATE INDEX CONCURRENTLY` + `NOT VALID`:** Builds indexes and constraints without blocking writes, then validates in a separate non-blocking pass.
- **Combining with Feature Flags ([15](./15-feature-flags-canary-and-blue-green.md)):** Gate Phase 3 (reading from new columns) behind a flag for instant rollback.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED — GitHub `gh-ost`:** GitHub built and open-sourced `gh-ost` (2016) to run triggerless online MySQL schema migrations using binlog streaming and dynamic throttling based on replica lag and load.
- **DOCUMENTED — Stripe / Braintree Expand-Contract:** Payment platforms publicly document multi-phase Expand-Contract migrations with strict `lock_timeout` guards to maintain `99.999%` availability during schema evolution.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why can a "fast" metadata-only `ALTER TABLE ADD COLUMN` still cause a 5-minute production outage in PostgreSQL?</summary>

- **Concise Answer:** It still requires an `ACCESS EXCLUSIVE` lock for a split second. If a long-running `SELECT` holds a read lock, the `ALTER` waits in the lock queue—and **every incoming read and write queues behind the `ALTER`**, halting the entire table.
- **Go Deeper:** Always set `SET lock_timeout = '2s'` before running DDL so the migration aborts cleanly instead of blocking production traffic, then retry with jitter.
- **Common Trap:** Assuming metadata-only DDL is 100% safe without `lock_timeout`.
</details>

<details>
<summary>2. [Intermediate] Walk through the 4 phases of Expand-Contract to split `full_name` into `first_name` and `last_name` with zero downtime.</summary>

- **Concise Answer:** (1) **Expand:** add nullable `first_name`, `last_name`; (2) **Dual-write + Backfill:** app writes both old & new, throttled job backfills old rows; (3) **Switch reads:** app reads new columns (verified against old); (4) **Contract:** stop writing `full_name`, then drop `full_name`.
- **Go Deeper:** Never combine Phase 1 and Phase 4 in the same deploy; always wait until old application binaries are completely drained.
- **Common Trap:** Backfilling `500M` rows in one `UPDATE users SET ...` statement, which locks the table and blows out WAL/replication.
</details>

<details>
<summary>3. [Intermediate] How do you add a `NOT NULL` constraint to a 500M-row PostgreSQL table without locking writes?</summary>

- **Concise Answer:** Add a `CHECK (col IS NOT NULL) NOT VALID` constraint (metadata-only, instant), then run `ALTER TABLE ... VALIDATE CONSTRAINT ...` (scans table with `SHARE UPDATE EXCLUSIVE` lock, allowing concurrent reads and writes).
- **Go Deeper:** In PostgreSQL 12+, once a validated `CHECK (col IS NOT NULL)` exists, `SET NOT NULL` can skip the full table scan.
- **Common Trap:** Running `ALTER TABLE ALTER COLUMN SET NOT NULL` directly, which scans the entire table under an `ACCESS EXCLUSIVE` lock.
</details>

<details>
<summary>4. [Advanced] During a 6-hour throttled backfill, how do you prevent the backfill from overwriting a newer value just written by a live user?</summary>

- **Concise Answer:** Only backfill rows where the target column is still `NULL` (`WHERE new_col IS NULL`) while dual-writing live requests, or use a database `BEFORE INSERT/UPDATE` trigger during the migration window so every live write populates both old and new columns atomically.
- **Go Deeper:** Triggers are slightly slower per write, whereas `WHERE new_col IS NULL` with dual-write in app code is zero-trigger overhead—just ensure dual-write deploys *before* the backfill starts.
- **Common Trap:** Starting the backfill *before* dual-write is live on 100% of pods, leaving a window of stale rows.
</details>

---

## 10. Further Reading
- [GitHub Engineering — `gh-ost` Online Schema Migrations](https://github.com/github/gh-ost)
- [PostgreSQL Docs — `CREATE INDEX CONCURRENTLY`](https://www.postgresql.org/docs/current/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY)
- [Prisma / Expand-Contract Pattern Guide](https://www.prisma.io/dataguide/types/relational/expand-and-contract-pattern)

---

**Navigation:** [Prev: 15 — Feature Flags, Canary & Blue-Green](./15-feature-flags-canary-and-blue-green.md) | [Module Index](./README.md) | [Next: 17 — Cost-Aware Architecture & FinOps](./17-cost-aware-architecture-and-finops.md)
