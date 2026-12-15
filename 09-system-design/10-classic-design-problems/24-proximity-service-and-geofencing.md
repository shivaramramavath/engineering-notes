# Proximity Service & Geofencing (Classic System Design Problem)

> Design a high-throughput geospatial discovery and real-time geofencing platform supporting nearby POI search, live moving-object tracking, and instant entry/exit triggers at millions of location pings per second.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [System Design Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Project Patterns](../../06-project-patterns/README.md) |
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
- **Nearby POI Search:** Given `(lat, lon, radius_m, filters)`, return Points of Interest (restaurants, chargers, stores) sorted by distance.
- **POI Management:** Create, update, delete POIs (low write rate, changes visible within seconds/minutes).
- **Live Location Ingestion:** Track millions of moving entities (drivers, couriers, opted-in users) sending periodic GPS pings.
- **Geofencing Triggers:** Detect `ENTER`, `EXIT`, and `DWELL` events when a moving entity crosses arbitrary polygon or circular geofences, firing downstream webhooks/notifications.

### Non-Functional Requirements
- **Read Latency:** Nearby search p99 `< 50 ms`.
- **Write Throughput:** Millions of location pings/sec; geofence evaluation lag `< 2 seconds`.
- **Availability:** `99.99%` for read/search and location ingestion.
- **GPS Jitter Resilience:** Avoid flapping (`ENTER -> EXIT -> ENTER`) when a device hovers near a geofence boundary.

---

## 2. Capacity Estimation (Worked Math)

### Assumptions (Illustrative)
- **POIs:** 50M static POIs globally; 512 bytes per full record, 64 bytes per spatial index entry.
- **Search Reads:** 50,000 QPS average, 200,000 QPS peak (4x).
- **Moving Entities:** 20M concurrent active movers pinging every 5 seconds at peak.

### Worked Math
- **POI Storage:**
  $$50 \times 10^6 \times 512\text{ B} = 25.6\text{ GB}$$
  Fits easily on a single database primary (with read replicas), though spatial indexing is best kept in RAM.
- **Spatial Index RAM:**
  $$50 \times 10^6 \times 64\text{ B} = 3.2\text{ GB}$$
  The entire global POI spatial index fits in **3.2 GB of RAM**!
- **Location Write QPS:**
  $$\frac{20 \times 10^6\text{ movers}}{5\text{ s}} = 4{,}000{,}000\text{ writes/s}\text{ (4M QPS)}$$
  - **10x Spike:** 40M writes/s.
  - **100x Spike:** 400M writes/s.
- **Geohash Cell Sizes (Reference):**
  - Precision 6: $\approx 1.2\text{ km} \times 0.61\text{ km}$ (good for city-block / neighborhood search).
  - Precision 7: $\approx 153\text{ m} \times 153\text{ m}$ (good for dense urban / geofence pre-filtering).

---

## 3. API Design

```text
GET /v1/places/nearby?lat=37.7749&lon=-122.4194&radius_m=1500&category=cafe&limit=20
Response: 200 OK
{ "places": [ { "id": "poi_99", "name": "Blue Bottle", "distance_m": 142, "lat": 37.775, "lon": -122.418 } ] }

POST /v1/locations/ping
Body: { "entity_id": "drv_42", "lat": 37.7749, "lon": -122.4194, "accuracy_m": 8, "ts_ms": 1765800000100 }
Response: 202 Accepted
```

---

## 4. Data Model & Storage Choices

| Data | Storage Choice | Why |
| :--- | :--- | :--- |
| **Static POI Metadata** | PostgreSQL 18 + PostGIS (Read Replicas) | Rich relational filtering (`open_now`, `rating`), ACID updates, 25.6 GB easily fits in shared buffers. |
| **POI Spatial Index** | In-Memory Quadtree / H3 / Redis 8 GEO | 3.2 GB total; serves 200k+ QPS at `< 5 ms` without hitting disk. |
| **Live Mover Locations** | Sharded In-Memory Grid (Redis / Custom Go/Rust) | Ephemeral (TTL 60s); 4M writes/sec cannot go to disk-backed B-trees. |
| **Location Stream & Geofence State** | Kafka 4.0 + Flink (or Tile38) | Stateful stream processing tracks previous state (`INSIDE` / `OUTSIDE`) per `(entity_id, fence_id)` for hysteresis. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart TB
    U["Users (Search)"] -->|"GET /nearby"| LB["API Gateway"]
    LB --> LBS["Location-Based Service (LBS)"]
    LBS -->|"Spatial Lookup"| IDX["In-Memory Spatial Index (H3 / Quadtree)"]
    LBS -->|"Hydrate Metadata"| CACHE["Redis / Local Cache"]
    CACHE -->|"Miss"| PG["PostgreSQL 18 + PostGIS"]

    M["20M Movers"] -->|"4M pings/s"| ING["Ingest Gateway"]
    ING -->|"Update Ephemeral Pos"| GRID["Sharded Live Grid"]
    ING -->|"Publish Ping"| KAFKA["Kafka (Partitioned by H3 Cell / Entity)"]
    KAFKA --> FENCE["Geofence Evaluator (R-Tree + State)"]
    FENCE -->|"ENTER / EXIT"| WH["Notification / Webhook Bus"]
