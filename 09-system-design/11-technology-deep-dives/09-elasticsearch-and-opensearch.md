# Elasticsearch & OpenSearch (Component Deep Dive)

> Distributed full-text search, log analytics, and hybrid vector engine built on **Apache Lucene**—using inverted indexes, FST term dictionaries, and immutable NRT segments, while requiring strict **10–50 GB shard sizing**, **JVM heap circuit breakers**, and **`search_after`** pagination to survive 100x query and ingestion spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Search / Observability |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [Data Storage](../02-data-storage/README.md), [Distributed Systems Theory](../04-distributed-systems-theory/README.md) |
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

Relational B-trees handle exact lookups (`WHERE id = 42`) and prefix matches (`LIKE 'abc%'`), but collapse on **full-text search** (tokenization, stemming, fuzzy typo tolerance, BM25 relevance scoring) and **multi-dimensional faceting** across millions of documents.

**Elasticsearch** and **OpenSearch** (the Apache-2.0 Linux Foundation fork) solve this by wrapping **Apache Lucene** into a horizontally sharded, REST/JSON distributed search and analytics cluster. Each index is split into **primary shards** (each shard is a full standalone Lucene instance) with **replica shards** for high availability and read scaling.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    Client["Client / Logstash / OTel"] -->|"Bulk JSON"| Coord["Coordinating Node"]
    Coord -->|"hash(_id) % Shards"| Pri["Primary Shard (Lucene)"]
    Pri -->|"Translog + In-Memory Buffer"| Seg["Refresh (1s) -> Immutable Segments"]
    Pri -->|"Replicate Docs"| Rep["Replica Shard"]
    Seg -->|"Background"| Merge["Segment Merge + OS Page Cache"]
