# Retries, Backoff, Jitter and Dead Letters

> **Intent:** Recover from transient failures using capped exponential backoff with full jitter, and isolate permanently failing jobs into a Dead-Letter Queue (DLQ) with alerting so healthy jobs are never blocked.

| Field | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Async & Caching — Queues & Workers |
| **Prerequisites** | Worker Loop, delivery guarantees |
| **Datastores** | PostgreSQL, Redis, SQS / RabbitMQ |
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

Background jobs frequently call external APIs (SMTP, Stripe, webhooks) that experience brief outages or rate limits (`429`/`503`), as well as occasional unrecoverable bugs (deleted user, invalid payload). Without a structured retry and dead-letter strategy:
- **Immediate retries** hammer a struggling downstream service and keep workers pinned.
- **Synchronized retries** (deterministic exponential backoff without jitter) cause **thundering herds**—thousands of failed jobs waking up at the exact same second.
- **Infinite retries** trap failing jobs at the head of the queue forever, starving healthy jobs and hiding real bugs.

---

## 2. The Naive Approach (and Why It Fails)

```js
// Naive NACK: immediate re-enqueue with no backoff, no jitter, and no max_attempts cap
async function naiveNack(queue, job, err) {
  await queue.requeueImmediately(job.id); // Hammers failing API + infinite loop!
}
```

### Why It Fails
1. **Retry storm:** If an external webhook is down for 60 seconds, 1,000 jobs retry thousands of times per minute, saturating worker concurrency and ensuring the webhook can't recover.
2. **Thundering herd (without jitter):** Even with `2^attempt` backoff, 1,000 jobs failing at `t=0` all wake up at `t=2s`, `t=4s`, `t=8s` in lockstep.
3. **Queue starvation:** A single permanently broken job loops forever, consuming worker slots and masking operational failures.

---

## 3. Forces and Constraints

| Force | Tension |
| :--- | :--- |
| **Recovery speed vs downstream relief** | Short delays recover fast from blips; longer capped delays give overloaded APIs breathing room. |
| **Full jitter** | `RANDOM(0, MIN(cap, base * 2^attempt))` spreads retry spikes evenly across the window. |
| **Max attempts (`max_attempts = 5`)** | Too low = drops recoverable 2-minute outages; too high = delays alerting on broken jobs. |
| **DLQ observability** | Moving a job to a DLQ without emitting an alert/metric turns visible failures into silent data loss. |

---

## 4. The Pattern

Compute the next retry delay using **capped exponential backoff with full jitter**:
$$\text{delay} = \text{RANDOM}(0, \min(\text{cap}, \text{base} \times 2^{\text{attempt}}))$$

When `attempts >= max_attempts`, transition the job out of the main queue into a **Dead-Letter Queue (DLQ)** (or `status = 'dead'`) and emit an alert so operators can inspect and replay it without blocking healthy jobs.

```mermaid
flowchart TD
    Fail["Job Execution Fails"] --> Check{"attempts < max_attempts?"}
    Check -->|Yes| Calc["delay = RANDOM(0, MIN(cap, base * 2^attempt))"]
    Calc --> Requeue["Set status = 'pending',<br/>run_at = NOW() + delay"]
    Check -->|No| DLQ["Move to Dead-Letter Queue (DLQ)<br/>(status = 'dead')"]
    DLQ --> Alert["Emit Metric + Pager/Slack Alert"]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION nackWithBackoff(db, alerts, job, err):
    // Note: attempts was already incremented when claimed
    IF job.attempts >= job.max_attempts:
        MOVE job TO dead_letter_queue (status = 'dead', last_error = err.message)
        CALL alerts.emit("job.dead_lettered", { jobId: job.id, queue: job.queue_name })
        RETURN

    raw_max = MIN(CAP_MS, BASE_MS * (2 ^ job.attempts))
    delay_ms = RANDOM(0, raw_max)
    next_run_at = NOW() + delay_ms

    UPDATE jobs
    SET status = 'pending',
        run_at = next_run_at,
        lease_token = NULL,
        last_error = err.message
    WHERE id = job.id AND lease_token = job.lease_token
```

### Clean JavaScript Implementation

