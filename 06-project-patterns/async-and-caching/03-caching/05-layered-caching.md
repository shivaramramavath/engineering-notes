# Layered Caching (Browser, CDN, App, DB)

> **Intent:** Stack Browser/CDN HTTP caching (`Cache-Control`, `ETag`, `Vary`), a tiny-TTL in-process L1 cache (~5s), and a shared Redis L2 cache to protect both the primary database and Redis from hot-key network saturation—while never caching private or `Set-Cookie` responses on shared CDNs.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Frontend + Backend) |
| **Prerequisites** | [Cache-Aside, Write-Through, and Invalidation](./00-cache-aside-write-through-and-invalidation.md), [Cache Key Design](./04-cache-key-design.md) |
| **Datastores** | Browser / CDN, In-Process L1 Memory, Redis L2, Primary SQL DB |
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
Even with Redis L2 caching, a single ultra-hot key (like `v2:global:feature_flags` or a viral homepage JSON) requested 50,000 times per second across 20 app servers still sends 50,000 network round trips/sec to **one** Redis shard—saturating Redis's single-threaded CPU and NIC bandwidth. Meanwhile, returning full 100 KB JSON payloads from your origin servers when nothing changed wastes egress bandwidth and user latency.

Conversely, blindly slapping `Cache-Control: public, max-age=300` on every API response causes a catastrophic security breach: a shared CDN caches User A's private profile or `Set-Cookie` session header and serves it to User B!

## 2. The Naive Approach (and Why It Fails)
```js
// NAIVE: Caching everything in CDN with public max-age, or hitting Redis on every request
export function sendResponseNaive(res, userSession, data) {
  // DANGER: If this endpoint sets a cookie or returns private user data,
  // a shared CDN will serve User A's response to User B!
  res.setHeader("Cache-Control", "public, max-age=300");
  res.json({ user: userSession.email, data });
}
```
**Why it fails:**
- **Shared-CDN privacy leak:** `public` tells Cloudflare/CloudFront/Fastly to store the response and serve it to *any* subsequent user.
- **Redis hot-key saturation:** Without an in-process L1 cache (`5s` TTL), every app server still hits Redis over TCP for unchanging config/flags on every single HTTP request.

