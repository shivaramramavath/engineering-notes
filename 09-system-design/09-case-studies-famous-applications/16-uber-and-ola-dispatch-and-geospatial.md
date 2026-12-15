# Uber & Ola: Dispatch & Geospatial Matching (Real-World Case Study)

> Real-time ride-hailing dispatch engine ingesting millions of GPS pings per second into an H3 hexagonal spatial index, performing city-sharded bipartite driver-rider matching, dynamic surge pricing, and exactly-once trip state transitions.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Module Index](./README.md), [WhatsApp & Telegram Messaging](./15-whatsapp-and-telegram-messaging.md), [SD Conventions](../SD_CONVENTIONS.md) |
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
- **Driver Location Ingestion:** Drivers stream `(lat, lng, bearing, speed)` every few seconds while online.
- **ETA & Fare Quote:** Rider opens app, sees nearby cars + upfront price (including surge) + ETA.
- **Dispatch & Matching:** Match riders with optimal drivers (not always closest straight-line—fastest road-network ETA / batch optimization) without double-assigning a driver.
- **Trip Lifecycle:** `REQUESTED -> OFFERED -> ACCEPTED -> ARRIVED -> IN_PROGRESS -> COMPLETED`.

### Non-Functional Requirements (`OUR DESIGN`)
- **Write-Heavy Ingestion:** Millions of ephemeral location writes/sec vs much lower trip-creation QPS.
- **Latency:** Location update ack `< 50 ms`; match decision `< 2–5 s`; ETA quote `< 200 ms`.
- **Correctness:** A driver can never be double-booked onto two concurrent trips.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative (`OUR DESIGN`)** for a global ride-hailing platform, verified in Python.

**Assumptions:**
- Active online drivers: `5M`
- Driver GPS ping interval: every `4 s`
- Rides completed per day: `30M`

**Calculations:**
- **Driver Location Write QPS:**
  `5,000,000 / 4 s = 1,250,000 location writes/sec`
  - **10x Spike (High-Frequency 0.5s tracking or global peak):** `12,500,000 writes/sec`
- **Ride Request QPS (Avg):** `30,000,000 / 86,400 s = 347 QPS`
  - Peak (5x rush hour): `1,736 QPS`
  - **100x Local Spike (NYE Midnight / Stadium Concert Exit):** `34,722 QPS` concentrated in a *single* city cell!

---

## 3. API Design

```http
PUT /v1/drivers/me/location
{ "lat": 37.7749, "lng": -122.4194, "bearing": 90, "ts_ms": 1765810800000 }
-> 204 No Content
```

```http
POST /v1/trips/request
Idempotency-Key: <rider-request-uuid>
{ "pickup": { "lat": 37.775, "lng": -122.418 }, "dropoff": { "lat": 37.789, "lng": -122.401 }, "quote_id": "q_991" }
-> 202 Accepted
{ "trip_id": "t_7721", "status": "MATCHING" }
```

---

## 4. Data Model & Storage Choices

| Data Domain | Store (`DOCUMENTED` / `OUR DESIGN`) | Why |
| :--- | :--- | :--- |
| **Geospatial Driver Index** | **In-Memory H3 Index** (sharded by City / H3 parent cell via **Ringpop**) (`DOCUMENTED` Uber H3 + Ringpop) | Ephemeral state (TTL ~15 s); RAM-only lookup gives sub-ms `kRing` neighbor queries. |
| **Trip State & Ledger** | **Schemaless / Docstore / CockroachDB / Spanner** (`DOCUMENTED` Uber Schemaless/Docstore) | Append-only / strongly consistent state transitions with idempotency keys. |
| **Location History & Surge Stream** | **Kafka + Flink** (`DOCUMENTED`) | Real-time supply/demand aggregation per H3 cell for surge pricing & ETA ML models. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Driver["Driver App (GPS 4s)"] -->|Location Ping| Ingest["Location Ingest (gRPC/HTTP3)"]
    Ingest -->|Map lat/lng to H3| GeoIdx["City-Sharded H3 Index (Ringpop)"]
    Ingest -.->|Async Stream| Kafka["Kafka -> Flink Surge & ETA"]
    Rider["Rider App"] -->|Request Ride| Dispatch["DISCO Dispatch Service"]
    Dispatch -->|1. kRing Query| GeoIdx
    Dispatch -->|2. Road-Graph ETA| Routing["OSRM / Routing Engine"]
    Dispatch -->|3. Bipartite Match & Lock| TripDB["Trip Ledger (ACID/Optimistic Lock)"]
    Dispatch -->|4. Push Offer| Driver
