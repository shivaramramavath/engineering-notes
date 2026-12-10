# FCFS, SJF, and SRTF Scheduling

> **Summary:** FCFS executes processes in arrival order, SJF selects the available job with the shortest total CPU burst non-preemptively, and SRTF preemptively switches to any newly arriving job whose remaining burst is shorter than the current job's remaining time.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Scheduling Criteria](./00-scheduling-criteria.md) |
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
- **First-Come, First-Served (FCFS):** A non-preemptive scheduling algorithm that dispatches processes strictly in the order they arrive in the ready queue (FIFO).
- **Shortest Job First (SJF):** A non-preemptive algorithm that picks the ready process with the smallest next CPU burst length.
- **Shortest Remaining Time First (SRTF):** The preemptive counterpart of SJF; whenever a new process arrives, if its CPU burst is strictly less than the *remaining* time of the currently running process, the CPU is preempted.

## 2. Why It Exists
- **FCFS** is the simplest possible baseline scheduler—zero starvation and minimal bookkeeping.
- **SJF** was formulated to solve FCFS's poor average waiting time (and the convoy effect) by proving that running shorter jobs first is mathematically optimal for average waiting time among non-preemptive schedulers.
- **SRTF** extends that optimality to preemptive scheduling, ensuring a newly arrived short task does not get stuck behind a long task that happened to arrive slightly earlier.

## 3. Intuition & Analogy
Imagine a grocery store checkout lane:
- **FCFS:** One standard queue. If the person in front of you has 200 items, everyone behind them with 2 items must wait.
- **SJF:** The cashier looks at everyone currently in line and calls the person with the fewest items next—once scanning starts, they finish that customer before looking again.
- **SRTF:** Even if the cashier already scanned 50 of a customer's 200 items (150 left), if someone walks up with 3 items, the cashier pauses the 200-item order, checks out the 3-item customer, and then resumes.

## 4. How It Works

```mermaid
flowchart TD
    A["CPU Free / Process Arrives"] --> B{"Algorithm?"}
    B -->|FCFS| C["Pick earliest Arrival Time (FIFO queue)"]
    B -->|SJF| D["Pick min Burst Time among ready processes (run to completion)"]
    B -->|SRTF| E["Pick min Remaining Time among ready processes (check on every arrival)"]
    C --> F["Execute"]
    D --> F
    E --> F
```

### Burst-Time Estimation in Real Systems
Because an OS cannot see the future, SJF/SRTF cannot know the exact next CPU burst in advance. Instead, when approximated, it uses **exponential averaging**:

$$\tau_{n+1} = \alpha t_n + (1 - \alpha)\tau_n$$

where $t_n$ is the most recent actual CPU burst, $\tau_n$ is the previous prediction, and $\alpha \in [0, 1]$ controls how quickly the estimate adapts (commonly $\alpha = 0.5$).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **FIFO Queue** | First-In, First-Out data structure backing FCFS scheduling. |
| **Non-Preemptive** | Once a process gets the CPU, it holds it until it terminates or blocks for I/O. |
| **Remaining Burst Time** | Total CPU burst minus CPU time already consumed by the process so far. |
| **Convoy Effect** | Severe slowdown when short I/O-bound processes queue behind one long CPU-bound process in FCFS. |
| **Exponential Averaging** | Technique to predict the next CPU burst from past burst history using $\tau_{n+1} = \alpha t_n + (1-\alpha)\tau_n$. |
| **Tie-Breaking Rule** | Standard convention when two jobs have equal burst/remaining time: break ties by earliest Arrival Time, then lowest PID. |

## 6. Worked Example / Numerical
Compare **FCFS**, **SJF (non-preemptive)**, and **SRTF (preemptive)** on the same 4 processes:

| Process | Arrival Time ($AT$) | Burst Time ($BT$) |
| :--- | :---: | :---: |
| `P1` | 0 | 8 |
| `P2` | 1 | 4 |
| `P3` | 2 | 9 |
| `P4` | 3 | 5 |

---

### A. FCFS
- Order of arrival: `P1` (0) $\to$ `P2` (1) $\to$ `P3` (2) $\to$ `P4` (3).

```text
Gantt: |   P1   |  P2  |    P3    |   P4   |
       0        8      12         21       26
```

