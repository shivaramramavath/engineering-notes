# Google Search: Crawling, Indexing & Ranking (Real-World Case Study)

> A planet-scale web search engine that continuously discovers, fetches, deduplicates, and indexes tens of billions of documents while serving sub-second ranked results under massive query spikes.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Consistent Hashing](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Distributed Indexing & MapReduce](../04-distributed-systems-theory/README.md), [Caching & Load Shedding](../02-data-storage/README.md) |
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
- **Web Crawling:** Discover new URLs, re-crawl existing pages based on change frequency, respect `robots.txt` and per-host politeness limits, and render JavaScript-heavy pages.
- **Indexing:** Parse HTML, canonicalize URLs, detect near-duplicate content, extract link graphs, and build an inverted index + forward document store + vector/semantic index.
- **Query Serving & Ranking:** Accept natural-language queries, perform spell correction and query expansion, retrieve candidate documents across thousands of shards, score them (BM25 + link signals + ML rankers), and generate dynamic snippets.
- **Freshness:** Reflect breaking news and live events in search results within seconds to minutes, while static pages refresh on a multi-day/week cadence.

### Non-Functional Requirements
- **Latency:** Search p99 < 300 ms end-to-end (p50 < 80 ms) despite fanning out to thousands of index shards.
- **Availability:** 99.99%+ for query serving; degraded (partial shard results, cached results) is strongly preferred over HTTP 500s.
- **Scale:** Tens of billions of indexed documents; hundreds of thousands of queries per second (QPS) with extreme breaking-news spikes.
- **Politeness & Safety:** Never DDoS small origin web servers during crawling; filter malware, spam, and link farms.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative** sizing estimates for a global web search engine, not official Google internal metrics.

### Assumptions (Illustrative)
- **Indexed Corpus:** $100 \times 10^9$ (100 billion) web pages.
- **Average Raw HTML Size:** 50 KB per page (compressed ~10 KB).
- **Re-crawl Cadence:** Average 30 days (hot news sites every few minutes; archival pages every few months).
- **Search Query Traffic:** 100,000 QPS average, 3x daily peak (300,000 QPS), 10x–100x breaking-news spikes.

### Crawling & Storage Math
- **Average Crawl Rate:**
  $$\frac{100 \times 10^9 \text{ pages}}{30 \times 86{,}400 \text{ s}} = \frac{10^{11}}{2{,}592{,}000} \approx 38{,}580 \text{ pages/sec}$$
- **Crawl Ingress Bandwidth:**
  $$38{,}580 \text{ pages/s} \times 50 \text{ KB} \times 8 \text{ bits/byte} \approx 15.43 \text{ Gbps}$$
- **Raw HTML Corpus Size:**
  $$100 \times 10^9 \times 50 \text{ KB} = 5.00 \text{ PB (uncompressed)}, \quad \sim 1.00 \text{ PB (compressed)}$$
- **Inverted Index Size (Rule of Thumb):** Typically ~10–20% of raw text plus positional/scoring metadata $\approx$ **1–2 PB** across the fleet, sharded into **~1,000–2,000 index shards** (1 TB/shard) kept in RAM/NVMe for microsecond postings-list intersection.

### Query Serving Math
- **Average QPS:** 100,000 QPS.
- **Daily Peak QPS (3x):** 300,000 QPS.
- **10x Flash Spike (e.g., global event):** 1,000,000 QPS.
- **100x Extreme Anomaly / Bot Storm:** 10,000,000 QPS (must be absorbed by edge cache + rate limiting + tail-latency hedging).

---

## 3. API Design

### Public Search API
```http
GET /v1/search?q=distributed+consensus+raft&lang=en&country=US&page=1&num=10
Accept: application/json
```
- **Response (`200 OK`):**
  - `query_normalized`, `spell_correction` (if applied)
  - `results[]`: `{ doc_id, url, title, snippet, score_debug_token }`
  - `metadata`: `{ total_estimated_hits, partial_results: false, took_ms: 42 }`

### Internal Index-Shard Scatter-Gather RPC (gRPC / Protobuf)
```protobuf
message ShardSearchRequest {
  repeated string terms = 1;
  bytes query_embedding = 2;
  int32 top_k = 3;          // e.g., 100 per shard
  int64 deadline_ms = 4;    // strict tail-cut budget, e.g., 60ms
}
```
- **Strict Deadlines:** Every scatter-gather RPC carries an absolute deadline so straggler shards are dropped rather than stalling the entire user response.

