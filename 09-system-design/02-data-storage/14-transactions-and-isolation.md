# Transactions & Isolation Levels

> How ACID isolation levels (Read Committed, Repeatable Read / Snapshot Isolation, Serializable) prevent dirty reads, non-repeatable reads, and write skew—and how lock contention and SSI aborts behave under 10x–100x spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [DBMS Fundamentals](../../07-cs-fundamentals/dbms/README.md), [Indexing Strategies](./13-indexing-strategies.md) |
| **Time to Read** | 25 minutes |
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
- **Plain-English Definition:** A **transaction** groups multiple reads and writes into an all-or-nothing unit (**Atomicity**). **Isolation levels** define how much concurrent transactions can see each other's uncommitted or in-flight changes, trading off **correctness** against **concurrency/throughput**.
- **Why It Exists:** Without isolation, concurrent requests interleave and corrupt invariants—double-spending a bank balance, overselling the last concert ticket, or leaving two doctors off-call simultaneously (**write skew**).

> For foundational ACID definitions and locking theory, see [DBMS Fundamentals](../../07-cs-fundamentals/dbms/README.md). Here we focus on **system-design implications at scale**.

---

## 2. Intuition & Mental Model
Imagine two accountants editing the same ledger simultaneously:
- **Read Uncommitted:** Accountant B reads numbers while Accountant A is still erasing and rewriting (sees garbage if A rolls back).
- **Read Committed (PostgreSQL default):** Accountant B only sees numbers after A commits—but if B checks the balance twice during one audit, A might commit in between, so the two reads differ (**non-repeatable read**).
- **Snapshot Isolation / Repeatable Read (PostgreSQL/MySQL):** At `BEGIN`, Accountant B takes a **consistent photograph** of the entire ledger. B's reads never change mid-audit, even if A commits. *However*, if A and B read the same premise and edit *disjoint* rows (e.g., A takes Alice off-call, B takes Bob off-call, leaving 0 doctors on-call), neither notices (**write skew**).
- **Serializable:** The database guarantees the final result is identical to running transactions **one at a time**, either via strict 2-Phase Locking (2PL) or **Serializable Snapshot Isolation (SSI)**—aborting and asking one accountant to retry if a cycle is detected.

> **Core Invariant:** Stronger isolation eliminates subtle race conditions (like write skew) at the cost of **higher lock contention or retry/abort rates** under hot-row spikes.

---

## 3. How It Works Inside

```mermaid
sequenceDiagram
    participant T1 as Txn 1 (Alice)
    participant DB as Snapshot Isolation DB
    participant T2 as Txn 2 (Bob)
    Note over DB: Invariant: >= 1 doctor on call (Alice=ON, Bob=ON)
    T1->>DB: BEGIN; SELECT count(*) WHERE on_call=true -> 2
    T2->>DB: BEGIN; SELECT count(*) WHERE on_call=true -> 2
    T1->>DB: UPDATE doctors SET on_call=false WHERE id='Alice'
    T2->>DB: UPDATE doctors SET on_call=false WHERE id='Bob'
    T1->>DB: COMMIT (Success!)
    T2->>DB: COMMIT (Success under Snapshot! Aborted under Serializable!)
```
*Legend: Write skew anomaly under Snapshot Isolation (Repeatable Read): two transactions read the same snapshot, update disjoint rows, and violate a cross-row invariant.*

### Isolation Levels & Anomalies Matrix

| Isolation Level | Dirty Read | Non-Repeatable Read | Lost Update | Write Skew | Typical Mechanism |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Read Committed** | Prevented | Possible | Possible (without `FOR UPDATE`) | Possible | Statement-level MVCC snapshot |
| **Repeatable Read / Snapshot** | Prevented | Prevented | Prevented (PG) / Possible (some DBs) | **Possible** | Transaction-level MVCC snapshot + First-Committer-Wins |
| **Serializable (SSI / 2PL)** | Prevented | Prevented | Prevented | **Prevented** | SIREAD predicate locks (SSI) or 2-Phase Locking |

### Practical Concurrency Control Patterns
1. **Pessimistic Locking (`SELECT ... FOR UPDATE`):** Acquires row-level exclusive locks upfront. Great for high-contention hot rows (inventory decrement) where optimistic retries would waste work—but holds locks across the transaction.
2. **Optimistic Concurrency Control (OCC / `version` column):** `UPDATE items SET qty = qty - 1, version = version + 1 WHERE id = 1 AND version = 5`. Zero lock holding during reads/think-time; retries on `0 rows affected`.
3. **Atomic Single-Statement Update:** `UPDATE accounts SET balance = balance - 100 WHERE id = 1 AND balance >= 100`. Works even under **Read Committed** because PostgreSQL/MySQL re-evaluates the `WHERE` clause on the latest committed row version!

