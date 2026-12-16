# Request Coalescing & Single-Flight (System Design Pattern)

> When a hot key expires under heavy concurrency, collapse 1,000 identical cache misses into 1 origin call and share the result across all waiting callers.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability & Unexpected Traffic |
| **Level** | Intermediate |
| **Prerequisites** | [Layers That Absorb Traffic](./02-layers-that-absorb-traffic.md), [Anatomy of a Traffic Spike](./00-anatomy-of-a-traffic-spike.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow](#4-step-by-step-flow)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem
Caches protect databases—until a **popular key expires** or is evicted. At that exact millisecond, hundreds or thousands of concurrent requests arrive, all see a cache miss, and all simultaneously query the origin database to recompute the exact same value:
- **Cache Stampede (Dogpile):** Many concurrent requests miss on the **same key** (e.g., on cold start or expiry) and simultaneously hit the origin without request coalescing.
- **Cache Breakdown:** The extreme case where a **single ultra-hot key** (e.g., a celebrity profile or flash-sale item) expires or is evicted under heavy traffic, causing immediate origin saturation from that one key.

*(In contrast, **Cache Avalanche** occurs when many distinct keys expire simultaneously or an entire cache tier fails, and **Cache Penetration** occurs when requests target non-existent keys—see [Cache Failure Modes Taxonomy](../03-caching/07-cache-failure-modes-taxonomy.md).)*

Because the origin is suddenly hit with `1,000x` duplicate work, DB query latency spikes from `50 ms` to `5,000 ms`, causing *more* requests to arrive while the cache is still empty—creating a self-reinforcing collapse.

---

## 2. Forces & Constraints
- **Duplicate Work vs. Latency:** Waiting for a single in-flight fetch adds at most one origin RTT for followers, whereas letting all callers hit the DB causes lock contention and `10x–100x` worse tail latency for everyone.
- **In-Process vs. Distributed Coalescing:** Go's `singleflight` works per process; if you have `100` app pods, `100` pods still send `100` duplicate calls unless you also coalesce at an Origin Shield or use distributed cache leases.
- **Error & Timeout Sharing:** If the single leader call fails or hangs because of one caller's canceled context, all `999` waiting followers could fail or block unless timeouts and cancellation are decoupled.

---

## 3. The Pattern & Diagram
Maintain an in-memory map of **in-flight keys -> future/promise**. The first caller becomes the **leader** that executes the origin fetch; all concurrent callers for the same key **subscribe** to that same in-flight promise and receive the shared result.

```mermaid
sequenceDiagram
    participant C1 as Caller 1 (Leader)
    participant C2 as Callers 2..1000 (Followers)
    participant SF as Single-Flight Map
    participant DB as Origin / DB

    C1->>SF: Get("hot_key") -> miss, no in-flight
    SF->>DB: 1 Origin Query (50 ms)
    C2->>SF: Get("hot_key") -> join in-flight future
    Note over C2,SF: Wait on shared promise (0 DB calls)
    DB-->>SF: Result
    SF-->>C1: Return Result + Populate Cache
    SF-->>C2: Broadcast Result to all 999 followers
```

**Legend:** Only Caller 1 queries the origin DB; Callers 2..1000 block on the in-memory promise and share the single response.

---

## 4. Step-by-Step Flow
1. **Cache Lookup:** Caller checks L1/L2 cache for `key`. On hit, return immediately.
2. **In-Flight Check (Atomic):** On miss, acquire a lightweight per-key/sharded lock on the `in_flight` map.
   - **If `key` is already in `in_flight`:** Increment waiter count, release map lock, and `await` the existing promise/channel (with a bounded caller timeout).
   - **If `key` is NOT in `in_flight`:** Create a new promise, insert `in_flight[key] = promise`, release map lock, and become the **leader**.
3. **Leader Fetch (Detached Context):** Leader executes the origin query using a **detached/shared timeout** (so if Caller 1 disconnects at `5 ms`, Callers 2..1000 still get the result).
4. **Populate & Broadcast:** On completion, leader writes the result to cache, removes `key` from `in_flight`, and resolves the promise—waking all waiting followers simultaneously.
5. **Distributed Extension (Token-Owned Locks & Cache Leases):** When using Redis 8 / Valkey 9.2 or Memcached across `N` app servers, issue a short-lived **token-owned distributed lock** (`SET lock:K token NX PX ttl` + atomic Lua compare-and-delete on release) or a Memcache **lease token** so only **1** server across the entire fleet hits the DB while followers perform a bounded wait with jitter or serve stale data ([Stampede & Breakdown Protection](../03-caching/08-stampede-and-breakdown-protection.md)).

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
Exact simulation output from `E:\Learning\SD-scratch\sim_results.json` (`thundering_herd`, `simulation, illustrative` — `1,000` concurrent requests arriving when a hot key expires, `50 ms` DB CPU cost per call):

| Strategy | Origin DB Calls | Total Origin CPU Cost | Speedup / Reduction |
| :--- | :---: | :---: | :---: |
| **No Coalescing** | `1,000` | `50,000 ms` (`50 s` of CPU) | Baseline (`1x`) |
| **Single-Flight Coalescing** | **`1`** | **`50 ms`** | **`1,000x` less origin load** |

### Behaviour Under 10x and 100x Load
- **10x Load:** If `10x` traffic hits an expired key across `50` app pods:
  - *In-process single-flight only:* Origin sees `50` calls instead of `10,000` (`200x` reduction).
  - *Origin Shield / Distributed Lease + Single-Flight:* Origin sees **`1` call** (`10,000x` reduction).
- **100x Load:** Under `100x` concurrent misses, **memory for waiting goroutines/promises** becomes the constraint (`100,000` parked callers). Pair single-flight with **bounded waiter caps** (e.g., max `500` waiters per key, shed excess with `503` or stale value) so a hot key doesn't OOM the proxy.

---

## 6. Where It Breaks
- **Negative Caching Missing (Cache Penetration):** If `10,000` requests ask for a *non-existent* key (`user_id=-1`), single-flight coalesces concurrent calls, but as soon as the call finishes and writes *nothing* to cache, the next wave stamps straight through again. Always **negative-cache** (`NULL` sentinel with short TTL) or guard with a **Bloom Filter**.
- **Leader Context Cancellation:** In Go/Java/Node, if the leader request's HTTP connection closes and cancels the DB query, all `999` followers fail too. Always detach the leader's fetch context from Caller 1's request lifecycle.
- **Serialized Personalized Keys:** Coalescing only works when callers share the **same cache key**. If `user_id` is baked into the key for a global resource, every request has a unique key and `0%` coalescing occurs.

---

## 7. Variants & Combining with Other Patterns
- **Probabilistic Early Expiration (XFetch):** Instead of waiting for `TTL = 0`, each request probabilistically refreshes the key *before* it expires ($\text{remaining\_ttl} < -\Delta \cdot \beta \cdot \ln(\text{rand}())$), eliminating **breakdown** on warm hot keys entirely ([Stampede & Breakdown Protection](../03-caching/08-stampede-and-breakdown-protection.md)).
- **Jittered TTLs:** Add `+/- 10–20%` random jitter to all cache TTLs so bulk-loaded keys don't expire in unison (**avalanche**).
- **Stale-While-Revalidate (SWR):** Serve the slightly stale value immediately to Callers 2..1000 while Caller 1 refreshes asynchronously in the background—giving `0 ms` wait time!
- **Taxonomy & Penetration:** See [Cache Failure Modes Taxonomy](../03-caching/07-cache-failure-modes-taxonomy.md) to separate **Stampede** and **Breakdown** from **Penetration** and **Avalanche**.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Scaling Memcache at Facebook, Nishtala et al., NSDI 2013):** Facebook implemented **leases** in Memcache specifically to solve thundering herds: on a cache miss, Memcache grants a 64-bit lease token to one client and tells concurrent callers to wait a few milliseconds and retry.
- **DOCUMENTED (Go `golang.org/x/sync/singleflight` & Envoy/Nginx `proxy_cache_lock`):** Nginx (`proxy_cache_lock on`), Varnish (request coalescing), and Go's standard `singleflight` package all implement single-flight miss deduplication out of the box.
- **INFERRED:** CDNs with Origin Shield (Cloudflare Tiered Cache, Fastly Shielding) rely on request coalescing at the shield PoP to prevent global cache expirations from melting customer origins.

