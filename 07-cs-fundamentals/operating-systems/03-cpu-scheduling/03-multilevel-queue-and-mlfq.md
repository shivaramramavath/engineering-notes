# Multilevel Queue (MLQ) and Multilevel Feedback Queue (MLFQ)

> **Summary:** Multilevel Queue (MLQ) partitions processes permanently into separate priority queues by class, while Multilevel Feedback Queue (MLFQ) dynamically moves processes between queues based on observed CPU burst behavior to simultaneously optimize response time and turnaround time without knowing burst lengths upfront.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Round Robin & Priority Scheduling](./02-round-robin-and-priority.md) |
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
- **Multilevel Queue (MLQ):** Splits the ready queue into multiple fixed queues (e.g., *System*, *Interactive*, *Batch*), where each queue can have its own internal scheduling algorithm (RR or FCFS), and processes **never move** between queues.
- **Multilevel Feedback Queue (MLFQ):** A dynamic multi-queue scheduler that **observes** how processes behave at runtime: new or short-burst interactive tasks stay in high-priority queues (small quanta), while CPU-heavy tasks that exhaust their quanta are **demoted** to lower-priority queues (larger quanta), with periodic **priority boosts** to prevent starvation.

## 2. Why It Exists
Real OS workloads mix interactive tasks (need low response time) and batch tasks (need low overhead, high throughput), and the OS does **not** know future burst lengths in advance:
- **MLQ** handles known static classes cleanly (e.g., kernel threads vs. user batch jobs).
- **MLFQ** solves the "how do we approximate SJF/SRTF without knowing burst lengths, while keeping interactive response fast and preventing starvation?" problem.

## 3. Intuition & Analogy
Imagine a customer support center with 3 tiers:
- **MLQ:** VIP customers always go to Tier 1, regular customers to Tier 2, free users to Tier 3—nobody ever switches tiers.
- **MLFQ:** Every new caller starts at the Express Desk (Tier 1, 2-minute limit). If their issue is solved in under 2 minutes (short interactive task), they leave happy! If they need more time, they are moved to Tier 2 (4-minute limit), and if they are a huge complex case, to Tier 3 (long-running batch desk). Every hour, anyone still waiting in Tier 3 gets bumped back to Tier 1 so nobody is forgotten forever.

## 4. How It Works

```mermaid
flowchart TD
    New["New Process Arrives"] --> Q0["Q0: Highest Priority (RR, q = 2 ms)"]
    Q0 -->|"Uses full q (CPU-bound)"| Q1["Q1: Medium Priority (RR, q = 4 ms)"]
    Q1 -->|"Uses full q (CPU-bound)"| Q2["Q2: Lowest Priority (FCFS / large q)"]
    Q0 -->|"Yields / I/O before q"| Q0
    Boost["Periodic Priority Boost (every S ms)"] -.->|"Move all jobs up"| Q0
```

