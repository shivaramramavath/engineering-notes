# Amazon & Prime Day: Flash Traffic & Checkout (Real-World Case Study)

> Global e-commerce and flash-sale architecture built on cell-based isolation, shuffle sharding, DynamoDB (146M+ RPS on Prime Day 2024), virtual waiting rooms, and atomic inventory-reservation holds to survive 10x–100x Lightning Deal stampedes.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Module Index](./README.md), [Airbnb & Booking Inventory](./17-airbnb-and-booking-inventory-search.md), [SD Conventions](../SD_CONVENTIONS.md) |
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
- **Product Catalog & Search:** Browse millions of SKUs with real-time price, delivery promise, and stock status.
- **Shopping Cart:** High-availability add/remove/merge across devices (never fail an "Add to Cart").
- **Flash Sales / Lightning Deals:** Limited-quantity deals (e.g., 10,000 units at 50% off) with millions of concurrent buyers.
- **Checkout & Fulfillment:** Reserve inventory, process payment idempotently, and emit fulfillment events without overselling.

### Non-Functional Requirements (`OUR DESIGN`)
- **Availability:** Cart & Browse `99.99%`; Checkout zero oversell on scarce inventory.
- **Latency:** Product detail page `< 150 ms` p95; Checkout submit `< 500 ms` p95.
- **Blast-Radius Isolation:** A hot-key Lightning Deal or noisy tenant/cell must never degrade unrelated checkouts.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** DynamoDB's **146M RPS** peak on Prime Day 2024 is **DOCUMENTED** (AWS Blog, 2024). Retail order and Lightning Deal figures below are **illustrative (`OUR DESIGN`)**, verified in Python.

**Documented Benchmark (`DOCUMENTED`):**
- **Amazon DynamoDB (Prime Day 2024):** Peaked at **146 million requests per second** across Amazon.com, Alexa, and fulfillment systems with single-digit millisecond latency (AWS Blog, 2024).

**Illustrative Retail Math (`OUR DESIGN`):**
- Normal daily orders: `15M / day` -> `174 orders/sec`
- Prime Day 10x sustained order rate: `1,736 orders/sec` (with browse/cart/inventory reads `100x–1000x` higher).
- **Single-SKU Lightning Deal (100x Contention):** `10,000` units available; `1,000,000` users click "Buy Now" within `10 s` = `100,000 QPS` hitting **one single `sku_id` partition key** (`99%` of requests must be rejected cleanly!).

---

## 3. API Design

```http
POST /v1/cart/items
Idempotency-Key: <cart-op-uuid>
{ "sku_id": "B09V3KXJPB", "qty": 1 }
-> 200 OK
```

```http
POST /v1/checkout/deals/{deal_id}/claim
Idempotency-Key: <user-deal-uuid>
Authorization: Bearer <token>
-> 202 Accepted { "hold_id": "h_8821", "expires_at": "2026-07-15T00:10:00Z" }
// OR 429 Too Many Requests { "queue_position": 14200, "retry_after_ms": 2000 }
// OR 410 Gone { "reason": "DEAL_SOLD_OUT" }
```

---

## 4. Data Model & Storage Choices

