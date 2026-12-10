# Livelock vs. Starvation vs. Deadlock

> **Summary:** Deadlock is permanent mutual blocking with zero state change, livelock is continuous futile state change with zero forward progress, and starvation is indefinite postponement of one process while others make progress.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Detection & Recovery](./03-detection-and-recovery.md) |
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
These three concurrency liveness hazards all prevent work from finishing, but in fundamentally different ways:
- **Deadlock:** Two or more processes are **permanently blocked** (sleeping/waiting), each holding resources and waiting for another process in the set. CPU usage of the blocked threads is **0%**.
- **Livelock:** Two or more processes are **not blocked**—they actively execute and change their state in response to one another—yet **make zero forward progress** (often burning 100% CPU).
- **Starvation (Indefinite Blocking):** One or more processes are **indefinitely denied** CPU time or resources because higher-priority or luckier processes continuously jump ahead of them; **the rest of the system makes progress**.

## 2. Why It Exists
Understanding these distinctions is critical because **fixing one can accidentally introduce another**:
- Fixing **deadlock** with naive `trylock` + release loops often introduces **livelock**.
- Fixing **deadlock** with strict priority or all-or-nothing resource allocation often introduces **starvation**.

## 3. Intuition & Analogy
- **Deadlock:** Two people meet in a narrow hallway; both stop dead in their tracks and refuse to step aside until the other moves first. Neither moves ever again.
- **Livelock:** Two polite people meet in a narrow hallway; both step left at the exact same moment, blocking each other, then both step right at the exact same moment, blocking each other again—endlessly dancing side-to-side without ever passing.
- **Starvation:** A polite person stands at a busy buffet line where VIP guests are always allowed to cut to the front. The VIPs eat happily (system makes progress), while the polite person never gets a plate.

## 4. How It Works

```mermaid
flowchart TD
    H["Concurrency Progress Hazard"] --> D["Deadlock<br/>Threads: Blocked (0% CPU)<br/>System Progress: None"]
    H --> L["Livelock<br/>Threads: Running (High CPU)<br/>System Progress: None"]
    H --> S["Starvation<br/>Victim: Waiting; Others: Running<br/>System Progress: Partial"]
```

- **How Livelock Happens:**
  - Thread 1 acquires `A`, fails `trylock(B)`, releases `A`, loops immediately.
  - Thread 2 acquires `B`, fails `trylock(A)`, releases `B`, loops immediately.
  - If both threads run in lockstep on two CPU cores, neither ever holds both locks, yet both are 100% busy.
- **How Starvation Happens:**
  - Strict non-aging priority scheduling (low-priority task never runs while medium/high-priority tasks arrive).
  - Unfair reader-preferring RW-locks (a steady stream of readers starves a waiting writer).
  - Unfair spinlocks/mutexes where newly arriving threads barge ahead of sleeping waiters.

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Deadlock** | Permanent mutual blocking; threads are in `WAITING`/`BLOCKED` state and consume 0% CPU. |
| **Livelock** | Threads remain `RUNNABLE`/`RUNNING`, repeatedly changing state/retrying, yet accomplish no useful work. |
| **Starvation** | A runnable/waiting thread is perpetually bypassed by other threads that *do* make progress. |
| **Exponential Backoff with Jitter** | Waiting a randomized, exponentially growing delay before retrying to break lockstep livelock. |
| **Aging** | Gradually increasing the priority of a waiting process over time to prevent starvation. |

## 6. Worked Example / Numerical
Consider a **livelock** vs. **deadlock** in pseudocode:

```pseudo
// LIVELOCK EXAMPLE (0% progress, ~100% CPU)
// Thread 1                         // Thread 2
while true:                         while true:
    lock(A)                             lock(B)
    if trylock(B):                      if trylock(A):
        // do work                          // do work
        unlock(B); unlock(A); break         unlock(A); unlock(B); break
    unlock(A)  // backs off, no sleep!  unlock(B)  // backs off, no sleep!
```
**Why it livelocks:** If Thread 1 and Thread 2 execute `lock(A)` and `lock(B)` simultaneously, both fail `trylock`, both unlock, and both immediately loop back to `lock(A)`/`lock(B)` in lockstep.
**Fix:** Add **randomized backoff** (`sleep(random(1, max_backoff))`) before retrying, or better yet, acquire `A` and `B` in the **same global order** (`lock(A)` then `lock(B)`).