| Process | $AT$ | $BT$ | $CT$ | $TAT$ | $WT$ | $RT$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `P1` | 0 | 8 | 8 | 8 | 0 | 0 |
| `P2` | 1 | 4 | 12 | 11 | 7 | 7 |
| `P3` | 2 | 9 | 21 | 19 | 10 | 10 |
| `P4` | 3 | 5 | 26 | 23 | 18 | 18 |

- **Avg TAT** $= (8+11+19+23)/4 = 15.25\text{ ms}$
- **Avg WT** $= (0+7+10+18)/4 = 8.75\text{ ms}$
- **Avg RT** $= 8.75\text{ ms}$

---

### B. SJF (Non-Preemptive)
- At $t=0$: only `P1` is ready $\to$ runs `0..8`.
- At $t=8$: `P2`(4), `P3`(9), `P4`(5) are ready $\to$ pick `P2` (`8..12`).
- At $t=12$: `P4`(5) < `P3`(9) $\to$ pick `P4` (`12..17`), then `P3` (`17..26`).

```text
Gantt: |   P1   |  P2  |   P4   |    P3    |
       0        8      12       17         26
```

| Process | $AT$ | $BT$ | $CT$ | $TAT$ | $WT$ | $RT$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `P1` | 0 | 8 | 8 | 8 | 0 | 0 |
| `P2` | 1 | 4 | 12 | 11 | 7 | 7 |
| `P3` | 2 | 9 | 26 | 24 | 15 | 15 |
| `P4` | 3 | 5 | 17 | 14 | 9 | 9 |

- **Avg TAT** $= (8+11+24+14)/4 = 14.25\text{ ms}$
- **Avg WT** $= (0+7+15+9)/4 = 7.75\text{ ms}$
- **Avg RT** $= 7.75\text{ ms}$

---

### C. SRTF (Preemptive)
- $t=0$: `P1` starts (rem=8).
- $t=1$: `P2` arrives with $BT=4 < \text{rem}(P1)=7$ $\to$ **preempt `P1`**, run `P2`.
- $t=2$: `P3`(9) arrives; `P2` rem=3 < 9, continue `P2`.
- $t=3$: `P4`(5) arrives; `P2` rem=2 < 5, continue `P2`.
- $t=5$: `P2` finishes. Ready: `P4`(5), `P1`(7), `P3`(9) $\to$ run `P4` (`5..10`).
- $t=10$: `P4` finishes. Ready: `P1`(7), `P3`(9) $\to$ run `P1` (`10..17`).
- $t=17$: `P1` finishes $\to$ run `P3` (`17..26`).

```text
Gantt: |P1| P2 |  P4  |   P1   |    P3    |
       0  1    5      10       17         26
```

| Process | $AT$ | $BT$ | $CT$ | $TAT$ | $WT$ | $RT$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `P1` | 0 | 8 | 17 | 17 | 9 | 0 |
| `P2` | 1 | 4 | 5 | 4 | 0 | 0 |
| `P3` | 2 | 9 | 26 | 24 | 15 | 15 |
| `P4` | 3 | 5 | 10 | 7 | 2 | 2 |

- **Avg TAT** $= (17+4+24+7)/4 = 13.00\text{ ms}$
- **Avg WT** $= (9+0+15+2)/4 = 6.50\text{ ms}$
- **Avg RT** $= (0+0+15+2)/4 = 4.25\text{ ms}$

Notice how **SRTF** achieves the lowest Avg TAT ($13.00$), Avg WT ($6.50$), and Avg RT ($4.25$) of the three.

## 7. Advantages, Disadvantages & Trade-Offs
- **FCFS:** Dead simple, $O(1)$ enqueue/dequeue, zero starvation. Terrible average waiting time and vulnerable to the **convoy effect**.
- **SJF:** Provably minimum average waiting time among non-preemptive algorithms. Suffers from **starvation** of long jobs and requires knowing/predicting burst times.
- **SRTF:** Provably minimum average waiting time among *all* scheduling algorithms (preemptive or not). Suffers from **starvation** of long jobs, higher context-switch overhead than SJF, and burst-prediction dependency.

