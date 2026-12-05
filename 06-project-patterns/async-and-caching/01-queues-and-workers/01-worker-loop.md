# Worker Loop

> **Intent:** Continuously claim jobs with a bounded lease, execute handlers safely, and explicitly `ACK` on success or `NACK` with backoff on failure while respecting graceful shutdown signals.

| Field | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Async & Caching — Queues & Workers |
| **Prerequisites** | Enqueue via Outbox, delivery guarantees |
| **Datastores** | PostgreSQL (`SKIP LOCKED`), Redis Streams, SQS |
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

A background worker process pulls jobs from a queue and executes them. Without a disciplined loop structure, workers suffer from:
- **Busy-waiting:** Spinning `while (true)` with zero sleep when the queue is empty, pegging CPU or hammering the database with thousands of empty `SELECT`s per second.
- **Lost jobs on crash:** Popping a job without a lease/visibility timeout so a worker crash permanently loses the job.
- **Stale lease overwrites:** A slow worker finishes after its lease expired and `ACK`s a job that another worker has already re-claimed.
- **Unclean exits:** Killing the process mid-job on deploy (`SIGTERM`), corrupting half-finished work.

---

## 2. The Naive Approach (and Why It Fails)

```js
// Naive worker loop: busy-waits on empty queue, no lease token, no error handling, no shutdown
async function naiveWorker(queue, handler) {
  while (true) {
    const job = await queue.pop(); // Permanently removes job before execution!
    if (!job) continue; // Tight spin loop burns 100% CPU & DB connections!
    await handler.process(job); // Uncaught throw crashes the entire worker process!
  }
}
```

### Why It Fails
1. **CPU/DB meltdown on empty queue:** `if (!job) continue` executes thousands of queries per second when there is no work.
2. **Job loss on crash:** `queue.pop()` deletes the job before `handler.process(job)` runs.
3. **Process crash on single job error:** One transient network error kills the worker instead of `NACK`ing the job for retry.
4. **No lease fencing:** Even with a lease, `ack(job.id)` without checking `leaseToken` can delete a job currently being retried by another worker.

---

## 3. Forces and Constraints

| Force | Tension |
| :--- | :--- |
| **Idle latency vs polling cost** | Polling every 5ms gives low latency but wastes DB/broker IOPS; polling every 5s adds lag. (Fix: `200ms` sleep or blocking pop / `LISTEN`.) |
| **Lease duration** | Too short = healthy slow jobs get redelivered; too long = crashed jobs wait minutes before retry. |
| **Fencing (`leaseToken`)** | Only the worker holding the *current* `leaseToken` should be allowed to `ACK` or `NACK` the job. |
| **Shutdown** | `SIGTERM` must stop claiming *new* jobs while letting the *in-flight* job finish before exiting. |

---

## 4. The Pattern

Structure every worker around a **Claim-Lease -> Process -> Fencing-ACK/NACK -> Idle-Backoff** loop controlled by a `shutdownSignal`:

```mermaid
flowchart TD
    Start["Loop Start: shutdownSignal triggered?"] -->|Yes| Exit["Exit Loop Cleanly"]
    Start -->|No| Claim["claimNext(leaseDuration = 30s)<br/>returns job + leaseToken"]
    Claim --> Empty{"job is NULL?"}
    Empty -->|Yes| Sleep["Sleep 200ms (or wait for notify)"] --> Start
    Empty -->|No| Run["TRY: handler.process(job)"]
    Run -->|Success| Ack["queue.ack(job.id, job.leaseToken)"] --> Start
    Run -->|Error| Nack["queue.nackWithBackoff(job.id, job.leaseToken, err)"] --> Start
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION workerLoop(queue, handler, shutdownSignal)
    WHILE NOT shutdownSignal.isTriggered()
        job = CALL queue.claimNext(leaseDuration = SECONDS(30))
        IF job IS NULL
            SLEEP(200ms)
            CONTINUE
        END IF
        TRY
            CALL handler.process(job)
            CALL queue.ack(job.id, job.leaseToken)
        CATCH err
            CALL queue.nackWithBackoff(job.id, job.leaseToken, err)
        END TRY
    END WHILE
END FUNCTION
```

### Clean JavaScript Implementation

