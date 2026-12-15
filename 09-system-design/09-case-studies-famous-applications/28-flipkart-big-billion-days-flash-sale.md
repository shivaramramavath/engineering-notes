# Flipkart Big Billion Days: Flash Sales & Inventory Contention (Real-World Case Study)

> Designing a high-concurrency e-commerce flash-sale engine that handles millions of simultaneous "Buy Now" clicks on a single SKU without overselling or locking up relational databases.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Project Patterns](../../06-project-patterns/README.md), [Ticketmaster Waiting Rooms](./26-ticketmaster-bookmyshow-irctc-waiting-rooms.md) |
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

### Functional Requirements
- **Flash-Sale Catalog & Countdown:** Serve static/semi-static product pages to millions of waiting shoppers ahead of midnight (`00:00`).
- **Atomic Inventory Reservation:** Allow users to reserve 1 unit of a limited-stock SKU (e.g., 100,000 smartphones) for a 10-minute checkout window with zero overselling.
- **Order & Payment Saga:** Orchestrate reservation -> payment -> order confirmation -> warehouse fulfillment asynchronously, releasing unpaid reservations back to stock.
- **Anti-Bot & Fairness:** Limit 1 unit per user/account/address and block automated checkout scripts.

### Non-Functional Requirements
- **Zero Overselling:** Never confirm more orders than physical inventory (`sold <= stock`).
- **Extreme Hot-Key Throughput:** Sustain `1M+` concurrent clicks on a single `sku_id` within 2 seconds.
- **Graceful Degradation:** Keep browse, search, and non-flash-sale checkout healthy even if a single flash-sale SKU sells out in 3 seconds.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** Figures below are **illustrative** for a Big Billion Days midnight smartphone flash sale.

| Metric | Assumption / Formula | Result |
| :--- | :--- | :--- |
| **BBD Concurrent Users** | Midnight flash-sale peak | `2,000,000` users |
| **Flash-Sale SKU Stock** | Limited-edition smartphone drop | `100,000` units |
| **Buy-Now Spike RPS** | `2M` clicks in 2 seconds -> `2M / 2s` | `1,000,000 RPS` |
| **Hot-Key Redis Sharding** | Split `100,000` stock across `100` Redis buckets (`1,000` units/bucket) | `10,000 RPS / bucket` |
| **Order Creation Write Rate** | `100,000` reservations created in `10s` -> Kafka | `10,000 writes/s` |
| **Product Page Bandwidth** | `2M` users * `50 KB` compressed JSON/HTML (CDN) | `100 GB` (`400 Gbps` over 2s, 99.9% CDN) |

---

## 3. API Design

```http
# 1. Product Page & Flash Status (CDN Edge Cached, 1s micro-TTL)
GET /v1/products/{sku_id}/flash-status
Response 200: { "sku_id": "phone_x", "status": "LIVE", "in_stock": true }

# 2. Reserve Flash-Sale Item (Atomic Gate)
POST /v1/flash-sales/{sale_id}/reserve
Headers: Authorization: Bearer <jwt>, Idempotency-Key: <uuid_v7>, X-Bot-Proof: <token>
Body: { "sku_id": "phone_x", "qty": 1 }
Response 201: { "reservation_id": "res_8821", "expires_at": "2026-12-15T00:10:00Z" }
Response 410 Gone: { "error": "SOLD_OUT" }

# 3. Checkout & Payment Confirmation
POST /v1/orders
Headers: Idempotency-Key: <uuid_v7>
Body: { "reservation_id": "res_8821", "payment_method": "UPI" }
Response 202: { "order_id": "ord_5512", "status": "PAYMENT_PENDING" }
```

---

## 4. Data Model & Storage Choices

