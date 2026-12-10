# Thread Safety Basics

> **Summary:** Thread safety ensures that shared code and data structures behave correctly under arbitrary multi-threaded interleaving by eliminating data races via immutability, confinement, atomics, or mutual exclusion.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Threads vs. Processes](./00-threads-vs-processes.md), [Multi-Core & Hyper-Threading](./03-multicore-and-hyper-threading.md) |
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
- **Thread-Safe Code:** Code that functions correctly when accessed concurrently by multiple threads, regardless of how the OS scheduler interleaves or parallelizes their execution, without requiring external locking by the caller.
- **Race Condition:** A flaw where a program's correctness depends on the relative timing or interleaving of concurrent threads.
- **Data Race:** A specific, strict form of race condition where two or more threads access the **same memory location** concurrently, **at least one access is a write**, and there is **no synchronization** ordering them (Undefined Behavior in C/C++!).
- **Reentrancy:** A stronger/orthogonal property: a function can be safely interrupted mid-execution (e.g., by a signal or recursion) and called again *on the same thread* before the first call finishes—requiring no shared mutable static/global state.

## 2. Why It Exists
Because threads share the Heap and Data/BSS segments, seemingly innocent single-line operations like `counter++` are **not atomic** at the CPU instruction level. Without thread-safety discipline, concurrent threads silently lose updates, corrupt pointers/linked lists, or read half-written structs—producing "Heisenbugs" that only appear under production load.

## 3. Intuition & Analogy
Think of **a shared bank account**:
Two spouses (`Thread A` and `Thread B`) check the balance (`$100`) at the exact same moment. Both decide to deposit `$50`:
1. `Thread A` reads `$100`.
2. `Thread B` reads `$100`.
3. `Thread A` writes `$100 + $50 = $150`.
4. `Thread B` writes `$100 + $50 = $150`.
Result: `$150` instead of `$200`—`$50` vanished! Thread safety means enforcing a **single-file teller rule** (mutex), using an **atomic deposit machine** (`atomic_fetch_add`), or giving each person their **own separate envelope** (thread confinement / immutability).

## 4. How It Works
A single `counter++` in high-level code compiles to three separate machine instructions (**Load -> Modify -> Store**):

```mermaid
sequenceDiagram
    participant T1 as "Thread 1"
    participant Mem as "Shared RAM (counter = 10)"
    participant T2 as "Thread 2"

    T1->>Mem: "1. LOAD R1 = counter (10)"
    T2->>Mem: "2. LOAD R2 = counter (10)"
    Note over T1: "3. ADD R1, 1 -> 11"
    Note over T2: "4. ADD R2, 1 -> 11"
    T1->>Mem: "5. STORE counter = 11"
    T2->>Mem: "6. STORE counter = 11 (Lost update!)"
```

**Four Core Strategies for Thread Safety:**
1. **Immutability:** Never mutate shared data after construction (`const` / `final` objects). Concurrent reads of immutable data are 100% thread-safe with zero locks!
2. **Thread Confinement / TLS:** Don't share mutable data at all—keep it on the thread's local **stack** or in **Thread-Local Storage (TLS)**.
3. **Atomic Operations:** Use hardware atomic instructions (`LOCK XADD`, `CAS` / Compare-And-Swap) for simple counters and flags.
4. **Mutual Exclusion (Locks / Mutexes):** Wrap multi-step **critical sections** (like updating a linked list or `check-then-act`) in a mutex so only one thread executes that section at a time.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Critical Section** | Code segment accessing shared mutable state that must not be executed by more than one thread simultaneously. |
| **Atomicity** | Property where an operation appears indivisible—either completely done or not started, never half-observed. |
| **Visibility & Memory Ordering** | Ensuring writes by Thread A (in its CPU store buffer/L1 cache) become visible to Thread B in the expected order (via memory barriers / `acquire`-`release`). |
| **Reentrancy** | Ability of a function to be interrupted mid-call and safely re-entered before the previous invocation completes. |
| **Check-Then-Act Race** | Logic race (`if (!map.contains(k)) map.put(k, v);`) where even thread-safe individual methods fail when composed without a lock. |
| **`volatile` (C/C++ vs. Java)** | In C/C++, `volatile` only prevents compiler caching (for MMIO/signals) and is **NOT** thread-safe; in Java/C#, `volatile` provides atomic read/write + happens-before visibility. |

