# Receiving Webhooks (Verify, Dedupe, Acknowledge Fast, Queue)

> **Intent:** Authenticate inbound webhooks using constant-time HMAC-SHA256 over raw request bytes with a 5-minute replay window, deduplicate via a single-hit inbox `INSERT ... ON CONFLICT DO NOTHING`, and return `200 OK` under 500 ms before heavy worker processing.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Layers and Interfaces](../00-foundations/00-layers-and-interfaces.md), [Enqueue via Outbox](../../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Queue / Worker |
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
Third-party providers (Stripe, GitHub, Twilio, Shopify) deliver critical state changes—`invoice.paid`, `charge.refunded`, `pull_request.merged`—by POSTing JSON to your public webhook endpoint.

Three things go wrong in production when webhook endpoints are built naively:
1. **Forged webhooks:** Because the endpoint is public, anyone on the internet can POST `{ "type": "invoice.paid" }` unless you cryptographically verify the sender.
2. **Timeout retry storms:** Webhook providers enforce short delivery timeouts (often 3–5 seconds). If your handler synchronously updates 4 tables, generates a PDF, and sends an email, it times out—causing the provider to mark delivery failed and retry repeatedly.
3. **Duplicate side effects:** Webhook delivery is **at-least-once**. Providers retry on network blips or send duplicate events, double-crediting accounts or sending duplicate receipts.

## 2. The Naive Approach (and Why It Fails)
```js
// Naive: Parses JSON first, no replay window, synchronous heavy work, no dedupe
export async function stripeWebhookHandler(req, res, db, mailer) {
  // BUG 1: JSON.stringify(req.body) alters whitespace/key order -> HMAC fails or is skipped!
  // BUG 2: Synchronous heavy processing risks 5s provider timeout -> retry storm!
  const event = req.body;
  if (event.type === "invoice.paid") {
    await db.query("UPDATE subscriptions SET status = 'active' WHERE id = $1", [event.data.subId]);
    await mailer.sendReceipt(event.data.email); // Slow external SMTP call!
  }
  return res.status(200).send("ok");
}
```
**Why it fails:**
1. **No signature or replay check:** Anyone can spoof `invoice.paid` and activate subscriptions for free.
2. **Re-serialized body breaks HMAC:** Verifying HMAC over `JSON.stringify(req.body)` instead of the **exact raw request bytes** fails whenever formatting differs.
3. **Slow synchronous work:** If `mailer.sendReceipt` takes 6 seconds, Stripe times out at 5 seconds and retries—charging or emailing the customer twice.
4. **No idempotent deduplication:** Retries re-run the `UPDATE` and `sendReceipt`.

## 3. Forces and Constraints
- **Raw Bytes Before JSON Parsing:** Signature verification must hash the exact `Buffer` / raw bytes received on the wire, before any JSON parser touches it.
- **Constant-Time Comparison & Replay Window:** Use `crypto.timingSafeEqual` to prevent timing attacks, and reject timestamps older than `5 minutes` (`300s`).
- **Fast Acknowledge (< 500 ms):** Only verify, persist to an `inbox_messages` table, enqueue a background job, and immediately return `200 OK`.
- **Single-Hit Dedupe:** Use `INSERT INTO inbox_messages ... ON CONFLICT (event_id) DO NOTHING RETURNING id` so duplicate deliveries are acknowledged `200 OK` without re-enqueueing work.

## 4. The Pattern
Follow the 4-step **Verify → Dedupe → Queue → Acknowledge Fast** pipeline:
1. **Verify Signature First:** Parse `t=<ts>,v1=<hex>` header, enforce `|now - ts| <= 300s`, and compute `HMAC-SHA256(secret, ts + "." + rawBytes)` with constant-time comparison.
2. **Deduplicate & Persist (1 DB hit):** `INSERT INTO inbox_messages (provider, event_id, payload) ON CONFLICT DO NOTHING RETURNING id`.
3. **Enqueue Worker (only if inserted):** If `rows.length === 1`, enqueue `{ inboxId, eventId }` to a background worker; if `0` rows (duplicate), skip enqueue.
4. **Return `200 OK` Fast (< 500 ms):** Acknowledge immediately so the sender never times out and retries.

```mermaid
flowchart LR
    WH["Inbound Webhook (Raw Bytes + Signature Header)"] --> Verify{"Verify HMAC-SHA256 + Timestamp <= 5m"}
    Verify -->|"Invalid / Stale"| R401["401 Unauthorized"]
    Verify -->|"Valid"| Parse["Parse JSON + Extract event_id"]
    Parse --> Inbox["INSERT inbox_messages ON CONFLICT DO NOTHING"]
    Inbox -->|"Inserted (New Event)"| Q["Enqueue Worker Job"]
    Inbox -->|"0 Rows (Duplicate)"| Skip["Skip Enqueue"]
    Q --> R200["200 OK (< 500 ms)"]
    Skip --> R200
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION receiveWebhook(req, deps)
    rawBody = req.rawBytes
    sigHeader = req.headers["X-Webhook-Signature"]

    IF NOT verifyHmacSignature(deps.webhookSecret, sigHeader, rawBody, deps.clock.now(), 300) THEN
        RETURN { status: 401, body: "Invalid signature" }
    END IF

    event = parseJson(rawBody)
    inserted = deps.inboxRepo.insertIfNew(event.id, event.type, rawBody)

    IF inserted.isNew THEN
        deps.queue.enqueue("webhook.process", { inboxId: inserted.id, eventId: event.id })
    END IF

    // Always return 200 OK for both new and duplicate valid events
    RETURN { status: 200, body: { received: true } }
END FUNCTION
```

### Clean JavaScript Implementation
```js
import crypto from "node:crypto";

/**
 * Verifies "t=<unix_sec>,v1=<hex>" over raw request bytes with a 5-minute replay window.
 */
export function verifyWebhookSignature({ secret, signatureHeader, rawBody, nowMs, toleranceSec = 300 }) {
  if (!signatureHeader || !Buffer.isBuffer(rawBody)) return false;

  const parts = Object.fromEntries(
    signatureHeader.split(",").map((kv) => kv.trim().split("=", 2))
  );
  const tsSec = Number(parts.t);
  const sigHex = parts.v1;

  if (!Number.isInteger(tsSec) || typeof sigHex !== "string" || sigHex.length !== 64) {
    return false;
  }

  const nowSec = Math.floor(nowMs / 1000);
  if (Math.abs(nowSec - tsSec) > toleranceSec) {
    return false; // Replay outside 5-minute window
  }

  const signedPayload = Buffer.concat([Buffer.from(`${tsSec}.`, "utf8"), rawBody]);
  const expected = crypto.createHmac("sha256", secret).update(signedPayload).digest();
  const actual = Buffer.from(sigHex, "hex");

  if (expected.length !== actual.length) return false;
  return crypto.timingSafeEqual(expected, actual);
}

/**
 * Webhook receiver service: Verify -> 1-hit Dedupe -> Enqueue -> 200 OK fast.
 */
export async function handleInboundWebhook(
  { signatureHeader, rawBody },
  { webhookSecret, inboxRepo, queue, clock }
) {
  const valid = verifyWebhookSignature({
    secret: webhookSecret,
    signatureHeader,
    rawBody,
    nowMs: clock.now().getTime(),
  });

  if (!valid) {
    return { status: 401, body: { error: "Invalid or expired webhook signature" } };
  }

  const event = JSON.parse(rawBody.toString("utf8"));
  const { inserted, inboxId } = await inboxRepo.insertIfAbsent({
    provider: "billing",
    eventId: event.id,
    eventType: event.type,
    payload: event,
  });

  if (inserted) {
    await queue.enqueue("webhook.process", { inboxId, eventId: event.id });
  }

  return { status: 200, body: { received: true, duplicate: !inserted } };
}
```

### Step-by-Step Explanation
1. **Raw `Buffer` Verification:** `verifyWebhookSignature` requires `Buffer.isBuffer(rawBody)` and builds `tsSec + "." + rawBody` directly from the unparsed wire bytes.
2. **Replay Window (`<= 300s`):** Rejects captured payloads replayed more than 5 minutes after signing (`Math.abs(nowSec - tsSec) > 300`).
3. **Constant-Time Comparison:** `crypto.timingSafeEqual(expected, actual)` prevents byte-by-byte timing side-channel leaks.
4. **1-Hit Inbox Dedupe:** `inboxRepo.insertIfAbsent` runs `INSERT INTO inbox_messages ... ON CONFLICT (provider, event_id) DO NOTHING RETURNING id`.
5. **Conditional Enqueue + Fast `200`:** Only when `inserted === true` does it enqueue `"webhook.process"`. Duplicates still return `200 OK` immediately so the sender stops retrying.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant S as Webhook Sender
    participant API as Webhook Endpoint
    participant DB as PostgreSQL (inbox_messages)
    participant Q as Worker Queue

    S->>API: POST /webhooks/billing (rawBytes, X-Webhook-Signature)
    API->>API: verifyWebhookSignature(rawBytes, <= 5m, timingSafeEqual)
    API->>DB: INSERT INTO inbox_messages (...) ON CONFLICT DO NOTHING RETURNING id
    DB-->>API: 1 row (new) or 0 rows (duplicate)
    alt New event (1 row)
        API->>Q: enqueue("webhook.process", { inboxId })
    end
    API-->>S: 200 OK (< 500 ms)
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE inbox_messages (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider     TEXT NOT NULL,
    event_id     TEXT NOT NULL,
    event_type   TEXT NOT NULL,
    payload      JSONB NOT NULL,
    status       TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'processed', 'failed')),
    received_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    processed_at TIMESTAMPTZ,
    CONSTRAINT uq_inbox_provider_event UNIQUE (provider, event_id)
);
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Sync Processing + No Dedupe):**
| Step | Delivery 1 (`evt_1`) | Delivery 2 (Retry of `evt_1` after 5s) | DB / Email State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Updates subscription + calls slow SMTP (6s) | — | Subscription active | Sender times out at 5s! |
| 2 | SMTP finishes | Sender retries `evt_1` | Updates again + sends 2nd email | Customer gets duplicate receipt! |