## 7. Advantages, Disadvantages & Trade-Offs
When mitigating these hazards:
- **Randomized Backoff (fixes livelock):** Simple and decentralized, but adds latency under contention.
- **Aging / FIFO Queuing (fixes starvation):** Guarantees bounded wait time, but slightly lowers throughput compared to pure unfair/barging locks (because a sleeping thread must be woken up even if a hot thread on CPU could take the lock immediately).

## 8. Comparison Table

| Property | Deadlock | Livelock | Starvation |
| :--- | :--- | :--- | :--- |
| **Thread State** | Blocked / Waiting | Running / Runnable | Ready / Waiting |
| **CPU Utilization** | **0%** (for involved threads) | **High / ~100%** | Normal (other threads run) |
| **Global System Progress** | **None** (among deadlocked set) | **None** (among livelocked set) | **Yes** (other threads progress) |
| **Common Cause** | Circular wait on blocking locks | Symmetric retry without jitter/backoff | Strict priority, unfair locks, reader bias |
| **Primary Fix** | Lock ordering, Banker's, WFG + abort | Randomized exponential backoff, asymmetry | Aging, FIFO/fair queuing |

## 9. Real-World Usage
- **Ethernet CSMA/CD & Distributed Retries:** Early Ethernet collisions and microservice retry storms use **truncated binary exponential backoff with random jitter** specifically to prevent livelock.
- **Linux CFS & Fair Mutexes:** Linux uses fair scheduling (`vruntime`) to prevent CPU starvation and `fair` / `FIFO` queuing in `rwsem` (reader-writer semaphores) so a continuous stream of readers cannot starve a writer.

## 10. Common Misconceptions
- **Misconception:** *"Livelock is just a type of deadlock."*
  - **Correction:** In deadlock, threads are **blocked** and never change state; in livelock, threads are **actively executing** and changing state, just without forward progress.
- **Misconception:** *"If CPU usage is 0%, it must be starvation."*
  - **Correction:** 0% CPU across all involved threads usually indicates **deadlock**; in **starvation**, *other* threads are using the CPU and making progress while one victim waits.

## 11. Quick Revision
- **Deadlock:** Blocked, 0% CPU, no progress, circular wait. Fix: lock ordering / detection & recovery.
- **Livelock:** Active, high CPU, no progress, symmetric retrying. Fix: randomized exponential backoff / asymmetry.
- **Starvation:** Victim waits indefinitely while others progress. Fix: aging / fair (FIFO) queuing.
- **1-Minute Spoken Interview Answer:** *"Deadlock, livelock, and starvation are three distinct concurrency hazards. In a deadlock, threads are permanently blocked waiting on each other, consuming zero CPU and making zero progress. In a livelock, threads aren't blocked—they keep running and reacting to each other, like two threads repeatedly acquiring Lock A, failing trylock on B, releasing A, and retrying in lockstep—burning CPU without making progress. In starvation, the system as a whole makes progress, but one thread is indefinitely bypassed due to unfair locking or strict priorities. We fix deadlock with lock ordering, livelock with randomized exponential backoff, and starvation with aging or fair FIFO queues."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How can you tell deadlock apart from livelock using a CPU profiler or `top`?</summary>

- **Concise Answer (2–5 sentences):** Deadlocked threads are in a `SLEEP`/`BLOCKED` state and consume **0% CPU**, whereas livelocked threads remain `RUNNABLE`/`RUNNING` and typically burn **high or 100% CPU** per involved thread while throughput drops to zero.
- **Go Deeper:** A thread dump (`pstack`, `jstack`, or `gdb`) in a deadlock shows threads parked inside `pthread_mutex_lock` or `futex_wait`; in a livelock, stack traces show threads actively spinning in retry loops.
- **Likely Follow-Up:** *Could a livelock have low CPU if it uses `sleep(10ms)` on every retry?* Yes, if it sleeps briefly between futile retries, CPU usage will be low, but thread states will still cycle through `RUNNABLE` instead of remaining permanently parked.
- **Common Trap:** Saying "both have 0% CPU."
</details>

