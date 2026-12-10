# Timestamp Ordering Protocol

> **Summary:** Timestamp Ordering (TO) is a lock-free, deadlock-free concurrency control protocol that assigns each transaction a unique timestamp and aborts any operation that violates the timestamp serialization order.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Two-Phase Locking Variants](./04-two-phase-locking-variants.md) |
| **Interview Importance** | Editorial judgement: Common |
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
**Timestamp Ordering (TO)** determines the serialization order of transactions *upfront*—at the moment each transaction starts—by assigning it a unique, monotonically increasing **timestamp** $TS(T_i)$ (from a system clock or logical counter). Every data item $X$ maintains two metadata timestamps:
- **$R\text{-}TS(X)$ (Read Timestamp):** The largest timestamp of any transaction that successfully read $X$.
- **$W\text{-}TS(X)$ (Write Timestamp):** The largest timestamp of any transaction that successfully wrote $X$.

Whenever an operation conflicts with the predetermined timestamp order, the transaction is **aborted and restarted** with a *new, larger* timestamp.

---

## 2. Why It Exists
Lock-based protocols (2PL) force transactions to wait for locks, which causes blocking and **deadlocks**. Timestamp Ordering eliminates locking and waiting altogether: if an older transaction tries to read or write an item already touched by a younger transaction, it immediately aborts rather than waiting, making deadlocks impossible.

---

## 3. Intuition & Analogy
Imagine a bakery ticket machine:
- Customer #10 enters at 10:00 AM, Customer #20 enters at 10:01 AM.
- Everything must happen *as if* Customer #10 finished before Customer #20.
- If Customer #20 already bought the last croissant ($W\text{-}TS = 20$), and Customer #10 walks up asking to look at it ($TS = 10 < W\text{-}TS = 20$), Customer #10 is too late for their #10 turn—they must step out, grab a fresh ticket (#25), and start over.

---

## 4. How It Works

```mermaid
flowchart TD
    OP["Operation from Ti with TS(Ti)"] --> TYPE{"Read or Write?"}
    TYPE -->|"Read Ri(X)"| RCHK{"TS(Ti) < W-TS(X)?"}
    RCHK -->|Yes| ABORT1["Abort & Restart Ti with new TS"]
    RCHK -->|No| ROK["Allow Read; R-TS(X) = max(R-TS(X), TS(Ti))"]
    TYPE -->|"Write Wi(X)"| WCHK1{"TS(Ti) < R-TS(X)?"}
    WCHK1 -->|Yes| ABORT2["Abort & Restart Ti with new TS"]
    WCHK1 -->|No| WCHK2{"TS(Ti) < W-TS(X)?"}
    WCHK2 -->|Yes| ABORT3["Abort Ti (or Ignore in Thomas Write Rule)"]
    WCHK2 -->|No| WOK["Allow Write; W-TS(X) = TS(Ti)"]
```

### Exact Rules
1. **Transaction $T_i$ issues `Read(X)`:**
   - If $TS(T_i) < W\text{-}TS(X)$: $T_i$ is trying to read a value overwritten by a younger transaction $\implies$ **Abort & Restart $T_i$**.
   - Else ($TS(T_i) \ge W\text{-}TS(X)$): Execute read, and set $R\text{-}TS(X) \leftarrow \max(R\text{-}TS(X), TS(T_i))$.
2. **Transaction $T_i$ issues `Write(X)`:**
   - If $TS(T_i) < R\text{-}TS(X)$: A younger transaction already read the older value $\implies$ **Abort & Restart $T_i$**.
   - If $TS(T_i) < W\text{-}TS(X)$: A younger transaction already wrote a newer value $\implies$ **Abort & Restart $T_i$** (unless using **Thomas Write Rule**, which ignores it).
   - Else: Execute write, and set $W\text{-}TS(X) \leftarrow TS(T_i)$.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Timestamp $TS(T_i)$** | Unique, monotonically increasing identifier assigned when $T_i$ starts. |