## 6. Worked Example / Numerical
**Scenario — Lost Updates in Unsynchronized `counter++`:**
Two threads each increment a shared `int counter = 0` `1,000,000` times without synchronization:
- **Expected result:** `2,000,000`.
- **Minimum theoretical result:** `2`! (How? Thread 1 reads `0`, pauses; Thread 2 does `999,999` increments, pauses before its last; Thread 1 writes `1`; Thread 2 reads `1`, Thread 1 finishes all remaining increments, then Thread 2 writes `2`!)
- **Typical observed result on multi-core:** Anywhere from `~1,050,000` to `1,400,000`, varying non-deterministically on every run.
- **Fix:** Using `std::atomic<int>` (`LOCK XADD` on x86) or a `mutex` guarantees **`2,000,000`** on every run.

## 7. Advantages, Disadvantages & Trade-Offs
- **Immutability / Confinement:** Zero lock overhead, zero deadlocks, scales linearly; *trade-off:* higher allocation/copying if data changes frequently.
- **Atomics:** Fast, lock-free for single variables; *trade-off:* cannot protect multi-variable invariants easily (e.g., transferring money between two accounts) and suffers cache-line bouncing under heavy write contention.
- **Mutexes:** Simple to reason about for arbitrary multi-step invariants; *trade-off:* blocking overhead, risk of **deadlock** (lock ordering) and **contention** (serializing threads).

## 8. Comparison Table
| Property | Thread-Safe | Reentrant | Immutable |
| :--- | :--- | :--- | :--- |
| **Safe across multiple threads?** | **Yes** | Not necessarily (unless no shared globals) | **Yes** |
| **Safe if interrupted by signal on same thread?** | Not necessarily (mutex would self-deadlock!) | **Yes** | **Yes** |
| **Uses locks/atomics?** | Often yes (for mutable state) | No (uses only local stack/args) | No |
| **Example** | `strtok_r`? (Reentrant & thread-safe if separate buffers); Mutex-guarded queue | `memcpy`, pure math `sin(x)` | `String` in Java, frozen config struct |

## 9. Real-World Usage
- **Classic Non-Thread-Safe vs. Thread-Safe C Functions:** `strtok()` (uses hidden static buffer -> unsafe) vs. `strtok_r()` (caller passes state pointer -> reentrant & thread-safe); `localtime()` vs. `localtime_r()`.
- **Concurrent Collections:** Java's `ConcurrentHashMap` (uses bucket-level CAS + fine-grained locking instead of a single global lock) and Go's `sync.Mutex` / channels.
- **Sanitizers:** Developers detect data races in CI using **ThreadSanitizer (`-fsanitize=thread`)** in C/C++/Rust or `go test -race` in Go.

## 10. Common Misconceptions
1. **"In C/C++, declaring a variable `volatile` makes it thread-safe."** — **False!** `volatile` in C/C++ only tells the compiler not to optimize away loads/stores (for hardware MMIO registers); it provides **no atomicity** (`counter++` is still Load-Modify-Store) and **no CPU memory barriers**. Use `std::atomic`!
2. **"If every method on a class is `synchronized`/locked, composing two calls is thread-safe."** — **False!** `if (!list.contains(x)) list.add(x);` has a **check-then-act race** between `contains()` and `add()` unless both are wrapped in a single outer lock (or an atomic `putIfAbsent`).
3. **"Thread-safe and Reentrant mean the same thing."** — **False!** A function using a `static mutex` is **thread-safe**, *but NOT reentrant*: if a signal handler interrupts the thread while it holds that mutex and calls the same function again, it **self-deadlocks**!

## 11. Quick Revision
- **Data Race:** Concurrent access to same memory, >= 1 write, no synchronization -> Undefined Behavior.
- **4 Thread-Safety Pillars:** Immutability, Thread Confinement (stack/TLS), Atomics, Mutual Exclusion (mutexes).
- **Check-Then-Act:** Composing two individually thread-safe calls is *not* automatically atomic.
- **C/C++ `volatile` != thread-safe** (use `std::atomic` or mutexes).
- **Thread-Safe != Reentrant:** Mutex-protected functions are thread-safe but *not* signal-reentrant.
- **1-Minute Spoken Interview Answer:** "Thread safety means code behaves correctly when executed concurrently by multiple threads without external locking. Unsynchronized shared writes cause data races—for example, `counter++` compiles to separate load, add, and store instructions, causing lost updates when interleaved. We achieve thread safety through four main techniques: immutability (never mutating shared data), thread confinement (keeping state on the stack or in Thread-Local Storage), hardware atomics for single variables, and mutexes for multi-step critical sections. Two classic pitfalls are thinking C++ `volatile` is thread-safe—it isn't, you need `std::atomic`—and check-then-act bugs where two individually thread-safe methods aren't atomic when combined."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is `counter++` not thread-safe, even on a single-core CPU?</summary>

