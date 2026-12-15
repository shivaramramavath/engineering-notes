# SLO, SLI, SLA, and Error Budgets

> Turning reliability from an emotional argument into an engineering control loop using Google SRE error budgets and multi-window burn-rate alerts.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations |
| **Level** | Intermediate |
| **Prerequisites** | [Availability, Reliability, Durability, and Nines](./06-availability-reliability-durability-and-nines.md) |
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
- **SLI (Service Level Indicator):** A carefully defined quantitative measure of service behavior—typically $\text{Good Events} / \text{Valid Events}$ (e.g., percentage of HTTP requests returning non-5xx within `200 ms`).
- **SLO (Service Level Objective):** The internal target value or range for an SLI over a rolling window (e.g., `99.9%` availability over a 30-day rolling window).
- **SLA (Service Level Agreement):** An external legal/business contract with users that specifies consequences (refunds, credits) if an SLO is missed. SLAs are almost always **looser** than internal SLOs (e.g., `99.9%` SLA backed by a `99.95%` internal SLO) to create a safety buffer.
- **Error Budget:** The allowable unreliability implied by the SLO:
  $$\text{Error Budget} = 1 - \text{SLO}$$
  It exists to align product velocity (shipping features) and reliability (stability) around a shared, objective number.

---

## 2. Intuition & Mental Model
Think of an **Error Budget as a monthly financial allowance**:
- If your SLO is `99.9%` over 30 days, you have `0.1%` (`43.2 minutes` of equivalent full outage) to "spend" on risky deploys, chaos tests, or unexpected incidents.
- **Budget remaining > 0:** Ship features fast.
- **Budget = 0:** Freeze non-emergency feature launches; all engineering effort shifts to reliability, rollbacks, and postmortems until the budget recovers.
- **Why 100% is the wrong target:** Pursuing 100% reliability freezes innovation completely, costs exponentially more, and users rarely notice the difference between `99.99%` and `100%` over noisy consumer networks.

---

