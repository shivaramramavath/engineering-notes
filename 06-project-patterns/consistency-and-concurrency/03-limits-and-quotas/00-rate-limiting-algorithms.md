# Rate-Limiting Algorithms

> **Intent:** Bound request rates with $O(1)$ per-key state using Token Bucket, Sliding Window Counter, or Leaky Bucket while avoiding fixed-window boundary bursts and returning `429 Too Many Requests` with `Retry-After`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Consistency & Concurrency — Limits and Quotas |
| **Prerequisites** | [Race Condition Catalogue](../00-foundations/00-race-condition-catalogue.md), [Atomicity vs Isolation vs Idempotency](../00-foundations/01-atomicity-vs-isolation-vs-idempotency.md) |
| **Datastores** | Redis, In-Memory, PostgreSQL (low-QPS fallback) |
| **Estimated Time** | 25–35 minutes |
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

APIs and shared downstream services have finite CPU, database connection pools, and third-party vendor quotas. Without rate limiting, a single misbehaving client, retry storm, or credential-stuffing script can saturate workers and cause cascading timeouts for every tenant.

The core challenge is enforcing a strict rate policy across **concurrent, distributed API servers** in **sub-millisecond latency** without:
1. Allowing **2x boundary spikes** at minute/second rollovers.
2. Introducing **check-then-act race conditions** where parallel requests both read "99 of 100 used" and both succeed.
3. Storing unbounded per-request timestamps ($O(N)$ memory per key) for high-volume keys.

---

## 2. The Naive Approach (and Why It Fails)

A common first attempt uses a fixed-window counter with separate `GET` and `INCR` calls:

```js
// NAIVE: Fixed-window check-then-increment with race condition + 2x boundary spike
async function naiveAllowRequest(redis, key, limit, windowSec) {
  const bucket = Math.floor(Date.now() / (windowSec * 1000));
  const redisKey = `rl:${key}:${bucket}`;

  const current = Number((await redis.get(redisKey)) || 0);
  if (current >= limit) {
    return false;
  }

  // Race window: 10 concurrent requests can all read current = 99 and all pass!
  await redis.incr(redisKey);
  await redis.expire(redisKey, windowSec);
  return true;
}
```

### Why It Fails

1. **Check-Then-Act Race (TOCTOU):** Between `GET` and `INCR`, concurrent requests observe the same stale count and all pass, overshooting `limit` by the concurrency factor.
2. **2x Boundary Burst:** Even with atomic `INCR`, a fixed window of `100 req/min` lets a client send `100` requests at `12:00:59` and another `100` requests at `12:01:00` — **200 requests in 2 seconds**, overwhelming downstream capacity.
3. **Missing `Retry-After` Contract:** Returning `false` without `429 Too Many Requests` and a `Retry-After` header encourages aggressive client retry loops that worsen the load spike.
4. **Expire Race:** If the process crashes between `INCR` and `EXPIRE`, the key leaks permanently without a TTL.

---

## 3. Forces and Constraints

| Algorithm | Burst Support | State Size | Best For |
| :--- | :--- | :--- | :--- |
| **Token Bucket** | Controlled bursts up to `capacity` | $O(1)$ per key | General APIs |
| **Sliding Window Counter** | Smooth across window edges | $O(1)$ per key | Eliminating fixed-window 2x boundary spikes |
| **Leaky Bucket** | Smooths output to constant rate | $O(\text{queue})$ | Downstream protection |

- **Latency Budget:** Rate limiting runs on the hot path of *every* request; it must complete in **1 Redis round trip** (or local memory + async sync).
- **Clock Skew:** Distributed app servers have slight clock drift; timestamp calculations should use **Redis server `TIME`** or monotonic server-side logic inside the atomic script.
- **Standard HTTP Semantics:** Always return **`429 Too Many Requests`** + `Retry-After` header (in integer seconds) when throttled, plus `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`.

---

## 4. The Pattern

Choose the algorithm that matches your traffic shape and execute the **read, refill/weight, check, and update** atomically in a single datastore operation:

- **Token Bucket:** Store `(tokens, last_refill_ms)` per key. On each request, compute `elapsed = now - last_refill_ms`, add `elapsed * refill_rate` capped at `capacity`, and if `tokens >= cost`, decrement `tokens -= cost` and allow.
- **Sliding Window Counter:** Store two adjacent fixed-window counters (`prev_count`, `curr_count`). Compute a weighted estimate: `estimated = prev_count * (1 - elapsed_ratio) + curr_count`. If `estimated + cost <= limit`, increment `curr_count`.
- **Leaky Bucket:** Enqueue requests into a bounded FIFO queue of size `capacity` drained at a constant `drain_rate`; reject with `429` when the queue is full.

