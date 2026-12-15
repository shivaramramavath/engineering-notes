# Detecting Spikes Early (System Design Pattern)

> Averaging metrics over 5-minute windows hides a 10x spike until queues are already full; early detection tracks **saturation**, **sub-minute Golden Signals**, and **rate-of-change anomalies**.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability & Unexpected Traffic |
| **Level** | Intermediate |
| **Prerequisites** | [Anatomy of a Traffic Spike](./00-anatomy-of-a-traffic-spike.md), [SLO, SLI, SLA & Error Budgets](../00-foundations/07-slo-sli-sla-and-error-budgets.md) |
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
In many production incidents, monitoring alerts fire **after** users are already seeing timeouts. Common reasons include:
- **Coarse aggregation windows:** A 5-minute average smooths out a 15-second `10x` burst, making CPU look like `55%` while threads are actually `100%` saturated for 20 seconds.
- **Wrong signal choice:** CPU utilization stays low when a service is blocked waiting on downstream DB locks, connection pools, or thread pools.
- **Static thresholds:** Alerting at `QPS > 10,000` either pages incessantly during normal evening peaks or misses a `5x` spike during a quiet `03:00` window that still breaks a scaled-down pool.

To trigger load shedding, circuit breakers, or pre-emptive scaling in time, systems need **second-level telemetry** focused on **queueing and saturation**, paired with **adaptive anomaly detection**.

---

## 2. Forces & Constraints
- **Detection Speed vs. False Positives:** Reacting in `1–5 seconds` catches flash crowds early, but noisy single-second jitter can trigger unnecessary load shedding or alert fatigue.
- **Cardinality & Metric Cost:** Tracking per-key or per-tenant QPS at `1s` resolution explodes time-series cardinality; edge systems must use streaming sketches (Count-Min Sketch, HyperLogLog) or top-K heavy-hitter tracking.
- **Lagging vs. Leading Indicators:** Error rate (`5xx`) and `p99` latency are *lagging* indicators (damage is already happening); **in-flight concurrency**, **queue depth**, and **pool utilization** are *leading* indicators.

---

## 3. The Pattern & Diagram
Instrument every tier with the **Four Golden Signals** (Latency, Traffic, Errors, **Saturation**) at high resolution (`1s–10s`), and separate **local fast-path feedback** (for automated shedding) from **centralized anomaly detection** (for operators and autoscalers).

```mermaid
flowchart LR
    Req["Incoming Traffic"] --> Edge["Edge / Proxy (1s Counters)"]
    Edge --> Svc["Service Instances"]
    Svc --> Local["Local Saturation (In-Flight, Queue, Pool)"]
    Local -->|"< 1s Fast Path"| Shed["Auto Shed / Rate Limit"]
    Edge --> TSDB["Metrics Pipeline (10s Scrape)"]
    Svc --> TSDB
    TSDB --> Anom["EWMA / Seasonal Baseline"]
    Anom -->|"Sustained Drift"| Scale["Autoscaler / On-Call Alert"]
```

**Legend:** Automated overload protection reads *local* saturation signals in under 1 second; human alerting and autoscaling use *aggregated* time-series anomaly detection to avoid reacting to transient noise.

---

## 4. Step-by-Step Flow
1. **Measure the Four Golden Signals per tier:**
   - **Traffic:** Requests/sec (RPS), bytes/sec, and active connections.
   - **Latency:** Track `p50`, `p95`, and `p99` using HDR Histograms (never average latencies; averages hide tail collapse).
   - **Errors:** Distinguish `4xx` (client/throttled), `5xx` (server failure), and **implicit errors** (`200 OK` with empty/fallback body).
   - **Saturation (Most Critical for Spikes):** Active threads/goroutines vs. max pool, DB connection pool wait queue, TCP `listen` backlog / SYN queue, memory/GC pause time, and disk I/O queue depth.
2. **Compute Leading Overload Ratios:**
   - **In-flight concurrency ratio:** `active_requests / max_concurrent_capacity` (triggers at `> 0.80`).
   - **Queue wait time:** Time spent waiting in the executor/connection queue before work starts (triggers when `queue_wait > 0.2 * SLA_budget`).
3. **Run Lightweight Anomaly Detection on Traffic & Errors:**
   - **EWMA (Exponentially Weighted Moving Average) + Band:** Compare current `10s` RPS against `EWMA +/- k * EWMA_stddev` to catch sudden vertical jumps regardless of time of day.
   - **Seasonal / Day-over-Week Baseline:** Compare current RPS against `same_time_last_week` (e.g., `ratio > 2.5x`) to account for predictable diurnal curves.
   - **Heavy-Hitter Sketch:** Use a Count-Min Sketch at the edge to detect if a single key, IP, or tenant suddenly accounts for `> 10%` of total QPS.
4. **Route Signals to Two Control Loops:**
   - **Inner loop (`100ms–1s`, local):** Driven by local queue wait and in-flight concurrency -> immediately trips local load shedding or backpressure.
   - **Outer loop (`15s–60s`, global):** Driven by aggregated Prometheus/OTel metrics -> triggers HPA/KEDA scaling, CDN cache-override rules, or incident paging.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
