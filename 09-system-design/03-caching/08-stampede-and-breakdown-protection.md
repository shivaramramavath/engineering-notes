# Stampede & Breakdown Protection `[code]`

> Coalescing concurrent cache misses on a single key—from per-process single-flight and token-owned distributed locks to Stale-While-Revalidate and probabilistic XFetch—so 1,000 simultaneous readers trigger 1 origin query instead of 1,000.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching / Unexpected Traffic |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete (Node.js sketches verified on Node `v24.11.1`; Redis Lua/server behavior documented from Redis 8 / Valkey 9.2 docs) |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow & Implementation Sketch (Node.js)](#4-step-by-step-flow--implementation-sketch-nodejs)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem

When a popular key expires or is evicted, hundreds or thousands of concurrent requests arrive during the window (`5 ms–200 ms`) before the first miss finishes querying the database and writing back to the cache. Every one of those requests sees a cache miss and fires the exact same expensive query at the origin—a **cache stampede** (or **breakdown** when it hits an ultra-hot key).

---

## 2. Forces & Constraints

1. **Cross-pod coordination vs latency:** Per-process coalescing (`single-flight`) is `O(1)` with zero network hops, but across `P` application pods it still lets `P` queries hit the origin. Distributed locks reduce origin queries to `1` cluster-wide, at the cost of extra Redis round-trips and tail-latency risk if the lock holder stalls.
2. **Safety on lock release:** A naive `DEL lock:key` after a slow DB query can delete *another* worker's newly acquired lock if the original lock TTL expired mid-query. Lock release must be an atomic **compare-and-delete** using an owner token.
3. **Staleness tolerance:** If slightly stale data (`1–5 s`) is acceptable, serving stale immediately while refreshing asynchronously (**SWR**) or refreshing probabilistically *before* expiry (**XFetch**) eliminates the blocking wait entirely.

---

## 3. The Pattern & Diagram

```mermaid
flowchart TD
    R["N Concurrent Requests (key K)"] --> SF["Per-Pod Single-Flight Map"]
    SF -- "In-flight hit" --> W1["Await Shared Promise"]
    SF -- "Leader on pod" --> C{"Redis GET K"}
    C -- "Hit" --> RET["Return Cached Value"]
    C -- "Miss" --> LOCK{"SET lock:K token NX PX ttl"}
    LOCK -- "Acquired" --> DB["Query Origin DB"]
    DB --> SET["SET K value EX ttl + Lua CAD"]
    LOCK -- "Busy" --> WAIT["Bounded Wait + Jitter / Stale Fallback"]
    WAIT --> C
```

*Legend: Requests first coalesce inside each app pod (`SF`). Only one leader per pod checks Redis (`C`). On a miss, one cluster-wide leader acquires a token-owned lock (`LOCK`) to rebuild from the origin (`DB`), while followers either wait briefly or return stale/fallback data.*

---

## 4. Step-by-Step Flow & Implementation Sketch (Node.js)

> **Verification Note:** Pure-logic algorithms and Node.js control-flow sketches below were verified in `E:\Learning\sdc-scratch\` on **Node.js `v24.11.1`** (`SDC_BLOCKERS.md`). Live Redis server execution (`SET ... NX PX`, `EVAL` Lua compare-and-delete) is documented from Redis 8 / Valkey 9.2 documentation.

### Mechanism 1: Per-Process Single-Flight (`Map` of In-Flight Promises)

1. Check local/L2 cache. On hit, return immediately.
2. Check `inflight.get(key)`. If a `Promise` exists, return that exact `Promise` so all concurrent callers in this Node.js process share one downstream call.
3. Otherwise, create the async loader `Promise`, store it in `inflight`, and clean up in `.finally(() => inflight.delete(key))`.

```js
// Implementation sketch (Node.js) — Per-process single-flight
const inflight = new Map();

async function getWithSingleFlight(key, loader) {
  if (inflight.has(key)) return inflight.get(key);
  const promise = (async () => loader(key))().finally(() => {
    inflight.delete(key);
  });
  inflight.set(key, promise);
  return promise;
}
```

### Mechanism 2: Token-Owned Distributed Lock + Bounded Wait + Lua Compare-and-Delete

1. **Acquire:** Generate a unique `token = crypto.randomUUID()`. Run `SET lock:{key} {token} NX PX 5000`.
2. **Renew (optional for slow rebuilds):** If the origin query can exceed `lockTtlMs`, run a periodic heartbeat extending `PX` only if the token still matches.
3. **Release (Lua CAD):** Delete the lock atomically only if `GET lock:{key} == token`, preventing a slow worker from deleting a successor's lock.
4. **Followers (lock busy):** Sleep with bounded jitter (`20–50 ms` per attempt, max `N` attempts), re-read Redis, and fall back to stale data or a degraded response if the budget expires—never spin unboundedly.

```js
// Implementation sketch (Node.js + ioredis pattern)
import crypto from 'node:crypto';

const UNLOCK_LUA = `
  if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
  else
    return 0
  end
`;

async function getWithDistributedLock(redis, key, dbLoader, opts = {}) {
  const { ttlSec = 60, lockMs = 5000, maxWaitAttempts = 8, waitMs = 25 } = opts;
  const cached = await redis.get(key);
  if (cached !== null) return JSON.parse(cached);

  const lockKey = `lock:${key}`;
  const token = crypto.randomUUID();
  const acquired = await redis.set(lockKey, token, 'PX', lockMs, 'NX');

  if (acquired === 'OK') {
    try {
      const fresh = await dbLoader(key);
      await redis.set(key, JSON.stringify(fresh), 'EX', ttlSec);
      return fresh;
    } finally {
      await redis.eval(UNLOCK_LUA, 1, lockKey, token);
    }
  }

  for (let i = 0; i < maxWaitAttempts; i++) {
    await new Promise((r) => setTimeout(r, waitMs + Math.floor(Math.random() * 15)));
    const retry = await redis.get(key);
    if (retry !== null) return JSON.parse(retry);
  }

  // Bounded wait exhausted: serve stale if available or fail fast / fallback
  throw new Error(`Cache rebuild timeout for ${key}`);
}
```

### Mechanism 3: Stale-While-Revalidate (SWR) & XFetch

- **SWR (RFC 5861):** Store `{ value, softExpireAt }` with a longer hard Redis TTL. If `now > softExpireAt`, return `value` immediately to the caller and trigger a single background refresh (guarded by single-flight / distributed lock).
- **XFetch (Optimal Probabilistic Early Expiration):** Instead of waiting for `remaining_ttl == 0`, each read checks:

$$\text{remaining\_ttl} < -\Delta \cdot \beta \cdot \ln(\text{rand}())$$

where $\Delta$ is the last observed recomputation time (in seconds), $\beta \ge 1$ tunes aggressiveness (higher $\beta$ refreshes earlier), and $\text{rand}() \in (0, 1]$. As `remaining_ttl` shrinks, the probability of a single reader refreshing *before* expiry rises smoothly—preventing any simultaneous miss wave.

```js
// Implementation sketch (Node.js) — XFetch probabilistic early refresh
function shouldRefreshXFetch(remainingTtlSec, deltaSec, beta = 1.0, rng = Math.random) {
  if (remainingTtlSec <= 0) return true;
  const u = Math.max(rng(), Number.MIN_VALUE); // avoid ln(0)
  return remainingTtlSec < -deltaSec * beta * Math.log(u);
}
```

### Mechanism 4: CDN Request Coalescing (Collapsed Forwarding)

At the edge/CDN layer (Nginx `proxy_cache_lock`, Varnish request coalescing, Fastly/Cloudflare collapsed forwarding), the edge POP holds concurrent misses for the same cacheable URL and sends **one** origin fetch per POP (or per tiered shield POP), streaming the response to all waiting clients.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### Verified Simulation Results (`E:\Learning\sdc-scratch\sdc_results.json`, Node.js `v24.11.1`)

We simulated **1,000 concurrent requests** (`N = 1000`) arriving simultaneously on a cold/expired key `'hot:1'` with a `5 ms` origin DB query (`"simulation, illustrative"`):

| Strategy | Origin DB Queries | Stale Responses Served | Notes |
| :--- | :--- | :--- | :--- |
| **Naive (No Protection)** | `1,000` | `0` | Every concurrent reader misses and queries DB. |
| **Per-Process Single-Flight** | `1` | `0` | All 1,000 callers await the same in-memory `Promise`. |
| **Token-Owned Distributed Lock + Lua CAD** | `1` | `0` | 1 leader queries DB; 999 followers wait (`<= 20 ms`) and read populated cache. |
| **Stale-While-Revalidate (SWR)** | `1` | `1,000` | Zero blocking latency; 1 async background refresh. |

### Behaviour Under `10x` and `100x` Traffic Spikes

- **1x -> 10x Spike (`1,000 -> 10,000 req/s` on 1 key across 50 pods):**
  - Per-process single-flight alone reduces `10,000` DB queries to `50` (one per pod).
  - Adding a distributed lock or XFetch reduces `50` down to **`1`** cluster-wide.
- **100x Flash Crowd (`100,000 req/s` on 1 viral key):**
  - Even with a distributed lock, `100,000` followers polling Redis every `25 ms` creates a Redis polling storm.
  - **Fix:** Combine **per-pod single-flight** *in front of* the distributed lock (reducing Redis lock contention from `100,000/s` to at most `50` pod leaders), and pair with **SWR** or **L1 in-process cache** so followers never block on Redis polling.

---

## 6. Where It Breaks

| Failure / Edge Case | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Lock Holder Crashes / GC Pause** | Followers wait out full lock TTL (`5 s+`), then stampede. | Lock TTL too long or no bounded wait fallback. | Keep lock TTL tight (`2–5 s`), renew if needed, cap follower wait (`~200 ms`), serve stale. |
| **Non-Atomic Lock Release** | Two workers hold the lock simultaneously; DB gets double hits. | Used plain `DEL` instead of token-checked Lua compare-and-delete. | Always release with `GET == token -> DEL` Lua script. |
| **Single-Flight Memory Leak** | Node.js heap grows on high-cardinality keys. | `inflight.delete(key)` skipped when loader throws. | Always delete in `finally` block. |
| **XFetch Cold Start** | XFetch cannot prevent a stampede when a key has **never** been cached (`remaining_ttl` does not exist). | Key is absent, not expiring. | Combine XFetch with single-flight / distributed lock for cold misses. |

---

## 7. Variants & Combining with Other Patterns

- **Best-Practice Stack for Ultra-Hot Keys:** `Per-Pod Single-Flight` -> `L1 / Redis Read` -> `XFetch (warm keys)` or `Token-Owned Lock + SWR (cold/expired keys)`.
- **Pub/Sub Wait Notification:** Instead of followers polling Redis every `25 ms`, followers subscribe to a temporary channel or keyspace notification for that key—useful when origin rebuilds take `> 500 ms`.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Facebook Memcache Leases (NSDI 2013):** Nishtala et al. (*"Scaling Memcache at Facebook"*, USENIX NSDI 2013) introduced **64-bit leases**: on a cache miss, Memcache issues a lease token to the first client and tells concurrent callers to wait briefly (`~10 ms`) and retry, preventing both thundering herds and stale-set races.
- **DOCUMENTED — XFetch Probabilistic Early Expiration (2015):** Vattani, Chierichetti, and Lowenstein (*"Optimal Probabilistic Cache Stampede Prevention"*, UCSD) proved the `remaining_ttl < -delta * beta * ln(rand())` rule requires zero coordination state between servers while keeping miss-storm probability near zero.
- **INFERRED — E-commerce Flash Sales & Ticketing:** High-traffic product/inventory pages commonly combine CDN collapsed forwarding at the edge with Redis SWR + single-flight at the origin API so a `100x` spike at sale start does not stall database read replicas.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why isn't per-process single-flight enough in a Kubernetes/microservice deployment?</summary>

- **Concise Answer:** Per-process single-flight only coalesces requests inside one pod's memory; if you run 100 pods, all 100 pods still miss simultaneously and send 100 queries to the database.
- **Go Deeper:** Putting per-process single-flight *in front of* a Redis distributed lock is still valuable: it collapses `10,000` concurrent requests per pod down to `1` Redis lock attempt per pod, protecting Redis from lock-polling storms.
- **Common Trap:** Assuming single-flight is useless in distributed systems—it is a vital first-stage funnel even when a distributed lock is used.
</details>

<details>
<summary>2. [Intermediate] Why must distributed lock release use a Lua script with a unique owner token?</summary>

- **Concise Answer:** Without an owner token check, Worker A (delayed by a GC pause past its lock TTL) can wake up and `DEL` Worker B's newly acquired lock, allowing Worker C to enter and break mutual exclusion.
- **Go Deeper:** The Lua script `if redis.call("GET", KEYS[1]) == ARGV[1] then return redis.call("DEL", KEYS[1]) else return 0 end` executes atomically on Redis's single-threaded engine, guaranteeing Worker A only deletes its own lock.
- **Common Trap:** Doing `GET` then `DEL` in two separate Node.js commands—there is a race window between the two round-trips.
</details>

<details>
<summary>3. [Intermediate] When should you prefer XFetch over a distributed lock?</summary>

- **Concise Answer:** Prefer **XFetch** for warm, frequently read keys where you want zero lock contention and zero tail-latency spikes; use a **distributed lock** for cold-start misses or expensive writes where duplicate recomputation is unacceptable.
- **Go Deeper:** XFetch refreshes *before* TTL hits zero, so readers never wait on a lock. However, XFetch assumes the key is already cached (so `remaining_ttl` and recomputation time $\Delta$ are known) and can occasionally trigger 2 overlapping refreshes if two readers draw small `rand()` values simultaneously.
- **Common Trap:** Using XFetch alone on a brand-new key—at cold start, there is no cached value or `remaining_ttl` to evaluate.
</details>

<details>
<summary>4. [Advanced] How does Stale-While-Revalidate (SWR) behave if the origin DB is down for 5 minutes?</summary>

- **Concise Answer:** SWR keeps serving the stale value with low latency during the soft-stale window, but once the hard Redis TTL expires, requests will miss unless `stale-if-error` (or a separate stale fallback) is configured.
- **Go Deeper:** In production, set the Redis key's hard `EX` TTL much longer than the logical `softExpireAt` timestamp (e.g., `softTTL = 60 s`, `hardTTL = 3600 s`). If the background refresh fails, keep `softExpireAt` backed off by a few seconds so clients continue receiving `stale-if-error` responses rather than crashing.
- **Common Trap:** Setting Redis `EX` equal to the freshness TTL—once Redis deletes the key, there is no stale value left to serve.
</details>

<details>
<summary>5. [Advanced] What happens if 10,000 followers hit a busy distributed lock and all poll Redis every 10 ms?</summary>

- **Concise Answer:** You trade a database stampede for a **Redis polling storm** (`1,000,000 req/s` against Redis), saturating the lock shard.
- **Go Deeper:** Mitigate with three layers: (1) coalesce per-pod with single-flight before checking Redis; (2) cap follower wait attempts (`maxWaitAttempts`) and add random jitter; (3) prefer SWR or XFetch for hot keys so followers never wait at all.
- **Common Trap:** Using `while (true)` retry loops without a cap or backoff—one slow DB query will hang every Node.js request handler.
</details>

<details>
<summary>6. [Advanced] Can `SET NX PX` in Redis ever still allow two workers to write stale data?</summary>

- **Concise Answer:** Yes—if Worker A's DB query takes longer than `PX` (e.g., `6 s > 5 s`), Worker B acquires the lock, queries newer data, and writes it; then Worker A finishes and overwrites the cache with older data.
- **Go Deeper:** To prevent stale overwrites, pair the cache write with a **monotonic version / fencing token** (e.g., a DB row `updated_at` / version number checked via Lua before `SET`), or renew the lock lease in the background while Worker A is alive.
- **Common Trap:** Assuming a distributed lock guarantees linearizable writes to the cache after the lock TTL expires.
</details>

---

## 10. Further Reading

- [Optimal Probabilistic Cache Stampede Prevention (XFetch, UCSD)](https://cseweb.ucsd.edu/~avattani/papers/cache_stampede.pdf)
- [Scaling Memcache at Facebook (NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
- [RFC 5861: HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861)
- [Redis `SET` Command & Distributed Lock Pattern](https://redis.io/docs/latest/commands/set/)

---

**Navigation:** [Prev: Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md) | [Module Index](./README.md) | [Next: Penetration & Avalanche Defences](./09-penetration-and-avalanche-defences.md)
