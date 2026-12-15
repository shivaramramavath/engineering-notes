# Hotel & Flight Booking Inventory (Classic System Design Problem)

> High-read, low-write reservation system (100:1 search-to-book) requiring zero double-bookings, multi-date range locking, and cache-coherent pricing across third-party GDS/airline aggregators.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [Data Storage](../02-data-storage/README.md), [Caching](../03-caching/README.md), [Distributed Systems Theory](../04-distributed-systems-theory/README.md) |
| **Time to Read** | 25–35 minutes |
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
1. **Search & Availability:** Users search hotels by `(city, check_in, check_out, guests)` or flights by `(origin, dest, date, passengers)` with filters and dynamic prices.
2. **Inventory Hold & Booking:** Reserve room(s) across a contiguous date range (`[check_in, check_out)`) or flight seats, hold for payment (`10–15 min`), and confirm atomically.
3. **Cancellation & Overbooking Policy:** Support cancellations (releasing inventory back to pool) and configurable intentional overbooking (e.g., 105% capacity for hotels/airlines).
4. **External GDS / Partner Sync:** Integrate with external hotel PMS (Property Management Systems) and airline GDS (Amadeus/Sabre) where inventory changes externally.

### Non-Functional Requirements
- **Correctness:** Zero accidental double-bookings (strict serializability on inventory decrement).
- **Latency:** Search `< 300 ms` p95 (cached/indexed); Booking confirmation `< 2 s` p95.
- **Availability:** `99.99%` for booking; search can serve slightly stale (`30–60 s`) cached prices and re-verify at checkout.
- **Scale:** 20M DAU, 2M bookings/day, 500K hotels, 100:1 search-to-book ratio.

### Clarifying Questions to Ask
- Do we own the inventory (direct hotel contracts) or aggregate external GDS/PMS? *(Hybrid: local DB for direct inventory + async/live verify for GDS.)*
- Is room assignment by specific room number (e.g., Room 402) or room *type* (e.g., King Suite)? *(Room type at booking; specific room assigned at check-in.)*

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (Illustrative):**
- `500,000` hotels, average `5` room types per hotel, `365` days rolling window.
- `2,000,000` bookings/day; search-to-book ratio = `100:1` (`200M` searches/day).
- Peak factor = `5x` over daily average.
- Room-type-date inventory row = `128 B`.

| Metric | Formula | Result |
| :--- | :--- | :--- |
| **Inventory Rows** | `500,000 * 5 * 365` | `912,500,000 rows` |
| **Inventory Storage** | `912.5M * 128 B` | `116.80 GB` (fits comfortably in sharded SQL) |
| **Search QPS (Avg / Peak 5x)** | `200M / 86,400` (`* 5`) | `2,314.8 QPS avg` / `11,574.1 QPS peak` |
| **Booking TPS (Avg / Peak 5x)** | `2M / 86,400` (`* 5`) | `23.1 TPS avg` / `115.7 TPS peak` |
| **10x / 100x Search Peak** | `11.57K * 10` / `* 100` | `115.7K QPS` / `1.16M QPS` |

---

## 3. API Design

```http
GET /v1/search/hotels?city=NYC&check_in=2026-12-20&check_out=2026-12-23&guests=2
-> 200 OK { "results": [{"hotel_id": "h_101", "min_price_cents": 24900, "rooms_left": 3}], "next_cursor": "..." }

POST /v1/reservations/hold
Idempotency-Key: <uuid>
{ "hotel_id": "h_101", "room_type_id": "rt_king", "check_in": "2026-12-20", "check_out": "2026-12-23", "qty": 1 }
-> 201 Created { "reservation_id": "res_992", "status": "HELD", "expires_at": "2026-12-15T16:10:00Z" }

POST /v1/reservations/{reservation_id}/confirm
Idempotency-Key: <uuid>
{ "payment_token": "tok_visa_123" }
-> 200 OK { "reservation_id": "res_992", "status": "CONFIRMED", "pnr": "XK92LP" }
```

---

## 4. Data Model & Storage Choices

