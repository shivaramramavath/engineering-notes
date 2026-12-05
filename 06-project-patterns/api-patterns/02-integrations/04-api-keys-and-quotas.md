# API Keys and Quotas

> **Intent:** Issue structured `<prefix>_<keyId>_<secret>` API keys storing only `SHA-256(secret)`, verify with constant-time comparison, and enforce scopes alongside atomic Redis per-key rate limits (`429` + `Retry-After`) and monthly quota floors.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [API Keys & S2S Auth](../../auth/10-advanced-flows/01-api-keys-and-service-to-service-auth.md), [Status Code Decision Table](../00-foundations/04-status-code-decision-table.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite for key metadata), Redis (rate limits & monthly quotas) |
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
B2B APIs and developer platforms issue API keys so customers' servers and scripts can authenticate without interactive OAuth logins. Three things break when API keys and quotas are implemented naively:
1. **Plaintext keys in the database:** Storing raw API keys in SQL means a single read-only SQL injection or leaked DB backup compromises every customer's integration.
2. **Slow hashing (`bcrypt`/`argon2`) on every API call:** Using `bcrypt` for high-throughput API keys burns 100 ms of CPU per request, limiting a core to 10 RPS! (High-entropy random API keys only need `SHA-256`, unlike low-entropy user passwords.)
3. **Race conditions in rate limits & quotas:** Checking `SELECT monthly_usage FROM keys` then `UPDATE` lets burst traffic blow past monthly quotas and hammer downstream databases.

## 2. The Naive Approach (and Why It Fails)
```js
// Naive: Plaintext key lookup + non-atomic rate/quota check
export async function authenticateApiKey(req, res, db) {
  const rawKey = req.headers["x-api-key"];
  // BUG 1: Plaintext key stored in DB! DB leak = total compromise!
  // BUG 2: No prefix/keyId split, so DB cannot look up by keyId + constant-time hash check.
  const { rows } = await db.query("SELECT * FROM api_keys WHERE secret = $1", [rawKey]);
  if (rows.length === 0) return res.status(401).json({ error: "Invalid key" });

  // BUG 3: Check-then-act race on monthly_usage in SQL + no per-second Redis rate limit!
  if (rows[0].monthly_usage >= rows[0].monthly_limit) {
    return res.status(429).json({ error: "Quota exceeded" }); // Missing Retry-After!
  }
  await db.query("UPDATE api_keys SET monthly_usage = monthly_usage + 1 WHERE id = $1", [rows[0].id]);
}
```
**Why it fails:**
1. **Plaintext storage:** Any backup, log, or read-replica leak exposes live secrets.
2. **No `keyId` prefix:** Looking up directly by secret prevents clean key-prefix secret scanning (`sk_live_...`) and forces full-secret indexing.
3. **SQL write contention on every `GET`:** Incrementing `monthly_usage` in Postgres on every read request creates massive row-lock contention and `VACUUM` bloat.

## 3. Forces and Constraints
- **Structured Key Format (`<prefix>_<keyId>_<secret>`):** E.g., `ak_live_k8f29a1b_9d4e...`. The `prefix` enables secret-scanner detection (GitHub Secret Scanning), `keyId` enables O(1) indexed lookup, and `secret` (256-bit random) is hashed with `SHA-256`.
- **Constant-Time Hash Comparison:** Compute `SHA-256(secret)` and compare against `secret_hash` using `crypto.timingSafeEqual`.
- **Scope Enforcement:** Every key carries an explicit allowlist of scopes (`["orders:read", "invoices:write"]`), checked at the route boundary (`403 Forbidden` if missing).
- **Atomic Redis Rate Limit + Monthly Quota:** Enforce short-window rate limits (e.g., 100 req/min) and monthly quota floors atomically in Redis via Lua/pipeline, returning `429 Too Many Requests` + `Retry-After`.

## 4. The Pattern
1. **Issue Once:** Generate `keyId` (8–12 chars) and `secret` (32 random bytes, base64url). Return `<prefix>_<keyId>_<secret>` **once** to the user; persist only `key_id`, `SHA-256(secret)`, `scopes`, `rate_limit_rpm`, and `monthly_quota`.
2. **Authenticate & Authorize:** Parse `<prefix>_<keyId>_<secret>`, fetch key metadata by `key_id` (cached briefly or indexed), verify `revoked_at IS NULL`, `expires_at > NOW()`, `timingSafeEqual(sha256(secret), secret_hash)`, and check required route scope.
3. **Enforce Rate Limit & Monthly Quota in Redis:** Atomically check & increment both the sliding/fixed minute window (`rl:<keyId>:<minute>`) and monthly counter (`quota:<keyId>:<YYYY-MM>`). Reject with `429` + `Retry-After` if either is exceeded.

