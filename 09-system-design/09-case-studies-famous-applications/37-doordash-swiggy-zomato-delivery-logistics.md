# DoorDash / Swiggy / Zomato: Delivery Logistics (Real-World Case Study)

> How real-time food and hyperlocal delivery platforms ingest millions of courier GPS pings per second, run global batch-matching optimization with ML ETA prediction (Sibyl), and survive sudden dinner-rush and rainstorm order spikes.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [System Design Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Project Patterns](../../06-project-patterns/README.md) |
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
1. **Live Courier Location Tracking:** Ingest GPS pings every `5s` from millions of active couriers and stream live driver locations to consumers.
2. **ETA Prediction (Prep + Transit):** Predict merchant food-prep time, pickup parking/handover time, and road transit ETA before and after checkout.
3. **Real-Time Multi-Sided Dispatch:** Match orders to couriers (including **batched/stacked orders**—2 orders from nearby restaurants to 1 courier) to minimize total delivery time and courier idle time.
4. **Order State Machine & Inventory:** Guarantee idempotent checkout, payment authorization, merchant acceptance, and live menu/grocery item availability.

### Non-Functional Requirements
- **High-Throughput Geo-Telemetry:** Hundreds of thousands to millions of GPS pings/sec.
- **Low-Latency ML Inference:** `< 100 ms` for Sibyl ETA/dispatch predictions.
- **Correctness:** Zero double-charges or double-assigned orders (at-most-one active courier per delivery leg).
- **Scale Target (Illustrative):** 20M orders/day, 2M active couriers on shift, 50 candidate couriers evaluated per dispatch cycle.

---

## 2. Capacity Estimation (Worked Math)

> All figures below are **OUR DESIGN** illustrative estimates verified in `E:\Learning\SD-scratch\verify_33_39.py`.

### Assumptions
- **Orders:** 20M orders/day; 5x dinner/lunch peak factor; 10x–100x for New Year's Eve / Super Bowl / IPL finals + sudden rainstorms
- **Couriers:** 2M active couriers sending `64 B` GPS ping every `5s`
- **Dispatch Fan-Out:** 50 candidate couriers scored via Sibyl ML per order

### QPS & Bandwidth
| Metric | Average | 3x–5x Daily Peak | 10x Spike | 100x Extreme Spike |
| :--- | ---: | ---: | ---: | ---: |
| **Order Write QPS** | `231` | `1,157` (5x) | `2,315` | `23,148` |
| **GPS Ping QPS** | `400,000` | `1,200,000` (3x) | `4,000,000` | `40,000,000` |
| **Sibyl ETA Predictions/sec** | `11,574` | `57,870` (5x) | `115,741` | `1,157,407` |

- **GPS Ingestion Bandwidth:** $400,000 \times 64\text{ B} = \mathbf{24.41\text{ MB/s}} \rightarrow \mathbf{2.01\text{ TB/day}}$ raw telemetry.

---

## 3. API Design

```http
POST /v1/couriers/location
  Body: { "courier_id": "d_441", "lat": 12.9716, "lon": 77.5946, "ts": 1734270000 }
  -> 204 No Content

POST /v1/orders
  Headers: Idempotency-Key: <uuid>
  Body: { "merchant_id": "m_12", "items": [...], "payment_token": "..." }
  -> 201 Created { "order_id": "ord_991", "eta_minutes": 32 }

POST /v1/dispatch/offers/{offer_id}/accept
  Body: { "courier_id": "d_441" }
  -> 200 OK { "assigned": true }  // 409 Conflict if already claimed
```

---

## 4. Data Model & Storage Choices

| Data | Store | Key / Partitioning | Why |
| :--- | :--- | :--- | :--- |
| **Orders, Payments, Grocery Inventory** | **CockroachDB** (Distributed SQL) | `city_id` / `order_id` | ACID transactions, multi-AZ/region resilience, **Changefeeds -> Kafka** trigger Cadence workflows. |
| **Live Courier Geo-Index** | **Redis Geo / H3 In-Memory Shards** | `h3_res7_cell` (city-partitioned) | Sub-ms `GEORADIUS` / H3 k-ring queries for nearby couriers; 60s TTL auto-evicts offline drivers. |
| **Telemetry & Order Events** | **Apache Kafka** | `city_id` / `courier_id` | Absorbs 400K–1.2M GPS pings/sec; feeds Flink, Sibyl feature store, and consumer live-tracking. |
| **ML Feature Store (Online)** | **Redis** (gigascale feature cache) | `merchant_id`, `courier_id`, `h3_zone` | `< 2 ms` feature hydration (merchant prep backlog, live traffic speed) for Sibyl. |
| **Workflow Orchestration** | **Cadence / Temporal** | `order_id` | Durable long-running state machine (payment -> merchant ack -> dispatch -> delivery -> payout). |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    CR["Couriers (GPS / 5s)"] -->|"400K+ pings/s"| IG["Ingest Gateway"]
    IG --> K["Apache Kafka"]
    K --> GI["Geo-Index (Redis / H3)"]
    K --> FS["Flink Feature Aggregator"]
    FS --> RF["Redis Feature Store"]
    U["Consumer"] -->|"POST /orders"| OS["Order Service"]
    OS --> CDB[("CockroachDB")]
    CDB -->|"Changefeed"| K
    K --> WF["Cadence Workflow"]
    WF --> DP["Dispatch Optimizer"]
    DP -->|"1. Nearby Couriers"| GI
    DP -->|"2. Batch ETA"| SB["Sibyl ML Platform"]
    SB --> RF
    DP -->|"3. Push Offer"| CR