| Data Domain | Store (`DOCUMENTED` / `OUR DESIGN`) | Why |
| :--- | :--- | :--- |
| **Catalog & Product Pages** | **CloudFront CDN + DynamoDB** (`DOCUMENTED` AWS Prime Day) | Static/semi-static product pages cached at edge; dynamic price/stock hydrated via DynamoDB DAX/Redis. |
| **Shopping Cart** | **DynamoDB** (historically **Dynamo**, DeCandia et al., SOSP 2007) | High write availability (`99.99%`); partition by `user_id`. |
| **Inventory & Reservation Holds** | **Sharded Inventory Ledger (Aurora / DynamoDB Transact / Redis Lua)** (`OUR DESIGN`) | Atomic conditional decrement (`WHERE available_qty >= qty`) prevents overselling. |
| **Order & Payment Saga** | **Aurora / DynamoDB + SQS / Outbox** (`DOCUMENTED` AWS services) | Durable state machine decoupling synchronous checkout from async warehouse/email/analytics. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Buyer["Buyer Client"] -->|Browse| CDN["CloudFront Edge Cache"]
    Buyer -->|Flash Deal Click| Gate["Virtual Waiting Room / Token Bucket"]
    Gate -->|Admitted| CellRouter["Cell Router (Shuffle Sharded)"]
    CellRouter -->|Cart Ops| CartDB["DynamoDB Cart"]
    CellRouter -->|Atomic Reserve| InvDB["Inventory Ledger (Sharded/Partitioned)"]
    CellRouter -->|Charge & Order| OrderDB["Aurora / Order Ledger + Outbox"]
    OrderDB -->|Async Fulfillment| SQS["SQS / EventBridge -> Warehouse"]
```

*Legend: Virtual Waiting Room smooths 100x flash-sale bursts before they reach Inventory Ledger; Cell Router isolates blast radius.*

---

## 6. Deep Dives (Hardest Parts)

### A. From Dynamo (2007) to DynamoDB (146M RPS in 2024) (`DOCUMENTED`)
- **Dynamo (DeCandia et al., SOSP 2007):** Introduced consistent hashing, sloppy quorums (`N, R, W`), hinted handoff, and vector clocks so the **Shopping Cart** stayed writable even during network partitions ("always writable" — merging conflicting cart versions at read time rather than rejecting an Add-to-Cart).
- **Modern DynamoDB:** Managed multi-AZ storage nodes with Paxos-based leader replication for strong consistency when needed, auto-partitioning, and adaptive capacity—handling **146M RPS** on Prime Day 2024.

### B. Solving Single-SKU Hot-Key Contention (`100,000 QPS` on 1 Row) (`OUR DESIGN`)
If 100,000 buyers/sec run `UPDATE inventory SET qty = qty - 1 WHERE sku_id = 'DEAL_1'` on a single DB row, lock contention destroys throughput.
1. **Virtual Waiting Room + Pre-Filter:** Admit at most `~2x` the remaining stock (`20,000` users for `10,000` units) into the checkout funnel using a fast Redis/edge token bucket or queue; everyone else gets a clean "In Queue / Sold Out" response at the edge.
2. **Inventory Bucket Splitting (Sharded Stock):** Split `10,000` units across `100` sub-buckets (`sku_id#00` .. `sku_id#99`, `100` units each). Each buyer hashes to a random bucket; if empty, probe one fallback bucket. This increases atomic write throughput by **100x**!
3. **In-Memory Atomic Gate (Redis Lua / `DECR`) + DB Persist:** Fast atomic decrement in Redis/memory rejects `99%` of losers in `< 1 ms`, while only the `10,000` winners write to the durable Aurora/DynamoDB Order Ledger.

### C. Cell-Based Architecture & Shuffle Sharding (`DOCUMENTED` — AWS Builders' Library)
- **Cells:** Partition retail services into independent cells (e.g., by `customer_id` or region), each with its own compute, cache, and DB shards, capped at a fixed max size. If one cell fails, blast radius is bounded (e.g., 1–5% of traffic).
- **Shuffle Sharding:** Assign each deal/tenant to a random subset of `k` workers out of `N` (e.g., 4 out of 64). Two deals rarely share the exact same 4 workers, isolating noisy neighbors.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Bottleneck | Architectural Evolution |
| :--- | :--- | :--- |
| **1x** | Single Postgres DB for catalog, cart, and orders | CloudFront CDN + Redis catalog cache + read replicas. |
| **10x (Prime Day)** | Cart writes & DB connections | **DynamoDB** for cart/session; **SQS** async fulfillment; **pre-scaling & GameDay** load tests. |
| **100x (Lightning Deal)** | Single-SKU row lock & retry storms | **Virtual Waiting Room**, **100-bucket split inventory**, **Cell-based architecture**, **Shuffle sharding**. |

