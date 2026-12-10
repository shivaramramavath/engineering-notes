# Race Conditions and Critical Sections

> **Summary:** A race condition occurs when the correctness of concurrent execution depends on the non-deterministic interleaving of threads accessing shared mutable state, and a critical section is the code segment where that shared state is accessed and must satisfy mutual exclusion, progress, and bounded waiting.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Threads](../02-threads/README.md), [CPU Scheduling Criteria](../03-cpu-scheduling/00-scheduling-criteria.md) |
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
- **Race Condition:** A concurrency bug where two or more threads or processes read and write shared data without proper synchronization, making the final outcome depend on the exact timing/interleaving of execution.
- **Critical Section (CS):** A segment of code in which a thread accesses shared mutable resources (variables, buffers, files, kernel tables) that must not be concurrently accessed by more than one thread (for writes).
- **Critical-Section Problem:** Designing a synchronization protocol (`entry section` $\to$ `critical section` $\to$ `exit section` $\to$ `remainder section`) that satisfies three mandatory properties:
  1. **Mutual Exclusion:** At most one thread can execute inside its critical section at any instant.
  2. **Progress:** If no thread is in its critical section and some threads wish to enter, only threads not in their remainder sections can participate in deciding who enters next, and this decision cannot be postponed indefinitely.
  3. **Bounded Waiting:** There is a finite upper bound on how many times other threads are allowed to enter their critical sections after a thread has requested entry and before that request is granted (prevents starvation).

## 2. Why It Exists
Modern systems run threads concurrently via **preemptive time-slicing** (single-core interleaving) and **true parallelism** (multi-core CPUs). Even a single high-level statement like `counter++` compiles to multiple machine instructions (`LOAD`, `ADD`, `STORE`). Without synchronization around critical sections, preemptions or simultaneous core execution corrupt shared data structures silently.

## 3. Intuition & Analogy
Imagine a single-stall restroom on an airplane:
- **Critical Section:** Using the restroom.
- **Mutual Exclusion:** The door lock ensures only one passenger is inside at a time.
- **Progress:** If the restroom is empty and two passengers are waiting, they don't stand there forever bowing "after you, no after you" (livelock); one goes in immediately.
- **Bounded Waiting:** A fair line ensures nobody keeps cutting in front of the same waiting passenger forever (no starvation).

## 4. How It Works
A single `counter++` statement is **not atomic** at the CPU instruction level:

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant Mem as Shared counter (= 10)
    participant T2 as Thread 2

    T1->>Mem: LOAD R1, [counter] (reads 10)
    Note over T1: Preempted before STORE!
    T2->>Mem: LOAD R2, [counter] (reads 10)
    T2->>T2: ADD R2, 1 (R2 = 11)
    T2->>Mem: STORE [counter], R2 (writes 11)
    T1->>T1: ADD R1, 1 (R1 = 11)
    T1->>Mem: STORE [counter], R1 (overwrites 11!)
```

Both threads incremented `counter`, yet `counter` ended up as `11` instead of `12` (**lost update**).

### Structure of a Synchronized Process
```pseudo
do {
    // Entry Section: acquire permission / lock
    // Critical Section: read/modify shared state
    // Exit Section: release permission / lock
    // Remainder Section: independent local work
} while (true);
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Race Condition** | Outcome depends on non-deterministic timing/interleaving of concurrent operations. |
| **Data Race** | Specific memory-level race where two threads access the same memory location concurrently, at least one is a write, and there is no synchronization ordering them (Undefined Behavior in C/C++). |
| **Atomicity** | Property that an operation appears to execute indivisibly—either completely or not at all, with no intermediate state visible. |
| **Critical Section** | Code block accessing shared mutable state that requires synchronization. |
| **Mutual Exclusion** | Guarantee that at most one thread executes in the critical section at a time. |
| **Progress** | Guarantee against deadlock/livelock: if the CS is free and threads want in, someone enters in finite time. |
| **Bounded Waiting** | Guarantee against starvation: a waiting thread enters after at most a finite number of others. |
| **Lost Update** | Classic race anomaly where one thread's write overwrites another thread's concurrent write. |

## 6. Worked Example / Numerical
Suppose `counter = 0` initially, and **2 threads** each execute `counter++` (compiled as `LOAD`, `ADD 1`, `STORE`) **once**. What are the possible final values of `counter`?