| Data | Storage Engine | Schema / Key Design | Rationale |
| :--- | :--- | :--- | :--- |
| **Flash-Sale Stock Counter** | Redis Cluster (Hot-Key Sharded) | `inv:{sku_id}:{bucket_0..99}` (integer) + `SET user_bought:{sale_id}:{user_id}` | Single-threaded Lua scripts guarantee atomic decrement in `< 0.5 ms`; 100 buckets eliminate single-shard CPU bottleneck. |
| **Reservation TTL** | Redis Sorted Set / Key TTL | `ZSET exp:{sale_id}` (`score = expires_at_ts`, `member = res_id:bucket`) | Enables deterministic reclamation of unpaid reservations back into the exact Redis bucket. |
| **Product Catalog & Search** | Elasticsearch + Cassandra | Denormalized SKU documents | High read throughput for browse/search without touching transactional DB. |
| **Order & Payment Ledger** | Sharded MySQL / PostgreSQL | `orders(order_id, user_id, sku_id, status, idempotency_key)` | ACID durability for financial records and final order state. |
| **Async Event Bus** | Apache Kafka | Topics: `order.created`, `payment.settled`, `reservation.expired` | Decouples bursty checkout from invoicing, notifications, and warehouse WMS. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    U[2M Shoppers at 00:00] --> CDN[CDN & Bot WAF]
    CDN -->|Static Catalog| U
    CDN -->|POST /reserve| GW[API Gateway]
    GW --> FS[Flash Sale Gate Service]
    FS -->|Lua Atomic Decrement| RSH[Sharded Redis: 100 Buckets]
    FS -->|Reservation Created| K[Kafka Event Bus]
    K --> ORD[Order Saga Worker]
    ORD --> DB[(Sharded MySQL / PG)]
    ORD --> PAY[UPI / Card PSP]
    PAY -->|Timeout / Fail| EXP[Reclamation Worker]
    EXP -->|INCRBY Bucket| RSH