## 8. Comparison Table
| Feature | FCFS | SJF | SRTF |
| :--- | :--- | :--- | :--- |
| **Preemptive?** | No | No | Yes |
| **Selection Key** | Arrival Time | Total Burst Time | Remaining Burst Time |
| **Avg Waiting Time** | High (often poor) | Optimal (non-preemptive) | Globally optimal |
| **Starvation Possible?** | No | Yes (long jobs) | Yes (long jobs) |
| **Convoy Effect?** | Yes | Mitigated | Mitigated |
| **Overhead** | Minimal | Heap/priority queue | Heap + preemption checks |
| **Requires Burst Knowledge?** | No | Yes (or estimate) | Yes (or estimate) |

## 9. Real-World Usage
- **FCFS:** Used inside internal queues where tasks have similar sizes (e.g., disk request queues in simple controllers, thread-pool task queues like `Executors.newFixedThreadPool`, or as the lowest-priority fallback queue in MLFQ).
- **SJF / SRTF:** Rarely used directly in general-purpose OS CPU schedulers because burst lengths are unknown, but **SRPT (Shortest Remaining Processing Time)** is used in web servers serving static files (where file size = known service time) and network flow scheduling (pFabric/PIAS) to minimize flow completion time.

## 10. Common Misconceptions
1. **"SRTF always preempts when a new process arrives."** — False. It preempts *only* if the new process's burst time is **strictly less** than the running process's *remaining* time. If equal, standard convention keeps the running process to avoid needless context switches.
2. **"SJF is impossible to implement."** — Partially false. Exact SJF is impossible without future knowledge, but it can be *approximated* using exponential averaging of past CPU bursts (or exact sizes in batch/file-serving systems).
3. **"FCFS is fair, so it has good response time."** — False. FCFS is fair in arrival order (no starvation), but has awful response time when a long CPU-bound job arrives before interactive jobs.

## 11. Quick Revision
- **FCFS** = FIFO queue, non-preemptive, no starvation, suffers from **convoy effect**.
- **SJF** = non-preemptive, picks smallest $BT$, optimal avg WT for non-preemptive, can starve long jobs.
- **SRTF** = preemptive SJF, picks smallest remaining $BT$, globally optimal avg WT, can starve long jobs.
- Exponential averaging predicts next burst: $\tau_{n+1} = \alpha t_n + (1-\alpha)\tau_n$.
- Break ties by earliest arrival time, then lowest PID.
- **1-Minute Spoken Interview Answer:** "FCFS, SJF, and SRTF represent a progression in CPU scheduling. FCFS simply runs processes in arrival order; it never starves any job, but it suffers from the convoy effect when short I/O-bound jobs get stuck behind a long CPU-bound job. SJF fixes this by non-preemptively picking the ready job with the shortest total burst time, which is optimal among non-preemptive schedulers. SRTF makes SJF preemptive by switching whenever a new job arrives with a burst shorter than the current job's remaining time—giving the globally minimum average waiting time. However, both SJF and SRTF can starve long jobs and require knowing or estimating future burst lengths via exponential averaging."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is SRTF considered optimal for average waiting time?</summary>

- **Concise Answer (2–5 sentences):** Because moving a shorter job ahead of a longer job always reduces the total waiting time summed across both jobs. By always executing the job with the smallest remaining work, SRTF completes jobs as early as possible, minimizing both average waiting time and average turnaround time.
- **Go Deeper:** Formally, by an exchange argument: if at any time $t$ you run job $A$ (remaining $r_A$) instead of job $B$ (remaining $r_B < r_A$), swapping $r_B$ units of $B$ before $A$ finishes $B$ earlier by $r_A$ while delaying $A$ by only $r_B$, yielding a net reduction in total waiting time.
- **Likely Follow-Up:** *Does SRTF also minimize average response time?* — Not necessarily; Round Robin can achieve lower average response time when many long jobs arrive together.
- **Common Trap:** Claiming SRTF is optimal for *every* metric—it is optimal for average WT and average TAT, not fairness or worst-case latency.
</details>

<details>
<summary>2. [Basic] What happens if all processes arrive at t = 0 in SRTF?</summary>