### The 5 Classic MLFQ Rules (OSTEP)
1. **Rule 1:** If $\text{Priority}(A) > \text{Priority}(B)$, $A$ runs ($B$ doesn't).
2. **Rule 2:** If $\text{Priority}(A) = \text{Priority}(B)$, $A$ and $B$ run in **Round Robin**.
3. **Rule 3:** When a job enters the system, it is placed at the **highest priority** (topmost queue, assuming it might be short/interactive).
4. **Rule 4 (Anti-Gaming):** Once a job uses up its **total time allotment** at a given level (regardless of how many times it yielded for I/O), its priority is **reduced** (demoted one queue).
5. **Rule 5 (Anti-Starvation):** After some time period $S$, **move all jobs** in the system back to the topmost queue (priority boost).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Inter-Queue Scheduling** | Policy deciding which queue gets the CPU (strict fixed priority, or weighted time-slicing like 80%/20%). |
| **Intra-Queue Scheduling** | Policy deciding which process runs *within* a single queue (e.g., RR in Q0/Q1, FCFS in Q2). |
| **Demotion** | Moving a process to a lower-priority queue after it exhausts its time allotment/quantum. |
| **Priority Boost** | Periodically moving all waiting processes back to the top queue to prevent starvation and adapt to phase changes. |
| **Scheduler Gaming** | Tricking a naive MLFQ by issuing a tiny I/O right before quantum expiry to stay in the top queue indefinitely. |
| **Time Allotment** | Total CPU budget a process is allowed at a queue level across one or more bursts before demotion (Rule 4). |

## 6. Worked Example / Numerical
Consider an **MLFQ** with 3 queues:
- `Q0` (highest): Round Robin, $q = 2\text{ ms}$
- `Q1` (medium): Round Robin, $q = 4\text{ ms}$
- `Q2` (lowest): FCFS

Processes: `P1(AT=0, BT=7)`, `P2(AT=1, BT=3)`, `P3(AT=2, BT=1)`. (Higher queue strictly preempts lower queue; demoted jobs go to the tail of the next queue.)

**Step-by-Step Trace:**
- $t=0$: `P1` arrives in `Q0`. Runs `0..2` (uses full $q=2$, rem=5) $\to$ **demoted to `Q1`**.
  - Meanwhile, `P2`(1) and `P3`(2) arrived in `Q0`! So `Q0 = [P2, P3]`, `Q1 = [P1]`.
- $t=2$: `Q0` is non-empty $\to$ `P2` runs `2..4` (uses full $q=2$, rem=1) $\to$ **demoted to `Q1`**. `Q0 = [P3]`, `Q1 = [P1, P2]`.
- $t=4$: `Q0` has `P3` $\to$ `P3` runs `4..5` (rem=0, **finishes!**).
- $t=5$: `Q0` is empty; pick from `Q1 = [P1, P2]`. `P1` runs `5..9` (uses full $q=4$, rem=1) $\to$ **demoted to `Q2`**.
- $t=9$: `P2` runs from `Q1` for `9..10` (rem=0, **finishes!**).
- $t=10$: `Q0, Q1` empty; `P1` runs from `Q2` for `10..11` (rem=0, **finishes!**).

```text
Gantt: | P1 | P2 |P3|  P1  |P2|P1|
       0    2    4  5      9  10 11
```

| Process | $AT$ | $BT$ | $CT$ | $TAT$ | $WT$ | $RT$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `P1` | 0 | 7 | 11 | 11 | 4 | 0 |
| `P2` | 1 | 3 | 10 | 9 | 6 | 1 |
| `P3` | 2 | 1 | 5 | 3 | 2 | 2 |

- **Avg TAT** $= 23/3 \approx 7.67\text{ ms}$, **Avg WT** $= 12/3 = 4.00\text{ ms}$, **Avg RT** $= 3/3 = 1.00\text{ ms}$.
- Notice how `P3` (shortest job, $BT=1$) finished in `Q0` without waiting behind `P1`'s remaining 5 ms!

## 7. Advantages, Disadvantages & Trade-Offs
- **MLQ:** Simple and predictable separation of workload classes, but inflexible—if a batch process suddenly becomes interactive, it cannot move up, and lower queues can starve unless given guaranteed CPU slices.
- **MLFQ:** Best-of-both-worlds behavior (low RT for interactive jobs + good TAT like SJF without burst prediction). Trade-off is **configuration complexity** (number of queues, quanta per queue, boost interval $S$, allotment tracking).

## 8. Comparison Table
| Feature | Multilevel Queue (MLQ) | Multilevel Feedback Queue (MLFQ) |
| :--- | :--- | :--- |
| **Queue Movement** | Fixed (processes never move) | Dynamic (demotion & priority boost) |
| **Burst Knowledge Needed?** | Static class known at creation | None (learns behavior at runtime) |
| **Starvation Risk** | High (unless inter-queue time-slicing) | Prevented by periodic priority boost |
| **Phase-Change Adaptation** | Poor | Good (via priority boost) |
| **Tuning Complexity** | Low–Moderate | High (queues, quanta, $S$, allotments) |

## 9. Real-World Usage
- **Windows Scheduler:** Uses a 32-level multilevel feedback-style priority scheduler (`0..15` variable/dynamic levels, `16..31` real-time). Threads dynamically drop priority on quantum expiration and receive temporary priority boosts on I/O completion or foreground window focus.
- **FreeBSD ULE & Classic BSD/Solaris Schedulers:** Built on multi-queue feedback principles.
- **macOS (XNU) / QoS Classes:** Combines QoS classes (User-Interactive, User-Initiated, Utility, Background) with dynamic priority decay/boosts.

## 10. Common Misconceptions
1. **"In MLFQ, a process that yields for I/O before its quantum expires should always stay at the top queue."** — Dangerous! In naive MLFQ, that rule lets a malicious or quirky program issue a 1-byte I/O at 99% of every quantum and monopolize the top queue. Modern Rule 4 tracks *cumulative* allotment at each level.
2. **"Lower queues in MLFQ must use smaller quanta."** — Opposite! Higher queues use **smaller** quanta (fast interactive response), while lower queues use **larger** quanta (fewer context switches for CPU-bound batch jobs).
3. **"MLFQ is obsolete because of Linux CFS."** — False. Windows and FreeBSD still use MLFQ variants, and the core idea (give short/interactive bursts fast dispatch while throttling CPU hogs) underpins modern schedulers.

## 11. Quick Revision
- **MLQ** = fixed queues, no movement between queues; **MLFQ** = dynamic queues with demotion and priority boost.
- Top queues have **highest priority** and **smallest quanta**; bottom queues have **lowest priority** and **largest quanta** (or FCFS).
- Every new job starts in the **top queue** (optimistically assumed short/interactive).
- **Rule 4** (cumulative time allotment per level) prevents scheduler gaming via frequent I/O.
- **Rule 5** (periodic priority boost every $S$ ms) prevents starvation and lets CPU-bound jobs that become interactive recover.
- **1-Minute Spoken Interview Answer:** "A Multilevel Queue partitions processes permanently into separate priority queues—like system, interactive, and batch—each with its own scheduling policy. A Multilevel Feedback Queue improves on this by letting processes move dynamically between queues based on observed behavior. New jobs start in the highest-priority queue with a small time quantum; if they finish or yield quickly, they get fast interactive response, whereas CPU-bound jobs that burn through their quantum get demoted to lower-priority queues with larger quanta. To prevent starvation and handle phase changes, MLFQ periodically boosts all jobs back to the top queue, and tracks total time allotment per level so jobs can't game the scheduler with tiny I/O calls."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the fundamental difference between MLQ and MLFQ?</summary>

- **Concise Answer (2–5 sentences):** In MLQ, a process is permanently assigned to one queue upon creation and never moves between queues. In MLFQ, processes dynamically move between queues based on their runtime CPU usage—demoted when they consume too much CPU and boosted back up periodically.
- **Go Deeper:** This makes MLFQ adaptive: it doesn't require the user or programmer to label jobs correctly upfront, and it handles jobs that switch between CPU-bound and I/O-bound phases.
- **Likely Follow-Up:** *When is MLQ still useful?* — When strict isolation between known classes is desired, such as separating hard real-time kernel tasks from user-space batch jobs.
- **Common Trap:** Saying the difference is that MLFQ uses Round Robin while MLQ uses FCFS; both can use RR/FCFS inside their queues.
</details>

<details>
<summary>2. [Basic] Why do higher-priority queues in MLFQ have smaller time quanta than lower-priority queues?</summary>

- **Concise Answer (2–5 sentences):** High-priority queues serve interactive and short-burst tasks that need quick response time and usually finish within a few milliseconds. Lower-priority queues hold long-running CPU-bound tasks, so giving them larger quanta reduces context-switch overhead and improves throughput.
- **Go Deeper:** Typically quanta double at each lower level (e.g., $8\text{ ms} \to 16\text{ ms} \to 32\text{ ms} \to \text{FCFS}$).
- **Likely Follow-Up:** *What happens if a CPU-bound job in Q2 is running when a new job arrives in Q0?* — `Q0` strictly preempts `Q2`, so the new job runs immediately.
- **Common Trap:** Reversing the order and giving the top queue the largest quantum.
</details>

<details>
<summary>3. [Intermediate] How can a process "game" a naive MLFQ scheduler, and how does MLFQ prevent it?</summary>

- **Concise Answer (2–5 sentences):** In a naive MLFQ that resets a process's priority whenever it yields for I/O before its quantum expires, a CPU-heavy process can issue a dummy I/O (like reading 1 byte from `/dev/null`) at 99% of its quantum, stay in the top queue forever, and starve other jobs. MLFQ prevents this by tracking **total time allotment** at a queue level rather than resetting the counter on each I/O yield.
- **Go Deeper:** Once the cumulative CPU time spent at queue $k$ reaches the allotment limit, the process is demoted to queue $k+1$ even if it yielded multiple times.
- **Likely Follow-Up:** *Does this hurt legitimate interactive apps?* — No, as long as the allotment is comfortably larger than a typical interactive burst (e.g., a few tens of milliseconds).
- **Common Trap:** Thinking the periodic priority boost is what stops gaming—it's cumulative allotment tracking (Rule 4); the boost (Rule 5) stops *starvation*.
</details>

<details>
<summary>4. [Intermediate] What problem does the periodic priority boost (Rule 5) solve in MLFQ?</summary>

- **Concise Answer (2–5 sentences):** It solves two problems: **starvation** of CPU-bound jobs in lower queues when interactive jobs keep arriving, and **phase changes** when a formerly CPU-bound job becomes interactive (e.g., waiting on user input after loading data).
- **Go Deeper:** Without a boost, a process that started with a 2-second initialization burst would be stuck in the bottom queue forever, even after it transitions into an interactive UI loop.
- **Likely Follow-Up:** *What is the trade-off in choosing the boost interval $S$?* — OSTEP calls $S$ a "voo-doo constant": if $S$ is too small, CPU-bound jobs hog the top queue and hurt interactivity; if $S$ is too large, low-priority jobs starve.
- **Common Trap:** Confusing priority boost with aging—priority boost resets *all* jobs to the top queue at once, whereas aging gradually increments individual waiting jobs' priorities.
</details>

<details>
<summary>5. [Intermediate] In MLQ, how do you prevent low-priority queues from starving without moving processes between queues?</summary>

- **Concise Answer (2–5 sentences):** Instead of strict fixed priority between queues, the scheduler can use **weighted time-slicing** across queues—for example, giving the foreground/interactive queue 80% of CPU time and the background/batch queue 20% of CPU time.
- **Go Deeper:** This guarantees a minimum bandwidth floor for lower queues while still prioritizing interactive responsiveness.
- **Likely Follow-Up:** *Compare that to strict priority.* — Strict priority gives lower queues 0% CPU whenever higher queues are runnable, which risks indefinite starvation.
- **Common Trap:** Assuming MLQ *must* use strict priority between queues.
</details>

<details>
<summary>6. [Intermediate] Why does MLFQ place newly arrived processes in the topmost queue?</summary>

- **Concise Answer (2–5 sentences):** Because the scheduler doesn't know if a new process is a short interactive task or a long CPU-bound task. Placing it at the top gives short jobs immediate SJF-like completion; if it turns out to be long, it quickly burns its small quantum and sinks to lower queues.
- **Go Deeper:** This optimistic placement is what allows MLFQ to approximate SJF/SRTF without needing future burst-time knowledge.
- **Likely Follow-Up:** *What if a process forks many short-lived child processes?* — Each child starts at the top, which can still crowd the top queue if a fork-bomb or heavy build runs; OSes mitigate this with cgroups/fair-share limits.
- **Common Trap:** Thinking new processes start at the bottom and "earn" their way up.
</details>

<details>
<summary>7. [Advanced] Compare MLFQ with Linux CFS/EEVDF in terms of tuning and fairness.</summary>

- **Concise Answer (2–5 sentences):** MLFQ requires tuning multiple interdependent parameters (number of queues, quantum per level, allotment, boost interval $S$) and offers only coarse-grained fairness. Linux CFS/EEVDF replaces discrete queues with a continuous virtual-time / virtual-deadline model weighted by `nice` values, achieving proportional fairness with far fewer ad-hoc constants.
- **Go Deeper:** In CFS/EEVDF, an interactive task that sleeps on I/O naturally falls behind in `vruntime` and gets dispatched promptly on wakeup without needing explicit "queues" or "boost timers."
- **Likely Follow-Up:** *Why do Windows and FreeBSD still use MLFQ-style schedulers successfully?* — With carefully tuned boosts (e.g., foreground/I/O boosts), MLFQ gives very crisp desktop UI responsiveness and low lock contention via per-CPU/per-priority bitmaps.
- **Common Trap:** Claiming MLFQ is always slower than CFS; bitmap-based MLFQ lookup is $O(1)$ whereas CFS's red-black tree is $O(\log n)$.
</details>

<details>
<summary>8. [Advanced] In an MLFQ numerical, what happens if a lower-queue process is running and a new process arrives in Q0?</summary>

- **Concise Answer (2–5 sentences):** `Q0` immediately preempts the lower-queue process. The preempted process is placed back into its own queue (either at the tail, or at the front with its remaining quantum preserved, depending on the specific MLFQ variant—always state your assumption).
- **Go Deeper:** Preserving remaining quantum (or remaining allotment) ensures a process isn't unfairly penalized or demoted just because it was interrupted by a higher-priority arrival.
- **Likely Follow-Up:** *Does preemption happen on every tick or immediately on arrival?* — Immediately on arrival (via interrupt/wakeup) in preemptive kernels, or at the next timer tick in tick-driven simulators.
- **Common Trap:** Demoting a process that was preempted by a higher queue before its quantum expired.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Design an MLFQ with 3 queues: `Q0` (RR $q=4$), `Q1` (RR $q=8$), `Q2` (FCFS). A process `P1` arrives at $t=0$ with total CPU burst $15\text{ ms}$ (no other processes). Trace which queue `P1` is in at $t=0, 4, 12, 15$.

<details>
<summary>Solution</summary>

- $t=0\text{..}4$: `P1` runs in `Q0` ($4\text{ ms}$), remaining = $11\text{ ms}$ $\to$ demoted to `Q1`.
- $t=4\text{..}12$: `P1` runs in `Q1` ($8\text{ ms}$), remaining = $3\text{ ms}$ $\to$ demoted to `Q2`.
- $t=12\text{..}15$: `P1` runs in `Q2` ($3\text{ ms}$) and completes at $t=15$.
</details>

## 14. Further Reading
- [OSTEP — Scheduling: The Multi-Level Feedback Queue (MLFQ)](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-mlfq.pdf)

---
**Navigation:** [Previous: Round Robin & Priority Scheduling](./02-round-robin-and-priority.md) | [Module Index](./README.md) | [Next: Linux CFS, EEVDF & Real-Time Overview](./04-linux-cfs-and-real-time-overview.md)