| **Read Timestamp $R\text{-}TS(X)$** | Highest timestamp among transactions that have successfully read $X$. |
| **Write Timestamp $W\text{-}TS(X)$** | Highest timestamp among transactions that have successfully written $X$. |
| **Deadlock-Free** | Property that circular wait cannot occur because transactions abort rather than wait. |
| **Starvation (Livelock)** | Hazard where a long transaction is repeatedly aborted and restarted due to conflicts with shorter transactions. |

---

## 6. Worked Example / Numerical
Initial state: $R\text{-}TS(A) = 0, W\text{-}TS(A) = 0$, $R\text{-}TS(B) = 0, W\text{-}TS(B) = 0$.
Transactions: $TS(T_1) = 10$, $TS(T_2) = 20$.

Trace the schedule: $R_1(A),\; R_2(A),\; W_2(A),\; W_1(A),\; W_2(B)$

1. **$R_1(A)$:** $TS(T_1)=10 \ge W\text{-}TS(A)=0 \implies$ **Allowed**. $R\text{-}TS(A) = \max(0, 10) = 10$.
2. **$R_2(A)$:** $TS(T_2)=20 \ge W\text{-}TS(A)=0 \implies$ **Allowed**. $R\text{-}TS(A) = \max(10, 20) = 20$.
3. **$W_2(A)$:** $TS(T_2)=20 \ge R\text{-}TS(A)=20$ and $20 \ge W\text{-}TS(A)=0 \implies$ **Allowed**. $W\text{-}TS(A) = 20$.
4. **$W_1(A)$:** $TS(T_1)=10 < R\text{-}TS(A)=20 \implies$ **ABORT $T_1$!** (Even under Thomas Write Rule, $T_1$ must abort because $10 < R\text{-}TS(A)=20$.)
5. $T_1$ restarts with a new timestamp, e.g., $TS(T_1') = 30$.
6. **$W_2(B)$:** $TS(T_2)=20 \ge R\text{-}TS(B)=0, W\text{-}TS(B)=0 \implies$ **Allowed**. $W\text{-}TS(B) = 20$.

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - **Zero deadlocks** (no waiting cycles).
  - Guarantees **conflict serialisability** in exact timestamp order.
- **Disadvantages:**
  - **Starvation / Livelock:** Long-running transactions can be aborted repeatedly.
  - **Not Cascadeless / Not Recoverable** in basic form: $T_2$ can read a value written by uncommitted $T_1$ (since $W\text{-}TS$ was updated) and then fail if $T_1$ aborts—requiring commit-wait buffers or strict extensions.
  - **High Metadata Overhead:** Every row/item must store $R\text{-}TS$ and $W\text{-}TS$, and even reads must update $R\text{-}TS$!

---

## 8. Comparison Table
| Feature | Strict 2PL | Basic Timestamp Ordering | MVCC + Snapshot Isolation |
| :--- | :--- | :--- | :--- |
| **Mechanism** | Pessimistic locks | Timestamps ($R\text{-}TS, W\text{-}TS$) | Row versions + snapshots + write locks |
| **Deadlocks?** | Yes | **No** | Yes (write-write locks) |
| **Starvation?** | Possible (rare) | **High risk** for long TXs | Low |
| **Readers update metadata?** | Yes (lock table) | Yes ($R\text{-}TS$ on every read!) | **No** (readers don't write) |
| **Cascading Aborts?** | No (Strict) | Possible in basic TO | No |

---

## 9. Real-World Usage
- Pure Basic Timestamp Ordering is rarely used directly in disk-based RDBMSs because updating $R\text{-}TS(X)$ on every read turns read-only queries into expensive memory/page writes.
- However, **timestamp ordering concepts** live on inside **Multi-Version Timestamp Ordering (MVTO)**, **Google Spanner (TrueTime timestamps)**, **CockroachDB (HLC timestamps)**, and **in-memory OLTP engines (e.g., Hekaton / Silo)** where timestamps are cheap to track in RAM.

---

## 10. Common Misconceptions
1. **"Timestamp Ordering is completely free of aborts."**
   *Correction:* It is **deadlock-free**, not abort-free! In fact, under contention it aborts *more* often than 2PL because it aborts instead of waiting.
2. **"Basic Timestamp Ordering prevents cascading aborts."**
   *Correction:* Basic TO allows $T_2$ to read $T_1$'s uncommitted write as long as $TS(T_2) > TS(T_1)$, which can cause cascading aborts or unrecoverable schedules unless writes are buffered until commit.

---

## 11. Quick Revision
- Every transaction gets a unique start timestamp $TS(T_i)$; every item tracks $R\text{-}TS(X)$ and $W\text{-}TS(X)$.
- `Read(X)` fails if $TS(T_i) < W\text{-}TS(X)$.
- `Write(X)` fails if $TS(T_i) < R\text{-}TS(X)$ or $TS(T_i) < W\text{-}TS(X)$ (unless Thomas Write Rule ignores the latter).
- **Deadlock-free** (abort instead of wait), **conflict-serialisable** (in timestamp order).
- Downsides: **starvation**, **cascading aborts** (without commit-buffering), and **$R\text{-}TS$ write overhead on reads**.
- **1-Minute Spoken Interview Answer:** "Timestamp Ordering assigns each transaction a unique increasing timestamp at startup and tracks the latest read and write timestamps on every data item. If a transaction attempts a read or write that conflicts with a younger transaction's timestamp—meaning it would violate the predetermined timestamp serialization order—the transaction is immediately aborted and restarted with a new timestamp. Because transactions never wait for locks, Timestamp Ordering is completely deadlock-free and guarantees conflict serialisability, though it suffers from starvation of long transactions and read-metadata overhead."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is Timestamp Ordering guaranteed to be deadlock-free?</summary>

- **Concise Answer (2–5 sentences):** Deadlocks require a circular wait-for cycle where transactions block waiting for each other. In Basic Timestamp Ordering, transactions never wait for locks—any conflict with a younger transaction triggers an immediate abort and restart, so no wait cycle can ever form.
- **Go Deeper:** If you add commit-wait buffering to prevent cascading aborts, you must be careful that waiting for commit doesn't reintroduce deadlocks (it doesn't, because waits only follow timestamp order $T_1 \to T_2$).
- **Likely Follow-Up:** What is the trade-off for being deadlock-free? (Higher abort rates and potential starvation/livelock.)
- **Common Trap:** Confusing deadlock-free with starvation-free.
</details>

<details>
<summary>2. [Basic] What are $R\text{-}TS(X)$ and $W\text{-}TS(X)$, and when are they updated?</summary>

- **Concise Answer (2–5 sentences):** $R\text{-}TS(X)$ is the largest timestamp of any transaction that has successfully read $X$, and $W\text{-}TS(X)$ is the largest timestamp of any transaction that has successfully written $X$. They are updated whenever a valid read sets $R\text{-}TS(X) = \max(R\text{-}TS(X), TS(T_i))$ or a valid write sets $W\text{-}TS(X) = TS(T_i)$.
- **Go Deeper:** Notice $R\text{-}TS(X)$ uses `max(...)` because an older transaction ($TS=15$) might legitimately read $X$ after a younger one ($TS=20$) already read it, and we must not lower $R\text{-}TS(X)$ back to $15$.
- **Likely Follow-Up:** Why is updating $R\text{-}TS(X)$ on every read a problem in practice? (It turns pure reads into memory/disk writes, hurting cache locality and read scalability.)
- **Common Trap:** Setting $R\text{-}TS(X) = TS(T_i)$ without `max()`, which would overwrite a larger read timestamp.
</details>

<details>
<summary>3. [Intermediate] Under what exact conditions does a `Read(X)` or `Write(X)` abort in Basic TO?</summary>

- **Concise Answer (2–5 sentences):** A `Read(X)` by $T_i$ aborts if $TS(T_i) < W\text{-}TS(X)$ (a younger transaction already overwrote $X$). A `Write(X)` by $T_i$ aborts if $TS(T_i) < R\text{-}TS(X)$ (a younger transaction already read the older value) or if $TS(T_i) < W\text{-}TS(X)$ (a younger transaction already wrote $X$, unless Thomas Write Rule ignores it).
- **Go Deeper:** When aborted, $T_i$ is restarted with a brand-new, strictly larger timestamp.
- **Likely Follow-Up:** Can a transaction ever abort because $TS(T_i) > W\text{-}TS(X)$? (No—younger transactions are always allowed to read/write older items.)
- **Common Trap:** Reversing the `<` and `>` signs in the timestamp checks.
</details>

<details>
<summary>4. [Intermediate] How can Basic Timestamp Ordering cause cascading aborts, and how do we fix it?</summary>

- **Concise Answer (2–5 sentences):** If $T_1$ ($TS=10$) writes $X$, $W\text{-}TS(X)$ becomes $10$. Then $T_2$ ($TS=20$) reads $X$ (allowed since $20 \ge 10$) before $T_1$ commits. If $T_1$ later aborts, $T_2$ has read dirty data and must cascade-abort (or worse, if $T_2$ already committed, it's unrecoverable). The fix is to buffer writes in private workspace until commit, or block $T_2$'s read/commit until $T_1$ commits.
- **Go Deeper:** Buffering writes until commit is closely related to Optimistic Concurrency Control (OCC).
- **Likely Follow-Up:** Does blocking $T_2$ until $T_1$ commits cause deadlocks? (No, because $T_2$ only waits on older transactions $TS(T_1) < TS(T_2)$, which is a strict total order.)
- **Common Trap:** Assuming Timestamp Ordering is automatically Strict.
</details>

<details>
<summary>5. [Intermediate] How does starvation happen in Timestamp Ordering, and how do engines mitigate it?</summary>

- **Concise Answer (2–5 sentences):** If a long-running transaction $T_1$ touches hot items frequently accessed by short transactions, $T_1$ will repeatedly encounter $TS(T_1) < R\text{-}TS(X)$ or $W\text{-}TS(X)$ and abort. Even after restarting with a new timestamp, it remains slower than new short transactions and aborts again. Engines mitigate this by temporarily pausing conflicting short transactions or switching a repeatedly aborted transaction to a pessimistic lock mode.
- **Go Deeper:** Exponential backoff on restart also reduces collision probability.
- **Likely Follow-Up:** Does Strict 2PL also suffer from starvation? (Yes, if a transaction waits forever for locks, though FIFO lock queues prevent it.)
- **Common Trap:** Thinking restarting with a *larger* timestamp guarantees $T_1$ won't abort again (new transactions arriving while $T_1$ runs get even larger timestamps!).
</details>

<details>
<summary>6. [Intermediate] How does Multi-Version Timestamp Ordering (MVTO) improve upon Basic TO?</summary>

- **Concise Answer (2–5 sentences):** Instead of keeping only one value of $X$, MVTO keeps multiple timestamped versions $\langle Val_k, W\text{-}TS_k, R\text{-}TS_k \rangle$. When an older transaction $T_i$ issues `Read(X)`, it never aborts—it simply reads the version with the largest $W\text{-}TS_k \le TS(T_i)$. Thus, reads never fail in MVTO!
- **Go Deeper:** Writes by $T_i$ only abort if a younger transaction already read an older version that $T_i$ should have overwritten ($TS(T_i) < R\text{-}TS_k < \dots$).
- **Likely Follow-Up:** How is MVTO related to MVCC in PostgreSQL? (PostgreSQL MVCC uses transaction IDs/snapshots for reads without aborting readers, though it uses write locks + SSI rather than pure MVTO write-aborts.)
- **Common Trap:** Thinking MVTO eliminates write aborts too (only reads become abort-free).
</details>

<details>
<summary>7. [Advanced] Why do distributed databases like Google Spanner or CockroachDB rely on timestamps instead of distributed 2PL?</summary>

- **Concise Answer (2–5 sentences):** Holding locks across WAN network round-trips in distributed 2PL cripples throughput and amplifies lock contention. Timestamp-based MVCC (using TrueTime in Spanner or Hybrid Logical Clocks in CockroachDB) lets read-only transactions execute completely lock-free at a consistent historical timestamp across all shards.
- **Go Deeper:** Spanner still uses 2PL for read-write transactions combined with TrueTime commit-wait for external consistency, while read-only transactions are 100% lock-free.
- **Likely Follow-Up:** What happens if clocks drift between distributed nodes? (CockroachDB retries reads when encountering uncertain timestamps within the clock-skew window; Spanner waits out its bounded clock uncertainty $\epsilon$.)
- **Common Trap:** Thinking distributed timestamp systems don't need clock synchronization or uncertainty bounds.
</details>

<details>
<summary>8. [Advanced] Why is the equivalent serial order of Basic TO always the timestamp order, whereas in 2PL it is the lock-point order?</summary>

- **Concise Answer (2–5 sentences):** In Basic TO, every conflicting pair of operations $(op_i, op_j)$ is only permitted if $TS(T_i) < TS(T_j)$ (if $T_i$ came later in real time with a smaller timestamp, it aborts). Therefore, every edge $T_i \to T_j$ in the precedence graph satisfies $TS(T_i) < TS(T_j)$, forcing the topological sort to match timestamp order. In 2PL, timestamps aren't used; conflicts are ordered by who acquires and releases the lock first (the lock point).
- **Go Deeper:** That means TO's serialization order is *static* (fixed at start), while 2PL's serialization order is *dynamic* (determined at runtime).
- **Likely Follow-Up:** Which is more flexible—static or dynamic serialization order? (Dynamic, because it adapts to actual runtime interleaving rather than forcing aborts when an older transaction runs slowly.)
- **Common Trap:** Thinking TO and 2PL accept the exact same set of schedules.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Given $R\text{-}TS(X) = 12, W\text{-}TS(X) = 8$. What happens when:
(a) $T_1$ ($TS = 10$) issues `Read(X)`?
(b) $T_2$ ($TS = 10$) issues `Write(X)`?
- **Solution:**
  - (a) $TS(T_1)=10 \ge W\text{-}TS(X)=8 \implies$ **Read succeeds!** $R\text{-}TS(X)$ stays $\max(12, 10) = 12$.
  - (b) $TS(T_2)=10 < R\text{-}TS(X)=12 \implies$ **Write aborts!** ($T_2$ restarts with a new timestamp).

**Problem 2:** Given $R\text{-}TS(Y) = 5, W\text{-}TS(Y) = 15$. $T_3$ ($TS = 10$) issues `Write(Y)`. What happens under (a) Basic TO and (b) Thomas Write Rule?
- **Solution:**
  - (a) Basic TO: $TS(T_3)=10 < W\text{-}TS(Y)=15 \implies$ **Abort $T_3$**.
  - (b) Thomas Write Rule: $TS(T_3)=10 \ge R\text{-}TS(Y)=5$ and $10 < W\text{-}TS(Y)=15 \implies$ **Ignore $W_3(Y)$** and let $T_3$ continue!

---

## 14. Further Reading
- Silberschatz, Korth, Sudarshan — *Database System Concepts*, Section 18.4 (Timestamp-Based Protocols) & 18.6 (Multiversion Schemes)

---
**Navigation:** [Previous: Two-Phase Locking Variants](./04-two-phase-locking-variants.md) | [Module Index](./README.md) | [Next: MVCC and Snapshot Isolation](./06-mvcc-and-snapshot-isolation.md)