**Fixed (Verify + 1-Hit Inbox + Fast 200):**
| Step | Delivery 1 (`evt_1`) | Delivery 2 (Retry of `evt_1`) | `inbox_messages` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Verify HMAC -> `INSERT ON CONFLICT DO NOTHING` -> 1 row | — | `{ evt_1: pending }` | Enqueues job; returns `200 OK` in 12 ms. |
| 2 | Worker processes `evt_1` asynchronously | Verify HMAC -> `INSERT ON CONFLICT DO NOTHING` -> 0 rows | `{ evt_1: processed }` | Skips enqueue; returns `200 OK` in 5 ms. |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** Multiple sync DB writes + external RPCs inside HTTP request.
- **Fixed round trips:** **1 DB round trip** (`INSERT ... ON CONFLICT DO NOTHING RETURNING`) + 1 fast queue push.
- **Locking / Isolation:** Unique index lock on `(provider, event_id)` only for the duration of the single `INSERT`.
- **Consistency:** Eventual consistency for downstream business state (processed by worker); strong at-most-once enqueueing via the unique inbox constraint.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **JSON middleware runs before raw-body capture** | `req.body` is already parsed; `rawBody` is lost and HMAC fails. | Mount raw-buffer body middleware (`express.raw({ type: "application/json" })`) specifically on `/webhooks/*`. |
| **Queue enqueue fails after `INSERT` commits** | Event is saved in `inbox_messages` as `pending` but never queued. | Run a periodic sweeper that re-enqueues `inbox_messages WHERE status = 'pending' AND received_at < NOW() - INTERVAL '1 minute'`, or insert into an outbox in the same transaction. |
| **Out-of-order webhook delivery** | `subscription.cancelled` arrives before `subscription.created`. | Worker checks `event_seq` / timestamp or fetches latest state from provider API before applying transition. |
| **Secret rotation** | Provider rotates signing secret; old secret fails during rollout. | Support verifying against `[currentSecret, previousSecret]` during rotation windows. |

