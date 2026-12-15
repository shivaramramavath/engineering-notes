# Airbnb & Booking.com: Inventory Search & Double-Booking Prevention (Real-World Case Study)

> Global lodging marketplace balancing a 2,880:1 read-to-write ratio—powering sub-second geospatial, filter, and date-availability search via bitmasks/inverted indexes while guaranteeing zero double-bookings via ACID relational locks and idempotency keys.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Module Index](./README.md), [Uber & Ola Dispatch](./16-uber-and-ola-dispatch-and-geospatial.md), [SD Conventions](../SD_CONVENTIONS.md) |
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
- **Search & Discovery:** Search by bounding-box/city, check-in/check-out dates, guest count, price range, and amenities; rank results by relevance/conversion.
- **Availability & Dynamic Pricing:** Hosts set per-night prices, min-stay rules, and block dates.
- **Booking & Checkout:** Atomically reserve `[check_in, check_out)` for a listing, process payment, and **strictly prevent double-booking**.

### Non-Functional Requirements (`OUR DESIGN`)
- **Search Latency:** `< 300 ms` p95; high availability (`99.99%`), eventual consistency of a few seconds is acceptable for search results.
- **Booking Correctness:** **Strict serializability / zero double-bookings** on overlapping date ranges, even under concurrent checkout clicks or payment retries.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative (`OUR DESIGN`)** for a global lodging platform, verified in Python.

**Assumptions:**
- Active listings: `7M`
- Searchable calendar horizon: `365 days`
- Search QPS (avg): `50,000 QPS`
- Bookings per day: `1.5M`

**Calculations:**
- **Availability Bitmask Memory (All 7M Listings × 365 Days):**
  `7,000,000 × 365 bits / 8 = 319.4 MB`! (Fits easily in RAM on a single machine or replicated across every search node!)
- **Booking Write QPS (Avg):** `1,500,000 / 86,400 s = 17.4 QPS`
  - **Search-to-Book Ratio:** `50,000 / 17.4 ≈ 2,880 : 1`
  - **100x Flash Search Spike (e.g., Taylor Swift concert / Solar Eclipse path):** `5,000,000 QPS` concentrated on *one* city's listings!

---

## 3. API Design

```http
GET /v1/search?bbox=48.8,2.2,48.9,2.4&check_in=2026-07-10&check_out=2026-07-14&guests=2
-> 200 OK
{ "results": [{ "listing_id": "L_441", "nightly_avg_usd": 185, "title": "Loft" }], "total": 1240 }
```

```http
POST /v1/bookings
Idempotency-Key: <checkout-uuid>
{ "listing_id": "L_441", "check_in": "2026-07-10", "check_out": "2026-07-14", "payment_token": "tok_..." }
-> 201 Created (or 409 Conflict if dates were just booked)
```

---

## 4. Data Model & Storage Choices

| Data Domain | Store (`DOCUMENTED` / `OUR DESIGN`) | Why |
| :--- | :--- | :--- |
| **Search Index (Geo + Filters + Bitmask)** | **Elasticsearch / Lucene** + in-memory availability bitmask (`DOCUMENTED` Airbnb Search) | Fast bounding-box geo queries + inverted index filters + bitwise `AND` for date availability. |
| **Booking Ledger & Calendar Locks** | **Sharded MySQL / Vitess** (or PostgreSQL with `EXCLUDE` range constraints) (`DOCUMENTED` Airbnb MySQL/Vitess) | ACID transactions, row-level locking, and unique/exclusion constraints prevent double-booking. |
| **Listing Details & Photos** | **KV / Dynamo-style + Object Storage + CDN** (`OUR DESIGN`) | High-throughput read caching for listing pages. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Guest["Guest Client"] -->|1. Search Geo+Dates| SearchGW["Search API & Edge Cache"]
    SearchGW -->|Query| ES["Elasticsearch + Availability Bitmasks"]
    Guest -->|2. Checkout + Idempotency Key| BookSvc["Booking Service"]
    BookSvc -->|3. BEGIN TX + Lock Dates| SQL["MySQL / Vitess (Sharded by listing_id)"]
    BookSvc -->|4. Charge| Pay["Payment Gateway (Idempotent)"]
    SQL -->|5. Outbox / CDC| Kafka["Kafka"]
    Kafka -->|Update Bitmask| ES
