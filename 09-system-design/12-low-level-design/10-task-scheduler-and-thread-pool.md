# Task Scheduler & Thread Pool (Low-Level Design)

> Object-oriented design of an in-memory delayed/recurring task scheduler backed by a bounded thread pool, focusing on priority-queue ordering, condition-variable wakeups, graceful shutdown, and backpressure under 10x/100x task bursts.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces & core algorithms) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements (Functional & Non-Functional)](#1-requirements-functional--non-functional)
2. [Class Diagram (Mermaid)](#2-class-diagram-mermaid)
3. [Interfaces & Relationships (Java Sketches)](#3-interfaces--relationships-java-sketches)
4. [Design Patterns Used & Why](#4-design-patterns-used--why)
5. [Key Flows (Sequence Diagram)](#5-key-flows-sequence-diagram)
6. [Core Algorithms (Pseudocode / Java)](#6-core-algorithms-pseudocode--java)
7. [Extension Points](#7-extension-points)
8. [Concurrency & Thread-Safety Considerations](#8-concurrency--thread-safety-considerations)
9. [Test Cases](#9-test-cases)
10. [Interview Follow-Ups](#10-interview-follow-ups)

---

## 1. Requirements (Functional & Non-Functional)

### Functional Requirements
1. **Immediate Execution:** Submit a `Runnable` or `Callable<T>` for asynchronous execution and receive a `ScheduledTaskFuture<T>`.
2. **Delayed Execution:** Schedule a one-shot task to run after a specified `Duration` delay.
3. **Recurring Execution:**
   - **Fixed-Rate:** Execute every `period` starting at `initialDelay` (schedules next run at `scheduledTime + period`, regardless of execution duration).
   - **Fixed-Delay:** Execute with `delay` *between* the completion of one run and the start of the next.
4. **Cancellation:** Cancel a pending task before it starts (or interrupt if running and `mayInterruptIfRunning == true`).
5. **Lifecycle Management:** Support `shutdown()` (finish queued/active tasks, reject new ones) and `shutdownNow()` (interrupt workers, drain unstarted tasks).

### Non-Functional Requirements
- **Low Scheduling Jitter:** Dispatcher wakes up precisely when the earliest task's `nextRunAtNanos` arrives (`Condition.awaitNanos`) rather than busy-spinning or coarse polling.
- **Bounded Resources & Backpressure:** Separate bounded task queue capacity from worker pool size; apply a pluggable `RejectionPolicy` when saturated.
- **10x / 100x Load & Spike Behavior:**
  - Under a **10x burst** (e.g., 50k tasks/sec), the bounded queue absorbs short spikes; workers drain via `BlockingQueue` without OOM.
  - Under a **100x burst** (e.g., thundering herd of 500k tasks/sec from a retry storm), `CallerRunsPolicy` or `AbortPolicy` applies immediate backpressure to producers, preventing unbounded heap growth and GC pauses.
  - **Coordinated Omission / Fixed-Rate Catch-Up Guard:** If a worker stalls under 100x load, cap catch-up bursts or use `FixedDelay` so stalled tasks do not flood the pool upon recovery.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class TaskScheduler {
        <<interface>>
        +submit(task) ScheduledTaskFuture
        +schedule(task, delay) ScheduledTaskFuture
        +scheduleAtFixedRate(task, init, period) ScheduledTaskFuture
        +shutdown() void
    }
    class ScheduledThreadPool {
        -PriorityQueue~ScheduledTask~ delayQueue
        -BlockingQueue~Runnable~ workQueue
        -List~WorkerThread~ workers
        -RejectionPolicy rejectionPolicy
        -ReentrantLock lock
        -Condition available
        +dispatchLoop() void
    }
    class ScheduledTask~T~ {
        -UUID id
        -Callable~T~ callable
        -long nextRunNanos
        -SchedulePolicy schedulePolicy
        -TaskState state
        +compareTo(other) int
        +cancel(interrupt) boolean
    }
    class SchedulePolicy {
        <<interface>>
        +nextRunNanos(scheduledNanos, completedNanos) OptionalLong
    }
    class RejectionPolicy {
        <<interface>>
        +reject(task, pool) void
    }
    class WorkerThread {
        -BlockingQueue~Runnable~ workQueue
        -volatile boolean running
        +run() void
    }

    TaskScheduler <|.. ScheduledThreadPool
    ScheduledThreadPool o-- ScheduledTask : orders in min-heap
    ScheduledThreadPool *-- WorkerThread : manages
    ScheduledThreadPool --> RejectionPolicy : delegates overflow
    ScheduledTask *-- SchedulePolicy : computes next run
```

**Legend:** `ScheduledThreadPool` separates *time-ordering* (`delayQueue` min-heap + single dispatcher) from *execution* (`workQueue` + `WorkerThread` pool) so slow tasks never block timer wakeups.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum TaskState { PENDING, RUNNING, COMPLETED, CANCELLED, FAILED }

public interface ScheduledTaskFuture<T> {
    boolean cancel(boolean mayInterruptIfRunning);
    boolean isCancelled();
    boolean isDone();
    T get() throws InterruptedException, ExecutionException;
}

public interface SchedulePolicy {
    // Returns empty OptionalLong for one-shot tasks
    OptionalLong nextRunNanos(long lastScheduledNanos, long completedNanos);
}

public interface RejectionPolicy {
    void reject(Runnable task, ScheduledThreadPool pool);
}

public interface TaskScheduler {
    <T> ScheduledTaskFuture<T> submit(Callable<T> task);
    <T> ScheduledTaskFuture<T> schedule(Callable<T> task, Duration delay);
    ScheduledTaskFuture<?> scheduleAtFixedRate(Runnable task, Duration initialDelay, Duration period);
    ScheduledTaskFuture<?> scheduleWithFixedDelay(Runnable task, Duration initialDelay, Duration delay);
    void shutdown();
    List<Runnable> shutdownNow();
}
```

---

## 4. Design Patterns Used & Why

See [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) for pattern fundamentals.

| Pattern | Where Applied | Why |
| :--- | :--- | :--- |
| **Command** | `ScheduledTask` wrapping `Callable<T>` / `Runnable` | Encapsulates execution, state transitions, and cancellation metadata in a queueable object. |
| **Strategy** | `SchedulePolicy` (OneShot, FixedRate, FixedDelay) & `RejectionPolicy` (Abort, CallerRuns, DiscardOldest) | Decouples recurrence math and overload shedding from the core pool loop (Open/Closed Principle). |
| **Producer-Consumer** | Dispatcher -> `workQueue` -> `WorkerThread` | Decouples timer precision from worker execution latency. |
| **Future / Proxy** | `ScheduledTaskFuture<T>` | Exposes safe cancellation and result retrieval without leaking internal pool locks. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    participant C as Client
    participant P as ScheduledThreadPool
    participant D as DispatcherThread
    participant Q as WorkQueue
    participant W as WorkerThread

    C->>P: schedule(task, delay)
    P->>P: lock; push to delayQueue
    alt new task is earliest
        P->>D: available.signal()
    end
    D->>D: peek delayQueue; awaitNanos(remaining)
    D->>Q: workQueue.offer(task)
    alt workQueue full
        D->>P: rejectionPolicy.reject(task, pool)
    else accepted
        W->>Q: take()
        W->>W: execute task; update state
        opt recurring policy
            W->>P: reschedule(nextRunNanos)
        end
    end
```

**Legend:** Only the `DispatcherThread` waits on `delayQueue`; `WorkerThread`s block on `workQueue.take()`, preventing head-of-line blocking between timer management and task execution.

---

## 6. Core Algorithms (Pseudocode / Java)

### Dispatcher Loop (Avoiding Busy-Wait & Missed Wakeups)

```java
void dispatchLoop() {
    lock.lock();
    try {
        while (!isShutdown || !delayQueue.isEmpty()) {
            ScheduledTask<?> head = delayQueue.peek();
            if (head == null) {
                available.await(); // Wait until a task is scheduled or shutdown
                continue;
            }
            long delayNanos = head.nextRunNanos() - System.nanoTime();
            if (delayNanos <= 0) {
                ScheduledTask<?> due = delayQueue.poll();
                if (due != null && !due.isCancelled()) {
                    enqueueToWorkers(due); // Uses workQueue.offer + RejectionPolicy
                }
            } else {
                // Releases lock atomically; wakes early if an earlier task arrives
                available.awaitNanos(delayNanos);
            }
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    } finally {
        lock.unlock();
    }
}
```

### Fixed-Rate vs. Fixed-Delay Rescheduling
- **Fixed-Rate:** `nextRun = lastScheduledNanos + periodNanos`. If `nextRun < now`, optionally clamp to `now` (skipping missed ticks) to prevent a thundering-herd catch-up storm after a GC pause.
- **Fixed-Delay:** `nextRun = completedNanos + delayNanos`, computed *only after* `callable.call()` finishes inside the worker, guaranteeing no overlapping executions of the same recurring task.

---

## 7. Extension Points

1. **Hierarchical Timing Wheels:** Replace `PriorityQueue` (`O(log N)` insert/poll) with a hashed timing wheel (`O(1)` amortized) when managing >100k concurrent timers.
2. **Thread-Pool Sizing & Dynamic Resize:** Expose `setCorePoolSize(int)` / `setMaxPoolSize(int)` using `AtomicInteger` watermarks so workers exit cleanly when scaled down.
3. **Observability Hooks:** `beforeExecute(Thread, Runnable)` and `afterExecute(Runnable, Throwable)` for latency histograms and dead-letter logging.
4. **Priority Lanes:** Replace FIFO `workQueue` with a `PriorityBlockingQueue` or multi-lane weighted queue so critical health-check tasks bypass bulk batch jobs during a 10x spike.

---

## 8. Concurrency & Thread-Safety Considerations

- **Monotonic Clock:** Always use `System.nanoTime()` for delays and `PriorityQueue` ordering—never `System.currentTimeMillis()`, which jumps backward on NTP adjustments or leap seconds.
- **Lock Ordering Invariant:** `ScheduledThreadPool.lock` guards `delayQueue` only. Never acquire `ScheduledTask` intrinsic locks while holding `pool.lock`, and never call `workQueue.put()` (blocking) while holding `pool.lock`—use non-blocking `workQueue.offer()` or release `pool.lock` first to prevent deadlock.
- **CAS State Machine on `ScheduledTask`:** Transition `PENDING -> RUNNING -> COMPLETED` and `PENDING -> CANCELLED` via `AtomicReference<TaskState>.compareAndSet(...)` so a cancelled task never executes even if already dequeued.
- **100x Spike & Contention Mitigation:**
  - If `delayQueue` lock contention becomes a bottleneck at >100k submissions/sec, shard into `K` independent `ScheduledThreadPool` stripes (`hash(taskId) % K`) or use a lock-free `ConcurrentSkipListMap` / timing wheel.
  - Bounded `workQueue` + `AbortPolicy` (or `CallerRunsPolicy`) ensures memory stays `O(capacity)` during retry storms.

---

## 9. Test Cases

| Category | Test Case | Expected Outcome |
| :--- | :--- | :--- |
| **Ordering** | Schedule 3 tasks with delays `300ms`, `50ms`, `150ms` | Execute in order `50ms -> 150ms -> 300ms`. |
| **Early Wakeup** | Schedule `10s` task, then immediately schedule `20ms` task | `20ms` task fires at ~20ms without waiting 10s. |
| **Fixed-Delay** | Task takes `100ms`, fixed delay `50ms` | Next execution starts `>= 150ms` after previous start. |
| **Cancellation** | Cancel `PENDING` task before due time | `isCancelled() == true`; task body never runs. |
| **Backpressure** | Pool size 2, queue capacity 2, submit 10 slow tasks with `AbortPolicy` | First 4 accepted; remaining 6 throw `RejectedExecutionException`. |
| **Graceful Shutdown** | Submit 5 tasks, call `shutdown()`, then submit 6th | First 5 complete; 6th rejected; workers terminate. |

---

## 10. Interview Follow-Ups

<details>
<summary>1. Why use a single Dispatcher thread + Worker pool instead of workers polling the PriorityQueue directly?</summary>

If workers poll `delayQueue` directly, a worker could block waiting for a future task while `workQueue` has immediate work, or all workers wake up simultaneously on `signalAll()` (thundering herd). Separating a lightweight `DispatcherThread` (which never executes user code) from `WorkerThread`s keeps timer wakeups `O(1)` and prevents slow user tasks from delaying other timers.
</details>

<details>
<summary>2. What happens if `scheduleAtFixedRate` task throws an uncaught exception?</summary>

If unhandled, it would kill the `WorkerThread` or silently keep rescheduling a broken job. Standard Java `ScheduledThreadPoolExecutor` suppresses subsequent executions of that recurring task and stores the exception in the `Future` so `future.get()` surfaces it. Always log or wrap with an `UncaughtExceptionHandler` / metric counter.
</details>

<details>
<summary>3. How do you scale from 10k timers to 10M timers in memory?</summary>

A binary heap (`PriorityQueue`) has `O(log N)` insert/delete and high pointer-chasing overhead. At millions of timers (e.g., per-connection idle timeouts), switch to a **Hierarchical Timing Wheel** (like Kafka's `TimingWheel` or Netty's `HashedWheelTimer`), which achieves `O(1)` amortized insert/cancel and batches expirations per tick bucket.
</details>

<details>
<summary>4. How does the pool behave under a 100x retry storm from upstream callers?</summary>

With an unbounded queue, heap exhausts (`OutOfMemoryError`) and GC freezes the process. With a bounded `workQueue` + `AbortPolicy` (fail fast) or `CallerRunsPolicy` (natural TCP/caller backpressure), saturation is bounded. Pair with a circuit breaker and jittered exponential backoff on callers.
</details>

<details>
<summary>5. How do you handle `cancel()` on a recurring task that is currently executing?</summary>

`AtomicReference.compareAndSet(RUNNING, CANCELLED)` (or a `volatile boolean cancelled` flag) prevents the worker from rescheduling the next iteration in its `finally` block. If `mayInterruptIfRunning == true`, the worker thread reference stored during `RUNNING` is interrupted via `Thread.interrupt()`.
</details>

---

**Navigation:** [Prev: Pub-Sub Message Broker](./09-pub-sub-message-broker-in-memory.md) | [Module Index](./README.md) | [Next: Logger & Log Appender Framework](./11-logger-and-log-appender-framework.md)
