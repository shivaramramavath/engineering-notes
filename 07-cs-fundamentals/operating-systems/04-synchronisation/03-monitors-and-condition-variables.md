# Monitors and Condition Variables

> **Summary:** A monitor is a high-level synchronization construct encapsulating shared data, procedures, and a single implicit mutex with one or more condition variables (`wait`, `signal`/`notify`, `broadcast`/`notifyAll`) so threads can safely wait for arbitrary state predicates without busy-waiting.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Mutex, Spinlock & Semaphore](./02-mutex-spinlock-semaphore.md) |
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
- **Monitor:** A language- or library-level synchronization abstraction (proposed by Brinch Hansen & C.A.R. Hoare) that bundles **shared state**, **methods**, and **mutual exclusion** into one unit: only one thread can be active inside the monitor at any time.
- **Condition Variable (CV):** A wait queue associated with a mutex inside a monitor, exposing three operations:
  - `wait(cv, mutex)`: **atomically** releases `mutex` and puts the calling thread to sleep on `cv`; upon waking, **re-acquires** `mutex` before returning.
  - `signal(cv)` / `notify_one()`: wakes **one** thread waiting on `cv` (if any).
  - `broadcast(cv)` / `notify_all()`: wakes **all** threads waiting on `cv`.

## 2. Why It Exists
Raw semaphores are notoriously error-prone: swapping two `wait()` calls causes deadlock, forgetting a `signal()` hangs threads, and mutual exclusion isn't lexically tied to the protected data. Worse, a thread holding a mutex often discovers a logical condition isn't met yet (e.g., `queue.isEmpty()`). It cannot sleep while holding the mutex (deadlock!) and cannot spin (wastes CPU). **Condition variables** solve this by atomically releasing the mutex and sleeping until another thread changes the state and signals.

## 3. Intuition & Analogy
Imagine a bakery kitchen with a single-person entry rule (the **mutex**):
- A baker enters, sees there's no flour (`!has_flour`), and wants to wait. If they stay inside the kitchen waiting, the delivery driver can never enter to drop off flour (deadlock!).
- So the baker steps outside onto the **waiting bench** (the **condition variable** `cv`) and simultaneously unlocks the kitchen door (`wait(cv, mutex)`).
- When the delivery driver enters, drops off flour, and rings the bell (`signal(cv)`), the baker wakes up, waits for the driver to unlock the door, re-enters the kitchen, and **checks the shelf again** (`while (!has_flour)`) in case another baker grabbed the flour first!

## 4. How It Works

```mermaid
sequenceDiagram
    participant C as Consumer Thread
    participant M as Mutex (Lock)
    participant CV as Condition Variable (not_empty)
    participant P as Producer Thread

    C->>M: lock()
    C->>C: while (count == 0) -> true!
    C->>CV: wait(not_empty, M) [atomically unlocks M & sleeps]
    P->>M: lock()
    P->>P: buffer.push(item); count++
    P->>CV: signal(not_empty) [wakes C]
    P->>M: unlock()
    CV-->>C: wakes up & re-acquires M
    C->>C: re-checks while (count == 0) -> false!
    C->>C: buffer.pop()
    C->>M: unlock()
```

### Always Use `while`, Never `if`! (Mesa Semantics)
```pseudo
lock(mutex);
while (!condition_is_true()) {   // MUST be a 'while' loop, NOT 'if'!
    wait(cv, mutex);
}
// Safely act knowing condition_is_true() holds AND mutex is held
unlock(mutex);
```
Why `while`? Under **Mesa semantics** (used by POSIX, C++, Java, Go, Python, Rust):
1. **Intervening thread:** Between `signal(cv)` and the woken thread re-acquiring `mutex`, a *third* thread might sneak in, acquire `mutex`, and consume the condition!
2. **Spurious wakeups:** OS kernels (e.g., Linux `futex`/signals) are allowed to wake a waiting thread without an explicit `signal()`.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Monitor** | Encapsulation of shared state, mutual exclusion, and condition variables. |
| **Condition Variable** | Stateless wait-queue mechanism (`wait`, `signal`, `broadcast`) always paired with a mutex. |
| **Mesa Semantics** | `signal()` moves a waiter to the ready queue without immediately handing off the mutex; requires `while` re-check. |
| **Hoare Semantics** | Theoretical model where `signal()` immediately transfers both CPU and lock to the woken waiter (allows `if`, rare in practice). |
| **Spurious Wakeup** | A `wait()` call returning even though no thread called `signal()` or `broadcast()`. |
| **Lost Wakeup** | Bug when `signal()` is called *before* the waiter enters `wait()` (since CVs have no memory/counter!). |

