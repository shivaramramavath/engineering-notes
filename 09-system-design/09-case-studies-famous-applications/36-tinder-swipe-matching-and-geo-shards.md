# Tinder: Swipe Matching and Geo-Shards (Real-World Case Study)

> How Tinder partitions global user discovery into Google S2 geoshards on Elasticsearch, guarantees atomic mutual-match detection across billions of swipes, and handles Sunday-evening and festival traffic spikes.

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
1. **Geospatial Card Deck:** Fetch candidate profiles within a user's configured distance radius (e.g., 5–100 miles), age range, and gender preference—excluding already-swiped users.
2. **Swipe & Instant Mutual Match:** Record `LIKE`, `PASS`, or `SUPER_LIKE` swipes and immediately notify both users if a mutual `LIKE` occurs (zero duplicate match notifications).
3. **Real-Time Location Updates:** Re-index users cleanly when they travel or use Passport mode.
4. **1-on-1 Chat:** Once matched, unlock real-time messaging over WebSockets.

### Non-Functional Requirements
- **Write-Heavy Swipe Path:** Billions of swipes/day; `p95 < 50 ms` for swipe ack; `p95 < 200 ms` for deck fetch.
- **No Repeat Cards:** A user must almost never see someone they already swiped on.
- **Scale Target (Illustrative):** 50M DAU, 100M active profiles, 7B swipes/day (140/user/day), 250M deck fetches/day.

---

## 2. Capacity Estimation (Worked Math)

> All figures below are **OUR DESIGN** illustrative estimates verified in `E:\Learning\SD-scratch\verify_33_39.py`.

### Assumptions
- **DAU:** 50M users/day, 140 swipes/user/day = `7B` swipes/day; 5 deck fetches/user/day (25–30 cards/fetch) = `250M` deck fetches/day
- **Active Index:** 100M active profiles (`5 KB` searchable doc each) across `1,000` S2 geoshards
- **Peak Factor:** 5x during Sunday 8–10 PM local peak; 10x–100x during New Year's / major events (e.g., Olympics Village, Coachella).

### QPS & Storage
| Metric | Average | 5x Evening Peak | 10x Spike | 100x Event Spike |
| :--- | ---: | ---: | ---: | ---: |
| **Swipe Write QPS** | `81,019` | `405,093` | `810,185` | `8,101,852` |
| **Deck Fetch QPS** | `2,894` | `14,468` | `28,935` | `289,352` |

- **Geosharded Index Size:** $100 \times 10^6 \times 5\text{ KB} = \mathbf{476.84\text{ GB}}$ total -> **`488.28 MB` per S2 geoshard** (1,000 shards), fitting entirely in RAM/page-cache!
- **Swipe Ledger Storage:** $7 \times 10^9 \text{ swipes/day} \times 32\text{ B} = \mathbf{208.62\text{ GB/day}} \approx \mathbf{74.36\text{ TB/year}}$.

---

## 3. API Design

```http
PUT /v1/location
  Body: { "lat": 37.7749, "lon": -122.4194 }
  -> 204 No Content

GET /v1/recs/core?limit=25
  -> 200 OK { "results": [{ "user_id": "u_88", "distance_mi": 4, "photos": [...] }] }

POST /v1/swipe
  Headers: Idempotency-Key: <uuid>
  Body: { "target_id": "u_88", "direction": "LIKE" }
  -> 200 OK { "match": true, "match_id": "m_771" }
```

---

## 4. Data Model & Storage Choices

| Data | Store | Key / Partitioning | Why |
| :--- | :--- | :--- | :--- |
| **User Profiles & Match State** | **Amazon DynamoDB** | `user_id` / `match_id` | Predictable single-digit ms writes/reads at 400K+ QPS, managed scaling. |
| **Geospatial Discovery Index** | **Elasticsearch (S2 Geosharded)** | S2 Cell ID -> dedicated ES index/cluster | Querying NYC only touches NYC shards, not Tokyo or London. |
| **Hot Profile & Swipe Cache** | **Redis (ElastiCache)** | `swipe:{user_id}` / `profile:{user_id}` | Sub-ms lookup for "did `target_id` already `LIKE` me?" and seen-set filtering. |
| **Swipe Event Stream** | **Apache Kafka** | `actor_id` | Async persistence of swipe history, ML Elo/ranking updates, and analytics. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    C["Mobile App"] --> GW["API Gateway"]
    GW -->|"GET /recs"| RS["Recs Service"]
    RS -->|"1. S2 Cover"| S2["S2 Region Coverer"]
    RS -->|"2. Fan-Out Only Overlapping"| ES[("S2 Geosharded Elasticsearch")]
    RS -->|"3. Filter Seen"| RD["Redis (Seen / Likes)"]
    GW -->|"POST /swipe"| SS["Swipe Service"]
    SS -->|"4. Check Reverse Like"| RD
    SS -->|"5. Atomic Match"| DDB[("DynamoDB")]
    SS -->|"6. Notify Match"| WS["WebSocket / Push"]
    SS -->|"7. Async Log"| K["Kafka"]
