# Scheduled and Delayed Jobs

> **Intent:** Execute jobs at a specific future timestamp using an indexed `run_at` column in SQL or a Redis Sorted Set (`ZADD`/`ZRANGEBYSCORE` atomic pop) without scanning whole tables or relying on fragile in-memory `setTimeout`s.

| Field | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Async & Caching — Queues & Workers |
| **Prerequisites** | Worker Loop, Retries, Backoff, Jitter and Dead Letters |
| **Datastores** | PostgreSQL, Redis Sorted Sets |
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

Many workflows require executing a job in the future:
- Send a trial-expiring reminder 7 days after signup.
- Cancel an unpaid order 15 minutes after checkout.
- Retry a failed webhook 32 seconds later (exponential backoff).

Relying on in-memory `setTimeout` loses every scheduled job on server restart or deploy, and cron scripts that scan entire tables every minute don't scale or coordinate across multiple worker replicas.

---

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: in-memory setTimeout OR re-enqueueing unready jobs in a loop
function scheduleReminderNaive(userId) {
  // Lost on process restart, deploy, or OOM!
  setTimeout(() => sendTrialReminder(userId), 7 * 24 * 60 * 60 * 1000);
}
```

### Why It Fails
1. **Lost on restart:** Any container restart or deploy wipes all pending `setTimeout` timers.
2. **32-bit overflow in Node.js:** Delays over `2,147,483,647ms` (~24.8 days) overflow in `setTimeout` and fire **immediately** (`1ms`).
3. **Polling without an index:** Running `WHERE run_at <= NOW()` without a `(status, run_at)` index causes sequential scans as the table grows.

---

## 3. Forces and Constraints

| Force | Tension |
| :--- | :--- |
| **Durability vs precision** | SQL `run_at` is ACID-durable and survives restarts, with ~200ms–1s polling jitter. Redis Sorted Sets give sub-second pops with lower DB load. |
| **Atomic promotion** | In Redis, `ZRANGEBYSCORE` followed by `ZREM` is a race condition if two workers run concurrently—must use a Lua script (`ZRANGEBYSCORE` + `ZREM` + `LPUSH`/`XADD` atomically). |
| **Clock skew** | Always use the datastore's clock (`now()` in SQL, or a consistent UTC epoch) rather than mixing app server clocks. |

---

## 4. The Pattern

Store future execution timestamps durably using either:
1. **SQL `run_at` column:** `WHERE status = 'pending' AND run_at <= CURRENT_TIMESTAMP ORDER BY run_at ASC LIMIT 1 FOR UPDATE SKIP LOCKED` backed by a partial index on `(run_at)`.
2. **Redis Sorted Set (`ZSET`):** `ZADD delayed <unix_ms> <job_id>` and an atomic Lua script that pops due items (`ZRANGEBYSCORE delayed -inf <now_ms> LIMIT 0 50`) and moves them into the ready queue.

```mermaid
flowchart LR
    Prod["Producer"] -->|"run_at = now + 15m"| Store["SQL (run_at) or<br/>Redis ZSET (score = unix_ms)"]
    Store -->|"run_at <= now() /<br/>ZRANGEBYSCORE -inf now"| Poll["Due-Job Poller / Lua Script"]
    Poll -->|"Atomic Claim / Promote"| Worker["Worker Execution"]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
// SQL Variant
FUNCTION schedule_sql(db, queue_name, payload, delay_seconds):
    INSERT INTO jobs (queue_name, payload, status, run_at)
    VALUES (queue_name, payload, 'pending', CURRENT_TIMESTAMP + delay_seconds)

FUNCTION claim_due_sql(db, queue_name):
    SELECT * FROM jobs
    WHERE queue_name = queue_name
      AND status = 'pending'
      AND run_at <= CURRENT_TIMESTAMP
    ORDER BY run_at ASC
    LIMIT 1
    FOR UPDATE SKIP LOCKED

// Redis ZSET Variant
FUNCTION schedule_redis(redis, job_id, run_at_ms):
    redis.zadd("delayed:jobs", run_at_ms, job_id)

FUNCTION promote_due_redis(redis, now_ms):
    // Executed atomically via Lua script
    due_ids = redis.zrangebyscore("delayed:jobs", "-inf", now_ms, LIMIT 0 50)
    IF due_ids NOT EMPTY:
        redis.zrem("delayed:jobs", due_ids)
        redis.lpush("ready:jobs", due_ids)
```

### Clean JavaScript Implementation

```js
/**
 * SQL-backed delayed job scheduler & claimer.
 */
