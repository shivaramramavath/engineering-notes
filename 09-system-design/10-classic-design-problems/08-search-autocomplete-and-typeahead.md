# Search Autocomplete & Typeahead (Classic System Design Problem)

> Sub-50 ms prefix-to-top-K suggestion engine where read QPS dwarfs write QPS by orders of magnitude, requiring precomputed Trie caches at the edge and asynchronous offline/nearline aggregation to survive viral query spikes.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Intermediate |
| **Prerequisites** | [Caching & CDNs](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Redis & Memcached](../../03-backend/nodejs/README.md) |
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
- **Prefix matching:** Given a partial query string (e.g., `"sys"`), return the top $K = 10$ most relevant completions ordered by popularity/freshness.
- **Multi-language & Unicode:** Support UTF-8, case-folding, and basic whitespace normalization.
- **Trending / freshness:** Newly emerging queries (e.g., breaking news or live sports) should surface within minutes, not days.
- **Content filtering:** Suppress offensive, PII-leaking, or legally blocked suggestions.

### Non-Functional Requirements
- **Ultra-low latency:** p99 < 50 ms end-to-end (ideally < 20 ms server-side so typing feels instantaneous).
- **High availability:** 99.99% availability; if autocomplete degrades, core search must still work.
- **Eventual consistency:** Suggestions do not need read-after-write consistency; 5–15 minute lag for global popularity updates is acceptable.

### Clarifying Questions to Ask
1. *Are suggestions personalized per user, or global/regional?* (Assume global + coarse locale/country; personalization adds a separate lightweight re-ranking layer.)
2. *Do we match only prefixes, or infix/fuzzy typos?* (Prefix-first; fuzzy matching for 1–2 edit distance on short prefixes can be handled via normalized keys or fallback.)
3. *How many characters trigger typeahead?* (Typically starts at 1–2 characters; 1-character prefixes are heavily cached at CDN/edge.)

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (illustrative):**
- **DAU:** 100,000,000 (100M) users
- **Searches per user per day:** 5 searches
- **Keystrokes (autocomplete requests) per search:** 6 characters (before user hits Enter or clicks a suggestion)
- **Peak factor:** 3x average QPS; unexpected viral/spike factor: 10x and 100x
- **Unique normalized prefixes:** 50,000,000 (50M) stored in active Trie/KV
- **Average response payload:** 10 suggestions $\times$ ~50 B = 500 B

**Worked Calculations:**
- **Average QPS:**
  $$\frac{100{,}000{,}000 \times 5 \times 6}{86{,}400\text{ s}} = \frac{3{,}000{,}000{,}000}{86{,}400} \approx 34{,}722\text{ QPS}$$
- **Peak QPS (3x):**
  $$34{,}722 \times 3 \approx 104{,}167\text{ QPS}$$
- **10x / 100x Spike QPS:**
  - **10x:** ~1,041,667 QPS
  - **100x:** ~10,416,667 QPS
- **Peak Egress Bandwidth:**
  $$104{,}167 \times 500\text{ B} \times 8\text{ bits} \approx 0.42\text{ Gbps}$$
- **In-Memory Trie / Prefix-Table Footprint:**
  - Storing top-10 precomputed suggestions per prefix (500 B/prefix) for 50M prefixes:
    $$50{,}000{,}000 \times 500\text{ B} \div 1024^3 \approx 23.28\text{ GB}$$
  - Fits comfortably in RAM on a single high-memory node or sharded across 3–4 modest Redis/in-memory nodes with replicas.

---

## 3. API Design

```http
GET /v1/autocomplete?q=syst&locale=en-US&limit=10
```

**Response (`200 OK`, `Cache-Control: public, max-age=60, stale-while-revalidate=300`):**
```json
{
  "query": "syst",
  "suggestions": [
    { "text": "system design interview", "score": 98420 },
    { "text": "system of a down", "score": 71200 }
  ],
  "source": "edge-cache"
}
```

- **Client-side optimizations:** Debounce keystrokes (100–150 ms), cancel in-flight `AbortController` requests when a newer keystroke arrives, and cache the user's own recent prefix results in browser memory for the current session.

---

## 4. Data Model & Storage Choices

1. **Serving Store (Read Path): In-Memory Trie / Prefix Hash Table**
   - Each Trie node stores a precomputed `top_k` list of `(term, weight)` pairs.
   - Lookup complexity is $O(L)$ where $L$ is prefix length (capped at e.g. 50 chars), **not** $O(\text{subtree size})$.
   - Alternatively, for prefixes up to length $N$ (or all observed prefixes), a sharded key-value store (Redis 8 / local process memory) maps `prefix -> top_10_json` in $O(1)$.
2. **Write/Log Path: Append-Only Event Stream (Apache Kafka 4.0 KRaft)**
   - Completed searches (`query`, `locale`, `timestamp`, `user_region`) are published asynchronously to Kafka.