---

## 8. Bottlenecks & Hot Spots

1. **Single-SKU Inventory Lock:** 100k QPS on 1 deal.
   - *Mitigation:* Edge Virtual Waiting Room + 100-bucket split inventory + fast-fail once sold out (`410 Gone` cached at edge).
2. **Checkout Dependency Chain:** If Recommendations, Fraud Scoring, Tax, and Payment all run synchronously, one slow service stalls checkout.
   - *Mitigation:* Strict timeouts + bulkheads; degrade recommendations/personalization instantly; async post-order fraud review for low-risk Prime members if needed.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Spike (Prime Day Kickoff):**
  - **Pre-Scaled Capacity & GameDays (`DOCUMENTED`):** AWS/Amazon pre-warms DynamoDB partitions, caches, and EC2/Lambda fleets ahead of Prime Day.
  - **Static Fallback Pages:** If personalization/reviews lag, CloudFront serves cached generic product pages with real-time price/stock only.
- **100x Spike (Viral Console Drop / Bot Swarm):**
  - **Sold-Out Circuit Breaker at Edge:** The millisecond `remaining_stock == 0` (and holds expire), flip an edge flag (`DEAL_SOLD_OUT`) in CloudFront/WAF so all subsequent `100,000 QPS` terminate at the CDN edge without ever reaching origin!
  - **Shed Non-Critical Widgets:** Disable "Customers who bought this also bought", Q&A, and review sorting.

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Lightning Deal Sells Out in 2s** | 1 SKU, 99k excess QPS | Stock counter == 0 | Edge `DEAL_SOLD_OUT` flag short-circuits traffic at CDN (`410 Gone`). |
| **Single Cell Overload** | ~2–5% of buyers | Cell p99 / error rate | Cell Router shifts healthy traffic or sheds non-critical features inside that cell only. |
| **Payment Gateway Slowdown** | Checkout queue | p99 > 2 s | Hold TTL (10 min) keeps inventory reserved; async payment retry/status polling. |

---

## 11. Consistency & Correctness Choices

- **Catalog & Reviews:** Eventual consistency (seconds to minutes).
- **Shopping Cart:** High availability (AP / mergeable updates — never block Add-to-Cart).
- **Inventory & Payment:** **Strong consistency (CP)** + idempotency keys (`100%` no oversell, no double charge).

---

## 12. Security & Abuse Prevention

- **Scalper / Sneaker-Bot Defense:** WAF bot control, device fingerprinting, CAPTCHA/proof-of-work before entering the Virtual Waiting Room, and per-account purchase limits (`max 1 per Prime account`).

---

## 13. Observability & SLOs

- **SLOs:** Product page `< 150 ms` p95; DynamoDB single-digit ms p99; **Zero (`0`) oversold units** on capped flash deals.
- **GameDays (`DOCUMENTED`):** Pre-Prime-Day chaos & load injection tests verifying auto-scaling and fallback paths.

---

## 14. Cost & Efficiency

- **Edge Sold-Out Short-Circuit:** Stopping `99%` of losing flash-sale traffic at CloudFront/WAF saves massive origin compute and DB IOPS.
- **Async Fulfillment via SQS:** Smooths bursty checkout spikes so warehouse/shipping systems process at steady throughput.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Flash Deal Admission** | **Virtual Waiting Room + Bucketed Inventory** | Direct DB `UPDATE` for all users | Slight queue wait UX, but prevents DB meltdown and guarantees fairness vs bots. |
| **Cart vs Inventory** | **AP Cart, CP Inventory** | Uniform CP or Uniform AP | Two different storage patterns, but maximizes both Add-to-Cart conversion and zero-oversell correctness. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. If you split 10,000 Lightning Deal units into 100 buckets of 100 units, what happens when Bucket #42 hits 0 while Bucket #7 still has 15 units left?</summary>

