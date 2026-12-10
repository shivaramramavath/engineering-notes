# Two-Phase Locking Variants (2PL & Thomas Write Rule)

> **Summary:** Two-Phase Locking (2PL) guarantees conflict serialisability by separating lock acquisition (growing phase) from lock release (shrinking phase), with Strict and Rigorous variants adding recoverability and commit-order guarantees.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Recoverable, Cascadeless, and Strict Schedules](./03-recoverable-cascadeless-and-strict-schedules.md) |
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
**Two-Phase Locking (2PL)** is a pessimistic concurrency control protocol that uses **Shared (S)** locks for reads and **Exclusive (X)** locks for writes, dividing each transaction's execution into two phases:
1. **Growing Phase:** The transaction may acquire locks (and upgrade S to X), but **cannot release** any lock.
2. **Shrinking Phase:** The transaction may release locks (and downgrade X to S), but **cannot acquire** any new lock.

Three major variants exist:
- **Basic (Vanilla) 2PL:** Releases S and X locks as soon as the transaction no longer needs them in the shrinking phase.
- **Strict 2PL:** Holds all **Exclusive (X)** locks until `COMMIT` or `ABORT` (prevents cascading aborts and dirty writes).
- **Rigorous 2PL:** Holds **all locks (both S and X)** until `COMMIT` or `ABORT` (guarantees commit-order serialisability).

*(Note: **Thomas Write Rule** is a timestamp-based optimization—often contrasted with 2PL—that ignores obsolete writes instead of aborting, allowing some view-serialisable schedules with blind writes.)*

---

