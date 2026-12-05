# Sending Webhooks (Signing, Retries, Ordering)

> **Intent:** Deliver outbound webhooks reliably from a transactional Outbox using `X-Webhook-Signature: t=<ts>,v1=HMAC(secret, ts + "." + rawBody)`, strict 5-second timeouts, exponential backoff with jitter, `event_seq` ordering, and automatic endpoint disabling after sustained multi-day failures.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Receiving Webhooks](./00-receiving-webhooks.md), [Enqueue via Outbox](../../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Worker Queue |
| **Estimated Time** | 25–30 min |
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
When your platform lets customers subscribe to events (`order.paid`, `shipment.updated`), firing `fetch(customerUrl, { method: "POST", body })` directly inside your API handler creates severe reliability and security hazards:
- **Customer endpoints are slow or down:** A single customer webhook server hanging for 60 seconds blocks your API request threads and connection pools.
- **Ghost events on DB rollback:** If you fire the webhook before `COMMIT`, and the transaction rolls back, the customer receives a notification for an order that doesn't exist.
- **No authenticity or ordering:** Without a cryptographic signature, customers cannot trust the payload; without `event_seq`, retries cause `order.created` to arrive *after* `order.cancelled`.
- **Dead endpoints clog your workers:** A customer who shuts down their staging server will consume worker capacity forever unless you auto-disable endpoints after repeated multi-day failures.

## 2. The Naive Approach (and Why It Fails)
```js
// Naive: Synchronous fire-and-forget HTTP POST inside API handler, no timeout, no signing
export async function completeOrder(req, res, db) {
  await db.query("UPDATE orders SET status = 'paid' WHERE id = $1", [req.params.id]);
  const endpoints = await db.query("SELECT url FROM webhook_endpoints WHERE tenant_id = $1", [req.tenantId]);

  for (const ep of endpoints.rows) {
    // BUG 1: No timeout! A slow customer server stalls your API response!
    // BUG 2: No signature header! Receiver cannot verify authenticity!
    // BUG 3: No retry/backoff, no event_seq, no SSRF check!
    await fetch(ep.url, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ event: "order.paid", orderId: req.params.id }),
    });
  }
  return res.status(200).json({ ok: true });
}
```
**Why it fails:**
1. **Tail-latency amplification:** Your `POST /orders/:id/pay` latency becomes the sum of every customer's webhook response time.
2. **Lost events on transient `502`/`503`:** If the customer's server is restarting for 10 seconds, the webhook is permanently lost.
3. **SSRF vulnerability:** If a customer registers `http://169.254.169.254/latest/meta-data/`, your server blindly fetches internal cloud metadata!

## 3. Forces and Constraints
- **Transactional Outbox Atomicity:** Enqueue outbound webhook deliveries inside the same SQL transaction as the business state change, including a monotonic `event_seq` per aggregate/tenant.
- **Strict Outbound Timeout (5s):** Use `AbortSignal.timeout(5000)` on every outbound `fetch` so slow receivers never starve worker concurrency.
- **Exponential Backoff + Full Jitter:** Retry transient errors (`408`, `429`, `5xx`, network timeouts) with `min(cap, base * 2^attempt) * random()` to avoid thundering herds when a customer server recovers.
- **Circuit-Break / Auto-Disable Dead Endpoints:** Track `consecutive_failures` and `first_failed_at`; automatically set `status = 'disabled'` after e.g. 72 hours (multi-day failures) and notify the tenant.

## 4. The Pattern
1. **Write to Outbox in Same Transaction:** Business logic inserts into `webhook_deliveries` with `event_seq`, `payload`, and `next_attempt_at = NOW()`.
2. **Worker Claims & Signs:** Worker claims due rows (`FOR UPDATE SKIP LOCKED`), serializes `rawBody`, and computes `X-Webhook-Signature: t=<ts>,v1=HMAC(secret, ts + "." + rawBody)`.
3. **Strict 5s Outbound `POST`:** Sends with `AbortSignal.timeout(5000)` and `X-Webhook-Event-Id` + `X-Webhook-Seq` headers.
4. **Backoff or Auto-Disable:** On `2xx`, marks `delivered` and resets `consecutive_failures = 0`. On failure, schedules exponential backoff + jitter—or disables the endpoint if failing continuously past the multi-day threshold (e.g., 3 days).

```mermaid
flowchart LR
    Tx["DB Transaction (Business Write + INSERT webhook_deliveries)"] --> Worker["Outbox Dispatcher Worker"]
    Worker --> Sign["Sign: t=ts, v1=HMAC(secret, ts + '.' + rawBody)"]
    Sign --> Post["POST to Endpoint (5s Timeout + SSRF Guard)"]
    Post -->|"2xx"| Done["Mark Delivered + Reset Failures"]
    Post -->|"4xx/5xx/Timeout"| Check{"Failed > 72h?"}
    Check -->|"No"| Retry["Schedule Exponential Backoff + Jitter"]
    Check -->|"Yes"| Disable["Auto-Disable Endpoint + Alert Owner"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION signWebhookPayload(secret, rawBody, nowSec) -> String
    signedContent = toString(nowSec) + "." + rawBody
    sigHex = hmacSha256Hex(secret, signedContent)
    RETURN "t=" + toString(nowSec) + ",v1=" + sigHex
END FUNCTION

FUNCTION computeBackoffMs(attempt, baseMs = 5000, capMs = 3600000, rand = random()) -> Integer
    expDelay = min(capMs, baseMs * (2 ^ attempt))
    RETURN floor(expDelay * (0.5 + 0.5 * rand))  // Equal jitter in [50%, 100%]
END FUNCTION

FUNCTION dispatchDelivery(delivery, endpoint, deps)
    IF endpoint.status != "active" THEN
        RETURN markSkipped(delivery.id, "endpoint_disabled")
    END IF

    nowSec = floor(deps.clock.nowMs() / 1000)
    rawBody = delivery.rawPayloadJson
    sigHeader = signWebhookPayload(endpoint.signingSecret, rawBody, nowSec)

    response = deps.httpClient.post(endpoint.url, {
        headers: {
            "Content-Type": "application/json",
            "X-Webhook-Signature": sigHeader,
            "X-Webhook-Event-Id": delivery.eventId,
            "X-Webhook-Seq": toString(delivery.eventSeq)
        },
        body: rawBody,
        timeoutMs: 5000,
        redirect: "error"
    })

    IF response.status >= 200 AND response.status < 300 THEN
        deps.repo.markDelivered(delivery.id, endpoint.id)
    ELSE
        deps.repo.recordFailureOrDisable(delivery, endpoint, nowSec, MAX_FAILURE_AGE_SEC = 259200)
    END IF
END FUNCTION
```

### Clean JavaScript Implementation
```js
import crypto from "node:crypto";

const THREE_DAYS_SEC = 72 * 60 * 60;

export function buildWebhookSignatureHeader({ secret, rawBody, timestampSec }) {
  const payloadToSign = `${timestampSec}.${rawBody}`;
  const signatureHex = crypto
    .createHmac("sha256", secret)
    .update(payloadToSign, "utf8")
    .digest("hex");
  return `t=${timestampSec},v1=${signatureHex}`;
}

export function computeBackoffWithJitterMs(attempt, { baseMs = 5000, capMs = 3_600_000, rng = Math.random } = {}) {
  const exponential = Math.min(capMs, baseMs * 2 ** Math.min(attempt, 16));
  // Equal jitter: guarantees at least 50% of exponential delay while spreading retries
  return Math.floor(exponential * (0.5 + 0.5 * rng()));
}

export class WebhookDispatcher {
  constructor({ repo, httpPost, clock, rng = Math.random }) {
    this.repo = repo;
    this.httpPost = httpPost; // Port wrapping fetch + SSRF IP check
    this.clock = clock;
    this.rng = rng;
  }

  async processOne(delivery, endpoint) {
    if (endpoint.status !== "active") {
      await this.repo.markCancelled(delivery.id, "ENDPOINT_DISABLED");
      return { outcome: "skipped" };
    }

    const nowMs = this.clock.now().getTime();
    const timestampSec = Math.floor(nowMs / 1000);
    const rawBody = delivery.rawBody; // Stored canonical JSON string
    const signature = buildWebhookSignatureHeader({
      secret: endpoint.signingSecret,
      rawBody,
      timestampSec,
    });

    let succeeded = false;
    let statusCode = 0;

    try {
      const res = await this.httpPost(endpoint.url, {
        headers: {
          "Content-Type": "application/json",
          "X-Webhook-Signature": signature,
          "X-Webhook-Event-Id": delivery.eventId,
          "X-Webhook-Seq": String(delivery.eventSeq),
        },
        body: rawBody,
        timeoutMs: 5000,
      });
      statusCode = res.status;
      succeeded = statusCode >= 200 && statusCode < 300;
    } catch {
      succeeded = false;
    }

    if (succeeded) {
      await this.repo.markDelivered(delivery.id, endpoint.id, nowMs);
      return { outcome: "delivered", statusCode };
    }

    const firstFailedAtSec = endpoint.firstFailedAtSec ?? timestampSec;
    const failureAgeSec = timestampSec - firstFailedAtSec;

    if (failureAgeSec >= THREE_DAYS_SEC) {
      await this.repo.disableEndpoint(endpoint.id, delivery.id, nowMs);
      return { outcome: "endpoint_disabled", statusCode };
    }

    const nextAttemptAtMs =
      nowMs + computeBackoffWithJitterMs(delivery.attemptCount, { rng: this.rng });
    await this.repo.scheduleRetry(delivery.id, endpoint.id, {
      nextAttemptAtMs,
      firstFailedAtSec,
      lastStatusCode: statusCode,
    });

    return { outcome: "retry_scheduled", statusCode, nextAttemptAtMs };
  }
}
```

### Step-by-Step Explanation
1. **Canonical `rawBody` Signing:** `buildWebhookSignatureHeader` signs `timestampSec + "." + rawBody` using HMAC-SHA256, producing `t=<ts>,v1=<hex>` so receivers can verify both authenticity and freshness.
2. **Strict 5s Outbound Timeout:** `this.httpPost` enforces `timeoutMs: 5000` (backed by `AbortSignal.timeout(5000)` and `redirect: "error"` to prevent SSRF via 302 redirects).
3. **Ordering Metadata (`X-Webhook-Seq`):** Every delivery includes `eventSeq`, allowing receivers to ignore out-of-order stale events (`seq < lastProcessedSeq`).
4. **Equal-Jitter Exponential Backoff:** `computeBackoffWithJitterMs` caps delay at 1 hour (`3_600_000 ms`) and adds jitter so thousands of queued webhooks don't slam a recovering endpoint simultaneously.
5. **Auto-Disable After 72 Hours:** If `failureAgeSec >= THREE_DAYS_SEC`, the endpoint is flipped to `disabled` so dead customer URLs stop burning worker capacity.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant API as Order Service
    participant DB as PostgreSQL (Outbox)
    participant W as Webhook Worker
    participant R as Customer Endpoint

    API->>DB: BEGIN; UPDATE orders ...; INSERT webhook_deliveries (seq=42); COMMIT;
    W->>DB: SELECT ... FOR UPDATE SKIP LOCKED (due deliveries)
    DB-->>W: delivery (seq=42, rawBody)
    W->>W: Sign t=ts, v1=HMAC(secret, ts + "." + rawBody)
    W->>R: POST /webhook (5s timeout, X-Webhook-Signature, X-Webhook-Seq: 42)
    alt 200..299 OK
        R-->>W: 200 OK
        W->>DB: UPDATE webhook_deliveries SET status='delivered'; reset endpoint failures
    else Timeout / 5xx
        R-->>W: 503 Service Unavailable
        W->>DB: Check first_failed_at >= 72h -> scheduleRetry(backoff + jitter) or disableEndpoint
    end
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE webhook_endpoints (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL,
    url                 TEXT NOT NULL,
    signing_secret      TEXT NOT NULL,
    status              TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'disabled')),
    first_failed_at     TIMESTAMPTZ,
    consecutive_fails   INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE webhook_deliveries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    endpoint_id     UUID NOT NULL REFERENCES webhook_endpoints(id),
    event_id        TEXT NOT NULL,
    event_seq       BIGINT NOT NULL,
    raw_body        TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'delivered', 'cancelled')),
    attempt_count   INTEGER NOT NULL DEFAULT 0,
    next_attempt_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_status     INTEGER,
    CONSTRAINT uq_delivery_endpoint_event UNIQUE (endpoint_id, event_id)
);

