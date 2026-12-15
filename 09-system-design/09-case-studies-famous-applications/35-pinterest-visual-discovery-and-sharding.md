# Pinterest: Visual Discovery and Sharding (Real-World Case Study)

> How Pinterest shards hundreds of billions of Pins across MySQL, executes asynchronous fan-out via PinLater, and powers real-time visual similarity search with Manas and quantized vector ANN indexes.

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
1. **Pin & Board Management:** Upload images/videos, create Pins, and save/re-pin existing Pins into user-curated Boards.
2. **Home Feed & Discovery:** Personalized visual waterfall feed combining followed boards/users and interest-based recommendations.
3. **Visual Search (Lens) & Text Search:** Crop an object inside any image (or upload a photo) and retrieve visually similar Pins across hundreds of billions of items in `< 200 ms`.
4. **Async Fan-Out:** Saving a Pin triggers background indexing, feed updates, and notification jobs without blocking the user.

### Non-Functional Requirements
- **Read-Heavy & Media-Heavy:** High CDN image egress; strict `p95 < 200 ms` for feed/search APIs.
- **Scale Target (Illustrative):** 150M DAU, 400B total Pins, 4.5B feed/search reads/day, 100M Pin saves/day, 10M new image uploads/day.

---

## 2. Capacity Estimation (Worked Math)

> All figures below are **OUR DESIGN** illustrative estimates verified in `E:\Learning\SD-scratch\verify_33_39.py`.

### Assumptions
- **DAU:** 150M users/day, 30 feed/search/lens requests/day = `4.5B` reads/day
- **Corpus:** 400B Pins (`1 KB` metadata/Pin), `10M` new images uploaded/day (`500 KB` avg across original + WebP/AVIF thumbnails)
- **Embeddings:** 512-dim `float16` (`1 KB`/Pin raw) or Product-Quantized (`64 B`/Pin)

### QPS & Storage
| Metric | Average | 4x Daily Peak | 10x Spike | 100x Viral Spike |
| :--- | ---: | ---: | ---: | ---: |
| **Feed / Search Read QPS** | `52,083` | `208,333` | `520,833` | `5,208,333` |
| **Pin Save Write QPS** | `1,157` | `4,630` | `11,574` | `115,741` |

- **MySQL Metadata Shards:** $400 \times 10^9 \text{ Pins} \times 1\text{ KB} = \mathbf{372.53\text{ TB}}$. Partitioned across `4,096` logical shards = **`93.13 GB/shard`** (fits comfortably on NVMe SSDs with hot indexes in InnoDB buffer pool).
- **Object Storage (S3) Media:** $10 \times 10^6 \times 500\text{ KB} = \mathbf{4.66\text{ TB/day}} \approx \mathbf{1.66\text{ PB/year}}$ (before deduplication).
- **Vector Index:** Raw `float16` = **`372.53 TB`**; PQ-compressed (`64 B/Pin`) = **`23.28 TB`** across ANN index nodes.

---

## 3. API Design

```http
POST /v1/pins
  Body: { "board_id": "b_991", "image_s3_key": "...", "title": "...", "link": "..." }
  -> 201 Created { "pin_id": "5829104829104128" }

POST /v1/pins/{pin_id}/save
  Body: { "board_id": "b_991" }
  -> 202 Accepted { "status": "saved" }

POST /v1/visual-search
  Body: { "image_url": "...", "crop_box": [0.1, 0.2, 0.6, 0.8], "limit": 40 }
  -> 200 OK { "detected_objects": ["chair"], "pins": [...] }
```

---

## 4. Data Model & Storage Choices

### Sharded MySQL Pattern (Documented)
Pinterest chose **MySQL** over early experiments with NoSQL stores because of operational predictability and B-tree range scan performance—enforcing **no cross-shard JOINs**, **no foreign keys**, and **application-level sharding**:
- **64-bit Self-Routing ID:** `[16-bit shard_id | 10-bit type_id | 38-bit local_id]`. Given any `pin_id` or `board_id`, the app extracts `shard_id` in $O(1)$ without a lookup directory!
- **Object Tables (`pins`, `boards`, `users`):** Store entity JSON/columns on the entity's own `shard_id`.
- **Mapping Tables (`board_has_pins`, `user_follows_board`):** Store directed edges `(from_id, to_id, seq)` sharded by `from_id`, enabling fast paginated board reads in a single shard query.