```js
/**
 * Computes Full Jitter exponential backoff:
 * delay = RANDOM(0, MIN(capMs, baseMs * 2^attempt))
 */
function computeFullJitterBackoffMs(attempt, { baseMs = 1000, capMs = 60_000, rng = Math.random } = {}) {
  const exp = Math.min(capMs, baseMs * Math.pow(2, attempt));
  return Math.floor(rng() * exp);
}

/**
 * Transitions a failed job either to a jittered future retry or to the DLQ.
 */
async function nackWithBackoff({ db, alerts, job, leaseToken, err, baseMs = 1000, capMs = 60_000 }) {
  const errorMsg = String(err?.message || err).slice(0, 1000);

  if (job.attempts >= job.maxAttempts) {
    const res = await db.query(
      `UPDATE jobs
       SET status = 'dead',
           lease_token = NULL,
           dead_at = now(),
           last_error = $3
       WHERE id = $1 AND lease_token = $2
       RETURNING id, queue_name`,
      [job.id, leaseToken, errorMsg]
    );

    if (res.rowCount > 0) {
      await alerts.emit('job.dead_lettered', {
        jobId: job.id,
        queue: res.rows[0].queue_name,
        attempts: job.attempts,
        error: errorMsg,
      });
    }
    return { action: 'dead_lettered' };
  }

  const delayMs = computeFullJitterBackoffMs(job.attempts, { baseMs, capMs });

  const res = await db.query(
    `UPDATE jobs
     SET status = 'pending',
         lease_token = NULL,
         run_at = now() + ($3 * interval '1 millisecond'),
         last_error = $4
     WHERE id = $1 AND lease_token = $2`,
    [job.id, leaseToken, delayMs, errorMsg]
  );

  return { action: res.rowCount > 0 ? 'scheduled_retry' : 'lease_lost', delayMs };
}
```

### Step-by-Step Explanation
1. **`computeFullJitterBackoffMs`:** Caps `baseMs * 2^attempt` at `capMs` (preventing integer overflow or multi-day waits) and multiplies by `Math.random()` so retries spread uniformly across `[0, exp)`.
2. **Exhaustion check (`job.attempts >= job.maxAttempts`):** Once `maxAttempts` (e.g., `5`) is reached, the job moves to `status = 'dead'` (or a dedicated `dead_letter_jobs` table) instead of `pending`.
3. **Alerting on DLQ:** `alerts.emit('job.dead_lettered', ...)` fires only if `rowCount > 0` (meaning this worker held the valid lease), ensuring ops teams notice DLQ growth.
4. **Lease-token fence:** Both `UPDATE` statements check `AND lease_token = $2` so a stale worker cannot accidentally reschedule or dead-letter an active job.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant W as Worker
    participant DB as Jobs Table
    participant Ext as External API
    participant Ops as Alerting / DLQ Monitor

    W->>DB: claimNext() -> job #12 (attempts=1, max=5)
    W->>Ext: POST /webhook
    Ext-->>W: 503 Service Unavailable
    W->>DB: nackWithBackoff -> run_at = now + RANDOM(0, 2000ms)

    Note over W,DB: ...after 5 failed attempts...
    W->>DB: claimNext() -> job #12 (attempts=5, max=5)
    W->>Ext: POST /webhook
    Ext-->>W: 503 Service Unavailable
    W->>DB: UPDATE jobs SET status = 'dead'
    W->>Ops: emit('job.dead_lettered', { jobId: 12 })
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
    max_attempts INT NOT NULL DEFAULT 5 CHECK (max_attempts > 0),
    run_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    leased_until TIMESTAMPTZ,
    lease_token  UUID,
    last_error   TEXT,
    dead_at      TIMESTAMPTZ
);

CREATE INDEX idx_jobs_dead ON jobs (queue_name, dead_at DESC) WHERE status = 'dead';
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: 500 webhook jobs fail simultaneously at `t=0` because the partner API is down for 10 seconds (`baseMs=1000`, `capMs=60000`, `maxAttempts=5`).

| Attempt | Naive Fixed Retry (No Jitter, No Cap) | Full Jitter Backoff + DLQ |
| :--- | :--- | :--- |
| Attempt 1 | All 500 retry at `t=0ms` -> partner crushed | 500 retries spread across `[0ms, 2000ms]` |
| Attempt 2 | All 500 retry at `t=0ms` -> partner crushed | 500 retries spread across `[0ms, 4000ms]` |
| Attempt 3 | All 500 retry at `t=0ms` -> partner crushed | Partner recovers at `t=10s`; retries succeed smoothly |
| Permanently broken job | Loops infinitely, blocking worker slots | Moves to `status = 'dead'` after Attempt 5 + triggers alert |

---

## 9. Round Trips, Locks & Consistency Level

- **Round Trips:** 1 `UPDATE` to `jobs` (+ 1 async alert emit when dead-lettered).
- **Locks:** Single row update fenced by `lease_token`.
- **Consistency Level:** Durable state transition in SQL; DLQ jobs remain inspectable and replayable (`UPDATE jobs SET status = 'pending', attempts = 0, run_at = now()`).

---

## 10. Failure Modes & Edge Cases

