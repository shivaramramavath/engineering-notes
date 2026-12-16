# Cache Read Patterns `[code]`

> How an application or cache layer fetches data on a hit, miss, or near-expiry event—determining tail latency, origin protection, and staleness behaviour under load.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching (Pattern) |
| **Level** | Intermediate |
| **Prerequisites** | [Why, Where, and What to Cache](./00-why-where-and-what-to-cache.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Patterns & Diagrams](#3-the-patterns--diagrams)
4. [Step-by-Step Flows](#4-step-by-step-flows)
5. [Comparison Table](#5-comparison-table)
6. [Implementation Sketch (Node.js)](#6-implementation-sketch-nodejs)
7. [Scaling Behaviour & Traffic Spikes (1x -> 10x -> 100x)](#7-scaling-behaviour--traffic-spikes-1x---10x---100x)
8. [Where It Breaks & Failure Modes](#8-where-it-breaks--failure-modes)
9. [Real-World Examples (DOCUMENTED / INFERRED)](#9-real-world-examples-documented--inferred)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. The Problem

When a read request arrives, the system must answer two questions:
1. **Who orchestrates the origin fetch on a miss?** (The application code, or the cache library/proxy?)
2. **What happens when an entry is expired or about to expire under heavy concurrency?** (Block the user while fetching synchronously, or serve stale/warmed data and refresh asynchronously?)

Choosing the wrong read pattern turns normal TTL expiration into a tail-latency spike or a database outage.

---

## 2. Forces & Constraints

- **Tail latency (`p99`) vs. freshness:** Synchronous miss fills block the caller for `L_origin` (`20–200 ms`). Serving slightly stale data (`SWR`) or refreshing early (`Refresh-Ahead`) keeps `p99` flat at `L_cache` (`~1 ms`).
- **Origin protection:** Under `1,000` concurrent misses on the same key, naive Cache-Aside sends `1,000` identical queries to the DB (**Cache Stampede**; see [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md)).
- **Coupling & operational ownership:** Application-managed Cache-Aside is easy to adopt with Redis/Valkey; Read-Through requires a loader plugin or caching middleware.

---

## 3. The Patterns & Diagrams

### 3.1 Cache-Aside vs. Read-Through

```mermaid
flowchart LR
    subgraph CA["Cache-Aside (App Orchestrates)"]
        A1["App"] -->|"1. GET key"| C1["Cache"]
        C1 -.->|"2. Miss"| A1
        A1 -->|"3. Query"| D1["Origin DB"]
        A1 -->|"4. SET key"| C1
    end
    subgraph RT["Read-Through (Cache/Loader Orchestrates)"]
        A2["App"] -->|"1. GET key"| C2["Cache + Loader"]
        C2 -->|"2. Miss -> Load"| D2["Origin DB"]
        D2 -->|"3. Populate & Return"| C2
    end
```

*Legend: Dashed arrow indicates a cache miss returned to the caller; solid arrows show data flow.*

### 3.2 Refresh-Ahead & Stale-While-Revalidate (SWR)

- **Refresh-Ahead:** On a cache hit where remaining TTL falls below a threshold (e.g., `< 20%` of TTL, or probabilistic XFetch), the reader gets the current value immediately and triggers an async background refresh **before** expiry.
- **Stale-While-Revalidate (`stale-while-revalidate`, RFC 5861):** When an entry's soft TTL has expired (it is *stale*, but still within the SWR window), the cache immediately returns the stale value to the caller and triggers **one** non-blocking background revalidation.
- **Stale-If-Error (`stale-if-error`, RFC 5861):** If the origin returns `5xx` or times out during revalidation, the cache continues serving the stale value for a bounded grace window instead of failing the user request.

---

## 4. Step-by-Step Flows

1. **Cache-Aside (Lazy Loading):**
   - App checks cache (`GET key`).
   - On hit: return deserialized value.
   - On miss: app queries origin DB, writes result to cache (`SET key val EX ttl`), and returns value.
   - *Note:* Cache failures can be degraded gracefully (fall through to DB if circuit breaker allows).
2. **Read-Through (Loader Abstraction):**
   - App calls `cache.get(key)` without knowing about the DB.
   - Cache provider checks memory; on miss, invokes a registered `Loader(key)` function, stores the returned value, and returns it to the app.
   - Naturally pairs with per-key **single-flight** coalescing inside the loader.
3. **Refresh-Ahead:**
   - App reads `{ value, softExpiresAt }` (or checks Redis `TTL`).
   - If `now < softExpiresAt`: return `value`.
   - If `softExpiresAt <= now < hardExpiresAt`: return `value` immediately, and if no refresh is in flight for `key`, enqueue/spawn an async refresh.
4. **Stale-While-Revalidate & Stale-If-Error:**
   - Soft TTL expired -> serve stale immediately (`200 OK`, `p99` unaffected) + async background fetch.
   - If background fetch succeeds -> overwrite cache with fresh value and new soft/hard TTLs.
   - If background fetch fails (DB down / `503`) -> keep serving stale within `stale-if-error` window while emitting alerts.

---

## 5. Comparison Table

| Pattern | Hit Latency | Miss Latency | Staleness | Origin Load on Spike | Complexity | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Cache-Aside** | `~1 ms` | `L_origin` (blocking) | Bounded by TTL / invalidation | High without single-flight | Low | General-purpose Redis/Valkey caching |
| **Read-Through** | `~1 ms` | `L_origin` (coalesced) | Bounded by TTL / invalidation | Low (1 per miss if coalesced) | Medium | Standardized data-access layers, L1 libs (Caffeine) |
| **Refresh-Ahead** | `~1 ms` | `~1 ms` (never expires if hot) | Low (proactive refresh) | Very low (1 async refresh) | Medium–High | Predictable hot keys (homepage, configs, leaderboards) |
| **SWR + Stale-If-Error** | `~1 ms` | `~1 ms` (within stale window) | Explicit (`softTTL + swrWindow`) | Minimal (`1` async revalidation) | Medium | Feeds, catalogs, CDN/API responses where `p99` > strict freshness |

---

## 6. Implementation Sketch (Node.js)

> Per `SDC-ADR-001` & `SDC-ADR-003`: verified pure-logic control flow in Node.js `v24.11.1`; `redis` calls represent `ioredis`-style client operations.

```js
// 1. Cache-Aside with in-process single-flight coalescing
const inflight = new Map();

async function getCacheAside(redis, key, ttlSec, fetchFromDb) {
  const cached = await redis.get(key);
  if (cached !== null) return JSON.parse(cached);

  if (inflight.has(key)) return inflight.get(key);

  const p = (async () => {
    const fresh = await fetchFromDb(key);
    if (fresh !== null) {
      await redis.set(key, JSON.stringify(fresh), 'EX', ttlSec);
    }
    return fresh;
  })().finally(() => inflight.delete(key));

  inflight.set(key, p);
  return p;
}

// 2. Read-Through Loader Abstraction
class ReadThroughCache {
  constructor(store, loader, ttlSec) {
    this.store = store;   // e.g., Redis or L1 Map wrapper
    this.loader = loader; // async (key) => value
    this.ttlSec = ttlSec;
    this.inflight = new Map();
  }
  async get(key) {
    const hit = await this.store.get(key);
    if (hit !== undefined && hit !== null) return hit;
    if (this.inflight.has(key)) return this.inflight.get(key);

    const p = (async () => {
      const val = await this.loader(key);
      await this.store.set(key, val, this.ttlSec);
      return val;
    })().finally(() => this.inflight.delete(key));

    this.inflight.set(key, p);
    return p;
  }
}

// 3. Stale-While-Revalidate (SWR) + Stale-If-Error envelope
async function getSWR(store, key, softTtlMs, hardTtlMs, fetchFromDb) {
  const now = Date.now();
  const entry = await store.get(key); // { value, softExp, hardExp }

  if (entry && now < entry.softExp) {
    return entry.value; // Fresh hit
  }

  if (entry && now < entry.hardExp) {
    // Stale hit: return immediately, trigger single async revalidation
    if (!inflight.has(key)) {
      const bg = (async () => {
        try {
          const fresh = await fetchFromDb(key);
          await store.set(key, {
            value: fresh,
            softExp: Date.now() + softTtlMs,
            hardExp: Date.now() + hardTtlMs,
          });
        } catch {
          // Stale-If-Error: keep existing stale entry until hardExp
        }
      })().finally(() => inflight.delete(key));
      inflight.set(key, bg);
    }
    return entry.value;
  }

  // Hard miss (cold start or past hardExp): synchronous load
  const fresh = await fetchFromDb(key);
  await store.set(key, {
    value: fresh,
    softExp: now + softTtlMs,
    hardExp: now + hardTtlMs,
  });
  return fresh;
}
```

---

## 7. Scaling Behaviour & Traffic Spikes (1x -> 10x -> 100x)

In our `1,000`-concurrent-request stampede simulation (`sdc_results.json`, `"simulation, illustrative"`):
- **Naive Cache-Aside:** `1,000` requests hit the DB (`dbNaive = 1000`).
- **Single-Flight Read-Through:** `1` request hits the DB (`dbSingleFlight = 1`).
- **Stale-While-Revalidate (SWR):** `1` async request hits the DB (`dbSWR = 1`), and all `1,000` callers receive immediate responses (`staleServed = 1000`) with zero origin-blocking tail latency.

| Load Tier | Cache-Aside Behaviour | SWR / Refresh-Ahead Behaviour |
| :--- | :--- | :--- |
| **1x** | Occasional single-user miss pays `50 ms` DB latency. | `p99` stays `~1 ms` even during refreshes. |
| **10x** | Key expiry triggers mini-stampedes (`10–50` concurrent DB queries per pod) unless coalesced. | `1` background refresh per pod (or cluster with distributed lock); `p99` unaffected. |
| **100x (Flash Crowd)** | **Cold-key or expired-key stampede** can saturate DB connections across `N` app pods (`N × 1` even with per-pod single-flight). | `SWR + Stale-If-Error` keeps serving at `~1 ms` even if the origin DB is momentarily overwhelmed or degraded. |

---

## 8. Where It Breaks & Failure Modes

See [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md) for canonical definitions.

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Stampede on Cold/Expired Key** | Latency spikes + DB CPU `100%` on expiry. | Naive Cache-Aside lets all concurrent misses hit DB. | Single-flight + distributed lease or SWR. |
| **Refresh-Ahead Wasted Work** | High background DB load on idle keys. | Refresh-Ahead schedules refreshes for keys that never get read again (or uses fixed timers on cold keys). | Trigger Refresh-Ahead **only on read access** near expiry (not blind cron), or use XFetch. |
| **SWR Unbounded Stale Window** | Users see hours-old prices after an origin outage. | `hardTtl` / `stale-if-error` window set too long for sensitive fields. | Cap `hardTtl` per domain SLA; exclude strongly consistent data (balances, inventory) from SWR. |
| **Cache-Aside Read-Then-Fill Race** | Stale value overwrites newer DB write. | Slow reader misses, reads old DB row, and `SET`s it after a concurrent writer committed. | Versioned keys, short TTLs, or CDC invalidation ([Invalidation Strategies](./04-invalidation-strategies.md)). |

---

## 9. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — HTTP & CDN Edge (`RFC 9111` & `RFC 5861`):** Standard CDNs (Cloudflare, Fastly, CloudFront) implement `Cache-Control: max-age=60, stale-while-revalidate=300, stale-if-error=86400` directly at PoPs, serving stale HTML/API responses in `< 20 ms` while revalidating asynchronously or surviving origin `502/503` outages.
- **DOCUMENTED — Caffeine (`Java` L1 Cache):** Implements `LoadingCache` (Read-Through with per-key coalescing) and `refreshAfterWrite` (SWR-style async reload on read after soft expiry).
- **INFERRED — E-commerce Product Pages:** Typically use Cache-Aside or SWR for product descriptions/reviews (`stale-while-revalidate` safe), while bypassing cache or using strict versioned keys for checkout inventory/pricing.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the practical difference between Cache-Aside and Read-Through?</summary>

- **Concise Answer:** In **Cache-Aside**, the application code talks to both the cache and the DB. In **Read-Through**, the application only talks to the cache, and the cache (via a loader plugin) fetches from the DB on a miss.
- **Go Deeper:** Read-Through centralizes serialization, TTLs, and single-flight coalescing so multiple callers don't duplicate boilerplate. However, Redis/Valkey servers don't natively call your SQL DB—so "Read-Through" in Node.js/Go/Java usually means an application-level cache wrapper/library (like Caffeine) or a sidecar proxy.
- **Common Trap:** Claiming Redis natively performs Read-Through SQL queries out of the box.
</details>

<details>
<summary>2. [Intermediate] How does Refresh-Ahead differ from Stale-While-Revalidate (SWR)?</summary>

- **Concise Answer:** **Refresh-Ahead** triggers a background refresh *before* the entry becomes stale (while still fresh), whereas **SWR** triggers the background refresh *after* the soft TTL expires (serving the stale value during the refresh window).
- **Go Deeper:** Refresh-Ahead minimizes staleness if the refresh finishes before expiry, but risks refreshing keys that aren't accessed again right after. SWR guarantees you only refresh keys that are actually requested after soft expiry, at the cost of serving a stale response to the first few post-expiry callers.
- **Common Trap:** Confusing Refresh-Ahead with a background cron job that pre-warms every key regardless of traffic.
</details>

<details>
<summary>3. [Intermediate] Why doesn't per-process single-flight completely eliminate cache stampedes in a 50-pod Kubernetes deployment?</summary>

- **Concise Answer:** Per-process `inflight` maps only coalesce misses *within* each pod. If `50` pods all miss the same expired Redis key simultaneously, `50` queries still hit the DB.
- **Go Deeper:** At `50` pods, `50` DB queries may still be acceptable—or fatal for an expensive `2`-second aggregation. To reduce `50` down to `1`, combine per-pod single-flight with a **distributed lease/lock** in Redis, **XFetch** probabilistic early refresh, or **SWR** with a shared Redis refresh flag.
- **Common Trap:** Assuming an in-memory `Map` of promises protects the database across horizontally scaled pods.
</details>

<details>
<summary>4. [Advanced] In SWR, what happens if the origin DB takes 10 seconds to respond during a spike, and your `hardTtl` is 30 seconds?</summary>

- **Concise Answer:** As long as `now < hardExp` and the single background refresh is deduplicated, callers continue getting the stale value in `~1 ms` without queuing behind the `10`-second DB query.
- **Go Deeper:** You must ensure the background refresh has a **strict timeout** (e.g., `3 s`) and **circuit breaker**. Otherwise, if the DB hangs indefinitely, the `inflight` promise could stay pinned for minutes, delaying recovery after the DB comes back.
- **Common Trap:** Forgetting timeouts on background revalidation promises, leaving `inflight.has(key)` stuck `true` for the duration of a hung TCP socket.
</details>

<details>
<summary>5. [Curveball] You implement Cache-Aside with negative caching (`null` cached for 30s) for user profiles. A new user signs up, and immediately gets `404 Not Found` on their profile. Why?</summary>

- **Concise Answer:** Before signup completed, a pre-check or prefetch missed and wrote a negative cache entry (`null` for `30s`). After the user row was inserted into the DB, the `30s` negative cache wasn't invalidated.
- **Go Deeper:** Whenever you use negative caching, **writes/creates must also delete the cache key** (or bypass negative cache on post-signup redirect with a read-your-own-writes token).
- **Common Trap:** Treating `DEL` on `INSERT` as unnecessary because "the key wasn't in the cache yet."
</details>

---

## 11. Further Reading
- [RFC 5861: HTTP Cache-Control Extensions for Stale Content (`stale-while-revalidate`, `stale-if-error`)](https://www.rfc-editor.org/rfc/rfc5861)
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
- [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md)

---

**Navigation:** [Prev: Why, Where, and What to Cache](./00-why-where-and-what-to-cache.md) | [Module Index](./README.md) | [Next: Write Patterns](./02-write-patterns.md)
