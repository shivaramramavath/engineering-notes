# Webhook Delivery & Retry System (Classic System Design Problem)

> Design a multi-tenant, high-throughput outbound webhook delivery platform that guarantees at-least-once delivery, isolates slow/failing tenant endpoints ("noisy neighbors"), and prevents retry-storm thundering herds.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [System Design Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Project Patterns](../../06-project-patterns/README.md) |
| **Time to Read** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Storage Choices](#4-data-model--storage-choices)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & Abuse Prevention](#12-security--abuse-prevention)
13. [Observability & SLOs](#13-observability--slos)
14. [Cost & Efficiency](#14-cost--efficiency)
15. [Trade-Offs & Alternatives](#15-trade-offs--alternatives)
16. [Curveball Follow-Up Questions](#16-curveball-follow-up-questions)
17. [Strong vs Weak Interview Answer](#17-strong-vs-weak-interview-answer)
18. [Further Reading](#18-further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
- **Subscription Management:** Tenants register HTTPS webhook URLs, event-type filters (`invoice.paid`, `order.shipped`), and signing secrets.
- **Reliable Delivery:** At-least-once delivery with configurable exponential backoff + jitter retries (up to e.g. 24–72 hours) and a Dead-Letter Queue (DLQ) + manual replay API.
- **Noisy-Neighbor Isolation:** One tenant's slow (`30s` timeout) or `500`-returning endpoint must **never** stall deliveries for other tenants.
- **Security:** HMAC-SHA256 payload signatures (`X-Signature-256`) with timestamp replay protection, plus **SSRF protection** (block private/metadata IPs).

### Non-Functional Requirements
- **Throughput:** Tens to hundreds of thousands of outbound deliveries/sec.
- **Delivery Latency:** p99 `< 1–2 seconds` for healthy endpoints.
- **Availability:** `99.99%` event ingestion availability (accept events even if downstream tenant endpoints are down).

---

## 2. Capacity Estimation (Worked Math)

### Assumptions (Illustrative)
- **Tenants:** 100,000 active tenants.
- **Volume:** 2B webhook events/day.
- **Peak Factor:** 5x.
- **Average Payload:** 2 KB.

### Worked Math
- **Average Delivery QPS:**
  $$\frac{2 \times 10^9}{86{,}400\text{ s}} \approx 23{,}148\text{ webhooks/s}$$
- **Peak Delivery QPS (5x):**
  $$23{,}148 \times 5 \approx 115{,}741\text{ webhooks/s}$$
  - **10x Spike:** $\approx 1.16\text{M/s}$; **100x Spike:** $\approx 11.57\text{M/s}$.
- **Peak Bandwidth:**
  $$115{,}741 \times 2\text{ KB} \times 8 \approx 1.90\text{ Gbps}$$
- **Simulation (illustrative):** Simulating a 10,000-failure outage burst in 1 second:
  - **Fixed 10s backoff:** All 10,000 retries fire in the exact same 1-second bucket (**10,000/sec spike**, recreating the outage).
  - **Full-Jitter Exponential Backoff** (`uniform(0, 10s)`): Peak retry rate drops to **1,052/sec** (~9.5x reduction on attempt 1, and spreads exponentially further on attempts 2–5).

---

## 3. API Design

```text
POST /v1/webhooks/endpoints
Body: { "url": "https://api.tenant.com/hooks", "events": ["payment.succeeded"], "max_rps": 500 }
Response: 201 Created { "endpoint_id": "ep_88", "secret": "whsec_..." }

POST /v1/webhooks/events (Internal Producer)
Body: { "tenant_id": "t_1", "event_id": "evt_991", "type": "payment.succeeded", "data": { ... } }
Response: 202 Accepted

POST /v1/webhooks/endpoints/{endpoint_id}/replay
Body: { "from_ts": 1765700000, "to_ts": 1765800000 }
Response: 202 Accepted { "queued_events": 1420 }
```

---

## 4. Data Model & Storage Choices

| Component | Storage Choice | Why |
| :--- | :--- | :--- |
| **Endpoint Configs** | PostgreSQL 18 + Redis Cache | ACID updates for URLs/secrets; Redis caches hot routing rules. |
| **Fast Delivery Queue** | Apache Kafka 4.0 (KRaft) | Durable, high-throughput stream for first-attempt deliveries. |
| **Scheduled Retry Store** | Tiered Delay Queues (Kafka retry topics + Redis ZSET / ScyllaDB) | Fixed delay buckets (`10s, 1m, 5m, 30m, 2h`) or time-bucketed DB polling avoid blocking Kafka consumers. |
| **Delivery Attempt Logs & DLQ** | ClickHouse / ScyllaDB | High-write-throughput append logs for tenant debugging ("Why did my webhook fail?") + DLQ replay. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    PROD["Internal Services"] -->|"1. Emit Event"| ING["Ingest API"]
    ING -->|"2. Publish"| KAFKA["Kafka: fast_deliver"]
    KAFKA --> DISP["Dispatcher Workers (Per-Tenant Rate Limit + CB)"]
    DISP -->|"3. HTTP POST (5s timeout)"| TENANT["Tenant HTTPS Endpoints"]
    DISP -->|"4a. 2xx Success"| LOG["Attempt Log (ClickHouse)"]
    DISP -->|"4b. 4xx/5xx/Timeout"| RETRY["Delay / Retry Scheduler (Exp Backoff + Jitter)"]
    RETRY -->|"Due"| KAFKA_R["Kafka: retry_deliver"]
    KAFKA_R --> DISP
    RETRY -->|"Max Retries Exhausted"| DLQ["DLQ (ScyllaDB / S3)"]
```

**Legend:**
- **Fast Lane vs. Retry Lane:** `fast_deliver` never shares threads/partitions with slow retries.
- **Circuit Breaker + Per-Tenant Rate Limiter:** Inside Dispatcher Workers, unhealthy endpoints trip open and route straight to `RETRY` without wasting HTTP connection pools.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Noisy-Neighbor Isolation (The #1 Operational Problem)
If 1,000 tenants share a single worker pool and Tenant A's endpoint hangs for 30 seconds:
1. **Strict Short Timeouts:** Connect timeout `2s`, total request timeout `5s`.
2. **Per-Tenant Circuit Breaker (CB):** Track sliding-window failure rate per `endpoint_id` in Redis/local state. If `failures > 50%` over 20 requests, trip CB **OPEN** for 60s. New events for Tenant A immediately schedule into `RETRY` (`+60s + jitter`) in `< 1 ms` without opening a TCP socket!
3. **Per-Tenant Concurrency & Rate Caps:** Enforce max in-flight requests (e.g., 50 concurrent connections) and tenant `max_rps` via a distributed token bucket, plus **dedicated/isolated worker pools** for Tier-1 vs. Free-tier tenants.

### 6.2 Tiered Delay Queues + Full Jitter
Kafka doesn't natively support arbitrary per-message sleep. Two clean patterns:
- **Kafka Delay Topics + Jitter:** Use fixed-delay topics (`retry_10s`, `retry_1m`, `retry_10m`, `retry_1h`) where consumers pause until `now >= deliver_at`. Add random jitter (`±20%`) to `deliver_at` so a single outage doesn't wake up simultaneously.
- **Time-Bucketed DB (ScyllaDB/PostgreSQL partitions):** Partition by `bucket_minute` (`deliver_at // 60`). Pollers scan only the *current* minute's partition, keeping queries $O(\text{due items})$ instead of scanning billions of future rows.

### 6.3 Idempotency & Ordering
- **Idempotency:** Every webhook includes a stable `X-Webhook-Id: evt_991` header so tenants can deduplicate retries.
- **Ordering:** Strict global ordering across retries is an anti-pattern (one failed event blocks all subsequent events for that tenant—Head-of-Line blocking). Default to **best-effort ordering**; offer optional per-`entity_id` ordering only if explicitly requested.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x (116k/s):** 64 Kafka partitions, ~100 stateless Go/Rust dispatcher workers (async I/O `epoll`/`kqueue` handles 5k+ concurrent sockets/node).
- **10x (1.16M/s):** Shard `retry_deliver` and `fast_deliver` across multiple Kafka clusters; offload tenant delivery logs to batched ClickHouse inserts.
- **100x (11.6M/s):** Regionalize dispatchers; deploy **connection-pooling egress proxies** (HTTP/2 multiplexing where supported by tenant) and aggressive **batch webhook delivery** (send 50 events in one HTTP POST array for high-volume enterprise tenants).
- **Multi-Region:** Deliver from the region closest to the tenant's endpoint (or data-residency region) to minimize TLS handshake + RTT overhead.

---

## 8. Bottlenecks & Hot Spots

1. **DNS & TLS Handshake Overhead:** At 116k req/s, fresh TCP+TLS handshakes burn massive CPU. **Fix:** Maintain warm HTTP/1.1 & HTTP/2 keep-alive connection pools per `endpoint_id` and cache DNS lookups locally (respecting TTL).
2. **Mega-Tenant Burst:** One tenant generates 50% of all events during a flash sale. **Fix:** Per-tenant queue/partitioning or dynamic fair-queuing (Weighted Fair Queuing) so mega-tenants don't starve small tenants' SLAs.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x–100x Tenant Outage (Retry Storm):** When a major tenant (e.g., Shopify/Stripe-scale consumer) goes down for 10 minutes, millions of events fail and enter retries.
  - **Circuit Breaker** trips in `< 5s`, stopping socket exhaustion.
  - **Full-Jitter Exponential Backoff** spreads retries smoothly.
  - **Recovery Ramp-Up:** When CB moves to `HALF-OPEN`, allow only 1–5 probe req/s; ramp up gradually (`10% -> 25% -> 100%`) so we don't DDoS the tenant the instant they recover!
- **Graceful Degradation:** Pause non-critical `debug` attempt-body logging; prioritize `payment`/`security` webhooks over `analytics` webhooks.

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Tenant Endpoint Hangs (30s)** | Without isolation: all workers | Socket timeout / CB | `5s` timeout + per-tenant CB trips **OPEN**; zero impact on other tenants. |
| **Dispatcher Pod OOM/Crash** | In-flight webhooks | Consumer rebalance | Kafka commits offsets *only after* `2xx` or durable `RETRY` enqueue $\rightarrow$ at-least-once preserved. |
| **Retry Store Lag** | Delayed retries | Due-bucket lag metric | KEDA scales retry pollers; shed low-priority event types if lag > 10m. |

---

## 11. Consistency & Correctness Choices

- **At-Least-Once Delivery:** Guaranteed by committing Kafka offsets only after durable `2xx` or durable handoff to the Retry/DLQ store.
- **Exactly-Once Processing:** Achieved cooperatively via `X-Webhook-Id` idempotency keys on the receiver side.

---

## 12. Security & Abuse Prevention

- **SSRF (Server-Side Request Forgery) Defense:** A malicious tenant registers `http://169.254.169.254/latest/meta-data/` or `http://10.0.0.1/`. **Fix:** Resolve DNS in a custom dialer/egress proxy, verify the resolved IP is *not* in RFC1918/link-local/loopback/CGNAT ranges *immediately before connecting* (preventing DNS rebinding), and disable HTTP redirects (`301/302`).
- **HMAC-SHA256 Signing:** Sign `timestamp + "." + raw_body` with the tenant's secret so receivers verify authenticity and reject timestamps older than 5 minutes.

---

## 13. Observability & SLOs

- **SLOs:** Ingest availability `99.99%`, Healthy-endpoint delivery p99 `< 2 s`, Zero cross-tenant head-of-line blocking.
- **Key Metrics:** Delivery success rate, CB open count, retry queue depth, DNS/TLS handshake latency, DLQ rate.

---

## 14. Cost & Efficiency

- **Egress Proxy & Keep-Alive Pooling:** Cuts TLS handshake CPU by 70–90%.
- **Batching Option:** Enterprise tenants opting into batched webhooks (`50 events/POST`) reduce HTTP overhead by 50x.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Ordering** | Best-effort (parallel) | Strict FIFO per tenant | Massive throughput & no HoL blocking vs. tenant must handle out-of-order timestamps. |
| **Retry Scheduling** | Time-bucketed DB / Delay Topics | Single Redis ZSET | Horizontal scalability beyond 1 node's RAM vs. slightly coarser (~1s) retry precision. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you prevent a tenant from using your webhook system to DDoS a third-party website?</summary>

Require **endpoint ownership verification** (challenge-response handshake on registration, like Slack's `url_verification` challenge), enforce per-endpoint `max_rps` caps, and auto-disable endpoints after sustained `4xx/5xx` failures (e.g., 72h continuous failure).

</details>

<details>
<summary>2. What if a tenant's endpoint returns `302 Found` redirecting to `http://127.0.0.1:8080/admin`?</summary>

**Never follow HTTP redirects** on outbound webhooks. Treat `3xx` responses as delivery failures (or permanent `4xx`-style config errors) so attackers cannot bypass SSRF IP checks via an open redirect.

</details>

<details>
<summary>3. How do you rotate webhook signing secrets without breaking in-flight deliveries?</summary>

Support **dual-secret grace periods** (24h): sign payloads with *both* the old and new secrets (`X-Signature-256: v1=...,v1_prev=...`) during rotation so tenants can deploy the new secret with zero downtime.

</details>

<details>
<summary>4. How do you handle a tenant that is slow (takes 4.5s per request) but still returns `200 OK`?</summary>

A `4.5s` endpoint won't trip an error-based circuit breaker, but it ties up worker sockets. Enforce **per-tenant max-concurrency** (e.g., 10 in-flight requests) and a **latency-based bulkhead / adaptive concurrency limit** so slow tenants naturally queue in their own isolated retry/overflow bucket.

</details>

<details>
<summary>5. Why not use AWS SQS / RabbitMQ directly for 100,000 tenants?</summary>

You *can* for moderate scale, but creating 100,000 separate SQS queues hits broker/API management limits, and a single shared SQS queue suffers from **noisy-neighbor visibility-timeout exhaustion**. Partitioned Kafka + per-tenant CB/bulkheads + time-bucketed retry store gives clean multi-tenant isolation at 100k+ tenants.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** *"Put webhooks in a queue, have workers HTTP POST them, and `sleep(backoff)` on failure."* (Workers block on `sleep`, slow tenants exhaust the thread pool, retries cause thundering herds, and SSRF is ignored.)
- **Strong Answer:** Isolates **fast lane vs. retry lane**, enforces **per-tenant circuit breakers + bulkheads + recovery ramp-up**, uses **full-jitter exponential backoff** over time-bucketed/delay queues, and secures egress with **SSRF-safe DNS-pinned dialers + no-redirect + HMAC-SHA256**.

---

## 18. Further Reading
- [AWS Architecture Blog — Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [Google SRE Book — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)

---

**Navigation:** [Prev: Feature Flag & Experimentation Platform](./26-feature-flag-and-experimentation-platform.md) | [Module Index](./README.md) | [Next: Distributed Cache Service](./28-distributed-cache-service.md)