Consider a service with `100 req/s` capacity (`10 ms` average service time) and a `100`-slot worker pool:
- **Steady State (`50 req/s`):** Utilization `rho = 0.50`, Little's Law concurrency `L = 50 * 0.01 = 0.5`, queue depth = `0`.
- **10x Spike (`1,000 req/s`):**
  - Within `100 ms`, `100` requests arrive—instantly filling all `100` worker slots (`saturation = 100%`).
  - **1-minute metrics scraping:** At `t=0` to `t=59s`, the dashboard still shows `50 req/s`! By the time the `60s` scrape arrives, `54,000` excess requests have queued or timed out.
  - **1-second local saturation check:** At `t=1s`, `in_flight = 100/100` and `queue_wait > 50ms` already trigger admission control, keeping `p99` bounded.
- **100x Spike (`10,000 req/s`):**
  - Central metrics pipelines themselves can drop samples or lag under `100x` log/span volume.
  - **Head-based / adaptive sampling** for traces (e.g., `1%` normal, `0.01%` during spike) and **local atomic counters** (lock-free `LongAdder` / per-CPU counters) ensure telemetry never becomes the bottleneck.

---

## 6. Where It Breaks
- **Monitoring the Monitoring Pipeline During a Spike:** Emitting 100% verbose debug logs and distributed traces during a `100x` spike saturates disk I/O, network bandwidth, and log collectors—turning a traffic spike into a self-inflicted logging outage.
- **CPU-Only Autoscaling:** I/O-bound services (waiting on DBs, external APIs, or Redis) can hit 100% thread/connection-pool saturation while CPU sits at `25%`, so CPU-based alerts and HPAs never fire.
- **Average-Latency Blindness:** If 99% of requests hit cache in `1 ms` and 1% hit a deadlocked DB in `30,000 ms`, average latency is `301 ms`, hiding a complete `p99` outage.

---

## 7. Variants & Combining with Other Patterns
- **Multi-Window, Multi-Burn-Rate SLO Alerts:** Alert when `2%` of the monthly error budget burns in `1 hour` (fast spike) or `5%` in `6 hours` (slow degradation).
- **Combine with:** [Load Shedding & Admission Control](./04-load-shedding-and-admission-control.md) (inner control loop) and [Layers That Absorb Traffic](./02-layers-that-absorb-traffic.md) (outer perimeter).

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Google SRE Book, Ch. 6 & Ch. 21, 2016):** Google defines the Four Golden Signals—Latency, Traffic, Errors, and Saturation—noting that saturation is the most predictive leading indicator of impending overload (`https://sre.google/sre-book/monitoring-distributed-systems/`).
- **INFERRED:** High-throughput edge proxies (Envoy, Cloudflare) rely on local in-memory counters and lock-free histograms for sub-second overload detection rather than waiting for a centralized Prometheus/TSDB round-trip.

---

## 9. Interview Questions
<details>
<summary>1. Why is Saturation often a better early-warning signal than CPU or Error Rate?</summary>

CPU only measures compute-bound work; an I/O-bound service can exhaust its DB connection pool or worker threads at `20%` CPU. Error rate (`5xx`) is a lagging indicator—by the time errors spike, requests have already timed out. Saturation (queue depth, pool utilization, active connections) rises *before* requests fail.
</details>

<details>
<summary>2. Your Prometheus scrape interval is 30 seconds, and a 10x spike lasts 15 seconds. How do you avoid missing it?</summary>

Two mechanisms: (1) Use **counter deltas** (`rate()` / `increase()`) and **HDR Histograms** recorded in-process so peak latency buckets are preserved across scrapes, and (2) Keep **automated overload protection** (rate limiters, circuit breakers, load shedders) in a **local sub-second loop** inside the proxy/service rather than depending on central TSDB alerts.
</details>

<details>
<summary>3. How do you detect a "hot key" spike without blowing up your metrics cardinality?</summary>

Never emit `key_id` as a Prometheus label for millions of keys. Instead, run a **Count-Min Sketch** or **Space-Saving Top-K** data structure in memory at the edge/cache layer, and only log or emit metrics for the top `N` (e.g., top 20) keys exceeding a threshold (e.g., `> 1%` of total traffic).
</details>

<details>
<summary>4. What is an "implicit error," and why does it matter during traffic spikes?</summary>

An implicit error occurs when a service returns `HTTP 200 OK` (or a cached/empty fallback) even though the core business action failed or returned degraded data. If monitoring only counts `5xx` responses, a silent fallback bug during a spike will show `100% availability` while users see blank feeds.
</details>

<details>
<summary>5. How do you prevent observability (logs/traces) from crashing your service during a 100x spike?</summary>

Use **dynamic tail/head sampling** (drop trace sampling from `5%` to `0.1%` above a QPS threshold), **rate-limited error logging** (log unique stack traces at most once per second), and **non-blocking async log appenders** that drop debug logs when the ring buffer is full.
</details>

---

## 10. Further Reading
- [Google SRE Book — Monitoring Distributed Systems (Ch. 6)](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Prev: Anatomy of a Traffic Spike](./00-anatomy-of-a-traffic-spike.md) | [Next: Layers That Absorb Traffic](./02-layers-that-absorb-traffic.md)

---

**Navigation:** [Prev: 00 Anatomy of a Traffic Spike](./00-anatomy-of-a-traffic-spike.md) | [Module Index](./README.md) | [Next: 02 Layers That Absorb Traffic](./02-layers-that-absorb-traffic.md)
