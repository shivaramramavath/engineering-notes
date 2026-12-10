# Deadlock Prevention

> **Summary:** Deadlock prevention eliminates the possibility of deadlock at design time by ensuring that at least one of the four Coffman conditions can never hold.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Four Conditions & RAG](./00-four-conditions-and-resource-allocation-graph.md) |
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
**Deadlock prevention** is a family of static design protocols that make deadlock structurally impossible by **invalidating at least one of the four Coffman conditions**:
1. **Mutual Exclusion** (make resources shareable or virtualized),
2. **Hold and Wait** (acquire all resources atomically or release held ones before requesting more),
3. **No Preemption** (allow the OS or protocol to reclaim resources from waiting processes), or
4. **Circular Wait** (impose a strict total ordering on all resource acquisitions).

## 2. Why It Exists
Because deadlock requires **all four** Coffman conditions simultaneously, guaranteeing that even a single condition is never satisfied completely removes the risk of deadlock without needing runtime cycle detection or Banker's-style future-need declarations. This is essential in high-reliability kernels, embedded systems, and multi-threaded application code where runtime deadlocks would freeze critical services.

## 3. Intuition & Analogy
Imagine two chefs who both need a **knife** and a **cutting board** to prepare a dish:
- **Break Mutual Exclusion:** Give every chef their own virtual/read-only copy of the recipe book (no contention).
- **Break Hold and Wait:** A chef is only allowed to pick up the knife and board *together* in one atomic grab; if both aren't free, they pick up neither.
- **Break No Preemption:** If Chef A holds the knife and sees the board is busy, Chef A must immediately put the knife back down and try again later.
- **Break Circular Wait:** Number every kitchen tool (`#1 = Board`, `#2 = Knife`) and enforce the rule: *"Always pick up lower-numbered tools before higher-numbered tools."* Now no two chefs can ever grab them in opposite orders.

## 4. How It Works

```mermaid
flowchart TD
    D["Deadlock Prevention"] --> C1["1. Break Mutual Exclusion<br/>(Spooling / Read-only / Lock-free)"]
    D --> C2["2. Break Hold & Wait<br/>(All-or-nothing / Release before request)"]
    D --> C3["3. Break No Preemption<br/>(Preempt on failed request / Rollback)"]
    D --> C4["4. Break Circular Wait<br/>(Global Lock Ordering: L1 < L2 < ... < Ln)"]
```

1. **Eliminating Mutual Exclusion:**
   - Use shareable resources (e.g., read-only files) or **spooling** (e.g., a print spooler writes jobs to disk instead of locking the physical printer).
   - *Limitation:* Many resources (mutexes, write locks) are intrinsically non-shareable.
2. **Eliminating Hold and Wait:**
   - **Protocol A:** Request and be allocated *all* required resources before execution begins.
   - **Protocol B:** A process may request new resources only when it holds **none** (it must release all currently held resources first).
   - *Limitation:* Low resource utilization (holding resources long before using them) and potential **starvation**.
3. **Eliminating No Preemption:**
   - If a process holding some resources requests another resource that cannot be immediately allocated, **all** its currently held resources are implicitly released (preempted). It restarts only when it can regain both old and new resources.
   - *Limitation:* Only practical for resources whose state can be easily saved and restored (CPU registers, memory pages, database transactions)—not mutexes protecting half-mutated data structures unless rolled back.
4. **Eliminating Circular Wait (Most Practical):**
   - Assign a unique integer $F(R_i)$ to every resource type $R_i$.
   - Enforce that a process can only request resource $R_j$ if $F(R_j) > F(R_i)$ for every resource $R_i$ it currently holds (or equivalently, acquire in strictly increasing order).
   - **Proof by Contradiction:** Suppose a cycle $P_0 \to R_1 \to P_1 \to \dots \to R_k \to P_0$ exists. Then $F(R_0) < F(R_1) < \dots < F(R_k) < F(R_0)$, which is impossible.

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Deadlock Prevention** | Static policy that structurally prevents deadlock by violating at least one Coffman condition. |
| **Lock Ordering (Resource Hierarchy)** | Assigning a strict total order to locks and requiring all threads to acquire them in ascending order. |
| **Two-Phase Locking / All-or-Nothing** | Acquiring all needed locks up front before doing work (breaks Hold and Wait). |
| **Try-Lock with Backoff** | Using non-blocking `trylock()` and releasing held locks on failure (breaks No Preemption / Hold and Wait). |
| **Spooling** | Buffering jobs on disk so processes do not hold exclusive physical devices directly. |

## 6. Worked Example / Numerical
Suppose a banking application transfers money between two accounts `A` and `B`, where each account has a mutex (`A.lock`, `B.lock`).

