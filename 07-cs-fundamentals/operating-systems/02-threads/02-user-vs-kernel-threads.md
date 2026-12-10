# User-Level vs. Kernel-Level Threads

> **Summary:** User-level threads (ULTs) are managed entirely in user space for ultra-fast creation and switching, whereas kernel-level threads (KLTs) are managed by the OS kernel to achieve true multi-core parallelism and independent blocking.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Threading Models](./01-threading-models.md) |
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
Threads can be implemented at two distinct layers:
- **User-Level Threads (ULTs):** Execution contexts (stack + register save area) managed completely by a **user-space library or runtime** (e.g., fibers, coroutines, goroutines). The OS kernel has **zero awareness** of individual ULTs.
- **Kernel-Level Threads (KLTs):** Execution contexts created, tracked, and scheduled **directly by the OS kernel** (e.g., Linux `task_struct` via `clone()`, Windows threads). Each KLT can be independently dispatched onto any physical CPU core.

## 2. Why It Exists
- **Why ULTs exist:** Crossing into kernel mode (`clone()`, `sched_yield()`, `futex()`) takes hundreds of nanoseconds to microseconds and consumes pinned kernel stack RAM. User-space libraries can switch ULTs in **tens of nanoseconds** with a simple user-space function call.
- **Why KLTs exist:** Only the OS kernel controls physical CPU cores and hardware interrupts. Without KLTs, an application cannot use multiple CPU cores simultaneously, and a single blocking syscall or page fault freezes the whole process.

## 3. Intuition & Analogy
Think of **a relay team vs. individual runners registered in a race**:
- **ULTs:** A runner wearing 4 different hats. Only the runner themselves knows which hat (task) they're currently working on; swapping hats takes 1 millisecond, *but* the race official (kernel) only gives them **one lane**—and if they trip (blocking syscall), all 4 tasks stop!
- **KLTs:** 4 separate runners officially registered with the race official (kernel). Each gets their own lane (CPU core), and if one stops to tie their shoe (I/O wait), the other 3 keep sprinting.

## 4. How It Works
Compare how a context switch happens in a ULT vs. a KLT:

```mermaid
flowchart LR
    subgraph ULT["User-Level Thread Switch (Ring 3 Only)"]
        U1["ULT A Running"] -->|"Runtime call: swap registers & RSP (~30 ns)"| U2["ULT B Running"]
    end

    subgraph KLT["Kernel-Level Thread Switch (Ring 3 -> Ring 0 -> Ring 3)"]
        K1["KLT A Running"] -->|"Timer IRQ / Syscall"| Kern["Kernel Scheduler (Save TCB, Pick Next)"]
        Kern -->|"SYSRET / IRET (~1.5 us)"| K2["KLT B Running"]
    end
```

- **ULT Switch:** Saves callee-saved registers onto `ULT A`'s user stack, sets `RSP` to `ULT B`'s user stack, and `ret`s into `ULT B`. **Zero syscalls.**
- **KLT Switch:** Enters Ring 0, saves full register state into `task_struct` / kernel stack, runs the OS scheduler (e.g., Linux CFS), and returns to Ring 3 in `KLT B`.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Cooperative Multitasking** | Scheduling where a ULT must explicitly yield (`await`, channel op, `yield`) to let another ULT run. |
| **Preemptive Multitasking** | Scheduling where the OS kernel (or timer signal) forcibly interrupts a thread when its quantum expires. |
| **Kernel Stack** | Small (~8–16 KiB) per-KLT stack in Ring 0 used while executing syscalls and interrupt handlers. |
| **Fiber / Coroutine** | User-space cooperative thread with its own stack (stackful) or state machine (stackless `async`/`await`). |
| **Kernel Thread (kthread)** | A KLT that runs *only* inside kernel space (e.g., Linux `kswapd`, `kworker`) with no user-space memory. |

## 6. Worked Example / Numerical
**Scenario — Memory & Switch Budget for `50,000` Concurrent Tasks:**
Compare pure **KLTs** (Linux `pthreads`, `8 MiB` user stack reservation, `16 KiB` kernel stack, `1.5 µs` switch) vs. **ULTs** (Go goroutines / fibers, `2 KiB` initial stack, `0` extra kernel stack, `50 ns` switch):
1. **Kernel Memory Overhead:**
   - `50,000` KLTs: `50,000 * (16 KiB kernel stack + 8 KiB task_struct) ≈ 1.2 GiB` of **unswappable pinned kernel RAM**.
   - `50,000` ULTs on `8` KLTs: `8 * 24 KiB = 192 KiB` kernel RAM + `50,000 * 2 KiB = 100 MiB` swappable user RAM!