---

## 4. Data Model & Storage Choices

| Data Store | What It Holds | Engine / Pattern | Why |
| :--- | :--- | :--- | :--- |
| **URL Frontier** | Prioritized crawl queue + per-host politeness timers | Partitioned queues (by domain hash) + RocksDB/Bigtable | Enforces `1 req / N sec` per host without head-of-line blocking across domains. |
| **Crawl / Document Store** | Raw HTML, parsed DOM, canonical URL, crawl timestamp, content hash | Distributed wide-column store (Bigtable-style) + blob storage | Append-friendly, petabyte-scale compression, fast range scans for batch re-indexing. |
| **Inverted Index** | `term -> [(doc_id, tf, positions, static_rank), ...]` | Custom immutable index segments in RAM + NVMe mmap | Zero-copy postings-list intersection in microseconds; immutable segments avoid lock contention. |
| **Forward / Snippet Store** | `doc_id -> {title, url, compressed_text}` | Sharded key-value store on NVMe SSDs | Only fetched for the final top-10/top-20 winning documents to build snippets. |
| **Link Graph & Authority** | Directed web graph (`url_a -> url_b`) | Distributed graph / MapReduce batch tables | Computes PageRank / anchor-text signals offline and incrementally. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    U[User / Browser] --> EDGE[Edge POP & Query Cache]
    EDGE --> QFE[Query Frontend & Rewriter]
    QFE --> ROOT[Root Scatter-Gather]
    ROOT --> SHARD1[Index Shard 1..N]
    ROOT --> SHARD2[Index Shard N+1..M]
    ROOT --> RANK[ML Re-Ranker & Snippet Fetch]
    RANK --> FWD[Forward Doc Store]

    SEED[URL Frontier] --> CRAWL[Distributed Crawlers]
    CRAWL --> PARSE[Parser, Render & SimHash Dedup]
    PARSE --> DOCS[Document Store]
    DOCS --> IDX[Indexer & Segment Builder]
    IDX --> SHARD1
    IDX --> SHARD2
