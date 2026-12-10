# Round Robin and Priority Scheduling

> **Summary:** Round Robin gives every ready process a fixed time quantum in cyclic FIFO order to guarantee low response time and fairness, while Priority Scheduling dispatches processes strictly by assigned priority rank (preemptively or non-preemptively).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Scheduling Criteria](./00-scheduling-criteria.md), [FCFS, SJF & SRTF](./01-fcfs-sjf-srtf.md) |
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
- **Round Robin (RR):** A preemptive, time-sharing scheduling algorithm that maintains a circular FIFO ready queue and allocates each process at most one **time quantum** ($q$) per turn. If the process does not finish or block within $q$, a timer interrupt preempts it and appends it to the tail of the ready queue.
- **Priority Scheduling:** A scheduling algorithm where each process has an integer priority. The CPU is allocated to the ready process with the highest priority (note: in exams/textbooks, clarify whether **lower number = higher priority**, as in Unix `nice` values, or higher number = higher priority). It comes in **non-preemptive** and **preemptive** variants.

## 2. Why It Exists
- **Round Robin** solves FCFS's convoy problem and gives every interactive user/process bounded **response time** without needing to know burst times in advance.
- **Priority Scheduling** lets the OS express **urgency and importance**—for example, running audio playback, kernel interrupt handlers, or real-time control loops ahead of background indexing.

## 3. Intuition & Analogy
- **Round Robin:** A group of friends sharing one gaming console where a kitchen timer rings every 10 minutes: when the timer rings, the current player hands over the controller and goes to the back of the line.
- **Priority Scheduling:** An emergency room triage desk: a patient with chest pain (Priority 1) is seen before someone with a sprained ankle (Priority 3), regardless of who arrived earlier.

## 4. How It Works

```mermaid
flowchart LR
    A["Ready Queue (FIFO)"] -->|"Dispatch"| B["Running on CPU (Timer = q)"]
    B -->|"Finishes <= q"| C["Exit"]
    B -->|"I/O Block <= q"| D["Waiting Queue"]
    D -->|"I/O Done"| A
    B -->|"Timer Expires (q elapsed)"| A
```

### Round Robin Arrival Tie-Breaking Rule
In standard OS textbooks, if process $P_{\text{new}}$ arrives at the **exact same timestamp** $t$ that running process $P_{\text{cur}}$'s quantum expires:
1. $P_{\text{new}}$ is placed into the ready queue **first** (since it arrived at $t$), and
2. $P_{\text{cur}}$ is appended **after** $P_{\text{new}}$ at the tail of the ready queue.

### Upper Bound on Response Time in RR
With $n$ ready processes and time quantum $q$, every process gets the CPU within at most $(n - 1)q$ time units (ignoring context-switch overhead).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Time Quantum ($q$)** | Maximum contiguous CPU slice granted to a process in Round Robin before preemption. |
| **Time-Sharing** | Multiplexing CPU time in small quanta so multiple interactive users/apps appear to run simultaneously. |
| **Static Priority** | Priority fixed at process creation and unchanged throughout its lifetime. |
| **Dynamic Priority** | Priority adjusted by the OS at runtime (e.g., boosted via aging or lowered after consuming CPU). |
| **Aging** | Gradually increasing the priority of processes that wait in the ready queue for a long time to prevent starvation. |
| **Starvation (Indefinite Blocking)** | Condition in Priority Scheduling where low-priority processes never run because higher-priority processes keep arriving. |

## 6. Worked Example / Numerical
Consider 4 processes (convention: **lower priority number = higher priority**):

| Process | Arrival Time ($AT$) | Burst Time ($BT$) | Priority |
| :--- | :---: | :---: | :---: |
| `P1` | 0 | 5 | 2 |
| `P2` | 1 | 4 | 1 |
| `P3` | 2 | 2 | 3 |
| `P4` | 4 | 1 | 2 |

---

