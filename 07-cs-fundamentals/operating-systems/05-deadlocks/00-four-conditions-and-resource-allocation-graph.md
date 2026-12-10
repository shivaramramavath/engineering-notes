# Four Conditions & Resource Allocation Graph

> **Summary:** A deadlock is a permanent blocking state where a set of processes each holds resources and waits for resources held by other processes in the set, occurring if and only if all four Coffman conditions hold simultaneously.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Module 04: Synchronisation](../04-synchronisation/README.md) |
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
A **deadlock** is a situation in a concurrent system where two or more processes (or threads) are permanently blocked because each is waiting for a resource currently held by another process in the same group. According to Edward G. Coffman Jr. (1971), a deadlock occurs **only if all four Coffman conditions hold simultaneously**:
1. **Mutual Exclusion:** At least one resource must be held in a non-shareable mode (only one process can use it at a time).
2. **Hold and Wait:** A process holds at least one resource while waiting to acquire additional resources currently held by other processes.
3. **No Preemption:** Resources cannot be forcibly taken away from a process; they can only be released voluntarily after the process finishes its task.
4. **Circular Wait:** A closed chain of processes $\{P_0, P_1, \dots, P_{n-1}\}$ exists such that $P_i$ is waiting for a resource held by $P_{(i+1) \bmod n}$.

A **Resource Allocation Graph (RAG)** is a directed graph $G = (V, E)$ used to model resource ownership and waiting relationships, where $V$ is partitioned into process nodes $P$ and resource type nodes $R$, and edges represent requests ($P_i \to R_j$) and assignments ($R_j \to P_i$).

## 2. Why It Exists
Operating systems multiplex finite hardware and software resources (mutexes, database row locks, tape drives, file descriptors, memory buffers) across concurrent processes. When processes acquire multiple locks dynamically without coordination, cyclic dependencies can form. Formalizing the four Coffman conditions and representing them in a Resource Allocation Graph gives OS designers and engineers a rigorous mathematical framework to prove whether a system is deadlock-free, detect cycles, or design prevention/avoidance protocols.

## 3. Intuition & Analogy
Imagine a four-way traffic intersection where four cars arrive simultaneously from North, East, South, and West, and each car enters the intersection partway:
- **Mutual Exclusion:** Two cars cannot occupy the same square of asphalt at once.
- **Hold and Wait:** Each car occupies its current lane square while waiting for the square ahead of it to clear.
- **No Preemption:** Nobody can pick up a car with a crane and move it out of the way.
- **Circular Wait:** North car waits for West, West waits for South, South waits for East, East waits for North.

If **any one** condition fails (for example, cars could phase through each other, or a tow truck could preempt one car, or cars yielded before entering), the gridlock cannot persist.

## 4. How It Works
In a Resource Allocation Graph (RAG):
- **Process $P_i$** is drawn as a circle.
- **Resource Type $R_j$** is drawn as a rectangle containing dots representing the number of identical instances.
- **Request Edge ($P_i \to R_j$):** $P_i$ has requested an instance of $R_j$ and is waiting for it.
- **Assignment Edge ($R_j \to P_i$):** An instance of $R_j$ has been allocated to $P_i$.

```mermaid
flowchart LR
    P1(("P1")) -->|"Request R2"| R2["R2 (1 instance)"]
    R2 -->|"Assigned to"| P2(("P2"))
    P2 -->|"Request R1"| R1["R1 (1 instance)"]
    R1 -->|"Assigned to"| P1
```