```

*Legend: Location pings stay in RAM (H3) and Kafka; trip matching uses road-network ETAs and atomic driver locks in Trip Ledger.*

---

## 6. Deep Dives (Hardest Parts)

### A. Why H3 Hexagons Over Geohash or S2? (`DOCUMENTED` — Uber H3, 2018)
- **Geohash:** Rectangular grid has edge/corner distortion (diagonal neighbors are `√2` farther than orthogonal neighbors) and fails near the antimeridian/poles.
- **H3 (Hexagonal Hierarchical Spatial Index):** Every hexagon has **6 equidistant neighbors** (`kRing(1)` = 7 cells, `kRing(2)` = 19 cells). This makes radius queries, smoothing surge pricing across adjacent neighborhoods, and movement tracking uniform and distortion-minimal.

### B. City-Sharded Stateful Dispatch & Ringpop (`DOCUMENTED` — Uber DISCO & Ringpop)
Location and dispatch are naturally **geographically partitioned**: a driver in San Francisco never matches a rider in Tokyo.
- **Ringpop:** Uses **SWIM gossip** + **consistent hashing** to shard cities/regions across stateful dispatch nodes so each city's supply & demand live in local RAM.
- **Batch Bipartite Matching (not greedy):** Instead of greedily assigning the single closest car the instant a rider taps "Request", DISCO buffers requests in a short window (e.g., 2–5 s) and solves a **minimum-cost bipartite matching** problem over `(drivers × riders)` using actual **road-network ETA** (accounting for one-way streets, highways, and rivers).

### C. Preventing Driver Double-Booking (`OUR DESIGN`)
Two concurrent dispatch workers might pick the same free driver.
- **Atomic Lease / CAS:** When offering a trip to `driver_id`, the Dispatch Service executes an atomic compare-and-swap (`SET driver_lock:{id} trip_id NX EX 15` or conditional SQL update `WHERE status = 'AVAILABLE' AND version = v`). Only the winner sends the push offer to the driver.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Bottleneck | Architectural Evolution |
| :--- | :--- | :--- |
| **1x** | PostGIS `ST_DWithin` DB queries | Move active driver locations to **Redis GEO / in-memory H3**. |
| **10x** | Global index contention & greedy matching | **City-sharded Ringpop** stateful workers + **batch bipartite matching** + road-graph ETA caching. |
| **100x** | Single-city mega-hub (e.g., NYC/Delhi) | Sub-shard mega-cities by **H3 Resolution 4–5** super-cells; regional active-active DCs (US, EU, APAC). |

---

## 8. Bottlenecks & Hot Spots

1. **Stadium Concert Exit / Airport Queue (100x Local Spike):** 50,000 riders open the app in the same `0.5 km²` H3 cell simultaneously.
   - *Mitigation:* Pre-compute & cache **upfront ETA/surge grids** per H3 cell (1-second TTL) so 50,000 riders opening the app read a cached cell quote rather than triggering 50,000 routing calculations!
2. **Tunnel / Urban Canyon GPS Drift:** Driver GPS jumps across a river, causing wild ETA/surge miscalculations.
   - *Mitigation:* Kalman filter / map-matching snapping GPS pings to the road network.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Spike (Sudden Rainstorm Across a Metro):**
  - **Adaptive Ping Throttling:** Server instructs idle drivers to slow GPS pings from `4 s` to `10–15 s` via response headers, cutting location write QPS by `3x` while keeping active trip drivers at `2–4 s`.
  - **H3 Surge Caching:** Upfront price/ETA estimates are served from H3-cell caches rather than per-request routing calls.
- **100x Spike (NYE Midnight / Mega-Event):**
  - **Degrade Road-Graph ETA to Haversine/Cached Matrix:** If the OSRM/routing engine saturates, fall back to pre-computed H3-to-H3 travel-time lookup tables + straight-line multiplier for candidate filtering.
  - **Rider Queueing / Backpressure:** Shed "browse map car animations" (map car icons) first, preserving actual `POST /v1/trips/request` dispatch calls.

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **City Dispatch Shard Crashes** | 1 city / sub-region | SWIM gossip / health check | Ringpop rehashes city to healthy peer; drivers' next 4s GPS ping repopulates H3 RAM immediately! |
| **Routing / ETA Engine Overload** | Quote & match latency | p99 > 200 ms | Fall back to cached H3-to-H3 travel-time matrix. |
| **Push Notification Delay** | Driver misses 15s offer | Ack timeout | Automatically release `driver_lock` after TTL and re-match rider to next best driver. |

---

## 11. Consistency & Correctness Choices

- **Driver Locations:** Ephemeral, eventual consistency (`4 s` staleness is fine).
- **Trip State & Payments:** Strong ACID consistency + idempotency keys (`WHERE idempotency_key = ...`) so network retries never create duplicate rides or double charges.

---

## 12. Security & Abuse Prevention

- **GPS Spoofing Detection:** Cross-check GPS velocity (`distance / dt`), cell-tower/Wi-Fi triangulation, and impossible teleports to block fake-GPS bonus fraud.
- **Surge Manipulation:** Smooth surge across neighboring H3 cells and require minimum sample thresholds so a few drivers logging off simultaneously cannot artificially spike prices.

---

## 13. Observability & SLOs

- **SLOs:** Location ingest `< 50 ms` p95; Match time `< 5 s` p95; Trip ledger `99.999%` durability.
- **Key Metrics:** Unfulfilled request rate (supply/demand gap), H3 cell hot-spot skew, driver offer acceptance rate.

---

## 14. Cost & Efficiency

- **RAM-Only Ephemeral Index:** Storing only active drivers (`5M × ~100 B = 500 MB`) in H3 RAM avoids massive SSD write wear from `1.25M` writes/sec.
- **Adaptive GPS Polling:** Reducing ping rate for stationary/idle drivers saves mobile battery and `30–50%` ingest bandwidth.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Spatial Index** | **Uber H3 (Hexagons)** | Geohash or Google S2 | Slightly more complex library than Geohash, but uniform 6-neighbor adjacency eliminates diagonal distortion. |
| **Matching Strategy** | **Batch Bipartite (2–5 s window)** | Greedy Nearest-First | Adds 2–5 s wait, but significantly reduces global average pickup ETA across the city. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why is a 500 MB in-memory index so resilient if a dispatch server crashes and loses RAM?</summary>

Because active driver locations have a 15-second TTL anyway! Every online driver sends a fresh GPS ping every 4 seconds. When a Ringpop shard fails over to a backup node, the in-memory H3 index rebuilds itself organically within 4–8 seconds from incoming driver pings—no expensive DB recovery needed.
</details>

<details>
<summary>2. Why can't you just use straight-line (Haversine) distance for matching?</summary>

A driver 200 meters away across a river or on the opposite side of a divided highway might take 12 minutes to reach the pickup, whereas a driver 800 meters away on the same street takes 2 minutes. H3 `kRing` filters candidates quickly, then the Routing Engine computes true road-network ETA for the top ~10–20 candidates.
</details>

<details>
<summary>3. How do you handle a driver going through a 2-minute tunnel with zero GPS signal during an active trip?</summary>

Dead reckoning / map-matching: the server and client extrapolate position along the active route polyline using last known speed/bearing and road speed limits, and gracefully resume live GPS once the driver exits.
</details>

<details>
<summary>4. What happens if two riders at an airport terminal request a ride at the exact same millisecond and only 1 driver is nearby?</summary>

Batch bipartite matching + atomic driver lock (`SET NX` / CAS). Only one rider's trip acquires the lock on `driver_id`; the other rider stays in the next 2-second matching batch or receives a "No drivers available / high demand" response.
</details>

<details>
<summary>5. How do you prevent a mega-city like Tokyo or NYC from overwhelming a single Ringpop shard?</summary>

Split mega-cities into multiple H3 parent-cell partitions (e.g., Resolution 4/5 hexes) with an overlap/border query protocol for riders near a partition boundary.
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Store driver `(lat, lng)` in PostgreSQL/PostGIS and run `ORDER BY distance LIMIT 1`." (PostGIS melts under `1.25M` writes/sec, greedy matching causes suboptimal pickups, and straight-line distance ignores rivers/highways.)
- **Strong Answer:** Separates **ephemeral H3 in-memory spatial index** (`1.25M writes/s`) from **ACID Trip Ledger** (`347–1.7k QPS`), uses **Ringpop city sharding**, **batch bipartite matching** with **road-graph ETA**, and **H3-cell cached quotes + adaptive ping throttling** under 10x–100x stadium/NYE spikes.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - **H3 Hexagonal Spatial Index:** Uber Engineering (open-sourced 2018, `https://h3geo.org/`).
  - **DISCO & Ringpop:** Uber Engineering Blog (consistent hashing + SWIM gossip for stateful dispatch).
  - **Schemaless / Docstore & Kafka/Flink:** Uber Engineering Blog.
- **INFERRED:**
  - Exact bipartite batch window (`2–5 s`), exact adaptive ping throttling intervals under surge.
- **OUR DESIGN:**
  - Illustrative `5M` drivers / `1.25M writes/s` / `30M rides/day` math and 10x/100x stadium-exit degradation path.

---

## 19. Sources & Further Reading

- Uber Engineering — [H3: Uber's Hexagonal Hierarchical Spatial Index (2018)](https://www.uber.com/blog/h3/)
- Uber Engineering — [Ringpop & DISCO Architecture](https://www.uber.com/blog/engineering/)

---

**Navigation:** [Prev: WhatsApp & Telegram Messaging](./15-whatsapp-and-telegram-messaging.md) | [Module Index](./README.md) | [Next: Airbnb & Booking Inventory Search](./17-airbnb-and-booking-inventory-search.md)
