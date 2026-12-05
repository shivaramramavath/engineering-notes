# Negative Caching

> **Intent:** Cache missing lookups (`user:id:99999 -> "__NULL__"`) with a short TTL (30–60s) or front them with a Bloom Filter so bots querying random non-existent IDs cannot bypass the cache and hammer the primary database.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Cache-Aside, Write-Through, and Invalidation](./00-cache-aside-write-through-and-invalidation.md) |
| **Datastores** | Redis, Primary SQL DB, Bloom Filter (optional) |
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
Standard Cache-Aside only caches **found** records (`if (user) redis.set(...)`). When a record does **not** exist (`null`), nothing is written to Redis.

If a broken mobile client retries `GET /users/99999` in a tight loop, or a scraper probes thousands of non-existent usernames/IDs (**cache penetration**), every single request misses Redis and hits the primary SQL database. Even worse, if the endpoint uses random non-existent IDs (`id = 99999991`, `99999992`, ...), Redis stays empty while SQL absorbs 100% of the attack traffic.

## 2. The Naive Approach (and Why It Fails)
```js
// NAIVE: Only caches non-null results; missing IDs hit SQL every single time
export async function getUserNaive(redis, db, userId) {
  const cached = await redis.get(`user:${userId}`);
  if (cached) return JSON.parse(cached);

  const user = await db.queryOne("SELECT * FROM users WHERE id = $1", [userId]);
  if (user) {
    await redis.set(`user:${userId}`, JSON.stringify(user), { EX: 300 });
  }
  return user; // null is NEVER cached!
}
```
**Why it fails:**
- **Repeated misses for the same missing ID:** 5,000 requests for `userId = 99999` execute 5,000 SQL queries.
- **Unbounded key space if random IDs are probed:** Even with negative caching, an attacker probing 10 million distinct random IDs can evict valid cached entries from Redis unless fronted by input validation or a Bloom Filter.

## 3. Forces and Constraints
- **Distinguish "not cached" from "cached as missing":** Redis returns `null`/`nil` when a key is absent, so we must store an explicit sentinel value (e.g., `"__NULL__"`) to represent a cached 404.
- **Short TTL (30–60s):** Negative cache entries must expire quickly so newly created IDs don't stay invisible for hours.
- **Invalidate on creation:** When a record is legitimately created (e.g., a username/slug is registered), immediately `DEL` the negative sentinel key.
- **Input validation + Bloom Filter:** Reject malformed IDs (e.g., non-UUIDs) before touching Redis or SQL, and use a Bloom Filter if attackers probe millions of distinct valid-looking random IDs.

## 4. The Pattern
1. **Sentinel Caching:** On a DB miss (`null`), store `"__NULL__"` in Redis with a **short TTL** (30–60s + small jitter). When `redis.get(key)` returns `"__NULL__"`, immediately return `null` (404) without querying SQL.
2. **Creation Invalidation:** When `createUser` / `registerSlug` commits to SQL, `DEL` the negative cache key so the new entity is immediately visible.
3. **Optional Bloom Filter:** For public lookup endpoints (e.g., `/u/:username`), check a compact Bloom Filter first—if it says "definitely not present," return 404 without touching Redis or SQL.

```mermaid
flowchart LR
    Req["GET /users/:id"] --> Validate{"Valid ID format?"}
    Validate -->|"No"| R400["400 Bad Request"]
    Validate -->|"Yes"| Redis["GET user:id"]
    Redis -->|"'__NULL__'"| R404["Return null / 404 (0 DB hits)"]
    Redis -->|"JSON"| R200["Return User (0 DB hits)"]
    Redis -->|"nil (miss)"| DB["Query Primary DB"]
    DB -->|"Found"| CacheHit["SET EX 300 + jitter"]
    DB -->|"Not Found"| CacheNull["SET '__NULL__' EX 45"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
CONSTANT NULL_SENTINEL = "__NULL__"

FUNCTION getUserBySlug(redis, repo, slug)
    IF NOT isValidSlug(slug) THEN RETURN NULL

    key = "v1:user:slug:" + slug
    cached = CALL redis.get(key)
    IF cached == NULL_SENTINEL THEN
        RETURN NULL
    END IF
    IF cached IS NOT NULL THEN
        RETURN PARSE_JSON(cached)
    END IF

    user = CALL repo.findBySlug(slug)
    IF user IS NULL THEN
        // Short TTL (30-60s) for negative sentinel
        CALL redis.setEx(key, 45 + RANDOM_INT(0, 15), NULL_SENTINEL)
        RETURN NULL
    END IF

    CALL redis.setEx(key, 300 + RANDOM_INT(0, 60), TO_JSON(user))
    RETURN user
END FUNCTION

FUNCTION createUser(repo, redis, slug, data)
    user = CALL repo.insertAndCommit(slug, data)
    // Clear any negative sentinel immediately after commit
    CALL redis.del("v1:user:slug:" + slug)
    RETURN user
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Negative caching with sentinel value, short TTL, and creation invalidation (ES2024+)
const NULL_SENTINEL = "__NULL__";

export class NegativeCachedLookupService {
  #redis;
  #repo;
  #negativeTtlSeconds;
  #positiveTtlSeconds;

  constructor({
    redis,
    repo,
    negativeTtlSeconds = 45,
    positiveTtlSeconds = 300,
  }) {
    this.#redis = redis;
    this.#repo = repo;
    this.#negativeTtlSeconds = negativeTtlSeconds;
    this.#positiveTtlSeconds = positiveTtlSeconds;
  }

  #key(id) {
    return `v1:entity:${id}`;
  }

  async findById(id) {
    // Reject invalid formats before touching Redis or DB
    if (typeof id !== "string" || !/^[a-zA-Z0-9_-]{1,64}$/.test(id)) {
      return null;
    }

    const key = this.#key(id);
    const cached = await this.#redis.get(key);

    if (cached === NULL_SENTINEL) {
      return null; // Negative cache hit
    }
    if (cached !== null) {
      return JSON.parse(cached);
    }

    const entity = await this.#repo.findById(id);
    if (!entity) {
      const negTtl = this.#negativeTtlSeconds + Math.floor(Math.random() * 15);
      await this.#redis.set(key, NULL_SENTINEL, { exSeconds: negTtl });
      return null;
    }

    const posTtl = this.#positiveTtlSeconds + Math.floor(Math.random() * 60);
    await this.#redis.set(key, JSON.stringify(entity), { exSeconds: posTtl });
    return entity;
  }

  async create(id, payload) {
    const created = await this.#repo.createAndCommit(id, payload);
    // Delete negative sentinel so newly created entity is immediately readable
    await this.#redis.del(this.#key(id));
    return created;
  }
}
```

