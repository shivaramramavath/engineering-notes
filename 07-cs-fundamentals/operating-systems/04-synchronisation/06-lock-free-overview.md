# Lock-Free and Wait-Free Synchronisation Overview

> **Summary:** Non-blocking synchronisation eliminates OS locks using hardware atomics (`CAS`, `LL/SC`) and memory ordering: **wait-free** guarantees every thread finishes in bounded steps, **lock-free** guarantees system-wide progress (at least one thread advances), and **obstruction-free** guarantees progress when running uncontended.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Advanced |
| **Prerequisites** | [Peterson's Algorithm & Hardware Atomics](./01-peterson-and-hardware-atomics.md), [Priority Inversion](./05-priority-inversion.md) |
| **Interview Importance** | Editorial judgement: Advanced |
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
**Non-blocking synchronisation** coordinates concurrent threads without mutexes or kernel sleep queues, relying on atomic read-modify-write instructions (`CAS`, `Fetch-and-Add`, `LL/SC`) and memory ordering. It forms a strict hierarchy of progress guarantees:
1. **Wait-Free (strongest):** *Every* thread completes its operation in a finite, bounded number of steps—zero starvation even under contention.
2. **Lock-Free:** At least *one* thread makes progress in a finite number of steps (immune to deadlock and priority inversion, though an unlucky thread can retry/starve).
3. **Obstruction-Free (weakest):** A thread completes in finite steps if it runs in isolation (no other threads contend during its execution).

## 2. Why It Exists
Mutexes and spinlocks suffer from fundamental hazards:
- **Preemption & Priority Inversion:** If a lock holder is preempted, page-faulted, or crashes, *all* waiters stall.
- **Deadlocks & Lock Convoys:** Multi-lock acquisition can deadlock; sleeping/waking causes convoy stalls.
- **Interrupt/Signal Safety:** Kernel interrupt handlers and async signal handlers cannot sleep on mutexes.

Lock-free structures guarantee that even if a thread is suspended mid-operation, other threads continue making progress.

## 3. Intuition & Analogy
Imagine updating a shared team whiteboard without locking the door:
- **Blocking (Mutex):** Lock the conference room door, erase and rewrite, unlock. If you fall asleep inside, nobody else can enter.
- **Lock-Free (`CAS` loop):** Read the current version on the whiteboard, prepare your update on a sticky note, and try to slap it on *only if* the board hasn't changed (`CAS`). If someone else updated the board first, your slap fails—you read the new board and try again. Somebody always succeeds!
- **Wait-Free:** Every team member has a dedicated atomic slot or helping mechanism so nobody ever has to retry endlessly—everyone finishes in a fixed number of steps.

## 4. How It Works

### Lock-Free Stack Push (Treiber Stack using `CAS`)
```mermaid
flowchart LR
    A["1. Allocate node; read old_head = head"] --> B["2. Set node.next = old_head"]
    B --> C{"3. CAS(&head, old_head, node)"}
    C -->|Success| D["Done! (1 thread made progress)"]
    C -->|"Fail (another thread pushed/popped)"| A
```

```pseudo
void lock_free_push(Node* new_node) {
    Node* old_head;
    do {
        old_head = atomic_load(&head);
        new_node->next = old_head;
    } while (!CAS(&head, old_head, new_node));
}
```

### Safe Memory Reclamation (Solving ABA & Use-After-Free)
In a lock-free `pop()`, if Thread 1 reads `old_head` and `old_head->next`, and Thread 2 pops and `free()`s `old_head` before Thread 1 executes `CAS`, Thread 1 would hit **use-after-free** or the **ABA problem**. Solutions:
1. **Hazard Pointers:** Each thread publishes the pointer it is currently dereferencing in a shared array; deleters defer `free()` until no hazard pointer references that node.
2. **Epoch-Based Reclamation / RCU (Read-Copy-Update):** Readers mark an epoch/grace period; deleters wait until all pre-existing readers exit before freeing old memory.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Wait-Free** | Every thread finishes in a bounded number of steps (no starvation, no deadlock). |
| **Lock-Free** | System-wide progress guaranteed in finite steps (no deadlock, priority inversion, or convoy). |
| **Obstruction-Free** | Progress guaranteed only when a thread runs without contention. |
| **Linearizability** | Correctness criterion where every concurrent operation appears to take effect atomically at a single point between its invocation and response. |
| **ABA Problem** | `CAS` succeeds erroneously because a value changed `A -> B -> A` while a thread paused. |
| **Hazard Pointer** | Thread-local published pointer protecting a node from being freed while another thread inspects it. |
| **RCU (Read-Copy-Update)** | Linux synchronization mechanism allowing wait-free/lock-free reads while writers publish new versions and reclaim old ones after a grace period. |
| **Acquire-Release Semantics** | Memory ordering ensuring writes before a `release` store are visible to any thread performing a matching `acquire` load. |

## 6. Worked Example / Numerical
**Tracing `CAS` Contention in a Lock-Free Stack (`Treiber Stack`):**
Initially `head -> A -> B -> NULL`.
1. `T1` wants to `push(X)`: reads `old_head = A`, sets `X.next = A`. Gets preempted right before `CAS`.
2. `T2` runs `push(Y)`: reads `old_head = A`, sets `Y.next = A`, executes `CAS(&head, A, Y)` $\to$ **succeeds!** Now `head -> Y -> A -> B`.
3. `T1` resumes and executes `CAS(&head, A, X)`: sees `head` is `Y != A`, so **`CAS` fails!**
4. `T1` loops, re-reads `old_head = Y`, sets `X.next = Y`, executes `CAS(&head, Y, X)` $\to$ **succeeds!** Final list: `head -> X -> Y -> A -> B`—zero lost nodes, zero locks!

## 7. Advantages, Disadvantages & Trade-Offs
- **Pros:**
  - Immune to **deadlock** and **priority inversion**.
  - Fault-tolerant to thread preemption/stalls (no lock convoys).
  - Wait-free readers (like RCU) achieve near-linear multi-core read scaling.
- **Cons:**
  - **Hard to design and verify:** Subtle memory-reordering and ABA bugs are notoriously difficult to catch.
  - **High-contention `CAS` thrashing:** Under heavy write contention, `CAS` retry loops cause severe cache-line bouncing—sometimes **slower** than a well-designed mutex or MCS lock!
  - **Memory reclamation complexity:** Without garbage collection (Java/Go), C/C++/Rust lock-free code needs Hazard Pointers or Epoch/RCU reclamation.

## 8. Comparison Table
| Progress Guarantee | Deadlock-Free? | Starvation-Free? | Typical Example | Complexity |
| :--- | :---: | :---: | :--- | :--- |
| **Blocking (Mutex)** | No (if multi-lock) | Only if fair/FIFO | `std::mutex`, `pthread_mutex_t` | Low |
| **Obstruction-Free** | Yes | No (livelock under contention) | STM with abort-on-conflict | Moderate |
| **Lock-Free** | **Yes** | No (individual `CAS` can retry) | Treiber stack, Michael-Scott queue | High |
| **Wait-Free** | **Yes** | **Yes (bounded steps)** | `atomic_fetch_add`, SPSC ring, RCU reads | Very High |

## 9. Real-World Usage
- **Linux Kernel RCU (Read-Copy-Update):** Used across routing tables, VFS dcache, module lists, and process lists—giving wait-free reads with zero atomic writes on the read path.
- **LMAX Disruptor / Ring Buffers:** High-frequency trading & logging pipelines using lock-free SPSC/MPMC ring buffers.
- **Java `ConcurrentHashMap` / `ConcurrentLinkedQueue`:** Uses `CAS` + volatile/acquire-release memory ordering (and GC handles memory reclamation, avoiding manual hazard pointers!).
- **Hardware Counters & Metrics:** `atomic_fetch_add` (`LOCK XADD` on x86) is genuinely **wait-free** (1 instruction, no retry loop!).

## 10. Common Misconceptions
1. **"Lock-free is always faster than mutexes."** — False! Under heavy write contention, `CAS` retry storms burn CPU and bounce cache lines across sockets, often losing to a queued lock or sharded mutexes.
2. **"`atomic_fetch_add` and `CAS` loops have the same progress guarantee."** — False! `atomic_fetch_add` (`LOCK XADD`) is **wait-free** (finishes in 1 hardware step), whereas a `CAS` retry loop is only **lock-free** (a thread can theoretically spin forever if others keep winning the `CAS`).
3. **"Lock-free means zero synchronization or zero memory barriers."** — False! Lock-free code still relies heavily on `acquire`/`release`/`seq_cst` memory ordering and hardware cache coherency.

## 11. Quick Revision
- Progress hierarchy (strongest to weakest): **Wait-Free** $\supset$ **Lock-Free** $\supset$ **Obstruction-Free**.
- **Lock-free** guarantees *at least one* thread advances (no deadlock, no priority inversion); **wait-free** guarantees *every* thread advances in bounded steps.
- `CAS` retry loops are **lock-free**; hardware `Fetch-and-Add` (`LOCK XADD`) and **RCU reads** are **wait-free**.
- Non-GC languages (C/C++/Rust) require **Hazard Pointers** or **Epoch/RCU** reclamation to avoid use-after-free and **ABA**.
- **1-Minute Spoken Interview Answer:** "Lock-free and wait-free algorithms avoid OS locks by using hardware atomics like `CAS` and memory ordering. A lock-free algorithm guarantees system-wide progress—at least one thread always advances, eliminating deadlocks and priority inversion, though individual threads may retry in a `CAS` loop. A wait-free algorithm is even stronger, guaranteeing every thread finishes in a bounded number of steps—like hardware `fetch_add` or Linux RCU reads. The trade-offs are high algorithmic complexity, subtle ABA and memory-reclamation challenges (solved via hazard pointers or epoch reclamation), and potential `CAS` cache-line thrashing under heavy write contention."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Lock-Free and Wait-Free?</summary>

- **Concise Answer (2–5 sentences):** **Lock-free** guarantees that *at least one* thread makes progress in a finite number of steps—preventing deadlocks and priority inversion, but allowing an unlucky thread to starve if other threads keep winning `CAS` races. **Wait-free** is strictly stronger: *every* thread is guaranteed to complete its operation in a bounded number of steps, preventing starvation too.
- **Go Deeper:** Every wait-free algorithm is automatically lock-free, but not every lock-free algorithm is wait-free (e.g., a Treiber stack is lock-free, not wait-free).
- **Likely Follow-Up:** *Give an example of a wait-free operation.* — `atomic_fetch_add` (`LOCK XADD`) or reading in Linux RCU (`rcu_read_lock` / `rcu_dereference`).
- **Common Trap:** Saying "lock-free means no thread can ever starve."
</details>

<details>
<summary>2. [Basic] Why can't lock-free data structures suffer from Priority Inversion or Deadlock?</summary>

- **Concise Answer (2–5 sentences):** Because no thread ever holds an exclusive lock that blocks other threads. Even if a thread is preempted or throttled halfway through an operation, other threads do not wait for it—they either retry cleanly around its uncommitted state or help finish the operation.
- **Go Deeper:** Notice this also makes lock-free structures safe to use inside **signal handlers** and **interrupt handlers**.
- **Likely Follow-Up:** *Can a lock-free algorithm still suffer from Livelock?* — Obstruction-free algorithms can livelock under contention; true lock-free algorithms cannot livelock because at least one thread must make forward progress per bounded steps.
- **Common Trap:** Confusing individual `CAS` retries with deadlock.
</details>

<details>
<summary>3. [Intermediate] Explain the ABA problem in a lock-free stack (`pop()`) and two ways to solve it.</summary>

- **Concise Answer (2–5 sentences):** Suppose `head -> A -> B`. Thread 1 reads `old_head = A` and `next = B`, then pauses before `CAS(&head, A, B)`. Thread 2 pops `A`, pops `B`, and pushes `A` back (now `head -> A -> NULL`). Thread 1 resumes, `CAS(&head, A, B)` succeeds because `head` is `A` again—setting `head` to a freed/popped `B`! Fixes: (1) **Tagged pointers / version counters** (increment a 64-bit counter alongside the pointer using `CAS128`), or (2) **Hazard Pointers / Epoch reclamation** (don't reuse `A`'s memory while Thread 1 holds a reference).
- **Go Deeper:** On `LL/SC` architectures (ARM), `SC` naturally detects any intervening store to `head`, preventing ABA without version tags—though memory reclamation for `A->next` dereferencing is still required!
- **Likely Follow-Up:** *Why doesn't Java's `ConcurrentLinkedQueue` hit ABA as easily?* — Java's Garbage Collector never frees or reuses `Node A` while Thread 1 holds a live reference to `A` (though `AtomicStampedReference` exists for value-reuse cases).
- **Common Trap:** Thinking ABA only changes a value harmlessly—in pointer-based structures it causes dangling pointers and memory corruption.
</details>

<details>
<summary>4. [Intermediate] Why is memory reclamation harder in C/C++ lock-free structures than in Java/Go?</summary>

- **Concise Answer (2–5 sentences):** In C/C++, if Thread 2 pops a node and calls `free(node)` while Thread 1 is concurrently inspecting `node->next` before its `CAS`, Thread 1 triggers **use-after-free** undefined behavior. Java and Go have tracing Garbage Collectors that keep `node` alive until Thread 1 drops its local reference; C/C++ must implement **Hazard Pointers** or **Epoch-Based Reclamation**.
- **Go Deeper:** Simply deferring `free()` is also tricky: you must track which threads are currently inside lock-free read sections.
- **Likely Follow-Up:** *Compare Hazard Pointers vs Epoch-Based Reclamation.* — Hazard pointers bound memory tightly per thread at the cost of a memory barrier per pointer dereference; EBR has near-zero read-side fence overhead but a single stalled thread can delay freeing a whole epoch of memory.
- **Common Trap:** Calling `delete node;` immediately after a successful `CAS` pop in C++.
</details>

<details>
<summary>5. [Intermediate] When can a well-tuned Mutex outperform a Lock-Free `CAS` loop?</summary>

- **Concise Answer (2–5 sentences):** Under heavy multi-core write contention on a single hot variable/head pointer, `CAS` loops cause repeated failed attempts and cache-line invalidation storms across cores, wasting interconnect bandwidth. A sleeping mutex (or MCS queued spinlock) serializes waiters cleanly in a queue, reducing cache-line bouncing and achieving higher throughput.
- **Go Deeper:** Lock-free shines under **low-to-moderate contention** or **read-heavy** workloads (RCU), and when **tail-latency / preemption immunity** matters more than peak contended write throughput.
- **Likely Follow-Up:** *How do you scale counters across 64 cores without `CAS` thrashing?* — **Sharded / per-CPU counters** (each core increments its own cache-line-padded slot wait-free, and readers sum all slots).
- **Common Trap:** Believing "lock-free = always fastest."
</details>

<details>
<summary>6. [Advanced] Explain how Linux RCU (Read-Copy-Update) achieves wait-free reads.</summary>

- **Concise Answer (2–5 sentences):** RCU readers read a pointer via `rcu_dereference()` inside `rcu_read_lock()` (which on non-preemptible kernels is literally a compiler barrier with zero instructions!) and traverse immutable snapshots. Writers allocate a *new* copy, update it, atomically swap the pointer (`rcu_assign_pointer()`), and wait for a **grace period**—until every CPU core has passed through a quiescent state (e.g., context switch)—before freeing the old copy.
- **Go Deeper:** Because readers never acquire locks or execute atomic writes, read scaling is near-100% linear across hundreds of CPU cores, with zero cache-line bouncing.
- **Likely Follow-Up:** *When is RCU NOT a good fit?* — Write-heavy workloads (copying on every write + waiting for grace periods is expensive) or when readers must see strict mutual exclusion against writers.
- **Common Trap:** Thinking RCU prevents concurrent readers from seeing slightly stale data during a grace period (RCU trades strict instant-visibility for wait-free read speed).
</details>

<details>
<summary>7. [Advanced] What is "Acquire-Release" memory ordering, and why is it used in lock-free code instead of `seq_cst`?</summary>

- **Concise Answer (2–5 sentences):** A `release` store guarantees all prior memory writes in the producer become visible before the store itself, and a matching `acquire` load guarantees all subsequent reads in the consumer see those writes—forming a one-way **happens-before** synchronization edge. On architectures like ARM/RISC-V (and even x86 for stores), `acquire`/`release` avoids expensive full `seq_cst` hardware fences (`mfence` / `dmb ish`) while remaining 100% correct for producer-consumer/lock handoffs.
- **Go Deeper:** `relaxed` ordering gives atomicity *only* (no ordering guarantees—great for pure statistics counters), `acquire`/`release` gives pairwise thread synchronization, and `seq_cst` enforces a single global total order across all threads.
- **Likely Follow-Up:** *When do you actually NEED `seq_cst` over `acquire`/`release`?* — Algorithms like Peterson's or Dekker's where two threads each write to *separate* variables and then read each other's variable (store-load ordering).
- **Common Trap:** Using `memory_order_relaxed` for publishing a pointer (`head = new_node`) and letting readers see uninitialized fields of `new_node`.
</details>

<details>
<summary>8. [Advanced] What is "false sharing," and how does it hurt lock-free & per-core data structures?</summary>

- **Concise Answer (2–5 sentences):** False sharing occurs when two threads on different CPU cores modify *independent* variables (e.g., `counter[0]` and `counter[1]`) that happen to sit on the **same 64-byte CPU cache line**. Because cache coherency tracks ownership at cache-line granularity, the two cores continuously invalidate each other's cache line, destroying multi-core speedup.
- **Go Deeper:** The fix is **cache-line padding/alignment** (`alignas(64)` in C++, `@Contended` in Java, or `____cacheline_aligned_in_smp` in Linux).
- **Likely Follow-Up:** *Does false sharing happen if both threads only READ the same cache line?* — No! Multiple cores can hold the same cache line in **Shared (S)** state simultaneously with zero invalidations.
- **Common Trap:** Assuming two separate struct fields cannot contend just because no mutex protects them.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Classify each primitive as **Blocking**, **Lock-Free**, or **Wait-Free**:
1. `std::mutex::lock()`
2. `std::atomic<int>::fetch_add(1)` on x86 (`LOCK XADD`)
3. Treiber Stack `push()` using a `CAS` retry loop
4. Linux `rcu_read_lock()` + `rcu_dereference()`

<details>
<summary>Solution</summary>

1. `std::mutex::lock()` $\to$ **Blocking** (puts thread to sleep on contention).
2. `fetch_add(1)` (`LOCK XADD`) $\to$ **Wait-Free** (completes in 1 hardware step, no retry loop).
3. Treiber Stack `push()` $\to$ **Lock-Free** (at least one thread's `CAS` succeeds, though an individual thread can retry).
4. Linux RCU read path $\to$ **Wait-Free** (bounded steps, zero locks, zero retries).
</details>

## 14. Further Reading
- [OSTEP — Lock-Free / Concurrency (Locks & Data Structures)](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks-usage.pdf)
- [Linux Kernel Documentation — What is RCU?](https://docs.kernel.org/RCU/whatisRCU.html)

---
**Navigation:** [Previous: Priority Inversion](./05-priority-inversion.md) | [Module Index](./README.md) | Next: —