| Table / Store | Engine | Schema / Key | Purpose |
| :--- | :--- | :--- | :--- |
| **`room_type_inventory`** | Sharded PostgreSQL (by `hotel_id`) | `(hotel_id, room_type_id, date)` PK, `total_inventory`, `reserved_count`, `version` | Source of truth for availability; `CHECK (reserved_count <= total_inventory + overbook_limit)`. |
| **`reservations`** | Sharded PostgreSQL (by `hotel_id`) | `reservation_id` PK, `user_id`, `status` (`HELD`, `CONFIRMED`, `CANCELLED`, `EXPIRED`), `expires_at` | Tracks booking lifecycle and idempotency key. |
| **Search Index** | Elasticsearch / OpenSearch | Indexed by `city_id`, geo-coords, amenities, cached min-price | Fast multi-faceted filtering and sorting. |
| **Rate & Availability Cache** | Redis Cluster | `avail:{hotel_id}:{date}` | Absorbs 100:1 search read load; invalidated via CDC/Debezium on booking. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Client["Web / Mobile"] --> CDN["CDN / Edge Cache"]
    CDN --> GW["API Gateway"]
    GW --> SearchSvc["Search Service"]
    GW --> BookSvc["Booking Service"]
    SearchSvc --> ES[("Elasticsearch")]
    SearchSvc --> Redis[("Redis Rate Cache")]
    BookSvc --> InvDB[("Sharded Postgres (Inventory)")]
    BookSvc --> Pay["Payment Service"]
    BookSvc --> GDS["GDS / PMS Adapter"]
    InvDB -->|CDC| Kafka["Kafka"]
    Kafka --> Redis
    Kafka --> ES