### Step-by-Step Explanation
1. **Strict format check** (`^[a-zA-Z0-9_-]{1,64}$`) blocks malformed or oversized IDs before they ever touch Redis or SQL.
2. **Sentinel check (`cached === "__NULL__"`)** cleanly separates "key not in cache" (`null`) from "key is cached as non-existent" (`"__NULL__"`).
3. **Short TTL (`45s + random(0, 15s)`)** protects the DB from repeated probes for `99999` while bounding staleness if an out-of-band process creates `99999`.
4. **Creation invalidation (`redis.del`)** deletes the `"__NULL__"` sentinel immediately after `createAndCommit` so the creator can read their new entity right away.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant Bot as Bot / Client
    participant API as API Server
    participant R as Redis
    participant DB as Primary SQL DB

    Bot->>API: GET /entities/missing-999
    API->>R: GET v1:entity:missing-999
    R-->>API: nil
    API->>DB: SELECT * FROM entities WHERE id = 'missing-999'
    DB-->>API: null (0 rows)
    API->>R: SET v1:entity:missing-999 "__NULL__" EX 48
    API-->>Bot: 404 Not Found

    Bot->>API: GET /entities/missing-999 (repeated 1,000x)
    API->>R: GET v1:entity:missing-999
    R-->>API: "__NULL__"
    API-->>Bot: 404 Not Found (0 SQL queries!)
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE entities (
    id         VARCHAR(64) PRIMARY KEY,
    payload    JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```
```redis
# Negative sentinel (short TTL: 30-60s)
SET v1:entity:missing-999 "__NULL__" EX 48

# Cleared immediately when entity is created
DEL v1:entity:missing-999
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (No Negative Caching):**
| Step | Request | Redis State | SQL Queries | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1..1000 | 1,000 requests for `id = 99999` | `(empty)` | **1,000 `SELECT`s** | DB hammered by 404 traffic |

**Fixed (Negative Caching with `"__NULL__"`):**
| Step | Request | Redis State | SQL Queries | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 1st request for `id = 99999` | Miss -> `SET "__NULL__" EX 48` | **1 `SELECT`** | Returns 404 |
| 2..1000 | Next 999 requests for `id = 99999` | Hit (`"__NULL__"`) | **0 `SELECT`s** | All 999 served from Redis in `< 1 ms` |
| 1001 | `create("99999", ...)` commits | `DEL v1:entity:99999` | 1 `INSERT` | Sentinel cleared; next read loads real entity |

## 9. Round Trips, Locks & Consistency Level
- **Repeated 404 round trips:** 1 sub-ms Redis `GET`, 0 SQL queries.
- **Locking / Isolation:** Zero SQL locks.
- **Consistency:** Bounded staleness of 30–60s if a record is inserted out-of-band (e.g., manual SQL script or migration) without calling `redis.del`.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Random-ID penetration attack (`id = 1, 2, 3, ... 10M`)** | Negative caching still writes 10M `"__NULL__"` keys, evicting hot data from Redis! | Front the lookup with an in-memory or Redis **Bloom Filter** (`BF.EXISTS`), plus per-IP rate limiting on 404s. |
| **Valid JSON string `"__NULL__"`** | Collision if an entity's raw value were literally the string `"__NULL__"`. | Store JSON-encoded objects (`{"v": ...}` or `{"null": true}`) so `"__NULL__"` can never collide with a valid serialized object. |
| **Bulk import / migration creates 10k IDs** | Previously cached `"__NULL__"` keys hide newly imported rows for up to 60s. | Acceptable for 60s, or pipeline `DEL` for imported IDs after the migration commits. |

## 11. Security & Privacy Notes
- **Enumeration & 404 rate-limiting:** Negative caching protects your DB from crashing, but you should still rate-limit IPs generating high 404 rates to deter account/ID enumeration.
- **Memory budget:** Use Redis `maxmemory-policy allkeys-lru` (or `volatile-ttl`) on cache-only Redis instances so negative keys never cause OOM.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Redis (Sentinel)** | `SET key "__NULL__" EX 45` | Always use a short TTL (30–60s) and `DEL` on creation. |
| **Redis Stack (Bloom Filter)** | `BF.ADD users:bloom <id>` on create; `BF.EXISTS users:bloom <id>` on read | Zero false negatives; tiny false-positive rate (e.g., 1%) falls through to Redis/DB safely. |
| **PostgreSQL / MySQL / SQLite** | Protected from 404 storms; no special SQL syntax needed | Ensure PK/unique index exists on the lookup column so the initial miss is an O(log N) index lookup. |
| **CDN (HTTP 404 Caching)** | `Cache-Control: public, max-age=30` on `404` responses | Effective for public static/asset 404s; never cache `404` on auth-gated endpoints if permissions could change. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **First miss caches sentinel** | Empty Redis & DB; call `findById("missing1")` twice. | DB `findById` called **1** time; second call returns `null` from Redis. |
| **Sentinel cleared on create** | `"missing1"` is cached as `"__NULL__"`; call `create("missing1", data)`. | `redis.del` removes sentinel; subsequent `findById("missing1")` returns `data`. |
| **Invalid ID rejected early** | Call `findById("../../etc/passwd")`. | Returns `null` with **0** Redis and **0** DB calls. |

## 14. When NOT to Use It
- **Dynamic search queries with infinite combinations:** Do not negative-cache arbitrary search strings (`?q=...`); use rate limiting instead.
- **Immediately consistent workflows:** If an external system inserts rows directly into SQL without invalidating Redis, even a 30s negative cache can break read-after-write flows.

## 15. Related Patterns
- [Cache-Aside, Write-Through, and Invalidation](./00-cache-aside-write-through-and-invalidation.md) — Base caching flow.
- [Stampede Protection with Single-Flight and Jitter](./01-stampede-protection-with-single-flight-and-jitter.md) — Combining negative caching with single-flight on misses.
- [Cache Key Design](./04-cache-key-design.md) — Bounding key cardinality against penetration attacks.

## 16. Interview Questions
<details>
<summary>1. What is cache penetration and how does negative caching solve it?</summary>
Cache penetration occurs when requests repeatedly query for keys that do not exist in the database. Because normal Cache-Aside doesn't cache `null`, every request misses Redis and hits the DB. Negative caching stores a sentinel (`"__NULL__"`) with a short TTL (30–60s) so repeated lookups for that missing ID are absorbed by Redis.
</details>

<details>
<summary>2. Why isn't negative caching alone enough if an attacker queries 5 million *different* random non-existent IDs?</summary>
Each random ID is still a miss on first request and writes a new `"__NULL__"` key into Redis, potentially exhausting memory and evicting legitimate hot keys. To stop random-ID penetration, combine negative caching with strict ID format validation, per-IP 404 rate limiting, and/or a **Bloom Filter** that rejects non-existent IDs in constant memory before touching Redis or SQL.
</details>

<details>
<summary>3. Why should negative cache TTLs be much shorter than positive cache TTLs?</summary>
If a missing ID is later created by another service or background job that forgot to `DEL` the sentinel, a 5-hour negative cache would make the newly created entity return 404 for 5 hours. Keeping negative TTLs short (30–60s) bounds that staleness window.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Add a Bloom Filter pre-check in front of NegativeCachedLookupService</summary>
```pseudo
FUNCTION findByIdWithBloom(bloom, redis, repo, id)
    // Bloom filter: if FALSE, item definitely does not exist in DB!
    IF NOT CALL bloom.mightExist(id) THEN
        RETURN NULL
    END IF
    // Only 1% false positives + real IDs reach Redis/DB
    RETURN CALL negativeCachedLookup(redis, repo, id)
END FUNCTION
```
</details>

## 18. Summary
- **Negative caching** stores a `"__NULL__"` sentinel in Redis with a **short TTL (30–60s)** to stop repeated misses from hammering SQL.
- Always **`DEL` the negative sentinel** when that ID is legitimately created.
- Pair with **strict ID validation**, **rate limiting**, and optionally a **Bloom Filter** to defend against random-ID penetration attacks.

## 19. Further Reading
- [Redis Bloom Filter (`BF.EXISTS`)](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/)

---

**Navigation:** [Previous: Stampede Protection with Single-Flight and Jitter](./01-stampede-protection-with-single-flight-and-jitter.md) | [Section Index](./README.md) | [Next: Versioned Keys and TTL](./03-versioned-keys-and-ttl.md)