### A. Round Robin ($q = 2\text{ ms}$)
Trace ready queue carefully:
- $t=0$: Queue `[P1]`. Run `P1` (`0..2`, rem=3). During `(0,2]`, `P2`(1) and `P3`(2) arrive $\to$ enqueue `P2, P3`, then `P1` $\to$ Queue `[P2, P3, P1]`.
- $t=2$: Run `P2` (`2..4`, rem=2). At $t=4$, `P4`(4) arrives $\to$ enqueue `P4`, then `P2` $\to$ Queue `[P3, P1, P4, P2]`.
- $t=4$: Run `P3` (`4..6`, rem=0, finishes!). Queue `[P1, P4, P2]`.
- $t=6$: Run `P1` (`6..8`, rem=1) $\to$ Queue `[P4, P2, P1]`.
- $t=8$: Run `P4` (`8..9`, rem=0, finishes!). Queue `[P2, P1]`.
- $t=9$: Run `P2` (`9..11`, rem=0, finishes!). Queue `[P1]`.
- $t=11$: Run `P1` (`11..12`, rem=0, finishes!).

```text
Gantt: | P1 | P2 | P3 | P1 | P4 | P2 | P1 |
       0    2    4    6    8    9   11   12
```

| Process | $AT$ | $BT$ | $CT$ | $TAT$ | $WT$ | $RT$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `P1` | 0 | 5 | 12 | 12 | 7 | 0 |
| `P2` | 1 | 4 | 11 | 10 | 6 | 1 |
| `P3` | 2 | 2 | 6 | 4 | 2 | 2 |
| `P4` | 4 | 1 | 9 | 5 | 4 | 4 |

- **Avg TAT** $= 7.75\text{ ms}$, **Avg WT** $= 4.75\text{ ms}$, **Avg RT** $= 1.75\text{ ms}$

---

### B. Round Robin ($q = 4\text{ ms}$) — Impact of Larger Quantum
```text
Gantt: |  P1  |  P2  | P3 | P4 |P1|
       0      4      8    10   11 12
```
- `CT`: `P1=12, P2=8, P3=10, P4=11`
- **Avg TAT** $= 8.50\text{ ms}$, **Avg WT** $= 5.50\text{ ms}$, **Avg RT** $= 3.75\text{ ms}$ (notice fewer context switches: 4 vs 6, but higher Avg RT!).

---

### C. Priority Scheduling (Non-Preemptive vs Preemptive)

**Non-Preemptive:**
- $t=0$: only `P1` ready $\to$ runs `0..5`.
- $t=5$: `P2`(prio 1), `P3`(prio 3), `P4`(prio 2) ready $\to$ `P2` (`5..9`) $\to$ `P4` (`9..10`) $\to$ `P3` (`10..12`).

```text
Gantt (NP): |  P1  |  P2  |P4| P3 |
            0      5      9  10   12
```
- **Avg TAT** $= 7.25\text{ ms}$, **Avg WT** $= 4.25\text{ ms}$, **Avg RT** $= 4.25\text{ ms}$

**Preemptive:**
- $t=0$: `P1` (prio 2) starts.
- $t=1$: `P2` (prio 1) arrives $\to$ **preempts `P1`**! `P2` runs `1..5` and finishes.
- $t=5$: `P1`(prio 2, arrived 0) vs `P4`(prio 2, arrived 4) vs `P3`(prio 3) $\to$ tie broken by AT $\to$ `P1` (`5..9`), then `P4` (`9..10`), then `P3` (`10..12`).

```text
Gantt (P): |P1|  P2  |  P1  |P4| P3 |
           0  1      5      9  10   12
```
- **Avg TAT** $= 7.25\text{ ms}$, **Avg WT** $= 4.25\text{ ms}$, **Avg RT** $= 3.25\text{ ms}$ (better RT for `P2`!).

## 7. Advantages, Disadvantages & Trade-Offs
- **Round Robin:**
  - *Pros:* Starvation-free; great response time; no burst-time prediction needed.
  - *Cons:* Higher average turnaround/waiting time than SJF; sensitive to quantum $q$ (too small $\implies$ context-switch thrashing; too large $\implies$ degrades to FCFS).
- **Priority Scheduling:**
  - *Pros:* Expresses business/system urgency; supports real-time workloads.
  - *Cons:* **Starvation** of low-priority processes (fixed by aging); **priority inversion** when a low-priority task holds a lock needed by a high-priority task.

