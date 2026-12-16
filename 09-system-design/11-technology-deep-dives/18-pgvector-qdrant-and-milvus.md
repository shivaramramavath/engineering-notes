# pgvector, Qdrant & Milvus (Component Deep Dive)

> Approximate Nearest Neighbor (ANN) vector search engines using HNSW, IVF, and DiskANN—powering semantic search and RAG, where memory footprint scales with `vectors * dimensions` and 10x–100x query spikes quickly saturate CPU unless quantized and filtered carefully.

| Metadata | Value |
| :--- | :--- |
| **Category** | Data Storage / Vector Search |
| **Level** | Intermediate |
| **Prerequisites** | [Data Storage](../02-data-storage/README.md), [PostgreSQL Internals](./04-postgresql-internals-and-scaling.md) |
| **Time to Read** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & The Problem It Solves](#1-what-it-is--the-problem-it-solves)
2. [How It Works Inside](#2-how-it-works-inside)
3. [Key Configuration & Design Decisions](#3-key-configuration--design-decisions)
4. [Scaling Behaviour (Where It Scales & Where It Stops)](#4-scaling-behaviour-where-it-scales--where-it-stops)
5. [Failure Modes & How to Survive Them](#5-failure-modes--how-to-survive-them)
6. [Behaviour Under Traffic Spikes](#6-behaviour-under-traffic-spikes)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Typical Technologies, Monitoring Signals & Cost Notes](#9-typical-technologies-monitoring-signals--cost-notes)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & The Problem It Solves

Exact nearest-neighbor search (`k-NN`) over 10 million 1536-dimensional embeddings requires computing 10 million cosine/dot-product distances per query—taking hundreds of milliseconds to seconds of 100% CPU.

**Vector Databases (`pgvector`, `Qdrant`, `Milvus`)** solve this with **Approximate Nearest Neighbor (ANN)** indexes (**HNSW**, **IVF-Flat/PQ**, **DiskANN**), trading a tiny recall loss (e.g., 97–99% recall instead of 100%) for **sub-10 ms** similarity search combined with **metadata filtering** (e.g., `tenant_id = 42 AND date >= '2026-01-01'`).

---

## 2. How It Works Inside

```mermaid
flowchart LR
    Q["Query Vector + Metadata Filter"] --> Router["Query Coordinator / Planner"]
    Router -->|"Single-Pass Filtered HNSW"| HNSW["HNSW Graph (RAM / mmap)"]
    HNSW -->|"Candidate IDs"| Quant["Quantized Vectors (int8 / PQ in RAM)"]
    Quant -->|"Top-K Rerank (Optional)"| Full["Full FP32 Vectors (NVMe Disk)"]
    Full -->|"Top-K Results"| Q
```

**Legend:**
- **HNSW (Hierarchical Navigable Small World):** A multi-layer proximity graph. Layer `L` has long-range "highway" links; Layer `0` has dense local links. Search greedily descends from top layer to Layer `0` in $O(\log N)$ hops.
- **IVF (Inverted File Index):** Clusters vectors into `nlist` Voronoi cells via k-means; queries scan only the `nprobe` closest centroids. Uses less RAM than HNSW, slower build/lower recall at extreme scale.
- **Quantization (`int8` / PQ / Binary):** Compresses `float32` (4 bytes/dim) to `int8` (1 byte/dim, 4x smaller) or Product Quantization / Binary (16x–32x smaller), keeping the index in RAM while optionally **rescoring** top candidates from full-precision vectors on NVMe.
- **Filtered Search:** Pre-filtering scans only matching metadata (fast if selective, breaks HNSW connectivity if too sparse); post-filtering runs ANN first then filters (returns `< K` results if filter is strict). Modern engines (Qdrant, Milvus, `pgvector` iterative scan) use **single-stage filter-aware graph traversal**.

---

## 3. Key Configuration & Design Decisions

| Decision | Guidance | Impact |
| :--- | :--- | :--- |
| **HNSW `M` & `efConstruction`** | `M = 16`–`32`, `efConstruction = 64`–`200` | Higher `M` improves recall and graph density, but increases RAM (`~2*M*8` bytes/vector) and index build time |
| **Query-time `efSearch`** | Tune `40`–`200` per query SLA | Higher `efSearch` increases recall (0.95 → 0.99) at linear CPU/latency cost |
| **Quantization** | Enable **Scalar Quantization (`int8`)** + **oversampling + NVMe rescore** for >5M vectors | Cuts RAM cost by **~4x** with <1% recall drop |
| **Tenant Isolation** | Small tenants: shared collection + payload index (`tenant_id`); large tenants: separate shards/collections | Prevents noisy-neighbor HNSW graph pollution and speeds up selective filters |
| **`pgvector` vs Dedicated** | `pgvector` (HNSW + `halfvec`/iterative scan) for <5–10M vectors + ACID joins; Qdrant/Milvus for >10M–1B+ | Avoids dual-write sync bugs if scale fits in Postgres RAM |

### Worked Sizing Example (Illustrative)
Assume **10,000,000 vectors** at **1536 dimensions** (`float32` = 4 B/dim) with HNSW (`M = 16`, ~`2 * 16 * 8 = 256 B/vector` graph links):
- **Raw FP32 vectors:** `10,000,000 * 1,536 * 4 B = 61.44 GB`.
- **HNSW graph overhead:** `10,000,000 * 256 B = 2.56 GB`.
- **Total FP32 HNSW RAM:** **`64.00 GB`** (needs ~80–96 GB RAM node with OS/query headroom).
- **With Scalar Quantization (`int8` = 1 B/dim):** `15.36 GB` vectors + `2.56 GB` graph = **`~17.92 GB` RAM** (4x cheaper), or **`0.96 GB`** vectors with Product Quantization (`96 subvectors * 1 B`).

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Single-Node Scale (1x → 10x):** A single `pgvector` or Qdrant node handles **1M–20M vectors** comfortably in RAM/NVMe at **hundreds to low-thousands of QPS** (with SIMD AVX-512 / NEON acceleration).
- **Where It Stops (10x → 100x):**
  1. **Memory Wall:** HNSW requires the graph (and ideally quantized vectors) in RAM for low-latency random hops. At **100M–1B vectors**, you *must* shard horizontally (**Qdrant distributed** / **Milvus** separating stateless query nodes, data nodes, and S3/MinIO object storage) or use **DiskANN** (SSD-backed graph).
  2. **Read QPS CPU Saturation:** Unlike key-value lookups, *every* ANN query performs thousands of SIMD vector distance calculations. A 100x QPS spike saturates CPU cores long before network or disk.
  3. **Concurrent Write + Read Contention:** Rebuilding/mutating HNSW graphs while serving high-QPS reads causes tail-latency spikes (solved in Qdrant/Milvus via **immutable sealed segments** + small growing segments).

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Symptom | Mitigation |
| :--- | :--- | :--- |
| **Strict Filter Returns 0 Results** | Post-filter discards all Top-K ANN candidates because only 0.1% of docs match `tenant_id` | Use **filter-aware HNSW traversal** (Qdrant payload index, `pgvector 0.8+` `hnsw.iterative_scan = strict_order`) or dedicated per-tenant partitions |
| **OOM During HNSW Index Build** | Postgres/Qdrant crashes when building HNSW on 10M+ rows | Increase `maintenance_work_mem` (`pgvector`), use `halfvec` (FP16) or `int8` quantization, and build indexes on **sealed segments** |
| **Dual-Write Drift (Postgres + Vector DB)** | Deleted/updated docs in Postgres still appear in RAG vector results | Use **CDC (Debezium / Outbox)** to sync deletes/upserts, or use **`pgvector`** if scale fits |
| **mmap Page-Fault Thrashing** | p99 latency jumps from 10 ms to 500 ms when index exceeds RAM | Keep HNSW graph + quantized vectors pinned in RAM; only `mmap` full FP32 payloads on fast NVMe |

---

## 6. Behaviour Under Traffic Spikes

- **10x Query Spike (Viral RAG App / Search Surge):**
  - CPU utilization climbs linearly with QPS. Read replicas (in Qdrant/Milvus/Postgres) scale read QPS horizontally because vector search is embarrassingly parallel across replicas.
- **100x Spike / Retry Storm:**
  - High `efSearch` + 100x QPS saturates all CPU cores, queuing requests and causing cascading timeouts.
  - **Survival Pattern:**
    1. **Semantic / Exact Query Cache:** Cache top-K results for frequent/identical query embeddings in Redis (`TTL` 60–300s).
    2. **Dynamic `efSearch` Degradation:** Under overload, shed CPU per query by lowering `efSearch` (e.g., `128 -> 32`)—trading 2% recall to serve **4x more QPS** without timing out.
    3. **Bulk-Load Isolation:** Never run heavy embedding backfills on the same nodes/segments serving live 100x read traffic.

---

## 7. Trade-Offs & Alternatives

| Engine | Architecture | Strengths | Weaknesses |
| :--- | :--- | :--- | :--- |
| **pgvector (PostgreSQL)** | Postgres extension (HNSW / IVFFlat) | **ACID transactions**, SQL joins, zero sync drift, ops simplicity | Single-primary write scale; high RAM/index-build cost >20M vectors |
| **Qdrant** | Rust single-binary / Raft-sharded | Fast SIMD, built-in `int8`/binary quantization, rich payload filtering, `mmap` support | Distributed sharding/rescaling requires careful shard planning |
| **Milvus** | Cloud-native disaggregated (Query/Data/Index nodes + S3 + etcd/Pulsar) | Scales to **billions of vectors**, independent read/write scaling | High operational complexity (many moving parts) for small teams |
| **Elasticsearch / OpenSearch** | Lucene HNSW + BM25 | Best-in-class **hybrid search** (BM25 + vector) if you already run ES | Higher JVM heap/memory overhead per vector than Qdrant/Milvus |

---

## 8. When to Use (and When NOT to Use)

**Use `pgvector` when:** You already use PostgreSQL, have **<10M vectors**, and need **ACID consistency** with relational metadata.
**Use `Qdrant` / `Milvus` when:** You have **10M–1B+ vectors**, high QPS, or need advanced quantization (`int8`/PQ/Binary) and distributed sharding.

**Do NOT use a Vector DB when:**
- Exact keyword/regex/SQL filtering solves the problem (BM25/Postgres GIN is 10x cheaper and deterministic).
- Your dataset is **<50,000 vectors** (brute-force NumPy/in-memory dot product takes <2 ms without any index overhead).

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** `pgvector`, Qdrant, Milvus / Zilliz, Elasticsearch, DiskANN, S3/NVMe.
- **Critical Monitoring Signals:**
  - `search_latency_p99` & `cpu_utilization` (ANN search is CPU-bound).
  - `ram_usage / resident_set_size` vs `mmap_page_faults` (detects index spilling to disk).
  - `segment_compaction_lag` & `pending_index_vectors` (alerts on ingestion falling behind).
  - Offline **Recall@K** evaluation against exact k-NN ground truth.
- **Cost Notes:** RAM is the #1 cost driver in vector search. Switching from FP32 (`64 GB` for 10M × 1536d) to `int8` (`~18 GB`) or `halfvec` (`~34 GB`) immediately cuts cloud instance costs by 50–75%.

---

## 10. Interview Questions

<details>
<summary>1. Why does HNSW use so much RAM, and how do you cut its memory footprint by 4x–16x?</summary>

HNSW stores both the raw `float32` vectors (`dim * 4 bytes`) and a multi-layer adjacency graph (`~2 * M * 8 bytes` per vector) in RAM for fast random-access graph traversal. You cut RAM by **4x** using **Scalar Quantization (`int8`)** or **16x–32x** using **Product/Binary Quantization** in RAM, while optionally keeping full `float32` vectors on NVMe SSD to rescore only the top 50–100 candidates.

</details>

<details>
<summary>2. Explain the "filtered vector search" problem and why naive pre- or post-filtering fails.</summary>

**Post-filtering** runs ANN to get Top-100, then applies `WHERE tenant_id = 42`—if only 0.5% of vectors belong to tenant 42, you get 0 results. **Pre-filtering** scans all vectors matching the filter—fast if selective, but degrades to brute-force if 50% match, or disconnects the HNSW graph. Modern engines solve this with **single-stage filter-aware HNSW traversal** (checking the filter bitset during graph hops).

</details>

<details>
<summary>3. When would you choose `pgvector` over Qdrant or Milvus?</summary>

Choose `pgvector` when you have **under ~10M vectors** and already store the source-of-truth documents/permissions in PostgreSQL. You get **ACID transactions** (no stale vectors after deletes), **SQL joins**, and zero extra infrastructure. Move to Qdrant/Milvus when vector RAM/CPU starves your OLTP database or you need distributed sharding >50M vectors.

</details>

<details>
<summary>4. How can a vector database degrade gracefully during a 100x QPS spike?</summary>

(1) Serve popular/repeated queries from a **Redis semantic/exact cache**, (2) **scale stateless read replicas** horizontally, and (3) **dynamically lower `efSearch`** (e.g., from 128 to 32) under high CPU load—cutting per-query CPU by ~4x in exchange for a minor 1–2% recall drop.

</details>

<details>
<summary>5. Why do Qdrant and Milvus separate growing segments from sealed segments?</summary>

Mutating an HNSW graph in-place under concurrent high-QPS reads requires fine-grained locking and degrades graph quality. Writing new vectors into small **mutable/growing segments** (searched via brute force or small index) and asynchronously building optimized, **immutable sealed HNSW segments** in the background keeps read p99 latency flat.

</details>

---

## 11. Further Reading

- Malkov & Yashunin, *Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs (HNSW)* (IEEE TPAMI, 2018)
- Qdrant Architecture & Quantization Guide: https://qdrant.tech/documentation/
- `pgvector` Iterative Index Scans & `halfvec`: https://github.com/pgvector/pgvector

---

**Navigation:** [Prev: Cloudflare Workers & Edge KV](./17-cloudflare-workers-and-edge-kv.md) | [Module Index](./README.md) | [Next: vLLM & Triton Inference Serving](./19-vllm-and-triton-inference-serving.md)