```mermaid
flowchart TD
    A["Incoming Request (key, cost)"] --> B{"Atomic Script in Redis"}
    B --> C["Compute elapsed = now - last_refill_ms"]
    C --> D["tokens = min(capacity, tokens + elapsed * refill_rate)"]
    D --> E{"tokens >= cost?"}
    E -- Yes --> F["tokens = tokens - cost\nPersist (tokens, now) with TTL"]
    F --> G["Allow Request\nSet X-RateLimit-Remaining"]
    E -- No --> H["Compute retryAfterSec =\nceil((cost - tokens) / refill_rate)"]
    H --> I["Reject: 429 Too Many Requests\nSet Retry-After header"]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION allowTokenBucket(key, capacity, refillRatePerSec, cost):
  ATOMICALLY IN DATASTORE:
    nowMs = DATASTORE_TIME_MS()
    state = GET(key)
    IF state IS NULL:
      tokens = capacity
      lastRefillMs = nowMs
    ELSE:
      elapsedSec = MAX(0, (nowMs - state.lastRefillMs) / 1000.0)
      tokens = MIN(capacity, state.tokens + elapsedSec * refillRatePerSec)
      lastRefillMs = nowMs

    IF tokens >= cost:
      tokens = tokens - cost
      SET(key, { tokens, lastRefillMs }, TTL = CEIL(capacity / refillRatePerSec) * 2)
      RETURN { allowed: TRUE, remaining: FLOOR(tokens), retryAfterSec: 0 }
    ELSE:
      deficit = cost - tokens
      retryAfterSec = CEIL(deficit / refillRatePerSec)
      SET(key, { tokens, lastRefillMs }, TTL = CEIL(capacity / refillRatePerSec) * 2)
      RETURN { allowed: FALSE, remaining: 0, retryAfterSec }
```

### Clean JavaScript Implementation

```js
// Atomic Redis Lua script for Token Bucket (1 round trip, uses Redis server TIME)
const TOKEN_BUCKET_LUA = `
  local key = KEYS[1]
  local capacity = tonumber(ARGV[1])
  local refill_rate = tonumber(ARGV[2])
  local cost = tonumber(ARGV[3])

  local t = redis.call('TIME')
  local now_ms = (tonumber(t[1]) * 1000) + math.floor(tonumber(t[2]) / 1000)

  local data = redis.call('HMGET', key, 'tokens', 'last_ms')
  local tokens = tonumber(data[1])
  local last_ms = tonumber(data[2])

  if tokens == nil or last_ms == nil then
    tokens = capacity
    last_ms = now_ms
  else
    local elapsed_sec = math.max(0, (now_ms - last_ms) / 1000.0)
    tokens = math.min(capacity, tokens + (elapsed_sec * refill_rate))
    last_ms = now_ms
  end

  local allowed = 0
  local retry_after_sec = 0

  if tokens >= cost then
    tokens = tokens - cost
    allowed = 1
  else
    local deficit = cost - tokens
    retry_after_sec = math.ceil(deficit / refill_rate)
  end

  local ttl_sec = math.max(1, math.ceil((capacity / refill_rate) * 2))
  redis.call('HSET', key, 'tokens', tostring(tokens), 'last_ms', tostring(last_ms))
  redis.call('EXPIRE', key, ttl_sec)

  return { allowed, math.floor(tokens), retry_after_sec }
`;

/**
 * Enforce a Token Bucket rate limit in 1 atomic Redis round trip.
 *
 * @param {object} redis - Redis client supporting .eval(script, numKeys, ...args)
 * @param {string} key - Rate-limit bucket key (e.g. "rl:tb:user:42")
 * @param {{ capacity: number, refillRatePerSec: number, cost?: number }} opts
 */
export async function checkTokenBucket(redis, key, { capacity, refillRatePerSec, cost = 1 }) {
  const [allowedInt, remaining, retryAfterSec] = await redis.eval(
    TOKEN_BUCKET_LUA,
    1,
    key,
    String(capacity),
    String(refillRatePerSec),
    String(cost)
  );

  return {
    allowed: allowedInt === 1,
    remaining: Number(remaining),
    retryAfterSec: Number(retryAfterSec),
  };
}

/**
 * Express/Fastify-style HTTP middleware returning 429 + Retry-After on rejection.
 */
export function rateLimitMiddleware(redis, options) {
  return async function handleRateLimit(req, res, next) {
    const key = options.keyGenerator(req);
    const result = await checkTokenBucket(redis, key, options);

    res.setHeader('X-RateLimit-Limit', String(options.capacity));
    res.setHeader('X-RateLimit-Remaining', String(result.remaining));

    if (!result.allowed) {
      res.setHeader('Retry-After', String(result.retryAfterSec));
      return res.status(429).json({
        error: 'Too Many Requests',
        retryAfterSeconds: result.retryAfterSec,
      });
    }

    return next();
  };
}
```

