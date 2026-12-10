# Deadlock Avoidance & Banker's Algorithm

> **Summary:** Deadlock avoidance dynamically evaluates every resource request at runtime using prior knowledge of maximum process needs, granting requests only if the resulting state remains safe—most famously via Dijkstra's Banker's Algorithm.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Deadlock Prevention](./01-prevention.md) |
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
**Deadlock avoidance** is a runtime strategy where the OS requires advance information about the **maximum resources** each process may ever request. Before granting any resource request, the OS runs a safety check to verify that the system will remain in a **safe state**—meaning there exists at least one **safe sequence** $\langle P_{i_1}, P_{i_2}, \dots, P_{i_n} \rangle$ in which every process can obtain its remaining maximum need, complete, and release its resources.

**Banker's Algorithm** (Edsger Dijkstra, 1965) is the classic multi-instance deadlock avoidance algorithm using four data structures for $n$ processes and $m$ resource types:
- `Available[m]`: currently free instances of each resource type.
- `Max[n][m]`: maximum demand of each process.
- `Allocation[n][m]`: resources currently allocated to each process.
- `Need[n][m] = Max[n][m] - Allocation[n][m]`: remaining resources each process may still request.

## 2. Why It Exists
Static deadlock prevention (like acquiring all resources upfront) wastes resources and limits concurrency. Deadlock avoidance allows processes to hold and request resources dynamically while still **guaranteeing** zero deadlocks—provided processes declare their maximum claims in advance.

## 3. Intuition & Analogy
Think of a small-town **banker** with $\$10,000$ in cash and three borrowers, each with a credit limit of $\$6,000$:
- Even though total credit limits ($\$18,000$) exceed the bank's cash ($\$10,000$), the banker knows not everyone will hit their max simultaneously.
- Suppose A has borrowed $\$2,000$, B has $\$2,000$, and C has $\$2,000$, leaving $\$4,000$ in the vault.
- Can the banker lend A another $\$2,000$? No! If A, B, and C all have $\$2k$–$\$4k$ and only $\$2k$ remains in the vault, *nobody* can reach their $\$6k$ limit if they all demand it at once (**unsafe state**).
- If the banker keeps enough cash to satisfy at least one borrower's maximum remaining need, that borrower can finish, repay the loan, and fund the next borrower (**safe state**).

## 4. How It Works

```mermaid
flowchart TD
    R["Process Pi submits Request_i"] --> C1{"Request_i <= Need_i?"}
    C1 -- "No" --> ERR["Error: Exceeded max claim"]
    C1 -- "Yes" --> C2{"Request_i <= Available?"}
    C2 -- "No" --> WAIT["Pi must wait"]
    C2 -- "Yes" --> SIM["Pretend to allocate:<br/>Available -= Request_i<br/>Allocation_i += Request_i<br/>Need_i -= Request_i"]
    SIM --> SAFE{"Run Safety Algorithm:<br/>Safe sequence exists?"}
    SAFE -- "Yes" --> GRANT["Commit allocation to Pi"]
    SAFE -- "No" --> ROLL["Rollback simulation;<br/>Pi must wait"]
```

**Safety Algorithm ($O(m \cdot n^2)$):**
1. Initialize `Work = Available` and `Finish[i] = false` for all $i \in \{0, \dots, n-1\}$.
2. Find an index $i$ such that `Finish[i] == false` **and** `Need[i] <= Work` (element-wise).
3. If found: `Work = Work + Allocation[i]`, `Finish[i] = true`, append $P_i$ to `SafeSequence`, and repeat Step 2.
4. If no such $i$ exists:
   - If `Finish[i] == true` for all $i$, the state is **SAFE**.
   - Otherwise, the state is **UNSAFE** (deadlock is *possible*, though not guaranteed unless processes actually request their max).

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Safe State** | A state with at least one execution order (safe sequence) allowing all processes to finish even if each requests its maximum remaining need. |
| **Unsafe State** | A state with no guaranteed safe sequence; deadlock *may* occur if processes request their maximum needs. |
| **Safe Sequence** | An ordering $\langle P_{i_1}, \dots, P_{i_n} \rangle$ where each $P_{i_k}$'s `Need` can be satisfied by `Available` plus resources held by all earlier processes $P_{i_1}, \dots, P_{i_{k-1}}$. |
| **Need Matrix** | `Need[i][j] = Max[i][j] - Allocation[i][j]`, representing the remaining worst-case demand. |
| **Resource-Request Algorithm** | Checks `Request <= Need` and `Request <= Available`, tentatively allocates, and runs the Safety Algorithm. |

