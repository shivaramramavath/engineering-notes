# Linux CFS, EEVDF, and Real-Time Scheduling Overview

> **Summary:** Linux schedules normal tasks using proportional-share virtual-time scheduling—historically the Completely Fair Scheduler (CFS) and, since Linux 6.6, the Earliest Eligible Virtual Deadline First (EEVDF) scheduler—while real-time tasks run under higher-priority `SCHED_FIFO`, `SCHED_RR`, or `SCHED_DEADLINE` classes.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Multilevel Queue & MLFQ](./03-multilevel-queue-and-mlfq.md) |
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
Linux uses a **modular scheduling class** hierarchy (evaluated in strict order of precedence):
1. **Deadline (`SCHED_DEADLINE`):** Earliest Deadline First (EDF) with Constant Bandwidth Server (CBS) for hard/soft periodic real-time tasks.
2. **Real-Time (`SCHED_FIFO`, `SCHED_RR`):** Static priorities `1..99` that always preempt normal user tasks.
3. **Fair / Normal (`SCHED_NORMAL` / `SCHED_OTHER`, `SCHED_BATCH`, `SCHED_IDLE`):**
   - **CFS (Completely Fair Scheduler, Linux 2.6.23–6.5):** Picks the runnable task with the smallest **virtual runtime (`vruntime`)** stored in a time-ordered red-black tree.
   - **EEVDF (Earliest Eligible Virtual Deadline First, Linux 6.6+):** Replaces CFS's ad-hoc latency-nice heuristics with a mathematically grounded **eligible** + **earliest virtual deadline** selector on the same `vruntime` red-black tree.

## 2. Why It Exists
- **Why CFS replaced O(1) MLFQ (2007):** The older Linux $O(1)$ scheduler relied on complex interactive heuristics that broke under workloads like audio/video or heavy compiles. CFS modeled an **ideal multi-tasking CPU** where $N$ equal-weight tasks each receive $1/N$ of the CPU.
- **Why EEVDF replaced CFS (Linux 6.6, 2023):** CFS had no clean way to express *latency sensitivity* separately from *CPU bandwidth weight* (`nice`), leading to ad-hoc patches (`WAKEUP_PREEMPTION`, `latency_nice`). EEVDF lets a task request a shorter **time slice** (yielding an earlier virtual deadline) without stealing extra long-term CPU share.

## 3. Intuition & Analogy
- **CFS:** Imagine $N$ runners on a track where each runner's stopwatch (`vruntime`) ticks slower if they have a heavier weight (lower `nice` value). At every step, the coach lets whichever runner is **farthest behind** on their stopwatch run next.
- **EEVDF:** Same fair track, except now each runner also has a **lap target (slice)** and a **deadline** (`vruntime + weighted_slice`). Only runners who aren't ahead of the pack (**eligible**) can be picked, and among eligible runners, the coach picks the one with the **earliest deadline**—letting short-slice interactive tasks finish quickly without giving them more total track time.

## 4. How It Works

### Linux Scheduling Class Hierarchy
```mermaid
flowchart TD
    Pick["pick_next_task()"] --> DL{"SCHED_DEADLINE runnable?"}
    DL -->|Yes| RunDL["Run EDF / CBS task"]
    DL -->|No| RT{"SCHED_FIFO / SCHED_RR runnable?"}
    RT -->|Yes| RunRT["Run highest-prio RT task (1..99)"]
    RT -->|No| Fair{"Fair class (CFS / EEVDF) runnable?"}
    Fair -->|Yes| RunFair["CFS: min vruntime | EEVDF: min virtual deadline among eligible"]
    Fair -->|No| Idle["SCHED_IDLE / CPU idle (halt)"]
```

### CFS vs. EEVDF Mechanics
1. **Virtual Runtime (`vruntime`):**
   $$\Delta \text{vruntime} = \Delta t_{\text{actual}} \times \frac{\text{weight}_0}{\text{weight}_i}$$
   where $\text{weight}_0 = 1024$ (`nice = 0`). Lower `nice` (higher priority, e.g., `nice = -5`) gives a larger weight, so `vruntime` grows **more slowly**, earning more physical CPU time.
