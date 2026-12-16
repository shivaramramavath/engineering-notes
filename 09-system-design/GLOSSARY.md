# System Design Glossary (`GLOSSARY.md`)

> Concise definitions of core system design, distributed systems, and reliability terms, linked to their canonical notes.

**Jump to:** [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [X](#x) · [Z](#z)

---

## A

- **Adaptive Bitrate (ABR):** Video streaming technique (HLS/DASH) that dynamically switches chunk quality based on client bandwidth and buffer occupancy. → [YouTube Delivery & ABR](./09-case-studies-famous-applications/04-youtube-delivery-with-cdn-and-adaptive-bitrate.md)
- **Admission Control:** Deciding at the system boundary whether to accept or reject a request based on current saturation, priority, or concurrency limits. → [Load Shedding & Admission Control](./07-reliability-and-unexpected-traffic/04-load-shedding-and-admission-control.md)
- **Anti-Entropy:** Background synchronization between replicas (often using Merkle trees) to detect and repair divergent state. → [Merkle Trees & Anti-Entropy](./04-distributed-systems-theory/14-merkle-trees-and-anti-entropy.md)
- **Anycast:** Network routing where multiple globally distributed PoPs advertise the same IP prefix, directing clients to the topologically nearest edge via BGP. → [Anycast & Global Load Balancing](./01-networking-and-edge/04-anycast-and-global-load-balancing.md)
- **API Gateway:** Reverse proxy at the service boundary handling TLS termination, routing, authentication, rate limiting, and protocol translation. → [Reverse Proxies & API Gateways](./01-networking-and-edge/06-reverse-proxies-and-api-gateways.md)
- **At-Least-Once / At-Most-Once / Exactly-Once:** Delivery semantics describing whether messages may be duplicated, dropped, or processed with deduplicated side effects. → [Delivery Guarantees & Deduplication](./05-messaging-and-streaming/03-delivery-guarantees-and-deduplication.md)
- **Availability:** Percentage of time (measured in "nines," e.g., 99.99%) a system remains operational and serves valid responses. → [Availability, Reliability & Nines](./00-foundations/06-availability-reliability-durability-and-nines.md)

## B

- **Backpressure:** Mechanism by which a slow downstream consumer signals upstream producers to slow down, preventing unbounded buffer growth and OOM crashes. → [Backpressure End-to-End](./07-reliability-and-unexpected-traffic/08-backpressure-end-to-end.md)
- **BFF (Backend for Frontend):** Dedicated API aggregation layer tailored to a specific client surface (web, iOS, TV) to avoid over-fetching and chatty round trips. → [BFF Pattern](./06-scalability-and-patterns/08-bff-backend-for-frontend.md)
- **Bloom Filter:** Space-efficient probabilistic data structure that tests set membership with zero false negatives and a tunable false-positive rate. → [Database Internals](./02-data-storage/15-database-internals.md)
- **Blue-Green Deployment:** Running two identical production environments and switching router traffic from Blue to Green for instant cutover and rollback. → [Deployment Strategies & Rollbacks](./08-security-and-operations/09-deployment-strategies-and-rollbacks.md)
- **Bulkhead:** Isolating thread pools, connection pools, or compute cells per tenant or dependency so one failing component cannot exhaust shared resources. → [Circuit Breakers, Bulkheads & Timeouts](./07-reliability-and-unexpected-traffic/13-circuit-breakers-bulkheads-and-timeouts.md)
- **Byzantine Fault Tolerance (BFT):** Consensus resilience when nodes may fail arbitrarily or act maliciously (requires $3f + 1$ nodes to tolerate $f$ faults). → [Byzantine Fault Tolerance](./04-distributed-systems-theory/16-byzantine-fault-tolerance-overview.md)

## C

- **Cache-Aside (Lazy Loading):** Application checks cache first; on miss, reads from the DB, populates the cache, and returns the result. → [Cache Read Patterns](./03-caching/01-read-patterns.md)
- **Cache Avalanche:** Massive simultaneous expiration of many cache keys or total cache-tier failure that sends a sudden flood of misses to the origin database. → [Cache Failure Modes Taxonomy](./03-caching/07-cache-failure-modes-taxonomy.md) · [Penetration & Avalanche Defences](./03-caching/09-penetration-and-avalanche-defences.md)
- **Cache Breakdown:** Expiry or eviction of a single ultra-hot key under high concurrency, triggering a burst of origin rebuilds for that key. → [Cache Failure Modes Taxonomy](./03-caching/07-cache-failure-modes-taxonomy.md) · [Stampede & Breakdown Protection](./03-caching/08-stampede-and-breakdown-protection.md)
- **Cache Penetration:** Queries for non-existent keys that bypass the cache on every request (never populated) and hit the origin database repeatedly; defended via Bloom filters and negative caching. → [Cache Failure Modes Taxonomy](./03-caching/07-cache-failure-modes-taxonomy.md) · [Penetration & Avalanche Defences](./03-caching/09-penetration-and-avalanche-defences.md)
- **Cache Stampede (Thundering Herd):** Simultaneous expiration or cold-start of a hot cache key causing thousands of concurrent requests to hammer the origin DB. → [Cache Failure Modes Taxonomy](./03-caching/07-cache-failure-modes-taxonomy.md) · [Stampede & Breakdown Protection](./03-caching/08-stampede-and-breakdown-protection.md)
- **CAP / PACELC Theorems:** CAP states a partitioned distributed store must choose between Consistency and Availability; PACELC extends this to Latency vs. Consistency during normal operation. → [CAP & PACELC Theorems](./04-distributed-systems-theory/02-cap-and-pacelc-theorems.md)
- **Cascading Failure:** Positive-feedback meltdown where overload on one tier causes retries, timeouts, and thread exhaustion across upstream and downstream tiers. → [Cascading Failures](./07-reliability-and-unexpected-traffic/15-cascading-failures-and-how-they-start.md)
- **CDN (Content Delivery Network):** Geographically distributed edge caches serving static and cacheable dynamic content close to users. → [CDN in Depth](./01-networking-and-edge/03-cdn-in-depth.md)
- **Cell-Based Architecture:** Partitioning infrastructure into independent, bounded "cells" (e.g., per-tenant shard groups) to cap failure blast radius. → [Cell-Based Architecture & Shuffle Sharding](./06-scalability-and-patterns/11-cell-based-architecture-and-shuffle-sharding.md)
- **Change Data Capture (CDC):** Streaming committed database row changes from the write-ahead log (e.g., via Debezium) into event buses. → [Change Data Capture (Debezium)](./05-messaging-and-streaming/10-change-data-capture-debezium.md)
- **Circuit Breaker:** State machine (`Closed` → `Open` → `Half-Open`) that fails fast when a downstream dependency crosses an error/latency threshold. → [Circuit Breakers, Bulkheads & Timeouts](./07-reliability-and-unexpected-traffic/13-circuit-breakers-bulkheads-and-timeouts.md)
- **CLIENT TRACKING (Redis):** Server-assisted client-side caching invalidation protocol in Redis 6+ where the server tracks keys read by L1 clients and pushes invalidation messages on mutation. → [Local, Distributed & Multi-Level Caches](./03-caching/11-local-distributed-and-multi-level-caches.md)
- **Consistent Hashing:** Hashing keys and nodes onto a ring (with virtual nodes) so adding/removing a node remaps only $O(K/N)$ keys. → [Consistent Hashing & Rendezvous Hashing](./04-distributed-systems-theory/13-consistent-hashing-and-rendezvous-hashing.md)
- **CQRS (Command Query Responsibility Segregation):** Separating write models (commands) from read-optimized projections (queries), often backed by event streams. → [Event Sourcing & CQRS](./05-messaging-and-streaming/09-event-sourcing-and-cqrs.md)
- **CRDT (Conflict-Free Replicated Data Type):** Data structure whose concurrent updates across replicas merge deterministically without coordination. → [Eventual Consistency & CRDTs](./04-distributed-systems-theory/11-eventual-consistency-and-crdts.md)

## D

- **Dead Letter Queue (DLQ):** Secondary queue storing messages that repeatedly fail processing ("poison pills") for inspection and replay. → [Dead Letter Queues & Poison Pills](./05-messaging-and-streaming/06-dead-letter-queues-and-poison-pills.md)
- **Distributed Tracing:** Propagating a trace/span context across service hops to reconstruct end-to-end latency and failure points. → [Distributed Tracing](./08-security-and-operations/06-distributed-tracing-and-context-propagation.md)
- **Double-Entry Ledger:** Accounting model where every financial movement records balanced debit and credit entries in an immutable append-only log. → [Payment Gateway & Double-Entry Ledger](./10-classic-design-problems/20-payment-gateway-and-double-entry-ledger.md)

## E

- **Error Budget:** Allowable unreliability ($1 - \text{SLO}$) over a rolling window, governing the trade-off between feature velocity and reliability work. → [SLOs, SLIs, SLAs & Error Budgets](./00-foundations/07-slo-sli-sla-and-error-budgets.md)
- **Event Sourcing:** Persisting state as an immutable sequence of domain events rather than overwriting current row state in place. → [Event Sourcing & CQRS](./05-messaging-and-streaming/09-event-sourcing-and-cqrs.md)
- **Eventual Consistency:** Guarantee that if no new updates occur, all replicas will converge to the same value over time. → [Consistency Models](./04-distributed-systems-theory/03-consistency-models.md)

## F

- **Fanout (Write vs. Read):** Pushing updates to follower timelines on write (fast reads, costly for celebrities) vs. merging on read (cheap writes, heavier reads). → [X (Twitter) Celebrity Fanout](./09-case-studies-famous-applications/14-twitter-x-timeline-and-celebrity-fanout.md)
- **Fencing Token:** Monotonically increasing token issued with a distributed lock/lease so storage rejects stale writes from a paused lock holder. → [Distributed Locking & Leases](./04-distributed-systems-theory/06-distributed-locking-and-leases.md)
- **Flash Crowd:** Sudden, legitimate 10x–100x traffic surge triggered by viral news, ticket drops, or live broadcasts. → [Anatomy of a Traffic Spike](./07-reliability-and-unexpected-traffic/00-anatomy-of-a-traffic-spike.md)

## G

- **Geohash / H3 / S2:** Spatial indexing schemes that map 2D/3D coordinates into hierarchical grid cells for proximity search and dispatch. → [Uber & Ola Dispatch & Geospatial](./09-case-studies-famous-applications/16-uber-and-ola-dispatch-and-geospatial.md)
- **Golden Signals:** Latency, traffic, errors, and saturation—the four core observability metrics for detecting overload early. → [Detecting Spikes Early](./07-reliability-and-unexpected-traffic/01-detecting-spikes-early.md)
- **Gossip Protocol:** Decentralized peer-to-peer state dissemination where nodes periodically exchange membership or metadata with random peers. → [Gossip Protocols & Failure Detectors](./04-distributed-systems-theory/12-gossip-protocols-and-failure-detectors.md)
- **Graceful Degradation:** Intentionally shedding non-critical features (e.g., personalized recs) or serving stale data to preserve core user journeys under load. → [Graceful Degradation](./07-reliability-and-unexpected-traffic/12-graceful-degradation.md)

## H

- **Headroom:** Spare capacity reserved above normal peak load to absorb sudden spikes, node failures, or regional failovers. → [Capacity Planning & Headroom](./07-reliability-and-unexpected-traffic/11-capacity-planning-and-headroom.md)
- **Hot Key / Hot Partition:** Skewed access pattern where a single key or shard receives disproportionate traffic, saturating one node. → [Hot Keys & Big Keys](./03-caching/10-hot-keys-and-big-keys.md)
- **Hybrid Logical Clock (HLC):** Clock combining physical wall time with logical counters to capture causality while staying bounded close to physical time. → [Time, Clocks & Ordering](./04-distributed-systems-theory/01-time-clocks-and-ordering.md)

## I

- **Idempotency:** Property where repeating an operation with the same idempotency key produces the same side effect as executing it once. → [Idempotency & the Exactly-Once Myth](./04-distributed-systems-theory/09-idempotency-and-exactly-once-myth.md)
- **Inverted Index:** Data structure mapping tokens/terms to posting lists of document IDs for fast full-text search. → [Search Engines & Inverted Indexes](./02-data-storage/06-search-engines-and-inverted-indexes.md)

## J

- **Jitter (Full Jitter):** Adding randomness to exponential backoff delays so retrying clients do not synchronize into repeated retry storms. → [Retries, Backoff, Jitter & Retry Budgets](./07-reliability-and-unexpected-traffic/14-retries-backoff-jitter-and-retry-budgets.md)

## K

- **KV Cache (LLM Inference):** Cached attention key/value tensors across autoregressive decoding steps, often the primary GPU memory bottleneck. → [vLLM & Triton Inference Serving](./11-technology-deep-dives/19-vllm-and-triton-inference-serving.md)

## L

- **L4 vs. L7 Load Balancing:** L4 routes packets by IP/port (fast, connection-level); L7 inspects HTTP/gRPC headers, paths, and cookies for smart routing. → [Load Balancers](./01-networking-and-edge/05-load-balancers.md)
- **Lamport Clock:** Logical counter incremented on local events and synchronized on message receipt to establish a partial happens-before order. → [Time, Clocks & Ordering](./04-distributed-systems-theory/01-time-clocks-and-ordering.md)
- **Leader Election:** Consensus process (e.g., Raft) selecting a single coordinator while preventing dual-leader split-brain via quorums and leases. → [Leader Election & Split-Brain](./04-distributed-systems-theory/05-leader-election-and-split-brain.md)
- **LIFO vs. FIFO Load Shedding:** Under overload, shedding oldest queued requests (LIFO processing) minimizes wasted work on requests whose callers already timed out. → [Load Shedding & Admission Control](./07-reliability-and-unexpected-traffic/04-load-shedding-and-admission-control.md)
- **Linearizability:** Strongest single-object consistency model: every read sees the most recent completed write in real-time order. → [Consistency Models](./04-distributed-systems-theory/03-consistency-models.md)
- **Little's Law:** $L = \lambda W$ — average concurrency ($L$) equals arrival rate ($\lambda$) multiplied by average residence time ($W$). → [Latency, Throughput & Little's Law](./00-foundations/05-latency-throughput-bandwidth-and-littles-law.md)
- **LSM-Tree (Log-Structured Merge-Tree):** Write-optimized storage engine buffering writes in a MemTable + WAL and flushing immutable SSTables for background compaction. → [Database Internals](./02-data-storage/15-database-internals.md)

## M

- **Merkle Tree:** Hash tree where leaf hashes represent data ranges and parent nodes hash their children, enabling $O(\log N)$ replica diffing. → [Merkle Trees & Anti-Entropy](./04-distributed-systems-theory/14-merkle-trees-and-anti-entropy.md)
- **Metastable Failure:** Persistent degraded state where a system remains stuck in overload (e.g., due to retry storms or GC thrashing) even after the initial spike subsides. → [Cascading Failures](./07-reliability-and-unexpected-traffic/15-cascading-failures-and-how-they-start.md)
- **mTLS (Mutual TLS):** TLS handshake where both client and server present and verify cryptographic certificates for zero-trust service-to-service auth. → [Zero Trust & mTLS](./08-security-and-operations/01-zero-trust-and-mtls.md)

## N

- **Noisy Neighbor:** Multi-tenant failure mode where one tenant's burst exhausts shared CPU, IOPS, or connections, degrading other tenants. → [Multi-Tenancy & Noisy Neighbor Isolation](./06-scalability-and-patterns/10-multi-tenancy-and-noisy-neighbor-isolation.md)

## O

- **Origin Shield:** Intermediate caching tier between edge PoPs and the origin server that collapses duplicate cache fills. → [Layers That Absorb Traffic](./07-reliability-and-unexpected-traffic/02-layers-that-absorb-traffic.md)
- **Outbox Pattern:** Writing domain state and an outbox event in the same local ACID transaction, then relaying the event asynchronously to a broker. → [Outbox & CDC Patterns](./04-distributed-systems-theory/10-outbox-and-cdc-patterns.md)

## P

- **Partition / Shard:** Horizontal subset of a dataset or event stream distributed across independent storage nodes. → [Sharding & Partitioning Patterns](./06-scalability-and-patterns/04-sharding-and-partitioning-patterns.md)
- **Poison Pill:** Malformed or unprocessable message that repeatedly crashes consumers if not routed to a Dead Letter Queue. → [Dead Letter Queues & Poison Pills](./05-messaging-and-streaming/06-dead-letter-queues-and-poison-pills.md)

## Q

- **Quorum ($R + W > N$):** Requiring read ($R$) and write ($W$) replica counts to overlap across $N$ replicas so reads observe at least one up-to-date copy. → [Quorums, Sloppy Quorums & Read Repair](./04-distributed-systems-theory/15-quorums-sloppy-quorums-and-read-repair.md)

## R

- **Raft / Paxos:** Fault-tolerant consensus algorithms ensuring a replicated log agrees on values as long as a majority quorum is reachable. → [Consensus & Replication](./04-distributed-systems-theory/04-consensus-and-replication.md)
- **Rate Limiting:** Controlling request rates per user, IP, or API key using algorithms like Token Bucket, Leaky Bucket, or Sliding Window. → [Rate Limiting, Quotas & Fairness](./07-reliability-and-unexpected-traffic/06-rate-limiting-quotas-and-fairness.md)
- **Request Coalescing (Single-Flight):** Deduplicating concurrent identical cache-miss requests on a node so only one origin fetch runs and all waiters share the result. → [Request Coalescing & Single-Flight](./07-reliability-and-unexpected-traffic/03-request-coalescing-and-single-flight.md)
- **Retry Budget:** Cap (e.g., max 10% of total requests) on how many retries a client or proxy may emit, preventing retry amplification storms. → [Retries, Backoff, Jitter & Retry Budgets](./07-reliability-and-unexpected-traffic/14-retries-backoff-jitter-and-retry-budgets.md)

## S

- **Saga Pattern:** Coordinating multi-service transactions as a sequence of local transactions paired with compensating actions on failure. → [Saga Pattern & Compensating Actions](./04-distributed-systems-theory/08-saga-pattern-and-compensating-actions.md)
- **Scatter-Gather:** Fanning a query out to all shards in parallel and merging results at a coordinator (sensitive to tail latency). → [Scatter-Gather & Fanout](./06-scalability-and-patterns/05-scatter-gather-and-fanout.md)
- **Shuffle Sharding:** Assigning each tenant a random subset of $k$ workers out of $N$, drastically reducing the probability that two tenants share all workers. → [Cell-Based Architecture & Shuffle Sharding](./06-scalability-and-patterns/11-cell-based-architecture-and-shuffle-sharding.md)
- **SLI / SLO / SLA:** Service Level Indicator (metric), Objective (internal target), and Agreement (external contract with consequences). → [SLOs, SLIs, SLAs & Error Budgets](./00-foundations/07-slo-sli-sla-and-error-budgets.md)
- **Snowflake ID / UUIDv7:** Time-ordered 64-bit or 128-bit distributed unique IDs that remain k-sortable for B-tree index locality. → [Unique ID Generator (Snowflake / UUIDv7)](./10-classic-design-problems/02-unique-id-generator-snowflake-uuidv7.md)
- **Split-Brain:** Failure mode where two partitioned subsets of a cluster both believe they hold leadership and accept conflicting writes. → [Leader Election & Split-Brain](./04-distributed-systems-theory/05-leader-election-and-split-brain.md)
- **Strangler Fig Pattern:** Incrementally migrating a legacy monolith by routing individual endpoints to new services behind an edge proxy. → [Strangler Fig & Legacy Migration](./06-scalability-and-patterns/06-strangler-fig-and-legacy-migration.md)

## T

- **Tail Latency (p99 / p999):** High-percentile response times that dominate user experience in fanout architectures ("tail at scale"). → [Latency, Throughput & Little's Law](./00-foundations/05-latency-throughput-bandwidth-and-littles-law.md)
- **Two-Phase Commit (2PC):** Blocking atomic commit protocol (Prepare → Commit) across distributed participants via a central coordinator. → [Distributed Transactions (2PC / 3PC)](./04-distributed-systems-theory/07-distributed-transactions-2pc-3pc.md)

## U

- **Unbounded Queue:** Queue without a max depth or timeout; under overload it trades fast rejection for high latency, memory exhaustion, and cascading timeouts. → [Load Shedding & Admission Control](./07-reliability-and-unexpected-traffic/04-load-shedding-and-admission-control.md)

## V

- **Virtual Waiting Room:** Edge-level queue issuing cryptographic queue tokens to meter flash-crowd users into an origin at a safe, fixed rate. → [Virtual Waiting Rooms & Queueing Users](./07-reliability-and-unexpected-traffic/07-virtual-waiting-rooms-and-queueing-users.md)

## W

- **Watermark (Streaming):** Heuristic timestamp asserting that no older event-time records are expected, triggering windowed aggregations to emit. → [Stream Processing: Windows & Watermarks](./05-messaging-and-streaming/08-stream-processing-windows-watermarks.md)
- **Write-Ahead Log (WAL):** Append-only sequential log recording mutations before modifying in-memory pages, guaranteeing crash recovery and replication. → [Database Internals](./02-data-storage/15-database-internals.md)
- **Write-Through / Write-Behind:** Synchronous cache+DB writes (Write-Through) vs. immediate cache write with asynchronous batched DB flush (Write-Behind). → [Cache Write Patterns](./03-caching/02-write-patterns.md)
- **W-TinyLFU:** Modern cache admission and eviction policy (used in Caffeine) combining a small LRU admission window with a Count-Min Sketch frequency filter to achieve high hit ratios and scan resistance. → [LRU, LFU & Modern Admission Policies](./03-caching/06-lru-lfu-and-modern-admission-policies.md)

## X

- **XFetch (Probabilistic Early Expiration):** Lock-free stampede-prevention algorithm where a single request probabilistically recomputes a cache entry shortly before its TTL expires based on remaining TTL and recomputation cost. → [Stampede & Breakdown Protection](./03-caching/08-stampede-and-breakdown-protection.md)

## Z

- **Zero-Downtime Migration:** Schema evolution using expand-and-contract (dual-write, backfill, switch reads, drop old column) to avoid table locks. → [Zero-Downtime Schema Migrations](./06-scalability-and-patterns/16-zero-downtime-schema-migrations.md)

---

**Navigation:** [Track Home](./README.md) | [Index](./INDEX.md) | [Roadmap](./ROADMAP.md) | [Contributing](./CONTRIBUTING.md)
