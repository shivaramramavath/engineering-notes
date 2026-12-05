# Graceful Shutdown and Visibility Timeouts

> **Intent:** Handle `SIGTERM` cleanly by stopping new job claims, waiting up to `gracePeriod` for in-flight jobs to finish and `ACK`, and sizing visibility timeouts (`leased_until`) so any interrupted jobs are safely resumed by another worker.

| Field | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Async & Caching — Queues & Workers |
| **Prerequisites** | Worker Loop, Backpressure and Concurrency Limits |
| **Datastores** | PostgreSQL, Redis Streams, SQS |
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

In Kubernetes, ECS, or Heroku, every deploy or scale-down sends `SIGTERM` to your worker container, followed `30s` later by a hard `SIGKILL` if the process hasn't exited. Without graceful shutdown and properly tuned visibility timeouts:
- **Abrupt termination** kills workers mid-job, leaving external side effects half-done or DB transactions aborted.
- **Zombie leases:** If a worker is killed with a 1-hour visibility timeout, that job sits invisible in limbo for an entire hour before another worker can retry it.
- **Premature redelivery:** Conversely, if the visibility timeout is 10s for a 25s job, a second worker starts the same job while the first is still running it.

---

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: ignores SIGTERM (killed mid-job by SIGKILL) or calls process.exit(0) immediately!
process.on('SIGTERM', () => {
  console.log('Shutting down...');
  process.exit(0); // Kills all in-flight jobs instantly!
});
```

### Why It Fails
1. **Immediate `process.exit(0)`:** Cuts off in-flight HTTP requests, file uploads, and DB commits mid-flight.
2. **Ignoring `SIGTERM`:** The worker keeps claiming *new* jobs during the 30s termination window until `SIGKILL` forcibly kills it.
3. **No `gracePeriod` timeout:** Waiting forever for a hung job causes `SIGKILL` anyway—without closing DB pools cleanly.

---

## 3. Forces and Constraints

| Force | Tension |
| :--- | :--- |
| **`gracePeriod` vs container `terminationGracePeriodSeconds`** | Set `gracePeriod` (e.g., `25s`) strictly *less* than Kubernetes' `30s` `SIGKILL` deadline so you have 5s to flush logs and close DB pools. |
| **Visibility timeout (`leaseDuration`)** | Must exceed normal job p99 duration (e.g., `30s`–`60s`), or use a heartbeat (`extendLease`) for long jobs so healthy jobs aren't stolen while crashed jobs recover fast. |
| **Release on timeout** | If a job still hasn't finished at `gracePeriod`, either let its `leased_until` expire naturally or explicitly `NACK`/release its lease before exiting. |

---

## 4. The Pattern

Wire `SIGTERM`/`SIGINT` to an `AbortController` (`shutdownSignal`):
1. **Stop claiming new jobs** immediately when `shutdownSignal` aborts.
2. **Wait up to `gracePeriod` (e.g., `25s`)** for in-flight jobs to finish and `ACK`.
3. **Close pools & exit:** Once in-flight jobs drain (or `gracePeriod` elapses), close DB/Redis connections and exit. Any unfinished jobs expire their `leased_until` / visibility timeout and are cleanly resumed by another worker.

```mermaid
flowchart TD
    Sig["SIGTERM Received"] --> Abort["Trigger shutdownSignal.abort()"]
    Abort --> Stop["Worker Stops Claiming New Jobs"]
    Stop --> Drain["Wait up to gracePeriod (25s)<br/>for In-Flight Jobs to Finish & ACK"]
    Drain -->|All Drained| Close["Close DB & Redis Pools -> exit(0)"]
    Drain -->|gracePeriod Elapsed| Expire["Close Pools -> exit(1)<br/>(Unfinished jobs expire lease_until & resume on another worker)"]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION setupGracefulShutdown(workerPromise, db, redis, gracePeriodMs = 25000):
    shutdownController = NEW AbortController()

    ON_SIGNAL("SIGTERM", "SIGINT"):
        shutdownController.abort()

        // Race between clean worker drain and hard gracePeriod deadline
        finished = AWAIT RACE([
            workerPromise,
            TIMEOUT(gracePeriodMs)
        ])

        CALL db.close()
        CALL redis.quit()
        EXIT(IF finished THEN 0 ELSE 1)
```

### Clean JavaScript Implementation

```js
/**
 * Coordinates worker loop shutdown on SIGTERM/SIGINT with a bounded gracePeriod,
 * plus an optional lease-renewal heartbeat for long-running jobs.
 */