```
*Legend: Search reads hit CDN/Redis/Elasticsearch; Booking writes hit Sharded Postgres with pessimistic/optimistic locking and propagate inventory updates asynchronously via Kafka CDC.*

1. **Search Flow:** Query hits Search Service -> checks Redis for hot `(city, dates)` -> queries Elasticsearch for matching hotels + prices -> returns results (`< 300 ms`).
2. **Booking Flow:** User clicks "Book" -> Booking Service starts DB transaction on `hotel_id` shard -> locks/updates `room_type_inventory` rows for every date in `[check_in, check_out)` -> inserts `HELD` reservation with `expires_at = now + 15m` -> user pays -> transitions `HELD -> CONFIRMED`.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Multi-Date Range Locking Without Deadlocks
A 5-night stay updates 5 rows in `room_type_inventory`. If User A books Dec 20–22 and User B books Dec 21–23 concurrently, out-of-order row locking causes deadlocks.
- **Canonical Lock Ordering:** Always `SELECT ... FOR UPDATE` ordered by `(hotel_id, room_type_id, date ASC)`.
- **Atomic Conditional Update (Lock-Free / Short Lock):**
  ```sql
  UPDATE room_type_inventory
  SET reserved_count = reserved_count + $qty
  WHERE hotel_id = $hid AND room_type_id = $rtid
    AND date >= $check_in AND date < $check_out
    AND (reserved_count + $qty) <= (total_inventory + overbook_limit);
  ```
  Verify `ROW_COUNT == (check_out - check_in)` days. If fewer rows updated, `ROLLBACK` immediately—zero chance of partial-date booking or overselling.

### 6.2 Expiring Holds & Ghost Inventory
If a user abandons payment, `HELD` rooms must return to inventory.
- **Background Reaper + Lazy Expiration:** A scheduled worker scans `reservations WHERE status = 'HELD' AND expires_at < NOW()` in batches, decrements `reserved_count`, and marks `EXPIRED`. Additionally, confirmation checks `expires_at > NOW()` inside the transaction so a late payment never resurrects an expired hold.

### 6.3 External GDS / Airline Live Price Verification
GDS APIs (Sabre/Amadeus) have high latency (`500–2000 ms`) and strict per-partner QPS quotas.
- **Two-Phase Search:** Serve cached fares during search (`TTL 60–300 s`), then perform a **live price/availability re-check** (`AirPrice` / `HotelAvail`) only when the user enters checkout (~1–2% of searches), protecting GDS quotas.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Search Peak QPS | Booking Peak TPS | Architecture Evolution |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | `11.6K QPS` | `116 TPS` | Single Postgres cluster (16 shards by `hotel_id`), 1 Redis cluster, 1 ES cluster. |
| **10x** | `116K QPS` | `1,160 TPS` | Shard Elasticsearch by `region/country`; add CDN caching for popular `(city, weekend)` search pages; read-replicas for user booking history. |
| **100x** | `1.16M QPS` | `11,600 TPS` | Geo-distributed Search/Cache clusters; inventory DB sharded across 128+ shards by `hotel_id` (or `flight_id`); separate hot "flash-sale" airlines onto dedicated shards. |
| **Multi-Region** | Geo-local | Home-shard routed | **Home-Shard Routing:** Inventory for a European hotel lives in EU-West primary; US users searching it hit local US read-caches, while booking writes route over private backbone to EU-West primary to preserve strict serializability without cross-region 2PC latency on every write. |

---

## 8. Bottlenecks & Hot Spots
1. **Popular Holiday / Event Hotel:** Taylor Swift concert weekend in a city causes 50,000 users to compete for 200 rooms at one `hotel_id`. **Mitigation:** Put per-`hotel_id` semaphore/queue in front of DB writes; fast-fail in Redis if `cached_avail == 0`.
2. **Elasticsearch Deep Pagination & Sorting:** Sorting 5,000 hotels by dynamic price for a 7-night sum. **Mitigation:** Pre-aggregate nightly rates; limit deep pagination with `search_after` cursors.
3. **GDS Rate-Limit Exhaustion:** Aggregator bots triggering live GDS calls. **Mitigation:** Strict bot mitigation + per-IP/session quota on live-verify endpoints.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **Airline Error Fare / Viral Flash Deal (100x Search Spike on 1 Route):**
  - **Cache Stampede Protection:** Use **singleflight / request coalescing** in Search Service so 10,000 simultaneous searches for `(NYC, LON, Dec 20)` trigger only 1 backend ES/GDS call.
  - **Negative Caching:** Once a flight/hotel sells out, cache `SOLD_OUT` in Redis for `30 s` so subsequent requests short-circuit at the cache/edge without touching Postgres.
- **Retry Storm on Slow GDS Partner:**
  - If an airline GDS latency spikes to `5 s`, enforce `1.5 s` timeout, open per-partner circuit breaker, and temporarily hide that airline from search results rather than exhausting Booking Service worker threads.
- **Graceful Degradation:**
  - Under 100x load, disable dynamic amenity filters, user review snippets, and personalized ranking; serve static/cached search snapshots and prioritize `/confirm` over `/search`.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Inventory DB Shard Down** | Bookings for 1/N hotels | Primary health check fail | Auto-failover to synchronous standby (`< 15 s`); search continues from Redis/ES. |
| **Payment Succeeds, Confirm Fails** | User charged without PNR | Saga / Outbox mismatch alert | Booking Service retries confirmation with idempotency key; if inventory expired/sold out, trigger automatic refund Saga. |
| **Hold Reaper Falls Behind** | Ghost unavailable rooms | `expired_held_count > 1000` | Autoscale reaper workers; run targeted cleanup on hot `hotel_id`s. |
| **CDC Lag (Postgres -> Redis)** | Stale availability shown | Debezium lag > `10 s` | Checkout always validates against Postgres source of truth; UI shows "Price/availability updated". |

---

## 11. Consistency & Correctness Choices
- **Inventory Decrement:** Strict ACID serializability / row-level conditional update on `hotel_id` primary shard.
- **Search Results:** Eventual consistency (`1–30 s` staleness). Acceptable because checkout re-verifies against Postgres.
- **Saga for Payment + Booking:** Outbox pattern + compensating refund if payment captures after hold expiration.

---

## 12. Security & Abuse Prevention
- **Inventory Hoarding Bots:** Competitors or scalpers holding all rooms in `HELD` state for 15 minutes without paying. **Mitigation:** Require authenticated account + CAPTCHA/device-attestation on hold, limit max concurrent active holds per user/IP to `2`, and shorten hold TTL to `5 min` during high demand.
- **Price Tampering:** Never trust client-submitted total price; recompute from authoritative `room_type_inventory` rates on the server.

---

## 13. Observability & SLOs
- **SLOs:** Booking API availability `99.99%`, Search p95 `< 300 ms`, Double-booking rate `0.000%` (hard invariant).
- **Key Metrics:** `inventory_oversell_attempts_blocked`, `hold_to_confirm_conversion_rate`, `gds_timeout_rate`, `cache_hit_ratio_search`.

---

## 14. Cost & Efficiency
- **Rolling Window Pruning:** Archive `room_type_inventory` rows older than `yesterday` to cold S3 Parquet daily, keeping the operational DB fixed at `~117 GB`.
- **Tiered Cache TTL:** Cache far-future dates (`> 90 days out`) for `1 hour`, next-7-days dates for `30 s` (since inventory mutates fastest close to check-in).

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why We Chose It |
| :--- | :--- | :--- |
| **Conditional SQL Update (Optimistic/Short Lock)** | Distributed 2PC across services | Avoids cross-service lock contention; single-shard Postgres transaction is fast and atomic. |
| **Sharded by `hotel_id`** | Sharded by `city_id` | Prevents mega-cities (NYC, Tokyo) from becoming un-splittable hot shards; all nights for a hotel stay on one shard. |
| **15-min Hold (`HELD` state)** | Lock only at payment capture | Gives users time to enter card details without losing the room mid-checkout, while bounding lock duration. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you handle intentional airline/hotel overbooking (e.g., selling 105 seats on a 100-seat plane)?</summary>
Store `overbook_limit` per `(hotel_id, room_type_id, date)` or flight leg, computed offline by a revenue-management ML model based on historical no-show rates. The atomic SQL check simply compares against `total_inventory + overbook_limit`.
</details>

<details>
<summary>2. A user searches for "any 3-night stay in Paris next month" (flexible dates). How do you avoid 30x DB queries?</summary>
Precompute a compact bitmask or min-price calendar document per `(hotel_id, month)` in Elasticsearch/Redis (`avail_mask_30d`: 30-bit integer). Checking if any 3 consecutive bits are `1` is a fast bitwise shift (`mask & (mask >> 1) & (mask >> 2) != 0`).
</details>

<details>
<summary>3. What if two users book connecting flights where Leg 1 is on Airline A and Leg 2 is on Airline B?</summary>
Treat it as an orchestrated Saga: hold Leg 1 and Leg 2 concurrently; if Leg 2 fails, immediately execute the compensating `cancel_hold` on Leg 1. Never charge the card until both legs return `HELD`.
</details>

<details>
<summary>4. How do you prevent stale search cache from showing "1 room left" for 20 minutes after sellout?</summary>
Use Debezium CDC from `room_type_inventory` to Kafka -> Cache Invalidator. Whenever `reserved_count == total_inventory`, immediately emit a high-priority cache-eviction/update event to Redis (`< 500 ms` propagation).
</details>

<details>
<summary>5. How do you handle a hotel PMS webhook pushing 10,000 rate updates per second?</summary>
Buffer PMS webhooks in Kafka partitioned by `hotel_id`, deduplicate/coalesce consecutive updates for the same `(hotel_id, date)` within a 2-second window, and batch-upsert into Postgres.
</details>

---

## 17. Strong vs Weak Interview Answer
- **Weak:** "Cache all rooms in Redis, decrement in Redis, and sync to SQL later." (Risks cache-loss double-bookings and fails multi-night atomic range checks.)
- **Strong:** Uses Redis/Elasticsearch for the `100:1` search read path, routes writes to `hotel_id`-sharded SQL with atomic multi-date conditional updates, handles abandoned checkouts via TTL holds + reaper, and protects against error-fare stampedes with singleflight + negative caching.

---

## 18. Further Reading
- [Designing Data-Intensive Applications — Transactions & Linearizability](https://dataintensive.net/)
- [Airbnb Engineering: Avoiding Double-Bookings at Scale](https://medium.com/airbnb-engineering)

---

**Navigation:** [Prev: Food Delivery & Courier Matching](./16-food-delivery-and-courier-matching.md) | [Module Index](./README.md) | [Next: Ticket Booking (Flash Sale & Waiting Room)](./18-ticket-booking-flash-sale-waiting-room.md)