2. **Switch Time for `1,000,000` Task Switches/sec:**
   - KLTs: `1,000,000 * 1.5 µs = 1.5 seconds` of CPU time per second (consumes 1.5 full cores just switching).
   - ULTs: `1,000,000 * 50 ns = 50 ms` of CPU time per second (5% of 1 core).

## 7. Advantages, Disadvantages & Trade-Offs
- **ULTs:**
  - *Pros:* Ultra-fast creation/switching (no Ring 0 trap), tiny memory footprint, customizable app-specific scheduling.
  - *Cons:* Cannot span multiple cores without `M:N` KLTs; one blocking syscall or page fault stalls the underlying KLT; cooperative ULTs can starve siblings if one runs a tight CPU loop without yielding (unless runtime injects preemption, like Go 1.14+ async preemption).
- **KLTs:**
  - *Pros:* True multi-core parallelism, OS-preemptive fairness, isolated blocking on syscalls and page faults.
  - *Cons:* Syscall overhead for creation/synchronization, pinned kernel stack memory, slower context switches.

## 8. Comparison Table
| Attribute | User-Level Threads (ULT) | Kernel-Level Threads (KLT) |
| :--- | :--- | :--- |
| **Managed By** | User-space library / runtime | OS Kernel |
| **Kernel Awareness** | None | Full (`task_struct` per thread) |
| **Switch Overhead** | Tens of nanoseconds (Ring 3) | Microseconds (Ring 3 <-> Ring 0) |
| **Scheduling** | Usually cooperative (or runtime-preemptive) | OS-preemptive (timer IRQ) |
| **Multi-Core Parallelism** | Only if multiplexed onto multiple KLTs (`M:N`) | **Native** (scheduler dispatches across cores) |
| **Blocking Syscall / Page Fault** | Blocks underlying KLT | Blocks only that KLT |
| **Memory per Thread** | Few KiB (user space) | User stack + pinned Kernel stack + PCB/TCB |

## 9. Real-World Usage
- **OS Layer:** Linux (`pthreads`/NPTL), Windows (`CreateThread`), and macOS all provide **KLTs** (`1:1`).
- **Application / Language Layer:** High-concurrency servers combine KLTs (one per core) with **ULTs**—such as Go goroutines, Kotlin coroutines, Rust `tokio` tasks, and Java Virtual Threads.
- **Database / Gaming Engines:** Use custom user-space fiber pools (e.g., Windows Fibers, Boost.Fiber) to avoid OS context switches in hot pipelines.

## 10. Common Misconceptions
1. **"Kernel-Level Threads are the same as Kernel Threads (`kworker`)."** — Subtle naming trap! **Kernel-Level Threads (KLTs)** are OS-scheduled threads backing *user-space* processes (`pthreads`), whereas **kernel threads (`kthreadd` / `kworker`)** live purely inside Ring 0 to run background OS tasks.
2. **"User-level threads can never be preempted."** — Mostly true historically, *but* modern runtimes like Go (since Go 1.14) send OS signals (`SIGURG`) to preempt long-running CPU-bound goroutines in user space!
3. **"ULTs never use the kernel."** — They avoid the kernel for *creation and switching*, but still rely on KLTs underneath to run on CPU cores and perform I/O syscalls.

## 11. Quick Revision
- **ULT:** User-space managed, ~30–100 ns switch, tiny stack, no native multi-core without `M:N` KLTs.
- **KLT:** Kernel-managed, ~1–3 µs switch, pinned kernel stack, native multi-core + OS preemption + independent blocking.
- **Page Faults:** A page fault in a ULT still blocks the underlying KLT in the kernel until the page is fetched from disk.
- **Modern Best Practice:** `1:1` KLTs for general apps; `M:N` (ULTs over `N` KLTs) for massive I/O concurrency (100k+ tasks).
- **1-Minute Spoken Interview Answer:** "User-level threads are created and scheduled entirely by a user-space library or runtime without kernel involvement, whereas kernel-level threads are managed directly by the OS kernel. Because ULTs stay in user mode, creating and switching them takes tens of nanoseconds and uses tiny stacks, compared to microseconds and pinned kernel stacks for KLTs. However, the OS kernel only schedules KLTs onto CPU cores—so pure ULTs can't use multiple cores and a single blocking syscall or page fault freezes the underlying KLT. That's why modern systems use `1:1` KLTs at the OS layer, and high-concurrency runtimes like Go or Java Virtual Threads layer `M:N` user-level tasks on top of a core-sized pool of KLTs."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the main difference between User-Level Threads and Kernel-Level Threads?</summary>