```

**Legend:** Writes hit the `Primary Shard` (logged to an on-disk `Translog` for durability and buffered in RAM), then replicate to `Replica Shards`. Every `refresh_interval` (default **1s**), the buffer flushes into a new immutable **Lucene Segment**, making documents searchable (**Near-Real-Time / NRT**).

### Core Lucene Internals
1. **Inverted Index + FST (Finite State Transducer):** Maps every analyzed token (`"running"` $\rightarrow$ `"run"`) to a sorted posting list of document IDs + term frequencies/positions. The **FST** sits in RAM as a compressed prefix trie pointing to term offsets on disk.
2. **DocValues & BKD Trees:**
   - **DocValues:** Columnar on-disk structure (cached in OS page cache, *not* JVM heap) used for sorting, aggregations, and scripting.
   - **BKD Trees:** Multi-dimensional spatial/numeric index for fast range (`price:[10 TO 50]`) and geo-bounding-box queries.
   - **HNSW Graphs:** Built into modern Lucene for dense vector similarity (`kNN` / hybrid BM25 + semantic search).
3. **Scatter-Gather Search:** A query hits a coordinating node, fans out to **1 copy of every shard** (primary or replica), gathers top-$K$ doc IDs + scores (**Query Phase**), and fetches full `_source` documents for the winning top $K$ (**Fetch Phase**).

---

## 3. Key Configuration & Design Decisions

| Parameter / Choice | Recommended Production Setting | Why It Matters |
| :--- | :--- | :--- |
| **Shard Size** | **10 GB – 50 GB** per shard | Too many tiny shards (`< 1 GB`) bloat cluster state & heap; huge shards (`> 100 GB`) take hours to recover/rebalance. |
| **JVM Heap (`-Xms/-Xmx`)** | **50% of host RAM, capped at ~31 GB** | Above ~32 GB, JVM loses **Compressed OOPs**, wasting memory! Leave the other 50% for **OS Page Cache** (Lucene segments). |
| **`refresh_interval`** | `1s` (search) / `30s–60s` (log ingestion) | Longer refresh intervals cut segment creation and merge I/O dramatically during heavy indexing. |
| **Deep Pagination** | Use **`search_after`** + PIT (Point-in-Time) | `from=10000&size=10` forces every shard to sort 10,010 docs ($O(N \cdot \text{shards})$ heap/CPU!). |
| **Index Lifecycle (ILM/ISM)** | Hot $\rightarrow$ Warm $\rightarrow$ Cold $\rightarrow$ Delete | Rolls over time-series indices by size/age and shrinks/force-merges read-only indices. |

### Sizing & Capacity Math (Worked Example)
Suppose we index **10 TB/month** of application logs with **30-day retention**, **1 replica (`RF = 2`)**, and **30 GB target shard size**:
- **Total data with 1 replica:** $10\text{ TB} \times 2 = \mathbf{20\text{ TB}}$.
- **Shard count (30 GB/shard):** $20{,}000\text{ GB} / 30\text{ GB} \approx \mathbf{667\text{ total shards}}$ (~334 primary + 333 replica).
- **JVM Heap rule of thumb (~20 shards max per 1 GB heap):** Minimum cluster heap $\approx 667 / 20 \approx 34\text{ GB}$ (though in practice, 20 TB of NVMe across **6–8 data nodes** with 64 GB host RAM each gives `31 GB heap + 33 GB OS page cache` per node = **186–248 GB** total heap, plenty of headroom).

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Read Scaling:** Add **replica shards** (doubles read QPS per replica) and dedicated **coordinating nodes** for heavy aggregations.
- **Write Scaling:** Increase **primary shard count** (via rollover/new index) so indexing parallelizes across more data nodes.
- **Where It Stops:**
  1. **Shard Explosion (Oversharding):** Creating 10,000+ shards (e.g., 1 daily index $\times$ 50 tenants $\times$ 5 shards) bloats the **Cluster State** on the Master nodes and exhausts JVM heap just tracking shard metadata.
  2. **Master Node Bottleneck:** Mapping explosions (dynamic fields creating 50,000 unique field names) stall cluster-state updates across all nodes.
  3. **High-Cardinality Aggregations / Deep Pagination:** `terms` aggregations on high-cardinality fields (e.g., `user_id`) or deep `from/size` queries trigger **Circuit Breaker OOMs**.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Mechanism | Mitigation |
| :--- | :--- | :--- |
| **Mapping Explosion** | Unstructured JSON logs create thousands of dynamic fields, blowing up Cluster State and Master JVM heap. | Set `dynamic: false` or `strict` on log indices; cap `index.mapping.total_fields.limit` (default 1,000). |
| **Split-Brain / Master Instability** | Network partition or long GC pause causes two nodes to act as Master. | Run **3 dedicated Master-eligible nodes** (separate from heavy data/ingest nodes) so GC on data nodes never destabilizes cluster quorum. |
| **Circuit Breaker / Heap OOM** | Heavy wildcard (`*foo*`), regex, or high-cardinality `terms` aggregations exceed `indices.breaker.total.limit` (95% heap). | Circuit breakers reject bad queries (`CircuitBreakingException`) instead of crashing the JVM; block leading wildcards and enforce query timeouts. |
| **Bulk Queue Rejection (`429`)** | Segment merges saturate disk I/O, filling the `write` threadpool queue (default 200–10,000). | Buffer in Kafka/Logstash, increase `refresh_interval` (`30s`), use **auto-generated `_id`** (skips duplicate lookup), and retry `429`s with jittered backoff. |

---

## 6. Behaviour Under Traffic Spikes

- **10x Search Spike:** Add replica shards (or autoscale read replicas) and leverage Lucene's **node query cache** & OS page cache.
- **100x Spike (Search Storm or Log Flood):**
  - **Search Storm (e.g., expensive wildcard/aggregation):**
    - **Symptom:** Coordinating/data nodes hit 100% CPU; search queues fill; `429` rejections trigger client retries.
    - **Defense:**
      1. **Edge / App-Tier Caching:** Cache popular search queries/facets in Redis for 30–60s.
      2. **Query Guardrails:** Set `search.default_search_timeout` (e.g., `5s`), disable leading wildcards, and use `search_after` instead of deep `from/size`.
      3. **Shard Request Cache:** Enable `request_cache` on static/append-only indices for repeated aggregations.
  - **100x Log/Event Ingestion Flood:**
    - **Symptom:** `Translog` + segment merges saturate NVMe; `429 EsRejectedExecutionException` drops logs.
    - **Defense:** Always place **Kafka** (or SQS/Logstash) in front of Elasticsearch/OpenSearch as a shock absorber; temporarily raise `refresh_interval` to `60s` and set `number_of_replicas: 0` during emergency catch-up if durability allows.

---

## 7. Trade-Offs & Alternatives

| Dimension | Elasticsearch / OpenSearch | ClickHouse | PostgreSQL (`pg_trgm` / FTS) |
| :--- | :--- | :--- | :--- |
| **Full-Text & BM25** | Best-in-class (analyzers, fuzzy, highlight) | Basic (not a search engine) | Good for small/medium datasets |
| **Log/Metric Storage Cost** | High (inverted index + `_source` + replicas) | **3x–10x cheaper** (columnar compression) | High |
| **Aggregations (Billions of Rows)** | Slower, heap-sensitive | **Sub-second** vectorized OLAP | Slow on > 100M rows |
| **ACID Transactions** | None (eventual NRT ~1s) | None | Full ACID |

---

## 8. When to Use (and When NOT to Use)

- **Use Elasticsearch / OpenSearch when:** You need **full-text search** (autocomplete, typo tolerance, BM25 ranking, faceted e-commerce search), **hybrid vector + keyword search**, or interactive log/trace exploration (ELK / OpenSearch Dashboards).
- **Do NOT use Elasticsearch / OpenSearch as:**
  - Your **primary system of record** (no multi-doc ACID transactions; store source of truth in Postgres/MySQL/DynamoDB and sync via CDC/Kafka).
  - A pure **petabyte-scale analytical/metrics store** where full-text search isn't needed (ClickHouse or Prometheus/Mimir is 5x–10x cheaper).

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** Elasticsearch 8.x/9.x, OpenSearch 2.x/3.x, Apache Lucene, Logstash, Fluent Bit, OpenTelemetry Collector.
- **Golden Monitoring Signals:**
  - Cluster health (`green` / `yellow` / `red`—`red` means missing primary shards!).
  - JVM Heap usage (`< 75%` steady state) & **GC pause duration**.
  - `thread_pool.write.rejected` & `thread_pool.search.rejected` (`429` backpressure).
  - Segment count & merge time (`indices.merges.total_time`).
  - `unassigned_shards` & shard size distribution.
- **Cost Notes:** Storing raw JSON `_source` + inverted index + DocValues + `RF=2` can inflate storage **1.5x–3x** raw log size. Disable `_source` or `norms`/`index` on fields you never search, and use **Cold/Frozen tiers** (searchable snapshots on S3) for compliance logs.

---

## 10. Interview Questions

<details>
<summary>1. Why must Elasticsearch JVM heap never exceed ~31–32 GB even on a 256 GB RAM server?</summary>

Up to ~32 GB, the JVM uses **Compressed Ordinary Object Pointers (Compressed OOPs)**, storing 64-bit object references in 32 bits. Crossing ~32 GB disables Compressed OOPs, immediately wasting ~20–30% of heap on bloated pointers and increasing GC pause times. Meanwhile, **Lucene** relies heavily on the **OS Page Cache** (outside JVM heap) to cache immutable segment files and DocValues—so 50% RAM (`<= 31 GB` heap) + 50% OS Page Cache is optimal.
</details>

<details>
<summary>2. Why does deep pagination (`from=50000&size=20`) crash or stall Elasticsearch, and how do you fix it?</summary>

Because a query fans out to $S$ shards, each shard must independently sort and return **50,020** document IDs/scores to the coordinating node, which then sorts $S \times 50{,}020$ items in heap to pick 20! Fix it with **`search_after`** (cursor-based pagination using the last document's sort values + a **Point-in-Time (PIT)** snapshot) so every page stays $O(\text{size})$.
</details>

<details>
<summary>3. What is the difference between `refresh` and `flush` in Elasticsearch/Lucene?</summary>

- **`refresh`** (every `1s` by default) writes the in-memory indexing buffer to a new **immutable Lucene segment** in the OS page cache, making new documents **searchable** (Near-Real-Time).
- **`flush`** performs a Lucene `commit` (`fsync`s segments to physical disk) and truncates the **Translog** (WAL).
</details>

<details>
<summary>4. How do you handle a 100x log-ingestion spike without losing logs or crashing Elasticsearch?</summary>

Never point apps directly at Elasticsearch at high scale. Buffer through **Kafka** (or SQS), increase `index.refresh_interval` from `1s` to `30s–60s` to reduce segment-merge I/O, use auto-generated `_id`s (avoiding per-doc existence checks), and scale out ingest/data nodes horizontally.
</details>

<details>
<summary>5. Why is updating a single field on 1 million documents in Elasticsearch so expensive?</summary>

Lucene segments are **immutable**. An "update" actually reads the old `_source`, marks the old document as deleted in a `.liv` (live docs) bitmap, and **indexes a brand-new document** into a new segment—leaving dead data on disk until background segment merging reclaims it.
</details>

---

## 11. Further Reading
- [Elasticsearch Architecture & Tuning Docs](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [OpenSearch Documentation](https://opensearch.org/docs/latest/)
- [Data Storage Fundamentals](../02-data-storage/README.md)

---

**Navigation:** [Prev: 08 Apache Cassandra & ScyllaDB](./08-apache-cassandra-and-scylladb.md) | [Module Index](./README.md) | [Next: 10 ClickHouse](./10-clickhouse.md)
