# System Design (`09-system-design/`)

> First-principles system design, distributed architecture, low-level design, real-world case studies, and **unexpected-traffic engineering** (10x–100x spikes, flash crowds, thundering herds, and retry storms).

---

## Track Overview & Scope

This track is a comprehensive, Markdown-only engineering reference covering how modern large-scale systems are designed, scaled, operated, and defended under extreme load. It bridges **foundational theory**, **production infrastructure**, **classic interview problems**, **object-oriented low-level design**, and **real-world case studies**.

### Target Audience
- **Backend & Full-Stack Engineers** leveling up from single-node APIs to distributed, fault-tolerant architectures.
- **Distributed Systems & Data Engineers** deepening mastery of consensus, replication, storage engines, and stream processing.
- **SREs & Reliability Engineers** building multi-layer overload defenses, load shedding, and incident playbooks.
- **Senior / Staff Candidates** preparing for High-Level Design (HLD) and Low-Level Design (LLD) interviews with rigorous capacity math and trade-off analysis.

### Design Philosophy
1. **Unexpected Traffic First:** Every component, pattern, problem, and case study explicitly analyzes behavior under **10x and 100x load**—flash crowds, viral spikes, cache stampedes, retry storms, and cascading failures.
2. **Strict Source Discipline:** Real-world case studies visibly separate **`DOCUMENTED`** (cited public engineering blogs, papers, and talks), **`INFERRED`** (explicit architectural deductions), and **`OUR DESIGN`** (first-principles reference designs). Public company figures are never fabricated.
3. **Verified Math & Simulations:** Back-of-the-envelope capacity estimates and spike simulations are verified in Python (`E:\Learning\SD-scratch\`) and clearly labeled `"simulation, illustrative"` where simulated.
4. **Diagram Clarity:** Focused Mermaid diagrams (`<= ~15` nodes per diagram) with explicit legends.

---

## Flagship Highlights

### 1. Unexpected Traffic & Spike Engineering (`07-reliability-and-unexpected-traffic/`)
A dedicated **24-note flagship module** on surviving sudden 10x–100x load surges:
- **Spike Anatomy & Early Detection:** Flash crowds, scheduled live events, thundering herds, retry amplification, and Golden Signal anomaly detection.
- **Multi-Layer Absorption:** Edge/WAF, CDN, origin shielding, request coalescing (`singleflight`), token/leaky-bucket rate limiting, and virtual waiting rooms.
- **Failure Containment:** LIFO/priority load shedding, end-to-end backpressure, circuit breakers, bulkheads, full-jitter retry budgets, and database protection.
- **Operational Readiness:** Pre-event capacity checklists, chaos engineering, cost of handling peaks, and concrete [Spike Playbooks](./07-reliability-and-unexpected-traffic/23-spike-playbooks.md).

### 2. YouTube End-to-End Case Study (`09-case-studies-famous-applications/00`–`11`)
A **12-note deep dive** dissecting global video infrastructure with strict `DOCUMENTED` / `INFERRED` / `OUR DESIGN` separation:
- [Requirements & Capacity Estimation](./09-case-studies-famous-applications/00-youtube-requirements-and-estimation.md) → [Resumable Upload](./09-case-studies-famous-applications/01-youtube-upload-and-resumable-ingestion.md) → [Distributed Transcoding](./09-case-studies-famous-applications/02-youtube-transcoding-pipeline.md) → [Storage Tiering & Metadata](./09-case-studies-famous-applications/03-youtube-storage-tiering-and-metadata.md)
- [CDN & ABR Delivery](./09-case-studies-famous-applications/04-youtube-delivery-with-cdn-and-adaptive-bitrate.md) → [View Counts & Comments](./09-case-studies-famous-applications/05-youtube-view-counts-likes-and-comments-at-scale.md) → [Search & Recommendations](./09-case-studies-famous-applications/06-youtube-search-and-recommendations-architecture.md) → [Live & Premieres](./09-case-studies-famous-applications/07-youtube-live-streaming-and-premieres.md)
- [Viral Spikes](./09-case-studies-famous-applications/08-youtube-handling-viral-videos-and-unexpected-traffic.md) → [Global Routing & Reliability](./09-case-studies-famous-applications/09-youtube-reliability-and-global-routing.md) → [Cost & Efficiency](./09-case-studies-famous-applications/10-youtube-cost-and-efficiency.md) → [What We Can and Cannot Know](./09-case-studies-famous-applications/11-youtube-what-we-can-and-cannot-know.md)

---

## Curriculum Modules (`00`–`14`)

**270 notes** across **15 modules** (plus 15 module `README.md` guides):

| Module | Topic | Notes | Focus |
| :---: | :--- | :---: | :--- |
| `00` | [Foundations](./00-foundations/README.md) | 11 | Three layers, answering framework, FR/NFRs, estimation math, Little's Law, Nines, SLOs |
| `01` | [Networking & Edge](./01-networking-and-edge/README.md) | 11 | Request lifecycle, DNS/Anycast, HTTP/1–3 & QUIC, CDN, L4/L7 LB, API gateways, gRPC/GraphQL |
| `02` | [Data Storage](./02-data-storage/README.md) | 16 | RDBMS, Document, KV, Wide-Column, Graph, TSDB, Search, Vector, OLAP, Object storage, Internals |
| `03` | [Caching](./03-caching/README.md) | 19 | Read/write patterns, TTL/jitter, invalidation, W-TinyLFU, stampede/penetration/avalanche, hot keys, L1+L2, consistent hashing, HTTP/CDN |
| `04` | [Distributed Systems Theory](./04-distributed-systems-theory/README.md) | 17 | Clocks, CAP/PACELC, consistency models, Raft/Paxos, leases, 2PC, Sagas, Outbox/CDC, CRDTs, Quorums |
| `05` | [Messaging & Streaming](./05-messaging-and-streaming/README.md) | 14 | Queues vs logs, fanout, Kafka internals, backpressure, DLQs, stream windows, CQRS, Debezium, Temporal |
| `06` | [Scalability & Patterns](./06-scalability-and-patterns/README.md) | 18 | Horizontal scaling, HPA/KEDA, sharding, scatter-gather, strangler fig, BFF, cell architecture, multi-region |
| `07` | [Reliability & Unexpected Traffic](./07-reliability-and-unexpected-traffic/README.md) | 24 | **Flagship:** Spike anatomy, coalescing, load shedding, waiting rooms, circuit breakers, retries, playbooks |
| `08` | [Security & Operations](./08-security-and-operations/README.md) | 10 | AuthN/AuthZ, zero-trust/mTLS, secrets, encryption, observability, distributed tracing, SLOs, deployments |
| `09` | [Case Studies: Famous Applications](./09-case-studies-famous-applications/README.md) | 40 | **12-part YouTube flagship** + 28 global systems (Netflix, X, WhatsApp, Uber, Stripe, Hotstar, ChatGPT, etc.) |
| `10` | [Classic Design Problems](./10-classic-design-problems/README.md) | 30 | URL shortener, rate limiter, ID generator, feed, chat, crawler, typeahead, ride-hailing, payments, RAG gateway |
| `11` | [Technology Deep Dives](./11-technology-deep-dives/README.md) | 20 | Nginx/Envoy, HAProxy, Redis/Valkey, Memcached, Postgres, MySQL/Vitess, Kafka, RabbitMQ/NATS, Cassandra/ScyllaDB, Elasticsearch, ClickHouse, S3, etcd, Flink, K8s, vLLM |
| `12` | [Low-Level Design (LLD)](./12-low-level-design/README.md) | 20 | SOLID review, Parking Lot, Elevator, Rate Limiter, LRU/LFU, Ticket Booking, Scheduler, Circuit Breaker |
| `13` | [Interview Preparation](./13-interview/README.md) | 10 | Evaluation rubrics, 45-min framework, estimation drills, curveball bank, spike questions, mock walkthroughs |
| `14` | [Cheatsheets](./14-cheatsheets/README.md) | 10 | Latency numbers, capacity formulas, DB decision tree, caching, consistency, resilience, spike & LLD sheets |

---

## Start Here

- **New to System Design?** Start with [Module 00: Foundations](./00-foundations/README.md) (`00` → `07`), then pick a structured track in [ROADMAP.md](./ROADMAP.md).
- **Preparing for Interviews Soon?** Jump to the **Interview Fast-Track** in [ROADMAP.md](./ROADMAP.md), study [Module 13: Interview Preparation](./13-interview/README.md), and keep [Module 14: Cheatsheets](./14-cheatsheets/README.md) open for drills.
- **Looking Up a Specific Topic or Term?** Browse the complete catalog in [INDEX.md](./INDEX.md) or look up definitions in [GLOSSARY.md](./GLOSSARY.md).
- **Building Production Resilience?** Go straight to [Module 07: Reliability & Unexpected Traffic](./07-reliability-and-unexpected-traffic/README.md).

---

## Cross-Links to Companion Tracks

To avoid duplication, implementation-level and language-specific details live in their dedicated repository tracks:

| Topic | Companion Track |
| :--- | :--- |
| CS & System Design Summary | [07-cs-fundamentals / system-design-fundamentals](../07-cs-fundamentals/system-design-fundamentals/README.md) |
| Idempotency, Queues, Caching & Auth Recipes | [06-project-patterns](../06-project-patterns/README.md) |
| SOLID & GoF Design Patterns (for LLD) | [08-solid-design-patterns](../08-solid-design-patterns/README.md) |
| Containers, Orchestration & Infrastructure | [04-devops / docker](../04-devops/docker/README.md) |
| Backend Services, Redis & MongoDB Integration | [03-backend / nodejs](../03-backend/nodejs/README.md) |
| LLM Serving, Embeddings & RAG Applications | [05-ai / ai-in-applications](../05-ai/ai-in-applications/README.md) |
| SQL Querying, Joins & Relational Modeling | [01-languages / sql](../01-languages/sql/README.md) |

---

**Navigation:** [Index](./INDEX.md) | [Roadmap](./ROADMAP.md) | [Glossary](./GLOSSARY.md) | [Contributing](./CONTRIBUTING.md)