2. **CFS Selection:** Maintain runnable tasks in a **red-black tree** keyed by `vruntime` ($O(\log N)$ insert/delete, $O(1)$ leftmost cached pointer). Always pick the leftmost node (smallest `vruntime`).
3. **EEVDF Selection (Linux 6.6+):**
   - **Lag:** $\text{lag}_i = V - \text{vruntime}_i$, where $V$ is the weighted average virtual time. A task is **eligible** iff $\text{lag}_i \ge 0$ (i.e., it has not received more than its fair share yet).
   - **Virtual Deadline:** $d_i = \text{vruntime}_i + \frac{\text{slice}_i \times \text{weight}_0}{\text{weight}_i}$.
   - Pick the **eligible** task with the **minimum virtual deadline** $d_i$ (tracked in an augmented red-black tree).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **`vruntime`** | Weighted virtual execution time of a task; tasks with smaller `vruntime` are owed CPU time. |
| **`nice` value** | User-space priority bias from `-20` (highest weight) to `+19` (lowest weight); default `0` (`weight = 1024`). |
| **Red-Black Tree** | Self-balancing BST used by CFS/EEVDF runqueues for $O(\log N)$ insertion and $O(1)$ leftmost lookup. |
| **Lag (EEVDF)** | Difference between ideal fair virtual time $V$ and a task's `vruntime`; $\text{lag} \ge 0$ means eligible. |
| **Virtual Deadline (EEVDF)** | `vruntime` plus the weighted requested time slice; determines dispatch order among eligible tasks. |
| **`SCHED_DEADLINE`** | Linux's EDF + Constant Bandwidth Server (CBS) policy specified by `(runtime, deadline, period)`. |
| **`sched_rt_runtime_us`** | Kernel guardrail capping RT tasks at 95% of CPU time (default `950000` of `1000000` us) so normal tasks don't starve. |

## 6. Worked Example / Numerical
Suppose two tasks `A` (`nice = 0`, $\text{weight} = 1024$) and `B` (`nice = +5`, $\text{weight} \approx 335$) start at `vruntime = 0` and each run for $10\text{ ms}$ of physical CPU time:

1. **Task A (`nice = 0`):**
   $$\Delta \text{vruntime}_A = 10 \times \frac{1024}{1024} = 10.0\text{ ms}$$
2. **Task B (`nice = +5`):**
   $$\Delta \text{vruntime}_B = 10 \times \frac{1024}{335} \approx 30.57\text{ ms}$$

**Result:** After $10\text{ ms}$ each, `A`'s `vruntime` is `10.0`, while `B`'s `vruntime` is `30.57`. CFS/EEVDF will now run `A` roughly **3 times** as often as `B` (since $1024 / 335 \approx 3.06$) so their `vruntime` values stay balanced! Note that in Linux, each step of `+1` in `nice` reduces CPU share by roughly **10%** (weight scales by $\approx 1 / 1.25$ per `nice` level).

## 7. Advantages, Disadvantages & Trade-Offs
- **CFS / EEVDF:**
  - *Pros:* Starvation-free proportional fairness; clean `nice` semantics; EEVDF gives principled low latency for short-slice tasks without unfair bandwidth theft.
  - *Cons:* $O(\log N)$ runqueue operations (vs $O(1)$ bitmap in strict-priority schedulers); per-CPU runqueues require periodic **load balancing** across NUMA/SMP cores.
- **Real-Time (`SCHED_FIFO` / `SCHED_RR` / `SCHED_DEADLINE`):**
  - *Pros:* Deterministic preemption of normal tasks; `SCHED_DEADLINE` can guarantee deadlines when admission control passes.
  - *Cons:* Misbehaving `SCHED_FIFO` tasks can hang cores if RT throttling is disabled; requires privileges (`CAP_SYS_NICE`).

## 8. Comparison Table
| Feature | CFS (Linux 2.6.23–6.5) | EEVDF (Linux 6.6+) | `SCHED_FIFO` / `SCHED_RR` | `SCHED_DEADLINE` |
| :--- | :--- | :--- | :--- | :--- |
| **Target Workload** | General-purpose normal tasks | General-purpose + latency-sensitive | Static-priority real-time | Periodic real-time with deadlines |
| **Selection Key** | Minimum `vruntime` | Minimum virtual deadline (among eligible) | Highest static priority (`1..99`) | Earliest absolute deadline (EDF) |
| **Data Structure** | Red-black tree | Augmented red-black tree | Priority bitmap + FIFO/RR lists | Red-black tree (by deadline) |
| **Starvation Possible?** | No | No | Yes (for lower priorities) | Prevented by admission control + CBS |
| **Latency Control** | Heuristic (`sysctl_sched_latency`) | Per-task requested `slice` | Strict preemption | Explicit `(runtime, deadline, period)` |

