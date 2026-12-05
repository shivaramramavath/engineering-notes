# Priority and Fairness

> **Intent:** Prevent bulk workloads and noisy-neighbor tenants from starving interactive jobs by isolating queues by urgency and scheduling across tenants with weighted fair round-robin.

| Field | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Async & Caching — Queues & Workers |
| **Prerequisites** | Worker Loop, Backpressure and Concurrency Limits |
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

When a single FIFO queue handles every background task in your application, two kinds of starvation happen:
1. **Priority inversion:** A nightly batch or tenant triggers 100,000 CSV export jobs at 2:00 AM. A user who clicks "Forgot Password" at 2:01 AM has their OTP email stuck behind 100,000 exports and waits 45 minutes.
2. **Noisy-neighbor starvation:** Tenant A enqueues 50,000 webhook jobs on the same queue as Tenant B's 5 jobs. Strict FIFO makes Tenant B wait until all 50,000 of Tenant A's jobs finish.

---

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: single FIFO queue for everything, or strict priority with zero fairness
async function naiveClaim(db) {
  // Either pure FIFO (OTPs wait behind 100k exports)
  // OR strict ORDER BY priority DESC (low-priority jobs starve forever under load!)
  const { rows } = await db.query(
    `SELECT * FROM jobs
     WHERE status = 'pending'
     ORDER BY created_at ASC
     LIMIT 1
     FOR UPDATE SKIP LOCKED`
  );
  return rows[0] || null;
}
```

### Why It Fails
1. **Single FIFO queue:** Interactive jobs (OTPs, 2FA, password resets) suffer huge tail latency whenever a bulk job bursts.
2. **Naive strict priority (`ORDER BY priority DESC`):** Fixes interactive latency, but if high-priority traffic is continuous, medium/low-priority jobs **starve indefinitely**.
3. **No tenant fairness:** Even within the `bulk` tier, one tenant flooding 50,000 jobs monopolizes 100% of worker capacity.

---

## 3. Forces and Constraints

| Force | Tension |
| :--- | :--- |
| **Strict isolation vs shared pools** | Dedicated worker pools for `urgent` guarantee zero starvation; weighted round-robin shares idle capacity efficiently. |
| **Fairness vs throughput** | Per-tenant round-robin adds slight scheduling overhead compared to `ORDER BY id ASC`. |
| **Starvation prevention** | Low-priority queues must still get a guaranteed slice (e.g., 10% of cycles) or age-boosted priority. |

---

## 4. The Pattern

Combine **Queue Tier Separation** with **Weighted Fair Scheduling**:
1. **Separate queues (or worker pools) by urgency:** `urgent` (OTPs, password resets), `default` (webhooks, receipts), `bulk` (CSV exports, analytics).
2. **Weighted Fair Round-Robin:** Workers pull from queues using weights (e.g., `urgent: 6, default: 3, bulk: 1`) so `urgent` drains immediately while `bulk` still makes steady progress—or run a dedicated worker pool for `urgent`.
3. **Per-tenant fairness:** Within a queue, cap active in-flight jobs per `tenant_id` or pick the tenant with the fewest active/recently-served jobs.

```mermaid
flowchart LR
    U["urgent Queue<br/>(OTPs, Resets)"] -->|"Weight 6"| Sched["Weighted Fair Scheduler"]
    D["default Queue<br/>(Webhooks, Emails)"] -->|"Weight 3"| Sched
    B["bulk Queue<br/>(100k CSV Exports)"] -->|"Weight 1"| Sched
    Sched -->|"Per-Tenant Fair Cap"| W["Worker Pool"]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
// Weighted queue selection with fallback
WEIGHTS = ["urgent", "urgent", "urgent", "default", "default", "bulk"]
cursor = 0

FUNCTION claimWeightedFair(queue, tenantLimiter):
    FOR i FROM 0 TO WEIGHTS.length - 1:
        tier = WEIGHTS[(cursor + i) % WEIGHTS.length]
        job = queue.claimNextFromTier(tier, excludingOverloadedTenants = tenantLimiter.saturatedTenants())
        IF job IS NOT NULL:
            cursor = (cursor + i + 1) % WEIGHTS.length
            RETURN job
    RETURN NULL
```

### Clean JavaScript Implementation

```js
/**
 * Weighted Fair Scheduler across priority tiers (urgent, default, bulk)
 * with per-tenant active-job fairness so one tenant cannot starve others.
 */
class WeightedFairScheduler {
  constructor({ db, maxActivePerTenant = 3 }) {
    this.db = db;
    this.maxActivePerTenant = maxActivePerTenant;
    // 6:3:1 ratio guarantees urgent responsiveness without starving bulk
    this.scheduleRing = [
      'urgent', 'urgent', 'urgent', 'urgent', 'urgent', 'urgent',
      'default', 'default', 'default',
      'bulk',
    ];
    this.cursor = 0;
  }