```

*Legend: Search reads from Elasticsearch + bitmasks (eventual consistency); Booking writes lock rows in sharded MySQL/Vitess (strong consistency) and update Search asynchronously via CDC/Kafka.*

---

## 6. Deep Dives (Hardest Parts)

### A. Bitmask Availability Filtering (`OUR DESIGN` / Industry Standard)
Checking `(check_in, check_out)` against millions of relational `bookings` rows during search is impossibly slow.
- **Bitmask Representation:** Each listing has a `365-bit` (46-byte) integer/bitset where `1 = available`, `0 = booked/blocked`.
- **Query:** A guest searching for July 10–14 builds a query mask with `1`s at bit positions `[191..194]`. Checking availability is a single CPU instruction: `(listing_mask & query_mask) == query_mask`. Because 7M listings only take **319.4 MB**, this entire availability table fits in memory!

### B. Preventing Double-Bookings Under Concurrency (`DOCUMENTED` / `OUR DESIGN`)
Even if Search shows a listing as available (due to 1–2s CDC lag), the Booking Service is the source of truth:
1. **Calendar Night Rows (`listing_id, night_date`):** Pre-populate or insert rows for each night `[check_in, check_out)` inside an ACID transaction on the shard owning `listing_id`.
2. **Pessimistic Lock or Unique Constraint:**
   - *MySQL/Vitess:* `SELECT ... FROM calendar_nights WHERE listing_id = ? AND night_date >= ? AND night_date < ? FOR UPDATE` (verify all are `AVAILABLE`, then `UPDATE ... SET status = 'HELD'`).
   - *PostgreSQL:* `EXCLUDE USING gist (listing_id WITH =, daterange(check_in, check_out) WITH &&)` enforces non-overlapping date ranges at the storage engine level!
3. **Two-Step Hold + Payment (Saga):** Acquire a short-TTL `HELD` state (e.g., 10 min) -> charge payment -> transition to `CONFIRMED` (or release `HELD` on payment failure/expiry). Never hold a DB row lock across an external HTTP payment call!

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Bottleneck | Architectural Evolution |
| :--- | :--- | :--- |
| **1x** | Single Postgres/MySQL `NOT EXISTS` booking subquery | Separate **Elasticsearch** for search + **MySQL** for bookings. |
| **10x** | Search date-range join & DB size | **In-memory 365-bit availability bitmasks**; **Vitess/sharded MySQL** keyed by `listing_id`; **Kafka CDC** sync. |
| **100x** | Regional hot-spot search (concert/eclipse) | **Edge/CDN caching** of normalized search grids + **Elasticsearch shard routing by geo-region** + read replicas. |

---

## 8. Bottlenecks & Hot Spots

1. **Taylor Swift Concert / Solar Eclipse City Spike (100x Search on 1 City):**
   - *Mitigation:* Cache normalized search queries `(rounded_bbox, dates, guests)` at the CDN/Redis layer for 10–30 seconds; degrade ML personalization ranking to cached popularity scores under load.
2. **Single Viral Listing Contention:** 10,000 users click "Book" on the *same* treehouse at once.
   - *Mitigation:* `listing_id` shard serializes locks cleanly; 9,999 requests fail fast with `409 Conflict` in `< 10 ms` without touching the payment gateway.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Spike (Holiday Weekend Travel Rush):**
  - **Search Edge Caching:** Normalize bounding boxes to fixed geo-grid tiles so overlapping map pans share cache hits.
  - **Async Non-Critical Path:** Shed review-snippet hydration and ML price-tip widgets; preserve core availability + booking.
- **100x Spike (Flash Event / Bot Scraping):**
  - **Bot Rate Limiting:** Scrapers hammering `GET /v1/search` across all dates are throttled at the edge WAF/rate limiter.
  - **Checkout Admission Control:** If the Booking DB shard for a region nears connection limits, queue or shed low-priority calendar-sync webhooks (e.g., external iCal polling) while protecting active guest checkouts.

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **CDC Lag (MySQL -> Elasticsearch)** | Stale availability in search | CDC lag > 5 s | Booking Service still rejects double-bookings (`409`); prompt guest to pick another listing. |
| **Payment Timeout After `HELD`** | Listing temporarily stuck `HELD` | Webhook / sweep job | Reconciliation worker checks payment status via idempotency key; confirms or releases hold after TTL. |
| **Elasticsearch Cluster Degraded** | Search latency/errors | p99 > 500 ms | Serve cached popular-listings fallback per city; disable expensive fuzzy/ML re-ranking. |

---

## 11. Consistency & Correctness Choices

- **Search Index:** Eventual consistency (`1–5 s` lag acceptable).
- **Booking Ledger:** **Strict ACID serializability** per `listing_id`. Never sacrifice booking consistency for availability—a double-booked guest arriving at a locked door is a catastrophic real-world failure.

---

## 12. Security & Abuse Prevention

- **Scraper Defense:** Pagination depth limits, CAPTCHA/bot scoring on headless browsers scraping pricing calendars.
- **Idempotency Keys:** Prevent duplicate charges and duplicate reservations when mobile clients retry over flaky Wi-Fi.

---

## 13. Observability & SLOs

- **SLOs:** Search p95 `< 300 ms`, Booking `99.99%` availability, **Zero (`0`) double-bookings**.
- **Key Metrics:** CDC sync lag, `409 Conflict` rate (high rate indicates stale search cache), payment reconciliation queue depth.

---

## 14. Cost & Efficiency

- **319.4 MB Bitmask:** Replacing heavy SQL/Lucene date-range joins with a 46-byte-per-listing bitmask cuts search CPU by an order of magnitude.
- **Geo-Grid Cache Normalization:** Snapping map pan coordinates to discrete tiles raises CDN/Redis cache hit rates dramatically.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **DB Lock Scope** | **Short-lived `HELD` row state** (no lock during payment) | Holding `FOR UPDATE` across payment HTTP call | Slightly more complex state machine + TTL sweeper, but prevents DB connection-pool exhaustion if Stripe/Adyen slows down. |
| **Search Consistency** | **Eventual (CDC)** | Querying MySQL directly | Occasional `409 Conflict` at checkout during high contention, but enables `50k–5M QPS` search. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why must you NEVER hold a PostgreSQL/MySQL `SELECT ... FOR UPDATE` transaction open while calling Stripe/Adyen?</summary>

External payment gateways take `500 ms – 5 s` (and can time out at `30 s`). Holding a DB transaction and row locks open ties up DB connections and blocks other queries. Instead, use a fast (`< 10 ms`) transaction to mark nights `HELD` with `hold_expires_at`, commit, call the payment gateway, and then run a second fast transaction to mark `CONFIRMED`.
</details>

<details>
<summary>2. How does a 365-bit bitmask handle a guest searching for "Flexible dates (any 3 nights in July)"?</summary>

You can pre-compute sliding 3-night masks (e.g., `0b111` shifted across July's 31 bits) and check if any shifted mask matches `(listing_mask & mask_i) == mask_i`—still pure bitwise math in microseconds!
</details>

<details>
<summary>3. What if a host lists the same property on both Airbnb and Vrbo/Booking.com?</summary>

External calendar sync (iCal / channel manager APIs) polls or receives webhooks to mark nights `BLOCKED` in the Booking Ledger. Because external iCal is eventually consistent (minutes of lag), "Instant Book" can be disabled or protected with a brief host-confirmation window for synced calendars.
</details>

<details>
<summary>4. How do you shard the Booking Database if a single `listing_id` is the unit of locking?</summary>

Shard by `hash(listing_id)` (e.g., via Vitess). Every booking transaction for a listing touches only **one shard**, avoiding expensive distributed 2PC transactions across shards.
</details>

<details>
<summary>5. Why does `409 Conflict` at checkout spike during a Taylor Swift concert rush, and how do you improve UX?</summary>

Because thousands of guests view the same few available listings while CDC/cache lags by 2–5 seconds. Improve UX by: (1) shortening cache TTLs for high-demand cities, (2) showing real-time "12 people viewing this listing" urgency, and (3) returning similar available alternatives in the `409` response.
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Use Elasticsearch for everything, including bookings, or run `SELECT * FROM listings WHERE id NOT IN (SELECT listing_id FROM bookings ...)` on MySQL." (Elasticsearch isn't ACID for double-booking; SQL `NOT IN` collapses under `50k` search QPS.)
- **Strong Answer:** Separates **Search (Elasticsearch + 319 MB in-memory bitmasks, eventual consistency)** from **Booking Ledger (sharded MySQL/Vitess by `listing_id`, ACID `HELD -> CONFIRMED` state machine, idempotency keys)**, and handles **100x concert/eclipse spikes** via geo-tile caching and bot throttling.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - **Airbnb Search & Sharded MySQL/Vitess + Viaduct:** Airbnb Engineering Blog (`https://medium.com/airbnb-engineering`).
- **INFERRED:**
  - Exact Elasticsearch geo-shard layout and exact CDC invalidation lag thresholds.
- **OUR DESIGN:**
  - Illustrative `7M` listings / `319.4 MB` bitmask / `2,880:1` search-to-book math, `HELD -> CONFIRMED` Saga, and 100x flash-event degradation.

---

## 19. Sources & Further Reading

- Airbnb Engineering — [Airbnb Tech Blog](https://medium.com/airbnb-engineering)
- Vitess — [Sharded MySQL Architecture](https://vitess.io/docs/)

---

**Navigation:** [Prev: Uber & Ola Dispatch & Geospatial](./16-uber-and-ola-dispatch-and-geospatial.md) | [Module Index](./README.md) | [Next: Amazon & Prime Day Flash Traffic](./18-amazon-and-prime-day-flash-traffic.md)
