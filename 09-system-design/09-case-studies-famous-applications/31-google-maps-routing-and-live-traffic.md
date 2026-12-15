# Google Maps: Routing, Contraction Hierarchies & Live Traffic ETA (Real-World Case Study)

> Designing a planetary-scale navigation engine that computes continent-wide shortest paths in milliseconds while ingesting 20M+ GPS pings/sec to forecast future traffic congestion.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Project Patterns](../../06-project-patterns/README.md) |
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
- **Map Tile Rendering:** Serve vector/raster map tiles at zoom levels 0–21 globally.
- **Turn-by-Turn Routing & Rerouting:** Compute optimal routes (fastest, shortest, avoid tolls) between `(origin, destination)` across road networks of billions of segments.
- **Live Traffic Ingestion & ETA Forecasting:** Ingest anonymous GPS speed probes from active drivers, detect incidents/jams in real time, and predict future travel times (10–60 min ahead).

### Non-Functional Requirements
- **Sub-200ms Routing Latency:** Continent-scale route calculation in `< 200 ms` p99.
- **High-Throughput Telemetry:** Sustain `20M+` GPS pings/sec without dropping live traffic updates.
- **Privacy & Anonymization:** Strip user identity from GPS traces before aggregation.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** Figures below are **illustrative** for a global 1B-DAU navigation platform.

| Metric | Assumption / Formula | Result |
| :--- | :--- | :--- |
| **Active Navigating Drivers** | `100M` drivers sending 1 GPS ping every `5s` | `20.00M` GPS pings/sec |
| **GPS Ping Bandwidth** | `20M/s * 64 bytes` (lat, lon, speed, bearing, ts) | `1.28 GB/s` (`~10.2 Gbps`) |
| **Route Queries / Day** | `5B` queries/day -> `/ 86,400` avg, `3x` peak | `57.87K QPS` avg, `173.61K QPS` peak |
| **Global Road Graph RAM** | `~2B` directed edges * `64 bytes` (with CH shortcuts) | `~119.2 GB` RAM (sharded by region) |
| **Map Tiles** | Vector tiles (`~30 KB` avg) cached at CDN edge | `99%+` CDN cache hit ratio |

---

## 3. API Design

```http
# 1. Compute Route & ETA
POST /v1/routes:compute
Body: {
  "origin": { "lat": 37.7749, "lng": -122.4194 },
  "destination": { "lat": 34.0522, "lng": -118.2437 },
  "mode": "DRIVE", "departure_time": "now"
}
Response 200: { "distance_m": 615000, "duration_s": 21400, "polyline": "...", "legs": [...] }

# 2. Batched GPS Telemetry Ping (From Mobile SDK)
POST /v1/telemetry/locations
Body: { "session_anon_id": "tmp_882", "pings": [ { "lat": 37.77, "lng": -122.41, "speed_mps": 18.2, "ts": 1765812000 } ] }
Response 202 Accepted
```

---

## 4. Data Model & Storage Choices

| Data | Storage Engine | Rationale |
| :--- | :--- | :--- |
| **Road Graph & CH Shortcuts** | In-Memory C++ Graph Shards (partitioned by S2 / Geo-regions) | Random graph traversal requires RAM latency (`~100 ns`), not disk/SQL. |
| **Live Segment Speeds** | Distributed In-Memory KV (Redis / Bigtable / custom ring buffer) | `20M` updates/s mapped to road segment IDs via map-matching. |
| **Historical Traffic Profiles** | Time-Series / Columnar Store (Bigtable / Parquet) | Stores 5-minute speed buckets by `(segment_id, day_of_week, time_of_day)` for GNN training. |
| **Map Vector Tiles** | Object Storage + Global CDN | Static geometry changes infrequently; 99%+ edge cacheable. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    DRV[100M Drivers: GPS Pings] -->|20M QPS| ING[Telemetry Edge Ingest]
    ING --> MM[Map-Matching & Anonymizer]
    MM --> KAF[Kafka Geo-Partitioned]
    KAF --> AGG[Traffic Speed Aggregator]
    AGG --> GNN[GNN ETA Forecaster]
    GNN -->|Predicted Edge Weights| RGRAPH[In-Memory CH Routing Shards]
    USR[Route Request] --> GW[API Gateway]
    GW --> RGRAPH
    USR -->|Map Tiles| CDN[Global CDN]