1. **`RANDOM(0, exp)` returning `0ms`:** Full jitter can occasionally pick `0ms` (immediate retry). If you want a minimum floor, use `minDelay + RANDOM(0, exp - minDelay)`.
2. **Large `attempt` exponent overflow:** Computing `2 ** 1000` in JS yields `Infinity`. Always cap `attempt` or apply `Math.min(capMs, baseMs * Math.pow(2, attempt))` (in JS `Math.min(60000, Infinity)` safely returns `60000`).
3. **DLQ replay storm:** Replaying 10,000 dead-lettered jobs at once with `run_at = now()` can overload downstream APIs. Fix: stagger `run_at` with jitter when replaying.

---

## 11. Security & Privacy Notes

- **Truncate and sanitize `last_error`:** Never dump full stack traces with env vars, API keys, or PII into `last_error` or alert payloads sent to Slack/PagerDuty.

---

## 12. Datastore Variants

| Datastore | Retry & DLQ Mechanism |
| :--- | :--- |
| **PostgreSQL / MySQL / SQLite** | `run_at` timestamp column + `status = 'dead'` (or `dead_letter_jobs` archive table). |
| **Redis (BullMQ / Streams)** | BullMQ has built-in `backoff: { type: 'exponential', delay: 1000 }` + `removeOnFail: false`; Redis Streams uses `XPENDING` delivery count to move to a DLQ stream. |
| **SQS** | `ChangeMessageVisibility` for per-retry backoff + Redrive Policy (`maxReceiveCount = 5`) to an SQS DLQ. |
| **RabbitMQ** | Per-message TTL + Dead-Letter Exchange (`x-dead-letter-exchange`) routing to a delay queue or DLQ. |

---

## 13. Test Checklist

- [ ] `computeFullJitterBackoffMs` never exceeds `capMs` even for `attempt = 50`.
- [ ] A job with `attempts < maxAttempts` transitions to `pending` with `run_at > now()`.
- [ ] A job with `attempts >= maxAttempts` transitions to `dead` and emits `job.dead_lettered`.
- [ ] Dead-lettered jobs are never returned by `claimNext()`.

---

## 14. When NOT to Use It

- **Permanent client errors (`400 Bad Request`, schema validation error):** Do not retry 5 times with backoff—send straight to the DLQ (see [Poison Messages](./03-poison-messages.md)).
- **Time-expired jobs:** E.g., an OTP code email that expires in 5 minutes shouldn't be retried 2 hours later.

---

## 15. Related Patterns

- [Worker Loop](./01-worker-loop.md)
- [Poison Messages](./03-poison-messages.md)
- [Scheduled and Delayed Jobs](./06-scheduled-and-delayed-jobs.md)
- [Delivery Guarantees](../00-foundations/01-delivery-guarantees.md)

---

## 16. Interview Questions

1. **Why is "Full Jitter" preferred over plain deterministic exponential backoff?**
   <details><summary>Answer</summary>Deterministic exponential backoff (`base * 2^attempt`) keeps all jobs that failed together synchronized in waves, causing repeated thundering herds. Full jitter (`RANDOM(0, MIN(cap, base * 2^attempt))`) spreads retries uniformly across the interval, minimizing peak load on the recovering service.</details>

2. **What should happen when a job hits `max_attempts`?**
   <details><summary>Answer</summary>Move it to a Dead-Letter Queue (DLQ) with its error context, stop automatic retries so it doesn't starve healthy jobs, and emit an alert/metric so engineers can inspect and replay it after fixing the root cause.</details>

3. **How do you safely replay 5,000 jobs from a DLQ after fixing a downstream outage?**
   <details><summary>Answer</summary>Rate-limit the replay or assign jittered `run_at` timestamps across a few minutes instead of dumping all 5,000 into `run_at = now()` simultaneously.</details>

---

## 17. Exercises

1. Write a unit test using a seeded/stubbed RNG verifying that `computeFullJitterBackoffMs` stays within `[0, capMs]` for attempts 0 through 10.
2. Add a `replayDeadJobs(queueName, limit)` admin helper that resets `status = 'pending'`, `attempts = 0`, and spreads `run_at` with random jitter.

---

## 18. Summary

Retry transient failures with capped exponential backoff and full jitter (`RANDOM(0, MIN(cap, base * 2^attempt))`), and move exhausted jobs (`max_attempts`) to a Dead-Letter Queue with alerting so healthy work keeps flowing.

---

## 19. Further Reading

- AWS Architecture Blog — *Exponential Backoff And Jitter* (Marc Brooker)
- *Release It!* (Michael Nygard) — Stability Patterns

---

**Navigation:** [Previous: Worker Loop](./01-worker-loop.md) | [Section Index](./README.md) | [Next: Poison Messages](./03-poison-messages.md)
