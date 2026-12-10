# Deadlock Detection & Recovery

> **Summary:** Deadlock detection allows deadlocks to occur and periodically scans resource-wait graphs or allocation matrices to identify deadlocked processes, then recovers by terminating victims or preempting resources.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Avoidance & Banker's Algorithm](./02-avoidance-and-bankers-algorithm.md) |
| **Interview Importance** | Editorial judgement: Common |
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
If an OS does not use deadlock prevention or avoidance, deadlocks can occur. **Deadlock detection and recovery** consists of two mechanisms:
1. **Detection:** An algorithm that examines the current allocation and waiting state of the system to determine whether a deadlock exists and which processes are involved.
2. **Recovery:** A mechanism that breaks the deadlock either by **process termination** (aborting all or one victim at a time) or **resource preemption** (forcibly taking resources from a victim and rolling it back).

## 2. Why It Exists
Many real-world systems—especially relational databases—cannot restrict users to static lock orders or require `Max` lock declarations upfront. Allowing unrestricted locking maximizes concurrency in the common case (when deadlocks are rare) while relying on detection and recovery to resolve the occasional deadlock cleanly.

## 3. Intuition & Analogy
Imagine a city with no traffic lights at minor intersections (prevention) and no reservation system for roads (avoidance):
- Most of the time, cars flow freely without waiting.
- Occasionally, four cars lock up an intersection. A **traffic camera (detector)** spots the gridlock, and a **tow truck (recovery)** pulls one car out of the intersection so the remaining three can drive away.

## 4. How It Works

```mermaid
flowchart LR
    D["Trigger Detection<br/>(Periodic or on wait)"] --> T{"Resource Type?"}
    T -- "Single-instance" --> WFG["Build Wait-For Graph<br/>Run O(V+E) DFS Cycle Check"]
    T -- "Multi-instance" --> MAT["Run O(m·n²) Matrix Check<br/>(Work + Request <= Work)"]
    WFG --> CYC{"Deadlock Found?"}
    MAT --> CYC
    CYC -- "No" --> OK["Continue Normal Execution"]
    CYC -- "Yes" --> REC["Recover:<br/>1. Abort all / Abort victim<br/>2. Preempt & Rollback"]
```

**1. Single-Instance Detection (Wait-For Graph):**
- Collapse resource nodes in the RAG: an edge $P_i \to P_j$ means $P_i$ is waiting for a resource held by $P_j$.
- Periodically run DFS to find cycles in $O(V + E)$ (or $O(n^2)$ adjacency matrix). Any cycle = deadlock.

**2. Multi-Instance Detection ($O(m \cdot n^2)$):**
- Uses `Available[m]`, `Allocation[n][m]`, and **`Request[n][m]`** (the *actual current* requests, NOT worst-case `Need`).
- Initialize `Work = Available`. Mark `Finish[i] = true` if `Allocation[i] == 0` (holds nothing, so cannot be part of a deadlock); otherwise `false`.
- Find an $i$ with `Finish[i] == false` and `Request[i] <= Work`. Set `Work += Allocation[i]`, `Finish[i] = true`, and repeat.
- When no more such $i$ exist, every process with `Finish[i] == false` is **deadlocked**.

**3. Recovery Strategies:**
- **Process Termination:**
  - *Abort all deadlocked processes:* Fast, but throws away all partial work.
  - *Abort one process at a time* until the cycle breaks: Minimizes lost work, but requires re-running the detection algorithm after each abort.
