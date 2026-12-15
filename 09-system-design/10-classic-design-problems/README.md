# Module 10: Classic System Design Problems

> Thirty end-to-end classic system design problems with worked capacity math, Mermaid architectures (`<= 15` nodes), deep dives, **10x / 100x unexpected-traffic** strategies, failure tables, and **5–10 interview curveballs** per problem.

---

## How to Use This Module

1. **Practice under time pressure:** Spend 5 minutes clarifying requirements and estimating capacity before looking at the architecture.
2. **Focus on the hardest 20%:** Every problem highlights the dominant bottleneck (hot keys, fan-out amplification, write contention, tail latency, or consistency).
3. **Stress-test with 10x / 100x spikes:** Always ask what breaks first during a flash crowd, retry storm, or celebrity event—and what you degrade gracefully.

---

## Classic Design Problems Index (`00`–`29`)

### Part 1: Core Infrastructure & Social/Messaging (`00`–`07`)

| # | Problem | Primary Architectural Challenge | Status |
| :-: | :--- | :--- | :-: |
| `00` | [URL Shortener & Link Analytics](./00-url-shortener-and-link-analytics.md) | Base62 vs KGS collision-free IDs, 100:1 read-heavy caching, async click analytics | Complete |
| `01` | [Distributed Rate Limiter](./01-rate-limiter-distributed.md) | Token bucket vs sliding window, Redis Lua atomicity, fail-open vs fail-closed | Complete |
| `02` | [Unique ID Generator (Snowflake & UUIDv7)](./02-unique-id-generator-snowflake-uuidv7.md) | Time-ordered k-sortable IDs, clock skew handling, DB B-tree page-split avoidance | Complete |
| `03` | [Distributed Key-Value Store](./03-key-value-store-distributed.md) | Consistent hashing, quorum (`N/W/R`), hinted handoff, read repair, Merkle anti-entropy | Complete |
| `04` | [Multi-Channel Notification System](./04-notification-system-multi-channel.md) | Priority queues, vendor rate-limit isolation, idempotent dedup, flash-sale bursts | Complete |
| `05` | [News Feed & Timeline](./05-news-feed-and-timeline.md) | Hybrid fan-out (push for normal, pull for celebrities), ranking, hot-key cache | Complete |
| `06` | [Chat & Presence System](./06-chat-and-presence-system.md) | Stateful WebSocket gateways, per-conversation ordering, presence heartbeat storms | Complete |
| `07` | [Web Crawler & Politeness](./07-web-crawler-and-politeness.md) | Per-domain politeness queues, Bloom/disk URL dedup, DNS cache, spider traps | Complete |

### Part 2: Search, Observability & Media (`08`–`14`)

| # | Problem | Primary Architectural Challenge |
| :-: | :--- | :--- |
| `08` | [Search Autocomplete & Typeahead](./08-search-autocomplete-and-typeahead.md) | Trie / prefix FST in RAM, Top-K aggregation, 100ms p99, typo tolerance |
| `09` | [Distributed Job Scheduler & Cron](./09-distributed-job-scheduler-and-cron.md) | Two-tier timing wheel, lease-based fencing tokens, thundering herd on `:00` |
| `10` | [Metrics Monitoring & Alerting (TSDB)](./10-metrics-monitoring-and-alerting-tsdb.md) | High-cardinality labels, Gorilla/XOR compression, downsampling, alert storm dedup |
| `11` | [Distributed Log Aggregation System](./11-distributed-log-aggregation-system.md) | High-throughput Kafka ingest, inverted index vs columnar Parquet, cold S3 tiering |
| `12` | [File Storage, Sync & Deduplication](./12-file-storage-sync-and-deduplication.md) | Content-defined chunking, delta sync, metadata vs block store, conflict resolution |
| `13` | [Video Streaming & Transcoding Platform](./13-video-streaming-and-transcoding-platform.md) | GOP-parallel transcoding DAG, ABR HLS/DASH, CDN origin shield |
| `14` | [Live Streaming & Low-Latency Chat](./14-live-streaming-and-low-latency-chat.md) | RTMP/SRT ingest, LL-HLS vs WebRTC, live chat sharding & slow-mode shedding |

### Part 3: Transactional, Geo & Commerce (`15`–`22`)

| # | Problem | Primary Architectural Challenge |
| :-: | :--- | :--- |
| `15` | [Ride-Hailing Dispatch & ETA](./15-ride-hailing-dispatch-and-eta.md) | H3/S2 spatial indexing, high-frequency GPS writes, bipartite driver-rider matching |
| `16` | [Food Delivery & Courier Matching](./16-food-delivery-and-courier-matching.md) | Multi-party state machine, batched route optimization, prep-time ETA |
| `17` | [Hotel & Flight Booking Inventory](./17-hotel-and-flight-booking-inventory.md) | Pessimistic vs optimistic locking, overbooking, GDS/cache staleness |
| `18` | [Ticket Booking Flash Sale & Waiting Room](./18-ticket-booking-flash-sale-waiting-room.md) | Virtual waiting room, seat-hold TTLs, inventory sharding, bot mitigation |
| `19` | [E-Commerce Cart, Checkout & Inventory](./19-ecommerce-cart-checkout-and-inventory.md) | Distributed Saga, idempotent checkout, soft-reserve vs hard-deduct |
| `20` | [Payment Gateway & Double-Entry Ledger](./20-payment-gateway-and-double-entry-ledger.md) | Immutable double-entry ledger, idempotency keys, PSP failover, reconciliation |
| `21` | [Collaborative Document Editor](./21-collaborative-document-editor.md) | CRDTs vs OT, causal ordering, cursor presence, snapshot compaction |
| `22` | [Leaderboard & Real-Time Gaming Rank](./22-leaderboard-and-real-time-gaming-rank.md) | Redis Sorted Sets, sharded bucketed rank estimation, anti-cheat validation |

### Part 4: Streaming Analytics, Platform & AI (`23`–`29`)

| # | Problem | Primary Architectural Challenge |
| :-: | :--- | :--- |
| `23` | [Top-K Heavy Hitters & Trending Topics](./23-top-k-heavy-hitters-trending-topics.md) | Count-Min Sketch + Min-Heap, sliding-window decay, bot-spike filtering |
| `24` | [Proximity Service & Geofencing](./24-proximity-service-and-geofencing.md) | Geohash/Quadtree/R-tree, read-heavy POI cache, boundary-crossing hysteresis |
| `25` | [Ad Click Aggregation & Fraud Detection](./25-ad-click-aggregation-and-fraud-detection.md) | Tumbling/sliding Flink windows, late events/watermarks, exactly-once billing |
| `26` | [Feature Flag & Experimentation Platform](./26-feature-flag-and-experimentation-platform.md) | Local SDK deterministic hashing, streaming SSE/CDN rules, SRM detection |
| `27` | [Webhook Delivery & Retry System](./27-webhook-delivery-and-retry-system.md) | Per-tenant isolation, exponential backoff + jitter, circuit-breaking dead endpoints |
| `28` | [Distributed Cache Service](./28-distributed-cache-service.md) | Consistent hashing, slab/eviction policies, singleflight & hot-key replication |
| `29` | [Multi-Tenant RAG & LLM Gateway](./29-multi-tenant-rag-and-llm-gateway.md) | Token-bucket TPM/RPM limiting, semantic cache, vector tenant isolation, TTFT |

---

**Navigation:** [Prev: Module 09 — Case Studies](../09-case-studies-famous-applications/README.md) | [Track Home](../README.md) | [First Problem: 00 URL Shortener](./00-url-shortener-and-link-analytics.md)