## 6. Worked Example / Numerical
*(Verified via `E:\Learning\cs-scratch\verify_os_numericals.py`)*

Consider 5 processes ($P_0 \dots P_4$) and 3 resource types ($A, B, C$) with `Available = [3, 3, 2]`:

| Process | Allocation `(A B C)` | Max `(A B C)` | Need = Max − Alloc `(A B C)` |
| :---: | :---: | :---: | :---: |
| $P_0$ | `0 1 0` | `7 5 3` | **`7 4 3`** |
| $P_1$ | `2 0 0` | `3 2 2` | **`1 2 2`** |
| $P_2$ | `3 0 2` | `9 0 2` | **`6 0 0`** |
| $P_3$ | `2 1 1` | `2 2 2` | **`0 1 1`** |
| $P_4$ | `0 0 2` | `4 3 3` | **`4 3 1`** |

**Part 1: Is the initial state safe?**
1. `Work = [3, 3, 2]`.
   - $P_0$: Need `[7, 4, 3] <= [3, 3, 2]`? No.
   - $P_1$: Need `[1, 2, 2] <= [3, 3, 2]`? **Yes!** Execute $P_1$: `Work = [3, 3, 2] + [2, 0, 0] = [5, 3, 2]`.
2. $P_2$: Need `[6, 0, 0] <= [5, 3, 2]`? No.
   - $P_3$: Need `[0, 1, 1] <= [5, 3, 2]`? **Yes!** Execute $P_3$: `Work = [5, 3, 2] + [2, 1, 1] = [7, 4, 3]`.
3. $P_0$: Need `[7, 4, 3] <= [7, 4, 3]`? **Yes!** Execute $P_0$: `Work = [7, 4, 3] + [0, 1, 0] = [7, 5, 3]`.
4. $P_2$: Need `[6, 0, 0] <= [7, 5, 3]`? **Yes!** Execute $P_2$: `Work = [7, 5, 3] + [3, 0, 2] = [10, 5, 5]`.
5. $P_4$: Need `[4, 3, 1] <= [10, 5, 5]`? **Yes!** Execute $P_4$: `Work = [10, 5, 5] + [0, 0, 2] = [10, 5, 7]`.

**Result:** All `Finish[i] = true`. Safe sequence: **$\langle P_1, P_3, P_0, P_2, P_4 \rangle$**. The system is **SAFE**.

**Part 2: $P_1$ requests `(1, 0, 2)` — Can it be granted?**
1. Check `Request <= Need[1]`: `[1, 0, 2] <= [1, 2, 2]` (True).
2. Check `Request <= Available`: `[1, 0, 2] <= [3, 3, 2]` (True).
3. Tentative state: `Available = [2, 3, 0]`, `Allocation[1] = [3, 0, 2]`, `Need[1] = [0, 2, 0]`.
4. Run Safety Algorithm with `Work = [2, 3, 0]`:
   - $P_1$ (`[0, 2, 0] <= [2, 3, 0]`) $\to$ `Work = [5, 3, 2]`
   - $P_3$ (`[0, 1, 1] <= [5, 3, 2]`) $\to$ `Work = [7, 4, 3]`
   - $P_0$ (`[7, 4, 3] <= [7, 4, 3]`) $\to$ `Work = [7, 5, 3]`
   - $P_2$ (`[6, 0, 0] <= [7, 5, 3]`) $\to$ `Work = [10, 5, 5]`
   - $P_4$ (`[4, 3, 1] <= [10, 5, 5]`) $\to$ `Work = [10, 5, 7]`