```

**Legend:**
- **Sharded Redis (100 Buckets):** Splits `1M RPS` on a single `sku_id` into `10K RPS` per bucket across 100 Redis shards.
- **Kafka Event Bus:** Smooths `10K/s` confirmed reservations into steady downstream DB writes and payment calls.
- **Reclamation Worker:** Returns expired/unpaid reservations to Redis so stock is never leaked.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Hot-Key Sharding + Atomic Lua Script in Redis
A single Redis shard maxes out around `80K–120K` ops/sec. Sending `1,000,000 RPS` to a single key `inv:phone_x` melts that shard.
- **Bucket Splitting:** Divide `100,000` units into `100` keys (`inv:phone_x:0` .. `inv:phone_x:99`), each initialized to `1,000`, distributed across Redis Cluster hash slots.
- **Routing:** Hash `user_id % 100` to pick a primary bucket.
- **Atomic Lua Script:**
  1. Check `SISMEMBER bought:{sale_id} {user_id}` -> if `1`, return `ALREADY_BOUGHT`.
  2. `stock = tonumber(redis.call('GET', bucket_key))`.
  3. If `stock > 0`: `DECR bucket_key`, `SADD bought:{sale_id} {user_id}`, `ZADD exp:{sale_id} {now+600} {res_id}:{bucket}`, return `OK`.
  4. If `stock == 0`: return `BUCKET_EMPTY` (app tries 1–2 neighbor buckets before returning `SOLD_OUT` if global sold-out flag is set).

### 6.2 Handling Sold-Out Without Hammering Redis
Once total remaining stock hits `0`, `99.9%` of the remaining 1.9M users are still clicking "Buy Now".
- **Local In-Memory Circuit Breaker:** Each Flash Sale Gate pod caches a `sold_out:{sku_id}` boolean in local RAM for `1–2s` once all probed buckets report `0`. Requests are rejected immediately at the pod/API Gateway with `410 Gone` without touching Redis.

### 6.3 Saga Pattern for Order & Payment
1. **Reserve:** Redis decrements stock -> emits `ReservationCreated` to Kafka.
2. **Create Order:** Order Service writes `PENDING_PAYMENT` row in MySQL (idempotent on `reservation_id`).
3. **Pay:** User completes UPI/card payment within 10 min. Payment webhook transitions order to `CONFIRMED` and removes `res_id` from Redis `exp` ZSET.
4. **Compensate:** If 10 min elapse without payment, Reclamation Worker marks order `EXPIRED`, removes `user_id` from `bought`, and `INCR`s the Redis bucket so another shopper can buy it.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (20K concurrent)** | Single PostgreSQL `UPDATE ... WHERE stock > 0`, basic Redis cache. |
| **10x (200K concurrent)** | Move flash-sale counter to single Redis Lua script; async order creation via Kafka. |
| **100x (2M+ concurrent)** | 100-way hot-key sharding in Redis Cluster, local `SOLD_OUT` short-circuiting, CDN edge bot filtering, K8s HPA + pre-warmed pods, continuous chaos testing (LitmusChaos). |
| **Multi-Region** | Static catalog served from multi-region CDNs; flash-sale inventory buckets pinned to a single primary region (or partitioned strictly by regional warehouse, e.g., North vs. South India) to avoid cross-region atomic lock latency. |

---

## 8. Bottlenecks & Hot Spots

1. **Single `bought:{sale_id}` Set Key:** Checking `SISMEMBER` on one global key for `1M RPS` creates a new hot key! **Mitigation:** Shard the `bought` set by `user_id % 100` (`bought:{sale_id}:{bucket}`) alongside the inventory bucket, or use a local Bloom filter + MySQL unique constraint `(sale_id, user_id)` as the final check.
2. **UPI / Payment Gateway Throttling:** External bank/UPI switches degrade under `10K+ TPS` bursts. **Mitigation:** Stagger reservation-to-checkout redirects and support "Pay Later / COD" fallback modes if UPI success rate drops below `85%`.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x / 100x Midnight Spike:** CDN absorbs `99%` of catalog reads; Redis 100-bucket sharding + local `SOLD_OUT` circuit breaker absorbs `1M+` Buy-Now RPS.
- **Retry Storms:** Clients auto-retrying `5xx` or `409` responses amplify load 5x. Enforce exponential backoff + jitter in mobile SDKs and return `429` with `Retry-After` at API Gateway.
- **Graceful Degradation:**
  1. Disable personalized "Recommended for you" widgets on flash-sale pages.
  2. Disable real-time "X users viewing this right now" counters.
  3. Temporarily pause order-history search indexing during the 15-minute peak window.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Mitigation |
| :--- | :--- | :--- | :--- |
| **Redis Bucket Shard Crash** | 1% of stock (`1,000` units) temporarily unavailable | Redis Cluster healthcheck | Sentinel/Cluster failover (`< 5s`); reconcile Redis count against MySQL `COUNT(orders)` post-sale. |
| **Kafka Broker Lag** | Delayed order confirmation emails/SMS | Consumer lag > 10K msgs | Scale KEDA consumers; user still sees `ORDER_RECEIVED` immediately from reservation ID. |
| **Payment PSP Outage** | Orders stuck in `PENDING_PAYMENT` | PSP timeout > 5s | Extend reservation TTL from 10m to 20m or offer instant switch to alternate PSP / COD. |
| **Botnet Attack (10M RPS)** | Legitimate users blocked | WAF anomaly score spike | Tighten Turnstile/CAPTCHA + device attestation at CDN edge before `/reserve`. |

---

## 11. Consistency & Correctness Choices

- **Catalog & "In Stock" Badge:** *Eventual Consistency (1–2s).*
- **Inventory Decrement & 1-per-User Rule:** *Strong Atomicity* via single-threaded Redis Lua scripts + MySQL `UNIQUE(sale_id, user_id)` backstop.
- **Order & Financial State:** *ACID + Saga Compensating Transactions* in sharded MySQL/PostgreSQL.

---

## 12. Security & Abuse Prevention

- **Bot Mitigation:** WAF behavioral analysis, device fingerprinting, and pre-sale CAPTCHA challenges.
- **Idempotency & Replay Protection:** Mandatory `Idempotency-Key` on `/reserve` and `/orders` prevents double-charging or double-reserving on flaky mobile networks.
- **Address/Device Velocity Limits:** Flag accounts sharing the same shipping address or device ID buying multiple units.

---

## 13. Observability & SLOs

- **SLOs:** `0` oversold units; `/reserve` `p99 < 100 ms`; checkout availability `99.95%`.
- **Dashboards:** Per-bucket Redis latency, Kafka consumer lag, reservation-to-payment conversion rate, UPI PSP success rate.

---

## 14. Cost & Efficiency

- **Pre-Warmed + Spot Compute:** Pre-scale Kubernetes pods 30 min before midnight BBD launch, then scale down after the 30-minute spike.
- **Static Edge Offload:** Serving product pages from CDN costs pennies compared to rendering dynamic catalog pages in origin microservices.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Inventory Lock** | Sharded Redis Lua + Async DB Saga | Direct SQL `UPDATE ... WHERE stock > 0` | Redis scales 100x higher (`1M RPS`), but requires careful reclamation and DB reconciliation if a Redis primary fails without AOF sync. |
| **Bucket Routing** | `user_id % 100` + neighbor fallback | Random bucket | `user_id % 100` keeps `bought` check co-located with inventory bucket; random requires separate global user-check shard. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What if Bucket 42 runs out of stock while Bucket 43 still has 500 units?</summary>

**Answer:** When Bucket 42 returns `0`, the Flash Sale Gate probes up to 2–3 fallback buckets (e.g., `(bucket + 1) % 100`, `(bucket + 7) % 100`) before declaring `SOLD_OUT`. A background balancer can also redistribute remaining units from high-stock buckets into depleted ones every few seconds if needed.

</details>

<details>
<summary>2. What if a Redis primary crashes right after decrementing stock, before the Kafka event is published?</summary>

**Answer:** That unit is temporarily "leaked" (decremented in Redis, no order created). To prevent permanent inventory loss, run a periodic **reconciliation job** comparing `initial_stock - current_redis_stock` against `active_reservations + confirmed_orders` in MySQL, and replenish any leaked difference. Even better: use a **transactional outbox** or wait for Redis `WAIT` replication before returning `201`.

</details>

<details>
<summary>3. Why not use a Virtual Waiting Room like Ticketmaster?</summary>

**Answer:** E-commerce flash sales *can* use a waiting room, and Flipkart-style architectures often combine lightweight queuing with direct Redis atomic gates. However, for a 3-second smartphone drop, users expect instant "Buy Now -> Sold Out / Reserved" feedback rather than waiting 45 minutes in a queue only to find out the item sold out at second 3.

</details>

<details>
<summary>4. How do you prevent a user from reserving 10 units by sending 10 parallel requests with different Idempotency-Keys?</summary>

**Answer:** The Lua script atomically checks `SISMEMBER bought:{sale_id}:{bucket} {user_id}` *inside* the same atomic execution as `DECR`. Because `user_id` is deterministic and routed to the same primary bucket, 9 of the 10 parallel requests immediately fail with `ALREADY_BOUGHT`.

</details>

<details>
<summary>5. How do you test this without breaking production?</summary>

**Answer:** Flipkart documented using **LitmusChaos** (CNCF) year-round to inject node crashes, Redis latency, and network partitions in staging/canary environments, paired with synthetic load tests simulating BBD traffic patterns.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Put `stock` in MySQL, use `SELECT FOR UPDATE`, and add a Redis cache for the product page." (MySQL row lock on a single `sku_id` serializes `1M RPS` into a single thread and crashes immediately.)
- **Strong Answer:** Splits reads (CDN) from writes (100-way **hot-key sharded Redis** with atomic Lua decrement + local `SOLD_OUT` short-circuit), uses **Kafka + Saga** for async order/payment processing, handles **unpaid reservation reclamation**, and explains **Redis-to-MySQL reconciliation**.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - Flipkart runs cloud-native Kubernetes microservices with aggressive HPA scaling (`6x–7x`), Apache Kafka as the async event backbone, polyglot persistence (Redis, Cassandra, Elasticsearch, sharded SQL), and year-round chaos engineering using **LitmusChaos** (CNCF / Flipkart Tech Blog case studies, 2020–2024, https://www.cncf.io/case-studies/flipkart/).
- **INFERRED:**
  - Specific bucket counts (`100` shards) and exact Lua script structures for flash-sale inventory are standard high-scale patterns inferred from public architectural talks rather than verbatim Flipkart source code.
- **OUR DESIGN:**
  - The `2M` concurrent / `1M RPS` worked math, `100`-bucket sharded Redis Lua + ZSET expiration reclamation, and local `SOLD_OUT` circuit breaker are our first-principles design.

---

## 19. Sources & Further Reading
- CNCF Case Study — Flipkart & LitmusChaos: https://www.cncf.io/case-studies/flipkart/
- Microservices Saga Pattern: https://microservices.io/patterns/data/saga.html

---

**Navigation:** [Prev: Hotstar Live Cricket](./27-hotstar-live-cricket-millions-concurrent.md) | [Module Index](./README.md) | [Next: TikTok Short Video Feed & Ranking](./29-tiktok-short-video-feed-and-ranking.md)
