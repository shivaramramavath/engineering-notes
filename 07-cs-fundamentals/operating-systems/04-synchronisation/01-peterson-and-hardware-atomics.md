# Peterson's Algorithm and Hardware Atomics

> **Summary:** Peterson's algorithm is a classic 2-thread software-only mutual exclusion protocol using `flag[]` and `turn` (which requires memory barriers on modern out-of-order CPUs), whereas real OSes rely on hardware atomic instructions like Test-and-Set (`TAS`) and Compare-and-Swap (`CAS`) to build fast, scalable locks.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Race Conditions & Critical Sections](./00-race-conditions-and-critical-sections.md) |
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
- **Peterson's Algorithm (1981):** A pure-software mutual exclusion algorithm for two threads (`P0` and `P1`) using two shared variables: `boolean flag[2]` (intent to enter) and `int turn` (politeness tie-breaker). Under **sequential consistency**, it satisfies Mutual Exclusion, Progress, and Bounded Waiting.
- **Hardware Atomics:** Single CPU instructions—such as **Test-and-Set (`TAS`)**, **Swap / Exchange (`XCHG`)**, **Compare-and-Swap (`CAS` / `CMPXCHG`)**, and **Load-Linked / Store-Conditional (`LL/SC`)**—that execute a read-modify-write atomically at the hardware cache-coherency level.

## 2. Why It Exists
- **Peterson's Algorithm** proved mathematically that mutual exclusion is possible with *only* ordinary loads and stores (no special hardware), and it is a staple for reasoning about Progress vs. Bounded Waiting. However, on modern **out-of-order / store-buffered CPUs**, plain loads and stores get reordered unless explicit **memory barriers** are inserted—and it only works for 2 threads (generalizing to $N$ threads via Bakery/Filter locks is slow).
- **Hardware Atomics** solve this cleanly for $N$ threads on multi-core CPUs in $O(1)$ instructions without busy-polling $N$ array slots.

## 3. Intuition & Analogy
- **Peterson's Algorithm:** Two polite neighbors (`P0` and `P1`) arriving at a narrow doorway. Each raises their hand (`flag[i] = true` = "I want to go in") AND says *"After you!"* (`turn = j`). Because `turn` can only hold one value, whoever said *"After you!"* **last** waits, while the other walks through!
- **Compare-and-Swap (`CAS`):** Checking a whiteboard that says `"0"` (unlocked), and in one indivisible snap of the fingers changing it to `"1"` (locked) *only if* it still says `"0"`. If someone else beat you to it, your snap fails and you see `"1"`.

## 4. How It Works

### A. Peterson's Algorithm (for Thread `i`, where `j = 1 - i`)
```pseudo
shared boolean flag[2] = {false, false};
shared int turn = 0;

// Thread i:
flag[i] = true;                 // 1. Express intent
turn = j;                       // 2. Politely yield turn to the other thread
memory_barrier();               // Required on modern CPUs (prevent Store-Load reordering)
while (flag[j] && turn == j) {
    // busy wait
}
// --- CRITICAL SECTION ---
flag[i] = false;                // 3. Release
```

### B. Hardware Atomics (`TAS` & `CAS`)
```mermaid
flowchart LR
    T["Thread calls CAS(&lock, 0, 1)"] --> H["CPU Hardware (Cache Lock / MESI)"]
    H -->|"lock == 0"| S["Atomically set lock = 1, return true (Enter CS)"]
    H -->|"lock == 1"| F["Leave lock = 1, return false (Retry / Sleep)"]
```

