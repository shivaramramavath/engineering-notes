# Instagram & Facebook Feed (Real-World Case Study)

> Global social media photo/video sharing and news feed platform combining a distributed social-graph cache (TAO), lease-protected Memcache tiers, immutable blob storage (Haystack/f4), and hybrid fanout + multi-stage ML ranking.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Module Index](./README.md), [Netflix & Open Connect](./12-netflix-streaming-and-open-connect.md), [SD Conventions](../SD_CONVENTIONS.md) |
| **Time to Read** | 35–45 minutes |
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
18. [DOCUMENTED / INFERRED / OUR DESIGN](#18-documented--inferred--our-design)
19. [Sources & Further Reading](#19-sources--further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements (`OUR DESIGN`)
- **Media Upload:** Users upload photos and short videos (Reels/Stories) with captions, tags, and privacy rules.
- **Social Graph:** Follow/unfollow users, view profiles, like, and comment.
- **Home Feed:** Personalized, ranked feed combining posts from followed accounts and recommended out-of-network content.

### Non-Functional Requirements (`OUR DESIGN`)
- **Read-Heavy Ratio:** ~200:1 feed reads to media uploads.
- **Latency:** Feed load `< 300 ms` p95; media upload ack `< 1 s` (async transcoding).
- **Availability:** `99.99%` for feed reads (stale/cached feed is vastly preferable to an error page).

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative (`OUR DESIGN`)** for a 1B-DAU photo/feed platform, verified in Python.

**Assumptions:**
- Daily Active Users (DAU): `1B`
- Photos/videos uploaded per day: `100M`
- Average stored media size per post (original + resized thumbnails/WebP): `2.5 MB`
- Feed reads per DAU per day: `20`

**Calculations:**
- **Upload QPS:**
  `100,000,000 / 86,400 s = 1,157 QPS` (Peak 3x = `3,472 QPS`)
- **Storage Growth:**
  `100,000,000 × 2.5 MB = 250.0 TB/day` -> `91.2 PB/year` (before replication/video).
- **Feed Read QPS:**
  `(1,000,000,000 × 20) / 86,400 s = 231,481 QPS`
  - Peak (3x): `694,444 QPS`
  - **10x Spike (Global Event / Outage Recovery):** `2,314,815 QPS`
  - **100x Hot-Key Spike:** Millions of concurrent users fetching the *same* viral celebrity post or comment thread.

---

## 3. API Design

```http
GET /v1/feed?cursor=<opaque-cursor>&limit=20
Authorization: Bearer <token>
-> 200 OK
{
  "items": [
    { "post_id": "p_9981", "author_id": "u_42", "media_url": "https://cdn.example.net/...", "like_count": 12400 }
  ],
  "next_cursor": "eyJvZmZzZXQiOjIwfQ=="
}
```

```http
POST /v1/posts
Idempotency-Key: <client-upload-uuid>
{ "media_id": "m_771", "caption": "Sunset", "visibility": "PUBLIC" }
-> 201 Created
```

---

## 4. Data Model & Storage Choices

| Data Domain | Store (`DOCUMENTED` / `OUR DESIGN`) | Why |
| :--- | :--- | :--- |
| **Social Graph (Objects & Associations)** | **TAO** (two-tier Memcache + sharded MySQL) (`DOCUMENTED`, Bronson et al., USENIX ATC 2013) | Graph-optimized API (`obj_get`, `assoc_range`) over sharded MySQL; handles billions of reads/sec. |
| **Media Blobs (Photos/Videos)** | **Haystack / f4** (`DOCUMENTED`, Beaver et al. OSDI 2010, Murali et al. OSDI 2014) | Packs millions of small photos into large append-only volume files to avoid POSIX inode/metadata I/O bottlenecks; f4 adds Reed-Solomon erasure coding for warm/cold blobs. |
| **Feed & User Cache** | **Memcache + Mcrouter** (`DOCUMENTED`, Nishtala et al., NSDI 2013) | Leases prevent thundering herds; regional pools & gutter pools handle node failures. |
| **Ranked Feed / Timeline State** | **Hybrid Fanout Cache (Redis/Memcache)** (`OUR DESIGN`) | Pre-materialized post IDs for normal users; merged at read time for celebrities. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Client["Mobile / Web Client"] -->|Read Feed| Edge["CDN & API Gateway"]
    Edge -->|Media Blobs| CDN["Edge CDN -> Haystack/f4"]
    Edge -->|Feed Request| FeedSvc["Feed Aggregator & ML Ranker"]
    FeedSvc -->|In-Network Inbox| Inbox["Timeline Cache (Fanout-on-Write)"]
    FeedSvc -->|Celebrity Posts| CelebIdx["Celebrity Post Store (Fanout-on-Read)"]
    FeedSvc -->|Graph & Metadata| TAO["TAO (Leader/Follower Cache -> MySQL)"]
    Client -->|Upload Media| UploadSvc["Upload & Transcode Pipeline"]
    UploadSvc -->|Async Fanout| Kafka["Kafka -> Fanout Workers"]
```

*Legend: Feed Aggregator merges pre-computed inbox items (fanout-on-write) with celebrity posts (fanout-on-read) and ranks them via multi-stage ML.*

---

## 6. Deep Dives (Hardest Parts)

### A. TAO: Scaling the Social Graph (`DOCUMENTED`)
Facebook/Meta's **TAO** (The Associations and Objects) models data as typed **Objects** (users, posts, comments) and directed **Associations** (likes, follows, comments).
- **Two-Tier Cache:** A *Leader* cache tier serializes writes and coordinates invalidations to *Follower* cache tiers, which serve read traffic.
- **Why not raw SQL?** Direct SQL joins across sharded user/post tables fail at millions of QPS; TAO provides an explicit graph cache (`assoc_range` for "latest 50 comments") backed by sharded MySQL.

### B. Memcache Leases & Thundering Herd Protection (`DOCUMENTED`)
When a viral celebrity post's cache key expires or is invalidated, thousands of concurrent requests miss Memcache and stampede the database.
- **Leases (Nishtala et al., NSDI 2013):** On a cache miss, Memcache grants a 64-bit **lease token** to *one* client to query the DB and backfill, while telling other concurrent callers to wait briefly or read a stale value. It also rejects stale `set`s if an invalidation occurred while the DB query was in flight.
- **Gutter Pool:** A small reserved pool of Memcache servers (~1%) takes over keys when a primary cache node crashes, preventing a DB meltdown without permanently rehashing the cluster.

### C. Haystack & f4 Storage (`DOCUMENTED`)
Standard filesystems (POSIX) require multiple disk seeks per file for directory/inode metadata. **Haystack** bundles hundreds of thousands of photos into a single 100 GB physical volume file and keeps an in-memory index of `(photo_id -> offset, size)`, turning every read into **1 disk seek**. **f4** moves older, colder photos to Reed-Solomon erasure coding (`~1.4x` storage overhead vs `3x` replication).

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Bottleneck | Architectural Evolution |
| :--- | :--- | :--- |
| **1x** | Single Postgres DB + S3 | Read replicas + Redis feed cache. |
| **10x** | POSIX filesystem metadata & DB joins | **Haystack** blob packing; **TAO-style** object/association cache over sharded MySQL. |
| **100x** | Celebrity fanout & cache stampedes | **Hybrid fanout** (pull for >100k-follower accounts), **Memcache leases**, **Mcrouter** regional pools, **f4** erasure coding. |

---

## 8. Bottlenecks & Hot Spots

1. **Celebrity Post Like/Comment Storm:** A post gets 1M likes in 60 seconds -> single DB row lock contention.
   - *Mitigation:* Sharded counters / async write buffering in Kafka -> periodic flush to TAO/MySQL.
2. **Cache Node Crash:** Sudden loss of a cache shard causes a DB thundering herd.
   - *Mitigation:* **Gutter pool** absorbs misses temporarily; **leases** limit concurrent DB fills.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Spike (Global Breaking News / Major Event):**
  - **Hybrid Fanout:** Celebrity posts are never pushed to 100M inboxes; they are fetched once from a heavily replicated cache and merged at read time.
  - **ML Ranker Degradation:** Under CPU saturation, skip the heavy deep-neural-network ranker and fall back to lightweight heuristic scoring or chronological/cached feeds.
- **100x Spike (Hot-Key Viral Post):**
  - **Local L1 Process Cache:** Feed/API workers cache hot celebrity post objects in local RAM for 1–5 seconds, shielding even Memcache/TAO from 100x hot-key QPS.
  - **Media CDN:** Viral images/videos are absorbed by edge CDN POPs.

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Memcache Shard Down** | ~1/N of cache keys | Mcrouter health check | Route misses to **Gutter Pool**; avoid DB stampede. |
| **ML Ranking Service Overload** | Personalized feed latency | p99 > 250 ms | Circuit breaker falls back to cached/chronological feed. |
| **TAO Follower Cache Lag** | Stale likes/comments | Replication lag metric | Read-your-own-writes via sticky session / leader read for author. |

---

## 11. Consistency & Correctness Choices

- **Post Creation / User's Own Action:** Read-your-own-writes (route author's immediate reads to leader/local write-through cache).
- **Feed & Like Counts:** Eventual consistency (seconds of lag is imperceptible).
- **Privacy / Block Lists:** Strong/bounded-staleness check at Feed Aggregator before returning items (never leak blocked/private posts from stale fanout inboxes).

---

## 12. Security & Abuse Prevention

- **Signed CDN URLs:** Prevent unauthorized scraping of private/friends-only media.
- **Spam / Bot Upload Throttling:** Per-user token buckets + perceptual hash (PDQ/PhotoDNA) deduplication to block known abusive media.

---

## 13. Observability & SLOs

- **SLOs:** Feed p95 `< 300 ms`, Upload ack `< 1 s`, Cache hit ratio `> 98%` on TAO/Memcache.
- **Key Dashboards:** Cache lease contention rate, Gutter pool utilization, fanout queue lag.

---

## 14. Cost & Efficiency

- **f4 Warm/Cold Storage:** Cuts storage footprint from `3x` replication to `~1.4x` for older media (saving tens of PB/year).
- **WebP / AV1 Thumbnails:** Serving device-matched resolutions saves ~40% CDN egress.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Fanout Model** | **Hybrid** (Push normal, Pull celebrities) | Pure Push or Pure Pull | Pure push chokes on celebrities; pure pull is too slow for users following 1,000+ accounts. |
| **Graph Store** | **TAO** (Cache + MySQL shards) | Pure Graph DB (Neo4j) | MySQL + TAO lacks arbitrary multi-hop Cypher queries, but scales to billions of QPS with simple ops. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What happens when a user unfollows or blocks someone whose posts were already fanned out into their inbox?</summary>

Fanout-on-write stores only `(post_id, author_id, score)` pointers. At read time, the Feed Aggregator filters out any `author_id` in the user's current block/unfollow set (or checks visibility via TAO) before hydrating the full post.
</details>

<details>
<summary>2. Why use a Gutter Pool instead of consistent hashing to redistribute keys when a Memcache server dies?</summary>

Consistent hashing permanently shifts keys to neighbors, which can overload neighbors and cause a cascading failure—plus when the dead node returns, it has stale data. A Gutter Pool is a dedicated standby tier with short TTLs that absorbs temporary misses without polluting neighbor caches.
</details>

<details>
<summary>3. How do you handle a user who edits a caption or deletes a post after it was fanned out to 5,000 followers?</summary>

Because the fanout inbox only stores `post_id` (not the full post body), deleting or editing the post in the central `Post` store/TAO automatically reflects on next read—deleted posts return `404`/tombstone during hydration and are stripped from the response.
</details>

<details>
<summary>4. Why does Haystack avoid standard Linux filesystem directories for billions of photos?</summary>

Standard filesystems store inode metadata on disk; reading a photo requires directory lookup -> inode read -> file read (multiple random I/Os). Haystack packs photos into huge append-only volumes and keeps the `(id -> offset)` map in RAM, reducing disk I/O to 1 seek per photo.
</details>

<details>
<summary>5. How do Stories (24-hour TTL) differ from the main Feed?</summary>

Stories have a strict 24-hour TTL, chronological/affinity ordering, and heavy prefetching of the next 2–3 unviewed stories' media segments. They can live in a fast TTL-evicting store (e.g., Redis/Memcache + CDN) rather than long-term f4 archival.
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Store photos in S3, use a SQL `JOIN` on `followers` and `posts` with `ORDER BY created_at DESC LIMIT 20`." (SQL join collapses at 10k+ QPS; ignores celebrity fanout and cache stampedes.)
- **Strong Answer:** Uses **Hybrid Fanout**, **TAO-style graph caching**, **Memcache leases + gutter pools** for thundering herds, **Haystack/f4** for blob efficiency, and degrades ML ranking gracefully under 10x–100x spikes.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - **TAO:** Bronson et al., *TAO: Facebook's Distributed Data Store for the Social Graph* (USENIX ATC 2013).
  - **Scaling Memcache:** Nishtala et al., *Scaling Memcache at Facebook* (NSDI 2013 — leases, Mcrouter, regional & gutter pools).
  - **Haystack & f4:** Beaver et al. (OSDI 2010), Murali et al. (OSDI 2014).
- **INFERRED:**
  - Exact Instagram Stories TTL eviction mechanics and exact Reels vs Feed ranking latency budgets.
- **OUR DESIGN:**
  - Illustrative `1B` DAU / `231k–2.3M QPS` capacity math, API design, and 10x/100x hot-key degradation path.

---

## 19. Sources & Further Reading

- Bronson et al. — [TAO: Facebook's Distributed Data Store for the Social Graph (USENIX ATC 2013)](https://www.usenix.org/conference/atc13/technical-sessions/presentation/bronson)
- Nishtala et al. — [Scaling Memcache at Facebook (NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
- Beaver et al. — [Finding a needle in Haystack (OSDI 2010)](https://www.usenix.org/legacy/events/osdi10/tech/full_papers/Beaver.pdf)

---

**Navigation:** [Prev: Netflix — Streaming & Open Connect](./12-netflix-streaming-and-open-connect.md) | [Module Index](./README.md) | [Next: Twitter/X Timeline & Celebrity Fanout](./14-twitter-x-timeline-and-celebrity-fanout.md)
