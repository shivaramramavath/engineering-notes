# CPU Scheduling Criteria

> **Summary:** CPU scheduling criteria are the quantitative metrics—CPU utilization, throughput, turnaround time, waiting time, response time, and fairness—used to evaluate and compare how an operating system's short-term scheduler allocates CPU cores to ready processes or threads.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Processes](../01-processes/README.md), [Threads](../02-threads/README.md) |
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
**CPU scheduling criteria** are the standard performance metrics used by operating systems engineers to measure how well a scheduling algorithm multiplexes CPU cores among competing ready tasks. Every scheduling decision trades off between **system-centric metrics** (maximizing CPU utilization and throughput) and **user-centric metrics** (minimizing turnaround time, waiting time, and response time, while preserving fairness and predictability).

## 2. Why It Exists
Without objective criteria, it is impossible to say whether one scheduler is "better" than another:
- A batch compute cluster wants **maximum throughput** and **high CPU utilization**, even if individual jobs wait a while to start.
- An interactive desktop or mobile OS wants **minimal response time** so UI taps feel instantaneous, even if extra context switches slightly reduce raw throughput.
- A real-time system requires **bounded latency / deadline guarantees** above average throughput.

## 3. Intuition & Analogy
Think of a busy coffee shop with one barista (one CPU core) and a queue of customers (ready processes):
- **CPU Utilization:** What percentage of the hour is the barista actually making coffee rather than standing idle?
- **Throughput:** How many drinks are completed per hour?
- **Turnaround Time:** Total time from when a customer walks in (Arrival Time) until they receive their finished drink (Completion Time).
- **Waiting Time:** Total time the customer spends standing in line *not* being served.
- **Response Time:** Time from when the customer places their order until the barista *first* acknowledges and starts working on it (critical for impatient customers, just like interactive UIs).

## 4. How It Works
A process alternates between **CPU bursts** (executing instructions on a core) and **I/O bursts** (waiting for disk, network, or user input). Scheduling happens when a process transitions between states:

```mermaid
flowchart LR
    A["Process Arrives (AT)"] --> B["Ready Queue (Waiting)"]
    B -->|"First Dispatched (First Start)"| C["Running on CPU (CPU Burst)"]
    C -->|"Preempted / Quantum Expired"| B
    C -->|"I/O Request"| D["Waiting / Blocked (I/O Burst)"]
    D -->|"I/O Complete"| B
    C -->|"Terminates (CT)"| E["Exit"]
```

### Core Formulas
For a process $P_i$ with Arrival Time $AT_i$, Burst Time $BT_i$ (total CPU time required), Completion Time $CT_i$, and First Start Time $FS_i$:

$$\text{Turnaround Time } (TAT_i) = CT_i - AT_i$$

$$\text{Waiting Time } (WT_i) = TAT_i - BT_i$$

$$\text{Response Time } (RT_i) = FS_i - AT_i$$

$$\text{CPU Utilization} = \frac{\text{Total Busy CPU Time}}{\text{Total Schedule Makespan}} \times 100\%$$

$$\text{Throughput} = \frac{N \text{ completed processes}}{\text{Total Schedule Makespan}}$$

> **Note:** For **non-preemptive** schedulers, once a process starts, it runs to completion without interruption, so $WT_i = RT_i$. For **preemptive** schedulers, a process may be paused after starting, so $WT_i \ge RT_i$.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Arrival Time ($AT$)** | The timestamp at which a process enters the ready queue. |
| **Burst Time ($BT$)** | Total CPU execution time the process requires before finishing or blocking for I/O. |
| **Completion Time ($CT$)** | The timestamp at which a process finishes its final CPU burst and exits. |
| **Turnaround Time ($TAT$)** | Total elapsed time from arrival to completion ($CT - AT$), including both waiting and execution. |
| **Waiting Time ($WT$)** | Total time spent sitting in the ready queue waiting for CPU allocation ($TAT - BT$). |
| **Response Time ($RT$)** | Elapsed time from arrival until the process is scheduled for the *very first time* ($FS - AT$). |
| **CPU Utilization** | Fraction of time the CPU is executing useful work rather than idling (or executing context-switch overhead). |
| **Throughput** | Rate of process completion per unit time (e.g., processes/second). |
| **Preemption** | Forcibly interrupting a running process (e.g., on timer tick or higher-priority arrival) to give the CPU to another process. |
| **Dispatcher Latency** | Time taken by the dispatcher to stop one process, switch context, switch to user mode, and jump to the next process. |