function startWithGracefulShutdown({
  runWorker,
  db,
  redis,
  gracePeriodMs = 25_000,
  logger = console,
}) {
  const shutdownController = new AbortController();
  let shuttingDown = false;

  const workerPromise = runWorker(shutdownController.signal);

  const handleSignal = async (signal) => {
    if (shuttingDown) return;
    shuttingDown = true;
    logger.info(`Received ${signal}: stopping new job claims, draining up to ${gracePeriodMs}ms`);

    shutdownController.abort();

    const drained = await Promise.race([
      workerPromise.then(() => true),
      new Promise((resolve) => setTimeout(() => resolve(false), gracePeriodMs)),
    ]);

    if (!drained) {
      logger.warn('Grace period elapsed with jobs still in-flight; leases will expire for retry');
    } else {
      logger.info('All in-flight jobs drained cleanly');
    }

    await Promise.allSettled([db.end(), redis?.quit?.()]);
    process.exit(drained ? 0 : 1);
  };

  process.once('SIGTERM', () => handleSignal('SIGTERM'));
  process.once('SIGINT', () => handleSignal('SIGINT'));

  return { shutdownController, workerPromise };
}

/**
 * Heartbeat helper for jobs longer than leaseDuration:
 * extends leased_until periodically while the job is actively running.
 */
