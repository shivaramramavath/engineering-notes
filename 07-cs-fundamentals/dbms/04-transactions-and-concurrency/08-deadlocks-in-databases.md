# Deadlocks in Databases (Wait-For Graph, Prevention, Detection & Recovery)

> **Summary:** A database deadlock occurs when two or more transactions are permanently blocked waiting for locks held by each other; engines handle deadlocks via prevention (lock ordering, Wait-Die/Wound-Wait) or runtime detection using wait-for graphs and victim rollback.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Two-Phase Locking Variants](./04-two-phase-locking-variants.md), [Isolation Levels & Anomalies](./07-isolation-levels-and-anomalies.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–30 min |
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
A **deadlock** in a DBMS is a circular wait state where two or more concurrent transactions each hold at least one lock and are blocked waiting to acquire a lock currently held by another transaction in the cycle. Left unresolved, every transaction in the cycle would wait forever.

## 2. Why It Exists
Lock-based concurrency control (especially **Strict 2PL**, where exclusive locks are held until `COMMIT` or `ROLLBACK`) prevents dirty reads and lost updates, but holding locks across multiple statements creates the possibility of circular dependencies when transactions access resources in different orders or upgrade shared locks to exclusive locks.

## 3. Intuition & Analogy
Imagine a narrow one-lane bridge with no room to reverse:
- Car $T_1$ enters from the North and needs to reach the South.
- Car $T_2$ enters from the South and needs to reach the North.
- Both are blocking each other's path—neither can move forward until one **backs up (rolls back)** to let the other pass.

## 4. How It Works

```mermaid
flowchart LR
    T1["T1 (holds X-lock on Row A)"] -- "waits for X-lock on Row B" --> T2["T2 (holds X-lock on Row B)"]
    T2 -- "waits for X-lock on Row A" --> T1
```

### Deadlock Handling Strategies
1. **Deadlock Prevention (Ensure cycles never form):**
   - **Canonical Lock Ordering (Application/Query level):** Always acquire locks on resources in a deterministic global order (e.g., `ORDER BY account_id ASC` before updating two accounts).
   - **Wait-Die (Non-Preemptive, timestamp-based):** Older $T_i$ ($TS(T_i) < TS(T_j)$) **waits** for younger $T_j$; younger $T_i$ **dies** (aborts and restarts with its *original* timestamp to avoid starvation).
   - **Wound-Wait (Preemptive, timestamp-based):** Older $T_i$ **wounds** (aborts) younger $T_j$ immediately; younger $T_i$ **waits** for older $T_j$.
   - **Lock Timeouts / `NOWAIT`:** Abort if a lock wait exceeds a threshold (e.g., `innodb_lock_wait_timeout = 50s` or `SELECT ... FOR UPDATE NOWAIT`).
2. **Deadlock Detection & Recovery (Used by PostgreSQL & MySQL InnoDB):**
   - Maintain a **Wait-For Graph (WFG)** where nodes = active transactions and a directed edge $T_i \to T_j$ means $T_i$ is waiting for a lock held by $T_j$.
   - Periodically (or after `deadlock_timeout`, e.g., 1 second in PostgreSQL) check for a **cycle** in the WFG.
   - If a cycle exists, select a **victim** transaction (typically the one with the fewest modified rows / least undo work), **roll it back**, release its locks, and return a deadlock error so the application can retry.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Wait-For Graph (WFG)** | Directed graph of lock waits; a cycle $\iff$ a deadlock. |
| **Victim Selection** | Choosing which transaction in a deadlock cycle to abort (minimizing rollback cost). |
| **Wait-Die** | Non-preemptive prevention: older waits, younger dies (aborts). |
| **Wound-Wait** | Preemptive prevention: older wounds (aborts) younger, younger waits. |
| **Starvation (Livelock)** | A transaction repeatedly chosen as victim or aborted without ever committing; prevented by preserving original timestamps on retry. |
| **Lock Escalation / Upgrade Deadlock** | Deadlock caused when $T_1$ and $T_2$ both hold `S`-locks on the same row and both try to upgrade to `X`-locks. |

## 6. Worked Example / Numerical
**Scenario 1: Opposite-Order Updates**
- `T1`: `UPDATE accounts SET balance = balance - 100 WHERE id = 1;` (acquires `X(1)`)
- `T2`: `UPDATE accounts SET balance = balance - 50 WHERE id = 2;` (acquires `X(2)`)
- `T1`: `UPDATE accounts SET balance = balance + 100 WHERE id = 2;` (blocks waiting for `T2` -> edge $T_1 \to T_2$)
- `T2`: `UPDATE accounts SET balance = balance + 50 WHERE id = 1;` (blocks waiting for `T1` -> edge $T_2 \to T_1$)
- **Cycle detected:** $T_1 \to T_2 \to T_1$. Victim (say `T2`) is rolled back (`SQLSTATE 40P01` in PostgreSQL / Error `1213` in MySQL); `T1` proceeds and commits.

**Scenario 2: Wait-Die vs Wound-Wait**
Suppose $TS(T_1) = 10$ (older) and $TS(T_2) = 20$ (younger), and $T_1$ requests a lock held by $T_2$:
- **Wait-Die:** $T_1$ is older ($10 < 20$), so $T_1$ **waits**. (If $T_2$ had requested a lock held by $T_1$, $T_2$ is younger so $T_2$ **dies**).
- **Wound-Wait:** $T_1$ is older ($10 < 20$), so $T_1$ **wounds** (aborts) $T_2$ and takes the lock immediately.

## 7. Advantages, Disadvantages & Trade-Offs
- **Wait-For Graph Detection (PostgreSQL / InnoDB):**
  - *Pros:* Zero false-positive aborts (only aborts when a real cycle exists); no global lock ordering required by the engine.
  - *Cons:* Detection consumes CPU/mutexes under extreme lock contention; victim rollback wastes work already done.
- **Wait-Die / Wound-Wait:**
  - *Pros:* Cycle-free by construction; no graph traversal needed.
  - *Cons:* Can abort transactions unnecessarily even when no cycle would have formed (false positives).
- **Lock Timeout Only:** Simple to implement, but waits the full timeout (e.g., 50s) before failing instead of milliseconds.

## 8. Comparison Table
| Strategy | Type | When Older Wants Younger's Lock | When Younger Wants Older's Lock | False Aborts? | Used In |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Wait-For Graph** | Detection + Recovery | Waits (aborts only if cycle) | Waits (aborts only if cycle) | **No** | PostgreSQL, MySQL InnoDB, SQL Server |
| **Wait-Die** | Prevention (Non-preemptive) | Older **waits** | Younger **dies** | Yes | Theoretical / Distributed |
| **Wound-Wait** | Prevention (Preemptive) | Older **wounds** (aborts younger) | Younger **waits** | Yes (fewer than Wait-Die) | Google Spanner (variant) |
| **Canonical Ordering** | Prevention (App-level) | N/A (never cycles) | N/A (never cycles) | **No** | Production OLTP apps |

## 9. Real-World Usage
- **PostgreSQL:** Does not run WFG detection on every lock wait immediately—it waits `deadlock_timeout` (default **1 second**) first, assuming most locks clear quickly. If still blocked after 1s, it checks the WFG and aborts one transaction with `ERROR: deadlock detected` (`SQLSTATE 40P01`).
- **MySQL InnoDB:** Enables `innodb_deadlock_detection = ON` by default and checks the WFG immediately on lock wait (picking the transaction with fewer undo log entries as victim, returning Error `1213`). Under extreme high-concurrency workloads, DBAs sometimes disable it and rely on `innodb_lock_wait_timeout`.
- **Application Retry Loops:** Because deadlocks are normal in concurrent OLTP systems, production clients **must** catch deadlock errors (`40P01` / `1213`) and retry the entire transaction with exponential backoff + jitter.

## 10. Common Misconceptions
1. **"Deadlocks only happen with `UPDATE` or `DELETE`."** — False! A transaction holding a `SELECT ... FOR UPDATE` or `FOR SHARE` lock, or even inserting into tables with foreign keys / unique indexes (InnoDB gap/next-key locks), can deadlock.
2. **"Lock timeouts and deadlock detection are the same thing."** — False! A lock timeout just gives up after $N$ seconds even if there is no cycle (e.g., a long-running transaction holding a lock); deadlock detection specifically finds *cycles* in milliseconds/1s.
3. **"Deadlocks corrupt data."** — False! The DBMS cleanly rolls back the victim transaction atomically, preserving ACID consistency.

## 11. Quick Revision
- **Deadlock:** Circular wait in the Wait-For Graph ($T_1 \to T_2 \to \dots \to T_1$).
- **4 Coffman Conditions:** Mutual exclusion, Hold & Wait, No preemption, Circular wait.
- **Detection (PG / InnoDB):** Build WFG, detect cycle, roll back cheapest victim, app retries.
- **Prevention:** Canonical lock ordering (best in app code), `Wait-Die` (older waits, younger dies), `Wound-Wait` (older wounds younger, younger waits).
- **Best Practice:** Sort lock targets (`ORDER BY id`), keep transactions short, index FK/filter columns to minimize lock scope, and implement idempotent retry on `40P01`/`1213`.
- **1-Minute Spoken Interview Answer:** "A database deadlock happens when two or more transactions form a cycle in the Wait-For Graph—each holding a lock the other needs, like `T1` updating row 1 then row 2 while `T2` updates row 2 then row 1. Databases like PostgreSQL and MySQL InnoDB handle this via runtime deadlock detection: they inspect the Wait-For Graph, detect the cycle, and roll back the cheapest victim transaction so the others can proceed. On the prevention side, we can use timestamp schemes like Wait-Die or Wound-Wait, or—most practically in application code—acquire locks in a consistent canonical order, keep transactions short, and always wrap transactions in a retry loop for deadlock error codes."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is a database deadlock, and how does it differ from simple lock contention (blocking)?</summary>

- **Concise Answer (2–5 sentences):** Simple lock blocking occurs when $T_2$ waits for $T_1$ to finish and release a lock; once $T_1$ commits, $T_2$ proceeds. A deadlock occurs when $T_1$ is *also* waiting for a lock held by $T_2$ (a circular wait), so neither can ever finish without external intervention.
- **Go Deeper:** In a Wait-For Graph, blocking is a directed path without a cycle ($T_2 \to T_1$), while a deadlock is a cycle ($T_1 \to T_2 \to T_1$).
- **Likely Follow-Up:** How long does PostgreSQL wait before checking for a deadlock? *Answer:* `deadlock_timeout` (1 second by default).
- **Common Trap:** Calling any slow query waiting on a lock a "deadlock."
</details>

<details>
<summary>2. [Basic] Give a concrete SQL example of a deadlock between two transactions.</summary>

- **Concise Answer (2–5 sentences):** Suppose `T1` runs `UPDATE accounts SET bal = bal - 10 WHERE id = 1;` and `T2` runs `UPDATE accounts SET bal = bal - 10 WHERE id = 2;`. Next, `T1` tries to update `id = 2` (blocks on `T2`) and `T2` tries to update `id = 1` (blocks on `T1`), forming a cycle.
- **Go Deeper:** How do you fix this? Sort the IDs in application code before updating, or lock both rows in canonical order first: `SELECT * FROM accounts WHERE id IN (1, 2) ORDER BY id FOR UPDATE;`.
- **Likely Follow-Up:** Does `UPDATE accounts SET ... WHERE id IN (1, 2)` avoid this? *Answer:* Only if both transactions lock rows in the same scan order—explicit `ORDER BY id FOR UPDATE` guarantees it.
- **Common Trap:** Thinking `T1` and `T2` updating *different* rows initially can't deadlock—it's the *second* update in reverse order that closes the cycle.
</details>

<details>
<summary>3. [Basic] How does a DBMS choose which transaction becomes the deadlock victim?</summary>

- **Concise Answer (2–5 sentences):** The DBMS chooses the victim that minimizes rollback cost—typically the transaction that has modified the fewest rows, generated the least undo/WAL log volume, or holds the fewest locks. That victim is aborted and rolled back, freeing its locks for the other transaction(s).
- **Go Deeper:** In MySQL InnoDB, you can influence victim selection using `innodb_deadlock_detect` or transaction weights, though by default InnoDB picks the transaction with the smallest number of inserted/updated/deleted rows.
- **Likely Follow-Up:** What should the application do when it receives a deadlock error? *Answer:* Retry the entire transaction from the beginning with brief backoff + jitter.
- **Common Trap:** Catching the deadlock error and only retrying the *failed statement* instead of the whole transaction (the transaction is already rolled back!).
</details>

<details>
<summary>4. [Intermediate] Explain Wait-Die vs Wound-Wait deadlock prevention.</summary>

- **Concise Answer (2–5 sentences):** Both assign each transaction a startup timestamp (older = smaller timestamp) to break symmetry and prevent cycles. In **Wait-Die** (non-preemptive), an older transaction waits for a younger one, while a younger transaction "dies" (aborts) if it needs an older one's lock. In **Wound-Wait** (preemptive), an older transaction "wounds" (aborts) a younger one to take its lock, while a younger transaction waits for an older one.
- **Go Deeper:** Crucially, when an aborted transaction restarts, it **keeps its original timestamp**, ensuring it eventually becomes the oldest transaction and cannot starve.
- **Likely Follow-Up:** Which causes fewer rollbacks in practice? *Answer:* Wound-Wait generally causes fewer aborts because a younger transaction waiting for an older one often just finishes after the older one commits, whereas in Wait-Die a younger transaction aborts repeatedly while the older one is still running.
- **Common Trap:** Reversing the rules or forgetting that restarted transactions must retain their original timestamp.
</details>

<details>
<summary>5. [Intermediate] How can an "upgrade deadlock" happen on a single row?</summary>

- **Concise Answer (2–5 sentences):** If `T1` and `T2` both acquire a Shared (`S`) lock on Row X (e.g., `SELECT ... FOR SHARE`), and then both attempt to upgrade to an Exclusive (`X`) lock (`UPDATE ... WHERE id = X`), `T1` waits for `T2` to release its `S`-lock while `T2` waits for `T1` to release its `S`-lock—deadlocking on a single row.
- **Go Deeper:** This is why reading with `SELECT ... FOR UPDATE` (acquiring an `X`-lock or `UPDATE`-lock upfront) prevents upgrade deadlocks when you intend to modify the row.
- **Likely Follow-Up:** How does PostgreSQL handle this? *Answer:* Using `SELECT ... FOR UPDATE` upfront instead of `FOR SHARE` followed by `UPDATE`.
- **Common Trap:** Thinking deadlocks require at least two distinct rows.
</details>

<details>
<summary>6. [Intermediate] How do you prevent deadlocks in production applications?</summary>

- **Concise Answer (2–5 sentences):** (1) Acquire locks in a consistent canonical order (e.g., sort account IDs ascending before `FOR UPDATE`), (2) keep transactions short and do no external HTTP calls inside a DB transaction, (3) add proper indexes so `UPDATE`/`DELETE` lock only target rows instead of scanning/locking whole tables or large gaps, and (4) use `FOR UPDATE` upfront to avoid lock upgrades.
- **Go Deeper:** Also index foreign key columns in PostgreSQL so parent `DELETE`/`UPDATE` doesn't scan and lock child tables.
- **Likely Follow-Up:** Why do missing indexes increase deadlock frequency? *Answer:* Without an index, an `UPDATE` scans many rows (or in InnoDB `REPEATABLE READ`, locks huge next-key gaps), vastly increasing lock overlap between concurrent transactions.
- **Common Trap:** Thinking switching to `READ COMMITTED` eliminates all deadlocks—it reduces gap locks in InnoDB, but opposite-order row updates still deadlock!
</details>

<details>
<summary>7. [Advanced] Why can MySQL InnoDB deadlock on concurrent `INSERT`s even with no overlapping existing rows?</summary>

- **Concise Answer (2–5 sentences):** Because of **Gap Locks** and **Insert Intention Locks** under InnoDB's default `REPEATABLE READ` isolation (and `UNIQUE` key duplicate checks). Two transactions can hold shared gap locks on the same empty index gap and then both request insert-intention locks into that gap, forming a deadlock cycle.
- **Go Deeper:** Similarly, `INSERT ... ON DUPLICATE KEY UPDATE` or concurrent `INSERT`s of the same unique key acquire `S`-locks during duplicate checks before upgrading to `X`-locks.
- **Likely Follow-Up:** Does switching InnoDB to `READ COMMITTED` help? *Answer:* Yes, `READ COMMITTED` disables gap locking for normal searches/scans (though duplicate-key checks on unique indexes still use gap/next-key locks).
- **Common Trap:** Assuming `INSERT` statements only lock the newly inserted row.
</details>

<details>
<summary>8. [Advanced] Why is deadlock detection harder in distributed databases?</summary>

- **Concise Answer (2–5 sentences):** In a distributed database, locks are spread across multiple shards/nodes, so no single node has the full Wait-For Graph. Building a global WFG requires cross-node coordination (which adds network latency and can detect "phantom deadlocks" due to stale messages), so many distributed databases prefer **Wait-Die / Wound-Wait** or **short lock timeouts** instead.
- **Go Deeper:** Google Spanner uses Wound-Wait (with TrueTime-ordered timestamps) to prevent distributed deadlocks without needing a global Wait-For Graph.
- **Likely Follow-Up:** What is a "phantom deadlock" in distributed WFG detection? *Answer:* A cycle assembled from out-of-date local WFG snapshots after one of the transactions has already released its lock and committed.
- **Common Trap:** Assuming a centralized Wait-For Graph scales trivially across shards.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** Given Wait-For edges: $T_1 \to T_2$, $T_2 \to T_3$, $T_3 \to T_4$, $T_4 \to T_2$. Is there a deadlock, and which transactions are in it?
- **Solution:** Yes! There is a cycle $T_2 \to T_3 \to T_4 \to T_2$. Transactions $\{T_2, T_3, T_4\}$ are deadlocked; $T_1$ is merely blocked waiting on $T_2$ and will proceed once the cycle is broken.

**Problem 2:** Under **Wound-Wait**, $TS(T_1) = 5$, $TS(T_2) = 12$.
- (a) $T_1$ requests a lock held by $T_2$: what happens?
- (b) $T_2$ requests a lock held by $T_1$: what happens?
- **Solution:**
  - (a) $T_1$ is older ($5 < 12$), so $T_1$ **wounds** (aborts) $T_2$ and acquires the lock.
  - (b) $T_2$ is younger ($12 > 5$), so $T_2$ **waits** for $T_1$.

## 14. Further Reading
- [PostgreSQL Documentation: Deadlocks & Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS)
- [MySQL 8.4 Reference Manual: Deadlocks in InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks.html)

---
**Navigation:** [Previous: Isolation Levels and Concurrency Anomalies](./07-isolation-levels-and-anomalies.md) | [Module Index](./README.md) | [Next: —](.)
