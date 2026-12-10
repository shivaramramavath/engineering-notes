# Mutex, Spinlock, and Semaphore

> **Summary:** A spinlock busy-waits on the CPU until a lock is free, a mutex puts contending threads to sleep via the OS kernel with strict ownership, and a semaphore is a signaling counter (`wait`/`signal`) without ownership that coordinates resource counts or ordering across threads.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Peterson's Algorithm & Hardware Atomics](./01-peterson-and-hardware-atomics.md) |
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
- **Spinlock:** A mutual-exclusion lock where a waiting thread **busy-waits** (loops checking the lock variable via `TAS`/`CAS`) on the CPU until the lock is released.
- **Mutex (Mutual Exclusion Lock):** A sleeping lock with **strict thread ownership**—only the thread that locked it can unlock it. If the mutex is already held, contending threads are moved to a wait queue (sleep) by the OS kernel and woken when released.
- **Semaphore:** A synchronization primitive introduced by Edsger Dijkstra consisting of an integer counter `S` and two atomic operations:
  - `wait(S)` (also called `P()` or `down()`): decrements `S`; if `S < 0` (or `S == 0` before decrement), the calling thread blocks.
  - `signal(S)` (also called `V()` or `up()`): increments `S`, waking a waiting thread if any are blocked.
  - **Binary Semaphore** (`S` $\in \{0, 1\}$) vs. **Counting Semaphore** (`S` $\in \{0, 1, \dots, K\}$).

## 2. Why It Exists
Different critical sections have wildly different durations and constraints:
- If a critical section takes **50 nanoseconds** (updating two pointers), putting a contending thread to sleep and waking it up (two context switches $\approx 2\text{–}10\,\mu\text{s}$) is **100× slower** than spinning briefly on another core! That's why **spinlocks** exist.
- If a critical section takes **milliseconds** (disk/network/large data structure) or runs on a single-core CPU, spinning wastes 100% CPU—so **mutexes** yield the core.
- If you need **signaling** ("Thread B must wait until Thread A finishes step 1") or **bounded resource counting** ("at most $K$ database connections"), a lock with ownership can't express that cleanly—**semaphores** can.

## 3. Intuition & Analogy
- **Spinlock:** Standing right outside a coffee-shop restroom rattling the handle every second until the person walks out (fast if they take 5 seconds; exhausting if they take 10 minutes).
- **Mutex:** Taking a key to a private office—only the person holding the key can return it; if it's taken, you sit down and read a book until the receptionist taps your shoulder.
- **Counting Semaphore:** A parking garage with `K = 10` spots and an electronic counter at the gate. Each car entering decrements the counter (`wait`), each car leaving increments it (`signal`); any thread can drive a car out (no single-owner restriction).

## 4. How It Works

```mermaid
flowchart TD
    T["Thread wants lock/resource"] --> Q{"Primitive?"}
    Q -->|Spinlock| S["Loop on CAS(&lock, 0, 1) — stays Running on CPU"]
    Q -->|Mutex| M{"CAS(&state, 0, 1) succeeds?"}
    M -->|Yes| CS["Enter CS (Owner = current thread)"]
    M -->|No| Slp["Kernel syscall (e.g., futex): move to Wait Queue (Blocked)"]
    Q -->|Semaphore| Sem["Atomic S--"]
    Sem -->|"S >= 0"| CS2["Proceed"]
    Sem -->|"S < 0"| Slp2["Block in semaphore wait queue until signal()"]
```

### Hybrid "Futex" (Fast Userspace Mutex)
Modern OSes (Linux `futex`, Windows `SRWLOCK`, macOS `os_unfair_lock`) avoid kernel syscalls in the **uncontended** case:
1. Acquire: try `CAS(&state, 0, 1)` in user space. If uncontended, **zero syscalls**!
2. Contended: call `futex(FUTEX_WAIT)` to sleep in the kernel.
3. Release: `CAS(&state, 1, 0)`; if waiters exist, call `futex(FUTEX_WAKE, 1)`.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Busy-Waiting (Spinning)** | Repeatedly checking a condition in a tight loop while remaining in the Running state. |
| **Sleeping Lock** | Lock that transitions blocked threads to the Waiting/Blocked state, freeing the CPU. |
| **Lock Ownership** | Property of a mutex where only the acquiring thread may release it (enabling priority inheritance). |
| **Binary Semaphore** | Semaphore initialized to `1` (for mutual exclusion) or `0` (for ordering/signaling). |
| **Counting Semaphore** | Semaphore initialized to $K > 1$ to control access to $K$ identical resource instances. |
| **`futex`** | Linux "Fast Userspace Mutex" syscall used to sleep/wake only when contention occurs. |
| **Adaptive Mutex** | Mutex that spins briefly if the lock holder is currently running on another core, and sleeps otherwise. |