## 3. How It Works Inside
Modern SRE alerting (from the [Google SRE Workbook](https://sre.google/workbook/alerting-on-slos/)) avoids paging on raw instantaneous error spikes or slow-draining averages. Instead, it uses **Multi-Window, Multi-Burn-Rate Alerts**:

```mermaid
flowchart LR
    M[SLI Metrics] --> B1[Fast Burn: 14.4x over 1h + 5m]
    M --> B2[Med Burn: 6x over 6h + 30m]
    M --> B3[Slow Burn: 1x over 72h]
    B1 -->|Page Now| P[On-Call Engineer]
    B2 -->|Page Now| P
    B3 -->|Ticket| T[Reliability Backlog]
```
*Legend: Burn rate measures how fast the 30-day error budget is being consumed. Fast burn pages immediately; slow burn files a ticket.*

### Burn Rate Definition
$$\text{Burn Rate} = \frac{\text{Observed Error Rate}}{1 - \text{SLO}}$$
- **Burn Rate = 1:** Consumes exactly **100%** of the 30-day budget in **30 days** (720 hours).
- **Burn Rate = 14.4:** Consumes 100% of the 30-day budget in `720 / 14.4 = 50 hours` (~2 days), or **2% of the budget in 1 hour**.

---

## 4. Worked Math / Estimation / Simulation

### Error Budget & Burn-Rate Math (99.9% 30-Day SLO)
- **Window:** $30\text{ days} = 720\text{ hours} = 43,200\text{ minutes}$
- **Error Budget:** $1 - 0.999 = 0.001$ (`0.1%`, or `43.2 minutes` of full outage, or `1,000` failed requests per `1,000,000` valid requests).

| Alert Tier | Burn Rate | Long Window | Short Gate Window | Budget Consumed | Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Critical (Fast)** | `14.4x` | `1 hour` | `5 min` | `2.0%` (`0.86 min` equiv) | **Page** immediately |
| **Critical (Medium)** | `6.0x` | `6 hours` | `30 min` | `5.0%` (`2.16 min` equiv) | **Page** immediately |
| **Warning (Slow)** | `3.0x` | `24 hours` | `2 hours` | `10.0%` (`4.32 min` equiv) | **Ticket** / Slack alert |
| **Watch (Chronic)** | `1.0x` | `72 hours` | `6 hours` | `10.0%` (`4.32 min` equiv) | **Ticket** (budget will exhaust before month-end) |

**Why the short gate window matters:** If a `14.4x` outage lasts 10 minutes and is fixed, the 1-hour rolling average stays above threshold for the next 50 minutes. Requiring *both* the 1-hour window **and** the 5-minute window to exceed `14.4x` automatically clears the alert 5 minutes after mitigation!

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Normal):** Error budget fluctuates around 0.5x–1.0x burn; minor deploy hiccups are absorbed safely.
- **10x (Peak / Viral):**
  - If an uncached path degrades to `10%` error rate (`100x` burn rate for a `99.9%` SLO), the **entire 30-day error budget is wiped out in `43.2 / 100 = 0.432 minutes` (~26 seconds)** during a 10x traffic spike—because request-based SLIs weight high-traffic minutes heavily!
  - Fast burn-rate alerts fire within 2–5 minutes, triggering automated load shedding or canary rollback.
- **100x (Flash Crowd / Attack):**
  - **Valid vs Invalid events:** Exclude `4xx` client abuse/rate-limited traffic (`429`) from the *availability* SLI if you are intentionally shedding malicious/bot traffic, OR track a separate "authenticated user goodput" SLI so DDoS spikes don't falsely exhaust your core engineering error budget.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Silent 200 OK failures** | SLO shows `100%` green while users complain | SLI only checks HTTP status, not payload validity or latency | Use composite SLIs (`status != 5xx AND latency < 200ms`) + synthetic probes |
| **Retry storm budget burn** | Error budget drains 3x–5x faster than actual outage | Aggressive client retries inflate both error numerator and total denominator | Exponential backoff + full jitter; track server-side vs client-side SLIs |
| **Alert fatigue / flapping** | Engineers ignore pages | Alerting on raw 1-minute error rate or single-window burn | Multi-window (`1h + 5m`, `6h + 30m`) burn-rate alerting |
| **Missing client-side perspective** | Server SLI is green during DNS/CDN outage | Metrics measured only inside origin pods | Combine server SLIs with Real User Monitoring (RUM) / external blackbox probes |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Time-Based SLI** (`up_min / total_min`) | Simple to explain | Treats 3 AM (10 QPS) same as 3 PM (10,000 QPS) | Infrastructure / single-tenant VMs |
| **Request-Based SLI** (`good_req / total_req`) | Weights peak traffic accurately | High-traffic spike burns budget in seconds | User-facing APIs & microservices |
| **Strict Error Budget Freeze** | Enforces reliability discipline | Can stall urgent business launches if rigid | Mature orgs with executive buy-in |
| **Static Threshold Alerts** (`err > 1%`) | Easy to configure in any tool | Noisy on low traffic; misses slow chronic burns | Small prototypes before SLO maturity |

---

## 8. When to Use (and When NOT to Use)
- **Use SLOs + Error Budgets when:**
  - You have production services with competing pressures between feature velocity and stability.
  - You want to replace noisy threshold paging with actionable, budget-driven alerts.
- **Do NOT over-engineer SLOs when:**
  - A service has `< 1 QPS` (low-traffic services make request-based burn rates noisy; use synthetic probes or time-based checks instead).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between an SLI, an SLO, and an SLA?</summary>

- **Concise Answer:** **SLI** is the metric you measure (e.g., p99 latency), **SLO** is the internal target you aim for (e.g., `99.9%` `< 200 ms`), and **SLA** is the external legal contract with penalties if missed (usually looser than the SLO).
- **Go Deeper:** Every SLA should have a stricter internal SLO (e.g., `99.9%` SLA backed by `99.95%` SLO) so you get paged and fix issues before owing customer credits.
- **Common Trap:** Using "SLA" to mean internal monitoring targets.
</details>

<details>
<summary>2. [Intermediate] Why is a 100% SLO almost always a bad idea?</summary>

- **Concise Answer:** 100% reliability leaves zero error budget for deployments, hardware replacements, or experiments—halting all product velocity while costing exponentially more. Users rarely perceive the difference between `99.99%` and `100%` over real-world networks.
- **Go Deeper:** Even Google's core internal services (e.g., Chubby) intentionally inject planned downtime if they approach 100% so downstream teams don't assume infinite availability.
- **Common Trap:** Promising 100% to a stakeholder to sound "customer-obsessed."
</details>

<details>
<summary>3. [Intermediate] Explain how a 14.4x burn-rate alert works for a 99.9% 30-day SLO.</summary>

- **Concise Answer:** A `99.9%` SLO has a `0.1%` error budget. A `14.4x` burn rate means errors are occurring at `1.44%`, which consumes `2%` of the 30-day budget in `1 hour` (and 100% in 50 hours).
- **Go Deeper:** Pairing the `1 hour` window with a `5 minute` short window prevents stale pages after the incident is resolved.
- **Common Trap:** Paging on a `1x` burn rate—`1x` just means you are using your budget at the exact planned pace over 30 days.
</details>

<details>
<summary>4. [Advanced] During a flash crowd, you intentionally return HTTP 429 to shed 50% of excess bot traffic. Should 429s count against your availability SLI?</summary>

- **Concise Answer:** No, not if they represent deliberate load shedding of unauthenticated/abusive excess traffic. Count `5xx` and unintended failures as bad events, and track `429` rate separately as a capacity/saturation signal.
- **Go Deeper:** However, if you are shedding *legitimate* paying users because you under-provisioned, your *user-experience* SLI should reflect degraded service (e.g., via a separate "goodput" metric).
- **Common Trap:** Counting `4xx` client errors (like `404` or `401`) in availability SLIs, letting a buggy client script page your on-call team.
</details>

<details>
<summary>5. [Advanced] Your server-side SLI is 99.99%, yet customers on Twitter say your site is down. What went wrong?</summary>

- **Concise Answer:** Your SLI is measured too close to the application server. A DNS outage, TLS cert expiration, BGP hijack, or CDN/load-balancer misconfiguration blocks requests before they ever reach your SLI counter.
- **Go Deeper:** Pair server-side SLIs with external blackbox probes (synthetic monitoring from multiple regions) and Real User Monitoring (RUM).
- **Common Trap:** Measuring availability solely from Prometheus counters inside Kubernetes pods.
</details>

---

## 10. Further Reading
- [Google SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [Google SRE Book — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)

---

**Navigation:** [Prev: Availability, Reliability, Durability, and Nines](./06-availability-reliability-durability-and-nines.md) | [Module Index](./README.md) | [Next: Monolith vs Modular Monolith vs Microservices](./08-monolith-vs-modular-monolith-vs-microservices.md)
