# Poison Messages

> **Intent:** Prevent crash-restart loops caused by malformed or OOM-inducing messages by validating schemas upfront, classifying permanent errors straight to the DLQ, and incrementing `attempts` inside `claimNext` *before* executing the handler.

| Field | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Async & Caching — Queues & Workers |
| **Prerequisites** | Worker Loop, Retries, Backoff, Jitter and Dead Letters |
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

A **poison message** is a job that crashes the worker process (OOM kill, native segfault, uncaught exception) *before* the worker can call `NACK`, or a message with a permanent error (malformed JSON, `400 Bad Request` validation failure, missing foreign key) that will **never** succeed no matter how many times it is retried.

If `attempts` is only incremented inside `nackWithBackoff()`, a message that kills the worker process never increments `attempts`. When the lease expires, the next worker picks up the same poison message, crashes again, and triggers an infinite **crash-restart loop** that takes down your entire worker fleet.

---

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: increments attempts ONLY inside catch/NACK, and retries 400 validation errors
async function naiveClaimAndRun(db, handler) {
  // attempts is NOT incremented here!
  const job = await db.query("UPDATE jobs SET status = 'leased' ... RETURNING *");

  try {
    await handler.process(job); // If this OOMs or segfaults, catch block NEVER runs!
    await db.query('DELETE FROM jobs WHERE id = $1', [job.id]);
  } catch (err) {
    // Retries even permanent 400 / SyntaxError 5 times, and never runs on OOM!
    await db.query(
      "UPDATE jobs SET status = 'pending', attempts = attempts + 1 WHERE id = $1",
      [job.id]
    );
  }
}
```

### Why It Fails
1. **Infinite crash loop:** On OOM (e.g., processing a 500MB malformed image), the OS kills the container before `catch` runs. `attempts` stays `0`, so the next container picks up the same job and dies too.
2. **Wasted retries on permanent errors:** Retrying a `SyntaxError` or `400 Bad Request` 5 times with backoff wastes worker capacity for minutes on a job guaranteed to fail.

---

## 3. Forces and Constraints

| Force | Tension |
| :--- | :--- |
| **Crash accounting** | `attempts` must be incremented *durably* before running user code, even if that means a transient worker crash counts against `max_attempts`. |
| **Error classification** | Distinguishing transient errors (`503`, `ETIMEDOUT`, `429`) from permanent errors (`400`, `422`, schema mismatch) prevents pointless retries. |
| **Schema evolution** | Deploying a new producer payload before workers are updated can make valid messages look like poison messages if validation is overly strict. |

---

## 4. The Pattern

Defend against poison messages with three layers:
1. **Increment `attempts` inside `claimNext`:** Atomically bump `attempts = attempts + 1` *before* returning the job to the worker. If `attempts > max_attempts` (e.g., after repeated OOM crashes), route straight to DLQ without executing the handler.
2. **Upfront schema validation:** Parse and validate the payload shape before allocating large buffers or calling external services.
3. **Permanent vs transient error classification:** Throw/tag `PermanentJobError` (e.g., `400`, `404`, `ValidationError`) so `nack` routes it **immediately** to the DLQ without waiting for 5 retries.

```mermaid
flowchart TD
    Claim["claimNext():<br/>Atomically set status='leased',<br/>attempts = attempts + 1"] --> Exhausted{"attempts > max_attempts?"}
    Exhausted -->|Yes - Crashed Earlier| DLQ["Move Straight to DLQ + Alert"]
    Exhausted -->|No| Validate["Validate Payload Schema"]
    Validate -->|Invalid| DLQ
    Validate -->|Valid| Run["Execute Handler"]
    Run -->|Permanent Error| DLQ
    Run -->|Transient Error| Backoff["Retry with Backoff + Jitter"]
    Run -->|Success| Ack["ACK Job"]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION claimNextSafe(db, lease_seconds):
    BEGIN TRANSACTION
        job = SELECT * FROM jobs
              WHERE (status = 'pending' OR (status = 'leased' AND leased_until < NOW()))
                AND run_at <= NOW()
              ORDER BY run_at ASC LIMIT 1
              FOR UPDATE SKIP LOCKED
        IF job IS NULL: COMMIT; RETURN NULL

        IF job.attempts >= job.max_attempts:
            // Earlier attempts crashed the worker before NACK!
            UPDATE jobs SET status = 'dead', last_error = 'Exceeded max_attempts (worker crash/timeout)'
            WHERE id = job.id
            COMMIT
            EMIT_ALERT("job.poison_detected", job.id)
            RETURN NULL

        UPDATE jobs
        SET status = 'leased',
            attempts = attempts + 1,
            leased_until = NOW() + lease_seconds,
            lease_token = NEW_UUID()
        WHERE id = job.id
    COMMIT
    RETURN job