- **Concise Answer (2–5 sentences):** **User-level threads (ULTs)** are managed entirely by a user-space library or language runtime, invisible to the OS kernel; they are fast to create and switch but rely on underlying kernel threads for CPU time. **Kernel-level threads (KLTs)** are managed directly by the OS kernel, allowing true multi-core parallelism and independent blocking on I/O, at the cost of kernel memory and syscall overhead.
- **Go Deeper:** A ULT switch swaps registers in Ring 3 (~50 ns), whereas a KLT switch traps into Ring 0 (~1–3 µs).
- **Likely Follow-Up:** Which one can run on 8 CPU cores simultaneously? *Answer:* KLTs (or ULTs multiplexed onto at least 8 KLTs).
- **Common Trap:** Saying ULTs "run directly on hardware without the OS."
</details>

<details>
<summary>2. [Basic] What happens when a User-Level Thread incurs a major Page Fault?</summary>

- **Concise Answer (2–5 sentences):** Because the OS kernel handles page faults and has no knowledge of individual ULTs, the kernel blocks the **entire underlying KLT** until the missing page is read from disk. If the process is using `M:1` (only one KLT), all other ULTs stall; in `M:N`, other KLTs continue running, though that one KLT is paused.
- **Go Deeper:** Unlike `read()` on a non-blocking socket, you cannot easily make a memory access "non-blocking" via `epoll`.
- **Likely Follow-Up:** How do latency-sensitive apps avoid page faults on ULTs? *Answer:* Pre-faulting memory at startup or using `mlock()`/`mlockall()` to pin pages in RAM.
- **Common Trap:** Claiming user-space runtimes can intercept page faults without kernel blocking (unless using `userfaultfd`, which is rare).
</details>

<details>
<summary>3. [Basic] Why are Kernel-Level Threads more expensive to create than User-Level Threads?</summary>

- **Concise Answer (2–5 sentences):** Creating a KLT requires a system call (`clone()`), allocating a kernel `task_struct` and a pinned kernel stack (~8–16 KiB), registering the thread with the OS scheduler, and initializing security/signal structures. Creating a ULT simply allocates a small buffer on the user-space heap for a stack and pushes an entry onto a user-space queue.
- **Go Deeper:** Destroying and cleaning up KLTs also requires kernel synchronization and RCU grace periods.
- **Likely Follow-Up:** How do `1:1` programs reduce KLT creation cost? *Answer:* By reusing a **Thread Pool** (e.g., `ExecutorService`) instead of spawning a new thread per request.
- **Common Trap:** Focusing only on user-space stack size and forgetting the kernel stack + `task_struct` + syscall cost.
</details>

<details>
<summary>4. [Intermediate] What is the difference between a "Kernel-Level Thread (KLT)" and a "Kernel Thread (`kworker`)"?</summary>

- **Concise Answer (2–5 sentences):** A **Kernel-Level Thread (KLT)** is an OS-scheduled thread that executes *user-space* application code (like a `pthread` in a web server) and only enters Ring 0 during syscalls. A **Kernel Thread** (like `kswapd` or `kworker` in Linux) is created by `kthreadd` (`PID 2`) and executes *exclusively* in Ring 0 with no user-space virtual address space (`mm == NULL`).
- **Go Deeper:** In `ps aux`, kernel threads appear in square brackets like `[kworker/0:1]` and show `0` for `VSZ` and `RSS`.
- **Likely Follow-Up:** Do kernel threads ever context-switch `CR3`? *Answer:* They lazily borrow the previous user process's `CR3` (since kernel mappings are identical in upper memory) to avoid unnecessary TLB flushes!
- **Common Trap:** Using the two terms interchangeably.
</details>

<details>
<summary>5. [Intermediate] Explain Cooperative vs. Preemptive scheduling in the context of ULTs vs. KLTs.</summary>

- **Concise Answer (2–5 sentences):** **KLTs** use **preemptive** scheduling: a hardware timer interrupt lets the OS forcibly pause a CPU-bound thread so others get turns. Traditional **ULTs** use **cooperative** scheduling: a ULT keeps its KLT until it explicitly yields (e.g., at an `await` or channel op), meaning a `while(true)` CPU loop in one ULT can starve all other ULTs on that KLT.
- **Go Deeper:** Modern `M:N` runtimes like Go (1.14+) solved cooperative starvation by having a background monitor send `SIGURG` to preempt goroutines that run too long without yielding.
- **Likely Follow-Up:** Why is cooperative scheduling actually *helpful* for avoiding data races in single-threaded event loops? *Answer:* Because context switches only happen at explicit `await`/yield points, eliminating arbitrary mid-instruction interleavings on a single core.
- **Common Trap:** Assuming cooperative scheduling means "no race conditions" even across *multiple* `M:N` kernel threads (`await` points still allow interleaving across shared state!).
</details>