- **Unsafe Code (Deadlock Possible):**
  - Thread 1: `transfer(acc1, acc2, 100)` locks `acc1`, then `acc2`.
  - Thread 2: `transfer(acc2, acc1, 50)` locks `acc2`, then `acc1`.
  - If Thread 1 holds `acc1` and Thread 2 holds `acc2`, **Circular Wait** occurs.

- **Deadlock Prevention via Lock Ordering (Address / ID Ordering):**
```pseudo
function transfer(from, to, amount):
    if from.id == to.id:
        return
    first  = (from.id < to.id) ? from : to
    second = (from.id < to.id) ? to   : from

    lock(first.mutex)
    lock(second.mutex)
    from.balance -= amount
    to.balance   += amount
    unlock(second.mutex)
    unlock(first.mutex)
```
Suppose `acc1.id = 101` and `acc2.id = 205`:
- Thread 1 (`101 -> 205`) locks `101` then `205`.
- Thread 2 (`205 -> 101`) **also** locks `101` then `205`.
- Both threads contend on `acc1` first; whoever wins acquires `acc2` without contention. A cycle is mathematically impossible.

## 7. Advantages, Disadvantages & Trade-Offs

| Condition Broken | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Mutual Exclusion** | Zero blocking for shared/read-only access | Impossible for intrinsically exclusive state (write locks, mutexes) |
| **Hold and Wait** | Simple rule; no runtime cycle checks | Poor resource utilization; starvation of processes needing many resources |
| **No Preemption** | Works naturally for CPU/memory/DB txns | Complex rollback for partial state; risk of livelock if threads repeatedly retry |
| **Circular Wait** | High concurrency, low overhead, widely used | Requires global lock hierarchy; hard when locks are acquired dynamically |

## 8. Comparison Table