<details>
<summary>2. [Basic] Why does randomized jitter prevent livelock when exponential backoff alone might not?</summary>

- **Concise Answer (2–5 sentences):** If two threads collide and both use the exact same deterministic backoff (e.g., 10ms, then 20ms, then 40ms), they wake up at the exact same instant and collide again. Adding **random jitter** breaks their symmetry so one thread wakes up earlier, acquires both locks, and completes.
- **Go Deeper:** This is why distributed systems (AWS, gRPC, Ethernet) always pair exponential backoff with **Full Jitter** or **Equal Jitter**.
- **Likely Follow-Up:** *What is another way to break symmetry besides random jitter?* Using thread IDs (e.g., odd-ID thread backs off longer than even-ID thread) or enforcing a global lock order.
- **Common Trap:** Forgetting jitter and recommending fixed `sleep(10ms)` (which still allows lockstep collisions).
</details>

<details>
<summary>3. [Intermediate] Give a real-world example of starvation in synchronization primitives.</summary>

- **Concise Answer (2–5 sentences):** In a **reader-preferring reader-writer lock**, if Thread A (reader) holds the read lock and Thread W (writer) requests the write lock, any newly arriving readers (B, C, D...) are allowed to acquire the read lock immediately alongside A. If readers overlap continuously, the read count never drops to zero and the writer starves indefinitely.
- **Go Deeper:** To fix this, **writer-preferring** or **fair (FIFO)** reader-writer locks block new readers once a writer is waiting in the queue.
- **Likely Follow-Up:** *Can writer-preferring locks starve readers?* Yes, if a steady stream of writers arrives! Only a fair FIFO queue prevents starvation for both.
- **Common Trap:** Assuming reader-writer locks are automatically starvation-free.
</details>

<details>
<summary>4. [Basic] Does starvation require a cycle of waiting processes?</summary>

- **Concise Answer (2–5 sentences):** No. Starvation does not require a cycle at all; a single low-priority process waiting for CPU or a single writer waiting for a lock can starve simply because higher-priority tasks keep arriving ahead of it.
- **Go Deeper:** Deadlock requires all 4 Coffman conditions (including Circular Wait), whereas starvation can occur with just 1 resource and 1 waiting thread.
- **Likely Follow-Up:** *Can deadlock exist without starvation?* Every deadlocked process is permanently blocked, which is a form of total system stall rather than unfair bypassing, though some textbooks contrast them as "mutual blocking" vs. "unfair bypassing."
- **Common Trap:** Looking for a circular-wait cycle when diagnosing starvation.
</details>

<details>
<summary>5. [Intermediate] Explain how "aging" solves starvation in CPU scheduling and locks.</summary>

- **Concise Answer (2–5 sentences):** Aging gradually increases the effective priority of a waiting process the longer it waits without service. Eventually, even the lowest-priority process accumulates a higher priority than newly arriving high-priority tasks, guaranteeing it will be scheduled within a bounded time.
- **Go Deeper:** In lock/resource managers, aging can also mean switching from priority order to FIFO order for threads that have waited past a threshold.
- **Likely Follow-Up:** *Is there any downside to aging?* It can temporarily invert priorities, letting an aged batch job preempt a newly arrived interactive task, slightly increasing tail latency for interactive work.
- **Common Trap:** Confusing aging (priority boost over time) with round-robin time slicing.
</details>

<details>
<summary>6. [Intermediate] How can optimistic concurrency control (CAS / lock-free loops) cause livelock?</summary>