<details>
<summary>6. [Intermediate] Compare Stackful Coroutines (e.g., Go goroutines / Java Virtual Threads) vs. Stackless Coroutines (e.g., Rust/JS `async`/`await`).</summary>

- **Concise Answer (2–5 sentences):** **Stackful** ULTs give each task its own call stack, so any nested function can yield/block transparently without changing function signatures. **Stackless** ULTs compile each `async` function into a tiny heap-allocated **state machine**, using even less memory (tens of bytes vs. ~2 KiB) and zero stack-switching, *but* requiring `async`/`await` coloring all the way up the call chain.
- **Go Deeper:** Stackful coroutines avoid "function coloring" (sync vs. async functions), while stackless coroutines integrate zero-cost abstractions cleanly in systems languages like Rust/C++20.
- **Likely Follow-Up:** Which one has lower per-task memory overhead? *Answer:* Stackless (state machines only store live local variables across `.await` points).
- **Common Trap:** Thinking `async`/`await` in JS/Rust creates OS threads.
</details>

<details>
<summary>7. [Advanced] Why do Thread Pools exist in `1:1` KLT systems, and how do you size them for CPU-bound vs. I/O-bound workloads?</summary>

- **Concise Answer (2–5 sentences):** Thread pools amortize KLT creation/destruction costs and cap maximum concurrent KLTs to prevent context-switch thrashing and memory exhaustion. For **CPU-bound** work, optimal pool size is `≈ N_cores` (or `N_cores + 1`) because extra threads just add switch overhead. For **I/O-bound** work, pool size can be `N_cores * (1 + Wait_Time / Compute_Time)` so cores stay busy while other threads wait on I/O.
- **Go Deeper:** For example, if a task spends `90%` of its time waiting on DB calls and `10%` on CPU (`Wait/Compute = 9`), an 8-core machine needs `8 * (1 + 9) = 80` threads to saturate CPU (though at extreme I/O waits, `M:N` async is cleaner than thousands of KLTs).
- **Likely Follow-Up:** What happens if you size a CPU-bound pool to `100 * N_cores`? *Answer:* Throughput drops due to involuntary context switches and L1/L2 cache thrashing.
- **Common Trap:** Using `N_cores` for a blocking-I/O thread pool (leaving CPUs mostly idle) or `1000` for a CPU-bound pool.
</details>

<details>
<summary>8. [Advanced] How does `futex` bridge User-Space and Kernel-Space synchronization for `1:1` KLTs?</summary>

- **Concise Answer (2–5 sentences):** A `futex` (Fast Userspace Mutex) stores a 32-bit atomic lock word in user-space memory. In the **uncontended case**, a thread acquires or releases the lock with a single user-space atomic CAS instruction—**zero syscalls**. Only when **contention** occurs does the thread invoke the `futex()` syscall to sleep in a kernel wait queue until the owner wakes it.
- **Go Deeper:** Before `futex`, even uncontended mutexes required syscalls or busy spinning. `futex` powers `pthread_mutex_t`, Go mutexes, and Rust `std::sync::Mutex` on Linux.
- **Likely Follow-Up:** Why can't a `futex` work for `M:N` user-level scheduling without blocking the KLT? *Answer:* Because `futex(FUTEX_WAIT)` puts the calling *KLT* to sleep in the kernel.
- **Common Trap:** Thinking `pthread_mutex_lock()` always makes a system call on Linux.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** An 8-core server runs a CPU-bound image-processing pipeline. Compare using (a) `8` KLTs, (b) `500` KLTs, and (c) `500` `M:1` ULTs on `1` KLT.
   - **Solution:** (a) Optimal: 1 KLT per core, ~100% of 8 cores utilized with minimal context switches. (b) Poorer: 500 KLTs compete for 8 cores, causing heavy involuntary context switching and cache thrashing. (c) Worst: `M:1` uses only **1 core** (12.5% of machine capacity).
2. **Problem:** Using Little's/Amdahl-style pool sizing `Threads = N_cores * (1 + Wait / Compute)`, how many threads should a `4`-core server use if each request takes `2 ms` of CPU and `18 ms` of blocking database I/O?
   - **Solution:** `Wait / Compute = 18 / 2 = 9`. `Threads = 4 * (1 + 9) = 40` threads.

## 14. Further Reading
- [Linux Man-Page: `futex(2)`](https://man7.org/linux/man-pages/man2/futex.2.html)
- [OSTEP — Event-Based Concurrency vs. Threads](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-events.pdf)
- [Go Blog — The Go Scheduler (GMP)](https://go.dev/doc/effective_go#concurrency)

---
**Navigation:** [Previous: Threading Models](./01-threading-models.md) | [Module Index](./README.md) | [Next: Multi-Core & Hyper-Threading (SMT)](./03-multicore-and-hyper-threading.md)
