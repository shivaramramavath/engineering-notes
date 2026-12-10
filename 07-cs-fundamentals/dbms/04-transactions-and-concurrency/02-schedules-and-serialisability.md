# Schedules and Serialisability

> **Summary:** A schedule is an execution ordering of interleaved operations from concurrent transactions, and serialisability defines when that interleaving is guaranteed to be equivalent to some serial execution.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Transaction States](./01-transaction-states.md) |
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
A **schedule** $S$ is a chronological sequence of operations (reads $R_i(X)$, writes $W_i(X)$, commits $C_i$, aborts $A_i$) from a set of concurrent transactions $T_1, T_2, \dots, T_n$ that preserves the internal order of operations within each individual transaction.

- **Serial Schedule:** Transactions execute completely one after another with zero interleaving ($T_1$ finishes, then $T_2$ starts). Always correct, but low throughput.
- **Serializable Schedule:** A concurrent (interleaved) schedule whose final database state and read values are equivalent to *some* serial schedule.
- **Conflict Serialisability:** A schedule $S$ is conflict serialisable if it can be transformed into a serial schedule by swapping adjacent **non-conflicting** operations. Tested in $O(V + E)$ via a **Precedence (Serialization) Graph**.
- **View Serialisability:** A strictly broader class where $S$ is view-equivalent to a serial schedule (same initial reads, same reads-from relationships, and same final writes). Testing general view serialisability is **NP-complete**.

---

## 2. Why It Exists
Running transactions strictly one at a time (serial execution) wastes CPU and I/O: while $T_1$ waits for a disk page or network round-trip, the CPU sits idle. Interleaving operations from $T_1$ and $T_2$ boosts throughput, but arbitrary interleaving causes data corruption. Serialisability gives us the exact mathematical criterion for **safe concurrency**.

---

## 3. Intuition & Analogy
Imagine two chefs ($T_1$ and $T_2$) sharing a kitchen:
- **Serial:** Chef 1 cooks an entire 3-course meal before Chef 2 even enters the kitchen. Safe, but slow.
- **Conflict-Serializable Interleaving:** Chef 1 chops onions while Chef 2 boils pasta. Because onions and pasta don't touch the same ingredients/pots (no conflicts), swapping their steps produces the exact same dishes as if Chef 1 finished first.
- **Non-Serializable:** Chef 1 seasons the soup, Chef 2 tastes it, Chef 1 adds salt again, Chef 2 swaps the pot—the final result matches neither Chef 1 first nor Chef 2 first.

---

## 4. How It Works
Two operations from *different* transactions $T_i$ and $T_j$ ($i \neq j$) **conflict** if they access the **same data item $X$** and **at least one is a write**:
1. **Read-Write (RW):** $R_i(X)$ followed by $W_j(X)$
2. **Write-Read (WR):** $W_i(X)$ followed by $R_j(X)$
3. **Write-Write (WW):** $W_i(X)$ followed by $W_j(X)$
*(Read-Read $R_i(X), R_j(X)$ NEVER conflicts!)*

### Precedence Graph Algorithm (Conflict Serialisability Test)
1. Create a node for each transaction $T_i$ in schedule $S$.
2. For every conflicting pair $(op_i, op_j)$ where $op_i$ precedes $op_j$ in $S$ on the same item $X$, add a directed edge $T_i \to T_j$.
3. **Rule:** $S$ is **conflict serialisable** if and only if the precedence graph is **acyclic (a DAG)**.
4. Any topological sort of the DAG gives an equivalent serial schedule!

