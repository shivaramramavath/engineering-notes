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
| `12` | [Netflix: Streaming & Open Connect](./12-netflix-streaming-and-open-connect.md) | Open Connect CDN, Chaos Monkey, prioritized load shedding | Complete |
| `13` | [Instagram & Facebook Feed](./13-instagram-and-facebook-feed.md) | Photo/video feed fanout, TAO-style social graph, Stories | Complete |
| `14` | [X (Twitter): Timeline & Celebrity Fanout](./14-twitter-x-timeline-and-celebrity-fanout.md) | Celebrity fanout-on-read vs fanout-on-write, timelines, trends | Complete |
| `15` | [WhatsApp & Telegram Messaging](./15-whatsapp-and-telegram-messaging.md) | E2E encrypted messaging, presence, Erlang/BEAM connection scale | Complete |
| `16` | [Uber & Ola: Dispatch & Geospatial](./16-uber-and-ola-dispatch-and-geospatial.md) | Geospatial H3/S2 indexing, matching, surge pricing | Complete |
| `17` | [Airbnb & Booking: Inventory Search](./17-airbnb-and-booking-inventory-search.md) | Search availability, distributed locking for double-booking prevention | Complete |
| `18` | [Amazon & Prime Day Flash Traffic](./18-amazon-and-prime-day-flash-traffic.md) | Cart, inventory reservation, flash-sale checkout, Dynamo | Complete |
| `19` | [Google Search: Crawling, Indexing & Ranking](./19-google-search-crawling-indexing-ranking.md) | Web crawling, inverted index sharding, query serving | Complete |
| `20` | [Google Docs & Notion Collaboration](./20-google-docs-and-notion-collaboration.md) | OT vs CRDT collaborative editing, real-time presence, conflict merge | Complete |
| `21` | [Dropbox & Google Drive Sync](./21-dropbox-and-google-drive-sync.md) | Block-level sync, deduplication, metadata vs chunk storage | Complete |
| `22` | [Spotify: Audio Streaming & Playlists](./22-spotify-audio-streaming-and-playlists.md) | Audio streaming, CDN caching, personalized playlists | Complete |
| `23` | [Zoom & Google Meet: WebRTC SFU](./23-zoom-and-google-meet-webrtc-sfu.md) | WebRTC SFU, simulcast, congestion control, global media relays | Complete |
| `24` | [Slack & Discord: Real-Time Channels](./24-slack-and-discord-real-time-channels.md) | Real-time workspace/guild WebSockets, message history partitioning | Complete |
| `25` | [Stripe & Payment Ledgers](./25-stripe-and-payment-ledgers.md) | Idempotent payments, double-entry ledger, webhook delivery | Complete |
| `26` | [Ticketmaster, BookMyShow & IRCTC Waiting Rooms](./26-ticketmaster-bookmyshow-irctc-waiting-rooms.md) | Extreme flash-crowd virtual waiting rooms, seat-hold TTLs | Complete |
| `27` | [Hotstar: Live Cricket for Millions Concurrent](./27-hotstar-live-cricket-millions-concurrent.md) | Live sports concurrency spikes, CDN failover, pre-scaling | Complete |
| `28` | [Flipkart Big Billion Days Flash Sale](./28-flipkart-big-billion-days-flash-sale.md) | Flash-sale inventory locking, queue-based checkout, graceful degradation | Complete |
| `29` | [TikTok: Short Video Feed & Ranking](./29-tiktok-short-video-feed-and-ranking.md) | Short-video preloading, real-time recommendation feedback loop | Complete |
| `30` | [Twitch: Live Ingest, Chat & Drops](./30-twitch-live-ingest-chat-and-drops.md) | Live video ingest + massive chat fanout, emote/badge caching | Complete |
| `31` | [Google Maps: Routing & Live Traffic](./31-google-maps-routing-and-live-traffic.md) | Tile rendering, contraction hierarchies routing, live traffic | Complete |
| `32` | [Gmail & Large-Scale Email](./32-gmail-and-large-scale-email.md) | SMTP/IMAP ingestion, spam filtering, thread search & attachments | Complete |
| `33` | [Reddit: Trees, Votes & Caching](./33-reddit-trees-votes-and-caching.md) | Nested comment trees, vote aggregation, hot ranking | Complete |
| `34` | [LinkedIn: Feed, Graph & Kafka](./34-linkedin-feed-graph-and-kafka.md) | Economic graph, feed ranking, Kafka event backbone | Complete |
| `35` | [Pinterest: Visual Discovery & Sharding](./35-pinterest-visual-discovery-and-sharding.md) | MySQL sharding, visual embeddings, pinboard caching | Complete |
| `36` | [Tinder: Swipe Matching & Geo Shards](./36-tinder-swipe-matching-and-geo-shards.md) | Swipe feed precomputation, mutual-match atomic state, geo shards | Complete |
| `37` | [DoorDash, Swiggy & Zomato: Delivery Logistics](./37-doordash-swiggy-zomato-delivery-logistics.md) | Multi-sided dispatch, ETA prediction, meal-prep synchronization | Complete |
| `38` | [ChatGPT: LLM Serving & RAG at Scale](./38-chatgpt-llm-serving-and-rag-at-scale.md) | KV-cache memory, continuous batching, prefill/decode disaggregation | Complete |
| `39` | [Cloudflare: Anycast Edge & DDoS Mitigation](./39-cloudflare-anycast-edge-and-ddos-mitigation.md) | Anycast DNS/BGP, edge workers, DDoS scrubbing at Tbps scale | Complete |

---

**Navigation:** [Track Home](../README.md) | [Next: 00 YouTube Requirements & Estimation](./00-youtube-requirements-and-estimation.md)