## 6. Worked Example / Numerical
**Tracing a Lost Wakeup Bug (Why CVs MUST hold the mutex):**
Suppose someone foolishly unlocks the mutex *before* calling `wait(cv)` (broken pseudo-code):
1. `Consumer` checks `count == 0` (true), calls `unlock(mutex)`.
2. **Preemption!** `Producer` runs: `lock(mutex)`, `count = 1`, `signal(cv)` (nobody is sleeping on `cv` yet, so the signal vanishes into thin air!), `unlock(mutex)`.
3. `Consumer` resumes and calls `sleep_on(cv)`—sleeping **forever** even though `count == 1`!

`wait(cv, mutex)` prevents this by **atomically** releasing `mutex` and adding the thread to `cv`'s wait queue in one indivisible step.

## 7. Advantages, Disadvantages & Trade-Offs
- **Pros:**
  - Much cleaner and safer than raw semaphores for complex state predicates (e.g., `count == 0 || paused`).
  - Zero busy-waiting.
  - `broadcast()` cleanly wakes multiple waiters when a state change affects all of them (e.g., cache invalidated, shutdown flag).
- **Cons:**
  - Easy to hit **lost wakeups** if signaling without holding the mutex or modifying state outside the lock.
  - Calling `broadcast()` with many waiters causes a **thundering herd** where all threads wake up only to see 1 thread win and the rest go back to sleep.

## 8. Comparison Table
| Feature | Condition Variable (Monitor) | Semaphore |
| :--- | :--- | :--- |
| **Has Internal State/Counter?** | **No** (stateless; signals are lost if nobody is waiting) | **Yes** (integer counter `S` remembers past `signal()`s) |
| **Requires External Mutex?** | **Yes** (always paired with a mutex) | No (standalone) |
| **Predicate Support** | Arbitrary boolean expressions (`while (!pred)`) | Only integer permit count (`S > 0`) |
| **Wake All Waiters?** | `broadcast()` / `notify_all()` | Not natively (must loop `signal()` $N$ times) |
| **Typical Examples** | `pthread_cond_t`, `std::condition_variable`, Java `wait/notify` | `sem_t`, `std::counting_semaphore` |

## 9. Real-World Usage
- **Java `synchronized` + `wait()` / `notifyAll()`:** Every Java object has an intrinsic monitor lock and a single condition queue (`ReentrantLock.newCondition()` provides multiple CVs).
- **C++ / POSIX:** `std::condition_variable` + `std::unique_lock<std::mutex>`, and `pthread_cond_wait(&cv, &mtx)`.
- **Go:** `sync.Cond` (`Wait()`, `Signal()`, `Broadcast()`), though channels are often preferred idiomatically.
- **Python:** `threading.Condition` (wraps a `Lock` or `RLock`).