```pseudo
// Atomic semantics (executed indivisibly by hardware)
boolean TestAndSet(boolean *target) {
    boolean old = *target;
    *target = true;
    return old;
}

boolean CompareAndSwap(int *ptr, int expected, int new_val) {
    int actual = *ptr;
    if (actual == expected) {
        *ptr = new_val;
        return true;
    }
    return false;
}
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Peterson's Algorithm** | 2-thread software mutual exclusion using `flag[2]` and `turn`. |
| **Sequential Consistency** | Memory model where all memory operations appear to execute in some global total order consistent with each thread's program order. |
| **Memory Barrier (Fence)** | CPU/compiler instruction preventing memory reads/writes from being reordered across the barrier. |
| **Test-and-Set (`TAS`)** | Atomic instruction that sets a boolean flag to `true` and returns its previous value. |
| **Compare-and-Swap (`CAS`)** | Atomic instruction that updates `*ptr = new_val` iff `*ptr == expected`, returning success or the old value. |
| **`LL/SC` (Load-Linked / Store-Conditional)** | RISC (ARM/RISC-V) pair: `LL` reads a value; `SC` writes only if no other core modified that cache line in between. |

## 6. Worked Example / Numerical
**Tracing Peterson's Algorithm for Mutual Exclusion & Bounded Waiting:**
1. Both `P0` and `P1` want to enter at the same time:
   - `P0`: `flag[0] = true; turn = 1;`
   - `P1`: `flag[1] = true; turn = 0;`
   - Whichever writes `turn` **second** (say `P1` writes `turn = 0` last) overwrites `turn`.
   - Now `flag[0] == true`, `flag[1] == true`, and `turn == 0`.
   - `P0` checks `while (flag[1] && turn == 1)` $\to$ `turn == 0`, so `P0` **breaks out and enters CS**!
   - `P1` checks `while (flag[0] && turn == 0)` $\to$ both true, so `P1` **spins** until `P0` sets `flag[0] = false`.
2. **Why Bounded Waiting holds:** Once `P0` exits and sets `flag[0] = false`, `P1` can enter. Even if `P0` immediately loops around and tries to re-enter, `P0` sets `turn = 1`, which gives `P1` priority (`turn == 1` breaks `P1`'s `while` loop)! Thus `P1` waits at most **1 turn**.

## 7. Advantages, Disadvantages & Trade-Offs
- **Peterson's Algorithm:**
  - *Pros:* Satisfies all 3 CS criteria without atomic RMW instructions (assuming sequential consistency).
  - *Cons:* Only 2 threads; busy-waits (burns 100% CPU); breaks on modern x86/ARM CPUs without explicit memory barriers (`mfence` / `dmb`).
- **Hardware `TAS` / `CAS`:**
  - *Pros:* Works for $N$ threads; $O(1)$ lock state (1 integer); foundation of spinlocks, mutexes, and lock-free structures.
  - *Cons:* Naive `TAS`/`CAS` spinlocks do **not** guarantee Bounded Waiting (a lucky thread can starve others) and cause **cache-line bouncing** under high contention (mitigated by Test-and-Test-and-Set or Ticket/MCS locks).

## 8. Comparison Table
| Mechanism | Mutual Exclusion | Progress | Bounded Waiting | Multi-Core Safe Today? |
| :--- | :---: | :---: | :---: | :--- |
| **Peterson's (no fence)** | Broken on OoO CPUs | Broken | Broken | No (store-buffer reordering) |
| **Peterson's (with fence)** | Yes (2 threads) | Yes | Yes (at most 1 turn) | Yes (2 threads only, busy-waits) |
| **Naive `TAS` Spinlock** | Yes ($N$ threads) | Yes | **No** (starvation possible) | Yes |
| **`CAS` + Ticket / Queue Lock** | Yes ($N$ threads) | Yes | **Yes** (FIFO order) | Yes |

## 9. Real-World Usage
- **x86 `LOCK CMPXCHG` / `LOCK XADD`:** Underpins `std::atomic`, Linux kernel `atomic_cmpxchg()`, Go `sync/atomic`, and Java `AtomicInteger`.
- **ARMv8 `LDAXR`/`STLXR` (`LL/SC`) & LSE (`CAS`):** Used in mobile/server ARM64 kernels and runtimes.
- **Linux Ticket Spinlocks & Queued Spinlocks (`qspinlock`):** Built on `CAS`/`XCHG` to add **bounded waiting** and eliminate cache-line bouncing on large multi-socket servers.

## 10. Common Misconceptions
1. **"Peterson's algorithm works out-of-the-box in C on modern x86/ARM CPUs."** — False! Both the compiler and the CPU (store buffering on x86 TSO, full reordering on ARM) can reorder `flag[i] = true` *after* reading `flag[j]`, allowing **both** threads into the critical section simultaneously! You need `std::atomic` with `seq_cst` or memory fences.
2. **"Test-and-Set guarantees Bounded Waiting."** — False! `TAS` guarantees Mutual Exclusion and Progress, *not* Bounded Waiting.
3. **"`CAS` and `LL/SC` are identical."** — Subtle difference: `CAS` checks *value equality* (vulnerable to the **ABA problem**), whereas `LL/SC` checks whether *any* write touched the cache line since `LL` (immune to ABA!).

## 11. Quick Revision
- **Peterson's Algorithm** (`flag[i] = true; turn = j; while (flag[j] && turn == j);`) satisfies Mutual Exclusion, Progress, and Bounded Waiting for **2 threads** under sequential consistency.
- On modern CPUs, Peterson's fails without **memory barriers** due to store-buffer/out-of-order execution.
- **`TAS`** and **`CAS`** are hardware atomic read-modify-write instructions used for $N$-thread synchronization.
- Naive `TAS` spinlocks lack **bounded waiting**; **ticket locks** or **CAS-based queues** restore FIFO fairness.
- **1-Minute Spoken Interview Answer:** "Peterson's algorithm is a classic 2-thread software solution to the critical-section problem using `flag[2]` for intent and `turn` as a polite tie-breaker. Under sequential consistency, it guarantees mutual exclusion, progress, and bounded waiting, because if both threads arrive together, whoever sets `turn` last waits. However, it's limited to 2 threads, busy-waits, and breaks on modern out-of-order CPUs without explicit memory fences. In practice, operating systems use hardware atomic instructions like Test-and-Set and Compare-and-Swap (`CAS`), which execute indivisibly via CPU cache coherency and scale to $N$ threads—often paired with ticket or queued lock designs to guarantee bounded waiting."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] In Peterson's algorithm, what happens if you swap the order of `flag[i] = true` and `turn = j`?</summary>

- **Concise Answer (2–5 sentences):** Mutual exclusion can be violated! If `P0` sets `turn = 1` and gets preempted *before* setting `flag[0] = true`, then `P1` sets `turn = 0`, sets `flag[1] = true`, sees `flag[0] == false`, and enters the CS. Then `P0` resumes, sets `flag[0] = true`, sees `turn == 0` (so `turn == 1` is false), and **also** enters the CS!
- **Go Deeper:** This is the exact same failure mode that happens on modern x86/ARM hardware when store buffers delay `flag[i] = true` visibility until after `flag[j]` is read.
- **Likely Follow-Up:** *Why must `flag[i] = true` happen before `turn = j`?* — Because `flag[i]` must already be visible to `P_j` before `P_i` checks `flag[j]`.
- **Common Trap:** Thinking the order of two independent assignments doesn't matter.
</details>

<details>
<summary>2. [Basic] Why does Peterson's algorithm fail on modern multi-core CPUs without memory barriers?</summary>

- **Concise Answer (2–5 sentences):** Modern CPUs use store buffers and out-of-order execution, allowing a thread's store (`flag[i] = true`) to sit in a private store buffer while its subsequent load (`flag[j]`) reads stale `false` from cache. Both threads can thus see the other's `flag` as `false` and enter the critical section simultaneously.
- **Go Deeper:** In addition, optimizing compilers can reorder or hoist loads of `flag[j]` out of the `while` loop if `flag` isn't `atomic`/`volatile`.
- **Likely Follow-Up:** *How do you fix Peterson's in C++11?* — Use `std::atomic<bool> flag[2]` and `std::atomic<int> turn` with `memory_order_seq_cst` (default).
- **Common Trap:** Blaming only the compiler and forgetting CPU hardware store-load reordering.
</details>

<details>
<summary>3. [Basic] Explain how Compare-and-Swap (`CAS`) works and why it is atomic.</summary>

- **Concise Answer (2–5 sentences):** `CAS(ptr, expected, new_val)` reads `*ptr`, compares it to `expected`, and if they match, writes `new_val`—all as a single indivisible hardware operation. It is atomic because the CPU's cache-coherency protocol (e.g., MESI) holds exclusive ownership of that cache line for the duration of the instruction (or locks the memory bus for uncacheable addresses).
- **Go Deeper:** Modern CPUs do *not* lock the entire memory bus for normal cached `CAS`; they acquire the cache line in **Modified (M)** state and delay snoop responses until the RMW completes.
- **Likely Follow-Up:** *What does `CAS` return?* — Either a boolean (`true`/`false`) or the previous value at `*ptr` (like C++ `compare_exchange_strong`).
- **Common Trap:** Claiming `CAS` locks the entire RAM bus on every call.
</details>

<details>
<summary>4. [Intermediate] Why is Test-and-Test-and-Set (TTAS) faster than plain Test-and-Set (TAS) on multi-core CPUs?</summary>

- **Concise Answer (2–5 sentences):** Plain `TAS` executes an atomic write on *every* spin iteration, forcing the CPU to invalidate the lock's cache line across all other cores continuously (**cache-line bouncing**). `TTAS` spins on a normal read (`while (lock == 1);`) in its own local L1 cache (Shared state) and only attempts an atomic `TAS` when `lock` appears to be `0`.
- **Go Deeper:** While `lock == 1`, all waiting cores read from their local caches with zero interconnect traffic! Only when the holder writes `lock = 0` do waiters invalidate and contend once.
- **Likely Follow-Up:** *Does TTAS eliminate contention completely when the lock is released?* — No, all $N$ waiters still rush to execute `TAS` at the exact same moment on release (the "thundering herd" on the cache line), which is why **exponential backoff** or **MCS/qspinlock** queues are used.
- **Common Trap:** Thinking spinning on a read generates the same interconnect traffic as spinning on `TAS`.
</details>

<details>
<summary>5. [Intermediate] What is the ABA problem in Compare-and-Swap (`CAS`)?</summary>

- **Concise Answer (2–5 sentences):** `CAS` only checks whether a memory location still holds value `A`, not whether it remained `A` the whole time. If Thread 1 reads `A`, gets preempted, Thread 2 changes `A -> B -> A` (e.g., popping and pushing a recycled node in a lock-free stack), and Thread 1 resumes, `CAS(ptr, A, C)` succeeds even though the underlying structure changed—potentially corrupting pointers.
- **Go Deeper:** Common fixes are **tagged pointers / version counters** (e.g., 64-bit pointer + 64-bit stamp via double-width `CMPXCHG16B`), **hazard pointers**, or **epoch-based reclamation (RCU)**.
- **Likely Follow-Up:** *Does `LL/SC` suffer from the ABA problem?* — No! `SC` fails if *any* store occurred to that cache line since `LL`, even if the value was changed back to `A`.
- **Common Trap:** Thinking `CAS` checks object identity/history rather than raw bit equality.
</details>

<details>
<summary>6. [Intermediate] How can you build a spinlock with Bounded Waiting using `CAS` or `Fetch-and-Add`?</summary>

- **Concise Answer (2–5 sentences):** Build a **Ticket Lock** using `Fetch-and-Add` (`FAA`): maintain `next_ticket` and `now_serving`. Each arriving thread atomically grabs `my_ticket = FAA(&next_ticket, 1)` and spins until `now_serving == my_ticket`; unlock simply increments `now_serving++`.
- **Go Deeper:** Because tickets are strictly increasing integers, threads enter the critical section in exact FIFO order—guaranteeing **Bounded Waiting** (at most $N - 1$ turns).
- **Likely Follow-Up:** *What is the remaining hardware bottleneck of a Ticket Lock on 64+ cores?* — All waiters still spin on the single shared `now_serving` cache line; **MCS locks** give each waiter its own local cache line to spin on.
- **Common Trap:** Trying to use plain `TAS` for bounded waiting without any queue or ticket.
</details>

<details>
<summary>7. [Advanced] Compare `compare_exchange_weak` vs `compare_exchange_strong` in C++/hardware (`LL/SC`).</summary>

- **Concise Answer (2–5 sentences):** `compare_exchange_weak` is allowed to fail **spuriously** even when `*ptr == expected` (for example, on `LL/SC` architectures like ARM if an interrupt or cache eviction occurs between `LL` and `SC`). `compare_exchange_strong` retries internally on spurious failures so it only returns `false` if the value actually differed.
- **Go Deeper:** Inside a `CAS` retry loop (e.g., `while (!x.compare_exchange_weak(old, new))`), `weak` is preferred because it avoids an extra nested retry loop on `LL/SC` CPUs. Outside a loop (e.g., a one-shot lock acquire), use `strong`.
- **Likely Follow-Up:** *Is there any difference between `weak` and `strong` on x86?* — On x86 (`LOCK CMPXCHG` is a single instruction), there are no spurious failures, so they compile identically.
- **Common Trap:** Using `compare_exchange_weak` without a loop and assuming `false` means the value didn't match.
</details>

<details>
<summary>8. [Advanced] What is the Bakery Algorithm (Lamport), and why was it invented after/alongside 2-thread solutions?</summary>

- **Concise Answer (2–5 sentences):** Lamport's Bakery Algorithm generalizes software-only mutual exclusion to $N$ threads without hardware atomics: each thread takes a number `max(number[]) + 1` (breaking ties by thread ID) and waits until its `(number, id)` pair is the lexicographically smallest among active threads.
- **Go Deeper:** Like Peterson's, it satisfies Mutual Exclusion, Progress, and Bounded Waiting, but requires $O(N)$ memory reads per entry and memory barriers on modern hardware, making hardware atomics far faster in practice.
- **Likely Follow-Up:** *Why does the Bakery Algorithm need `choosing[i] = true` while picking a ticket?* — Because without it, a thread could read an older thread's `number` as `0` before the older thread finishes writing its newly computed ticket.
- **Common Trap:** Thinking Peterson's algorithm itself works for $N > 2$ threads without modification.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Trace `TestAndSet`: Suppose `lock = false`. `T1` and `T2` both execute `while (TestAndSet(&lock));`. Explain what each receives if `T1`'s atomic `TAS` executes just before `T2`'s.

<details>
<summary>Solution</summary>

- `T1`'s `TestAndSet(&lock)` returns `false` and atomically sets `lock = true`. `T1` exits the `while` loop and enters the critical section.
- `T2`'s `TestAndSet(&lock)` returns `true` (and leaves `lock = true`). `T2` stays in the `while` loop spinning until `T1` executes `lock = false` on exit.
</details>

## 14. Further Reading
- [OSTEP — Locks (TAS, CAS, LL/SC, Ticket Locks)](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks.pdf)

---
**Navigation:** [Previous: Race Conditions & Critical Sections](./00-race-conditions-and-critical-sections.md) | [Module Index](./README.md) | [Next: Mutex, Spinlock & Semaphore](./02-mutex-spinlock-semaphore.md)