- **Resource Preemption:**
  - Select a victim, **rollback** its state to a safe checkpoint (or restart it), and ensure **starvation avoidance** (e.g., include the number of rollbacks in the victim-selection cost so the same process isn't always chosen).

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Wait-For Graph (WFG)** | Directed graph of processes where $P_i \to P_j$ means $P_i$ waits for $P_j$. |
| **Request Matrix** | `Request[i][j]` records the *actual current* pending request of $P_i$ for $R_j$ (unlike `Need` in Banker's). |
| **Victim Selection** | Choosing which deadlocked process to abort or preempt based on priority, CPU time used, resources held, and rollback count. |
| **Checkpoint & Rollback** | Saving process/transaction state periodically so a preempted process can rewind instead of restarting from scratch. |
| **Ostrich Algorithm** | Ignoring deadlocks altogether because they are rare and detection/prevention costs outweigh occasional manual reboots (used by many desktop OSes for user-space app hangs). |

## 6. Worked Example / Numerical
Consider 5 processes ($P_0 \dots P_4$) and 3 resource types ($A, B, C$) with `Available = [0, 0, 0]`:

| Process | Allocation `(A B C)` | Request `(A B C)` |
| :---: | :---: | :---: |
| $P_0$ | `0 1 0` | `0 0 0` |
| $P_1$ | `2 0 0` | `2 0 2` |
| $P_2$ | `3 0 3` | `0 0 0` |
| $P_3$ | `2 1 1` | `1 0 0` |
| $P_4$ | `0 0 2` | `0 0 2` |

**Detection Trace:**
1. Initial `Work = [0, 0, 0]`, `Finish = [F, F, F, F, F]` (all hold $\ge 1$ resource).
2. $P_0$: `Request = [0, 0, 0] <= [0, 0, 0]` $\implies$ `Work = [0, 0, 0] + [0, 1, 0] = [0, 1, 0]`, `Finish[0] = T`.
3. $P_2$: `Request = [0, 0, 0] <= [0, 1, 0]` $\implies$ `Work = [0, 1, 0] + [3, 0, 3] = [3, 1, 3]`, `Finish[2] = T`.
4. $P_1$: `Request = [2, 0, 2] <= [3, 1, 3]` $\implies$ `Work = [3, 1, 3] + [2, 0, 0] = [5, 1, 3]`, `Finish[1] = T`.
5. $P_3$: `Request = [1, 0, 0] <= [5, 1, 3]` $\implies$ `Work = [5, 1, 3] + [2, 1, 1] = [7, 2, 4]`, `Finish[3] = T`.
6. $P_4$: `Request = [0, 0, 2] <= [7, 2, 4]` $\implies$ `Work = [7, 2, 4] + [0, 0, 2] = [7, 2, 6]`, `Finish[4] = T`.
- **Result:** All `Finish[i] = T` $\implies$ **No deadlock.**

**Now suppose $P_2$ makes one additional request for `C` (`Request[2] = [0, 0, 1]`):**
1. `Work = [0, 0, 0]`.
2. $P_0$ finishes $\implies$ `Work = [0, 1, 0]`.
3. Now remaining requests are:
   - $P_1$: `[2, 0, 2]`, $P_2$: `[0, 0, 1]`, $P_3$: `[1, 0, 0]`, $P_4$: `[0, 0, 2]`.
   - None of these are $\le [0, 1, 0]$!
- **Result:** `Finish = [T, F, F, F, F]`. Processes **$\{P_1, P_2, P_3, P_4\}$ are deadlocked**.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Zero upfront restrictions (`Max` not needed, arbitrary lock order allowed).
  - Full concurrency when deadlocks do not occur.
- **Disadvantages / Trade-Offs:**
  - Detection frequency trade-off: running detection on *every* block is expensive, while running it *infrequently* lets deadlocked processes hold resources idle for longer.
  - Recovery can lose work (process abort) or cause starvation if the same victim is repeatedly picked.

## 8. Comparison Table

| Dimension | Banker's (Avoidance) | Detection Algorithm (Multi-Instance) |
| :--- | :--- | :--- |
| **Input demand matrix** | `Need` (worst-case future remaining) | `Request` (actual current blocking request) |
| **Goal** | Prevent entering an unsafe state | Identify processes *currently* in deadlock |
| **When run** | Before granting every request | Periodically or when a process blocks |
| **If check fails** | Request denied; process waits | Deadlock exists; trigger **recovery** |

## 9. Real-World Usage
- **PostgreSQL:** Uses a Wait-For Graph deadlock detector that triggers after a process waits for `deadlock_timeout` (default `1s`), avoiding overhead for short transient lock waits while catching real deadlocks quickly.
- **MySQL (InnoDB):** Automatically detects lock cycles in its Wait-For Graph immediately upon lock wait (or via timeout) and rolls back the transaction with the smallest undo log / fewest modified rows.
- **Windows / Linux / macOS:** Use the **Ostrich approach** for general user-space deadlocks (the kernel doesn't kill your deadlocked threads automatically; the user kills the hung process or a watchdog timer fires).

## 10. Common Misconceptions
- **Misconception:** *"Detection algorithms use the `Max` matrix just like Banker's Algorithm."*
  - **Correction:** Detection knows nothing about future `Max` claims; it only uses the actual current `Request` matrix.
- **Misconception:** *"The Ostrich algorithm means the OS has a bug."*
  - **Correction:** It is an intentional engineering trade-off: if deadlocks occur once a year and prevention/detection costs 10% CPU continuously, ignoring them and letting users/watchdogs restart hung tasks is often optimal.

## 11. Quick Revision
- **Single-instance detection:** Wait-For Graph (WFG) + $O(V + E)$ cycle check.
- **Multi-instance detection:** $O(m \cdot n^2)$ matrix reduction using `Available`, `Allocation`, and current `Request`.
- **Detection frequency:** On every request (high overhead), periodically (e.g., every $k$ seconds), or when CPU utilization drops / wait time exceeds a threshold (`deadlock_timeout`).
- **Recovery options:** Abort all, abort one-by-one, or preempt & rollback (must guard against victim starvation).
- **1-Minute Spoken Interview Answer:** *"Deadlock detection and recovery lets deadlocks happen and resolves them afterward, which is how databases like PostgreSQL and MySQL work. For single-instance locks, the system builds a Wait-For Graph and checks for cycles in O(V + E). For multi-instance resources, it runs an O(m·n²) matrix reduction using current Request rather than worst-case Need; any process that can't be marked finished is deadlocked. Recovery either aborts victim processes—all at once or one-by-one—or preempts resources and rolls back a victim, using metrics like work done and rollback count to avoid starving the same victim repeatedly."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How does deadlock detection differ between single-instance and multi-instance resource systems?</summary>

- **Concise Answer (2–5 sentences):** In single-instance systems, deadlock detection builds a Wait-For Graph (WFG) and checks for any cycle using DFS in $O(V + E)$ time, because a cycle is both necessary and sufficient for deadlock. In multi-instance systems, a cycle is not sufficient, so the OS runs an $O(m \cdot n^2)$ reduction algorithm using `Available`, `Allocation`, and `Request` matrices to see which processes cannot finish.
- **Go Deeper:** In the multi-instance algorithm, processes with zero `Allocation` are immediately marked `Finish = true` because they cannot be holding resources needed by others.
- **Likely Follow-Up:** *What does the `Request` matrix represent?* Only the resources each process is *currently* blocked waiting for—not future potential needs.
- **Common Trap:** Using WFG cycle detection for multi-instance resource pools.
</details>

<details>
<summary>2. [Basic] What are the main ways an OS or database recovers from a detected deadlock?</summary>

- **Concise Answer (2–5 sentences):** There are two primary approaches: **process termination** (aborting all deadlocked processes or aborting one victim at a time until the cycle breaks) and **resource preemption** (forcibly taking resources from a victim and rolling it back to a safe state). Databases almost always choose transaction rollback/abort because transactions already maintain undo logs.
- **Go Deeper:** Aborting one process at a time is more surgical than aborting all, but requires re-running the deadlock detector after each termination.
- **Likely Follow-Up:** *How do you choose the victim?* Pick the lowest-cost victim: lowest priority, least CPU time/work done so far, fewest resources held, or fewest times rolled back previously.
- **Common Trap:** Thinking you can just steal a mutex from a thread without rolling back its partially modified data (that corrupts invariants).
</details>

<details>
<summary>3. [Intermediate] How does PostgreSQL optimize deadlock detection so it doesn't hurt normal lock performance?</summary>

- **Concise Answer (2–5 sentences):** PostgreSQL does not run Wait-For Graph cycle detection immediately every time a transaction blocks on a lock. Instead, it waits for `deadlock_timeout` (default 1 second) first; if the lock is released before 1 second, zero graph-traversal overhead is paid. Only if the wait exceeds `deadlock_timeout` does it wake up and run the cycle detector.
- **Go Deeper:** Most lock waits in OLTP databases last microseconds or milliseconds, so delaying detection by 1 second eliminates >99% of detection overhead while still catching real deadlocks promptly.
- **Likely Follow-Up:** *What happens if PostgreSQL finds a cycle?* It aborts the transaction that triggered the check (or a chosen victim) and returns a `deadlock detected` error so the application can retry.
- **Common Trap:** Assuming databases run global cycle detection on every single row-lock acquisition.
</details>

<details>
<summary>4. [Intermediate] How do you prevent starvation during deadlock recovery via resource preemption?</summary>

- **Concise Answer (2–5 sentences):** If victim selection only considers "least work done" or "lowest priority," the same process might be repeatedly chosen, rolled back, and starved forever. To prevent this, the victim-selection cost function must include the **number of times a process has already been rolled back** (or its age), ensuring it eventually becomes too "expensive" to preempt again.
- **Go Deeper:** This is analogous to **aging** in CPU scheduling.
- **Likely Follow-Up:** *What is the main difficulty of rollback in general OS processes vs. databases?* General OS processes don't have automatic undo logs for arbitrary memory writes or I/O, so rolling back to a checkpoint is much harder than restarting the whole process.
- **Common Trap:** Ignoring starvation when designing a victim-selection policy.
</details>

<details>
<summary>5. [Basic] What is the Ostrich Algorithm, and when is it reasonable?</summary>

- **Concise Answer (2–5 sentences):** The Ostrich Algorithm means ignoring the deadlock problem entirely—sticking one's head in the sand—because deadlocks are rare and the runtime cost of prevention, avoidance, or detection is higher than the cost of an occasional manual restart. It is reasonable in general-purpose desktop OSes where kernel-level deadlocks are prevented by design, while user-space deadlocks only affect individual applications.
- **Go Deeper:** Unix/Linux and Windows do not detect deadlocks among user-space `pthread_mutex` locks; they leave correct lock ordering to the application developer.
- **Likely Follow-Up:** *When is the Ostrich Algorithm NOT acceptable?* In safety-critical systems (avionics, medical devices) or multi-tenant databases where hung transactions stall the whole system.
- **Common Trap:** Treating the Ostrich Algorithm as "ignorance" rather than an explicit cost-benefit engineering trade-off.
</details>

<details>
<summary>6. [Intermediate] Compare `Need` in Banker's Algorithm with `Request` in Deadlock Detection.</summary>

- **Concise Answer (2–5 sentences):** `Need` in Banker's Algorithm represents the *worst-case future* resources a process might still ask for (`Max - Allocation`), whereas `Request` in Deadlock Detection represents only the resources a process is *currently* asking for right now. Consequently, Banker's tests for *possible future* deadlock (unsafe states), while Detection tests for *actual present* deadlock.
- **Go Deeper:** Both algorithms share the same $O(m \cdot n^2)$ greedy reduction structure, which is why they look nearly identical on paper.
- **Likely Follow-Up:** *Can `Request` ever be larger than `Need`?* If the system also tracks `Max`, no; in pure detection systems, `Max` isn't even tracked.
- **Common Trap:** Confusing the two matrices when solving numerical problems.
</details>

<details>
<summary>7. [Advanced] Why are timeouts alone an imperfect deadlock detection mechanism in distributed systems?</summary>

- **Concise Answer (2–5 sentences):** Timeouts cannot distinguish between a true deadlock, a slow network link, or a heavily loaded node (false positives). Setting the timeout too short aborts healthy slow requests and wastes work; setting it too long leaves deadlocked locks held for a long time, degrading throughput.
- **Go Deeper:** Despite false positives, timeouts (paired with idempotent retries and jitter) are widely used in distributed systems because maintaining a globally consistent Wait-For Graph across network partitions is complex and brittle.
- **Likely Follow-Up:** *What happens if two services both time out and retry simultaneously?* They can cause retry storms or livelock unless exponential backoff with jitter is used.
- **Common Trap:** Claiming timeouts "detect deadlocks accurately"—they only bound wait time heuristically.
</details>

<details>
<summary>8. [Intermediate] When should an OS invoke its deadlock detection algorithm?</summary>

- **Concise Answer (2–5 sentences):** There are three common triggers: (1) on every failed allocation (immediate detection, highest overhead), (2) periodically on a timer (e.g., every few seconds), or (3) when CPU utilization drops below a threshold or a wait exceeds a timeout (like PostgreSQL's `deadlock_timeout`).
- **Go Deeper:** Choosing the trigger balances detection latency (how long resources stay wasted in a deadlock) against CPU overhead.
- **Likely Follow-Up:** *If you run detection periodically, can you tell which process caused the deadlock?* Not directly—multiple cycles may have formed since the last check, so you can only identify the deadlocked set, not the exact triggering edge.
- **Common Trap:** Assuming detection must run continuously in a tight loop.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Consider 4 processes ($P_0 \dots P_3$) and 2 resource types ($A, B$) with `Available = [0, 1]`:
- $P_0$: Alloc `[1, 0]`, Request `[0, 1]`
- $P_1$: Alloc `[0, 1]`, Request `[1, 0]`
- $P_2$: Alloc `[1, 0]`, Request `[0, 0]`
- $P_3$: Alloc `[0, 0]`, Request `[1, 1]`
Which processes (if any) are deadlocked?

<details>
<summary>Solution</summary>

1. `Work = [0, 1]`. Note $P_3$ holds `[0, 0]` so `Finish[3] = true` initially (cannot be part of a cycle holding resources, though it is currently blocked waiting for `[1, 1]`). Let's trace standard reduction:
2. $P_0$: `Request = [0, 1] <= [0, 1]` $\implies$ `Finish[0] = true`, `Work = [0, 1] + [1, 0] = [1, 1]`.
3. $P_1$: `Request = [1, 0] <= [1, 1]` $\implies$ `Finish[1] = true`, `Work = [1, 1] + [0, 1] = [1, 2]`.
4. $P_2$: `Request = [0, 0] <= [1, 2]` $\implies$ `Finish[2] = true`, `Work = [1, 2] + [1, 0] = [2, 2]`.
5. $P_3$: `Request = [1, 1] <= [2, 2]` $\implies$ `Finish[3] = true`.
- **Answer:** **No deadlock.** All processes can complete.

</details>

**Problem 2:** In the Wait-For Graph with edges $P_1 \to P_2$, $P_2 \to P_3$, $P_3 \to P_1$, and $P_4 \to P_2$, which processes are deadlocked, and what is the minimum number of processes to abort to break the deadlock?

<details>
<summary>Solution</summary>

- Cycle: $P_1 \to P_2 \to P_3 \to P_1$.
- $P_4$ is blocked waiting on $P_2$, which is in the cycle, so $P_4$ is also stuck until the cycle is broken (though $P_4$ is not part of the cycle itself).
- Aborting **1 process** from the cycle ($P_1$, $P_2$, or $P_3$) breaks the cycle and allows the others (including $P_4$) to proceed.

</details>

## 14. Further Reading
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Section: Deadlock Detection & Recovery from Deadlock)
- PostgreSQL Documentation — Explicit Locking & Deadlocks: https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS
- MySQL InnoDB Reference — Deadlock Detection: https://dev.mysql.com/doc/refman/8.0/en/innodb-deadlock-detection.html

---
**Navigation:** [Previous: Avoidance & Banker's Algorithm](./02-avoidance-and-bankers-algorithm.md) | [Module Index](./README.md) | [Next: Livelock vs. Starvation vs. Deadlock](./04-livelock-vs-starvation-vs-deadlock.md)