- **Concise Answer (2–5 sentences):** If all processes arrive at $t = 0$, no new processes arrive later to preempt the running one. Therefore, SRTF reduces to non-preemptive SJF and produces the exact same Gantt chart.
- **Go Deeper:** Preemption in SRTF is only triggered by a *new arrival* whose burst time is strictly less than the current process's remaining time, because a running process's remaining time only decreases while no other ready job's burst shrinks.
- **Likely Follow-Up:** *What if all processes have the same burst time as well?* — Then SJF, SRTF, and FCFS all produce the same schedule (assuming tie-breaking by arrival/PID).
- **Common Trap:** Thinking SRTF still preempts mid-burst even when no new arrivals occur.
</details>

<details>
<summary>3. [Basic] Why isn't SJF/SRTF used directly as the main CPU scheduler in Linux or Windows?</summary>

- **Concise Answer (2–5 sentences):** Two reasons: first, the OS does not know how long a thread's next CPU burst will be; second, pure SJF/SRTF can starve long-running processes indefinitely if short jobs keep arriving.
- **Go Deeper:** Additionally, desktop and server OSes care about interactive responsiveness and fairness across users/containers (cgroups), which pure shortest-job scheduling does not guarantee.
- **Likely Follow-Up:** *How can an OS estimate burst length if it wanted to?* — Using exponential averaging: $\tau_{n+1} = \alpha t_n + (1-\alpha)\tau_n$.
- **Common Trap:** Saying "SJF isn't used because it's slow to compute"—a min-heap is $O(\log n)$, which is fast enough; the real blockers are unknown burst times and starvation.
</details>

<details>
<summary>4. [Intermediate] In exponential averaging, what does alpha = 0 vs alpha = 1 mean?</summary>

- **Concise Answer (2–5 sentences):** In $\tau_{n+1} = \alpha t_n + (1-\alpha)\tau_n$, $\alpha = 0$ ignores recent actual bursts completely ($\tau_{n+1} = \tau_n$, fixed initial guess), while $\alpha = 1$ ignores all history and predicts that the next burst equals the last burst ($\tau_{n+1} = t_n$).
- **Go Deeper:** Values around $\alpha = 0.5$ balance recent behavior with long-term history, smoothing out one-off spikes while still adapting when a process shifts phase (e.g., from I/O-bound to CPU-bound).
- **Likely Follow-Up:** *Expand $\tau_{n+1}$ to show why it's called "exponential" averaging.* — $\tau_{n+1} = \alpha t_n + (1-\alpha)\alpha t_{n-1} + (1-\alpha)^2 \alpha t_{n-2} + \dots$, where weights decay exponentially.
- **Common Trap:** Confusing $\alpha$ and $1-\alpha$, thinking $\alpha = 1$ means "remember everything equally."
</details>

<details>
<summary>5. [Intermediate] How should ties be broken in SRTF when a newly arrived process has remaining time equal to the running process?</summary>

- **Concise Answer (2–5 sentences):** Do **not** preempt; keep running the current process. Preempting on a tie wastes a context switch without improving average waiting time.
- **Go Deeper:** If two processes in the ready queue are tied when the CPU becomes free, break the tie by earliest Arrival Time (FCFS), and if still tied, by lowest PID.
- **Likely Follow-Up:** *Does breaking a tie differently change the average waiting time?* — No, the total waiting time across the tied processes remains identical, though individual waiting times and context-switch counts can differ.
- **Common Trap:** Preempting on $\le$ instead of $<$, causing unnecessary context switches.
</details>

<details>
<summary>6. [Intermediate] Compare FCFS and SJF when a single long job arrives at t=0 and 10 short jobs arrive at t=0.1.</summary>

- **Concise Answer (2–5 sentences):** Under both FCFS and non-preemptive SJF, the long job starts at $t=0$ and runs to completion before any of the 10 short jobs can run—so non-preemptive SJF still suffers a convoy for that first job! Under SRTF, however, the first short job at $t=0.1$ immediately preempts the long job.
- **Go Deeper:** This illustrates why **non-preemptive** SJF cannot rescue short jobs that arrive just *after* a long job has already been dispatched.
- **Likely Follow-Up:** *How much does Avg WT drop in SRTF vs SJF here?* — Dramatically: all 10 short jobs finish near $t=0$ instead of waiting for the entire long job.
- **Common Trap:** Assuming non-preemptive SJF prevents the convoy effect even when the long job arrives slightly earlier.
</details>

