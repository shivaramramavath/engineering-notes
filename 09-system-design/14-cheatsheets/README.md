# Module 14: System Design Cheatsheets

> Dense, scannable quick-reference sheets for 45-minute interviews, capacity math, architecture trade-offs, and production incident response under 10x–100x traffic spikes.

---

## How to Use This Module
- **Before an Interview (15-min review):** Skim `00` (Numbers), `01` (Capacity Formulas), `02` (DB Decision Tree), and `06` (Rate Limiting & Resilience).
- **During Design:** Use the decision trees (`02`, `03`, `04`, `05`) to justify storage, caching, consistency, and messaging choices in 30 seconds.
- **During Incident / Traffic-Spike Drills:** Jump straight to `07` (Unexpected Traffic & Incident Cheatsheet) for triage playbooks, load-shedding order, and thundering-herd mitigations.

---

## Module Contents

| # | Cheatsheet | Focus | Deep-Dive Module |
| :-: | :--- | :--- | :--- |
| `00` | [Numbers Every Engineer Should Know](./00-numbers-every-engineer-should-know.md) | 2020–2026 hardware, network, LLM TTFT/token latencies, availability nines | [Module 00](../00-foundations/README.md) |
| `01` | [Capacity Estimation Formulas](./01-capacity-estimation-formulas.md) | QPS, peak multipliers, Little's Law, storage, bandwidth, shards, Bloom/HLL | [Module 00](../00-foundations/README.md) |
| `02` | [Database Selection Decision Tree](./02-database-selection-decision-tree.md) | SQL vs NoSQL vs NewSQL vs TSDB vs Vector vs Blob, PostgreSQL 18 / ScyllaDB | [Module 02](../02-data-storage/README.md) |
| `03` | [Caching & Invalidation Cheatsheet](./03-caching-and-invalidation-cheatsheet.md) | Read/write patterns, Redis 8 / Valkey, stampede/penetration/hotkey defenses | [Module 03](../03-caching/README.md) |
| `04` | [Distributed Systems & Consistency Cheatsheet](./04-distributed-systems-and-consistency-cheatsheet.md) | CAP, PACELC, Raft/Paxos, clocks, CRDTs, distributed locks & sagas | [Module 04](../04-distributed-systems-theory/README.md) |
| `05` | [Messaging & Streaming Cheatsheet](./05-messaging-and-streaming-cheatsheet.md) | Kafka 4.0 (KRaft) vs SQS vs RabbitMQ vs Redis Streams, delivery semantics, DLQ | [Module 05](../05-messaging-and-streaming/README.md) |
| `06` | [Rate Limiting & Resilience Cheatsheet](./06-rate-limiting-and-resilience-cheatsheet.md) | Token/leaky/sliding window, circuit breakers, bulkheads, hedged requests | [Module 07](../07-reliability-and-unexpected-traffic/README.md) |
| `07` | [Unexpected Traffic & Incident Cheatsheet](./07-unexpected-traffic-and-incident-cheatsheet.md) | 10x–100x spikes, thundering herd, retry storms, load shedding, K8s/KEDA | [Module 07](../07-reliability-and-unexpected-traffic/README.md) |
| `08` | [Networking & Protocols Cheatsheet](./08-networking-and-protocols-cheatsheet.md) | HTTP/1.1 vs HTTP/2 vs HTTP/3 (QUIC), gRPC, WebSocket, SSE, WebRTC, HLS/MoQ | [Module 01](../01-networking-and-edge/README.md) |
| `09` | [LLD Patterns & Concurrency Cheatsheet](./09-lld-patterns-and-concurrency-cheatsheet.md) | SOLID, GoF quick map, concurrency primitives, lock-free vs actor vs CSP | [Module 12](../12-low-level-design/README.md) |

---

**Navigation:** [Track Home](../README.md) | [Previous: Module 13 Interview](../13-interview/README.md) | [Next: 00 Numbers Every Engineer Should Know](./00-numbers-every-engineer-should-know.md)