5. Safe sequence $\langle P_1, P_3, P_0, P_2, P_4 \rangle$ exists. **Request GRANTED.**

**Part 3: Immediately after, $P_0$ requests `(0, 2, 0)` — Can it be granted?**
- Tentative `Available = [2, 3, 0] - [0, 2, 0] = [2, 1, 0]`.
- Check every process's `Need` against `Work = [2, 1, 0]`:
  - $P_0$: `[7, 2, 3]` (No), $P_1$: `[0, 2, 0]` (No, $B$: $2 > 1$), $P_2$: `[6, 0, 0]` (No), $P_3$: `[0, 1, 1]` (No, $C$: $1 > 0$), $P_4$: `[4, 3, 1]` (No).
- No process can proceed! **State is UNSAFE $\implies$ Request DENIED ($P_0$ must wait).**

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Guarantees zero deadlocks without requiring coarse all-or-nothing allocation.
  - Higher resource utilization than strict Hold-and-Wait prevention.
- **Disadvantages / Trade-Offs:**
  - Requires processes to declare their **maximum** resource needs in advance (often impossible in interactive/dynamic workloads).
  - Assumes a **fixed number of processes** and **fixed resource counts** (no hot-plugging/process spawning without re-evaluation).
  - Runtime overhead of **$O(m \cdot n^2)$** on *every* resource request is too expensive for fine-grained kernel locks or memory pages.

## 8. Comparison Table

| Aspect | Safe State | Unsafe State | Deadlocked State |
| :--- | :--- | :--- | :--- |
| **Safe sequence exists?** | Yes | No | No |
| **Deadlock possible?** | **Never** (guaranteed) | **Yes** (if processes request max) | **Already deadlocked** |
| **Action by Banker's** | Grant request | Deny request (process waits) | N/A (prevented from reaching here) |

## 9. Real-World Usage
- **General-purpose OSes (Linux, Windows, macOS):** Do **not** use Banker's Algorithm for CPU/mutex/memory allocation because `Max` needs are unknown and $O(m \cdot n^2)$ per lock is prohibitive.
- **Batch / HPC / Cloud Job Schedulers:** Quota and reservation systems (e.g., Slurm, YARN, or GPU cluster schedulers) use Banker's-like admission control when jobs declare fixed max resource limits (GPUs, RAM) upfront.

## 10. Common Misconceptions
- **Misconception:** *"An unsafe state is a deadlocked state."*
  - **Correction:** Every deadlocked state is unsafe, but **not every unsafe state is deadlocked**. An unsafe state simply means the OS can no longer *guarantee* deadlock freedom if every process demands its worst-case maximum; processes might still finish if they release resources early.
- **Misconception:** *"There is only one unique safe sequence."*
  - **Correction:** A safe state often has **multiple** valid safe sequences; finding *any one* is sufficient.

## 11. Quick Revision
- **Deadlock Avoidance** requires knowing each process's `Max` claim in advance.
- **Safe state** $\implies$ guaranteed no deadlock; **Unsafe state** $\implies$ deadlock *possible* (not guaranteed).
- `Need[i][j] = Max[i][j] - Allocation[i][j]`.
- **Safety Algorithm** runs in **$O(m \cdot n^2)$** time for $n$ processes and $m$ resource types.
- For a request: check `Request <= Need`, check `Request <= Available`, tentatively allocate, and run Safety Algorithm; rollback if unsafe.
- Rarely used in general OS kernels because `Max` is unknown and $O(m \cdot n^2)$ per request is too slow.
- **1-Minute Spoken Interview Answer:** *"Deadlock avoidance dynamically checks every resource request at runtime to ensure the system never enters an unsafe state. In Dijkstra's Banker's Algorithm, each process declares its maximum resource needs upfront, and the OS tracks Available, Allocation, and Need matrices. When a process requests resources, the OS tentatively allocates them and runs an O(m·n²) safety check to see if there is at least one safe sequence where every process can finish using Available plus resources released by earlier processes. If a safe sequence exists, the request is granted; otherwise it's rolled back and the process waits. Note that an unsafe state isn't necessarily deadlocked yet—it just means the OS can no longer guarantee deadlock won't happen."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between an unsafe state and a deadlocked state?</summary>

