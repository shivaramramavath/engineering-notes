# Decision Guide: Queue vs Inline

> **Intent:** Decide which work must run synchronously inline because the user needs the result to proceed, versus work that belongs in a durable queue or Redis write-behind buffer for latency isolation and retryability.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [02-dual-writes](./02-dual-writes.md), [When to Do Work Later](../async-and-caching/00-foundations/00-when-to-do-work-later.md) |
| **Datastores** | Primary SQL DB (Outbox), Queue / Worker, Redis (Write-Behind) |
| **Estimated Time** | 20–25 min |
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
When a user clicks **Place Order** or **Publish Post**, the backend often needs to:
1. Validate stock and reserve inventory.
2. Authorize payment.
3. Send a confirmation email and SMS.
4. Update the search index, generate thumbnails, deliver customer webhooks, and increment analytics/view counters.

Running everything **inline** makes the HTTP request take 3–10 seconds and fail completely if the email provider is down. Conversely, pushing *everything* onto an async **queue** (even stock reservation or login verification) leaves the user staring at a spinner or lets them check out an out-of-stock item.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Running slow/unreliable non-critical side effects inline in the request path
export async function checkoutNaive(db, paymentGateway, mailer, searchIndex, webhookClient, req) {
  const reservation = await db.reserveStock(req.sku, req.qty);
  const charge = await paymentGateway.charge(req.userId, reservation.totalCents);
  await db.markOrderPaid(reservation.orderId, charge.id);

  // If SendGrid or Elasticsearch is slow/down, the user's paid checkout fails with 504!
  await mailer.sendOrderConfirmation(req.email, reservation.orderId);
  await searchIndex.reindexProduct(req.sku);
  await webhookClient.deliver(req.merchantWebhookUrl, { orderId: reservation.orderId });

  return { orderId: reservation.orderId, status: 'paid' };
}
```
**Why the naive approach breaks:**
- **Coupled availability:** A 30-second SendGrid or Elasticsearch outage breaks checkout for paying customers—even after their card was already charged!
- **Tail-latency amplification:** P99 latency of the endpoint becomes the sum of all downstream P99s.
- **No independent retry:** If `webhookClient.deliver` fails, you cannot safely retry the whole checkout endpoint without risking duplicate charges or emails.

## 3. Forces and Constraints
- **User Dependency:** Does the caller *need* this step's output to proceed immediately? If yes (login, payment auth, stock reservation), it **must** be inline.
- **Fault Isolation:** External emails/SMS, webhooks, search indexing, and media transcoding must never fail or block the primary HTTP response.
- **Write-Behind Candidates:** High-frequency, non-critical updates (`last_seen`, `view_count`, analytics) can be coalesced in Redis write-behind instead of hitting SQL inline on every request.
- **Atomic Enqueue:** Durable background jobs must be enqueued via an **Outbox** inside the same DB transaction so events are never lost on crash.

## 4. The Pattern
Split every workflow along a clear boundary:
- **Inline (Synchronous):** Authentication/login, payment authorization, stock reservation, and committing the core business record + outbox rows.
- **Durable Queue (Outbox -> Worker):** External emails/SMS, webhooks, search indexing, media processing.
- **Redis Write-Behind (Coalesced Async):** High-volume non-urgent updates like `last_seen`, `view_count`, and analytics.

```mermaid
flowchart LR
    Req["HTTP Request"] --> Inline["Inline (Sync)\n1. Auth / Stock Reserve\n2. Payment Auth\n3. Commit Order + Outbox"]
    Inline -->|"201 Created (< 150ms)"| Resp["Immediate Response"]
    Inline -.->|"Outbox (Durable Queue)"| Q["Background Workers\n- Emails / SMS\n- Webhooks\n- Search Indexing\n- Media Processing"]
    Req -.->|"Fire-and-Forget\nWrite-Behind"| Redis["Redis Buffer\n- view_count\n- last_seen\n- analytics"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION checkoutOrder(db, paymentGateway, input)
    // 1. INLINE: User cannot proceed without stock reservation + payment auth
    reservation = db.reserveStock(input.orderId, input.sku, input.qty)
    IF reservation IS NULL THEN THROW OutOfStockError()

    charge = paymentGateway.authorize(input.paymentToken, reservation.totalCents, idempotencyKey = input.orderId)

    // 2. INLINE ATOMIC COMMIT + OUTBOX ENQUEUE: Durable handoff to async workers
    order = db.transaction(FUNCTION (tx)
        o = tx.confirmOrder(reservation.orderId, charge.id)
        tx.insertOutbox("email.order_confirmation", { orderId: o.id, email: input.email })
        tx.insertOutbox("search.reindex_sku", { sku: input.sku })
        tx.insertOutbox("webhook.order_paid", { orderId: o.id })
        RETURN o
    END FUNCTION)

    RETURN { orderId: order.id, status: "paid" }
END FUNCTION

FUNCTION recordArticleView(articleRepo, redisWriteBehind, articleId, userId)
    // 1. INLINE: Return the article immediately
    article = articleRepo.getById(articleId)
    // 2. REDIS WRITE-BEHIND: Defer non-urgent view_count & last_seen
    redisWriteBehind.incr("views:" + articleId)
    redisWriteBehind.set("last_seen:" + userId, nowTimestamp())
    RETURN article
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

/**
 * Checkout handler demonstrating the Queue vs Inline split:
 * - Inline: stock reservation + payment authorization + atomic DB/outbox commit.
 * - Queued (via Outbox): email, search reindexing, and merchant webhooks.
 */
export async function handleCheckout(
  { orderRepo, paymentGateway },
  { orderId, userId, email, sku, qty, paymentToken }
) {
  // 1. INLINE: Reserve stock first (fail fast before charging card)
  const reservation = await orderRepo.reserveStock({ orderId, userId, sku, qty });
  if (!reservation) {
    const err = new Error(`Insufficient stock for ${sku}`);
    err.statusCode = 409;
    throw err;
  }

  // 2. INLINE: Authorize payment (user needs confirmation to proceed)
  const charge = await paymentGateway.authorize({
    amountCents: reservation.totalCents,
    token: paymentToken,
    idempotencyKey: `charge:${orderId}`,
  });

  // 3. INLINE COMMIT + OUTBOX: Persist paid state & enqueue async side effects atomically
  const outboxEvents = [
    { eventType: 'email.order_confirmation', payload: { orderId, email } },
    { eventType: 'search.reindex_sku', payload: { sku } },
    { eventType: 'webhook.order_paid', payload: { orderId, totalCents: reservation.totalCents } },
  ];

  const order = await orderRepo.confirmWithOutbox({
    orderId,
    chargeId: charge.id,
    outboxEvents,
  });

  return { orderId: order.id, status: order.status };
}

/**
 * Read endpoint with Redis write-behind for non-urgent telemetry.
 * Avoids synchronous SQL UPDATEs on every page view or API call.
 */
export async function viewProduct(
  { productRepo, telemetryBuffer, logger },
  { productId, userId, nowMs = Date.now() }
) {
  const product = await productRepo.findById(productId);
  if (!product) {
    const err = new Error(`Product ${productId} not found`);
    err.statusCode = 404;
    throw err;
  }

  // Best-effort non-blocking write-behind; never fail the read if Redis blips
  Promise.all([
    telemetryBuffer.incrementCounter(`product:views:${productId}`, 1),
    userId ? telemetryBuffer.recordTimestamp(`user:last_seen:${userId}`, nowMs) : null,
  ]).catch((err) => {
    logger?.warn('telemetry_write_behind_failed', { productId, error: err.message });
  });

  return product;
}
```

### Step-by-Step Explanation
1. **Inline critical path (`handleCheckout`):** Stock reservation and payment authorization execute synchronously because the user cannot proceed to the confirmation screen without knowing if stock exists and the card succeeded.
2. **Transactional Outbox handoff:** `orderRepo.confirmWithOutbox` commits the paid order and inserts 3 `outboxEvents` (`email`, `search`, `webhook`) in one atomic transaction—returning `200`/`201` immediately without waiting for SMTP or webhook HTTP calls.
3. **Redis write-behind (`viewProduct`):** Updating `view_count` and `last_seen` on every GET would cause massive SQL row-lock contention. Buffering them in Redis and flushing in batches every 30s keeps reads fast and lock-free.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant API as Checkout API
    participant DB as Primary SQL DB
    participant PG as Payment Gateway
    participant W as Queue Worker

    U->>API: POST /checkout
    API->>DB: Reserve stock (inline)
    DB-->>API: Reserved ($50)
    API->>PG: Authorize $50 (inline)
    PG-->>API: Authorized (ch_123)
    API->>DB: BEGIN; Confirm order + INSERT outbox (email, search, webhook); COMMIT
    DB-->>API: Committed
    API-->>U: 201 Created { orderId, status: "paid" }

    Note over W: Asynchronous after response
    W->>DB: Claim outbox events
    W->>W: Send email, update search index, deliver webhook (with retries)
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE outbox_events (
    id           BIGSERIAL PRIMARY KEY,
    event_type   TEXT NOT NULL,
    payload      JSONB NOT NULL,
    status       TEXT NOT NULL DEFAULT 'pending',
    attempts     INTEGER NOT NULL DEFAULT 0,
    next_run_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_outbox_pending ON outbox_events (next_run_at, id) WHERE status = 'pending';
```
```redis
# Redis Write-Behind keys flushed periodically to SQL in batches
HINCRBY product:views:pending "sku_42" 1
HSET user:last_seen:pending "user_99" "1733412000000"
```

## 8. Trace Tables (Naive vs Fixed)
**Scenario: Checkout succeeds, but SendGrid SMTP is timing out (10s):**
| Step | Naive (All Inline) | Fixed (Inline Core + Outbox Queue) |
| :--- | :--- | :--- |
| 1 | Stock reserved + card charged `$50` | Stock reserved + card charged `$50` |
| 2 | Calls SendGrid inline -> hangs 10s -> `504` | Commits order + outbox row -> **`201 Created` in 120 ms** |
| 3 | User sees error & retries checkout! | Worker retries SendGrid with backoff until recovered |

## 9. Round Trips, Locks & Consistency Level
- **Inline critical path:** Only essential DB + payment round trips; zero locks held during external email/webhook calls.
- **Queue (Outbox):** At-least-once delivery; workers must be idempotent (e.g., dedupe key on email/webhook).
- **Redis Write-Behind:** Eventual consistency with explicit acceptable loss (e.g., 30-second flush window for `view_count` / `last_seen`).

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Payment succeeds, DB confirm crashes** | Card charged, order still `reserved` | Use `idempotencyKey` on checkout + reconciliation / webhook from payment gateway |
| **Outbox worker fails 5 times on bad webhook URL** | Blocks or loops forever | Move to Dead-Letter Queue (`status = 'dead'`) after `maxAttempts` with exponential backoff |
| **Redis restarts before write-behind flush** | Up to 30s of `view_count` / `last_seen` lost | Acceptable for non-financial telemetry; never use write-behind for orders or balances |

## 11. Security & Privacy Notes
- **Never put raw credit card numbers or passwords in outbox/queue payloads:** Store only tokenized `chargeId` or `userId` references.
- **PII retention in queues:** Purge or redact `email` payloads from `outbox_events` once processed (or store `userId` and look up email in the worker).

## 12. Datastore Variants
- **PostgreSQL / MySQL / SQLite:** Use an `outbox_events` table inside the same DB as your domain tables for atomic enqueueing.
- **Redis:** Ideal for write-behind counters (`HINCRBY` / `HSET` + periodic batch flush) or ephemeral queues (`Streams` / BullMQ) when paired with an outbox.
- **Managed Queues (SQS / RabbitMQ / Kafka):** Relay `outbox_events` to SQS/Kafka for high-throughput fan-out across microservices.

## 13. Test Checklist
- [ ] Verify `handleCheckout` returns `201` without waiting for email/search/webhook execution.
- [ ] Verify `outboxEvents` are only persisted if `confirmWithOutbox` commits (no phantom emails on rollback).
- [ ] Simulate `telemetryBuffer` failure in `viewProduct` and verify the endpoint still returns the product with `200 OK`.
- [ ] Verify worker retries failed webhook deliveries with exponential backoff.

## 14. When NOT to Use It
- **Do NOT queue** login authentication, password checks, payment authorization, or stock reservation—the user needs the result immediately.
- **Do NOT use Redis write-behind** for financial balances, order state, or audit logs where losing 10 seconds of data is unacceptable.
- **Do NOT add a queue** if the side effect is a single fast local DB write in the same transaction (`< 5 ms`).

## 15. Related Patterns
- [02-dual-writes](./02-dual-writes.md)
- [08-locks-held-across-network-calls](./08-locks-held-across-network-calls.md)
- [11-giant-transactions](./11-giant-transactions.md)
- [When to Do Work Later](../async-and-caching/00-foundations/00-when-to-do-work-later.md)
- [Queue vs Cache vs Database Decision](../async-and-caching/00-foundations/02-queue-vs-cache-vs-database-decision.md)
- [Enqueue via Outbox](../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md)
- [Non-Urgent Database Updates via Redis](../async-and-caching/02-write-behind/00-non-urgent-database-updates-via-redis.md)

## 16. Interview Questions
1. **How do you decide whether a step in an API request should run inline or in a background queue?**
   <details><summary>Answer</summary>
   Ask: "Does the user need the result of this step right now to proceed, or can they continue while it finishes in the background?" Login, payment authorization, and stock reservation are inline; emails/SMS, webhooks, search indexing, media processing, and analytics belong in a queue or write-behind buffer.
   </details>

2. **Why shouldn't you call `sqs.sendMessage()` directly after `INSERT INTO orders` without an outbox?**
   <details><summary>Answer</summary>
   That is a dual-write bug: if the process crashes or SQS times out right after SQL commits, the order exists but the email/webhook job is never enqueued. Inserting into `outbox_events` inside the same SQL transaction guarantees atomicity.
   </details>

3. **Why use Redis write-behind for `last_seen` and `view_count` instead of a SQL `UPDATE` per request?**
   <details><summary>Answer</summary>
   Updating `last_seen` or `view_count` in SQL on every page load creates heavy write amplification and row-lock contention on hot rows. Coalescing in Redis and flushing in batches every 30 seconds reduces SQL writes by orders of magnitude, with acceptable loss if Redis restarts.
   </details>

## 17. Exercises
1. **Classify 8 tasks:** Categorize each as *Inline*, *Durable Queue (Outbox)*, or *Redis Write-Behind*: (a) 2FA TOTP check, (b) invoice PDF generation, (c) video transcoding, (d) `last_seen_at` update, (e) seat reservation, (f) Slack notification, (g) password reset email, (h) article view counter.
2. **Idempotent worker:** Write a consumer for `email.order_confirmation` that checks/records `sent_emails(dedupe_key)` so at-least-once outbox retries never send duplicate confirmation emails.

## 18. Summary
- **Inline:** Auth, payment authorization, stock reservation—anything the user needs immediately.
- **Durable Queue (Outbox):** Emails/SMS, webhooks, search indexing, media processing.
- **Redis Write-Behind:** High-frequency non-urgent counters (`last_seen`, `view_count`, analytics).

## 19. Further Reading
- [Martin Kleppmann: Designing Data-Intensive Applications (Async & Derived Data)](https://dataintensive.net/)
- [Microservices.io: Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)

---
**Navigation:** [Previous: Optimistic vs Pessimistic Locking](./13-optimistic-vs-pessimistic.md) | [Section Index](./README.md) | [Next: Cache vs No Cache](./15-cache-vs-no-cache.md)
