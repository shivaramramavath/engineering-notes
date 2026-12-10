# Threads vs. Processes

> **Summary:** A thread is the smallest unit of CPU execution inside a process—sharing the process's virtual address space, heap, and open files while maintaining its own stack, registers, and program counter.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Processes & the PCB](../01-processes/00-process-and-pcb.md), [Process States & Context Switching](../01-processes/01-process-states-and-context-switch.md) |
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
- **Process:** A unit of **resource ownership and isolation**—holds a private virtual address space (Text, Data, BSS, Heap), open file descriptor table, UID/GID, and security context.
- **Thread (Lightweight Process / Execution Unit):** A unit of **CPU scheduling** within a process. Multiple threads inside the same process share the **same** code, global data, heap, and open files, while each thread has its **own**:
  - **Thread ID (TID)** and **Thread Control Block (TCB)**
  - **Program Counter (`RIP`)** and **CPU Registers**
  - **Private Stack** (for local variables and function call frames)
  - **Thread-Local Storage (TLS)** and signal mask

## 2. Why It Exists
Spawning separate processes for concurrent tasks (e.g., handling 100 HTTP requests or rendering UI + network fetch simultaneously) has two major drawbacks:
1. **Heavy creation & context switching:** Each process needs its own page tables (`CR3` switch flushes/tags TLB) and PCB setup.
2. **Slow communication:** Sharing an in-memory cache or request queue across processes requires explicit IPC (`mmap` or sockets).
Threads solve both: they share memory natively (zero-copy pointer passing) and switch without changing page tables.

## 3. Intuition & Analogy
Think of **workshops vs. workers**:
- **Two Processes** are **two separate locked workshops** across the street: each has its own tools, workbench (heap), and blueprint (code). If one workshop catches fire (segfault), the other is untouched—but passing parts between them requires walking across the street (IPC).
- **Two Threads in one Process** are **two chefs working in the same kitchen**: they share the same fridge, pantry (heap), and stove (open FDs), so handing over ingredients is instant—*each* chef just keeps their own personal notepad (stack) and current recipe step (program counter). However, if one chef drops a lit match, the whole kitchen burns down!

## 4. How It Works
Memory sharing vs. per-thread private state inside a multi-threaded process:

```mermaid
flowchart TB
    subgraph Proc["Process Virtual Address Space (Shared Resources)"]
        Shared["Text (Code) | Data & BSS | Heap | Open FDs | Page Table (CR3)"]
    end

    subgraph T1["Thread 1 (Private)"]
        S1["Stack 1"]
        R1["Registers + RIP 1"]
    end

    subgraph T2["Thread 2 (Private)"]
        S2["Stack 2"]
        R2["Registers + RIP 2"]
    end

    T1 --> Shared
    T2 --> Shared
```

Because `T1` and `T2` share the same `CR3` page table:
- Switching from `T1` to `T2` saves/restores registers and stack pointer (`RSP`), **without** switching `CR3` or invalidating TLB entries.
- Any pointer created on the **Heap** (`malloc`) can be dereferenced directly by both `T1` and `T2`.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **TCB (Thread Control Block)** | Metadata for a single thread (TID, state, saved registers, stack pointer, scheduling info). |
| **Stack (Per-Thread)** | Private LIFO memory region holding local variables and return addresses for one thread's call chain. |
| **Thread-Local Storage (TLS)** | Memory mechanism (`__thread` / `thread_local`) giving each thread its own private instance of a global-looking variable. |
| **TGID (Thread Group ID)** | Linux kernel identifier for a process; all threads in a process share the same `TGID` (returned by `getpid()`). |
| **Fault Isolation** | Property where a crash in one unit does not bring down sibling units (strong in processes, absent among threads). |

## 6. Worked Example / Numerical
**Scenario — Memory & Switch Overhead: 1,000 Workers (Processes vs. Threads):**
Compare `1,000` workers running a web service with `10 MiB` shared code/read-only data and `2 MiB` private stack/state per worker:
1. **Context Switch Cost (assuming `CR3` + TLB warm-up adds `80 µs` for processes, `5 µs` for same-process threads):**
   - `10,000` switches/sec across **processes**: `10,000 * 80 µs = 800 ms` (80% of one core!).
   - `10,000` switches/sec across **threads**: `10,000 * 5 µs = 50 ms` (5% of one core).