CREATE INDEX idx_deliveries_due ON webhook_deliveries (next_attempt_at) WHERE status = 'pending';
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Inline `fetch` in API Handler):**
| Step | Event | Customer Server State | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | `order.paid` (`seq=1`) | Hanging (30s) | Checkout API stalls 30s and times out for end-user! |
| 2 | `order.refunded` (`seq=2`) | Down (`503`) | Refund webhook silently dropped forever. |

**Fixed (Outbox + Signing + 5s Timeout + Backoff + `event_seq`):**
| Step | Event | Customer Server State | Worker Action | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `order.paid` (`seq=1`) | Hanging (> 5s) | Aborts at 5s; schedules retry in ~7s | Checkout API returned `200` in 15 ms; webhook retried safely. |
| 2 | `order.refunded` (`seq=2`) | Down for 72+ hours | `failureAgeSec >= 72h` | Endpoint auto-disabled; owner alerted; workers stay healthy. |

## 9. Round Trips, Locks & Consistency Level
- **API request round trips:** 0 external HTTP calls; 1 SQL transaction writes business row + `webhook_deliveries` row.
- **Worker locking:** `FOR UPDATE SKIP LOCKED` lets multiple worker instances poll `idx_deliveries_due` without blocking each other.
- **Consistency:** At-least-once delivery; receivers deduplicate via `X-Webhook-Event-Id` and resolve out-of-order arrivals via `X-Webhook-Seq`.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Customer URL redirects (`301`/`302`) to `169.254.169.254`** | SSRF attack leaks cloud IAM credentials. | Resolve DNS before connecting, block private/link-local CIDRs (`10.0.0.0/8`, `169.254.0.0/16`, `127.0.0.0/8`), and set `redirect: "error"`. |
| **Worker crashes mid-HTTP-POST** | Delivery stays `pending` if lease isn't released. | Use visibility timeout / `locked_until` timestamp so crashed worker jobs become claimable again. |
| **Noisy neighbor tenant** | One tenant with a slow 5s endpoint fills all worker slots. | Enforce per-endpoint or per-tenant concurrency limits (bulkhead). |
| **Secret rotation** | Customer updates secret; in-flight retries fail if signed with old/new mismatch. | Sign with active secret(s) and allow dual-secret headers during 24h rotation window. |