## 9. Real-World Usage
- **Linux 6.6+ Desktop & Cloud Servers:** EEVDF is now the default fair scheduler (`SCHED_NORMAL`), improving audio/UI responsiveness and microservice tail latency over CFS.
- **cgroups (`cpu.weight` / Docker `--cpus`):** Linux container CPU shares map directly onto CFS/EEVDF group weights and bandwidth throttling (`cpu.max`).
- **Audio/Robotics/Telco:** Use `SCHED_FIFO` / `SCHED_RR` (often with `PREEMPT_RT`, merged into mainline Linux 6.12) or `SCHED_DEADLINE` for bounded jitter.

## 10. Common Misconceptions
1. **"CFS is still the current Linux default in all modern kernels."** — Outdated! Linux **6.6** (late 2023) replaced CFS's core picker with **EEVDF**, though it reuses the same `vruntime` and red-black tree infrastructure.
2. **"Lowering a process's `nice` value makes it a real-time process."** — False. `nice` (`-20..+19`) only adjusts weight inside `SCHED_NORMAL`; any `SCHED_FIFO`/`SCHED_RR`/`SCHED_DEADLINE` task will still preempt a `nice -20` task.
3. **"CFS gives every process equal physical CPU time regardless of `nice`."** — False. It equalizes **virtual** runtime (`vruntime`), which gives higher-weight (lower `nice`) tasks proportionally *more* physical CPU time.

## 11. Quick Revision
- Linux scheduler classes in priority order: `SCHED_DEADLINE` > `SCHED_FIFO`/`SCHED_RR` > `SCHED_NORMAL` (CFS/EEVDF) > `SCHED_IDLE`.
- **CFS** picks minimum `vruntime` from a red-black tree ($O(\log N)$ insert, $O(1)$ leftmost pick).
- **EEVDF (Linux 6.6+)** picks minimum **virtual deadline** among **eligible** tasks ($\text{lag} \ge 0$), separating latency (slice) from throughput (weight).
- `nice` ranges from `-20` (highest weight) to `+19` (lowest weight); each `+1` step reduces CPU share by ~10%.
- **1-Minute Spoken Interview Answer:** "Linux schedules normal tasks using a fair-share virtual-time model—historically CFS and, since Linux 6.6, EEVDF. In CFS, each task tracks a `vruntime` that advances inversely to its `nice` weight, and the scheduler always picks the leftmost task in a red-black tree with the smallest `vruntime`. EEVDF keeps that `vruntime` foundation but adds eligibility and virtual deadlines, picking the eligible task with the earliest virtual deadline so latency-sensitive tasks with smaller slices get fast dispatch without stealing long-term CPU share. Above normal tasks sit real-time classes—`SCHED_FIFO`, `SCHED_RR`, and `SCHED_DEADLINE`—which strictly preempt normal tasks."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is `vruntime` in Linux CFS/EEVDF, and how does `nice` affect it?</summary>

- **Concise Answer (2–5 sentences):** `vruntime` (virtual runtime) is a task's accumulated CPU execution time scaled inversely by its priority weight. A task with a lower `nice` value (higher priority, larger weight) accumulates `vruntime` more slowly, so it stays toward the left of the red-black tree and receives more physical CPU time.
- **Go Deeper:** At `nice = 0`, weight is `1024`, so `vruntime` advances 1:1 with physical nanoseconds. At `nice = +19`, weight is `15`, so `vruntime` advances ~68× faster.
- **Likely Follow-Up:** *What happens to a task's `vruntime` when it wakes up after sleeping for 10 seconds?* — It is clamped near the runqueue's `min_vruntime` (historically `min_vruntime - sched_latency/2` in CFS, or zero-lag placement in EEVDF) so a long sleeper cannot monopolize the CPU for 10 seconds straight.
- **Common Trap:** Saying lower `nice` makes `vruntime` grow *faster*.
</details>

<details>
<summary>2. [Basic] Why does CFS/EEVDF use a red-black tree instead of a simple array or heap?</summary>