## 6. Worked Example / Numerical
**Break-Even Calculation (Spinlock vs. Mutex):**
Suppose a thread context switch (sleep + wake) takes $T_{\text{cs}} = 4\,\mu\text{s}$ ($2\,\mu\text{s}$ each way), and a critical section takes $T_{\text{hold}}$.
- **Mutex cost on contention:** $2 \times 2\,\mu\text{s} = 4\,\mu\text{s}$ of CPU overhead.
- **Spinlock cost on contention:** $T_{\text{hold}}$ of CPU time burned spinning.
- **Break-even point:** If $T_{\text{hold}} < 4\,\mu\text{s}$ (and the holder is running on *another* CPU core), a spinlock wastes *less* CPU time than sleeping! If $T_{\text{hold}} > 4\,\mu\text{s}$ (or on a single core), a mutex wins.

**Semaphore Ordering Example (`S` initialized to `0`):**
```pseudo
semaphore S = 0;

// Thread A:              // Thread B:
do_step_1();              wait(S);      // blocks until A signals!
signal(S);                do_step_2();
```
Even if Thread B runs first, `wait(S)` decrements `S` to `-1` and blocks until Thread A finishes `do_step_1()` and calls `signal(S)`.

## 7. Advantages, Disadvantages & Trade-Offs
- **Spinlock:** Zero context-switch latency; usable in interrupt handlers (where sleeping is forbidden). Disastrous on single-core CPUs (spins until timer quantum expires!) or for long critical sections.
- **Mutex:** Saves CPU on long waits; supports **priority inheritance** because ownership is known. Higher overhead on contention due to kernel sleep/wake.
- **Semaphore:** Versatile (handles both signaling and $K$-resource counting). Error-prone for mutual exclusion because *any* thread can accidentally call `signal()`, and lacks ownership (so priority inheritance is hard/impossible).

## 8. Comparison Table
| Feature | Spinlock | Mutex | Binary Semaphore | Counting Semaphore |
| :--- | :--- | :--- | :--- | :--- |
| **Wait Mechanism** | Busy-wait (Running) | Sleep (Blocked) | Sleep (Blocked) | Sleep (Blocked) |
| **Ownership?** | Yes (conceptual) | **Yes (strict)** | **No** | **No** |
| **Value Range** | `{0, 1}` | `{0, 1}` (plus owner/waiters) | `{0, 1}` | `{0..K}` (or `-N..K`) |
| **Usable in ISR?** | **Yes** | No (cannot sleep in ISR) | `signal` only (not `wait`) | `signal` only (not `wait`) |
| **Priority Inheritance?** | No | **Yes** | No | No |
| **Primary Use Case** | Ultra-short kernel CS on SMP | General mutual exclusion | Cross-thread signaling | Resource pool ($K$ slots) |

## 9. Real-World Usage
- **Linux Kernel:** `spinlock_t` (used in interrupt handlers and short scheduler/VFS locks) vs. `struct mutex` (used when holding a lock across sleepable operations).
- **C++ / POSIX / Go / Rust:** `std::mutex` / `pthread_mutex_t` (built on `futex` on Linux), `std::counting_semaphore` (C++20), and Rust `std::sync::Mutex`.
- **Connection Pools & Rate Limiters:** Counting semaphores cap concurrent DB connections or in-flight async tasks (`asyncio.Semaphore(10)`).