## 11. Security & Privacy Notes
- **SSRF Protection:** Validate webhook URLs (`https://` only in production), block loopback/private/link-local IPs at the DNS-resolution/socket layer (to prevent DNS rebinding), and disable HTTP redirects.
- **Encrypt `signing_secret` at rest:** Store secrets encrypted with KMS/envelope encryption; only decrypt inside the dispatcher worker.
- **Minimize PII in payloads:** Send resource IDs (`orderId`) or minimal non-sensitive fields where possible, or let high-security receivers fetch full details via authenticated API.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `SELECT ... FROM webhook_deliveries WHERE status='pending' AND next_attempt_at <= NOW() FOR UPDATE SKIP LOCKED LIMIT 50` | Partial index `WHERE status = 'pending'` keeps polling fast as table grows. |
| **MySQL** | `FOR UPDATE SKIP LOCKED` (MySQL 8.0+) | Ensure InnoDB and 8.0+; older MySQL 5.7 lacks `SKIP LOCKED`. |
| **SQLite** | Single-writer `UPDATE ... WHERE id IN (SELECT id ... LIMIT 50) RETURNING *` | Keep transactions short (< 10 ms) and never hold transaction open during HTTP `fetch`. |
| **Redis** | Sorted Set (`ZADD webhooks:due <nextAttemptMs> <deliveryId>`) | Poll via `ZRANGEBYSCORE` + atomic Lua pop; pair with SQL for durability. |
| **MongoDB** | `findOneAndUpdate({ status: "pending", nextAttemptAt: { $lte: now } }, { $set: { status: "locked", lockedUntil } })` | Include `lockedUntil` recovery sweep for crashed workers. |
| **DynamoDB** | GSI on `(status, nextAttemptAt)` + conditional `UpdateItem` lease | Partition `status` with a shard suffix (`pending#0..N`) to avoid hot GSI partition. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Signature format | Dispatch 1 event | `X-Webhook-Signature` matches `t=<ts>,v1=<hex>` and passes `verifyWebhookSignature` on receiver. |
| Slow receiver timeout | Mock receiver sleeps 6s | Dispatcher aborts at 5s and schedules retry with jitter. |
| Multi-day failure auto-disable | Set `firstFailedAtSec = now - 72h` and mock `500` | Endpoint transitions to `disabled`; no further retries scheduled. |
| Ordering header | Dispatch `seq=1` and `seq=2` | `X-Webhook-Seq` increments monotonically per stream. |

