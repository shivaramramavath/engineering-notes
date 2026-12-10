# Classical Synchronisation Problems

> **Summary:** The three classical synchronisation problems—Producer-Consumer (Bounded Buffer), Readers-Writers, and Dining Philosophers—benchmark how synchronization primitives handle bounded capacity, shared-vs-exclusive access, and multi-resource deadlock/starvation.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Mutex, Spinlock & Semaphore](./02-mutex-spinlock-semaphore.md), [Monitors & Condition Variables](./03-monitors-and-condition-variables.md) |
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
1. **Producer-Consumer (Bounded Buffer):** Producers generate items into a fixed-size buffer of capacity $N$; consumers remove items. Must prevent producers from writing to a full buffer, consumers from reading an empty buffer, and concurrent buffer corruption.
2. **Readers-Writers:** Multiple **readers** may read a shared resource concurrently, but a **writer** requires exclusive access (no other readers or writers). Variants differ on whether readers or writers get priority (and whether starvation is prevented).
3. **Dining Philosophers:** $N$ (typically 5) philosophers sit around a circular table with 1 chopstick between each pair. Each philosopher needs **both** left and right chopsticks to eat. Models multi-resource allocation prone to **deadlock** and **starvation**.

## 2. Why It Exists
These three problems distill nearly every real-world concurrency pattern into minimal benchmarks:
- **Producer-Consumer** $\to$ message queues, thread pools, OS pipes, video/audio ring buffers.
- **Readers-Writers** $\to$ database locks, routing tables, in-memory caches, OS file/VFS locks.
- **Dining Philosophers** $\to$ multi-lock acquisition, distributed transactions, avoiding circular-wait deadlocks.

## 3. Intuition & Analogy
- **Producer-Consumer:** A conveyor belt at a bakery holding at most $N$ trays—bakers pause if the belt is full; cashiers pause if the belt is empty.
- **Readers-Writers:** A museum exhibit vs. a curator cleaning it—hundreds of visitors can view the painting simultaneously, but while the curator restores it, the room must be empty.
- **Dining Philosophers:** Five people at a round table each trying to pick up their left fork first—if all five pick up their left fork at the same instant, everyone holds one fork and waits forever for the right fork (deadlock!).

## 4. How It Works

### A. Producer-Consumer (3-Semaphore Solution)
```pseudo
semaphore mutex = 1;       // protects buffer indices
semaphore empty = N;       // counts free slots (initially N)
semaphore full  = 0;       // counts filled slots (initially 0)

// Producer:
wait(empty);               // MUST be outside mutex!
wait(mutex);
buffer.push(item);
signal(mutex);
signal(full);

// Consumer:
wait(full);                // MUST be outside mutex!
wait(mutex);
item = buffer.pop();
signal(mutex);
signal(empty);
```

### B. Readers-Writers (First Variant: Reader-Preference)
```pseudo
semaphore rw_mutex = 1;    // shared by writers and first/last reader
semaphore mutex    = 1;    // protects read_count
int read_count     = 0;

// Reader:
wait(mutex);
read_count++;
if (read_count == 1) wait(rw_mutex);   // first reader locks out writers
signal(mutex);
// --- READ ---
wait(mutex);
read_count--;
if (read_count == 0) signal(rw_mutex); // last reader lets writers in
signal(mutex);

// Writer:
wait(rw_mutex);
// --- WRITE ---
signal(rw_mutex);
```
*(Note: To prevent writer starvation, add a `turnstile` semaphore that both readers and writers must pass through in FIFO order.)*

