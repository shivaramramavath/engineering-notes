# Common System Design Question Outlines

> **Summary:** Structured, end-to-end architectural blueprints for four classic system design interviews: URL Shortener, Distributed Rate Limiter, Notification System, and Social News Feed.

| Attribute | Details |
| :--- | :--- |
| **Subject** | System Design |
| **Level** | Advanced |
| **Prerequisites** | [All previous notes (00–09)](./README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 35–45 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
This guide synthesizes every building block from `00`–`09` into **four canonical system design blueprints** using a repeatable 4-step interview framework:
1. **Requirements & Scope** (Functional + Non-Functional + BOE Math)
2. **APIs & Data Model**
3. **High-Level Architecture**
4. **Deep Dives & Bottlenecks**

---

## 2. Why It Exists
Knowing individual components (Redis, Kafka, Sharding) is only half the battle; interviews test whether you can **combine** them coherently under real constraints—choosing push vs. pull for a news feed, Base62 vs. hash collisions for a URL shortener, or multi-channel queues for notifications.

---

## 3. Intuition & Analogy
Think of system design like cooking a multi-course meal:
- **Building blocks (00–09)** are your ingredients and techniques (knives, sautéing, seasoning).
- **Design outlines (10)** are classic recipes—once you master these four patterns (read-heavy lookup, edge quota enforcement, async fan-out, and hybrid push/pull timelines), almost any new interview prompt is a variation on one of them.

---

## 4. How It Works

### Blueprint 1: URL Shortener (TinyURL / bit.ly)
- **Scale:** 100M new URLs/month (~40 write QPS), 100:1 read/write (~4,000 read QPS, peak 12K).
- **Short Code:** 7-char Base62 (`[a-zA-Z0-9]`, $62^7 \approx 3.5\text{T}$ codes). Generate via **Range-Based Key Generator (KGS / ZooKeeper ranges)** or Snowflake ID -> Base62 (zero collisions, no DB retry needed!).
- **Redirect:** `301` (browser caches forever, less server load) vs. `302` (always hits server, enables accurate click analytics).
- **Storage & Cache:** Redis caches hot `short_code -> long_url` (80/20 rule); DB stores `urls(short_code PK, long_url, user_id, expires_at)` sharded by `short_code`.

### Blueprint 2: Distributed Rate Limiter
- **Placement:** API Gateway / Reverse Proxy middleware (Envoy/Kong) before backend services.
- **Algorithm:** Token Bucket or Sliding Window Counter in **Redis** executed via **atomic Lua script** to prevent TOCTOU races.
- **Rules & Headers:** Config stored in DB/etcd, cached in gateway RAM; return `429 Too Many Requests` + `Retry-After` + `X-RateLimit-Remaining`.
- **Resilience:** Ultra-short Redis timeout (5 ms), fail-open with local emergency fallback if Redis blips.

### Blueprint 3: Notification System (Push, SMS, Email)
```mermaid
flowchart LR
    Svc["Calling Services"] -->|"POST /notify"| API["Notification API"]
    API -->|"Validate + Dedup"| Q["Kafka / SQS (Per-Channel Topics)"]
    Q --> W1["Push Workers (APNs/FCM)"]
    Q --> W2["SMS Workers (Twilio)"]
    Q --> W3["Email Workers (SES)"]
    W1 & W2 & W3 -->|"Failures"| DLQ["DLQ + Retry"]
    API -. "User Prefs & Templates" .-> DB[("Postgres + Redis")]
```
- **Reliability:** Idempotency key prevents duplicate notifications; per-channel queues prevent slow SMS providers from blocking push notifications; rate-limit outbound calls per user (anti-spam) and per vendor.

### Blueprint 4: Social News Feed (Twitter / Instagram)
- **Core Challenge:** Fan-out! When a user posts, how do followers see it?
- **Hybrid Fan-Out:**
  - **Fan-out on Write (Push):** For normal users (<10K followers), a worker pushes `post_id` into each follower's precomputed **Feed Cache** (Redis List/ZSET). Reads are $O(1)$!
  - **Fan-out on Read (Pull):** For celebrities (millions of followers), pushing to 50M Redis lists would melt the cluster. Keep celebrity posts in a separate cache/DB and **merge at read time** with the user's pushed feed!

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Base62 Encoding** | Encoding numeric IDs using `0-9`, `a-z`, `A-Z` for compact URL-safe short codes. |
| **301 vs. 302 Redirect** | Permanent (browser-cached) vs. Temporary (hits server every time for analytics). |
| **Fan-Out on Write (Push)** | Precomputing user timelines when a post is created; fast reads, heavy writes. |
| **Fan-Out on Read (Pull)** | Computing timelines dynamically when a user opens the app; fast writes, heavier reads. |
| **Hybrid Fan-Out** | Pushing for normal users and pulling/merging for celebrities. |
| **Channel Isolation** | Separating queues/workers per notification channel (Push/SMS/Email) to avoid head-of-line blocking. |

---

## 6. Worked Example / Numerical
**Hybrid News Feed Fan-Out Math:**
- Suppose a social network has 100M DAU, average user follows 200 people, and a celebrity has **20,000,000 followers**.
- **Pure Push for Celebrity:** 1 tweet triggers $20{,}000{,}000$ Redis `LPUSH` writes. At 100K ops/sec per Redis shard, that single tweet saturates 10 shards for 20 seconds—delaying everyone else's feed!
- **Hybrid Approach:**
  - Normal user (200 followers): 1 tweet = 200 Redis writes (2 ms total).
  - Celebrity (20M followers): 1 tweet = **1 write** to celebrity's own post list. When a user opens their feed, the Feed Service reads their precomputed Redis feed (1 call) + merges posts from the ~2–5 celebrities they follow (2–5 cached calls) in <15 ms!

---

## 7. Advantages, Disadvantages & Trade-Offs
| Design Choice | Advantages | Disadvantages |
| :--- | :--- | :--- |
| **URL Shortener: KGS Ranges vs. Hashing** | Zero collisions, no DB uniqueness check on write. | Needs a coordination service (ZooKeeper/etcd) to hand out ranges; predictable IDs unless randomized/encrypted. |
| **Feed: Push vs. Pull** | Push gives $O(1)$ fast reads; Pull gives $O(1)$ fast writes. | Push explodes on celebrities; Pull is slow if user follows 1,000+ people. |
| **Notifications: Single Queue vs. Per-Channel** | Per-channel isolates slow/failing vendors (SMS). | Slightly more queues/workers to manage. |

---

## 8. Comparison Table
| System | Dominant Bottleneck | Primary Storage | Caching / Queue Role |
| :--- | :--- | :--- | :--- |
| **URL Shortener** | Read QPS (100:1) & key uniqueness | Sharded SQL / NoSQL | Redis for hot URLs |
| **Rate Limiter** | Atomicity & sub-ms latency | In-memory (Redis) | Lua scripts + local block cache |
| **Notification System** | Vendor throughput & reliability | Postgres (prefs/logs) | Kafka/SQS per channel + DLQ |
| **News Feed** | Fan-out write amplification (celebrities) | Sharded DB + Object Store (media) | Redis precomputed timelines + Kafka |

---

## 9. Real-World Usage
- **Twitter/X & Instagram:** Both famously use **Hybrid Fan-Out**, precomputing Redis timelines for normal accounts and merging celebrity/high-follower accounts at read time.
- **Bitly / TinyURL:** Use distributed key generation + multi-region edge caching so redirects resolve in <20 ms globally.
- **Production Notification Platforms:** Use separate Kafka topics for transactional OTPs (high priority, <2s SLA) vs. marketing blasts (low priority, rate-limited).

---

## 10. Common Misconceptions
1. **"For URL shortener, just take `MD5(url)[:7]` and you're done."**
   - *Reality:* Truncating MD5 to 7 hex chars gives only $16^7 \approx 268\text{M}$ values (high collision rate!) and forces a DB read-before-write loop. Use an auto-incrementing/range ID encoded in **Base62** ($62^7 \approx 3.5\text{T}$).
2. **"Notification systems should retry failed SMS forever."**
   - *Reality:* Users hate receiving an OTP 3 hours late—set a **TTL** on time-sensitive notifications and drop/DLQ expired ones.
3. **"In a news feed, you must store full post text/images inside every follower's Redis timeline."**
   - *Reality:* Store only `(post_id, author_id, timestamp)` (~24 bytes) in the timeline cache, and hydrate post content from a shared post cache!

---

## 11. Quick Revision
- **URL Shortener:** Base62 KGS ranges (zero collisions), Redis for 100:1 reads, `302` for analytics vs `301` for caching.
- **Rate Limiter:** Gateway + Redis + atomic Lua Token Bucket / Sliding Window Counter, fail-open fallback.
- **Notification System:** Priority + per-channel queues, idempotency dedup, rate limiting, DLQ.
- **News Feed:** **Hybrid Fan-Out** (push for normal users, pull/merge for celebrities), store `post_id`s in Redis timelines, hydrate post objects separately.
- **1-Minute Spoken Interview Answer:** "Most classic system design problems combine the same core building blocks: a URL shortener uses Base62 range-allocated IDs and heavy Redis caching for 100:1 reads; a distributed rate limiter uses API Gateway middleware with atomic Redis Lua scripts; a notification system decouples callers using per-channel Kafka/SQS queues, idempotency keys, and DLQs; and a social news feed uses hybrid fan-out—pushing post IDs to Redis timelines for normal users while pulling and merging celebrity posts at read time."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] In a URL shortener, when should you return HTTP 301 vs. HTTP 302?</summary>

