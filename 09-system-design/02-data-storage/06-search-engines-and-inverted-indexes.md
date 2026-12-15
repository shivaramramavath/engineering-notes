# Search Engines & Inverted Indexes

> Search engines (Elasticsearch, OpenSearch, Apache Lucene) turn full-text queries into sub-50ms lookups by tokenizing documents into an inverted index of sorted postings lists and ranking matches with BM25—at the cost of higher write amplification and heap/disk overhead.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [Document Databases](./01-document-databases.md), [Back-of-the-Envelope Estimation](../00-foundations/03-back-of-the-envelope-estimation.md) |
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
- **Plain-English Definition:** A search engine (e.g., Elasticsearch, OpenSearch, Meilisearch) indexes unstructured or semi-structured text so users can run fuzzy, ranked keyword queries (`"running shoes"~2`), faceted filters, and aggregations in milliseconds.
- **Formal Precision:** Built on **Apache Lucene**, each shard maintains immutable **segments** containing a **Finite State Transducer (FST)** term dictionary in RAM, compressed **postings lists** (sorted `doc_id` arrays + term frequencies/positions) on disk, and **BM25** relevance scoring.
- **Why It Exists:** A B-tree index in SQL can find exact prefixes (`LIKE 'run%'`), but cannot efficiently answer `LIKE '%shoes%'` across 1 billion documents, handle typos/stemming (`"running" -> "run"`), or rank results by relevance.

---

## 2. Intuition & Mental Model
Think of the **index at the back of a textbook**:
- Instead of reading every page from 1 to 1,000 to find `"consistent hashing"` (**forward scan**), you flip to the back (`"hashing" -> [pages 14, 88, 312]`, `"consistent" -> [pages 14, 88]`) and intersect the two short sorted lists (`[14, 88]`).
- **BM25 Ranking:** Page 14 mentions `"consistent hashing"` 8 times in a short paragraph (high **TF**), and `"hashing"` is a rarer word than `"the"` (high **IDF**), so Page 14 ranks #1.
- **Immutable Segments:** Instead of erasing and rewriting the textbook index on every edit, Lucene prints tiny **addendum pamphlets (segments)** every 1 second (`refresh_interval`), then periodically merges pamphlets into a clean volume in the background.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    Doc[JSON Doc] --> Analyze[Analyzer: Tokenize + Stem]
    Analyze --> Shard[Primary Shard: Lucene Index]
    Shard -->|Every 1s| Seg[(Immutable Segment: FST + Postings)]
    Query[Search Query] --> Coord[Coordinator Node]
    Coord -->|Scatter| Shard
    Coord -->|Gather Top-K| Rank[Merge & Return Top-K]
