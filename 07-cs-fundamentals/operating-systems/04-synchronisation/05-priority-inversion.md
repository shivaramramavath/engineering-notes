# Priority Inversion

> **Summary:** Priority inversion occurs when a high-priority task is indirectly blocked by a medium-priority task because a low-priority task holds a mutex the high-priority task needs—solved by Priority Inheritance Protocol (PIP) or Priority Ceiling Protocol (PCP).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Round Robin & Priority Scheduling](../03-cpu-scheduling/02-round-robin-and-priority.md), [Mutex, Spinlock & Semaphore](./02-mutex-spinlock-semaphore.md) |
| **Interview Importance** | Editorial judgement: Common |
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
**Priority Inversion** is a scheduling-plus-synchronization hazard in preemptive priority systems where a **high-priority** thread ($H$) is forced to wait for a **low-priority** thread ($L$) that holds a shared mutex, and **unbounded priority inversion** occurs when a **medium-priority** thread ($M$, which doesn't even touch the mutex!) preempts $L$—preventing $L$ from finishing its critical section and releasing the mutex for $H$.

## 2. Why It Exists
Priority scheduling assumes higher-priority tasks always run before lower-priority tasks, while mutual exclusion assumes a lock holder must finish before a waiter can enter. When **both** rules interact on the same system, $M$ can starve $L$, which indirectly starves $H$—violating real-time deadlines and potentially triggering watchdog resets (famously on the **Mars Pathfinder** spacecraft in 1997).

## 3. Intuition & Analogy
Imagine a 1-lane bridge (the **mutex**):
- A slow delivery truck ($L$) enters the bridge.
- An ambulance ($H$) arrives with sirens blazing—it must wait for the truck to clear the bridge.
- Suddenly, 50 regular commuters ($M$) on an intersecting priority road get the green light to block the truck's exit! Because the commuters outrank the truck, the truck can never finish crossing the bridge, and the ambulance is stuck indefinitely behind the truck.
- **Priority Inheritance:** Temporarily give the slow truck ($L$) the ambulance's siren ($H$'s priority) until it clears the bridge!

## 4. How It Works

```mermaid
sequenceDiagram
    participant L as Low-Priority (L)
    participant M as Medium-Priority (M)
    participant H as High-Priority (H)
    participant CPU as CPU / Mutex

    L->>CPU: Acquires Mutex, enters CS
    H->>CPU: Preempts L, tries to lock Mutex -> BLOCKS!
    M->>CPU: Arrives! Outranks L, so M preempts L!
    Note over L,H: Unbounded Priority Inversion: M runs while H is stuck!
```

### The Two Classic Solutions
1. **Priority Inheritance Protocol (PIP):** When $H$ blocks on a mutex held by $L$, $L$ temporarily **inherits** $H$'s priority (`prio(L) = max(prio(L), prio(H))`). Now $M$ cannot preempt $L$; $L$ finishes quickly, unlocks the mutex, its priority drops back to normal, and $H$ runs immediately.
2. **Priority Ceiling Protocol (PCP):** Every mutex is assigned a **ceiling priority** equal to the highest priority of any thread that may ever lock it. Whenever any thread acquires that mutex, its priority immediately rises to the ceiling—preventing both unbounded priority inversion *and* chained blocking/deadlock (if immediate ceiling is used).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Bounded Priority Inversion** | Unavoidable brief wait while $L$ finishes its critical section unpreempted. |
| **Unbounded Priority Inversion** | $M$ repeatedly preempts $L$, delaying $H$ indefinitely. |
| **Priority Inheritance (PIP)** | Temporarily elevating lock-holder $L$'s priority to match the highest-priority blocked waiter $H$. |
| **Priority Ceiling (PCP)** | Assigning each mutex a static ceiling equal to the max priority of any possible user, and raising the holder's priority to that ceiling. |
| **Transitive Inheritance** | If $H$ waits on $M$'s lock and $M$ waits on $L$'s lock, $H$'s priority must propagate through $M$ down to $L$. |

## 6. Worked Example / Numerical
**Case Study: Mars Pathfinder (1997)**
1. A low-priority meteorological task ($L$) acquired a mutex protecting an information bus.
2. A high-priority bus management task ($H$) needed that mutex and blocked.
3. A medium-priority communications task ($M$) ran for long stretches, preempting $L$.
4. Because $H$ missed its deadline, the spacecraft's watchdog timer triggered **total system resets**!
5. **Fix:** Engineers enabled **priority inheritance** on the VxWorks semaphore (`SEM_INVERSION_SAFE` flag) via radio patch from Earth—eliminating the resets immediately.