## 14. When NOT to Use It
- **High-frequency firehose telemetry (millions of events/sec):** Use a streaming sink (Kafka/Kinesis/EventBridge) rather than individual per-event HTTP POST webhooks.

## 15. Related Patterns
- [Receiving Webhooks](./00-receiving-webhooks.md)
- [Third-Party Clients with Timeouts, Retries & Circuit Breakers](./02-third-party-clients-with-timeouts-retries-and-circuit-breakers.md)
- [Enqueue via Outbox](../../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md)
- [Retries, Backoff, Jitter, and Dead Letters](../../async-and-caching/01-queues-and-workers/02-retries-backoff-jitter-and-dead-letters.md)

## 16. Interview Questions
<details>
<summary>1. Why must you never hold a database transaction open while making the outbound webhook `fetch`?</summary>
Holding a DB transaction open during an external HTTP call (up to 5 seconds) pins a database connection and row locks for the entire network round trip. Under load, this exhausts the DB connection pool immediately. Always claim the row, release the transaction, perform the HTTP POST, and then update the status in a second short transaction.
</details>

<details>
<summary>2. How does `event_seq` help receivers when webhooks are delivered at-least-once and possibly out of order?</summary>
If `order.paid` (`seq=1`) fails once and retries after `order.refunded` (`seq=2`) succeeds, the receiver sees `seq=1 < last_seen_seq (2)` and can safely ignore the stale `order.paid` state overwrite.
</details>

