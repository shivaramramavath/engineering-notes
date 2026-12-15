# Feature Flag & Experimentation Platform (Classic System Design Problem)

> Design a low-latency, globally distributed feature flag and A/B experimentation platform supporting deterministic user bucketing, instant kill-switches, and high-throughput exposure telemetry without adding network latency to application hot paths.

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
- **Flag & Experiment Management:** Create/update boolean, multivariate, and percentage-rollout flags with targeting rules (e.g., `country == "US" AND plan == "pro"`).
- **Local SDK Evaluation:** Evaluate flags in-process in `< 1 ms` (never make a synchronous RPC per `isEnabled()` call!).
- **Real-Time Propagation (Kill-Switch):** Rule changes and emergency rollbacks propagate to all SDKs within `1–5 seconds`.
- **Deterministic Bucketing & Mutual Exclusion:** A user consistently gets the same variant across sessions/devices; conflicting experiments (e.g., two checkout UI tests) can share an orthogonal/mutually-exclusive layer.
- **Exposure & Metric Telemetry:** Log `(user_id, exp_id, variant, ts)` asynchronously and compute statistical significance + Sample Ratio Mismatch (SRM) alerts.

### Non-Functional Requirements
- **Evaluation Latency:** In-SDK `< 1 ms`; client bootstrap `/init` p99 `< 50 ms` from CDN edge.
- **Availability:** `99.999%` effective availability (SDKs must function with local cached/default rules even if the control plane is 100% down).
- **Scale:** 500M DAU, 25B flag evaluations/day, 10,000 active flags.

---

## 2. Capacity Estimation (Worked Math)

### Assumptions (Illustrative)
- **Active Users:** 500M DAU, 5 app sessions/day $\rightarrow$ **2.5B client bootstrap/init calls/day**.
- **Evaluations:** 50 evaluations/user/day $\rightarrow$ **25B exposure events/day**.
- **Compressed Ruleset Size:** 32 KB (10,000 flags, gzipped JSON/Protobuf).
- **Peak Factor:** 5x.

### Worked Math
- **Client Bootstrap QPS:**
  - Avg: $\frac{2.5 \times 10^9}{86{,}400} \approx 28{,}935\text{ QPS}$; Peak (5x): $\approx 144{,}676\text{ QPS}$.
  - Peak Bandwidth: $144{,}676 \times 32\text{ KB} \times 8 \approx 37.93\text{ Gbps}$ (absorbed almost entirely by **CDN Edge**!).
- **Exposure Telemetry QPS:**
  - Avg: $\frac{25 \times 10^9}{86{,}400} \approx 289{,}352\text{ events/s}$; Peak (5x): $\approx 1{,}446{,}759\text{ events/s}$ (batched by SDKs every 10–30s).
- **Simulation (illustrative):** Deterministic SHA-256 bucketing (`sha256("exp_checkout_v2:user_i") % 100`) across 100,000 simulated users with a 50/50 split produced **Control = 49,930 (49.93%)** and **Treatment = 50,070 (50.07%)**—well within normal binomial variance ($\chi^2 = 0.196, p = 0.66$, no SRM).

---

## 3. API Design

```text
# Client SDK Bootstrap (Evaluated at Edge / CDN)
POST /v1/sdk/init
Body: { "env_key": "prod_web", "user": { "id": "u_42", "country": "US", "tier": "pro" } }
Response: 200 OK { "flags": { "new_checkout": true, "btn_color": "green" }, "etag": "v991" }

# Server SDK Streaming Updates (SSE)
GET /v1/sdk/stream?env_key=prod_srv
Event: flag_patch -> { "flag": "new_checkout", "version": 992, "enabled": false }

# Async Exposure Batch
POST /v1/events/exposures
Body: { "exposures": [ { "user_id": "u_42", "flag": "new_checkout", "variant": "treatment", "ts": 1765800000 } ] }
```

---

## 4. Data Model & Storage Choices

| Component | Storage Choice | Why |
| :--- | :--- | :--- |
| **Control Plane (Rules & Audit)** | PostgreSQL 18 (Primary + Replicas) | Strong ACID consistency, versioned rule history, RBAC & approval workflows. |
| **Rule Distribution** | S3 + CDN + SSE Stream Gateway | Immutable versioned snapshots (`rules_v992.json.br`) served globally at edge; SSE pushes diffs in `< 2s`. |
| **Exposure & Metrics Pipeline** | Kafka 4.0 + Flink + ClickHouse | Joins exposures with conversion events; computes p-values, CUPED variance reduction, and SRM checks. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    PM["Admin UI / API"] -->|"1. Update Rule"| CP["Control Plane (PostgreSQL 18)"]
    CP -->|"2. Publish Snapshot + Diff"| S3["S3 / Object Store"]
    CP -->|"2b. Notify"| SSE["SSE Stream Gateway"]
    S3 -->|"3. Pull Snapshot"| CDN["Global CDN / Edge Workers"]
    SSE -->|"3b. Push Diff (< 2s)"| SRV["Server SDKs (Local Eval)"]
    CDN -->|"4. Evaluated Flags"| CLI["Mobile / Web Clients"]
    SRV -->|"5. Batched Exposures"| ING["Telemetry Ingest"]
    CLI -->|"5. Batched Exposures"| ING
    ING --> KAFKA["Kafka 4.0"] --> OLAP["Flink + ClickHouse (Stats & SRM)"]