```

### Clean JavaScript Implementation

```js
class PermanentJobError extends Error {
  constructor(message, cause) {
    super(message);
    this.name = 'PermanentJobError';
    this.isPermanent = true;
    this.cause = cause;
  }
}

/**
 * Claims the next job and increments attempts BEFORE handler execution.
 * Any job that already hit max_attempts (via repeated worker crashes) is quarantined to DLQ.
 */
async function claimNextWithPoisonGuard(db, alerts, { queueName, leaseSeconds = 30 }) {
  const client = await db.connect();
  try {
    await client.query('BEGIN');

    const { rows } = await client.query(
      `SELECT id, payload, attempts, max_attempts
       FROM jobs
       WHERE queue_name = $1
         AND (status = 'pending' OR (status = 'leased' AND leased_until < now()))
         AND run_at <= now()
       ORDER BY run_at ASC
       LIMIT 1
       FOR UPDATE SKIP LOCKED`,
      [queueName]
    );

    if (rows.length === 0) {
      await client.query('COMMIT');
      return null;
    }

    const job = rows[0];

    // If a previous worker crashed (OOM/SIGKILL) on the last attempt, quarantine now
    if (job.attempts >= job.max_attempts) {
      await client.query(
        `UPDATE jobs
         SET status = 'dead',
             dead_at = now(),
             lease_token = NULL,
             last_error = 'Poison message: worker crashed/timed out before NACK'
         WHERE id = $1`,
        [job.id]
      );
      await client.query('COMMIT');
      await alerts.emit('job.poison_quarantined', { jobId: job.id, queueName });
      return null;
    }

    const updated = await client.query(
      `UPDATE jobs
       SET status = 'leased',
           attempts = attempts + 1,
           leased_until = now() + ($2 * interval '1 second'),
           lease_token = gen_random_uuid()
       WHERE id = $1
       RETURNING id, queue_name, payload, attempts, max_attempts, lease_token`,
      [job.id, leaseSeconds]
    );

    await client.query('COMMIT');
    return updated.rows[0];
  } catch (err) {
    await client.query('ROLLBACK').catch(() => {});
    throw err;
  } finally {
    client.release();
  }
}

/**
 * Validates payload upfront and classifies permanent vs transient errors.
 */
async function executeWithPoisonGuard(job, validatePayload, handler, nackFn, dlqFn) {
  try {
    const parsed = validatePayload(job.payload);
    if (!parsed.ok) {
      throw new PermanentJobError(`Schema validation failed: ${parsed.reason}`);
    }
    await handler.process(parsed.value, job);
  } catch (err) {
    if (err.isPermanent || err.statusCode === 400 || err.statusCode === 422) {
      await dlqFn(job, err);
      return;
    }
    await nackFn(job, err);
  }
}
```

### Step-by-Step Explanation
1. **Pre-execution `attempts + 1`:** Even if `handler.process` triggers an OOM kill, `attempts` is already durably incremented in PostgreSQL.
2. **Quarantine on next claim:** Once `job.attempts >= job.max_attempts`, `claimNextWithPoisonGuard` moves the row to `status = 'dead'` and emits `job.poison_quarantined` without ever passing the toxic payload to `handler.process` again.
3. **`PermanentJobError` fast-path:** Schema validation failures and `400`/`422` errors bypass retry backoff and go straight to `dlqFn`.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant DB as Jobs Table
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant Ops as Alerts

    W1->>DB: claimNextWithPoisonGuard() -> job #99 (attempts=4->5)
    W1->>W1: Handler OOMs on 500MB payload (Process Killed!)
    Note over DB: Lease expires after 30s; attempts is already 5

    W2->>DB: claimNextWithPoisonGuard() sees attempts (5) >= max_attempts (5)
    W2->>DB: UPDATE jobs SET status = 'dead' (never runs handler!)
    W2->>Ops: emit('job.poison_quarantined', { jobId: 99 })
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
    max_attempts INT NOT NULL DEFAULT 5 CHECK (max_attempts > 0),
    run_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    leased_until TIMESTAMPTZ,
    lease_token  UUID,
    last_error   TEXT,
    dead_at      TIMESTAMPTZ
);
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: `job #99` contains a corrupted payload that causes an OOM kill inside `handler.process()` (`max_attempts = 3`).

| Attempt | Naive (`attempts + 1` in `catch`) | Fixed (`attempts + 1` in `claimNext`) |
| :--- | :--- | :--- |
| Claim 1 | `attempts` stays `0` -> Worker OOMs | `attempts` becomes `1` -> Worker OOMs |
| Claim 2 | `attempts` stays `0` -> Worker OOMs | `attempts` becomes `2` -> Worker OOMs |
| Claim 3 | `attempts` stays `0` -> Worker OOMs | `attempts` becomes `3` -> Worker OOMs |
| Claim 4 | `attempts` stays `0` -> **Infinite crash loop!** | `attempts (3) >= max_attempts (3)` -> **Quarantined to DLQ without running handler** |

