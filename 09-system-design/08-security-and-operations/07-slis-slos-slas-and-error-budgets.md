# SLIs, SLOs, SLAs & Error Budgets

> Turning "reliability" from an emotional argument between product and ops into an **exact engineering contract**—using **error budgets** to balance feature velocity against stability.

| Metadata | Value |
| :--- | :--- |
| **Category** | Security & Operations |
| **Level** | Intermediate |
| **Prerequisites** | [`05-observability-metrics-logs-traces.md`](./05-observability-metrics-logs-traces.md), [`../00-foundations/README.md`](../00-foundations/README.md) |
| **Time to Read** | 20–25 minutes |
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
- **SLI (Service Level Indicator):** A quantitative ratio measuring user-perceived health:
  $$\text{SLI} = \frac{\text{Good Events}}{\text{Valid Events}} \times 100\%$$
  *(e.g., % of valid HTTP requests returning non-5xx within 200 ms).*
- **SLO (Service Level Objective):** The internal target for an SLI over a rolling window (e.g., **99.9% over 30 days**).
- **SLA (Service Level Agreement):** An external legal/business contract with customers—almost always **looser** than the internal SLO (e.g., 99.5% SLA vs. 99.9% SLO)—with financial credits if breached.
- **Error Budget:** $100\% - \text{SLO}$ (e.g., **0.1%** allowed unreliability). If you haven't spent it, ship features fast; if it hits **0%**, freeze risky releases and invest in reliability.

---

## 2. Intuition & Mental Model
- **100% Reliability Is the Wrong Target:** Achieving 99.999% instead of 99.9% costs 10x–100x more in engineering and infra, slows releases to a crawl, and users can't even perceive it over flaky mobile networks.
- **Error Budget = Monthly Spending Allowance:** Every deployment, chaos experiment, and traffic spike spends a little budget. When the wallet is empty, the credit card is frozen until the next 30-day window (or reliability work pays it back).
- **Core Invariant:** **Measure SLIs as close to the user as possible** (edge/client), and **never** use `100%` as an SLO.

---

## 3. How It Works Inside
1. **Define Valid Events:** Exclude client errors (`4xx` like bad passwords or `429` rate limits) and synthetic health checks from the denominator—otherwise a buggy client can burn your error budget.
2. **Compute Rolling Window & Burn Rate:**
   $$\text{Burn Rate} = \frac{\text{Observed Error Rate}}{1 - \text{SLO}}$$
   A burn rate of **1.0x** exhausts the 30-day budget in exactly 30 days (**720 hours**); a burn rate of **14.4x** exhausts it in **50 hours**.
3. **Enforce Policy Automatically:** CI/CD deployment gates query the SLO platform—if remaining error budget $< 0\%$, non-emergency feature deploys are blocked until budget recovers.

```mermaid
flowchart LR
    REQ[Valid User Requests] -->|Good vs Bad| SLI[SLI Ratio]
    SLI -->|Compare vs Target| SLO[30-Day SLO 99.9%]
    SLO -->|Remaining > 0%| SHIP[Ship Features / Chaos Tests]
    SLO -->|Remaining <= 0%| FREEZE[Freeze Deploys / Reliability Sprint]
    SLO -->|Burn Rate > 14.4x| PAGE[Page On-Call]
```
*Legend: Error budget links user-facing reliability directly to engineering release velocity and alerting.*

---

## 4. Worked Math / Estimation / Simulation
From `E:\Learning\SD-scratch\module08_math.py` (30-day window = **43,200 minutes**; **50,000 RPS** baseline = **129,600,000,000** requests/30d):

| SLO Target | Error Budget (%) | Downtime Budget (30d) | Allowed Bad Requests (at 50k RPS) |
| :--- | :--- | :--- | :--- |
| **99.00%** | 1.00% | **432.00 mins** (7.2 hrs) | 1,296,000,000 |
| **99.90%** | 0.10% | **43.20 mins** | 129,600,000 |
| **99.95%** | 0.05% | **21.60 mins** | 64,800,000 |
| **99.99%** | 0.01% | **4.32 mins** (259 s) | 12,960,000 |

**Key Insight on Traffic Spikes:** Because SLIs are **request-based** (`Good / Valid`), a 10-minute outage during **10x peak traffic** burns **10x more error budget** than a 10-minute outage at 3 AM!

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
| Load Tier | Traffic | Impact on SLOs / Error Budgets | Architectural Adaptation |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 50k RPS | 43.2 min/month budget allows ~1–2 small incidents. | Single global availability + latency SLO per critical user journey. |
| **10x (Spike)** | 500k RPS | A 1-minute 503 storm during a 10x peak consumes **10 minutes' worth** of request-based error budget! | **Priority-based load shedding** (protect Tier-0 checkout/auth SLOs; shed Tier-2 recommendations). |
| **100x (Extreme)** | 5M RPS | Downstream dependencies fail; keeping 99.99% on all endpoints is impossible/prohibitive. | **Degrade gracefully** (serve stale cache / static fallback) so core availability SLI stays green while non-critical features shed cleanly. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **4xx / Bot Flood Burns SLO** | Pager fires for "SLO breach" even though servers are healthy. | `400/401/404` client errors included in `Bad Events`. | Exclude client `4xx` (except `429` if caused by your own under-provisioning) from SLI bad events. |
| **Silent Zero-Traffic Blindness** | Availability SLI reads `100%` while DNS/LB is completely down! | Users can't reach the edge, so `Valid Events = 0`. | Measure SLIs via **external synthetic probes** + edge load balancer metrics, not just app-pod metrics. |
| **Composite Dependency Trap** | Your service promises 99.99% SLO while calling a 99.9% third-party API synchronously. | Serial dependency ceiling: $0.999 \times 0.9999 < 0.999$. | Use **async queues, caching, or fallbacks** to decouple your Tier-0 SLO from lower-SLO dependencies. |
| **Toothless Error Budget** | Budget hits -500% every month and nothing changes. | Leadership ignores freeze policy; no executive buy-in. | Agree upfront on concrete consequences (e.g., 50% sprint capacity to reliability when budget < 0%). |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Request-Based SLI (`Good / Valid`)** | Reflects actual user pain during peak vs. off-peak traffic. | Can look skewed if a single batch client sends 50% of traffic. | Interactive APIs, web/mobile backends. |
| **Time-Based SLI (`Good Minutes / Total Minutes`)** | Simple; unaffected by traffic volume swings. | Treats 10x peak outages identically to 3 AM idle minutes. | Low-traffic internal tools or batch cron SLAs. |
| **Per-Tier / Per-Journey SLOs** | Focuses budget on what matters (Checkout = 99.99%, Search Suggestions = 99.5%). | More SLO definitions to maintain. | Multi-tier systems practicing graceful degradation. |