```
*Legend: GPS telemetry flows through Kafka into the H3/Redis Geo-Index and real-time Flink feature store. Orders commit to CockroachDB, triggering Cadence workflows and the Dispatch/Sibyl optimization loop.*

---

## 6. Deep Dives (Hardest Parts)

### Deep Dive 1: Global Batch-Matching Optimization vs. Greedy Dispatch
Greedy dispatch ("assign the closest idle courier right now") is locally optimal but globally terrible: it misses order **stacking/batching** and strands couriers in low-demand suburbs.
- **Windowed Bipartite / MIP Optimization:** Every `5–15s` per metro zone, Dispatch collects all unassigned ready/soon-ready orders and available couriers, and solves a **Mixed-Integer Programming (MIP) / Min-Cost Max-Flow** problem over a rolling horizon.
- **Cost Function:** Minimizes $\sum (\text{lateness penalty} + \text{courier deadhead miles} + \text{food-wait-on-shelf time})$, explicitly allowing **Order Batching** (1 courier picking up 2 orders from adjacent merchants heading in the same direction).

### Deep Dive 2: Sibyl ML Prediction Platform (`< 100 ms` Real-Time Inference)
ETA is not just Google Maps driving time! Total delivery time = `max(courier_to_merchant, merchant_prep_time) + parking_walk_time + merchant_to_consumer + dropoff_time`.
- **Real-Time Features:** Flink reads Kafka streams to compute live `merchant_orders_in_last_15min` (kitchen congestion!) and `h3_zone_avg_courier_speed` (rain/traffic slowdown), writing them to Redis.
- **Batch Inference:** Dispatch sends 1 batched RPC with 50 `(order, courier)` pairs to **Sibyl**, which fetches Redis features in one `MGET` and evaluates gradient-boosted trees / neural nets in `< 30 ms`.

### Deep Dive 3: CockroachDB Changefeeds + Cadence/Temporal Workflows
An order lifecycle spans 30–60 minutes with dozens of async failure modes (merchant rejects, courier cancels mid-route, payment capture).
- **Transactional Outbox via Changefeeds:** Order Service commits the order atomically to **CockroachDB**; CockroachDB **Changefeeds** stream row changes reliably into Kafka, starting a durable **Cadence/Temporal** workflow that survives server crashes, handles timers (e.g., "re-dispatch if courier doesn't accept in 30s"), and guarantees idempotent state transitions.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Stage | Order / GPS QPS | Key Architectural Shift |
| :--- | :--- | :--- |
| **1x (Baseline)** | `231` / `400K` | Single-region CockroachDB, Kafka, Redis Geo/H3, Sibyl ML. |
| **10x** | `2.3K` / `4M` | **Cell-based / City-sharded Dispatch:** Partition Kafka, Redis Geo, and Dispatch Optimizers strictly by `metro_city_id` (NYC never shares state with Bangalore). |
| **100x** | `23K` / `40M` | Adaptive GPS ping throttling (`5s -> 15s` when stationary or far from pickup); pre-filter candidates via H3 distance before Sibyl ML; dynamic surge/menu throttling. |
| **Multi-Region** | Global | Geo-partitioned CockroachDB (user/order rows pinned to regional clusters) + regional Kafka & Dispatch cells. |

---

## 8. Bottlenecks & Hot Spots

1. **Sudden Rainstorms / Dinner Rush:** Order volume spikes 5x–10x *while* courier supply drops (two-wheeled couriers log off in heavy rain), exploding MIP solver candidate combinations and kitchen prep times.
2. **Restaurant Tablet / POS Bottlenecks:** Popular cloud kitchens receive 100+ orders/min, timing out merchant acceptance workflows.
3. **GPS Ingestion Fan-Out:** Broadcasting live courier coordinates to millions of watching consumer apps simultaneously.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

### 10x & 100x Spike Simulation (`simulation, illustrative`)
- **Scenario:** Sudden monsoon rainstorm at 7:30 PM Friday + IPL/Super Bowl halftime drives **10x** order QPS (`2,315/s`) and **10x** consumer app refreshes ("where is my food?").
- **Without Protection:** MIP Dispatch solver times out (`> 15s`) trying to optimize huge backlogs -> orders sit unassigned -> consumers hammer refresh -> CockroachDB & Sibyl saturate.
- **With Protection:**
  1. **Dynamic Surge & Delivery-Radius Shrinking:** Automatically tighten max delivery radius (`8 km -> 3 km`) and disable low-margin long-distance restaurants to keep courier utilization high.
  2. **Graceful Degradation Ladder:**
     - *10x:* Increase GPS ping interval from `5s -> 15s` for idle couriers (`simulation, illustrative`: cuts GPS ingest by **66%**); switch consumer live-tracking from 1s push to `10s` polling.
     - *100x:* **Shed Sibyl deep ML scoring** and fall back to fast **H3-distance + historical average prep time** heuristic; switch Dispatch from global MIP solver to **bounded greedy-with-batching** (`< 50 ms` per zone); enable **busy-kitchen auto-throttling** and checkout virtual queue per city.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Mitigation & Recovery |
| :--- | :--- | :--- | :--- |
| **Sibyl ML Service Timeout** | Dispatch stalls | `p99 > 100 ms` circuit breaker | Fallback to Haversine/H3 road-speed heuristic + static merchant prep-time table. |
| **Redis Geo-Index Node Down** | Cannot find nearby couriers in a zone | Redis healthcheck | Failover to replica; rebuild missing H3 zone in `< 10s` from continuous Kafka GPS stream. |
| **CockroachDB Region/AZ Slow** | Checkout latency spikes | SQL `p99` / Raft commit lag | Leaseholder rebalancing across healthy AZs; idempotency keys prevent double orders on client retry. |
| **Courier Accepts Same Order Twice (Race)** | Double dispatch | Optimistic version conflict | Conditional SQL/Redis lock on `order_dispatch_state = 'OFFERED'` ensures **1** winner (`409` to others). |

---

## 11. Consistency & Correctness Choices

- **Order Creation, Payment & Dispatch Assignment:** **Strong ACID consistency** (CockroachDB + conditional state transitions) so two couriers are never assigned the same delivery leg and users are never double-charged.
- **Courier GPS Location & Live Map:** **Eventual consistency** (`1–5s` lag is fine for map pins; stale `> 60s` pings are ignored).
- **Grocery / Restaurant Menu Inventory:** **Optimistic / eventual** during browsing, **strongly checked** at checkout/merchant-confirmation with automatic substitution/refund flows.

---

## 12. Security & Abuse Prevention

- **GPS Spoofing (Fake Courier Locations):** Detect impossible speed jumps, mock-location OS flags, and cell-tower/Wi-Fi vs. GPS mismatches to block couriers gaming proximity dispatch.
- **Promo / Refund Abuse:** Real-time fraud scoring in checkout/support workflows using device fingerprints and graph links.

---

## 13. Observability & SLOs

- **SLOs:** Checkout Availability `99.99%`; Sibyl ETA `p99 < 100 ms`; Dispatch Assignment `< 30s` from order ready.
- **Key Metrics:** Assignment rate (%), courier utilization, MIP solver solve time, CockroachDB Changefeed lag, and ETA prediction error (`MAE` in minutes).

---

## 14. Cost & Efficiency

- **Order Batching (Stacking):** Combining 2 nearby orders onto 1 courier cuts per-order delivery cost by **25–40%** during dinner peaks.
- **Adaptive GPS Compression:** Sending deltas/adaptive intervals (every 5s when moving, 30s when stationary at restaurant) cuts mobile data and Kafka ingest costs by > 50%.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Dispatch Algorithm** | Rolling-window MIP + Sibyl ML | Simple nearest-driver greedy | Higher solver complexity, but dramatically better batching and lower lateness. |
| **Core Order DB** | CockroachDB + Changefeeds | Single-primary Postgres | Slightly higher write latency (`~10 ms` Raft), but native multi-AZ survival and zero-downtime scaling. |
| **Geo Index** | Redis + H3 hexagons | PostGIS `ST_DWithin` | In-memory H3/Redis handles 400K+ writes/sec effortlessly without disk/B-tree lock contention. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why use Uber H3 hexagons instead of raw lat/lon bounding boxes for courier search?</summary>

- **H3** partitions the globe into uniform hexagonal cells where every neighbor is equidistant (unlike squares, which have corner vs. edge distance distortion). Checking `kRing(merchant_h3, k=2)` is a constant-time integer set lookup in Redis, and H3 zones double as clean ML feature buckets for surge and traffic speed.

</details>

<details>
<summary>2. How do you prevent "ping-pong" where a courier rejects an offer and gets the exact same offer 5 seconds later?</summary>

- Track `(order_id, courier_id)` in a short-TTL Redis exclusion set (`REJECTED`) and include a rejection penalty in the MIP dispatch cost matrix so that courier isn't re-offered the same order unless pay/conditions change significantly.

</details>

<details>
<summary>3. What if a merchant takes 20 minutes longer than predicted to cook the food?</summary>

- **Just-In-Time (JIT) Dispatch:** Dispatch doesn't assign the courier at `t=0` if prep time is 25 minutes; it schedules the dispatch trigger for `t_ready - t_courier_travel`. If the merchant taps "delayed +15m" on their tablet (or ML detects prep backlog), Cadence reschedules/re-optimizes the courier to another nearby order so they don't sit idle.

</details>

<details>
<summary>4. How do you handle 400K+ GPS writes/sec without hammering CockroachDB?</summary>

- **Never write live GPS pings to CockroachDB!** GPS pings flow `Ingest -> Kafka -> Redis Geo (60s TTL)` for live dispatch and `Kafka -> S3/Snowflake` for historical route replay/analytics. CockroachDB only stores durable order state transitions.

</details>

<details>
<summary>5. During a sudden rainstorm, orders spike 5x and drivers log off. How do you prevent total system collapse?</summary>

- Combine **automated demand shaping** (shrinking delivery radius, dynamic delivery fees, temporarily hiding slow/distant merchants) with **compute shedding** (greedy fallback if MIP solver > 5s, adaptive GPS intervals) so remaining couriers stay productive and checkout remains `99.99%` available.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Store driver `(lat, lon)` in PostgreSQL, run `SELECT * FROM drivers ORDER BY distance LIMIT 1` on every order, and update the row every 5 seconds." (400K GPS `UPDATE`s/sec melts Postgres, and greedy nearest-driver ignores food prep time and batching.)
- **Strong Answer:** Separates **ephemeral high-velocity GPS telemetry** (Kafka -> Redis/H3) from **ACID order state** (CockroachDB + Changefeeds + Cadence), uses **JIT + windowed MIP dispatch** powered by **Sibyl ML** (`< 100 ms`), and applies **city-sharding + demand shaping + greedy fallback** under 10x/100x rainstorm spikes.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

| Category | Details |
| :--- | :--- |
| **DOCUMENTED** | - **DoorDash Dispatch** optimization engine and **Sibyl** real-time ML prediction platform (`< 100 ms` ETA/prep/transit predictions backed by Redis feature store) (DoorDash Engineering Blog, *Sibyl* & *Next-Gen Dispatch*, 2020–2023).<br>- **CockroachDB + Changefeeds -> Kafka -> Cadence** for transactional order/inventory state and durable workflow orchestration (DoorDash Engineering Blog, 2021–2023).<br>- **Apache Kafka** as central event bus across thousands of topics (DoorDash Engineering). |
| **INFERRED** | - H3 hexagonal cell partitioning in Redis Geo for `kRing` courier candidate lookup and adaptive GPS throttling under extreme spikes.<br>- Specific fallback from MIP solver to bounded greedy dispatch when zone backlog exceeds latency budget. |
| **OUR DESIGN** | - Complete illustrative capacity math (`20M orders/day`, `400K` avg / `40M` 100x GPS pings/sec, `57.9K` Sibyl predictions/sec at 5x dinner peak), API contracts, and 10x/100x rainstorm degradation ladder. |

---

## 19. Sources & Further Reading
- [DoorDash Engineering Blog](https://doordash.engineering/)
- [CockroachDB at DoorDash (Changefeeds & Cadence)](https://www.cockroachlabs.com/customers/doordash/)
- [Uber H3 Hexagonal Hierarchical Spatial Index](https://h3geo.org/)

---

**Navigation:** [Prev: 36 Tinder Swipe Matching & Geo-Shards](./36-tinder-swipe-matching-and-geo-shards.md) | [Module Index](./README.md) | [Next: 38 ChatGPT LLM Serving & RAG at Scale](./38-chatgpt-llm-serving-and-rag-at-scale.md)
