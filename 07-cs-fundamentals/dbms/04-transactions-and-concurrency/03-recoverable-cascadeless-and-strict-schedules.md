# Recoverable, Cascadeless, and Strict Schedules

> **Summary:** Recoverability defines the hierarchy of schedule rules (Recoverable, Cascadeless, Strict) that prevent committed transactions from depending on aborted ones and eliminate cascading rollbacks.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Schedules and Serialisability](./02-schedules-and-serialisability.md) |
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
While serialisability ensures concurrent correctness among committed transactions, **recoverability** ensures correctness when transactions **abort**. Schedules form a strict inclusion hierarchy:

$$\text{Strict} \subset \text{Cascadeless (ACA)} \subset \text{Recoverable} \subset \text{All Schedules}$$

1. **Recoverable Schedule:** Whenever $T_j$ reads a value written by $T_i$ ($W_i(X) \to R_j(X)$), $T_i$ must **commit before** $T_j$ commits ($C_i < C_j$).
2. **Cascadeless Schedule (ACA — Avoids Cascading Aborts):** $T_j$ can only read a value written by $T_i$ **after** $T_i$ has committed ($C_i < R_j(X)$). (No dirty reads!)
3. **Strict Schedule:** $T_j$ can neither **read** nor **write** an item $X$ modified by $T_i$ until $T_i$ has **committed or aborted** ($C_i/A_i < R_j(X)$ and $C_i/A_i < W_j(X)$).

---

## 2. Why It Exists
If a transaction $T_2$ reads uncommitted data written by $T_1$ and then $T_2$ commits *before* $T_1$ aborts, the DBMS is trapped: $T_2$ is already committed (durable!), yet its result was computed from bogus data that $T_1$ rolled back. Even if $T_2$ hasn't committed yet, aborting $T_1$ forces $T_2$ (and $T_3$, $T_4$...) to abort in a **cascading rollback**. Strict schedules solve both problems and make undo recovery trivial.

---

## 3. Intuition & Analogy
Imagine writing a group report using a shared draft:
- **Unrecoverable:** Alice writes an unverified number in the draft; Bob copies it into the final PDF and emails the client *before* Alice realizes her number was wrong and deletes it. Too late—the client already got the email!
- **Recoverable (but Cascading):** Bob waits to email the client until Alice signs off. If Alice scraps her section, Bob has to scrap his too (cascading rework).
- **Cascadeless:** Bob refuses to even *read* Alice's section until she marks it "Final."
- **Strict:** Nobody can even *read or overwrite* Alice's section until she marks it "Final" or "Discarded."

---

## 4. How It Works
```mermaid
flowchart LR
    subgraph Hierarchy["Schedule Inclusion Hierarchy"]
        All["All Schedules"]
        Rec["Recoverable: Ci before Cj if Tj reads from Ti"]
        ACA["Cascadeless: Ci before Rj(X)"]
        Strict["Strict: Ci/Ai before Rj(X) and Wj(X)"]
    end
    Strict --> ACA --> Rec --> All
```

- **Why Strict is stronger than Cascadeless:**
  Consider $W_1(X), W_2(X), A_1$. No transaction read $X$, so it is trivially **Cascadeless** (and **Recoverable**). However, if $T_1$ aborts and restores the before-image of $X$, it accidentally **overwrites $T_2$'s committed write**! Strict schedules forbid $W_2(X)$ until $T_1$ finishes, preventing this undo hazard.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Recoverable Schedule** | Every transaction commits only after all transactions whose uncommitted writes it read have committed. |
| **Cascading Rollback** | Chain reaction where the abort of one transaction forces multiple dependent transactions to abort. |
| **Cascadeless (ACA) Schedule** | Schedule where transactions only read committed values (eliminates dirty reads and cascading aborts). |
| **Strict Schedule** | Schedule where no transaction can read or overwrite a value written by another until the writer commits or aborts. |
| **Dirty Read** | Reading an uncommitted value written by another active transaction. |
| **Dirty Write** | Overwriting an uncommitted value written by another active transaction. |

---

## 6. Worked Example / Numerical
Classify the following four schedules on item `X`:

1. **$S_1: W_1(X),\; R_2(X),\; C_2,\; A_1$**
   - $T_2$ reads $X$ from $T_1$ and commits ($C_2$) *before* $T_1$ finishes. When $T_1$ aborts ($A_1$), $T_2$ cannot be undone.
   - **Result:** **Unrecoverable** (and therefore not cascadeless, not strict).

2. **$S_2: W_1(X),\; R_2(X),\; C_1,\; C_2$**
   - $T_2$ reads uncommitted $X$ from $T_1$, so it is **NOT Cascadeless** (if $T_1$ aborted instead of committing, $T_2$ would have to cascade-abort).
   - However, $C_1$ happens *before* $C_2$, so it **IS Recoverable**.

3. **$S_3: W_1(X),\; C_1,\; R_2(X),\; C_2$**
   - $T_2$ reads $X$ *after* $C_1$, and $T_2$ does not overwrite uncommitted $X$.
   - **Result:** **Strict** (and therefore Cascadeless and Recoverable).

4. **$S_4: W_1(X),\; W_2(X),\; C_2,\; A_1$**
   - No dirty read occurred ($T_2$ never read $X$), so $S_4$ **IS Cascadeless** and **Recoverable**.
   - However, $W_2(X)$ overwrote $W_1(X)$ before $T_1$ aborted ($A_1$), so $S_4$ is **NOT Strict** (dirty write!).

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Recoverable:** Allows maximum concurrency among the three, but suffers from expensive cascading rollbacks.
- **Cascadeless:** Eliminates cascading aborts, but still allows dirty writes that complicate physical undo recovery.
- **Strict:** Slightly reduces write concurrency (writers block other readers/writers until commit/abort), but eliminates dirty reads, dirty writes, cascading aborts, and makes undo recovery simple (just restore the before-image).

---

## 8. Comparison Table
| Schedule Class | Allows Dirty Reads? | Allows Dirty Writes? | Cascading Aborts Possible? | Undo Recovery Simple? |
| :--- | :---: | :---: | :---: | :---: |
| **Unrecoverable** | Yes | Yes | Yes (and impossible to undo committed tx!) | No |
| **Recoverable** | Yes | Yes | Yes | No |
| **Cascadeless (ACA)** | No | Yes | No | No (dirty writes complicate undo) |
| **Strict** | No | No | No | Yes |

---

## 9. Real-World Usage
- **Strict Two-Phase Locking (Strict 2PL)** automatically produces **Strict** (and conflict-serialisable) schedules by holding all exclusive (`X`) locks until commit or abort.
- **MVCC Engines (PostgreSQL, MySQL InnoDB):** Readers read committed snapshots (avoiding dirty reads -> Cascadeless behavior for reads), while writers still acquire row-level exclusive locks held until commit/abort (preventing dirty writes -> Strict behavior for writes).

---

## 10. Common Misconceptions
1. **"Serialisable implies Recoverable (and vice versa)."**
   *Correction:* They are completely independent! $W_1(X), R_2(X), C_2, A_1$ is *conflict serialisable* ($T_1 \to T_2$) yet *unrecoverable*. Conversely, a strict schedule can still be non-serialisable if read locks are released early (e.g., Read Committed).
2. **"Cascadeless and Strict are the same thing."**
   *Correction:* Cascadeless only forbids reading uncommitted data; Strict forbids both reading *and* writing uncommitted data.

---

## 11. Quick Revision
- Inclusion hierarchy: **Strict $\subset$ Cascadeless $\subset$ Recoverable**.
- **Recoverable:** Writer commits before reader commits ($C_i < C_j$).
- **Cascadeless (ACA):** Writer commits before reader reads ($C_i < R_j(X)$) — prevents cascading aborts.
- **Strict:** Writer commits/aborts before anyone else reads *or* writes ($C_i/A_i < R_j(X), W_j(X)$) — prevents dirty reads and dirty writes.
- Serialisability and recoverability are **orthogonal**; Strict 2PL guarantees both.
- **1-Minute Spoken Interview Answer:** "Recoverability governs how schedules behave when transactions abort. A schedule is Recoverable if a transaction only commits after any transaction whose uncommitted writes it read has committed. It is Cascadeless if transactions only read committed values, which prevents dirty reads and cascading rollbacks. It is Strict if no transaction can read or overwrite an item written by another until the writer commits or aborts. Strict schedules are a subset of Cascadeless, which are a subset of Recoverable, and modern databases enforce Strictness for writes using Strict 2PL or row write locks."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is an unrecoverable schedule, and why must a DBMS never allow one?</summary>

