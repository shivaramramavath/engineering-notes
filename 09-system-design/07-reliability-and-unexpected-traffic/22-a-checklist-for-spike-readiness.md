# A Checklist for Spike Readiness (System Design Pattern)

> Most spike outages happen not from unknown distributed-systems theory, but from a single unconfigured timeout, unbounded queue, or missing cache-key rule; an end-to-end production checklist across Edge, App, Queue, Cache, and DB eliminates silent weak links before 10x–100x traffic hits.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability / Unexpected Traffic |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [Module Index](./README.md), [Cost of Handling Peaks](./21-cost-of-handling-peaks.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow (End-to-End Production Checklist)](#4-step-by-step-flow-end-to-end-production-checklist)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem

A system is only as resilient as its weakest unconfigured tier. Teams routinely deploy a great CDN and autoscaling group, only to watch a **10x** or **100x** spike take down production because:
- A single downstream HTTP client still has `timeout = None` (infinite wait).
- Cache-busting query params (`?utm_source=...`) bypass the CDN and hit the DB.
- A Kubernetes HPA scales pods 10x, but `PgBouncer` isn't in front of PostgreSQL.
- A retry loop lacks exponential backoff + jitter, multiplying a 10x spike into a 50x retry storm.

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **Exhaustiveness vs. Drift** | A 100-item manual spreadsheet rots immediately; checklists must be short, high-signal, and enforced via CI/CD policy checks or GameDays. |
| **Defense-in-Depth vs. Latency** | Every layer (WAF, Gateway, App, Cache, DB) needs bounds, but stacked timeouts must be ordered (`Edge > App > DB`) so callers don't time out before retries finish. |
| **10x Readiness vs. 100x Survival** | At `10x`, autoscaling + caching should keep `100%` of features up; at `100x`, automated shedding and static fallbacks must engage to protect the core DB. |

---

## 3. The Pattern & Diagram

Spike readiness requires verifying **bounds, timeouts, caching, and shedding** at all five tiers simultaneously:

```mermaid
flowchart LR
    Edge["1. Edge / CDN / WAF"] --> App["2. App / Gateway"]
    App --> Cache["3. Cache (Redis / Valkey)"]
    App --> Queue["4. Queue (Kafka / SQS)"]
    App --> DB["5. DB / Pooler (PgBouncer / Vitess)"]
    Queue --> DB
```

**Legend:** Every arrow must have an explicit timeout, bounded concurrency/queue depth, and a defined degradation path when saturated.

---

## 4. Step-by-Step Flow (End-to-End Production Checklist)

### Tier 1: Edge (DNS, Anycast, CDN, WAF)
- [ ] **Origin Concealment:** Origin firewall/Security Group drops all ingress except CDN IP ranges or mTLS edge tunnels.
- [ ] **SYN Cookies & L3/L4 Protection:** Enabled at edge/load balancer to survive `100k+ SYN/s` floods statelessly.
- [ ] **Cache Key Normalization:** Strip tracking/unknown query params (`utm_*`, `fbclid`, random cache-busters) from CDN cache keys.
- [ ] **Stale-While-Error / Stale-While-Revalidate:** Serve stale CDN objects (`max-stale=300`) if origin returns `5xx` or times out.
- [ ] **WAF Rate Limits & Bot Challenges:** Per-IP/JA4 rate limits and 1-click "Under Attack" JS/Turnstile challenge ready.

### Tier 2: App & API Gateway
- [ ] **Timeouts Everywhere:** Every outbound HTTP/gRPC/DB call has explicit connect (`<= 500 ms`) and read (`<= 2 s`) timeouts—zero infinite defaults.
- [ ] **Bounded Retries with Jitter + Retry Budget:** Max `1–2` retries with full jitter; enforce a **retry budget** (`<= 10%` of total requests) so retries never cause a `3x–10x` storm.
- [ ] **Priority Load Shedding & Concurrency Limits:** Gateway/sidecar (Envoy) enforces `max_connections` and sheds P2/P3 endpoints (`429`/`503`) before P0 checkout/auth degrades.
- [ ] **Idempotency Keys:** All mutating `POST` endpoints (payments, orders) require client `Idempotency-Key` headers to make safe retries possible.
- [ ] **Health-Check Separation:** `/healthz` (liveness) checks local process only; never fail liveness on slow downstream DBs (causes K8s crash-loop storms).

### Tier 3: Cache (Redis 8 / Valkey / Memcached)
- [ ] **Stampede Protection (Singleflight + Jittered TTL):** Coalesce concurrent cache misses for the same key and add `±15%` TTL jitter to prevent synchronized expiration.
- [ ] **Hot-Key Mitigation:** Local L1 in-process cache (`1–5 s` TTL) in app pods for ultra-hot keys (`> 10k RPS`) so Redis shards don't melt.
- [ ] **Strict Memory & Eviction Policy:** `maxmemory-policy allkeys-lru` (or `volatile-lru`) configured; never block writes on OOM for pure caches.
- [ ] **Fail-Open vs. Fail-Closed Defined:** Decide per key whether cache outage falls back to rate-limited DB or returns degraded response.

### Tier 4: Queue (Kafka 4.0 / SQS / RabbitMQ)
- [ ] **Bounded Queues & Backpressure:** Every in-memory and broker queue has a max depth/retention cap; reject new non-critical jobs (`429`) when lag exceeds SLA.
- [ ] **Consumer Concurrency Caps & Pacing:** Consumers bound concurrent DB writes so a drained backlog doesn't DDoS the database after recovery.
- [ ] **Dead-Letter Queue (DLQ) & Poison-Pill Isolation:** Malformed messages route to a DLQ after `N` attempts instead of stalling a partition.

### Tier 5: Database (PostgreSQL 18 / MySQL / Vitess / ScyllaDB)
- [ ] **Connection Pooling Proxy:** `PgBouncer` (transaction mode) or `Vitess VTTablet` caps active DB connections near `2 × CPU cores`.
- [ ] **Query & Lock Timeouts:** `statement_timeout` (`500 ms–2 s`) and `lock_timeout` (`100 ms`) enforced on all app roles.
- [ ] **Lag-Aware Read Replicas:** Non-critical reads stay on replicas; never auto-fallback bulk reads to primary when replicas lag.
- [ ] **Hot-Partition Strategy:** Salted keys or write coalescing tested for any entity that can go viral.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

*(Illustrative capacity sanity check using Little's Law: `L = λ × W`)*

**Timeout & Concurrency Alignment Check:**
- Suppose `1x` = `2,000 RPS`, `10x` = `20,000 RPS`, `100x` = `200,000 RPS`.
- App tier has `100` pods, each with `200` worker slots (`20,000` total concurrent slots).
- **Normal (`W = 20 ms`):** `L = 2,000 × 0.02 = 40` concurrent slots (`0.2%` used).
- **10x Spike (`W = 50 ms`):** `L = 20,000 × 0.05 = 1,000` concurrent slots (`5%` used) — healthy if DB pooler absorbs it.
- **10x Spike + Slow Dependency (`W = 5 s` due to missing timeout!):** `L = 20,000 × 5 = 100,000` slots needed → exceeds `20,000` slots by **`5x`**, saturating all pods in `< 2 s`.
- **With Checklist Enforced (`timeout = 500 ms`, `CDN 80%` hit rate, `50%` P2/P3 shedding at `100x`):** Effective origin load at `100x` (`200k RPS`) drops to `20k RPS`; even if `W` degrades to `200 ms`, `L = 20,000 × 0.2 = 4,000` slots (`20%` of app capacity) — **zero collapse**.

---

## 6. Where It Breaks

1. **Checkbox Theater:** Checking boxes once at launch without automating drift detection (e.g., linting for missing timeouts in CI or running quarterly GameDays).
2. **Misaligned Timeout Hierarchy:** Setting `Edge timeout = 2 s` while `App timeout = 5 s` and `DB timeout = 10 s` causes the edge to drop connections and trigger client retries while the DB keeps executing orphaned queries! Always enforce `Edge > App > DB`.
3. **Unchecked Third-Party Dependencies:** Your 5 tiers are hardened, but a synchronous call to a tax/fraud/LLM API without a circuit breaker blocks all app workers during a spike.

---

## 7. Variants & Combining with Other Patterns

- **Production Readiness Review (PRR):** Google SRE's formal gate requiring services to pass a spike/reliability checklist before receiving production traffic or dedicated SRE support.
- **Combine with Automated Policy-as-Code:** Use OPA/Conftest or Envoy config linters in CI to reject PRs that introduce unbounded retries, missing timeouts, or unpooled DB strings.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Google SRE Production Readiness Review (PRR) (Google SRE Book, Ch. 33):** Google requires every new service to pass a structured reliability, capacity, timeout, and overload-handling review before launch (`https://sre.google/sre-book/`).
- **DOCUMENTED — AWS Well-Architected Reliability Pillar (AWS Docs):** Provides explicit checklists for load shedding, exponential backoff with jitter, connection pooling, and multi-AZ/cell isolation.
- **INFERRED:** In postmortems across the industry, the top three missed checklist items during `10x–100x` spikes are: (1) missing client/DB timeouts, (2) unbounded retry storms without jitter, and (3) unpooled DB connections during HPA scale-out.
- **OUR DESIGN:** Run this 20-item checklist as a mandatory PRR before any major launch or peak event, and verify at least the timeout, pooling, and shedding items via automated Chaos/load tests quarterly.

---

## 9. Interview Questions

<details>
<summary>1. Why must `/healthz` (liveness) never depend on downstream database connectivity?</summary>

If the database slows down briefly during a `10x` spike and `/healthz` queries the DB and times out, Kubernetes marks every healthy app pod as dead and restarts them simultaneously. When pods boot back up, cold caches and simultaneous reconnects create a worse thundering herd—turning a 5-second DB hiccup into a 20-minute crash-loop outage.
</details>

<details>
<summary>2. How should timeouts be ordered across Edge, App, and Database?</summary>

Strictly decreasing from outer to inner: `Edge (e.g., 5 s) > App RPC (e.g., 2 s) > DB statement_timeout (e.g., 500 ms)`. If the outer layer times out before the inner layer, the user retries while the database is still wasting CPU on the abandoned query.
</details>

<details>
<summary>3. Why is a local L1 in-memory cache needed in front of Redis for extreme 100x spikes?</summary>

Even though Redis handles `100k+ OPS` per shard, a single hot key (e.g., homepage config or viral item) hashes to *one* Redis shard. At `100x` (`500k RPS`), that single shard saturates. A `1–2 second` in-process L1 cache in each app pod absorbs `99%` of those reads locally with zero network hops.
</details>

<details>
<summary>4. What is a "retry budget" and why is max_retries=3 dangerous at 100x?</summary>

If `100%` of requests fail and every client/service retries `3` times, load jumps `4x` (`100x` becomes `400x`). A retry budget (e.g., Envoy's `retry_budget: 20%`) caps total retries across a service to `20%` of active requests—preventing retry storms from locking an overloaded system into permanent collapse.
</details>

<details>
<summary>5. How do you prevent a recovered Kafka backlog from crashing your database?</summary>

Cap consumer concurrency and enforce a token-bucket rate limiter on the consumer worker pool so drained backlog messages are written to the DB at a steady, sustainable rate (e.g., `2,000 writes/sec`) rather than `50,000 writes/sec` all at once.
</details>

---

## 10. Further Reading
- [Google SRE Book — Lessons Learned & Production Readiness](https://sre.google/sre-book/table-of-contents/)
- [AWS Well-Architected Framework — Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)

---

**Navigation:** [Prev: Cost of Handling Peaks](./21-cost-of-handling-peaks.md) | [Module Index](./README.md) | [Next: Spike Playbooks](./23-spike-playbooks.md)