  async claimNext({ leaseSeconds = 30 } = {}) {
    const startIdx = this.cursor;

    for (let offset = 0; offset < this.scheduleRing.length; offset++) {
      const idx = (startIdx + offset) % this.scheduleRing.length;
      const tier = this.scheduleRing[idx];

      const job = await this.#claimFromTier(tier, leaseSeconds);
      if (job) {
        this.cursor = (idx + 1) % this.scheduleRing.length;
        return job;
      }
    }

    return null;
  }

  async #claimFromTier(tier, leaseSeconds) {
    const client = await this.db.connect();
    try {
      await client.query('BEGIN');

      // Enforce per-tenant fairness: skip tenants already at maxActivePerTenant
      const { rows } = await client.query(
        `WITH saturated_tenants AS (
           SELECT tenant_id
           FROM jobs
           WHERE status = 'leased' AND leased_until >= now()
           GROUP BY tenant_id
           HAVING count(*) >= $2
         )
         SELECT j.id
         FROM jobs j
         WHERE j.queue_name = $1
           AND (j.status = 'pending' OR (j.status = 'leased' AND j.leased_until < now()))
           AND j.run_at <= now()
           AND NOT EXISTS (
             SELECT 1 FROM saturated_tenants s WHERE s.tenant_id = j.tenant_id
           )
         ORDER BY j.run_at ASC
         LIMIT 1
         FOR UPDATE OF j SKIP LOCKED`,
        [tier, this.maxActivePerTenant]
      );

      if (rows.length === 0) {
        await client.query('COMMIT');
        return null;
      }

      const updated = await client.query(
        `UPDATE jobs
         SET status = 'leased',
             attempts = attempts + 1,
             leased_until = now() + ($2 * interval '1 second'),
             lease_token = gen_random_uuid()
         WHERE id = $1
         RETURNING id, queue_name, tenant_id, payload, attempts, lease_token`,
        [rows[0].id, leaseSeconds]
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
}
```

### Step-by-Step Explanation
1. **Weighted ring (`6:3:1`):** Every 10 claims, up to 6 go to `urgent`, 3 to `default`, and 1 to `bulk`. If `urgent` is empty, the loop immediately falls through to `default` and `bulk` with zero wasted time.
2. **Anti-starvation:** Because `bulk` always has a slot in the ring, continuous `urgent` traffic still leaves 10% capacity for `bulk`.
3. **Per-tenant fairness (`saturated_tenants` CTE):** If Tenant A already has `maxActivePerTenant` (3) jobs leased concurrently, workers skip Tenant A's remaining backlog and serve Tenant B's jobs immediately.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant TA as Tenant A (100k bulk jobs)
    participant TB as Tenant B (1 urgent OTP)
    participant Sched as WeightedFairScheduler
    participant DB as Jobs Table

    TA->>DB: Enqueue 100,000 bulk jobs
    TB->>DB: Enqueue 1 urgent OTP job
    Sched->>DB: Claim from 'urgent' (ring slot 0)
    DB-->>Sched: Tenant B's OTP job (served in <200ms!)
    Note over Sched,DB: Next claims cap Tenant A at 3 concurrent leased jobs
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE jobs (
    id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    queue_name   TEXT NOT NULL, -- 'urgent' | 'default' | 'bulk'
    tenant_id    BIGINT NOT NULL,
    payload      JSONB NOT NULL,
    status       TEXT NOT NULL DEFAULT 'pending',
    attempts     INT NOT NULL DEFAULT 0,
    run_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    leased_until TIMESTAMPTZ,
    lease_token  UUID
);

CREATE INDEX idx_jobs_tier_claimable
    ON jobs (queue_name, run_at)
    WHERE status IN ('pending', 'leased');

CREATE INDEX idx_jobs_tenant_leased
    ON jobs (tenant_id)
    WHERE status = 'leased';
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: At `t=0`, Tenant A enqueues 10,000 `bulk` CSV jobs. At `t=1s`, Tenant B enqueues 1 `urgent` password-reset email and 5 `bulk` jobs. Worker pool has 10 slots (`maxActivePerTenant = 3`).

| Metric | Single FIFO Queue (Naive) | Weighted Fair + Tenant Cap (Fixed) |
| :--- | :--- | :--- |
| Tenant B's `urgent` OTP latency | Waits for all 10,000 Tenant A jobs (~20 mins) | Claimed on next `urgent` slot (**<200ms**) |
| Worker slots used by Tenant A | 10 of 10 (100% monopolized) | Capped at 3 of 10 (`maxActivePerTenant`) |
| Tenant B's 5 `bulk` jobs | Starved behind Tenant A's 10,000 jobs | Run immediately in remaining 7 slots |

---

## 9. Round Trips, Locks & Consistency Level

- **Round Trips:** 1 SQL transaction per successful claim (up to 3 tier checks if higher tiers are empty; optimize by checking `urgent` + `default` + `bulk` only when needed or using dedicated pools).
- **Locks:** `FOR UPDATE OF j SKIP LOCKED` avoids blocking between concurrent workers.
- **Consistency Level:** Best-effort fairness; under extreme concurrency, two workers may slightly exceed `maxActivePerTenant` by 1 if they evaluate the `saturated_tenants` CTE simultaneously.

---

## 10. Failure Modes & Edge Cases

1. **All 10 slots held by `bulk` jobs that take 5 minutes:** Even with weighted scheduling, if `bulk` jobs are very slow, they tie up shared worker threads. Fix: reserve a dedicated worker process/deployment strictly for `urgent` queues.
2. **All queued jobs belong to one saturated tenant:** If only Tenant A has jobs and is at `maxActivePerTenant`, workers return `null` and sleep briefly, naturally rate-limiting Tenant A.

---

## 11. Security & Privacy Notes

- **DoS via queue flooding:** Per-tenant `maxActivePerTenant` plus per-tenant enqueue rate limits prevents a single malicious or buggy tenant from degrading service for all other customers.

---

## 12. Datastore Variants

| Datastore | Priority & Fairness Mechanism |
| :--- | :--- |
| **PostgreSQL / MySQL** | Separate `queue_name` values + partial indexes + weighted ring + `saturated_tenants` CTE. |
| **Redis (BullMQ)** | Dedicated queues (`urgent`, `default`, `bulk`) with separate `Worker` concurrency settings, or BullMQ Pro per-group rate limiting. |
| **SQS / RabbitMQ** | Separate queues (`urgent.fifo` / `urgent`, `bulk`) consumed by dedicated worker deployments or weighted pollers. |

---

## 13. Test Checklist

- [ ] An `urgent` job enqueued behind 1,000 `bulk` jobs is claimed before the `bulk` queue drains.
- [ ] Continuous `urgent` jobs do not permanently starve `bulk` jobs (the `bulk` slot in the ring still fires).
- [ ] When Tenant A has `maxActivePerTenant` leased jobs, Tenant B's pending job is claimed instead of Tenant A's next job.

---

## 14. When NOT to Use It

- **Single-tenant, homogeneous workload:** If all jobs have the same urgency and runtime (e.g., internal image thumbnailing), a single FIFO queue is simpler and faster.

---

## 15. Related Patterns

- [Worker Loop](./01-worker-loop.md)
- [Backpressure and Concurrency Limits](./07-backpressure-and-concurrency-limits.md)
- [Scheduled and Delayed Jobs](./06-scheduled-and-delayed-jobs.md)

---

## 16. Interview Questions

1. **Why is strict priority (`ORDER BY priority DESC`) often problematic in job queues?**
   <details><summary>Answer</summary>If high-priority jobs arrive continuously, strict priority starves low-priority jobs indefinitely. Weighted fair scheduling (or separate worker pools) ensures urgent work is fast while guaranteeing low-priority work still progresses.</details>

2. **How do you stop one tenant's 100,000-job CSV export from starving other tenants?**
   <details><summary>Answer</summary>1) Route CSV exports to a separate `bulk` queue/tier, and 2) enforce a per-tenant concurrency cap (`maxActivePerTenant`) or fair round-robin across `tenant_id` so one tenant cannot occupy all worker slots.</details>

3. **When should you use dedicated worker processes for `urgent` instead of a weighted loop?**
   <details><summary>Answer</summary>When `bulk` jobs are long-running (minutes) or memory-heavy, because even a 10% weight can tie up shared worker slots for minutes. Dedicated `urgent` workers guarantee instant capacity.</details>

---

## 17. Exercises

1. Add a `tenant_id` fairness check to a PostgreSQL `jobs` table and benchmark Tenant B's p99 latency while Tenant A floods 10,000 `bulk` jobs.
2. Extend `WeightedFairScheduler` to support an age-boost rule: any `bulk` job waiting > 15 minutes is promoted to `default`.

---

## 18. Summary

Isolate **interactive/urgent** jobs (OTPs, password resets) from **bulk** jobs (CSV exports) using separate queues with weighted fair scheduling or dedicated worker pools, and enforce per-tenant concurrency fairness so no single tenant can monopolize workers.

---

## 19. Further Reading

- *Designing Data-Intensive Applications* — Fairness & Scheduling
- Stripe Engineering — *Rate Limiting & Fair Queuing in Distributed Workers*

---

**Navigation:** [Previous: Job Idempotency](./04-job-idempotency.md) | [Section Index](./README.md) | [Next: Scheduled and Delayed Jobs](./06-scheduled-and-delayed-jobs.md)
