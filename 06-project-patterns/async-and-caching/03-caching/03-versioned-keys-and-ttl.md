# Versioned Keys and TTL

> **Intent:** Embed the schema or deployment version directly into cache keys (`v3:user:u1:profile`) instead of running `FLUSHALL` or `KEYS *` on deploy, letting old keys expire naturally via TTL while new code reads `v3:` cleanly.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Cache-Aside, Write-Through, and Invalidation](./00-cache-aside-write-through-and-invalidation.md) |
| **Datastores** | Redis, In-Process L1 Cache |
| **Estimated Time** | 15–20 min |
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
You deploy a new version of your API that adds a required `role` field to the cached `UserProfile` object (or changes the serialization format from JSON array to object). During a rolling deploy, old containers (`v2`) and new containers (`v3`) run side by side for several minutes.

If both versions share the same cache key (`user:u1:profile`), `v3` crashes with `TypeError: Cannot read properties of undefined` when it reads a `v2` payload—or `v2` overwrites `v3`'s new payload! Worse, running `FLUSHALL` or `KEYS user:*` + `DEL` on deploy blocks Redis's single-threaded event loop and wipes out unrelated caches (sessions, rate limits), triggering a massive cold-cache stampede.

## 2. The Naive Approach (and Why It Fails)
```js
// NAIVE: Unversioned key + blocking KEYS * purge on deploy
export async function clearUserCacheOnDeployNaive(redis) {
  const keys = await redis.keys("user:*"); // O(N) blocks Redis for seconds!
  if (keys.length > 0) {
    await redis.del(...keys);
  }
}
```
**Why it fails:**
- **`KEYS *` blocks Redis:** Scanning 10 million keys with `KEYS *` freezes the single-threaded Redis server for seconds, causing health-check timeouts across every service.
- **`FLUSHALL` destroys everything:** Flushing Redis wipes out active user sessions, rate-limit buckets, and distributed locks—and causes an instant 100% cache miss stampede on the primary DB.
- **Rolling deploy incompatibility:** Deleting keys doesn't stop an old `v2` container that is still draining requests from writing `v2` payloads back into `user:u1:profile`.

