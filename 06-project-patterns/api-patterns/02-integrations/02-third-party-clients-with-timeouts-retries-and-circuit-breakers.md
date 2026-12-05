# Third-Party Clients with Timeouts, Retries & Circuit Breakers

> **Intent:** Isolate every external vendor SDK behind a narrow Gateway port with explicit connect/read timeouts, keyed-idempotent retries (`429`/`502`/`503`/`504`) with jitter, a per-vendor Circuit Breaker, and a concurrency Bulkhead.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Layers and Interfaces](../00-foundations/00-layers-and-interfaces.md), [Sending Webhooks](./01-sending-webhooks.md) |
| **Datastores** | In-Memory per-process / Redis (optional shared breaker state) |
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
Every production API depends on external vendors: Stripe for payments, Twilio for SMS, SendGrid for email, or an LLM/KYC provider. When one of those vendors degrades—dropping TCP packets, returning `503 Service Unavailable`, or taking 30 seconds to respond—a naive integration drags your entire API down with it:
- **Thread/socket starvation:** Hanging 30-second requests pile up until your Node.js/worker pool runs out of memory or file descriptors, taking down unrelated endpoints like `/healthz` and `/login`.
- **Retry amplification & double charges:** Retrying a non-idempotent `POST /charges` after a read timeout charges the customer twice.
- **Thundering herd during vendor recovery:** Blindly retrying every failed request without a circuit breaker keeps hammering a struggling vendor.

## 2. The Naive Approach (and Why It Fails)
```js
// Naive: Raw vendor SDK called directly in service with no timeout, unsafe retries, no breaker
import Stripe from "stripe";
const stripe = new Stripe(process.env.STRIPE_KEY);

export async function chargeCustomer(orderId, amountCents, customerId) {
  // BUG 1: Leaks Stripe SDK types across the codebase (hard to test/swap)
  // BUG 2: No explicit per-attempt timeout or concurrency bulkhead
  // BUG 3: Retrying without an idempotencyKey risks double-charging on timeout!
  for (let i = 0; i < 3; i++) {
    try {
      return await stripe.charges.create({ amount: amountCents, currency: "usd", customer: customerId });
    } catch (err) {
      // BUG 4: Retries 400 Bad Request / 402 Card Declined just like 503!
      if (i === 2) throw err;
    }
  }
}
```
**Why it fails:**
1. **Double charges:** If attempt 1 succeeds at Stripe but times out on the response, attempt 2 creates a second charge because no `idempotencyKey` was sent.
2. **Wasted retries on `4xx`:** Retrying `400` or `402 Card Declined` wastes latency and quota.
3. **No Circuit Breaker or Bulkhead:** If Stripe is down for 5 minutes, 1,000 incoming checkouts each wait for 3 sequential timeouts, exhausting all server connections.

## 3. Forces and Constraints
- **Gateway Interface (Ports & Adapters):** Services depend on a narrow domain port (`PaymentGateway.charge({ orderId, amountCents, idempotencyKey })`), never importing vendor SDKs directly.
- **Explicit Connect + Read Timeouts:** Never rely on OS defaults (which can be 60–120s). Bound each attempt (e.g., 1s connect, 3s read).
- **Retry Only Idempotent / Keyed Transient Errors:** Retry *only* `429`, `502`, `503`, `504`, or network errors—and **only** when the request is `GET`/`HEAD` or carries an `Idempotency-Key`. Respect `Retry-After` on `429`.
- **Per-Vendor Circuit Breaker + Bulkhead:** Trip the breaker `OPEN` after consecutive failures (failing fast in < 1 ms), probe via `HALF_OPEN` after cooldown, and cap max in-flight concurrent calls per vendor (Bulkhead) so one slow vendor cannot starve the rest of the process.

