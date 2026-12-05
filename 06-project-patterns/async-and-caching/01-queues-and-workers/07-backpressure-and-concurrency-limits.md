# Backpressure and Concurrency Limits

> **Intent:** Bound in-flight worker concurrency (`maxInFlight`) and per-vendor/per-tenant semaphores so bursts of jobs or slow external APIs never exhaust memory, DB connection pools, or downstream rate limits.

| Field | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Async & Caching — Queues & Workers |
| **Prerequisites** | Worker Loop, Priority and Fairness |
| **Datastores** | PostgreSQL, Redis, In-Memory Semaphores |
| **Estimated Time** | 25 minutes |
| **Status** | Complete |

## Table of Contents

- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode & JavaScript Implementation](#5-pseudocode--javascript-implementation)
- [6. Sequence Diagram](#6-sequence-diagram)
- [7. Data Model & Constraints Required](#7-data-model--constraints-required)
- [8. Trace Tables (Naive vs Fixed)](#8-trace-tables-naive-vs-fixed)
- [9. Round Trips, Locks & Consistency Level](#9-round-trips-locks--consistency-level)
- [10. Failure Modes & Edge Cases](#10-failure-modes--edge-cases)
- [11. Security & Privacy Notes](#11-security-and-privacy-notes)
- [12. Datastore Variants](#12-datastore-variants)
- [13. Test Checklist](#13-test-checklist)
- [14. When NOT to Use It](#14-when-not-to-use-it)
- [15. Related Patterns](#15-related-patterns)
- [16. Interview Questions](#16-interview-questions)
- [17. Exercises](#17-exercises)
- [18. Summary](#18-summary)
- [19. Further Reading](#19-further-reading)

---

## 1. Problem

In asynchronous Node.js/Go/Java workers, it is tempting to claim jobs as fast as possible and spawn concurrent promises/goroutines (`Promise.all` or fire-and-forget `process(job)` without awaiting). When a downstream API slows down from 50ms to 10s, or 5,000 jobs arrive in a burst:
- **Unbounded in-flight jobs** exhaust worker RAM (OOM crash) and DB connection pools (`max_connections` reached).
- **Downstream overload:** Hammering a third-party vendor with 500 concurrent requests triggers `429 Too Many Requests` and cascading retry storms.
- **Expired leases:** Claiming 1,000 jobs into local memory means many sit waiting behind slow jobs and expire their 30s visibility timeout before even starting!

---

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: pulls batches of 100 and fires them without concurrency bounds
async function naiveBatchWorker(queue, handler) {
  while (true) {
    const jobs = await queue.claimBatch(100); // Claims 100 jobs at once!
    // No semaphore, no per-vendor limit; fires all 100 concurrently
    jobs.forEach((job) => handler.process(job).then(() => queue.ack(job.id)));
  }
}
```

### Why It Fails
1. **Unbounded memory & DB pool exhaustion:** `while (true)` immediately claims another 100 jobs before the previous 100 finish, creating thousands of concurrent promises and exhausting DB connections.
2. **Lease expiration while queued in RAM:** Jobs claimed into local memory sit idle and expire their leases, causing other workers to duplicate them.
3. **Vendor rate-limit collapse:** Sending 500 parallel requests to an external SMTP/webhook API triggers `429`s across every job.

---

## 3. Forces and Constraints

| Force | Tension |
| :--- | :--- |
| **Throughput vs stability** | Higher `maxInFlight` improves I/O utilization, but exceeding DB pool size or vendor limits degrades total throughput. |
| **Pull-based backpressure** | Workers should **only** `claimNext` when a concurrency slot is free—never buffer claimed jobs in local RAM. |
| **Global vs local limits** | An in-process semaphore bounds one worker container; a Redis distributed semaphore bounds concurrency across *all* worker replicas hitting the same external vendor. |

---

## 4. The Pattern

Apply **Pull-Based Backpressure** at two levels:
1. **Worker-level concurrency cap (`maxInFlight = 10`):** A worker only calls `queue.claimNext()` when `activeCount < maxInFlight`. If all 10 slots are busy, it waits for a slot to free—leaving excess jobs safely in the queue instead of RAM.
2. **Per-vendor / per-tenant semaphore:** Acquire a bounded semaphore (local or Redis-backed) before calling slow external APIs; if the vendor is saturated, release or defer without starving other vendors' jobs.

```mermaid
flowchart TD
    Loop["Worker Loop"] --> Check{"inFlight < maxInFlight?"}
    Check -->|No - Backpressure| Wait["Wait for an In-Flight Job to Finish"] --> Loop
    Check -->|Yes| Claim["queue.claimNext()"]
    Claim --> Vendor{"Acquire Vendor Semaphore<br/>(e.g., max 5 concurrent Stripe calls)"}
    Vendor -->|Acquired| Run["Execute Job + Release Semaphore"] --> Loop
    Vendor -->|Saturated| Defer["NACK / Re-queue with Short Jitter"] --> Loop
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION boundedWorkerPool(queue, handler, maxInFlight = 10, shutdownSignal):
    semaphore = NEW Semaphore(maxInFlight)
    inFlightTasks = NEW Set()

    WHILE NOT shutdownSignal.isTriggered():
        CALL semaphore.acquire()
        IF shutdownSignal.isTriggered():
            semaphore.release()
            BREAK

        job = CALL queue.claimNext()
        IF job IS NULL:
            semaphore.release()
            SLEEP(200ms)
            CONTINUE

        task = SPAWN ASYNC:
            TRY
                CALL handler.process(job)
                CALL queue.ack(job.id, job.leaseToken)
            CATCH err
                CALL queue.nackWithBackoff(job.id, job.leaseToken, err)
            FINALLY
                semaphore.release()
                inFlightTasks.remove(task)

        inFlightTasks.add(task)

    AWAIT ALL inFlightTasks
```

### Clean JavaScript Implementation

```js
/**
 * Simple async counting semaphore for bounding in-flight worker concurrency.
 */
class Semaphore {
  constructor(max) {
    this.max = max;
    this.active = 0;
    this.waiters = [];
  }

  async acquire() {
    if (this.active < this.max) {
      this.active += 1;
      return;
    }
    await new Promise((resolve) => this.waiters.push(resolve));
    this.active += 1;
  }

  release() {
    this.active -= 1;
    const next = this.waiters.shift();
    if (next) next();
  }
}

/**
 * Pull-based backpressure worker: never claims more than `maxInFlight` jobs,
 * and uses a per-vendor semaphore so one slow API doesn't exhaust connections.
 */
async function runBoundedWorker({
  queue,
  handler,
  shutdownSignal,
  maxInFlight = 10,
  vendorMaxConcurrent = 5,
  idleSleepMs = 200,
}) {
  const workerSem = new Semaphore(maxInFlight);
  const vendorSemaphores = new Map();
  const inFlight = new Set();

  const getVendorSem = (vendor) => {
    if (!vendorSemaphores.has(vendor)) {
      vendorSemaphores.set(vendor, new Semaphore(vendorMaxConcurrent));
    }
    return vendorSemaphores.get(vendor);
  };

  while (!shutdownSignal.aborted) {
    await workerSem.acquire();
    if (shutdownSignal.aborted) {
      workerSem.release();
      break;
    }

    const job = await queue.claimNext({ leaseSeconds: 30 }).catch(() => null);
    if (!job) {
      workerSem.release();
      await new Promise((r) => setTimeout(r, idleSleepMs));
      continue;
    }

    const vendorSem = getVendorSem(job.payload.vendor || 'default');

    const task = (async () => {
      await vendorSem.acquire();
      try {
        await handler.process(job);
        await queue.ack(job.id, job.leaseToken);
      } catch (err) {
        await queue.nackWithBackoff(job.id, job.leaseToken, err);
      } finally {
        vendorSem.release();
        workerSem.release();
      }
    })();

    inFlight.add(task);
    task.finally(() => inFlight.delete(task));
  }

  await Promise.allSettled(inFlight);
}
```

### Step-by-Step Explanation
1. **Acquire *before* `claimNext`:** `await workerSem.acquire()` ensures the worker never pulls a job from the queue unless it has an execution slot ready—true pull-based backpressure.
2. **Release on empty queue:** If `claimNext` returns `null`, `workerSem.release()` immediately returns the slot before sleeping.
3. **Per-vendor semaphore:** `getVendorSem(vendor)` caps concurrent calls to any single external API (e.g., max 5 concurrent calls to Vendor X per worker), protecting both the vendor and your DB pool.
4. **Clean drain on shutdown:** `await Promise.allSettled(inFlight)` waits for all currently running jobs to release their semaphores and `ACK`/`NACK` before returning.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant W as Bounded Worker (max=2)
    participant S as Semaphore (2 slots)
    participant Q as Queue
    participant V as Slow Vendor API

    W->>S: acquire() (active: 1/2)
    W->>Q: claimNext() -> Job 1
    W->>V: process(Job 1) [takes 5s]
    W->>S: acquire() (active: 2/2)
    W->>Q: claimNext() -> Job 2
    W->>V: process(Job 2) [takes 5s]

    W->>S: acquire() -> BLOCKED (2/2 busy)
    Note over Q: Job 3..1000 stay safely in Queue (no OOM, no lease expiry!)
    V-->>W: Job 1 finishes -> ACK -> release() (active: 1/2)
    W->>Q: claimNext() -> Job 3
```

---

## 7. Data Model & Constraints Required

No special SQL schema is required beyond the `jobs` table; for **distributed** per-vendor concurrency across `N` worker containers, track active leases in Redis:

```redis
# Distributed semaphore / rate-limit key per vendor
INCR sem:vendor:stripe
EXPIRE sem:vendor:stripe 60
# Decrement in finally block: DECR sem:vendor:stripe
```

And size your SQL connection pool (`pool.max`) strictly larger than `maxInFlight` (e.g., `maxInFlight = 10`, `pool.max = 15`) so workers never deadlock waiting on DB connections.

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: 1,000 webhook jobs arrive at `t=0`; the target webhook takes 8 seconds per request; worker has 512MB RAM and a 15-connection DB pool.

| Metric | Naive Unbounded Batch | Bounded `maxInFlight = 10` |
| :--- | :--- | :--- |
| Concurrent promises at `t=1s` | 1,000+ | 10 |
| DB connections used | 15/15 exhausted (pool timeout errors!) | <= 10 (healthy headroom) |
| Lease expirations in RAM | ~950 jobs expire 30s lease before running | 0 (jobs stay in queue until a slot is free) |
| Worker memory | Spikes -> OOM crash | Flat & predictable |

---

## 9. Round Trips, Locks & Consistency Level

- **Round Trips:** Same 2 round trips per job (`claimNext` + `ack`/`nack`), just paced by `maxInFlight`.
- **Locks:** In-memory `Semaphore` has zero network overhead; Redis distributed semaphore adds 2 fast Redis commands (`INCR`/`DECR`) when cross-replica vendor caps are needed.

---

## 10. Failure Modes & Edge Cases

1. **DB pool smaller than `maxInFlight`:** If `maxInFlight = 20` and `db.pool.max = 5`, 15 tasks block waiting for DB connections while holding leases. Always ensure `db.pool.max >= maxInFlight + 2`.
2. **Distributed Redis semaphore leak on crash:** If a worker OOMs before calling `DECR`, the counter leaks until TTL expires. Fix: store individual lease tokens in a Redis `ZSET` (`ZADD sem:vendor <expiresAt> <token>`) and prune expired scores (`ZREMRANGEBYSCORE`).

---

## 11. Security & Privacy Notes

- **Tenant isolation:** Combining `maxInFlight` with per-tenant semaphores prevents one tenant's slow webhook endpoint (e.g., a 30s tarpit) from consuming all worker slots and starving other tenants.

---

## 12. Datastore Variants

| Mechanism | Scope |
| :--- | :--- |
| **In-memory `Semaphore`** | Per worker process (`maxInFlight = 10`); zero latency, ideal for bounding CPU/RAM/DB pool. |
| **Redis `ZSET` Semaphore** | Global across all worker pods; ideal for bounding third-party API concurrency (e.g., max 20 global Stripe/OpenAI calls). |
| **BullMQ `concurrency` & `limiter`** | Built-in per-worker `concurrency: 10` and Redis-backed global rate `limiter: { max: 50, duration: 1000 }`. |

---

## 13. Test Checklist

- [ ] With `maxInFlight = 3` and 10 slow jobs (100ms each), peak concurrent `handler.process` calls never exceeds 3.
- [ ] Throwing inside `handler.process` still calls `semaphore.release()` in `finally` (no permanent slot leak).
- [ ] Triggering `shutdownSignal` while slots are full exits cleanly after in-flight jobs finish.

---

## 14. When NOT to Use It

- **Single-concurrency sequential workers:** If `maxInFlight = 1` (like a simple `while` loop), you don't need a semaphore—the sequential `await` already bounds concurrency to 1.

---

## 15. Related Patterns

- [Worker Loop](./01-worker-loop.md)
- [Priority and Fairness](./05-priority-and-fairness.md)
- [Graceful Shutdown and Visibility Timeouts](./08-graceful-shutdown-and-visibility-timeouts.md)

---

## 16. Interview Questions

1. **Why should you acquire the concurrency semaphore *before* calling `queue.claimNext()` rather than after?**
   <details><summary>Answer</summary>If you claim jobs first and buffer them behind a semaphore in local memory, their visibility timeouts/leases tick down while they sit idle, causing duplicate redeliveries and memory bloat. Acquiring first keeps unstarted jobs safely in the queue.</details>

2. **How do you prevent a single slow vendor webhook (taking 15s per request) from starving all other jobs?**
   <details><summary>Answer</summary>Add a per-vendor semaphore (e.g., max 5 concurrent calls per vendor) or isolate slow vendors into dedicated queues so other vendors' jobs continue using the remaining worker slots.</details>

3. **How do you size `maxInFlight` relative to your PostgreSQL connection pool?**
   <details><summary>Answer</summary>Each in-flight job may hold 1 DB connection (plus 1 for the claim/ack loop), so `db.pool.max` must be strictly greater than `maxInFlight`—otherwise workers will deadlock or time out waiting for pool connections.</details>

---

## 17. Exercises

1. Write a unit test for `Semaphore` that launches 20 concurrent tasks with `max = 4` and asserts `peakActive <= 4` and `sem.active === 0` at completion.
2. Add a Redis `ZSET`-based distributed semaphore for a simulated external API with a 5-concurrent-request limit across 3 worker instances.

---

## 18. Summary

Bound worker concurrency (`maxInFlight`) by acquiring a semaphore **before** claiming jobs, and add per-vendor/per-tenant semaphores so slow external APIs never exhaust memory, DB connections, or downstream rate limits.

---

## 19. Further Reading

- *Release It!* (Michael Nygard) — Bulkheads & Backpressure
- BullMQ Documentation — Concurrency & Rate Limiting

---

**Navigation:** [Previous: Scheduled and Delayed Jobs](./06-scheduled-and-delayed-jobs.md) | [Section Index](./README.md) | [Next: Graceful Shutdown and Visibility Timeouts](./08-graceful-shutdown-and-visibility-timeouts.md)
