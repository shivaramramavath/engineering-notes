# Ride-Hailing Dispatch & ETA (Classic System Design Problem)

> Ephemeral geospatial state machine (H3/S2 spatial cells) ingesting 500k–1M driver location pings/sec, using batched road-graph ETA scoring and atomic compare-and-swap matching to prevent double-booking during rush-hour and NYE surges.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [Geospatial Indexing (H3/QuadTree)](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Distributed Transactions & Locks](../../06-project-patterns/README.md) |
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
- **Real-time Driver Location Ingestion:** Track millions of active drivers updating GPS coordinates every ~4 seconds.
- **Nearby Driver Lookup & ETA:** Show nearby cars on the rider's map and compute accurate road-network ETA (not straight-line Haversine distance!).
- **Ride Matching (Dispatch):** Match a rider's trip request to an optimal available driver, handle driver accept/decline/timeout, and guarantee **at most one** active trip per driver.
- **Trip Lifecycle & Dynamic Pricing:** Track `REQUESTED -> OFFERED -> ACCEPTED -> ARRIVED -> IN_PROGRESS -> COMPLETED`, plus supply/demand surge pricing per spatial cell.

### Non-Functional Requirements
- **High write throughput on ephemeral state:** 500k–1M location updates/sec; locations older than 60 s are stale (do not persist every GPS ping to an ACID SQL row!).
- **Low dispatch latency:** Match offer sent within 1–2 seconds; location updates reflected in < 1 second.
- **Strong consistency on Trip State:** A driver must never be double-booked to two riders simultaneously.