**Cycle Rule in a RAG:**
- If the RAG contains **no cycles**, then **no process is deadlocked**.
- If the RAG contains a **cycle**:
  - If every resource type in the cycle has **only a single instance**, then a cycle is **both necessary and sufficient** for deadlock.
  - If some resource types in the cycle have **multiple instances**, then a cycle is **necessary but NOT sufficient** for deadlock (another process outside the cycle might release an instance of that resource and break the wait).

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Deadlock** | A permanent wait state where every process in a set is waiting for an event that only another process in the set can cause. |
| **Mutual Exclusion** | Resource property allowing at most one process to access the resource at any given time. |
| **Hold and Wait** | Condition where a process retains allocated resources while blocking for additional ones. |
| **No Preemption** | Condition forbidding the OS from forcibly reclaiming an allocated resource from a running/waiting process. |
| **Circular Wait** | Closed cycle of processes where each process waits for a resource held by the next process in the cycle. |
| **Resource Allocation Graph (RAG)** | Directed bipartite graph of processes and resource types with request and assignment edges. |
| **Request Edge** | Directed edge $P_i \to R_j$ indicating $P_i$ is blocked waiting for an instance of $R_j$. |
| **Assignment Edge** | Directed edge $R_j \to P_i$ indicating an instance of $R_j$ is currently held by $P_i$. |

## 6. Worked Example / Numerical
Consider two RAG scenarios:

**Scenario A (Single-Instance Resources — Deadlock):**
- $R_1$ has 1 instance, $R_2$ has 1 instance.
- Edges: $R_1 \to P_1$, $P_1 \to R_2$, $R_2 \to P_2$, $P_2 \to R_1$.
- Cycle: $P_1 \to R_2 \to P_2 \to R_1 \to P_1$.
- Since $R_1$ and $R_2$ each have 1 instance, neither $P_1$ nor $P_2$ can ever proceed. **Result: Deadlock.**

**Scenario B (Multi-Instance Resources — Cycle Without Deadlock):**
- $R_1$ has 2 instances, $R_2$ has 1 instance.
- Assignments: $R_1 \to P_1$, $R_1 \to P_3$, $R_2 \to P_2$.
- Requests: $P_1 \to R_2$, $P_2 \to R_1$.
- Note there is a cycle: $P_1 \to R_2 \to P_2 \to R_1 \to P_1$.
- However, $P_3$ holds the second instance of $R_1$ and has **no outgoing request edges**. $P_3$ will finish, release its instance of $R_1$, allowing $P_2$ to acquire $R_1$, finish, release $R_2$, and unblock $P_1$. **Result: Cycle exists, NO deadlock.**

## 7. Advantages, Disadvantages & Trade-Offs
Modeling with Coffman conditions and RAGs:
- **Advantages:**
  - Provides an exact checklist of 4 conditions; breaking any single condition guarantees freedom from deadlock.
  - RAGs make single-instance deadlock detection straightforward ($O(V + E)$ cycle detection).
- **Disadvantages / Trade-Offs:**
  - In large systems with thousands of locks and dynamic resource creation, maintaining a global RAG introduces lock contention and graph-maintenance overhead.
  - Multi-instance RAGs require graph-reduction or matrix-based algorithms ($O(m \cdot n^2)$) rather than simple DFS cycle detection.

## 8. Comparison Table

| Graph Property | Single-Instance Resources | Multi-Instance Resources |
| :--- | :--- | :--- |
| **No cycle in RAG** | No deadlock | No deadlock |
| **Cycle in RAG** | **Deadlock guaranteed** (necessary & sufficient) | **Possible deadlock** (necessary, not sufficient) |
| **Detection complexity** | $O(V + E)$ via DFS cycle check | $O(m \cdot n^2)$ via matrix reduction / Banker-style check |
| **Wait-For Graph (WFG)** | Directly applicable (collapse resource nodes) | Not sufficient alone without instance counts |

## 9. Real-World Usage
- **Database Engines (PostgreSQL, MySQL InnoDB):** Maintain a **Wait-For Graph** of transactions waiting on row/table locks. When a transaction blocks, the lock manager checks for a cycle in the WFG and aborts one victim transaction to break the deadlock.
- **Linux Kernel (`lockdep`):** The kernel lock validator tracks lock acquisition order graphs at runtime in debug builds to detect potential circular-wait cycles before an actual deadlock ever manifests.
- **Distributed Systems:** Distributed lock managers and microservices can experience distributed deadlocks across RPCs and database transactions, often mitigated via timeouts and lock ordering.