- **Normal (non-overlapping) interleaving:**
  - `T1: LOAD(0) -> ADD(1) -> STORE(1)` then `T2: LOAD(1) -> ADD(2) -> STORE(2)` $\implies$ `counter = 2`.
- **Interleaved (lost update):**
  - `T1: LOAD(0)`, `T2: LOAD(0)`, `T1: ADD(1) -> STORE(1)`, `T2: ADD(1) -> STORE(1)` $\implies$ `counter = 1`.

**Follow-up (Classic Interview Puzzle):** What if 2 threads each run `for (i = 0; i < 100; i++) counter++` without locks? What is the **minimum** and **maximum** possible final value of `counter`?
- **Maximum:** `200` (if all increments happen without destructive overlap).
- **Minimum:** `2`! (Wait—how `2` instead of `100`? Trace: `T1` loads `0`, stalls; `T2` runs 99 iterations (`counter = 99`); `T1` stores `1`; `T2` loads `1`, stalls; `T1` finishes iterations 2..100 (`counter = 100`); `T2` stores `2` on its 100th iteration!)

## 7. Advantages, Disadvantages & Trade-Offs
- **Coarse-Grained Critical Sections (one big lock):** Easy to reason about and prevents races, but serializes threads and destroys multi-core scalability.
- **Fine-Grained Critical Sections (small locks per shard/bucket):** Maximizes parallelism, but increases memory overhead, code complexity, and **deadlock** risk when acquiring multiple locks.

## 8. Comparison Table
| Concept | What It Means | Example |
| :--- | :--- | :--- |
| **Data Race** | Concurrent unsynchronized memory accesses (at least one write) | Two threads doing `x++` without atomic/mutex |
| **Race Condition** | Logic bug from timing/ordering even if individual accesses are locked | Check-then-act: `if (!map.contains(k)) map.put(k, v)` with separate locks |
| **Mutual Exclusion** | Only 1 thread in CS at a time | Lock held around `counter++` |
| **Progress** | System makes forward decisions when CS is free | No deadlock in entry protocol |
| **Bounded Waiting** | Every waiting thread eventually enters | FIFO/ticket queue instead of pure spinning lottery |

## 9. Real-World Usage
- **Kernel Runqueues & Page Tables:** Linux protects per-CPU runqueues and `mm_struct` page tables with spinlocks/mutexes/RCU to prevent kernel memory corruption.
- **Database Transactions & Bank Ledgers:** Balance updates (`balance -= amount`) are classic read-modify-write critical sections protected by row locks or optimistic concurrency control (MVCC).
- **Race Detectors:** Tools like **ThreadSanitizer (TSan)** (`-fsanitize=thread`) and Go's `-race` flag instrument memory accesses to catch data races during testing.

## 10. Common Misconceptions
1. **"Single-core CPUs cannot have race conditions."** — False! Preemptive context switches can interrupt `T1` between `LOAD` and `STORE` and run `T2` on the exact same single core.
2. **"If every method on a class is synchronized (mutex-protected), there are no race conditions."** — False! A **check-then-act** sequence across two individually synchronized calls (e.g., `if (!cache.has(k)) cache.set(k, v)`) still has a race condition between the check and the set!
3. **"A race condition and a data race are identical."** — False. A data race is an unsynchronized conflicting memory access; a race condition is any timing-dependent logic flaw (you can have a race condition with zero data races, and in some lock-free algorithms you can have benign races if properly ordered atomically—though in C/C++, data races are UB).

## 11. Quick Revision
- **Race condition** = correctness depends on thread interleaving; **data race** = unsynchronized concurrent memory access (at least one write).
- `counter++` is **3 steps** (`LOAD`, `ADD`, `STORE`), not atomic.
- Every valid Critical Section solution must satisfy: **Mutual Exclusion**, **Progress**, and **Bounded Waiting**.
- Check-then-act (`if (x == 0) x = 1`) is a classic race condition even if reads and writes are individually atomic.
- **1-Minute Spoken Interview Answer:** "A race condition happens when two or more threads access shared mutable state concurrently and the result depends on their non-deterministic execution order—for example, two threads running `counter++` concurrently can lose updates because `LOAD`, `ADD`, and `STORE` interleave. A critical section is the code block that accesses that shared state. Any valid critical-section solution must guarantee three properties: mutual exclusion (only one thread inside at a time), progress (if the section is free and threads want in, one is chosen without indefinite delay), and bounded waiting (no thread starves forever)."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why isn't `counter++` thread-safe?</summary>

