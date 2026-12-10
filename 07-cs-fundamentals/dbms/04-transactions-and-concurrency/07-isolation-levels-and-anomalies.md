# Isolation Levels and Concurrency Anomalies

> **Summary:** SQL isolation levels trade strict serializability for higher concurrency by permitting or preventing specific anomalies—dirty reads, non-repeatable reads, phantom reads, lost updates, and write skew—with real engines like PostgreSQL and MySQL InnoDB differing in defaults and guarantees.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [MVCC and Snapshot Isolation](./06-mvcc-and-snapshot-isolation.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
The SQL standard defines **four isolation levels** (from weakest to strongest) based on which concurrency anomalies they prevent:
1. **Read Uncommitted**
2. **Read Committed** *(PostgreSQL default)*
3. **Repeatable Read** *(MySQL InnoDB default)*
4. **Serializable**

Five critical anomalies define the landscape:
- **Dirty Read:** Reading uncommitted changes from another transaction that may later abort.
- **Non-Repeatable (Fuzzy) Read:** Reading the same row twice in one transaction and getting different values because another transaction committed an `UPDATE`/`DELETE` in between.
- **Phantom Read:** Re-executing a range query (`WHERE ...`) in one transaction and seeing *new rows* inserted (or deleted) by another committed transaction.
- **Lost Update:** Two transactions read the same value, compute new values independently, and one overwrites the other's committed update.
- **Write Skew:** Two transactions read an overlapping set of rows and update *disjoint* rows, breaking a multi-row invariant.

---

## 2. Why It Exists
Full `SERIALIZABLE` isolation prevents every anomaly, but introduces lock contention (under 2PL) or serialization abort retries (under SSI). Most OLTP applications don't need full serializability for every query, so databases offer weaker isolation levels that run faster while still protecting against dirty reads and dirty writes.

---

## 3. Intuition & Analogy
Imagine reading a live stock-ticker spreadsheet:
- **Read Uncommitted:** You see numbers while someone is still typing them (and might hit `Ctrl+Z`).
- **Read Committed:** You only see numbers after the person hits `Enter` (commits)—if you look at cell `B2` twice, it might have changed in between.
- **Repeatable Read:** You take a frozen copy of the spreadsheet when you open it—cell `B2` stays constant all day, though under lock-based SQL-92 definitions, newly added rows at the bottom *might* appear if range locks aren't used.
- **Serializable:** It feels like nobody else is editing the spreadsheet while you work.

---

## 4. How It Works

```mermaid
flowchart TD
    RU["Read Uncommitted"] -->|"Prevents Dirty Reads"| RC["Read Committed (Postgres Default: Per-Statement MVCC)"]
    RC -->|"Prevents Non-Repeatable Reads"| RR["Repeatable Read (MySQL InnoDB Default: Per-TX MVCC + Next-Key Locks)"]
    RR -->|"Prevents Write Skew & Phantoms"| SER["Serializable (Postgres: SSI / InnoDB: Rigorous 2PL)"]
```

### Real-World Engine Behavior (PostgreSQL vs MySQL InnoDB)
1. **PostgreSQL:**
   - **Default:** `READ COMMITTED` (fresh MVCC snapshot per SQL statement).
   - `READ UNCOMMITTED` behaves identically to `READ COMMITTED` (dirty reads are impossible).
   - `REPEATABLE READ` uses a single transaction-level Snapshot Isolation snapshot (prevents dirty, non-repeatable, phantom reads, and lost updates, **but allows Write Skew**).
   - `SERIALIZABLE` uses **Serializable Snapshot Isolation (SSI)**—no blocking read locks, aborts on `rw`-antidependency cycles.
2. **MySQL (InnoDB):**
   - **Default:** `REPEATABLE READ` (MVCC snapshot taken at the *first consistent read* of the transaction).
   - Uses **Next-Key Locking** (record lock + gap lock) on locking reads (`SELECT ... FOR UPDATE`, `UPDATE`, `DELETE`) to prevent phantom reads.
   - `SERIALIZABLE` converts plain `SELECT`s into `SELECT ... FOR SHARE` (Rigorous 2PL).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Dirty Read** | Reading data written by an uncommitted transaction. |
| **Non-Repeatable Read** | Re-reading a single row and seeing a different committed value. |
| **Phantom Read** | Re-running a predicate/range query and seeing newly inserted/deleted committed rows. |
| **Lost Update** | Read-modify-write race where one transaction silently overwrites another's committed write. |
| **Write Skew** | Concurrent transactions read overlapping data and update disjoint rows, violating a shared invariant. |
| **Next-Key Lock** | InnoDB lock combining a record lock on an index entry and a gap lock before it to block phantom inserts. |

---

## 6. Worked Example / Numerical

### A. Lost Update (Occurs under Read Committed)
Initial: `balance = 100`.
```text
T1 (Read Committed): SELECT balance FROM acc WHERE id = 1;  -- reads 100
T2 (Read Committed): SELECT balance FROM acc WHERE id = 1;  -- reads 100
T1: UPDATE acc SET balance = 100 + 50 WHERE id = 1;         -- writes 150
T1: COMMIT;
T2: UPDATE acc SET balance = 100 - 20 WHERE id = 1;         -- overwrites 150 with 80!
T2: COMMIT;
```
**Result:** `T1`'s `+50` deposit is **lost**!
**Fix:** Use `UPDATE acc SET balance = balance - 20`, or `SELECT ... FOR UPDATE`, or `REPEATABLE READ` in PostgreSQL (which aborts `T2`!).

### B. Write Skew (Occurs under Snapshot Isolation / Postgres Repeatable Read)
Invariant: At least 1 doctor must remain on call. Initial: `Alice = on_call`, `Bob = on_call` (count = 2).
```text
T1 (Alice): SELECT count(*) FROM doctors WHERE on_call = true; -- sees 2
T2 (Bob):   SELECT count(*) FROM doctors WHERE on_call = true; -- sees 2
T1 (Alice): UPDATE doctors SET on_call = false WHERE name = 'Alice';
T2 (Bob):   UPDATE doctors SET on_call = false WHERE name = 'Bob';
T1: COMMIT;
T2: COMMIT;
```
**Result:** Both commit (disjoint rows!), leaving **0 doctors on call**!
**Fix:** Use `SERIALIZABLE` (SSI aborts `T2`), or lock the checked rows with `SELECT ... FOR UPDATE`.

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Read Committed:** High concurrency, zero read-locks, minimal aborts; requires `SELECT ... FOR UPDATE` or atomic `UPDATE`s for read-modify-write logic.
- **Repeatable Read:** Consistent transaction-wide reports; in PostgreSQL, read-modify-write conflicts abort and require app retry.
- **Serializable:** Complete correctness (even against write skew), at the cost of higher abort rates (SSI) or blocking read locks (InnoDB 2PL).

---

## 8. Comparison Table

### SQL Standard vs Real Engines (Anomalies Prevented)
| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Lost Update | Write Skew |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Read Uncommitted** (SQL Std) | Possible | Possible | Possible | Possible | Possible |
| **Read Committed** (Postgres Default) | **Prevented** | Possible | Possible | Possible | Possible |
| **Repeatable Read** (SQL Std) | **Prevented** | **Prevented** | Possible | Possible | Possible |
| **Repeatable Read** (Postgres SI) | **Prevented** | **Prevented** | **Prevented** | **Prevented** | Possible |
| **Repeatable Read** (MySQL InnoDB) | **Prevented** | **Prevented** | **Prevented*** | Possible (snapshot read) | Possible |
| **Serializable** | **Prevented** | **Prevented** | **Prevented** | **Prevented** | **Prevented** |

*\*InnoDB prevents phantoms for consistent snapshot reads via MVCC and for locking reads via Next-Key Locks.*

---

## 9. Real-World Usage
- **PostgreSQL:** Default `READ COMMITTED`. Always use atomic `UPDATE tbl SET qty = qty - 1 WHERE id = 1 AND qty >= 1` or `SELECT ... FOR UPDATE` for inventory/balance updates.
- **MySQL InnoDB:** Default `REPEATABLE READ`. Note that plain `SELECT` uses MVCC snapshot while `UPDATE` uses current locking read—so `SELECT` then `UPDATE` without `FOR UPDATE` can still lose updates!
- **Retrying `40001`:** Any application using `SERIALIZABLE` (or PostgreSQL `REPEATABLE READ` for concurrent writes) **must** catch SQLSTATE `40001` (`serialization_failure`) and retry the transaction.

---

## 10. Common Misconceptions
1. **"MySQL and PostgreSQL have the same default isolation level."**
   *Correction:* PostgreSQL defaults to **Read Committed** (per-statement snapshot); MySQL InnoDB defaults to **Repeatable Read** (per-transaction snapshot + Next-Key Locks).
2. **"PostgreSQL Repeatable Read allows Phantom Reads."**
   *Correction:* In the *SQL-92 standard*, Repeatable Read allows phantoms, **but PostgreSQL's Repeatable Read uses Snapshot Isolation, which prevents phantom reads!**
3. **"Read Uncommitted in PostgreSQL allows Dirty Reads."**
   *Correction:* PostgreSQL treats `READ UNCOMMITTED` as `READ COMMITTED`, so dirty reads never happen in PostgreSQL.

---

## 11. Quick Revision
- **4 SQL Levels:** Read Uncommitted < Read Committed < Repeatable Read < Serializable.
- **5 Anomalies:** Dirty Read, Non-Repeatable Read, Phantom Read, Lost Update, Write Skew.
- **PostgreSQL Default:** **Read Committed** (fresh MVCC snapshot per statement); `Repeatable Read` prevents phantoms too; `Serializable` uses **SSI**.
- **MySQL InnoDB Default:** **Repeatable Read** (MVCC snapshot at first read + **Next-Key Locks** for locking reads); `Serializable` uses **Rigorous 2PL**.
- **Write Skew** happens when two transactions read overlapping rows and update *disjoint* rows—only **Serializable** (or explicit locking) prevents it automatically.
- **1-Minute Spoken Interview Answer:** "The SQL standard defines four isolation levels—Read Uncommitted, Read Committed, Repeatable Read, and Serializable—to balance concurrency against anomalies like dirty reads, non-repeatable reads, phantoms, lost updates, and write skew. In real engines, PostgreSQL defaults to Read Committed with a fresh MVCC snapshot per statement, and its Repeatable Read uses Snapshot Isolation which prevents phantoms but still allows write skew; Serializable uses SSI. MySQL InnoDB defaults to Repeatable Read using a transaction-level MVCC snapshot plus Next-Key Locks on locking reads to prevent phantoms."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a Non-Repeatable Read and a Phantom Read?</summary>

- **Concise Answer (2–5 sentences):** A Non-Repeatable Read occurs when a transaction reads the *same existing row* twice and sees different values because another transaction updated or deleted it. A Phantom Read occurs when a transaction re-runs a *range/predicate query* (`WHERE age > 30`) and sees *newly inserted* (or deleted) rows that weren't there before.
- **Go Deeper:** Row-level locks can prevent non-repeatable reads on existing rows, whereas preventing phantoms requires range/gap locks or snapshot isolation.
- **Likely Follow-Up:** Does PostgreSQL's `REPEATABLE READ` allow phantom reads? (No—PostgreSQL implements it with Snapshot Isolation, which prevents phantoms.)
- **Common Trap:** Saying Repeatable Read always allows phantoms in every database (only true in the SQL-92 minimum spec, not in Postgres or InnoDB).
</details>

<details>
<summary>2. [Basic] What are the default isolation levels in PostgreSQL and MySQL InnoDB?</summary>

- **Concise Answer (2–5 sentences):** PostgreSQL defaults to **Read Committed** (each SQL statement gets a fresh MVCC snapshot). MySQL InnoDB defaults to **Repeatable Read** (the transaction gets one MVCC snapshot at its first consistent read, and locking reads use Next-Key Locks to prevent phantoms).
- **Go Deeper:** PostgreSQL also maps `READ UNCOMMITTED` to `READ COMMITTED`, whereas MySQL InnoDB actually allows dirty reads under `READ UNCOMMITTED`.
- **Likely Follow-Up:** Which one has fewer serialization aborts by default? (PostgreSQL Read Committed, because it doesn't abort on concurrent updates to the same row—it waits and re-evaluates.)
- **Common Trap:** Assuming both default to Read Committed or both default to Repeatable Read.
</details>

<details>
<summary>3. [Intermediate] Explain Write Skew with a concrete example and how to prevent it.</summary>

- **Concise Answer (2–5 sentences):** Write Skew occurs under Snapshot Isolation when two concurrent transactions read an overlapping set of rows, verify an invariant, and then update *different* rows. For example, two doctors both check `COUNT(*) >= 2` on-call doctors and each sets *their own* row to `off_call`, leaving 0 doctors on call. You prevent it by using `SERIALIZABLE` (SSI) or locking the checked rows with `SELECT ... FOR UPDATE`.
- **Go Deeper:** First-Committer-Wins does not catch Write Skew because the two transactions modify disjoint primary keys.
- **Likely Follow-Up:** Can you prevent Write Skew with a `CHECK` constraint? (No—SQL `CHECK` constraints only inspect a single row, not aggregates across rows!)
- **Common Trap:** Confusing Write Skew (disjoint writes) with Lost Update (same-row write).
</details>

<details>
<summary>4. [Intermediate] How do you prevent a Lost Update under Read Committed?</summary>

- **Concise Answer (2–5 sentences):** Three ways: (1) use an atomic single-statement update (`UPDATE accounts SET bal = bal - 50 WHERE id = 1 AND bal >= 50`), (2) acquire an explicit row lock during the read (`SELECT bal FROM accounts WHERE id = 1 FOR UPDATE`), or (3) use optimistic locking with a `version` column (`UPDATE ... SET bal = ..., version = version + 1 WHERE id = 1 AND version = old_ver`).
- **Go Deeper:** Optimistic locking (`version` column) is ideal when reads and writes span HTTP requests (user edits a form), where holding a DB transaction open is unacceptable.
- **Likely Follow-Up:** What happens in `SELECT ... FOR UPDATE` when two transactions run concurrently? (The second blocks on the row lock until the first commits or aborts.)
- **Common Trap:** Relying on `SELECT` followed by `UPDATE` in application code under Read Committed.
</details>

<details>
<summary>5. [Intermediate] How does MySQL InnoDB prevent Phantom Reads under Repeatable Read?</summary>

- **Concise Answer (2–5 sentences):** For plain `SELECT`s, InnoDB reads from a consistent MVCC snapshot taken at the first read, so new inserts by other transactions are invisible. For locking reads (`SELECT ... FOR UPDATE`, `UPDATE`, `DELETE`), InnoDB uses **Next-Key Locks**—combining a record lock on the index record with a gap lock on the interval before it—blocking concurrent `INSERT`s into the searched range.
- **Go Deeper:** If there is no index on the `WHERE` column, InnoDB may lock every gap in the clustered index (effectively locking the whole table!).
- **Likely Follow-Up:** What is the difference between a gap lock and a next-key lock? (A gap lock only locks the space between index records; a next-key lock locks both the index record and the gap before it.)
- **Common Trap:** Thinking InnoDB uses MVCC alone for `UPDATE` / `FOR UPDATE`.
</details>

<details>
<summary>6. [Intermediate] Why is Read Committed in PostgreSQL safe from Dirty Reads and Dirty Writes?</summary>

- **Concise Answer (2–5 sentences):** PostgreSQL's MVCC snapshots only include transactions that had already committed before the statement started, making dirty reads impossible. For writes, PostgreSQL acquires row-level exclusive locks held until commit or abort, making dirty writes impossible.
- **Go Deeper:** That's also why `READ UNCOMMITTED` in PostgreSQL is just an alias for `READ COMMITTED`—PostgreSQL's tuple-visibility architecture doesn't even support reading uncommitted tuples.
- **Likely Follow-Up:** If a transaction updates a row and then rolls back, did any other transaction ever see the uncommitted value? (No.)
- **Common Trap:** Thinking Read Committed allows dirty reads.
</details>

<details>
<summary>7. [Advanced] Compare how Lost Updates behave in PostgreSQL `REPEATABLE READ` vs MySQL InnoDB `REPEATABLE READ`.</summary>

- **Concise Answer (2–5 sentences):** In PostgreSQL `REPEATABLE READ`, if `T1` and `T2` both read `x=100`, `T1` updates `x=150` and commits, and `T2` tries to update `x=80`, PostgreSQL **aborts `T2`** (`could not serialize access due to concurrent update`), preventing the lost update. In MySQL InnoDB `REPEATABLE READ`, `T2`'s plain `SELECT` saw `100` (snapshot), while `T2`'s `UPDATE x = 80` performs a current read and overwrites `150` with `80`—**allowing the lost update** unless `FOR UPDATE` was used!
- **Go Deeper:** This is one of the sharpest real-world differences between Postgres and MySQL Repeatable Read.
- **Likely Follow-Up:** How do you prevent that lost update in MySQL InnoDB? (Use `SELECT ... FOR UPDATE`, or `UPDATE ... SET x = x - 20`, or `SERIALIZABLE`.)
- **Common Trap:** Assuming InnoDB's `REPEATABLE READ` implements First-Committer-Wins like PostgreSQL's Snapshot Isolation.
</details>

<details>
<summary>8. [Advanced] Why must applications using `SERIALIZABLE` (or PostgreSQL `REPEATABLE READ`) implement retry logic?</summary>

- **Concise Answer (2–5 sentences):** Optimistic and SSI-based concurrency control resolve serialization conflicts by **aborting** one of the conflicting transactions with SQLSTATE `40001` (`serialization_failure`) rather than blocking indefinitely. The application must catch `40001` and retry the entire transaction from `BEGIN` (with exponential backoff) to succeed.
- **Go Deeper:** Never retry only the failed statement inside the same transaction—the whole transaction is aborted and must be restarted cleanly.
- **Likely Follow-Up:** Does `READ COMMITTED` ever throw `40001`? (No, `READ COMMITTED` resolves write conflicts by waiting and re-evaluating.)
- **Common Trap:** Catching `40001` and retrying only the last `UPDATE` instead of the whole `BEGIN ... COMMIT` block.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** `T1` (`READ COMMITTED`) runs `SELECT SUM(bal) FROM acc;` (gets 1000). `T2` transfers 100 from `A` to `B` and commits. `T1` runs `SELECT SUM(bal) FROM acc;` again. What does `T1` get, and what if `T2` had inserted a new account with `bal = 500`?
- **Solution:** Under `READ COMMITTED`, `T1`'s second query takes a new snapshot and sees `1000` (transfer) or `1500` (new insert -> Phantom Read).

**Problem 2:** Under PostgreSQL `REPEATABLE READ`, `T1` and `T2` both read `stock = 1` for `item = 7`. `T1` sets `stock = 0` and commits. `T2` runs `UPDATE items SET stock = 0 WHERE id = 7;`. What happens?
- **Solution:** PostgreSQL aborts `T2` with `ERROR: could not serialize access due to concurrent update` (SQLSTATE `40001`).

---

## 14. Further Reading
- [PostgreSQL Documentation: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [MySQL 8.0 Reference Manual: Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- Berenson et al. (SIGMOD 1995) — *A Critique of ANSI SQL Isolation Levels*

---
**Navigation:** [Previous: MVCC and Snapshot Isolation](./06-mvcc-and-snapshot-isolation.md) | [Module Index](./README.md) | [Next: Deadlocks in Databases](./08-deadlocks-in-databases.md)