- **Concise Answer (2–5 sentences):** A red-black tree keeps runnable tasks sorted by `vruntime` (or virtual deadline) with $O(\log N)$ insertion, deletion, and updates, while caching the leftmost node lets `pick_next_task()` run in $O(1)$ time.
- **Go Deeper:** Unlike a binary heap, a red-black tree also supports efficient arbitrary deletion when a task blocks or migrates to another CPU core during load balancing.
- **Likely Follow-Up:** *Is the red-black tree global across all CPU cores?* — No, each CPU core has its own per-CPU runqueue (`struct rq`) with its own red-black tree to avoid global lock contention, balanced periodically across cores.
- **Common Trap:** Saying picking the next task in CFS is $O(\log N)$—the pick itself is $O(1)$ via the cached `rb_leftmost` pointer; *re-inserting* the preempted task is $O(\log N)$.
</details>

<details>
<summary>3. [Intermediate] Why did Linux 6.6 replace CFS with EEVDF?</summary>

- **Concise Answer (2–5 sentences):** CFS lacked a principled way to separate a task's *latency requirement* from its *CPU bandwidth weight* (`nice`), forcing the kernel to rely on fragile heuristics. EEVDF lets each task specify a requested slice (yielding an earlier virtual deadline) while using an eligibility check ($\text{lag} \ge 0$) to guarantee proportional fairness.
- **Go Deeper:** Under CFS, if you wanted a task to preempt quickly, you had to lower its `nice` value—which accidentally gave it more CPU share too. EEVDF decouples **latency** (via slice/virtual deadline) from **throughput share** (via `nice` weight).
- **Likely Follow-Up:** *Does EEVDF abandon `vruntime` and the red-black tree?* — No, EEVDF builds directly on the existing `vruntime` and augmented red-black tree infrastructure.
- **Common Trap:** Thinking EEVDF is a hard real-time scheduler—it is still a fair-share scheduler for `SCHED_NORMAL` tasks, not `SCHED_DEADLINE`.
</details>

<details>
<summary>4. [Intermediate] What is the difference between `SCHED_FIFO`, `SCHED_RR`, and `SCHED_DEADLINE`?</summary>

- **Concise Answer (2–5 sentences):** `SCHED_FIFO` and `SCHED_RR` use static priorities (`1..99`), where `SCHED_FIFO` runs until blocking/yielding/higher-priority preemption and `SCHED_RR` time-slices equal-priority tasks. `SCHED_DEADLINE` is higher priority than both and uses Earliest Deadline First (EDF) with a Constant Bandwidth Server based on `(runtime, deadline, period)` parameters.
- **Go Deeper:** `SCHED_DEADLINE` includes kernel-enforced **admission control** so the sum of task utilizations ($\sum \text{runtime}_i / \text{period}_i$) cannot exceed available CPU capacity, preventing overload.
- **Likely Follow-Up:** *What happens if a `SCHED_DEADLINE` task tries to run longer than its declared `runtime` in a period?* — The CBS throttles it until its next period, protecting other tasks.
- **Common Trap:** Assuming `SCHED_FIFO` has higher priority than `SCHED_DEADLINE` (`SCHED_DEADLINE` is actually highest).
</details>

<details>
<summary>5. [Intermediate] How does Linux prevent a buggy `SCHED_FIFO` infinite loop from freezing the entire machine?</summary>

- **Concise Answer (2–5 sentences):** By default, Linux enables real-time throttling via `/proc/sys/kernel/sched_rt_runtime_us` (default `950000` us) and `sched_rt_period_us` (`1000000` us), reserving at least 5% of CPU time for normal tasks so administrators can still SSH in or kill the runaway process.
- **Go Deeper:** If `sched_rt_runtime_us` is set to `-1` (common in dedicated hard-RT setups), throttling is disabled and a runaway `SCHED_FIFO` thread will 100% lock that core.
- **Likely Follow-Up:** *Does that 5% cap apply if no normal tasks are runnable?* — No, normal tasks only use it if they are runnable; otherwise the CPU can stay idle or let RT run depending on configuration.
- **Common Trap:** Claiming `SCHED_FIFO` tasks can never be interrupted by anything—hardware interrupts and `SCHED_DEADLINE` tasks still preempt them.
</details>