```mermaid
flowchart LR
    Req["Request (Authorization: Bearer ak_live_k1_sec)"] --> Parse["Parse prefix, keyId, secret"]
    Parse -->|"Malformed"| E401["401 Unauthorized"]
    Parse --> Lookup["Lookup keyId (SQL / Cache)"]
    Lookup --> Verify{"Active + timingSafeEqual(SHA256(secret))?"}
    Verify -->|"No"| E401
    Verify -->|"Yes"| Scope{"Has Required Scope?"}
    Scope -->|"No"| E403["403 Forbidden"]
    Scope -->|"Yes"| Redis["Atomic Redis Check: Minute Rate + Monthly Quota"]
    Redis -->|"Exceeded"| E429["429 Too Many Requests + Retry-After"]
    Redis -->|"Allowed"| Handler["Execute API Handler"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION issueApiKey(prefix, tenantId, scopes, repo)
    keyId = randomBase62(10)
    secret = randomBytesBase64Url(32)
    secretHash = sha256Bytes(secret)
    repo.insertKey({ keyId, tenantId, prefix, secretHash, scopes })
    RETURN prefix + "_" + keyId + "_" + secret  // Shown ONCE to caller
END FUNCTION

FUNCTION authenticateAndMeter(rawHeader, requiredScope, deps)
    parsed = parseApiKey(rawHeader)  // Expects <prefix>_<keyId>_<secret>
    IF NOT parsed THEN RETURN Err(401)

    record = deps.keyRepo.findActiveByKeyId(parsed.keyId)
    IF NOT record THEN RETURN Err(401)

    candidateHash = sha256Bytes(parsed.secret)
    IF NOT timingSafeEqual(candidateHash, record.secretHash) THEN RETURN Err(401)

    IF requiredScope NOT IN record.scopes THEN RETURN Err(403)

    limitRes = deps.redisLimiter.consume(record.keyId, record.rpmLimit, record.monthlyQuota, deps.clock.now())
    IF NOT limitRes.allowed THEN
        RETURN Err(429, headers: { "Retry-After": limitRes.retryAfterSec })
    END IF

    RETURN Ok({ tenantId: record.tenantId, keyId: record.keyId, scopes: record.scopes })
END FUNCTION
```

### Clean JavaScript Implementation
```js
import crypto from "node:crypto";

/**
 * Generates `<prefix>_<keyId>_<secret>` and returns the plaintext ONCE alongside its SHA-256 hash.
 */
export function generateApiKey(prefix = "ak_live") {
  const keyId = crypto.randomBytes(6).toString("hex"); // 12 hex chars
  const secret = crypto.randomBytes(32).toString("base64url"); // 256-bit entropy
  const secretHash = crypto.createHash("sha256").update(secret, "utf8").digest();

  return {
    plaintextKey: `${prefix}_${keyId}_${secret}`, // Show once; never store!
    keyId,
    prefix,
    secretHash, // Store Buffer (BYTEA / BLOB) in SQL
  };
}

export function parseApiKeyHeader(authHeader) {
  if (typeof authHeader !== "string") return null;
  const token = authHeader.startsWith("Bearer ") ? authHeader.slice(7).trim() : authHeader.trim();
  // Format: <prefix>_<keyId>_<secret> where prefix may contain underscores (e.g. ak_live)
  const lastUnderscore = token.lastIndexOf("_");
  if (lastUnderscore <= 0) return null;
  const secondLastUnderscore = token.lastIndexOf("_", lastUnderscore - 1);
  if (secondLastUnderscore <= 0) return null;

  const prefix = token.slice(0, secondLastUnderscore);
  const keyId = token.slice(secondLastUnderscore + 1, lastUnderscore);
  const secret = token.slice(lastUnderscore + 1);
  if (!prefix || !keyId || !secret) return null;
  return { prefix, keyId, secret };
}

/**
 * Atomic Redis Lua script enforcing both per-minute rate limit AND monthly quota floor.
 * Returns [allowed (1|0), retryAfterSec, remainingMinute, remainingMonth].
 */
export const REDIS_QUOTA_LUA = `
local rateKey = KEYS[1]
local quotaKey = KEYS[2]
local rpmLimit = tonumber(ARGV[1])
local monthlyQuota = tonumber(ARGV[2])
local rateTtl = tonumber(ARGV[3])
local monthTtl = tonumber(ARGV[4])