```
*Legend: Deck fetches use Google S2 to query only overlapping Elasticsearch geoshards; swipes check Redis/DynamoDB for mutual likes and emit matches immediately.*

---

## 6. Deep Dives (Hardest Parts)

### Deep Dive 1: Google S2 Geometry & Geosharding
A single global Elasticsearch index buckles under 100M profiles and constant location updates.
- **S2 Cell Partitioning:** Google's **S2 library** projects Earth onto a cube + Hilbert curve, mapping any `(lat, lon)` to a hierarchical 64-bit integer cell ID.
- **Density-Aware Sharding:** Dense cities (Manhattan, London) use smaller S2 cells (e.g., level 12–13) or multiple sub-shards; sparse rural areas merge into larger cells (level 8–10) so every geoshard stays balanced (`~500 MB`, `~100K` profiles).
- **Targeted Fan-Out:** When a user searches within a 25-mile radius, S2's `RegionCoverer` returns the `4–12` S2 cells covering that circle. The Recs Service queries **only** those ES indices, cutting CPU and latency by **100x** vs. a global index.
- **Crossing Shard Boundaries:** When a user moves from cell $A$ to cell $B$, the Location Service issues an atomic `delete(A) + index(B)` update via Kafka/worker (or dual-writes briefly with TTL) so they don't disappear mid-move.

### Deep Dive 2: Atomic Mutual-Match Detection Without Race Conditions
What if Alice and Bob swipe `LIKE` on each other at the **exact same millisecond**?
- **Problem:** If both read "other hasn't liked me yet", neither creates the match! If both write, two duplicate `match_id`s are created.
- **Solution:**
  1. Write `LIKE(A -> B)` to Redis/DynamoDB first.
  2. Immediately check `EXISTS LIKE(B -> A)`.
  3. If both exist, compute a **deterministic `match_id = sort(A, B)`** (e.g., `min(A,B)_max(A,B)`) and execute a DynamoDB **conditional write** `PutItem(..., ConditionExpression="attribute_not_exists(match_id)")`.
  4. **Exactly one** of the two concurrent requests wins the conditional write and triggers the push/WebSocket notification!

### Deep Dive 3: "Don't Show Me Someone I Already Swiped" (Seen-Set Filtering)
Over 1 year, an active user swipes ~50,000 profiles. Passing a `NOT IN [50,000 IDs]` filter to Elasticsearch on every deck fetch destroys query performance.
- **Two-Layer Filtering:**
  - **Precomputed Deck Cache in Redis:** Recs Service fetches 100–200 candidates from ES infrequently (once per 5–10 deck exhaustions), filters against the user's **Redis Set / Roaring Bitmap / Bloom Filter** of swiped IDs in the application tier, and caches the clean 25-card deck in Redis.
  - **Client-Side Prefetch:** Mobile app prefetches the next 20 cards while the user swipes through the current 5, masking backend latency.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Stage | Swipe QPS | Key Architectural Shift |
| :--- | :--- | :--- |
| **1x (Baseline)** | `81K` | 1,000 S2 ES geoshards, DynamoDB + Redis ElastiCache, Kafka swipe log. |
| **10x** | `810K` | Split hot metro S2 cells (NYC/London/LA) into dedicated ES clusters + read replicas; shard Redis by `user_id` hash; batch swipe writes in client (send `PASS` swipes in batches of 5). |
| **100x** | `8.1M` | Pre-materialize decks offline/nearline per S2 cell bucket `(s2_cell, age_bucket, gender)` so `GET /recs` becomes a pure Redis lookup; shed real-time ES queries under extreme spikes. |
| **Multi-Region** | Global | **Geo-affinity routing:** US-East, EU-West, APAC clusters each own their local S2 geoshards and DynamoDB tables; cross-region replication only for Passport/travelers. |

---

## 8. Bottlenecks & Hot Spots

1. **Hyper-Dense Event Hotspots (Coachella, Olympic Village, Super Bowl):** 100,000 users pack into a single 2 km² S2 cell -> 100x read/write load on **one** ES geoshard.
2. **Sunday 9 PM Local Timezone Wave:** Evening peak sweeps across Europe -> US East -> US West, spiking swipe QPS 5x in minutes.
3. **Mega-Popular Profiles:** Profiles with millions of incoming `LIKE`s create hot keys in `likes_received:{user_id}`.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

### 10x & 100x Spike Simulation (`simulation, illustrative`)
- **Scenario:** New Year's Eve or a major music festival concentrates **100x** swipe & deck traffic into a single city's S2 geoshard.
- **Without Protection:** Single ES geoshard CPU hits 100% -> `GET /recs` times out -> mobile clients retry -> **retry storm** locks up API threads and DynamoDB provisioned capacity throttles (`ProvisionedThroughputExceededException`).
- **With Protection:**
  1. **Hot-Cell Dynamic Splitting / Read Replicas:** Auto-scale ES read replicas for hot S2 cells; client-side deck prefetch (`30 cards` cached locally) absorbs transient `GET /recs` slowness.
  2. **Graceful Degradation Ladder:**
     - *10x:* Batch `PASS` swipes client-side (only `LIKE`/`SUPER_LIKE` require immediate sync round-trip for instant match popups!).
     - *100x:* Serve **precomputed S2-cell popular/recent decks** from Redis without hitting Elasticsearch (`simulation, illustrative`: cuts ES CPU by **90%**); slightly relax distance precision (snap to parent S2 cell) and disable real-time ML Elo re-ranking.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Mitigation & Recovery |
| :--- | :--- | :--- | :--- |
| **S2 ES Geoshard Down** | Users in that cell get empty/degraded decks | ES cluster health / RPC timeout | Route to ES replica; fallback to parent S2 cell or precomputed Redis cell deck. |
| **Redis Cluster Node Failover** | Missed reverse-like check or seen-set miss | Redis Sentinel / Cluster health | Fallback to **DynamoDB** `GetItem` for reverse-like check (slower `~8 ms`, but 100% accurate match detection). |
| **DynamoDB Throttling** | Swipe write `4xx/5xx` | `ThrottledRequests` metric | On-demand burst capacity + exponential backoff; queue `PASS` swipes in Kafka if DynamoDB is saturated. |
| **Location Update Lag** | User briefly sees old city's cards | Kafka lag on location topic | Client sends `lat/lon` header on `GET /recs` so Recs Service immediately queries the new S2 cell. |

---

## 11. Consistency & Correctness Choices

- **Mutual Match Creation:** **Strong consistency** via DynamoDB conditional write on deterministic `match_id = min(A,B)_max(A,B)`—guarantees zero duplicate matches and zero lost matches under concurrent swipes.
- **Geospatial Index:** **Eventual consistency** (`1–5s` lag when moving cities or updating bio/photos).
- **Seen-Set (Already Swiped):** **Strong per-user Read-Your-Own-Writes** in Redis/client local DB so a user never sees the card they just swiped `PASS` on 2 seconds ago.

---

## 12. Security & Abuse Prevention

- **Swipe Bots & Auto-Likers:** Rate-limit `POST /swipe` (e.g., max 100 swipes/min) and flag accounts with `100%` right-swipe ratios or uniform sub-200ms inter-swipe intervals.
- **Location Spoofing:** Detect impossible travel velocities (e.g., NYC to Tokyo in 10 minutes without Passport subscription) and shadow-ban/require CAPTCHA.

---

## 13. Observability & SLOs

- **SLOs:** Swipe Availability `99.99%`; Swipe `p95 < 50 ms`; Deck Fetch `p95 < 200 ms`; Match Notification `p95 < 1 s`.
- **Key Metrics:** Per-S2-cell QPS & latency (to catch festival hotspots early), Redis seen-set hit rate, DynamoDB conditional-write conflict rate, and duplicate-card rate.

---

## 14. Cost & Efficiency

- **S2 Geosharding ROI:** Splitting 1 global ES cluster into 1,000 targeted S2 geoshards cuts per-query scanned documents by **~100x**, dramatically reducing ES compute/RAM cost.
- **Deferred `PASS` Persistence:** Only `LIKE`s need hot Redis lookup for mutual matching; `PASS` swipes can be compressed into a compact Bloom filter / Roaring Bitmap and flushed to cold storage asynchronously.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Geo Partitioning** | Google S2 cells + ES geoshards | PostGIS `ST_DWithin` or single global ES | S2 requires custom cell-covering & boundary migration logic, but scales linearly across regions. |
| **Match Detection** | Redis + DynamoDB conditional write | Distributed 2PC lock | Conditional write on deterministic `match_id` is lock-free and race-proof. |
| **Seen-Set** | App-tier Redis Set / Bloom filter | `NOT IN (...)` inside ES query | App-tier filtering keeps ES queries stateless and fast, at the cost of over-fetching ~2x candidates. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why use Google S2 cells instead of Geohash?</summary>

- Geohashes are rectangular in lat/lon degrees, which severely distort near the poles and suffer from sharp boundary discontinuities (two nearby points can have completely different prefixes). **S2** projects onto a sphere with nearly uniform cell areas and uses a Hilbert space-filling curve so nearby points stay close in 1D ID space.

</details>

<details>
<summary>2. What if Alice is in S2 cell A (border) and Bob is 1 mile away in S2 cell B?</summary>

- `RegionCoverer` computes **all** S2 cells that overlap Alice's 25-mile search circle—so it automatically queries **both** cell A and cell B (typically 4–12 cells total), never missing boundary neighbors.

</details>

<details>
<summary>3. How do you handle a "Passport" user who changes location from New York to Tokyo?</summary>

- Don't delete/re-index their DynamoDB profile. Update their active `s2_cell` in the Elasticsearch geoshard (remove from NYC shard, insert into Tokyo shard) and pass their virtual `(lat, lon)` to `GET /recs` so S2 covers Tokyo.

</details>

<details>
<summary>4. What if a user has swiped 100,000 people—doesn't checking the seen-set get slow?</summary>

- Store the user's recent 5,000 swipes in a Redis Set/Hash (exact) and older swipes in a compact **Bloom filter** (~120 KB for 100K items at 1% FP rate), or **Roaring Bitmap** if user IDs are dense integers. Checking 50 ES candidates against an in-memory Bloom filter takes `< 50 microseconds`.

</details>

<details>
<summary>5. How do you prevent a Redis crash from causing missed mutual matches?</summary>

- Redis is only an optimization! Every `LIKE` is durably written to **DynamoDB** (`pk=target_id, sk=actor_id`). On a Redis miss or outage, Swipe Service falls back to querying DynamoDB for `LIKE(B -> A)` before deciding whether a match occurred.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Store users in PostgreSQL with PostGIS, query `ST_DWithin` on every swipe, and run a SQL transaction to check if both liked each other." (PostGIS single-cluster bottlenecks at 100M users, and `NOT IN (50,000 swiped IDs)` kills SQL.)
- **Strong Answer:** Uses **Google S2 geoshards** in Elasticsearch for bounded local fan-out, **Redis + Bloom/Roaring seen-sets** for fast deck deduplication, **deterministic `match_id` + DynamoDB conditional writes** for race-free mutual matching, and **batched `PASS` + precomputed cell decks** under 100x event spikes.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

| Category | Details |
| :--- | :--- |
| **DOCUMENTED** | - **Geosharded Architecture** using **Google S2 geometry** cells mapped to partitioned **Elasticsearch** indices, replacing a single global index (Tinder Engineering Blog, *Geosharded Recommendations*, 2018–2020).<br>- **Amazon DynamoDB** as primary profile/state store paired with **Redis (ElastiCache)** cache-aside (AWS Case Study / Tinder Engineering). |
| **INFERRED** | - Deterministic `match_id` + DynamoDB conditional write pattern for concurrent mutual-like race prevention.<br>- Hybrid Redis + Bloom filter seen-set filtering and client-side `PASS` batching under extreme spikes. |
| **OUR DESIGN** | - Complete illustrative capacity math (`50M DAU`, `81K` avg / `8.1M` 100x swipe QPS, `488 MB` per S2 geoshard across 1,000 shards), API contracts, and 10x/100x degradation ladder. |

---

## 19. Sources & Further Reading
- [Tinder Engineering Blog (Medium)](https://medium.com/tinder-engineering)
- [Google S2 Geometry Library](https://s2geometry.io/)
- [AWS Case Study: Tinder & DynamoDB](https://aws.amazon.com/solutions/case-studies/tinder/)

---

**Navigation:** [Prev: 35 Pinterest Visual Discovery & Sharding](./35-pinterest-visual-discovery-and-sharding.md) | [Module Index](./README.md) | [Next: 37 DoorDash / Swiggy / Zomato Delivery Logistics](./37-doordash-swiggy-zomato-delivery-logistics.md)
