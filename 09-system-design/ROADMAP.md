# System Design Learning Roadmap (`ROADMAP.md`)

> Five structured, role-oriented learning paths with estimated hours, weekly milestones, and direct links into the curriculum.

---

## Path Overview

| Path | Target Audience | Estimated Effort | Core Focus |
| :--- | :--- | :---: | :--- |
| **1. Backend Engineer** | Full-stack / mid-level backend devs | ~60–75 hrs (6–8 weeks) | APIs, databases, caching, async queues, core LLD & classic problems |
| **2. Distributed Systems & Data** | Data / platform / backend engineers | ~70–85 hrs (7–9 weeks) | Consensus, replication, storage internals, Kafka/Flink, sharding |
| **3. Reliability & Unexpected Traffic / SRE** | SREs, infra & production engineers | ~50–65 hrs (5–7 weeks) | 10x–100x spikes, load shedding, backpressure, failover, chaos & playbooks |
| **4. Interview Fast-Track** | Engineers with interviews in 2–4 weeks | ~35–45 hrs (3–4 weeks) | 45-min framework, estimation drills, top 12 problems, top 6 LLD, cheatsheets |
| **5. Staff / Principal Architect** | Senior+ engineers aiming for Staff/Principal | ~90–110 hrs (10–12 weeks) | Multi-region cells, FinOps, YouTube & flagship case studies, trade-off mastery |

---

## Path 1: Backend Engineer (~60–75 Hours / 6–8 Weeks)

**Goal:** Build production-grade backend systems from first principles—request lifecycle, relational/NoSQL selection, caching, async decoupling, and clean object-oriented design.