## 4. The Pattern
Wrap every external vendor client in a **Resilient Gateway Adapter** composed of four nested defenses:
1. **Bulkhead:** Caps concurrent in-flight calls to Vendor X (e.g., `maxConcurrent = 20`); rejects excess immediately.
2. **Circuit Breaker:** State machine (`CLOSED -> OPEN -> HALF_OPEN -> CLOSED`) per vendor.
3. **Retry with Backoff + Jitter:** Retries only `429`, `502`, `503`, `504` (or `ETIMEDOUT`) when `idempotencyKey` is present or method is safe.
4. **Timeout:** `AbortSignal.timeout(attemptTimeoutMs)` on every individual HTTP attempt.

```mermaid
flowchart LR
    Svc["Domain Service"] -->|"Port: PaymentGateway"| GW["Resilient Gateway Adapter"]
    GW --> BH{"Bulkhead (In-Flight < Max?)"}
    BH -->|"Full"| FastFail["Fail Fast (503 Bulkhead Full)"]
    BH -->|"Slot Acquired"| CB{"Circuit Breaker State"}
    CB -->|"OPEN"| FastFailCB["Fail Fast (503 Breaker Open)"]
    CB -->|"CLOSED / HALF_OPEN"| Retry["Retry Loop (429/502/503/504 + Idempotency-Key)"]
    Retry --> Timeout["HTTP Call (Connect + Read Timeout)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE PaymentGateway
    FUNCTION charge(orderId, amountCents, idempotencyKey) -> Result<ChargeId, GatewayError>
END INTERFACE

CLASS ResilientGateway
    FIELDS maxConcurrent, breakerState, failureCount, openUntilMs, clock

    FUNCTION execute(isIdempotent, idempotencyKey, fn)
        IF inFlight >= maxConcurrent THEN RETURN Err("BULKHEAD_REJECTED")
        IF breakerState == "OPEN" AND clock.nowMs() < openUntilMs THEN RETURN Err("CIRCUIT_OPEN")
        IF breakerState == "OPEN" THEN breakerState = "HALF_OPEN"

        increment inFlight
        TRY
            FOR attempt = 0 TO maxRetries
                res = callWithTimeout(fn, timeoutMs = 3000)
                IF res.ok THEN
                    resetBreaker()
                    RETURN Ok(res.value)
                END IF
                IF NOT isRetryableStatus(res.status) OR (NOT isIdempotent AND NOT idempotencyKey) THEN
                    RETURN Err(res.error)
                END IF
                sleep(backoffWithJitter(attempt, res.retryAfterMs))
            END FOR
            recordBreakerFailure()
            RETURN Err("UPSTREAM_UNAVAILABLE")
        FINALLY
            decrement inFlight
        END TRY
    END FUNCTION
END CLASS
```

