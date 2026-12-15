# Food Delivery & Courier Matching (Classic System Design Problem)

> Three-sided real-time marketplace (eater, restaurant, courier) balancing low-latency geospatial tracking, batched bipartite dispatch, and dynamic ETA prediction under sharp mealtime and weather spikes.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [Data Storage](../02-data-storage/README.md), [Caching](../03-caching/README.md), [Messaging & Streaming](../05-messaging-and-streaming/README.md), [Unexpected Traffic](../07-reliability-and-unexpected-traffic/README.md) |
| **Time to Read** | 30–35 minutes |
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
1. **Discovery & Menu Browsing:** Eaters search nearby restaurants, view menus, prices, prep times, and dynamic delivery ETAs.
2. **Order Lifecycle:** Place order, restaurant accepts/rejects, courier assigned, pickup confirmed, live tracking, delivered.
3. **Courier Location & Dispatch:** Couriers stream GPS every 5 seconds; dispatch engine matches orders to couriers (including multi-order batching / stacked deliveries).
4. **ETA Prediction:** Pre-checkout ETA (kitchen prep + pickup wait + transit) and live post-checkout ETA updates.

### Non-Functional Requirements
- **Availability:** 99.99% for order placement and courier tracking; menu browsing degrades gracefully with stale cache.
- **Latency:** Menu/ETA search `< 150 ms` p99; GPS ingestion `< 50 ms` p99; dispatch matching cycle `15–30 s` batch window.
- **Consistency:** Strong consistency for order state transitions and payment capture (no double-assigning a single order to two couriers); eventual consistency (`<= 5 s`) for courier GPS display.
- **Scale:** 10M DAU, 3M orders/day, 500K peak concurrent couriers.

### Clarifying Questions to Ask
- Do we support multi-stop batching (one courier picking up 2–3 orders)? *(Yes—critical for unit economics.)*
- Is dispatch purely nearest-courier or global bipartite optimization over a time window? *(Windowed bipartite optimization.)*
- What happens if a restaurant's tablet is offline? *(Auto-retry push + fallback IVR phone call + auto-cancel timeout.)*

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (Illustrative):**
- `10M` DAU, `3M` orders/day, `500,000` active couriers during dinner peak.
- `50%` of daily orders arrive in a 3-hour dinner window (`10,800 s`).
- Courier GPS ping every `5 s` while on shift (`8 hours` avg shift = `28,800 s`).
- Order record = `2 KB` (`2,048 B`), GPS ping = `64 B`.
- Read:Write ratio for restaurant/menu browsing vs order writes = `50:1`.

| Metric | Formula | Result |
| :--- | :--- | :--- |
| **GPS Ingestion (1x)** | `500,000 couriers / 5 s` | `100,000 writes/sec` |
| **GPS Ingestion (10x / 100x)** | `100K * 10` / `100K * 100` | `1,000,000 / 10,000,000 writes/sec` |
| **Order Writes (Avg)** | `3,000,000 / 86,400 s` | `34.7 orders/sec` |
| **Order Writes (Dinner Peak)** | `(3,000,000 * 0.50) / 10,800 s` | `138.9 orders/sec` (burst ~`300/s`) |
| **Menu/Search Reads (Peak)** | `138.9 * 50` (plus browse-only) | `~7,000–15,000 QPS` |
| **Order Storage / Day** | `3,000,000 * 2,048 B` | `6.14 GB/day` (`~2.24 TB/year`) |
| **GPS Raw Storage / Day** | `100,000/s * 28,800 s * 64 B` | `184.32 GB/day` (hot TTL 24h, cold Parquet) |

---

## 3. API Design

```http
POST /v1/orders
Idempotency-Key: <uuid>
{ "restaurant_id": "rest_981", "items": [{"sku": "pad_thai", "qty": 2}], "dropoff_geo": [37.7749, -122.4194] }
-> 201 Created { "order_id": "ord_771", "status": "PLACED", "eta_minutes": 32 }

POST /v1/couriers/{courier_id}/location
{ "lat": 37.7751, "lng": -122.4180, "ts_ms": 1734278400000, "h3_r9": "8928308280fffff" }
-> 204 No Content

POST /v1/dispatch/offers/{offer_id}/accept
{ "courier_id": "cour_442" }
-> 200 OK { "order_id": "ord_771", "pickup_route": {...} }
```
- **Live Tracking:** WebSocket `/v1/orders/{order_id}/stream` (falls back to 5s HTTP polling if WS drops).

---

## 4. Data Model & Storage Choices

