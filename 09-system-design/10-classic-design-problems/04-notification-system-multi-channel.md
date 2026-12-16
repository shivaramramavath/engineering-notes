# Multi-Channel Notification System (Classic System Design Problem)

> Design a multi-channel notification platform delivering `500M` notifications/day (`28.9K QPS` peak) across Push (APNs/FCM), Email, and SMS with priority-isolated queues, vendor rate-limit protection, idempotent deduplication, and graceful shedding during flash-sale bursts.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [Message Queues & Kafka](../03-messaging-and-streaming/README.md), [Rate Limiting & Circuit Breakers](../06-scalability-and-patterns/README.md), [Idempotency & Retries](../../06-project-patterns/README.md) |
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
1. **Multi-Channel Delivery:** Support Mobile Push (APNs for iOS, FCM for Android), Email (SES/SendGrid), and SMS (Twilio/Vonage).
2. **Priority Tiers:**
   - **Critical (P0):** OTP/2FA, fraud alerts, payment receipts (`p99 <= 2s`).
   - **Transactional (P1):** Order updates, @mentions, calendar reminders (`p99 <= 10s`).
   - **Promotional / Bulk (P2):** Marketing campaigns, digests (`<= minutes`).
3. **User Preferences & Quiet Hours:** Opt-in/opt-out per channel/category, timezone-aware Do-Not-Disturb (DND), and frequency caps (e.g., max 3 promos/day).
4. **Templates & Localization:** Parameterized templates rendered per user locale.
5. **Delivery Tracking & Analytics:** Track `queued`, `sent`, `delivered`, `bounced`, `opened`.

### Non-Functional Requirements
- **High Availability:** `99.99%` for P0/P1 ingestion; P0 must never be blocked by P2 bulk campaigns.
- **At-Least-Once Delivery with Idempotent Dedup:** Prevent duplicate notifications on producer retries.
- **Vendor Isolation:** Third-party provider outages or rate limits (`429`) must not cascade back into the API tier.

### Key Clarifying Questions to Ask
- *Are we building the actual push transport (persistent TCP to phones) or integrating with APNs/FCM/Twilio/SES?* Integrating with APNs/FCM/SMS/Email vendors (building our own mobile push transport is out of scope unless targeting regions without FCM).
- *What happens if a user has multiple devices?* Fan out to all active device tokens for that `user_id` unless targeted to a specific `device_id`.

---

## 2. Capacity Estimation (Worked Math)

Assumptions: `100M DAU`, average `5 notifications/user/day` = `500M notifications/day` (`70%` Push = `350M`, `20%` Email = `100M`, `10%` SMS = `50M`). Peak factor = `5x` average (flash sales, breaking news). Payload + metadata = `500 B` stored, `1 KB` on wire.

| Metric | Formula | Value |
| :--- | :--- | :--- |
| **Average Ingestion QPS** | `500M / 86,400 s` | **`5,787 QPS`** (`~5.8K/s`) |
| **Peak Ingestion QPS (5x)** | `5,787 * 5` | **`28,935 QPS`** (`~29K/s`) |
| **10x / 100x Spike QPS** | `28,935 * 10` / `* 100` | **`289,352 QPS`** / **`2.89M QPS`** |
| **Daily Log Storage** | `500M * 500 B` | **`250 GB/day`** |
| **1-Year Retention Storage** | `250 GB * 365` | **`91.25 TB/year`** (30d hot, 335d S3 Parquet) |
| **Dedup Cache RAM (24h)** | `500M keys * 64 B` | **`32 GB`** (Redis cluster, 24h TTL) |
| **Peak Ingestion Bandwidth** | `28,935 * 1 KB * 8 bits` | **`237 Mbps`** (excluding bulk media attachments) |

---

## 3. API Design

| Endpoint | Method | Purpose |
| :--- | :--- | :--- |
| `/v1/notifications/send` | `POST` | Single-user transactional/P0 send; requires `Idempotency-Key` header |
| `/v1/notifications/batch` | `POST` | Bulk/campaign trigger (`campaign_id`, `segment_id`, `template_id`) |
| `/v1/users/{id}/preferences` | `PUT` | Update channel opt-ins, quiet hours, timezone |
| `/v1/devices/register` | `POST` | Upsert APNs/FCM device token for `user_id` |
| `/v1/webhooks/{vendor}` | `POST` | Receive async delivery/bounce receipts from SES/Twilio |

---

## 4. Data Model & Storage Choices

- **User Preferences & Device Tokens (PostgreSQL 18 + Redis Cache):**
  - `user_preferences(user_id PK, email_enabled, push_enabled, sms_enabled, quiet_start, quiet_end, timezone)`
  - `device_tokens(token_id PK, user_id INDEX, platform, push_token, last_seen_at, is_valid)`
  - Cached in Redis (`user_prefs:{user_id}`) with `95%+` hit ratio; invalidated on write.
