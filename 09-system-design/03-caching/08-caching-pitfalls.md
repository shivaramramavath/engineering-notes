# Caching Pitfalls

> Production caching failures rarely come from "Redis being slow"—they come from unbounded key cardinality, cache penetration bypassing the cache straight to the DB, cross-tenant key collisions, and thundering eviction cascades.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Intermediate |
| **Prerequisites** | [Eviction Policies](./02-eviction-policies.md), [Cache Stampede & Thundering Herd](./04-cache-stampede-and-thundering-herd.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Plain-English Definition:** Caching pitfalls are subtle design, keying, and capacity bugs that silently neutralize your cache hit rate, leak private data across users, or turn a cache into a single point of cascading failure.
- **Formal Precision:** Four canonical failure classes account for most production caching outages:
  1. **Unbounded Key Cardinality:** Key space grows without bound ($|K| \to \infty$), causing OOM or 0% hit rate.
  2. **Cache Penetration:** Queries for *non-existent* keys bypass the cache on every miss and hit the origin DB directly.
  3. **Cross-Tenant Leaks:** Missing tenant/auth discriminators in cache keys cause User B to read User A's cached payload.
  4. **Thundering Eviction (Avalanche):** A large fraction of keys evicts or expires simultaneously, collapsing hit rate to near zero.
- **Why It Exists:** Caches fail *quietly*—a bad cache key doesn't throw a syntax error; it just drops your hit rate from `95%` to `0%` or leaks data until an incident occurs.

---

## 2. Intuition & Mental Model
- **Unbounded Keys:** Writing a new sticky note for every search query with a timestamp or tracking parameter (`?fbclid=xyz`)—your desk overflows with one-time notes and you never reuse any of them.
- **Cache Penetration:** A prankster repeatedly asking the librarian for book #999999999 (which doesn't exist). Because the librarian only puts *real* books on the quick-reference shelf, every prank request forces a walk to the national archive! A **Bloom filter** at the front desk instantly says "Definitely not in the library" in `1 us`.
- **Cross-Tenant Leak:** Filing Alice's tax return under `/api/profile` instead of `/api/tenant:acme/user:alice/profile`—Bob requests `/api/profile` and gets Alice's tax return.
- **Thundering Eviction:** Every item in the fridge has the exact same "throw away at 12:00 PM" sticker—at 12:01 PM, the kitchen is empty and everyone orders takeout at once.

---

## 3. How It Works Inside

### Cache Penetration Defense: Bloom Filter + Negative Caching
To stop attackers or buggy clients from hammering the DB with non-existent IDs:

```mermaid
flowchart LR
    REQ[GET item:999999] --> BF{Bloom Filter in RAM}
    BF -->|Definitely Not Present| R404[Return 404 Immediately]
    BF -->|Maybe Present| L2[L2 Cache: Redis / Valkey]
    L2 -->|Hit: Value or NULL_SENTINEL| RESP[Return Cached Result]
    L2 -->|Miss| DB[(Origin DB)]
    DB -->|Not Found| NEG[Cache NULL_SENTINEL: 30s TTL]
```

*Legend: A compact Bloom filter rejects non-existent keys in microseconds; false positives fall through to L2 and are absorbed by short-TTL negative caching.*

1. **Bloom Filter:** A bit array of $m$ bits with $k$ hash functions. Zero false negatives (never rejects a real key), tunable false-positive rate (e.g., `1%`).
2. **Negative Caching (`NULL` Sentinel):** When the DB returns `NOT FOUND`, cache a lightweight sentinel (`"__NULL__"`) with a short TTL (`30–60s`) so repeated probes for the same bogus ID hit L2 instead of the DB.
3. **Tenant-Safe Key Construction:** Every cache key must deterministically include **all authorization & variation dimensions**:
   - Format: `{service}:{env}:{schema_ver}:{tenant_id}:{user_or_role}:{entity_id}:{query_hash}`
   - Never rely on raw URL paths alone when headers (`Authorization`, `Accept-Language`, `X-Tenant-ID`) affect the response.

---

## 4. Worked Math / Estimation / Simulation

### Bloom Filter Sizing for 10 Million Valid Keys (1% False Positive Rate)
Suppose your database has **10,000,000** (`10M`) valid product/user IDs, and an attacker probes random IDs at `50,000` QPS.

From `E:\Learning\SD-scratch\sim_results.json` (`probabilistic`):
- `bloom_10M_1pct_MB`: **`11.43 MB`**
- `bloom_k_hashes`: **`7`** hash functions

**Impact on Origin DB:**
- Without a Bloom filter: `50,000` bogus QPS -> **`50,000` DB queries/sec** (DB crashes).
- With an **`11.43 MB`** Bloom filter (`k = 7`): `99%` of bogus IDs (`49,500` QPS) are rejected in RAM (`< 1 us`). Only the `1%` false positives (`500` QPS) reach L2/DB, where short-TTL negative caching absorbs repeats.

### Unbounded Key Cardinality Math
If an API endpoint caches `search:{raw_query}` with `1,000` QPS of unique long-tail/bot queries (`1 KB` each) and `TTL = 1 hour`:
- `1,000 * 3,600s = 3,600,000` keys (`3.6 GB` RAM) for **near-zero hit rate**—evicting your genuinely hot `100K` keys!

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x Load:** Minor key-normalization bugs or occasional `NOT FOUND` misses are absorbed by DB headroom.
- **10x Load:**
  - **What saturates first:** Bot/crawler traffic triggers **cache penetration** on non-existent IDs or **unbounded key explosions** via query-string permutations.
  - **Adaptation:** Enforce strict **key allowlists** (strip unknown query params at CDN/gateway), deploy **negative caching**, and cap per-tenant cache quotas.
- **100x Load:**
  - **What saturates first:** Static Bloom filters go stale as new items are created (causing false negatives if not updated!), or a single tenant's 100x spike evicts every other tenant's keys in a shared L2 cluster (**noisy-neighbor thundering eviction**).
  - **Adaptation:** Update Bloom filters via **CDC / creation hooks** (or rebuild rotating Bloom filters / use **Cuckoo filters** which support deletion), and isolate large/noisy tenants onto dedicated cache pools or weighted quotas.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Cache Penetration Attack** | DB CPU 100% while cache hit rate drops; `404` rate spikes | Random non-existent IDs miss cache and hit DB | **Bloom filter** (`11.43 MB` for `10M` keys @ 1%) + short-TTL **negative caching** |
| **Unbounded Key Explosion** | Cache hits `maxmemory`, hot keys evicted, hit rate crashes | Unsanitized user input / timestamps / `utm_*` in cache keys | Normalize & allowlist key inputs; bound key cardinality; use W-TinyLFU |
| **Cross-Tenant Data Leak** | Security incident: User B sees User A's private data | Cache key omitted `tenant_id` or `user_id` (or CDN ignored `Vary`) | Mandatory structured key builder (`tenant_id` required); never CDN-cache `Authorization` responses |
| **Thundering Eviction / Big-Key Stall** | Cluster-wide p99 jumps from `1 ms` to `500 ms` | Evicting or `DEL`eting a `50 MB` serialized list blocks Redis main thread | Keep cached values small (`< 100 KB`); enable `lazyfree-lazy-eviction yes`; chunk large lists |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Bloom Filter + Negative Cache** | Tiny RAM (`11.43 MB` / `10M` keys); stops random-ID penetration | Standard Bloom filters don't support `DELETE` (use Cuckoo filter or periodic rebuild) | Large ID spaces exposed to public enumeration / bots |
| **Negative Caching Only (`NULL` TTL)** | Zero extra data structure; trivial to implement | Useless against *random/unique* bogus IDs (still hits DB once per bogus ID) | Repeated lookups for the *same* missing ID |
| **Dedicated Cache per Tenant** | Zero cross-tenant leak or noisy-neighbor eviction | Higher ops cost and lower memory pooling efficiency | Regulated multi-tenant SaaS (HIPAA/PCI) or enterprise tiers |
| **Key Prefix + Quota Enforcement** | High memory efficiency in shared cluster | Must audit every key builder to prevent leaks | Standard multi-tenant SaaS |

---

## 8. When to Use (and When NOT to Use)
- **Always** enforce a centralized **Key Builder** that requires `tenant_id` / `scope` and strips/normalizes untrusted inputs.
- **Use a Bloom Filter** in front of L2/DB when public endpoints accept arbitrary IDs (URL shorteners, user profiles, product SKUs) that bots can enumerate.
- **Do NOT store large blobs (`> 1 MB`)** or unbounded collections (`100K`-element Redis Lists/Hashes) in a shared latency-sensitive Redis instance—use object storage (S3 + CDN) for blobs and paginate/chunk collections.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is "cache penetration" and how does it differ from a "cache stampede"?</summary>

- **Concise Answer:** **Cache penetration** is repeated misses for keys that *do not exist* in the DB (so nothing ever gets cached); a **cache stampede** is many concurrent misses for a *valid* hot key that just expired.
- **Go Deeper:** Penetration turns the cache into a useless pass-through layer. Fix penetration with **Bloom filters** + **negative caching**; fix stampedes with **single-flight**, **XFetch**, or **leases**.
- **Common Trap:** Trying to fix cache penetration with single-flight alone—if an attacker sends 50,000 *different* bogus IDs/sec, single-flight doesn't coalesce different keys.
</details>

<details>
<summary>2. [Intermediate] How do you handle newly created items if you put a Bloom filter in front of your cache?</summary>

- **Concise Answer:** Every time a new item is inserted into the DB, add its key to the Bloom filter synchronously (or via CDC) *before* returning success; otherwise the Bloom filter will falsely report "definitely not present" (`404`)!
- **Go Deeper:** Because standard Bloom filters cannot delete keys (causing false-positive drift over time if many items are deleted), either rebuild the Bloom filter asynchronously every night from a DB snapshot or use a **Counting Bloom Filter / Cuckoo Filter** if deletions are frequent.
- **Common Trap:** Forgetting that a stale Bloom filter causes **false negatives** (breaking valid new records), whereas a normal Bloom filter is supposed to have zero false negatives.
</details>

<details>
<summary>3. [Intermediate] How can a CDN accidentally cause a cross-tenant data leak, and how do you prevent it?</summary>

- **Concise Answer:** If a backend returns personalized/tenant-specific JSON without `Cache-Control: private, no-store` (or omits the tenant/auth header from the CDN cache key), the CDN caches User A's response and serves it to User B.
- **Go Deeper:** Enforce `Cache-Control: private, no-store` by default on all authenticated API middleware; only opt into `public, s-maxage=...` on explicitly public endpoints, and never use `Vary: Authorization` as a crutch at shared CDNs (most CDNs refuse to cache `Authorization` or blow up key cardinality).
- **Common Trap:** Relying on the frontend not to share URLs instead of enforcing `Cache-Control: private` at the API gateway.
</details>

<details>
<summary>4. [Advanced] Why can a single "big key" (e.g., a 50 MB serialized JSON array in Redis) cause a cluster-wide outage?</summary>

- **Concise Answer:** Redis executes commands on a **single main thread**; serializing/transmitting or synchronously freeing (`DEL` / eviction) a `50 MB` value blocks the event loop for tens of milliseconds, stalling every other client on that shard and saturating the NIC.
- **Go Deeper:** Mitigations: (1) compress payloads (`zstd`/`lz4`) and cap max value size (e.g., `< 100 KB`) in the cache client; (2) use `UNLINK` instead of `DEL` and enable `lazyfree-lazy-eviction yes`; (3) split huge collections into paginated chunks (`feed:u1:page0`, `page1`).
- **Common Trap:** Checking only key count (`10,000` keys) without checking **p99 value size** in bytes.
</details>

<details>
<summary>5. [Advanced / Spike] A marketing campaign launches with unique `?promo_click_id=<uuid>` parameters on every link. Within 5 minutes, your API cache hit rate drops from 92% to 4% and the DB crashes. What happened?</summary>

- **Concise Answer:** **Unbounded key cardinality** (cache busting): each unique `promo_click_id` created a brand-new cache key, dropping hit rate to near zero and evicting the warm `92%` working set.
- **Go Deeper:** At the CDN/API gateway, **allowlist** only the query parameters that actually change the response (e.g., `page`, `sort`, `category`) when constructing the cache key, and drop/ignore tracking parameters (`utm_*`, `fbclid`, `gclid`, `promo_click_id`).
- **Common Trap:** Blacklisting known tracking params (`utm_source`) instead of **allowlisting** valid cache-key params—marketing teams constantly invent new tracking params.
</details>

---

## 10. Further Reading
- [Redis Anti-Patterns & Big Keys](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/)
- [Cloudflare — Cache Keys & Query String Normalization](https://developers.cloudflare.com/cache/how-to/create-cache-keys/)

---

**Navigation:** [Prev: 07 Distributed Caches & Consistent Hashing](./07-distributed-caches-and-consistent-hashing.md) | [Module Index](./README.md) | [Next Module: 04 Distributed Systems Theory](../04-distributed-systems-theory/README.md)
