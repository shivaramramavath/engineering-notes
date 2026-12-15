# Deployment Strategies & Rollbacks

> Shipping code continuously with **minimal blast radius**, statistically valid **canary verification**, zero-downtime **database migrations**, and **sub-minute rollbacks**—even during peak traffic.

| Metadata | Value |
| :--- | :--- |
| **Category** | Security & Operations |
| **Level** | Intermediate |
| **Prerequisites** | [`08-alerting-runbooks-and-incident-management.md`](./08-alerting-runbooks-and-incident-management.md), [`../07-reliability-and-unexpected-traffic/12-graceful-degradation.md`](../07-reliability-and-unexpected-traffic/12-graceful-degradation.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Deployment Strategy:** How new software versions replace old versions in production (**Rolling Update**, **Blue-Green**, **Canary**, **Feature Flags**, **Shadow/Dark Launch**).
- **Rollback:** Immediately reverting traffic or code to the last known-good version when SLOs/error budgets degrade—**without** waiting for a 20-minute CI rebuild.
- **Why it exists:** Most production outages are triggered by **changes** (bad deploys, config pushes, schema migrations). Safe progressive delivery caps the blast radius to 1% of traffic and catches regressions automatically before 100% of users are hit.

---

## 2. Intuition & Mental Model
- **Big-Bang / In-Place Deploy = Swapping an Airplane Engine Mid-Flight:** Zero safety net; if it fails, everyone goes down.
- **Canary Deploy = Coal Miner's Canary:** Send 1%–5% of real traffic to the new version while keeping a **baseline** pod running the old version side-by-side. Compare error rates & p99 latency; promote only if healthy, otherwise auto-abort in seconds.
- **Core Invariant:** **Every deployment and database schema change must be backward-compatible with `N-1`** so an instant rollback never crashes old pods.

---

## 3. How It Works Inside
1. **Progressive Traffic Shifting (Canary + Baseline):**
   - Route **1% -> 5% -> 25% -> 100%** via Envoy/ALB/Argo Rollouts.
   - Automated Canary Analysis (ACA, e.g., Kayenta) compares **Canary** vs. **Baseline** (same age, same cache warmth—never compare a cold canary pod against warm production pods!).
2. **Feature Flags (Decoupling Deploy from Release):**
   - Ship code dark behind a flag; ramp `0% -> 1% -> 100%` in **milliseconds** via a config push—and kill-switch back to `0%` in < 1 second without redeploying pods.
3. **Zero-Downtime DB Migrations (Expand-and-Contract):**
   - *Expand:* Add nullable new column `v2` (old code ignores it; new code dual-writes `v1` + `v2`).
   - *Backfill:* Async batch job fills old rows.
   - *Switch & Contract:* Read from `v2`; once old `N-1` code is fully retired and rollback window passes, drop `v1`.

```mermaid
flowchart LR
    LB[Ingress / Envoy] -->|95%| PROD[v1 Production]
    LB -->|2.5%| BASE[v1 Baseline]
    LB -->|2.5%| CAN[v2 Canary]
    BASE --> ACA[Canary Analyzer]
    CAN --> ACA
    ACA -->|Pass| PROM[Promote 25% -> 100%]
    ACA -->|Fail SLO| RB[Instant Rollback to v1]
```
*Legend: Comparing `v2 Canary` against a fresh `v1 Baseline` eliminates cold-cache and pod-age bias.*

---

## 4. Worked Math / Estimation / Simulation
From `E:\Learning\SD-scratch\module08_math.py`:

### Canary Statistical Sample Size Math
Suppose your baseline error rate is $p_1 = 0.1\%$ (`0.001`), and you want your canary check to detect a $+0.5\%$ regression ($p_2 = 0.6\% = 0.006$) with **95% confidence** ($Z_\alpha = 1.96$) and **80% statistical power** ($Z_\beta = 0.84$):
$$n = \frac{(Z_\alpha + Z_\beta)^2 \cdot \left(p_1(1 - p_1) + p_2(1 - p_2)\right)}{(p_2 - p_1)^2} = \frac{(1.96 + 0.84)^2 \cdot (0.000999 + 0.005964)}{0.005^2} \approx \mathbf{2{,}184\text{ requests per cohort}}$$
- **At 50,000 RPS (1% canary = 500 RPS):** You collect 2,184 requests in just **~4.4 seconds**!
- **At a low-traffic service (10 RPS, 1% canary = 0.1 RPS):** You would need **6+ hours** to collect 2,184 requests—so low-traffic services need a larger canary slice (e.g., 10%–20%) or synthetic smoke tests.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
| Load Tier | Fleet / Traffic | Bottleneck | Architectural Adaptation |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 100 pods, 50k RPS | Rolling updates with `maxUnavailable: 25%` shrink capacity by 25%. | Use `maxUnavailable: 0, maxSurge: 25%` so capacity never dips. |
| **10x (Spike)** | 1,000 pods, 500k RPS | **Deploy During Spike Trap:** Rolling 250 pods concurrently triggers cold-cache misses, JVM/JIT warmup stalls, and DB connection storms! | **Freeze non-emergency deploys** during known spikes; use **warm-up / slow-start** load balancing on new pods. |
| **100x (Extreme)** | 10,000 pods, 5M RPS | Global simultaneous rollout risks 100% global outage; Blue-Green costs 2x fleet (20,000 pods!). | **Cell/Ring-Based Deployment** (Canary cell -> 1 region -> 50% regions -> 100% regions) with automated SLO bake times between rings. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Rollback Blocked by DB Migration** | Rollback to `v1` crashes immediately with `UnknownColumn` or `NOT NULL` errors. | Destructive `DROP COLUMN` or `RENAME` ran in the same deploy as code. | Strictly enforce **Expand-and-Contract**; never drop/rename columns until `N-1` is completely gone. |
| **Rolling Update Capacity Collapse** | Service starts healthy at 75% CPU, then melts down mid-deploy. | `maxUnavailable: 25%` removes capacity during a traffic spike, pushing remaining pods > 100% CPU. | Set `maxUnavailable: 0` (surge first, drain old pods gracefully with `preStop` sleep + `SIGTERM`). |
| **Blue-Green Connection / Cache Shock** | Switching 100% traffic to Green causes 500s for 60 seconds. | Green pods have cold L1 caches, cold JIT, and unpooled DB connections. | **Pre-warm** Green via shadow traffic or gradual **weighted traffic ramp** (1% -> 10% -> 50% -> 100%). |
| **Bad Config Push (No Canary)** | Feature-flag or YAML config typo takes down all regions simultaneously! | Config pushes bypass CI/CD canary rings and hit 100% of pods at once. | Treat **config & feature-flag changes as deployments**—roll out via progressive rings with automated rollback. |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Rolling Update (`maxSurge`)** | Zero extra steady-state infra cost; built into Kubernetes. | Old and new versions run concurrently (`N` & `N-1`); slower rollback. | Standard stateless microservices. |
| **Blue-Green** | Instant cutover and instant rollback (flip LB weight); zero version mixing. | Requires **2x compute capacity** during deploy; cold cache shock on switch. | Critical stateful/legacy apps or strict compliance cutovers. |
| **Canary + Automated Analysis** | Tiny blast radius (1%–5%); data-driven promotion; catches subtle p99/error bugs. | Requires mature observability + traffic-splitting proxy (Envoy/ALB). | High-traffic production services (10k+ RPS). |
| **Feature Flags (Kill Switches)** | Sub-second rollback without touching pods; decouples deploy from release. | Flag debt if stale flags aren't cleaned up; combinatorial testing complexity. | Risky new features, dark launches, graceful degradation switches. |

---

## 8. When to Use (and When NOT to Use)
- **Use Canary + Feature Flags** for high-traffic user-facing services where a 1% blast radius saves your 99.99% error budget.
- **Use Expand-and-Contract** for **every** relational database schema change in production.
- **Do NOT deploy during active traffic spikes or SEV1 incidents** (unless deploying the targeted fix)—rolling pods strips warm caches and steals CPU/connections right when the fleet needs headroom.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Compare Blue-Green, Rolling, and Canary deployments.</summary>

- **Concise Answer:** **Rolling** replaces pods incrementally (cheap, mixes versions); **Blue-Green** spins up a full duplicate environment and flips traffic (2x cost, instant rollback); **Canary** sends 1%–5% of traffic to `v2` and compares metrics before expanding.
- **Go Deeper:** At global scale, **Ring/Cell-based deployment** combines Canary + Blue-Green across isolated regional cells.
- **Common Trap:** Claiming Blue-Green has "zero risk" while forgetting that both Blue and Green usually share the same production database!
</details>

<details>
<summary>2. [Intermediate] How do you rename a column in a 10 TB production PostgreSQL table without downtime or breaking rollbacks?</summary>

- **Concise Answer:** Use **Expand-and-Contract**: (1) Add `new_col` (nullable), (2) deploy code that dual-writes `old_col` and `new_col`, (3) backfill old rows in throttled batches, (4) switch reads to `new_col`, (5) drop `old_col` in a later deploy.
- **Go Deeper:** Never run `ALTER TABLE ... ADD COLUMN ... DEFAULT` with a heavy lock on older DBs, and throttle backfill batches so replication lag stays under SLO.
- **Common Trap:** Running `ALTER TABLE RENAME COLUMN` in a migration script right before deploying `v2`—if `v2` has a bug, rolling back to `v1` fails immediately.
</details>

<details>
<summary>3. [Intermediate] Why should a Canary deployment compare `v2` against a dedicated `v1 Baseline` pod rather than the rest of the `v1` fleet?</summary>

- **Concise Answer:** Existing `v1` pods have warm caches, warm JIT/connections, and longer uptimes; comparing a brand-new `v2` pod against a brand-new `v1 Baseline` pod removes startup/cache bias.
- **Go Deeper:** Without a baseline pod, automated canary analyzers falsely flag normal JVM warmup latency on `v2` as a code regression.
- **Common Trap:** Comparing 1% canary pods directly against 99% long-running production pods.
</details>

<details>
<summary>4. [Advanced] Why do Kubernetes pods sometimes return 502/503s during a Rolling Update even when `maxUnavailable: 0`?</summary>

- **Concise Answer:** Because `kubelet` sends `SIGTERM` to the pod in parallel with removing its IP from `EndpointSlice` / Load Balancer targets; in-flight and newly arriving packets race for ~1–5 seconds!
- **Go Deeper:** Fix this with a **`preStop` hook (`sleep 5–10s`)** so the pod keeps accepting requests while LB propagation completes, then drains in-flight requests gracefully before exiting.
- **Common Trap:** Assuming `SIGTERM` only arrives *after* all load balancers have stopped sending traffic.
</details>

<details>
<summary>5. [Advanced] You rolled out a bad config change that bypassed code canarying and broke all 5 regions at once. How do you prevent this?</summary>

- **Concise Answer:** Treat **configuration and feature flags with the exact same progressive delivery pipeline** as code—validate schema in CI, roll out cell-by-cell/region-by-region with bake times, and keep an instant versioned rollback.
- **Go Deeper:** Many famous industry outages (CDNs, DNS, cloud control planes) were caused by global un-canaried config pushes, not application code bugs.
- **Common Trap:** Building a 10-stage canary pipeline for binaries while letting engineers edit global production feature flags with one click.
</details>

---

## 10. Further Reading
- [Google SRE Book — Reliable Releases & Canarying](https://sre.google/sre-book/release-engineering/)
- [Martin Fowler — Parallel Change (Expand and Contract)](https://martinfowler.com/bliki/ParallelChange.html)
- [Argo Rollouts — Canary & Blue-Green Progressive Delivery](https://argo-rollouts.readthedocs.io/)

---

**Navigation:** [Prev: 08 Alerting, Runbooks & Incident Management](./08-alerting-runbooks-and-incident-management.md) | [Module Index](./README.md) | [Next: Module 09 Case Studies](../09-case-studies-famous-applications/README.md)