```mermaid
flowchart LR
    T1["T1"] -->|"W1(A) before R2(A)"| T2["T2"]
    T2 -->|"W2(B) before W3(B)"| T3["T3"]
    T1 -->|"R1(C) before W3(C)"| T3
```
*(Acyclic graph above -> Conflict serialisable! Topological order: $T_1 \to T_2 \to T_3$.)*

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Schedule** | Ordered sequence of operations from concurrent transactions preserving each transaction's internal order. |
| **Serial Schedule** | Schedule with no interleaving; each transaction runs to completion before the next begins. |
| **Conflicting Operations** | Two operations from different transactions on the same data item where at least one is a write (RW, WR, WW). |
| **Conflict Equivalent** | Two schedules over the same transactions that order every pair of conflicting operations identically. |
| **Conflict Serialisable** | Schedule conflict-equivalent to at least one serial schedule (acyclic precedence graph). |
| **View Serialisable** | Schedule view-equivalent to a serial schedule (same initial reads, read-froms, final writes). |
| **Blind Write** | A write $W_i(X)$ performed by $T_i$ without $T_i$ having previously read $X$. |
| **Precedence Graph** | Directed graph with transactions as nodes and edges $T_i \to T_j$ for every conflict where $T_i$ precedes $T_j$. |

---

## 6. Worked Example / Numerical

### Example A: Conflict Serialisable Schedule
Consider schedule $S_1$:
$$S_1: R_1(A),\; W_1(A),\; R_2(A),\; W_2(A),\; R_1(B),\; W_1(B),\; R_2(B),\; W_2(B)$$

**Step 1: Identify conflicts on `A`:**
- $R_1(A)$ before $W_2(A) \implies T_1 \to T_2$
- $W_1(A)$ before $R_2(A) \implies T_1 \to T_2$
- $W_1(A)$ before $W_2(A) \implies T_1 \to T_2$

**Step 2: Identify conflicts on `B`:**
- $R_1(B)$ before $W_2(B) \implies T_1 \to T_2$
- $W_1(B)$ before $R_2(B) \implies T_1 \to T_2$
- $W_1(B)$ before $W_2(B) \implies T_1 \to T_2$

**Step 3: Precedence Graph:**
Only edge is $T_1 \to T_2$. **No cycles!**
Therefore, $S_1$ is **conflict serialisable**, equivalent to the serial schedule $T_1 \to T_2$.

---

### Example B: Non-Conflict-Serialisable (Cycle)
Consider schedule $S_2$:
$$S_2: R_1(A),\; R_2(A),\; W_1(A),\; W_2(A)$$

**Step 1: Identify conflicts on `A`:**
- $R_1(A)$ before $W_2(A) \implies T_1 \to T_2$
- $R_2(A)$ before $W_1(A) \implies T_2 \to T_1$
- $W_1(A)$ before $W_2(A) \implies T_1 \to T_2$

**Step 2: Precedence Graph:**
Edges: $T_1 \to T_2$ **and** $T_2 \to T_1$ -> **Cycle!**
Therefore, $S_2$ is **NOT conflict serialisable** (classic Lost Update!).

---

### Example C: View Serialisable but NOT Conflict Serialisable (Blind Write!)
Consider schedule $S_3$ (Thomas Write / blind write pattern):
$$S_3: R_1(A),\; W_2(A),\; W_1(A),\; W_3(A)$$

1. **Conflict test:**
   - $R_1(A)$ before $W_2(A) \implies T_1 \to T_2$
   - $W_2(A)$ before $W_1(A) \implies T_2 \to T_1$
   - Cycle $T_1 \leftrightarrow T_2 \implies$ **NOT conflict serialisable**.
2. **View test against serial schedule $T_1 \to T_2 \to T_3$:**
   - **Initial read:** $R_1(A)$ reads initial value of $A$ in both $S_3$ and $T_1 \to T_2 \to T_3$.
   - **Reads-from:** No other reads exist in either schedule.
   - **Final write:** $W_3(A)$ is the final write to $A$ in both $S_3$ and $T_1 \to T_2 \to T_3$.
   - All three view-equivalence conditions hold! Thus $S_3$ **IS view serialisable** (made possible by the blind writes $W_2(A)$ and $W_3(A)$).

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Conflict Serialisability:** Fast $O(V+E)$ check, easy to enforce with protocols like 2PL, but slightly conservative (rejects valid schedules with blind writes).
- **View Serialisability:** Accepts more concurrent schedules when blind writes exist, but testing it is **NP-complete**, so no practical DBMS uses general view-serialisability testing at runtime.

---

