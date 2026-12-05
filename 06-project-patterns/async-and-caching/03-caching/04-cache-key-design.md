# Cache Key Design

> **Intent:** Construct deterministic, collision-free, tenant-scoped cache keys (`<version>:<tenantId>:<entity>:<normalizedId>`) and bound key cardinality so arbitrary user inputs cannot cause collisions, cross-tenant leaks, or Redis memory exhaustion.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Versioned Keys and TTL](./03-versioned-keys-and-ttl.md) |
| **Datastores** | Redis, In-Process L1 Cache |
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
Poorly designed cache keys cause three silent production disasters:
1. **Cross-tenant data leaks:** Caching `perms:u99` without `tenantId` leaks Tenant A's admin permissions when User 99 switches to Tenant B!
2. **Key collisions:** Concatenating unescaped strings (`user:${email}`) or ambiguous delimiters (`a:b` + `c` vs `a` + `b:c`) causes two distinct entities to overwrite each other's cache entries.
3. **Unbounded cardinality (OOM):** Caching raw user search queries (`search:${req.query.q}`) or unnormalized URLs (`?b=2&a=1` vs `?a=1&b=2`) creates millions of one-off keys that evict your actual hot working set from Redis.

## 2. The Naive Approach (and Why It Fails)
```js
// NAIVE: Missing tenantId, unnormalized parameters, unbounded cardinality
export function buildKeyNaive(req) {
  // Bug 1: No version or tenantId!
  // Bug 2: `?sort=asc&q= Shoes ` vs `?q=shoes&sort=asc` produce different keys
  // Bug 3: Arbitrary raw `q` creates millions of unbounded keys in Redis!
  return `search:${req.query.q}:${req.query.sort}`;
}
```
**Why it fails:**
- **Zero tenant isolation:** Multi-tenant SaaS apps must scope every tenant-owned key by `tenantId`.
- **Cache fragmentation:** Unsorted query parameters or unnormalized casing (`"Shoes"` vs `"shoes"`) slash cache hit rates.
- **Memory DoS:** A bot sending 2 million unique random `?q=...` strings fills Redis RAM and evicts critical session/auth caches.

## 3. Forces and Constraints
- **Deterministic & canonical:** Equivalent inputs (`{ b: 2, a: 1 }` and `{ a: 1, b: 2 }`) must always hash/serialize to the exact same key.
- **Collision-free delimiters:** Segments must be fixed-position or length/URL-encoded (`encodeURIComponent` or SHA-256 of canonical JSON) so a colon `:` inside an ID cannot collide with another segment.
- **Tenant-scoped:** Every multi-tenant key must include `<tenantId>` right after `<version>`.
- **Bounded cardinality:** Never cache unbounded free-text inputs unless stored in an LRU-evicted namespace with short TTL and strict length/allowlist normalization.

## 4. The Pattern
Standardize a single central key-builder module using the format:
`<version>:<tenantId>:<entity>:<normalizedId>` (e.g., `v2:t12:perms:u99`).

For composite query parameters (e.g., filtered product lists), **canonicalize** (sort keys, lowercase/trim, allowlist fields, drop defaults) and **hash** with SHA-256 (truncated to 16–32 hex chars) so keys stay short, uniform, and collision-free, while bounding allowed filter combinations.