- **Concise Answer (2–5 sentences):** Because `counter++` is a read-modify-write operation that compiles to three separate machine instructions: load `counter` from memory into a register, increment the register, and store it back. A thread can be preempted—or run simultaneously on another core—between load and store, causing one thread to overwrite the other's increment.
- **Go Deeper:** Even on x86 where `inc [mem]` exists as one instruction, without a `LOCK` prefix it is *not* atomic across multiple CPU cores.
- **Likely Follow-Up:** *How do you make `counter++` thread-safe without a full mutex?* — Use hardware atomic operations like `std::atomic<int>` (`LOCK XADD` on x86).
- **Common Trap:** Saying "it's one line of C/Java/Python, so it's atomic." (Note: even in Python with the GIL, bytecode ops around compound expressions or C-extensions can interleave.)
</details>

<details>
<summary>2. [Basic] State and explain the three requirements of the Critical-Section Problem.</summary>

- **Concise Answer (2–5 sentences):** (1) **Mutual Exclusion:** at most one thread in the CS at a time. (2) **Progress:** if no thread is in the CS and some want to enter, only threads outside their remainder section participate in the selection, and selection completes in finite time (no deadlock/livelock). (3) **Bounded Waiting:** a waiting thread must be granted entry after at most a finite number of other threads enter (no starvation).
- **Go Deeper:** Notice why the "remainder section" clause is in Progress: a thread doing unrelated work (or sleeping forever in its remainder section) must never block other threads from entering the CS.
- **Likely Follow-Up:** *Can a solution satisfy Mutual Exclusion and Progress but fail Bounded Waiting?* — Yes! A simple `test_and_set` spinlock satisfies Mutual Exclusion and Progress, but a thread can spin forever while lucky threads keep grabbing the lock.
- **Common Trap:** Confusing Progress (no deadlock) with Bounded Waiting (no starvation).
</details>

<details>
<summary>3. [Basic] Can race conditions happen on a single-core CPU?</summary>

- **Concise Answer (2–5 sentences):** Yes. Whenever the OS uses preemptive multitasking, a timer interrupt or system call can context-switch Thread 1 out in the middle of its critical section and schedule Thread 2 onto the same core, corrupting shared state.
- **Go Deeper:** The only way a single-core CPU avoids races without locks is non-preemptive (cooperative) scheduling *and* no interrupt handlers touching the shared data.
- **Likely Follow-Up:** *Why do kernel interrupt handlers still need synchronization on a single core?* — Because hardware interrupts can fire inside a kernel critical section even if scheduling is disabled, so kernels disable local interrupts (`local_irq_save`) when sharing state with an ISR.
- **Common Trap:** Thinking you only need locks on multi-core processors.
</details>

<details>
<summary>4. [Intermediate] Distinguish between a "data race" and a "race condition" with an example.</summary>

- **Concise Answer (2–5 sentences):** A **data race** is a low-level memory conflict where two threads access the same memory location concurrently without synchronization and at least one is a write. A **race condition** is a higher-level semantic bug where program correctness depends on timing—which can occur even when every individual access is protected by a mutex.
- **Go Deeper:** Example of a race condition *without* a data race: `if (acct.getBalance() >= 100) { acct.withdraw(100); }` where `getBalance()` and `withdraw()` are both individually synchronized, but two threads both pass the `if` check before either withdraws, overdrawing the account.
- **Likely Follow-Up:** *How do you fix that check-then-act race?* — Wrap the entire check-and-withdraw compound operation inside a single critical section (one lock acquisition).
- **Common Trap:** Using the two terms interchangeably and claiming mutexes on getters/setters prevent all race conditions.
</details>

<details>
<summary>5. [Intermediate] Why is `volatile` in C/C++ NOT sufficient for thread synchronization?</summary>

- **Concise Answer (2–5 sentences):** In C/C++, `volatile` only tells the compiler not to optimize away or cache memory loads/stores in registers (intended for memory-mapped I/O); it does **not** make read-modify-write operations atomic and does **not** emit CPU memory barriers/fences against hardware out-of-order execution.
- **Go Deeper:** In Java and C#, `volatile` *does* provide visibility and ordering (acquire/release semantics), but still does *not* make `counter++` atomic!
- **Likely Follow-Up:** *What should you use in C++11+ instead?* — `std::atomic<T>` or `std::mutex`.
- **Common Trap:** Confusing C/C++ `volatile` with Java `volatile`, or thinking `volatile` makes `x++` atomic.
</details>