If a buyer's random bucket returns empty, the service probes 1–2 other buckets (or consults a lightweight bitmask/bitmap of non-empty buckets). In the final seconds when `< 5%` of stock remains, requests can either drain the remaining non-empty buckets via the bitmap or let holds expire back into a single consolidation bucket.
</details>

<details>
<summary>2. What happens if 2,000 users claim a 10-minute reservation hold, and 500 of them abandon their cart without paying?</summary>

A background **Hold Sweeper** (or Redis keyspace expiration + durable DLQ/scheduled check) detects expired `hold_expires_at` timestamps after 10 minutes, marks the hold `EXPIRED`, and returns the `500` units back to the available inventory pool (or "Waitlist" buyers).
</details>

<details>
<summary>3. Why did the 2007 Dynamo paper allow conflicting shopping carts ("always writable") instead of rejecting writes during a partition?</summary>

In e-commerce, rejecting an "Add to Cart" loses revenue immediately. Merging two conflicting cart versions at read time (union of items—at worst a deleted item reappears, which the user can remove) is far better for business than showing a 500 error.
</details>

<details>
<summary>4. How do you stop a user from opening 50 browser tabs to bypass a per-account Lightning Deal limit?</summary>

Enforce the limit on `account_id` (not session/IP) inside the atomic reservation step (`SET deal_claimed:{deal_id}:{account_id} 1 NX EX 86400`), ensuring one Prime account can only hold/buy 1 unit regardless of concurrent tabs.
</details>

<details>
<summary>5. Why is Shuffle Sharding better than simple partitioning for multi-tenant/multi-deal isolation?</summary>

With simple partitioning (e.g., 8 cells of 8 servers), a noisy deal takes down 100% of the other deals sharing its cell. With Shuffle Sharding (4 servers chosen out of 64), there are `C(64,4) = 635,376` combinations—even if one deal saturates all 4 of its servers, almost no other deal shares all 4, so they continue working on their remaining healthy servers.
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Put an auto-scaling group in front of Postgres and run `BEGIN; SELECT qty FOR UPDATE; UPDATE qty = qty - 1; COMMIT;`." (Postgres row lock on 1 SKU collapses at 100k QPS; no blast-radius isolation or edge short-circuiting.)
- **Strong Answer:** Applies **AP Cart (DynamoDB) vs CP Inventory**, **Virtual Waiting Room**, **100-bucket split inventory**, **edge `DEAL_SOLD_OUT` short-circuiting**, **Hold TTL + Sweeper**, and **Cell-Based / Shuffle Sharding** for blast-radius isolation.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - **Dynamo Paper:** DeCandia et al., *Dynamo: Amazon's Highly Available Key-value Store* (SOSP 2007).
  - **Prime Day 2024 DynamoDB:** Peaked at **146M requests/sec** (AWS Blog, 2024).
  - **Cell-Based Architecture & Shuffle Sharding:** AWS Builders' Library (`https://aws.amazon.com/builders-library/`).
- **INFERRED:**
  - Exact internal retail cell sizes and exact Lightning Deal hold TTLs.
- **OUR DESIGN:**
  - Illustrative `15M` orders/day / `100k QPS` single-SKU Lightning Deal math, 100-bucket split inventory, and Virtual Waiting Room degradation path.

---

## 19. Sources & Further Reading

- DeCandia et al. — [Dynamo: Amazon's Highly Available Key-value Store (SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- AWS Blog — [Prime Day 2024 AWS Scale Recap (146M RPS DynamoDB)](https://aws.amazon.com/blogs/aws/)
- AWS Builders' Library — [Shuffle Sharding & Cell-Based Architecture](https://aws.amazon.com/builders-library/)

---

**Navigation:** [Prev: Airbnb & Booking Inventory Search](./17-airbnb-and-booking-inventory-search.md) | [Module Index](./README.md) | [Next: Google Search — Crawling, Indexing & Ranking](./19-google-search-crawling-indexing-ranking.md)