```mermaid
flowchart LR
    Input["Raw Request (tenant, entity, params)"] --> Normalize["Allowlist, Trim, Sort Keys"]
    Normalize --> Cardinality{"Bounded Cardinality?"}
    Cardinality -->|"Yes"| Build["v2:tenantId:entity:normalizedId_or_sha256"]
    Cardinality -->|"No (Free-text)"| Skip["Bypass Cache / Short LRU Only"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION buildEntityKey(version, tenantId, entity, id)
    safeTenant = URL_ENCODE(STRING(tenantId))
    safeEntity = URL_ENCODE(STRING(entity))
    safeId = URL_ENCODE(LOWERCASE(TRIM(STRING(id))))
    RETURN version + ":" + safeTenant + ":" + safeEntity + ":" + safeId
END FUNCTION

FUNCTION buildQueryKey(version, tenantId, entity, rawFilters, allowedKeys)
    canonical = EMPTY_MAP
    FOR EACH k IN SORT(allowedKeys) DO
        IF rawFilters HAS k AND rawFilters[k] IS NOT NULL THEN
            canonical[k] = TRIM(LOWERCASE(STRING(rawFilters[k])))
        END IF
    END FOR

    digest = SHA256_HEX(TO_JSON(canonical))[0..24]
    RETURN version + ":" + URL_ENCODE(tenantId) + ":" + entity + ":" + digest
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Deterministic, collision-free, tenant-scoped cache key builder (ES2024+)
import { createHash } from "node:crypto";

export class CacheKeyBuilder {
  #version;

  constructor({ version = "v2" } = {}) {
    this.#version = version;
  }

  entityKey({ tenantId = "global", entity, id }) {
    if (!entity || id === undefined || id === null || id === "") {
      throw new Error("entity and id are required for cache key generation");
    }
    const t = encodeURIComponent(String(tenantId));
    const e = encodeURIComponent(String(entity));
    const i = encodeURIComponent(String(id).trim());
    return `${this.#version}:${t}:${e}:${i}`;
  }

  // Canonicalizes allowlisted filters and hashes them to a fixed-length key
  queryKey({ tenantId = "global", entity, filters = {}, allowedFields = [] }) {
    const sorted = [...allowedFields].sort();
    const canonical = {};

    for (const field of sorted) {
      const val = filters[field];
      if (val !== undefined && val !== null && val !== "") {
        canonical[field] = String(val).trim().toLowerCase();
      }
    }

    const digest = createHash("sha256")
      .update(JSON.stringify(canonical))
      .digest("hex")
      .slice(0, 24);

    const t = encodeURIComponent(String(tenantId));
    const e = encodeURIComponent(String(entity));
    return `${this.#version}:${t}:${e}:q:${digest}`;
  }
}
```

### Step-by-Step Explanation
1. **Centralized `CacheKeyBuilder`** guarantees that every reader and invalidator computes the exact same key string—no more `"user:123"` in one file and `"users:123"` in another.
2. **`encodeURIComponent`** escapes colons (`:`) and spaces inside `tenantId` or `id`, eliminating delimiter-injection collisions (`tenant="a:b", id="c"` vs `tenant="a", id="b:c"`).
3. **`queryKey` allowlisting & sorting** ensures `{ sort: "price", category: "Books" }` and `{ category: "books", sort: "PRICE", unusedUtm: "xyz" }` produce the **exact same** 24-hex-char SHA-256 digest.
4. **Fixed-length digest** keeps Redis key memory overhead small even when caching multi-filter queries.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C1 as Client 1 (?sort=asc&cat=Books)
    participant C2 as Client 2 (?cat=books&sort=ASC&utm=1)
    participant KB as CacheKeyBuilder
    participant R as Redis

    C1->>KB: queryKey({ tenantId: "t12", filters: { sort: "asc", cat: "Books" } })
    KB-->>C1: "v2:t12:catalog:q:9f82a1..."
    C1->>R: GET v2:t12:catalog:q:9f82a1... (Miss -> Populate)

    C2->>KB: queryKey({ tenantId: "t12", filters: { cat: "books", sort: "ASC", utm: "1" } })
    KB-->>C2: "v2:t12:catalog:q:9f82a1..." (Identical key!)
    C2->>R: GET v2:t12:catalog:q:9f82a1... (Hit!)
```