---

## 4. Worked Math / Estimation / Simulation

### Contention & Abort-Rate Simulation Under 1x -> 10x -> 100x Spike (`simulation, illustrative`)
Suppose an optimistic/SSI workload updates `100` hot rows (e.g., flash-sale SKUs) concurrently. We simulate `N` concurrent transactions colliding on those `100` hot rows (`E:\Learning\SD-scratch\storage_part2_calc.py`, 2,000 trials):
- **1x (`5` concurrent transactions on `100` hot rows):** Abort/collision rate = **`2.09%`** (negligible retries).
- **10x (`50` concurrent transactions on `100` hot rows):** Abort/collision rate = **`20.95%`** (1 in 5 transactions retries, adding ~25% extra DB load).
- **100x (`500` concurrent transactions on `100` hot rows):** Abort/collision rate = **`80.13%`** (livelock! 4 out of 5 transactions abort and retry, triggering a **retry storm** that collapses throughput to near zero).

**Design Takeaway:** Optimistic locking / SSI works great at low-to-moderate contention (`1x`), degrades at `10x`, and **livelocks at `100x`** on hot rows unless you serialize via a queue, shard the hot counter, or use bounded pessimistic locking.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Normal):** Transactions complete in `1–5 ms`; lock queues are empty; SSI false-positive aborts are `< 1%`.
- **10x (Spike):**
  - Long-running transactions (e.g., calling an external payment API *inside* a DB `BEGIN...COMMIT`) hold row locks for `500 ms+`, stalling 10x more writers behind them.
  - **Adaptation:** Move all external HTTP/RPC calls **outside** DB transactions; keep transactions `< 10 ms`.
- **100x (Flash Sale / Hot-Row Stampede):**
  - A single SKU (`inventory WHERE id = 999`) receives `10,000` concurrent `UPDATE`s/sec $\rightarrow$ row-lock queue explodes, connection pool exhausts, and OCC/SSI aborts hit `80%+`.
  - **Adaptation:** Break the single hot row! Use **sharded inventory counters** (e.g., 20 sub-rows `sku_999#0..19`, each holding 5% of stock), **Redis Lua atomic decrement** + async DB reconciliation, or an **in-memory single-writer queue** (Kafka/actor).

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **External API call inside transaction** | DB connection pool hits 100% and API times out | Holding row locks/MVCC snapshot while waiting `500 ms` on Stripe/HTTP | Use **Outbox Pattern**; commit DB first, call external API asynchronously |
| **Deadlock storm under 10x load** | `ERROR: deadlock detected` spikes across logs | Txn A locks row 1 then row 2; Txn B locks row 2 then row 1 | Enforce **canonical lock ordering** (always lock `ORDER BY id ASC`) |
| **SSI / OCC retry storm (livelock)** | CPU 100%, zero forward progress during flash sale | `80%+` abort rate + unjittered immediate retries | Cap retries (`max 3` + exponential backoff + jitter), or shard hot rows |
| **Idle-in-transaction bloat** | Table size doubles; read latency climbs steadily | App opens `BEGIN`, crashes/pauses without `COMMIT`, blocking `VACUUM` | Set `idle_in_transaction_session_timeout = '5s'` and `lock_timeout = '2s'` |

---

## 7. Trade-Offs & Alternatives

| Strategy | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Read Committed + Atomic SQL** | Highest concurrency, zero SSI aborts | Must carefully guard multi-step invariants | Standard CRUD, single-row balance/counter checks |
| **Repeatable Read / Snapshot** | Consistent multi-query reads; no dirty/non-repeatable reads | Vulnerable to **write skew** | Reporting/export jobs, multi-read consistent views |
| **Serializable (SSI)** | Prevents *all* anomalies including write skew without blocking readers | Aborts (`SQLSTATE 40001`) require app retry logic; degrades under hot-row spikes | Financial ledgers, booking/scheduling invariants |
| **Pessimistic (`FOR UPDATE`)** | Zero wasted work on hot rows (queueing instead of aborting) | Holds locks; deadlock risk if order inconsistent | High-contention inventory/seat allocation |

---