| Data | Store | Key / Partitioning | Why |
| :--- | :--- | :--- | :--- |
| **Orders & State Machine** | PostgreSQL / Vitess (sharded by `city_id`, `order_id`) | `PRIMARY KEY (order_id)` | ACID state transitions (`PLACED -> ACCEPTED -> DISPATCHED -> PICKED_UP -> DELIVERED`) + transactional outbox. |
| **Live Courier Locations** | Redis Cluster (Geo / H3 Hash) | `h3_r7:{cell_id}` -> ZSET/Hash of `courier_id` | Sub-millisecond in-memory geospatial lookup; TTL `60 s` auto-evicts offline couriers. |
| **GPS Breadcrumbs** | Kafka -> S3 Parquet / ClickHouse | Partitioned by `(city_id, date)` | High-throughput append (`100K/s`), powers ETA ML training and dispute resolution. |
| **Restaurant Menus** | Document Store / Postgres JSONB + Redis CDN | `restaurant_id` | Read-heavy (`50:1`), invalidation on menu edit. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Eater["Eater App"] -->|HTTPS| GW["API Gateway & Rate Limiter"]
    Courier["Courier App (5s GPS)"] -->|gRPC / WSS| Ingest["Location Ingest"]
    Rest["Restaurant Tablet"] -->|WSS / Push| OrderSvc["Order Service"]
    GW --> OrderSvc
    GW --> ETA["ETA & Search Service"]
    OrderSvc --> DB[("Orders DB (Sharded)")]
    OrderSvc --> Bus["Kafka Event Bus"]
    Ingest --> GeoCache[("Redis Geo / H3 Index")]
    Ingest --> Bus
    Bus --> Dispatch["Batched Dispatch Engine"]
    Dispatch --> GeoCache
    Dispatch -->|Offer| Courier
    ETA --> GeoCache