## 11. Security & Privacy Notes
- **Constant-time comparison (`crypto.timingSafeEqual`):** Prevents attackers from guessing HMAC bytes via response-time measurement.
- **5-minute replay window:** Stops captured legitimate webhooks from being replayed days later.
- **Strict raw-body size limit:** Cap webhook payloads (e.g., `256 KB`) before buffering to prevent memory exhaustion.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT INTO inbox_messages ... ON CONFLICT (provider, event_id) DO NOTHING RETURNING id` | Check `rows.length === 1` to know whether this delivery won the dedupe race. |
| **MySQL** | `INSERT IGNORE INTO inbox_messages ...` + check `result.affectedRows === 1` | Ensure `STRICT_TRANS_TABLES` is enabled so `INSERT IGNORE` doesn't mask invalid columns. |
| **SQLite** | `INSERT INTO inbox_messages ... ON CONFLICT(provider, event_id) DO NOTHING RETURNING id` | Keep HTTP handler fast so `SQLITE_BUSY` doesn't stall sender. |
| **Redis** | `SET inbox:<provider>:<eventId> 1 NX EX 604800` | Redis keys expire (`7d` TTL) and can evict under memory pressure—SQL `inbox_messages` is safer for financial webhooks. |
| **MongoDB** | `insertOne()` catching `E11000` duplicate key error on `{ provider: 1, eventId: 1 }` | Unique index must exist before traffic arrives. |
| **DynamoDB** | `PutItem` with `ConditionExpression: "attribute_not_exists(eventId)"` | Catch `ConditionalCheckFailedException` and return `200 OK` without enqueueing. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Valid new webhook | Valid HMAC, `ts = now`, new `event_id` | `200 OK`, 1 row in `inbox_messages`, 1 job enqueued. |
| Duplicate webhook | Re-POST exact same valid payload | `200 OK`, still 1 row in `inbox_messages`, job NOT enqueued a second time. |
| Expired timestamp | Valid HMAC but `ts = now - 360s` | `401 Unauthorized`, 0 DB rows. |
| Tampered body | Modify 1 byte of `rawBody` after signing | `401 Unauthorized`, 0 DB rows. |

## 14. When NOT to Use It
- **Internal trusted service-to-service events on a private queue (Kafka/SQS):** Message brokers already handle authentication via IAM/mTLS; you still need consumer idempotency, but not HTTP HMAC verification.

## 15. Related Patterns
- [Sending Webhooks](./01-sending-webhooks.md)
- [Polling vs Push](./03-polling-vs-push.md)
- [Enqueue via Outbox](../../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md)
- [Job Idempotency](../../async-and-caching/01-queues-and-workers/04-job-idempotency.md)

## 16. Interview Questions
<details>
<summary>1. Why must webhook HMAC verification use the raw request bytes instead of `JSON.stringify(req.body)`?</summary>
JSON parsers do not preserve whitespace, key ordering, or Unicode escaping. Re-serializing `req.body` produces different bytes than what the sender signed, causing valid webhooks to fail signature verification.
</details>

<details>
<summary>2. Why return `200 OK` on a duplicate `event_id` instead of `409 Conflict`?</summary>
The sender is retrying because it isn't sure you received the event. Returning `4xx` or `5xx` tells the sender delivery failed, triggering more retries. Returning `200 OK` after verifying the signature and confirming it's already in `inbox_messages` cleanly stops the retry loop.
</details>

<details>
<summary>3. Why include a timestamp (`t=<ts>`) inside the HMAC signed payload?</summary>
Without a timestamp inside the signed payload, an attacker who intercepts a valid webhook can replay that exact HTTP request weeks later with the same valid signature. Signing `ts + "." + rawBody` lets the receiver reject stale deliveries outside a 5-minute window.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Support Dual-Secret Rotation in `verifyWebhookSignature`</summary>

```js
export function verifyWithRotation(secrets, params) {
  return secrets.some((secret) => verifyWebhookSignature({ ...params, secret }));
}
```
</details>

## 18. Summary
- **Verify HMAC-SHA256** over **raw request bytes** + timestamp (`<= 5 min` window) using `crypto.timingSafeEqual`.
- **Deduplicate in 1 DB hit** via `INSERT INTO inbox_messages ... ON CONFLICT DO NOTHING RETURNING`.
- **Enqueue to a background worker** only when the insert succeeds, and **return `200 OK` in < 500 ms**.

## 19. Further Reading
- [Stripe Webhooks Signature Verification](https://docs.stripe.com/webhooks/signature)
- [Standard Webhooks Specification](https://www.standardwebhooks.com/)

---

**Navigation:** [Previous: —](—) | [Section Index](./README.md) | [Next: Sending Webhooks](./01-sending-webhooks.md)
