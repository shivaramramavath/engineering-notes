# Caching Pitfalls and Anti-Patterns

> Ten recurring production mistakes that turn a latency optimization into data leaks, OOM crashes, or cascading outages—and how to fix each one.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching & Reliability |
| **Level** | Intermediate |
| **Prerequisites** | [Consistency & Correctness](./13-consistency-and-correctness.md), [Operations & Observability](./15-operations-and-observability.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Overview](#1-overview)
2. [The 10 Anti-Patterns](#2-the-10-anti-patterns)
3. [Blast Radius Diagram](#3-blast-radius-diagram)
4. [Scaling Behaviour (1x -> 10x -> 100x)](#4-scaling-behaviour-1x---10x---100x)
5. [Quick Audit Checklist](#5-quick-audit-checklist)
6. [Interview Questions](#6-interview-questions)
7. [Further Reading](#7-further-reading)

---

## 1. Overview

Most caching incidents are not exotic distributed-systems bugs—they are predictable anti-patterns that pass local tests at `1x` traffic and explode in production under deploys, retries, or `10x–100x` spikes.

---

## 2. The 10 Anti-Patterns

### 1. Treating Cache as Source of Truth (SoT)
- **Anti-pattern:** Storing shopping carts, counters, or session state *only* in an `allkeys-lru` Redis instance with no backing database.
- **Why it breaks:** Memory pressure, a node restart, or a failover silently evicts or drops committed user data.
- **Fix:** Keep authoritative state in durable storage (PostgreSQL/DynamoDB) or configure Redis persistence + replication explicitly when Redis *is* the designated store (and never mix `allkeys-lru` with durable state on the same instance).

### 2. No TTL (Missing Expiration)
- **Anti-pattern:** Calling `SET key val` without `EX`/`PX` because "we invalidate on write."
- **Why it breaks:** Deleted entities, missed invalidation events, and one-off IDs accumulate forever until `maxmemory` triggers emergency evictions of active hot keys.
- **Fix:** Always set a finite TTL + jitter on every derived cache key.

### 3. Unbounded Local Cache (`new Map()`)
- **Anti-pattern:** Using an unbounded in-memory `Map` or dictionary in Node.js/Java/Python for L1 caching.
- **Why it breaks:** Under a scan, bot attack, or traffic spike, unique keys grow linearly until the process hits OOM or enters a fatal GC pause spiral.
- **Fix:** Always bound L1 caches by `maxEntries` (or `maxBytes`) using LRU/W-TinyLFU + short TTLs.

### 4. Caching Errors or Transient Failures as Valid Data
- **Anti-pattern:** Catching a downstream timeout or `503` and caching `null` or `{ error: true }` with the normal 10-minute TTL.
- **Why it breaks:** A 1-second DB blip gets amplified into a 10-minute outage for every user hitting that key.
- **Fix:** Never cache transient `5xx`/timeout errors. Only use **negative caching** for verified `404 Not Found` responses—and keep negative TTLs short (`10–60 s`).

### 5. Shared Keys for Per-User or Authorization-Scoped Data
- **Anti-pattern:** Keying `/api/profile` or `/api/dashboard` as `dashboard:org_42` instead of including `userId` / `role` / `permissionHash`.
- **Why it breaks:** **Cross-tenant / cross-user data leak.** User B sees User A's private data or admin controls.
- **Fix:** Include `tenantId`, `userId` (or `roleScope`), and `Vary`/auth context in every cache key, and set `Cache-Control: private, no-store` at the CDN.

### 6. Caching Secrets or Unencrypted PII in Shared Tiers
- **Anti-pattern:** Storing raw OAuth tokens, API keys, passwords, or unmasked SSNs in a shared Redis cluster.
- **Why it breaks:** Broadens the blast radius of any Redis misconfiguration, `KEYS *` debug session, or RDB snapshot leak.
- **Fix:** Do not cache raw secrets in shared caches; if unavoidable, encrypt per-tenant at the application layer (envelope encryption) and set short TTLs.

### 7. Over-Caching (Low-Reuse / High-Churn Data)
- **Anti-pattern:** Caching high-cardinality search queries, ephemeral telemetry, or write-heavy counters with near-zero repeat reads.
- **Why it breaks:** Every miss pays serialization + network + Redis write overhead *and* evicts genuinely hot keys from memory (cache pollution).
- **Fix:** Measure per-prefix hit ratio; remove caching for prefixes with `< 20–30%` hit ratio unless they absorb bursty duplicate reads (single-flight).

### 8. Dual Writes Without Ordering or Outbox
- **Anti-pattern:** Writing to DB and Cache in parallel (`Promise.all([db.save(), redis.set()])`) or updating cache *before* DB commit.
- **Why it breaks:** If DB rolls back or two writers interleave, DB has `v2` while Cache permanently (until TTL) has `v1`.
- **Fix:** Commit DB first, then invalidate/update via versioned Lua CAS, delayed double-delete, or CDC outbox.

### 9. Serialization & Schema Versioning Breaks
- **Anti-pattern:** Caching raw language-serialized objects (e.g., `JSON` with renamed fields or Java/Python `pickle`) under unversioned keys (`user:123`).
- **Why it breaks:** During a rolling deploy, `v2` pods write a new shape that crashes `v1` pods (or vice versa).
- **Fix:** Prefix keys with schema version (`v2:user:123`), use backwards-compatible schemas (additive fields), and never use unsafe `pickle`/native binary serialization across versions.

### 10. Clock Skew with TTLs & Absolute Expiration Timestamps
- **Anti-pattern:** Embedding `expiresAt = Date.now() + 60_000` inside the cached payload and comparing against another server's wall clock.
- **Why it breaks:** NTP drift or VM clock jumps cause pods to treat fresh entries as expired (constant misses) or expired entries as fresh (unbounded staleness).
- **Fix:** Let Redis/Memcached manage relative TTLs (`EX`/`PX` using monotonic server time), or use server-assigned `TTL` / monotonic clocks within a single process.

---

## 3. Blast Radius Diagram

```mermaid
flowchart TD
    P1[Unbounded L1 / No TTL] --> OOM[App / Redis OOM]
    P2[Shared Key / Secrets] --> Leak[Cross-User Data Leak]
    P3[Caching 5xx / Dual Write] --> Corrupt[Stale or Broken State]
    OOM --> DBMelt[DB Overload on Misses]
```

*Legend: Caching anti-patterns fail along three axes: memory exhaustion (OOM -> DB overload), security/privacy leaks, and persistent state corruption.*

---

## 4. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Baseline):** Unbounded L1 `Map` grows slowly; clock skew is hidden by low concurrency; dual-write races rarely trigger.
- **10x Load:** High-cardinality keys from 10x traffic fill unbounded `Map`s in minutes -> OOM restarts -> cold-cache cascades. Shared-key bugs leak data across thousands of concurrent sessions.
- **100x Load:** Caching transient `5xx` errors or deploying an incompatible schema (`v2` vs `v1`) turns a 2-second hiccup into a global outage across every edge PoP and app pod.

---

## 5. Quick Audit Checklist

| Pitfall | One-Line Check in Code Review |
| :--- | :--- |
| Cache as SoT | Can we run `FLUSHDB` in staging without losing user data? |
| No TTL | Does every `SET` specify `EX`/`PX` + jitter? |
| Unbounded L1 | Does every in-memory `Map` have `maxEntries` + eviction? |
| Caching errors | Are `5xx`/timeouts excluded from cache writes? |
| Shared keys | Are `tenantId` and `userId`/`role` in the key for private data? |
| Schema breaks | Is there a `vN:` prefix in every cache key? |

---

## 6. Interview Questions

<details>
<summary>1. [Basic] Why is an unbounded `Map` in Node.js or Java a production hazard?</summary>

- **Concise Answer:** Because unique keys (like user IDs or search queries) grow without bound until the process hits its heap limit, causing severe GC pauses and eventual OOM crashes.
- **Go Deeper:** In a multi-pod fleet, OOM-restarting pods also lose their warm L1 state, shifting extra load onto L2/DB. Always enforce `maxEntries` + LRU/W-TinyLFU eviction.
- **Common Trap:** Thinking "our catalog only has 10,000 items" and forgetting that bots/scanners send arbitrary unvalidated IDs.
</details>

<details>
<summary>2. [Intermediate] What goes wrong if you cache `null` when a database query times out?</summary>

- **Concise Answer:** You turn a brief transient DB timeout into a persistent outage for the entire cache TTL, returning "not found" or error responses even after the DB recovers.
- **Go Deeper:** Distinguish between `NotFoundError` (safe for short negative caching, e.g., `15–30 s`) and `TimeoutError`/`5xx` (never cache; use `stale-if-error` to serve *previous* good data instead).
- **Common Trap:** Writing `catch (err) { return null; }` inside a cache-aside loader.
</details>

<details>
<summary>3. [Intermediate] How do you safely evolve the JSON shape of a cached object during a zero-downtime rolling deploy?</summary>

- **Concise Answer:** Include a schema version in the cache key prefix (e.g., `user:v2:123`).
- **Go Deeper:** `v1` pods read/write `user:v1:123` and `v2` pods read/write `user:v2:123` simultaneously without deserialization errors. Old `v1` keys naturally age out via TTL.
- **Common Trap:** Mutating a shared key's schema in-place and crashing older pods during canary/rolling rollout.
</details>

---

## 7. Further Reading
- [Consistency & Correctness](./13-consistency-and-correctness.md)
- [Operations & Observability](./15-operations-and-observability.md)

---

**Navigation:** [Prev: Operations & Observability](./15-operations-and-observability.md) | [Module Index](./README.md) | [Next: Reference Design — Multi-Level Cache Module](./17-reference-design-multi-level-cache-module.md)