- **Templates (PostgreSQL + Local In-Memory LRU):** Small dataset (`< 10K` templates); cached in worker RAM with 60s TTL.
- **Notification Delivery Log (Cassandra / ScyllaDB + S3):**
  - `notification_logs(user_id, created_at, notification_id, channel, status, vendor_msg_id)` partitioned by `(user_id, month)` for fast user-history lookups and high write throughput (`30K–300K writes/sec`), tiered to S3 after 30 days.
- **Idempotency & Frequency Caps (Redis 8):**
  - `dedup:{idempotency_key}` (`SET NX EX 86400`), `freq:{user_id}:{date}` (`INCR` + `EXPIRE`).

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Prod["Producers (Auth, Orders, Mktg)"] --> GW["Notification API Gateway"]
    GW --> Dedup["Redis (Dedup + Prefs Cache)"]
    GW --> Valid["Validator & Router"]
    Valid -->|"P0 Critical"| KP0["Kafka: notif-p0"]
    Valid -->|"P1 Transactional"| KP1["Kafka: notif-p1"]
    Valid -->|"P2 Bulk/Promo"| KP2["Kafka: notif-p2"]
    KP0 & KP1 & KP2 --> W["Channel Workers (Push/Email/SMS)"]
    W --> RL["Vendor Rate Limiter + Circuit Breaker"]
    RL --> APNs["APNs / FCM"]
    RL --> SES["Email (SES / SendGrid)"]
    RL --> SMS["SMS (Twilio / Vonage)"]
    W --> DLQ["Retry / Dead-Letter Queue"]
    W --> Log[("ScyllaDB Delivery Log")]