- **Concise Answer (2–5 sentences):** In a lock-free `compare_and_swap` (CAS) loop, if two threads repeatedly read the same shared variable, compute a new value, and both try to CAS—or if two threads repeatedly invalidate each other's cache lines or undo each other's state—one or more threads can spin in the retry loop indefinitely. Note that in true **lock-free** algorithms, *at least one* thread always succeeds per step (so the *system* makes progress, meaning an individual failing thread experiences **starvation**, whereas if *no* thread succeeds due to mutual interference, it is **livelock**).
- **Go Deeper:** That subtle distinction is why lock-free guarantees *system-wide* progress (freedom from deadlock and livelock), while **wait-free** guarantees *per-thread* progress (freedom from starvation too).
- **Likely Follow-Up:** *What is the difference between lock-free and wait-free?* Lock-free guarantees at least one thread makes progress; wait-free guarantees every thread finishes in a bounded number of steps.
- **Common Trap:** Calling per-thread CAS retries "livelock" when another thread *is* succeeding every time (that's starvation, not livelock).
</details>

<details>
<summary>7. [Basic] Which of the three (deadlock, livelock, starvation) can happen on a single-core CPU?</summary>

- **Concise Answer (2–5 sentences):** All three can occur on a single-core CPU. Deadlock occurs if Thread 1 acquires `A`, gets preempted, Thread 2 acquires `B` and blocks on `A`, and Thread 1 resumes and blocks on `B`. Starvation occurs via strict priority scheduling. Livelock can occur if Thread 1 acquires `A`, gets preempted, Thread 2 acquires `B`, fails `trylock(A)`, yields, and Thread 1 fails `trylock(B)`, yields—repeating on every context switch.
- **Go Deeper:** Even without multicore parallelism, preemptive time-slicing interleaves threads in ways that trigger all three hazards.
- **Likely Follow-Up:** *Which one is easiest to trigger on a single core?* Starvation (purely priority-driven) and deadlock (if a thread sleeps/blocks while holding a lock).
- **Common Trap:** Thinking concurrency bugs like deadlock or livelock only happen on multicore CPUs.
</details>

<details>
<summary>8. [Advanced] In a distributed system, how can a "retry storm" turn into a livelock?</summary>

- **Concise Answer (2–5 sentences):** When a backend service slows down under load, clients time out and immediately retry. The retries double or triple incoming traffic, keeping the backend saturated at 100% CPU processing doomed/timed-out requests, so *no* request finishes before its client timeout—a system-wide livelock.
- **Go Deeper:** Fixing this requires **exponential backoff with jitter**, **circuit breakers** (shedding load), and **retry budgets** (capping retries per second).
- **Likely Follow-Up:** *Why doesn't a simple timeout fix this?* Because aggressive retries without backoff amplify load instead of letting the server recover.
- **Common Trap:** Blaming the network instead of uncoordinated retry amplification.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Classify each scenario as **Deadlock**, **Livelock**, or **Starvation**:
1. A print queue always prints small jobs first; a 500-page job waits for 3 days while small jobs keep arriving.
2. Thread A holds `Lock1` and blocks on `Lock2`; Thread B holds `Lock2` and blocks on `Lock1`.
3. Two network nodes detect a packet collision, wait an identical fixed 5 ms, and retransmit simultaneously forever.

<details>
<summary>Solution</summary>

1. **Starvation** (other small jobs make progress, while the large job is indefinitely bypassed).
2. **Deadlock** (both threads are permanently blocked in a circular wait).
3. **Livelock** (both nodes are active and retrying, but zero packets ever succeed).

</details>

**Problem 2:** A developer replaces a blocking `lock(B)` with `if (!trylock(B)) { unlock(A); yield(); }` inside a `while` loop. Why can this still fail to make progress, and what is the cleanest fix?

<details>
<summary>Solution</summary>

- **Why it fails:** On a multi-core or even single-core system, `yield()` can bounce both threads back in sync, causing **livelock** with high context-switch overhead.
- **Cleanest fix:** Enforce a **global lock ordering** (`lock(min(A, B))` then `lock(max(A, B))`) so `trylock` isn't needed at all—or if `trylock` is required, add **randomized exponential backoff**.

</details>

## 14. Further Reading
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Deadlocks & Synchronization)
- Arpaci-Dusseau — *OSTEP*, Common Concurrency Problems: https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf
- AWS Architecture Blog — *Timeouts, Retries, and Backoff with Jitter*: https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/

---
**Navigation:** [Previous: Detection & Recovery](./03-detection-and-recovery.md) | [Module Index](./README.md) | Next: —