- **Week 1 — Foundations & Networking (~10 hrs)**
  - [Module 00: Foundations](./00-foundations/README.md) (`00`–`07`: three layers, FR/NFRs, back-of-the-envelope estimation, Little's Law, SLOs)
  - [Module 01: Networking & Edge](./01-networking-and-edge/README.md) (`00`, `02`, `05`, `06`, `09`, `10`: request lifecycle, HTTP/2–3, load balancers, API gateways, REST/gRPC, idempotency)
- **Week 2 — Data Storage & Modeling (~12 hrs)**
  - [Module 02: Data Storage](./02-data-storage/README.md) (`00`–`03`, `09`, `11`–`14`: RDBMS, Document, KV, Object storage, choosing a database, indexing, transactions)
  - Companion: [SQL Track](../01-languages/sql/README.md) & [Node.js Backend Track](../03-backend/nodejs/README.md)
- **Week 3 — Caching & Async Messaging (~10 hrs)**
  - [Module 03: Caching](./03-caching/README.md) (`00`–`10`: read/write patterns, TTL/jitter, invalidation, eviction, stampedes, penetration/avalanche, hot keys)
  - [Module 05: Messaging & Streaming](./05-messaging-and-streaming/README.md) (`00`–`03`, `06`: async decoupling, queues vs logs, pub/sub, DLQs)
- **Week 4 — Scalability & Spike Basics (~10 hrs)**
  - [Module 06: Scalability & Patterns](./06-scalability-and-patterns/README.md) (`00`–`04`, `08`: horizontal scaling, stateless services, read/write splitting, sharding, BFF)
  - [Module 07: Reliability & Unexpected Traffic](./07-reliability-and-unexpected-traffic/README.md) (`00`, `03`, `06`, `13`, `14`: spike anatomy, single-flight, rate limiting, circuit breakers, retries with jitter)
- **Week 5 — Classic Design Problems (~12 hrs)**
  - [URL Shortener](./10-classic-design-problems/00-url-shortener-and-link-analytics.md), [Rate Limiter](./10-classic-design-problems/01-rate-limiter-distributed.md), [Unique ID Generator](./10-classic-design-problems/02-unique-id-generator-snowflake-uuidv7.md), [Notification System](./10-classic-design-problems/04-notification-system-multi-channel.md), [Webhook Delivery](./10-classic-design-problems/27-webhook-delivery-and-retry-system.md), [E-Commerce Checkout](./10-classic-design-problems/19-ecommerce-cart-checkout-and-inventory.md)
- **Week 6–7 — Low-Level Design & Security (~12 hrs)**
  - [Module 12: Low-Level Design](./12-low-level-design/README.md) (`00`–`05`, `08`, `19`: SOLID review, Parking Lot, Rate Limiter, LRU/LFU Cache, Ticket Booking concurrency, Circuit Breaker)
  - [Module 08: Security & Operations](./08-security-and-operations/README.md) (`00`, `05`, `09`: AuthN/AuthZ, observability, deployments)
  - **Milestone:** Design and present a fault-tolerant URL shortener + webhook system including 10x spike mitigation and database indexing plan.

---

## Path 2: Distributed Systems & Data (~70–85 Hours / 7–9 Weeks)

**Goal:** Master distributed consensus, replication, storage engine internals, event streaming, and large-scale data architectures.

- **Week 1–2 — Distributed Systems Theory (~18 hrs)**
  - [Module 04: Distributed Systems Theory](./04-distributed-systems-theory/README.md) (all 17 notes: clocks/Lamport/HLC, CAP/PACELC, linearizability vs eventual consistency, Raft/Paxos, leases, 2PC, Sagas, Outbox/CDC, CRDTs, gossip, consistent hashing, Merkle trees, quorums)
- **Week 3–4 — Storage Internals & Polyglot Persistence (~16 hrs)**
  - [Module 02: Data Storage](./02-data-storage/README.md) (`02`–`08`, `12`–`15`: KV, Wide-Column, Graph, TSDB, Inverted Indexes, Vector DBs, OLAP/Columnar, LSM-trees & B-trees)
  - [Module 11: Technology Deep Dives](./11-technology-deep-dives/README.md) (`04` Postgres, `05` MySQL/Vitess, `10` ClickHouse, `11` S3/MinIO, `12` etcd/ZooKeeper, `18` Vector DBs)
- **Week 5–6 — Messaging, Streaming & Stateful Workflows (~16 hrs)**
  - [Module 05: Messaging & Streaming](./05-messaging-and-streaming/README.md) (all 14 notes: Kafka partitions/offsets, backpressure, ordering, stream windows/watermarks, Event Sourcing & CQRS, Debezium CDC, Temporal)
  - [Apache Flink Deep Dive](./11-technology-deep-dives/13-apache-flink.md) & [Temporal Deep Dive](./11-technology-deep-dives/14-temporal-workflow-engine.md)
- **Week 7–8 — Distributed Problems & Real-World Data Systems (~20 hrs)**
  - Problems: [Distributed KV Store](./10-classic-design-problems/03-key-value-store-distributed.md), [Distributed Job Scheduler](./10-classic-design-problems/09-distributed-job-scheduler-and-cron.md), [Metrics TSDB](./10-classic-design-problems/10-metrics-monitoring-and-alerting-tsdb.md), [Log Aggregation](./10-classic-design-problems/11-distributed-log-aggregation-system.md), [Payment Ledger](./10-classic-design-problems/20-payment-gateway-and-double-entry-ledger.md), [Collaborative Editor](./10-classic-design-problems/21-collaborative-document-editor.md)
  - Case Studies: [YouTube Storage & Metadata](./09-case-studies-famous-applications/03-youtube-storage-tiering-and-metadata.md), [Google Docs & Notion](./09-case-studies-famous-applications/20-google-docs-and-notion-collaboration.md), [Stripe Ledgers](./09-case-studies-famous-applications/25-stripe-and-payment-ledgers.md), [LinkedIn Kafka & Graph](./09-case-studies-famous-applications/34-linkedin-feed-graph-and-kafka.md)
  - **Milestone:** Design a multi-region distributed KV store and an exactly-once-effect CDC + ledger pipeline with quorum math.

---

## Path 3: Reliability & Unexpected Traffic / SRE (~50–65 Hours / 5–7 Weeks)

**Goal:** Engineer systems that absorb 10x–100x unexpected traffic spikes, prevent cascading failures, and recover rapidly under incident pressure.

- **Week 1 — Foundations & Edge Absorption (~10 hrs)**
  - [Module 00](./00-foundations/README.md) (`05`–`07`: Little's Law, Nines, SLOs/Error Budgets)
  - [Module 01](./01-networking-and-edge/README.md) (`01`–`06`: DNS/Geo, CDNs, Anycast, L4/L7 Load Balancers, Reverse Proxies)
  - [Cloudflare Anycast & DDoS Case Study](./09-case-studies-famous-applications/39-cloudflare-anycast-edge-and-ddos-mitigation.md)
- **Week 2–3 — Spike Defense Core (`07-reliability-and-unexpected-traffic/`, ~20 hrs)**
  - Part 1 (`00`–`07`): Spike anatomy, early detection, absorption layers, single-flight coalescing, LIFO/priority load shedding, rate limiting, virtual waiting rooms
  - Part 2 (`08`–`15`): End-to-end backpressure, queue load leveling, autoscaling & cold starts, capacity headroom, graceful degradation, circuit breakers/bulkheads, retry budgets + jitter, cascading failures & metastable states
- **Week 4 — Database Protection, Failover & Operations (~12 hrs)**
  - Part 3 (`16`–`23`): Protecting DBs under load, DDoS layers, multi-region failover, chaos engineering, postmortems, peak cost, readiness checklist, [Spike Playbooks](./07-reliability-and-unexpected-traffic/23-spike-playbooks.md)
  - [Module 08: Security & Operations](./08-security-and-operations/README.md) (`05`–`09`: observability, tracing, SLOs, alerting/runbooks, safe rollbacks)
- **Week 5–6 — High-Spike Case Studies & Problems (~15 hrs)**
  - Case Studies: [YouTube Viral Spikes](./09-case-studies-famous-applications/08-youtube-handling-viral-videos-and-unexpected-traffic.md), [Amazon Prime Day](./09-case-studies-famous-applications/18-amazon-and-prime-day-flash-traffic.md), [Ticketmaster/IRCTC Waiting Rooms](./09-case-studies-famous-applications/26-ticketmaster-bookmyshow-irctc-waiting-rooms.md), [Hotstar Live Cricket](./09-case-studies-famous-applications/27-hotstar-live-cricket-millions-concurrent.md), [Flipkart Big Billion Days](./09-case-studies-famous-applications/28-flipkart-big-billion-days-flash-sale.md)
  - Cheatsheet: [Unexpected Traffic & Incident Cheatsheet](./14-cheatsheets/07-unexpected-traffic-and-incident-cheatsheet.md)
  - **Milestone:** Author a pre-event readiness plan and runbook for a 50x flash-sale / live-event surge.

---

## Path 4: Interview Fast-Track (~35–45 Hours / 3–4 Weeks)

**Goal:** Maximize HLD and LLD interview readiness in minimal time with structured frameworks, estimation drills, and high-frequency problems.

- **Days 1–4 — Framework, Estimation & Cheatsheets (~8 hrs)**
  - [Module 13: Interview Preparation](./13-interview/README.md) (`00`–`06`, `09`: evaluation rubric, 45-min framework, requirements checklist, estimation drills, curveballs, spike questions, anti-patterns)
  - [Module 14: Cheatsheets](./14-cheatsheets/README.md) (`00`–`07`: latency numbers, formulas, DB decision tree, caching, consistency, messaging, resilience, spikes)
- **Days 5–12 — Core Building Blocks & Top 12 Design Problems (~16 hrs)**
  - Refresh gaps in [Module 03 (Caching)](./03-caching/README.md), [Module 04 (CAP/Consensus)](./04-distributed-systems-theory/02-cap-and-pacelc-theorems.md), and [Module 07 (Load Shedding & Retries)](./07-reliability-and-unexpected-traffic/04-load-shedding-and-admission-control.md).
  - Practice 12 high-frequency problems in [`10-classic-design-problems/`](./10-classic-design-problems/README.md):
    1. [URL Shortener](./10-classic-design-problems/00-url-shortener-and-link-analytics.md)
    2. [Distributed Rate Limiter](./10-classic-design-problems/01-rate-limiter-distributed.md)
    3. [Unique ID Generator](./10-classic-design-problems/02-unique-id-generator-snowflake-uuidv7.md)
    4. [Distributed KV Store](./10-classic-design-problems/03-key-value-store-distributed.md)
    5. [Notification System](./10-classic-design-problems/04-notification-system-multi-channel.md)
    6. [News Feed](./10-classic-design-problems/05-news-feed-and-timeline.md)
    7. [Chat & Presence](./10-classic-design-problems/06-chat-and-presence-system.md)
    8. [Search Autocomplete](./10-classic-design-problems/08-search-autocomplete-and-typeahead.md)
    9. [Video Streaming](./10-classic-design-problems/13-video-streaming-and-transcoding-platform.md)
    10. [Ride-Hailing Dispatch](./10-classic-design-problems/15-ride-hailing-dispatch-and-eta.md)
    11. [Ticket Booking Waiting Room](./10-classic-design-problems/18-ticket-booking-flash-sale-waiting-room.md)
    12. [Payment Gateway & Ledger](./10-classic-design-problems/20-payment-gateway-and-double-entry-ledger.md)
- **Days 13–18 — Mock Walkthroughs & Top 6 LLD (~12 hrs)**
  - Study [Mock Walkthrough 1 (URL Shortener + Spike)](./13-interview/07-mock-interview-walkthrough-1-url-shortener-and-spike.md) & [Mock Walkthrough 2 (Live Video & Chat)](./13-interview/08-mock-interview-walkthrough-2-live-video-and-chat.md)
  - Practice 6 LLD problems in [`12-low-level-design/`](./12-low-level-design/README.md): [Parking Lot](./12-low-level-design/01-parking-lot-system.md), [Elevator](./12-low-level-design/02-elevator-control-system.md), [Rate Limiter](./12-low-level-design/04-rate-limiter-in-process.md), [LRU/LFU Cache](./12-low-level-design/05-lru-and-lfu-cache-implementation.md), [Movie Ticket Booking](./12-low-level-design/08-movie-ticket-booking-concurrency.md), [Circuit Breaker](./12-low-level-design/19-circuit-breaker-and-retry-policy-lld.md).
  - **Milestone:** Complete two timed 45-minute mock designs aloud, including capacity math and 10x spike follow-up curveballs.

---

## Path 5: Staff / Principal Architect (~90–110 Hours / 10–12 Weeks)

**Goal:** Synthesize multi-region resilience, blast-radius isolation, cost/FinOps engineering, AI serving, and organization-scale architectural trade-offs.

- **Phase 1 — Architectural Isolation, Multi-Region & FinOps (~22 hrs)**
  - [Module 06: Scalability & Patterns](./06-scalability-and-patterns/README.md) (`06`–`17`: strangler fig, multi-tenancy & noisy neighbors, cell-based architecture & shuffle sharding, active-active vs active-passive, data residency, edge compute, zero-downtime migrations, FinOps)
  - [Senior vs Staff Trade-off Signals](./13-interview/06-senior-vs-staff-tradeoff-signals.md)
- **Phase 2 — YouTube 12-Part Flagship Deep Dive (~20 hrs)**
  - Read all 12 YouTube notes ([`00`](./09-case-studies-famous-applications/00-youtube-requirements-and-estimation.md)–[`11`](./09-case-studies-famous-applications/11-youtube-what-we-can-and-cannot-know.md)), paying special attention to transcoding DAGs, GGC CDN economics, sharded view counters, viral spike handling, and cost/VCU trade-offs.
- **Phase 3 — Global Scale Case Studies & AI Infrastructure (~30 hrs)**
  - Case Studies: [Netflix Open Connect](./09-case-studies-famous-applications/12-netflix-streaming-and-open-connect.md), [X Celebrity Fanout](./09-case-studies-famous-applications/14-twitter-x-timeline-and-celebrity-fanout.md), [Uber Geospatial](./09-case-studies-famous-applications/16-uber-and-ola-dispatch-and-geospatial.md), [Zoom WebRTC SFU](./09-case-studies-famous-applications/23-zoom-and-google-meet-webrtc-sfu.md), [Google Maps Routing](./09-case-studies-famous-applications/31-google-maps-routing-and-live-traffic.md), [ChatGPT LLM Serving & RAG](./09-case-studies-famous-applications/38-chatgpt-llm-serving-and-rag-at-scale.md)
  - AI & Infra Deep Dives: [Multi-Tenant RAG & LLM Gateway](./10-classic-design-problems/29-multi-tenant-rag-and-llm-gateway.md), [vLLM & Triton Serving](./11-technology-deep-dives/19-vllm-and-triton-inference-serving.md), [Kubernetes Scheduling & Autoscaling](./11-technology-deep-dives/16-kubernetes-scheduling-and-autoscaling.md), [Cloudflare Workers & Edge KV](./11-technology-deep-dives/17-cloudflare-workers-and-edge-kv.md)
- **Phase 4 — Extreme Reliability & Executive Synthesis (~20 hrs)**
  - [Module 07: Reliability & Unexpected Traffic](./07-reliability-and-unexpected-traffic/README.md) (`04`, `05`, `11`, `15`, `18`, `19`, `21`, `23`)
  - [Module 08: Security & Operations](./08-security-and-operations/README.md) (`01` Zero-Trust/mTLS, `04` Compliance, `06` Tracing, `07` Error Budgets)
  - **Milestone:** Author an architecture review (RFC) for a multi-region, cell-isolated platform with explicit latency, durability, FinOps, and 100x blast-radius guarantees.

---

**Navigation:** [Track Home](./README.md) | [Index](./INDEX.md) | [Glossary](./GLOSSARY.md) | [Contributing](./CONTRIBUTING.md)
