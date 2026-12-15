# Vector Databases

> Vector databases index high-dimensional embeddings (384–3072 floats) for sub-50ms Approximate Nearest Neighbor (ANN) search—trading exact brute-force `O(N*D)` accuracy for `95–99%` recall via HNSW graphs or IVF-PQ quantization, and balancing RAM cost against latency.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Advanced |
| **Prerequisites** | [Search Engines & Inverted Indexes](./06-search-engines-and-inverted-indexes.md), [LlamaIndex & RAG](../../05-ai/llamaindex/README.md), [LLM Serving & AI Applications](../../05-ai/ai-in-applications/README.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Plain-English Definition:** A vector database (e.g., Qdrant, Milvus, Pinecone, pgvector, Redis 8 vector sets, Elasticsearch `dense_vector`) stores dense numerical embeddings produced by ML models and finds the Top-K closest vectors by cosine similarity, dot product, or Euclidean (`L2`) distance.
- **Formal Precision:** Exact k-NN search over `N` vectors of dimension `D` requires `O(N * D)` distance computations—prohibitively slow past `~100k` vectors. Vector engines use **Approximate Nearest Neighbor (ANN)** indexes—primarily **HNSW** (Hierarchical Navigable Small World) and **IVF-PQ** (Inverted File with Product Quantization) or **DiskANN**—to achieve `O(log N)` search in `5–30 ms` at `95–99%` recall.
- **Why It Exists:** Inverted indexes match *exact words* (`"car"` != `"automobile"`), whereas embeddings capture *semantic meaning* for RAG (Retrieval-Augmented Generation), image/audio similarity, and semantic recommendations.

---

## 2. Intuition & Mental Model
Think of **navigating a city using highways and local streets**:
- **Exact k-NN (Brute Force):** Knocking on every single door in a city of 10 million houses to find the 10 closest coffee shops. Guaranteed 100% recall, terribly slow.
- **HNSW (Highway + Street Layers):** A multi-layer skip-list graph! Layer 2 has sparse **express highways** (long-range jumps across the vector space), Layer 1 has **arterial roads**, and Layer 0 has **local streets** connecting every house (`M` neighbors). You drop in at the top layer, greedily hop toward the query vector, and zoom down to Layer 0—reaching the neighborhood in `~log(N)` hops.
- **IVF-PQ (Neighborhood Buckets + Compressed Thumbnails):**
  - **IVF (Inverted File):** Clusters the city into `K` Voronoi neighborhoods (e.g., `4,096` centroids). At query time, you only search the `nprobe` (e.g., `32`) closest neighborhoods.
  - **PQ (Product Quantization):** Splits a `1536-dim` vector into `64` sub-vectors and replaces each 24-float chunk with a `1-byte` centroid ID (`0–255`), shrinking RAM by **~96x** at the cost of a small recall drop (often recovered by rescoring the top candidates with full float32 vectors from NVMe!).

---

## 3. How It Works Inside

```mermaid
flowchart LR
    Q[Query Embedding] --> Filter{Metadata Filter?}
    Filter -->|Pre/Single-Stage| HNSW[HNSW Layers: Top -> Layer 0]
    HNSW --> Cand[Top-K Candidates]
    Cand -->|Optional Rescore| Full[(Full Float32 on NVMe)]
    Full --> Out[Final Top-K + Hybrid BM25 RRF]
```

*Legend:* `HNSW` = in-memory navigable graph (`efSearch` controls beam width); `Full` = optional disk-based float32 rescoring when vectors are quantized (`SQ8` / `PQ` / binary); `RRF` = Reciprocal Rank Fusion combining semantic + BM25 lexical scores.

1. **HNSW Tuning Knobs:**
   - **Build-time:** `M` (max edges per node, e.g., `16–32`) and `efConstruction` (beam width during insert). Higher values = better recall, more RAM, slower inserts.
   - **Query-time:** `efSearch` (beam width during search). Increasing `efSearch` trades linear CPU/latency for higher recall without rebuilding the index.
2. **Metadata Filtering (`WHERE tenant_id = 42 AND price < 100`):**
   - **Post-filtering:** Run ANN Top-K first, then filter. *Danger:* if only `1%` of docs match `tenant_id = 42`, Top-100 returns `~1` result!
   - **Pre-filtering (Brute Force):** Filter bitset first; if selective (`< 10k` docs), brute-force SIMD scan is faster than HNSW.
   - **Filtered HNSW (Single-Stage):** Traverse HNSW edges while checking the filter bitset during graph hops (used by Qdrant, Milvus, Weaviate).

---

## 4. Worked Math / Estimation / Simulation
Consider indexing **100 million** OpenAI-style **1536-dimensional** `float32` vectors:
- **Raw Vector RAM (Float32):**
  $$\text{Raw Vectors} = \frac{10^8 \times 1{,}536 \times 4\text{ B}}{1024^3} = 572.2\text{ GB}$$
- **HNSW Graph Overhead (`M = 16`, ~32 neighbor pointers/node across layers):**
  $$\text{Graph Links} \approx \frac{10^8 \times 16 \times 2 \times 4\text{ B} \times 1.1}{1024^3} = 13.1\text{ GB}$$
  $$\text{Total HNSW Float32 RAM} \approx 572.2 + 13.1 = 585.3\text{ GB RAM}$$
  (Across `64 GB` nodes, this requires ~10–12 RAM-heavy nodes just to hold the index in memory!)
- **Product Quantization (PQ, 64 bytes/vector) Compression:**
  $$\text{PQ Vectors} = \frac{10^8 \times 64\text{ B}}{1024^3} = 5.96\text{ GB}\ (\mathbf{96\text{x}\text{ smaller!}})$$
  With **IVF-PQ** or **HNSW + Scalar/Binary Quantization** (`int8` = 4x smaller, `binary` = 32x smaller), the compressed index fits in `< 10–150 GB` RAM, and the top `100` candidates are rescored from NVMe (`~100 us`) to restore `98%+` recall!

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Scale | Architecture | Index & Compression | What Saturates First |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | `pgvector` (HNSW) or single-node Qdrant (`< 5M` vectors) | Uncompressed `float32` HNSW in RAM | Single-node RAM, `pgvector` index build time |
| **10x** | Sharded Vector DB (`5–50M` vectors) + `int8` Scalar Quantization | `SQ8` (4x RAM savings, <1% recall loss), tenant-aware partitioning | Graph construction CPU during bulk ingestion, filtered-search edge cases |
| **100x** | Distributed Cluster (`100M–1B+` vectors) with DiskANN / IVF-PQ + NVMe rescoring | Binary/PQ in RAM + full `float32` on NVMe; multi-tenancy shards (`tenant_id`) | **RAM cost** (`585 GB` per 100M float32), cross-shard scatter-gather latency |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Post-Filter Empty Results** | Search returns 0–2 results instead of 10 | Selective metadata filter (`tenant_id`, `in_stock=true`) applied *after* ANN Top-K | Use single-stage filtered HNSW, partition per large tenant, or fall back to bitset SIMD scan |
| **HNSW Ingestion Stall** | Write latency spikes 20x; read P99 degrades | Inserting vectors updates HNSW graph edges dynamically (lock/CPU heavy) | Buffer writes in WAL/segments, build HNSW asynchronously in background segments |
| **RAM OOM under 10x Growth** | Pod OOMKilled during index load or compaction | Uncompressed `float32` HNSW (`~6 GB` per 1M 1536d vectors) exceeds node memory | Enable Scalar (`int8`) or Product Quantization (`PQ`) + memory-mapped (`mmap`) NVMe |
| **Embedding Model Drift / Spike** | Relevance drops or query QPS overwhelms embedding API | Mixing embeddings from two model versions or synchronous embed call per request | Version vector collections (`v1`, `v2`), cache query embeddings in Redis, batch embed calls |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **HNSW (In-Memory)** | Highest recall (`98–99%`) & lowest latency (`2–10 ms`), dynamic inserts | High RAM footprint (`~600 GB` per 100M 1536d float32) | `< 50M` vectors or latency-critical high-recall search |
| **IVF-PQ / DiskANN** | 10x–96x lower RAM, scales to `1B+` vectors on NVMe | Lower raw recall without rescoring; IVF requires periodic centroid training | `100M–10B` vectors where RAM cost dominates |
| **pgvector (PostgreSQL)** | ACID joins with relational metadata, zero extra database to operate | Slower than dedicated C++/Rust engines past `10–50M` vectors | Already on Postgres, `< 10M` vectors, strict ACID + vector |
| **Hybrid (BM25 + Vector + RRF)** | Catches both exact SKUs/names (BM25) and semantic intent (Vector) | Slightly higher query CPU & index storage | Production RAG, e-commerce search, enterprise knowledge bases |

---

## 8. When to Use (and When NOT to Use)
- **Use a Vector DB when:** You need semantic similarity search over unstructured text, images, audio, or user/item embeddings—especially for RAG pipelines (see [`../../05-ai/llamaindex/README.md`](../../05-ai/llamaindex/README.md)) and hybrid search.
- **Do NOT use a Vector DB when:** Users search by exact IDs, SKUs, dates, or structured filters (use RDBMS or BM25 inverted index—running a neural embedding model just to match `"invoice #1042"` is slow, expensive, and less accurate).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why can't we just use exact k-NN (cosine similarity scan) in production?</summary>

- **Concise Answer:** Exact k-NN compares the query against every vector (`O(N * D)`). For `100M` 1536-dim vectors, one query requires `153.6 billion` multiply-adds (`~572 GB` of memory bandwidth), taking seconds per query instead of milliseconds.
- **Go Deeper:** ANN algorithms like HNSW inspect only `~500–2,000` candidate vectors via graph hops, cutting work by `50,000x+` while keeping `97–99%` recall.
- **Common Trap:** Using an ANN index when your dataset only has `5,000` vectors—for `< 50k` vectors, SIMD brute-force is faster, simpler, and gives 100% recall!
</details>

<details>
<summary>2. [Intermediate] How do you combine keyword search (BM25) and vector search in a RAG system?</summary>

- **Concise Answer:** Run BM25 and Vector ANN in parallel to get two ranked lists, then merge them using **Reciprocal Rank Fusion (RRF)**: $\text{score}(d) = \sum \frac{1}{k + \text{rank}(d)}$ (typically $k=60$), optionally followed by a cross-encoder reranker on the Top 20–50.
- **Go Deeper:** RRF works without needing to normalize incompatible raw scores (BM25 ranges `0..30+` while cosine similarity ranges `-1..1`).
- **Common Trap:** Relying on pure vector search for technical docs or e-commerce—vectors often miss exact error codes (`ERR_409`), acronyms, or part numbers.
</details>

<details>
<summary>3. [Intermediate] Why does naive post-filtering break ANN search, and how do modern vector DBs fix it?</summary>

- **Concise Answer:** If a query asks for `Top-10` with `tenant_id = 99` (which owns `0.5%` of vectors), running ANN `Top-100` globally and filtering afterward yields `0–1` results!
- **Go Deeper:** Modern engines solve this via **single-stage filtered HNSW** (checking the filter bitset during graph traversal so it keeps hopping until 10 matching neighbors are found) or **per-tenant sub-indexes** / **DiskANN** filtering.
- **Common Trap:** Over-fetching `Top-1000` and post-filtering—it wastes CPU and still fails when selectivity is `< 0.1%`.
</details>

<details>
<summary>4. [Advanced] Explain the recall vs latency vs RAM trade-off between HNSW Float32, SQ8, and IVF-PQ.</summary>

- **Concise Answer:** HNSW Float32 gives highest recall (`~99%`) and lowest latency (`~5 ms`) at huge RAM cost (`~585 GB` per 100M 1536d vectors). `SQ8` (int8) cuts RAM 4x with `<1%` recall loss. `IVF-PQ` cuts RAM 50x–96x (`~6 GB`) with lower raw recall, which you recover by rescoring the Top-100 candidates from full `float32` vectors on NVMe.
- **Go Deeper:** This two-stage **"compressed index in RAM + full-precision rescore on NVMe"** architecture is how billion-scale vector engines keep cloud RAM bills sane.
- **Common Trap:** Assuming you must hold all `float32` vectors in RAM forever—quantization + NVMe rescoring is the standard production pattern at 100x scale.
</details>

<details>
<summary>5. [Advanced] How does `efSearch` affect tail latency during a traffic spike?</summary>

- **Concise Answer:** `efSearch` sets the dynamic candidate queue size during HNSW traversal; doubling `efSearch` roughly doubles distance evaluations per query, driving CPU up linearly and causing P99 queuing spikes under high QPS.
- **Go Deeper:** Under overload, you can dynamically shed load by lowering `efSearch` (e.g., from `128` to `48`), trading ~2% recall for 2x–3x higher query throughput to prevent cascading timeouts.
- **Common Trap:** Setting `efSearch = 512` globally for `99.9%` recall when `efSearch = 64` already delivers `97.5%` recall at 5x the QPS.
</details>

---

## 10. Further Reading
- [Efficient and Robust Approximate Nearest Neighbor Search Using HNSW (Malkov & Yashunin, 2018)](https://arxiv.org/abs/1603.09320)
- [Qdrant Architecture & Filtered HNSW](https://qdrant.tech/documentation/)
- [pgvector: Open-Source Vector Similarity Search for Postgres](https://github.com/pgvector/pgvector)

---

**Navigation:** [Prev: 06 Search Engines & Inverted Indexes](./06-search-engines-and-inverted-indexes.md) | [Module Index](./README.md) | [Next: 08 OLAP & Columnar Stores](./08-olap-and-columnar-stores.md)