## 7. Data Model & Constraints Required
```redis
# Standard entity key: <version>:<tenantId>:<entity>:<normalizedId>
GET v2:t12:perms:u99

# Canonical query key: <version>:<tenantId>:<entity>:q:<sha256_prefix>
GET v2:t12:catalog:q:9f82a1c4d8e0123456789abc

# Redis memory safety: configure LRU eviction on cache-only Redis
# maxmemory 2gb
# maxmemory-policy allkeys-lru
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (`search:${q}:${sort}` without tenant or normalization):**
| Step | Request | Generated Key | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | Tenant 1: `?q=Shoes&sort=asc` | `search:Shoes:asc` | Populates Tenant 1 data |
| 2 | Tenant 2: `?q=Shoes&sort=asc` | `search:Shoes:asc` | **Cross-tenant data leak!** Tenant 2 sees Tenant 1's results |
| 3 | Tenant 1: `?q=shoes&sort=asc` | `search:shoes:asc` | Cache miss due to casing mismatch |

**Fixed (`CacheKeyBuilder` with `<version>:<tenantId>:<entity>:<normalized>`):**
| Step | Request | Generated Key | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | Tenant 1: `?q=Shoes&sort=asc` | `v2:t1:catalog:q:a1b2...` | Populates Tenant 1 data |
| 2 | Tenant 2: `?q=Shoes&sort=asc` | `v2:t2:catalog:q:a1b2...` | Isolated to `t2`; zero leak |
| 3 | Tenant 1: `?q=shoes&sort=asc` | `v2:t1:catalog:q:a1b2...` | Cache hit! |

## 9. Round Trips, Locks & Consistency Level
- **Round trips:** 0 extra network round trips (pure CPU string/SHA-256 formatting).
- **Redis memory overhead:** Short keys (`< 64 bytes`) save significant RAM when storing millions of keys compared to long unhashed JSON/URL keys.
- **Redis Cluster routing:** If you use `MGET`/`MSET` across multiple keys for the same tenant in Redis Cluster, wrap `tenantId` in hash tags (`v2:{t12}:perms:u99`) so all keys for Tenant 12 map to the same hash slot!

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Unbounded free-text search keys** | Even hashed, 10M unique search queries fill Redis RAM and evict `perms` keys. | Only cache top-N popular queries or put search caches in a separate Redis instance with `allkeys-lru` and short TTL (30s). |
| **Missing `tenantId` default** | Calling `entityKey({ entity: "perms", id: "u99" })` without `tenantId` silently shares keys across tenants. | Require `tenantId` explicitly (no `"global"` default for tenant-owned entities). |
| **Case-sensitive IDs (e.g., Base64 / NanoIDs)** | Lowercasing a case-sensitive ID (`AbC` -> `abc`) causes collisions! | Only lowercase case-insensitive fields (emails, slugs, filter enums); preserve case for Base64/NanoIDs/UUIDs. |
| **Huge Redis key names (>1 KB)** | Wastes RAM and CPU hashing on every Redis lookup. | Hash long composite inputs with SHA-256 (`24–32` hex chars). |

## 11. Security & Privacy Notes
- **Never put raw PII (emails, phone numbers, SSNs) in Redis keys:** Redis `MONITOR`, slowlogs, and key-space metrics log key names in plaintext. Hash emails (`sha256(email.trim().toLowerCase())`) before using them in a cache key!
- **Delimiter injection:** Always `encodeURIComponent` user-supplied IDs so a user cannot pass `id = "u99:admin"` to spoof another key structure.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Redis (Standalone)** | `v2:<tenantId>:<entity>:<normalizedId>` | Keep keys `< 128 bytes`; hash PII like emails. |
| **Redis Cluster** | `v2:{<tenantId>}:<entity>:<id>` | Hash tags `{t12}` co-locate a tenant's keys on one shard for `MGET`/`DEL` pipelines, but beware hot-shard skew if one tenant is 90% of traffic. |
| **PostgreSQL / SQLite** | Not applicable to keys, but use the same canonicalization when storing `lookup_hash` columns | Index `lookup_hash` for O(log N) lookups. |
| **CDN / HTTP (`Vary`)** | `Vary: Accept-Encoding, Authorization` (or URL path `/v2/:tenantId/...`) | Never vary on `User-Agent` (unbounded cardinality destroys CDN hit ratio!). |
| **Client State (TanStack Query)** | Query key arrays: `['v2', tenantId, 'catalog', { sort, category }]` | TanStack Query deterministically serializes object keys in query key arrays. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **Tenant isolation** | Build key for `t1` and `t2` with same `entity` and `id`. | Keys differ (`v2:t1:...` vs `v2:t2:...`). |
| **Delimiter collision resistance** | Build key for `(tenant="a:b", id="c")` vs `(tenant="a", id="b:c")`. | Keys differ due to `encodeURIComponent`. |
| **Query canonicalization** | Call `queryKey` with `{ b: "2", a: "1", noise: "x" }` and `{ a: "1", b: "2" }` (`allowedFields: ["a", "b"]`). | Produces identical key. |

## 14. When NOT to Use It
- **When you need range queries or secondary lookups:** Redis string keys (`GET`) only support exact-match lookup. If you need range queries (`score > 100`), use a Redis Sorted Set (`ZSET`) or query SQL directly.

## 15. Related Patterns
- [Versioned Keys and TTL](./03-versioned-keys-and-ttl.md) — Why `<version>` is always the first segment.
- [Negative Caching](./02-negative-caching.md) — Handling missing keys safely.
- [Layered Caching](./05-layered-caching.md) — Key and `Vary` design across CDN, L1, and L2.

## 16. Interview Questions
<details>
<summary>1. Why should you never put raw user email addresses or raw free-text search queries directly into Redis keys?</summary>
1) **Privacy:** Redis `MONITOR`, slowlogs, and memory-analysis tools expose key names in plaintext, leaking PII (emails). Hash PII with SHA-256 first. 2) **Cardinality:** Raw free-text search queries have unbounded cardinality and can fill Redis memory, evicting critical hot keys.
</details>

<details>
<summary>2. How can `tenant="a:b", id="c"` collide with `tenant="a", id="b:c"`, and how do you prevent it?</summary>
Naive string interpolation `${tenant}:${id}` produces `a:b:c` for both! Escaping each segment with `encodeURIComponent` (turning `:` into `%3A`) or hashing segments prevents delimiter-injection collisions.
</details>

<details>
<summary>3. Why is `Vary: User-Agent` an anti-pattern in CDN cache key design?</summary>
`User-Agent` has tens of thousands of minor browser/OS permutations. Including it in the CDN cache key shatters the cache hit ratio (unbounded cardinality), sending nearly every request back to the origin server.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Write a PII-safe email-lookup cache key helper</summary>
```js
import { createHash } from "node:crypto";

export function emailLookupKey(version, tenantId, rawEmail) {
  const normalized = String(rawEmail).trim().toLowerCase();
  const emailHash = createHash("sha256").update(normalized).digest("hex").slice(0, 32);
  return `${version}:${encodeURIComponent(tenantId)}:user_by_email:${emailHash}`;
}
```
</details>

## 18. Summary
- Always use deterministic, collision-free, tenant-scoped keys: `<version>:<tenantId>:<entity>:<normalizedId>`.
- Escape dynamic segments (`encodeURIComponent`) and hash PII (like emails) before putting them in keys.
- Canonicalize and allowlist query parameters before hashing, and never cache unbounded cardinality inputs without strict LRU isolation.

## 19. Further Reading
- [Redis Keys & Data Modeling Best Practices](https://redis.io/docs/latest/develop/data-types/)
- [HTTP `Vary` Header (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Vary)

---

**Navigation:** [Previous: Versioned Keys and TTL](./03-versioned-keys-and-ttl.md) | [Section Index](./README.md) | [Next: Layered Caching](./05-layered-caching.md)
