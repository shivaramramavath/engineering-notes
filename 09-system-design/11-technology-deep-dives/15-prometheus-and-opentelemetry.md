# Prometheus & OpenTelemetry (Component Deep Dive)

> Pull-based time-series metrics engine (Prometheus) paired with vendor-neutral telemetry collection (OpenTelemetry)—critical for observing 10x–100x spikes, yet uniquely vulnerable to high-cardinality label explosions that OOM monitoring infrastructure.

| Metadata | Value |
| :--- | :--- |
| **Category** | Observability / Metrics & Tracing |
| **Level** | Intermediate |
| **Prerequisites** | [Distributed Systems Theory](../04-distributed-systems-theory/README.md), [Kubernetes Scheduling & Autoscaling](./16-kubernetes-scheduling-and-autoscaling.md) |
| **Time to Read** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & The Problem It Solves](#1-what-it-is--the-problem-it-solves)
2. [How It Works Inside](#2-how-it-works-inside)
3. [Key Configuration & Design Decisions](#3-key-configuration--design-decisions)
4. [Scaling Behaviour (Where It Scales & Where It Stops)](#4-scaling-behaviour-where-it-scales--where-it-stops)
5. [Failure Modes & How to Survive Them](#5-failure-modes--how-to-survive-them)
6. [Behaviour Under Traffic Spikes](#6-behaviour-under-traffic-spikes)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Typical Technologies, Monitoring Signals & Cost Notes](#9-typical-technologies-monitoring-signals--cost-notes)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & The Problem It Solves

During a production incident, engineers need **metrics** (is p99 latency spiking?), **traces** (which microservice hop is slow?), and **logs** (why did it fail?). Historically, every vendor (Datadog, Jaeger, Prometheus, New Relic) required proprietary SDKs and agents.

**OpenTelemetry (OTel)** solves instrumentation lock-in by providing a **single vendor-neutral SDK and Collector** for metrics, traces, and logs over **OTLP** (gRPC/HTTP). **Prometheus** solves time-series metrics collection and alerting by **pulling (scraping)** `/metrics` endpoints via service discovery, storing samples in a compressed local **TSDB**, and evaluating **PromQL** rules.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    App["App + OTel SDK"] -->|"OTLP (Traces/Logs/Metrics)"| Coll["OTel Collector (Filter / Sample / Batch)"]
    App -->|"/metrics Pull (15s)"| Prom["Prometheus Server (Head Block + TSDB)"]
    Coll -->|"Remote Write / Export"| TSDB["Long-Term TSDB (Mimir / Thanos / VictoriaMetrics)"]
    Coll -->|"Traces"| Trace["Trace Store (Tempo / Jaeger)"]
    Prom -->|"Remote Write"| TSDB
    Prom -->|"PromQL Alerts"| AM["Alertmanager (Dedupe / Route)"]
```

**Legend:**
- **OTel Collector Pipeline:** `Receivers` (OTLP, Prometheus) → `Processors` (batch, memory_limiter, tail_sampling, attribute filtering) → `Exporters` (Prometheus Remote Write, Tempo, ClickHouse).
- **Prometheus Scrape & TSDB:** Prometheus discovers targets (via Kubernetes API), scrapes `/metrics` every `scrape_interval` (e.g., 15s), writes samples to an in-memory **Head Block** + **WAL** (Write-Ahead Log), and compacts 2-hour chunks to disk using **Gorilla/XOR delta-of-delta compression** (~1–2 bytes/sample).
- **Native Histograms (Prometheus 3.x / OTel):** Exponential bucket histograms capture accurate p99 latency without pre-defining static bucket boundaries or exploding series count.

---

## 3. Key Configuration & Design Decisions

| Decision | Guidance | Impact |
| :--- | :--- | :--- |
| **Scrape Interval** | `15s`–`30s` standard; `5s` only for critical edge/autoscaling targets | Halving scrape interval doubles sample ingestion rate and disk usage |
| **Label Cardinality Discipline** | Never put unbounded values (`user_id`, `request_id`, `IP`, `URL_with_UUID`) in metric labels | Each unique label-set creates a **new active time series** in RAM; unbounded labels cause immediate OOM |
| **Recording Rules** | Pre-compute expensive PromQL aggregations (`rate(...)` across 1,000 pods) | Turns 10-second dashboard queries into 10 ms lookups |
| **Trace Sampling** | **Head sampling** (1–5% at SDK) or **Tail sampling** (100% errors/slow traces in OTel Collector) | Avoids paying to store 99% healthy `200 OK` traces during normal traffic |
| **Long-Term Storage** | Prometheus local disk (15d) + **Remote Write** to Thanos / Mimir / VictoriaMetrics | Enables global cross-cluster PromQL and multi-year retention |

### Worked Sizing Example (Illustrative)
Assume **1,000 pods**, **50 metrics/pod**, **10 label combinations/metric**, scraped every **15s**:
- **Active series:** `1,000 * 50 * 10 = 500,000 active series`.
- **Ingestion rate:** `500,000 / 15s = 33,333 samples/s`.
- **Disk growth (~1.5 B/sample compressed):** `33,333 * 1.5 B = 50.0 KB/s` (**`4.32 GB/day`**).
- **Prometheus Head Block RAM (~2.5 KB/active series):** `500,000 * 2.5 KB = 1.25 GB` (plus ~2x headroom for PromQL query execution = **~3–4 GB RAM**).

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Single Prometheus Scale (1x → 10x):** A single well-resourced Prometheus instance handles **~2–5 million active series** and **~200k–500k samples/s**.
- **Where It Stops (10x → 100x):**
  1. **Vertical Memory Ceiling:** Prometheus holds the active **Head Block** and **inverted label index** in RAM. At 50M–100M active series, a single Prometheus server requires >150 GB RAM and takes 10+ minutes to replay its WAL on restart.
  2. **Cardinality Explosion:** A single bad deploy adding `user_id` as a metric label with 1M users turns 500k series into **500M series**, crashing Prometheus during the exact incident you need it most.
  3. **OTel Collector Tail-Sampling Bottleneck:** Tail sampling requires buffering all spans of a trace in Collector RAM until the trace completes; a 10x trace spike OOMs Collectors unless routed by `TraceID` consistent hashing + `memory_limiter`.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Symptom | Mitigation |
| :--- | :--- | :--- |
| **High-Cardinality OOM** | Prometheus crash-loops; `WAL replay` takes >10 min | Enforce `sample_limit` and `label_limit` per scrape job; drop bad labels via `metric_relabel_configs` |
| **Monitoring Blindness During Outage** | Prometheus/Collector drops data when traffic spikes 10x | Deploy **2x HA Prometheus pairs** scraping independently; use OTel Collector **`memory_limiter`** processor to shed gracefully instead of OOMKilling |
| **Alertmanager Storm** | 500 pods crash → 500 individual PagerDuty pages | Use Alertmanager **`group_by`** (`[alertname, cluster]`) and **inhibition rules** (suppress pod alerts if node/cluster is down) |
| **PromQL Query OOM** | A user runs `{job="api"}[30d]` without `rate()`, crashing Prometheus | Set `--query.max-samples` and `--query.timeout`; front with Thanos/Mimir query-frontend |

---

## 6. Behaviour Under Traffic Spikes

- **10x Traffic Spike (Application Load):**
  - **Metrics:** Scrape cost stays **constant** (still 1 scrape every 15s per pod!), scaling only with **pod count** (HPA), not QPS—this is Prometheus's superpower over push-based per-request logging.
  - **Traces & Logs:** Volume scales **linearly (10x)** with request QPS! Without aggressive sampling in the OTel Collector, tracing/logging pipelines saturate network bandwidth and storage bills.
- **100x Spike / DDoS / Retry Storm:**
  - If an API logs or labels metrics by `http_path` (e.g., 404s on random scanner URLs `/wp-login-12345`), **unnormalized URL paths create millions of new metric series**, OOMing Prometheus within minutes.
  - **Survival Pattern:** Normalize route templates (`/users/{id}`, `/404`) before recording metrics; enable **adaptive tail-sampling** in OTel Collector to drop healthy traces first while keeping 100% of `5xx` errors.

---

## 7. Trade-Offs & Alternatives

| Stack | Architecture | Strengths | Weaknesses |
| :--- | :--- | :--- | :--- |
| **Prometheus + Thanos / Mimir** | Pull (scrape) + Object Storage (S3) | Cheap, constant-cost metrics under QPS spikes; PromQL ecosystem | Cardinality limits; requires sharding/Mimir for >5M series |
| **VictoriaMetrics** | Pull + Push (Remote Write) | Very low RAM/disk footprint; drop-in PromQL-compatible | Smaller ecosystem than CNCF Thanos/Mimir |
| **Datadog / New Relic (SaaS)** | Push (OTLP / Agent) | Zero ops; unified APM + logs + metrics | Expensive at 10x–100x scale (custom metrics & ingested GB billing) |
| **ClickHouse (via OTel)** | Push (OTLP) | Handles **high-cardinality** events/traces/logs cheaply via columnar compression | Not a native PromQL engine; requires schema/TTL management |

---

## 8. When to Use (and When NOT to Use)

**Use Prometheus + OpenTelemetry when:**
- You run **Kubernetes / microservices** and need low-cost, reliable **RED/USE metrics**, **HPA autoscaling signals**, and **vendor-neutral distributed tracing**.

**Do NOT use Prometheus when:**
- You need **high-cardinality per-user or per-request analytics** (e.g., billing, clickstream, or debugging specific `user_id`s)—use **ClickHouse**, **Loki/Logs**, or **Traces** instead.
- You have **ephemeral short-lived batch jobs** (<15s)—use **OTel Push** or **Pushgateway** (sparingly) since pull scrapers will miss them.

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** Prometheus, OpenTelemetry Collector, Grafana Mimir / Thanos, Alertmanager, Grafana Tempo (traces), Grafana Loki (logs).
- **Meta-Monitoring Signals (Watch the Watchers):**
  - `prometheus_tsdb_head_series` (alerts on sudden cardinality jumps).
  - `prometheus_target_scrapes_exceeded_sample_limit_total` (catches cardinality bombs early).
  - `otelcol_processor_refused_spans` / `otelcol_exporter_send_failed_spans` (indicates Collector backpressure).
- **Cost Notes:** Metrics cost scales with **active series** (`pods * metrics * labels`); traces/logs cost scales with **request QPS**. Always put `route_template` (low cardinality) in metrics and `user_id`/`request_id` (high cardinality) in traces/logs.

---

## 10. Interview Questions

<details>
<summary>1. Why does Prometheus use a pull (scrape) model instead of push, and when does it break down?</summary>

Pulling lets Prometheus know immediately if a target is down (`up == 0`), avoids overwhelming the monitoring server during application QPS spikes (scrape rate stays fixed), and simplifies local debugging (`curl localhost:9090/metrics`). It breaks down for **short-lived serverless/batch jobs** that exit before the next scrape and for **firewalled edge nodes**—solved via OTel push or Prometheus Remote Write.

</details>

<details>
<summary>2. What is a "cardinality explosion" in Prometheus, and how do you stop it in production?</summary>

Every unique combination of metric name + label key-value pairs creates a separate time series in the TSDB Head Block (~2–3 KB RAM each). Adding an unbounded label like `user_id`, `trace_id`, or unnormalized URL paths creates millions of series and OOMs Prometheus. Stop it with: (1) strict code review/linters, (2) `metric_relabel_configs` to drop offending labels, and (3) `sample_limit` per scrape config.

</details>

<details>
<summary>3. Explain Head Sampling vs. Tail Sampling in OpenTelemetry.</summary>

**Head sampling** decides whether to keep a trace at the *very first service* (e.g., 1% random). It is cheap and stateless, but drops 99% of rare errors. **Tail sampling** buffers all spans of a trace in the OTel Collector until completion, keeping **100% of errors and high-latency traces** while sampling 1% of healthy ones—at the cost of stateful Collector routing by `TraceID` and higher RAM usage.

</details>

<details>
<summary>4. How does Prometheus scale past a single server's RAM limit?</summary>

Either **functional sharding** (one Prometheus per namespace/team), **hash-mod sharding** across multiple Prometheus instances, or **Remote Write** to a horizontally scalable, S3-backed TSDB like **Grafana Mimir**, **Thanos**, or **VictoriaMetrics**, which separate stateless ingestion/querying from object storage.

</details>

<details>
<summary>5. Why should you use `rate()` with `irate()` carefully, and why use Recording Rules?</summary>

`rate()` computes the average per-second increase over a range (smooth, catches spikes across the window), whereas `irate()` uses only the last two data points (volatile, misses spikes between scrapes). **Recording Rules** pre-evaluate heavy `rate()` aggregations across thousands of pods on a schedule so dashboards and alerts query pre-computed series in milliseconds.

</details>

---

## 11. Further Reading

- Prometheus Storage & TSDB Internals: https://prometheus.io/docs/prometheus/latest/storage/
- OpenTelemetry Collector Architecture: https://opentelemetry.io/docs/collector/
- Pelkonen et al., *Gorilla: A Fast, Scalable, In-Memory Time Series Database* (VLDB 2015)

---

**Navigation:** [Prev: Temporal Workflow Engine](./14-temporal-workflow-engine.md) | [Module Index](./README.md) | [Next: Kubernetes Scheduling & Autoscaling](./16-kubernetes-scheduling-and-autoscaling.md)
