# Web Crawler & Politeness (Classic System Design Problem)

> Design a distributed web crawler fetching `1B pages/month` (`386` avg / `1,157` peak pages/sec, `100 TB/month`) with Mercator-style per-host politeness queues, Bloom-filter + disk URL deduplication (`11.98 GB` RAM for `10B` URLs), local DNS caching, and spider-trap protection.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [Bloom Filters & Hashing](../06-scalability-and-patterns/README.md), [Distributed Queues](../05-messaging-and-streaming/README.md), [DNS & Networking](../01-networking-and-edge/README.md) |
| **Time to Read** | 25–30 minutes |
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
1. **Seed & Discover:** Start from seed URLs, fetch HTML, extract outbound links, and enqueue unseen URLs.
2. **Politeness (`robots.txt` & Crawl-Delay):** Respect `robots.txt` directives and never overwhelm a single host/IP with concurrent requests.
3. **Prioritization (Freshness & Importance):** Crawl high-value/frequently changing pages (news, homepages) more often than static archives.
4. **Deduplication (URL & Content):** Avoid crawling the same URL twice and detect near-duplicate page content (mirrors).
5. **Extensibility:** Pluggable parsers/pipelines for search indexing, link-graph analysis, or LLM training corpora.

### Non-Functional Requirements
- **Scalability:** `1B` pages/month (`~33.3M/day`), scalable to `10B+` pages/month.
- **Robustness:** Survive malformed HTML, infinite spider traps, hung TCP sockets, and malicious redirects.
- **Politeness:** Strictly `<= 1` concurrent connection and configurable delay (e.g., `1–5s`) per destination domain/IP.

### Key Clarifying Questions to Ask
- *Static HTML or JavaScript-rendered SPAs?* Primarily HTTP/HTML (`curl`-style async fetchers), with a small headless-browser (Playwright/Chromium) pool reserved for JS-heavy domains due to `100x` higher CPU/RAM cost.
- *What is the recrawl cadence?* Adaptive based on page change frequency (`1h` for news, `30d` for static pages).

---

## 2. Capacity Estimation (Worked Math)

Assumptions: `1B pages/month` (`30 days`), `3x` peak factor, avg page size `100 KB` compressed (`500 KB` raw), `10B` historical URLs tracked in Bloom Filter at `p = 0.01` (`1%` false-positive rate).

| Metric | Formula | Value |
| :--- | :--- | :--- |
| **Average Crawl QPS** | `1B / (30 * 86,400 s)` | **`386 pages/sec`** |
| **Peak Crawl QPS (3x)** | `386 * 3` | **`1,157 pages/sec`** |
| **10x / 100x Crawl Spike** | `1,157 * 10` / `* 100` | **`11.6K/s`** / **`115.7K/s`** |
| **Monthly Storage (Compressed)** | `1B * 100 KB` | **`100 TB/month`** (`1.2 PB/year`) |
| **Peak Download Bandwidth** | `1,157 * 100 KB * 8 bits` | **`925.9 Mbps`** (`~1 Gbps`) |
| **URL Bloom Filter RAM (`10B` URLs, 1% FP)** | `-n * ln(p) / (ln(2)^2) / 8` | **`11.98 GB`** (`k = 7` hashes) |

---

## 3. API Design (Internal Control Plane)

| Endpoint / Interface | Method | Purpose |
| :--- | :--- | :--- |
| `POST /v1/seeds` | `POST` | Submit seed URLs with priority and crawl depth |
| `GET /v1/frontier/stats` | `GET` | Inspect queue depth per priority tier and blocked domains |
| `POST /v1/domains/{host}/block` | `POST` | Emergency domain blocklist / rate override |
| `Kafka: crawled-pages` | Stream | Emits `(url, content_hash, s3_uri, extracted_links)` to downstream indexers |

---

## 4. Data Model & Storage Choices

- **URL Frontier (Mercator Architecture: RocksDB / Disk-Backed Priority + Host Queues):**
  - `10B` URLs cannot live purely in RAM without massive cost; store queued URLs in **sharded RocksDB / SSD-backed queues** partitioned by `hash(domain)`.
- **URL Seen Set (Two-Tier Dedup):**
  - **Tier 1 (RAM):** Sharded **Bloom Filter** (`11.98 GB` for `10B` URLs at `1%` FP). Answers "definitely not seen" in `< 1 us`.
  - **Tier 2 (SSD):** **RocksDB** (`url_hash -> last_crawled_ts, etag`) checked only on Bloom filter positive (`1%` FP + true hits) to confirm exact existence.