<details>
<summary>7. [Advanced] Where is SRPT (SRTF) actually used in production systems today?</summary>

- **Concise Answer (2–5 sentences):** SRPT is practical wherever job size is known at arrival—most notably in web servers serving static files (response size is known from file metadata) and datacenter network packet/flow scheduling (when flow size is known in the transport header).
- **Go Deeper:** Research (e.g., Harchol-Balter et al.) showed that SRPT scheduling of static HTTP connections dramatically lowers mean response time without starving large downloads as badly as feared under heavy-tailed workloads.
- **Likely Follow-Up:** *Why doesn't heavy-tailed file distribution starve huge files as much in SRPT?* — Because most bytes belong to a few large files, while most requests are tiny; tiny requests finish almost instantly and clear out of the queue.
- **Common Trap:** Claiming SRPT is purely academic and never appears in real software.
</details>

<details>
<summary>8. [Advanced] Can SJF have a larger average waiting time than FCFS?</summary>

- **Concise Answer (2–5 sentences):** No, when all jobs are available together or under non-preemptive scheduling with known bursts, SJF is provably optimal—it can tie FCFS, but never be worse. *However*, if burst times are **mispredicted** (approximate SJF), a bad estimate can cause a long job to run before a short job, performing worse than FCFS.
- **Go Deeper:** Also, if you compare *non-preemptive* SJF against a *preemptive* scheduler, a preemptive scheduler like SRTF can beat SJF.
- **Likely Follow-Up:** *Prove why SJF cannot be worse than FCFS when all jobs arrive at t=0.* — Any schedule can be transformed into SJF by repeatedly swapping adjacent out-of-order pairs $(L, S)$ where $BT_L > BT_S$; each swap strictly reduces total waiting time by $BT_L - BT_S$.
- **Common Trap:** Confusing "exact SJF" with "estimated SJF" when answering optimality questions.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given `P1(AT=0, BT=5)`, `P2(AT=1, BT=3)`, `P3(AT=2, BT=1)`, compute Avg WT under **FCFS**, **SJF**, and **SRTF**.

<details>
<summary>Solution</summary>

- **FCFS:** `P1[0-5] | P2[5-8] | P3[8-9]`
  - $WT$: `P1=0`, `P2=5-1=4`, `P3=8-2=6` $\implies \text{Avg WT} = 10/3 \approx 3.33$
- **SJF (NP):** `P1[0-5] | P3[5-6] | P2[6-9]` (at $t=5$, `P3`(1) < `P2`(3))
  - $WT$: `P1=0`, `P3=5-2=3`, `P2=6-1=5` $\implies \text{Avg WT} = 8/3 \approx 2.67$
- **SRTF:** `P1[0-1]` (rem=4) $\to$ `P2[1-2]` (rem=2, since `P3`(1) < 2) $\to$ `P3[2-3]` $\to$ `P2[3-5]` $\to$ `P1[5-9]`
  - $CT$: `P3=3, P2=5, P1=9`
  - $WT$: `P3=3-2-1=0`, `P2=5-1-3=1`, `P1=9-0-5=4` $\implies \text{Avg WT} = 5/3 \approx 1.67$
</details>

**Problem 2:** With $\alpha = 0.5$ and initial guess $\tau_0 = 10\text{ ms}$, if the actual bursts are $6\text{ ms}, 4\text{ ms}, 8\text{ ms}$, what is $\tau_3$?

<details>
<summary>Solution</summary>

- $\tau_1 = 0.5(6) + 0.5(10) = 8\text{ ms}$
- $\tau_2 = 0.5(4) + 0.5(8) = 6\text{ ms}$
- $\tau_3 = 0.5(8) + 0.5(6) = 7\text{ ms}$
</details>

## 14. Further Reading
- [OSTEP — Scheduling: Introduction (FCFS, SJF, STCF)](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf)

---
**Navigation:** [Previous: Scheduling Criteria](./00-scheduling-criteria.md) | [Module Index](./README.md) | [Next: Round Robin & Priority Scheduling](./02-round-robin-and-priority.md)