2. **Thread Stack Memory (`8 MiB` default Linux stack reservation):**
   - `1,000` threads * `8 MiB` virtual reservation = `8 GiB` of `VSZ` (though physical `RSS` only allocates pages actually touched, e.g., `64 KiB * 1,000 = 64 MiB`).
   - Creating `1,000` processes additionally requires `1,000` separate page table trees and FD tables.

## 7. Advantages, Disadvantages & Trade-Offs
- **Threads Pros:** Fast creation (`clone`), fast context switches (same `CR3`), trivial zero-copy data sharing via heap/globals, natural fit for multi-core parallelism.
- **Threads Cons:**
  - **Zero fault isolation:** One thread hitting a `SIGSEGV` or calling `exit()` terminates the **entire process** and all sibling threads!
  - **Synchronization bugs:** Shared mutable state causes race conditions, deadlocks, and subtle memory-ordering bugs.
- **Processes Pros:** Crash isolation, security boundaries (separate UIDs/namespaces), no accidental memory corruption across workers.

## 8. Comparison Table
| Feature | Process | Thread |
| :--- | :--- | :--- |
| **Address Space** | Isolated (own page tables / `CR3`) | **Shared** with sibling threads |
| **Shared Resources** | Only explicit IPC / inherited FDs | Text, Data, BSS, Heap, FDs, Signals |
| **Private Resources** | Everything (Heap, Stack, FDs, PCB) | **Stack, Registers, PC (`RIP`), TLS, TID** |
| **Creation Cost** | High (`fork` duplicates page tables/FDs) | Low (`clone` shares `mm_struct` & FDs) |
| **Context Switch** | Slower (`CR3` swap, TLB/cache impact) | Faster (no `CR3` swap, same TLB) |
| **Communication** | Requires IPC (pipes, sockets, `shm`) | Direct read/write to shared heap/globals |
| **Fault Isolation** | **High** (one crash doesn't kill others) | **None** (one crash kills whole process) |

## 9. Real-World Usage
- **Multi-Process for Isolation:** Chrome/Firefox put each browser tab in a separate **process** so a buggy webpage or renderer exploit cannot crash the browser or read another tab's passwords.
- **Multi-Thread for Shared-State Parallelism:** Databases (MySQL/InnoDB, RocksDB), JVM/Go runtimes, and game engines use **threads** to share huge in-memory buffer pools and scene graphs across CPU cores.
- **Hybrid (Multi-Process + Multi-Thread):** Nginx runs multiple worker *processes* (one per core for isolation), and each worker can use thread pools for blocking disk I/O.
- See [Linux](../../../04-devops/linux/README.md) for `ps -eLf` / `htop` thread inspection.

## 10. Common Misconceptions
1. **"Threads share the Stack."** — **False!** Each thread MUST have its own private stack so function calls and local variables don't overwrite each other. (Though technically, since stacks live in the same virtual address space, a buggy pointer *could* accidentally scribble onto another thread's stack.)
2. **"A thread crash only kills that thread, leaving the rest of the process alive."** — **False!** Hardware faults like `SIGSEGV` or `SIGABRT` are process-wide signals—the kernel terminates the entire process.
3. **"Multi-threading always makes a program faster."** — False. If threads contend on a single mutex or run on 1 core for a CPU-bound task, threading adds lock/switch overhead and runs *slower*.

## 11. Quick Revision
- **Process** = isolation unit (own address space + FDs); **Thread** = scheduling unit (own stack + registers + PC).
- **Shared among threads:** Code (Text), Globals (Data/BSS), Heap, Open FDs, Page Tables (`CR3`).
- **Private to each thread:** Stack, Registers, Program Counter (`RIP`), TID, Thread-Local Storage (TLS).
- **Thread switch** is faster than **process switch** because `CR3` (and thus TLB) stays intact.
- **Trade-off:** Threads = fast sharing & switching, zero crash isolation; Processes = strong isolation, IPC required.
- **1-Minute Spoken Interview Answer:** "A process is an isolated resource container with its own virtual address space, heap, and file descriptors, whereas a thread is the smallest unit of CPU execution inside a process. Threads within the same process share the code, global data, heap, and open files, while each thread maintains its own stack, CPU registers, program counter, and thread-local storage. Because threads share the same page tables, creating and context-switching between threads is much faster than between processes, and sharing data is as simple as passing a pointer. The trade-off is zero fault isolation and higher complexity: one thread crashing with a segfault kills the entire process, and shared mutable memory requires careful synchronization."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What do threads in the same process share, and what is private to each thread?</summary>