```

*Legend:* `Analyzer` = lowercasing, stop-words, stemming; `FST` = compressed prefix trie in RAM pointing to disk offsets; `Scatter-Gather` = Phase 1 collects `(doc_id, score)` from shards, Phase 2 fetches full `_source` docs for final Top-K.

1. **Ingestion & Near-Real-Time (NRT) Search:** Writes append to a **translog** (WAL) and an in-memory buffer. Every `1s` (`refresh_interval`), the buffer flushes to the OS page cache as a searchable **immutable segment**—making search *near-real-time* (not immediately visible on write).
2. **Query Execution (Scatter-Gather):**
   - **Query Phase:** Coordinator broadcasts query to 1 replica of every shard. Each shard intersects postings lists (using skip pointers / Block-Max WAND) and returns only the top `K` `(doc_id, bm25_score)` pairs.
   - **Fetch Phase:** Coordinator merges the top `K` globally, then fetches full JSON `_source` documents only for those winning `K` IDs.
3. **BM25 Scoring Formula:**
   $$\text{BM25}(D, Q) = \sum_{t \in Q} \text{IDF}(t) \cdot \frac{f(t, D) \cdot (k_1 + 1)}{f(t, D) + k_1 \cdot \left(1 - b + b \cdot \frac{|D|}{\text{avgdl}}\right)}$$
   BM25 improves on TF-IDF by **saturating term frequency** (repeating a word 100 times doesn't give 100x score) and **normalizing by document length** (`|D| / avgdl`).

---

## 4. Worked Math / Estimation / Simulation
Consider indexing **1 billion documents** averaging **2 KB** of JSON text each:
- **Storage Sizing:**
  $$\text{Raw Document Size} = 10^9 \times 2{,}048\text{ B} = 1.86\text{ TB}$$
  With the inverted index, doc values (for sorting/aggregations), and norms adding `~0.5x` overhead:
  $$\text{Index + Raw Footprint} = 1.86\text{ TB} + 0.93\text{ TB} = 2.79\text{ TB}$$
  With `1` replica (`RF = 2`) and keeping shards `~30–50 GB` for fast recovery, we need `~60–90` primary shards (`~5.58 TB` total across primaries + replicas).
- **OS Page Cache Rule:** Lucene relies heavily on the **OS file-system cache** (not JVM heap!) to keep postings lists hot. A common rule is to give the JVM heap `50%` of RAM (capped at `<= 31 GB` to preserve compressed OOPs pointers) and leave the other `50%+` of RAM for the OS page cache.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Scale | Architecture | Indexing & Query Strategy | What Saturates First |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 3-node cluster (`1` replica) | Default `1s` refresh, standard analyzers | JVM heap (deep pagination / fielddata), unindexed wildcard queries |
| **10x** | 10–30 data nodes + dedicated master nodes | Tune `refresh_interval` (`30s` for logs), use `keyword` vs `text` mappings, `search_after` instead of `from/size` | Segment merge disk I/O, scatter-gather coordinator fan-out |
| **100x** | Hot/Warm/Cold tiers + routing keys (shard by `tenant_id`) | Route queries to 1 shard via `routing=tenant_id` (eliminates scatter-gather); roll over time-based indexes (ILM) | Cluster state metadata size (too many shards!), thread-pool queue rejections |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Deep Pagination OOM** | Nodes crash with `OutOfMemoryError` or circuit-breaker trips | Bot or user requests `from=100000&size=50` across 50 shards (sorting `5M` docs!) | Forbid deep `from/size`; use `search_after` (cursor) or `point_in_time` |
| **Shard Oversharding** | Master node CPU 100%, slow cluster state updates | Creating thousands of tiny daily indexes (`10,000+` shards) | Target `10–50 GB` per shard; use Index Lifecycle Management (ILM) rollover |
| **Segment Merge Storm** | Search P99 jumps 10x during bulk reindex | Heavy writes create thousands of tiny segments; Lucene merges saturate NVMe | Increase `refresh_interval` (`30s`), throttle bulk indexing, use `routing` |
| **Expensive Regex / Wildcard Spike** | Search thread pool saturates (`429 Too Many Requests`) | Leading-wildcard queries (`*shoes*`) scan the entire FST term dictionary | Disable leading wildcards, use `edge_ngram` at index time for autocomplete |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Elasticsearch / OpenSearch** | Rich full-text BM25, fuzzy, faceted aggregations, horizontal sharding | Not a primary ACID store (NRT `1s` lag), heavy RAM/disk footprint | Product search, log analytics, autocomplete, hybrid lexical+vector |
| **PostgreSQL Full-Text (`tsvector` + GIN)** | Zero extra infra, ACID consistent with source rows | Slower complex aggregations, weaker BM25/fuzzy & horizontal scale | Small/medium search (`< 10–50M` docs) already in Postgres |
| **Vector DB (HNSW)** | Semantic meaning ("cheap flights" matches "budget airfare") | Weak at exact part numbers/SKUs (`"XPS-9320"`) | Semantic RAG & similarity search (often paired with BM25!) |

---

## 8. When to Use (and When NOT to Use)
- **Use a Search Engine when:** You need full-text relevance ranking (BM25), typo tolerance, faceted filtering (`brand`, `price_range`, `rating` counts), or log/observability search.
- **Do NOT use a Search Engine as your primary System of Record:** Elasticsearch is NRT (1s refresh delay) and lacks multi-document ACID transactions—always keep the source of truth in an RDBMS/Document/Object store and sync via CDC/Kafka.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is an inverted index faster than a SQL `LIKE '%term%'` query?</summary>

- **Concise Answer:** `LIKE '%term%'` forces a full sequential scan of every row. An inverted index pre-tokenizes text into a sorted term dictionary (FST in RAM) pointing directly to sorted `doc_id` postings lists, turning a full table scan into a fast list intersection.
- **Go Deeper:** Even `LIKE 'term%'` in a B-tree only matches prefixes of the *entire column*, not words inside a paragraph—an inverted index tokenizes every word independently.
- **Common Trap:** Indexing `keyword` fields as `text` (or vice versa)—IDs/SKUs should be `keyword` (exact match, no stemming), while prose should be `text`.
</details>

<details>
<summary>2. [Intermediate] Why is deep pagination (`from=50000, size=20`) catastrophic in a distributed search cluster?</summary>

- **Concise Answer:** Because shards are independent, each of the `S` shards must compute and return `50,020` sorted results to the coordinator (`S * 50,020` items), which then sorts them all just to discard `49,980` items!
- **Go Deeper:** At `S = 50` shards, one request allocates and sorts `2.5 million` score entries in coordinator heap—a few concurrent bots will OOM the node. Use `search_after` (keyset/cursor pagination) instead.
- **Common Trap:** Allowing arbitrary `page=N` parameters in public search APIs without capping `max_result_window` (default 10,000).
</details>

<details>
<summary>3. [Intermediate] Why does Elasticsearch cap JVM heap at ~31 GB even on a 128 GB RAM server?</summary>

- **Concise Answer:** Above ~32 GB, the JVM loses **Compressed OOPs** (32-bit object pointers), wasting ~20–30% more heap and increasing GC pauses—and Lucene needs the remaining OS RAM for its **filesystem page cache** to keep disk postings lists hot.
- **Go Deeper:** Leaving 50%+ of host RAM to the Linux page cache lets Lucene read compressed postings lists at memory speed without JVM GC overhead.
- **Common Trap:** Giving 90% of server RAM to the JVM heap, starving the OS page cache and causing constant disk thrashing.
</details>

<details>
<summary>4. [Advanced] How does Block-Max WAND speed up Top-K BM25 queries?</summary>

- **Concise Answer:** Instead of scoring every document in a 10M-entry postings list (e.g., for a common word like `"the"`), Block-Max WAND stores the maximum possible BM25 score per 128-doc block and **skips entire blocks** whose upper-bound score cannot beat the current K-th best score.
- **Go Deeper:** This cuts latency by 5x–10x on multi-term queries when users only need the Top 10 results (without needing exact total hit counts).
- **Common Trap:** Computing exact `total_hits` on every query—forcing Lucene to scan all matching docs disables Block-Max WAND early termination (`track_total_hits: false` or cap at 10,000).
</details>

<details>
<summary>5. [Advanced] How do you keep PostgreSQL and Elasticsearch in sync reliably under 10x write spikes?</summary>

- **Concise Answer:** Use the **Transactional Outbox + CDC (Debezium -> Kafka -> Search Indexer)** pattern rather than dual-writing from application code.
- **Go Deeper:** Dual-writes (`db.save(); es.index();`) silently diverge on partial failures or retries. CDC streams committed WAL events into Kafka, allowing bulk-batched, idempotent upserts into Elasticsearch without slowing down the OLTP write path.
- **Common Trap:** Doing synchronous `es.index()` inside the user checkout/signup HTTP request—when ES pauses for segment merges, your OLTP API times out.
</details>

---

## 10. Further Reading
- [Elasticsearch: The Definitive Guide & Architecture](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Apache Lucene & BM25 Scoring](https://lucene.apache.org/)

---

**Navigation:** [Prev: 05 Time-Series Databases](./05-time-series-databases.md) | [Module Index](./README.md) | [Next: 07 Vector Databases](./07-vector-databases.md)
