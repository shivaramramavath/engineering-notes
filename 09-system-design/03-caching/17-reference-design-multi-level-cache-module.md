# Reference Design: Multi-Level Cache Module `[code]`

> Conceptual and interface-level architecture for a production multi-level cache (`L1` in-memory + `L2` Redis) with single-flight coalescing, tag invalidation, metrics, and a verified Node.js implementation sketch.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching & Reference Architecture |
| **Level** | Intermediate -> Advanced |
| **Prerequisites** | [Local, Distributed & Multi-Level Caches](./11-local-distributed-and-multi-level-caches.md), [Stampede & Breakdown Protection](./08-stampede-and-breakdown-protection.md) |
| **Time to Read** | 30–35 minutes |
| **Status** | Complete (Node.js sketch verified on `v24.11.1`) |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [Component Architecture & Interfaces](#3-component-architecture--interfaces)
4. [Implementation Sketch (Node.js)](#4-implementation-sketch-nodejs)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Test Plan & Verification](#7-test-plan--verification)
8. [Interview Questions](#8-interview-questions)
9. [Further Reading](#9-further-reading)

---

## 1. What It Is & Why It Exists

Most backend services start with ad-hoc `redis.get` / `redis.set` calls scattered across controllers. That quickly breaks down under load: no L1 hot-key shield, no single-flight stampede protection, inconsistent TTLs, no tag invalidation, and no per-prefix metrics.

A **Multi-Level Cache Module** encapsulates these policies behind a single, composable interface (`getOrLoad`, `invalidateKey`, `invalidateTag`), keeping business logic clean and making 10x–100x spike protections automatic. For framework-specific NestJS integration, see [NestJS Caching](../../03-backend/nestjs/05-advanced/01-caching/README.md).

---

## 2. Intuition & Mental Model

Think of the module as a **three-stage funnel** with a **deduplication gate**:
1. **L1 (`L1MemoryStore`):** Bounded in-process LRU (`~100 ns` lookup, short TTL e.g. `20%` of L2 TTL). Absorbs ultra-hot keys before they hit the network.
2. **L2 (`L2RedisStore`):** Shared distributed cache (`~0.5–1 ms` RTT, full TTL + jitter + tag index).
3. **Single-Flight Gate (`inflight` Map):** If both L1 and L2 miss, concurrent callers on the same pod share **one** `Promise` to the DB loader.

---

## 3. Component Architecture & Interfaces

```mermaid
flowchart LR
    Caller[Service / @Cacheable] --> ML[MultiLevelCache]
    ML -->|1. Check| L1[L1MemoryStore LRU]
    ML -->|2. Check| L2[L2RedisStore]
    ML -->|3. Coalesce| SF[Inflight Single-Flight]
    SF -->|4. Load| DB[(Origin Loader)]
    Bus[Invalidation Bus / PubSub] -->|Evict L1| L1
```

*Legend: Reads cascade L1 -> L2 -> Single-Flight Loader. Writes/invalidations delete L2 and broadcast via Pub/Sub or `CLIENT TRACKING` to evict L1 across all pods.*

### 3.1 Core Interfaces (Language-Neutral)
- **`CacheStore`:** `get(key) -> T | null`, `set(key, val, ttlMs, tags?) -> void`, `del(key) -> void`
- **`L1MemoryStore`:** Bounded `maxEntries` + LRU eviction + monotonic/wall-clock expiry check.
- **`L2RedisStore`:** Wraps `ioredis` with `5–20 ms` timeout, circuit breaker, key-version prefix, and Redis `SET` tag index (`tag:<name> -> Set<key>`).
- **`TTLPolicy`:** Computes `ttlMs = baseTtlMs * (1 + jitter(-0.1..+0.1))` and `l1TtlMs = min(maxL1Ttl, ttlMs * 0.2)`.
- **`InvalidationBus`:** Publishes `invalidateKey` / `invalidateTag` events (Redis Pub/Sub or `CLIENT TRACKING`) so peer pods purge L1 immediately.
- **`CacheMetrics`:** Counters for `l1Hits`, `l2Hits`, `misses`, `coalesced`, `loads`, `errors`, `l1Evictions`.
- **`Decorators`:** `@Cacheable({ key, ttlMs, tags })` and `@CacheEvict({ key, tags })` wrap service methods cleanly without leaking cache plumbing.

---

## 4. Implementation Sketch (Node.js)

> Verified on **Node.js `v24.11.1`** (`E:\Learning\sdc-scratch\verify_batch4.mjs`). Uses built-in `Map` insertion order for O(1) L1 LRU; `L2RedisStore` shows the `ioredis` pipeline pattern.

```js
// L1MemoryStore: bounded O(1) LRU using JS Map insertion order
export class L1MemoryStore {
  constructor(maxEntries = 1000) {
    this.maxEntries = maxEntries;
    this.map = new Map();
  }
  async get(key) {
    const entry = this.map.get(key);
    if (!entry) return null;
    if (entry.expiresAt <= Date.now()) {
      this.map.delete(key);
      return null;
    }
    this.map.delete(key); // refresh LRU position
    this.map.set(key, entry);
    return entry.value;
  }
  async set(key, value, ttlMs) {
    if (this.map.has(key)) this.map.delete(key);
    else if (this.map.size >= this.maxEntries) {
      this.map.delete(this.map.keys().next().value); // evict LRU
    }
    this.map.set(key, { value, expiresAt: Date.now() + ttlMs });
  }
  async del(key) {
    this.map.delete(key);
  }
}

// MultiLevelCache: L1 -> L2 -> Single-Flight Loader + Tag Invalidation
export class MultiLevelCache {
  constructor({ l1, l2, defaultTtlMs = 60_000, l1Ratio = 0.2 }) {
    this.l1 = l1;
    this.l2 = l2;
    this.defaultTtlMs = defaultTtlMs;
    this.l1Ratio = l1Ratio;
    this.inflight = new Map();
    this.metrics = { l1Hits: 0, l2Hits: 0, misses: 0, coalesced: 0, loads: 0 };
  }

  async getOrLoad(key, loader, opts = {}) {
    const v1 = await this.l1.get(key);
    if (v1 !== null) { this.metrics.l1Hits++; return v1; }

    const v2 = await this.l2.get(key);
    if (v2 !== null) {
      this.metrics.l2Hits++;
      const l1Ttl = Math.max(100, Math.floor((opts.ttlMs ?? this.defaultTtlMs) * this.l1Ratio));
      await this.l1.set(key, v2, l1Ttl);
      return v2;
    }

    if (this.inflight.has(key)) {
      this.metrics.coalesced++;
      return this.inflight.get(key);
    }

    this.metrics.misses++;
    const promise = (async () => {
      try {
        this.metrics.loads++;
        const value = await loader();
        const ttlMs = opts.ttlMs ?? this.defaultTtlMs;
        await this.l2.set(key, value, ttlMs, opts.tags ?? []);
        await this.l1.set(key, value, Math.max(100, Math.floor(ttlMs * this.l1Ratio)));
        return value;
      } finally {
        this.inflight.delete(key);
      }
    })();

    this.inflight.set(key, promise);
    return promise;
  }

  async invalidateKey(key) {
    await Promise.all([this.l1.del(key), this.l2.del(key)]);
  }

  async invalidateTag(tag) {
    const keys = await this.l2.invalidateTag(tag);
    await Promise.all(keys.map((k) => this.l1.del(k)));
    return keys.length;
  }
}
```

### `L2RedisStore` (`ioredis` Pattern)
In production, `L2RedisStore.set(key, val, ttlMs, tags)` pipelines `SET key json PX ttlMs` + `SADD tag:<t> key` + `PEXPIRE tag:<t> ttlMs` (and `invalidateTag` reads `SMEMBERS`, deletes in chunks, and publishes the cleared keys onto the invalidation bus).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Baseline):** L2 handles most traffic; L1 absorbs hot config/user keys; single-flight rarely triggers.
- **10x Load:** L1 hit ratio absorbs hot-key read spikes in-process (`~100 ns`), protecting Redis shards from single-key saturation.
- **100x Load:** `inflight` coalescing collapses 50+ concurrent misses per pod into 1 DB query (verified in test run: `50` concurrent calls -> `1` load, `49` coalesced). Adding cross-pod L2 lease/lock + circuit breaker prevents DB collapse if Redis slows down.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **L2 (Redis) timeout** | `getOrLoad` stalls waiting on L2 | Redis overloaded or network partition | Wrap L2 calls in `10–20 ms` timeout + circuit breaker; fall through to DB bulkhead |
| **Loader throws error** | `inflight` promise rejects for all waiters | DB transient error | `finally { this.inflight.delete(key); }` ensures next request retries cleanly (never cache error) |
| **Tag set grows huge** | `SMEMBERS tag:global` blocks Redis | Unbounded tag cardinality | Avoid coarse global tags; use versioned namespace keys (`ns:v5:key`) instead |
| **Stale L1 across pods** | Pod A sees old value after Pod B writes | No invalidation broadcast | Keep L1 TTL short (`5–30 s`) and subscribe to Redis `CLIENT TRACKING` / Pub/Sub |

---

## 7. Test Plan & Verification

1. **Single-Flight Coalescing:** Fire `50` concurrent `getOrLoad` calls on a cold key -> assert `loads === 1`, `coalesced === 49`, `misses === 1`. *(Verified PASS on Node.js `v24.11.1`)*
2. **L1 LRU Eviction:** Configure `maxEntries = 2`, insert `k1`, `k2`, touch `k1`, insert `k3` -> assert `k2` is evicted and `k1`, `k3` remain. *(Verified PASS)*
3. **Tag Invalidation:** Populate keys with `tags: ['user:u1']`, call `invalidateTag('user:u1')` -> assert both L1 and L2 return `null`. *(Verified PASS)*
4. **L2 Failure / Fail-Open:** Simulate L2 throwing timeout -> assert circuit breaker opens and loader still serves within DB bulkhead limits.

---

## 8. Interview Questions

<details>
<summary>1. [Intermediate] Why should L1 TTL always be significantly shorter than L2 TTL?</summary>

- **Concise Answer:** Because L1 is local to each pod and harder to invalidate synchronously across a fleet; a shorter L1 TTL (e.g., `10–20%` of L2 TTL) bounds cross-pod staleness even if an invalidation broadcast is delayed or dropped.
- **Go Deeper:** Even with Redis `CLIENT TRACKING` or Pub/Sub, network partitions can drop messages, so L1 TTL acts as a hard safety ceiling.
- **Common Trap:** Setting L1 TTL = L2 TTL = 1 hour without an invalidation bus, causing 1-hour split-brain reads across pods.
</details>

<details>
<summary>2. [Intermediate] What happens in `MultiLevelCache` if `loader()` rejects and you forget `finally { this.inflight.delete(key); }`?</summary>

- **Concise Answer:** The rejected `Promise` stays in `inflight` forever, causing every future request for that key on that pod to fail permanently until the pod restarts.
- **Go Deeper:** Using `finally` guarantees cleanup on both success and failure so subsequent requests can retry.
- **Common Trap:** Only deleting from `inflight` inside the `try` block after `await loader()`.
</details>

<details>
<summary>3. [Advanced] How do you handle `invalidateTag` when a single tag maps to 500,000 keys?</summary>

- **Concise Answer:** Don't use `SMEMBERS` + `DEL` on a 500k-key tag—it will block Redis. Instead, use **generation/namespace versioning**: store a tiny counter `tag:catalog:gen = 42` and embed `42` in the cache keys (`catalog:42:item:1`).
- **Go Deeper:** Invalidating all 500k keys becomes a single `INCR tag:catalog:gen` (`O(1)`), and old `41` keys expire naturally via TTL.
- **Common Trap:** Building tag sets for high-cardinality categories and triggering multi-second Redis stalls on `invalidateTag`.
</details>

---

## 9. Further Reading
- [NestJS Caching Module](../../03-backend/nestjs/05-advanced/01-caching/README.md)
- [Local, Distributed & Multi-Level Caches](./11-local-distributed-and-multi-level-caches.md)

---

**Navigation:** [Prev: Caching Pitfalls & Anti-Patterns](./16-caching-pitfalls-and-anti-patterns.md) | [Module Index](./README.md) | [Next: Caching Interview & Practice](./18-interview-and-practice.md)