## 10. Common Misconceptions
- **Misconception:** *"If two or three Coffman conditions hold, a deadlock can still happen."*
  - **Correction:** Deadlock requires **all four** Coffman conditions to hold **simultaneously**. If even one condition is falsified, a deadlock is impossible.
- **Misconception:** *"A cycle in a Resource Allocation Graph always means deadlock."*
  - **Correction:** A cycle guarantees deadlock **only** when every resource type in the cycle has a single instance. With multiple instances, a cycle is necessary but not sufficient.
- **Misconception:** *"Deadlock and starvation are the same thing."*
  - **Correction:** In a deadlock, all involved processes are permanently blocked and no progress is made. In starvation, other processes continue making progress while one process is indefinitely bypassed.

## 11. Quick Revision
- Deadlock requires **all four Coffman conditions** simultaneously: **Mutual Exclusion**, **Hold and Wait**, **No Preemption**, **Circular Wait**.
- Removing **any one** of the four conditions prevents deadlock.
- A **Resource Allocation Graph (RAG)** has process nodes ($P$), resource nodes ($R$), request edges ($P \to R$), and assignment edges ($R \to P$).
- No cycle in RAG $\implies$ **no deadlock**.
- Cycle in RAG + **single instance** per resource $\implies$ **deadlock**.
- Cycle in RAG + **multiple instances** $\implies$ **maybe deadlock** (must check if an external process can release a resource).
- **1-Minute Spoken Interview Answer:** *"A deadlock occurs when a group of processes are permanently blocked, each holding a resource and waiting for another resource held by someone else in the group. It requires all four Coffman conditions to hold simultaneously: mutual exclusion, hold and wait, no preemption, and circular wait. We model this using a Resource Allocation Graph of request and assignment edges. If there's no cycle, there's no deadlock. If there is a cycle and every resource in it has only one instance, deadlock is guaranteed; if resources have multiple instances, a cycle is necessary but not sufficient because another process outside the cycle might release an instance and break the wait."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the four Coffman conditions for deadlock?</summary>

- **Concise Answer (2–5 sentences):** The four Coffman conditions are Mutual Exclusion, Hold and Wait, No Preemption, and Circular Wait. Mutual exclusion means a resource can only be used by one process at a time; hold and wait means a process holds resources while waiting for more; no preemption means resources cannot be forcibly reclaimed; and circular wait means a closed chain of processes is waiting on each other. All four must hold simultaneously for a deadlock to occur.
- **Go Deeper:** The first three conditions (Mutual Exclusion, Hold and Wait, No Preemption) establish the environment where blocking can persist, while Circular Wait is the topological event that closes the dependency loop.
- **Likely Follow-Up:** *Which condition is easiest to break in practice?* Breaking Circular Wait via global lock ordering is the most practical in application code.
- **Common Trap:** Saying "any three of the four" or forgetting that **all four** must hold at the same time.
</details>

<details>
<summary>2. [Basic] Explain the difference between a request edge and an assignment edge in a RAG.</summary>

- **Concise Answer (2–5 sentences):** A request edge is a directed edge from a process to a resource ($P_i \to R_j$), meaning $P_i$ has requested an instance of $R_j$ and is currently waiting for it. An assignment edge goes from a resource to a process ($R_j \to P_i$), meaning an instance of $R_j$ is currently allocated to $P_i$. When a request is granted, the request edge is converted into an assignment edge.
- **Go Deeper:** In multi-instance RAGs, assignment edges originate from specific instance dots inside the resource rectangle, while request edges point to the resource rectangle as a whole.
- **Likely Follow-Up:** *What happens to the assignment edge when the process finishes?* It is deleted from the graph.
- **Common Trap:** Reversing the arrow directions ($P \to R$ is request, $R \to P$ is assignment).
</details>

<details>
<summary>3. [Intermediate] Is a cycle in a Resource Allocation Graph always a deadlock? Why or why not?</summary>