## 10. Common Misconceptions
1. **"A mutex and a binary semaphore are the exact same thing."** — False! A mutex has **ownership** (only the locker can unlock it) and supports **priority inheritance**; a binary semaphore has **no ownership** (Thread B can `signal` a semaphore that Thread A `wait`ed on—essential for Producer-Consumer!).
2. **"Spinlocks are always faster than mutexes."** — False! On a 1-core CPU, a spinlock *cannot* succeed until the holder runs, so spinning burns an entire scheduling quantum doing nothing. Even on multi-core, if the holder is preempted, spinning wastes milliseconds.
3. **"You can never sleep while holding a mutex."** — False! You **can** sleep (e.g., do disk I/O) while holding a *mutex* (that's what mutexes are for), whereas you must **never** sleep while holding a *spinlock* (risks deadlock or massive stalls).

## 11. Quick Revision
- **Spinlock:** busy-waits (`TAS`/`CAS`); best for ultra-short critical sections on multi-core and inside interrupt handlers; never sleep while holding one.
- **Mutex:** sleeping lock with **strict ownership**; supports priority inheritance; modern implementations use `futex` (zero syscalls when uncontended).
- **Semaphore:** integer counter (`wait`/`signal`) with **no ownership**; used for **signaling** (init `0`) and **$K$-resource counting** (init `K`).
- **Binary Semaphore $\ne$ Mutex:** Mutex = ownership + mutual exclusion; Semaphore = signaling + no ownership.
- **1-Minute Spoken Interview Answer:** "Spinlocks, mutexes, and semaphores solve different synchronization needs. A spinlock busy-waits in a loop using hardware atomics; it avoids context-switch overhead, so it's ideal for ultra-short critical sections on multi-core CPUs or inside interrupt handlers, though terrible for long waits or single cores. A mutex is a sleeping lock with strict thread ownership—if contended, the kernel puts the thread to sleep, and only the owning thread can unlock it, which also enables priority inheritance. A semaphore is a signaling counter (`wait`/`signal`) with no ownership: a counting semaphore tracks $K$ available resources, and a binary semaphore can coordinate ordering between two threads where one thread signals another."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the key difference between a Mutex and a Binary Semaphore?</summary>

- **Concise Answer (2–5 sentences):** A mutex has **strict ownership**: only the thread that acquired the mutex can release it, and it is designed purely for mutual exclusion (enabling features like priority inheritance). A binary semaphore has **no ownership**: any thread can call `signal()`, making it suitable for cross-thread signaling (e.g., Thread A unblocks Thread B).
- **Go Deeper:** In POSIX (`pthread_mutex_t`), unlocking a mutex from a different thread is undefined behavior (or returns `EPERM` for error-checking mutexes), whereas `sem_post()` from another thread is completely valid and idiomatic.
- **Likely Follow-Up:** *Which one can be used in an interrupt handler to wake a worker thread?* — A semaphore (`sem_post` / `up()`), because the ISR didn't acquire it and never blocks.
- **Common Trap:** Saying "a mutex is just a binary semaphore initialized to 1."
</details>

<details>
<summary>2. [Basic] When should you use a Spinlock instead of a Mutex?</summary>

- **Concise Answer (2–5 sentences):** Use a spinlock when (1) you are on a multi-core system, (2) the critical section is very short—shorter than the cost of two context switches (sleeping + waking), and (3) the lock holder will not sleep or get preempted, OR you are in an interrupt context where sleeping is illegal.
- **Go Deeper:** In Linux kernel code, `spin_lock()` disables kernel preemption on the local core so the holder cannot be preempted while holding the spinlock.
- **Likely Follow-Up:** *What happens if you use a spinlock on a single-core CPU?* — If Thread A holds the spinlock and gets preempted by Thread B, Thread B spins for its entire time quantum until the OS preempts it back to Thread A—wasting 100% of the CPU!
- **Common Trap:** Using spinlocks in user-space application code where the OS can preempt the lock holder at any time.
</details>

<details>
<summary>3. [Basic] Explain `wait()` and `signal()` on a Counting Semaphore.</summary>

- **Concise Answer (2–5 sentences):** `wait(S)` atomically decrements `S`; if `S` becomes negative (or was 0 before decrement), the calling thread is placed in the semaphore's wait queue and blocked. `signal(S)` atomically increments `S`; if there are threads waiting (`S <= 0` after increment in the negative-count convention), it wakes one waiting thread.
- **Go Deeper:** In the negative-count convention (`S.value--`), when `S < 0`, the magnitude `|S|` equals the exact number of threads currently blocked on that semaphore.
- **Likely Follow-Up:** *What if a counting semaphore is initialized to `-1`?* — Typically invalid/meaningless in standard APIs (`sem_init` takes unsigned `value >= 0`); `0` means no initial permits (first `wait` blocks).
- **Common Trap:** Implementing `wait()` and `signal()` without atomicity, causing two threads to both pass `S > 0`.
</details>

<details>
<summary>4. [Intermediate] How does a Linux `futex` make `std::mutex` fast in the uncontended case?</summary>

- **Concise Answer (2–5 sentences):** A `futex` (Fast Userspace Mutex) keeps an atomic integer in user-space memory. In the uncontended case, locking and unlocking are single user-space `CAS` instructions with **zero kernel syscalls**. The kernel is invoked (`futex(FUTEX_WAIT)` / `FUTEX_WAKE`) *only* when a thread actually contends and needs to sleep or wake a sleeper.
- **Go Deeper:** Because most locks in well-designed programs are uncontended >99% of the time, `futex` gives near-spinlock speed in the common case while still providing true kernel-managed sleeping under contention.
- **Likely Follow-Up:** *Why does `futex` take a user-space address?* — The kernel hashes that virtual/physical address to a kernel wait queue so processes/threads sharing memory can sleep and wake on it.
- **Common Trap:** Thinking every `pthread_mutex_lock()` call makes a system call into the kernel.
</details>

<details>
<summary>5. [Intermediate] Why is it illegal to sleep while holding a spinlock in the Linux kernel?</summary>

- **Concise Answer (2–5 sentences):** First, `spin_lock()` disables preemption on that core, so sleeping violates scheduler invariants (`BUG: scheduling while atomic`). Second, if a thread sleeps while holding a spinlock, any other core trying to acquire that spinlock will burn 100% CPU spinning for milliseconds or seconds—and if the sleeping thread is rescheduled onto a core waiting for the spinlock, it can even deadlock.
- **Go Deeper:** Therefore, any operation that might sleep—like `kmalloc(..., GFP_KERNEL)`, disk I/O, or `copy_to_user()` (which can page-fault!)—must use a `mutex`, never a `spinlock`.
- **Likely Follow-Up:** *Why can `copy_to_user()` sleep?* — Because accessing a paged-out user page triggers a major page fault that must read from disk.
- **Common Trap:** Thinking "sleeping while holding a spinlock" is just slow; in kernel space it can crash or deadlock the machine.
</details>

<details>
<summary>6. [Intermediate] What is an Adaptive Mutex (or Adaptive Lock)?</summary>

- **Concise Answer (2–5 sentences):** An adaptive mutex starts by spinning briefly—*only* if it can observe that the current lock owner is actively running on another CPU core (meaning the lock will likely be released very soon). If the owner is not running (preempted/sleeping) or the spin limit expires, the thread falls back to sleeping via the kernel.
- **Go Deeper:** Solaris, macOS (`os_unfair_lock` / pthread adaptive mutexes), and `PTHREAD_MUTEX_ADAPTIVE_NP` in glibc use this hybrid strategy to capture the best of both worlds.
- **Likely Follow-Up:** *Why check if the owner is running before spinning?* — Because if the owner is sleeping, spinning is guaranteed to waste CPU until the owner is rescheduled.
- **Common Trap:** Confusing adaptive spinning with unbounded spinning.
</details>

<details>
<summary>7. [Advanced] What is a "spinlock deadlock" with interrupts, and how does `spin_lock_irqsave` prevent it?</summary>

- **Concise Answer (2–5 sentences):** If Thread `T` acquires a spinlock `L`, and a hardware interrupt fires on the *same* core whose Interrupt Service Routine (ISR) also tries to acquire `L`, the ISR spins forever waiting for `T`—which can never resume because the ISR interrupted `T`! `spin_lock_irqsave` prevents this by disabling local interrupts on the core before acquiring `L`, and restoring the prior interrupt state on unlock.
- **Go Deeper:** Note that `irqsave` only disables interrupts on the **local** core; other cores continue handling interrupts and can still contend on `L` normally.
- **Likely Follow-Up:** *Why `irqsave` instead of `irqdisable`?* — Because the caller might already have had interrupts disabled; `irqsave` saves and restores the flags instead of unconditionally re-enabling interrupts too early.
- **Common Trap:** Thinking `spin_lock()` alone protects data shared between process context and an interrupt handler.
</details>

<details>
<summary>8. [Advanced] What is a Reader-Writer Lock (`rwlock` / `shared_mutex`), and when can it be slower than a plain mutex?</summary>

- **Concise Answer (2–5 sentences):** A Reader-Writer lock allows multiple readers to hold the lock concurrently (`shared` mode) while giving writers exclusive access (`exclusive` mode). However, if the critical section is tiny (e.g., reading a single hash bucket) and there are many readers on different cores, all readers still perform atomic increments/decrements on the **same** lock cache line—causing cache-line bouncing that can be slower than a plain mutex or RCU.
- **Go Deeper:** Also, naive reader-preferring `rwlock` implementations can **starve writers** indefinitely if readers overlap continuously.
- **Likely Follow-Up:** *What scales better than `rwlock` for read-mostly workloads?* — **RCU (Read-Copy-Update)** or **SeqLocks**, where readers perform zero atomic writes to shared lock memory.
- **Common Trap:** Assuming `rwlock` is always faster than `mutex` whenever reads outnumber writes.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A counting semaphore `S` is initialized to `4`. Suppose 6 `wait(S)` operations and 3 `signal(S)` operations occur in sequence (all `wait`s first, then all `signal`s, using negative-count convention). What is `S` at the end, and how many threads remain blocked?

<details>
<summary>Solution</summary>

- After 6 `wait(S)`: $4 - 6 = -2$ (2 threads blocked).
- After 3 `signal(S)`: $-2 + 3 = 1$ (both blocked threads are woken, and 1 permit remains available).
- Final `S = 1`, **0 threads** remain blocked.
</details>

## 14. Further Reading
- [OSTEP — Semaphores](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-sema.pdf)
- [Linux `futex(2)` Man Page](https://man7.org/linux/man-pages/man2/futex.2.html)

---
**Navigation:** [Previous: Peterson's Algorithm & Hardware Atomics](./01-peterson-and-hardware-atomics.md) | [Module Index](./README.md) | [Next: Monitors & Condition Variables](./03-monitors-and-condition-variables.md)