---

## 9. Round Trips, Locks & Consistency Level

- **Round Trips:** Same as standard `claimNext` (1 transaction); quarantine happens inline during claim.
- **Locks:** Single-row `FOR UPDATE SKIP LOCKED`.
- **Consistency Level:** Durable crash-counting; guaranteed termination of poison crash loops within `max_attempts` lease cycles.

---

## 10. Failure Modes & Edge Cases

1. **Non-JSON / oversized raw bytes in broker:** If `JSON.parse(rawMessage)` itself throws `SyntaxError`, wrap parsing *inside* the `try/catch` and treat `SyntaxError` as `PermanentJobError`.
2. **Transient fleet crash vs poison message:** If a bad deploy crashes *every* job on `claimNext`, `attempts` increments for healthy jobs too. Fix: keep `max_attempts` reasonable (e.g., `5`) and support bulk DLQ replay after rolling back the bad deploy.

---

## 11. Security & Privacy Notes

- **Untrusted payload sizes:** Enforce a maximum payload size at enqueue time and stream/cap allocations in workers to prevent Zip-bomb or OOM DoS attacks via queued jobs.

---

## 12. Datastore Variants

| Datastore | How Poison Crash Counting Works |
| :--- | :--- |
| **PostgreSQL / MySQL / SQLite** | Increment `attempts = attempts + 1` inside `claimNext` before returning the job. |
| **AWS SQS** | SQS natively increments `ApproximateReceiveCount` on every `ReceiveMessage`—even if the worker crashes before `DeleteMessage`—and moves to DLQ when `maxReceiveCount` is reached. |
| **Redis Streams** | `XPENDING` tracks the `deliveryCount` per message automatically; `XAUTOCLAIM` + checking `deliveryCount >= maxAttempts` moves poison items to a DLQ stream. |

---

## 13. Test Checklist

- [ ] Simulating a hard crash (`process.exit(1)`) inside `handler.process` still leaves `attempts` incremented in DB.
- [ ] A job with `attempts >= max_attempts` is moved to `status = 'dead'` on claim without invoking `handler.process`.
- [ ] Schema validation failure sends the job straight to DLQ on attempt 1 (no retries).

---

## 14. When NOT to Use It

- Never skip poison-message protection in production queues; even internal producers eventually emit a malformed or unexpectedly huge payload.

---

## 15. Related Patterns

- [Worker Loop](./01-worker-loop.md)
- [Retries, Backoff, Jitter, and Dead Letters](./02-retries-backoff-jitter-and-dead-letters.md)
- [Graceful Shutdown and Visibility Timeouts](./08-graceful-shutdown-and-visibility-timeouts.md)

---

## 16. Interview Questions

1. **Why must `attempts` be incremented during `claimNext` rather than in `nack()`?**
   <details><summary>Answer</summary>If a poison message causes an OOM kill or segfault, `nack()` never executes. Incrementing `attempts` durably before running the handler ensures the system detects the crash loop and quarantines the message after `max_attempts`.</details>

2. **How do you classify errors in a worker so you don't retry permanent failures?**
   <details><summary>Answer</summary>Validate payload schemas upfront and catch `400`/`422`/`SyntaxError`/missing-entity errors as `PermanentJobError`s, routing them straight to the DLQ while retrying `5xx`/`429`/network timeouts with backoff.</details>

3. **How does AWS SQS handle poison messages without custom SQL?**
   <details><summary>Answer</summary>SQS increments `ApproximateReceiveCount` on each `ReceiveMessage` call. Once it exceeds the queue's Redrive Policy `maxReceiveCount`, SQS automatically moves the message to the configured DLQ.</details>

---

## 17. Exercises

1. Update `claimNext` in your worker library to increment `attempts` atomically before returning the job, and add a quarantine branch when `attempts >= max_attempts`.
2. Add a `PermanentJobError` class and write a test proving a `400` validation error goes to DLQ on attempt 1.

---

## 18. Summary

Protect worker fleets from poison-message crash loops by incrementing `attempts` durably inside `claimNext` before running handler code, validating schemas upfront, and routing permanent errors straight to the DLQ.

---

## 19. Further Reading

- AWS SQS Developer Guide — Using Amazon SQS Dead-Letter Queues
- *Enterprise Integration Patterns* — Invalid Message Channel

---

**Navigation:** [Previous: Retries, Backoff, Jitter and Dead Letters](./02-retries-backoff-jitter-and-dead-letters.md) | [Section Index](./README.md) | [Next: Job Idempotency](./04-job-idempotency.md)
