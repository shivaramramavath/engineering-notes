# Transaction States

> **Summary:** The transaction state machine models the lifecycle of a database transaction from Active execution through Partially Committed, Committed, Failed, and Aborted states.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [ACID Properties in Depth](./00-acid-in-depth.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–20 min |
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
A transaction does not simply jump from "not started" to "done." Because disk writes, constraint checks, and crash recovery take time, the DBMS tracks every transaction through five canonical **transaction states**:
1. **Active:** The initial state while the transaction is executing reads and writes.
2. **Partially Committed:** The final statement has executed, and the DBMS is flushing logs/checking deferred constraints before making the commit durable.
3. **Committed:** The commit log record is safely on durable storage; the transaction cannot be rolled back.
4. **Failed:** Normal execution can no longer proceed (due to a runtime error, constraint violation, deadlock victim selection, or crash).
5. **Aborted:** All changes have been rolled back and the database is restored to its pre-transaction state; the transaction can then be restarted or killed.

---

## 2. Why It Exists
There is a critical window between "the client sent `COMMIT`" and "the changes are durably on disk." If a power failure or deferred constraint violation occurs inside that window, the DBMS must know whether to roll back (undo) or finish committing (redo). Tracking explicit states lets the Transaction Manager and Recovery Manager make deterministic decisions during runtime and after crashes.

---

## 3. Intuition & Analogy
Think of submitting an online credit card payment:
- **Active:** You are adding items to your cart and entering your card details.
- **Partially Committed:** You click "Pay Now." The request has been sent, but the bank hasn't confirmed funds or written the ledger entry yet.
- **Committed:** The bank confirms and records the charge; you get an order confirmation number.
- **Failed:** Your card is declined or the network drops mid-authorization.
- **Aborted:** The temporary hold is released, your cart is unchanged, and you can either retry with another card or cancel.

---

## 4. How It Works
```mermaid
stateDiagram-v2
    [*] --> Active: BEGIN
    Active --> PartiallyCommitted: Final statement executed
    Active --> Failed: Error / Deadlock / Crash
    PartiallyCommitted --> Committed: WAL fsync succeeds
    PartiallyCommitted --> Failed: Flush error / Deferred constraint fails
    Failed --> Aborted: Rollback / Undo complete
    Committed --> [*]
    Aborted --> [*]
```

- **Active → Partially Committed:** All SQL statements in the transaction have run, but the `COMMIT` record is not yet durable on disk.
- **Partially Committed → Committed:** The WAL commit record is flushed (`fsync`) to stable storage, and deferred constraints pass. Locks (in Strict 2PL) are released.
- **Active / Partially Committed → Failed:** Triggered by an explicit `ROLLBACK`, constraint failure, deadlock abort, or hardware/OS crash.
- **Failed → Aborted:** The Recovery Manager undoes any modifications made by the transaction. Once aborted, the DBMS either restarts the transaction (if aborted due to internal concurrency/deadlock) or returns an error to the client.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Active State** | State during which a transaction is actively executing read/write operations. |
| **Partially Committed** | State after the final operation executes, before the commit record is durably flushed to disk. |
| **Committed State** | Terminal success state reached once the commit WAL record is durable on disk. |
| **Failed State** | State entered when normal execution cannot continue due to an error, abort, or crash. |
| **Aborted State** | Terminal failure state reached after all partial changes have been rolled back. |
| **Deferred Constraint** | A constraint (e.g., `DEFERRABLE INITIALLY DEFERRED`) checked at `COMMIT` time rather than per statement. |
| **Transaction ID (XID)** | Unique monotonic identifier assigned to a transaction that performs writes. |

---

## 6. Worked Example / Numerical
Trace a transaction `T1` transferring inventory with a `DEFERRABLE` foreign key or `CHECK` constraint:

```sql
BEGIN;                                                -- State: Active
UPDATE warehouse SET qty = qty - 10 WHERE id = 1;     -- State: Active (WAL undo written)
UPDATE warehouse SET qty = qty + 10 WHERE id = 2;     -- State: Active (WAL undo written)
COMMIT;                                               -- State: Partially Committed
```

**Two possible outcomes from `Partially Committed`:**
1. **Success path:** Deferred constraints pass, WAL record `<T1, COMMIT>` is flushed via `fsync` -> `T1` enters **Committed**. Client receives `COMMIT` acknowledgement.
2. **Failure path:** Suppose a deferred constraint fails OR the disk controller errors during `fsync`:
   - `T1` transitions from **Partially Committed** -> **Failed**.
   - The DBMS executes undo records `<T1, warehouse(2), ...>` and `<T1, warehouse(1), ...>`.
   - `T1` transitions to **Aborted**, and the client receives an error.

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantage:** Clear separation between *execution* (`Active`), *durability boundary* (`Partially Committed` -> `Committed`), and *cleanup* (`Failed` -> `Aborted`) prevents ambiguous crash states.
- **Trade-Off:** Holding locks until `Committed` (not just `Partially Committed`) slightly extends lock duration during `fsync`, but is mandatory to prevent other transactions from reading uncommitted data that might still fail during commit.

---

## 8. Comparison Table
| State | Can Still Fail? | Changes Visible to Others? | Locks Still Held? | Next Possible State(s) |
| :--- | :---: | :---: | :---: | :--- |
| **Active** | Yes | No (under Read Committed+) | Yes | Partially Committed, Failed |
| **Partially Committed** | Yes | No | Yes | Committed, Failed |
| **Committed** | No | Yes | Released | Terminal (Done) |
| **Failed** | Already failed | No | Yes (until rollback finishes) | Aborted |
| **Aborted** | Already failed | No | Released | Terminal (Restart or Kill) |

---

## 9. Real-World Usage
- **PostgreSQL (`pg_xact` / CLOG):** Stores 2 bits per Transaction ID (`IN_PROGRESS`, `COMMITTED`, `ABORTED`, `SUB_COMMITTED`) in `pg_xact` so any reader inspecting a tuple's `xmin`/`xmax` can immediately determine the transaction's state.
- **Savepoints (`SAVEPOINT sp1`):** Allow a transaction to partially roll back within the `Active` state without transitioning the entire transaction to `Failed` -> `Aborted`.
- **Distributed 2PC:** Adds a `Prepared` state between `Active` and `Committed` where the participant has flushed its local WAL and promised not to abort unilaterally.

---

## 10. Common Misconceptions
1. **"Once `COMMIT` is issued in SQL, the transaction is immediately Committed."**
   *Correction:* It first enters `Partially Committed`. If a deferred constraint fails or the server crashes before the WAL `COMMIT` record is `fsync`ed, it transitions to `Failed` -> `Aborted`.
2. **"Failed and Aborted are the same state."**
   *Correction:* `Failed` means the transaction can no longer proceed; `Aborted` means the rollback/undo work is *complete* and the database is clean again.
3. **"A transaction that is Aborted is always killed permanently."**
   *Correction:* If aborted by the DBMS (e.g., deadlock victim or serialization failure `40001`), the DBMS or application can **restart** it as a new transaction.

---

## 11. Quick Revision
- Five states: **Active**, **Partially Committed**, **Committed**, **Failed**, **Aborted**.
- **Partially Committed** is the critical durability checkpoint after the last statement runs but before WAL `fsync` completes.
- **Committed** is irrevocable; changes can only be reversed by a *new* compensating transaction.
- **Failed -> Aborted** performs undo/rollback and releases locks.
- PostgreSQL tracks transaction status in `pg_xact` (`IN_PROGRESS`, `COMMITTED`, `ABORTED`).
- **1-Minute Spoken Interview Answer:** "A transaction moves through five states: Active, Partially Committed, Committed, Failed, and Aborted. It starts in Active while running reads and writes. Once the final statement executes, it enters Partially Committed while the DBMS checks deferred constraints and flushes the WAL commit record to disk. If that succeeds, it becomes Committed and releases its locks. If an error, deadlock, or crash occurs in Active or Partially Committed, it moves to Failed, rolls back all partial writes using undo logs, and reaches Aborted."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between the Partially Committed and Committed states?</summary>

- **Concise Answer (2–5 sentences):** In the Partially Committed state, the transaction's final SQL statement has finished executing, but its commit log record has not yet been durably flushed to disk (and deferred constraints may still be pending). In the Committed state, the WAL commit record is safely on non-volatile storage, making the transaction permanent and irrevocable.
- **Go Deeper:** If power fails while a transaction is Partially Committed, recovery will treat it as Failed and roll it back.
- **Likely Follow-Up:** What if a crash happens *after* the WAL commit record is flushed, but *before* the client receives the `COMMIT` OK response? (The transaction is still Committed in the DB; the client just sees a dropped connection and must check idempotency/status.)
- **Common Trap:** Skipping Partially Committed and assuming `COMMIT` is instantaneous.
</details>

<details>
<summary>2. [Basic] What is the difference between Failed and Aborted?</summary>

- **Concise Answer (2–5 sentences):** Failed means an error or crash has halted normal execution, so the transaction can no longer commit. Aborted means the Recovery Manager has finished undoing all of the transaction's partial changes and released its locks, restoring the database to a clean pre-transaction state.
- **Go Deeper:** Only after reaching Aborted is it safe to restart the transaction or report a clean rollback to the client.
- **Likely Follow-Up:** What happens to locks while a transaction is in the Failed state? (Write locks must remain held until the undo completes and the transaction reaches Aborted.)
- **Common Trap:** Treating Failed and Aborted as interchangeable synonyms.
</details>

<details>
<summary>3. [Basic] Can a Committed transaction be rolled back?</summary>

- **Concise Answer (2–5 sentences):** No. Once a transaction reaches the Committed state, its changes are permanent and visible to other transactions. To reverse its effect, you must execute a new **compensating transaction** (e.g., issuing a refund transaction rather than rolling back a committed payment).
- **Go Deeper:** This is why distributed Saga patterns rely on compensating transactions instead of rollback.
- **Likely Follow-Up:** What about `SAVEPOINT`? (Savepoints only work while the transaction is still `Active`, before `COMMIT`.)
- **Common Trap:** Saying `ROLLBACK` can undo the last committed transaction.
</details>

<details>
<summary>4. [Intermediate] Why can a transaction fail during the Partially Committed state?</summary>

- **Concise Answer (2–5 sentences):** Two main reasons: (1) a **deferred integrity constraint** (like `DEFERRABLE INITIALLY DEFERRED` foreign keys) is evaluated at commit time and fails, or (2) an I/O error or system crash prevents the WAL commit record from being flushed to stable storage. Serialization checks (such as SSI conflict detection in PostgreSQL) can also abort a transaction at commit time.
- **Go Deeper:** Optimistic Concurrency Control (OCC) and PostgreSQL SSI perform validation right at the commit boundary.
- **Likely Follow-Up:** Give an example of when `DEFERRABLE` constraints are useful. (Inserting mutually referencing rows in two tables with foreign keys pointing to each other.)
- **Common Trap:** Assuming that if all `INSERT`/`UPDATE` statements succeeded without error, `COMMIT` can never fail.
</details>

<details>
<summary>5. [Intermediate] How do Savepoints fit into the transaction state machine?</summary>

- **Concise Answer (2–5 sentences):** A `SAVEPOINT` creates a named marker inside the `Active` state. Executing `ROLLBACK TO SAVEPOINT` undoes only the operations performed after that marker and keeps the transaction in the `Active` state rather than transitioning it to `Failed` and `Aborted`.
- **Go Deeper:** Internally, the DBMS records a log sequence number (LSN) or undo pointer for the savepoint and rolls back only to that LSN.
- **Likely Follow-Up:** Do savepoints release locks acquired after the savepoint? (In most RDBMSs, locks acquired before and sometimes even after the savepoint are held until the outer transaction commits or aborts, though PostgreSQL releases subtransaction-level tuple locks on rollback to savepoint.)
- **Common Trap:** Thinking `SAVEPOINT` commits the work done so far.
</details>

<details>
<summary>6. [Intermediate] What does PostgreSQL store in `pg_xact` (CLOG) to track transaction states?</summary>

- **Concise Answer (2–5 sentences):** PostgreSQL assigns each write transaction a 32-bit XID and stores a 2-bit status per XID in `pg_xact`: `IN_PROGRESS` (Active), `COMMITTED`, `ABORTED`, or `SUB_COMMITTED`. Readers checking tuple headers (`xmin`/`xmax`) consult `pg_xact` (cached in shared buffers) to know whether a tuple version is visible.
- **Go Deeper:** Because `ABORTED` is just a 2-bit flag, PostgreSQL does not need to rewrite modified heap pages during rollback; dead tuples are cleaned up asynchronously by `VACUUM`.
- **Likely Follow-Up:** What happens if XIDs wrap around after $2^{31}$ transactions? (Transaction ID wraparound—which `VACUUM FREEZE` prevents by marking old tuples as permanently frozen.)
- **Common Trap:** Assuming PostgreSQL physically deletes aborted rows from pages immediately on `ROLLBACK`.
</details>

<details>
<summary>7. [Advanced] Why do distributed transactions using Two-Phase Commit (2PC) introduce a "Prepared" state?</summary>

- **Concise Answer (2–5 sentences):** In a distributed transaction across multiple shards, a single node cannot jump from `Partially Committed` to `Committed` unilaterally because another shard might abort. 2PC introduces a `Prepared` state where each participant flushes its undo/redo logs to disk and promises the coordinator it can either commit or abort on command, surviving crashes while waiting for the global decision.
- **Go Deeper:** If the coordinator crashes while participants are `Prepared`, participants remain blocked holding locks until the coordinator recovers.
- **Likely Follow-Up:** How do Sagas avoid the blocking `Prepared` state? (By breaking the work into local committed transactions paired with compensating transactions.)
- **Common Trap:** Confusing local `Partially Committed` with distributed `Prepared`.
</details>

<details>
<summary>8. [Advanced] If a client executes `UPDATE` without an explicit `BEGIN`, what happens to its transaction states?</summary>

- **Concise Answer (2–5 sentences):** With autocommit enabled (the default in PostgreSQL and MySQL), the DBMS implicitly wraps the single statement in `BEGIN` ... `COMMIT`. The statement still transitions through `Active` -> `Partially Committed` -> `Committed` (or `Failed` -> `Aborted` on error), including acquiring locks and flushing a WAL commit record.
- **Go Deeper:** Running 10,000 `INSERT` statements in autocommit mode triggers 10,000 separate WAL `fsync`s, whereas wrapping them in one explicit `BEGIN ... COMMIT` does a single `fsync`.
- **Likely Follow-Up:** How much faster is batching `INSERT`s in one transaction? (Often 10x–100x faster because it eliminates 9,999 `fsync` disk round-trips.)
- **Common Trap:** Thinking single statements bypass the transaction state machine.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A transaction `T` executes `BEGIN; UPDATE accounts SET bal = bal - 50 WHERE id = 1;`, then the database process is killed with `SIGKILL` (`kill -9`). Trace `T`'s state transitions.
- **Solution:** `BEGIN` -> **Active**. During `UPDATE`, `T` is **Active**. `SIGKILL` causes crash -> **Failed**. On restart, crash recovery reads the WAL, finds no `COMMIT` for `T`, applies undo records -> **Aborted**.

**Problem 2:** A transaction `T` runs `BEGIN; INSERT INTO orders ...; COMMIT;`, and `COMMIT` returns an error because a `DEFERRABLE` foreign key check failed. Trace `T`'s state transitions.
- **Solution:** `BEGIN` & `INSERT` -> **Active**. `COMMIT` starts validation -> **Partially Committed**. Deferred FK fails -> **Failed**. DBMS rolls back the `INSERT` -> **Aborted**.

---

## 14. Further Reading
- [PostgreSQL Documentation: Transaction Management](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [MySQL 8.0 Reference Manual: `START TRANSACTION`, `COMMIT`, and `ROLLBACK`](https://dev.mysql.com/doc/refman/8.0/en/commit.html)
- Silberschatz, Korth, Sudarshan — *Database System Concepts*, Section 17.2 (Transaction State)

---
**Navigation:** [Previous: ACID Properties in Depth](./00-acid-in-depth.md) | [Module Index](./README.md) | [Next: Schedules and Serialisability](./02-schedules-and-serialisability.md)