**Timeline Comparison (with $L$ needing $3\text{ ms}$ in CS, $M$ needing $20\text{ ms}$):**
- **Without PIP:** $L$ runs $1\text{ ms}$, $H$ blocks, $M$ preempts for $20\text{ ms}$, $L$ finishes $2\text{ ms}$, $H$ finally starts at $t = 23\text{ ms}$ ($22\text{ ms}$ delay!).
- **With PIP:** $L$ inherits $H$'s priority at $t = 1\text{ ms}$, $M$ *cannot* preempt $L$, $L$ finishes at $t = 3\text{ ms}$, $H$ starts at $t = 3\text{ ms}$ ($2\text{ ms}$ delay!).

## 7. Advantages, Disadvantages & Trade-Offs
- **Priority Inheritance (PIP):**
  - *Pros:* Zero extra configuration (kernel discovers priorities dynamically at contention time).
  - *Cons:* Complex to implement **transitively** across nested lock chains; does **not** prevent deadlocks; adds overhead on lock/unlock paths.
- **Priority Ceiling (PCP):**
  - *Pros:* Prevents both unbounded priority inversion **and** deadlocks (in Stack Resource Policy / Immediate PCP); single-blocking bound.
  - *Cons:* Requires knowing *every* thread's priority and which locks it might acquire statically upfront.

## 8. Comparison Table
| Feature | Priority Inheritance (PIP) | Priority Ceiling (PCP) | Lock-Free / Non-Blocking |
| :--- | :--- | :--- | :--- |
| **Prevents Unbounded Inversion?** | Yes | Yes | Yes (no locks held!) |
| **Prevents Deadlock?** | No | **Yes** | **Yes** |
| **Requires Static Lock Knowledge?** | No (dynamic) | **Yes** (max user priority per lock) | No |
| **Requires Lock Ownership?** | **Yes** (mutexes only) | **Yes** (mutexes only) | N/A |
| **Implementation Complexity** | High (transitive chains) | Moderate (if static) | High (algorithmic) |

## 9. Real-World Usage
- **Linux (`PREEMPT_RT` & `PI-futex`):** `pthread_mutexattr_setprotocol(&attr, PTHREAD_PRIO_INHERIT)` uses Linux `FUTEX_LOCK_PI` to propagate priorities inside the kernel; `rt_mutex` implements transitive priority inheritance across kernel locks.
- **POSIX:** Supports both `PTHREAD_PRIO_INHERIT` (PIP) and `PTHREAD_PRIO_PROTECT` (PCP).
- **RTOS (FreeRTOS, VxWorks, Zephyr):** Mutexes natively support priority inheritance (unlike binary semaphores!).

## 10. Common Misconceptions
1. **"Priority inheritance eliminates all waiting for high-priority threads."** — False! $H$ still waits for $L$ to finish its critical section (**bounded** priority inversion). PIP only prevents $M$ from stretching that wait **unboundedly**.
2. **"Priority inheritance works with semaphores too."** — False! Semaphores have **no ownership**—the kernel doesn't know *which* thread will call `signal()`, so it doesn't know whose priority to boost! That is why RTOSes separate **mutexes** (with ownership + PIP) from **semaphores**.
3. **"Priority inversion only happens in space probes or RTOSes."** — False! It happens on Linux/macOS/Windows servers whenever a low-priority background thread (or a thread throttled by cgroups!) holds a mutex needed by a latency-sensitive request thread.

## 11. Quick Revision
- **Priority Inversion:** $H$ waits on mutex held by $L$, while $M$ preempts $L$ $\implies$ $M$ effectively outranks $H$.
- **Priority Inheritance (PIP):** $L$ temporarily inherits $H$'s priority until $L$ unlocks the mutex.
- **Priority Ceiling (PCP):** Mutex has a static ceiling = max priority of any thread that can lock it; holder jumps to ceiling on lock.
- PIP requires **lock ownership** (works on **mutexes**, **not** semaphores).
- Real-world classic: **Mars Pathfinder (1997)** fixed by enabling priority inheritance on VxWorks.
- **1-Minute Spoken Interview Answer:** "Priority inversion happens when a high-priority thread $H$ blocks on a mutex held by a low-priority thread $L$, and a medium-priority thread $M$ preempts $L$—leaving $H$ stuck waiting indefinitely behind $M$, as famously happened on Mars Pathfinder. We solve this with Priority Inheritance, where $L$ temporarily inherits $H$'s priority while holding the mutex so $M$ cannot preempt it, or Priority Ceiling, where acquiring a mutex raises the holder's priority to the highest priority of any thread that could use that mutex. Notably, priority inheritance requires strict lock ownership, which is why it works on mutexes but not semaphores."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Describe the exact 3-thread scenario that causes unbounded priority inversion.</summary>