### Step-by-Step Explanation

1. **Single-Thread Atomic Execution (`TOKEN_BUCKET_LUA`):** Redis executes Lua scripts atomically from start to finish. No other client command can interleave between `HMGET` and `HSET`, eliminating check-then-act races.
2. **Authoritative Clock (`redis.call('TIME')`):** Using Redis's own clock prevents negative `elapsed_sec` or uneven refill rates caused by clock skew across Node.js app instances.
3. **Continuous Refill (`tokens + elapsed_sec * refill_rate`):** Instead of resetting counters on discrete minute boundaries, tokens refill continuously and cap at `capacity`, allowing controlled bursts up to `capacity` while enforcing the long-term `refill_rate`.
4. **Self-Cleaning TTL (`ceil((capacity / refill_rate) * 2)`):** Once a bucket sits idle long enough to refill twice over, its state is identical to a fresh bucket, so expiring the key keeps Redis memory bounded.
5. **Actionable `429` Response:** When `tokens < cost`, the script computes the exact `retryAfterSec` needed to accumulate the missing tokens and sets `Retry-After` so well-behaved clients back off accurately.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant C1 as Client A
    participant C2 as Client B (Concurrent)
    participant API as API Gateway / Middleware
    participant R as Redis (Single-Threaded Lua)

    C1->>API: POST /v1/orders
    C2->>API: POST /v1/orders
    API->>R: EVAL TOKEN_BUCKET_LUA (key, cap=10, rate=2/s, cost=1)
    Note over R: Serialized: tokens=1 -> 0, allowed=1
    R-->>API: [1, 0, 0]
    API-->>C1: 200 OK (X-RateLimit-Remaining: 0)

    API->>R: EVAL TOKEN_BUCKET_LUA (key, cap=10, rate=2/s, cost=1)
    Note over R: Serialized: tokens=0 < 1 -> denied, retryAfter=1s
    R-->>API: [0, 0, 1]
    API-->>C2: 429 Too Many Requests (Retry-After: 1)