```

**Legend:** Producers submit requests with an `Idempotency-Key`. The Notification API Gateway checks Redis for duplicates and user preferences, then routes messages into **priority-isolated Kafka topics** (`notif-p0`, `notif-p1`, `notif-p2`). Dedicated channel workers render templates, enforce per-vendor token-bucket rate limits, and call external providers behind circuit breakers.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Priority Isolation (Preventing Bulk Campaigns from Starving OTPs)
If P0 (2FA codes) and P2 (10M-user marketing blast) share a single queue, a marketing campaign creates a multi-minute queue backlog that breaks P0 SLAs.
- **Solution:** Separate **Kafka topics** (`notif-p0`, `notif-p1`, `notif-p2`), separate **worker consumer groups** (so P2 CPU/network saturation never starves P0 workers), and separate **vendor connection pools** (reserve 20% of vendor rate-limit quota exclusively for P0).

### 6.2 Exactly-Once Illusion (Idempotency & Deduplication)
Network timeouts between the producer and API Gateway, or worker crashes after calling Twilio but before committing the Kafka offset, cause duplicate sends.
- **Two-Layer Dedup:**
  1. **Ingestion Dedup:** Producer supplies `Idempotency-Key` (e.g., `order_123_shipped`). Gateway executes `SET dedup:{key} 1 NX EX 86400` in Redis. Duplicate requests return `200 OK` without re-enqueuing.
  2. **Worker Dedup:** Before calling an external vendor, worker checks/sets `sent:{notification_id}:{channel}` in Redis (or passes the `Idempotency-Key` to vendors that support it, like Twilio/Stripe).

### 6.3 Vendor Rate Limiting, Retries & Multi-Vendor Failover
APNs/FCM/Twilio enforce strict per-second or per-connection limits and return `429 Too Many Requests` or `503`.
- **Distributed Token Bucket:** Workers acquire tokens from a Redis-backed rate limiter keyed by `(vendor, priority)` before dispatching.
- **Tiered Delay Queues:** On transient `429`/`5xx`, don't block the worker thread with `sleep()`. Publish to delay topics (`retry-10s`, `retry-1m`, `retry-10m` with exponential backoff + jitter), then to a **Dead-Letter Queue (DLQ)** after 5 attempts.
- **Multi-Vendor Routing:** Maintain primary + secondary providers (e.g., SES + SendGrid for Email; Twilio + Vonage for SMS). If primary error rate exceeds 5% or `p99 > 3s`, the circuit breaker shifts traffic to the secondary vendor automatically.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x (`5.8K avg / 29K peak QPS`):** Single-region active-active across 3 AZs, 3-node Redis cluster, 12-partition Kafka topics, stateless worker pods autoscaled via **KEDA** on Kafka consumer lag.
- **10x (`289K peak QPS`):** Partition Kafka topics to 64–128 partitions; batch APNs/FCM calls (FCM supports up to 500 tokens per multicast request); shard Redis dedup by `hash(idempotency_key)`; pre-warm worker pools ahead of scheduled campaigns.
- **100x (`2.89M peak QPS`):** Multi-region active-active ingestion; **edge campaign fan-out** (don't push 100M individual messages through the public API—store the segment query, stream user IDs from a batch Spark/Flink job directly into regional Kafka `notif-p2` topics); shed P2 traffic at the gateway during extreme bursts.
- **Multi-Region:** Active-active stateless API gateways in `us-east`, `eu-west`, `ap-south`. User preferences replicated globally (async CRDT/multi-region Dynamo/Spanner); dedup keys are regional (producers route retries to the same region via sticky DNS/Anycast, or replicate P0 dedup keys).

---

## 8. Bottlenecks & Hot Spots

1. **External Vendor Throughput Caps:** SMS carriers often cap throughput at `100–1,000 msg/sec` per short code. *Mitigation:* Pool multiple short codes/sender IDs and shed P2 SMS early.
2. **Database Hot Key on User Preferences:** A viral group chat or system alert sending 10,000 notifications to one user hammers a single DB row. *Mitigation:* Cache `user_prefs:{user_id}` in Redis + local worker in-memory cache (`5s` TTL).
3. **Invalid Device Tokens:** Sending to uninstalled app tokens wastes APNs/FCM quota and triggers throttling. *Mitigation:* Immediately mark tokens invalid on `Unregistered` / `410 Gone` vendor responses.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

| Scenario | Impact at 10x / 100x | Mitigation & Graceful Degradation |
| :--- | :--- | :--- |
| **Flash-Sale / Breaking-News Push (100M users in 60s)** | `1.67M QPS` burst overwhelms DB and Push workers | **Token-bucket campaign pacing** (drip 100M over 10–15 min unless P0); batch FCM multicast; **KEDA** autoscales P2 workers independently of P0 |
| **Vendor Outage + Retry Storm** | Twilio/SES returns `503`; naive retries amplify load 5x | **Circuit breaker** opens at >10% error rate; fail over to secondary vendor; **exponential backoff + full jitter** on delay queues; never retry `4xx` (`InvalidToken`, `Unsubscribed`) |
| **Thundering Herd on Link Clicks** | 10M users tap push notification simultaneously | Stagger push delivery across 1–5 min cohorts; CDN-cache the landing page and static assets |
| **Extreme 100x Overload** | Queue lag threatens memory/disk | **Priority load shedding:** drop/defer `P2` at API gateway (`429 Retry-After`), queue `P1`, protect `100%` of `P0` |

---

## 10. Failure Scenarios Table

| Failure Mode | Detection | Blast Radius | Automated Recovery |
| :--- | :--- | :--- | :--- |
| **Redis Dedup Cluster Node Down** | Health check / connection timeout | Potential duplicate sends on retries | Redis Sentinel/Cluster failover (`< 5s`); fail-open for P0 (prefer rare duplicate over dropping OTP) |
| **Kafka Broker Partition Leader Loss** | ISR shrink / produce error | Brief produce latency spike | `acks=all`, `min.insync.replicas=2`, RF=3; automatic leader election |
| **Primary SMS Vendor Down** | `5xx` rate > 5% over 30s | SMS delivery stalls | Circuit breaker routes 100% of SMS to secondary vendor (Vonage) |
| **Push Worker OOM / Crash** | K8s pod restart / lag spike | Unacked batch reprocessed | Kafka consumer rebalance; idempotent worker dedup prevents double-send |

---

## 11. Consistency & Correctness Choices

- **Delivery Guarantee:** **At-least-once** end-to-end, approximated to **effectively-once** via 24h Redis idempotency keys. (True distributed exactly-once across external third-party HTTP APIs like APNs/Twilio is impossible due to the Two Generals' Problem.)
- **User Preferences:** **Eventual consistency** (`< 1s` cache invalidation). Acceptable for marketing; for critical opt-outs, check DB or invalidate cache synchronously on `PUT /preferences`.

---

## 12. Security & Abuse Prevention

- **SMS Pumping / Toll Fraud:** Attackers trigger thousands of OTP SMSs to premium-rate numbers they control. *Mitigation:* Per-IP, per-phone-number, and per-country velocity rate limits; CAPTCHA/attestation on OTP endpoints; block high-risk prefixes.
- **PII Protection:** Encrypt phone numbers, emails, and message bodies at rest (KMS) and in transit (TLS 1.3); mask PII in logs (`+1***4567`).
- **Template Injection:** Strictly sanitize user-supplied template variables (HTML-escape emails).

---

## 13. Observability & SLOs

- **SLOs:** P0 end-to-end latency `p99 <= 2s` (`99.99%` availability); P1 `p99 <= 10s`.
- **Key Metrics:** Queue lag per priority (`notif-p0` lag must stay `< 1s`), vendor `429`/`5xx` rate, delivery success rate per channel, invalid-token rate, dedup hit rate.

---

## 14. Cost & Efficiency

- **SMS is 100x–1,000x more expensive than Push/Email:** A single SMS costs `$0.005–$0.05`, whereas Push is free (APNs/FCM) and Email is `~$0.0001`.
- **Smart Channel Routing (Cost Optimization):** Try Push first; fall back to Email or SMS only if Push fails or for P0 OTPs when Push is unacknowledged after 30s.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why We Chose This |
| :--- | :--- | :--- |
| **Separate Kafka topics per priority** | Single topic with priority field | Prevents head-of-line blocking; enables independent KEDA autoscaling per tier |
| **Redis 24h Dedup (fail-open for P0)** | Synchronous SQL `UNIQUE` constraint | Sub-millisecond check at `30K–300K QPS`; SQL unique index becomes a write bottleneck |
| **Delay topics (`retry-10s`, `retry-1m`)** | In-worker `sleep()` or DB polling | Keeps worker threads non-blocking and avoids expensive `SELECT ... WHERE retry_at <= NOW()` scans |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you handle timezone-aware Quiet Hours (DND) without dropping notifications?</summary>

When a P1/P2 notification arrives during the user's local quiet hours (e.g., 10 PM – 8 AM), compute `deliver_at = next_8am_in_user_tz` and route it to a **scheduled/delayed store** (e.g., Redis ZSET / time-partitioned Kafka or RocksDB timer wheel) rather than dropping it. P0 notifications (2FA, fraud alerts) bypass DND.
</details>

<details>
<summary>2. What if a user receives 100 likes in 10 seconds—how do you collapse them into "Alice and 99 others liked your post"?</summary>

Introduce an **Aggregation / Coalescing Window** before dispatching to Push/Email. Key by `(user_id, event_type, target_id)` in Redis with a `30s–2m` sliding/tumbling window. The first event schedules a delayed flush job; subsequent events increment a counter and append top actor names in Redis. When the timer fires, a single coalesced notification is sent.
</details>

<details>
<summary>3. How do you send a breaking-news push to 100M users in under 2 minutes without melting your API Gateway?</summary>

Never fan out 100M HTTP requests through the public API. Instead, upload the segment/topic definition to an internal **Campaign Fan-Out Service** (e.g., Spark/Flink reading from the user/device store) that streams batched device tokens directly into `notif-p2` Kafka partitions, or use **FCM/APNs Topic Subscriptions** (`all_users_en`) where the vendor handles the 100M fan-out natively.
</details>

<details>
<summary>4. How do you prevent a bad template deployment from breaking all notifications?</summary>

Version all templates (`template_id:v42`), validate variable schemas at publish time, and support **instant rollback** in the template registry. Workers maintain a fallback/default text or dead-letter unrenderable payloads rather than crashing the consumer loop.
</details>

<details>
<summary>5. A vendor returns `200 OK` on `/send`, then 5 minutes later sends a bounce webhook. How do you track accurate delivery state?</summary>

Model notification state as an **append-only state machine** (`queued -> sent -> delivered | bounced | failed`) in ScyllaDB. Webhook handlers match the `vendor_msg_id` to update status asynchronously and trigger fallback channels (e.g., Push failed -> send SMS) if configured.
</details>

<details>
<summary>6. Why might you fail-open on Redis dedup for P0, but fail-closed or queue for P2?</summary>

For P0 (OTP/fraud), a missing notification is catastrophic while a rare duplicate is harmless, so if Redis is unreachable, bypass dedup and send. For P2 (marketing), a duplicate blast annoys millions of users and wastes money, so fail-closed/pause P2 until Redis recovers.
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Producers call a REST API, which puts messages in a single RabbitMQ queue, and workers call Twilio/APNs in a `for` loop with `try/catch` retries." (Fails on priority starvation, duplicate sends, vendor rate limits, and 100M-user bursts.)
- **Strong Answer:** Explicitly separates **P0/P1/P2 Kafka topics** and worker pools, uses **Redis `SET NX` idempotency** + worker-level dedup, enforces **per-vendor token buckets + circuit breakers + multi-vendor failover**, uses **non-blocking delay queues with jitter**, and explains **campaign batching / P2 load shedding** under 10x–100x spikes.

---

## 18. Further Reading

- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Distributed Rate Limiter](./01-rate-limiter-distributed.md)
- [Webhook Delivery & Retry System](./27-webhook-delivery-and-retry-system.md)

---

**Navigation:** [Prev: 03 Distributed Key-Value Store](./03-key-value-store-distributed.md) | [Module Index](./README.md) | [Next: 05 News Feed & Timeline](./05-news-feed-and-timeline.md)