- **Concise Answer (2–5 sentences):** Threads in the same process share the **virtual address space**—including the Text (code), Data/BSS (globals), Heap, memory-mapped regions, and open file descriptors. Each thread keeps its own **Stack**, **CPU registers**, **Program Counter (`RIP`)**, **Thread ID (TID)**, and **Thread-Local Storage (TLS)**.
- **Go Deeper:** In Linux, `clone()` flags control this exact sharing: `CLONE_VM` shares memory, `CLONE_FILES` shares FDs, and `CLONE_THREAD` puts them in the same thread group.
- **Likely Follow-Up:** Can Thread A access a local variable on Thread B's stack if Thread B passes a pointer to it? *Answer:* Yes! Because both stacks reside in the same virtual address space, it is technically accessible (though dangerous if Thread B returns and pops that stack frame).
- **Common Trap:** Saying threads share the stack or don't share the heap.
</details>

<details>
<summary>2. [Basic] Why is a thread context switch faster than a process context switch?</summary>

- **Concise Answer (2–5 sentences):** Switching between two threads of the *same* process does not change the virtual address space, so the kernel does not need to reload the page table base register (`CR3`) or flush/invalidate TLB entries. Only the CPU registers, stack pointer, and instruction pointer are swapped.
- **Go Deeper:** Switching threads of *different* processes still incurs the full process-switch cost (`CR3` + TLB + cache misses).
- **Likely Follow-Up:** Do threads share L1/L2 CPU caches? *Answer:* Threads running on the *same* core share L1/L2 (and often benefit from warm shared heap data); threads on *different* cores share L3.
- **Common Trap:** Claiming thread switches have zero overhead—they still require saving/restoring registers and entering the kernel (for kernel threads).
</details>

<details>
<summary>3. [Basic] When would you choose multiple processes over multiple threads?</summary>

- **Concise Answer (2–5 sentences):** Choose **multiple processes** when you need **fault isolation**, **security sandboxing**, or crash containment—for example, browser tabs, untrusted plugins, or multi-tenant workers. Choose **threads** when tasks must share large in-memory data structures at ultra-low latency.
- **Go Deeper:** In Python (CPython), multiple processes are also used to bypass the **Global Interpreter Lock (GIL)** for CPU-bound parallelism.
- **Likely Follow-Up:** Why do web browsers use multi-process architecture? *Answer:* So a crashed tab or malicious JS exploit is contained inside one sandboxed process.
- **Common Trap:** Saying "threads are always better than processes in modern systems."
</details>

<details>
<summary>4. [Intermediate] What happens if one thread in a multi-threaded process encounters a segmentation fault (`SIGSEGV`) or calls `exit()`?</summary>