- **Concise Answer (2–5 sentences):** `counter++` is a read-modify-write sequence compiling to three separate CPU instructions: `LOAD` from memory into a register, `ADD 1` in the register, and `STORE` back to memory. Even on a single-core CPU, the OS timer can preempt Thread 1 right after `LOAD`, let Thread 2 execute `counter++`, and then resume Thread 1—overwriting Thread 2's update.
- **Go Deeper:** On x86, even a single `ADD [mem], 1` instruction is *not* atomic across multiple cores unless prefixed with `LOCK` (`LOCK XADD`).
- **Likely Follow-Up:** How do you make `counter++` thread-safe without a mutex? *Answer:* Use an atomic increment (`std::atomic<int>::fetch_add(1)` / `AtomicInteger.incrementAndGet()`).
- **Common Trap:** Saying "it's safe on a single-core CPU" (preemptive context switches still interleave the 3 instructions!).
</details>

<details>
<summary>2. [Basic] What is the difference between a Race Condition and a Data Race?</summary>

- **Concise Answer (2–5 sentences):** A **data race** occurs when two threads access the *same memory location* concurrently without synchronization and at least one is a write (undefined behavior in C/C++). A **race condition** is a broader semantic bug where correctness depends on timing—you can have a race condition *with zero data races* (e.g., two threads calling a mutex-protected `check()` then `act()` separately).
- **Go Deeper:** In Java/C++, `AtomicInteger` eliminates *data races* on the counter, but `if (count.get() == 0) count.incrementAndGet();` is still a *race condition* (check-then-act).
- **Likely Follow-Up:** Can you have a data race that isn't a bug? *Answer:* No—in C/C++/Rust, any data race is formal Undefined Behavior (the compiler may legally miscompile it).
- **Common Trap:** Treating the two terms as 100% identical.
</details>

<details>
<summary>3. [Basic] Name four ways to make shared data thread-safe.</summary>

- **Concise Answer (2–5 sentences):** (1) **Immutability:** make shared objects read-only after creation. (2) **Thread Confinement:** keep mutable state private on each thread's stack or in TLS. (3) **Atomics:** use hardware atomic operations (`CAS`, `fetch_add`) for single-word state. (4) **Mutual Exclusion:** protect critical sections with mutexes or read-write locks.
- **Go Deeper:** A fifth architectural pattern is **Message Passing** ("share memory by communicating"—channels/actors), where ownership of mutable data is transferred to one thread at a time.
- **Likely Follow-Up:** Which of the four has the highest scalability across 64 cores? *Answer:* Immutability and Thread Confinement (zero contention, zero cache-line bouncing).
- **Common Trap:** Answering "just put a global mutex around everything" (kills concurrency and risks deadlocks).
</details>

<details>
<summary>4. [Intermediate] What is the difference between Thread-Safe and Reentrant?</summary>

- **Concise Answer (2–5 sentences):** A **thread-safe** function works correctly when called by multiple threads simultaneously (often using a mutex). A **reentrant** function can be interrupted mid-execution (e.g., by a signal handler or recursion) and safely called again *on the same thread* before the first call finishes—requiring it to use no shared/static mutable state or non-recursive locks.
- **Go Deeper:** A function using a `static pthread_mutex_t` is thread-safe, *not* reentrant (if a signal interrupts while the lock is held and calls the function again, it deadlocks). Conversely, a function writing only to a caller-provided struct pointer is reentrant, and thread-safe as long as threads pass separate structs.
- **Likely Follow-Up:** Give an example of a non-reentrant vs. reentrant C library function. *Answer:* `strtok()` (non-reentrant, uses static pointer) vs. `strtok_r()` (reentrant).
- **Common Trap:** Saying "if a function is thread-safe, it's automatically safe inside a signal handler."
</details>

<details>
<summary>5. [Intermediate] Why is `volatile` in C/C++ NOT sufficient for thread safety?</summary>

- **Concise Answer (2–5 sentences):** In C and C++, `volatile` only tells the compiler not to cache the variable in a register or optimize away reads/writes (designed for hardware MMIO registers). It does **not** make read-modify-write operations atomic, and it does **not** emit CPU memory barriers (`acquire`/`release`), so out-of-order CPU execution can still reorder normal memory writes around a `volatile` flag.
- **Go Deeper:** In Java and C#, `volatile` *does* have stronger memory-model guarantees (atomicity for 32/64-bit refs + happens-before ordering), which is why people confuse them across languages!
- **Likely Follow-Up:** What should you use in C/C++ instead? *Answer:* `std::atomic<T>` (with appropriate memory ordering, default `seq_cst`).
- **Common Trap:** Applying Java's `volatile` semantics to C/C++.
</details>