```

**Legend:**
- **Top Path (Query Serving):** Sub-100 ms read path: Edge Cache -> Query Rewriter -> Root Scatter-Gather -> Document-Partitioned Index Shards -> ML Re-Ranker -> Snippet assembly.
- **Bottom Path (Crawl & Index):** Continuous asynchronous pipeline: URL Frontier -> Crawlers (with politeness) -> Parser/Dedup -> Document Store -> Incremental Indexer pushing immutable segments to shards.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Document-Partitioned vs. Term-Partitioned Index
- **Term-Partitioned:** All postings for `"distributed"` live on Shard A; `"consensus"` on Shard B. Requires shipping massive postings lists across the network for multi-word `AND` queries and creates severe hot spots on common words.
- **Document-Partitioned (Chosen):** Each shard holds a full inverted index for `1/N` of the web corpus (e.g., 50M–100M docs). Every query fans out to all shards; each shard performs local postings intersection in RAM and returns only its top-$K$ (`K=50..100`) doc IDs. Network traffic is tiny, and load balances naturally.

### 6.2 Crawling Politeness, Spider Traps & Deduplication
- **Two-Level URL Frontier:**
  - *Front queues* prioritize by page importance / freshness (e.g., news sites high priority).
  - *Back queues* map one queue per host/domain, with a min-heap keyed by `next_allowed_fetch_time`. A worker pops a host, fetches one URL, and re-inserts the host with `now + politeness_delay` (respecting `Crawl-delay` in `robots.txt`).
- **Spider Traps:** Dynamically generated infinite URLs (e.g., `?date=2099-01-01...`) are capped by max URL depth, repeating path-segment detection, and per-domain crawl budgets.
- **Deduplication:** Exact duplicates use cryptographic hashes (SHA-256); near-duplicates (boilerplate changes, timestamps) use **SimHash** (64-bit locality-sensitive hash) so pages within Hamming distance $\le 3$ are collapsed to a single canonical URL.

### 6.3 Multi-Stage Ranking Pipeline
Evaluating a deep neural ranker across 100B pages per query is impossible. Search uses a **funnel**:
1. **Retrieval (L0):** Inverted index intersection + lightweight ANN (Approximate Nearest Neighbor) vector search narrows 100B docs to ~10,000 candidates per query (~10–20 ms across shards).
2. **Fast Scoring (L1):** Linear / GBDT model using BM25, PageRank, freshness, and query-term proximity trims 10,000 -> 200 docs.
3. **Deep Re-Ranking (L2):** Transformer/cross-encoder models + personalization/diversity rules score the top 200 -> final 10 results, then fetch snippets from the Forward Store.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (100K QPS, 100B docs)** | Document-partitioned shards in RAM/NVMe; Edge query cache for head queries; async batch + incremental indexing. |
| **10x (1M QPS)** | Increase query-result cache TTL for trending queries (e.g., 10–30s); tiered index (hot tier in RAM for top 10% popular/fresh docs, warm tier on NVMe for long tail); hedged requests for tail latency. |
| **100x (10M QPS)** | Aggressive early-termination in shards (stop scanning postings once $K$ high-static-rank docs are found); shed L2 neural re-ranking and fall back to L1 GBDT; serve cached/partial results (`partial_results: true`). |
| **Multi-Region** | Full replica of the serving index in multiple global regions (Anycast DNS -> nearest POP/DC). Crawlers run distributed near content regions; index segments are built centrally or regionally and replicated asynchronously. |

---

## 8. Bottlenecks & Hot Spots

1. **Tail Latency Amplification (Scatter-Gather):** Fanning out to 1,000 shards means the response time is the `max()` of 1,000 servers. If 1% of shards take >100 ms, nearly 100% of queries hit a slow shard ($1 - 0.99^{1000} \approx 99.996\%$).
   - *Mitigation:* **Hedged requests** (if a shard replica doesn't reply in 15 ms, send to a second replica) + **strict partial-result deadlines** (return results from 98% of shards at 60 ms).
2. **Celebrity / Breaking-News Hot Queries:** A sudden global event (e.g., World Cup goal, major outage) drives millions of identical queries (`"why is X down"`) in seconds.
   - *Mitigation:* Edge and Query-Frontend **singleflight / request coalescing** + short-TTL (5–30s) result caching.
3. **Crawl Frontier Skew:** Popular domains have millions of discovered links while small domains have 10.
   - *Mitigation:* Consistent hashing by domain for back-queues + strict per-domain crawl quotas.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Viral Query Spike:** Query-result cache hit rate jumps from ~30% to >90% because viral spikes are heavily concentrated on a few thousand queries. Request coalescing collapses 100,000 concurrent identical cache misses into 1 backend scatter-gather.
- **100x Bot / Scraper Flood:** Edge WAF and token-bucket rate limiters per IP/ASN challenge suspicious clients; unauthenticated scrapers are shed before reaching the Root Scatter-Gather tier.
- **Graceful Degradation Ladder:**
  1. Skip L2 neural re-ranking -> use L1 BM25 + static rank.
  2. Query only the **Hot Tier** index (top 10–20% highest-quality/freshest docs) instead of the full corpus.
  3. Drop straggler shards at 40 ms instead of 60 ms.
  4. Serve slightly stale cached SERPs (stale-while-revalidate).

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **10% of Index Shards Crash** | Recall drops slightly | Health-check / RPC timeout | Root routes to replica shards; if both replicas down, return `partial_results: true`. |
| **Crawler Infinite Loop (Spider Trap)** | Wasted crawl bandwidth | Domain URL-depth & duplicate-SimHash alarm | Auto-blacklist URL pattern; cap domain frontier budget. |
| **Bad Index Push (Corrupt Segment)** | Wrong/empty rankings | Canary shard regression check (NDCG drop) | Instant rollback to previous immutable index segment. |
| **Data Center Power/Network Outage** | Regional capacity loss | Global BGP / Anycast health check | Drain traffic to adjacent regions; shed L2 ML ranking to absorb 2x regional load. |

---

## 11. Consistency & Correctness Choices

- **Eventual Consistency for Index Freshness:** A newly published page does not need to be globally searchable within milliseconds. A 1–5 minute lag for breaking news (via a separate **Fresh/Real-Time Index** tier) and days for static pages is acceptable.
- **Immutable Segments:** Index updates never mutate live postings lists in place; new segments are built atomically and swapped via pointer/manifest flip, guaranteeing lock-free, consistent reads during queries.

---

## 12. Security & Abuse Prevention

- **SEO Spam & Link Farms:** Graph-based spam detection (TrustRank, link-velocity anomaly detection) + ML classifiers demote keyword-stuffed or cloaked pages (where crawler sees different HTML than users).
- **Crawler SSRF & Malicious Payloads:** Crawlers run in isolated sandboxes with strict egress firewall rules blocking RFC1918/private IPs (`10.0.0.0/8`, `169.254.169.254`) so a malicious `Location:` redirect cannot probe internal infrastructure.
- **Query Scraping Protection:** Rate limiting, TLS fingerprinting, and behavioral bot detection at the Edge POP.

---

## 13. Observability & SLOs

- **SLIs / SLOs:**
  - Availability: 99.99% successful SERP responses (including graceful partial-shard responses).
  - Latency: p50 < 80 ms, p99 < 300 ms.
  - Freshness: Breaking-news crawl-to-index p95 < 2 minutes.
  - Relevance: Offline NDCG@10 and online click-through / reformulation rate.
- **Key Dashboards:** Shard tail latency (p99/p999), hedged-request rate, cache hit ratio, crawler politeness queue depth, and index-build lag.

---

## 14. Cost & Efficiency

- **Tiered Indexing (RAM vs. NVMe):** Keeping 100B documents entirely in RAM is cost-prohibitive. Placing the top 10–15% most-queried/highest-PageRank documents in a **RAM Hot Tier** and the remaining 85% on **NVMe Warm/Cold Tiers** cuts RAM cost by ~6–8x while serving most queries from RAM.
- **Early Termination:** Sorting postings lists by static rank (PageRank) rather than `doc_id` allows shards to stop scanning after finding $K$ strong matches, slashing CPU per query.
- **Compression:** Delta-encoding + bit-packing (PForDelta / SIMD-BP128) on `doc_id` postings lists shrinks index footprint by 4–6x and improves CPU cache utilization.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Index Partitioning** | Document-partitioned | Term-partitioned | Doc-partitioned fans out to all shards (higher CPU/RPC fanout) but avoids massive network transfers and hot-term skew. |
| **Freshness Architecture** | Dual-tier (Batch Main Index + Streaming Real-Time Index) | Single monolithic batch rebuild | Dual-tier adds merge complexity at query time but gives sub-minute freshness for breaking news. |
| **Tail Latency Control** | Hedged requests + partial results | Wait for 100% of shards | Slight extra read load (~2–5% hedged RPCs) in exchange for bounded p99 latency. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you handle a query with 10 very common stop-words like "to be or not to be" without scanning billions of postings?</summary>

- **Answer:** Index **n-gram / phrase postings** or **next-word indexes** for common phrases, and sort postings lists by static document quality (impact-ordered / WAND / Block-Max WAND). Block-Max WAND skips entire blocks of postings whose maximum possible BM25 score cannot beat the current $K$-th best heap threshold.

</details>

<details>
<summary>2. Why does a single slow shard ruin p99 latency, and how do you mathematically prove hedged requests help?</summary>

- **Answer:** With $N=1{,}000$ shards, if each shard has $p=0.01$ probability of >100 ms tail latency, the probability all 1,000 finish in <100 ms is $0.99^{1000} \approx 0.000043$ (99.996% of queries hit a slow shard!). Sending a hedged request after 15 ms (only ~2% overhead if p98 < 15 ms) turns the per-shard tail probability from $p$ to $p^2 = 0.0001$, making $0.9999^{1000} \approx 90.5\%$ finish cleanly, and dropping the remaining 9.5% stragglers at the 60 ms deadline.

</details>

<details>
<summary>3. How do you crawl Single-Page Applications (SPAs) that render content only via JavaScript?</summary>

- **Answer:** Use a **two-wave indexing** pipeline: Wave 1 fetches raw HTML cheaply and indexes static links/text immediately. Pages flagged as needing JS execution (empty body, React/Angular/Vue signatures) enter a **Headless Browser Rendering Queue** (e.g., sandboxed Chromium workers) with strict CPU/time budgets (e.g., 5 seconds max) to extract the hydrated DOM.

</details>

<details>
<summary>4. What happens if a breaking news event causes 500,000 users to search the exact same query in 1 second?</summary>

- **Answer:** Edge POPs and Query Frontends use **singleflight (request coalescing)** on normalized queries (`lowercase`, trimmed) plus a short 5–30 second TTL cache. Only 1 request hits the index shards; the other 499,999 wait on the in-flight promise or read the cached SERP.

</details>

<details>
<summary>5. How do you update PageRank for 100 billion pages when new pages are crawled every second?</summary>

- **Answer:** Full global PageRank is recomputed periodically in batch (MapReduce / Pregel-style graph processing), while **incremental/local signals** (freshness boost, domain authority, click/anchor signals on new links) are applied immediately in the Real-Time Index tier until the next global graph pass.

</details>

<details>
<summary>6. How do you prevent a malicious site from using your crawler to DDoS a third-party victim?</summary>

- **Answer:** Never follow `302` redirects blindly across domains without applying the **destination domain's** politeness queue and crawl budget. Strip internal/private IP targets at DNS resolution time (SSRF protection) and enforce per-IP rate limits even if multiple hostnames resolve to the same origin IP.

</details>

---

## 17. Strong vs Weak Interview Answer

| Dimension | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Indexing** | "Store web pages in Elasticsearch or SQL `LIKE`." | Explains document-partitioned inverted index, immutable segments, Block-Max WAND early termination, and RAM vs. NVMe tiering. |
| **Crawling** | "Use a BFS queue and download everything." | Designs a two-level URL frontier (priority + per-host politeness), SimHash dedup, spider-trap caps, and two-wave JS rendering. |
| **Tail Latency** | "Just add more servers." | Identifies scatter-gather tail amplification ($1 - (1-p)^N$), hedged requests, and strict deadline-based partial results. |
| **Spikes** | "Autoscaling handles it." | Explains singleflight coalescing, short-TTL edge caching, and shedding L2 ML re-ranking under 10x–100x load. |

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

### DOCUMENTED (Verified Public Sources)
- **Original Google Architecture & PageRank:** Sergey Brin and Lawrence Page, *"The Anatomy of a Large-Scale Hypertextual Web Search Engine"* (WWW7, 1998) — https://research.google/pubs/the-anatomy-of-a-large-scale-hypertextual-web-search-engine/
- **MapReduce & Bigtable Foundations:** Dean & Ghemawat (*MapReduce*, OSDI 2004) and Chang et al. (*Bigtable*, OSDI 2006) — originally built to power Google's web indexing and crawl storage pipelines (see [SD_FACTS.md](../SD_FACTS.md)).
- **Caffeine Indexing System (2010):** Google officially documented moving from batch index updates to incremental indexing (*"Our new search index: Caffeine"*, Google Official Blog, 2010) — https://googleblog.blogspot.com/2010/06/our-new-search-index-caffeine.html
- **Tail at Scale & Hedged Requests:** Jeffrey Dean and Luiz André Barroso, *"The Tail at Scale"* (Communications of the ACM, 2013) — https://research.google/pubs/the-tail-at-scale/ — documents hedged requests and tied requests for large scatter-gather search workloads.

### INFERRED (Engineering Deductions)
- Modern Google Search combines sparse inverted-index retrieval with dense neural/vector retrieval and multi-stage Transformer re-ranking (e.g., RankBrain/BERT/MUM announcements), partitioned across tiered RAM/SSD shards.
- Breaking-news freshness relies on a separate fast-path ingestion/index tier merged at query time with the main web index.

### OUR DESIGN (First-Principles Design in This Note)
- The exact capacity math (100B pages, 38,580 crawl pages/s, 100K–300K QPS, 10x/100x spikes), specific gRPC scatter-gather schemas, and 4-step degradation ladder are **our illustrative design** built from first principles.

---

## 19. Sources & Further Reading
- [The Anatomy of a Large-Scale Hypertextual Web Search Engine (Brin & Page, 1998)](https://research.google/pubs/the-anatomy-of-a-large-scale-hypertextual-web-search-engine/)
- [The Tail at Scale (Dean & Barroso, 2013)](https://research.google/pubs/the-tail-at-scale/)
- [Our new search index: Caffeine (Google Blog, 2010)](https://googleblog.blogspot.com/2010/06/our-new-search-index-caffeine.html)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: Amazon & Prime Day Flash Traffic](./18-amazon-and-prime-day-flash-traffic.md) | [Module Index](./README.md) | [Next: Google Docs & Notion Collaboration](./20-google-docs-and-notion-collaboration.md)
