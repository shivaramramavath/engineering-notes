# Cache Invalidation Strategies `[code]`

> How to remove or supersede stale cached entries when underlying data changes—preventing read-then-fill races, prefix-scan storms, and multi-tier drift.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching (Pattern) |
| **Level** | Intermediate -> Advanced |
| **Prerequisites** | [TTL, Expiry Mechanics, and Jitter](./03-ttl-expiry-and-jitter.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Patterns & Diagram](#3-the-patterns--diagram)
4. [Delete vs. Update & The Read-Then-Fill Race](#4-delete-vs-update--the-read-then-fill-race)
5. [Tag/Prefix Invalidation, Cross-Instance Buses & CDN Purge](#5-tagprefix-invalidation-cross-instance-buses--cdn-purge)
6. [Implementation Sketch (Node.js)](#6-implementation-sketch-nodejs)
7. [Scaling Behaviour & Traffic Spikes (1x -> 10x -> 100x)](#7-scaling-behaviour--traffic-spikes-1x---10x---100x)
8. [Where It Breaks & Failure Modes](#8-where-it-breaks--failure-modes)
9. [Real-World Examples (DOCUMENTED / INFERRED)](#9-real-world-examples-documented--inferred)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. The Problem

Phil Karlton's famous observation—*"There are only two hard things in Computer Science: cache invalidation and naming things"*—is true because **concurrency + network delays** break naive "write DB, update cache" logic. Without careful ordering, versioning, or CDC pipelines, stale values can get stuck in L1, L2, or CDN caches long after the database has moved on.

---

## 2. Forces & Constraints

- **Concurrent read/write interleaving:** A slow reader can read old DB state *before* a write commits and write that old state into the cache *after* the writer invalidated it.
- **No `KEYS *` in production:** Invalidating a prefix (`user:42:*`) via `KEYS` blocks single-threaded Redis; even `SCAN` over `100M` keys takes minutes.
- **Multi-tier fan-out:** Invalidating L2 Redis does **not** clear private L1 `Map`s on `50` app pods or `200` CDN edge PoPs.

---

## 3. The Patterns & Diagram

```mermaid
flowchart LR
    W["Writer App"] -->|"1. Commit"| DB["Origin DB"]
    DB -->|"2. WAL / Binlog"| CDC["CDC (Debezium / Kafka)"]
    CDC -->|"3. DEL / UNLINK"| L2["L2 Redis / Valkey"]
    L2 -->|"4. PubSub / CLIENT TRACKING"| L1["L1 App Caches"]
    CDC -->|"5. Surrogate-Key Purge"| CDN["CDN Edge PoPs"]
```

*Legend: Authoritative DB commits drive asynchronous CDC invalidations to L2, L1 (via event bus), and CDN (via surrogate keys), decoupling writers from cache availability.*

---

## 4. Delete vs. Update & The Read-Then-Fill Race

### 4.1 Why `DEL` Beats `SET` on Write
When data mutates, prefer **deleting** (`DEL` / `UNLINK`) the cache key rather than computing and `SET`ting the new value:
1. **Idempotency & ordering:** Two concurrent writers doing `SET` can reorder and leave the older value in cache; `DEL` simply forces the next reader to load the latest DB state.
2. **Avoids wasted work:** If a key is updated `10` times before anyone reads it, `DEL` avoids `10` serializations of complex derived objects.
3. **Large payloads:** Use `UNLINK` instead of `DEL` in Redis/Valkey for large values (`> 100 KB`) so memory is freed asynchronously on a background thread without blocking the event loop.

### 4.2 The Read-Then-Fill Race & 4 Mitigations

Consider this classic race condition:
1. **Reader A** misses cache, reads `v1` from DB, and pauses (GC pause / network jitter).
2. **Writer B** writes `v2` to DB and runs `DEL key` on cache.
3. **Reader A** wakes up and executes `SET key v1`—poisoning the cache with stale `v1`!

| Mitigation | How It Works | Trade-Offs |
| :--- | :--- | :--- |
| **1. Versioned Keys** | Embed immutable version in key (`user:42:v7`). Writers bump `v8` in DB/metadata; readers never overwrite `v8` with `v7`. | **Zero race conditions**, but requires a version lookup or pointer indirection; old keys age out via TTL. |
| **2. Short TTL** | Keep `EX` short (`5–30s`) so any poisoned fill self-heals quickly. | Simple safety net; does not prevent brief staleness. |
| **3. Delayed Double-Delete** | Writer runs `DEL key` -> `DB.write(v2)` -> `sleep(500ms)` -> `DEL key` again (async). | Catches most in-flight slow readers, **but probabilistic** (if Reader A paused `600ms`, race still happens). |
| **4. CDC-Driven Invalidation** | DB WAL/Binlog streams committed row changes to Kafka -> consumer runs `DEL`/`UNLINK`. | Decouples app writes from cache; survives app crashes after DB commit; adds `~50–500 ms` replication lag. |

> **Best practice:** Combine **Versioned Keys** (or monotonic version check in Lua) for strict correctness with **CDC + Short Jittered TTL** as defense-in-depth.

---

## 5. Tag/Prefix Invalidation, Cross-Instance Buses & CDN Purge

### 5.1 Tag & Prefix Invalidation Without `KEYS *`
When an entity change affects many derived keys (e.g., `tenant:acme:*` or `product:99:pages:*`), **never** run `KEYS tenant:acme:*`. Use one of two `O(1)` patterns:
- **Generation / Epoch Counters (Preferred):** Store `gen = INCR gen:tenant:acme` (say `gen = 5`). All derived keys include the generation: `tenant:acme:g5:dashboard`. To invalidate *all* `acme` keys instantly in `O(1)`, just `INCR gen:tenant:acme` to `6`. Old `g5` keys expire naturally via TTL.
- **Reverse-Index Tag Sets:** Maintain a Redis `Set` (`tag:product:99 -> {page:1, page:2}`) and iterate/delete members. Beware unbounded set growth on high-cardinality tags.

### 5.2 Cross-Instance L1 Event Bus (`Pub/Sub` & `CLIENT TRACKING`)
When app pods hold an **L1 in-process cache**, deleting a key in Redis leaves stale copies in all `N` pods' heaps:
- **Redis Pub/Sub:** Writer/CDC publishes `{ key }` to `cache:invalidate`; every app pod subscribes and calls `l1.delete(key)`. Simple, but fire-and-forget (if a pod disconnects briefly, it misses invalidations -> pair with short L1 TTL `5–30s`).
- **Redis `CLIENT TRACKING` (Redis 6.0+ / Valkey):** Server-assisted client-side caching (`CLIENT TRACKING ON BCAST PREFIX user:`) pushes invalidation messages automatically to subscribed clients whenever matching keys are modified or evicted on the server.

### 5.3 CDN Purge (Surrogate Keys & Soft Purge)
- **Surrogate Keys (`Cache-Tag`):** Tag CDN responses with `Cache-Tag: product-99, category-shoes`. Purging `product-99` invalidates every HTML/JSON/image variant at the edge in one API call.
- **Soft Purge (`SWR`):** Instead of hard-deleting at the CDN (which sends a `100x` **thundering herd** straight to origin), mark the CDN object **stale** so edge PoPs serve stale while revalidating asynchronously.
- **Propagation lag:** Global CDN purges typically take `150 ms–5s` across PoPs; never assume instantaneous global consistency.

---

## 6. Implementation Sketch (Node.js)

> Per `SDC-ADR-001` & `SDC-ADR-003`: verified pure-logic Node.js `v24.11.1` patterns.

```js
// 1. O(1) Generation / Epoch Tag Invalidation
async function getTenantKey(redis, tenantId, suffix) {
  const gen = (await redis.get(`gen:tenant:${tenantId}`)) || '1';
  return `tenant:${tenantId}:g${gen}:${suffix}`;
}
async function invalidateTenantPrefix(redis, tenantId) {
  await redis.incr(`gen:tenant:${tenantId}`); // O(1), zero SCAN/KEYS
}

// 2. Delayed Double-Delete (mitigates read-then-fill race)
async function updateWithDoubleDelete(db, redis, pubsub, key, newVal) {
  await redis.del(key);
  await db.update(key, newVal);
  await pubsub.publish('cache:invalidate', key);

  // Schedule non-blocking second delete to clear slow in-flight readers
  setTimeout(() => {
    redis.del(key).catch(() => {});
    pubsub.publish('cache:invalidate', key).catch(() => {});
  }, 500).unref();
}

// 3. L1 Invalidation Subscriber (runs on every app pod)
function attachL1Invalidator(subClient, l1Map) {
  subClient.subscribe('cache:invalidate');
  subClient.on('message', (_channel, key) => {
    l1Map.delete(key);
  });
}
```

---

## 7. Scaling Behaviour & Traffic Spikes (1x -> 10x -> 100x)

| Load Tier | Invalidation Behaviour | Risk Under Spike |
| :--- | :--- | :--- |
| **1x** | `DEL` + Pub/Sub + CDC run with `< 10 ms` lag. | Minimal. |
| **10x** | High write rates increase miss rate on invalidated keys. | **Hot-key invalidation storm:** invalidating a celebrity key `10x/sec` causes constant misses unless coalesced. |
| **100x (Mass Purge / Viral Edit)** | Purging a broad `Cache-Tag` or `gen:*` counter invalidates `100k+` keys at once. | **Cache Avalanche / Stampede** on origin if hard-purged without **Soft Purge (SWR)** + **single-flight**. |

---

## 8. Where It Breaks & Failure Modes

See [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md) for canonical definitions.

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Mass Purge Stampede** | Origin DB crashes right after a catalog publish or CDN purge. | Hard-purging a broad tag forces all edge/app misses to hit origin simultaneously. | Use **Soft Purge (SWR)**, stagger purges, and coalesce origin fetches. |
| **Pub/Sub Disconnect Drift** | One app pod serves hours-old L1 data while other pods are fresh. | Pod's Redis Pub/Sub socket dropped and missed invalidation messages. | Always enforce a short L1 TTL (`5–30s`) + clear L1 on Pub/Sub reconnect. |
| **Event-Loop Block on `KEYS *`** | Redis latency spikes to `seconds`, failing all health checks. | Admin script or bug ran `KEYS prefix:*` on a `50M`-key instance. | Rename/disable `KEYS` in `redis.conf`; use **generation counters** or `UNLINK`. |
| **Read-Then-Fill Poisoning** | Old value reappears in cache right after a write. | Slow reader wrote stale DB snapshot after writer's `DEL`. | Versioned keys (`key:vN`), Lua version-check, or delayed double-delete. |

---

## 9. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Facebook Memcache (`Scaling Memcache at Facebook`, NSDI 2013):** Uses **Mcrouter** + **leases** (a 64-bit token issued on miss; if an invalidation arrives while a reader is fetching from DB, the lease is invalidated so the reader's stale `SET` is rejected) plus **Tao/CDC-style** asynchronous invalidation pipelines across regions.
- **DOCUMENTED — Fastly / Cloudflare CDN:** Provide `Surrogate-Key` / `Cache-Tag` headers and **Soft Purge** (`Surrogate-Control: stale-while-revalidate`) to invalidate millions of edge objects in seconds without origin stampedes.
- **DOCUMENTED — Redis 6.0+ `CLIENT TRACKING`:** Enables server-assisted L1 invalidation without application-managed Pub/Sub fan-out logic.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Should an application `SET` the new value into Redis or `DEL` the key after updating the database?</summary>

- **Concise Answer:** Prefer **`DEL` (or `UNLINK`)**. It is idempotent, avoids race-condition reordering between concurrent writers, and avoids serializing objects that may never be read again.
- **Go Deeper:** If two writers update the DB (`A` then `B`) and both `SET` Redis (`B` then `A`), the cache is stuck with `A` until TTL expiry. With `DEL`, both delete the key and the next reader loads `B` cleanly.
- **Common Trap:** Thinking `SET` on write is always better because "it keeps the cache warm."
</details>

<details>
<summary>2. [Intermediate] How do you invalidate all cached pages for `tenant:42` without running `KEYS tenant:42:*`?</summary>

- **Concise Answer:** Use an **`O(1)` generation/epoch counter** (`gen:tenant:42`). Include the generation number in every key (`tenant:42:g7:page1`), and increment the counter (`INCR`) to invalidate the entire namespace instantly.
- **Go Deeper:** The old `g7` keys remain in Redis until their TTL expires or LRU/LFU evicts them—zero blocking scans, zero `O(N)` loops.
- **Common Trap:** Suggesting `SCAN` in the request path—`SCAN` is non-blocking per batch, but scanning `100M` keys still takes too long and wastes CPU/network.
</details>

<details>
<summary>3. [Intermediate] Explain the "Read-Then-Fill" race and why Delayed Double-Delete is only a probabilistic fix.</summary>

- **Concise Answer:** A slow reader reads `v1` from DB, pauses while a writer commits `v2` and deletes the cache, and then wakes up to write `v1` into the cache. Delayed double-delete waits e.g. `500 ms` and deletes again—which fails if the reader paused for `600 ms`.
- **Go Deeper:** For a deterministic fix, use **versioned keys** (`key:v2`), **Memcache-style leases** (reject `SET` if invalidated since miss), or a **Lua script** that only writes if `incoming.version > cached.version`.
- **Common Trap:** Treating `sleep(500ms); DEL` as a formal linearizability guarantee.
</details>

<details>
<summary>4. [Advanced] You add CDC (Debezium -> Kafka -> Redis `DEL`) to decouple cache invalidation from your API. A user updates their profile and immediately reloads the page—and sees their old name. Why?</summary>

- **Concise Answer:** **CDC replication lag** (`50–500 ms`). The user's immediate `GET` hit Redis *before* the Debezium -> Kafka -> consumer pipeline finished running `DEL`.
- **Go Deeper:** Fix **Read-Your-Own-Writes** by combining: (1) synchronous best-effort `DEL` on the writer *plus* CDC as the durable guarantee, or (2) a short-lived `read_from_primary` / version cookie for that user's session for `2` seconds after a mutation.
- **Common Trap:** Assuming asynchronous CDC provides synchronous read-your-own-writes consistency.
</details>

<details>
<summary>5. [Curveball] You purge a CDN `Cache-Tag` used by 500,000 viral product pages at peak traffic. Your origin DB immediately crashes. What happened and how do you fix it?</summary>

- **Concise Answer:** A **hard purge** deleted all `500,000` cached objects simultaneously, turning `100%` of edge traffic into origin misses (**Cache Avalanche**).
- **Go Deeper:** Use **CDN Soft Purge** (marks objects stale instead of deleting, so edge PoPs serve stale while revalidating asynchronously via `SWR`), enable **Origin Shielding** (collapsing PoP misses through one shield layer), and rate-limit/stagger bulk tag purges.
- **Common Trap:** Treating CDN purge like a harmless `rm` command without accounting for the resulting origin miss tsunami.
</details>

---

## 11. Further Reading
- [Redis `CLIENT TRACKING`](https://redis.io/docs/latest/commands/client-tracking/)
- [Scaling Memcache at Facebook (NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
- [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md)

---

**Navigation:** [Prev: TTL, Expiry Mechanics, and Jitter](./03-ttl-expiry-and-jitter.md) | [Module Index](./README.md) | [Next: Eviction Policies](./05-eviction-policies.md)