async function scheduleDelayedJobSql(db, { queueName, payload, delayMs }) {
  const { rows } = await db.query(
    `INSERT INTO jobs (queue_name, payload, status, run_at)
     VALUES ($1, $2::jsonb, 'pending', now() + ($3 * interval '1 millisecond'))
     RETURNING id, run_at`,
    [queueName, JSON.stringify(payload), Math.max(0, delayMs)]
  );
  return rows[0];
}

/**
 * Redis Sorted Set atomic promoter using Lua so two pollers never double-promote.
 */
const PROMOTE_DUE_LUA = `
  local delayedKey = KEYS[1]
  local readyKey   = KEYS[2]
  local nowMs      = ARGV[1]
  local batchSize  = tonumber(ARGV[2])

  local due = redis.call('ZRANGEBYSCORE', delayedKey, '-inf', nowMs, 'LIMIT', 0, batchSize)
  if #due == 0 then
    return 0
  end

  redis.call('ZREM', delayedKey, unpack(due))
  redis.call('LPUSH', readyKey, unpack(due))
  return #due
`;

async function scheduleDelayedJobRedis(redis, jobId, runAtMs) {
  await redis.zadd('delayed:jobs', runAtMs, String(jobId));
}

async function promoteDueJobsRedis(redis, nowMs = Date.now(), batchSize = 50) {
  return redis.eval(PROMOTE_DUE_LUA, 2, 'delayed:jobs', 'ready:jobs', String(nowMs), String(batchSize));
}
```

### Step-by-Step Explanation
1. **SQL `now() + ($3 * interval '1 millisecond')`:** Uses the PostgreSQL server clock for both scheduling and claiming (`run_at <= now()`), eliminating app-server clock drift.
2. **Atomic Lua promotion in Redis:** `ZRANGEBYSCORE`, `ZREM`, and `LPUSH` execute as a single atomic Redis command, preventing duplicate promotion when multiple scheduler instances run.
3. **Bounded batch (`LIMIT 0, batchSize`):** Caps how many due jobs are promoted in one Lua call so Redis doesn't block other clients if 100,000 jobs come due at midnight.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant API as Checkout API
    participant R as Redis ZSET (delayed:jobs)
    participant P as Promoter (Lua Script)
    participant Ready as Ready Queue (ready:jobs)
    participant W as Worker

    API->>R: ZADD delayed:jobs <now + 15m> "order:42:expire"
    Note over R: 15 minutes pass...
    P->>R: EVAL PROMOTE_DUE_LUA (nowMs)
    R->>R: ZRANGEBYSCORE -inf nowMs -> ["order:42:expire"]
    R->>R: ZREM delayed:jobs "order:42:expire"
    R->>Ready: LPUSH ready:jobs "order:42:expire"
    Ready-->>W: Pop "order:42:expire" & cancel if still unpaid
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE jobs (
    id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    queue_name TEXT NOT NULL,
    payload    JSONB NOT NULL,
    status     TEXT NOT NULL DEFAULT 'pending',
    run_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Index on (queue_name, run_at) makes due-job lookup O(log N)
CREATE INDEX idx_jobs_pending_run_at
    ON jobs (queue_name, run_at)
    WHERE status = 'pending';
```