## 8. Comparison Table
| Property | Conflict Serialisability | View Serialisability |
| :--- | :--- | :--- |
| **Test Complexity** | Polynomial $O(V + E)$ via Precedence Graph | **NP-complete** |
| **Relationship** | Strict subset of View Serialisable | Superset of Conflict Serialisable |
| **When do they differ?** | Never, unless **blind writes** exist | Accepts extra schedules with blind writes |
| **Practical DBMS Use** | Basis of Strict 2PL & concurrency protocols | Theoretical benchmark (except Thomas Write Rule) |

---

## 9. Real-World Usage
- Real DBMSs do **not** run a precedence graph check on every operation; instead, they use protocols like **Strict 2PL** (which guarantees conflict serialisability) or **Serializable Snapshot Isolation (SSI)** in PostgreSQL (which tracks `rw`-antidependency cycles in a lightweight dependency graph at commit time).
- **Strict 2PL** always produces conflict-serialisable schedules ordered by each transaction's lock-point.

---

## 10. Common Misconceptions
1. **"Two reads on the same item $R_1(X), R_2(X)$ create a conflict edge."**
   *Correction:* Reads commute! $R_1(X)$ and $R_2(X)$ never conflict and never add an edge to the precedence graph.
2. **"If a schedule is NOT conflict serialisable, it can never be serialisable."**
   *Correction:* It could still be **view serialisable** if it contains blind writes (writes without prior reads).
3. **"Every serial schedule produces the exact same database state."**
   *Correction:* $T_1 \to T_2$ and $T_2 \to T_1$ are both serial, but they may produce *different* final states—and *both* are considered valid serial outcomes.

---

## 11. Quick Revision
- A **schedule** interleaves operations while preserving each transaction's internal step order.
- **Conflicting pairs:** RW, WR, WW on the **same data item** by **different transactions**. RR never conflicts.
- **Conflict Serialisable** $\iff$ Precedence Graph has **no cycles** ($O(V+E)$).
- **Equivalent serial order** = any topological sort of the acyclic precedence graph.
- **View Serialisable** = same initial reads, same reads-from, same final writes (NP-complete to test).
- Every conflict-serialisable schedule is view-serialisable; the converse holds **only if there are no blind writes**.
- **1-Minute Spoken Interview Answer:** "A schedule is an interleaved execution order of operations from concurrent transactions. A schedule is serialisable if its outcome is equivalent to some serial execution. In practice we use conflict serialisability: two operations from different transactions conflict if they access the same item and at least one is a write (RW, WR, or WW). We build a precedence graph with transactions as nodes and directed edges for each conflict order; the schedule is conflict serialisable if and only if the graph is acyclic, and any topological sort gives an equivalent serial order. View serialisability is slightly broader because of blind writes, but testing it is NP-complete."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the three types of conflicts between two operations?</summary>

- **Concise Answer (2–5 sentences):** Two operations from different transactions conflict if they access the same data item and at least one is a write: Read-Write (RW), Write-Read (WR), and Write-Write (WW). Read-Read (RR) operations never conflict because reads do not modify state.
- **Go Deeper:** In locking protocols, these correspond to shared (S) vs exclusive (X) lock compatibility: S+S is compatible, whereas S+X, X+S, and X+X conflict.
- **Likely Follow-Up:** Do two writes to *different* rows conflict? (No, conflicts are per data item.)
- **Common Trap:** Including Read-Read as a conflict.
</details>

<details>
<summary>2. [Basic] How do you test if a schedule is conflict serialisable?</summary>

- **Concise Answer (2–5 sentences):** Construct a precedence (serialization) graph where each transaction is a vertex. For every conflicting pair (RW, WR, WW) on the same item where $T_i$'s operation precedes $T_j$'s operation, draw a directed edge $T_i \to T_j$. The schedule is conflict serialisable if and only if this graph has no cycles.
- **Go Deeper:** Checking for cycles via Kahn's algorithm or DFS takes $O(V + E)$ time, and topological sorting yields the equivalent serial order(s).
- **Likely Follow-Up:** What if the graph has multiple valid topological sorts? (Then the schedule is conflict-equivalent to multiple different serial schedules, all of which are valid.)
- **Common Trap:** Adding an edge in the wrong direction—the edge always points from the *earlier* operation to the *later* operation.
</details>

<details>
<summary>3. [Intermediate] What is the difference between Conflict Serialisability and View Serialisability?</summary>