- **Crawled Content (Object Store: S3 / GCS):**
  - Store compressed HTML (`zstd`) keyed by `content_sha256` (automatic content-level dedup for mirror pages) and metadata in ScyllaDB/Postgres.
- **Robots.txt & DNS Cache (Redis / Local LRU):**
  - `robots:{domain}` cached for `24h`; `dns:{domain}` cached per TTL (respecting minimum `60s` floor).

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Seed["Seed / Extracted URLs"] --> Dedup["URL Dedup (Bloom + RocksDB)"]
    Dedup -->|"Unseen"| FrontQ["Priority Queues (Front)"]
    FrontQ --> Router["Host Hash Router"]
    Router -->|"1 Queue/Host"| BackQ["Politeness Queues (Back)"]
    BackQ -->|"Heap: next_fetch_ts"| Fetch["Async Fetcher Workers"]
    Fetch --> DNS["Local DNS Cache"]
    Fetch --> Rob["robots.txt Cache"]
    Fetch -->|"HTTP GET"| Web(("Public Web"))
    Fetch --> Parse["HTML Parser & SimHash"]
    Parse -->|"Store Body"| S3[("S3 + Metadata DB")]
    Parse -->|"New Links"| Dedup
```

**Legend:** Unseen URLs pass through the two-tier Bloom+RocksDB deduplicator into Mercator-style **Front Queues** (priority) and **Back Queues** (one FIFO per domain/host, scheduled by a min-heap of `next_fetch_ts`). Fetchers use local DNS and `robots.txt` caches, download pages asynchronously, compute **SimHash** for content dedup, persist bodies to S3, and feed extracted links back to Dedup.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Mercator URL Frontier (Priority + Politeness)
A single FIFO queue cannot simultaneously enforce **priority** (crawl BBC News before an obscure blog) and **politeness** (never hit `example.com` twice in 500ms).
- **Front Queues (Priority):** `K` priority queues (`P0..P7`) scored by PageRank/freshness. A biased selector pulls more often from `P0`.
- **Back Queues (Politeness):** `B` FIFO queues, where each queue holds URLs for **one specific domain** (`hash(domain)`). A **min-heap** tracks `(next_allowed_fetch_ts, back_queue_id)`. A fetcher worker pops the top domain only when `now >= next_allowed_fetch_ts`, fetches 1 URL, measures response time `RTT`, and sets `next_allowed_fetch_ts = now + max(crawl_delay, 10 * RTT)`.

### 6.2 URL & Content Deduplication
- **URL Canonicalization:** Normalize `HTTP` -> `http`, lowercase host, strip `#fragments`, sort query params, remove tracking params (`utm_source`, `fbclid`).
- **Content Dedup (SimHash):** Exact `SHA-256` catches identical mirrors; **64-bit SimHash** (locality-sensitive hashing) detects near-duplicate pages (e.g., same article with different sidebar ads, Hamming distance `<= 3`) so we don't waste index/storage space.

### 6.3 Local DNS Caching
Synchronous OS `getaddrinfo()` blocks threads and easily saturates upstream ISP/cloud DNS resolvers (`1,200+ QPS` -> `12K+ QPS`).
- **Solution:** Run a dedicated **asynchronous DNS resolver** (e.g., `c-ares` / Unbound) per fetcher node with an in-memory cache (`100K+` domains).

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x (`386 avg / 1.16K peak QPS`):** `10–20` async fetcher nodes (`asyncio`/Go/Rust `epoll`, `500` concurrent sockets each), `1` sharded Bloom+RocksDB dedup service (`12 GB` RAM).
- **10x (`11.6K peak QPS`, `~10 Gbps`):** Consistent-hash **shard the URL Frontier and Bloom Filter by `domain`** across `16–32` crawler pods. Because each pod owns a disjoint set of domains, **politeness and URL dedup require zero cross-node coordination!**
- **100x (`115.7K peak QPS`, `~100 Gbps`):** `200+` sharded fetcher pods across multiple egress IPs/ASNs; dedicated **SimHash LSH cluster**; separate headless-browser GPU/CPU pool strictly for `P0` JS-rendered sites.
- **Multi-Region:** Partition domains geographically by GeoIP/TLD (`us-east` crawls North America, `eu-west` crawls Europe, `ap-south` crawls Asia) to minimize cross-ocean RTT and egress bandwidth costs.

---

## 8. Bottlenecks & Hot Spots