- **Concise Answer (2–5 sentences):** `301 Moved Permanently` tells browsers and CDNs to cache the redirect indefinitely, reducing load on your servers. `302 Found` (Temporary) tells browsers to hit your URL shortener every time, which is required if you need accurate click analytics, A/B routing, or the ability to update/expire the destination URL.
- **Go Deeper:** Even with `302`, your Redis cache still absorbs 95%+ of the database load—so most commercial shorteners (like Bitly) use `302` (or `301` with `Cache-Control: max-age=60`) to preserve analytics.
- **Likely Follow-Up:** *How do you handle click analytics without slowing down redirects?* Answer: Redirect immediately and fire an async event to Kafka/Kinesis for batch aggregation.
- **Common Trap:** Using `301` when the prompt explicitly asks for "real-time click tracking."
</details>

<details>
<summary>2. [Basic] How do you avoid short-code collisions in a URL shortener without locking a single database counter?</summary>

- **Concise Answer (2–5 sentences):** Use a **Key Generation Service (KGS)** or ZooKeeper/etcd to assign non-overlapping numeric ranges (e.g., Server 1 gets `1,000,000–1,999,999`, Server 2 gets `2,000,000–2,999,999`) to each app server in memory, and encode each ID into Base62. Every server generates unique codes locally at millions/sec with zero database coordination per request.
- **Go Deeper:** If sequential URLs are a security/scraping concern, either shuffle the range order, XOR with a secret permutation, or use a 64-bit Snowflake ID + random salt bits.
- **Likely Follow-Up:** *What happens if an app server crashes and loses half its in-memory range?* Answer: Those unused IDs are simply skipped—with 3.5 trillion 7-char Base62 codes, losing 500K IDs on a rare crash is negligible.
- **Common Trap:** Using `AUTO_INCREMENT` on a single SQL DB (write bottleneck) or `MD5(url)[:7]` (collision checks on every write).
</details>

