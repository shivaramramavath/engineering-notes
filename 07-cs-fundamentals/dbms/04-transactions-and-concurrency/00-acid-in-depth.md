# ACID Properties in Depth

> **Summary:** ACID (Atomicity, Consistency, Isolation, Durability) is the set of four transactional guarantees that keep relational database state valid despite concurrent access and system failures.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [DBMS Module Index](../README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–25 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
A **transaction** is a logical unit of work consisting of one or more database operations (reads, writes, deletes) that must execute reliably. **ACID** defines the four core guarantees a Database Management System (DBMS) provides for transactions:

1. **Atomicity (All-or-Nothing):** Either every operation in a transaction succeeds and is permanently applied, or none of them take effect.
2. **Consistency (Invariant Preservation):** A transaction transforms the database from one valid state (satisfying all schema constraints, triggers, and application invariants) to another valid state.
3. **Isolation (Concurrency Control):** Concurrent execution of multiple transactions produces the same observable database state as if they had executed serially, one after another (at full serializability; weaker levels trade strict equivalence for throughput).
4. **Durability (Persistence):** Once a transaction commits, its changes survive crashes, power outages, and restarts.

---

## 2. Why It Exists
Without ACID guarantees, real-world multi-user systems suffer from two fundamental classes of failure:
- **System & Process Failures:** A server crashes mid-transfer after debiting Account A but before crediting Account B, leaving money destroyed.
- **Concurrency Race Conditions:** Two ATMs read the same balance simultaneously, both approve withdrawals, and the final balance becomes corrupted (lost update).

ACID shifts the burden of crash recovery and concurrency correctness from ad-hoc application code into the DBMS engine's transaction manager, lock/MVCC manager, and recovery manager.

---

## 3. Intuition & Analogy
Imagine transferring \$500 from Savings to Checking at a bank:
- **Atomicity:** The teller cannot hand you a receipt saying the transfer happened if only the withdrawal from Savings occurred. Both legs happen, or neither does.
- **Consistency:** Total money across Savings + Checking before and after the transfer must remain constant, and neither account may violate a non-negative balance rule.
- **Isolation:** If an auditor calculates the bank's total deposits while your transfer is mid-flight, they must not see \$500 missing from Savings before it arrives in Checking.
- **Durability:** Once the teller stamps your receipt "Committed," a power outage in the bank branch five seconds later cannot erase your transfer.

---

## 4. How It Works
Each ACID property is enforced by a distinct subsystem inside the DBMS (with Consistency spanning both DBMS constraints and application logic):

```mermaid
flowchart TD
    TX["Transaction T"] --> A["Atomicity: Undo Log / Rollback"]
    TX --> C["Consistency: Constraints + App Invariants"]
    TX --> I["Isolation: Locks / 2PL / MVCC"]
    TX --> D["Durability: WAL + Redo Log + fsync"]
    A --> RM["Recovery Manager"]
    D --> RM
    I --> CM["Concurrency Control Manager"]
    C --> EE["Execution Engine & Schema Validator"]
```

- **Atomicity** is implemented using **Write-Ahead Logging (WAL)** undo records (or shadow paging) so uncommitted writes can be rolled back on `ABORT` or crash recovery.
- **Consistency** is enforced by DBMS integrity constraints (`PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, `UNIQUE`, `NOT NULL`, triggers) combined with correct application transaction logic.
- **Isolation** is enforced by **concurrency control** protocols such as Strict Two-Phase Locking (2PL), Timestamp Ordering, or Multi-Version Concurrency Control (MVCC).
- **Durability** is guaranteed by flushing redo log records to non-volatile storage (`fsync`) *before* acknowledging `COMMIT` to the client.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Transaction** | A sequence of database operations (`BEGIN` ... `COMMIT`/`ROLLBACK`) treated as a single logical unit of work. |
| **Atomicity** | Guarantee that all operations of a transaction complete or none are reflected in the database. |
| **Consistency** | Property that a transaction moves the database from one valid state to another, preserving all defined invariants. |
| **Isolation** | Property that concurrent transactions do not interfere with each other's intermediate states. |
| **Durability** | Guarantee that committed changes persist across system crashes and power failures. |
| **Write-Ahead Logging (WAL)** | Protocol requiring log records to be written to durable storage before corresponding dirty data pages hit disk. |
| **Commit** | Signal that a transaction has finished successfully and its effects must be made permanent. |
| **Abort / Rollback** | Signal that a transaction has failed or been cancelled and all its partial effects must be undone. |

---

## 6. Worked Example / Numerical
Consider a bank transfer of **\$200** from Account `A` (initial balance = **\$1,000**) to Account `B` (initial balance = **\$500**).
Invariant: `A + B = $1,500` and `A >= 0`, `B >= 0`.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 200 WHERE id = 'A'; -- A becomes 800 (uncommitted)
-- Suppose a power failure occurs RIGHT HERE before the next UPDATE!
UPDATE accounts SET balance = balance + 200 WHERE id = 'B'; -- Never executed
COMMIT;
```

**Step-by-step DBMS enforcement:**
1. Before modifying `A`, the DBMS writes an **undo log record** `<T1, A, old=1000, new=800>` to the WAL.
2. When the server restarts after the crash, the **Recovery Manager** scans the WAL and sees `T1` has no `COMMIT` record.
3. **Atomicity** triggers an **UNDO** of `T1`, restoring `A` back to `1000`.
4. **Consistency** is preserved: `A + B = 1000 + 500 = 1500`.
5. If `T1` had reached `COMMIT` and the DBMS flushed the commit record to disk (`fsync`), then even if the data pages for `A` and `B` were still in the in-memory buffer pool when power failed, **Durability** ensures the Recovery Manager **REDOs** both writes on restart so `A = 800`, `B = 700`.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Benefit | Cost / Trade-Off |
| :--- | :--- | :--- |
| **Atomicity & Durability** | Eliminates partial updates and data loss on crash. | Synchronous WAL `fsync` on every commit adds disk I/O latency (mitigated by group commit). |
| **Isolation** | Prevents race conditions (dirty reads, lost updates, write skew). | Stricter isolation requires locks, version chains, or aborts, reducing concurrent throughput. |
| **Consistency** | Centralises data integrity checks in the database. | Complex constraints and triggers add CPU/I/O overhead per write. |

---

## 8. Comparison Table
| Property | Primary Mechanism | Failure / Hazard Prevented | Responsibility |
| :--- | :--- | :--- | :--- |
| **Atomicity** | Undo logs (WAL) / Shadow paging | Partial transaction execution on crash/abort | DBMS Recovery Manager |
| **Consistency** | Schema constraints, triggers, app logic | Invalid data states, broken invariants | DBMS + Application |
| **Isolation** | 2PL, MVCC, SSI, Timestamp Ordering | Dirty reads, lost updates, phantoms, write skew | DBMS Concurrency Manager |
| **Durability** | Redo logs (`fsync` before `COMMIT` ack) | Loss of committed data on power/OS crash | DBMS Recovery Manager |

---

## 9. Real-World Usage
- **PostgreSQL:** Enforces Atomicity and Durability via WAL (`pg_wal`) with `fsync=on` by default, and Isolation via MVCC + tuple write locks + Serializable Snapshot Isolation (SSI).
- **MySQL (InnoDB):** Enforces Atomicity via undo logs (in the undo tablespace), Durability via redo logs (`innodb_flush_log_at_trx_commit = 1` for full durability), and Isolation via MVCC + Next-Key Locks.
- **High-Throughput Tuning:** Systems sometimes relax Durability (e.g., `synchronous_commit = off` in PostgreSQL or `innodb_flush_log_at_trx_commit = 2` in MySQL) for higher TPS, trading up to ~1 second of recent commits on OS crash.

---

## 10. Common Misconceptions
1. **"Consistency in ACID is solely the database's job."**
   *Correction:* The DBMS enforces structural constraints (`CHECK`, `FOREIGN KEY`), but application-level invariants (e.g., "a transfer must debit one account and credit another by the same amount") require the application to write correct transaction logic.
2. **"ACID means every query runs under Serializable isolation by default."**
   *Correction:* Most RDBMSs default to weaker isolation levels (PostgreSQL defaults to **Read Committed**; MySQL InnoDB defaults to **Repeatable Read**).
3. **"Consistency in ACID is the same as Consistency in CAP."**
   *Correction:* ACID Consistency is about *invariant validity*; CAP Consistency (linearizability) is about *all distributed replicas observing the latest write*.

---

## 11. Quick Revision
- **Atomicity:** All-or-nothing execution, enforced via undo logging / rollback.
- **Consistency:** Valid state to valid state, enforced via DB constraints + valid app logic.
- **Isolation:** Concurrent transactions do not corrupt each other's view, enforced via 2PL/MVCC.
- **Durability:** Committed data survives crashes, enforced via WAL redo logs flushed to disk (`fsync`).
- **A, I, D** are purely DBMS mechanisms; **C** is a shared responsibility between the DBMS and the application.
- **1-Minute Spoken Interview Answer:** "ACID stands for Atomicity, Consistency, Isolation, and Durability. Atomicity ensures a transaction is all-or-nothing using undo logs so crashes or aborts never leave partial updates. Consistency means every transaction takes the database from one valid state to another, combining database constraints with correct application invariants. Isolation ensures concurrent transactions don't interfere with each other's intermediate states, implemented via locking or MVCC. Durability guarantees that once a transaction commits, its changes survive crashes because the Write-Ahead Log is flushed to non-volatile storage before acknowledging the commit."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What does ACID stand for, and which subsystem enforces each property?</summary>

- **Concise Answer (2–5 sentences):** ACID stands for Atomicity, Consistency, Isolation, and Durability. The Recovery Manager enforces Atomicity (via undo logs) and Durability (via redo logs and `fsync`). The Concurrency Control Manager enforces Isolation (via locks or MVCC), while Consistency is jointly enforced by schema constraints and application transaction logic.
- **Go Deeper:** In modern engines like InnoDB and PostgreSQL, Write-Ahead Logging (WAL) unifies crash recovery for both Atomicity and Durability.
- **Likely Follow-Up:** Which of the four properties is most dependent on the application developer? (Consistency, because the DB cannot know business invariants that span multiple rows/tables unless explicitly encoded.)
- **Common Trap:** Saying the DBMS enforces all four properties automatically without any help from application code for Consistency.
</details>

<details>
<summary>2. [Basic] How is Durability guaranteed if modified data pages are still only in RAM at commit time?</summary>

- **Concise Answer (2–5 sentences):** The DBMS does not need to flush every modified data page to disk at commit time. Instead, it writes sequential redo log records to the Write-Ahead Log (WAL) and calls `fsync` on the log before returning `COMMIT` success. On crash recovery, the Recovery Manager replays the WAL redo records to reconstruct any committed changes missing from data files.
- **Go Deeper:** Sequential WAL writes are orders of magnitude faster than random 8 KB / 16 KB data page writes, which is why WAL + buffer pool caching is universal.
- **Likely Follow-Up:** What happens if `synchronous_commit` or `innodb_flush_log_at_trx_commit` is turned off? (You gain throughput but risk losing the last few milliseconds or second of committed transactions on power loss.)
- **Common Trap:** Claiming the DBMS flushes all dirty data pages to disk on every `COMMIT`.
</details>

<details>
<summary>3. [Basic] How does ACID Consistency differ from CAP Theorem Consistency?</summary>

- **Concise Answer (2–5 sentences):** ACID Consistency means a transaction preserves all database invariants and integrity constraints (a correctness property of state transitions). CAP Consistency means linearizability—every read in a distributed system receives the most recent write or an error (a recency/visibility property across replicas).
- **Go Deeper:** A single-node ACID database has no CAP replication trade-off, while a distributed database can be both ACID-consistent and eventually consistent (e.g., replicas converge to valid states) or strongly consistent.
- **Likely Follow-Up:** Can a system have ACID transactions and still choose AP in CAP? (Only if it relaxes strict global linearizability/serializability across partitions, e.g., causal or local transactions.)
- **Common Trap:** Confusing schema/invariant validity with replica synchronization.
</details>

<details>
<summary>4. [Intermediate] Why is Atomicity alone not enough without Isolation?</summary>

- **Concise Answer (2–5 sentences):** Atomicity ensures that a failing transaction rolls back its own partial writes, but while that transaction is still running, another concurrent transaction could read its uncommitted intermediate state (a dirty read). If the first transaction then aborts, the second transaction has already acted on phantom data that never existed. Isolation prevents transactions from observing each other's uncommitted or inconsistent intermediate states.
- **Go Deeper:** This exact dependency is why recoverable and cascadeless schedules matter in concurrency theory.
- **Likely Follow-Up:** Which isolation level allows dirty reads? (Read Uncommitted in the SQL standard, though PostgreSQL maps Read Uncommitted to Read Committed.)
- **Common Trap:** Assuming Atomicity automatically hides uncommitted writes from other transactions.
</details>

<details>
<summary>5. [Intermediate] Explain how a DBMS can guarantee Atomicity when a transaction modifies 1,000 rows and fails on row 999.</summary>

- **Concise Answer (2–5 sentences):** For every row modified, the DBMS records the before-image (undo record) in the undo log / WAL before or as the change is made. When row 999 fails (e.g., due to a `CHECK` constraint violation or explicit `ROLLBACK`), the DBMS walks backward through the transaction's undo records and restores every modified row to its original state.
- **Go Deeper:** In MVCC systems like PostgreSQL, old tuple versions remain in the heap until `VACUUM`, so aborting a transaction simply marks the transaction ID as aborted in the commit log (`pg_xact`), making rollback $O(1)$!
- **Likely Follow-Up:** Does rolling back a huge `DELETE` take the same time in PostgreSQL vs MySQL InnoDB? (In PostgreSQL it's near-instant via transaction status flags; in InnoDB it must actively apply undo log records, which can take significant time.)
- **Common Trap:** Thinking rollback simply discards an in-memory buffer—large transactions spill dirty pages to disk before committing.
</details>

<details>
<summary>6. [Intermediate] What is the performance cost of full Durability, and how do databases optimize it?</summary>

- **Concise Answer (2–5 sentences):** Full Durability requires flushing WAL records to non-volatile storage (`fsync`) on every commit, which incurs disk/SSD sync latency and limits single-thread TPS. Databases optimize this with **group commit**, batching WAL records from multiple concurrent committing transactions into a single `fsync` call.
- **Go Deeper:** Non-volatile write caches with battery/capacitor backup (BBU) on RAID controllers or NVMe drives also reduce `fsync` latency without sacrificing durability.
- **Likely Follow-Up:** When is it acceptable to relax Durability? (For ephemeral analytics, session caches, or telemetry where losing 1 second of data is cheaper than extra hardware.)
- **Common Trap:** Thinking `write()` to the OS page cache is durable—without `fsync()`, a power loss wipes the OS cache.
</details>

<details>
<summary>7. [Intermediate] Can a database be ACID-compliant if its default isolation level is Read Committed?</summary>

- **Concise Answer (2–5 sentences):** Yes, in practice "ACID-compliant" engines support full Serializable isolation when requested, even though they default to Read Committed (PostgreSQL) or Repeatable Read (MySQL InnoDB) for higher concurrency. However, under Read Committed, anomalies like non-repeatable reads and lost updates can occur unless the application explicitly uses `SELECT ... FOR UPDATE` or raises the isolation level.
- **Go Deeper:** In strict academic definitions, "Isolation" in ACID originally meant Serializability, which is why engineers must always check both the engine's capabilities and the active isolation level.
- **Likely Follow-Up:** What is PostgreSQL's default isolation level vs MySQL InnoDB's? (PostgreSQL: Read Committed; MySQL InnoDB: Repeatable Read.)
- **Common Trap:** Assuming any transaction inside an "ACID database" is automatically immune to race conditions like lost updates.
</details>

<details>
<summary>8. [Advanced] Why do many systems say "C" in ACID is a property of the application, whereas "A, I, D" are properties of the database?</summary>

- **Concise Answer (2–5 sentences):** A, I, and D are domain-independent mechanisms that the DBMS can enforce without understanding business semantics. Consistency, however, depends on application invariants—for example, if a developer splits a money transfer into two separate auto-committed transactions, the DBMS enforces A, I, and D on each individually, yet the overall business invariant is violated.
- **Go Deeper:** Even within a single transaction, if a developer forgets to check `balance >= amount` or omits a `FOREIGN KEY`, the DBMS happily commits a logically inconsistent state.
- **Likely Follow-Up:** How can we push more Consistency guarantees into the DBMS? (Use `CHECK` constraints, `FOREIGN KEY`s, `UNIQUE` indexes, and `EXCLUDE` constraints.)
- **Common Trap:** Treating Consistency as purely a `CHECK` constraint feature and forgetting multi-row/multi-statement application invariants.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A transaction `T1` debits \$100 from Account `X` (balance \$300) and credits \$100 to Account `Y` (balance \$200). `T1` writes `X = 200`, writes `Y = 300`, and then crashes *before* writing its `COMMIT` record to the WAL. What must the DBMS do on restart, and which ACID properties are involved?
- **Solution:** On restart, the Recovery Manager sees `T1` has no `COMMIT` record in the WAL. It uses the undo records to restore `X = 300` and `Y = 200` (**Atomicity**), ensuring the invariant `X + Y = 500` holds (**Consistency**).

**Problem 2:** Two concurrent transactions `T1` and `T2` both read `stock = 5` for `item_id = 42`, subtract 1, and write `stock = 4`. Both commit. Which ACID property failed to prevent this, and why?
- **Solution:** **Isolation** failed (assuming Read Committed without row locks). Both transactions executed atomically, durably, and without violating `stock >= 0`, yet their interleaving caused a **Lost Update** anomaly. Fixing it requires `UPDATE items SET stock = stock - 1` (atomic read-modify-write), `SELECT ... FOR UPDATE`, or Repeatable Read / Serializable isolation.

---

## 14. Further Reading
- [PostgreSQL Documentation: Transaction Isolation & WAL](https://www.postgresql.org/docs/current/mvcc.html)
- [MySQL 8.0 Reference Manual: InnoDB and the ACID Model](https://dev.mysql.com/doc/refman/8.0/en/mysql-acid.html)
- Silberschatz, Korth, Sudarshan — *Database System Concepts*, Chapter 17 (Transactions)
- Martin Kleppmann — *Designing Data-Intensive Applications*, Chapter 7 (Transactions)

---
**Navigation:** [Previous: —](./README.md) | [Module Index](./README.md) | [Next: Transaction States](./01-transaction-states.md)
