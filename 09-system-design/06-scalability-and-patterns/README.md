# Module 06: Scalability & Architecture Patterns

> Scaling compute and state from 1x to 100x, elastic autoscaling, data partitioning, distributed fanout, legacy migration, edge/BFF composition, multi-tenancy, multi-region resilience, zero-downtime evolution, and FinOps.

---

## Learning Outcomes
By completing this module, you will be able to:
- Reason quantitatively about **vertical vs. horizontal scaling** using Amdahl's Law and the Universal Scalability Law (USL), and externalize state to make application tiers **stateless**.
- Configure **Kubernetes autoscaling (HPA, VPA in `Off` mode, KEDA)** while accounting for cold-start lag, warm pools, and queue backlog drain under 10x–100x traffic spikes.
- Scale data and read/write paths via **Read/Write Splitting, CQRS, Sharding/Partitioning, and Scatter-Gather/Fanout** without succumbing to replication lag, hot shards, or tail-latency amplification.
- Evolve and decouple services safely using **Strangler Fig**, **Sidecar/Ambassador/Adapter**, **BFF**, **API Composition**, **Feature Flags/Canary/Blue-Green**, and **Expand-and-Contract zero-downtime schema migrations**.
- Isolate blast radius and meet global SLOs using **Multi-Tenancy**, **Cell-Based Architecture & Shuffle Sharding**, **Multi-Region Active-Active/Active-Passive**, **Geo-Routing & Data Residency**, **Edge Compute**, and **FinOps**.

---

## Prerequisites & Cross-References
- **Module 00 (Foundations):** [`../00-foundations/README.md`](../00-foundations/README.md) — Little's Law, tail latency, Nines math, back-of-the-envelope estimation.
- **Module 02 (Data Storage):** [`../02-data-storage/README.md`](../02-data-storage/README.md) — Replication, partitioning, LSM vs. B-Tree.
- **Module 03 (Caching):** [`../03-caching/README.md`](../03-caching/README.md) — Consistent hashing, hot keys, stampede protection.
- **Module 07 (Reliability & Unexpected Traffic):** [`../07-reliability-and-unexpected-traffic/README.md`](../07-reliability-and-unexpected-traffic/README.md) — Load shedding, circuit breakers, cascading failures.
- **CS & System Design Summary:** [`../../07-cs-fundamentals/system-design-fundamentals/README.md`](../../07-cs-fundamentals/system-design-fundamentals/README.md)
- **Implementation Patterns & DevOps:** [`../../06-project-patterns/README.md`](../../06-project-patterns/README.md) | [`../../04-devops/README.md`](../../04-devops/README.md)

---

## Module Contents (18 Notes)

### Part 1: Scaling Foundations, Data Partitioning & Service Patterns (`00`–`08`)
| # | Topic | Level | Focus | Status |
| :-: | :--- | :--- | :--- | :-: |
| `00` | [Vertical vs. Horizontal Scaling](./00-vertical-vs-horizontal-scaling.md) | Beginner | Scale-up vs. scale-out, Amdahl's Law, Universal Scalability Law (USL), 10x/100x ceilings | Complete |
| `01` | [Stateless vs. Stateful Services](./01-stateless-vs-stateful-services.md) | Beginner | Externalizing sessions/files, sticky-session traps, graceful draining | Complete |
| `02` | [Auto-Scaling: HPA, VPA, KEDA & Cold Starts](./02-auto-scaling-hpa-vpa-keda-and-cold-starts.md) | Intermediate | K8s HPA, VPA (`Off` mode), KEDA scale-from-zero, cold-start lag & warm pools | Complete |
| `03` | [Read/Write Splitting & CQRS](./03-read-write-splitting-and-cqrs.md) | Intermediate | Primary-replica routing, replication lag under write spikes, full CQRS event projection | Complete |
| `04` | [Sharding & Partitioning Patterns](./04-sharding-and-partitioning-patterns.md) | Advanced | Hash, range, directory sharding; Zipfian hot shards; resharding & Vitess | Complete |
| `05` | [Scatter-Gather & Fanout](./05-scatter-gather-and-fanout.md) | Advanced | Tail-latency amplification, hedged requests, fanout-on-write vs. fanout-on-read | Complete |
| `06` | [Strangler Fig & Legacy Migration](./06-strangler-fig-and-legacy-migration.md) | Intermediate | Incremental routing, shadow traffic, CDC dual-write, rollback safety | Complete |
| `07` | [Sidecar, Ambassador & Adapter](./07-sidecar-ambassador-adapter.md) | Intermediate | Service mesh proxies, protocol adapters, memory/CPU overhead at 10x–100x pods | Complete |
| `08` | [BFF (Backend for Frontend)](./08-bff-backend-for-frontend.md) | Intermediate | Client-specific aggregation, payload trimming, isolating mobile vs. web spikes | Complete |

### Part 2: Composition, Isolation, Global Scale & Operations (`09`–`17`)
| # | Topic | Level | Focus | Status |
| :-: | :--- | :--- | :--- | :-: |
| `09` | [API Composition & Aggregation](./09-api-composition-and-aggregation.md) | Intermediate | Parallel fanout, partial failure fallbacks, GraphQL federation vs. REST gateway | Complete |
| `10` | [Multi-Tenancy & Noisy Neighbor Isolation](./10-multi-tenancy-and-noisy-neighbor-isolation.md) | Advanced | Silo/bridge/pool models, per-tenant quotas, fair queuing, noisy-neighbor containment | Complete |
| `11` | [Cell-Based Architecture & Shuffle Sharding](./11-cell-based-architecture-and-shuffle-sharding.md) | Advanced | Blast-radius cells, combinatorial shuffle sharding, cell routing & evacuation | Complete |
| `12` | [Multi-Region: Active-Active vs. Active-Passive](./12-multi-region-active-active-vs-active-passive.md) | Advanced | RPO/RTO, cross-region replication, conflict resolution, failover under load | Complete |
| `13` | [Geo-Routing & Data Residency](./13-geo-routing-and-data-residency.md) | Intermediate | GeoDNS, Anycast, GDPR/sovereignty pinning, cross-border metadata | Complete |
| `14` | [Edge Compute & Serverless at Scale](./14-edge-compute-and-serverless-at-scale.md) | Intermediate | V8 isolates vs. containers, cold starts, edge KV/cache, burst concurrency | Complete |
| `15` | [Feature Flags, Canary & Blue-Green](./15-feature-flags-canary-and-blue-green.md) | Intermediate | Progressive delivery, automated rollback, dark launches, kill switches | Complete |
| `16` | [Zero-Downtime Schema Migrations](./16-zero-downtime-schema-migrations.md) | Intermediate | Expand-and-contract, dual-write backfill, lock-free DDL | Complete |
| `17` | [Cost-Aware Architecture & FinOps](./17-cost-aware-architecture-and-finops.md) | Intermediate | Spot/reserved/on-demand mix, egress/NAT costs, cost per 1M requests under spikes | Complete |

---

**Navigation:** [Prev Module: 03 Caching](../03-caching/README.md) | [Next: 00 Vertical vs. Horizontal Scaling](./00-vertical-vs-horizontal-scaling.md)