- **Concise Answer (2–5 sentences):** Conflict serialisability requires every pair of conflicting operations to be ordered the same way as in a serial schedule, which is testable in polynomial time via a precedence graph. View serialisability only requires the same initial reads, reads-from relationships, and final writes, making it strictly more permissive when blind writes exist—but testing it is NP-complete.
- **Go Deeper:** Without blind writes, every view-serialisable schedule is also conflict-serialisable.
- **Likely Follow-Up:** What is a blind write? (A write $W_i(X)$ by a transaction that never read $X$ first.)
- **Common Trap:** Claiming they are identical or that view serialisability is easier to check.
</details>

<details>
<summary>4. [Intermediate] If a schedule has $n$ transactions with $k_1, k_2, \dots, k_n$ operations each, how many serial schedules exist vs total schedules?</summary>

- **Concise Answer (2–5 sentences):** There are $n!$ possible serial schedules (one for each permutation of the $n$ transactions). The total number of valid interleaved schedules is $\frac{(k_1 + k_2 + \dots + k_n)!}{k_1! \, k_2! \, \dots \, k_n!}$, because operations within each transaction must maintain their relative order.
- **Go Deeper:** For 3 transactions of 3 operations each, there are $3! = 6$ serial schedules, but $\frac{9!}{3!3!3!} = 1,680$ total interleaved schedules.
- **Likely Follow-Up:** Why aren't all 1,680 schedules valid? (Many violate serialisability and cause anomalies like lost updates.)
- **Common Trap:** Forgetting to divide by $k_i!$ when counting interleaved schedules.
</details>

<details>
<summary>5. [Intermediate] Does a DBMS actually build a precedence graph for every query?</summary>

- **Concise Answer (2–5 sentences):** No, building and checking a global precedence graph on every read/write operation would be too expensive and would require aborting transactions after the fact. Instead, DBMSs use **proactive** protocols like Strict 2PL (which prevents cycles from ever forming) or lightweight **Serializable Snapshot Isolation (SSI)** (which tracks `rw`-antidependencies in PostgreSQL).
- **Go Deeper:** Strict 2PL guarantees that the serialization order matches the order in which transactions reach their lock points (or commit).
- **Likely Follow-Up:** Why does PostgreSQL SSI only need to track `rw`-antidependencies? (Because Snapshot Isolation already prevents `ww` and `wr` cycles; any serialization cycle under SI must contain at least two adjacent `rw`-antidependency edges.)
- **Common Trap:** Saying Strict 2PL runs cycle detection on a precedence graph.
</details>

<details>
<summary>6. [Intermediate] Given $S: R_1(X), W_2(X), W_1(X)$, is $S$ conflict serialisable? Is it view serialisable?</summary>