## 6. Worked Example / Numerical
Consider 3 processes scheduled using **FCFS** (non-preemptive):

| Process | Arrival Time ($AT$) | Burst Time ($BT$) |
| :--- | :---: | :---: |
| `P1` | 0 ms | 6 ms |
| `P2` | 2 ms | 4 ms |
| `P3` | 4 ms | 2 ms |

**Step 1: Build the Gantt Chart**
- `P1` arrives at `0` and runs for `6 ms`: `0 -> 6`.
- `P2` arrived at `2` and waits until `6`, then runs for `4 ms`: `6 -> 10`.
- `P3` arrived at `4` and waits until `10`, then runs for `2 ms`: `10 -> 12`.

```text
Gantt: |  P1  |  P2  | P3 |
       0      6      10   12
```

**Step 2: Compute Metrics**

| Process | $AT$ | $BT$ | $FS$ | $CT$ | $TAT = CT - AT$ | $WT = TAT - BT$ | $RT = FS - AT$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `P1` | 0 | 6 | 0 | 6 | $6 - 0 = 6$ | $6 - 6 = 0$ | $0 - 0 = 0$ |
| `P2` | 2 | 4 | 6 | 10 | $10 - 2 = 8$ | $8 - 4 = 4$ | $6 - 2 = 4$ |
| `P3` | 4 | 2 | 10 | 12 | $12 - 4 = 8$ | $8 - 2 = 6$ | $10 - 4 = 6$ |

**Step 3: Averages & System Metrics**
- **Average Turnaround Time:** $(6 + 8 + 8) / 3 = 22 / 3 \approx 7.33\text{ ms}$
- **Average Waiting Time:** $(0 + 4 + 6) / 3 = 10 / 3 \approx 3.33\text{ ms}$
- **Average Response Time:** $(0 + 4 + 6) / 3 = 10 / 3 \approx 3.33\text{ ms}$
- **CPU Utilization:** $12 / 12 \times 100\% = 100\%$ (ignoring context-switch overhead)
- **Throughput:** $3 / 12 = 0.25\text{ processes/ms}$ ($250\text{ processes/sec}$)

## 7. Advantages, Disadvantages & Trade-Offs
- **Throughput vs. Response Time:** Tiny time quanta improve response time for interactive tasks, but frequent context switches burn CPU cycles in kernel overhead, lowering both effective CPU utilization and throughput.
- **Average Waiting Time vs. Fairness (Starvation):** Algorithms like SJF/SRTF minimize average waiting time, but can starve long jobs indefinitely if short jobs keep arriving.
- **Preemptive vs. Non-Preemptive:** Preemptive scheduling guarantees bounded response time and prevents one runaway CPU-bound task from monopolizing a core, at the cost of context-switch overhead and race-condition/locking complexity inside the kernel.

## 8. Comparison Table
| Criterion | Optimization Goal | Perspective | Typical Workload Priority |
| :--- | :--- | :--- | :--- |
| **CPU Utilization** | Maximize ($\to 100\%$) | System | Servers, cloud compute |
| **Throughput** | Maximize | System | Batch processing, CI/CD runners |
| **Turnaround Time** | Minimize | User / Batch | Compilation, data pipelines |
| **Waiting Time** | Minimize | User / Scheduler | General-purpose OS |
| **Response Time** | Minimize | User / Interactive | Desktops, mobile UI, web APIs |
| **Fairness / Variance** | Minimize variance | Multi-tenant | Shared servers, Linux CFS/EEVDF |