<details>
<summary>6. [Intermediate] Explain the "Check-Then-Act" race condition with an example.</summary>

- **Concise Answer (2–5 sentences):** A check-then-act race occurs when a thread checks a condition on a shared object and then acts on that result, assuming the state didn't change in between. For example, in `if (!cache.containsKey(k)) { cache.put(k, compute(k)); }`, even if `cache` is a thread-safe `ConcurrentHashMap`, two threads can both see `containsKey == false` and overwrite each other's work.
- **Go Deeper:** Fixing it requires an atomic compound operation like `computeIfAbsent()` or holding a mutex across *both* the check and the act.
- **Likely Follow-Up:** Why isn't Double-Checked Locking safe without `volatile` / `atomic`? *Answer:* Without `acquire`/`release` barriers, Thread 2 can see a non-null pointer to a **partially constructed** object before Thread 1's constructor writes become visible!
- **Common Trap:** Assuming thread-safe collections make multi-call sequences atomic.
</details>

<details>
<summary>7. [Advanced] Why can't a CPU core's L1 cache or Store Buffer break single-threaded code, yet break multi-threaded code without memory barriers?</summary>

- **Concise Answer (2–5 sentences):** A single CPU core preserves the *as-if-serial* illusion for itself (store-to-load forwarding reads its own store buffer). However, across multiple cores, Core 0's writes sit in its private **store buffer** and Core 1 may reorder reads speculatively—so Core 1 can observe writes in a different order than Core 0 issued them unless **memory barriers** (`acquire`/`release` or `seq_cst`) flush/order visibility.
- **Go Deeper:** Even on x86-64 (Total Store Order, relatively strong), Store-Load reordering can occur (e.g., Dekker's algorithm fails without `MFENCE`); on ARM/RISC-V (weakly ordered), almost any reordering is legal without barriers.
- **Likely Follow-Up:** What does `std::memory_order_acquire` / `release` guarantee? *Answer:* A `release` store ensures all prior writes by Thread A become visible to Thread B once Thread B performs a matching `acquire` load that sees the stored value.
- **Common Trap:** Assuming all CPUs execute memory reads/writes globally in exact source-code order.
</details>

<details>
<summary>8. [Advanced] How does ThreadSanitizer (TSan) detect data races at runtime?</summary>

- **Concise Answer (2–5 sentences):** ThreadSanitizer instruments every memory read, write, and synchronization call at compile time, maintaining **shadow memory** that records the last few thread accesses (thread ID, vector clock timestamp, read/write, size) for every 8-byte word. If two threads access the same word without a happens-before edge (from mutexes, atomics, or thread join) and at least one is a write, TSan reports a data race.
- **Go Deeper:** TSan typically adds ~5–15x CPU slowdown and ~5–10x memory overhead, making it ideal for CI test suites rather than production.
- **Likely Follow-Up:** Can TSan find *all* possible data races in a codebase? *Answer:* Only races along code paths actually executed during the test run (dynamic analysis).
- **Common Trap:** Thinking TSan is a static linter—it is a dynamic runtime instrumentation tool.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Is the following pseudocode thread-safe if `map` is a thread-safe hash map? Explain why or why not.
   ```pseudo
   if map.get("visits") == null:
       map.put("visits", 1)
   else:
       map.put("visits", map.get("visits") + 1)
   ```
   - **Solution:** **No.** It has two races: (1) check-then-act on `null` (two threads can both insert `1`), and (2) read-modify-write on `get() + 1` (lost updates). Fix: use an atomic `map.merge("visits", 1, sum)` or guard the block with a mutex.
2. **Problem:** Classify each as **Thread-Safe**, **Reentrant**, **Both**, or **Neither**:
   (a) `int add(int a, int b) { return a + b; }`
   (b) `void log(msg) { static mutex m; lock(m); write_buf(msg); unlock(m); }`
   (c) `int next_id() { static int id = 0; return ++id; }`
   - **Solution:** (a) **Both** (pure, stack-only). (b) **Thread-Safe only** (NOT reentrant—a signal handler calling `log()` while `m` is held self-deadlocks). (c) **Neither** (unsynchronized static mutable state).

## 14. Further Reading
- [OSTEP — Concurrency: Locks & Condition Variables](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks.pdf)
- [C++ Reference — `std::atomic` & Memory Ordering](https://en.cppreference.com/w/cpp/atomic/atomic)
- [LLVM ThreadSanitizer Documentation](https://clang.llvm.org/docs/ThreadSanitizer.html)

---
**Navigation:** [Previous: Multi-Core & Hyper-Threading (SMT)](./03-multicore-and-hyper-threading.md) | [Module Index](./README.md) | Next: —