| Data | Store | Why |
| :--- | :--- | :--- |
| **Pin / Board Metadata & Edges** | Sharded MySQL (logical shards on physical hosts) | Predictable B-tree latency, InnoDB crash recovery, easy shard splitting. |
| **Images & Thumbnails** | Object Storage (S3) + Multi-CDN | Content-addressed (`SHA-256`) deduplication; CDN absorbs 95%+ media reads. |
| **Async Jobs** | **PinLater** (Redis/MySQL-backed queue) / Kafka | Reliable delayed/retryable background execution for fan-out & indexing. |
| **Text + Vector Search** | **Manas** (C++ distributed search + ANN) | Low-latency multi-stage retrieval + ML ranking across 400B Pins. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    C["Client + Multi-CDN"] --> GW["API Gateway"]
    GW -->|"Upload Image"| S3[("S3 + Dedup")]
    GW -->|"CRUD Pin/Board"| APP["Pin Service"]
    APP -->|"64-bit Shard Router"| MY[("4,096 MySQL Shards")]
    APP -->|"Enqueue Job"| PL["PinLater / Kafka"]
    PL --> VIS["CV Embedding Worker"]
    VIS -->|"Update Index"| MN["Manas + Vector ANN"]
    GW -->|"Visual Search"| VS["Visual Search Service"]
    VS -->|"1. Detect & Embed"| GPU["GPU Inference"]
    VS -->|"2. k-NN + Rank"| MN