### Clean JavaScript Implementation
```js
const RETRYABLE_STATUSES = new Set([429, 502, 503, 504]);

export class ResilientVendorClient {
  constructor({
    name,
    timeoutMs = 3000,
    maxRetries = 2,
    maxConcurrent = 20,
    failureThreshold = 5,
    cooldownMs = 15_000,
    clock = { now: () => new Date() },
    sleep = (ms) => new Promise((r) => setTimeout(r, ms)),
    rng = Math.random,
  }) {
    this.name = name;
    this.timeoutMs = timeoutMs;
    this.maxRetries = maxRetries;
    this.maxConcurrent = maxConcurrent;
    this.failureThreshold = failureThreshold;
    this.cooldownMs = cooldownMs;
    this.clock = clock;
    this.sleep = sleep;
    this.rng = rng;

    this.inFlight = 0;
    this.state = "CLOSED"; // CLOSED | OPEN | HALF_OPEN
    this.consecutiveFailures = 0;
    this.openUntilMs = 0;
  }

  async execute({ idempotencyKey, isSafeMethod = false }, operationFn) {
    if (this.inFlight >= this.maxConcurrent) {
      return { ok: false, error: { code: "BULKHEAD_FULL", vendor: this.name } };
    }

    const nowMs = this.clock.now().getTime();
    if (this.state === "OPEN") {
      if (nowMs < this.openUntilMs) {
        return { ok: false, error: { code: "CIRCUIT_OPEN", vendor: this.name } };
      }
      this.state = "HALF_OPEN";
    }

    this.inFlight += 1;
    try {
      const canRetry = isSafeMethod || Boolean(idempotencyKey);

      for (let attempt = 0; attempt <= this.maxRetries; attempt++) {
        try {
          const signal = AbortSignal.timeout(this.timeoutMs);
          const res = await operationFn({ signal, idempotencyKey });

          if (res.status >= 200 && res.status < 300) {
            this.#recordSuccess();
            return { ok: true, value: res.body };
          }

          if (!canRetry || !RETRYABLE_STATUSES.has(res.status) || attempt === this.maxRetries) {
            if (res.status >= 500 || res.status === 429) this.#recordFailure();
            return { ok: false, error: { code: "UPSTREAM_ERROR", status: res.status, vendor: this.name } };
          }

          const delayMs = this.#computeDelayMs(attempt, res.retryAfterSec);
          await this.sleep(delayMs);
        } catch (err) {
          // Network/timeout error (AbortError, ECONNRESET, ETIMEDOUT)
          if (!canRetry || attempt === this.maxRetries) {
            this.#recordFailure();
            return { ok: false, error: { code: "UPSTREAM_TIMEOUT", vendor: this.name, detail: err.message } };
          }
          await this.sleep(this.#computeDelayMs(attempt));
        }
      }
    } finally {
      this.inFlight -= 1;
    }
  }

  #computeDelayMs(attempt, retryAfterSec) {
    if (retryAfterSec && Number.isFinite(retryAfterSec)) {
      return Math.min(10_000, retryAfterSec * 1000);
    }
    const base = 200 * 2 ** attempt;
    return Math.floor(base * (0.5 + 0.5 * this.rng()));
  }

  #recordSuccess() {
    this.state = "CLOSED";
    this.consecutiveFailures = 0;
  }

  #recordFailure() {
    this.consecutiveFailures += 1;
    if (this.state === "HALF_OPEN" || this.consecutiveFailures >= this.failureThreshold) {
      this.state = "OPEN";
      this.openUntilMs = this.clock.now().getTime() + this.cooldownMs;
    }
  }
}
```

### Step-by-Step Explanation
1. **Bulkhead First:** Checks `this.inFlight >= this.maxConcurrent` before touching the network. If 20 calls to Stripe are already hung, the 21st fails immediately in < 1 ms instead of queuing unbounded sockets.
2. **Circuit Breaker State Machine:** When `state === "OPEN"` and `nowMs < openUntilMs`, returns `CIRCUIT_OPEN` immediately. Once `cooldownMs` elapses, transitions to `HALF_OPEN` to let a probe request test recovery.
3. **Per-Attempt `AbortSignal.timeout`:** Each attempt gets a fresh timeout (`3000 ms`), ensuring a single hung TCP read never blocks indefinitely.
4. **Safe Retry Guard (`canRetry`):** Only retries `429`, `502`, `503`, `504`, or network timeouts if `isSafeMethod === true` (`GET`) or an `idempotencyKey` is supplied. Non-transient `400`/`402`/`404` errors fail immediately without tripping the breaker.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant Svc as CheckoutService
    participant GW as ResilientVendorClient
    participant V as External Payment API

    Svc->>GW: execute({ idempotencyKey: "ord_1" }, fn)
    GW->>GW: Bulkhead OK (1/20) + Breaker CLOSED
    GW->>V: POST /charges (Idempotency-Key: ord_1, timeout 3s)
    V-->>GW: 503 Service Unavailable
    GW->>GW: 503 is retryable + idempotencyKey present -> sleep(jitter)
    GW->>V: POST /charges (Idempotency-Key: ord_1, timeout 3s)
    V-->>GW: 200 OK { chargeId: "ch_99" }
    GW->>GW: #recordSuccess() -> Breaker CLOSED, inFlight--
    GW-->>Svc: { ok: true, value: { chargeId: "ch_99" } }