<details>
<summary>3. [Intermediate] How do you prevent duplicate notifications in a distributed notification system?</summary>

- **Concise Answer (2–5 sentences):** Require callers to pass an `idempotency_key` (or `event_id`) with each notification request, and store processed keys in Redis/DB with a TTL before dispatching to external vendors (Twilio/FCM/SES). Because message queues use at-least-once delivery, workers also check the deduplication store before calling the third-party provider.
- **Go Deeper:** For user experience, also enforce **frequency capping** (e.g., max 3 marketing pushes/day) in Redis so multiple valid events don't spam a user.
- **Likely Follow-Up:** *How do you separate urgent OTPs from bulk marketing emails?* Answer: Use separate priority queues/topics so a 10M-email marketing campaign never delays a 5-second login OTP.
- **Common Trap:** Relying on the message queue alone to prevent duplicates when vendor API timeouts cause worker retries.
</details>

<details>
<summary>4. [Intermediate] Why does a social news feed use Hybrid Fan-Out instead of pure Push or pure Pull?</summary>

- **Concise Answer (2–5 sentences):** Pure Push (fan-out on write) makes reads instant ($O(1)$), but a single post by a celebrity with 20M followers triggers 20M writes and clogs the system. Pure Pull (fan-out on read) makes writes instant, but reading a feed requires querying hundreds of followed users' tables and merging. Hybrid Fan-Out pushes for normal users and pulls/merges for celebrities, getting the best of both worlds.
- **Go Deeper:** You can also skip pushing to **inactive users** (e.g., haven't logged in for 30 days) to cut Redis memory and write amplification dramatically, falling back to pull if they ever return.
- **Likely Follow-Up:** *What data goes into each user's Redis timeline?* Answer: Only `(post_id, author_id, timestamp)`—post text, media URLs, and like counts are hydrated separately so edits/deletes reflect everywhere cleanly.
- **Common Trap:** Storing full post JSON blobs inside millions of followers' timelines (wasting TB of RAM and making post edits/deletes a nightmare).
</details>

<details>
<summary>5. [Intermediate] In the News Feed design, how do you handle "unfollowing" or "deleting" a post?</summary>

- **Concise Answer (2–5 sentences):** When a post is deleted, delete it from the primary Post DB/cache; when readers hydrate `post_id`s from their timeline, missing posts are simply skipped (lazy cleanup), or an async job removes it from Redis. On unfollow, either filter out the unfollowed author during hydration or run a background job to trim their posts from the user's timeline cache.
- **Go Deeper:** Lazy filtering at read time keeps unfollows instant without scanning thousands of Redis ZSET entries synchronously.
- **Likely Follow-Up:** *How do you rank feeds algorithmically instead of strictly chronological?* Answer: Fetch the top ~200–500 candidate `post_id`s (from push + celebrity pull), pass them through an ML ranking service, and return the top 20.
- **Common Trap:** Trying to synchronously scan 10 million followers' Redis lists when a celebrity deletes a post.
</details>

<details>
<summary>6. [Intermediate] How would you design the analytics pipeline for a URL shortener or notification system?</summary>

- **Concise Answer (2–5 sentences):** Never write analytics synchronously to the main OLTP database on every click or delivery. Instead, emit lightweight click/delivery events to Kafka, then use stream processors (Flink/Spark) or batch jobs to aggregate counts into a time-series or OLAP store (ClickHouse, Druid, or BigQuery) for dashboards.
- **Go Deeper:** For real-time unique-visitor counts without storing every IP, use probabilistic data structures like **HyperLogLog** in Redis.
- **Likely Follow-Up:** *Why not `UPDATE urls SET clicks = clicks + 1` in Postgres on every redirect?* Answer: A viral link getting 50,000 clicks/sec will cause severe row-lock contention on that single Postgres row!
- **Common Trap:** Updating a single SQL counter row synchronously on hot read paths.
</details>

<details>
<summary>7. [Advanced] How do you handle multi-region deployment for a URL shortener?</summary>

- **Concise Answer (2–5 sentences):** Deploy stateless app servers and Redis caches in multiple regions behind GeoDNS / Anycast so reads (redirects) are served locally in <20 ms. For writes, either use a multi-region DB (DynamoDB Global Tables / CockroachDB) or assign disjoint KGS ID prefixes per region (e.g., US=`01...`, EU=`02...`) so regions generate globally unique short codes independently without cross-ocean coordination.
- **Go Deeper:** Disjoint regional prefixes mean even if the transatlantic fiber cuts, US and EU can both keep creating new short URLs with zero collision risk, and replicate metadata asynchronously.
- **Likely Follow-Up:** *What consistency model does a URL shortener need?* Answer: Eventual consistency (a newly created link taking 1–2 seconds to replicate to another continent is fine; reads within the creator's region are immediate).
- **Common Trap:** Requiring synchronous global consensus across 3 continents before returning a shortened URL.
</details>

<details>
<summary>8. [Advanced] In a Notification System, how do you guarantee delivery order or handle user timezones ("Quiet Hours")?</summary>

- **Concise Answer (2–5 sentences):** Before enqueueing or dispatching, a Preference/Scheduler service checks the user's timezone and quiet hours (e.g., 10 PM–8 AM local time). Non-urgent notifications falling in quiet hours are persisted to a **delayed/scheduled queue** (e.g., Redis ZSET keyed by `deliver_at` timestamp or a DB-backed scheduler) and released at 8:00 AM local time, while urgent security OTPs bypass quiet hours.
- **Go Deeper:** Partitioning scheduled buckets by minute (`scheduled:2026-12-13T08:00`) allows workers to poll and enqueue due notifications smoothly without scanning the entire DB.
- **Likely Follow-Up:** *How do you prevent a spike at 8:00:00 AM sharp across an entire timezone?* Answer: Add random jitter (e.g., 0–15 minutes) to non-urgent morning deliveries.
- **Common Trap:** Keeping sleeping/delayed jobs in memory on worker processes (lost on restart) or holding them in a blocking RabbitMQ/Kafka consumer.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** Outline the architecture for a **Pastebin** service (users paste text up to 10 MB, get a short URL, optional expiration). How does it differ from a URL shortener?
   - **Solution:**
     - Same Base62 KGS + Redis cache + `302`/lookup pattern as URL shortener.
     - **Key difference:** Pastes can be up to 10 MB! Do **not** store 10 MB blobs in SQL/Redis—store paste text in **Object Storage (S3)** + **CDN**, and keep only metadata (`short_code`, `s3_key`, `expires_at`) in the DB.

2. **Problem:** You are designing a **Live Sports Scoreboard** pushed to 5 million concurrent mobile viewers. What protocol and fan-out pattern do you use?
   - **Solution:**
     - Use **WebSockets** or **SSE (Server-Sent Events)** terminated at a fleet of stateful Gateway servers.
     - Score updates publish to a **Pub/Sub** topic (`match:123`), which broadcasts to only the Gateway servers holding subscribers for `match:123` (hierarchical pub/sub fan-out), or use CDN-cached short-polling (every 2–5s) if slight delay is acceptable.

---

## 14. Further Reading
- [System Design Interview — An Insider's Guide (Alex Xu) — Overview](https://bytebytego.com/)
- [High Scalability — Real-World Architectures](http://highscalability.com/)
- [Designing Data-Intensive Applications — Martin Kleppmann](https://dataintensive.net/)

---
**Navigation:** [Previous: Reliability & Observability](./09-reliability-and-observability.md) | [Module Index](./README.md) | Next: —