```

---

## 7. Data Model & Constraints Required

### Redis Key Schema (Token Bucket)

```redis
# Hash per rate-limit key; O(1) memory per active key
HSET rl:tb:api_key:ak_91f tokens "7.42" last_ms "1733412000123"
EXPIRE rl:tb:api_key:ak_91f 120
```

### Redis Key Schema (Sliding Window Counter)

```redis
# Two adjacent fixed-window integer counters per key; O(1) memory
# Window size = 60s -> bucket = floor(now_sec / 60)
INCRBY rl:swc:api_key:ak_91f:28890200 1
EXPIRE rl:swc:api_key:ak_91f:28890200 120
```

### PostgreSQL Fallback Schema (Low-QPS / No-Redis Environments)

```sql
CREATE TABLE rate_limit_buckets (
  bucket_key      TEXT PRIMARY KEY,
  tokens          DOUBLE PRECISION NOT NULL CHECK (tokens >= 0),
  last_refill_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  expires_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rate_limit_buckets_expires_at ON rate_limit_buckets (expires_at);
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: Limit = `100` requests/minute (`capacity = 100`, `refillRate = 100 / 60 ≈ 1.667 req/s`). Client sends **100 requests at `t = 59.9s`** and **100 requests at `t = 60.1s`**.

### Naive Fixed-Window Counter

| Time | Window Key | Count Before | Decision | Count After | Requests in Last 0.2s |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `59.9s` (100 reqs) | `rl:k:0` | `0` → `99` | All 100 **Allowed** | `100` | `100` |
| `60.1s` (100 reqs) | `rl:k:1` | `0` → `99` | All 100 **Allowed** | `100` | **`200` (2x Spike!)** |

### Fixed: Sliding Window Counter (`prev_count = 100`, `elapsed_ratio = 0.1/60 = 0.00167`)

| Time | `prev_count` | `curr_count` | Weighted Estimate | Decision |
| :--- | :--- | :--- | :--- | :--- |
| `59.9s` (100 reqs) | `0` | `0` → `99` | `0 * 0.0017 + 99 = 99` | All 100 **Allowed** |
| `60.1s` (Req #101) | `100` | `0` | `100 * (1 - 0.00167) + 0 = 99.83` | `99.83 + 1 = 100.83 > 100` → **`429 Too Many Requests`** |

---

## 9. Round Trips, Locks & Consistency Level

- **Network Round Trips:** **1** Redis `EVAL` (or `EVALSHA` after script caching) per request.
- **Locking:** Zero explicit locks in Redis because Lua script execution is single-threaded and atomic. In PostgreSQL, `INSERT ... ON CONFLICT (bucket_key) DO UPDATE` acquires a row-level lock on `bucket_key` for microseconds.
- **Consistency Level:** Linearizable per key on a single Redis primary. Under Redis Cluster async replication, a primary failover can lose the last few milliseconds of counter increments (fail-open or minor drift).

---

## 10. Failure Modes & Edge Cases

1. **Redis Outage / Timeout:** Decide explicitly between **fail-open** (allow traffic + emit alert, best for availability-critical login/checkout) and **fail-closed** (return `503` or local in-memory fallback limiter, best for expensive AI/SMS endpoints).
2. **Floating-Point Precision in Lua:** Repeated small refills in Token Bucket can leave `tokens = 0.999999999` when `cost = 1`. Clamp or use integer millitokens (`tokens * 1000`) when exact integer accounting is required.
3. **Zero or Negative `cost`:** Validate `cost > 0` and `cost <= capacity` before calling Redis; otherwise a request with `cost > capacity` can *never* succeed and will loop `429` forever.
4. **Redis Cluster `CROSSSLOT` Error:** If a Lua script touches multiple keys (e.g., `prev_key` and `curr_key` in Sliding Window Counter), wrap the shared identifier in hash tags `{user:42}` so both keys map to the same hash slot.
5. **Clock Jump / NTP Step:** `math.max(0, now_ms - last_ms)` prevents negative elapsed time from subtracting tokens if a host clock steps backward.

---

## 11. Security & Privacy Notes

- **Do Not Trust Client-Supplied Rate-Limit Headers:** Never key buckets off unvalidated headers; derive keys from verified auth context or trusted proxy IPs.
- **Hash Sensitive Keys:** Avoid storing raw email addresses or API secrets in Redis key names (`rl:tb:email:alice@example.com`). Hash them with HMAC-SHA256 or use opaque `user_id` / `api_key_id` values so a Redis `KEYS`/`SCAN` dump does not leak PII.
- **Rate-Limit Bypass via Cost Manipulation:** Never allow clients to specify `cost` in request parameters without server-side validation.

---

## 12. Datastore Variants

| Datastore | Implementation Strategy | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Redis** | Single-round-trip Lua `EVALSHA` on Hash (`tokens`, `last_ms`) | Sub-ms latency, atomic, built-in `EXPIRE` | Single-primary failover can drop recent state |
| **PostgreSQL** | `INSERT ... ON CONFLICT (bucket_key) DO UPDATE` with `EXTRACT(EPOCH FROM NOW() - last_refill_at)` | Zero extra infrastructure, ACID | Higher latency (1–5ms), row lock contention on hot keys |
| **MySQL** | `INSERT ... ON DUPLICATE KEY UPDATE` inside transaction or `SELECT ... FOR UPDATE` | Familiar SQL | Row contention and deadlocks under high QPS |
| **SQLite** | `BEGIN IMMEDIATE` + `UPDATE` (single-writer) | Great for single-node edge/CLI tools | Global write lock serializes all keys |
| **MongoDB / DynamoDB** | `findOneAndUpdate` / `UpdateItem` with `ConditionExpression` | Managed scaling | Cannot easily compute dynamic elapsed refill without read-modify-write or OCC retry |
| **Client State** | Token bucket in browser/SDK before sending requests | Prevents self-inflicted `429` storms | Never a security boundary; easily bypassed |

---

## 13. Test Checklist

- [ ] **Burst Limit:** Send `capacity` concurrent requests simultaneously; verify exactly `capacity` succeed and the `(capacity + 1)`-th returns `429` with `Retry-After >= 1`.
- [ ] **Refill Accuracy:** Exhaust the bucket, wait `1 / refillRatePerSec` seconds, and verify 1 request succeeds.
- [ ] **Boundary Spike Prevention (Sliding Window):** Send `limit` requests at `t = 59.9s` and `1` request at `t = 60.1s`; verify the request at `60.1s` is rejected with `429`.
- [ ] **TTL Cleanup:** Verify Redis key has a positive `TTL` (`PTTL > 0`) after both allowed and rejected requests.
- [ ] **Redis Failure Mode:** Simulate Redis connection timeout and verify configured fail-open or fallback behavior triggers without unhandled promise rejections.

---

## 14. When NOT to Use It

- **Hard Billing / Monetary Quotas:** Rate limiters with Redis TTLs or async replication are approximate; use ACID database quotas for billable usage ([Quota and Credit Systems](./02-quota-and-credit-systems.md)).
- **Preventing Duplicate Side Effects:** Rate limiting slows down retries, it does not deduplicate them; use [Idempotency Keys End-to-End](../01-idempotency/00-idempotency-keys-end-to-end.md).
- **DDoS Layer-3/4 Floods:** Application-level Redis rate limiting still consumes app server sockets and TLS handshakes; mitigate volumetric floods at the CDN/WAF edge first.

---

## 15. Related Patterns

- [Per-User and Per-IP Limits](./01-per-user-and-per-ip-limits.md) — Choosing safe bucket keys for unauthenticated vs authenticated routes.
- [Quota and Credit Systems](./02-quota-and-credit-systems.md) — Enforcing hard billing/monthly caps in SQL.
- [Idempotency Keys End-to-End](../01-idempotency/00-idempotency-keys-end-to-end.md) — Handling safe retries after `429` or timeouts.
- [Lock-Free Alternatives](../02-locking/04-lock-free-alternatives.md) — Why atomic single-statement updates beat explicit locks.

---

## 16. Interview Questions

1. **Why does a Fixed Window Counter suffer from a 2x burst problem, and how does Sliding Window Counter solve it in $O(1)$ space?**
   <details><summary>Answer</summary>
   In a Fixed Window Counter, counters reset abruptly at window boundaries (e.g., `:00` seconds). A client can send 100% of its quota at `00:59` and another 100% at `01:00`, achieving 2x the allowed rate in 2 seconds. A Sliding Window Counter keeps only two integers (`prev_count` and `curr_count`) and weights `prev_count` by `(1 - elapsed_fraction_of_current_window)`, smoothing the transition across the boundary in $O(1)$ space.
   </details>

2. **When would you choose Token Bucket over Leaky Bucket?**
   <details><summary>Answer</summary>
   Choose Token Bucket for user-facing APIs where short bursts (e.g., loading a dashboard with 10 parallel API calls) should be served immediately as long as the average rate stays within `refill_rate`. Choose Leaky Bucket when protecting a brittle downstream system (like a legacy payment processor or printer queue) that requires a strictly constant output rate with zero bursts.
   </details>

3. **Why must Token Bucket read-refill-decrement run inside a Redis Lua script instead of `GET` + `SET` in application code?**
   <details><summary>Answer</summary>
   With separate `GET` and `SET` calls, two concurrent requests read the same `tokens` value, both compute `tokens - 1`, and both write back, causing a lost update that allows twice as many requests. A Lua script executes atomically on Redis's single-threaded event loop in 1 round trip.
   </details>

---

## 17. Exercises

1. **Implement Sliding Window Counter in Redis Lua:** Write a Lua script using hash-tagged keys (`{id}:prev`, `{id}:curr`) that computes the weighted count and returns `[allowed, remaining, retryAfterSec]`.
2. **Add Cost-Weighted Endpoints:** Update `rateLimitMiddleware` so `GET /search` costs `1` token while `POST /export` costs `10` tokens, and test that `POST /export` is rejected if `tokens = 5` while `GET /search` still succeeds.
3. **Graceful Degradation:** Wrap `checkTokenBucket` in a circuit breaker that falls back to an in-memory per-process Token Bucket (with `capacity / instanceCount`) if Redis fails 3 times in 5 seconds.

---

## 18. Summary

- Use **Token Bucket** for general APIs needing controlled bursts, **Sliding Window Counter** to eliminate 2x boundary spikes in $O(1)$ space, and **Leaky Bucket** to smooth downstream traffic.
- Execute read, refill, check, and write **atomically in 1 Redis Lua round trip** using Redis server `TIME`.
- Always reject throttled requests with **`429 Too Many Requests`** and an accurate **`Retry-After`** header.

---

## 19. Further Reading

- Stripe Engineering: *Scaling your API with rate limiters* (Token Bucket & Sliding Window in Redis)
- Cloudflare Blog: *How we built rate limiting capable of scaling to millions of domains*
- IETF RFC 6585 / RFC 9110: *HTTP `429 Too Many Requests` and `Retry-After` Semantics*

---
**Navigation:** Previous: — | [Section Index](./README.md) | [Next: Per-User and Per-IP Limits](./01-per-user-and-per-ip-limits.md)