- **Concise Answer (2–5 sentences):** The **entire process** and all of its sibling threads are terminated immediately. Signals like `SIGSEGV` and syscalls like `exit_group()` apply to the whole process (Thread Group), not just the single offending thread.
- **Go Deeper:** To exit *only* the current thread cleanly without killing the process, a thread calls `pthread_exit()` (which invokes the raw `exit()` syscall on Linux, whereas C's `exit()` invokes `exit_group()`).
- **Likely Follow-Up:** How are asynchronous signals (like `SIGINT`) delivered in a multi-threaded process? *Answer:* Delivered to **one** arbitrary thread that does not have that signal masked; synchronous signals (like `SIGSEGV`) are delivered to the exact thread that caused the fault.
- **Common Trap:** Thinking only the crashing thread dies while other threads keep running.
</details>

<details>
<summary>5. [Intermediate] What is Thread-Local Storage (TLS), and why is it needed?</summary>

- **Concise Answer (2–5 sentences):** TLS allows a variable to look global/static in syntax while giving **each thread its own independent copy** in memory. It is essential for values like `errno` in C: if `errno` were a true global variable, two threads making syscalls concurrently would overwrite each other's error codes.
- **Go Deeper:** On x86-64 Linux, TLS is accessed in a single instruction via the `FS` segment register pointing to each thread's TCB/TLS block.
- **Likely Follow-Up:** How is TLS different from a local stack variable? *Answer:* A local stack variable disappears when the function returns; a TLS variable persists for the entire lifetime of that thread across all function calls.
- **Common Trap:** Confusing TLS with `volatile` (which does not create per-thread copies).
</details>

<details>
<summary>6. [Intermediate] How does Linux's `getpid()` vs. `gettid()` work for multi-threaded processes?</summary>

- **Concise Answer (2–5 sentences):** Inside the Linux kernel, every thread is a `task_struct` with its own unique kernel `pid` (returned by `gettid()`). All threads created within the same process share a common **Thread Group ID (`tgid`)**, which is what POSIX `getpid()` returns so the outside world sees one unified process ID.
- **Go Deeper:** This is why Linux calls kernel-level threads **Lightweight Processes (LWPs)**—the scheduler schedules `task_struct`s uniformly regardless of whether they share memory.
- **Likely Follow-Up:** What does `ps -eLf` show? *Answer:* Both `PID` (the `tgid`) and `LWP` (the `tid` of each thread), plus `NLWP` (number of threads).
- **Common Trap:** Assuming `task_struct->pid` equals `getpid()` in a multi-threaded app.
</details>

<details>
<summary>7. [Advanced] Why can't you simply spawn 100,000 OS threads in a 64-bit Linux server?</summary>

- **Concise Answer (2–5 sentences):** Even though 64-bit virtual address space is huge, each OS thread allocates a **kernel stack** (~8–16 KiB of non-swappable pinned kernel RAM), a `task_struct` (~6–8 KiB), and a user-space stack (default `8 MiB` virtual, plus guard pages), hitting `RLIMIT_NPROC`, `vm.max_map_count`, and scheduler thrashing long before 100,000 threads.
- **Go Deeper:** 100,000 threads * ~24 KiB kernel RAM = `~2.4 GiB` of unswappable kernel memory just to exist, plus massive context-switch and cache-thrashing overhead. This is why Go goroutines (2 KiB growable user-space stacks) or async `epoll` event loops are used for 100k+ concurrent tasks.
- **Likely Follow-Up:** How can you reduce per-thread user-space stack reservation in `pthreads`? *Answer:* `pthread_attr_setstacksize(&attr, ...)` or `ulimit -s`.
- **Common Trap:** Saying "you run out of 64-bit virtual addresses" (virtual address space is 128 TiB+ on x86-64; kernel memory, `pid_max`, and scheduling overhead fail first).
</details>

<details>
<summary>8. [Advanced] What happens to a thread's stack if it overflows in a multi-threaded process?</summary>

- **Concise Answer (2–5 sentences):** Unlike the main thread's stack (which can grow dynamically down to `RLIMIT_STACK`), worker thread stacks have a **fixed size** allocated via `mmap` with an unmapped **guard page** at the bottom. Deep recursion hits the guard page, triggering a `SIGSEGV` and killing the entire process.
- **Go Deeper:** If a function allocates a huge array larger than the guard page (e.g., `char buf[65536]` without touching intermediate pages), it could theoretically jump *over* a 4 KiB guard page into adjacent memory—which is why compilers emit `-fstack-clash-protection` probes!
- **Likely Follow-Up:** Why can't worker thread stacks grow dynamically like the main stack? *Answer:* Because multiple thread stacks are packed into the same virtual address space (`mmap` region); growing one indefinitely would collide with another thread's stack or heap.
- **Common Trap:** Thinking all thread stacks grow dynamically until physical RAM runs out.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A process has 3 threads (`T1`, `T2`, `T3`). Classify each item as **Shared** or **Per-Thread**: (a) `malloc(100)` pointer, (b) `int local_x = 10;` inside a function, (c) Global variable `int counter = 0;`, (d) Open socket `fd = 4`, (e) `RIP` (instruction pointer), (f) `errno`.
   - **Solution:** (a) Shared, (b) Per-Thread (on stack), (c) Shared (in Data/BSS), (d) Shared (in FD table), (e) Per-Thread, (f) Per-Thread (in TLS).
2. **Problem:** A server spawns `2,000` POSIX threads, each touching `128 KiB` of its `8 MiB` default stack. Roughly how much **physical RAM (RSS)** and **virtual address space (VSZ)** do the stacks alone consume?
   - **Solution:** `VSZ` = `2,000 * 8 MiB = 16 GiB`. `RSS` = `2,000 * 128 KiB = 256 MiB`.

## 14. Further Reading
- [OSTEP — Concurrency: An Introduction (Threads)](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf)
- [Linux Man-Page: `pthreads(7)`](https://man7.org/linux/man-pages/man7/pthreads.7.html)
- [Linux Man-Page: `clone(2)`](https://man7.org/linux/man-pages/man2/clone.2.html)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Threading Models (M:1, 1:1, M:N)](./01-threading-models.md)