## 8. Comparison Table
| Feature | Round Robin (RR) | Priority (Non-Preemptive) | Priority (Preemptive) |
| :--- | :--- | :--- | :--- |
| **Preemptive?** | Yes (time quantum) | No | Yes (higher priority arrival) |
| **Starvation?** | No | Yes (without aging) | Yes (without aging) |
| **Response Time** | Excellent ($\le (n-1)q$) | Poor for low-priority/late arrivals | Excellent for high priority |
| **Avg Waiting Time** | Moderate | Depends on alignment with SJF | Depends on alignment with SRTF |
| **Key Tuning Knob** | Time quantum $q$ | Priority assignment + aging | Priority assignment + aging |

## 9. Real-World Usage
- **Linux `SCHED_RR`:** POSIX real-time round-robin policy for real-time threads of equal priority (priorities `1..99`), paired with `SCHED_FIFO` (strict priority without time slicing).
- **Windows:** Uses a 32-level priority-driven preemptive scheduler with round-robin within each priority level and dynamic priority boosts on I/O completion or foreground focus.
- **CPU `nice` values (`-20` to `+19`):** Used in Unix/Linux to bias scheduling weight (lower `nice` = higher priority/weight).

## 10. Common Misconceptions
1. **"Smaller quantum $q$ is always better in Round Robin."** — False. If $q$ approaches the context-switch time, CPU utilization collapses because the kernel spends all its time saving/restoring state.
2. **"Round Robin always has worse Turnaround Time than FCFS."** — False. If a long job arrives before short jobs, RR can finish the short jobs much earlier, yielding *better* average turnaround time than FCFS.
3. **"Priority Scheduling is the opposite of SJF."** — Actually, SJF is a *special case* of Priority Scheduling where priority is the inverse of the predicted next CPU burst!

## 11. Quick Revision
- **Round Robin** = preemptive FCFS with time quantum $q$; starvation-free, bounded response time $\le (n-1)q$.
- If $q \to \infty$, RR degenerates into **FCFS**; if $q$ is too small, context-switch overhead dominates.
- Rule of thumb: choose $q$ so ~80% of CPU bursts finish within one quantum, and $q \gg \text{context switch time}$.
- **SJF** is a special case of Priority Scheduling where priority = $1 / \text{predicted burst}$.
- **Priority Scheduling** suffers from **starvation** (solved by **aging**) and **priority inversion** (solved by priority inheritance).
- **1-Minute Spoken Interview Answer:** "Round Robin is a preemptive time-sharing algorithm that gives each ready process a fixed time quantum in cyclic FIFO order. Its main strength is fairness and predictable, low response time—no process can starve, and every process runs within $(n-1)q$ time. The key trade-off is choosing the quantum $q$: too large and it degrades to FCFS; too small and context-switch overhead ruins throughput. Priority scheduling, on the other hand, runs the highest-priority ready process, which is essential for urgent or real-time work, but risks starving low-priority tasks unless we apply aging."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What happens to Round Robin as the time quantum q approaches infinity vs 0?</summary>

- **Concise Answer (2–5 sentences):** As $q \to \infty$, no process is ever preempted by the timer, so Round Robin degenerates into pure non-preemptive FCFS. As $q \to 0$, the system spends nearly 100% of its time executing context switches rather than useful user instructions, causing effective throughput to approach zero.
- **Go Deeper:** In idealized theory (zero context-switch cost), $q \to 0$ is called **Processor Sharing (PS)**, where $n$ processes each simultaneously receive $1/n$ of the CPU. Real hardware cannot do zero-cost switching, so $q$ is typically $1\text{–}10\text{ ms}$.
- **Likely Follow-Up:** *What is the "80% rule" for choosing $q$?* — Choose $q$ so roughly 80% of CPU bursts complete within a single quantum, avoiding needless preemptions while keeping interactive response crisp.
- **Common Trap:** Saying $q \to 0$ gives the fastest completion times.
</details>

<details>
<summary>2. [Basic] How does Aging solve starvation in Priority Scheduling?</summary>

