# Module 07: Reliability & Unexpected Traffic

> Designing systems that survive 10x–100x traffic spikes, flash crowds, viral content, live events, retry storms, and cascading failures without melting down.

---

## Learning Outcomes
By completing this module, you will be able to:
- Classify **unexpected traffic shapes** (flash crowds, viral spikes, scheduled premieres, thundering herds, retry storms, DDoS, misbehaving clients, and internal batch jobs) and map each to the right defense layer.
- Detect overload early using **Golden Signals**, **saturation metrics**, and **anomaly detection** before tail latency explodes.
- Design **multi-layer traffic absorption** across Edge/WAF, CDN, Origin Shield, Caches, Request Coalescing, Rate Limiting, Load Shedding, and Virtual Waiting Rooms.
- Implement **priority-based admission control**, **end-to-end backpressure**, **circuit breakers**, **retry budgets with jitter**, and **graceful degradation** so critical user journeys stay above SLO under extreme overload.
- Run **chaos experiments**, **shadow traffic replay**, and **pre-event capacity runbooks** to validate resilience before real spikes hit production.

---

## Prerequisites & Cross-References
- **Module 00 (Foundations):** [`../00-foundations/README.md`](../00-foundations/README.md) — Little's Law, tail latency, Nines math, back-of-the-envelope estimation.
- **CS & System Design Summary:** [`../../07-cs-fundamentals/system-design-fundamentals/README.md`](../../07-cs-fundamentals/system-design-fundamentals/README.md)
- **Implementation Patterns (Idempotency, Caching, Queues):** [`../../06-project-patterns/README.md`](../../06-project-patterns/README.md)
- **Infrastructure & Reverse Proxies (Nginx, Linux, AWS):** [`../../04-devops/README.md`](../../04-devops/README.md)

---

## Module Contents (24 Notes)

### Part 1: Spike Anatomy, Detection & Traffic Absorption (`00`–`07`)
| # | Topic | Level | Focus | Status |
| :-: | :--- | :--- | :--- | :-: |
| `00` | [Anatomy of a Traffic Spike](./00-anatomy-of-a-traffic-spike.md) | Beginner | Flash crowds, viral, live events, thundering herd, retry storm, DDoS, batch jobs | Complete |
| `01` | [Detecting Spikes Early](./01-detecting-spikes-early.md) | Intermediate | Golden signals, saturation indicators, EWMA/seasonal anomaly detection | Complete |
| `02` | [Layers That Absorb Traffic](./02-layers-that-absorb-traffic.md) | Intermediate | Edge/WAF, CDN, origin shield, L1/L2 cache, async queues | Complete |
| `03` | [Request Coalescing & Single-Flight](./03-request-coalescing-and-single-flight.md) | Intermediate | Deduplicating concurrent cache misses, lease tokens, `thundering_herd` sim | Complete |
| `04` | [Load Shedding & Admission Control](./04-load-shedding-and-admission-control.md) | Advanced | Google SRE Ch. 21, LIFO vs FIFO, `queue_spike` bounded vs unbounded sim | Complete |
| `05` | [Priority & Criticality-Based Shedding](./05-priority-and-criticality-based-shedding.md) | Advanced | Criticality tiers, Netflix Zuul & PlayAPI (`DOCUMENTED` / `INFERRED`) | Complete |
| `06` | [Rate Limiting, Quotas & Fairness](./06-rate-limiting-quotas-and-fairness.md) | Intermediate | Token bucket vs leaky bucket (`burst_t0` sim), sliding window, concurrency limits | Complete |
| `07` | [Virtual Waiting Rooms & Queueing Users](./07-virtual-waiting-rooms-and-queueing-users.md) | Intermediate | Edge queue tokens, FIFO vs lottery, ticket drops & flash sales | Complete |

### Part 2: Resilience, Isolation & Failure Containment (`08`–`15`)
| # | Topic | Level | Focus | Status |
| :-: | :--- | :--- | :--- | :-: |
| `08` | [Backpressure End-to-End](./08-backpressure-end-to-end.md) | Advanced | TCP flow control, HTTP/2 windowing, reactive streams, queue propagation | Complete |
| `09` | [Queue-Based Load Leveling](./09-queue-based-load-leveling.md) | Intermediate | Decoupling bursty producers from steady consumers, backlog drain math | Complete |
| `10` | [Autoscaling](./10-autoscaling.md) | Advanced | HPA/VPA/KEDA, cold-start lag, warm pools, predictive pre-warming | Complete |
| `11` | [Capacity Planning & Headroom](./11-capacity-planning-and-headroom.md) | Intermediate | N+2 redundancy, peak-to-average planning, headroom math | Complete |
| `12` | [Graceful Degradation](./12-graceful-degradation.md) | Intermediate | Stale-while-revalidate, static fallbacks, feature-flag kill switches | Complete |
| `13` | [Circuit Breakers, Bulkheads & Timeouts](./13-circuit-breakers-bulkheads-and-timeouts.md) | Intermediate | State machines, thread/connection pool isolation, deadlines | Complete |
| `14` | [Retries, Backoff, Jitter & Retry Budgets](./14-retries-backoff-jitter-and-retry-budgets.md) | Intermediate | Retry amplification math, full jitter, per-client/server retry budgets | Complete |
| `15` | [Cascading Failures and How They Start](./15-cascading-failures-and-how-they-start.md) | Advanced | Positive feedback loops, metastable states, recovery traps | Complete |

### Part 3: Database Protection, Failover & Spike Operations (`16`–`23`)
| # | Topic | Level | Focus | Status |
| :-: | :--- | :--- | :--- | :-: |
| `16` | [Protecting Databases Under Load](./16-protecting-databases-under-load.md) | Advanced | Connection pooling, read replicas, query timeouts, hot-key shields | Complete |
| `17` | [DDoS Mitigation Layers](./17-ddos-mitigation-layers.md) | Intermediate | L3/L4 Anycast scrubbing, L7 WAF, TLS/JA3 fingerprinting | Complete |
| `18` | [Multi-Region Failover and Traffic Shifting](./18-multi-region-failover-and-traffic-shifting.md) | Advanced | Blast-radius cells, DNS/Anycast failover, split-brain prevention | Complete |
| `19` | [Chaos Engineering and Resilience Testing](./19-chaos-engineering-and-resilience-testing.md) | Intermediate | Steady-state hypothesis, fault injection, game days | Complete |
| `20` | [Incident Response and Postmortems](./20-incident-response-and-postmortems.md) | Beginner | Blameless postmortems, action-item tracking, SLO error-budget policies | Complete |
| `21` | [Cost of Handling Peaks](./21-cost-of-handling-peaks.md) | Intermediate | Over-provisioning vs autoscaling vs shedding cost trade-offs | Complete |
| `22` | [A Checklist for Spike Readiness](./22-a-checklist-for-spike-readiness.md) | Intermediate | Pre-event verification, load testing, war-room checklists | Complete |
| `23` | [Spike Playbooks](./23-spike-playbooks.md) | Intermediate | Concrete runbooks for flash crowds, retry storms, and hot keys | Complete |

---

**Navigation:** [Track Home](../README.md) | [Next: 00 Anatomy of a Traffic Spike](./00-anatomy-of-a-traffic-spike.md)