## 10. Common Misconceptions
1. **"Condition variables store a boolean or counter like semaphores."** — False! A condition variable is **stateless**. If you call `signal()` when no thread is waiting, that signal is simply discarded.
2. **"Using `if (!ready) wait(cv, mtx);` is fine as long as I only have one consumer."** — False! **Spurious wakeups** in POSIX/Linux/Java can still wake that single consumer when `ready` is false! Always use `while`.
3. **"You must release the mutex before calling `signal(cv)`."** — Not required for correctness (both before and after `unlock` are valid, though signaling *under* the lock avoids subtle races on the condition variable's lifetime; unlocking *before* signaling can avoid a "hurry up and wait" context switch in some kernels, known as wait morphing in others).

## 11. Quick Revision
- A **Monitor** = shared data + methods + mutex + condition variable(s).
- `wait(cv, mutex)` **atomically** unlocks `mutex` and sleeps; on wakeup, it **re-acquires** `mutex` before returning.
- Always guard `wait()` with a **`while` loop** (Mesa semantics + spurious wakeups), never an `if`.
- Condition variables are **stateless** (unlike semaphores); missed signals are lost unless state is checked under the mutex.
- **1-Minute Spoken Interview Answer:** "A monitor is a high-level synchronization construct that combines shared data, mutual exclusion, and one or more condition variables. A condition variable lets a thread wait for a logical state predicate without busy-waiting: calling `wait(cv, mutex)` atomically releases the mutex and puts the thread to sleep, and when another thread changes the state and calls `signal()` or `broadcast()`, the waiter wakes up and re-acquires the mutex. Because modern systems use Mesa semantics—meaning another thread can run before the waiter re-acquires the lock, and OSes allow spurious wakeups—we must always wrap `wait()` in a `while` loop re-checking the condition, never an `if`."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why must `wait(cv, mutex)` be called inside a `while` loop instead of an `if` statement?</summary>

- **Concise Answer (2–5 sentences):** Two reasons: first, under **Mesa semantics**, another thread can acquire the mutex and invalidate the condition between `signal()` and the woken thread re-acquiring the mutex; second, OSes permit **spurious wakeups** where `wait()` returns without any `signal()`. A `while` loop re-checks the predicate safely every time.
- **Go Deeper:** Even with a single producer and single consumer, spurious wakeups can still occur on POSIX (`pthread_cond_wait`) and Java (`Object.wait`), making `while` mandatory.
- **Likely Follow-Up:** *What is Hoare semantics vs Mesa semantics?* — In Hoare semantics, `signal()` immediately transfers the lock and CPU to the woken thread so `if` works, but it is rarely implemented due to scheduling complexity.
- **Common Trap:** Saying "`if` is fine if there's only one consumer thread."
</details>

<details>
<summary>2. [Basic] Why does `wait(cv, mutex)` take the mutex as an argument?</summary>

- **Concise Answer (2–5 sentences):** Because `wait()` must **atomically** release the mutex and put the thread onto the condition variable's wait queue. If unlocking and sleeping were two separate steps, a producer could acquire the mutex, update the state, and call `signal()` in between—causing a **lost wakeup** where the consumer sleeps forever.
- **Go Deeper:** Additionally, `wait()` needs the mutex reference so it can re-acquire the mutex before returning control to the caller.
- **Likely Follow-Up:** *Does a thread hold the mutex while it is asleep inside `wait()`?* — No! It releases the mutex while sleeping and re-acquires it upon waking.
- **Common Trap:** Thinking the thread keeps holding the mutex while sleeping on the condition variable.
</details>

<details>
<summary>3. [Basic] When do you use `signal()` (`notify_one`) vs `broadcast()` (`notify_all`)?</summary>

- **Concise Answer (2–5 sentences):** Use `signal()` when **any single** waiting thread can make progress (e.g., 1 item added to a homogeneous worker queue). Use `broadcast()` when **multiple** waiters can proceed (e.g., shutdown flag set, or a single-lock monitor where different threads wait for different conditions like `not_empty` vs `not_full` on the same CV).
- **Go Deeper:** Using `signal()` when threads wait for *different* predicates on the *same* CV (like Java's single intrinsic `Object.wait()` monitor) can wake the wrong thread, which goes back to sleep—losing the wakeup (**missed signal**)! That's why Java uses `notifyAll()` or separate `Condition` objects.
- **Likely Follow-Up:** *What is the downside of overusing `broadcast()`?* — A **thundering herd**: all $N$ waiters wake up, contend for the mutex, and $N-1$ go right back to sleep.
- **Common Trap:** Using `notify()` / `signal()` on a single shared condition variable that serves both producers and consumers.
</details>

<details>
<summary>4. [Intermediate] Explain the difference between a Condition Variable and a Semaphore.</summary>

- **Concise Answer (2–5 sentences):** A semaphore has an internal integer counter that remembers `signal()` calls even if no thread is currently waiting, and does not require an external mutex. A condition variable is **stateless**—signals when no thread is waiting are lost—and must always be paired with a mutex protecting an explicit state variable.
- **Go Deeper:** You can implement a semaphore *using* a mutex + condition variable + `int count`, and conversely implement a condition variable *using* semaphores + a mutex (though tricky to get right without lost/stolen wakeups).
- **Likely Follow-Up:** *If `signal()` on a CV is called before `wait()`, what happens?* — Nothing; the signal is lost, which is why the state variable (checked under the mutex) is the source of truth.
- **Common Trap:** Treating a condition variable as if it remembers past `signal()` calls.
</details>

<details>
<summary>5. [Intermediate] Should you call `signal(cv)` while holding the mutex or after unlocking it?</summary>

- **Concise Answer (2–5 sentences):** Both are **correct** as long as the shared state was modified while holding the mutex. Signaling *after* unlocking can avoid a "hurry up and wait" context switch (where the woken thread immediately blocks trying to re-acquire the mutex still held by the signaler), whereas signaling *before* unlocking is required if the CV/object might be destroyed right after unlocking.
- **Go Deeper:** Some pthreads implementations use **wait morphing** (moving the waiter from the CV queue directly to the mutex queue without waking it until `unlock()`), eliminating the extra wakeup overhead even when signaling under the lock.
- **Likely Follow-Up:** *What if you modify the shared state (`count++`) AFTER unlocking the mutex?* — That's a data race and broken! State updates must always happen inside the mutex.
- **Common Trap:** Claiming signaling while holding the mutex causes deadlock.
</details>

<details>
<summary>6. [Intermediate] How do you implement a Semaphore using a Mutex and a Condition Variable?</summary>

- **Concise Answer (2–5 sentences):** Maintain `int count`, a `mutex`, and a `cv`. `wait()` locks `mutex`, loops `while (count == 0) wait(cv, mutex);`, then decrements `count--` and unlocks. `signal()` locks `mutex`, increments `count++`, calls `signal(cv)`, and unlocks.
- **Go Deeper:** Notice how clean this is: the `count` variable supplies the "memory" that the stateless CV lacks!
- **Likely Follow-Up:** *What if you use `if (count == 0)` instead of `while (count == 0)`?* — Spurious wakeups or barging threads could decrement `count` to `-1` illegally.
- **Common Trap:** Forgetting to re-check `count == 0` in a `while` loop.
</details>

<details>
<summary>7. [Advanced] What is "wait morphing" in condition variable implementations?</summary>

- **Concise Answer (2–5 sentences):** When `signal(cv)` is called while the signaling thread still holds `mutex`, waking the waiter immediately would cause it to try locking `mutex` and immediately sleep again. Wait morphing moves the waiting thread's kernel control block directly from `cv`'s wait queue to `mutex`'s wait queue without waking it until `mutex` is unlocked.
- **Go Deeper:** Linux `futex` supports this via `FUTEX_REQUEUE` / `FUTEX_CMP_REQUEUE`, dramatically reducing context switches under `broadcast()`.
- **Likely Follow-Up:** *Does wait morphing change program semantics?* — No, it is a pure performance optimization preserving Mesa semantics.
- **Common Trap:** Assuming `broadcast()` always wakes all threads simultaneously onto CPU cores.
</details>

<details>
<summary>8. [Advanced] Why does Java's `synchronized` block only have one wait-set, and how does `ReentrantLock` improve on it?</summary>

- **Concise Answer (2–5 sentences):** Every Java object has a single intrinsic monitor wait-set (`wait()`/`notify()`), so a bounded buffer using `synchronized` must put both "not empty" consumers and "not full" producers into the same queue, forcing `notifyAll()`. `ReentrantLock.newCondition()` lets you create separate `notFull` and `notEmpty` `Condition` objects so `signal()` wakes only the right type of thread.
- **Go Deeper:** Separate condition queues avoid waking producers when a producer finishes, cutting unnecessary wakeups in half.
- **Likely Follow-Up:** *Can a thread call `await()` on a `Condition` without holding its `ReentrantLock`?* — No, Java throws `IllegalMonitorStateException`.
- **Common Trap:** Calling `notify()` instead of `notifyAll()` on a single-wait-set `synchronized` bounded buffer (can deadlock!).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Write pseudocode for a reusable **Barrier** for $N$ threads using a mutex and a condition variable (each thread calls `barrier_wait()`, and none proceed until all $N$ arrive).

<details>
<summary>Solution</summary>

```pseudo
mutex mtx;
cond cv;
int arrived = 0;
int generation = 0;

void barrier_wait(int N) {
    lock(mtx);
    int my_gen = generation;
    arrived++;
    if (arrived == N) {
        arrived = 0;
        generation++;
        broadcast(cv);
    } else {
        while (my_gen == generation) {
            wait(cv, mtx);
        }
    }
    unlock(mtx);
}
```
*(The `generation` counter prevents a fast thread from looping around and entering the next barrier phase before slow threads exit the `while` loop!)*
</details>

## 14. Further Reading
- [OSTEP — Condition Variables](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-cv.pdf)
- [POSIX `pthread_cond_wait(3)` Man Page](https://man7.org/linux/man-pages/man3/pthread_cond_wait.3p.html)

---
**Navigation:** [Previous: Mutex, Spinlock & Semaphore](./02-mutex-spinlock-semaphore.md) | [Module Index](./README.md) | [Next: Classical Synchronisation Problems](./04-classical-problems.md)