<details>
<summary>6. [Intermediate] What is a TOCTOU (Time-of-Check to Time-of-Use) race condition?</summary>

- **Concise Answer (2–5 sentences):** TOCTOU is a check-then-act race where a program checks a resource's state (e.g., file permissions or balance) and then acts on it later, assuming the state didn't change in between. A concurrent thread or process can alter the resource between the check and the use.
- **Go Deeper:** In OS security, TOCTOU on symlinks (`access(path)` followed by `open(path)`) is mitigated by using file-descriptor-relative operations (`openat`, `fstat` on the already-opened fd).
- **Likely Follow-Up:** *Give a database example of TOCTOU.* — Reading `stock = 1` in `Read Committed` and then updating `stock = stock - 1` without `SELECT ... FOR UPDATE` or an atomic `WHERE stock >= 1` predicate.
- **Common Trap:** Thinking TOCTOU only applies to filesystem syscalls rather than any unsynchronized check-then-act pattern.
</details>

<details>
<summary>7. [Advanced] Why is a simple "disable interrupts" approach valid on a uniprocessor kernel but broken on an SMP (multi-core) kernel?</summary>

- **Concise Answer (2–5 sentences):** Disabling interrupts on Core 0 stops timer preemption and ISRs on Core 0, which prevents interleaving on a single-core CPU. However, Core 1 continues executing independently and can simultaneously read/write the exact same shared kernel memory, causing a data race.
- **Go Deeper:** Furthermore, disabling interrupts for too long drops hardware events and ruins real-time latency. SMP kernels therefore combine `spin_lock_irqsave` (which disables local interrupts *and* acquires an atomic spinlock across cores).
- **Likely Follow-Up:** *Why does `spin_lock_irqsave` still disable local interrupts on SMP?* — To prevent an interrupt handler on the *same* core from trying to acquire the same spinlock and deadlocking against the interrupted thread.
- **Common Trap:** Thinking disabling interrupts disables them across all CPU cores globally (in practice, `cli` only affects the local core).
</details>

<details>
<summary>8. [Advanced] In the 2-thread `counter++` (100 iterations each) puzzle, explain why the minimum possible value is 2 and not 1.</summary>

- **Concise Answer (2–5 sentences):** Each thread must write at least its own final value, and the thread that writes last must have read *some* value $\ge 1$ on its final iteration (unless it read `0` on its final iteration—Wait: `T1` reads `0` on iteration 1, stalls; `T2` runs 99 iterations; `T1` writes `1`; `T2` reads `1` on iteration 100, stalls; `T1` finishes all remaining iterations; `T2` writes `2`). `1` is impossible because the last-writing thread's 100th `LOAD` must happen after its own 99th `STORE` (or after `T1`'s `1`), Wait: what if `T2` loads `0` on iteration 1, stalls, `T1` runs all 100 iterations (`100`), and `T2` writes `1`? That's `T2`'s *1st* iteration, not its 100th—`T2` still has 99 more iterations to run, which will read $\ge 1$ and write $\ge 2$!
- **Go Deeper:** Thus, on its 100th iteration, the final writer `T2` could at earliest have loaded `1` (written by `T1`'s 1st iteration), making `1 + 1 = 2` the strict mathematical minimum!
- **Likely Follow-Up:** *What if there are $N$ threads each doing 100 iterations?* — The minimum is still `2` (for $N \ge 2$)!
- **Common Trap:** Answering `100` (assuming threads only lose 1 update per pair) or `1` (forgetting the stalled thread still has 99 iterations left).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Two threads `T1` and `T2` share `x = 5`. `T1` executes `x = x + 2;` and `T2` executes `x = x * 3;`, each compiled to `LOAD -> OP -> STORE`. List all possible final values of `x`.

<details>
<summary>Solution</summary>

1. `T1` finishes before `T2` starts: $(5 + 2) \times 3 = 21$.
2. `T2` finishes before `T1` starts: $(5 \times 3) + 2 = 17$.
3. Both load `5`, `T1` stores `7`, `T2` overwrites with $5 \times 3 = 15$.
4. Both load `5`, `T2` stores `15`, `T1` overwrites with $5 + 2 = 7$.
Possible final values: **7, 15, 17, 21**.
</details>

## 14. Further Reading
- [OSTEP — Concurrency: An Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Peterson's Algorithm & Hardware Atomics](./01-peterson-and-hardware-atomics.md)