```

## 7. Data Model & Constraints Required
Circuit breakers and bulkheads are typically **per-process in-memory** state (zero external DB latency), optionally backed by a per-vendor configuration:
```text
VendorClientConfig {
  name: "stripe",
  connectTimeoutMs: 1000,
  readTimeoutMs: 3000,
  maxRetries: 2,
  maxConcurrent: 20,        // Bulkhead limit
  failureThreshold: 5,      // Consecutive 5xx/timeouts to trip OPEN
  cooldownMs: 15000         // Time before HALF_OPEN probe
}
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (No Timeout, Blind Retries, No Breaker):**
| Step | Vendor Status | Incoming Checkout Requests (100/s) | Server Outcome |
| :--- | :--- | :--- | :--- |
| 1 | Hanging (30s timeout) | 100 requests pile up waiting 30s * 3 retries = 90s | 9,000 open sockets; Node process OOMs; `/healthz` fails! |
| 2 | Returns `504` after charging | Retries without `Idempotency-Key` | Customer charged twice! |

**Fixed (Bulkhead + Circuit Breaker + Keyed Retries + 3s Timeout):**
| Step | Vendor Status | Incoming Checkout Requests (100/s) | Server Outcome |
| :--- | :--- | :--- | :--- |
| 1 | Hanging (> 3s) | First 20 hit Bulkhead cap; 5 fail at 3s -> Breaker trips `OPEN` | Remaining 80/s fail fast in < 1 ms (`503`); `/healthz` & other APIs stay 100% healthy! |
| 2 | Recovers after 15s | `HALF_OPEN` probe succeeds | Breaker returns to `CLOSED`; normal traffic resumes. |

## 9. Round Trips, Locks & Consistency Level
- **Round trips:** 1 external HTTP round trip on happy path; 0 external round trips when `OPEN` or `BULKHEAD_FULL`.
- **Locking / Isolation:** Single-threaded JS event loop makes `inFlight` and `state` updates atomic with zero mutexes.
- **Consistency:** Circuit breaker state is per-instance (eventual convergence across pods is usually ideal—each pod independently protects itself without adding a Redis dependency to the hot path).

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **`400`/`404` tripping the Circuit Breaker** | Bad user input (e.g., invalid zip code) opens the breaker for all users! | Only count `5xx`, `429`, and network/timeout errors toward `consecutiveFailures`. |
| **Retry budget / total request timeout exceeded** | 3 attempts * 3s + backoff = 12s exceeds the caller's 8s HTTP gateway timeout. | Bound total deadline (`overallTimeoutMs`) across all retries, not just per-attempt timeout. |
| **Half-open thundering herd** | 50 concurrent requests arrive the exact millisecond `openUntilMs` expires. | In `HALF_OPEN`, allow only 1 probe in flight while others fail fast until the probe resolves. |
| **DNS lookup hanging** | `AbortSignal.timeout` covers connect+read in Node `fetch`, but older HTTP agents may hang on DNS. | Use `undici` / Node 20+ `fetch` with `AbortSignal.timeout` and explicit `connectTimeout`. |

## 11. Security & Privacy Notes
- **Never log `Authorization` headers or `apiKey`s** in retry/breaker error logs.
- **Separate credentials per environment** and inject them only inside the Gateway Adapter—never pass vendor API keys into Services.