```
*Legend: Synchronous order/search paths use API Gateway -> Order/ETA Services; asynchronous GPS pings and order events flow through Redis H3 and Kafka to the Batched Dispatch Engine.*

1. **Order Flow:** Eater submits order with `Idempotency-Key` -> Order Service writes `PLACED` + outbox event to Orders DB -> pushes notification to Restaurant Tablet -> Restaurant confirms `ACCEPTED` -> Kafka event triggers Dispatch Engine.
2. **Dispatch Flow:** Location Ingest updates courier's H3 cell in Redis (`TTL 60s`). Every `15–30 s`, Dispatch Engine pulls unassigned orders + idle/finishing couriers in the same city shard, solves minimum-cost bipartite matching, and sends a 20s-TTL offer to the chosen courier.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Batched Bipartite Matching vs Greedy Dispatch
Greedy dispatch (assigning the nearest free courier immediately when an order arrives) is suboptimal: it often pairs a courier 2 minutes away with an order that still has 15 minutes of kitchen prep time, leaving a later ready-to-pickup order stranded.
- **Windowed Batching (`15–30 s`):** Collect all unfulfilled orders and candidate couriers (including couriers within 3 minutes of completing a current dropoff) per city-zone.
- **Cost Matrix:** `cost(courier, order) = w1 * deadhead_time + w2 * food_wait_time + w3 * lateness_penalty`. Solve via Hungarian algorithm or Min-Cost Max-Flow (MCMF).
- **Stacked Orders:** A courier can carry 2–3 orders if the restaurants are within the same H3-res7 cell and dropoff bearings align within `30°`.

### 6.2 Three-Component ETA Prediction
Total ETA = `Kitchen Prep Time` + `Courier Travel to Restaurant (Deadhead)` + `Pickup-to-Dropoff Transit`.
- **Kitchen Prep:** ML model (gradient boosted trees) using restaurant historical prep p50/p80, current active order queue depth at that kitchen, and item complexity.
- **Routing:** Road-network graph (OSRM/Valhalla) with live traffic edge weights derived from aggregated courier GPS speeds on each road segment.

### 6.3 Fencing & Double-Assignment Prevention
If a courier's offer times out at `t=20.0s` while their tap-to-accept arrives at `t=20.1s`, two couriers could be assigned.
- **Fix:** Every dispatch offer carries a monotonic `offer_version` / fencing token. Acceptance executes an atomic SQL `UPDATE orders SET courier_id = $1, status = 'ASSIGNED', version = version + 1 WHERE order_id = $2 AND status = 'SEARCHING_COURIER' AND version = $3`. Zero rows updated -> reject offer cleanly.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | GPS Writes/s | Order Peak TPS | Architecture Evolution |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | `100K/s` | `139 TPS` | Single-region, city-sharded Redis Geo + Postgres, 1 Kafka cluster. |
| **10x** | `1M/s` | `1,390 TPS` | Partition Kafka & Dispatch Engine strictly by `city_id`; batch GPS updates in memory (flush every 2s to Redis); read replicas for restaurant menus. |
| **100x** | `10M/s` | `13,900 TPS` | Edge regionalization (US-East, US-West, EU, APAC); adaptive GPS ping intervals (`5s` active delivery, `30s` idle); Vitess sharding on `(city_id, order_id)`. |
| **Multi-Region** | Geo-local | Geo-local | **Zero cross-region dispatch:** physical deliveries are strictly local to a metro area. Route users to nearest regional cell via GeoDNS/Anycast; replicate only user profiles/payment tokens globally. |

---

## 8. Bottlenecks & Hot Spots
1. **Downtown Lunch/Dinner H3 Hot Cells:** A single H3-res7 cell in Manhattan may hold 5,000 couriers and 2,000 active orders, creating Redis hot-key contention. **Mitigation:** Shard Redis keys by `(h3_res7, shard_slot)` or sub-divide hot cells to H3-res8 dynamically.
2. **Restaurant Tablet Fan-Out:** Popular chains receive hundreds of orders/min; tablet polling hammers DB. **Mitigation:** Persistent WebSocket / MQTT push with Kafka-backed retry queue.
3. **ETA Model Inference:** Scoring 30 candidate restaurants per search request (`15K QPS * 30 = 450K inferences/sec`). **Mitigation:** Precompute restaurant prep-time features every 30s in Redis; use vectorized C++/ONNX batch inference.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **Rainstorm / Snowstorm (2x Demand, 0.6x Courier Supply):**
  - *Illustrative simulation (`classic_problems_16_22_sim.py`, simulation, illustrative):* Under normal conditions (`800` orders/min, `1200` couriers), greedy pickup detour is `1.80 min` vs batched `1.20 min`. Under a rainstorm (`1,600` orders/min, `700` couriers), greedy degrades to `9.60 min` avg detour vs `4.83 min` with batched matching.
  - **Degradation Playbook:**
    1. **Dynamic Radius Shrinking:** Temporarily cap max delivery radius from `8 km` to `3 km` to increase courier turns/hour.
    2. **Surge / Busy Pricing & Prep Buffer:** Add `+15 min` ETA padding and surface high-demand fee to dampen demand.
    3. **Non-Critical Load Shedding:** Disable restaurant promo banners, personalized feeds, and live map animations; preserve checkout and active order tracking.
- **Retry Storm (Courier App Reconnects After Tunnel/Cell Drop):**
  - Thousands of couriers reconnect simultaneously. Use **exponential backoff + full jitter** on WebSocket reconnects and drop stale GPS pings (`now - ts_ms > 15s`) at the ingest edge.
- **Celebrity / Viral Restaurant Drop:**
  - Rate-limit per-restaurant active queue (`max_concurrent_orders`); auto-pause new orders for 10 minutes ("Kitchen Busy") when backlog exceeds threshold.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Redis Geo Shard Down** | Dispatch blind in affected city zone | Health check / `50ms` timeout | Failover to Redis replica (`< 10s`); fallback to last-known GPS from Kafka/DB (`<= 60s` stale). |
| **Dispatch Engine Crash** | Orders stay in `ACCEPTED` | Consumer lag > 30s | Stateless worker restarts; Kafka consumer group rebalances city partition; orders re-enter next batch. |
| **Restaurant Tablet Offline** | Order unacknowledged | No `ACK` within `90 s` | Push -> SMS -> Automated IVR voice call -> Auto-cancel & instant refund at `5 min`. |
| **Payment Gateway Slow** | Checkout timeouts | p99 > `2 s` | Circuit breaker opens; queue capture asynchronously for trusted users or fail fast with clear UI retry. |

---

## 11. Consistency & Correctness Choices
- **Order State Machine:** Linearizable per `order_id` via single-writer DB transactions + optimistic `version` check.
- **GPS Coordinates:** Eventual consistency (`1–5 s` lag); monotonic `ts_ms` check prevents out-of-order packets from jumping the courier backwards on the map.
- **Exactly-Once Order Placement:** Client-generated `Idempotency-Key` stored in `orders` unique index prevents duplicate charges on mobile network retries.

---

## 12. Security & Abuse Prevention
- **GPS Spoofing:** Couriers spoofing location to sit at high-payout zones. Detect via velocity checks (teleportation > 120 km/h), mock-location OS flags, and Wi-Fi/cell-tower triangulation.
- **Promo / Refund Abuse:** Device fingerprinting + graph analysis linking accounts sharing payment cards or dropoff coordinates.
- **PII Protection:** Mask eater phone numbers via proxy/VoIP relay; drop exact dropoff coordinates from courier app immediately after delivery completion.

---

## 13. Observability & SLOs
- **SLOs:** Order placement availability `99.99%`, Search p99 `< 150 ms`, Dispatch match time p95 `< 45 s`, ETA accuracy within `±5 min` for `85%` of orders.
- **Key Metrics:** `orders_unassigned_age_seconds` (alerts if > 120s), `courier_offer_reject_rate`, `gps_ingest_lag_ms`, `restaurant_auto_cancel_rate`.

---

## 14. Cost & Efficiency
- **GPS Bandwidth & Storage:** Switching idle couriers from `5s` to `30s` pings cuts ingest compute and Kafka/S3 costs by `~60%` outside active deliveries.
- **Routing API Cost:** Cache common `(h3_res8_origin, h3_res8_dest, hour_bucket)` travel times in Redis for `5 min` instead of calling full OSRM/Mapbox on every search impression.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why We Chose It |
| :--- | :--- | :--- |
| **Windowed Bipartite Batching (15–30s)** | Immediate Greedy Nearest-Courier | Cuts deadhead miles and wait times by 30–50% during supply crunches, at the cost of a 15s UX delay. |
| **H3 Hexagonal Grid + Redis** | PostGIS `ST_DWithin` on Postgres | Redis H3 handles `100K–1M` GPS writes/sec in RAM; PostGIS would saturate disk IOPS on index updates. |
| **City-Partitioned Cells** | Global Monolithic Dispatch | Deliveries never cross cities; city partitioning gives linear horizontal scale and fault isolation. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you handle a courier losing cellular signal inside an underground parking garage during pickup?</summary>
Allow offline state transitions signed locally on the courier app with a timestamp (`PICKED_UP_OFFLINE`). When connectivity returns, sync with the server; use geofence history and restaurant tablet confirmation as corroborating signals.
</details>

<details>
<summary>2. What if a restaurant marks food "Ready" early or forgets to tap "Ready" altogether?</summary>
Treat restaurant "Ready" taps as noisy signals. Combine them with courier dwell-time telemetry (geofence entry -> exit) in the ML prep-time model, and down-weight restaurants with high tap-variance.
</details>

<details>
<summary>3. How do you prevent a single viral restaurant from starving dispatch for the rest of the neighborhood?</summary>
Enforce per-restaurant concurrency caps and isolate dispatch queues by restaurant tier or H3 sub-zone. If a restaurant has >20 waiting couriers, throttle new orders for that restaurant rather than draining all nearby couriers.
</details>

<details>
<summary>4. How would you support multi-restaurant bundled orders (e.g., dinner + dessert from two places)?</summary>
Model the bundle as a parent `checkout_order_id` with two child `fulfillment_orders`. Either assign one courier to a 2-pickup route (if restaurants are within 500m and prep times align) or split into two independent dispatches with synchronized ETA windows.
</details>

<details>
<summary>5. How do you test dispatch algorithm changes safely in production without ruining dinner rush?</summary>
Run **shadow mode** (compute new matches in parallel without sending offers) to compare predicted deadhead/ETA, then **switchback experiments** (alternating 30-minute time-city blocks between old and new algorithms) to avoid network interference effects between couriers.
</details>

---

## 17. Strong vs Weak Interview Answer
- **Weak:** "Store courier lat/lng in MySQL, query `WHERE lat BETWEEN ...` when an order comes in, and assign the closest driver." (Fails on write throughput, ignores kitchen prep time, ignores batching and supply-crunch degradation.)
- **Strong:** Separates high-frequency ephemeral GPS state (Redis H3 with TTL) from ACID order state (sharded SQL), uses windowed bipartite matching factoring in kitchen prep time, and explicitly addresses rainstorm supply crunches via radius shrinking and surge/load shedding.

---

## 18. Further Reading
- [Uber Engineering: H3 Hexagonal Hierarchical Spatial Index](https://www.uber.com/blog/h3/)
- [DoorDash Engineering: Next-Gen Dispatch & Routing](https://doordash.engineering/)
- [Google SRE Book: Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: Ride-Hailing Dispatch & ETA](./15-ride-hailing-dispatch-and-eta.md) | [Module Index](./README.md) | [Next: Hotel & Flight Booking Inventory](./17-hotel-and-flight-booking-inventory.md)