## 2. Why It Exists
Simply acquiring a lock before an operation and releasing it immediately afterward (1-phase locking) does **not** prevent non-serialisable schedules—for example, $T_1$ could read $A$, release $S(A)$, let $T_2$ modify $A$ and $B$, and then read $B$ (seeing half of $T_2$'s changes). 2PL enforces a "lock point" that guarantees an acyclic precedence graph. Strict/Rigorous 2PL add recoverability and eliminate cascading aborts.

---

## 3. Intuition & Analogy
Think of checking out reference books at a library:
- **Growing Phase:** You gather every book you might need for your essay onto your desk.
- **Lock Point:** The moment you have all your books.
- **Shrinking Phase:** Once you return *even one* book to the shelf, you are forbidden from checking out any more books—otherwise someone else might edit a book you haven't read yet and you'd mix two different editions.
- **Rigorous 2PL:** You keep *every* book on your desk until you hand in your final essay.

---

## 4. How It Works
Lock compatibility matrix:
| Requested \ Held | Shared (S) | Exclusive (X) |
| :--- | :---: | :---: |
| **Shared (S)** | Compatible | Wait (Conflict) |
| **Exclusive (X)** | Wait (Conflict) | Wait (Conflict) |

```mermaid
flowchart LR
    G["Growing Phase: Acquire S/X locks only"] --> LP["Lock Point (Peak Locks)"]
    LP --> S["Shrinking Phase: Release locks (Basic 2PL)"]
    LP --> ST["Strict 2PL: Hold X-locks until COMMIT/ABORT"]
    LP --> RG["Rigorous 2PL: Hold S & X-locks until COMMIT/ABORT"]
```

### Thomas Write Rule (Timestamp Optimization)
In timestamp-based concurrency (where each transaction has timestamp $TS(T)$ and each item $X$ tracks $R\text{-}TS(X)$ and $W\text{-}TS(X)$), if $T_i$ attempts $W_i(X)$:
- If $TS(T_i) < R\text{-}TS(X)$: **Abort $T_i$** (a younger transaction already read the old value).
- If $TS(T_i) < W\text{-}TS(X)$: Under standard timestamp ordering, we abort $T_i$. Under **Thomas Write Rule**, because a younger transaction already overwrote $X$, $T_i$'s write is simply **ignored (skipped)** as obsolete, and $T_i$ continues!

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Shared Lock (S)** | Read lock; multiple transactions can hold S locks on the same item simultaneously. |
| **Exclusive Lock (X)** | Write lock; only one transaction can hold an X lock on an item, blocking both S and X requests. |
| **Lock Point** | The moment a transaction acquires its final lock before entering the shrinking phase. |
| **Basic 2PL** | 2PL where locks can be released before commit; guarantees conflict serialisability but not recoverability. |
| **Strict 2PL** | 2PL that holds all X-locks until commit/abort; guarantees Strict + conflict-serialisable schedules. |
| **Rigorous 2PL** | 2PL that holds both S and X locks until commit/abort; serialization order equals commit order. |
| **Conservative (Static) 2PL** | Acquires *all* needed locks before starting; deadlock-free, but impractical if lock set isn't known upfront. |
| **Thomas Write Rule** | Timestamp ordering modification that ignores obsolete writes ($TS(T_i) < W\text{-}TS(X)$) instead of aborting. |

---

## 6. Worked Example / Numerical

### Example A: Why Basic 2PL Allows Cascading Aborts (and Strict 2PL Fixes It)
Suppose $T_1$ updates `A` and releases `X(A)` early under **Basic 2PL**:
```text
1. T1: Lock-X(A), W1(A)
2. T1: Lock-X(B)        -- Lock point of T1
3. T1: Unlock-X(A)      -- Allowed in Basic 2PL shrinking phase!
4. T2: Lock-S(A), R2(A) -- T2 reads uncommitted A!
5. T1: Fails & Aborts!  -- T2 MUST cascade-abort (or if T2 already committed -> Unrecoverable!)
```
Under **Strict 2PL**, Step 3 is forbidden: `X(A)` is held until `T1` commits or aborts, so `T2` blocks at Step 4 and never reads uncommitted data.

### Example B: Thomas Write Rule Trace
Initial: $R\text{-}TS(X) = 0, W\text{-}TS(X) = 0$. Suppose $TS(T_1) = 10$ and $TS(T_2) = 20$.
1. $R_1(X)$: $TS(T_1)=10 \ge W\text{-}TS(X)=0 \implies$ succeeds; $R\text{-}TS(X) \leftarrow 10$.
2. $W_2(X)$: $TS(T_2)=20 \ge R\text{-}TS(X)=10$ and $20 \ge W\text{-}TS(X)=0 \implies$ succeeds; $W\text{-}TS(X) \leftarrow 20$.
3. $W_1(X)$: $TS(T_1)=10 \ge R\text{-}TS(X)=10$, **but** $TS(T_1)=10 < W\text{-}TS(X)=20$.
   - **Standard Timestamp Ordering:** Aborts $T_1$.
   - **Thomas Write Rule:** $T_1$'s write is obsolete (already superseded by $T_2$), so $W_1(X)$ is **ignored** and $T_1$ continues and commits! (Produces a view-serialisable schedule equivalent to $T_1 \to T_2$.)

---

## 7. Advantages, Disadvantages & Trade-Offs
| Variant | Advantages | Disadvantages |
| :--- | :--- | :--- |
| **Basic 2PL** | Releases locks early for slightly higher concurrency. | Allows cascading aborts and unrecoverable schedules. |
| **Strict 2PL** | Conflict serialisable + Strict (no dirty reads/writes, no cascading aborts). | Can deadlock; X-locks held until commit; still needs predicate/range locks for phantoms. |
| **Rigorous 2PL** | Simplest to implement; commit order = serialization order. | Readers block writers until reader commits (lower read/write concurrency than MVCC). |
| **Conservative 2PL** | Deadlock-free. | Requires pre-declaring all locks; starves long transactions and kills concurrency. |

---

## 8. Comparison Table
| Protocol | Conflict Serialisable? | Cascadeless & Strict? | Deadlock-Free? | Serialization Order |
| :--- | :---: | :---: | :---: | :--- |
| **Basic 2PL** | Yes | No | No | Lock-point order |
| **Strict 2PL** | Yes | Yes | No | Lock-point / X-release order |
| **Rigorous 2PL** | Yes | Yes | No | Exact **Commit** order |
| **Conservative 2PL** | Yes | Depends on release | **Yes** | Start / pre-lock order |
| **Thomas Write Rule** | View-serialisable (not always conflict) | Not guaranteed alone | **Yes** | Timestamp order |

---

## 9. Real-World Usage
- **MySQL InnoDB (`SERIALIZABLE`):** Converts plain `SELECT`s into `SELECT ... FOR SHARE` (S-locks) and holds S/X/Next-Key locks until commit (Rigorous 2PL + Next-Key Locks to prevent phantoms).
- **SQL Server (Default Locking Mode without RCSI):** Uses Rigorous/Strict 2PL with shared locks released early under Read Committed, or held until commit under Repeatable Read / Serializable.
- **PostgreSQL:** Does *not* use 2PL for normal reads (uses MVCC + SSI for Serializable), though explicit `SELECT ... FOR UPDATE` acquires row locks held until commit.

---

## 10. Common Misconceptions
1. **"2PL prevents deadlocks."**
   *Correction:* Basic, Strict, and Rigorous 2PL **can all deadlock**! (e.g., $T_1$ holds `S(A)` and wants `X(B)`, while $T_2$ holds `S(B)` and wants `X(A)`.) Only Conservative 2PL is deadlock-free.
2. **"2PL automatically prevents phantom reads."**
   *Correction:* Row-level 2PL only locks *existing* rows. Without **gap locks / next-key locks** (InnoDB) or **predicate locks**, another transaction can `INSERT` a new matching row (phantom).
3. **"Thomas Write Rule is a locking protocol."**
   *Correction:* It is a **timestamp ordering** rule, not a locking protocol.

---

## 11. Quick Revision
- **2PL Rule:** Growing phase (acquire only) -> Lock point -> Shrinking phase (release only).
- **Basic 2PL:** Conflict serialisable, but *not* cascadeless or strict.
- **Strict 2PL:** Holds all **X-locks** until commit/abort -> Strict + Conflict Serialisable.
- **Rigorous 2PL:** Holds **S and X locks** until commit/abort -> Commit-order Serialisable.
- **2PL does NOT prevent deadlocks** (except Conservative 2PL) and needs **Next-Key/Predicate locks** to prevent phantoms.
- **Thomas Write Rule:** Ignores obsolete writes ($TS(T_i) < W\text{-}TS(X)$) to accept view-serialisable blind-write schedules.
- **1-Minute Spoken Interview Answer:** "Two-Phase Locking guarantees conflict serialisability by dividing a transaction into a growing phase, where it only acquires locks, and a shrinking phase, where it only releases them. Basic 2PL can still cause cascading aborts if exclusive locks are released early, so real databases use Strict 2PL—holding exclusive locks until commit or abort—or Rigorous 2PL, which holds both shared and exclusive locks until commit. Note that 2PL does not prevent deadlocks and requires range or next-key locks to prevent phantom reads."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the two phases of Two-Phase Locking, and what is the lock point?</summary>

- **Concise Answer (2–5 sentences):** In the Growing Phase, a transaction can acquire locks (and upgrade S to X) but cannot release any lock. In the Shrinking Phase, it can release locks but cannot acquire any new lock. The **lock point** is the exact moment the transaction holds its maximum set of locks before releasing the first one.
- **Go Deeper:** The order in which transactions reach their lock points determines an equivalent serial schedule.
- **Likely Follow-Up:** Can a transaction upgrade an S-lock to an X-lock during the shrinking phase? (No—lock upgrades are treated as lock acquisitions and are only allowed in the growing phase.)
- **Common Trap:** Thinking "two phases" means two transactions or read-phase vs write-phase.
</details>

<details>
<summary>2. [Basic] Distinguish between Basic 2PL, Strict 2PL, and Rigorous 2PL.</summary>

- **Concise Answer (2–5 sentences):** Basic 2PL allows releasing both S and X locks during the shrinking phase before commit, risking cascading aborts. Strict 2PL holds all X-locks until commit or abort, ensuring strictness and no cascading aborts. Rigorous 2PL holds *both* S and X locks until commit or abort, ensuring serialization order equals commit order.
- **Go Deeper:** Rigorous 2PL is a strict subset of Strict 2PL, which is a strict subset of Basic 2PL.
- **Likely Follow-Up:** Why do most lock-based databases implement Rigorous 2PL rather than Basic 2PL? (It eliminates cascading aborts and simplifies lock manager logic.)
- **Common Trap:** Mixing up Strict 2PL (holds X only) with Rigorous 2PL (holds S + X).
</details>

<details>
<summary>3. [Basic] Does Two-Phase Locking prevent deadlocks?</summary>

- **Concise Answer (2–5 sentences):** No. Because transactions acquire locks incrementally on demand during the growing phase, $T_1$ can hold $X(A)$ and wait for $X(B)$ while $T_2$ holds $X(B)$ and waits for $X(A)$, forming a deadlock cycle. Only Conservative (Static) 2PL prevents deadlocks by acquiring all locks upfront atomically.
- **Go Deeper:** A common subtle deadlock in 2PL is **lock upgrade deadlock**: $T_1$ and $T_2$ both hold `S(A)`, and then both try to upgrade to `X(A)`.
- **Likely Follow-Up:** How does a DBMS handle deadlocks under 2PL? (Wait-for graph cycle detection or lock-wait timeouts, followed by aborting a victim transaction.)
- **Common Trap:** Assuming serialisability implies deadlock-freedom.
</details>

<details>
<summary>4. [Intermediate] Why does Strict 2PL still fail to prevent Phantom Reads if it only uses row locks?</summary>

- **Concise Answer (2–5 sentences):** Row-level 2PL can only lock rows that *currently exist* in the table. If $T_1$ runs `SELECT * FROM orders WHERE total > 100`, it locks the 5 matching rows, but $T_2$ can `INSERT` a brand-new 6th row with `total = 200` because that row didn't exist to be locked. When $T_1$ re-runs the query, it sees the phantom row.
- **Go Deeper:** To prevent phantoms under 2PL, the DBMS must lock *ranges* or *index gaps* (like MySQL InnoDB's **Next-Key Locks** = record lock + gap lock) or use table/predicate locks.
- **Likely Follow-Up:** How does InnoDB prevent phantoms under Repeatable Read for locking reads? (Via Next-Key Locks on the index.)
- **Common Trap:** Claiming Strict 2PL on rows alone prevents all anomalies.
</details>

<details>
<summary>5. [Intermediate] Explain the Thomas Write Rule and what kind of schedules it allows.</summary>

- **Concise Answer (2–5 sentences):** In timestamp ordering, if transaction $T_i$ tries to write $X$ but a younger transaction ($W\text{-}TS(X) > TS(T_i)$) has already written $X$ (and $R\text{-}TS(X) \le TS(T_i)$), standard timestamp ordering aborts $T_i$. Thomas Write Rule recognizes that $T_i$'s write is obsolete and simply ignores it, letting $T_i$ continue. This allows **view-serialisable** schedules with blind writes that aren't conflict-serialisable.
- **Go Deeper:** It works because any transaction that should have read $T_i$'s write (between $T_i$ and the younger writer) didn't exist—otherwise $R\text{-}TS(X) > TS(T_i)$ would have triggered an abort.
- **Likely Follow-Up:** Does Thomas Write Rule ever ignore a write if $TS(T_i) < R\text{-}TS(X)$? (No, that still aborts $T_i$ because a younger transaction already read an older value.)
- **Common Trap:** Applying Thomas Write Rule when $TS(T_i) < R\text{-}TS(X)$.
</details>

<details>
<summary>6. [Intermediate] What is a lock upgrade deadlock, and how do databases avoid it?</summary>

- **Concise Answer (2–5 sentences):** Two transactions $T_1$ and $T_2$ both acquire a Shared (`S`) lock on row $X$ to read it, and then both try to upgrade to an Exclusive (`X`) lock to update it. Neither can upgrade while the other holds `S`, causing a deadlock. Databases avoid this by using **Update (`U`) locks** (as in SQL Server) or by having the application use `SELECT ... FOR UPDATE` upfront.
- **Go Deeper:** An Update (`U`) lock is compatible with `S` locks, but incompatible with other `U` or `X` locks—so only one transaction can hold `U` and later upgrade to `X`.
- **Likely Follow-Up:** Does MVCC suffer from read-to-write upgrade deadlocks? (Not from `S` locks, because plain reads don't acquire `S` locks—though two transactions doing `UPDATE` on two rows in opposite order still deadlock.)
- **Common Trap:** Thinking `S` locks can't contribute to deadlocks.
</details>

<details>
<summary>7. [Advanced] Prove why Basic 2PL guarantees conflict serialisability.</summary>

- **Concise Answer (2–5 sentences):** Suppose there were a cycle $T_1 \to T_2 \to \dots \to T_k \to T_1$ in the precedence graph. Each edge $T_i \to T_j$ means $T_i$ released a conflicting lock before $T_j$ acquired it, which means $T_i$'s lock point strictly precedes $T_j$'s lock point ($LP(T_i) < LP(T_j)$). A cycle would imply $LP(T_1) < LP(T_1)$, a contradiction—so no cycle can exist.
- **Go Deeper:** This proof holds regardless of when locks are released in the shrinking phase, which is why even Basic 2PL is conflict serialisable.
- **Likely Follow-Up:** Why doesn't the same proof give Strictness? (Strictness requires $C_i/A_i$ before $T_j$'s read/write, not just $LP(T_i) < LP(T_j)$.)
- **Common Trap:** Trying to prove 2PL serialisability using commit times (only valid for Rigorous 2PL, not Basic 2PL).
</details>

<details>
<summary>8. [Advanced] Compare 2PL with Optimistic Concurrency Control (OCC) and MVCC for read-heavy workloads.</summary>

- **Concise Answer (2–5 sentences):** Under 2PL, readers acquire S-locks and block writers (and vice versa), creating lock-table overhead and contention even on read-heavy workloads. MVCC lets readers read snapshots without blocking writers at all, while OCC executes without locks and validates at commit time. Thus MVCC dominates read-heavy OLTP, while 2PL is reserved for explicit locking reads or strict pessimistic workloads.
- **Go Deeper:** 2PL excels when contention on hot rows is high (e.g., inventory decrement), because blocking early is cheaper than aborting and retrying repeatedly under OCC.
- **Likely Follow-Up:** When is 2PL better than OCC? (High-contention write workloads where optimistic retries would cause livelock/thrashing.)
- **Common Trap:** Claiming MVCC is always faster than 2PL even under extreme write contention on a single row.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** $T_1$ holds `S(A)` and requests `X(A)`. Meanwhile $T_2$ also holds `S(A)` and requests `X(A)`. What happens under Strict 2PL?
- **Solution:** Deadlock! Neither can upgrade `S(A) -> X(A)` because `X` is incompatible with the other's `S` lock. The deadlock detector aborts one as a victim.

**Problem 2:** Under Thomas Write Rule, $R\text{-}TS(A)=5, W\text{-}TS(A)=10$. $T_1$ has $TS=7$ and executes $W_1(A)$. What happens?
- **Solution:** $TS(T_1)=7 \ge R\text{-}TS(A)=5$, and $TS(T_1)=7 < W\text{-}TS(A)=10$. By Thomas Write Rule, $W_1(A)$ is **ignored** (not aborted), and $T_1$ continues.

---

## 14. Further Reading
- Silberschatz, Korth, Sudarshan — *Database System Concepts*, Section 18.1 (Lock-Based Protocols) & 18.4 (Timestamp-Based Protocols)
- [MySQL 8.0 Reference Manual: InnoDB Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)

---
**Navigation:** [Previous: Recoverable, Cascadeless, and Strict Schedules](./03-recoverable-cascadeless-and-strict-schedules.md) | [Module Index](./README.md) | [Next: Timestamp Ordering](./05-timestamp-ordering.md)