```redis
# Score = Unix timestamp in milliseconds
ZADD delayed:jobs 1796486400000 "order:42:expire"
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: User starts checkout at `t=0` (15-min expiration job scheduled for `t=900s`). Server restarts at `t=300s`.

| Time | Naive `setTimeout` | Durable `run_at` / Redis `ZSET` |
| :--- | :--- | :--- |
| `t=0s` | `setTimeout(expire, 900_000)` in RAM | `INSERT jobs (run_at = t+900s)` or `ZADD delayed:jobs` |
| `t=300s` | Server deploys & restarts -> **timer wiped!** | Job remains safely persisted in DB / Redis |
| `t=900s` | Nothing happens; unpaid order holds inventory forever | Poller sees `run_at <= now()` and executes `order:42:expire` |

---

## 9. Round Trips, Locks & Consistency Level

- **SQL:** 1 `INSERT` to schedule; 1 `SELECT ... FOR UPDATE SKIP LOCKED` to claim.
- **Redis:** 1 `ZADD` to schedule; 1 `EVAL` Lua call per poll batch (zero lock contention).
- **Consistency Level:** Durable across restarts (SQL immediately, Redis with AOF); execution timing precision is bounded by polling interval (typically 200ms–1s).

---

## 10. Failure Modes & Edge Cases

1. **Midnight thundering herd:** Scheduling 50,000 daily reminders for exact `00:00:00Z` causes a spike. Fix: add random jitter (`+ RANDOM(0, 300s)`) to `run_at`.
2. **Cancellation before execution:** If the user pays at `t=120s`, either delete/cancel the scheduled job (`DELETE FROM jobs WHERE dedup_key = ...` / `ZREM delayed:jobs ...`) OR make the job handler check `WHERE status = 'unpaid'` before acting (always do the handler check regardless!).
3. **Long-horizon schedules (months/years):** Keeping 10M future jobs in Redis RAM is expensive; store long-horizon schedules in SQL and only load upcoming 24h into Redis if needed.

---

## 11. Security & Privacy Notes

- **Authorization re-check at execution time:** A job scheduled 7 days ago may belong to a user whose account was suspended or deleted yesterday—always re-verify entity state when the delayed job finally runs.

---

## 12. Datastore Variants

| Datastore | Delayed Job Support |
| :--- | :--- |
| **PostgreSQL / MySQL / SQLite** | `run_at` column + partial/composite index `(queue_name, run_at)`. |
| **Redis** | `ZSET` + atomic Lua `ZRANGEBYSCORE` + `ZREM` + `LPUSH` (built into BullMQ `delay` option). |
| **AWS SQS** | `DelaySeconds` (max 15 minutes); for longer delays use Step Functions, EventBridge Scheduler, or a SQL `run_at` table. |

---

## 13. Test Checklist

- [ ] A job with `run_at` in the future is NOT returned by `claimNext` before `run_at`.
- [ ] A job becomes claimable immediately once `now() >= run_at`.
- [ ] Running two `promoteDueJobsRedis` calls concurrently never promotes the same `jobId` twice.
- [ ] Cancelling an order before `run_at` makes the expiration job a safe no-op.

---

## 14. When NOT to Use It

- **Recurring cron schedules:** Use a dedicated cron scheduler / leader-elected ticker that enqueues one job per interval rather than self-rescheduling infinitely without deduplication.
- **Sub-10ms real-time timers:** Queues have polling jitter; use in-process timers for short-lived (<5s) non-durable UI/protocol timeouts.

---

## 15. Related Patterns

- [Worker Loop](./01-worker-loop.md)
- [Retries, Backoff, Jitter, and Dead Letters](./02-retries-backoff-jitter-and-dead-letters.md)
- [Job Idempotency](./04-job-idempotency.md)

---

## 16. Interview Questions

1. **Why is `ZRANGEBYSCORE` followed by `ZREM` in application code unsafe for Redis delayed queues?**
   <details><summary>Answer</summary>Two pollers running concurrently can both read the same `jobId` from `ZRANGEBYSCORE` before either calls `ZREM`, pushing duplicate jobs into the ready queue. Wrapping `ZRANGEBYSCORE` + `ZREM` + `LPUSH` in a single Lua script makes it atomic.</details>

2. **SQS `DelaySeconds` has a 15-minute maximum. How do you schedule a job 7 days in the future?**
   <details><summary>Answer</summary>Store it in a SQL `jobs` table with `run_at = now() + interval '7 days'` (or EventBridge Scheduler / Step Functions) and have a poller enqueue it to SQS when `run_at <= now()`.</details>

3. **Why should a delayed "cancel unpaid order" job still check `status = 'unpaid'` when it runs?**
   <details><summary>Answer</summary>Even if you attempt to `ZREM` or `DELETE` the scheduled job when the user pays, a race condition right at `t=15m` could still deliver the job—so the handler itself must be idempotent and state-checked.</details>

---

## 17. Exercises

1. Implement `scheduleDelayedJobSql` and verify via `EXPLAIN ANALYZE` that `claimNext` uses `idx_jobs_pending_run_at`.
2. Test `PROMOTE_DUE_LUA` against Redis with 100 jobs scheduled at staggered timestamps and verify exact promotion counts.

---

## 18. Summary

Persist delayed jobs using a SQL `run_at` index (`WHERE status = 'pending' AND run_at <= CURRENT_TIMESTAMP`) or a Redis Sorted Set (`ZADD` + atomic Lua `ZRANGEBYSCORE`/`ZREM`), and always re-check entity state when the job fires.

---

## 19. Further Reading

- Redis Documentation — Sorted Sets & Lua Scripting (`EVAL`)
- BullMQ Documentation — Delayed Jobs

---

**Navigation:** [Previous: Priority and Fairness](./05-priority-and-fairness.md) | [Section Index](./README.md) | [Next: Backpressure and Concurrency Limits](./07-backpressure-and-concurrency-limits.md)