## 12. Datastore Variants
| Scope / Store | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **In-Memory (Per-Pod)** | JS class fields (`inFlight`, `state`, `openUntilMs`) | Zero latency, zero SPOF; preferred default for bulkheads and breakers. |
| **Redis (Shared Breaker)** | `SET breaker:<vendor>:open 1 EX 15` / `INCR` sliding window | Adds a Redis round trip to every vendor call; only use if global cross-pod coordination is strictly required (e.g., vendor rate-limit `429` pause). |
| **PostgreSQL / SQLite** | Not recommended for hot-path breakers | Too slow for per-request circuit state; use SQL only for durable **Outbox** retries. |
| **Client State (Frontend)** | Per-endpoint backoff + abort controller (`AbortSignal.timeout`) | Always cancel superseded `GET` searches when user types a new query. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Retryable `503` with `idempotencyKey` | Mock vendor returns `503`, then `200` | Retries once with jitter, returns `{ ok: true }`. |
| Non-idempotent `POST` timeout | `idempotencyKey: undefined`, `isSafeMethod: false` | Does NOT retry on `503`/timeout; returns failure immediately. |
| Circuit breaker trips `OPEN` | 5 consecutive `503`s | 6th call returns `CIRCUIT_OPEN` with 0 calls to mock vendor. |
| Half-open recovery | Advance fake `Clock` by `15_001 ms`, mock returns `200` | Probe runs, succeeds, breaker transitions back to `CLOSED`. |
| Bulkhead saturation | Hold 20 concurrent calls pending, send 21st | 21st immediately returns `BULKHEAD_FULL`. |

## 14. When NOT to Use It
- **Async background jobs with durable queues:** If a webhook/email worker can simply nack the message back to SQS/Outbox with exponential backoff, a long in-process retry sleep blocks the worker slot unnecessarily—keep retries short or defer to the queue.

## 15. Related Patterns
- [Layers and Interfaces](../00-foundations/00-layers-and-interfaces.md)
- [Sending Webhooks](./01-sending-webhooks.md)
- [Polling vs Push](./03-polling-vs-push.md)
- [Retries, Backoff, Jitter, and Dead Letters](../../async-and-caching/01-queues-and-workers/02-retries-backoff-jitter-and-dead-letters.md)

## 16. Interview Questions
<details>
<summary>1. Why should you never retry a `POST` request on timeout unless you have an `Idempotency-Key`?</summary>
A read timeout means you do not know whether the vendor processed the request or not—the request may have succeeded on the vendor's server while the response packet was dropped. Retrying without an `Idempotency-Key` causes duplicate charges, duplicate orders, or duplicate emails.
</details>

<details>
<summary>2. What is the difference between a Circuit Breaker and a Bulkhead?</summary>
A **Bulkhead** limits the maximum number of concurrent in-flight calls to a dependency (bounding resource consumption even when the dependency is just slow, not erroring). A **Circuit Breaker** stops sending requests altogether for a cooldown period once failure rates cross a threshold.
</details>

<details>
<summary>3. Why shouldn't `400 Bad Request` or `404 Not Found` trip a Circuit Breaker?</summary>
`400` and `404` indicate client/input errors, not vendor health degradation. If one user submits malformed input 5 times in a row and trips the breaker, every healthy user is blocked from using the vendor.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Enforce a Single Probe in `HALF_OPEN` State</summary>

```js
// Track this.halfOpenProbeInFlight = false;
// When transitioning OPEN -> HALF_OPEN:
if (this.halfOpenProbeInFlight) {
  return { ok: false, error: { code: "CIRCUIT_OPEN", vendor: this.name } };
}
this.halfOpenProbeInFlight = true;
// Reset this.halfOpenProbeInFlight = false inside finally { ... }
```
</details>

## 18. Summary
- Wrap every external SDK behind a narrow **Gateway interface** (Ports & Adapters).
- Set explicit **connect + read timeouts** per attempt.
- Retry **only idempotent/keyed transient errors** (`429`, `502`, `503`, `504`) with backoff + jitter.
- Protect your process with a per-vendor **Circuit Breaker** and **Bulkhead**.

## 19. Further Reading
- [Microsoft Cloud Design Patterns: Circuit Breaker](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)
- [Microsoft Cloud Design Patterns: Bulkhead](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead)

---

**Navigation:** [Previous: Sending Webhooks](./01-sending-webhooks.md) | [Section Index](./README.md) | [Next: Polling vs Push](./03-polling-vs-push.md)
