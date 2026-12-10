# CPU Scheduling Gantt Chart Numericals

> **Summary:** A step-by-step numerical workbook comparing FCFS, SJF, SRTF, Round Robin, and Preemptive Priority on a unified 5-process dataset, plus edge cases with CPU idle gaps and context-switch overhead.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [FCFS, SJF & SRTF](./01-fcfs-sjf-srtf.md), [Round Robin & Priority](./02-round-robin-and-priority.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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
A **Gantt chart numerical** is the standard OS exam and systems-interview exercise where you simulate a CPU scheduling algorithm on a table of processes (Arrival Time, Burst Time, Priority/Quantum), draw the timeline (Gantt chart), and compute exact per-process and average `CT`, `TAT`, `WT`, `RT`, CPU utilization, and throughput.

## 2. Why It Exists
Tracing Gantt charts by hand builds mechanical mastery of:
- Ready-queue ordering and arrival-time filtering (you cannot schedule a process before its $AT$).
- Preemption triggers (SRTF remaining time vs. Priority arrival vs. RR quantum expiry).
- Subtle edge cases: **CPU idle gaps**, **tie-breaking**, and **context-switch overhead**.

## 3. Intuition & Analogy
Think of a Gantt chart as a **single-track train timetable**: only one train (process) can occupy the track (CPU) at any timestamp $t$. Every time a train arrives at the station ($AT$), finishes, or gets flagged to pull into a siding (preemption), you record the exact timestamp on the timeline.

## 4. How It Works
Follow this deterministic 4-step checklist on every numerical:

```mermaid
flowchart LR
    S1["1. Sort/track arrivals (AT)"] --> S2["2. At current t, filter ready processes (AT <= t)"]
    S2 --> S3["3. If none ready, insert IDLE until next AT"]
    S3 --> S4["4. Pick next process, advance t, update CT / FS"]
```

### Verification Invariants (Catch Arithmetic Errors Fast!)
1. **Makespan Check:** $\text{Last } CT = \sum BT_i + \text{Total IDLE time} + \text{Total Context-Switch time}$.
2. **Bounds Check:** $WT_i \ge RT_i \ge 0$, and $TAT_i \ge BT_i$.
3. **Non-Preemptive Check:** $WT_i = RT_i$ for every process.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Gantt Chart** | Horizontal timeline showing which process (or `IDLE`) occupies the CPU over each interval $[t_1, t_2]$. |
| **Makespan** | Total elapsed time from $t = 0$ (or first arrival) to the final completion time. |
| **Idle Gap** | Interval $[t_1, t_2]$ where the ready queue is empty and the CPU waits for the next arrival. |
| **Context-Switch Overhead ($c$)** | Extra time inserted between two *different* consecutive processes on the Gantt chart. |
| **Tie-Breaking** | Resolving equal keys (burst/priority) by earliest Arrival Time, then lowest PID. |

## 6. Worked Example / Numerical

### Part A: Master 5-Process Comparison
All metrics below were verified via Python simulation. Convention for Priority: **lower number = higher priority**.

| Process | Arrival Time ($AT$) | Burst Time ($BT$) | Priority |
| :--- | :---: | :---: | :---: |
| `P1` | 0 | 6 | 3 |
| `P2` | 1 | 3 | 2 |
| `P3` | 2 | 8 | 1 |
| `P4` | 3 | 2 | 4 |
| `P5` | 4 | 4 | 2 |

Total Burst Time $= 6 + 3 + 8 + 2 + 4 = 23\text{ ms}$.

---

#### 1. FCFS
```text
Gantt: |  P1  | P2 |   P3   |P4| P5 |
       0      6    9       17 19   23
```
| PID | $AT$ | $BT$ | $CT$ | $TAT$ | $WT$ | $RT$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `P1` | 0 | 6 | 6 | 6 | 0 | 0 |
| `P2` | 1 | 3 | 9 | 8 | 5 | 5 |
| `P3` | 2 | 8 | 17 | 15 | 7 | 7 |
| `P4` | 3 | 2 | 19 | 16 | 14 | 14 |
| `P5` | 4 | 4 | 23 | 19 | 15 | 15 |

- **Avg TAT** $= 12.80$, **Avg WT** $= 8.20$, **Avg RT** $= 8.20$

---

#### 2. SJF (Non-Preemptive)
At $t=0$: `P1`(0..6). At $t=6$, all of `P2`(3), `P3`(8), `P4`(2), `P5`(4) have arrived $\to$ order: `P4`(2) $\to$ `P2`(3) $\to$ `P5`(4) $\to$ `P3`(8).
```text
Gantt: |  P1  |P4| P2 | P5 |   P3   |
       0      6  8   11   15       23
```
| PID | $AT$ | $BT$ | $CT$ | $TAT$ | $WT$ | $RT$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `P1` | 0 | 6 | 6 | 6 | 0 | 0 |
| `P2` | 1 | 3 | 11 | 10 | 7 | 7 |
| `P3` | 2 | 8 | 23 | 21 | 13 | 13 |
| `P4` | 3 | 2 | 8 | 5 | 3 | 3 |
| `P5` | 4 | 4 | 15 | 11 | 7 | 7 |

- **Avg TAT** $= 10.60$, **Avg WT** $= 6.00$, **Avg RT** $= 6.00$

---

#### 3. SRTF (Preemptive)
- $t=0$: `P1`(rem=6) starts.
- $t=1$: `P2`(3) < `P1`(5) $\to$ preempt `P1`, run `P2` (`1..4`, finishes! At $t=3$, `P4`(2) == `P2` rem(1)? No, `P2` rem=1 < 2).
- $t=4$: Ready `P4`(2), `P5`(4), `P1`(5), `P3`(8) $\to$ run `P4` (`4..6`), then `P5` (`6..10`), then `P1` (`10..15`), then `P3` (`15..23`).
```text
Gantt: |P1| P2 |P4| P5 |  P1  |   P3   |
       0  1    4  6   10     15       23
```
| PID | $AT$ | $BT$ | $CT$ | $TAT$ | $WT$ | $RT$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `P1` | 0 | 6 | 15 | 15 | 9 | 0 |
| `P2` | 1 | 3 | 4 | 3 | 0 | 0 |
| `P3` | 2 | 8 | 23 | 21 | 13 | 13 |
| `P4` | 3 | 2 | 6 | 3 | 1 | 1 |
| `P5` | 4 | 4 | 10 | 6 | 2 | 2 |

- **Avg TAT** $= 9.60$, **Avg WT** $= 5.00$, **Avg RT** $= 3.20$

---

#### 4. Round Robin ($q = 3\text{ ms}$)
- $t=0$: `P1` runs `0..3` (rem=3); `P2`(1), `P3`(2), `P4`(3) arrive $\to$ Queue `[P2, P3, P4, P1]`.
- $t=3$: `P2` runs `3..6` (finishes); `P5`(4) arrives $\to$ Queue `[P3, P4, P1, P5]`.
- $t=6$: `P3` runs `6..9` (rem=5) $\to$ Queue `[P4, P1, P5, P3]`.
- $t=9$: `P4` runs `9..11` (finishes) $\to$ Queue `[P1, P5, P3]`.
- $t=11$: `P1` runs `11..14` (finishes) $\to$ Queue `[P5, P3]`.
- $t=14$: `P5` runs `14..17` (rem=1) $\to$ Queue `[P3, P5]`.
- $t=17$: `P3` runs `17..20` (rem=2) $\to$ Queue `[P5, P3]`.
- $t=20$: `P5` runs `20..21` (finishes), `P3` runs `21..23` (finishes).
```text
Gantt: | P1 | P2 | P3 |P4| P1 | P5 | P3 |P5|P3|
       0    3    6    9  11   14   17   20 21 23
```
| PID | $AT$ | $BT$ | $CT$ | $TAT$ | $WT$ | $RT$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `P1` | 0 | 6 | 14 | 14 | 8 | 0 |
| `P2` | 1 | 3 | 6 | 5 | 2 | 2 |
| `P3` | 2 | 8 | 23 | 21 | 13 | 4 |
| `P4` | 3 | 2 | 11 | 8 | 6 | 6 |
| `P5` | 4 | 4 | 21 | 17 | 13 | 10 |

- **Avg TAT** $= 13.00$, **Avg WT** $= 8.40$, **Avg RT** $= 4.40$

---

#### 5. Preemptive Priority (Lower = Higher Priority)
- $t=0$: `P1`(prio 3) starts.
- $t=1$: `P2`(prio 2) < 3 $\to$ preempt `P1`, run `P2`.
- $t=2$: `P3`(prio 1) < 2 $\to$ preempt `P2`, run `P3` (`2..10`, finishes!).
- $t=10$: Ready `P2`(prio 2, AT=1), `P5`(prio 2, AT=4), `P1`(prio 3), `P4`(prio 4) $\to$ `P2` (`10..12`), then `P5` (`12..16`), then `P1` (`16..21`), then `P4` (`21..23`).
```text
Gantt: |P1|P2|   P3   |P2| P5 |  P1  |P4|
       0  1  2       10 12   16     21 23
```
| PID | $AT$ | $BT$ | $CT$ | $TAT$ | $WT$ | $RT$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `P1` | 0 | 6 | 21 | 21 | 15 | 0 |
| `P2` | 1 | 3 | 12 | 11 | 8 | 0 |
| `P3` | 2 | 8 | 10 | 8 | 0 | 0 |
| `P4` | 3 | 2 | 23 | 20 | 18 | 18 |
| `P5` | 4 | 4 | 16 | 12 | 8 | 8 |

- **Avg TAT** $= 14.40$, **Avg WT** $= 9.80$, **Avg RT** $= 5.20$

---

### Part B: Idle-Gap Edge Case (Non-Preemptive SJF)
Processes: `P1(AT=1, BT=3)`, `P2(AT=6, BT=4)`, `P3(AT=7, BT=2)`.
- $t=0\text{..}1$: Nothing has arrived $\to$ `IDLE`.
- $t=1\text{..}4$: `P1` runs.
- $t=4\text{..}6$: `P2` hasn't arrived yet $\to$ `IDLE`.
- $t=6\text{..}10$: `P2` runs (`P3` arrives at $7$, but SJF is non-preemptive).
- $t=10\text{..}12$: `P3` runs.

```text
Gantt: |IDLE| P1 |IDLE| P2 | P3 |
       0    1    4    6   10   12
```
- `P1`: $TAT=3, WT=0$; `P2`: $TAT=4, WT=0$; `P3`: $TAT=5, WT=3$.
- **Avg TAT** $= 4.00\text{ ms}$, **Avg WT** $= 1.00\text{ ms}$, **CPU Utilization** $= (3+4+2)/12 = 75.00\%$, **Throughput** $= 3/12 = 0.25\text{ proc/ms}$.

## 7. Advantages, Disadvantages & Trade-Offs
- Working through the same dataset across 5 algorithms makes the trade-offs concrete: **SRTF** wins on Avg WT (`5.00`) and Avg RT (`3.20`), **RR** avoids starvation with good Avg RT (`4.40`) at the cost of higher Avg TAT (`13.00`), and **Priority-P** gives `P3` zero wait (`WT=0`) while pushing `P4` to `WT=18`.

## 8. Comparison Table
Summary of Part A (5-process dataset, makespan $= 23\text{ ms}$, throughput $= 0.2174\text{ proc/ms}$):

| Algorithm | Avg TAT | Avg WT | Avg RT | Context Switches |
| :--- | :---: | :---: | :---: | :---: |
| **FCFS** | 12.80 | 8.20 | 8.20 | 4 |
| **SJF (NP)** | 10.60 | 6.00 | 6.00 | 4 |
| **SRTF** | **9.60** | **5.00** | **3.20** | 5 |
| **Round Robin ($q=3$)** | 13.00 | 8.40 | 4.40 | 8 |
| **Priority (Preemptive)** | 14.40 | 9.80 | 5.20 | 6 |

## 9. Real-World Usage
- Capacity planners and embedded systems engineers use Gantt-style timeline analysis (e.g., `trace-cmd` / **KernelShark** / **Perfetto** in Linux) to inspect actual thread wakeups, preemptions, idle gaps, and context-switch overhead on real CPU cores.

## 10. Common Misconceptions
1. **"Turnaround Time is just Completion Time."** — Only when $AT = 0$! Whenever $AT > 0$, you *must* subtract $AT$ ($TAT = CT - AT$).
2. **"CPU Utilization is always 100% in Gantt problems."** — False. If there are idle gaps (when no process has arrived yet) or explicit context-switch overhead, utilization is strictly $< 100\%$.
3. **"Response Time is the end of the first burst."** — False. Response Time uses the **start** of the first execution ($\text{FirstStart} - AT$).

## 11. Quick Revision
- Always check $AT \le t$ before picking a process; if none are ready, insert `IDLE` until the next $AT$.
- Verify $\text{Makespan} = \sum BT + \text{IDLE} + \text{CS overhead}$.
- Never forget to subtract $AT$ in $TAT = CT - AT$ and $RT = FS - AT$.
- In RR, enqueue newly arriving processes at timestamp $t$ *before* re-enqueuing the quantum-expired running process.
- Check $WT \ge RT$ for every single row as a sanity check.
- **1-Minute Spoken Interview Answer:** "When solving CPU scheduling Gantt numericals, I track the ready queue timestamp by timestamp, filtering only processes whose arrival time is at or before the current clock and inserting an IDLE block if the queue is empty. For preemptive algorithms like SRTF or Priority, I check for preemption on every new arrival; for Round Robin, I enqueue new arrivals at timestamp $t$ before re-enqueuing a quantum-expired task. Finally, I compute $TAT = CT - AT$, $WT = TAT - BT$, and $RT = \text{FirstStart} - AT$, and verify that total busy plus idle time equals the final completion time."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why must you subtract Arrival Time when computing Turnaround Time and Response Time?</summary>

- **Concise Answer (2–5 sentences):** Because a process does not exist in the system before its Arrival Time. Measuring from $t = 0$ instead of $AT_i$ would falsely penalize processes that arrived later.
- **Go Deeper:** Similarly, CPU Utilization and Throughput are measured over the schedule makespan (typically $0$ to $\max CT$, or $\min AT$ to $\max CT$ if stated).
- **Likely Follow-Up:** *What if all processes arrive at $t = 0$?* — Then $TAT_i = CT_i$ and $RT_i = FS_i$.
- **Common Trap:** Remembering to subtract $AT$ for $TAT$, then forgetting to subtract $AT$ for $RT$.
</details>

<details>
<summary>2. [Basic] How do you verify your Gantt chart arithmetic in under 15 seconds?</summary>

- **Concise Answer (2–5 sentences):** Sum all Burst Times plus any IDLE/context-switch intervals and confirm the total equals the final timestamp on the Gantt chart. Then check that for every process, $WT \ge RT \ge 0$ and $TAT \ge BT$.
- **Go Deeper:** For non-preemptive schedules, also verify $WT_i = RT_i$ for every process; any mismatch immediately flags a bug in $CT$ or $FS$.
- **Likely Follow-Up:** *What if a process runs in multiple fragments (like in RR)?* — Sum the lengths of all fragments for that PID and verify they equal its $BT_i$.
- **Common Trap:** Skipping the fragment-sum check and miscounting remaining burst time mid-chart.
</details>

<details>
<summary>3. [Intermediate] How does a non-zero context-switch time c = 1 ms change a Round Robin Gantt chart?</summary>

- **Concise Answer (2–5 sentences):** Every time the CPU switches from process $P_i$ to a *different* process $P_j$, you insert a `CS` block of length $c = 1\text{ ms}$ during which neither process advances. No `CS` block is inserted if the same process continues running (e.g., it was the only process in the ready queue).
- **Go Deeper:** Context-switch blocks shift all subsequent $CT$, $TAT$, $WT$, and $RT$ values right, and reduce effective CPU utilization to $\sum BT / (\sum BT + \text{total CS} + \text{IDLE})$.
- **Likely Follow-Up:** *In our `02` note's RR $q=2$ example (`P1[2], P2[2], P3[2], P1[2], P4[1], P2[2], P1[1]`), there are 6 transitions. With $c = 1\text{ ms}$, what is CPU utilization?* — Useful = $12\text{ ms}$, CS = $6\text{ ms}$, total = $18\text{ ms}$ $\implies 12/18 = 66.67\%$.
- **Common Trap:** Adding a context switch before the very first process or after the very last process.
</details>

<details>
<summary>4. [Intermediate] In Round Robin, what happens if a process finishes early (before its quantum expires)?</summary>

- **Concise Answer (2–5 sentences):** The process immediately releases the CPU and exits; the remaining unused portion of its quantum is **not** wasted. The scheduler immediately dispatches the next process from the ready queue and starts a fresh full quantum for it.
- **Go Deeper:** In real OSes, the timer interrupt is reprogrammed for the new process's full quantum upon dispatch.
- **Likely Follow-Up:** *Does an early-finishing process go back to the ready queue?* — No, its remaining burst is 0, so it terminates.
- **Common Trap:** Drawing an `IDLE` gap for the unused portion of the quantum when another process is already waiting in the ready queue.
</details>

<details>
<summary>5. [Intermediate] Why did Preemptive Priority have worse Avg WT (9.80) than FCFS (8.20) in our 5-process example?</summary>

- **Concise Answer (2–5 sentences):** Because the highest-priority job (`P3`, prio 1) also happened to have the **longest** burst time ($BT = 8$), while the lowest-priority job (`P4`, prio 4) had the **shortest** burst time ($BT = 2$). Running a long job ahead of short jobs increases average waiting time.
- **Go Deeper:** Average waiting time is minimized only when priority correlates with *short* bursts (SJF/SRTF), not arbitrary business priorities.
- **Likely Follow-Up:** *Is that a bug in Priority Scheduling?* — No, it's an intentional trade-off: Priority Scheduling optimizes for **urgency** of `P3` (`WT=0`), not average wait.
- **Common Trap:** Assuming Priority Scheduling always beats FCFS on average waiting time.
</details>

<details>
<summary>6. [Intermediate] In non-preemptive SJF, can the CPU stay idle if a process is in the ready queue?</summary>

- **Concise Answer (2–5 sentences):** No. Standard SJF (and FCFS/SRTF/RR) is **work-conserving**: if at least one process is in the ready queue, the CPU never sits idle waiting for a potentially shorter future arrival.
- **Go Deeper:** Non-work-conserving schedulers do exist in specialized networking/real-time systems (e.g., traffic shapers), but standard OS CPU schedulers are work-conserving.
- **Likely Follow-Up:** *Could waiting idle for a short future job ever beat work-conserving SJF?* — Theoretically, if you had clairvoyance and a 1-ms job arrives at $t=0.1$ while a 100-ms job is at $t=0$, idling for $0.1\text{ ms}$ would lower Avg WT—but OS schedulers don't have clairvoyance.
- **Common Trap:** Leaving the CPU idle at $t=0$ waiting for a shorter job that arrives at $t=1$.
</details>

<details>
<summary>7. [Advanced] How do you compute CPU utilization if there are multiple CPU cores?</summary>

- **Concise Answer (2–5 sentences):** For $k$ identical cores over makespan $M$, total available core-time is $k \times M$, so $\text{Utilization} = \frac{\sum \text{Busy time across all cores}}{k \times M} \times 100\%$.
- **Go Deeper:** A multi-core Gantt chart has $k$ parallel rows (one per core). With 2 cores and 1 process of $BT = 10$, makespan is $10$ and utilization is $10 / (2 \times 10) = 50\%$.
- **Likely Follow-Up:** *Can 2 processes ever finish faster on 1 core than 2 cores?* — No (ignoring lock contention/cache thrashing), though lock contention in parallel code can make multi-core execution slower in real life.
- **Common Trap:** Dividing by $M$ instead of $k \times M$ on multi-core problems, yielding $>100\%$ utilization.
</details>

<details>
<summary>8. [Advanced] What is the maximum number of preemptions possible in SRTF with N processes?</summary>

- **Concise Answer (2–5 sentences):** At most $N - 1$ preemptions (excluding the initial dispatch of the first process), because preemption in SRTF can *only* occur when a new process arrives. Since there are $N$ arrivals total and the first arrival starts on an idle CPU, at most $N - 1$ arrivals can trigger a preemption.
- **Go Deeper:** Once all $N$ processes have arrived, SRTF simply finishes them in ascending order of remaining time with zero further preemptions.
- **Likely Follow-Up:** *What about Round Robin?* — Round Robin can have unboundedly many preemptions proportional to $\sum BT_i / q$.
- **Common Trap:** Thinking SRTF can preempt the same two processes back and forth repeatedly.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Compute Avg TAT and Avg WT for **SRTF** on: `P1(AT=0, BT=7)`, `P2(AT=2, BT=4)`, `P3(AT=4, BT=1)`, `P4(AT=5, BT=4)`.

<details>
<summary>Solution</summary>

- `0..2`: `P1` runs (rem=5). At $t=2$, `P2`(4) < `P1`(5) $\to$ run `P2`.
- `2..4`: `P2` runs (rem=2). At $t=4$, `P3`(1) < `P2`(2) $\to$ run `P3`.
- `4..5`: `P3` finishes! At $t=5$, `P4`(4) arrives; ready: `P2`(rem=2), `P4`(4), `P1`(5) $\to$ run `P2` (`5..7`), then `P4` (`7..11`), then `P1` (`11..16`).
- `Gantt`: `P1[0-2] | P2[2-4] | P3[4-5] | P2[5-7] | P4[7-11] | P1[11-16]`
- `P1`: $CT=16, TAT=16, WT=9$
- `P2`: $CT=7, TAT=5, WT=1$
- `P3`: $CT=5, TAT=1, WT=0$
- `P4`: $CT=11, TAT=6, WT=2$
- **Avg TAT** $= 28/4 = 7.00\text{ ms}$, **Avg WT** $= 12/4 = 3.00\text{ ms}$
</details>

## 14. Further Reading
- [OSTEP — Scheduling: Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf)

---
**Navigation:** [Previous: Linux CFS, EEVDF & Real-Time Overview](./04-linux-cfs-and-real-time-overview.md) | [Module Index](./README.md) | [Next: Convoy Effect, Starvation & Aging](./06-convoy-starvation-and-aging.md)