- **Concise Answer (2–5 sentences):** It is **not** conflict serialisable because $R_1(X) \to W_2(X)$ gives $T_1 \to T_2$, while $W_2(X) \to W_1(X)$ gives $T_2 \to T_1$ (a cycle). It is also **not** view serialisable because in $T_1 \to T_2$ the final write is $W_2(X)$ (not $W_1(X)$), and in $T_2 \to T_1$, $R_1(X)$ would read from $W_2(X)$ instead of the initial value.
- **Go Deeper:** Only if a third transaction $T_3$ performed a final blind write $W_3(X)$ after $W_1(X)$ would it become view serialisable (to $T_1 \to T_2 \to T_3$).
- **Likely Follow-Up:** What anomaly does $R_1(X), W_2(X), W_1(X)$ represent? (A Lost Update if $T_1$ overwrites $T_2$'s write.)
- **Common Trap:** Seeing a blind write $W_2(X)$ and jumping to "it's view serialisable" without checking all three view conditions.
</details>

<details>
<summary>7. [Advanced] Why does Strict 2PL guarantee conflict serialisability, and what is the equivalent serial order?</summary>

- **Concise Answer (2–5 sentences):** Under Strict 2PL, every transaction holds all its exclusive locks until commit/abort, and cannot acquire any lock after releasing one. Therefore, if $T_i$ conflicts with $T_j$ and precedes it ($T_i \to T_j$), $T_i$ must release its conflicting lock (at commit) before $T_j$ acquires it—so $T_i$'s commit time strictly precedes $T_j$'s commit time. Thus, the precedence graph is always acyclic and ordered by commit timestamps.
- **Go Deeper:** Even Basic 2PL guarantees conflict serialisability ordered by each transaction's **lock point** (the moment it acquires its last lock).
- **Likely Follow-Up:** If Basic 2PL already guarantees conflict serialisability, why do DBMSs use Strict 2PL? (Because Basic 2PL can produce unrecoverable schedules and cascading aborts!)
- **Common Trap:** Thinking Basic 2PL prevents cascading aborts.
</details>

<details>
<summary>8. [Advanced] Can a schedule be serialisable if it reads uncommitted data from a transaction that later aborts?</summary>

- **Concise Answer (2–5 sentences):** No—serialisability theory (conflict/view) is typically defined over committed transactions, and in practice a schedule where $T_2$ reads uncommitted data from $T_1$ and commits before $T_1$ aborts is **unrecoverable**. That is why serialisability and recoverability are orthogonal axes: you need both!
- **Go Deeper:** A schedule can be conflict serialisable (e.g., $W_1(X), R_2(X), C_2, A_1$) and still violate recoverability.
- **Likely Follow-Up:** How do we fix $W_1(X), R_2(X), C_2, A_1$? (Delay $C_2$ until after $C_1$—or better, use Strict 2PL so $R_2(X)$ can't happen until $T_1$ commits/aborts.)
- **Common Trap:** Assuming "serialisable" automatically implies "recoverable."
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Test whether $S: R_1(X), R_2(Y), W_1(Y), R_3(X), W_2(X), W_3(Y)$ is conflict serialisable. If yes, give the equivalent serial order.
- **Solution:**
  - On $X$: $R_1(X) \to W_2(X)$ ($T_1 \to T_2$), $R_3(X) \to W_2(X)$ ($T_3 \to T_2$).
  - On $Y$: $R_2(Y) \to W_1(Y)$ ($T_2 \to T_1$), $R_2(Y) \to W_3(Y)$ ($T_2 \to T_3$), $W_1(Y) \to W_3(Y)$ ($T_1 \to T_3$).
  - Edges: $T_1 \to T_2$ and $T_2 \to T_1$ -> **Cycle!**
  - **Answer:** **NOT conflict serialisable.**

**Problem 2:** Test whether $S': R_1(X), R_2(Z), R_1(Z), R_3(X), R_3(Y), W_1(X), W_3(Y), R_2(Y), W_2(Z), W_2(Y)$ is conflict serialisable.
- **Solution:**
  - On $X$: $R_1(X) \to W_1(X)$ (same tx), $R_3(X) \to W_1(X)$ ($T_3 \to T_1$).
  - On $Y$: $R_3(Y) \to R_2(Y)$ (no conflict), $R_3(Y) \to W_2(Y)$ ($T_3 \to T_2$), $W_3(Y) \to R_2(Y)$ ($T_3 \to T_2$), $W_3(Y) \to W_2(Y)$ ($T_3 \to T_2$).
  - On $Z$: $R_2(Z) \to W_2(Z)$ (same tx), $R_1(Z) \to W_2(Z)$ ($T_1 \to T_2$).
  - Edges: $T_3 \to T_1$, $T_1 \to T_2$, $T_3 \to T_2$.
  - **Answer:** **Acyclic -> Conflict serialisable!** Equivalent serial order: $T_3 \to T_1 \to T_2$.

---

## 14. Further Reading
- Silberschatz, Korth, Sudarshan — *Database System Concepts*, Section 17.5–17.7 (Serializability)
- Ramakrishnan & Gehrke — *Database Management Systems*, Chapter 16 (Concurrency Control)
- [PostgreSQL Documentation: Serializable Snapshot Isolation](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-SERIALIZABLE)

---
**Navigation:** [Previous: Transaction States](./01-transaction-states.md) | [Module Index](./README.md) | [Next: Recoverable, Cascadeless, and Strict Schedules](./03-recoverable-cascadeless-and-strict-schedules.md)