## 3. Forces and Constraints
- **Zero-downtime rolling deploys:** `v2` and `v3` code must coexist peacefully against the same Redis cluster without deserialization crashes.
- **Zero blocking commands:** Never run `KEYS *` or `FLUSHALL` in production.
- **Automatic cleanup:** Old `v2` keys must disappear on their own via finite **TTL** (`EX`) + Redis `allkeys-lru` / `volatile-lru` eviction.
- **Two levels of versioning:**
  1. **Schema/deploy version (`v3:`):** Embedded in key prefix for breaking payload/code changes.
  2. **Entity-version pointer (optional):** For instant group invalidation (e.g., invalidating all 50 cached pages of a user's feed at once by incrementing `feed_ver:u1` from `7` to `8`).

## 4. The Pattern
Prefix every cache key with an explicit schema version (`v3:user:u1:profile`).
- When the cached DTO shape changes, bump the constant from `v2` to `v3` in the new release.
- During a rolling deploy, `v2` containers read/write `v2:*` keys and `v3` containers read/write `v3:*` keys—**zero collision**.
- All `v2:*` keys naturally expire via their finite TTL without a single `DEL` or `FLUSHALL`.

```mermaid
flowchart LR
    OldPod["Old Pod (v2)"] -->|"Reads/Writes v2:user:u1"| Redis["Redis Cluster"]
    NewPod["New Pod (v3)"] -->|"Reads/Writes v3:user:u1"| Redis
    Redis -->|"v2:* expires via TTL"| Evict["Natural Expiration"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
CONSTANT SCHEMA_VERSION = "v3"

FUNCTION buildProfileKey(userId)
    RETURN SCHEMA_VERSION + ":user:" + userId + ":profile"
END FUNCTION

// Optional: Dynamic group-version pointer for instant O(1) namespace invalidation
FUNCTION getTenantCatalogPage(redis, repo, tenantId, page)
    nsVer = CALL redis.get("ns:catalog:" + tenantId) OR "1"
    key = SCHEMA_VERSION + ":" + tenantId + ":catalog:v" + nsVer + ":p" + page

    cached = CALL redis.get(key)
    IF cached IS NOT NULL THEN RETURN PARSE_JSON(cached)

    items = CALL repo.fetchCatalogPage(tenantId, page)
    CALL redis.setEx(key, 600 + RANDOM_INT(0, 60), TO_JSON(items))
    RETURN items
END FUNCTION

FUNCTION invalidateTenantCatalog(redis, tenantId)
    // O(1) instant invalidation of ALL pages for this tenant without KEYS *!
    CALL redis.incr("ns:catalog:" + tenantId)
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Versioned cache keys (schema version + O(1) namespace version pointer) (ES2024+)
export class VersionedCacheClient {
  #redis;
  #schemaVersion;

  constructor({ redis, schemaVersion = "v3" }) {
    this.#redis = redis;
    this.#schemaVersion = schemaVersion;
  }

  profileKey(userId) {
    return `${this.#schemaVersion}:user:${userId}:profile`;
  }

  async getOrSetProfile(userId, loader, ttlSeconds = 300) {
    const key = this.profileKey(userId);
    const cached = await this.#redis.get(key);
    if (cached !== null) {
      return JSON.parse(cached);
    }

    const profile = await loader();
    if (profile !== null) {
      const ttl = ttlSeconds + Math.floor(Math.random() * 60);
      await this.#redis.set(key, JSON.stringify(profile), { exSeconds: ttl });
    }
    return profile;
  }

  // O(1) group invalidation: bumps namespace version instead of scanning KEYS *
  async bumpNamespaceVersion(namespace) {
    const nsKey = `ns_ver:${this.#schemaVersion}:${namespace}`;
    return this.#redis.incr(nsKey);
  }

  async scopedKey(namespace, itemKey) {
    const nsKey = `ns_ver:${this.#schemaVersion}:${namespace}`;
    const ver = (await this.#redis.get(nsKey)) ?? "1";
    return `${this.#schemaVersion}:${namespace}:nv${ver}:${itemKey}`;
  }
}
```

### Step-by-Step Explanation
1. **`schemaVersion = "v3"`** isolates the entire keyspace of release `v3` from release `v2`. Rolling back from `v3` to `v2` is equally safe because `v2` keys are untouched until their TTL expires.
2. **Finite TTL on every `SET`** (`ttlSeconds + jitter`) is mandatory; without a TTL, orphaned `v2:*` keys would linger in Redis forever.
3. **`bumpNamespaceVersion(namespace)`** solves the "how do I invalidate 1,000 paginated keys for one tenant without `KEYS *`?" problem in **O(1)** time by incrementing a single integer counter (`INCR ns_ver:v3:tenant_12_catalog`).

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant V2 as Old App Pod (v2)
    participant V3 as New App Pod (v3)
    participant R as Redis

    Note over V2,V3: Rolling Deploy Window
    V2->>R: GET v2:user:u1:profile
    R-->>V2: { name: "Alice" } (v2 shape)
    V3->>R: GET v3:user:u1:profile
    R-->>V3: nil (clean miss!)
    V3->>R: SET v3:user:u1:profile "{ name: 'Alice', role: 'admin' }" EX 340
    Note over R: v2:user:u1:profile expires naturally via TTL
```

## 7. Data Model & Constraints Required
```redis
# Static schema-versioned key (expires naturally after TTL)
SET v3:user:u1:profile '{"id":"u1","role":"admin"}' EX 340

# Dynamic O(1) namespace version pointer (no TTL or very long TTL)
INCR ns_ver:v3:t12:catalog
# Resulting item key:
SET v3:t12:catalog:nv4:page_1 '[...]' EX 620
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Unversioned Key + Rolling Deploy):**
| Step | Pod Version | Action | Redis `user:u1:profile` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `v3` | Expects `.role` field; reads `v2` payload | `{ name: "Alice" }` | **`TypeError` crash** |
| 2 | DevOps | Runs `FLUSHALL` | `(empty)` | All sessions wiped + DB stampede |

**Fixed (Versioned Keys `v2:` -> `v3:`):**
| Step | Pod Version | Action | Redis State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `v2` | Reads `v2:user:u1:profile` | `v2` key present | Succeeds cleanly |
| 2 | `v3` | Reads `v3:user:u1:profile` -> miss -> loads & caches `v3` shape | Both `v2` and `v3` keys coexist | Zero crashes, zero `FLUSHALL` |
| 3 | +6 min | `v2` deploy finished | `v2` key expired via TTL | Memory reclaimed automatically |

## 9. Round Trips, Locks & Consistency Level
- **Static schema version:** 0 extra round trips (just string prefixing in app code).
- **Dynamic namespace version (`scopedKey`):** 1 extra `GET` (or pipelined `GET` / L1 cached for 2s) to fetch `nsVer`.
- **Locking:** None.
- **Rollback safety:** Rolling back a bad `v3` deploy to `v2` works instantaneously without cache corruption.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Forgetting to bump `v3` -> `v4` on breaking DTO change** | `v4` reads `v3` JSON and fails deserialization. | Add a CI check or hash the DTO schema / `BUILD_TAG` into the version prefix, or parse defensively. |
| **Redis memory spikes during deploy** | Both `v2:*` and `v3:*` exist concurrently for the TTL duration. | Ensure Redis has headroom (e.g., 2x working set or `maxmemory-policy allkeys-lru`) and keep TTLs reasonable (5–15 min). |
| **Namespace version key (`ns_ver`) evicted by LRU** | If `ns_ver` is evicted, it resets to `"1"`, potentially resurrecting an old `nv1` key if its TTL hasn't expired! | Keep Redis dedicated cache policy `volatile-lru` (only evict keys *with* a TTL) and give `ns_ver` **no TTL** (persistent), or make `ns_ver` a timestamp (`Date.now()`). |

## 11. Security & Privacy Notes
- **Never share unversioned keys across environments:** Include environment or rely on isolated Redis instances (`prod` vs `staging`), and include `tenantId` in keys to prevent cross-tenant leaks.
- **Avoid leaking internal schema info in public headers:** Keep `v3:` key prefixes internal to Redis; don't expose raw Redis keys in API responses.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Redis** | `v3:<entity>:<id>` + finite `EX` TTL; `INCR ns_ver:...` for O(1) group invalidation | Never use `KEYS *`; if you ever must inspect keys, use `SCAN` with `COUNT`. |
| **Memcached** | Same key prefixing (`v3:user:u1`) + `incr` namespace pattern | Memcached natively recommends the namespace-version `incr` pattern because it has no wildcard delete. |
| **CDN / HTTP** | Versioned asset URLs (`/assets/app.8f3a1c.js` or `?v=3`) with `Cache-Control: immutable, max-age=31536000` | Content-hashed filenames are the HTTP equivalent of versioned cache keys. |
| **Client State (localStorage / IndexedDB)** | Store `{ schemaVersion: 3, data: ... }` and discard if `entry.schemaVersion !== 3` | Prevents stale `localStorage` from crashing updated SPA bundles. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **Version isolation** | `v2` client writes `v2:user:u1:profile`; `v3` client calls `getOrSetProfile("u1")`. | `v3` misses `v3:user:u1:profile`, calls `loader`, and leaves `v2` key intact. |
| **O(1) namespace bump** | Write `scopedKey("t12", "p1")` at `nv1`; call `bumpNamespaceVersion("t12")`. | Next `scopedKey("t12", "p1")` resolves to `v3:t12:nv2:p1`. |
| **TTL always set** | Inspect `SET` options in mock Redis. | `exSeconds` is always a positive finite integer. |

## 14. When NOT to Use It
- **Auto-bumping version on every CI build for huge warm caches:** If you put `gitCommitSha` in every key on every deploy even when the DTO didn't change, every deploy causes a 100% cold-cache miss storm. Only bump the key version when the cached shape or semantics actually change.

## 15. Related Patterns
- [Cache Key Design](./04-cache-key-design.md) — Full anatomy of deterministic, tenant-scoped keys.
- [Cache-Aside, Write-Through, and Invalidation](./00-cache-aside-write-through-and-invalidation.md) — Core read/write lifecycle.
- [Layered Caching](./05-layered-caching.md) — Versioning across Browser, CDN, L1, and Redis L2.

## 16. Interview Questions
<details>
<summary>1. Why is `FLUSHALL` or `KEYS *` dangerous on a production Redis instance during a deployment?</summary>
`KEYS *` is O(N) and blocks Redis's single-threaded event loop, stalling all other clients. `FLUSHALL` wipes out unrelated data (sessions, rate limiters, locks) and forces every concurrent request to miss simultaneously, causing a massive database stampede. Versioned keys (`v3:...`) avoid both.
</details>

<details>
<summary>2. How can you invalidate 500 cached pages for a single tenant in O(1) without using `KEYS *` or `SCAN`?</summary>
Maintain a namespace version key (`ns_ver:t12 = 4`) and embed it in every page key (`v3:t12:nv4:page_1`). To invalidate all 500 pages instantly, execute a single `INCR ns_ver:t12` (or set it to `Date.now()`). Old `nv4` keys expire naturally via TTL.
</details>

<details>
<summary>3. Why shouldn't you automatically use the Git commit SHA as the cache version on every deploy?</summary>
Even if the cached data structure didn't change, changing the key prefix on every deploy invalidates 100% of your warm cache, causing unnecessary DB load on every release. Bump the version explicitly only when the cached schema or query semantics change.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Explain what happens if `ns_ver` is evicted by `allkeys-lru` and how to prevent it</summary>
```text
Problem: If `ns_ver:t12` was 5 and gets evicted, `GET` returns nil -> defaults back to "1".
If `v3:t12:nv1:page_1` hasn't expired yet, stale data from version 1 is resurrected!
Fix:
1. Use `volatile-lru` so keys WITHOUT a TTL (`ns_ver:*`) are never evicted, OR
2. Instead of `INCR` starting at 1, set `ns_ver` to `Date.now()` when bumping (and on miss, initialize to `Date.now()`), so a re-initialized version never collides with past versions.
```
</details>

## 18. Summary
- Embed an explicit schema version (`v3:user:u1:profile`) in cache keys instead of running `FLUSHALL` or `KEYS *` on deploy.
- Let old keys expire naturally via finite **TTL** while new code reads the new version cleanly during rolling deploys and rollbacks.
- Use **namespace version pointers** (`INCR` or timestamp) for O(1) group invalidation.

## 19. Further Reading
- [Redis `SCAN` vs `KEYS`](https://redis.io/docs/latest/commands/keys/)
- [Redis Memory Eviction Policies (`volatile-lru` vs `allkeys-lru`)](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/)

---

**Navigation:** [Previous: Negative Caching](./02-negative-caching.md) | [Section Index](./README.md) | [Next: Cache Key Design](./04-cache-key-design.md)