local currentRate = tonumber(redis.call("GET", rateKey) or "0")
if currentRate >= rpmLimit then
  local ttl = redis.call("TTL", rateKey)
  if ttl < 1 then ttl = 1 end
  return { 0, ttl, 0, math.max(0, monthlyQuota - tonumber(redis.call("GET", quotaKey) or "0")) }
end

local currentMonth = tonumber(redis.call("GET", quotaKey) or "0")
if currentMonth >= monthlyQuota then
  return { 0, monthTtl, math.max(0, rpmLimit - currentRate), 0 }
end

local newRate = redis.call("INCR", rateKey)
if newRate == 1 then redis.call("EXPIRE", rateKey, rateTtl) end

local newMonth = redis.call("INCR", quotaKey)
if newMonth == 1 then redis.call("EXPIRE", quotaKey, monthTtl) end

return { 1, 0, rpmLimit - newRate, monthlyQuota - newMonth }
`;

export async function verifyAndMeterApiKey(
  { authHeader, requiredScope },
  { keyRepo, redis, clock }
) {
  const parsed = parseApiKeyHeader(authHeader);
  if (!parsed) return { ok: false, status: 401, detail: "Invalid API key format." };

  const record = await keyRepo.findActiveByKeyId(parsed.keyId);
  if (!record || record.prefix !== parsed.prefix) {
    return { ok: false, status: 401, detail: "API key not recognized or revoked." };
  }

  const candidateHash = crypto.createHash("sha256").update(parsed.secret, "utf8").digest();
  if (
    candidateHash.length !== record.secretHash.length ||
    !crypto.timingSafeEqual(candidateHash, record.secretHash)
  ) {
    return { ok: false, status: 401, detail: "API key not recognized or revoked." };
  }

  if (requiredScope && !record.scopes.includes(requiredScope)) {
    return { ok: false, status: 403, detail: `Missing required scope '${requiredScope}'.` };
  }

  const now = clock.now();
  const minuteBucket = Math.floor(now.getTime() / 60_000);
  const monthBucket = `${now.getUTCFullYear()}-${String(now.getUTCMonth() + 1).padStart(2, "0")}`;
  const secondsIntoMinute = Math.floor((now.getTime() % 60_000) / 1000);
  const rateTtl = Math.max(1, 60 - secondsIntoMinute);
  const monthTtl = 32 * 24 * 3600; // Safe upper bound; key name already scopes YYYY-MM

  const [allowed, retryAfterSec, remainingRpm, remainingMonth] = await redis.eval(
    REDIS_QUOTA_LUA,
    2,
    `rl:${record.keyId}:${minuteBucket}`,
    `quota:${record.keyId}:${monthBucket}`,
    record.rpmLimit,
    record.monthlyQuota,
    rateTtl,
    monthTtl
  );

  if (allowed === 0) {
    return {
      ok: false,
      status: 429,
      headers: {
        "Retry-After": String(retryAfterSec),
        "X-RateLimit-Remaining": String(remainingRpm),
        "X-Quota-Remaining": String(remainingMonth),
      },
      detail: "Rate limit or monthly quota exceeded.",
    };
  }

  return {
    ok: true,
    principal: { tenantId: record.tenantId, keyId: record.keyId, scopes: record.scopes },
    headers: {
      "X-RateLimit-Remaining": String(remainingRpm),
      "X-Quota-Remaining": String(remainingMonth),
    },
  };
}
```