- **Concise Answer (2–5 sentences):** A deadlocked state is a subset of unsafe states where processes are currently blocked in a circular wait and cannot proceed. An unsafe state simply means there is no guaranteed safe sequence if every process demands its maximum remaining need—processes might still complete without deadlocking if they happen to request less than their declared maximum or release resources in a lucky order.
- **Go Deeper:** Think of the state space as concentric sets: $\text{Deadlocked} \subset \text{Unsafe}$, while $\text{Safe}$ is disjoint from $\text{Unsafe}$. Banker's Algorithm keeps the system strictly inside the $\text{Safe}$ region.
- **Likely Follow-Up:** *Can a system transition from an unsafe state back to a safe state?* Yes, if a process finishes or releases resources without requesting more.
- **Common Trap:** Equating "unsafe" with "deadlocked."
</details>

<details>
<summary>2. [Basic] What are the four data structures used in Banker's Algorithm?</summary>

- **Concise Answer (2–5 sentences):** For $n$ processes and $m$ resource types, Banker's Algorithm maintains `Available[m]` (free instances), `Max[n][m]` (maximum demand per process), `Allocation[n][m]` (currently held), and `Need[n][m]` (remaining worst-case demand, equal to `Max - Allocation`).
- **Go Deeper:** During the safety check, it also uses temporary vectors `Work[m]` (initialized to `Available`) and `Finish[n]` (initialized to `false`).
- **Likely Follow-Up:** *How do you compute total system resources from these matrices?* Sum `Available[j]` plus the column sum of `Allocation[i][j]` across all processes $i$.
- **Common Trap:** Forgetting to subtract `Allocation` from `Max` when checking against `Work` (you must compare `Need <= Work`, not `Max <= Work`).
</details>

<details>
<summary>3. [Intermediate] What is the time complexity of the Safety Algorithm in Banker's Algorithm?</summary>

- **Concise Answer (2–5 sentences):** The Safety Algorithm takes $O(m \cdot n^2)$ time, where $n$ is the number of processes and $m$ is the number of resource types. In the worst case, each pass scans up to $n$ unfinished processes and compares $m$-element vectors, and at most $n$ passes are needed to mark all processes finished.
- **Go Deeper:** In the worst case, if the safe sequence is discovered in reverse order of scanning ($P_{n-1}, P_{n-2}, \dots, P_0$), the outer loop performs $n + (n-1) + \dots + 1 = \frac{n(n+1)}{2}$ vector comparisons of size $m$, giving $O(m \cdot n^2)$.
- **Likely Follow-Up:** *Why does this complexity make Banker's impractical for OS mutexes?* Because an OS acquires thousands of locks per second across hundreds of threads; an $O(m \cdot n^2)$ check per lock would destroy performance.
- **Common Trap:** Saying $O(n)$ or $O(n \cdot m)$ without accounting for the repeated scans as `Work` grows.
</details>

<details>
<summary>4. [Basic] Why isn't Banker's Algorithm used in Linux or Windows for general resource allocation?</summary>

