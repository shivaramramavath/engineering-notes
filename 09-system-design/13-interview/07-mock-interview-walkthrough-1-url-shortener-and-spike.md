# Mock Interview 1: URL Shortener & 100x Viral Spike

> A complete 45-minute Senior/Staff walkthrough: designing a global URL shortener (`100M` new links/day, `10B` redirects/day) that survives a sudden **100x Super Bowl QR-code spike** (`~11.6M QPS`).

| Metadata | Value |
| :--- | :--- |
| **Category** | Mock Walkthrough |
| **Level** | Senior / Staff |
| **Prerequisites** | [`01-the-45-minute-framework`](./01-the-45-minute-framework.md), [`03-back-of-the-envelope-estimation-drills`](./03-back-of-the-envelope-estimation-drills.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [00:00–05:00 | Requirements & Clarifications](#1-00000500--requirements--clarifications)
2. [05:00–12:00 | Capacity Math, API & Data Model](#2-05001200--capacity-math-api--data-model)
3. [12:00–24:00 | High-Level Architecture](#3-12002400--high-level-architecture)
4. [24:00–38:00 | Deep Dives: ID Generation & 100x Viral Spike](#4-24003800--deep-dives-id-generation--100x-viral-spike)
5. [38:00–45:00 | Trade-Offs, Observability & Debrief](#5-38004500--trade-offs-observability--debrief)
6. [Post-Interview Curveballs](#6-post-interview-curveballs)

---

## 1. 00:00–05:00 | Requirements & Clarifications

> **Interviewer:** *"Design a URL shortener like Bitly. Focus on high read throughput and what happens when a link goes viral."*

**Candidate:** *"Let me align on scope and SLOs for 3 minutes before drawing:*
1. *Core flows: (a) shorten a long URL (optional custom alias + TTL), (b) redirect `GET /{code}` to long URL, (c) basic click analytics (async, approximate is fine).*
2. *Scale: Let's assume 100M new URLs/day and a 100:1 read:write ratio (10B redirects/day).*
3. *Latency & Availability: Redirect p99 `< 50 ms` globally; availability `99.99%` on reads. Writes can tolerate `< 200 ms` and `99.9%`.*
4. *Consistency: Reads can be eventually consistent by ~1–2 seconds for analytics/edits, though newly created links should redirect immediately (read-your-own-writes).*
*Does that match what you're looking for?"*

> **Interviewer:** *"Yes. Also assume a Super Bowl ad or viral post can drive 100x normal peak traffic to a single short URL."*

---

## 2. 05:00–12:00 | Capacity Math, API & Data Model

### Worked Estimation (Verified)
- **Writes:** `100M / 86,400 = 1,157 QPS` avg -> **~5,787 QPS** at 5x normal peak.
- **Reads:** `10B / 86,400 = 115,741 QPS` avg -> **~578,704 QPS** at 5x normal peak.
- **100x Viral Spike:** **~11,574,074 QPS (~11.6M QPS)**, **`46.30 Gbps`** egress (at `500 B` per redirect response).
- **5-Year Storage:** `100M * 365 * 5 = 182.5B` records $\times$ `500 B` = **`82.99 TiB`**.
- **Hot Cache:** `20M` daily hot keys $\times$ `500 B` = **`9.31 GiB`** (fits easily in Redis, and top 10k hot keys fit in **5 MB** of app-local L1 RAM!).

**Candidate:** *"This math tells us two critical things: `83 TiB` storage and `~5.8k` write QPS are straightforward, so the entire design battle is **absorbing 580k–11.6M read QPS** without melting our cache or database."*

### Core APIs
- `POST /api/v1/urls` `{ long_url, custom_alias?, expires_at? }` -> `201 { short_url }` (supports `Idempotency-Key` header).
- `GET /{short_code}` -> `302 Found` with `Location: <long_url>` (or `301` if analytics aren't needed—let's discuss `301` vs `302` in deep dive).

### Data Model (Sharded by `short_code`)
- `urls(short_code PK, long_url, user_id, expires_at, created_at)` — `short_code` is a 7-char Base62 string ($62^7 \approx 3.52 \times 10^{12}$ combinations, enough for ~96 years at 100M/day).

---

## 3. 12:00–24:00 | High-Level Architecture

```mermaid
flowchart LR
    C[Clients] --> CDN["CDN / Edge Cache"]
    CDN -->|"Cache Miss / Write"| GW["API Gateway + Rate Limit"]
    GW -->|"GET /{code}"| RS["Read Service (L1 Cache + Singleflight)"]
    GW -->|"POST /urls"| WS["Write Service + KGS"]
    RS --> RD["Redis Cluster"]
    RS -->|"DB Fallback"| DB["Sharded DB (Postgres/Dynamo)"]
    WS --> DB
    RS -.->|"Async Click Event"| K["Kafka"]
    K -.-> AN["Analytics ClickHouse"]
```
*Legend: Solid lines = synchronous read/write path; dashed lines = async analytics pipeline decoupled from redirect latency.*

**Candidate:** *"Let's trace both paths:*
- *Write path: Client `POST` hits Gateway -> Write Service grabs a pre-allocated unique ID from the Key Generation Service (KGS) or distributed counter, writes to the DB (sharded by `short_code`), and returns `201`.*
- *Read path: Client `GET /{code}` hits the CDN first. On miss, Read Service checks an **in-process L1 LRU cache**, then **Redis Cluster**, then **DB** (with `singleflight`), and emits a click event asynchronously to Kafka."*

---

## 4. 24:00–38:00 | Deep Dives: ID Generation & 100x Viral Spike

### Deep Dive 1: Collision-Free Short Code Generation
> **Interviewer:** *"Why use a Key Generation Service instead of hashing `long_url` with MD5/SHA256?"*

**Candidate:** *"Hashing has two flaws: (1) Truncating MD5 to 7 Base62 chars (~41 bits) causes birthday-paradox collisions around $\sqrt{2^{41}} \approx 1.5\text{M}$ keys, requiring a DB check-and-retry loop on every write. (2) Two users shortening the same URL get the same code unless salted, breaking per-user analytics/expiration.*
*Instead, each Write Service pod leases a **batch of 10,000 sequential IDs** from a lightweight range allocator (e.g., etcd or a DB `UPDATE ranges SET next_id = next_id + 10000`) into memory, encodes them with Base62 + a Feistel/XOR bit-permutation so codes aren't guessable sequentially, and issues them in nanoseconds with zero DB contention."*

### Deep Dive 2: Surviving a 100x Viral Spike (`11.6M QPS`)
> **Interviewer:** *"A Super Bowl QR code goes live. One single `short_code` suddenly gets 10M QPS. What breaks first, and how do you survive?"*

**Candidate:** *"At 10M QPS on **one single key**, a naive Redis cluster breaks immediately—because one key hashes to **one Redis shard** (which caps out around ~100k–200k QPS). Here is our 4-layer defense:*
1. *Edge/CDN Absorption: Return `302` with `Cache-Control: public, max-age=60, stale-while-revalidate=300` (or `301` if click tracking isn't required on every hit, or use Edge Workers + async beacon). CDN absorbs 95–99% of the 10M QPS at the edge.*
2. *L1 In-Process Cache (App Memory): Read Service pods keep a tiny 10k-entry L1 LRU cache with a **5-second TTL + jitter**. Even if 500k QPS leaks past the CDN, 100 pods serve it from local RAM (`~5k QPS/pod`)—zero network calls to Redis.*
3. *`singleflight` Request Coalescing: When the 5s L1 TTL expires, 1,000 concurrent requests on a pod coalesce into **1** Redis/DB lookup.*
4. *Negative Caching + Bloom Filter: If attackers flood random non-existent codes (`GET /zzzzzzz`), a Redis/in-memory Bloom filter + negative cache (`404` cached for 30s) stops cache-penetration attacks from hitting the DB."*

---

## 5. 38:00–45:00 | Trade-Offs, Observability & Debrief

**Candidate:** *"To wrap up:*
- *Trade-off (`301` vs `302`): `301` lets browsers cache permanently, cutting server load, but blinds us to click analytics and prevents updating the destination. `302` + short CDN `max-age` (`60s`) balances edge offload with fresh updates and sampled/edge analytics.*
- *SLOs & Alerts: Track redirect p99 (`<50ms`), CDN cache hit ratio (`>95%`), L1 hit ratio, and DB connection pool saturation. Alert on burn rate if 5xx > 0.1%.*
- *Cost Driver: At 11.6M QPS (`46 Gbps`), CDN egress is the main cost; L1 caching avoids provisioning 100x oversized Redis clusters for a single hot key."*

---

## 6. Post-Interview Curveballs

<details>
<summary>1. [Curveball] What if a user updates or deletes a viral link, and CDN/L1 caches still have it for 60 seconds?</summary>

- **Concise Answer:** Accept up to 60s propagation for normal edits, and expose an **explicit purge API** (CDN purge + Redis pub/sub invalidation to L1 caches) for urgent abuse/takedowns.
- **Go Deeper:** Security/phishing takedowns cannot wait 60s; an admin purge pushes an invalidation event to CDN edge APIs and a lightweight Redis Pub/Sub channel subscribed by all Read Service pods.
- **Common Trap:** Lowering TTL to 1s globally—which increases origin load 60x for an edge case that happens <0.01% of the time.
</details>

<details>
<summary>2. [Curveball] What happens if a Write Service pod crashes after leasing 10,000 IDs?</summary>

- **Concise Answer:** Those remaining unused IDs in that pod's RAM are simply skipped—we have $3.52 \times 10^{12}$ total 7-char Base62 IDs, so losing a few thousand on a crash is negligible.
- **Go Deeper:** Never try to persist or recover unused in-memory IDs on pod crash; simplicity beats 0.0001% ID space efficiency.
- **Common Trap:** Building a distributed 2PC lease-recovery protocol for unused integers.
</details>

---

**Navigation:** [Prev: 06 Senior vs Staff Signals](./06-senior-vs-staff-tradeoff-signals.md) | [Module Index](./README.md) | [Next: 08 Mock Interview 2: Live Video & Chat](./08-mock-interview-walkthrough-2-live-video-and-chat.md)