1. **Slow-Loris / Hung Servers:** A misbehaving server accepts a TCP connection and sends 1 byte every 10 seconds, tying up fetcher sockets. *Mitigation:* Strict **connect timeout (`3s`)**, **first-byte timeout (`5s`)**, **total transfer timeout (`15s`)**, and **max body size (`10 MB`)**.
2. **Mega-Domains (`en.wikipedia.org`, `reddit.com`):** A single domain has `100M` URLs, filling one Back Queue while `crawl_delay` caps it at `1 req/sec`. *Mitigation:* Cap max queued URLs per domain (e.g., `100K` in Back Queue; spill excess to cold disk) so one domain doesn't OOM a shard.
3. **DNS Resolution Tail Latency:** Uncached NXDOMAINs stall fetchers. *Mitigation:* Negative DNS caching (`60s` TTL) + non-blocking DNS lookups before entering the Back Queue.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

| Scenario | Impact at 10x / 100x | Mitigation & Graceful Degradation |
| :--- | :--- | :--- |
| **Spider Traps (Infinite Calendar / Dynamic URLs)** | Crawler generates infinite `/calendar/2099/12/31/...` links, exploding Frontier 100x | **Max URL length (`2048 B`)**, **max path depth (`<= 15`)**, **repeating path-segment detector** (`/a/b/a/b`), and **per-domain crawl budget** |
| **Link Explosion (Sitemap / Directory Dump)** | `1` page yields `50,000` outbound links -> `100x` Dedup spike | Batch Bloom-filter lookups; cap extracted links per page (`<= 500`); drop `P6–P7` low-priority links when Frontier exceeds `80%` disk |
| **Mass 429 / 503 Rate-Limit Backlash** | Target CDN (Cloudflare/Akamai) blocks crawler IP | **Adaptive politeness:** on `429`/`503`, exponentially back off `next_allowed_fetch_ts` for that **entire IP/ASN** (not just domain); respect `Retry-After` |
| **Crawler Outbound Bandwidth Saturation** | Egress/ingress NIC hits `100%` | Global token-bucket bandwidth cap per pod; shed low-priority recrawls first |

---

## 10. Failure Scenarios Table

| Failure Mode | Detection | Blast Radius | Automated Recovery |
| :--- | :--- | :--- | :--- |
| **Fetcher Pod Crash** | K8s liveness probe | `1/N` domain shard pauses | Consistent-hash ring rebalances or StatefulSet restarts from persistent RocksDB WAL |
| **Bloom Filter RAM Lost** | Pod restart | Risk of recrawling `10B` URLs | Snapshot Bloom Filter to S3 every `15 min` + replay RocksDB WAL on startup |
| **Target Site Returns `5xx` Loop** | Consecutive errors > 10 | Wasted fetcher sockets | Circuit-break domain for `1 hour`; mark URLs as `retry_later` |
| **Parser OOM on Malformed HTML** | Worker memory limit | Single page crashes parser | Sandbox parser with strict memory/timeout limits; dead-letter toxic URLs |

---

## 11. Consistency & Correctness Choices

- **Approximate URL Dedup (`1%` Bloom FP):** A `1%` false positive means `1%` of unseen URLs might be skipped if we relied *only* on the Bloom filter—which is why we check **RocksDB on positives** (`0%` false negatives, `0%` false positives!).
- **Politeness Over Throughput:** Never sacrifice per-host politeness for QPS; if all domains in a shard are waiting on `crawl_delay`, the fetcher idles rather than violating politeness.

---

## 12. Security & Abuse Prevention

- **SSRF Protection (Critical!):** A crawled page can redirect (`302 Location: http://169.254.169.254/latest/meta-data/`) to internal cloud metadata or private RFC1918 IPs. *Mitigation:* Resolve DNS first, **reject private/loopback/link-local IP ranges** (`10.0.0.0/8`, `127.0.0.0/8`, `169.254.0.0/16`, `::1`), and re-validate on every HTTP redirect!
- **Zip Bombs / Gzip Decompression Bombs:** Enforce streaming decompression with a hard `10 MB` uncompressed byte cap.
- **Transparent Identification:** Set an honest `User-Agent` with contact URL so site admins can report issues.

---

## 13. Observability & SLOs

- **SLOs:** `>= 99%` `robots.txt` compliance, `0` SSRF/private-IP fetches, sustained `1B+` pages/month.
- **Key Metrics:** Pages/sec by status code (`200`, `301`, `403`, `429`, `5xx`), Frontier queue depth by priority, Bloom filter fill ratio, DNS cache hit rate (`> 90%`), average politeness wait time.

---

## 14. Cost & Efficiency