<details>
<summary>3. Why add jitter to exponential backoff when retrying webhooks?</summary>
Without jitter, if a customer's webhook server goes down for 10 minutes and recovers, all queued retries scheduled for `t + 60s` or `t + 120s` fire in synchronized waves—DDoSing the customer's recovering server. Jitter spreads retries evenly over time.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Add SSRF IP-Range Validation Before `httpPost`</summary>

```js
export function isForbiddenIp(ip) {
  return (
    ip.startsWith("127.") ||
    ip.startsWith("10.") ||
    ip.startsWith("169.254.") ||
    ip.startsWith("192.168.") ||
    ip === "::1"
  );
}
```
</details>

## 18. Summary
- Sign every outbound webhook with **`X-Webhook-Signature: t=<ts>,v1=HMAC(secret, ts + "." + rawBody)`**.
- Dispatch from a **transactional Outbox**, never inline in the API request.
- Enforce **strict 5s outbound timeouts**, **exponential backoff + jitter**, **`event_seq` ordering**, and **auto-disable** after multi-day failures.
- Guard outbound URLs against **SSRF** (block private IPs and redirects).

## 19. Further Reading
- [Standard Webhooks: Outbound Delivery Best Practices](https://www.standardwebhooks.com/)
- [AWS Architecture Blog: Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)

---

**Navigation:** [Previous: Receiving Webhooks](./00-receiving-webhooks.md) | [Section Index](./README.md) | [Next: Third-Party Clients with Timeouts, Retries & Circuit Breakers](./02-third-party-clients-with-timeouts-retries-and-circuit-breakers.md)
