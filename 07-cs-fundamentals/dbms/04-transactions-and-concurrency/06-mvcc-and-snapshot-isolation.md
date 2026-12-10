# MVCC and Snapshot Isolation

> **Summary:** Multi-Version Concurrency Control (MVCC) keeps multiple versions of each row so readers never block writers and writers never block readers—while writers still acquire row-level locks against each other.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Timestamp Ordering](./05-timestamp-ordering.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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
**Multi-Version Concurrency Control (MVCC)** is a concurrency mechanism that maintains multiple physical versions of a data item (row/tuple) instead of overwriting it in place. Each transaction reads from a **consistent snapshot** of committed versions based on its transaction ID / timestamp, while **writes still acquire exclusive row/tuple locks** (held until commit or abort) to prevent concurrent dirty writes.

**Snapshot Isolation (SI)** is a specific isolation model built on MVCC where every transaction reads from a single snapshot taken at the **start of the transaction** (or first read), and commits only if no concurrent transaction modified any of the same rows (**First-Committer-Wins**).

---

## 2. Why It Exists
Under traditional 2PL, a long-running analytical `SELECT SUM(amount) FROM orders` acquires shared locks across millions of rows and **blocks** every concurrent `INSERT`/`UPDATE` on those rows—and writers block readers. MVCC eliminates read-write contention completely: **readers never block writers, and writers never block readers**.

---

## 3. Intuition & Analogy
Think of Git branches or copy-on-write document snapshots:
- When you start reading a repository (`BEGIN`), you check out a tag/commit hash (your **snapshot**).
- Even if a teammate pushes new commits while you're reading, your view of the files stays completely stable and consistent.
- Meanwhile, if *two* teammates try to edit the **exact same line** at the same time, they can't both blindly overwrite it—the database uses a **write lock** (and conflict detection) so one waits or aborts, rather than silently losing an update.

---

## 4. How It Works

```mermaid
flowchart LR
    T1["T1 (XID=101): Reads Snapshot @ 100"] --> V1["Tuple v1: xmin=50, xmax=102"]
    T2["T2 (XID=102): UPDATEs row -> Acquires Row X-Lock"] --> V2["Tuple v2: xmin=102, xmax=inf"]
    T2 -->|"T1 still sees v1!"| V1
    T3["T3 (XID=103): UPDATEs same row"] -->|"Blocks on T2's Row X-Lock!"| T2
```

### Two Core MVCC Storage Architectures
1. **Append-Only Tuple Versioning (PostgreSQL):**
   - `UPDATE` marks the old tuple's `xmax = XID` and inserts a **new tuple version** into the heap with `xmin = XID`.
   - Readers check `xmin`/`xmax` against their snapshot's active-transaction list and `pg_xact` commit status.
   - Old dead tuples are reclaimed asynchronously by **`VACUUM`**.
2. **In-Place Update + Undo Log Rollback Segment (MySQL InnoDB, Oracle):**
   - `UPDATE` modifies the clustered index row **in place**, stamps it with `DB_TRX_ID` and `DB_ROLL_PTR`, and copies the previous version into the **undo log**.
   - Older readers follow `DB_ROLL_PTR` backward through the undo chain to reconstruct the version visible to their snapshot.

> **Critical Rule:** **MVCC is NOT lock-free!** Readers don't take locks on normal `SELECT`s, but **writers STILL acquire row/tuple exclusive locks** (held until commit/abort) so two concurrent writers cannot corrupt the same row simultaneously.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Snapshot** | Point-in-time view defining which transaction IDs' committed changes are visible to a reader. |
| **Snapshot Isolation (SI)** | Isolation model using one transaction-level snapshot plus First-Committer-Wins for writes. |
| **First-Committer-Wins** | Rule that if two concurrent transactions update the same row, the second to commit (or acquire the write lock) aborts. |
| **`xmin` / `xmax`** | PostgreSQL tuple header fields recording the creating and deleting/updating XIDs. |
| **Undo Log / Rollback Segment** | InnoDB/Oracle structure storing before-images used both for rollback and for MVCC snapshot reads. |
| **VACUUM / Purge** | Background garbage collection reclaiming obsolete row versions no longer visible to any active snapshot. |
| **Write Skew** | Anomaly allowed by Snapshot Isolation where two transactions read overlapping data and update *disjoint* rows, violating a cross-row invariant. |

---

## 6. Worked Example / Numerical
Suppose row `id=1` has `balance = 100`, created by `XID = 50` (committed).

**PostgreSQL `xmin`/`xmax` trace:**
1. `T1` (`XID = 101`, `REPEATABLE READ`) starts. Snapshot: `all committed XIDs < 101` (so `50` is visible).
2. `T2` (`XID = 102`) starts and runs `UPDATE accounts SET balance = 200 WHERE id = 1;`.
   - `T2` acquires a **row-level exclusive lock** on `id=1`.
   - Old version `v1`: `(balance=100, xmin=50, xmax=102)`.
   - New version `v2`: `(balance=200, xmin=102, xmax=0)`.
3. `T2` runs `COMMIT;`. (`XID 102` is now committed; lock released.)
4. `T1` runs `SELECT balance FROM accounts WHERE id = 1;`:
   - `T1` sees `v1` (`xmin=50` is visible, `xmax=102` is NOT in `T1`'s snapshot) $\implies$ **`T1` reads `100`!**
   - `T1` ignores `v2` (`xmin=102` is NOT in `T1`'s snapshot).
5. Now suppose `T1` tries `UPDATE accounts SET balance = 300 WHERE id = 1;` under `REPEATABLE READ`:
   - `T1` sees `v1` was already updated by committed `T2` (`102`) after `T1`'s snapshot -> PostgreSQL **aborts `T1`** with `ERROR: could not serialize access due to concurrent update` (First-Committer-Wins!).

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - **Readers never block writers; writers never block readers.**
  - Consistent point-in-time reads for backups (`pg_dump`, `mysqldump --single-transaction`) and analytics.
- **Disadvantages:**
  - **Version Bloat & Garbage Collection:** PostgreSQL accumulates dead tuples (`VACUUM` overhead); InnoDB undo logs grow if a long-running transaction holds an old snapshot open.
  - **Write Amplification:** Updating one column in PostgreSQL writes a whole new tuple version (and updates non-HOT indexes).
  - **Snapshot Isolation $\neq$ Serializable:** Vulnerable to **Write Skew** unless upgraded to SSI (PostgreSQL) or locking reads.

---

## 8. Comparison Table
| Feature | PostgreSQL MVCC | MySQL InnoDB MVCC |
| :--- | :--- | :--- |
| **Old Version Storage** | Inline in heap pages (`xmin`/`xmax`) | Undo log (`DB_ROLL_PTR` chain) |
| **Update Mechanism** | Append new tuple version | In-place update + copy old to undo |
| **Rollback Cost** | $O(1)$ (mark XID aborted in `pg_xact`) | $O(\text{rows modified})$ (apply undo log) |
| **Garbage Collection** | `VACUUM` / `autovacuum` | InnoDB Purge thread |
| **Default Isolation** | **Read Committed** (snapshot per statement) | **Repeatable Read** (snapshot per TX) |

---

## 9. Real-World Usage
- **PostgreSQL, MySQL InnoDB, Oracle, SQL Server (RCSI), CockroachDB, TiDB** all use MVCC as their primary concurrency control architecture.
- **Long-Running Transactions Trap:** Leaving an `IDLE IN TRANSACTION` session open for hours prevents `VACUUM` (Postgres) or Undo Purge (MySQL) from reclaiming old versions, causing table bloat and severe latency spikes.

---

## 10. Common Misconceptions
1. **"MVCC means there are NO locks at all."**
   *Correction:* **False!** MVCC eliminates *read* locks on normal `SELECT`s, but **writes still acquire row/tuple exclusive locks** held until commit/abort.
2. **"Snapshot Isolation is the same as Serializable."**
   *Correction:* Snapshot Isolation prevents dirty reads, non-repeatable reads, phantoms, and lost updates, **but still allows Write Skew**!
3. **"In PostgreSQL, `UPDATE` modifies the row in place."**
   *Correction:* PostgreSQL `UPDATE` is logically a `DELETE` (set `xmax`) + `INSERT` (new tuple version with `xmin`).

---

## 11. Quick Revision
- **MVCC core rule:** Readers never block writers; writers never block readers.
- **Writers STILL lock:** Concurrent writes to the same row still acquire exclusive row/tuple locks held until commit/abort.
- **PostgreSQL MVCC:** Stores old versions in the heap (`xmin`/`xmax`), cleaned by `VACUUM`, fast $O(1)$ rollback.
- **MySQL InnoDB MVCC:** Updates in place and pushes old versions to the **undo log**, cleaned by Purge thread.
- **Snapshot Isolation (SI):** Reads a consistent snapshot from TX start + First-Committer-Wins—still vulnerable to **Write Skew**.
- **1-Minute Spoken Interview Answer:** "MVCC maintains multiple versions of each row so readers can read a consistent snapshot without acquiring read locks. That means readers never block writers and writers never block readers. However, MVCC is not lock-free: writers still acquire exclusive row locks held until commit or abort so two transactions cannot overwrite the same row simultaneously. PostgreSQL implements MVCC by appending new tuple versions in the heap and cleaning old ones with VACUUM, whereas MySQL InnoDB updates in place and reconstructs old versions from the undo log."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How does MVCC allow readers and writers to not block each other?</summary>

- **Concise Answer (2–5 sentences):** When a writer updates a row, it does not destroy the version currently being read—it either creates a new tuple version (PostgreSQL) or saves the old version in an undo log (InnoDB). Readers use their snapshot timestamp/XID to read the version that was committed before their snapshot began, without needing shared locks.
- **Go Deeper:** Because readers don't take locks, there is no lock-table contention for `SELECT` queries.
- **Likely Follow-Up:** Do writers block other writers under MVCC? (Yes—concurrent writers on the same row still contend on exclusive row locks.)
- **Common Trap:** Saying MVCC has no locks whatsoever.
</details>

<details>
<summary>2. [Basic] What happens when two transactions try to `UPDATE` the exact same row concurrently under MVCC?</summary>

- **Concise Answer (2–5 sentences):** The first transaction acquires an exclusive row lock on the tuple. The second transaction **blocks** waiting for that row lock until the first commits or aborts. Once the first commits, under Read Committed the second re-evaluates and updates the new version; under Repeatable Read (PostgreSQL), the second aborts with a serialization error (First-Committer-Wins).
- **Go Deeper:** In MySQL InnoDB Repeatable Read, locking reads and `UPDATE`s use "current read" (latest committed version) rather than the snapshot, which can cause subtle differences from PostgreSQL!
- **Likely Follow-Up:** What if they update *different* rows? (They proceed in parallel with no blocking.)
- **Common Trap:** Thinking both updates proceed simultaneously and merge at commit.
</details>

<details>
<summary>3. [Intermediate] Compare how PostgreSQL and MySQL InnoDB store and garbage-collect old MVCC row versions.</summary>

- **Concise Answer (2–5 sentences):** PostgreSQL uses append-only heap storage: `UPDATE` marks `xmax` on the old tuple and writes a new tuple version with `xmin`, relying on `VACUUM` to reclaim dead tuples. MySQL InnoDB updates the clustered index row in place and copies the old version into the undo log, relying on a background purge thread to clean old undo records.
- **Go Deeper:** PostgreSQL gets instant $O(1)$ rollbacks at the cost of heap bloat and index write amplification (unless HOT updates apply); InnoDB avoids heap bloat at the cost of slower undo-based rollbacks and undo-chain traversal for long-running readers.
- **Likely Follow-Up:** What is a HOT (Heap-Only Tuple) update in PostgreSQL? (An optimization where if the new tuple fits on the same 8 KB page and no indexed columns changed, PostgreSQL skips updating indexes.)
- **Common Trap:** Assuming both engines use undo logs for MVCC snapshots.
</details>

<details>
<summary>4. [Intermediate] Why do long-running transactions hurt MVCC databases?</summary>

- **Concise Answer (2–5 sentences):** Because the garbage collector (`VACUUM` in PostgreSQL, Purge in InnoDB) cannot delete any row version that might still be visible to the oldest active transaction snapshot. A single forgotten `IDLE IN TRANSACTION` session can cause gigabytes of dead-tuple bloat (PostgreSQL) or massive undo-log growth (MySQL), degrading scan and index performance for everyone.
- **Go Deeper:** In PostgreSQL, this can also block `VACUUM` from advancing the freeze horizon, risking XID wraparound.
- **Likely Follow-Up:** How do you prevent this in production? (Set `idle_in_transaction_session_timeout` in PostgreSQL and monitor long-running transactions.)
- **Common Trap:** Thinking `VACUUM` can always delete dead tuples as soon as the updating transaction commits.
</details>

<details>
<summary>5. [Intermediate] What is Snapshot Isolation, and why is it NOT equivalent to Serializable?</summary>

- **Concise Answer (2–5 sentences):** Snapshot Isolation gives every transaction a consistent snapshot from its start and enforces First-Committer-Wins on concurrent writes to the *same* row. However, if two transactions read an overlapping set of rows and each updates a *disjoint* row, neither triggers First-Committer-Wins—producing **Write Skew**, which is impossible in any serial execution.
- **Go Deeper:** Classic example: two on-call doctors both see 2 doctors on call, and each removes *themselves* from call, leaving 0 doctors on call.
- **Likely Follow-Up:** How does PostgreSQL make Snapshot Isolation truly Serializable? (Via **Serializable Snapshot Isolation (SSI)**, which detects `rw`-antidependency cycles and aborts one transaction.)
- **Common Trap:** Assuming Snapshot Isolation = Serializable because it prevents dirty, non-repeatable, and phantom reads.
</details>

<details>
<summary>6. [Intermediate] What is the difference between a consistent read (snapshot read) and a locking read in InnoDB?</summary>

- **Concise Answer (2–5 sentences):** A plain `SELECT` in InnoDB performs a **consistent (snapshot) read** using MVCC undo logs without acquiring locks. A locking read (`SELECT ... FOR UPDATE`, `SELECT ... FOR SHARE`, or `UPDATE`/`DELETE`) bypasses the MVCC snapshot, reads the latest committed data, and acquires record/next-key locks.
- **Go Deeper:** Mixing snapshot reads and `UPDATE`s on the same row in InnoDB Repeatable Read can cause a transaction to "see" a row it couldn't see in its snapshot after updating it.
- **Likely Follow-Up:** How do you avoid lost updates when doing a read-then-write in Repeatable Read? (Use `SELECT ... FOR UPDATE` or an atomic `UPDATE ... SET x = x - 1`.)
- **Common Trap:** Assuming `SELECT` inside an `UPDATE` transaction reads the same version as `UPDATE` in InnoDB.
</details>

<details>
<summary>7. [Advanced] Why does PostgreSQL's `Read Committed` use a fresh MVCC snapshot per *statement*, whereas `Repeatable Read` uses one per *transaction*?</summary>

- **Concise Answer (2–5 sentences):** Under PostgreSQL Read Committed, each SQL statement takes a new snapshot at statement start, so a second `SELECT` in the same transaction sees commits made by other transactions in between (non-repeatable read). Under Repeatable Read, the snapshot is taken once at the first query of the transaction and reused for all subsequent statements, guaranteeing repeatable reads.
- **Go Deeper:** Even within a single statement in Read Committed, the statement sees a consistent point-in-time snapshot (no intra-statement anomalies).
- **Likely Follow-Up:** What happens in PostgreSQL Read Committed if an `UPDATE`'s `WHERE` clause matches a row that was concurrently updated and committed while `UPDATE` waited for the lock? (PostgreSQL re-fetches the latest committed version via `EvalPlanQual` and re-evaluates the `WHERE` predicate.)
- **Common Trap:** Thinking Read Committed in PostgreSQL doesn't use MVCC snapshots.
</details>

<details>
<summary>8. [Advanced] How does Serializable Snapshot Isolation (SSI) prevent Write Skew without taking blocking read locks?</summary>

- **Concise Answer (2–5 sentences):** SSI tracks **SIREAD** (predicate/row) locks—non-blocking markers that record which rows/index ranges a transaction read. Whenever a transaction reads a version overwritten by a concurrent transaction, SSI records an `rw`-antidependency edge. Theory proves every non-serialisable execution under SI contains a cycle with at least two adjacent `rw`-antidependencies; when SSI detects this "dangerous structure," it aborts one transaction.
- **Go Deeper:** SSI can occasionally produce false-positive aborts (aborting a safe schedule), so applications using `SERIALIZABLE` must implement retry loops on SQLSTATE `40001`.
- **Likely Follow-Up:** Does SSI block readers? (No—SIREAD locks are purely advisory/tracking metadata and never block any operation.)
- **Common Trap:** Thinking PostgreSQL's `SERIALIZABLE` uses 2PL blocking locks.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Account `A` has `balance = 100`. `T1` (`REPEATABLE READ`) starts and reads `A = 100`. `T2` starts, updates `A = 150`, and commits. `T1` reads `A` again, then tries `UPDATE accounts SET balance = 200 WHERE id = 'A'`. What happens in **PostgreSQL**?
- **Solution:** `T1`'s second read still returns `100` (transaction-level snapshot). When `T1` tries to `UPDATE` `A`, PostgreSQL detects that `A` was modified by `T2` after `T1`'s snapshot and **aborts `T1`** with `could not serialize access due to concurrent update`.

**Problem 2:** Repeat Problem 1 under **PostgreSQL Read Committed**.
- **Solution:** `T1`'s second read uses a fresh per-statement snapshot and returns `150`. When `T1` runs `UPDATE accounts SET balance = 200`, it succeeds and sets `A = 200` (no abort).

---

## 14. Further Reading
- [PostgreSQL Documentation: Introduction to MVCC](https://www.postgresql.org/docs/current/mvcc-intro.html)
- [MySQL 8.0 Reference Manual: InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/8.0/en/innodb-multi-versioning.html)
- Cahill, Röhm, Fekete (SIGMOD 2008) — *Serializable Isolation for Snapshot Databases*

---
**Navigation:** [Previous: Timestamp Ordering](./05-timestamp-ordering.md) | [Module Index](./README.md) | [Next: Isolation Levels and Anomalies](./07-isolation-levels-and-anomalies.md)