```js
/**
 * Runs a single-concurrency leased worker loop until shutdownSignal.aborted is true.
 */
async function runWorkerLoop({
  queue,
  handler,
  shutdownSignal,
  leaseSeconds = 30,
  idleSleepMs = 200,
  logger = console,
}) {
  while (!shutdownSignal.aborted) {
    let job = null;
    try {
      job = await queue.claimNext({ leaseSeconds });
    } catch (claimErr) {
      logger.error('Failed to claim job', claimErr);
      await sleep(idleSleepMs, shutdownSignal);
      continue;
    }

    if (!job) {
      await sleep(idleSleepMs, shutdownSignal);
      continue;
    }

    try {
      await handler.process(job);
      const acked = await queue.ack(job.id, job.leaseToken);
      if (!acked) {
        logger.warn(`Lease lost before ACK for job ${job.id}`);
      }
    } catch (err) {
      logger.error(`Job ${job.id} failed`, err);
      await queue.nackWithBackoff(job.id, job.leaseToken, err).catch((nackErr) => {
        logger.error(`Failed to NACK job ${job.id}`, nackErr);
      });
    }
  }
}

function sleep(ms, signal) {
  return new Promise((resolve) => {
    if (signal?.aborted) return resolve();
    const timer = setTimeout(resolve, ms);
    signal?.addEventListener(
      'abort',
      () => {
        clearTimeout(timer);
        resolve();
      },
      { once: true }
    );
  });
}
```

### Step-by-Step Explanation
1. **Guard on `shutdownSignal.aborted`:** Before claiming each job, check if `SIGTERM` was received. If so, exit the loop immediately without starting new work.
2. **Guarded `claimNext`:** Even a transient DB/broker hiccup during `claimNext` is caught and sleeps instead of crashing the worker.
3. **Fenced `ack(job.id, job.leaseToken)`:** The queue checks `WHERE id = $1 AND lease_token = $2` so a slow worker whose lease expired cannot accidentally delete a newer attempt's state.
4. **Abort-aware `sleep`:** When the worker is idle and `SIGTERM` arrives, the `abort` listener wakes up `sleep` immediately so the process exits in milliseconds rather than waiting out the sleep timer.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant Sig as Shutdown Signal
    participant W as Worker Loop
    participant Q as Queue (DB / Broker)
    participant H as Job Handler

    loop While not aborted
        W->>Q: claimNext(lease = 30s)
        Q-->>W: { id: 7, leaseToken: "tok_a", payload }
        W->>H: process(job)
        H-->>W: Success
        W->>Q: ack(7, "tok_a")
        Q-->>W: true (deleted / completed)
    end

    Sig->>W: abort() on SIGTERM
    Note over W: Current job finishes, next loop check exits cleanly
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE jobs (
    id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    queue_name   TEXT NOT NULL,
    payload      JSONB NOT NULL,
    status       TEXT NOT NULL DEFAULT 'pending', -- pending | leased | completed | dead
    attempts     INT NOT NULL DEFAULT 0,
    max_attempts INT NOT NULL DEFAULT 5,
    run_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    leased_until TIMESTAMPTZ,
    lease_token  UUID,
    last_error   TEXT
);

CREATE INDEX idx_jobs_claimable
    ON jobs (queue_name, run_at)
    WHERE status IN ('pending', 'leased');
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: Worker A claims `job #7` with a 30s lease, pauses for 35s due to a GC/network stall, Worker B re-claims `job #7` at `t=31s`, and Worker A finishes at `t=35s`.

| Time | Naive `ack(job.id)` (No Lease Token) | Fenced `ack(job.id, leaseToken)` |
| :--- | :--- | :--- |
| `t=0s` | Worker A claims `job #7` | Worker A claims `job #7` (`lease_token = tok_A`) |
| `t=31s` | Lease expired; Worker B claims `job #7` | Lease expired; Worker B claims `job #7` (`lease_token = tok_B`) |
| `t=35s` | Worker A calls `ack(7)` -> **deletes `job #7` while Worker B is still running it!** | Worker A calls `ack(7, tok_A)` -> **0 rows updated** (fenced out); Worker B finishes and `ack(7, tok_B)` succeeds |

---

## 9. Round Trips, Locks & Consistency Level

- **Round Trips:** 2 queue round trips per job (`claimNext` + `ack`/`nackWithBackoff`), plus 1 idle poll every `idleSleepMs` when empty.
- **Locks:** `FOR UPDATE SKIP LOCKED` in SQL ensures zero lock contention across `N` parallel worker loops.
- **Consistency Level:** **At-least-once** execution; lease expiration guarantees progress if a worker dies, while `leaseToken` fencing prevents stale `ACK`s.

---

## 10. Failure Modes & Edge Cases

1. **`claimNext` succeeds, `ack` fails due to network blip:** Job stays `leased` until `leased_until` expires, then another worker retries it (requires idempotent handler).
2. **`nackWithBackoff` itself throws:** Caught by `.catch(...)` so the loop does not crash; the expired lease will eventually allow redelivery.
3. **Thundering herd on empty queue:** 100 workers polling every 200ms = 500 queries/sec. Fix: add jitter to `idleSleepMs` or use `LISTEN/NOTIFY` / blocking `BRPOP` / `XREADGROUP BLOCK`.