```

**Legend:**
- **Map-Matching & Anonymizer:** Snaps noisy GPS coordinates onto road segments (HMM/Viterbi) and strips user IDs.
- **GNN ETA Forecaster:** Combines live segment speeds with historical profiles to predict future edge weights.
- **In-Memory CH Routing Shards:** Runs bidirectional Contraction Hierarchies / Customizable Route Planning (CRP) in `< 50 ms`.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Contraction Hierarchies (CH) & Customizable Route Planning (CRP)
Running raw Dijkstra or A* across a continent touches millions of nodes (`> 5–10s`).
- **Contraction Hierarchies (Offline Preprocessing):** Rank intersections by importance (local streets -> arterials -> highways). Iteratively "contract" less important nodes by adding **shortcut edges** between their neighbors. At query time, a bidirectional search only traverses *upward* in the hierarchy, touching a few thousand nodes instead of millions (`< 50 ms`).
- **Handling Live Traffic (CRP / Metric-Independent CH):** Classic CH bakes edge weights into shortcuts, making real-time traffic updates slow to recompute. **Customizable Route Planning (CRP)** separates **topology** (partitioned into hierarchical cells, preprocessed weekly) from **edge weights** (updated in seconds whenever traffic changes), enabling fast dynamic rerouting.

### 6.2 Graph Neural Networks (DeepMind + Google Maps ETA)
- **Why Live Speeds Alone Fail:** If your trip is 45 minutes long, current traffic at mile 30 will change before you arrive.
- **Supersegments & Message Passing:** Road segments are modeled as nodes in a spatial-temporal **Graph Neural Network (GNN)**. Adjacent segments pass messages upstream and downstream (capturing how a highway exit bottleneck ripples backward), predicting time-dependent travel durations 10–60 minutes ahead.

### 6.3 GPS Map-Matching & Privacy
- Raw GPS has 5–20m error (especially in "urban canyons"). A **Hidden Markov Model (HMM)** snaps a sequence of pings onto the most probable road path (accounting for road connectivity and turn restrictions).
- **Privacy:** Randomize `session_anon_id` every few minutes and trim the first/last 200m of trips before storing traces so home/work locations cannot be inferred.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (1M DAU)** | Single-region OSRM/GraphHopper server, simple A* with static speeds. |
| **10x (100M DAU)** | Contraction Hierarchies in RAM, regional graph partitioning, Kafka GPS ingestion pipeline. |
| **100x (1B+ DAU)** | Metric-independent CRP for live traffic, DeepMind-style GNN ETA supersegments, `20M QPS` geo-partitioned telemetry ingest, global CDN for vector tiles. |
| **Multi-Region** | Deploy full regional routing shards (North America, EU, APAC) in local data centers so routing queries never cross oceans; replicate global map edits asynchronously. |

---

## 8. Bottlenecks & Hot Spots

1. **Rush-Hour / Evacuation Geo-Hotspots:** A hurricane evacuation or stadium concert exit floods a single S2 cell with 100x GPS pings and route requests. **Mitigation:** Replicate hot regional routing shards behind consistent-hash load balancers and auto-scale stateless routing workers.
2. **Simultaneous Reroute Oscillation (Braess's Paradox):** If Maps routes 50,000 drivers onto the same side street to bypass a highway jam, that side street immediately jams. **Mitigation:** Apply **probabilistic route diversification** (load-balance traffic across top-k nearly equal routes) and dampened traffic-weight updates.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x / 100x Route Query Spike (e.g., Major Highway Closure):**
  1. **Cache Popular O-D Pairs:** Coarsen origin/destination to S2 cells for long-distance queries and cache results for 30s.
  2. **Degrade Alternative Routes:** Return 1 optimal route instead of 3 alternatives (`3x` compute savings).
  3. **Fallback to Historical Weights:** If the GNN ETA service is overloaded, Routing Shards seamlessly fall back to cached historical speed profiles + live raw speeds.
- **Telemetry Flood:** Sample GPS pings (e.g., accept 1 ping per 15s instead of 5s) via client-config flag during extreme ingest overload.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Mitigation |
| :--- | :--- | :--- | :--- |
| **GNN ETA Service Outage** | Future-traffic ETA accuracy drops | Inference `p99 > 100 ms` | Fallback to live segment speeds + historical time-of-day profiles. |
| **Regional Routing Shard Crash** | Routes in one continent fail | Healthcheck failure | Fail over to replica shard in adjacent AZ; client SDK retries with jitter. |
| **GPS Telemetry Pipeline Lag** | Traffic layer turns stale (> 2 min) | Kafka consumer lag | Shed older backlog messages (process latest timestamps first, LIFO) since stale traffic is useless. |
| **Bad Map Edit (Missing Bridge)** | Invalid/detour routing | Anomaly spike in U-turns / user reports | Automated map-edit validation + fast rollback of graph snapshot. |

---

## 11. Consistency & Correctness Choices

- **Map Topology:** *Versioned Snapshots* (atomic swap of graph snapshots after offline validation).
- **Live Traffic Weights:** *Eventual Consistency (30–60s freshness)*; stale traffic data is discarded rather than queued indefinitely.
- **Vector Tiles:** *Eventual (CDN TTL 1–24h).*

---

## 12. Security & Abuse Prevention

- **Fake Traffic Spoofing (e.g., 99 phones in a wagon):** Detect anomalous GPS clusters moving at identical velocity with zero unique device diversity or impossible jumps; require multi-signal corroboration (cell tower + Wi-Fi + inertial sensors) before marking a road red.
- **API Scraping:** Rate-limit `/routes:compute` per API key and IP.

---

## 13. Observability & SLOs

- **SLOs:** Route compute `p99 < 200 ms`; GPS-to-traffic-layer freshness `< 60s`; ETA accuracy within `±10%` of actual trip duration.
- **Metrics:** Graph shard RAM utilization, GNN inference latency, map-matching failure rate, reroute oscillation rate.

---

## 14. Cost & Efficiency

- **S2 Geo-Sharding:** Keeping only regional road graphs (e.g., Europe `~30 GB` instead of global `120 GB`) in a region's RAM cuts memory footprint by `4x`.
- **Client-Side Vector Tiles:** Sending compact vector geometry (`30 KB`) instead of pre-rendered PNG tiles (`150+ KB`) cuts CDN egress by `5x` and enables smooth client rotation/zoom.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Routing Algorithm** | Contraction Hierarchies / CRP | Raw Dijkstra / A* | CH/CRP requires offline preprocessing, but cuts query latency from seconds to `< 50 ms`. |
| **ETA Prediction** | GNN over Supersegments | Simple moving average of live GPS | GNN predicts future ripple effects (up to 50% error reduction), at higher ML inference cost. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you handle a 3,000-mile cross-country route if the road graph is sharded by region?</summary>

**Answer:** Contraction Hierarchies naturally solve this: local regional shards handle the fine-grained start/end miles, while a lightweight **global highway overlay graph** (containing only top-tier interstates/motorways, fitting in `< 2 GB` RAM) bridges across regions.

</details>

<details>
<summary>2. How do you stop 10,000 drivers from all being routed onto a tiny residential street during a highway crash?</summary>

**Answer:** Incorporate **road class penalties** (prefer arterials over residential streets), **capacity-aware traffic assignment** (spread recommendations probabilistically across top-k routes), and fast feedback loops that detect speed drops on the detour within 30–60 seconds.

</details>

<details>
<summary>3. What if a user drives into a tunnel or rural area with zero cellular connectivity?</summary>

**Answer:** The mobile app caches the active route polyline, upcoming turn instructions, and surrounding vector tiles locally. Turn-by-turn guidance continues using offline GPS + dead reckoning; ETA updates resume once connectivity returns.

</details>

<details>
<summary>4. Why process Kafka GPS traffic backlog in LIFO (latest-first) rather than FIFO during a lag spike?</summary>

**Answer:** Traffic conditions from 15 minutes ago are obsolete for live routing. Dropping or bypassing old backlog partitions to process the freshest GPS pings restores live traffic accuracy immediately.

</details>

<details>
<summary>5. How do you detect a brand-new road or sudden construction closure not yet in the map?</summary>

**Answer:** Run automated anomaly detection on map-matching residuals: if hundreds of GPS traces consistently deviate off the known graph along a coherent path (new road) or zero traces traverse an open highway for 10 minutes during rush hour (unreported closure), trigger an automated map-update ticket or temporary closure weight.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Store roads in PostGIS and run Dijkstra's algorithm on every request." (PostGIS + raw Dijkstra takes seconds per query and melts under `175K QPS`.)
- **Strong Answer:** Separates **static/semi-static topology** (in-memory **Contraction Hierarchies / CRP** sharded by geo-region), **real-time telemetry** (`20M QPS` GPS -> HMM map-matching -> Kafka), and **predictive ETA** (**DeepMind-style GNN** over supersegments), plus discusses **route oscillation** and **GPS spoofing**.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - Google Maps and DeepMind partnered to apply **Graph Neural Networks (GNNs)** over dynamically sampled road **supersegments**, improving real-time ETA accuracy by up to 50% in major cities (DeepMind Blog: *"Traffic prediction with advanced Graph Neural Networks"*, 2020, https://deepmind.google/discover/blog/traffic-prediction-with-advanced-graph-neural-networks/).
  - **Contraction Hierarchies** (Geisberger et al., 2008) and **Customizable Route Planning (CRP)** (Delling et al., 2011) are the foundational algorithms behind sub-100ms continental road routing.
- **INFERRED:**
  - Exact shard memory layouts, internal Kafka topic partitioning, and proprietary anti-spoofing thresholds are not publicly disclosed; inferred from standard geospatial systems engineering.
- **OUR DESIGN:**
  - The `100M` active drivers / `20M` GPS QPS / `~119 GB` CH graph worked math and the GNN-fallback degradation ladder are our first-principles design.

---

## 19. Sources & Further Reading
- DeepMind Blog — Traffic prediction with Graph Neural Networks (2020): https://deepmind.google/discover/blog/traffic-prediction-with-advanced-graph-neural-networks/
- Customizable Route Planning (Delling et al., Microsoft Research, 2011): https://www.microsoft.com/en-us/research/publication/customizable-route-planning/

---

**Navigation:** [Prev: Twitch Live Ingest, Chat & Drops](./30-twitch-live-ingest-chat-and-drops.md) | [Module Index](./README.md) | [Next: Gmail & Large-Scale Email](./32-gmail-and-large-scale-email.md)