- **Concise Answer (2–5 sentences):** Three main reasons: processes rarely know their exact maximum resource needs in advance, the number of processes and resources changes dynamically, and running an $O(m \cdot n^2)$ safety check on every allocation is far too slow for real-time OS workloads.
- **Go Deeper:** Modern OSes instead rely on lock ordering (prevention), timeouts, or ignoring rare user-space deadlocks (Ostrich approach) while using `lockdep` in kernel debug builds.
- **Likely Follow-Up:** *Where IS Banker's-style avoidance actually used?* In batch/HPC cluster schedulers and embedded real-time systems with static task sets and known resource bounds.
- **Common Trap:** Saying "because Banker's doesn't work for multiple resource types"—it *was* specifically designed for multiple resource types!
</details>

<details>
<summary>5. [Intermediate] What happens in Banker's Algorithm if a process requests MORE than its declared `Need`?</summary>

- **Concise Answer (2–5 sentences):** The algorithm immediately raises an error condition because the process has exceeded its declared maximum claim (`Max`). It is not merely asked to wait; its request is invalid under the avoidance contract.
- **Go Deeper:** Step 1 of the Resource-Request Algorithm is `if Request_i <= Need_i goto Step 2; else raise error`. Only in Step 2 (`if Request_i <= Available`) does the process wait if resources are temporarily unavailable.
- **Likely Follow-Up:** *What if `Request_i <= Need_i` but `Request_i > Available`?* Then the process simply blocks and waits until enough resources are released.
- **Common Trap:** Putting the process to sleep when `Request_i > Need_i` instead of flagging a max-claim violation.
</details>

<details>
<summary>6. [Intermediate] How does Single-Instance Resource Allocation Graph (RAG) avoidance differ from Banker's Algorithm?</summary>

- **Concise Answer (2–5 sentences):** For single-instance resources, deadlock avoidance uses a RAG augmented with **claim edges** ($P_i \dashrightarrow R_j$, indicating $P_i$ may request $R_j$ in the future). When $P_i$ requests $R_j$, the claim edge converts to a request edge and then an assignment edge ($R_j \to P_i$), and the request is granted only if converting the edge does not create a cycle in the graph.
- **Go Deeper:** Cycle detection in this augmented RAG takes $O(V^2)$ (or $O(V + E)$), which is simpler than full Banker's matrix arithmetic, but it only works when every resource type has exactly one instance.
- **Likely Follow-Up:** *Why can't we use claim-edge cycle detection for multi-instance resources?* Because with multiple instances, a cycle does not necessarily imply an unsafe state.
- **Common Trap:** Confusing claim edges (dashed, future possible request) with request edges (solid, active blocking wait).
</details>

<details>
<summary>7. [Advanced] Can Banker's Algorithm suffer from starvation?</summary>

- **Concise Answer (2–5 sentences):** Yes. A process with a very large `Need` (or a request that repeatedly pushes the system into an unsafe state) can be indefinitely delayed if smaller processes keep arriving, getting granted, and keeping `Available` too low for the large process's request to be safe.
- **Go Deeper:** Safety guarantees that *all currently present* processes *can* finish in some order, not that newly arriving requests won't starve a waiting process unless the scheduler applies aging or fair queuing to pending requests.
- **Likely Follow-Up:** *How could you prevent starvation in Banker's?* Queue waiting requests FIFO or temporarily pause new allocations to smaller processes once a large process has waited beyond a threshold.
- **Common Trap:** Assuming "deadlock-free" automatically means "starvation-free."
</details>

<details>
<summary>8. [Intermediate] If a system is in a safe state and all processes suddenly request their remaining `Need` at once, will it deadlock?</summary>