## 8. When to Use (and When NOT to Use)
- **Use `Read Committed` (default)** for 90% of OLTP endpoints, paired with atomic `UPDATE ... WHERE` or `SELECT ... FOR UPDATE` where needed.
- **Use `Serializable` (SSI)** for complex multi-row invariants (double-entry ledgers, on-call scheduling) *with* retry middleware for `40001` serialization failures.
- **Do NOT hold a DB transaction open** across network calls, user think-time, or batch loops (`> 50 ms`).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is Write Skew, and which isolation levels prevent it?</summary>

- **Concise Answer:** Write skew occurs when two concurrent transactions read an overlapping dataset (e.g., "2 doctors are on call"), make decisions based on it, and update **disjoint** rows (Alice goes off-call, Bob goes off-call), violating a cross-row invariant.
- **Go Deeper:** **Snapshot Isolation (Repeatable Read)** does *not* prevent write skew because the two transactions modify different rows (`id='Alice'` vs `id='Bob'`). Only **Serializable** (or explicit `SELECT ... FOR UPDATE` / materialized lock row) prevents it.
- **Common Trap:** Assuming `REPEATABLE READ` in PostgreSQL prevents all concurrency anomalies—it prevents lost updates, *not* write skew!
</details>

<details>
<summary>2. [Intermediate] How does PostgreSQL's Serializable Snapshot Isolation (SSI) work without blocking readers?</summary>

- **Concise Answer:** Unlike 2-Phase Locking (which blocks readers/writers with locks), SSI lets transactions run concurrently on MVCC snapshots while tracking read-write dependency edges (`SIREAD` locks) to detect dangerous cycles and abort one transaction.
- **Go Deeper:** Because SSI is optimistic, your application **must** implement a retry loop for `SQLSTATE 40001` (`could not serialize access`).
- **Common Trap:** Turning on `ISOLATION LEVEL SERIALIZABLE` without adding application-level retry logic—users will see random 500 errors under concurrent load.
</details>

<details>
<summary>3. [Intermediate] Why is calling a third-party payment API inside a database transaction an anti-pattern?</summary>

- **Concise Answer:** The DB connection and row locks remain held for the entire `200–2,000 ms` external HTTP round-trip, starving the connection pool and blocking concurrent writers under even moderate load.
- **Go Deeper:** Use the **Transactional Outbox Pattern** (or two-step state machine: `PENDING` $\rightarrow$ call Stripe outside txn $\rightarrow$ `PAID`).
- **Common Trap:** Wrapping an entire checkout saga in one `BEGIN ... COMMIT` block "for safety."
</details>

<details>
<summary>4. [Advanced] During a 100x flash sale for a single popular item (`stock = 500`), both `FOR UPDATE` and `Serializable` grind to a halt. How do you fix it?</summary>

- **Concise Answer:** Eliminate single-row contention by **sharding the inventory row** into `K` sub-rows (e.g., `20` rows each with `stock = 25`, picked randomly per request) or handling the atomic decrement in **Redis** (`DECRBY` / Lua) and persisting orders asynchronously via Kafka.
- **Go Deeper:** If a sub-row hits 0 while others have stock, fall back to another shard (or rebalance). This increases write concurrency by `K`x immediately.
- **Common Trap:** Increasing DB connection pool size from 50 to 5,000—all 5,000 connections will just pile up behind the same 1 row lock and thrash CPU.
</details>

<details>
<summary>5. [Advanced] How do you prevent deadlocks when transactions must lock multiple accounts (e.g., bank transfers `A -> B` and `B -> A`)?</summary>

- **Concise Answer:** Enforce **canonical lock ordering**: always lock rows in ascending primary key order (`IF from_id < to_id LOCK from THEN to ELSE LOCK to THEN from`).
- **Go Deeper:** Canonical ordering breaks the circular-wait condition required for deadlocks, turning deadlocks into clean, bounded lock waits.
- **Common Trap:** Relying solely on database deadlock detection (which takes ~1 s per cycle and aborts transactions) instead of fixing lock order.
</details>

---

## 10. Further Reading
- [DBMS Fundamentals (Local Notes)](../../07-cs-fundamentals/dbms/README.md)
- [PostgreSQL 18 Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
- [Jepsen Consistency Models](https://jepsen.io/consistency)

---

**Navigation:** [Prev: Indexing Strategies](./13-indexing-strategies.md) | [Module Index](./README.md) | [Next: Database Internals](./15-database-internals.md)