```
*Legend: Synchronous writes hit MySQL shards and enqueue async jobs in PinLater/Kafka; Visual Search runs GPU object detection/embedding followed by Manas ANN retrieval.*

---

## 6. Deep Dives (Hardest Parts)

### Deep Dive 1: Logical-to-Physical MySQL Sharding & Resharding
With `4,096` logical shards mapped to e.g. `512` physical MySQL primaries (8 logical shards per host):
- **Why Logical Shards?** You never change the `shard_id` embedded in existing 64-bit `pin_id`s. When a physical host hits disk/IOPS limits, you simply migrate 4 of its 8 logical shards to a new physical host via replication + atomic cutover in ZooKeeper/etcd shard-map config, and update the `logical -> physical` map.
- **Image Deduplication:** Before uploading/indexing, compute perceptual hash + `SHA-256` of the image. Popular memes/products re-pinned 100,000 times share **one** S3 blob and **one** expensive GPU embedding vector!

### Deep Dive 2: Visual Search (Pinterest Lens) & Manas
1. **Object Detection:** User snaps a living room photo. A lightweight CNN/detector proposes bounding boxes (`sofa`, `lamp`, `rug`).
2. **Embedding Extraction:** The cropped region is passed through a visual embedding model producing a 512-dim vector.
3. **Two-Tier ANN Retrieval in Manas:**
   - **Coarse Quantization (IVF / HNSW centroids):** Routes the query to the top $K$ relevant cluster partitions instead of scanning all 400B Pins.
   - **Product Quantization (PQ):** Compresses `372.53 TB` of `float16` vectors down to **`23.28 TB`** (`64 B/Pin`) so candidate distances are computed in RAM/L3 cache using lookup tables.
   - **Re-Ranking:** Top 500 candidates are hydrated with Pin metadata and re-scored using exact vectors + engagement/freshness signals.

### Deep Dive 3: PinLater Asynchronous Execution
Saving a Pin triggers 5+ downstream actions (board count update, follower feed push, search index update, spam check, notification). **PinLater** decouples this with priority queues, exponential-backoff retries, and rate-limited workers so a burst of Pin saves never starves MySQL primaries.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Stage | Read QPS | Key Architectural Shift |
| :--- | :--- | :--- |
| **1x (Baseline)** | `52.1K` | 4,096 logical MySQL shards, Memcached/Redis read-through, PinLater, Manas ANN. |
| **10x** | `521K` | MySQL read replicas per shard; Multi-CDN image caching; GPU batching (dynamic batching on Triton/TensorRT) for visual search embeddings. |
| **100x** | `5.21M` | Precomputed home-feed & popular-board caches in Redis; edge caching for anonymous/SEO Pin pages; approximate ANN (`nprobe` reduction) to cut vector CPU 5x. |
| **Multi-Region** | Global | Multi-region CDN + regional read-only Manas/ANN replicas and MySQL read replicas; writes route to primary region (or regional shards by `user_home_region`). |

---

## 8. Bottlenecks & Hot Spots

1. **Viral Holiday/Event Boards (e.g., Halloween costumes, Wedding trends):** Millions of users read/re-pin the exact same `board_id` or `pin_id`, creating a hot MySQL shard and hot Memcached key.
2. **GPU Inference Saturation on Visual Search:** Unlike text search, every Lens query requires a CNN forward pass on GPU before ANN lookup.
3. **Index Freshness vs. Merge Overhead:** Continuously inserting 10M+ new Pin embeddings/day into HNSW/IVF graphs causes background compaction/rebuilding load.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

### 10x & 100x Spike Simulation (`simulation, illustrative`)
- **Scenario:** Major retail event (Black Friday) or viral TikTok trend drives **10x–100x** traffic to shopping Pins and Visual Lens queries.
- **Without Protection:** GPU inference queues back up -> `p99` > `5s` -> API threads stall -> MySQL shards hit connection limits from cache misses.
- **With Protection:**
  1. **Embedding Cache by Image Hash:** Repeated Lens queries on popular Pin images hit a Redis/Memcached embedding cache (`0 ms` GPU cost).
  2. **Graceful Degradation Ladder:**
     - *10x:* Reduce ANN `nprobe` / `efSearch` by 50% (`simulation, illustrative`: halves vector search CPU with `< 2%` recall drop); pause low-priority PinLater analytics jobs.
     - *100x:* Shed real-time GPU Lens inference for non-cached uploads (return `429` or fast category fallback) while keeping Home Feed and cached Pin/Board browsing at `99.99%` via CDN + Redis; serve stale cached feeds.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Mitigation & Recovery |
| :--- | :--- | :--- | :--- |
| **Physical MySQL Host Crash** | `8/4096` (~0.2%) shards lose writes | Orchestrator / healthcheck | Promote semi-sync replica in `< 15s`; update `logical -> physical` map in ZooKeeper/etcd. |
| **GPU Inference Pool Overloaded** | Visual Search `p99` spikes | GPU queue depth > threshold | Shed uncached Lens uploads with `503 Retry-After`; serve cached Pin-to-Pin visual recs. |
| **PinLater Queue Backlog** | Delayed feed/index updates | Queue depth / age SLA | Auto-scale workers via KEDA; shed non-critical notification jobs to preserve search indexing. |
| **CDN PoP / Provider Outage** | Slow image loads | Real-User Monitoring (RUM) | Multi-CDN DNS/traffic steering shifts traffic to secondary CDN within `30–60s`. |

---

## 11. Consistency & Correctness Choices

- **Pin & Board Metadata:** **Strong consistency** on the single MySQL shard primary (`Read-Your-Own-Writes` when a user creates a Pin or edits a board).
- **Search & Visual Index:** **Eventual consistency** (`seconds to minutes` via PinLater -> Manas).
- **Follower Feeds:** **Eventual consistency**; missing a Pin for 10 seconds has zero user impact.

---

## 12. Security & Abuse Prevention

- **Spam & Malicious Affiliate Links:** Async classifiers in PinLater inspect destination URLs, domain reputation, and image perceptual hashes (matching known spam templates) before indexing into Manas.
- **Copyright / DMCA Takedowns:** Because images are content-addressed (`SHA-256`), a takedown can blocklist the hash globally or per-region in seconds.

---

## 13. Observability & SLOs

- **SLOs:** Feed/Pin Read Availability `99.99%`; Feed/Search `p95 < 200 ms`; Visual Search `p95 < 300 ms`.
- **Metrics:** MySQL shard replication lag & buffer pool hit rate, PinLater job age, Manas ANN recall/latency, GPU batch utilization, and CDN cache hit ratio (`> 95%`).

---

## 14. Cost & Efficiency

- **PQ Vector Compression:** Compressing `372.53 TB` of `float16` embeddings to `23.28 TB` via Product Quantization cuts RAM/NVMe cluster cost by **16x**.
- **Perceptual + SHA-256 Dedup:** Avoids storing duplicate image files and running redundant GPU CNN inference on re-pinned images.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Metadata DB** | App-sharded MySQL (64-bit IDs) | Cassandra / MongoDB | No cross-shard JOINs or distributed transactions, but rock-solid single-shard B-trees and predictable ops. |
| **Search Engine** | Custom C++ **Manas** | Vanilla Elasticsearch / Lucene | Higher engineering investment, but integrates deep ML ranking and billion-scale ANN natively. |
| **Vector Index** | IVF + PQ (compressed) | Exact HNSW in RAM | Slight recall loss (`~1–2%`), but **16x** lower memory cost at 400B-Pin scale. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why embed the shard_id in the 64-bit Pin ID? What if you run out of space on a shard?</summary>

- Embedding `shard_id` (e.g., 16 bits = up to 65,536 logical shards) makes routing $O(1)$ without a central lookup table. You never run out of space on a logical shard because **many logical shards live on one physical MySQL host**. When a host fills up, you move half its logical shards to a new host and update the lightweight `logical -> physical` config map—existing IDs never change.

</details>

<details>
<summary>2. How do you handle "hot" boards or Pins without cross-shard JOINs?</summary>

- Mapping tables (`board_has_pins`) are sharded by `board_id`, returning a list of `pin_id`s in 1 shard query. The app then batches `multiGet` requests for those `pin_id`s in parallel across Memcached (which hits 98%+ of the time) and falls back to the respective MySQL shards only on cache misses.

</details>

<details>
<summary>3. How does Visual Search avoid scanning 400 billion vectors?</summary>

- **Two-stage ANN:** First, an Inverted File (IVF) or HNSW coarse index narrows the search to the top ~0.01% of clusters (`nprobe`). Second, Product Quantization (PQ) computes approximate distances in RAM using precomputed codebook lookup tables, followed by exact re-ranking on only the top ~500 candidates.

</details>

<details>
<summary>4. What happens if a Pin is deleted—how do you remove it from 400B-scale ANN indexes?</summary>

- In-place deletion in HNSW/IVF graphs is expensive. Instead, mark `pin_id` as **tombstoned** in a fast Bitset/Bloom filter checked during Manas retrieval (instant hide), and reclaim space asynchronously during periodic segment compaction/rebuilds.

</details>

<details>
<summary>5. Why build PinLater instead of just using Kafka for everything?</summary>

- PinLater was built for **arbitrary delayed retries, per-job scheduling, and priority queues** (like Sidekiq/Celery at scale) backed by Redis/MySQL, whereas Kafka is an append-only log optimized for ordered streaming. Modern stacks often combine Kafka for event streaming with dedicated job queues for delayed/retryable tasks.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Use PostgreSQL for Pins, put images in S3, and run `cosine_similarity` in Python/pgvector for visual search." (Fails at 400B scale—single Postgres melts and `pgvector` cannot hold 372 TB of vectors.)
- **Strong Answer:** Details **64-bit self-routing logical MySQL shards**, **object vs. mapping tables**, **content-addressed image/embedding deduplication**, **PinLater** async decoupling, and **Manas** two-tier PQ-compressed ANN search with graceful GPU/ANN degradation under 10x/100x spikes.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

| Category | Details |
| :--- | :--- |
| **DOCUMENTED** | - **Application-sharded MySQL** with 64-bit IDs embedding `shard_id + type + local_id`, object vs. mapping tables, and zero cross-shard JOINs (Pinterest Engineering Blog, *Sharding Pinterest: How we scaled our MySQL fleet*, 2015).<br>- **PinLater** open-source async job execution system (Pinterest Engineering, 2014–2015).<br>- **Manas** custom C++ distributed search & ML ranking system replacing Lucene (Pinterest Engineering Blog, 2018–2020).<br>- **Visual Search / Lens** using CNN embeddings, object detection, and ANN search (Pinterest Engineering). |
| **INFERRED** | - Exact PQ compression ratio (`64 B/Pin`) and `4,096` logical shard count at 400B-Pin scale.<br>- Dynamic `nprobe` reduction and GPU batching fallbacks under 10x/100x traffic spikes. |
| **OUR DESIGN** | - Complete illustrative capacity math (`150M DAU`, `52.1K` avg / `5.21M` 100x read QPS, `372.53 TB` MySQL / `93.13 GB/shard`, `23.28 TB` PQ index), API contracts, and failure/degradation tables. |

---

## 19. Sources & Further Reading
- [Pinterest Engineering Blog](https://medium.com/pinterest-engineering)
- [Sharding Pinterest: How we scaled our MySQL fleet (2015)](https://medium.com/pinterest-engineering/sharding-pinterest-how-we-scaled-our-mysql-fleet-3f341bddb43a)

---

**Navigation:** [Prev: 34 LinkedIn Feed, Graph & Kafka](./34-linkedin-feed-graph-and-kafka.md) | [Module Index](./README.md) | [Next: 36 Tinder Swipe Matching & Geo-Shards](./36-tinder-swipe-matching-and-geo-shards.md)