<details>
<summary>6. [Intermediate] Explain how SMP load balancing interacts with per-CPU runqueues in Linux.</summary>

- **Concise Answer (2–5 sentences):** Each CPU core maintains its own runqueue to eliminate lock contention, but that can cause one core to be overloaded while another sits idle. Linux runs periodic and idle-time **load balancing** across scheduling domains (SMT siblings, cores, NUMA nodes) to migrate tasks from busy queues to idle or less-loaded queues.
- **Go Deeper:** Load balancing respects **CPU affinity** (`taskset` / `sched_setaffinity`) and **cache warmth** (`sched_migration_cost`), avoiding migrating a task if it would lose hot L1/L2 cache lines for minimal gain.
- **Likely Follow-Up:** *What is "work stealing" / idle balancing?* — When a core becomes idle, it immediately checks if sibling cores have queued tasks and pulls one over rather than waiting for the periodic tick.
- **Common Trap:** Thinking Linux uses a single shared global red-black tree across all 64 cores.
</details>

<details>
<summary>7. [Advanced] In EEVDF, why is the eligibility check ($\text{lag}_i \ge 0$) required before picking the earliest virtual deadline?</summary>

- **Concise Answer (2–5 sentences):** Without eligibility, a task that repeatedly requests tiny slices would always have the earliest virtual deadline and could monopolize the CPU ahead of tasks with larger slices. Requiring $\text{lag}_i \ge 0$ ensures a task cannot be dispatched again until other tasks catch up to its `vruntime`.
- **Go Deeper:** Mathematically, EEVDF guarantees that any task's lag stays bounded within $[-q_{\max}, +q_{\max}]$, proving proportional fairness while minimizing deadline misses for short-slice tasks.
- **Likely Follow-Up:** *What happens if a task's lag is negative?* — It has already received slightly more than its fair share so far and must wait until virtual time $V$ advances enough for its lag to become $\ge 0$.
- **Common Trap:** Thinking EEVDF just picks the smallest virtual deadline unconditionally.
</details>

<details>
<summary>8. [Advanced] How does Docker's `--cpus=1.5` or Kubernetes CPU `limits` map to the Linux scheduler?</summary>

- **Concise Answer (2–5 sentences):** Container CPU limits use **cgroups v2 `cpu.max`** (CFS/EEVDF bandwidth control), which sets a quota and period (e.g., `150000` us per `100000` us period). Meanwhile, CPU requests/shares map to `cpu.weight`, which scales the cgroup's hierarchical scheduling weight in CFS/EEVDF.
- **Go Deeper:** If a multi-threaded container burns through its `150 ms` quota across 4 cores in `37.5 ms` of wall time, it gets **CFS-throttled** for the remaining `62.5 ms` of the period—causing surprising tail-latency spikes even when average CPU usage looks low.
- **Likely Follow-Up:** *Why do some teams avoid strict CPU `limits` in Kubernetes for latency-sensitive services?* — To avoid `cpu.max` period throttling stalls while still using `requests` (`cpu.weight`) for fair contention.
- **Common Trap:** Confusing `cpu.weight` (relative share under contention) with `cpu.max` (hard ceiling enforced even when the host is idle).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** In CFS/EEVDF, Task `X` (`nice = 0`, weight `1024`) and Task `Y` (`nice = +10`, weight `110`) both start at `vruntime = 0`. If Task `Y` runs for $22\text{ ms}$, what is `Y`'s new `vruntime`?

<details>
<summary>Solution</summary>

$$\Delta \text{vruntime}_Y = 22 \times \frac{1024}{110} \approx 204.8\text{ ms}$$
So `Y`'s new `vruntime` is $\approx 204.8\text{ ms}$.
</details>

## 14. Further Reading
- [Linux Kernel Documentation — EEVDF Scheduler](https://docs.kernel.org/scheduler/sched-eevdf.html)
- [Linux Kernel Documentation — Deadline Task Scheduling (`SCHED_DEADLINE`)](https://docs.kernel.org/scheduler/sched-deadline.html)
- [LWN.net — An EEVDF CPU scheduler for Linux](https://lwn.net/Articles/925371/)

---
**Navigation:** [Previous: Multilevel Queue & MLFQ](./03-multilevel-queue-and-mlfq.md) | [Module Index](./README.md) | [Next: Gantt Chart Numericals](./05-gantt-chart-numericals.md)