- **Concise Answer (2–5 sentences):** Aging periodically increases the priority of processes that have been waiting in the ready queue without receiving CPU time. Eventually, even the lowest-priority process accumulates enough priority to surpass newly arriving high-priority tasks and execute.
- **Go Deeper:** For example, if priorities range from 0 (highest) to 127 (lowest), decrementing a waiting process's priority number by 1 every $100\text{ ms}$ guarantees a priority-127 job reaches priority 0 in at most 12.7 seconds.
- **Likely Follow-Up:** *Does aging eliminate priority inversion?* — No, priority inversion involves lock ownership, not just ready-queue waiting; it requires priority inheritance or priority ceiling protocols.
- **Common Trap:** Confusing aging with Round Robin's time slicing.
</details>

<details>
<summary>3. [Basic] Show how SJF is a special case of Priority Scheduling.</summary>

- **Concise Answer (2–5 sentences):** Priority scheduling simply picks the ready process with the highest priority key. If we define each process's priority as the inverse of its next CPU burst time (so smaller burst = higher priority), Priority Scheduling behaves identically to SJF (or SRTF if preemptive).
- **Go Deeper:** This unified view shows why both SJF and static Priority Scheduling share the exact same weakness: **starvation** of low-priority (or long-burst) processes.
- **Likely Follow-Up:** *What about FCFS?* — FCFS is also a special case where priority = $-\text{ArrivalTime}$.
- **Common Trap:** Thinking Priority Scheduling can only use static user-assigned integers.
</details>

<details>
<summary>4. [Intermediate] In Round Robin, if a new process arrives at the exact same time a running process's quantum expires, which goes into the ready queue first?</summary>

- **Concise Answer (2–5 sentences):** By standard convention, the newly arrived process enters the ready queue first, and the preempted running process is placed behind it at the tail.
- **Go Deeper:** The intuition is that the running process *just* had a turn on the CPU, whereas the newly arrived process has not run yet. In real kernels (like Linux), timer interrupts and wakeup/enqueue events are serialized under a runqueue lock, and newly woken tasks are typically given responsiveness preference.
- **Likely Follow-Up:** *Why should you always state your tie-breaking assumption in an interview numerical?* — Because putting the preempted process first vs. the new arrival first can change the Gantt chart and exact Waiting Time numbers.
- **Common Trap:** Guessing inconsistently mid-problem instead of following one rule from start to finish.
</details>

<details>
<summary>5. [Intermediate] Suppose context switch time is 1 ms and quantum q = 2 ms. How does that affect effective CPU utilization?</summary>

- **Concise Answer (2–5 sentences):** Every time a process is switched out after a $2\text{ ms}$ burst, $1\text{ ms}$ is spent switching, meaning only $2 / (2 + 1) = 66.7\%$ of CPU time goes to user work. If processes finish early (e.g., $1\text{ ms}$ bursts), utilization drops even further to $50\%$.
- **Go Deeper:** In addition to the direct $1\text{ ms}$ switch time, cold CPU caches (L1/L2) and TLB misses immediately after switching slow down the first few thousand instructions of the incoming process.
- **Likely Follow-Up:** *How do hardware features like ASIDs/PCIDs reduce context-switch cost?* — Process-Context Identifiers (PCID on x86, ASID on ARM) tag TLB entries by address space so the CPU doesn't have to flush the entire TLB on every process switch.
- **Common Trap:** Adding context-switch time only once at the end instead of between every process transition on the Gantt chart.
</details>

<details>
<summary>6. [Intermediate] When does Round Robin produce the same schedule as FCFS?</summary>

- **Concise Answer (2–5 sentences):** Round Robin produces the exact same schedule as FCFS whenever the time quantum $q$ is greater than or equal to the maximum CPU burst time among all processes ($\forall i,\; q \ge BT_i$).
- **Go Deeper:** In that case, every process finishes its burst before its quantum expires, so no timer preemption ever occurs and the FIFO ready queue behaves identically to FCFS.
- **Likely Follow-Up:** *What if $q$ is smaller than the max burst, can RR ever beat FCFS on Avg WT?* — Yes! When a very long job arrives first followed by short jobs, RR lets the short jobs finish much sooner than FCFS.
- **Common Trap:** Saying RR and FCFS are only identical when $q = \infty$.
</details>