| Strategy | When Applied | Needs Future Max Needs? | Resource Utilization | Main Risk |
| :--- | :--- | :--- | :--- | :--- |
| **Prevention (Break Coffman)** | Design / compile time | No | Low–Medium (unless lock ordering) | Starvation, livelock, reduced concurrency |
| **Avoidance (Banker's)** | Every allocation request | Yes (`Max` matrix) | Medium–High | Overhead of safety check; static max assumption |
| **Detection & Recovery** | Periodically / on wait | No | High | Cost of rollback / aborting victim process |

## 9. Real-World Usage
- **Linux Kernel VFS (`inode` locking):** When renaming or moving files across directories, the Linux kernel acquires directory `i_rwsem` locks in a strict hierarchy (e.g., ancestor before descendant, or pointer-address order for unrelated directories) to prevent circular wait.
- **C++17 `std::scoped_lock(m1, m2)`:** Uses a deadlock-avoidance/prevention algorithm (typically try-lock with backoff and lock-order resolution) to acquire multiple mutexes safely without circular wait.
- **PostgreSQL / Distributed Transactions:** Databases generally do *not* use static prevention for arbitrary user SQL row locks (because users lock rows in any order); instead they rely on **detection & recovery** (Wait-For Graph + victim abort) or timeouts.

## 10. Common Misconceptions
- **Misconception:** *"Deadlock prevention and deadlock avoidance are the same thing."*
  - **Correction:** **Prevention** statically eliminates one of the 4 Coffman conditions at design time so deadlock can never arise. **Avoidance** dynamically inspects each resource request at runtime (using future knowledge like `Max` needs) to ensure the system stays in a safe state.
- **Misconception:** *"Breaking No Preemption with `trylock` + release is always better than lock ordering."*
  - **Correction:** If two threads repeatedly acquire Lock A, fail `trylock(B)`, release A, and retry in lockstep, they can enter a **livelock** unless randomized exponential backoff is used.

## 11. Quick Revision
- Deadlock prevention = statically breaking **at least one** of the 4 Coffman conditions.
- Breaking **Mutual Exclusion** (spooling, lock-free/read-only) is only possible for shareable/virtualizable resources.
- Breaking **Hold and Wait** (acquire all at once, or release all before requesting) reduces utilization and risks starvation.
- Breaking **No Preemption** (preempt/rollback on failure) works for CPU/memory/transactions, but risks livelock with naive `trylock` loops.
- Breaking **Circular Wait** via **strict lock ordering** ($F(R_i) < F(R_j)$) is the #1 practical technique in systems programming.
- **1-Minute Spoken Interview Answer:** *"Deadlock prevention guarantees deadlock cannot occur by statically violating at least one of the four Coffman conditions. Breaking mutual exclusion only works for shareable or spoolable resources; breaking hold-and-wait by acquiring all resources upfront hurts utilization and can cause starvation; and breaking no-preemption requires rollback, which risks livelock unless backed off. In practice, breaking circular wait via a strict global lock ordering—requiring all threads to acquire locks in ascending ID or address order—is the most effective and widely used prevention technique."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the core difference between deadlock prevention and deadlock avoidance?</summary>

- **Concise Answer (2–5 sentences):** Deadlock prevention enforces static design rules that make at least one of the four Coffman conditions impossible, regardless of runtime state. Deadlock avoidance allows all four conditions to exist in principle, but dynamically checks every resource request at runtime (using advance knowledge of maximum needs) to ensure the system never enters an unsafe state.
- **Go Deeper:** Prevention requires no runtime matrix checks, whereas avoidance (e.g., Banker's Algorithm) requires knowing each process's maximum resource claims up front.
- **Likely Follow-Up:** *Which one gives higher resource utilization?* Avoidance generally gives higher utilization than coarse prevention (like all-or-nothing Hold & Wait), though lock ordering also gives high utilization.
- **Common Trap:** Using the two terms interchangeably.
</details>

<details>
<summary>2. [Basic] Why is breaking Circular Wait the most popular deadlock prevention strategy?</summary>

- **Concise Answer (2–5 sentences):** Breaking circular wait via a strict global lock ordering is lightweight, requires no rollback mechanism, does not force processes to hold all resources from the start, and has zero runtime graph-checking overhead. As long as every thread acquires locks in ascending order of a unique key (like lock ID or memory address), a cycle cannot form.
- **Go Deeper:** It preserves high concurrency because threads only hold the locks they actually need at any moment.
- **Likely Follow-Up:** *When does lock ordering become difficult?* When locks are discovered dynamically (e.g., traversing a linked list or graph where you don't know the next node's ID until you lock the current node).
- **Common Trap:** Saying lock ordering breaks "Hold and Wait"—it breaks **Circular Wait** (threads still hold one lock while waiting for the next).
</details>

<details>
<summary>3. [Intermediate] Prove why strict lock ordering prevents deadlock.</summary>

- **Concise Answer (2–5 sentences):** Assign each resource $R$ a unique integer $F(R)$ and require that a thread holding $R_i$ can only request $R_j$ if $F(R_j) > F(R_i)$. Suppose for contradiction that a circular wait exists: $P_0$ holds $R_0$ and waits for $R_1$, $P_1$ holds $R_1$ and waits for $R_2$, ..., and $P_{k}$ holds $R_k$ and waits for $R_0$. Then $F(R_0) < F(R_1) < \dots < F(R_k) < F(R_0)$, which is a mathematical contradiction.
- **Go Deeper:** If a thread needs a lower-numbered lock $R_{\text{low}}$ while holding $R_{\text{high}}$, it must release $R_{\text{high}}$ first, acquire $R_{\text{low}}$, and then re-acquire $R_{\text{high}}$.
- **Likely Follow-Up:** *What if two instances of the same resource type have the same rank?* Then you must order individual lock instances (e.g., by memory address or object ID), not just resource types.
- **Common Trap:** Ordering by resource *type* instead of individual *lock instance* (e.g., two `Account` locks both have type `Account`, so you must order by `account.id`).
</details>

<details>
<summary>4. [Intermediate] How can you break Hold and Wait, and what are the downsides?</summary>

- **Concise Answer (2–5 sentences):** You can break Hold and Wait either by requiring a process to request and receive all its resources atomically before starting, or by forcing a process to release all currently held resources before requesting any new ones. The downsides are low resource utilization (resources sit idle while held early) and starvation (a process needing many popular resources may wait indefinitely).
- **Go Deeper:** In addition, many programs cannot predict all resources they will need before execution begins (e.g., user-driven database queries).
- **Likely Follow-Up:** *What happens if a thread releases all its locks before requesting a new one?* Any invariants protected by the released locks may change before it re-acquires them, requiring careful re-validation.
- **Common Trap:** Forgetting starvation as a major drawback of all-or-nothing allocation.
</details>

<details>
<summary>5. [Intermediate] How does `trylock` with backoff prevent deadlock, and which Coffman condition does it break?</summary>

- **Concise Answer (2–5 sentences):** When a thread holds Lock A and calls non-blocking `trylock(B)`, if `B` is busy it immediately releases `A`, waits briefly, and retries. This breaks the **No Preemption** condition (and Hold and Wait, since it refuses to block while holding `A`). Randomized exponential backoff is essential to avoid livelock.
- **Go Deeper:** C++'s `std::lock` and `std::scoped_lock` use a smart `try_lock` cycle that rotates which lock is acquired first when contention occurs.
- **Likely Follow-Up:** *What happens if two threads use `trylock` without randomized backoff?* They can repeatedly grab A/B, fail B/A, release, and collide again forever—a **livelock**.
- **Common Trap:** Claiming `trylock` loops are completely free of progress hazards (they trade deadlock for potential livelock).
</details>

<details>
<summary>6. [Basic] Give an example of breaking Mutual Exclusion in an OS.</summary>

- **Concise Answer (2–5 sentences):** Printer spooling breaks mutual exclusion on the physical printer: instead of processes locking the printer directly for minutes, they write print jobs to a spool directory on disk, and a single daemon feeds the printer sequentially. Similarly, read-only files and immutable data structures allow concurrent access without mutual exclusion.
- **Go Deeper:** Even with spooling, the spooler daemon itself still accesses the printer exclusively, but user processes no longer deadlock waiting on it (unless disk space itself is exhausted).
- **Likely Follow-Up:** *Why can't we break mutual exclusion for all resources?* Because mutable shared state (like a bank balance or kernel process table) requires mutual exclusion to preserve data consistency.
- **Common Trap:** Saying "just remove all locks"—removing locks on mutable data causes race conditions and corruption.
</details>

<details>
<summary>7. [Advanced] How does hand-over-hand (crabbing) locking relate to deadlock prevention?</summary>

- **Concise Answer (2–5 sentences):** In hand-over-hand locking on a linked list or B-tree, a thread locks node $i$, locks node $i+1$, and then unlocks node $i$ before moving to $i+2$. Because traversal always moves in one direction (e.g., head-to-tail or root-to-leaf), it enforces a strict topological order on locks, thereby preventing Circular Wait.
- **Go Deeper:** Notice that hand-over-hand locking *does* use Hold and Wait (holding $i$ while waiting for $i+1$), yet it is deadlock-free because the directed acyclic structure of the list/tree guarantees a strict lock order.
- **Likely Follow-Up:** *What if one thread traverses head-to-tail and another traverses tail-to-head?* Then circular wait becomes possible and deadlock can occur!
- **Common Trap:** Assuming Hold and Wait alone causes deadlock even when traversal is strictly unidirectional.
</details>

<details>
<summary>8. [Intermediate] If a system uses deadlock prevention by requiring processes to acquire all locks atomically under a single global `meta_lock`, what is the performance impact?</summary>

- **Concise Answer (2–5 sentences):** While acquiring a single global `meta_lock` before grabbing multiple locks prevents circular wait and hold-and-wait deadlocks, it serializes lock acquisition across the entire system. Under high concurrency, that global `meta_lock` becomes a severe scalability bottleneck.
- **Go Deeper:** This is why fine-grained lock ordering (sorting by resource ID/address without a global meta-lock) is preferred on multicore systems.
- **Likely Follow-Up:** *Is a global lock ever used in real OSes?* Yes—historically, Linux used the Big Kernel Lock (BKL) for simplicity before migrating to fine-grained locking for multicore scaling.
- **Common Trap:** Ignoring contention/scalability when proposing a global lock as a "simple fix."
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Three processes $P_1, P_2, P_3$ use three locks $L_1, L_2, L_3$ with ranks $F(L_1)=1, F(L_2)=2, F(L_3)=3$.
- $P_1$ executes: `lock(L1); lock(L3); ...`
- $P_2$ executes: `lock(L2); lock(L3); ...`
- $P_3$ executes: `lock(L3); lock(L1); ...`
Which process violates the deadlock-prevention protocol, and how do you fix it?

<details>
<summary>Solution</summary>

- $P_1$: $1 \to 3$ (valid, $1 < 3$).
- $P_2$: $2 \to 3$ (valid, $2 < 3$).
- $P_3$: $3 \to 1$ (**violates** strict ascending order because $F(L_1) = 1 < F(L_3) = 3$).
- **Fix:** Rewrite $P_3$ to acquire `lock(L1)` before `lock(L3)` (and unlock in reverse order `L3`, then `L1`).

</details>

**Problem 2:** A developer proposes preventing deadlock by having every thread acquire locks using `while (!trylock(B)) { unlock(A); lock(A); }`. Identify the flaw in this proposal.

<details>
<summary>Solution</summary>

- Although it avoids deadlock by releasing `A` when `B` is unavailable, there is **no backoff or yield** between releasing `A` and re-acquiring `A`.
- Two threads can spin at 100% CPU in a tight loop (**livelock**), repeatedly releasing and re-acquiring their first locks without making progress.
- **Fix:** Add randomized exponential backoff (or acquire locks in a fixed global order).

</details>

## 14. Further Reading
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Section: Deadlock Prevention)
- Arpaci-Dusseau — *Operating Systems: Three Easy Pieces (OSTEP)*, Common Concurrency Problems: https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf
- C++ Reference — `std::scoped_lock`: https://en.cppreference.com/w/cpp/thread/scoped_lock

---
**Navigation:** [Previous: Four Conditions & RAG](./00-four-conditions-and-resource-allocation-graph.md) | [Module Index](./README.md) | [Next: Avoidance & Banker's Algorithm](./02-avoidance-and-bankers-algorithm.md)