3. **Aggregation Store: Time-Windowed Rollups (Flink + ClickHouse / Object Storage)**
   - Aggregates raw query counts over sliding windows (e.g., 5-min, 1-hour, 7-day) with exponential decay so recent surges outrank stale historical queries.
4. **Trie Snapshot Store (S3 / Object Storage):**
   - Compiled, compact immutable Trie snapshots (e.g., FST / Finite State Transducer or serialized prefix maps) are published periodically and hot-swapped into serving nodes via double-buffering.

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    C["Client (Debounce + Abort)"] -->|"GET /autocomplete?q=..."| CDN["Edge CDN (1-3 char cache)"]
    CDN -->|"Cache Miss"| LB["Anycast / L7 LB"]
    LB -->|"Consistent Hash(prefix)"| S["Autocomplete Serving Tier (In-Memory Trie)"]
    C -->|"Completed Search"| K["Kafka 4.0 (Search Logs)"]
    K --> SP["Stream Aggregator (5m / 1h Decay)"]
    K --> BA["Batch Aggregator (7d Baseline)"]
    SP --> TB["Trie Builder & Blocklist Filter"]
    BA --> TB
    TB -->|"Atomic Snapshot Swap"| S
```

*Legend: Read path (top) serves precomputed top-K lists in < 20 ms from CDN or in-memory Trie replicas. Write/aggregation path (bottom) streams completed queries through Kafka to rebuild and atomically swap Trie snapshots.*

### Read Flow
1. Client debounces typing (100 ms) and checks local session cache.
2. Request hits **Edge CDN**. Short prefixes (`"a"`, `"ab"`, `"sys"`) have extremely high cache hit rates (80–95%+) and are served directly from CDN POPs.
3. On CDN miss, L7 LB routes to the **Autocomplete Serving Tier** (replicated in-memory Trie or Redis 8). If sharded by first 1–2 characters, consistent hashing routes `"sy..."` to the `"sy"` shard.
4. Serving node traverses Trie to prefix node and returns precomputed top-10 list in < 5 ms.

### Write / Update Flow
1. Only **submitted** searches (not every intermediate keystroke) are logged to Kafka.
2. Stream processor (Flink) computes 5-minute trending counts; batch job computes 7-day decayed baseline.
3. Trie Builder merges baseline + trending scores, applies blocklist/safety filters, serializes a new Trie snapshot, and pushes it to serving nodes.
4. Serving nodes load the new snapshot in the background and perform an **atomic pointer swap** (zero read downtime).

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Precomputed Top-K Trie vs. Dynamic Traversal
- Traversing all descendants of a 1-character prefix like `"a"` at query time would touch millions of nodes.
- **Solution:** Store the top-10 suggestions **at every Trie node** during the offline/nearline build. Memory increases slightly (~23 GB for 50M prefixes), but query latency becomes strictly $O(L)$ with zero sorting at read time.
- **Compression:** Use a **Radix Tree (Patricia Trie)** or **Finite State Transducer (FST)** to collapse single-child chains (e.g., `"systemat"` with no branches becomes one edge), cutting pointer overhead by 5–10x.

### 6.2 Exponential Decay for Trending Queries
- If `"iphone"` has 100M historical queries, a breaking event like `"earthquake japan"` needs to surface quickly.
- **Formula:** Assign weight $w(t) = \sum c_i \cdot e^{-\lambda (t_{\text{now}} - t_i)}$ across buckets (e.g., last 15 min weighted 10x higher than 7-day average, or a Z-score / spike-ratio booster).
- Keep a **Fast-Path Trending Overlay**: a small in-memory table (~10,000 hot trending prefixes updated every 60 seconds) merged at read time with the slower 15-minute full Trie snapshot.

### 6.3 Sharding Strategy (Avoiding Skew)
- Sharding by the first character (`a`–`z`) creates severe skew: `'s'` and `'c'` receive far more traffic than `'x'` or `'z'`.
- **Solution:** Since the entire dataset (~23 GB) fits in RAM on a single modern server (64–128 GB RAM), **replicate the full Trie** across stateless-feeling serving pods!
- If the dataset grows beyond single-node RAM (e.g., 500 GB multi-language/personalized), shard by **prefix hash** (`hash(prefix[0:3])`) or use **range-based partitioning** weighted by historical QPS (e.g., `"sa"–"sh"`, `"si"–"sz"`, `"x"–"z"`).

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Peak QPS | Architecture Changes |
| :--- | :--- | :--- |
| **1x** | ~104k QPS | 10–15 serving pods with full in-memory Trie replicas + CDN caching 1–2 char prefixes. Hourly snapshot rebuilds. |
| **10x** | ~1.04M QPS | Push 1–3 char prefixes to **Edge CDN / Workers** with `stale-while-revalidate`. Split read tier by `locale`. Add fast-path 60s trending overlay. |
| **100x** | ~10.4M QPS | **95%+ served at CDN edge**; origin serving tier only sees long-tail prefixes (4+ chars). Client-side adaptive debounce increases from 100 ms to 250 ms under load headers. |
| **Multi-Region** | Global | Active-active serving in every region; regional Kafka clusters aggregate local `locale` trends; global Trie snapshots replicated via cross-region S3 replication. |

---

## 8. Bottlenecks & Hot Spots

1. **1-Character & 2-Character Prefixes (`"a"`, `"t"`, `"yo"`):** Receive 30–50% of all typeahead traffic. Mitigated by CDN edge caching and local L1 process cache.
2. **Trie Rebuild Memory Spike:** Loading a second 23 GB Trie in RAM during atomic swap doubles memory usage temporarily (46 GB). Provision pods with > 2.5x Trie size in RAM, or use `mmap`-backed immutable FST files so the OS page cache manages swap cleanly.
3. **Log Ingestion Storms:** Never log every keystroke to Kafka; log only completed searches (or sample keystrokes at 1% for UX metrics).

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **Viral Event / Flash Crowd (e.g., celebrity news, World Cup):** Millions of users type the same 3–5 prefixes simultaneously.
  - **Defense:** Edge CDN + **Singleflight (request coalescing)** at the serving tier ensures 100,000 concurrent misses for `"world cup"` collapse into 1 Trie lookup.
- **Retry Storms:** Mobile clients retrying timed-out typeahead requests multiply QPS by 3–5x.
  - **Defense:** **Never retry autocomplete requests.** Autocomplete is ephemeral—by the time a retry completes, the user has already typed the next character. Set strict 80 ms client timeout with zero retries.
- **Graceful Degradation Ladder (10x / 100x overload):**
  1. **Level 1:** Serve stale CDN cache (`stale-if-error=3600`).
  2. **Level 2:** Instruct clients (via response header `X-Debounce-Ms: 300`) to increase debounce and disable 1–2 char lookups.
  3. **Level 3:** Shed load at L7 LB for prefixes > 6 chars (long tail) and return `204 No Content`—search box still works seamlessly without dropdown suggestions.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Serving pod OOM during Trie swap** | Pod restarts; brief capacity dip | Memory > 85% alert; healthcheck fail | `mmap` immutable FST; rolling swap (max 10% pods at once). |
| **Bad Trie snapshot (empty/corrupt)** | Empty suggestions globally | Canary validation check (top-1000 query hit test) | Abort rollout if canary coverage < 99%; auto-rollback to previous S3 version. |
| **Kafka / Flink lag** | Trending queries delayed | Consumer lag > 5 min alert | Serving tier continues serving last valid snapshot + baseline; zero read impact. |
| **CDN POP outage** | Origin QPS spikes 5–10x | Origin QPS & 5xx spike | Singleflight coalescing + Level 2 degradation (increase client debounce). |

---

## 11. Consistency & Correctness Choices

- **Eventual Consistency:** Acceptable for popularity rankings. Users do not expect a query typed 1 second ago to immediately rank #1 globally.
- **Atomic Snapshot Visibility:** Within a single serving node, swapping the Trie root pointer ensures a request never sees a half-updated Trie.
- **Blocklist Consistency:** Legal/safety takedowns (e.g., CSAM, hate speech, PII) cannot wait for the next hourly Trie build. Maintain a **real-time Redis/in-memory bloom/exact-match filter** pushed within seconds to all serving nodes to strip blocked terms post-lookup.

---

## 12. Security & Abuse Prevention

- **Autocomplete Poisoning / SEO Spam:** Attackers run bots submitting `"brandname scam"` thousands of times to manipulate suggestions.
  - **Mitigation:** Deduplicate by `(user_id / IP_subnet / session)` in the aggregation pipeline; require minimum distinct user count (e.g., $\ge 50$ unique accounts/IPs) before a term enters the Trie; filter out URLs, emails, and SSN/phone patterns via regex.
- **Rate Limiting:** Per-IP token bucket at Edge/WAF to block scrapers harvesting the entire suggestion graph (`aa`, `ab`, `ac`...).

---

## 13. Observability & SLOs

- **SLOs:** Availability $\ge 99.99\%$; Latency p50 < 10 ms, p99 < 40 ms.
- **Key Metrics:**
  - **Zero-Result Rate:** % of 2–5 char prefixes returning 0 suggestions (detects bad Trie builds).
  - **Suggestion Click-Through Rate (CTR) & Keystroke Savings:** Measures ranking quality.
  - **CDN Hit Ratio:** Target > 85%; drop indicates cache key fragmentation (e.g., leaking user-specific headers into cache key).

---

## 14. Cost & Efficiency

- **Dominant Cost:** Egress bandwidth and CDN requests at 100k+ QPS, followed by RAM for serving replicas.
- **Optimizations:**
  - Compress Trie with FST/Radix structure (cuts RAM 5x).
  - Use Brotli/gzip on JSON responses or binary protobuf for native mobile apps (cuts payload 50–70%).
  - Cache 1–2 char prefixes at Edge CDN to avoid origin compute altogether.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why Chosen / Trade-Off |
| :--- | :--- | :--- |
| **In-Memory Precomputed Trie** | Elasticsearch `edge_ngram` | Trie gives < 5 ms predictable p99 without inverted-index segment merge stalls; ES is better only if complex boolean filters/fuzzy matching are required. |
| **Full Trie Replication** | Prefix-sharded cluster | At ~23 GB, replicating the full Trie eliminates cross-node scatter-gather and completely removes `'s'`/`'c'` shard hot-spotting. |
| **Periodic Snapshot Swap** | Live mutable Trie writes | Mutable concurrent Tries suffer lock contention and GC pauses; immutable snapshots give lock-free reads. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How would you support typo tolerance (e.g., "systm" -> "system") without blowing up latency?</summary>

- **Answer:** Do not run Levenshtein distance across 50M prefixes at runtime. Instead: (1) Include common misspellings in the query-log pipeline mapped to their corrected canonical query (when users type `"systm"` and click `"system"`). (2) For 1-edit-distance on short prefixes, only trigger a fallback SymSpell/BK-tree lookup if the exact Trie lookup returns `< 3` suggestions.
</details>

<details>
<summary>2. What if a user types a multi-word query like "new york pizza" and we want suggestions for the last word?</summary>

- **Answer:** If the full phrase `"new york piz"` is in the Trie, return phrase completions. If it misses (long-tail), split on the last space, look up `"piz"` or `"york piz"` as a suffix fallback, and prepend `"new york "`—or use a bigram/trigram language model for the trailing token.
</details>

<details>
<summary>3. How do you handle personalized autocomplete (e.g., user's own search history)?</summary>

- **Answer:** Keep the global Trie strictly non-personalized so CDN caching stays at 85%+. Store the user's last ~50–100 searches **on-device** (or in a tiny per-user Redis hash) and merge/boost them client-side (or at the API gateway) above the global CDN response.
</details>

<details>
<summary>4. How do you prevent a viral botnet from poisoning autocomplete in 5 minutes?</summary>

- **Answer:** Require **HyperLogLog (HLL) distinct-user cardinality** thresholds in the Flink aggregator (e.g., a query must come from $\ge 100$ distinct authenticated users or $/24$ IP prefixes within the window). Single-IP or low-cardinality bursts are dropped before reaching the Trie Builder.
</details>

<details>
<summary>5. Why not use Redis Sorted Sets (`ZRANGEBYLEX`) instead of a custom in-memory Trie?</summary>

- **Answer:** Redis `ZRANGEBYLEX` works well at 1x scale (~10k QPS), but each lookup requires a network hop (~0.5–1 ms) and Redis is single-threaded per shard, making `'s'`/`'a'` keys hot. An in-process immutable FST/Trie serves directly from local RAM in microseconds with zero network serialization overhead, and is trivial to scale horizontally.
</details>

<details>
<summary>6. How do you handle CJK (Chinese/Japanese/Korean) or RTL (Arabic) languages?</summary>

- **Answer:** Normalize input using Unicode NFKC, strip diacritics where appropriate, and index by **UTF-8 codepoints or syllable/phonetic input (e.g., Pinyin -> Hanzi)** so users typing Romanized Pinyin `"beij"` still match `"北京"`. Partition Tries by `locale` so CJK datasets don't bloat English serving nodes.
</details>

---

## 17. Strong vs Weak Interview Answer

| Aspect | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Data Structure** | "Store all queries in SQL `LIKE 'sys%'`." | Precomputed top-K Radix Trie / FST in memory ($O(L)$ lookup) + Edge CDN for 1–3 char prefixes. |
| **Write Path** | "Update Trie on every keystroke synchronously." | Log only *completed* searches to Kafka; aggregate with time-decay; atomically swap immutable snapshots. |
| **Traffic Spikes** | "Add retries and auto-scale pods." | **Zero retries** (client aborts), singleflight coalescing, adaptive debounce header, and graceful `204` load shedding. |

---

## 18. Further Reading
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Redis 8 Documentation](https://redis.io/)
- [Apache Kafka 4.0 (KRaft)](https://kafka.apache.org/)

---

**Navigation:** [Prev: Web Crawler & Politeness](./07-web-crawler-and-politeness.md) | [Module Index](./README.md) | [Next: Distributed Job Scheduler & Cron](./09-distributed-job-scheduler-and-cron.md)