### C. Dining Philosophers (Deadlock-Free Solutions)
```mermaid
flowchart LR
    P["Philosopher i"] --> A["Solution 1: Asymmetric (last picks right first)"]
    P --> B["Solution 2: Global Resource Ordering (min(L,R) first)"]
    P --> C["Solution 3: Room Sem (at most N-1 seated)"]
    P --> D["Solution 4: Monitor (check both neighbors atomically)"]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Bounded Buffer** | Fixed-capacity circular queue shared between producers and consumers. |
| **Reader-Preference RW** | Allows new readers to enter even if a writer is waiting (risks **writer starvation**). |
| **Writer-Preference / Fair RW** | Blocks new readers once a writer arrives (or uses a FIFO turnstile) to prevent writer starvation. |
| **Turnstile Semaphore** | A `mutex`-like semaphore (`turnstile = 1`) that forces readers and writers to queue fairly behind each other. |
| **Resource Hierarchy** | Assigning a global numeric order to locks (`chopstick[0..4]`) and always acquiring lower-ID before higher-ID to break circular wait. |

## 6. Worked Example / Numerical
**Why Swapping `wait(empty)` and `wait(mutex)` in Producer-Consumer Deadlocks:**
Suppose a buggy Producer writes:
```pseudo
wait(mutex);   // BUG: acquired mutex BEFORE checking empty!
wait(empty);
```
1. Buffer is **full** (`empty == 0`).
2. Producer acquires `mutex` (`mutex = 0`) and then blocks on `wait(empty)`.
3. Consumer tries to run so it can consume an item and call `signal(empty)`: it calls `wait(mutex)` and **blocks** because Producer holds `mutex`!
4. **Deadlock!** Producer waits for Consumer to `signal(empty)`; Consumer waits for Producer to `signal(mutex)`.

**Why Asymmetric Chopsticks Breaks Dining Philosophers Deadlock:**
For $N = 5$ philosophers (`0..4`), philosophers `0..3` pick up `chopstick[i]` then `chopstick[(i+1)%5]`, while philosopher `4` picks up `chopstick[0]` (right) then `chopstick[4]` (left)—which is simply **global resource ordering** (`min(i, (i+1)%5)` first)! Since every edge in the wait-for graph goes from lower ID to higher ID, a cycle is mathematically impossible.

## 7. Advantages, Disadvantages & Trade-Offs
- **Producer-Consumer (Semaphores vs. Monitor/CV):** Semaphores need 3 primitives (`mutex`, `empty`, `full`) and strict `wait` ordering; a Monitor (`1 mutex + 2 CVs: not_full, not_empty`) is often easier to extend (e.g., batch pops, shutdown flags).
- **Readers-Writers:** Reader-preference maximizes read throughput but starves writers; Fair/Turnstile prevents starvation at slightly lower read concurrency.
- **Dining Philosophers:** Resource ordering (`min` first) requires zero extra semaphores/arbitrators, whereas a central Monitor/waiter allows maximum parallelism (up to $\lfloor N/2 \rfloor = 2$ philosophers eating simultaneously) without asymmetric code.

## 8. Comparison Table
| Problem | Core Hazard | Classic Fix | Real-World Counterpart |
| :--- | :--- | :--- | :--- |
| **Producer-Consumer** | Buffer overflow/underflow + lock inversion deadlock | Acquire `empty`/`full` **before** `mutex` (or use Monitor + 2 CVs) | Go channels, Kafka, `BlockingQueue`, Unix pipes |
| **Readers-Writers** | Writer starvation (or reader starvation) | **Turnstile** semaphore (FIFO fairness) or `rwlock` | DB read/write locks, `std::shared_mutex`, RCU |
| **Dining Philosophers** | Circular-wait deadlock + starvation | Resource ordering (`min` chopstick first), $N-1$ seats, or Monitor | Multi-row DB transactions, multi-lock acquisition |

## 9. Real-World Usage
- **Bounded Buffers:** `java.util.concurrent.ArrayBlockingQueue`, Python `queue.Queue`, Linux kernel `kfifo` and pipe buffers.
- **Readers-Writers:** Linux `rw_semaphore`, POSIX `pthread_rwlock_t`, C++17 `std::shared_mutex` (plus Linux **RCU** for lock-free reads).
- **Resource Ordering (Dining Philosophers):** Linux VFS (`inode` lock ordering by pointer/inode address when renaming files across two directories) and database lock managers.

## 10. Common Misconceptions
1. **"In Producer-Consumer, `signal(mutex)` and `signal(full)` order matters as much as `wait()` order."** — False! Releasing (`signal`) never blocks, so swapping `signal(mutex)` and `signal(full)` does not deadlock (though unlocking `mutex` *before* `signal(full)` is slightly better for performance). Only the **`wait()` order** causes deadlock!
2. **"Reader-preference Readers-Writers is deadlock-free and starvation-free."** — It is deadlock-free, **not** starvation-free: continuous overlapping readers will starve writers forever.
3. **"Adding a timeout to Dining Philosophers solves deadlock without any downside."** — False! If all 5 philosophers pick up left, time out after 10 ms, drop, and retry in lockstep, they enter **livelock** (randomized exponential backoff or resource ordering is needed).

## 11. Quick Revision
- **Producer-Consumer:** Always `wait(empty)` / `wait(full)` **before** `wait(mutex)`—never inside `mutex`.
- **Readers-Writers:** First reader acquires `rw_mutex`, last reader releases `rw_mutex`; add a **turnstile** semaphore to prevent writer starvation.
- **Dining Philosophers:** Deadlocks when all $N$ grab one chopstick; fixed by **resource ordering** (pick lower-numbered chopstick first), limiting seated philosophers to **$N - 1$**, or **atomic both-or-none** via a monitor.
- **1-Minute Spoken Interview Answer:** "The three classical synchronization problems model core concurrency hazards. Producer-Consumer coordinates a bounded buffer using `empty`, `full`, and `mutex`—and the golden rule is always wait on `empty` or `full` *before* acquiring `mutex` to avoid deadlock. Readers-Writers allows concurrent reads with exclusive writes; basic reader-preference can starve writers, which we fix with a turnstile semaphore or fair `rwlock`. Dining Philosophers models circular-wait deadlock when $N$ threads need two adjacent locks; we break the cycle via global lock ordering (always lock the lower ID first), limiting concurrency to $N-1$, or acquiring both locks atomically under a monitor."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why does Producer-Consumer deadlock if `wait(mutex)` is placed before `wait(empty)`?</summary>

- **Concise Answer (2–5 sentences):** If the buffer is full (`empty == 0`), a producer acquires `mutex` and then blocks on `wait(empty)`. When a consumer arrives to free a slot, it must first call `wait(mutex)`—which blocks because the producer holds `mutex`. Neither thread can proceed, causing a permanent deadlock.
- **Go Deeper:** The same deadlock happens symmetrically if a consumer calls `wait(mutex)` before `wait(full)` when the buffer is empty.
- **Likely Follow-Up:** *Does swapping `signal(mutex)` and `signal(full)` also cause deadlock?* — No, `signal()` never blocks, though releasing `mutex` first avoids waking a consumer that immediately blocks on `mutex`.
- **Common Trap:** Thinking `mutex` protects `empty` and `full`—semaphores are already atomic, so `mutex` only needs to protect the buffer array/indices!
</details>

<details>
<summary>2. [Basic] How does the First Readers-Writers solution starve writers, and how do you fix it?</summary>

- **Concise Answer (2–5 sentences):** In reader-preference Readers-Writers, as long as at least one reader is inside (`read_count > 0`), newly arriving readers bypass `rw_mutex` and enter immediately. If readers keep overlapping, `read_count` never drops to 0, starving a waiting writer forever. Adding a **turnstile** semaphore that both readers and writers must acquire on entry forces new readers to queue behind a waiting writer.
- **Go Deeper:** With a turnstile, once a writer arrives and waits on `turnstile` (or holds `turnstile` while waiting on `rw_mutex`), existing readers finish and drain `read_count` to 0, then the writer runs!
- **Likely Follow-Up:** *What happens if you give strict priority to writers instead?* — Then continuous writers can starve readers! A FIFO turnstile gives **fair** starvation-free progress to both.
- **Common Trap:** Claiming `rw_mutex` alone prevents writer starvation.
</details>

<details>
<summary>3. [Basic] List three ways to prevent deadlock in the Dining Philosophers problem.</summary>

- **Concise Answer (2–5 sentences):** (1) **Resource ordering:** number chopsticks `0..N-1` and require every philosopher to pick up the lower-numbered chopstick first (equivalently, make one philosopher asymmetric). (2) **Limit diners:** use a `room` semaphore initialized to $N - 1$ so at least one philosopher can always grab two chopsticks. (3) **Monitor:** check and pick up *both* chopsticks atomically inside a critical section, sleeping on a CV if either is busy.
- **Go Deeper:** Only #3 (Chandy-Misra or Monitor with per-philosopher CVs) also guarantees **starvation freedom** and maximum parallelism; #1 and #2 prevent deadlock, though a philosopher could theoretically still starve if neighbors alternate eating.
- **Likely Follow-Up:** *In a 5-philosopher table, how many philosophers can eat at the exact same time?* — $\lfloor 5 / 2 \rfloor = 2$ (e.g., philosophers 0 and 2).
- **Common Trap:** Suggesting "pick up left, if right is busy, drop left and immediately retry"—that fixes deadlock but introduces **livelock**.
</details>

<details>
<summary>4. [Intermediate] Implement Bounded Buffer using a Mutex and two Condition Variables (`not_full`, `not_empty`).</summary>

- **Concise Answer (2–5 sentences):** Lock `mutex`. Producer loops `while (count == N) wait(not_full, mutex);`, inserts item, increments `count++`, calls `signal(not_empty)`, and unlocks. Consumer loops `while (count == 0) wait(not_empty, mutex);`, pops item, decrements `count--`, calls `signal(not_full)`, and unlocks.
- **Go Deeper:** Using *two* separate condition variables (`not_full` and `not_empty`) avoids waking producers when a producer adds an item, allowing `signal()` instead of `broadcast()`.
- **Likely Follow-Up:** *What if you only had ONE condition variable (like Java `synchronized`)?* — Then you must use `notifyAll()` / `broadcast()` so a producer doesn't accidentally wake another producer and lose the wakeup.
- **Common Trap:** Using `if (count == N)` instead of `while (count == N)`.
</details>

<details>
<summary>5. [Intermediate] In a Single-Producer, Single-Consumer (SPSC) ring buffer, do you even need a mutex or semaphores?</summary>

- **Concise Answer (2–5 sentences):** No! With exactly one producer (modifying only `tail`) and one consumer (modifying only `head`), an SPSC ring buffer can be completely **lock-free** using atomic acquire/release loads and stores on `head` and `tail` (assuming busy-waiting or backpressure is acceptable).
- **Go Deeper:** This is why SPSC ring buffers (like LMAX Disruptor or Linux kernel `kfifo` SPSC mode) are among the fastest IPC mechanisms—zero mutex contention and zero kernel syscalls when non-empty/non-full.
- **Likely Follow-Up:** *Does that still work with 2 producers (MPSC)?* — No, two producers writing `tail` will race unless they use `CAS` or a lock.
- **Common Trap:** Claiming *every* producer-consumer buffer requires a mutex.
</details>

<details>
<summary>6. [Intermediate] How does Linux VFS avoid Dining-Philosophers-style deadlock when `rename(dirA/f1, dirB/f2)` locks two directories?</summary>

- **Concise Answer (2–5 sentences):** If Thread 1 renames `dirA -> dirB` while Thread 2 renames `dirB -> dirA`, naive locking deadlocks. Linux VFS uses **lock ordering** (comparing inode/dentry hierarchy or pointer addresses so ancestors and lower-ordered locks are always acquired before descendants/higher-ordered locks).
- **Go Deeper:** This is the exact real-world generalization of the Dining Philosophers resource-hierarchy solution.
- **Likely Follow-Up:** *What if you can't define a static order upfront?* — Use `trylock` + backoff (release first lock if second `trylock` fails), as `std::lock(m1, m2)` does in C++.
- **Common Trap:** Thinking databases and OS kernels just "hope" two-lock acquisitions don't happen in reverse order.
</details>

<details>
<summary>7. [Advanced] Why does `turnstile` in the Fair Readers-Writers problem prevent writer starvation?</summary>

- **Concise Answer (2–5 sentences):** Both readers and writers must pass through `wait(turnstile)` -> `signal(turnstile)` (or hold `turnstile` for writers). When a writer arrives and waits on `turnstile` (or holds `turnstile` while waiting on `rw_mutex`), every subsequent reader blocks at `turnstile` instead of sneaking into the active reader group. Once active readers finish and release `rw_mutex`, the writer enters.
- **Go Deeper:** Specifically, if the writer does `wait(turnstile); wait(rw_mutex); ... signal(turnstile); signal(rw_mutex);` while readers do `wait(turnstile); signal(turnstile); wait(mutex); ...`, a waiting writer holds `turnstile`, blocking all new readers immediately!
- **Likely Follow-Up:** *Does this also prevent reader starvation?* — Yes, because `turnstile` is a FIFO queue of waiting threads, so queued readers and writers alternate fairly.
- **Common Trap:** Placing `wait(turnstile)` inside `wait(mutex)`—which would deadlock if a writer holds `turnstile` while waiting on `rw_mutex` and the last reader needs `mutex` to exit!
</details>

<details>
<summary>8. [Advanced] In Dining Philosophers, how does the Monitor solution avoid starvation as well as deadlock?</summary>

- **Concise Answer (2–5 sentences):** In Tanenbaum's/OSTEP's Monitor solution (using `state[N] = {THINKING, HUNGRY, EATING}` and `cond self[N]`), a philosopher only transitions to `EATING` when both neighbors are not `EATING`. While it prevents deadlock, a single hungry philosopher could still be starved by conspiring alternating neighbors unless you also track waiting age or prevent a neighbor from eating twice while `i` is `HUNGRY` (Chandy-Misra dirty/clean forks).
- **Go Deeper:** **Chandy-Misra (1984)** solves Dining Philosophers in a completely distributed, deadlock-free, and starvation-free manner using an acyclic graph of "dirty" vs "clean" chopsticks!
- **Likely Follow-Up:** *Is the basic `state[N]` Monitor solution starvation-free?* — Not strictly if neighbors alternate in perfect synchrony, though it is deadlock-free.
- **Common Trap:** Assuming deadlock-free automatically implies starvation-free.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** In a Producer-Consumer buffer of size `N = 5`, initially `empty = 5, full = 0, mutex = 1`. Suppose 3 items are produced, 1 item is consumed, and 2 more items are produced. What are the values of `empty`, `full`, and `mutex`?

<details>
<summary>Solution</summary>

- Net items in buffer $= 3 - 1 + 2 = 4$.
- `empty = 5 - 4 = 1`, `full = 4`, `mutex = 1` (assuming all operations completed).
</details>

## 14. Further Reading
- [OSTEP — Semaphores (Producer-Consumer, Readers-Writers, Dining Philosophers)](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-sema.pdf)

---
**Navigation:** [Previous: Monitors & Condition Variables](./03-monitors-and-condition-variables.md) | [Module Index](./README.md) | [Next: Priority Inversion & Mars Pathfinder](./05-priority-inversion.md)