- **Concise Answer (2–5 sentences):** Low-priority thread `L` acquires mutex `X`. High-priority thread `H` preempts `L`, tries to acquire `X`, and blocks. Medium-priority thread `M` (which doesn't need `X`) becomes runnable and preempts `L` because `M > L`. Now `M` runs freely while `H` is stuck waiting for `L` to release `X`.
- **Go Deeper:** Without `M`, `H` only waits for `L`'s critical section (**bounded** inversion). With `M`, the delay is **unbounded**.
- **Likely Follow-Up:** *Can priority inversion happen with just 2 threads (`H` and `L`)?* — Only *bounded* inversion (waiting for `L` to finish its critical section), not *unbounded* inversion.
- **Common Trap:** Saying `H` preempts `L` and steals the mutex—if `X` is a mutex, `H` blocks!
</details>

<details>
<summary>2. [Basic] Why can't Priority Inheritance be implemented on a standard Semaphore?</summary>

- **Concise Answer (2–5 sentences):** Because a semaphore has **no ownership**—any thread can call `signal()`, and in producer-consumer patterns, the thread calling `signal()` isn't even the one that called `wait()`. Without knowing which thread is responsible for releasing the resource, the kernel cannot know whose priority to boost.
- **Go Deeper:** This is the strongest practical reason to use a **mutex** (never a binary semaphore) for mutual exclusion in real-time systems.
- **Likely Follow-Up:** *How did Mars Pathfinder's VxWorks fix it if it used a semaphore?* — VxWorks's `semMCreate` creates a **mutual-exclusion semaphore** (which *is* a mutex with ownership!) supporting `SEM_INVERSION_SAFE`.
- **Common Trap:** Saying semaphores can't do PIP because they're slower.
</details>

<details>
<summary>3. [Intermediate] Compare Priority Inheritance (PIP) and Priority Ceiling (PCP).</summary>

- **Concise Answer (2–5 sentences):** PIP boosts `L`'s priority *reactively* only when a higher-priority thread `H` actually blocks on the mutex. PCP assigns each mutex a static ceiling priority (highest among all threads that may lock it) and *proactively* raises the holder's priority to that ceiling on lock—preventing both unbounded inversion and deadlocks.
- **Go Deeper:** PCP also bounds blocking to at most *one* critical section per job, whereas PIP can still suffer **chained blocking** across multiple locks.
- **Likely Follow-Up:** *Why isn't PCP used everywhere instead of PIP?* — Because PCP requires knowing all threads and locks upfront, which is impractical in dynamic general-purpose OSes.
- **Common Trap:** Thinking PIP prevents deadlocks—it does not!
</details>

<details>
<summary>4. [Intermediate] What is "transitive priority inheritance" and why is it tricky?</summary>

- **Concise Answer (2–5 sentences):** If `H` waits on lock `A` held by `M`, and `M` waits on lock `B` held by `L`, boosting only `M` isn't enough—`H`'s priority must propagate transitively down the wait chain to `L`. Walking and updating arbitrary lock-wait graphs (and reversing boosts when a waiter times out or unlocks one of several locks) makes kernel implementation complex.
- **Go Deeper:** Linux's `rt_mutex` tracks a `pi_waiters` red-black tree per task and lock so a task's effective priority equals the max of its own priority and all top waiters across all locks it currently holds.
- **Likely Follow-Up:** *What happens if `L` holds two locks `B` and `C`, and releases `B`?* — `L`'s priority shouldn't drop back to `L`'s base priority if another high-priority thread is still waiting on `C`!
- **Common Trap:** Assuming you can just store `saved_prio` in a single integer on the thread and restore it on unlock.
</details>

<details>
<summary>5. [Intermediate] How can priority inversion happen in modern cloud servers using Linux cgroups/containers?</summary>

- **Concise Answer (2–5 sentences):** Even without real-time priorities, if a CPU-throttled cgroup (or a `SCHED_IDLE` / `nice +19` background thread) acquires a shared lock (e.g., a database latch or kernel VFS lock) and gets throttled by `cpu.max`, high-priority request threads waiting on that lock stall until the throttled cgroup's next period!
- **Go Deeper:** This is why kernel/database engineers avoid mixing throttled background tasks and latency-critical threads on shared locks, or use lock-free/RCU designs.
- **Likely Follow-Up:** *Does `PTHREAD_PRIO_INHERIT` fix cgroup `cpu.max` throttling?* — Not automatically across cgroup bandwidth limits; avoiding shared locks across cgroups is the real fix.
- **Common Trap:** Thinking priority inversion is purely a `SCHED_FIFO` real-time problem.
</details>

<details>
<summary>6. [Advanced] Can Priority Inheritance work with Spinlocks?</summary>

- **Concise Answer (2–5 sentences):** No—in fact, spinlocks on single-core or preemptive systems can **deadlock** if `H` spins waiting for `L`! On a single core, if `H` spins at high priority, `L` can never be scheduled to release the spinlock, regardless of PIP. On SMP, `L` must disable preemption while holding a spinlock so `M` cannot preempt `L`.
- **Go Deeper:** That is why Linux kernel `spin_lock()` disables preemption (`preempt_disable()`), and in `PREEMPT_RT` Linux, `spinlock_t` is converted into a sleeping `rt_mutex` with priority inheritance!
- **Likely Follow-Up:** *Why does `PREEMPT_RT` convert `spinlock_t` into `rt_mutex`?* — Because real-time tasks cannot tolerate preemption-disabled spinlocks causing unbounded latency spikes.
- **Common Trap:** Suggesting `PTHREAD_PRIO_INHERIT` for a user-space spinlock.
</details>

<details>
<summary>7. [Advanced] Why does Priority Ceiling Protocol (PCP) prevent deadlocks?</summary>

- **Concise Answer (2–5 sentences):** In Immediate PCP (Stack Resource Policy), as soon as a thread locks any mutex `X`, its priority jumps to `ceil(X)`, which is $\ge$ the priority of any other thread that could ever lock `X`. Therefore, no thread that also needs `X` can preempt the holder while `X` is held—breaking the circular-wait / preemption cycle before a second lock can create a cycle.
- **Go Deeper:** Under SRP, a thread cannot even *start* running until all locks it might need have ceilings lower than its priority (or are free), ensuring single-stack execution without deadlock.
- **Likely Follow-Up:** *What is the trade-off of Immediate PCP?* — Even a medium-priority thread that *doesn't* need `X` might be blocked while `L` runs at `ceil(X)`.
- **Common Trap:** Confusing PIP (no deadlock prevention) with PCP (prevents deadlocks).
</details>

<details>
<summary>8. [Advanced] Does Linux `SCHED_NORMAL` (CFS/EEVDF) use Priority Inheritance?</summary>

- **Concise Answer (2–5 sentences):** Standard `SCHED_NORMAL` mutexes (`futex`) do **not** use priority inheritance by default because fair-share scheduling (`vruntime`) already prevents starvation; however, POSIX `PTHREAD_PRIO_INHERIT` (`FUTEX_LOCK_PI`) is supported in Linux for both real-time and normal threads when explicitly requested.
- **Go Deeper:** Enabling `PTHREAD_PRIO_INHERIT` on `SCHED_NORMAL` threads adds syscall overhead on contention, so it is typically reserved for `SCHED_FIFO`/`SCHED_RR` real-time workloads.
- **Likely Follow-Up:** *What happens if a `SCHED_NORMAL` thread holds a `PI-futex` and a `SCHED_FIFO` thread blocks on it?* — The `SCHED_NORMAL` thread temporarily inherits the `SCHED_FIFO` scheduling class and priority until it unlocks!
- **Common Trap:** Claiming Linux doesn't support priority inheritance at all.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Three threads `L` (prio 10), `M` (prio 5), `H` (prio 1, higher = smaller number) share a system. `L` locks `mtx` at $t=0$ (needs $4\text{ ms}$). `H` arrives at $t=1$ needing `mtx` ($2\text{ ms}$). `M` arrives at $t=2$ (needs $10\text{ ms}$, no lock). When does `H` finish (a) without PIP, and (b) with PIP?

<details>
<summary>Solution</summary>

- **(a) Without PIP:** `L` runs `0..1`, `H` blocks at $t=1$, `L` runs `1..2`, `M` preempts `L` and runs `2..12`, `L` finishes `12..14` and unlocks `mtx`, `H` runs `14..16` $\implies$ `H` finishes at **$t = 16\text{ ms}$**.
- **(b) With PIP:** `L` runs `0..1`, `H` blocks at $t=1$ and boosts `L` to prio 1. `M` (prio 5) arrives at $t=2$ but cannot preempt `L` (prio 1). `L` finishes `1..4` and unlocks `mtx`. `H` runs `4..6` $\implies$ `H` finishes at **$t = 6\text{ ms}$**.
</details>

## 14. Further Reading
- [Linux Kernel Documentation — PI-futex & RT-mutex](https://docs.kernel.org/locking/pi-futex.html)
- [LWN.net — Priority Inheritance in the Kernel](https://lwn.net/Articles/178253/)

---
**Navigation:** [Previous: Classical Synchronisation Problems](./04-classical-problems.md) | [Module Index](./README.md) | [Next: Lock-Free & Wait-Free Overview](./06-lock-free-overview.md)