- **Domain-Sharded Stateful Pods:** Eliminates cross-node network chatter for `10B`-URL dedup and politeness locking.
- **Conditional `GET` (`If-Modified-Since` / `ETag`):** Cuts download bandwidth by `30–50%` on recrawls (`304 Not Modified` responses are `< 1 KB`).
- **Zstd Compression + Content-Hash Dedup:** Compresses `500 KB` raw HTML to `~100 KB` and stores identical pages once.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why We Chose This |
| :--- | :--- | :--- |
| **Domain-sharded Bloom + RocksDB** | Centralized Redis Set for `10B` URLs | `10B` URLs in Redis hashes would cost `~800 GB–1 TB` RAM; Bloom+RocksDB needs only `12 GB` RAM |
| **Mercator Front/Back Queues** | Single Priority Queue (Kafka/Redis) | Single queue violates per-host politeness or causes head-of-line blocking |
| **Async HTTP Fetchers (`epoll`)** | Headless Chromium for all pages | `100x` higher throughput per CPU core; reserve Chromium only for JS-heavy `P0` domains |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Two different domains (`siteA.com` and `siteB.com`) resolve to the exact same IP address (shared hosting). How do you avoid DDoS-ing that server?</summary>

Key the Back Queue **politeness heap by resolved IP address** (or `/24` subnet) rather than just hostname! Resolve DNS *before* routing into the Back Queue so `siteA.com` and `siteB.com` share the same IP-level rate limit.
</details>

<details>
<summary>2. Your `10B`-URL Bloom filter is filling up (`> 50%` bits set), driving false positives from `1%` to `15%`. How do you fix it without downtime?</summary>

Use **Scalable Bloom Filters** (chain a new, larger Bloom filter with tighter `p` whenever the current one hits capacity) or **Counting/Partitioned Bloom Filters** sharded by `hash(domain)` so individual shards can be rebuilt/resized independently from RocksDB.
</details>

<details>
<summary>3. How do you handle `robots.txt` when a domain has `10M` URLs and its `robots.txt` changes?</summary>

Cache `robots.txt` per domain with a `24h` TTL (or `Cache-Control` max-age). Fetcher workers check the cache before every fetch; if expired, fetch `/robots.txt` first (respecting `5xx` = temporary pause, `404` = allow all, `403/401` = disallow all per Google's crawler spec).
</details>

<details>
<summary>4. How do you detect and escape a "Spider Trap" that serves valid `200 OK` pages with infinite unique query params (`?session=uuid`)?</summary>

Track **per-domain unique URL count vs. unique SimHash content count**. If a domain yields `1,000` distinct URLs that all map to the same `5` SimHashes (or exceed max query-param combinations), auto-quarantine the domain's URL pattern and alert.
</details>

<details>
<summary>5. How do you prioritize *freshness* (crawling breaking news every 5 minutes) vs *discovery* (finding new pages)?</summary>

Separate **Discovery** and **Recrawl** pipelines. A Recrawl Scheduler tracks `change_rate` per URL (using an Exponentially Weighted Moving Average of whether `content_hash` changed on previous crawls) and injects high-churn URLs directly into `P0` Front Queues on a timer.
</details>

<details>
<summary>6. Why is `consistent hashing by domain` better than `consistent hashing by URL` for a crawler?</summary>

Hashing by `URL` scatters `example.com` URLs across 100 pods, requiring distributed locks for politeness and `robots.txt` caching. Hashing by `domain` co-locates all URLs, `robots.txt`, DNS, and politeness state for `example.com` on **one** pod—zero distributed locking!
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Put all URLs in a Redis queue, have workers pop URLs, `requests.get()`, parse `<a href>`, and check a SQL `urls` table for duplicates." (DDoS-es target sites, SQL `urls` table dies at `1B` rows, no SSRF or spider-trap protection.)
- **Strong Answer:** Uses **Mercator Front/Back queues** for priority + IP-level politeness, **domain-sharded Bloom Filter (`12 GB` RAM) + RocksDB** for `10B`-URL dedup, **local async DNS + `robots.txt` caches**, **SimHash** for near-duplicate detection, **SSRF private-IP blocking**, and **spider-trap / adaptive `429` backoff** for 10x–100x spikes.

---

## 18. Further Reading

- [Mercator: A Scalable, Extensible Web Crawler (Heydon & Najork, 1999)](https://courses.cs.washington.edu/courses/cse454/15wi/papers/mercator.pdf)
- [Search Autocomplete & Typeahead](./08-search-autocomplete-and-typeahead.md)
- [Distributed Cache Service](./28-distributed-cache-service.md)

---

**Navigation:** [Prev: 06 Chat & Presence System](./06-chat-and-presence-system.md) | [Module Index](./README.md) | [Next: 08 Search Autocomplete & Typeahead](./08-search-autocomplete-and-typeahead.md)