- **Concise Answer (2–5 sentences):** No. A cycle guarantees deadlock only if every resource type involved in the cycle has a single instance. If any resource type in the cycle has multiple instances, a process outside the cycle might hold another instance, finish its work, and release it—breaking the wait and resolving the cycle without deadlock.
- **Go Deeper:** Thus, in multi-instance systems, a cycle is a *necessary* condition for deadlock, not a *sufficient* one. You must perform graph reduction (or run a detection algorithm) to confirm whether any process can still complete.
- **Likely Follow-Up:** *What if there is no cycle at all?* Then the system is guaranteed to be deadlock-free, regardless of instance counts.
- **Common Trap:** Stating unconditionally that "a cycle in a RAG means deadlock."
</details>

<details>
<summary>4. [Basic] Can a single-threaded process deadlock with itself?</summary>

- **Concise Answer (2–5 sentences):** Yes, if it attempts to acquire a non-reentrant lock (such as a standard `pthread_mutex_t` without `PTHREAD_MUTEX_RECURSIVE`) that it already holds. The thread holds the mutex and blocks waiting for itself to release it, satisfying all four Coffman conditions with a self-loop ($P_1 \to R_1 \to P_1$).
- **Go Deeper:** This frequently happens when a function holding a lock calls another helper function (or signal handler) that tries to acquire the same lock.
- **Likely Follow-Up:** *How do recursive mutexes avoid this?* They maintain an ownership ID and acquisition counter, allowing the owning thread to re-enter without blocking.
- **Common Trap:** Assuming deadlock requires at least two distinct processes or threads.
</details>

<details>
<summary>5. [Intermediate] How does a Wait-For Graph (WFG) differ from a Resource Allocation Graph?</summary>

- **Concise Answer (2–5 sentences):** A Wait-For Graph is a simplified version of a single-instance RAG obtained by removing all resource nodes and collapsing pairs of edges $P_i \to R_k$ and $R_k \to P_j$ into a single edge $P_i \to P_j$. An edge $P_i \to P_j$ means process $P_i$ is waiting for process $P_j$ to release a resource. A cycle in a WFG is necessary and sufficient for deadlock in single-instance systems.
- **Go Deeper:** WFGs are widely used in database lock managers because row and table locks are single-instance resources, making cycle detection a straightforward $O(V + E)$ DFS.
- **Likely Follow-Up:** *Why can't you use a simple WFG for multi-instance resources?* Because collapsing $R_k$ loses information about other instances of $R_k$ held by non-blocked processes.
- **Common Trap:** Trying to apply WFG cycle detection directly to multi-instance resource pools.
</details>

<details>
<summary>6. [Intermediate] Why is Circular Wait dependent on Hold and Wait?</summary>

- **Concise Answer (2–5 sentences):** Circular wait implies that each process in a cycle is waiting for a resource held by the next process. For that chain to exist, every process in the cycle must simultaneously be holding at least one resource while waiting for another—which is the exact definition of Hold and Wait.
- **Go Deeper:** Because Circular Wait implies Hold and Wait (and No Preemption/Mutual Exclusion are needed to keep the held resource unavailable), breaking *any* of the first three conditions automatically prevents Circular Wait from forming.
- **Likely Follow-Up:** *If Circular Wait implies Hold and Wait, why list four conditions instead of three?* Because each condition represents a distinct, actionable design lever for deadlock prevention (e.g., spooling breaks Mutual Exclusion, atomic all-or-nothing allocation breaks Hold and Wait, lock ordering breaks Circular Wait).
- **Common Trap:** Thinking the four conditions are completely independent mathematically; they are independent *design dimensions* for prevention, though Circular Wait presupposes the other three.
</details>

<details>
<summary>7. [Intermediate] Write a minimal pseudocode snippet that produces a classic two-thread deadlock and explain the Coffman conditions in it.</summary>