- **Concise Answer (2–5 sentences):** No. By definition of a safe state, there exists a safe sequence $\langle P_{i_1}, \dots, P_{i_n} \rangle$ where $P_{i_1}$'s entire `Need` is already $\le \text{Available}$. Even if all processes request their `Need` simultaneously, the OS can grant $P_{i_1}$'s request first, wait for it to finish and release its `Allocation`, then grant $P_{i_2}$, and so on until all finish.
- **Go Deeper:** This is why the Safety Algorithm checks worst-case `Need` rather than current `Request`—it guarantees survivability even under simultaneous worst-case demand.
- **Likely Follow-Up:** *What if the OS grants requests in the wrong order during that burst?* The OS must still run the Resource-Request safety check on each pending request so it only unblocks processes that keep the state safe.
- **Common Trap:** Thinking a simultaneous burst of requests breaks a safe state.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A system has 3 resource types $A, B, C$ with total instances `(10, 5, 7)`. At time $T_0$, the state is:
- $P_0$: Alloc `(0, 1, 0)`, Max `(7, 5, 3)`
- $P_1$: Alloc `(3, 0, 2)`, Max `(3, 2, 2)`
- $P_2$: Alloc `(3, 0, 2)`, Max `(9, 0, 2)`
- $P_3$: Alloc `(2, 1, 1)`, Max `(2, 2, 2)`
- $P_4$: Alloc `(0, 0, 2)`, Max `(4, 3, 3)`
Compute `Available` and `Need`, and find a safe sequence (if one exists).

<details>
<summary>Solution</summary>

1. Sum of `Allocation` = `(0+3+3+2+0, 1+0+0+1+0, 0+2+2+1+2) = (8, 2, 7)`.
   - `Available` = `(10, 5, 7) - (8, 2, 7) = (2, 3, 0)`.
2. `Need = Max - Allocation`:
   - $P_0$: `(7, 4, 3)`
   - $P_1$: `(0, 2, 0)`
   - $P_2$: `(6, 0, 0)`
   - $P_3$: `(0, 1, 1)`
   - $P_4$: `(4, 3, 1)`
3. Safety check with `Work = (2, 3, 0)`:
   - $P_1$ (`0, 2, 0 <= 2, 3, 0`) $\to$ `Work = (5, 3, 2)`
   - $P_3$ (`0, 1, 1 <= 5, 3, 2`) $\to$ `Work = (7, 4, 3)`
   - $P_0$ (`7, 4, 3 <= 7, 4, 3`) $\to$ `Work = (7, 5, 3)`
   - $P_2$ (`6, 0, 0 <= 7, 5, 3`) $\to$ `Work = (10, 5, 5)`
   - $P_4$ (`4, 3, 1 <= 10, 5, 5`) $\to$ `Work = (10, 5, 7)`
4. **Safe Sequence:** $\langle P_1, P_3, P_0, P_2, P_4 \rangle$.

</details>

**Problem 2:** In a system with 12 instances of a single resource type $R$, three processes have `Max` needs: $P_0 = 10, P_1 = 4, P_2 = 9$. Currently, `Allocation` is: $P_0 = 5, P_1 = 2, P_2 = 2$. Is the system in a safe state?

<details>
<summary>Solution</summary>

- Total allocated = $5 + 2 + 2 = 9$. `Available` = $12 - 9 = 3$.
- `Need`: $P_0 = 5$, $P_1 = 2$, $P_2 = 7$.
- `Work = 3`:
  - $P_1$ (`Need = 2 <= 3`) can run $\to$ `Work = 3 + 2 = 5`.
  - $P_0$ (`Need = 5 <= 5`) can run $\to$ `Work = 5 + 5 = 10`.
  - $P_2$ (`Need = 7 <= 10`) can run $\to$ `Work = 10 + 2 = 12`.
- **Answer:** Yes, **SAFE** with sequence $\langle P_1, P_0, P_2 \rangle$.

</details>

## 14. Further Reading
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Section: Deadlock Avoidance & Banker's Algorithm)
- Edsger W. Dijkstra — *Cooperating Sequential Processes* (EWD-123, 1965): https://www.cs.utexas.edu/~EWD/ewd01xx/EWD123.PDF

---
**Navigation:** [Previous: Deadlock Prevention](./01-prevention.md) | [Module Index](./README.md) | [Next: Detection & Recovery](./03-detection-and-recovery.md)
