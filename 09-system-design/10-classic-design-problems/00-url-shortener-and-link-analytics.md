# URL Shortener & Link Analytics (Classic System Design Problem)

> Design a globally distributed URL shortener (`100:1` read-to-write ratio) with sub-20ms redirect latency, collision-free short codes, and asynchronous click analytics that survives viral 100x link spikes.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Intermediate |
| **Prerequisites** | [Caching Fundamentals](../03-caching/README.md), [Consistent Hashing](../06-scalability-and-patterns/README.md), [Overload & Load Shedding](../07-reliability-and-unexpected-traffic/README.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Storage Choices](#4-data-model--storage-choices)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & Abuse Prevention](#12-security--abuse-prevention)
13. [Observability & SLOs](#13-observability--slos)
14. [Cost & Efficiency](#14-cost--efficiency)
15. [Trade-Offs & Alternatives](#15-trade-offs--alternatives)
16. [Curveball Follow-Up Questions](#16-curveball-follow-up-questions)
17. [Strong vs Weak Interview Answer](#17-strong-vs-weak-interview-answer)
18. [Further Reading](#18-further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
1. **Shorten:** Given a long URL, optional `custom_alias`, and optional `expires_at`, return a short URL (`https://sho.rt/{code}`).
2. **Redirect:** Given `{code}`, redirect (`301` or `302`) to the original long URL.
3. **Analytics:** Track click counts, referrer, country/geo, device type, and time-series histograms per short link.
4. **Lifecycle:** Support link expiration (TTL) and link deletion/disablement (e.g., abuse takedown).

### Non-Functional Requirements
- **Read-Heavy Ratio:** `100:1` read-to-write ratio.
- **Latency:** Redirect `p99 <= 20 ms` (excluding client-to-edge RTT); shorten `p99 <= 100 ms`.
- **Availability:** `99.99%` for redirects (writes can be `99.9%`).
- **Scale:** `100M` new URLs/month, 5-year retention (`6B` URLs total).
- **Uniqueness:** Zero silent collisions; two different users shortening the same URL may get distinct codes (needed for per-user analytics).

### Key Clarifying Questions to Ask
- *`301` (Permanent) vs `302` (Found)?* `301` lets browsers/CDNs cache the redirect, reducing origin load but **breaking click analytics**; `302` (or `307`) forces the hit through our edge/origin so analytics stay accurate.
- *Do we need custom aliases?* Yes, 4–32 alphanumeric characters, checked for profanity/reserved words.
- *Is analytics real-time or eventual?* Eventual (few seconds to 1 minute lag) so analytics never block the redirect hot path.

---

## 2. Capacity Estimation (Worked Math)

Assumptions: `100M` new URLs/month, `100:1` read:write ratio, `5x` peak-to-average factor, `5 years` (`60 months`) retention, `500 B` per URL record (including index overhead), `250 B` per raw click event.

| Metric | Formula | Value |
| :--- | :--- | :--- |
| **Write QPS (avg)** | `100,000,000 / (30 * 86,400 s)` | **`38.6 writes/s`** (~40/s) |
| **Write QPS (peak, 5x)** | `38.6 * 5` | **`192.9 writes/s`** (~200/s) |
| **Read QPS (avg)** | `38.6 * 100` | **`3,858 reads/s`** (~3.9K/s) |
| **Read QPS (peak, 5x)** | `3,858 * 5` | **`19,290 reads/s`** (~19.3K/s) |
| **10x / 100x Viral Read Spike** | `19,290 * 10` / `* 100` | **`193K/s`** / **`1.93M/s`** |
| **Total URLs (5 yrs)** | `100M * 60` | **`6,000,000,000`** (`6B`) |
| **Core URL DB Storage (5 yrs)** | `6B * 500 B` | **`3.00 TB`** (plus replicas) |
| **Analytics Raw Volume / Month** | `3,858 * 30 * 86,400 * 250 B` | **`2.50 TB / month`** |
| **Hot Cache RAM (top 1% URLs)** | `60M * 500 B` | **`30.0 GB`** |
| **Peak Read Egress Bandwidth** | `19,290 * 1 KB * 8 bits` | **`154.3 Mbps`** |

### Short-Code Length Math (`Base62`: `0-9, a-z, A-Z`)
- `62^6 = 56,800,235,584` (`~56.8B`) — tight if we burn keys or allow custom aliases.
- **`62^7 = 3,521,614,606,208` (`~3.52T`)** — covers `6B` URLs with `< 0.2%` space utilization over 5 years. **7 characters is the sweet spot.**

---

## 3. API Design

| Endpoint | Method | Request / Response | Notes |
| :--- | :--- | :--- | :--- |
| `/v1/urls` | `POST` | `{ "long_url": "...", "custom_alias"?: "...", "expires_at"?: "..." }` -> `201 { "short_url": "https://sho.rt/aB3x9Zp", "code": "aB3x9Zp" }` | Rate-limited; supports `Idempotency-Key` header |
| `/{code}` | `GET` | `302 Found` with `Location: https://...` and `Cache-Control: private, max-age=0` (or `public, max-age=60` if analytics optional) | Redirect hot path; emits async click event |
| `/v1/urls/{code}` | `DELETE` | `204 No Content` | Soft-deletes record & invalidates cache |
| `/v1/urls/{code}/analytics` | `GET` | `?from=...&to=...&granularity=hour` -> `200 { "total_clicks": 12450, "series": [...], "top_countries": [...] }` | Queries pre-aggregated OLAP store |

---

## 4. Data Model & Storage Choices

### Core Mapping Store (NoSQL Key-Value / Wide-Column: DynamoDB or Cassandra, or Sharded Postgres)
Because lookups are strictly by `short_code` (primary key) with no complex joins, a partitioned KV store (or sharded PostgreSQL by `hash(short_code)`) scales linearly:

| Column | Type | Notes |
| :--- | :--- | :--- |
| `short_code` (PK) | `VARCHAR(32)` | Partition key; Base62 7-char or custom alias |
| `long_url` | `TEXT` | Validated URL (`<= 2048` chars) |
| `user_id` | `BIGINT` | Owner for management & per-user analytics |
| `created_at` | `TIMESTAMP` | Creation time |
| `expires_at` | `TIMESTAMP` | Nullable; checked on read + background TTL purge |
| `is_active` | `BOOLEAN` | `false` on deletion or abuse takedown |

### Analytics Store (Kafka -> Flink -> ClickHouse / Druid)
- **Raw click events** land in Kafka partitioned by `short_code`.
- **Flink** aggregates 1-minute tumbling windows (`(short_code, minute_bucket, country, device, count)`) and writes to **ClickHouse** (columnar OLAP, compressed ~10x, TTL 2 years).

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    U["Client / Browser"] --> Edge["CDN / Edge PoP"]
    Edge -->|Cache Hit| U
    Edge -->|Miss / 302| LB["L7 Load Balancer"]
    LB --> ReadSvc["Redirect Service"]
    LB --> WriteSvc["Shorten Service"]
    ReadSvc --> Redis["Redis Cluster (Hot Cache)"]
    Redis -->|Miss| DB[("Sharded KV / DB")]
    ReadSvc -.->|Async Event| Kafka["Kafka (Clicks)"]
    WriteSvc --> KGS["Key Gen Service (KGS)"]
    WriteSvc --> DB
    Kafka --> Flink["Flink Aggregator"] --> CH[("ClickHouse OLAP")]
```

*Legend: Solid arrows = synchronous request path; dashed arrow = non-blocking async click emission.*

### Redirect Flow (Hot Path)
1. Client requests `GET https://sho.rt/aB3x9Zp`.
2. **Edge PoP / CDN** checks local L1 cache (if short TTL edge caching is enabled) or forwards to regional **L7 Load Balancer**.
3. **Redirect Service** checks in-process local LRU (for top 10K viral keys) -> **Redis Cluster** -> **DB** on miss (using `singleflight` to coalesce concurrent misses).
4. If found and not expired/disabled, returns `302 Found` with `Location: long_url`.
5. **Non-blocking:** Redirect Service pushes `{short_code, ts, ip_prefix, ua, referrer}` to a local ring buffer flushed in batches to **Kafka**. If Kafka is slow/full, drop or sample analytics—**never fail a redirect**.

---

## 6. Deep Dives (Hardest Parts)

### A. Collision-Free Short Code Generation
1. **Hash + Truncate (MD5/SHA-256 -> Base62):** Simple, deterministic, *but* truncating to 7 chars risks collisions. Requires checking DB on every write + salting/retrying on collision, which adds write latency and fails if two identical URLs need distinct analytics.
2. **Distributed Counter + Base62:** Use a 64-bit sequence (e.g., Redis `INCRBY` or Snowflake-like range allocator) and Base62-encode. *Warning:* Sequential codes are **predictable/enumerable** (`aB3x9Zp` -> `aB3x9Zq`). Fix by applying a **Feistel cipher / format-preserving permutation** over the 41-bit integer space before Base62 encoding—100% collision-free *and* unguessable.
3. **Key Generation Service (KGS) — Chosen:**
   - Offline generator pre-generates random, non-colliding 7-char Base62 keys into a `unused_keys` table/pool.
   - Each `Shorten Service` instance leases batches of `10,000` keys into local RAM (marked `used` atomically in KGS DB).
   - **Trade-off:** If a `Shorten Service` crashes, up to `10,000` keys in its RAM are burned—negligible against `3.52T` keyspace. Zero DB uniqueness checks on write!

### B. Read Caching & Stampede Prevention
- **Zipfian Distribution:** Top 1% of links (`60M`) drive ~80–90% of traffic; top 10,000 viral links can drive 50%+ during a news event.
- **Two-Tier Cache:**
  - **L1 (In-Process TinyLFU / LRU):** `10,000` hottest keys per Redirect pod (`~5 MB` RAM), `5–10 s` TTL. Eliminates Redis network hops for viral links!
  - **L2 (Redis Cluster):** `30 GB+` RAM, partitioned by `short_code`, `24 h` TTL.
- **Negative Caching:** Cache `404` / expired codes with a short `60 s` TTL (and/or a Bloom filter in front of DB) to stop random-code scan attacks from hitting the database.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Stage | Read QPS | Architecture Changes |
| :--- | :--- | :--- |
| **1x (Baseline)** | `~19K/s` peak | Single-region 3-AZ cluster; 1 Redis cluster (3 shards); 1 primary DB + 2 read replicas; Kafka 3 brokers. |
| **10x** | `~193K/s` peak | Enable **L1 in-process cache** on Redirect pods; scale Redis read replicas; shard DB into 8–16 partitions by `hash(short_code)`; autoscale stateless Redirect pods via HPA. |
| **100x** | `~1.93M/s` peak | Push redirects to **Global CDN / Edge Workers** (Cloudflare Workers / Fastly Compute@Edge) with KV replication; regional read-only DB replicas in US/EU/APAC; **async sampled analytics** at edge. |
| **Multi-Region** | Global `< 20 ms` | **Writes:** Active-active per region using disjoint KGS key prefixes (Region A uses `0-9`, Region B uses `a-z`, etc.) and async cross-region DB replication. **Reads:** GeoDNS routes users to nearest region. |

---

## 8. Bottlenecks & Hot Spots

1. **Viral Link Hot Key in Redis:** A single celebrity tweet (`sho.rt/viral1`) sends `500K QPS` to **one Redis shard**, saturating its single-threaded CPU and NIC.
   - *Mitigation:* L1 in-process cache (`5–10 s` TTL) absorbs 99% of hits; for L2, replicate hot keys across `N` shards (`viral1#0..#9`) or let CDN edge cache the `302` for `30–60 s`.
2. **Analytics Ingestion Backpressure:** `1.93M/s` redirects = `~480 MB/s` of raw click events.
   - *Mitigation:* Edge/Redirect pods batch events (`1,000` events or `100 ms`), compress with `zstd`, and sample (`10%` or `1%`) on extreme spikes.
3. **Custom Alias Contention:** Two users race to claim `sho.rt/sale`.
   - *Mitigation:* Unique constraint on `short_code` in DB; KGS pool never generates keys that collide with reserved/custom namespace (e.g., KGS uses length 7, custom aliases allowed length `4–6` or `8+` or checked via atomic `INSERT ... ON CONFLICT DO NOTHING`).

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

| Scenario | What Breaks First | Mitigation & Graceful Degradation |
| :--- | :--- | :--- |
| **10x Flash Crowd (Viral Link)** | Single Redis shard CPU hits 100%; Redirect pod network egress | **L1 in-process cache** (`5 s` TTL) + **Request coalescing (`singleflight`)** on cache miss. |
| **100x Spike (Super Bowl QR Code)** | Regional LB & origin pods overwhelm DB/Redis | **Edge/CDN `302` caching** (`Cache-Control: public, max-age=30` dynamically injected when QPS > threshold); sample analytics (`1-in-100` with weight `100`). |
| **Random-Code Scan / DDoS** | Cache miss storm (`99%` miss rate) hammers DB | **Counting Bloom Filter** in Redirect pods / Redis (`~7.5 GB` for `6B` keys) rejects non-existent codes before DB; negative cache `404` for `60 s`; WAF rate-limit per IP. |
| **Retry Storm (Client SDKs)** | Shorten (`POST`) retries exhaust KGS/DB connections | Enforce `Idempotency-Key`, exponential backoff + jitter, and **prioritized load shedding** (shed `POST /urls` and `GET /analytics` before shedding `GET /{code}` redirects). |

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Recovery |
| :--- | :--- | :--- | :--- |
| **Redis Shard Down** | Cache miss spike on `1/N` keys | Health check + miss rate jump | Promote Redis replica; `singleflight` + circuit breaker caps DB QPS; L1 cache bridges 10s gap. |
| **KGS Exhausted / Down** | New URL creation fails | KGS low-watermark alert (`< 20%`) | Pods use remaining `10K` local RAM lease; fallback to Snowflake+Feistel generator. |
| **Kafka Cluster Slow/Full** | Click analytics delayed/lost | Producer queue depth > 80% | Redirect service drops analytics events from ring buffer (`drop_oldest`); redirects stay `99.99%`. |
| **DB Primary Down** | Writes fail; reads unaffected | Heartbeat timeout | Failover to synchronous/semi-sync replica; reads continue from read replicas & Redis. |

---

## 11. Consistency & Correctness Choices

- **URL Creation (`POST`):** Strong consistency on `short_code` uniqueness (atomic KGS lease or DB unique constraint). Read-your-writes guaranteed by writing to cache on creation or routing creator to primary.
- **Redirects (`GET`):** **Eventual consistency** is acceptable (`5–60 s` propagation for edits/deletes), *except* for **security/malware takedowns**, which trigger an active cache-purge pub/sub broadcast to Redis and CDN edge PoPs within `< 2 s`.
- **Analytics:** **Eventual consistency** (at-least-once via Kafka, deduplicated by `(event_id)` or accepted as `< 0.1%` approximate).

---

## 12. Security & Abuse Prevention

1. **Open Redirect & Phishing:** Scan `long_url` against Google Safe Browsing / PhishTank async and sync blocklists; block `javascript:`, `data:`, and private IP ranges (`169.254.169.254`, `10.0.0.0/8`) to prevent SSRF if link previews fetch metadata.
2. **Code Enumeration:** 7-char random KGS codes (`3.52T` space) make brute-force scanning infeasible (`6B / 3.52T = 0.17%` density).
3. **Analytics PII:** Hash or truncate client IPs (`/24` IPv4, `/48` IPv6) at the edge before writing to Kafka for GDPR compliance.

---

## 13. Observability & SLOs

| SLI | SLO Target | Alert Threshold |
| :--- | :--- | :--- |
| Redirect Availability | `99.99%` (monthly) | `< 99.95%` over 5 min |
| Redirect Latency (`p99`) | `<= 20 ms` (origin) | `> 35 ms` over 5 min |
| Cache Hit Ratio (L1 + L2) | `>= 95%` | `< 90%` (indicates scan attack or eviction) |
| Analytics Lag | `<= 60 s` | `> 5 min` Kafka consumer lag |

---

## 14. Cost & Efficiency

- **Dominant Cost:** Bandwidth/CDN egress and Redis RAM (not DB storage—`3 TB` is cheap on NVMe/SSD).
- **Optimization:**
  - Keep `short_code` -> `long_url` in Redis without bloated JSON (use compact binary/Protobuf or raw string, saving ~40% RAM).
  - Compress ClickHouse analytics with `ZSTD` and roll up raw minute data into hourly/daily tables after 30 days.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Option | Alternative | Why Chosen |
| :--- | :--- | :--- | :--- |
| **Redirect Status** | `302 Found` | `301 Moved Permanently` | `301` is cached forever by browsers, blinding click analytics and making link deletion/editing impossible. |
| **ID Generation** | KGS pre-generated pool | Hash + Truncate (MD5) | Zero write-time collision checks; predictable latency; non-enumerable. |
| **Analytics Path** | Async Kafka + Flink + ClickHouse | Sync DB `UPDATE clicks = clicks + 1` | Sync row-level `UPDATE` on a viral link causes massive DB lock contention and destroys redirect latency. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What if two different users shorten the exact same long URL—should they get the same short code or different ones?</summary>

- **Different codes (chosen):** Required if each user wants independent click analytics, custom expiration, or deletion rights without affecting other users.
- **Same code (deduplicated):** Saves storage, *but* breaks per-user ownership and analytics. Even with `6B` URLs, storage is only `3 TB`, so deduplication is rarely worth the complexity.
</details>

<details>
<summary>2. How do you delete or take down a malicious link instantly if you enabled CDN `302` caching during a 100x spike?</summary>

- Keep normal CDN TTL short (`30–60 s`) or bypass CDN on normal load.
- On abuse takedown, publish a `PURGE {code}` event to a high-priority pub/sub channel that invalidates **L1 pod caches**, **Redis**, and triggers **CDN Surrogate-Key / URL purge APIs** (which propagate globally in `1–5 s`).
</details>

<details>
<summary>3. Why not use a single-writer RDBMS with auto-increment IDs + Base62?</summary>

- Auto-increment IDs are **predictable** (competitors can scrape your daily signup/link volume by checking ID `N` at midnight and `N+k` next midnight, and attackers can enumerate all links).
- A single auto-increment DB becomes a write bottleneck across multiple regions. If you *must* use sequential IDs, obfuscate them with a **Feistel cipher** or **Speck/Skipjack** bijective permutation before Base62 encoding.
</details>

<details>
<summary>4. How do you prevent a viral link from melting a single Redis shard?</summary>

- **L1 in-process cache** on Redirect pods (`5–10 s` TTL) absorbs almost all reads before Redis is even touched.
- If a key exceeds `10K QPS` in Redis, replicate it across `K` virtual keys (`code#0`..`code#9`) and have clients pick `random(0, K-1)`, spreading load across all Redis shards.
</details>

<details>
<summary>5. How do you handle `10B` random-code `404` probes per day without melting the database?</summary>

- Maintain a **Bloom Filter** (or Cuckoo Filter) of all active `6B` short codes (`~7.5 GB` at `10 bits/key`, `< 1%` false positive rate). Check the Bloom filter before querying the DB on a Redis miss, and negative-cache `404` responses in Redis for `60 s`.
</details>

<details>
<summary>6. How would you support real-time unique visitor counts (UV) per link without blowing up memory?</summary>

- Storing exact `user_id` / `ip_hash` sets per viral link (`10M` clicks) would consume hundreds of MBs per link.
- Use **HyperLogLog (HLL)** per `(short_code, day)` bucket: `12 KB` fixed memory per HLL gives `~0.81%` standard error for arbitrarily large unique counts, and HLL registers can be merged across time windows in ClickHouse or Redis (`PFMERGE`).
</details>

---

## 17. Strong vs Weak Interview Answer

| Dimension | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **ID Generation** | "Just MD5 the URL and take the first 7 chars." | Explains collision probability (Birthday Paradox), write-time DB check overhead, and compares KGS vs Feistel-permuted distributed counter. |
| **Redirect & Analytics** | "Use `301` and `UPDATE links SET clicks = clicks + 1`." | Explains `301` vs `302` caching trade-off, decouples analytics via non-blocking Kafka + ClickHouse, and protects redirect p99. |
| **100x Viral Spike** | "Add more Redis nodes." | Identifies single-shard hot-key saturation, adds L1 in-process cache + `singleflight` + dynamic CDN `302` caching + analytics sampling. |

---

## 18. Further Reading
- [Bitly Engineering Blog — Architecture & Scaling](https://bitly.com/blog/)
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Scaling Memcache at Facebook (Nishtala et al., NSDI 2013)](https://research.facebook.com/publications/scaling-memcache-at-facebook/)

---

**Navigation:** [Prev: Module 09 — Case Studies](../09-case-studies-famous-applications/README.md) | [Module Index](./README.md) | [Next: 01 Distributed Rate Limiter](./01-rate-limiter-distributed.md)
