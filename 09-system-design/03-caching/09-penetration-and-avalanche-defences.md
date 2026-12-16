# Penetration & Avalanche Defences `[code]`

> Stopping non-existent key floods before they touch the database using Bloom/Cuckoo filters and negative caching, and breaking synchronized expiry waves with TTL jitter, staggered warm-ups, and multi-layer fallbacks.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching / Unexpected Traffic |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md), [Stampede & Breakdown Protection](./08-stampede-and-breakdown-protection.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete (Node.js sketches & simulations verified on Node `v24.11.1`; Redis/Valkey cluster behaviors documented from Redis 8 / Valkey 9.2 docs) |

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

Two distinct miss-path storms can overwhelm an origin database even when single-key coalescing is working perfectly:
1. **Cache Penetration:** Clients or attackers request keys that **do not exist** in the cache or the database (e.g., `user:-999`, enumerated UUIDs, deleted items). Because nothing is stored on a miss, every repeat request bypasses the cache and hits the database.
2. **Cache Avalanche:** Either **thousands of distinct keys expire at the exact same second** (synchronized TTLs from a bulk warm-up or midnight batch job), or **an entire cache tier goes down**, dumping the full read workload onto the origin simultaneously.

---

## 2. Forces & Constraints

1. **Memory vs False-Positive Rate (Penetration):** Storing every missing key in Redis wastes `maxmemory` and risks evicting hot valid keys. A probabilistic filter (Bloom or Cuckoo) uses ~`9.6 bits/key` at `1%` false-positive rate (`11.43 MB` for `10M` keys), trading a tiny `1%` pass-through for `99%` DB shielding.
2. **Deletions & Re-creations:** Standard Bloom filters do **not** support deletions; Cuckoo filters or periodic Bloom rebuilds handle deleted IDs, while negative-cache sentinels must be invalidated when an ID is newly created.
3. **Staleness vs Peak Smoothing (Avalanche):** Spreading TTLs with jitter prevents synchronized expiry spikes (`91.7x` peak reduction in our simulation), while multi-layer fallback (`L1` + `stale-if-error`) keeps reads alive even if L2 Redis is unreachable.

---

## 3. The Pattern & Diagram

```mermaid
flowchart TD
    REQ["Incoming Read (key K)"] --> VAL["1. Input Validation & Rate Limit"]
    VAL -- "Invalid / Abusive" --> REJ["400 / 429 Reject"]
    VAL -- "Valid" --> L1["2. L1 Local Cache"]
    L1 -- "Hit" --> OK["Return Value"]
    L1 -- "Miss" --> BF{"3. Bloom / Cuckoo Filter"}
    BF -- "Definitely Absent" --> MISS["404 Fast Reject (0 DB hits)"]
    BF -- "Maybe Present" --> L2["4. L2 Redis (Jittered TTL)"]
    L2 -- "Hit (Value or NULL Sentinel)" --> OK
    L2 -- "Miss" --> DB["5. Origin DB + Negative Cache"]
    L2 -- "Redis Down" --> FB["6. L1 Stale / Circuit Breaker"]
```

*Legend: Penetration traffic is stopped at input validation (`1`), the Bloom/Cuckoo filter (`3`), or short-TTL negative sentinels (`4`). Avalanche traffic is smoothed by jittered TTLs (`4`) and absorbed during cache outages by L1 stale fallback and circuit breakers (`6`).*

---

## 4. Step-by-Step Flow & Implementation Sketch (Node.js)

> **Verification Note:** Pure-logic algorithms, Bloom sizing, and Node.js sketches below were verified in `E:\Learning\sdc-scratch\` on **Node.js `v24.11.1`** (`SDC_BLOCKERS.md`). Live Redis server commands are documented from Redis 8 / Valkey 9.2 documentation.

### Defence A: Input Validation & Per-Client Rate Limiting

Reject malformed IDs (negative integers, invalid UUIDs, out-of-range prefixes) at the API gateway before touching Redis or the Bloom filter. Pair with IP/token-bucket rate limits on `404`-heavy clients.

### Defence B: Bloom / Cuckoo Filter Sizing & Lookup

For $n$ valid keys and target false-positive probability $p$:

$$m = \left\lceil \frac{-n \ln p}{(\ln 2)^2} \right\rceil \text{ bits}, \qquad k = \text{round}\left(\frac{m}{n} \ln 2\right) \text{ hash functions}$$

- **10M keys at `1%` FP (`p = 0.01`):** `m = 95,850,584 bits` = **`11.43 MB`**, **`k = 7`** hashes.
- **100M keys at `0.1%` FP (`p = 0.001`):** `m = 1,437,758,757 bits` = **`171.39 MB`**, **`k = 10`** hashes.
- **Cuckoo Filter alternative:** Supports `delete(key)` in `O(1)` with comparable space (~`12–15 bits/key` at `p = 0.01`), useful when IDs are frequently deleted.

### Defence C: Negative Caching (Sentinel + Short TTL)

If a key passes the Bloom filter (e.g., `1%` false positive or newly deleted) and the DB returns no row, cache a compact sentinel (`"__NULL__"`) with a **short jittered TTL** (`15–45 s`) so repeat probes hit Redis instead of the DB, without polluting memory long-term.

### Defence D: TTL Jitter, Staggered Warm-Up & Multi-Layer Fallback

- **TTL Jitter:** Never set `EX 300` for a batch of keys. Add `+/-20%` uniform jitter (`240 s`–`359 s`).
- **Staggered Warm-Up:** When pre-warming `100,000` keys after a deploy or cache flush, rate-limit the loader (e.g., `1,000 keys/s` over `100 s`) with jittered TTLs so warm-up itself does not trigger an avalanche at `t + TTL`.
- **Multi-Layer Fallback:** Keep a bounded L1 in-process cache (`stale-if-error`) and a circuit breaker on origin DB errors.

```js
// Implementation sketch (Node.js) — Bloom filter + Negative Cache + Jittered TTL
import crypto from 'node:crypto';

const NULL_SENTINEL = '__NULL__';

class SimpleBloomFilter {
  constructor(mBits = 16384, k = 7) {
    this.m = mBits;
    this.k = k;
    this.bits = new Uint8Array(Math.ceil(mBits / 8));
  }
  #hashes(key) {
    const h = crypto.createHash('sha256').update(key).digest();
    const h1 = h.readUInt32BE(0);
    const h2 = h.readUInt32BE(4) | 1; // odd step for full cycle
    return Array.from({ length: this.k }, (_, i) => ((h1 + i * h2) >>> 0) % this.m);
  }
  add(key) {
    for (const idx of this.#hashes(key)) this.bits[idx >> 3] |= 1 << (idx & 7);
  }
  mightContain(key) {
    return this.#hashes(key).every((idx) => (this.bits[idx >> 3] & (1 << (idx & 7))) !== 0);
  }
}

function jitteredTtl(baseSec, pct = 0.2) {
  const delta = (Math.random() * 2 - 1) * pct * baseSec;
  return Math.max(1, Math.floor(baseSec + delta));
}

async function getUserSafe(redis, bloom, dbLoad, userId) {
  if (!/^user:\d+$/.test(userId)) return null; // 1. Input validation
  if (!bloom.mightContain(userId)) return null; // 2. Bloom fast-reject

  const cached = await redis.get(userId);
  if (cached === NULL_SENTINEL) return null; // 3. Negative cache hit
  if (cached !== null) return JSON.parse(cached);

  const row = await dbLoad(userId);
  if (!row) {
    await redis.set(userId, NULL_SENTINEL, 'EX', jitteredTtl(30, 0.2));
    return null;
  }
  await redis.set(userId, JSON.stringify(row), 'EX', jitteredTtl(300, 0.2));
  return row;
}
```

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### Verified Simulation Results (`E:\Learning\sdc-scratch\sdc_results.json`, Node.js `v24.11.1`)

1. **Penetration Demo** (`1,000` requests cycling through `50` non-existent IDs `user:10000`–`user:10049` against `1,000` valid users `user:0`–`user:999`, `"simulation, illustrative"`):

| Strategy | Origin DB Queries | Reduction vs Naive | Notes |
| :--- | :--- | :--- | :--- |
| **Naive (No Defence)** | `1,000` | `1x` (baseline) | Every missing-key request hits DB. |
| **Negative Caching (`__NULL__` sentinel)** | `50` | `20x` | 1 DB miss per distinct missing ID; repeat requests hit cache. |
| **Bloom Filter (`m = 16,384` bits, `k = 7`)** | `0` | Complete shield | All `1,000` non-existent IDs rejected before DB. |

2. **Avalanche Demo** (`10,000` keys warmed with base `TTL = 300 s`, `"simulation, illustrative"`):

| Strategy | Peak Expirations / Sec | Reduction Factor | Notes |
| :--- | :--- | :--- | :--- |
| **Synchronized Fixed TTL (`300 s`)** | `10,000 / s` | `1x` (baseline) | All `10,000` keys expire in the same 1-second bucket. |
| **Jittered TTL (`+/-20%`, `[240 s, 359 s]`)** | `109 / s` | **`91.7x`** | Expirations spread across 120 one-second buckets. |

### Behaviour Under `10x` and `100x` Traffic Spikes

- **10x Penetration Spike:** Unique-ID enumeration attacks (`10,000` *distinct* random IDs/s) defeat negative caching alone because every key is a first-time miss. The Bloom filter absorbs `99%` (`p = 0.01`) at `0` DB cost, and rate limiting caps the `1%` false-positive tail.
- **100x Avalanche / Cache Tier Outage:** If an entire Redis shard restarts cold, TTL jitter cannot help until keys are repopulated. Multi-layer fallback (**L1 in-process cache + `stale-if-error` + DB circuit breaker + staggered warm-up**) prevents the origin from collapsing under `100x` cold-start load.

---

## 6. Where It Breaks

| Failure / Edge Case | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Stale Bloom Filter After New Signups** | Newly registered users get `404`! | Write path inserted user into DB without calling `bloom.add(id)`. | Add key to Bloom filter synchronously on write (or via CDC stream) *before* returning success. |
| **Bloom Filter Saturation** | False-positive rate climbs from `1%` to `30%+`. | Number of inserted keys $n$ grew far beyond initial capacity $n_0$. | Monitor fill ratio; use a **Scalable Bloom Filter** or rebuild with `2x` capacity periodically. |
| **Long-TTL Negative Cache** | Newly created user still sees `404` for minutes. | Negative sentinel cached with long TTL and not deleted on `INSERT`. | Keep negative TTL short (`15–45 s`) and explicitly `DEL` (or overwrite) the sentinel on creation. |
| **Cold Restart Avalanche** | DB melts after Redis cluster reboot. | Empty cache + no warm-up throttling + client retries. | Staggered warm-up, L1 stale fallback, and origin circuit breaker with load shedding. |

---

## 7. Variants & Combining with Other Patterns

- **Cuckoo Filter vs Bloom Filter:** Use a **Cuckoo Filter** (or Redis Stack / Valkey Bloom module) when keys are frequently deleted so the filter does not accumulate stale bits over time.
- **Partitioned / Rotating Bloom Filters:** Maintain two time-windowed Bloom filters (current + previous) and rotate weekly so deleted keys naturally age out without rebuilding from the entire database.
- **Combining with Stampede Protection:** Use Bloom filters + negative caching to block *missing* keys, and single-flight + XFetch (`08-stampede-and-breakdown-protection.md`) to coalesce *valid* keys.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — RFC 5861 (`stale-if-error`):** HTTP caching standard (2010) allowing CDNs and reverse proxies to serve stale responses when the origin returns `500`/`502`/`503`/`504` or times out—directly preventing cache avalanches from cascading into full outages.
- **DOCUMENTED — Facebook Memcache Gutter Pools (NSDI 2013):** Nishtala et al. documented **gutter** Memcache servers that take over when a primary cache server fails, caching misses with short TTLs so a node failure does not dump `100%` of its keyspace onto MySQL.
- **INFERRED — Public Profile & URL-Shortener APIs:** Large-scale profile and short-link services commonly place an in-memory or Redis-backed Bloom filter at the edge/API tier because random-ID scraping can otherwise generate `> 50%` miss traffic during bot waves.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How much memory does a Bloom filter need for 100 million keys at a 0.1% false-positive rate?</summary>

- **Concise Answer:** About **`171.39 MB`** (`1,437,758,757 bits`, `k = 10` hash functions), compared to several gigabytes for storing 100 million raw string keys in a `HashSet` or Redis.
- **Go Deeper:** Using $m = \lceil -n \ln p / (\ln 2)^2 \rceil$, `10M` keys at `1%` FP takes `11.43 MB` (`k = 7`), and `100M` keys at `0.1%` FP takes `171.39 MB` (`k = 10`). That fits easily in a single microservice's RAM or a tiny Redis module.
- **Common Trap:** Confusing *false positives* (`1%` or `0.1%` pass through to Redis/DB) with *false negatives* (a properly maintained Bloom filter has **0%** false negatives).
</details>

<details>
<summary>2. [Intermediate] What happens when a new user signs up if you use a Bloom filter in front of Redis?</summary>

- **Concise Answer:** If you forget to call `bloom.add(newUserId)` on the write path, every read for that new user will be falsely rejected as non-existent (`404`)!
- **Go Deeper:** The write path must update the Bloom filter (and invalidate any negative sentinel in Redis) *before* or *atomically with* advertising the new ID. In distributed deployments with per-pod Bloom filters, broadcast additions via Kafka/Redis Pub/Sub or host a shared filter in Redis.
- **Common Trap:** Rebuilding the Bloom filter only once a day in a batch job—new signups would be invisible for up to 24 hours.
</details>

<details>
<summary>3. [Intermediate] Why is a Cuckoo filter sometimes preferred over a standard Bloom filter?</summary>

- **Concise Answer:** A Cuckoo filter supports **deletions** in `O(1)` without rebuilding the entire filter, whereas a standard Bloom filter cannot delete a key without risking false negatives for other keys that share its bits.
- **Go Deeper:** Counting Bloom filters also support deletions by replacing each bit with a 4-bit counter (`4x` memory). Cuckoo filters achieve deletion with much lower memory overhead (~`12–15 bits/key` at `1%` FP).
- **Common Trap:** Calling `bits[idx] = 0` on a standard Bloom filter to delete a key—this corrupts unrelated keys whose hashes collided on those bits.
</details>

<details>
<summary>4. [Advanced] Why does `+/-20%` TTL jitter reduce peak expiry load by ~90x instead of 2x?</summary>

- **Concise Answer:** Because without jitter, `100%` of keys warmed together expire in the **same 1-second bucket** (`10,000/s`), whereas `+/-20%` on a `300 s` TTL spreads expirations across **120 one-second buckets** (`[240 s, 359 s]`).
- **Go Deeper:** Uniformly distributing `10,000` keys over `120` seconds gives an expected rate of `~83.3/s` and a simulated peak of `109/s` (`91.7x` reduction in our `avalancheDemo` verification).
- **Common Trap:** Applying jitter only at read-time warm-up—if a nightly cron job bulk-loads Redis with a hardcoded `EX 3600`, all keys still expire together an hour later.
</details>

<details>
<summary>5. [Advanced] How do you survive a complete L2 Redis cluster outage without melting the database?</summary>

- **Concise Answer:** Combine four layers: (1) an **L1 in-process cache** with `stale-if-error` fallback, (2) a **circuit breaker** that stops sending misses to an overloaded DB, (3) **gutter/standby cache** capacity, and (4) **staggered warm-up** when Redis recovers.
- **Go Deeper:** Even a small L1 cache (e.g., top `10,000` hot keys per pod) absorbs the majority of Zipfian read traffic while the circuit breaker sheds long-tail reads gracefully (`503` with `Retry-After`) instead of letting DB connection pools exhaust.
- **Common Trap:** Falling back directly to the DB for `100%` of requests when Redis times out—if Redis was serving `95%` hit rate, the DB suddenly sees `20x` normal QPS plus client retries.
</details>

---

## 10. Further Reading

- [RFC 5861: `stale-while-revalidate` and `stale-if-error`](https://www.rfc-editor.org/rfc/rfc5861)
- [Cuckoo Filter: Practically Better Than Bloom (CoNEXT 2014)](https://www.cs.cmu.edu/~dga/papers/cuckoo-conext2014.pdf)
- [Scaling Memcache at Facebook (Gutter Pools, NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)

---

**Navigation:** [Prev: Stampede & Breakdown Protection](./08-stampede-and-breakdown-protection.md) | [Module Index](./README.md) | [Next: Hot Keys & Big Keys](./10-hot-keys-and-big-keys.md)
