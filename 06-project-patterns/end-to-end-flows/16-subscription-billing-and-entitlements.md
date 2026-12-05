# End-to-End Flow 16: Subscription Billing and Entitlements

> **Intent:** Process billing webhooks exactly once and in monotonic event order using an Inbox table + `last_event_seq` guard in 1 transaction, then invalidate the Redis entitlement cache after commit so feature gates reflect plan changes immediately.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Area** | Backend + SQL + Redis + Webhooks |
| **Prerequisites** | [Inbox Table for Exactly-Once Effects](../data-access/03-consume-and-claim/04-inbox-table-for-exactly-once-effects.md), [Receiving Webhooks](../api-patterns/02-integrations/00-receiving-webhooks.md), [Cache-Aside, Write-Through, and Invalidation](../async-and-caching/03-caching/00-cache-aside-write-through-and-invalidation.md) |
| **Datastores** | PostgreSQL / SQLite, Redis (`DEL`, `GET`, `SET EX`) |
| **Estimated Time** | 25–35 min |
| **Status** | Complete |

---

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
- [11. Security & Privacy Notes](#11-security--privacy-notes)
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
A SaaS organization upgrades from `free` to `pro` and immediately tries to use a Pro feature. Billing providers (Stripe, Paddle, Lemon Squeezy) deliver webhooks (`invoice.paid`, `subscription.updated`) with **at-least-once** guarantees and **no strict ordering** across retries. If an older `subscription.updated (canceled)` or `trial_ending` webhook retry arrives *after* a newer `invoice.paid (active)` webhook, a naive handler downgrades a paying customer—or serves stale `free` entitlements from Redis for hours.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: No signature check, no inbox dedupe, no sequence guard, stale cache
export async function billingWebhookNaive(db, redis, req) {
  const evt = req.body; // Unverified!
  // Out-of-order retry overwrites newer subscription state!
  await db.query(
    'UPDATE subscriptions SET plan = $1, status = $2 WHERE org_id = $3',
    [evt.plan, evt.status, evt.orgId]
  );
  // Forgot to invalidate entitlements:<orgId> or invalidated BEFORE commit!
  return { status: 200 };
}
```
**Why the naive approach breaks:**
1. **Out-of-order regression:** Webhook providers retry failed deliveries with backoff; an old `past_due` event (`seq = 10`) arriving after `active` (`seq = 11`) overwrites the paying customer's subscription.
2. **Duplicate side effects:** Processing the same `event_id` twice can send duplicate receipts or reset billing period counters.
3. **Cache-invalidation race:** Invalidating Redis *before* SQL commits lets a concurrent API request read the old `free` plan from SQL and repopulate Redis with stale data.

## 3. Forces and Constraints
- **Signature verification:** Every webhook must be verified with HMAC + timestamp tolerance before touching the DB.
- **Idempotency + monotonic ordering:** Deduplicate by `event_id` in `inbox_messages` AND guard `subscriptions` with `last_event_seq < :seq`.
- **Post-commit cache invalidation:** `DEL entitlements:<org>` must happen **after** the SQL transaction commits (with short TTLs as a safety net).

## 4. The Pattern
Combine **HMAC verification**, an **Inbox + Sequence-Guarded single transaction**, and **Post-Commit Redis `DEL`**:
1. Verify webhook signature (`HMAC-SHA256` + timing-safe compare).
2. Inside **1 transaction**:
   - `INSERT INTO inbox_messages (event_id) VALUES (:eventId) ON CONFLICT DO NOTHING RETURNING event_id`. If 0 rows, return `200 OK` immediately (duplicate delivery).
   - `UPDATE subscriptions SET plan = :plan, status = :status, last_event_seq = :seq WHERE org_id = :org AND last_event_seq < :seq RETURNING *`.
3. **After commit**, if `subscriptions` was updated, execute `DEL entitlements:<org>` in Redis so the next feature-gate check loads the fresh plan.

```mermaid
flowchart LR
    Provider["Billing Provider"] -->|"POST /webhooks/billing (HMAC)"| API["Webhook Handler"]
    API -->|"1. Verify Signature"| API
    API -->|"2. 1 TX: INSERT inbox + UPDATE subscriptions WHERE last_event_seq < seq"| DB[("PostgreSQL")]
    DB -->|"Commit"| API
    API -->|"3. Post-Commit DEL entitlements:<org>"| Redis[("Redis Cache")]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION handleBillingWebhook(db, redis, rawBody, signature, secret)
    IF NOT verifyHmacSignature(rawBody, signature, secret) THEN
        RETURN Error(401, "Invalid signature")
    END IF
    evt = parseJson(rawBody)

    updated = NULL
    BEGIN TRANSACTION
        inserted = db.execute("INSERT INTO inbox_messages (event_id) VALUES (?) ON CONFLICT DO NOTHING", evt.id)
        IF inserted.rowCount == 0 THEN
            COMMIT
            RETURN { status: 200, deduplicated: TRUE }
        END IF

        updated = db.execute(
            "UPDATE subscriptions SET plan = ?, status = ?, last_event_seq = ? " +
            "WHERE org_id = ? AND last_event_seq < ? RETURNING *",
            evt.plan, evt.status, evt.seq, evt.orgId, evt.seq
        )
    COMMIT

    IF updated.rowCount == 1 THEN
        redis.del("entitlements:" + evt.orgId)
    END IF
    RETURN { status: 200, applied: updated.rowCount == 1 }
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters implementation (ES2024+)
export async function handleBillingWebhook(txStore, entitlementCache, verifier, { rawBody, signature }) {
  if (!verifier.verify(rawBody, signature)) {
    return { status: 401, error: 'Invalid webhook signature' };
  }

  const event = JSON.parse(rawBody);
  const { eventId, orgId, plan, status, eventSeq } = event;

  const outcome = await txStore.runInTransaction(async (tx) => {
    const isNewEvent = await tx.recordInboxEvent(eventId);
    if (!isNewEvent) {
      return { deduplicated: true, updatedSub: null };
    }

    // Monotonic sequence guard prevents stale out-of-order events from regressing state
    const updatedSub = await tx.updateSubscriptionIfNewer({
      orgId,
      plan,
      status,
      eventSeq,
    });

    return { deduplicated: false, updatedSub };
  });

  // Invalidate Redis AFTER SQL commit so concurrent readers never re-cache stale plan
  if (outcome.updatedSub) {
    await entitlementCache.del(`entitlements:${orgId}`);
  }

  return {
    status: 200,
    deduplicated: outcome.deduplicated,
    applied: Boolean(outcome.updatedSub),
  };
}

// Feature-gate read path (cache-aside with short TTL)
export async function getOrgEntitlements(subStore, entitlementCache, orgId) {
  const key = `entitlements:${orgId}`;
  const cached = await entitlementCache.getJson(key);
  if (cached) return cached;

  const sub = await subStore.findByOrgId(orgId);
  const entitlements = mapPlanToEntitlements(sub?.plan ?? 'free', sub?.status ?? 'active');
  await entitlementCache.setJson(key, entitlements, { ttlSeconds: 300 });
  return entitlements;
}

function mapPlanToEntitlements(plan, status) {
  const active = status === 'active' || status === 'trialing';
  if (!active || plan === 'free') return { maxSeats: 3, ssoEnabled: false, apiRateLimit: 60 };
  if (plan === 'pro') return { maxSeats: 25, ssoEnabled: false, apiRateLimit: 600 };
  return { maxSeats: 500, ssoEnabled: true, apiRateLimit: 3000 };
}
```

### Step-by-Step Explanation
1. **HMAC verification first:** Rejects forged webhooks before opening a database transaction.
2. **Inbox deduplication (`recordInboxEvent`):** `INSERT INTO inbox_messages (event_id) ON CONFLICT DO NOTHING` guarantees any exact duplicate webhook delivery is acknowledged with `200 OK` without re-running business logic.
3. **Sequence guard (`updateSubscriptionIfNewer`):** `WHERE org_id = $1 AND last_event_seq < $2` ignores older events (`eventSeq <= last_event_seq`) that arrive out of order.
4. **Post-commit `DEL`:** Deleting `entitlements:<orgId>` only after `runInTransaction` resolves ensures the next `getOrgEntitlements` cache miss reads the newly committed plan.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant Stripe as Billing Provider
    participant API as Webhook Handler
    participant DB as PostgreSQL
    participant R as Redis Cache
    participant App as Feature Gate

    Stripe->>API: POST /webhooks/billing (event_id=e2, seq=12, plan=pro)
    API->>API: Verify HMAC signature
    API->>DB: BEGIN
    API->>DB: INSERT INTO inbox_messages (e2) ON CONFLICT DO NOTHING
    DB-->>API: 1 row (new)
    API->>DB: UPDATE subscriptions SET plan='pro', last_event_seq=12 WHERE org_id='o1' AND last_event_seq < 12
    DB-->>API: 1 row
    API->>DB: COMMIT
    API->>R: DEL entitlements:o1
    API-->>Stripe: 200 OK

    App->>R: GET entitlements:o1
    R-->>App: null (cache miss)
    App->>DB: SELECT plan, status FROM subscriptions WHERE org_id='o1'
    DB-->>App: { plan: 'pro', status: 'active' }
    App->>R: SET entitlements:o1 {...} EX 300
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE inbox_messages (
    event_id    TEXT PRIMARY KEY,
    received_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE subscriptions (
    org_id         UUID PRIMARY KEY,
    plan           TEXT NOT NULL DEFAULT 'free',
    status         TEXT NOT NULL DEFAULT 'active',
    last_event_seq BIGINT NOT NULL DEFAULT 0,
    updated_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Monotonic sequence-guarded update
UPDATE subscriptions
SET plan = $2,
    status = $3,
    last_event_seq = $4,
    updated_at = now()
WHERE org_id = $1
  AND last_event_seq < $4
RETURNING *;
```

```redis
DEL entitlements:org-uuid-1
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Out-of-Order Webhook Retry):**
| Step | Event `seq=11` (`pro, active`) | Event `seq=10` (`free, canceled` retry) | DB `subscriptions` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE SET plan='pro'` | — | `pro, active` | Customer upgraded |
| 2 | — | `UPDATE SET plan='free'` | `free, canceled` | **Paying customer downgraded!** |

**Fixed (Inbox + `last_event_seq < :seq` + Post-Commit `DEL`):**
| Step | Event `seq=11` (`pro, active`) | Event `seq=10` (`free, canceled` retry) | DB `subscriptions` | Redis `entitlements` | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Inbox `e11` + `UPDATE (0 < 11)` | — | `pro, last_event_seq=11` | `DEL` executed | `pro` active immediately |
| 2 | — | Inbox `e10` + `UPDATE (11 < 10)` -> 0 rows | `pro, last_event_seq=11` | Untouched | **Stale event safely ignored** |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 1–2 unguarded queries.
- **Fixed round trips:** 1 SQL transaction (2 statements: inbox insert + subscription update) + 1 Redis `DEL` after commit.
- **Locking / Isolation:** `READ COMMITTED`; `subscriptions` row lock is held only for the brief `UPDATE` until `COMMIT`.
- **Consistency:** Strong DB consistency; bounded sub-millisecond cache invalidation window (plus 300 s TTL fallback if Redis `DEL` fails transiently).

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Redis `DEL` fails after SQL commit** | Cache serves old plan up to TTL (300 s) | Keep TTL short (60–300 s) and retry `DEL` asynchronously or via outbox |
| **Provider lacks monotonic `event_seq`** | Only timestamps (`event.created`) exist | Use `(event_created_at, event_id)` or fetch latest subscription directly from provider API |
| **Duplicate `event_id` retry** | `inbox_messages` `ON CONFLICT DO NOTHING` returns 0 rows | Short-circuit and return `200 OK` |

## 11. Security & Privacy Notes
- **Webhook spoofing:** Always verify the raw request body signature using the provider's webhook secret and reject stale timestamps (e.g., `> 5 min` old) to block replay attacks.
- **Server-side entitlement checks:** Never trust plan names or feature flags sent by the frontend; enforce entitlements on every API endpoint.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT INTO inbox_messages ... ON CONFLICT DO NOTHING` + `UPDATE ... WHERE last_event_seq < $4` | Cleanest single-TX implementation |
| **MySQL** | `INSERT IGNORE INTO inbox_messages` + `UPDATE ... WHERE last_event_seq < ?` | Check `affectedRows` on both statements |
| **SQLite** | `INSERT OR IGNORE` + guarded `UPDATE` in `BEGIN IMMEDIATE` | Works identically for single-node apps |
| **MongoDB** | Multi-doc TX: `inbox` insert + `updateOne({ _id: orgId, lastEventSeq: { $lt: seq } }, ...)` | Requires replica set for multi-doc TX |
| **DynamoDB** | `TransactWriteItems`: `Put` inbox (`attribute_not_exists(eventId)`) + `Update` subscription (`lastEventSeq < :seq`) | Atomic across both items |
| **Redis** | `DEL entitlements:<orgId>` after SQL commit | Always keep a finite TTL (`EX 300`) as fallback |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path upgrade | `seq=1` (`pro`), Redis had `free` | DB updated to `pro`, Redis key deleted, next read returns `pro` |
| Duplicate webhook | Send same `eventId` twice | First applies, second returns `200 { deduplicated: true }` |
| Out-of-order webhook | Send `seq=12` then `seq=11` | DB stays at `seq=12`, `seq=11` returns `applied: false` |
| Bad signature | Tamper body or signature | `401 Unauthorized`, 0 DB writes |

## 14. When NOT to Use It
- **Simple one-time purchases without plan state:** If there are no ongoing subscription state transitions, an idempotent `orders` / `purchases` insert by `provider_payment_id` suffices.

## 15. Related Patterns
- [Inbox Table for Exactly-Once Effects](../data-access/03-consume-and-claim/04-inbox-table-for-exactly-once-effects.md)
- [Receiving Webhooks](../api-patterns/02-integrations/00-receiving-webhooks.md)
- [Cache-Aside, Write-Through, and Invalidation](../async-and-caching/03-caching/00-cache-aside-write-through-and-invalidation.md)
- [Feature Flags](../api-patterns/03-cross-cutting/03-feature-flags.md)

## 16. Interview Questions
<details>
<summary>1. Why do you need BOTH `inbox_messages` deduplication AND `last_event_seq < :seq`?</summary>
`inbox_messages` stops exact duplicate deliveries of the *same* `event_id`. `last_event_seq < :seq` stops *different* older events (e.g., `seq=10`) that arrive out of order after a newer event (`seq=11`) has already been processed.
</details>

<details>
<summary>2. Why must `DEL entitlements:<org>` happen AFTER the SQL transaction commits, not before?</summary>
If you delete the cache key before `COMMIT`, a concurrent API request can miss Redis, read the *old* uncommitted plan from SQL, and write the stale plan back into Redis—leaving the cache poisoned until TTL expiry.
</details>

<details>
<summary>3. What if your billing provider (like Stripe) doesn't give a sequential integer `event_seq`?</summary>
You can either compare `event.created` timestamps (with `event_id` tie-breaking) or treat the webhook as a "wake-up signal" and call the provider's `GET /subscriptions/:id` API to fetch the authoritative current state before updating SQL.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Write a Lua or multi-step cache-aside read that avoids caching stale data during a downgrade</summary>

```js
// Set short TTL (e.g., 60s) and include `lastEventSeq` in cached payload
// so readers or background refreshers can detect stale snapshots if needed.
await entitlementCache.setJson(`entitlements:${orgId}`, {
  ...entitlements,
  lastEventSeq: sub.lastEventSeq,
}, { ttlSeconds: 60 });
```
</details>

## 18. Summary
- Verify webhook HMAC signatures before touching any datastore.
- Combine `inbox_messages` (`ON CONFLICT DO NOTHING`) and `WHERE last_event_seq < :seq` in 1 transaction to guarantee exactly-once, monotonic subscription updates.
- Invalidate Redis (`DEL entitlements:<org>`) *after* SQL commit, backed by a short TTL.

## 19. Further Reading
- [Stripe Webhooks Best Practices](https://docs.stripe.com/webhooks/best-practices)
- [Redis Cache Invalidation Strategies](https://redis.io/glossary/cache-invalidation/)

---

**Navigation:** [Previous: 15-admin-approval-workflow](./15-admin-approval-workflow.md) | [Section Index](./README.md) | [Next: 17-audit-trail-and-activity-feed](./17-audit-trail-and-activity-feed.md)