### Step-by-Step Explanation
1. **Prefix + `keyId` + 256-bit `secret`:** `generateApiKey` creates `ak_live_<keyId>_<secret>`. Splitting `keyId` and `secret` lets the DB index `key_id` directly while storing only `SHA-256(secret)`.
2. **Constant-Time Verification:** `crypto.timingSafeEqual(candidateHash, record.secretHash)` prevents timing side-channels on hash comparison.
3. **Scope Check Before Metering:** Checking `requiredScope` before consuming quota ensures unauthorized `403` calls don't drain legitimate monthly quota (or vice-versa depending on DDoS policy).
4. **Atomic Lua Script in Redis:** `REDIS_QUOTA_LUA` checks *both* the per-minute rate limit and the monthly quota floor in a single Redis round trip with zero race conditions, returning `Retry-After` when either limit is hit.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as API Consumer
    participant GW as Auth & Quota Middleware
    participant SQL as Key Store (SQL/Cache)
    participant R as Redis (Lua Limiter)
    participant Svc as Backend Route

    C->>GW: GET /v1/orders (Authorization: Bearer ak_live_k1_sec)
    GW->>GW: parseApiKeyHeader() -> { prefix, keyId: "k1", secret }
    GW->>SQL: findActiveByKeyId("k1")
    SQL-->>GW: { secretHash, scopes, rpmLimit: 100, monthlyQuota: 50000 }
    GW->>GW: timingSafeEqual(SHA256(secret), secretHash) + scope check
    GW->>R: EVAL REDIS_QUOTA_LUA (rl:k1:min, quota:k1:2026-12)
    alt Exceeded (allowed === 0)
        R-->>GW: [0, retryAfterSec, 0, remaining]
        GW-->>C: 429 Too Many Requests + Retry-After
    else Allowed (allowed === 1)
        R-->>GW: [1, 0, remainingRpm, remainingMonth]
        GW->>Svc: Forward request with principal { tenantId, keyId, scopes }
        Svc-->>C: 200 OK + X-RateLimit-Remaining + X-Quota-Remaining
    end
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE api_keys (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    key_id        TEXT NOT NULL UNIQUE,
    tenant_id     UUID NOT NULL,
    prefix        TEXT NOT NULL,
    secret_hash   BYTEA NOT NULL,           -- SHA-256(secret), never plaintext!
    scopes        TEXT[] NOT NULL DEFAULT '{}',
    rpm_limit     INTEGER NOT NULL DEFAULT 60 CHECK (rpm_limit > 0),
    monthly_quota INTEGER NOT NULL DEFAULT 10000 CHECK (monthly_quota >= 0),
    expires_at    TIMESTAMPTZ,
    revoked_at    TIMESTAMPTZ,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_api_keys_active ON api_keys (key_id) WHERE revoked_at IS NULL;
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Plaintext SQL Lookup + Non-Atomic Quota):**
| Step | Request A | Request B (Concurrent, 1 quota left) | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT monthly_usage` -> `9999 < 10000` | — | `9999` | A allowed |
| 2 | — | `SELECT monthly_usage` -> `9999 < 10000` | `9999` | B allowed (race!) |
| 3 | `UPDATE +1` | `UPDATE +1` | `10001` | Quota exceeded! Row lock contention on every API call. |

**Fixed (`SHA-256` Hash + Atomic Redis Lua):**
| Step | Request A | Request B (Concurrent, 1 quota left) | Redis `quota:k1:2026-12` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `EVAL REDIS_QUOTA_LUA` | — | `10000` | Redis single-threaded Lua returns `allowed = 1` -> `200 OK` |
| 2 | — | `EVAL REDIS_QUOTA_LUA` | `10000` | Redis sees `10000 >= 10000`, returns `allowed = 0` -> `429 + Retry-After` |

## 9. Round Trips, Locks & Consistency Level
- **Round trips:** 1 SQL/cache lookup (`keyId`) + 1 atomic Redis `EVAL` (checks & increments both minute rate limit and monthly quota together).
- **Locking / Isolation:** Redis Lua scripts execute atomically without locks; SQL `api_keys` table is read-only during request serving.
- **Consistency:** Strong per-key enforcement in Redis; periodically snapshot Redis monthly counters to SQL for billing dashboards/invoicing.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Redis unavailable** | `redis.eval` throws `ECONNREFUSED`. | Choose per endpoint: **fail-open** (allow authenticated requests with a warning log) for core reads, or **fail-closed** (`503`) for expensive AI/SMS endpoints. |
| **Key rotation without downtime** | Revoking old key immediately breaks running customer cron jobs. | Allow multiple active keys per tenant with overlapping `expires_at` so customers can swap keys gracefully. |
| **Redis eviction wipes monthly quota** | `allkeys-lru` evicts `quota:k1:2026-12` mid-month, resetting usage to 0! | Run rate-limit/quota Redis with `noeviction` policy + AOF persistence, and sync billing totals periodically to SQL. |
| **Caching revoked keys** | If `keyRepo` caches `keyId` for 5 minutes, a revoked key still works for 5 minutes. | Keep cache TTL short (30–60s) and publish a Redis pub/sub invalidation on key revocation. |

## 11. Security & Privacy Notes
- **Never store plaintext secrets:** Only `SHA-256(secret)` (`secret_hash`) is persisted; show `plaintextKey` exactly once at creation time.
- **Why `SHA-256` instead of `bcrypt`?** API keys have 256 bits of cryptographic entropy (brute-forcing is impossible), so fast `SHA-256` + `timingSafeEqual` avoids turning every API request into a 100 ms CPU DoS.
- **Secret scanning prefix:** Using a distinct prefix like `ak_live_` lets GitHub/GitLab secret scanners automatically detect and alert if a customer accidentally commits their key.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Redis** | Single Lua `EVAL` (`GET` + `INCR` + `EXPIRE`) for RPM & monthly quota | Use `noeviction` memory policy so quota counters are never silently dropped. |
| **PostgreSQL** | `api_keys` table with `BYTEA` `secret_hash` + `WHERE revoked_at IS NULL` | Do not increment `monthly_usage` in Postgres on every HTTP request; batch-flush from Redis. |
| **MySQL** | `BINARY(32)` for `secret_hash` + indexed `key_id` | Same: keep hot-path metering in Redis. |
| **SQLite** | `BLOB` for `secret_hash` + `key_id TEXT UNIQUE` | Fine for single-node key metadata; use Redis or in-memory token bucket for rate limits. |
| **MongoDB / DynamoDB** | `keyId` as Partition Key (`PK`) + `BinData`/`B` for `secretHash` | DynamoDB `UpdateItem` atomic counter (`ADD usage :1`) with `ConditionExpression` works for low-to-medium RPS quotas. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Valid key + scope | Send `ak_live_<keyId>_<secret>` with matching scope | `200 OK`, `X-RateLimit-Remaining` and `X-Quota-Remaining` headers present. |
| Wrong secret | Flip 1 char in `<secret>` | `401 Unauthorized` (constant-time check fails). |
| Missing scope | Key has `orders:read`, route requires `orders:write` | `403 Forbidden`. |
| RPM limit hit | Send `rpmLimit + 1` requests in same minute | `(rpmLimit + 1)`-th returns `429` + `Retry-After`. |
| Monthly quota floor hit | Set `quota:<keyId>:<month>` to `monthlyQuota` | Returns `429` even if `currentRate < rpmLimit`. |

## 14. When NOT to Use It
- **Interactive end-user browser sessions:** Use short-lived OAuth2/OIDC access tokens or `HttpOnly` session cookies—never embed long-lived API keys in frontend JavaScript bundles.

## 15. Related Patterns
- [API Keys & S2S Auth](../../auth/10-advanced-flows/01-api-keys-and-service-to-service-auth.md)
- [Status Code Decision Table](../00-foundations/04-status-code-decision-table.md)
- [Authorisation Enforcement Points](../03-cross-cutting/02-authorisation-enforcement-points.md)
- [Safe Defaults for Limits](../03-cross-cutting/06-safe-defaults-for-limits.md)

## 16. Interview Questions
<details>
<summary>1. Why use `SHA-256` for API keys when we use `bcrypt` or `Argon2id` for user passwords?</summary>
User passwords have low entropy (humans pick short, predictable words), so slow memory-hard hashing (`Argon2id`/`bcrypt`) is needed to thwart offline dictionary attacks. Server-generated API keys have 256 bits of uniform cryptographic randomness—offline brute-force is infeasible, and fast `SHA-256` allows authenticating thousands of requests per second without CPU exhaustion.
</details>

<details>
<summary>2. Why structure an API key as `<prefix>_<keyId>_<secret>` instead of a single random UUID?</summary>
The `<prefix>` (e.g., `ak_live`) identifies the environment and enables automated secret-scanning in Git repositories. The `<keyId>` lets the server perform a fast indexed lookup and log/display a safe key identifier (`k8f29a1b`) in audit logs without ever exposing `<secret>`.
</details>

<details>
<summary>3. Why enforce both a per-minute rate limit AND a monthly quota floor?</summary>
A monthly quota (e.g., 100,000 calls/month) prevents billing overruns, but without a per-minute rate limit (e.g., 100 req/min), a buggy customer loop could fire all 100,000 requests in 10 seconds and overload your backend.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Compute Seconds Until End-of-Month for Monthly `Retry-After`</summary>

```js
export function secondsUntilNextMonthUtc(now) {
  const nextMonthStart = Date.UTC(now.getUTCFullYear(), now.getUTCMonth() + 1, 1, 0, 0, 0);
  return Math.max(1, Math.ceil((nextMonthStart - now.getTime()) / 1000));
}
```
</details>

## 18. Summary
- Issue keys formatted as **`<prefix>_<keyId>_<secret>`** and show the plaintext **once**.
- Store only **`SHA-256(secret)`** and verify with **`crypto.timingSafeEqual`**.
- Enforce **scopes** (`403`) and **atomic Redis per-key rate limits + monthly quota floors** (`429` + `Retry-After`).

## 19. Further Reading
- [GitHub Secret Scanning Partner Program (Key Prefixes)](https://docs.github.com/en/code-security/secret-scanning/secret-scanning-partner-program)
- [IETF Draft: RateLimit Header Fields for HTTP](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)

---

**Navigation:** [Previous: Polling vs Push](./03-polling-vs-push.md) | [Section Index](./README.md) | [Next: —](—)