```

**Legend:**
- **Server SDKs** hold the full ruleset in RAM and receive `< 2s` SSE diffs—zero network latency on `eval()`.
- **Client SDKs (Mobile/Web)** call `/sdk/init` at CDN Edge Workers (which evaluate targeting rules at the edge so proprietary rules/segments never leak to browsers).

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Deterministic Bucketing & Mutual Exclusion (Layers)
- **Hashing:** `bucket = hash(experiment_salt + ":" + unit_id) % 10000` (0.01% granularity). Including `experiment_salt` ensures two independent experiments assign users orthogonally (no correlation bias).
- **Mutual Exclusion (Layers):** Group conflicting experiments into a **Layer** with 10,000 buckets. `Exp A` owns buckets `[0..4999]`, `Exp B` owns `[5000..9999]`. Hash using `layer_salt` so a user lands in *at most one* experiment in that layer.
- **Sticky / Monotonic Rollouts:** When ramping `10% -> 25%`, keep the same hash and expand the threshold (`bucket < 1000` $\rightarrow$ `bucket < 2500`). Existing treatment users stay in treatment!

### 6.2 Sample Ratio Mismatch (SRM) Detection
If a 50/50 experiment observes `48,000` Control vs `52,000` Treatment, something is broken (e.g., treatment crashes before logging exposure, or bot traffic hits one variant).
- Run a continuous **Chi-Square goodness-of-fit test** in Flink/ClickHouse every 5 minutes. If $p < 0.001$, automatically alert and **auto-pause** the experiment.

### 6.3 Client-Side vs. Server-Side Security
Never ship sensitive targeting rules (e.g., `"vip_whale_users": ["u_1", "u_2"]` or unreleased feature names) to mobile/web clients. Evaluate rules in **CDN Edge Workers** (Cloudflare Workers / Fastly Compute) and return only the *resolved boolean/string map* for that specific user.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x (145k bootstrap/s, 1.4M exposures/s):** Global CDN absorbs `/init` (edge compute); 20 SSE gateway pods hold 50k persistent connections; 32 Kafka partitions for exposures.
- **10x (1.45M bootstrap/s, 14M exposures/s):**
  - Client SDKs cache evaluated flags in `localStorage`/disk with `ETag` and only refresh on app foreground.
  - **Exposure Sampling / Local Dedup:** SDKs deduplicate `(user_id, flag_id, variant)` in a local LRU cache for 1 hour—cutting exposure telemetry by 5x–10x!
- **100x:** Hierarchical SSE relay proxies (regional PoPs subscribe to control-plane updates and fan out to local server pods).
- **Multi-Region:** Control plane is single-primary (PostgreSQL) with multi-region read replicas; S3 + CDN + Edge Workers + Telemetry Ingest are active-active in all regions.

---

## 8. Bottlenecks & Hot Spots

1. **SSE Connection Storm on Deploy:** 50,000 server pods restarting simultaneously during a rollout reconnect to SSE gateways at once. **Fix:** Jittered exponential reconnect + fallback to CDN polling (`30s` interval).
2. **Large Segment Lists:** A targeting rule referencing a 1M-user `beta_testers` segment bloats the 32 KB ruleset to 20 MB. **Fix:** Store large segments separately in Redis/Edge KV or compile them into a **Roaring Bitmap / Bloom Filter** synced out-of-band.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x–100x App Launch Spike (e.g., Push Notification Blast):**
  - Edge CDN serves `/sdk/init` from local edge memory/KV without touching origin.
  - If Edge Workers are overwhelmed, clients immediately use **bundled local defaults** (compiled into the app binary) and retry `/init` asynchronously with jitter.
- **Telemetry Storm:** Exposure logging is **best-effort, non-blocking**. If Kafka lags, SDKs drop/sample exposures locally (keeping 100% of *critical* experiments, sampling 10% of low-priority ones) and never impact app latency.

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Control Plane DB Down** | Cannot edit flags | Health check fail | Read-only mode: CDN & SDKs continue serving last-known-good ruleset indefinitely (`99.999%` eval availability). |
| **SSE Gateway Crash** | Delayed `< 2s` push | Socket disconnect | Server SDKs reconnect with jitter and automatically fall back to CDN `ETag` polling every 15s. |
| **Bad Flag Rollout (Crash)** | App errors spike | Automated metric guardrails | **Auto-Kill-Switch:** Observability triggers webhook to Control Plane to revert flag to `0%` in `< 5s`. |

---

## 11. Consistency & Correctness Choices

- **Rule Edits:** Strong consistency in PostgreSQL; **eventual consistency (`1–5s`)** to SDKs.
- **Flag Version Pinning:** Within a single HTTP request, evaluate all flags against a consistent snapshot (or pass `flag_version` in context) so a user doesn't see half-old/half-new UI mid-request.

---

## 12. Security & Abuse Prevention

- **Signed Environment Keys:** Separate `client_key` (read-only evaluated flags) from `server_key` (full ruleset) and `admin_key` (mutations).
- **Two-Person Approval & Audit Log:** Production kill-switches and 100% rollouts require RBAC + immutable audit trail.

---

## 13. Observability & SLOs

- **SLOs:** SDK `eval()` p99 `< 1 ms`, Kill-switch propagation p99 `< 5 s`, Effective eval availability `99.999%`.
- **Key Metrics:** Rule propagation lag, SSE connected clients, SRM p-value alerts, SDK fallback-to-default rate.

---

## 14. Cost & Efficiency

- **Edge Evaluation + Local SDK Dedup** eliminates 95%+ of origin compute and telemetry ingestion costs.
- **CUPED (Controlled-Experiment Using Pre-Experiment Data)** reduces metric variance by ~30–50%, allowing experiments to reach statistical significance with fewer users and shorter runtimes.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Flag Evaluation** | Local SDK + Edge Workers | Central Flag Evaluation RPC | `< 1 ms` latency & `99.999%` resilience vs. `1–5s` eventual consistency on updates. |
| **Update Delivery** | SSE Push + CDN Polling Fallback | Pure Polling (60s) | `< 2s` kill-switch speed vs. maintaining persistent SSE connections. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you ensure a user who logs in mid-session (anonymous_id -> user_id) doesn't flip variants?</summary>

For pre-login experiments (e.g., onboarding), key the hash on `device_id` / `anonymous_id` and persist the assignment in a local cookie/storage, or only bucketing on `user_id` for post-login experiments. Never re-hash on `user_id` mid-funnel for an anonymous experiment.

</details>

<details>
<summary>2. What if a server-side microservice needs to evaluate a flag for 100 items in a loop, and each item could fire an exposure event?</summary>

SDKs must **deduplicate exposure events in memory** (e.g., `LRU(user_id, flag_id, variant)` with a 1-hour TTL) and flush aggregated counts/unique tuples in background batches every 10–30 seconds.

</details>

<details>
<summary>3. How do you prevent "peeking" (stopping an A/B test early as soon as p < 0.05) from inflating false positives?</summary>

Use **Sequential Testing** (always-valid p-values / mSPRT) instead of fixed-horizon t-tests in the experimentation UI, or lock the minimum sample size / duration (e.g., 7 days to capture weekday/weekend cycles) before declaring a winner.

</details>

<details>
<summary>4. What happens if two engineers accidentally edit the same flag at the same time?</summary>

Use **optimistic concurrency control** (`version` column in PostgreSQL: `UPDATE flags SET ... WHERE id = $1 AND version = $2`) and require diff review before publishing.

</details>

<details>
<summary>5. How do you test a new feature flag configuration before rolling it out to 500M users?</summary>

Support **environment isolation** (`dev -> staging -> prod`), **canary targeting** (`email endsWith "@company.com"` or `1%` internal ring), and **shadow/dry-run evaluation** to verify rule syntax and latency before any user sees the variant.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** *"Build a REST API `GET /isEnabled?user=u1&flag=f1` backed by Redis."* (Adds network hop to every `if` statement, single point of failure, no deterministic hashing or SRM checks.)
- **Strong Answer:** Advocates **local in-SDK evaluation** with **CDN + SSE diff streaming** (`< 2s` kill-switch), **Edge Workers** for client-side rule privacy, **SHA-256 salted bucketing + mutual-exclusion layers**, **local exposure dedup**, and **automated SRM + metric guardrails**.

---

## 18. Further Reading
- Kohavi et al., *Trustworthy Online Controlled Experiments* (Cambridge University Press, 2020).
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: Ad Click Aggregation & Fraud Detection](./25-ad-click-aggregation-and-fraud-detection.md) | [Module Index](./README.md) | [Next: Webhook Delivery & Retry System](./27-webhook-delivery-and-retry-system.md)