## 9. Real-World Usage
- **Linux (`CFS` / `EEVDF`):** Optimizes for **fairness** and **low response/tail latency** using virtual runtime (`vruntime`) and virtual deadlines rather than raw batch throughput.
- **Web / API Servers (e.g., Nginx, Go runtime):** Optimize **p99 response time** (tail latency) rather than just average turnaround time, because a few slow responses degrade user experience.
- **HPC / Batch Schedulers (e.g., Slurm):** Optimize **throughput** and **cluster utilization** over individual interactive response time.

## 10. Common Misconceptions
1. **"Waiting Time and Response Time are the same."** — False. They are equal *only* in non-preemptive scheduling. In preemptive scheduling (e.g., Round Robin), a process may start immediately ($RT = 0$) and still accumulate significant waiting time across multiple ready-queue cycles.
2. **"100% CPU utilization is always ideal."** — False. Near-100% utilization often causes queueing delay to spike non-linearly (Little's Law / $M/M/1$ queue behavior), destroying response time.
3. **"Minimizing Turnaround Time always minimizes Response Time."** — False. Round Robin improves Response Time compared to FCFS/SJF, yet often *increases* Average Turnaround Time because processes finish later due to time-slicing.

## 11. Quick Revision
- **CPU Utilization** and **Throughput** are system-oriented metrics to **maximize**; **TAT**, **WT**, and **RT** are user-oriented metrics to **minimize**.
- $TAT = CT - AT$, $WT = TAT - BT$, and $RT = \text{FirstStart} - AT$.
- Waiting time counts *only* time spent in the **ready queue**, never time spent blocked on I/O.
- Non-preemptive scheduling $\implies WT = RT$; preemptive scheduling $\implies WT \ge RT$.
- Scheduling is always a trade-off: **latency vs. throughput** and **efficiency vs. fairness**.
- **1-Minute Spoken Interview Answer:** "CPU scheduling criteria are the metrics we use to judge how well the OS allocates CPU cores. System-centric metrics are CPU utilization—keeping the core busy—and throughput—jobs completed per second—which we want to maximize. User-centric metrics are turnaround time (total time from arrival to completion), waiting time (time spent idle in the ready queue), and response time (time from arrival to first execution), which we want to minimize. In practice, there's a fundamental trade-off: optimizing for response time with frequent preemption improves interactivity but adds context-switch overhead that reduces throughput, while optimizing strictly for average waiting time can starve long-running jobs."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Turnaround Time, Waiting Time, and Response Time?</summary>

- **Concise Answer (2–5 sentences):** Turnaround Time is the total time from when a process arrives in the ready queue until it completes ($CT - AT$). Waiting Time is the subset of Turnaround Time spent sitting in the ready queue waiting for CPU allocation ($TAT - BT$). Response Time is the time from arrival until the process gets the CPU for the very first time ($FS - AT$).
- **Go Deeper:** For interactive applications (like a text editor or web server), users care far more about Response Time than Turnaround Time—they want immediate feedback, not necessarily instant completion of a background job.
- **Likely Follow-Up:** *When are Waiting Time and Response Time identical?* — In non-preemptive scheduling, because once a process starts executing, it never returns to the ready queue before finishing.
- **Common Trap:** Subtracting I/O time from Turnaround Time incorrectly, or forgetting that Waiting Time excludes both CPU execution time and I/O wait time.
</details>

<details>
<summary>2. [Basic] Why does CPU scheduling occur when a process transitions between states?</summary>

- **Concise Answer (2–5 sentences):** A scheduler only needs to make a decision when the currently running process stops using the CPU or a new higher-priority candidate becomes ready. Specifically, scheduling occurs when a process switches from Running to Waiting (I/O), Running to Terminated, Running to Ready (preemption/interrupt), or Waiting to Ready (I/O completion).
- **Go Deeper:** The first two transitions (Running $\to$ Waiting and Running $\to$ Terminated) are **non-preemptive** because the process voluntarily yields the core. The last two require **preemptive** capability in the kernel.
- **Likely Follow-Up:** *What component actually performs the switch once the scheduler picks a process?* — The **dispatcher**, which saves the old PCB/context, loads the new one, switches to user mode, and jumps to the new program counter.
- **Common Trap:** Saying scheduling happens only when a process terminates; in modern OSes, timer interrupts trigger scheduling every few milliseconds.
</details>

<details>
<summary>3. [Basic] What is the difference between a CPU-bound and an I/O-bound process?</summary>

- **Concise Answer (2–5 sentences):** A CPU-bound process spends most of its time performing computations and has long CPU bursts with infrequent I/O. An I/O-bound process has many short CPU bursts separated by frequent waits for disk, network, or user input.
- **Go Deeper:** Good schedulers favor I/O-bound processes (giving them high priority or quick dispatch) so they can issue their next I/O request promptly, keeping both the CPU and I/O devices busy concurrently.
- **Likely Follow-Up:** *What happens if a CPU-bound process runs non-preemptively ahead of several I/O-bound processes?* — The **convoy effect**: I/O devices sit idle while short I/O-bound tasks wait behind one long CPU burst.
- **Common Trap:** Assuming I/O-bound processes need *more* total CPU time; they actually need *less* CPU time per burst, just lower latency to start that burst.
</details>

<details>
<summary>4. [Intermediate] Why is minimizing average waiting time not always the best goal for a general-purpose OS?</summary>

- **Concise Answer (2–5 sentences):** Minimizing average waiting time (which SJF/SRTF achieves) ignores variance and fairness. It can cause **starvation** for long-running processes if short processes continuously arrive, and it requires knowing or estimating future CPU burst lengths.
- **Go Deeper:** A general-purpose OS must bound **tail latency** (e.g., p99 response time) and guarantee **progress** for every runnable thread. That is why modern kernels like Linux use fair-share / virtual-deadline schedulers (CFS / EEVDF) rather than pure SJF.
- **Likely Follow-Up:** *How can you prevent starvation in priority or SJF-like schedulers?* — **Aging**, which gradually increases the priority of waiting processes over time.
- **Common Trap:** Claiming SJF is used directly in Linux or Windows as the primary interactive scheduler.
</details>

<details>
<summary>5. [Intermediate] How does context-switch overhead affect CPU utilization and throughput?</summary>

- **Concise Answer (2–5 sentences):** Every context switch consumes CPU cycles in kernel mode to save/restore registers, flush or tag TLB entries (if switching address spaces), and warm up CPU caches—without advancing user code. If the time quantum is too small, context-switch overhead dominates, dropping both effective CPU utilization and throughput.
- **Go Deeper:** If a time quantum is $q = 10\text{ ms}$ and context switch time is $c = 1\text{ ms}$, at least $\frac{1}{10+1} \approx 9.1\%$ of CPU time is lost purely to switching. In reality, cold L1/L2 cache misses after a switch add even more indirect overhead.
- **Likely Follow-Up:** *What is a good rule of thumb for choosing a time quantum?* — It should be large compared to context-switch time (e.g., $10\text{–}100\times$ larger) and large enough that most interactive CPU bursts (~80%) finish within one quantum.
- **Common Trap:** Ignoring cache pollution and thinking context-switch cost is only the few microseconds to copy registers.
</details>

<details>
<summary>6. [Intermediate] Can Response Time ever be larger than Waiting Time?</summary>

- **Concise Answer (2–5 sentences):** No. By definition, Waiting Time is the *total* time a process spends in the ready queue before completion, which includes the initial wait before its first execution ($RT$) plus any subsequent ready-queue waits after preemptions. Therefore, $RT \le WT$ always holds.
- **Go Deeper:** Mathematically, $WT = RT + \text{(all subsequent ready-queue waits)}$. For non-preemptive algorithms, subsequent waits are zero, so $WT = RT$.
- **Likely Follow-Up:** *Give a quick example where $WT > RT$.* — In Round Robin ($q = 2$), `P1` arrives at $t=0$ and starts at $t=0$ ($RT = 0$), gets preempted at $t=2$, waits until $t=6$ to resume, so $WT \ge 4 > RT$.
- **Common Trap:** Confusing Waiting Time with "time spent waiting for I/O" (which is *not* counted in $WT$).
</details>

<details>
<summary>7. [Advanced] Why do interactive systems optimize for tail latency (p95/p99 response time) rather than mean response time?</summary>

- **Concise Answer (2–5 sentences):** Mean response time can look healthy even when 5% of requests experience massive stalls (high variance). In interactive UIs and distributed microservices, a single slow sub-request or frame drop ruins the user experience or triggers cascading timeouts.
- **Go Deeper:** In a fan-out microservice architecture where one user request calls 20 backend services, the probability that *at least one* call hits the 99th-percentile latency is $1 - 0.99^{20} \approx 18.2\%$. Thus, tail response time directly determines perceived system speed.
- **Likely Follow-Up:** *Which scheduling disciplines help reduce tail latency?* — Processor sharing / fair queuing (like CFS/EEVDF) and shortest-remaining-processing-time (when burst sizes are known and bounded) prevent head-of-line blocking by long tasks.
- **Common Trap:** Assuming a low average waiting time implies predictable response times for all processes.
</details>

<details>
<summary>8. [Advanced] Explain Little's Law in the context of CPU ready-queue scheduling.</summary>

- **Concise Answer (2–5 sentences):** Little's Law states $L = \lambda W$, where $L$ is the average number of processes in the ready queue, $\lambda$ is the arrival rate (equal to throughput in steady state), and $W$ is the average waiting time. It shows that if the arrival rate approaches system capacity, queue length and waiting time grow rapidly.
- **Go Deeper:** Little's Law holds regardless of the arrival distribution or scheduling discipline, provided the system is stable ($\lambda < \mu$, where $\mu$ is service rate). It explains why pushing CPU utilization to 99% causes waiting times ($W$) to explode.
- **Likely Follow-Up:** *If a system processes 100 jobs/sec and there are 5 jobs in the ready queue on average, what is the average waiting time?* — $W = L / \lambda = 5 / 100 = 0.05\text{ s} = 50\text{ ms}$.
- **Common Trap:** Applying Little's Law to an overloaded system ($\lambda > \mu$) where queue length grows unboundedly and steady state does not exist.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A process `P1` arrives at $t = 3\text{ ms}$, requires $BT = 7\text{ ms}$ of CPU time, first runs at $t = 5\text{ ms}$, gets preempted at $t = 8\text{ ms}$, resumes at $t = 12\text{ ms}$, and finishes at $t = 16\text{ ms}$. Compute `CT`, `TAT`, `WT`, and `RT`.

<details>
<summary>Solution</summary>

- $CT = 16\text{ ms}$
- $TAT = CT - AT = 16 - 3 = 13\text{ ms}$
- $WT = TAT - BT = 13 - 7 = 6\text{ ms}$ (Check: waited $5-3 = 2\text{ ms}$ initially + $12-8 = 4\text{ ms}$ after preemption = $6\text{ ms}$)
- $RT = FS - AT = 5 - 3 = 2\text{ ms}$
</details>

**Problem 2:** Over a $500\text{ ms}$ window, a single-core CPU completes 25 processes and spends $40\text{ ms}$ idle and $10\text{ ms}$ performing context switches. What are the effective CPU utilization and throughput?

<details>
<summary>Solution</summary>

- Useful CPU time = $500 - 40 - 10 = 450\text{ ms}$
- Effective CPU Utilization = $450 / 500 \times 100\% = 90\%$ (Gross non-idle utilization = $460 / 500 = 92\%$)
- Throughput = $25 / 0.5\text{ s} = 50\text{ processes/sec}$
</details>

## 14. Further Reading
- [Operating Systems: Three Easy Pieces (OSTEP) — Scheduling: Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf)
- [Linux Kernel Documentation — Scheduler Overview](https://docs.kernel.org/scheduler/index.html)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: FCFS, SJF & SRTF](./01-fcfs-sjf-srtf.md)