## 3. Forces and Constraints
- **Strict public vs private boundary:**
  - **Public / shared data** -> `Cache-Control: public, max-age=60, stale-while-revalidate=300` + `ETag` at Browser/CDN.
  - **Private / authenticated data** -> `Cache-Control: private, no-store` (or `private, max-age=30` with `ETag` so only the user's own browser caches it, **never** a shared CDN!). Never emit `Set-Cookie` on CDN-cacheable responses.
- **Tiny-TTL L1 (`2–5s`) + Bounded Size:** In-process L1 caches are **not** invalidated across servers on writes—so their TTL must stay tiny (`<= 5s`) and their entry count capped (LRU) to avoid Node.js heap bloat.
- **Shared Redis L2 (`60–600s`):** Cross-instance shared cache invalidated via `DEL` on write.

## 4. The Pattern
Layer caches from closest-to-user to closest-to-DB:
1. **Browser / CDN Edge:** Serves public/static or `private`-browser-cached responses (`Cache-Control`, `ETag`, `304 Not Modified`). Zero origin traffic.
2. **In-Process L1 (App Memory, 5s TTL, max 1,000 keys):** Absorbs hot-key bursts in nanoseconds (0 network hops), shielding Redis L2.
3. **Redis L2 (Shared Cluster, 300s TTL + jitter):** Shared across all app instances; invalidated on DB commit.
4. **Primary SQL DB:** Authoritative source of truth.

```mermaid
flowchart LR
    Client["Browser"] -->|"Cache-Control / ETag"| CDN["CDN Edge (Public Only)"]
    CDN -->|"Origin Miss"| App["App Server L1 (5s TTL, LRU)"]
    App -->|"L1 Miss"| Redis["Redis L2 (300s TTL)"]
    Redis -->|"L2 Miss"| DB["Primary SQL DB"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION getLayered(l1Cache, l2Redis, dbLoader, key)
    // 1. Check In-Process L1 (tiny 5s TTL, 0 network hops)
    l1Hit = CALL l1Cache.get(key)
    IF l1Hit IS NOT NULL THEN
        RETURN l1Hit
    END IF

    // 2. Check Shared Redis L2 (300s TTL)
    l2Raw = CALL l2Redis.get(key)
    IF l2Raw IS NOT NULL THEN
        val = PARSE_JSON(l2Raw)
        CALL l1Cache.set(key, val, ttlMs=5000)
        RETURN val
    END IF

    // 3. Fallback to Primary DB
    val = CALL dbLoader()
    IF val IS NOT NULL THEN
        CALL l2Redis.setEx(key, 300 + RANDOM_INT(0, 60), TO_JSON(val))
        CALL l1Cache.set(key, val, ttlMs=5000)
    END IF
    RETURN val
END FUNCTION

FUNCTION setHttpCacheHeaders(res, isPublic, etag, maxAgeSec)
    IF isPublic THEN
        CALL res.setHeader("Cache-Control", "public, max-age=" + maxAgeSec + ", stale-while-revalidate=60")
        CALL res.setHeader("ETag", etag)
    ELSE
        // Private data: NEVER allow shared CDN caching
        CALL res.setHeader("Cache-Control", "private, no-store")
    END IF
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Two-tier L1 (bounded in-process 5s TTL) + L2 (Redis) cache (ES2024+)
export class LayeredCache {
  #l1 = new Map();
  #maxL1Entries;
  #l1TtlMs;
  #redis;

  constructor({ redis, maxL1Entries = 1000, l1TtlMs = 5000 }) {
    this.#redis = redis;
    this.#maxL1Entries = maxL1Entries;
    this.#l1TtlMs = l1TtlMs;
  }

  #getL1(key) {
    const entry = this.#l1.get(key);
    if (!entry) return undefined;

    if (Date.now() > entry.expiresAt) {
      this.#l1.delete(key);
      return undefined;
    }
    // Refresh LRU order
    this.#l1.delete(key);
    this.#l1.set(key, entry);
    return entry.value;
  }

  #setL1(key, value) {
    if (this.#l1.size >= this.#maxL1Entries && !this.#l1.has(key)) {
      const oldestKey = this.#l1.keys().next().value;
      this.#l1.delete(oldestKey);
    }
    this.#l1.set(key, { value, expiresAt: Date.now() + this.#l1TtlMs });
  }

  async getOrLoad(key, loader, { l2TtlSeconds = 300 } = {}) {
    const l1Val = this.#getL1(key);
    if (l1Val !== undefined) {
      return l1Val;
    }

    const l2Raw = await this.#redis.get(key);
    if (l2Raw !== null) {
      const parsed = JSON.parse(l2Raw);
      this.#setL1(key, parsed);
      return parsed;
    }

    const fresh = await loader();
    if (fresh !== null && fresh !== undefined) {
      const ttl = l2TtlSeconds + Math.floor(Math.random() * 60);
      await this.#redis.set(key, JSON.stringify(fresh), { exSeconds: ttl });
      this.#setL1(key, fresh);
    }
    return fresh;
  }

  async invalidate(key) {
    this.#l1.delete(key);
    await this.#redis.del(key);
  }
}
```

### Step-by-Step Explanation
1. **`#getL1(key)`** checks in-process `Map` with an explicit `expiresAt` timestamp. It re-inserts on hit to maintain LRU eviction order in `O(1)`.
2. **`#setL1(key, value)`** enforces `maxL1Entries` (e.g., 1,000) so L1 never leaks Node.js heap memory.
3. **`getOrLoad`** checks L1 -> L2 Redis -> Primary DB. A hot key requested 10,000 times in 5 seconds on one server hits L1 9,999 times and Redis only once!
4. **`invalidate(key)`** clears local L1 and Redis L2. Other app servers' L1 entries expire naturally within `<= 5s`.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant B as Browser
    participant CDN as CDN Edge
    participant S1 as App Server 1 (L1)
    participant R as Redis (L2)
    participant DB as Primary SQL DB

    B->>CDN: GET /public/config (If-None-Match: "v5")
    CDN-->>B: 304 Not Modified (0 origin hits!)

    Note over CDN,DB: On CDN Miss
    CDN->>S1: GET /public/config
    S1->>S1: Check L1 Map (5s TTL)
    alt L1 Hit
        S1-->>CDN: 200 OK (0 Redis hits!)
    else L1 Miss
        S1->>R: GET v2:global:config
        alt L2 Hit
            R-->>S1: JSON
            S1->>S1: Set L1 (5s)
        else L2 Miss
            S1->>DB: SELECT ...
            DB-->>S1: Rows
            S1->>R: SET EX 325
            S1->>S1: Set L1 (5s)
        end
        S1-->>CDN: 200 OK + Cache-Control: public, max-age=60
    end
```

## 7. Data Model & Constraints Required
```text
HTTP Headers (Public Cacheable Endpoint):
  Cache-Control: public, max-age=60, stale-while-revalidate=300
  ETag: "w/8f3a1c92"
  Vary: Accept-Encoding

HTTP Headers (Private User Endpoint):
  Cache-Control: private, no-store
```
```redis
# L2 Redis key (300s + jitter)
SET v2:global:feature_flags '{"darkMode":true}' EX 334
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (No L1 Cache + `Cache-Control: public` on Private Route):**
| Step | Layer | Traffic (50k req/s to `flags`) | Private `/me` Route | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CDN | Bypassed or leaks `/me`! | Cached publicly | **Security breach** on `/me` |
| 2 | Redis L2 | 50,000 req/s to 1 shard | — | Redis CPU 100%, latency spikes |

**Fixed (CDN `private, no-store` on `/me` + L1 5s TTL + Redis L2):**
| Step | Layer | Traffic (50k req/s to `flags`) | Private `/me` Route | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CDN | Absorbs public requests (`max-age=60`) | `private, no-store` (never cached at CDN) | Zero privacy leaks |
| 2 | App L1 (20 servers, 5s TTL) | Only `20 / 5 = 4 req/sec` reach Redis! | — | 99.99% reduction in Redis load |
| 3 | Redis L2 | 4 req/sec | Serves `/me` safely | Sub-ms latency across all tiers |

## 9. Round Trips, Locks & Consistency Level
- **L1 hit:** 0 network round trips (`< 0.01 ms`).
- **L2 hit:** 1 Redis round trip (`< 1 ms`).
- **Consistency:** Adding a 5s L1 cache introduces up to `5s` of cross-instance staleness after an invalidation (unless you broadcast invalidations via Redis Pub/Sub). Keep L1 TTL `<= 5s` or use it only for data that tolerates 5s lag.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **`Set-Cookie` on a CDN-cached response** | CDN strips `Set-Cookie` or caches User A's session cookie for User B! | Never emit `Set-Cookie` on any route with `Cache-Control: public`. |
| **L1 stale for 5s on another server after `invalidate()`** | Server 1 deletes L1 + L2; Server 2 still serves L1 for up to 5s. | Acceptable for 5s, or publish invalidations to a Redis Pub/Sub channel (`cache:inval`) so all servers delete L1 immediately. |
| **Mutating L1 objects in place** | Caller does `flags.darkMode = false` and mutates the shared in-memory object for all requests on that server! | Freeze L1 objects (`Object.freeze`) or clone before returning if callers mutate results. |

## 11. Security & Privacy Notes
- **Never cache `Set-Cookie`, `Authorization`-dependent data, or PII on a shared CDN:** Always set `Cache-Control: private, no-store` (or `private, max-age=...` for browser-only caching) on authenticated responses.
- **CDN `Vary` safety:** Only `Vary` on safe, low-cardinality headers like `Accept-Encoding`. Never `Vary: Cookie`.

## 12. Datastore Variants
| Layer | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Browser** | `Cache-Control: private, max-age=60` + `ETag` (`If-None-Match` -> `304`) | Browser-only; safe for a single user's own device (still use `no-store` for banking/sensitive screens on shared PCs). |
| **CDN (Cloudflare / CloudFront)** | `Cache-Control: public, s-maxage=300, stale-while-revalidate=60` | `s-maxage` overrides `max-age` for shared CDNs while letting browsers use a shorter `max-age`. |
| **In-Process L1 (Node.js)** | Bounded `Map` LRU with `5s` TTL | Cap max entries (`1,000`) and freeze/clone values to avoid heap OOM or accidental mutation. |
| **Redis L2** | `GET` / `SET ... EX` | Use Redis Client-Side Caching (`CLIENT TRACKING ON`) if you need automatic L1 invalidation on Redis 6+. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **L1 absorbs repeat reads** | Call `getOrLoad("k", loader)` twice within 1s. | `redis.get` called **1** time; `loader` called **1** time. |
| **L1 expires after 5s** | Advance clock by `5001 ms`; call `getOrLoad("k", loader)`. | `redis.get` is called again; refreshes L1. |
| **L1 LRU eviction** | Set `maxL1Entries = 2`; insert keys `a`, `b`, `c`. | Key `a` is evicted from L1; `b` and `c` remain. |
| **Private header check** | Request authenticated `/me` endpoint. | Response has `Cache-Control: private, no-store` and no `public`. |

## 14. When NOT to Use It
- **Strict immediate read-after-write across servers:** Do not put a 5s L1 cache in front of data where User A writes on Server 1 and immediately reads on Server 2 expecting zero lag (unless wired with Redis Pub/Sub invalidation).
- **Large per-user payloads:** Caching 500 KB user blobs in Node.js L1 RAM will trigger GC pauses and OOM; keep L1 for small, shared hot keys.

## 15. Related Patterns
- [Cache-Aside, Write-Through, and Invalidation](./00-cache-aside-write-through-and-invalidation.md) — Core L2 Redis caching.
- [ETags and Conditional Requests](../../api-patterns/01-resources/08-etags-and-conditional-requests.md) — HTTP `304 Not Modified` semantics.
- [Consistency Risks](./06-consistency-risks.md) — Managing staleness across layers.

## 16. Interview Questions
<details>
<summary>1. Why add a 5-second in-process L1 cache in front of Redis if Redis is already sub-millisecond?</summary>
Even at 0.5 ms per call, 50,000 requests/sec for a single hot key (like feature flags) still sends 50,000 TCP round trips/sec to one Redis shard, saturating its single thread or network interface. A 5-second L1 cache reduces that to `1 request per 5 seconds per app server`—a 99.99% reduction in Redis load.
</details>

<details>
<summary>2. What is the difference between `Cache-Control: private, max-age=60` and `Cache-Control: public, max-age=60`?</summary>
`public` allows shared intermediaries (CDNs, corporate proxies) to cache the response and serve it to other users. `private` forbids shared CDNs from caching it, allowing only the individual user's browser to cache it locally.
</details>

<details>
<summary>3. Why should you NEVER emit `Set-Cookie` on a response with `Cache-Control: public`?</summary>
If a CDN caches a response containing `Set-Cookie: session_id=...`, it could either hand User A's session cookie to User B (account takeover) or cause unpredictable auth behavior. Always separate static/public cacheable routes from session-setting routes.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Add Redis Pub/Sub L1 invalidation to LayeredCache</summary>
```pseudo
// On write:
CALL redis.del(key)
CALL redis.publish("l1:invalidate", key)

// On every app server startup:
SUBSCRIBE "l1:invalidate" -> ON_MESSAGE(key):
    CALL l1Cache.delete(key)
```
</details>

## 18. Summary
- Layer caching across **Browser/CDN** -> **In-Process L1 (tiny ~5s TTL)** -> **Redis L2** -> **Primary DB**.
- **Never** cache `Set-Cookie` or private user data on a shared CDN (`Cache-Control: private, no-store`).
- Bound L1 size (LRU) and keep L1 TTL short (`<= 5s`) to protect Redis from hot keys without causing long cross-instance staleness.

## 19. Further Reading
- [MDN: HTTP Caching (`Cache-Control`, `ETag`)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
- [Redis Client-Side Caching](https://redis.io/docs/latest/develop/reference/client-side-caching/)

---

**Navigation:** [Previous: Cache Key Design](./04-cache-key-design.md) | [Section Index](./README.md) | [Next: Consistency Risks](./06-consistency-risks.md)