- **Concise Answer (2–5 sentences):** Thread A locks `M1` then tries to lock `M2`, while Thread B locks `M2` then tries to lock `M1`. Mutual exclusion holds because `M1` and `M2` are mutexes; hold and wait holds because each thread keeps its first lock while waiting for the second; no preemption holds because mutexes cannot be stolen; and circular wait holds because A waits for B (`M2`) and B waits for A (`M1`).
- **Go Deeper:**
```pseudo
// Thread 1          // Thread 2
lock(M1)             lock(M2)
lock(M2)             lock(M1)
```
If scheduling interleaves `T1: lock(M1)` and `T2: lock(M2)`, both threads block forever.
- **Likely Follow-Up:** *Does this code always deadlock on every run?* No—deadlock is timing-dependent; if Thread 1 acquires and releases both locks before Thread 2 runs, it succeeds.
- **Common Trap:** Claiming the code *always* deadlocks deterministically on every execution.
</details>

<details>
<summary>8. [Advanced] In a system with 3 processes each needing at most 4 instances of a single resource type, what is the minimum number of resource instances needed to guarantee no deadlock?</summary>

- **Concise Answer (2–5 sentences):** Using the pigeonhole principle, the worst-case non-deadlocked state occurs when every process holds one fewer than its maximum need: $3 \times (4 - 1) = 9$ instances. Adding just 1 more instance ($9 + 1 = 10$) guarantees that at least one process can acquire its 4th instance, complete, and release all 4 instances for the others.
- **Go Deeper:** In general, for $n$ processes each needing at most $k$ instances of a resource, the minimum number of instances to guarantee deadlock freedom is $n(k - 1) + 1$.
- **Likely Follow-Up:** *What if the processes have different maximum needs $k_1, k_2, \dots, k_n$?* Then the minimum is $\sum_{i=1}^n (k_i - 1) + 1$.
- **Common Trap:** Answering $3 \times 4 = 12$ (which is unnecessary) or $9$ (which deadlocks if each holds 3 and requests a 4th).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A system has 4 processes ($P_1, P_2, P_3, P_4$) and 3 resource types ($R_1$: 1 instance, $R_2$: 2 instances, $R_3$: 1 instance).
- Assignments: $R_1 \to P_1$, $R_2 \to P_1$, $R_2 \to P_2$, $R_3 \to P_3$.
- Requests: $P_1 \to R_3$, $P_2 \to R_1$, $P_3 \to R_2$.
- $P_4$ holds nothing and requests nothing.
Is the system deadlocked?

<details>
<summary>Solution</summary>

1. Check for cycles:
   - $P_1 \to R_3 \to P_3 \to R_2 \to P_1$ (cycle!)
   - Also $P_1 \to R_3 \to P_3 \to R_2 \to P_2 \to R_1 \to P_1$ (cycle!)
2. Since $R_2$ has **2 instances**, a cycle alone does not prove deadlock—let's check if any process can finish:
   - $P_1$ is waiting for $R_3$ (held by $P_3$, 1 instance). Blocked.
   - $P_2$ is waiting for $R_1$ (held by $P_1$, 1 instance). Blocked.
   - $P_3$ is waiting for $R_2$ (2 instances, both held by $P_1$ and $P_2$, who are both blocked). Blocked.
3. No process in $\{P_1, P_2, P_3\}$ can proceed, and $P_4$ holds no instances of $R_1, R_2, R_3$.
4. **Answer:** Yes, $P_1, P_2, P_3$ are **deadlocked**.

</details>

**Problem 2:** A system has 5 processes, each requiring at most 3 units of resource $R$. What is the minimum number of units of $R$ required to guarantee no deadlock?

<details>
<summary>Solution</summary>

- Worst-case allocation without finishing: each of the 5 processes holds $3 - 1 = 2$ units, totaling $5 \times 2 = 10$ units.
- With 10 units, all 5 processes could hold 2 and wait for a 3rd $\implies$ deadlock.
- Adding 1 more unit gives $10 + 1 = 11$ units, guaranteeing at least one process can get its 3rd unit, finish, and release all 3.
- **Answer:** **11 units**.

</details>

## 14. Further Reading
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Chapter: Deadlocks)
- Arpaci-Dusseau — *Operating Systems: Three Easy Pieces (OSTEP)*, Common Concurrency Problems: https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf
- Linux Kernel `lockdep` Documentation: https://docs.kernel.org/locking/lockdep-design.html

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Deadlock Prevention](./01-prevention.md)