### Clarifying Questions to Ask
1. *Single-city or global?* (Global, **partitioned strictly by city/geo-region**—trips never cross continents!)
2. *Greedy nearest-driver matching or batched marketplace matching?* (Discuss **batched matching** over a 2–5 s window per geo-cell—it yields globally better ETAs than greedy first-come-first-served!)

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (illustrative):**
- **Active online drivers:** 2,000,000 (2M)
- **Location update interval:** 4 seconds (when online/driving)
- **Daily completed rides:** 20,000,000 (20M)
- **Peak factor:** 2x for driver pings; 5x for ride requests (rush hour / New Year's Eve)
- **ETA calls per ride request:** ~20 (candidate drivers scored per match + rider app map refreshes)

**Worked Calculations:**
- **Driver Location Ingestion QPS:**
  - **Average:** $2{,}000{,}000 \div 4\text{ s} = 500{,}000\text{ updates/s}$
  - **Peak (2x):** $1{,}000{,}000\text{ updates/s}$
  - **10x / 100x Spike:** 10M / 100M updates/s (or adaptive ping throttling)
- **Ride Request QPS:**
  - **Average:** $20{,}000{,}000 \div 86{,}400 \approx 231\text{ req/s}$
  - **Peak (5x):** $\approx 1{,}157\text{ req/s}$
- **ETA Routing Engine QPS (Peak):**
  $$1{,}157 \times 20 \approx 23{,}148\text{ ETA calculations/s}$$
- **In-Memory Location Store Size:**
  - $2{,}000{,}000\text{ drivers} \times 200\text{ B} \approx 400\text{ MB}$ (fits effortlessly in RAM across regional shards!)

---

## 3. API Design

- **Driver Ping (`POST /v1/drivers/location` or persistent gRPC/QUIC stream):**
  `{driver_id, lat, lng, bearing, speed_mps, ts, status: "AVAILABLE"}`
- **Request Ride (`POST /v1/trips` + `Idempotency-Key`):**
  `{rider_id, pickup: {lat, lng}, dropoff: {lat, lng}, product: "STANDARD"}`
- **Driver Offer Response (`POST /v1/offers/{offer_id}/respond`):**
  `{driver_id, action: "ACCEPT" | "DECLINE"}`

---

## 4. Data Model & Storage Choices

1. **Ephemeral Spatial Index (In-Memory — Redis 8 / Custom Stateful Geo-Shard per City):**
   - Keyed by **H3 Hexagonal Cell** (e.g., Resolution 8 or 9, ~0.1–0.7 $\text{km}^2$).
   - Stores `{driver_id -> (lat, lng, bearing, status, updated_at)}` with a **30–60 s TTL** so crashed/offline drivers auto-evict.
   - *Why H3 hexagons over GeoHash/QuadTree?* Every neighbor of a hexagon is equidistant (no diagonal corner distortion), making $k$-ring expansion (`kRing(cell, 1..3)`) uniform!
2. **Trip State Machine DB (Sharded PostgreSQL 18 / Spanner / CockroachDB, sharded by `city_id` / `trip_id`):**
   - Strong ACID transactions + `status` compare-and-swap for `drivers.current_trip_id` and `trips.status` to prevent double-booking.
3. **Location History / Telemetry (Kafka -> ClickHouse / S3 Parquet):**
   - Async append-only stream for fraud detection, ML ETA training, and trip route replay.

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    DRV["Driver App (4s GPS)"] -->|"gRPC / QUIC"| LOC["Location Ingest Service"]
    LOC -->|"Map-Match + Update H3 Cell"| GEO["In-Memory Geo-Index (H3 Sharded)"]
    LOC -->|"Async Stream"| K["Kafka 4.0 (Telemetry & ML)"]
    RDR["Rider App"] -->|"POST /v1/trips"| DISP["Dispatch & Matching Service"]
    DISP -->|"1. k-Ring Query"| GEO
    DISP -->|"2. Batch ETA Matrix"| ETA["Road-Graph ETA Engine (Contraction Hierarchies)"]
    DISP -->|"3. Atomic Lock & State"| TDB["Trip & Driver State DB (ACID)"]
    DISP -->|"4. Push Offer"| PUSH["WebSocket / Push Gateway"]
    PUSH -->|"Accept/Decline"| DRV
```

*Legend: Driver GPS pings update an in-memory H3 spatial index (and stream asynchronously to Kafka). Dispatch queries k-ring neighbor cells, scores candidates via a road-graph ETA engine, and atomically claims a driver in the ACID Trip DB before pushing the offer.*

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Road-Graph ETA Engine (Why Straight-Line Fails)
- A driver 200 meters away across a river or on a one-way highway going the opposite direction might take **12 minutes**, while a driver 800 meters behind takes **2 minutes**.
- **Solution:**
  1. **Map-Matching:** Snap noisy GPS `(lat, lng, bearing)` onto the nearest road segment using a Hidden Markov Model (HMM).
  2. **Contraction Hierarchies (CH) / Customizable Route Planning (CRP):** Precompute shortcut edges on the road graph so shortest-path + live-traffic-weighted ETA queries run in **< 1 ms** (and a 1-to-N distance matrix for 20 candidate drivers runs in ~2 ms!).
  3. **Live Traffic Overlay:** Kafka stream aggregates anonymous driver speeds per road segment every 30 s to update edge weights in CRP.

### 6.2 Batched Marketplace Matching & Atomic Driver Claim
- **Batched Matching:** Instead of greedily assigning Rider A to the closest driver 100 ms before Rider B requests a better-aligned trip, collect open requests and available drivers in a **2–5 second window** per city/zone and solve a **bipartite min-cost matching** (Hungarian / min-cost max-flow) optimizing global pickup ETA.
- **Preventing Double-Booking:** When Dispatch offers a trip to `driver_42`, it executes an atomic conditional update in the Trip/Driver State DB (or Redis Lua + DB CAS):
  `UPDATE driver_state SET status='OFFERED', active_trip_id=:trip_id WHERE driver_id=42 AND status='AVAILABLE'`
  Only **one** dispatch worker can win this CAS; the offer has a **15-second TTL** before reverting `driver_42` to `AVAILABLE`.

### 6.3 Surge Pricing Without Oscillation
- Compute `(demand_requests / available_drivers)` per H3 cell smoothed over a 2-minute sliding window and spatially smoothed across neighboring hexagons so prices don't jump 3x across a single street block.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Peak Load | Architecture Changes |
| :--- | :--- | :--- |
| **1x** | 1M pings/s | In-memory H3 geo-shards per metro, CRP ETA cluster, sharded Postgres per city. |
| **10x** | 10M pings/s | **Adaptive GPS ping intervals** (4 s when `IN_TRIP`, 15–30 s when `IDLE/AVAILABLE` in low-demand areas); edge-terminated QUIC/gRPC streams. |
| **100x** | 100M pings/s | **Strict Cell-Based City Isolation**—every metro area is a self-contained deployment cell (Geo-Index + Dispatch + ETA + Trip DB). Zero cross-city shared state! |
| **Multi-Region** | Global | Route each city to its **nearest regional cluster** (active-active globally, active-passive/failover per city). Cross-region latency is irrelevant because rides are strictly local. |

---

## 8. Bottlenecks & Hot Spots

1. **Airport / Stadium / Concert Surge:** 10,000 riders open the app at LAX or Taylor Swift concert exit in the exact same H3 cell.
   - **Fix:** **H3 Dynamic Sub-Sharding** + **Virtual Queue (FIFO Staging Lot)** for airports—drivers wait in a logical queue rather than scanning 5,000 drivers in one H3 key.
2. **ETA Matrix Explosion:** Scoring 500 drivers for 1,000 simultaneous riders = 500k routes/sec.
   - **Fix:** Two-stage filtering: (1) H3 k-ring + Haversine pre-filter narrows to top **20** candidates, (2) **batched 1-to-20 CRP matrix** computes exact road ETA.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **New Year's Eve (00:15 AM) / Sudden Rainstorm (10x–20x Ride Requests):**
  - **Defense:**
    1. **Shed Non-Critical Reads:** Disable "nearby cars moving smoothly on rider map" animations (switch from 4 s live updates to static cached/15 s snapshots) to cut read fanout 10x.
    2. **Widen Batching Window:** Increase matching batch window from 2 s -> 5 s to improve match efficiency and reduce Trip DB churn.
    3. **Surge & Admission Control:** Apply surge pricing + graceful `429 Retry-After` with jitter on `POST /v1/trips` if city dispatch queue depth exceeds SLA, **protecting active `IN_PROGRESS` trips** above all else!
- **Reconnect Storm after Cellular Dead Zone:**
  - **Defense:** Driver app buffers nothing for old locations—always send *only the latest* GPS coordinate (`drop stale pings > 10s`), with jittered gRPC reconnect.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Geo-Index shard crashes** | Drivers in that city temporarily invisible | Heartbeat miss | Drivers re-ping every 4 s! A fresh in-memory shard **self-heals 100% of driver locations within 4–8 seconds**—no disk recovery needed! |
| **Driver loses signal during `OFFERED`** | Rider waits 15 s | Offer TTL expires | Driver reverted to `AVAILABLE` (or `OFFLINE` if no pings for 30 s); Dispatch immediately offers trip to next-best candidate. |
| **ETA service overloaded** | Matching slows down | ETA p99 > 200 ms | Fallback to **cached cell-to-cell historical ETA table** + Haversine speed heuristic until CRP recovers. |
| **Dispatch worker crashes mid-match** | Trip stuck in `REQUESTED` | Trip lease / watchdog timer (5 s) | Watchdog re-enqueues `REQUESTED` trip; `Idempotency-Key` prevents duplicate trips. |

---

## 11. Consistency & Correctness Choices

- **Ephemeral Spatial State (Eventual, 4 s):** Driver coordinates in H3 are soft state; losing them for 4 seconds is self-healing.
- **Transactional Trip State (Strong ACID):** Trip creation, driver claiming (`OFFERED`), and payment capture require strict serializability/CAS so two riders never get the same car.

---

## 12. Security & Abuse Prevention

- **GPS Spoofing (Fake Location Apps):** Drivers spoof GPS to sit at airport queues or fake long trips.
  - **Mitigation:** Cross-check GPS velocity/acceleration against road-graph physics, cell-tower/Wi-Fi triangulation, and device attestation (Play Integrity / App Attest).
- **Idempotent Payments & Trip State:** Guard all state transitions with monotonic state machines (`IN_PROGRESS` cannot jump back to `REQUESTED`).

---

## 13. Observability & SLOs

- **SLOs:** Location ingest availability $\ge 99.99\%$; Match-to-offer latency p95 < 2 s; ETA accuracy (MAE) < 1.5 min.
- **Key Metrics:** Unfulfilled request rate (supply shortage vs system error), offer acceptance rate, driver location staleness p99.

---

## 14. Cost & Efficiency

- **Dominant Cost:** Mobile cellular/server network for 1M pings/sec + ETA compute + Push/WebSocket gateways.
- **Optimizations:**
  - Binary **Protobuf over gRPC/QUIC** (cuts GPS payload from ~300 B JSON to ~40 B).
  - **Adaptive ping rate:** 4 s when moving/on-trip, 20 s when parked/idle.
  - **In-memory soft state** for H3 index eliminates expensive SSD/DB writes for 1M GPS pings/sec!

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why Chosen / Trade-Off |
| :--- | :--- | :--- |
| **H3 Hexagonal Grid** | GeoHash / QuadTree | Uniform 6-neighbor distance; cleaner surge-pricing and $k$-ring expansion. |
| **In-Memory Soft State (Geo-Index)** | Persisting every GPS ping in SQL/DynamoDB | Saves 1M DB writes/sec; self-heals in 4 seconds from driver pings. |
| **Batched Bipartite Matching** | Greedy immediate match | Improves global ETA and driver utilization by 10–15% at the cost of a 2–5 s matching delay. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why not store driver locations in PostgreSQL with PostGIS?</summary>

- **Answer:** 500k–1M writes/sec of constantly mutating coordinates causes catastrophic B-tree/GiST index write amplification and vacuum/WAL bottlenecks in Postgres. Driver locations are **ephemeral soft state**—storing them in an in-memory H3 spatial index (and streaming asynchronously to Kafka for history) is 100x faster and cheaper.
</details>

<details>
<summary>2. How do you handle a driver driving through a 3-minute tunnel with zero GPS?</summary>

- **Answer:** **Dead reckoning + Map-matching:** Keep the driver's last known road segment, speed, and bearing, and project their estimated position along the tunnel road edge. Mark confidence as `LOW` and extend the eviction TTL slightly for `IN_TRIP` drivers so they aren't marked offline mid-ride.
</details>

<details>
<summary>3. How do you design the "car icons moving smoothly" on the rider's screen without melting the backend?</summary>

- **Answer:** Do **not** stream raw 4 s updates of all 50 nearby cars to every idle rider! Send a snapshot of the nearest 8–10 drivers + their **projected route/heading** every 10–15 seconds (and interpolate movement smoothly on the client!). Only stream high-frequency 2–4 s updates for the **single matched driver** once a ride is `ACCEPTED`.
</details>

<details>
<summary>4. What happens if 10,000 concert-goers request a ride at the exact same second in one H3 cell?</summary>

- **Answer:** Use **spatial cell-based rate limiting + virtual queue**, widen the matching batch window to 5 s, and shed idle rider map-refresh polling (`429` / cached map) so 100% of compute goes to matching and active trips.
</details>

<details>
<summary>5. How do you guarantee a driver isn't offered two rides at the same time if two Dispatch workers run concurrently?</summary>

- **Answer:** Atomic **Compare-And-Swap (CAS)** on `driver_state` (`WHERE status = 'AVAILABLE'`) in the ACID Trip/Driver DB (or single-threaded city-cell actor). Only the winning worker proceeds to push the offer.
</details>

---

## 17. Strong vs Weak Interview Answer

| Aspect | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Location Storage** | "Update `drivers` table in SQL every 4s and query `WHERE distance < 5km`." | **In-memory H3 spatial index** (soft state, 30s TTL, self-heals in 4s) + async Kafka for history. |
| **ETA & Matching** | "Use Haversine distance to pick the closest driver." | **Map-matched road-graph ETA (CRP/CH)** + **2–5s batched bipartite matching** + **atomic CAS** to prevent double-booking. |
| **Spikes (NYE)** | "Auto-scale servers." | **City-isolated cells**, shed idle map animations, widen batch window, protect `IN_PROGRESS` trips. |

---

## 18. Further Reading
- [Uber H3: Hexagonal Hierarchical Spatial Index](https://h3geo.org/)
- [Customizable Route Planning (CRP) — Delling et al.](https://www.microsoft.com/en-us/research/publication/customizable-route-planning-in-road-networks/)

---

**Navigation:** [Prev: Live Streaming & Low-Latency Chat](./14-live-streaming-and-low-latency-chat.md) | [Module Index](./README.md) | [Next: Food Delivery & Courier Matching](./16-food-delivery-and-courier-matching.md)