---

## 9. Interview Questions
<details>
<summary>1. What happens if Caller 1 (the single-flight leader) times out or cancels its HTTP request after 10ms?</summary>

If the leader's DB call uses Caller 1's request context, canceling Caller 1 aborts the DB call for all `999` other waiting callers! To prevent this, run the origin fetch under a **detached background context** with its own independent timeout, and only cancel the leader's *waiter* registration if Caller 1 disconnects.
</details>

<details>
<summary>2. How does "stale-while-revalidate" improve upon basic single-flight?</summary>

Basic single-flight still forces Callers `1..1000` to block for `50 ms` (the origin latency) while the leader fetches. With `stale-while-revalidate`, if the expired value is still in cache within a grace window, **all callers get the stale value in `< 1 ms`** while a single background leader refreshes the key.
</details>

<details>
<summary>3. If you have 200 stateless API pods, is in-process `singleflight` enough?</summary>

It reduces `10,000` calls down to `200` (one per pod), which is often enough for moderate spikes, but `200` simultaneous heavy DB queries can still hurt. For extreme hot keys, add **distributed coalescing** (Origin Shield, Redis/Memcached lease tokens, or consistent hashing so the same key routes to the same cache/proxy shard).
</details>

<details>
<summary>4. How do you prevent a thundering herd when you flush the entire cache or deploy a cold cluster?</summary>

Never flush a live cache all at once. Use **canary/gradual cache warming** (replay top-K keys into the new cluster before shifting traffic), **namespace versioning** (`v2:key` with gradual traffic shift), and **jittered TTLs** so keys don't expire together later.
</details>

<details>
<summary>5. Why doesn't single-flight protect you from a "cache penetration" attack (random non-existent IDs)?</summary>

Because every random ID (`id=99999991`, `id=99999992`) is a *different* cache key, so there is no overlap to coalesce. Protect against cache penetration with a **Bloom Filter** in front of the cache or **negative caching** (`key -> NOT_FOUND` for `60s`).
</details>

---

## 10. Further Reading
- [Cache Failure Modes Taxonomy](../03-caching/07-cache-failure-modes-taxonomy.md)
- [Stampede & Breakdown Protection](../03-caching/08-stampede-and-breakdown-protection.md)
- [Scaling Memcache at Facebook (NSDI 2013)](https://research.facebook.com/publications/scaling-memcache-at-facebook/)
- [Prev: Layers That Absorb Traffic](./02-layers-that-absorb-traffic.md) | [Next: Load Shedding & Admission Control](./04-load-shedding-and-admission-control.md)

---

**Navigation:** [Prev: 02 Layers That Absorb Traffic](./02-layers-that-absorb-traffic.md) | [Module Index](./README.md) | [Next: 04 Load Shedding & Admission Control](./04-load-shedding-and-admission-control.md)
