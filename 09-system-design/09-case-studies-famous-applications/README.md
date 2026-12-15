# Module 09: Real-World Case Studies — Famous Applications

> Deep-dive architectural studies of global-scale production systems, strictly separating **DOCUMENTED** public engineering facts, **INFERRED** deductions, and **OUR DESIGN** first-principles architectures, with explicit **10x / 100x unexpected-traffic** analysis.

---

## Source Discipline Legend

| Label | Meaning |
| :--- | :--- |
| **DOCUMENTED** | Directly verified from public engineering blogs, peer-reviewed papers, official documentation, or conference talks (with year and URL). |
| **INFERRED** | Explicit engineering deduction connecting documented components where internal details are not public. |
| **OUR DESIGN** | First-principles reference architecture and illustrative capacity math designed to satisfy the stated scale and SLOs. |

---

## Flagship Deep Dive: YouTube (`00`–`11`)

| # | Note | Focus | Status |
| :-: | :--- | :--- | :-: |
| `00` | [YouTube: Requirements & Capacity Estimation](./00-youtube-requirements-and-estimation.md) | FR/NFRs, 500+ hrs/min upload math, storage, egress Tbps, QPS | Complete |
| `01` | [YouTube: Upload & Resumable Ingestion](./01-youtube-upload-and-resumable-ingestion.md) | Chunked HTTP 308 protocol, object storage, perceptual/hash dedup | Complete |
| `02` | [YouTube: Distributed Transcoding Pipeline](./02-youtube-transcoding-pipeline.md) | GOP split-and-stitch, DAG scheduling, ABR ladder, VCU hardware, AV1/VP9/H.264 | Complete |
| `03` | [YouTube: Storage Tiering & Metadata](./03-youtube-storage-tiering-and-metadata.md) | Vitess/MySQL sharding, Bigtable, Spanner, Colossus hot/warm/cold tiering | Complete |
| `04` | [YouTube: Delivery with CDN & Adaptive Bitrate](./04-youtube-delivery-with-cdn-and-adaptive-bitrate.md) | DASH/HLS, Google Global Cache (GGC), origin shield, Zipfian cache fill | Complete |
| `05` | [YouTube: View Counts, Likes & Comments at Scale](./05-youtube-view-counts-likes-and-comments-at-scale.md) | Sharded counters, write buffering, approximate counting, fraud/audit pipeline | Complete |
| `06` | [YouTube: Search & Recommendations Architecture](./06-youtube-search-and-recommendations-architecture.md) | Two-tower retrieval, ranking, feature store, freshness vs scale | Complete |
| `07` | [YouTube: Live Streaming & Premieres](./07-youtube-live-streaming-and-premieres.md) | RTMP/SRT/WebRTC ingest, LL-HLS/DASH, live DVR, chat fanout | Complete |
| `08` | [YouTube: Handling Viral Videos & Unexpected Traffic](./08-youtube-handling-viral-videos-and-unexpected-traffic.md) | Flash crowds, thundering herds, graceful degradation, load shedding | Complete |
| `09` | [YouTube: Reliability & Global Routing](./09-youtube-reliability-and-global-routing.md) | Edge draining, Vitess failover, regional isolation, DiRT | Complete |
| `10` | [YouTube: Cost & Efficiency](./10-youtube-cost-and-efficiency.md) | VCU silicon ROI, AV1 vs compute, storage tiering, GGC transit savings | Complete |
| `11` | [YouTube: What We Can and Cannot Know](./11-youtube-what-we-can-and-cannot-know.md) | Public vs proprietary boundary, interview synthesis, curveballs | Complete |

---

## Famous Applications Index (`12`–`39`)

| # | Application | Primary Architectural Challenge | Status |
| :-: | :--- | :--- | :-: |
| `12` | Netflix | Open Connect CDN, Chaos Monkey, prioritized load shedding | Planned |
| `13` | Spotify | Audio streaming, personalized playlists, metadata & licensing | Planned |
| `14` | TikTok | Short-video preloading, real-time recommendation feedback loop | Planned |
| `15` | Instagram | Photo/video feed fanout, TAO-style social graph, Stories | Planned |
| `16` | X (Twitter) | Celebrity fanout-on-read vs fanout-on-write, timelines, trends | Planned |
| `17` | WhatsApp | E2E encrypted messaging, presence, Erlang/BEAM connection scale | Planned |
| `18` | Slack / Discord | Real-time workspace/guild WebSockets, message history partitioning | Planned |
| `19` | Uber | Geospatial H3/QuadTree indexing, matching, surge pricing | Planned |
| `20` | Google Maps | Tile rendering, contraction hierarchies routing, live traffic | Planned |
| `21` | Airbnb | Search availability, distributed locking for double-booking prevention | Planned |
| `22` | Amazon E-Commerce | Cart, inventory reservation, flash-sale checkout, Dynamo | Planned |
| `23` | Stripe | Idempotent payments, double-entry ledger, webhook delivery | Planned |
| `24` | Robinhood / Stock Exchange | Order matching engine, deterministic sequencing, market data | Planned |
| `25` | Dropbox / Google Drive | Block-level sync, deduplication, metadata vs chunk storage | Planned |
| `26` | GitHub | Git object storage, distributed CI runners, code search | Planned |
| `27` | Google Search | Web crawling, inverted index sharding, query serving | Planned |
| `28` | Elasticsearch / Datadog Logs | Log ingestion spikes, inverted/columnar indexing, retention tiers | Planned |
| `29` | Prometheus / Metrics Platform | Time-series compression (Gorilla), high-cardinality labels | Planned |
| `30` | Zoom / Google Meet | WebRTC SFU, simulcast, congestion control, global media relays | Planned |
| `31` | Twitch | Live video ingest + massive chat fanout, emote/badge caching | Planned |
| `32` | Reddit | Nested comment trees, vote aggregation, hot ranking | Planned |
| `33` | Tinder | Swipe feed precomputation, mutual-match atomic state | Planned |
| `34` | DoorDash / Instacart | Multi-sided dispatch, ETA prediction, inventory freshness | Planned |
| `35` | Ticketmaster | Extreme flash-crowd virtual waiting rooms, seat-hold TTLs | Planned |
| `36` | Cloudflare | Anycast DNS/BGP, edge workers, DDoS scrubbing at Tbps scale | Planned |
| `37` | Snowflake | Disaggregated cloud storage/compute, micro-partitions, query cache | Planned |
| `38` | ChatGPT / LLM Serving | KV-cache memory, continuous batching, prefill/decode disaggregation | Planned |
| `39` | Notion / Figma | CRDT / OT collaborative editing, real-time presence, conflict merge | Planned |

---

**Navigation:** [Track Home](../README.md) | [Next: 00 YouTube Requirements & Estimation](./00-youtube-requirements-and-estimation.md)