---

## 11. Security & Privacy Notes

- **Error sanitization:** When saving `err.message` to `last_error` in `nackWithBackoff`, strip credentials, authorization headers, or raw SQL parameters that some HTTP/DB clients attach to error objects.

---

## 12. Datastore Variants

| Datastore | How `claimNext` + Lease + `ACK` Works |
| :--- | :--- |
| **PostgreSQL** | CTE with `SELECT ... WHERE (status = 'pending' OR (status = 'leased' AND leased_until < now())) AND run_at <= now() FOR UPDATE SKIP LOCKED` + `UPDATE ... SET status = 'leased', lease_token = gen_random_uuid(), attempts = attempts + 1`. |
| **MySQL 8+** | `SELECT ... FOR UPDATE SKIP LOCKED` inside transaction + `UPDATE` with UUID `lease_token`. |
| **SQLite** | `BEGIN IMMEDIATE` + `UPDATE ... RETURNING *` (single-writer lock serializes claims cleanly). |
| **Redis** | Redis Streams `XREADGROUP ... BLOCK 2000` + `XACK`, with `XAUTOCLAIM` to reclaim expired leases. |
| **SQS** | Long-polling `ReceiveMessage(WaitTimeSeconds=20, VisibilityTimeout=30)` + `DeleteMessage(ReceiptHandle)`. |
| **Client State** | Service Worker Background Sync or IndexedDB queue loop triggered on `online` event. |

---

## 13. Test Checklist

- [ ] Empty queue sleeps for `idleSleepMs` instead of spinning CPU.
- [ ] Throwing inside `handler.process(job)` invokes `nackWithBackoff` and keeps the worker loop alive.
- [ ] Calling `ack` with a stale `leaseToken` returns `false` and does not overwrite a newer worker's claim.
- [ ] Triggering `shutdownSignal` during `sleep` wakes up and exits the loop promptly; triggering it mid-job finishes the job first.

---

## 14. When NOT to Use It

- **Event-driven serverless functions (AWS Lambda + SQS):** The platform manages the polling loop and `DeleteMessage` for you; you only implement `handler.process(batch)`.

---

## 15. Related Patterns

- [Enqueue via Outbox](./00-enqueue-via-outbox.md)
- [Retries, Backoff, Jitter, and Dead Letters](./02-retries-backoff-jitter-and-dead-letters.md)
- [Poison Messages](./03-poison-messages.md)
- [Graceful Shutdown and Visibility Timeouts](./08-graceful-shutdown-and-visibility-timeouts.md)

---

## 16. Interview Questions

1. **Why must `ack()` check `leaseToken` (or `receiptHandle`) instead of just `job.id`?**
   <details><summary>Answer</summary>If Worker A stalls past its lease timeout, Worker B re-claims the job with a new `leaseToken`. Without fencing on `leaseToken`, Worker A finishing late would `ACK` and delete/complete the job while Worker B is still processing it.</details>

2. **How do you avoid wasting database CPU when 50 workers poll an empty SQL queue?**
   <details><summary>Answer</summary>Use a jittered idle sleep (e.g., 200–500ms), exponential idle backoff up to a cap, or wake workers via PostgreSQL `LISTEN/NOTIFY` when new jobs are inserted.</details>

3. **What happens if `handler.process(job)` takes 45 seconds when `leaseDuration` is 30 seconds?**
   <details><summary>Answer</summary>The lease expires at 30s and another worker will start a duplicate execution. Either set `leaseDuration` above your p99 job duration or run a lease-renewal heartbeat (`extendLease`) while the job is actively running.</details>

---

## 17. Exercises

1. Implement `queue.claimNext`, `queue.ack`, and `queue.nackWithBackoff` against a PostgreSQL `jobs` table using `FOR UPDATE SKIP LOCKED`.
2. Add an `AbortController` hooked to `process.on('SIGTERM', ...)` and verify that an in-flight 2-second job completes before the process exits.

---

## 18. Summary

A production worker loop claims jobs with a bounded `leaseDuration` and unique `leaseToken`, fences `ACK`/`NACK` on that token, sleeps on empty queues, and checks a `shutdownSignal` before every claim so deploys never drop in-flight work.

---

## 19. Further Reading

- PostgreSQL Documentation — `SELECT ... FOR UPDATE SKIP LOCKED`
- AWS SQS Developer Guide — Visibility Timeout & Long Polling

---

**Navigation:** [Previous: Enqueue via Outbox](./00-enqueue-via-outbox.md) | [Section Index](./README.md) | [Next: Retries, Backoff, Jitter and Dead Letters](./02-retries-backoff-jitter-and-dead-letters.md)