---

## 8. When to Use (and When NOT to Use)
- **Use 3–5 user-journey SLOs per service** (Availability, Latency p99, Freshness/Correctness).
- **Keep internal SLOs tighter than external SLAs** (e.g., 99.95% SLO vs. 99.9% SLA) so your team is alerted before breaching customer contracts.
- **Do NOT create 50 micro-SLOs per service** or measure internal CPU/RAM as an SLI—users don't care about your CPU%, only whether their request succeeded fast.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between an SLI, an SLO, and an SLA?</summary>

- **Concise Answer:** **SLI** is the metric (`Good / Valid` requests), **SLO** is your internal reliability goal (`99.9%` over 30d), and **SLA** is the external legal contract with penalties (`99.5%`).
- **Go Deeper:** Your SLO should always be stricter than your SLA so you have an operational buffer before owing customers refunds.
- **Common Trap:** Confusing internal infrastructure metrics (CPU < 70%) with user-facing SLIs.
</details>

<details>
<summary>2. [Intermediate] You have a 99.99% SLO, and your service synchronously calls a payment gateway with a 99.9% SLA. Is your SLO achievable?</summary>

- **Concise Answer:** No—two serial dependencies multiply their availability ($0.999 \times 0.9999 \approx 99.89\%$), so your ceiling is capped below 99.9%.
- **Go Deeper:** To hit 99.99%, you must either **multi-home** across two independent payment providers with automatic failover, or make the call **asynchronous** (accept order into a durable queue and process later).
- **Common Trap:** Promising 99.99% to users without auditing the SLOs of every synchronous downstream dependency.
</details>

<details>
<summary>3. [Intermediate] Why is a request-based error budget better than a time-based ("minutes of downtime") budget for a 10x-spiky consumer app?</summary>

- **Concise Answer:** A 5-minute outage during a 10x live event hurts 10x more users than 5 minutes at 4 AM; request-based budgets weight outages by actual user impact.
- **Go Deeper:** Conversely, if a single noisy tenant retries 100x, cap/deduplicate or use per-tenant SLIs so one tenant doesn't mask everyone else's experience.
- **Common Trap:** Measuring uptime only with a 1-minute ping probe, which misses partial 20% error-rate brownouts.
</details>

<details>
<summary>4. [Advanced] How does an Error Budget resolve the classic conflict between Product ("ship fast") and SRE ("don't touch anything")?</summary>

- **Concise Answer:** It creates an objective, agreed-upon **guardrail**: as long as error budget remains, Product can ship as fast as they want; once the budget is exhausted, SRE's freeze/reliability policy triggers automatically.
- **Go Deeper:** This also encourages **canarying and feature flags**, because smaller blast-radius deploys consume far less error budget when a bug slips through.
- **Common Trap:** Treating error budgets as a punishment rather than a **target to spend** on innovation and chaos testing.
</details>

<details>
<summary>5. [Advanced] During a 100x traffic spike, you shed 50% of non-critical recommendation traffic with `503`s so Checkout stays at 100%. How should your SLIs reflect this?</summary>

- **Concise Answer:** Checkout's Tier-0 SLI stays at 100%, while Recommendations' Tier-2 SLI has a looser SLO (e.g., 95% or graceful-fallback-counts-as-good) so intentional degradation doesn't falsely trigger Tier-0 pages.
- **Go Deeper:** If Recommendations falls back to a cached/default list and returns `200 OK` with a `Degraded: true` header, the user journey still succeeds.
- **Common Trap:** Applying one rigid 99.99% availability SLO across both critical payments and optional widgets.
</details>

---

## 10. Further Reading
- [Google SRE Book — Service Level Objectives (Ch. 4)](https://sre.google/sre-book/service-level-objectives/)
- [Google SRE Workbook — Implementing SLOs & Error Budget Policies](https://sre.google/workbook/implementing-slos/)

---

**Navigation:** [Prev: 06 Distributed Tracing & Context Propagation](./06-distributed-tracing-and-context-propagation.md) | [Module Index](./README.md) | [Next: 08 Alerting, Runbooks & Incident Management](./08-alerting-runbooks-and-incident-management.md)