<details>
<summary>7. [Advanced] Why do some systems give I/O-bound processes a dynamic priority boost after they wake up from I/O?</summary>

- **Concise Answer (2–5 sentences):** An I/O-bound process only uses a tiny CPU burst before blocking again to start the next I/O operation. Boosting its priority lets it issue the next disk or network request immediately, maximizing overlap between CPU computation and I/O device activity.
- **Go Deeper:** If an I/O-bound task sits behind CPU-bound tasks for 50 ms just to run 0.5 ms of CPU work, the disk/network sits idle for 50 ms, tanking overall system throughput. Windows explicitly boosts thread priority upon I/O completion for this reason.
- **Likely Follow-Up:** *How can a clever user-space program game this rule?* — By issuing a dummy I/O call right before its quantum expires so it gets boosted again (a classic MLFQ gaming vulnerability).
- **Common Trap:** Thinking priority boosts are only for GUI responsiveness; they also dramatically improve disk/network utilization.
</details>

<details>
<summary>8. [Advanced] Compare POSIX `SCHED_FIFO` and `SCHED_RR` in Linux.</summary>

- **Concise Answer (2–5 sentences):** Both are real-time scheduling policies (`1..99` static priorities, always preempting normal `SCHED_OTHER` tasks). `SCHED_FIFO` runs a real-time thread until it blocks, yields, or is preempted by a *strictly higher* priority thread, whereas `SCHED_RR` adds a fixed time quantum to rotate among threads of the *same* priority.
- **Go Deeper:** Neither policy uses aging—a buggy `SCHED_FIFO` thread in an infinite loop can lock up a CPU core (which is why Linux enforces `sched_rt_runtime_us`, capping RT tasks to 95% of CPU time by default).
- **Likely Follow-Up:** *What happens if a `SCHED_FIFO` thread of priority 50 is running and a `SCHED_RR` thread of priority 60 becomes runnable?* — The priority-60 `SCHED_RR` thread immediately preempts the priority-50 `SCHED_FIFO` thread.
- **Common Trap:** Thinking `SCHED_RR` means normal user-space Round Robin; it is specifically a real-time policy requiring elevated privileges (`CAP_SYS_NICE`).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Compute Avg TAT, Avg WT, and Avg RT for **Round Robin ($q = 3$)** on: `P1(AT=0, BT=4)`, `P2(AT=1, BT=5)`, `P3(AT=2, BT=2)`.

<details>
<summary>Solution</summary>

- $t=0$: `[P1]` $\to$ `P1` runs `0..3` (rem=1). `P2`(1), `P3`(2) arrive $\to$ Queue `[P2, P3, P1]`.
- $t=3$: `P2` runs `3..6` (rem=2) $\to$ Queue `[P3, P1, P2]`.
- $t=6$: `P3` runs `6..8` (rem=0, done) $\to$ Queue `[P1, P2]`.
- $t=8$: `P1` runs `8..9` (rem=0, done) $\to$ Queue `[P2]`.
- $t=9$: `P2` runs `9..11` (rem=0, done).
- `Gantt`: `P1[0-3] | P2[3-6] | P3[6-8] | P1[8-9] | P2[9-11]`
- `P1`: $CT=9, TAT=9, WT=5, RT=0$
- `P2`: $CT=11, TAT=10, WT=5, RT=2$
- `P3`: $CT=8, TAT=6, WT=4, RT=4$
- **Avg TAT** $= 25/3 \approx 8.33$, **Avg WT** $= 14/3 \approx 4.67$, **Avg RT** $= 6/3 = 2.00$
</details>

## 14. Further Reading
- [OSTEP — Scheduling: Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf)
- [Linux `sched(7)` Man Page — Scheduling Policies (`SCHED_FIFO`, `SCHED_RR`)](https://man7.org/linux/man-pages/man7/sched.7.html)

---
**Navigation:** [Previous: FCFS, SJF & SRTF](./01-fcfs-sjf-srtf.md) | [Module Index](./README.md) | [Next: Multilevel Queue & MLFQ](./03-multilevel-queue-and-mlfq.md)
