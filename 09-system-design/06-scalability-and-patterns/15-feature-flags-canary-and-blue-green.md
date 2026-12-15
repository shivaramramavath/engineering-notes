# Feature Flags, Canary & Blue-Green Deployments (System Design Pattern)

> Decoupling code deployment from feature release and shifting live traffic safely so bad releases are caught at 1% blast radius—without collapsing under 10x–100x traffic spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Safe Delivery & Release Engineering |
| **Level** | Intermediate |
| **Prerequisites** | [14 — Edge Compute & Serverless at Scale](./14-edge-compute-and-serverless-at-scale.md), [11 — Cell-Based Architecture](./11-cell-based-architecture-and-shuffle-sharding.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow](#4-step-by-step-flow)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem
Shipping software to millions of users carries two distinct risks:
1. **Deployment Risk:** New binaries have memory leaks, bad queries, or crashes that only surface under production load.
2. **Feature/Blast-Radius Risk:** Rolling back a full binary deploy takes `5–15 minutes`—an eternity during a 10x traffic spike when a new feature is hammering the database.

We need mechanisms to **test in production on a tiny slice of traffic** (**Canary**), **switch environments instantaneously** (**Blue-Green**), and **kill-switch individual features in `< 1 second` without redeploying** (**Feature Flags**).

---

## 2. Forces & Constraints
- **Statistical Power vs. Speed (Canary):** Too little canary traffic takes hours to detect subtle `0.1% -> 0.2%` error regressions; too much canary traffic exposes too many users to a bad release.
- **2x Capacity Cost vs. Instant Rollback (Blue-Green):** Maintaining a full idle Green fleet doubles compute cost during rollout—and a cold Green cache can crash on cutover.
- **Flag Evaluation Latency:** Calling a remote Feature Flag API on every request adds network RTT and creates a global single point of failure.

---

## 3. The Pattern & Diagram

```mermaid
flowchart LR
    U[Live Traffic] --> LB[L7 Load Balancer / Ingress]
    LB -->|99% Traffic| B[Blue Fleet v1]
    LB -->|1% Canary| G[Green Fleet v2]
    FF[Flag Control Plane] -.->|SSE / Stream Ruleset| B
    FF -.->|SSE / Stream Ruleset| G
    G -->|Metrics: Error / p99| CA[Automated Canary Analyzer]
    CA -->|Rollback if p99/5xx Regress| LB
```

*Legend:* Traffic splits at the L7 Load Balancer (**Canary / Blue-Green**); **Feature Flag** rulesets stream asynchronously to in-memory SDKs inside every app instance.

---

## 4. Step-by-Step Flow
1. **Feature Flag Push (Zero-Hot-Path-Network):**
   - App pods hold the full flag ruleset in local RAM (`~100 KB`).
   - Flag evaluation runs locally in **`~100 ns`** using deterministic hashing (`hash(user_id + flag_key) % 100 < rollout_pct`).
   - Updates stream via **SSE / CDN polling** in `< 1–5s`—zero per-request network calls to the Flag Control Plane.
2. **Canary Rollout (`1% -> 5% -> 25% -> 100%`):**
   - Deploy `v2` to `1%` of pods (or route `1%` of traffic via Envoy/Istio).
   - Compare **Baseline (`v1`)** vs **Canary (`v2`)** on `5xx` rate, `p99` latency, CPU, and business KPIs.
   - Auto-abort and drain `v2` if thresholds breach.
3. **Blue-Green Cutover:**
   - Spin up full `Green` fleet alongside `Blue`, run smoke tests + cache warm-up, flip LB target group (`100%` to `Green`), and keep `Blue` warm for `15–30 min` for instant 1-click rollback.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### Feature Flag Scale Math
- At `100,000 RPS` with `20` flag checks per request: **`2,000,000` flag evaluations/sec**.
- Remote RPC evaluation would melt a central flag service (`2M RPS`!). Local in-memory SDKs across `1,000` pods require only `100 KB` ruleset pushes every `30s` = **`3.3 MB/s`** total control-plane bandwidth.

### Canary Statistical Power Math
Suppose baseline error rate is $p_1 = 0.1\%$ (`0.001`), and we want to detect a `2x` regression ($p_2 = 0.2\% = 0.002$) with **95% confidence** and **80% statistical power**:
- Required sample size per arm (two-proportion z-test): **`23,514` requests**.
- At `10,000` total RPS with a `1%` canary (`100 RPS` on canary): takes **`235.1 s` (`3.92 minutes`)** to reach statistical significance.
- At `100` total RPS with a `1%` canary (`1 RPS` on canary): takes **`23,514 s` (`6.53 hours`)**—meaning low-QPS services should use synthetic load or higher canary % (`10–25%`).

### Behaviour Under Unexpected Traffic (1x → 10x → 100x)
- **1x:** Canary runs quietly at `1%`; Blue-Green cutovers take seconds.
- **10x (Traffic Spike Mid-Deploy):** **Freeze deployments** automatically when error budgets or CPU thresholds spike. Feature flags act as **automated load-shedding kill switches** (e.g., turning off expensive ML recommendations or real-time analytics in `< 1s` to save 40% CPU).
- **100x (Flash Crowd):**
  - *Blue-Green Trap:* Flipping `100%` of `100x` traffic onto a **cold Green fleet** (empty JVM JIT, empty local caches, cold connection pools) triggers an instant latency spike and timeout cascade. **Mitigation:** Progressive shifting (`10% -> 25% -> 50% -> 100%`) or **shadow traffic mirroring** to warm Green before cutover.
  - *Flag Control Plane Outage:* If the Flag Control Plane is unreachable during a 100x spike, apps **fail safe** using their last-known-good local cached ruleset (or hardcoded safe defaults).

---

## 6. Where It Breaks
1. **Stateful / DB Schema Coupling in Blue-Green:** If `Green (v2)` drops a column that `Blue (v1)` still reads, instant rollback to `Blue` **crashes**! **Fix:** Always use backward-compatible **Expand-Contract** migrations ([16 — Zero-Downtime Schema Migrations](./16-zero-downtime-schema-migrations.md)).
2. **Flag Debt & Dead Branches:** Accumulating `500+` stale `if/else` flags bloats code and causes combinatorial bugs. **Fix:** Enforce flag expiration dates and automated PR cleanup.
3. **Canary Metric Dilution:** Averaging errors across all endpoints hides a `50%` failure rate on `/checkout` if `/health` and `/feed` dominate traffic. **Fix:** Evaluate canary health **per critical route**.

---

## 7. Variants & Combining with Other Patterns
- **Traffic Shadowing (Dark Launching):** Mirror a copy of live `Blue` requests asynchronously to `Green` (discarding `Green`'s responses) to warm caches and test `v2` under real `10x` load with **zero user impact**.
- **Ring / Wave Deployments:** Combine Canary with **Cells** ([11 — Cell-Based Architecture](./11-cell-based-architecture-and-shuffle-sharding.md)): deploy to internal employees -> Cell 1 (`1%`) -> `10%` -> `100%`.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED — Netflix Kayenta (Automated Canary Analysis):** Netflix open-sourced **Kayenta** (with Google) to run automated statistical comparisons (Mann-Whitney U test) between baseline and canary clusters on hundreds of metrics before promoting a release (Netflix Tech Blog).
- **DOCUMENTED — Facebook / Meta Gatekeeper:** Meta documented using **Gatekeeper** (feature flag control plane) to decouple code pushes from launches and instantly disable expensive features during load spikes.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Compare Blue-Green and Canary deployments.</summary>

- **Concise Answer:** **Blue-Green** runs two full environments and switches `100%` of traffic at once (instant rollback, 2x peak compute cost); **Canary** shifts a small slice (`1–5%`) to `v2` first to validate metrics before rolling out to `100%` (tiny blast radius, slower full rollout).
- **Go Deeper:** In Kubernetes, Canary is often implemented via weighted Ingress/Envoy routing or progressive Pod replacement, whereas Blue-Green swaps the Service selector or ALB target group.
- **Common Trap:** Thinking Blue-Green automatically protects against DB schema incompatibilities—it doesn't unless migrations are backward-compatible.
</details>

<details>
<summary>2. [Intermediate] Why should Feature Flag evaluation happen in-memory via an SDK rather than an HTTP call per request?</summary>

- **Concise Answer:** An HTTP call per request adds `5–50 ms` latency, couples app availability to the flag service, and turns `100k RPS` into millions of flag-service RPCs. Local in-memory evaluation takes `~100 ns` and survives flag-server outages.
- **Go Deeper:** The control plane pushes compact rule deltas over SSE/long-polling or CDN-cached JSON (`stale-while-revalidate`).
- **Common Trap:** Storing PII or giant user lists inside the global flag ruleset pushed to every pod—use consistent hashing on `user_id` for percentage rollouts and keep large segments in an edge KV store.
</details>

<details>
<summary>3. [Intermediate] How can Feature Flags act as an emergency reliability mechanism during a 10x traffic spike?</summary>

- **Concise Answer:** Pre-wired **operational kill-switch flags** let on-call engineers disable non-critical, expensive features (e.g., live recommendations, complex search facets, heavy analytics) in `< 1s` without a deploy, freeing CPU/DB capacity for core checkout/login.
- **Go Deeper:** Pair kill-switches with automated circuit breakers so graceful degradation triggers automatically before humans even wake up.
- **Common Trap:** Relying on a code rollback during a spike—rebuilding and rolling out a binary takes minutes while the DB is already melting.
</details>

<details>
<summary>4. [Advanced] Why does a 1% Canary fail to catch a bug on a low-QPS endpoint (e.g., 10 RPS total) within 10 minutes?</summary>

- **Concise Answer:** At `10 RPS` total, `1%` is `0.1 RPS` (`60` requests in 10 minutes)—far too few samples to distinguish a `0.1% -> 0.5%` error regression from random noise.
- **Go Deeper:** Use **synthetic canary traffic**, **traffic shadowing** (mirroring `100%` of reads), or **dogfooding** (internal employees + beta opt-in users) before relying on statistical canary gates.
- **Common Trap:** Setting a 5-minute canary timer on a low-traffic service and assuming "green after 5 min" means bug-free.
</details>

---

## 10. Further Reading
- [Netflix Tech Blog — Automated Canary Analysis with Kayenta](https://netflixtechblog.com/)
- [Martin Fowler — Feature Toggles (Managing Feature Flags)](https://martinfowler.com/articles/feature-toggles.html)
- [Martin Fowler — Blue-Green Deployment](https://martinfowler.com/bliki/BlueGreenDeployment.html)

---

**Navigation:** [Prev: 14 — Edge Compute & Serverless at Scale](./14-edge-compute-and-serverless-at-scale.md) | [Module Index](./README.md) | [Next: 16 — Zero-Downtime Schema Migrations](./16-zero-downtime-schema-migrations.md)