async function withLeaseHeartbeat({ db, job, leaseSeconds = 30, intervalMs = 10_000 }, fn) {
  const timer = setInterval(() => {
    db.query(
      `UPDATE jobs
       SET leased_until = now() + ($3 * interval '1 second')
       WHERE id = $1 AND lease_token = $2 AND status = 'leased'`,
      [job.id, job.leaseToken, leaseSeconds]
    ).catch(() => {});
  }, intervalMs);

  try {
    return await fn();
  } finally {
    clearInterval(timer);
  }
}
```

### Step-by-Step Explanation
1. **Idempotent `shuttingDown` guard:** Prevents duplicate `SIGTERM`+`SIGINT` signals from running cleanup twice.
2. **`Promise.race` with `gracePeriodMs` (25s):** Gives in-flight jobs 25 seconds to finish and `ACK` while leaving 5 seconds of buffer before Kubernetes' default 30s `SIGKILL`.
3. **Clean pool teardown:** `db.end()` and `redis.quit()` run whether or not all jobs drained, preventing abrupt TCP resets on the database.
4. **`withLeaseHeartbeat`:** For jobs that legitimately take 2 minutes while `leaseSeconds` is `30s`, renewing `leased_until` every `10s` (fenced by `leaseToken`) prevents premature redelivery while still letting crashed workers recover in 30s.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant K8s as Orchestrator (K8s / ECS)
    participant W as Worker Process
    participant DB as Jobs DB
    participant W2 as Peer Worker

    K8s->>W: SIGTERM (30s until SIGKILL)
    W->>W: shutdownController.abort() (stop claiming)
    Note over W: Job A finishes in 4s
    W->>DB: ACK Job A
    Note over W: Job B is hung (still running at 25s)
    W->>DB: db.end() & process.exit(1) at t=25s

    Note over DB,W2: Job B's leased_until expires at t=30s
    W2->>DB: claimNext() -> picks up Job B cleanly
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE jobs (
    id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    queue_name   TEXT NOT NULL,
    payload      JSONB NOT NULL,
    status       TEXT NOT NULL DEFAULT 'pending',
    attempts     INT NOT NULL DEFAULT 0,
    run_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    leased_until TIMESTAMPTZ,
    lease_token  UUID
);

-- Allows claimNext to efficiently find both pending jobs and expired leases
CREATE INDEX idx_jobs_claim_or_reclaim
    ON jobs (queue_name, run_at)
    WHERE status IN ('pending', 'leased');
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: Deploy sends `SIGTERM` while Worker 1 is running a 6-second job (`leaseDuration = 30s`, K8s `SIGKILL` at `30s`).

| Time | Naive `process.exit(0)` | Graceful Shutdown (`gracePeriod = 25s`) |
| :--- | :--- | :--- |
| `t=0s` | `SIGTERM` -> exits immediately | `SIGTERM` -> `abort()` stops new claims |
| `t=0.01s` | 6s job killed mid-flight (half-written!) | 6s job continues running cleanly |
| `t=6s` | Job sits invisible until `t=30s` lease expires | 6s job finishes and calls `ACK` |
| `t=6.01s` | Peer worker must re-run job from scratch | DB pool closes cleanly; `process.exit(0)` |

---

## 9. Round Trips, Locks & Consistency Level

- **Shutdown:** 0 extra round trips for jobs that drain within `gracePeriod`; 1 `UPDATE` every `10s` only for long-running jobs using `withLeaseHeartbeat`.
- **Consistency Level:** **At-least-once**; jobs interrupted past `gracePeriod` are guaranteed to become visible again once `leased_until < now()`.

---

## 10. Failure Modes & Edge Cases

1. **Job finishes right as `gracePeriod` expires:** If `ACK` is sent concurrently with `db.end()`, `ACK` may fail; the job's lease expires and an idempotent peer retries it safely.
2. **Heartbeat continues after job throws:** `finally { clearInterval(timer); }` guarantees the heartbeat timer is always cleared even if `fn()` throws.
3. **`gracePeriod` > orchestrator `terminationGracePeriodSeconds`:** If `gracePeriod` is 45s and K8s sends `SIGKILL` at 30s, `db.end()` never runs. Always configure `gracePeriod` <= `terminationGracePeriodSeconds - 5s`.

---

## 11. Security & Privacy Notes

- **Clean connection teardown:** Closing DB/Redis pools cleanly on `SIGTERM` avoids leaving orphaned connections or leaking temp files/decrypted payloads on disk.

---

## 12. Datastore Variants

| Datastore | Visibility Timeout & Shutdown Mechanism |
| :--- | :--- |
| **PostgreSQL / MySQL** | `leased_until` column + `withLeaseHeartbeat` `UPDATE` fenced by `lease_token`. |
| **Redis Streams** | `XREADGROUP` creates a PEL entry; `XAUTOCLAIM` reclaims idle messages after `min-idle-time` if a worker dies. |
| **AWS SQS** | `VisibilityTimeout` + `ChangeMessageVisibility` heartbeat; on `SIGTERM`, optionally call `ChangeMessageVisibility(VisibilityTimeout=0)` for aborted jobs to make them immediately retryable. |

---

## 13. Test Checklist

- [ ] Sending `SIGTERM` stops the worker from calling `claimNext()` again.
- [ ] An in-flight job shorter than `gracePeriod` completes, `ACK`s, and exits with code `0`.
- [ ] A hung job longer than `gracePeriod` exits at `gracePeriod` with code `1`, and its `leased_until` expires so another worker reclaims it.
- [ ] `withLeaseHeartbeat` clears its `setInterval` when the wrapped function resolves or rejects.

---

## 14. When NOT to Use It

- **One-shot CLI scripts:** Short batch scripts triggered manually don't run a continuous worker loop, though handling `SIGINT` to close DB pools is still good practice.

---

## 15. Related Patterns

- [Worker Loop](./01-worker-loop.md)
- [Job Idempotency](./04-job-idempotency.md)
- [Backpressure and Concurrency Limits](./07-backpressure-and-concurrency-limits.md)

---

## 16. Interview Questions

1. **Why should `gracePeriod` (e.g., 25s) be shorter than Kubernetes' `terminationGracePeriodSeconds` (30s)?**
   <details><summary>Answer</summary>To leave a buffer (e.g., 5s) for closing DB/Redis connection pools, flushing logs/metrics, and exiting cleanly before Kubernetes sends an uncatchable `SIGKILL` at 30s.</details>

2. **How do you handle a 5-minute video transcoding job without setting a 5-minute visibility timeout for all jobs?**
   <details><summary>Answer</summary>Keep a short visibility timeout (e.g., 30s) so crashed workers recover quickly, and run a lease-renewal heartbeat (`withLeaseHeartbeat` / `ChangeMessageVisibility`) every 10s while the job is actively running.</details>

3. **What happens if a worker is killed by `SIGKILL` (OOM) and never gets to run its `SIGTERM` handler?**
   <details><summary>Answer</summary>Because jobs are claimed with a bounded `leased_until` / visibility timeout, the lease expires automatically after 30s and another worker reclaims and retries the job.</details>

---

## 17. Exercises

1. Wire `startWithGracefulShutdown` into your worker entrypoint and test it locally by sending `kill -TERM <pid>` while a 3-second mock job is running.
2. Wrap a 5-second mock job with `withLeaseHeartbeat` (`leaseSeconds = 2`, `intervalMs = 700`) and assert that a second worker cannot steal the job while it is running.

---

## 18. Summary

On `SIGTERM`, immediately stop claiming new jobs, wait up to `gracePeriod` for in-flight jobs to finish and `ACK`, close pools cleanly, and rely on bounded visibility timeouts (`leased_until`) plus lease heartbeats so interrupted jobs are safely resumed by peer workers.

---

## 19. Further Reading

- Kubernetes Documentation — *Termination of Pods*
- AWS SQS Developer Guide — *Visibility Timeout*

---

**Navigation:** [Previous: Backpressure and Concurrency Limits](./07-backpressure-and-concurrency-limits.md) | [Section Index](./README.md) | [Next: —](—)