```

**Legend:**
- **Read Path (`LBS -> Spatial Index`):** Queries H3/Quadtree cells covering the search circle, fetches candidate `poi_id`s, computes exact Haversine distance, and hydrates metadata from cache.
- **Write/Geofence Path (`Movers -> Kafka -> Geofence Evaluator`):** Decouples 4M pings/s from complex polygon checks.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Choosing the Spatial Index: Geohash vs. H3 vs. Quadtree vs. R-Tree
- **Geohash:** Encodes `(lat, lon)` into a base-32 string; nearby points *usually* share prefixes, allowing `LIKE '9q8yy%'` range queries. **Pitfall:** Edge/boundary discontinuity (two points 10m apart across a prime-meridian/equator boundary have completely different prefixes) $\rightarrow$ must always query **9 cells** (center + 8 neighbors). Rectangular distortion near poles.
- **Uber H3 (Hexagonal Hierarchical Spatial Index):** Uses hexagons instead of squares. Every neighbor is equidistant from the center, eliminating corner-diagonal distortion. Ideal for city-level sharding and surge/demand heatmaps.
- **Quadtree:** Adaptive tree that subdivides dense areas (Manhattan) into small cells and leaves sparse areas (Sahara) coarse. Great for static POIs in RAM (3.2 GB).
- **R-Tree:** Best for **arbitrary polygon geofences** (airport boundaries, delivery zones) using Minimum Bounding Rectangles (MBRs) to prune 99.9% of polygons before running exact ray-casting point-in-polygon checks.

### 6.2 Geofence Hysteresis (Preventing GPS Flapping)
GPS accuracy fluctuates by 5–30 meters. If a driver parks on a geofence border, raw pings oscillate `IN -> OUT -> IN -> OUT`.
- **Mitigation:**
  1. **Spatial Buffer (Schmitt Trigger):** Require crossing `fence + 15m` to trigger `EXIT`, and `fence - 10m` to trigger `ENTER`.
  2. **Temporal Debounce:** Require $N = 2$ or $3$ consecutive pings (or `DWELL >= 10s`) in the new state before emitting the transition event.
  3. **Accuracy Filter:** Ignore or down-weight pings where `accuracy_m > 50m`.

### 6.3 Partitioning Live Movers & Geofences
- If you partition Kafka by `entity_id`, each worker tracks one entity's previous state (`INSIDE/OUTSIDE`) locally, and keeps a read-only **R-Tree of all geofences** in RAM (even 1M geofence polygons fit in ~500 MB RAM).
- If geofences are updated dynamically, broadcast fence updates via a compacted Kafka topic to all evaluator workers.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x (4M writes/s, 200k reads/s):** 3.2 GB POI index replicated in-memory across 20 stateless LBS nodes; 64-shard Redis/in-memory grid for live positions.
- **10x (40M writes/s):**
  - **Adaptive Client Ping Rate:** Stationary devices or highway movers far from any geofence back off from 5s to 30s pings (cuts write QPS by 3x–5x).
  - **Edge Geofencing:** Push nearby geofence MBRs to the mobile SDK so the phone only pings the server when approaching a fence.
- **100x (400M writes/s):** Regional cell-based sharding (e.g., H3 resolution-3/4 shards). Each metro region runs an isolated stack; cross-region queries are only needed near borders.
- **Multi-Region:** Geo-DNS routes users to the nearest regional cluster. Static POIs replicate asynchronously via PostgreSQL logical replication; live mover state stays strictly regional.

---

## 8. Bottlenecks & Hot Spots

1. **Dense Urban Centers (Manhattan / Tokyo):** A single Geohash-6 cell may contain 10,000+ POIs and 50,000 drivers. Fixed-size grid shards overload; **Quadtree** or **dynamic H3 resolution splitting** balances density.
2. **Stadium / Concert Flash Crowds:** 100,000 users opening the app simultaneously in one `1 km²` cell. Read cache hit ratio on `(h3_cell, category)` approaches 100% if search coordinates are **snapped/quantized** to H3 cell centers!

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x–100x Ping Storm (e.g., all drivers reconnect after a cellular outage):**
  - Clients must use **jittered reconnect** + **coalesce** queued offline pings (send only the latest position, not a 10-minute backlog).
  - Ingest gateways shed low-priority telemetry (e.g., drop every 2nd ping for entities moving `< 2 m/s`) while preserving geofence-boundary pings.
- **Search Spike:** Quantize `(lat, lon)` to ~100m grid cells for CDN/Redis caching of `/nearby` results, turning 100k unique GPS coordinates in a stadium into 10 cache keys.

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **POI Spatial Index Node Crash** | 1/N read capacity | Liveness probe | Load balancer routes to healthy replicas; new pod loads 3.2 GB snapshot from S3/PG in `< 10s`. |
| **Live Grid Shard Down** | 1/N mover positions lost | Heartbeat timeout | Replica promotion; ephemeral positions self-heal within 5s on next mover ping. |
| **Geofence Evaluator Lag** | Delayed `ENTER/EXIT` alerts | Kafka consumer lag | KEDA auto-scales evaluator pods; shed `accuracy_m > 100` pings if lag > 30s. |

---

## 11. Consistency & Correctness Choices

- **Static POIs:** Eventual consistency (`1–60s` propagation from PostgreSQL to in-memory spatial replicas) is acceptable.
- **Geofence State:** Partitioned by `entity_id` with **at-least-once** Kafka delivery + idempotent `(entity_id, fence_id, transition_ts)` keys downstream so duplicate pings never fire duplicate webhooks.

---

## 12. Security & Abuse Prevention

- **GPS Spoofing:** Detect impossible teleportation (`speed > 300 km/h` between consecutive pings) and flag/ignore for sensitive geofences (e.g., delivery proof, promotions).
- **Location Privacy:** Encrypt coordinates in transit (TLS) and at rest; scrub exact `entity_id` before writing to long-term analytics; enforce strict RBAC on who can query live mover positions.

---

## 13. Observability & SLOs

- **SLOs:** Search p99 `< 50 ms`, Ping Ingest availability `99.99%`, Geofence trigger p99 lag `< 2 s`.
- **Key Metrics:** Spatial index cache hit rate, average candidate POIs scanned per query, geofence flapping rate (`ENTER->EXIT` within 10s), Kafka lag per regional partition.

---

## 14. Cost & Efficiency

- **3.2 GB In-Memory POI Index** avoids expensive PostGIS disk IOPS at 200k QPS, cutting database costs by >90%.
- **Client-side adaptive pinging** (stationary backoff) is the single highest-ROI optimization for mobile battery, cellular data, and backend ingest cost.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Spatial Index** | In-Memory Quadtree / H3 | PostGIS GiST on-disk | `< 5 ms` reads & 200k+ QPS vs. eventual consistency on POI edits. |
| **Geofence Eval** | Streamed R-Tree partitioned by `entity_id` | Polling Redis `GEOSEARCH` | Supports arbitrary polygons & hysteresis state vs. requires Kafka + stateful workers. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you support "Search Along a Route" (e.g., gas stations within 500m of a 50km highway drive)?</summary>

Simplify the route polyline using **Ramer-Douglas-Peucker**, sample H3/Geohash cells along the simplified segments, query those cells in parallel, and compute point-to-segment distance for candidate POIs.

</details>

<details>
<summary>2. What if a POI moves (e.g., food trucks) or has dynamic inventory ("only show EV chargers with available plugs")?</summary>

Separate **static spatial indexing** (lat/lon of the station) from **dynamic attribute filtering**. Keep the spatial index in RAM and join against a fast Redis/bitmask availability cache (`charger_id -> available_ports`) before returning results.

</details>

<details>
<summary>3. Why not just use Redis `GEOSEARCH` for everything?</summary>

Redis `GEO` uses 52-bit Geohash sorted sets, which works well for simple radius queries on points, but it **does not support polygon geofences**, lacks native hysteresis state, and at 4M writes/sec requires heavy sharding and memory overhead (~100+ bytes per sorted-set member).

</details>

<details>
<summary>4. How do you handle a user querying at the 180th meridian (International Date Line) or poles?</summary>

Normalize longitudes to `[-180, 180]`, handle wrap-around in bounding-box queries by splitting boxes crossing `±180°` into two boxes, or use a spherical index like **H3** / **Google S2** which operates natively on a 3D unit sphere / icosahedron without date-line discontinuities.

</details>

<details>
<summary>5. How do you test geofencing accuracy without driving 1,000 cars around?</summary>

Replay recorded GPS traces (with injected Gaussian noise and urban-canyon multipath spikes) through the Flink evaluator in a shadow environment, asserting zero false-positive `ENTER/EXIT` flaps and `< 2s` trigger latency.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** *"Store lat/lon in MySQL and run `WHERE lat BETWEEN ... AND lon BETWEEN ...`."* (Full table scans or poor 2D B-tree selectivity; collapses under 200k QPS and 4M writes/sec.)
- **Strong Answer:** Shows the **3.2 GB RAM** calculation proving static POIs fit in memory; compares **Geohash vs. H3/Quadtree/R-Tree**; separates static POI reads from **4M/s live ping streams**; addresses **GPS jitter hysteresis** and **stadium coordinate quantization**.

---

## 18. Further Reading
- [Uber H3: Hexagonal Hierarchical Spatial Index](https://h3geo.org/)
- [Google S2 Geometry Library](https://s2geometry.io/)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: Top-K Heavy Hitters & Trending Topics](./23-top-k-heavy-hitters-trending-topics.md) | [Module Index](./README.md) | [Next: Ad Click Aggregation & Fraud Detection](./25-ad-click-aggregation-and-fraud-detection.md)