- **Concise Answer (2–5 sentences):** An unrecoverable schedule occurs when transaction $T_2$ reads an uncommitted value written by $T_1$ and commits before $T_1$ commits. If $T_1$ subsequently aborts, $T_2$ has already committed and been made durable based on data that never existed, violating Atomicity and Consistency.
- **Go Deeper:** Because committed transactions cannot be rolled back, an unrecoverable schedule leaves the database in an irreparably corrupted state.
- **Likely Follow-Up:** Give a minimal example of an unrecoverable schedule. ($W_1(X), R_2(X), C_2, A_1$.)
- **Common Trap:** Confusing unrecoverable with cascading rollback—cascading rollback happens when $T_2$ has *not* committed yet.
</details>

<details>
<summary>2. [Basic] What is a cascading rollback, and which schedule class prevents it?</summary>

- **Concise Answer (2–5 sentences):** A cascading rollback occurs when the abort of one transaction forces a chain of other transactions that read its uncommitted writes to also abort. **Cascadeless (ACA)** schedules prevent this by forbidding any transaction from reading data written by another until the writer commits.
- **Go Deeper:** Cascading rollbacks waste massive amounts of CPU/I/O work and can even roll back transactions that were otherwise completely valid.
- **Likely Follow-Up:** Does Read Uncommitted allow cascading rollbacks? (Yes, if a transaction reads dirty data and acts on it, though in practice most engines don't cascade-abort—they just expose dirty data.)
- **Common Trap:** Thinking Recoverable schedules prevent cascading rollbacks—they only prevent *committed* transactions from needing rollback.
</details>

<details>
<summary>3. [Intermediate] Give an example of a schedule that is Cascadeless but NOT Strict.</summary>

- **Concise Answer (2–5 sentences):** $S: W_1(X), W_2(X), C_2, A_1$. Because $T_2$ never reads $X$ from $T_1$, there is no dirty read, so the schedule is trivially Cascadeless and Recoverable. However, $T_2$ overwrote $T_1$'s uncommitted write (a dirty write), violating Strictness.
- **Go Deeper:** If $T_1$ aborts and restores $X$'s original before-image, it will wipe out $T_2$'s committed update!
- **Likely Follow-Up:** How do real databases prevent dirty writes? (By holding exclusive row/tuple write locks until the transaction commits or aborts.)
- **Common Trap:** Claiming Cascadeless schedules have no anomalies on abort.
</details>

<details>
<summary>4. [Intermediate] Are Serialisability and Recoverability dependent on each other?</summary>

- **Concise Answer (2–5 sentences):** No, they are orthogonal properties. A schedule can be conflict serialisable yet unrecoverable (e.g., $W_1(X), R_2(X), C_2, A_1$), and a schedule can be Strict yet non-serialisable (e.g., $R_1(X), W_2(X), C_2, R_1(X), C_1$ under Read Committed).
- **Go Deeper:** A production concurrency control mechanism must guarantee *both* (or the desired isolation level plus strictness for writes).
- **Likely Follow-Up:** Does Strict 2PL guarantee both? (Yes: 2PL guarantees conflict serialisability, and holding X-locks until commit guarantees Strictness.)
- **Common Trap:** Assuming any serialisable schedule is automatically safe on aborts.
</details>

<details>
<summary>5. [Intermediate] Why are Strict schedules so important for physical undo recovery?</summary>

- **Concise Answer (2–5 sentences):** In a Strict schedule, no other transaction can overwrite an item modified by $T_1$ while $T_1$ is still active. Therefore, if $T_1$ aborts, the Recovery Manager can safely undo $T_1$'s changes by simply restoring the before-image of each modified item without clobbering any other transaction's work.
- **Go Deeper:** This property is assumed by ARIES and standard WAL undo algorithms, where physiological/physical undo relies on page/row-level latching and lock-until-commit.
- **Likely Follow-Up:** What happens if $T_1$ aborts in a non-strict schedule? (Undo would have to check whether a later committed transaction overwrote the item, or else it would corrupt committed data.)
- **Common Trap:** Thinking undo logging works cleanly regardless of whether dirty writes are allowed.
</details>

<details>
<summary>6. [Intermediate] Does a schedule with only reads and no writes always belong to Strict?</summary>

- **Concise Answer (2–5 sentences):** Yes. If no transaction writes any item, no transaction can ever read or overwrite an uncommitted write. Therefore, read-only schedules are trivially Strict, Cascadeless, Recoverable, and Conflict Serialisable.
- **Go Deeper:** This is why read-only replicas and snapshot reads are so easy to scale horizontally.
- **Likely Follow-Up:** What if one transaction writes $X$ and another writes $Y$ (disjoint items)? (Also Strict, because conflicts/dependencies only arise on the *same* data item.)
- **Common Trap:** Confusing two transactions reading the same item with a conflict.
</details>

<details>
<summary>7. [Advanced] Why does Rigorous 2PL go even further than Strict 2PL, if Strict 2PL already produces Strict schedules?</summary>

- **Concise Answer (2–5 sentences):** Strict 2PL holds only exclusive (X) locks until commit/abort, which is sufficient to guarantee Strictness and conflict serialisability. Rigorous 2PL holds *both* shared (S) and exclusive (X) locks until commit/abort, which additionally ensures that the serialization order matches the exact **commit order** of transactions.
- **Go Deeper:** Commit-order serializability is critical in distributed databases and replicated logs where commit order must agree with serialization order.
- **Likely Follow-Up:** Which one do most textbook/practical lock-based engines implement? (Rigorous 2PL for `SERIALIZABLE` locking, because releasing S-locks early isn't worth the complexity.)
- **Common Trap:** Thinking Strict 2PL holds S-locks until commit (that's Rigorous 2PL).
</details>

<details>
<summary>8. [Advanced] Under PostgreSQL Read Committed (MVCC), are schedules Strict?</summary>

- **Concise Answer (2–5 sentences):** For **writes**, yes—PostgreSQL acquires row-level exclusive locks held until commit/abort, so dirty writes cannot occur. For **reads**, readers never see uncommitted writes (avoiding dirty reads and cascading aborts), so it behaves like a Cascadeless/Strict schedule with respect to uncommitted data, even though Read Committed is *not* serialisable.
- **Go Deeper:** This illustrates again that Strictness (preventing dirty reads/writes) is separate from Serializability (preventing non-repeatable reads and write skew).
- **Likely Follow-Up:** Does MVCC ever allow dirty reads? (No—readers only see versions committed before their snapshot.)
- **Common Trap:** Conflating Strictness (no dirty reads/writes) with Serializability.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Classify $S: R_1(A), W_1(A), R_2(A), W_2(A), C_1, C_2$ as Recoverable, Cascadeless, Strict, or Unrecoverable.
- **Solution:** $T_2$ reads $A$ from $T_1$ before $C_1$ -> **Not Cascadeless**, **Not Strict**. Since $C_1 < C_2$, it **IS Recoverable**.

**Problem 2:** Classify $S: W_1(A), C_1, R_2(A), W_2(A), C_2$.
- **Solution:** $T_2$ reads and writes $A$ only after $C_1$ -> **Strict** (and therefore Cascadeless and Recoverable).

---

## 14. Further Reading
- Silberschatz, Korth, Sudarshan — *Database System Concepts*, Section 17.4 (Recoverability)
- Ramakrishnan & Gehrke — *Database Management Systems*, Section 16.3 (Aborts and Cascading Rollbacks)

---
**Navigation:** [Previous: Schedules and Serialisability](./02-schedules-and-serialisability.md) | [Module Index](./README.md) | [Next: Two-Phase Locking Variants](./04-two-phase-locking-variants.md)
