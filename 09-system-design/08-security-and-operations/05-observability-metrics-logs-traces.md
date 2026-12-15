# Observability: Metrics, Logs & Traces

> Understanding *why* a distributed system is misbehaving from its external outputs—and preventing your observability pipeline from **melting down under cardinality bombs or outage-induced logging storms**.

| Metadata | Value |
| :--- | :--- |
| **Category** | Security & Operations |
| **Level** | Intermediate |
| **Prerequisites** | [`../07-reliability-and-unexpected-traffic/01-detecting-spikes-early.md`](../07-reliability-and-unexpected-traffic/01-detecting-spikes-early.md) |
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
- **Monitoring vs. Observability:** Monitoring answers *"Is the system broken?"* against known thresholds; **Observability** lets you ask arbitrary *"Why is it broken?"* questions about **unknown unknowns** without deploying new code.
- **The Three Pillars (Unified via OpenTelemetry):**
  - **Metrics:** Compact, pre-aggregated numeric time series (counters, gauges, histograms) for dashboards and fast alerting.
  - **Logs:** Immutable, structured event records (`JSON`) for discrete errors and debugging context.
  - **Traces:** Request-scoped causal graphs across microservices (covered deeply in [`06-distributed-tracing-and-context-propagation.md`](./06-distributed-tracing-and-context-propagation.md)).

---

## 2. Intuition & Mental Model
- **Metrics = Car Dashboard (Speedometer, RPM, Temp):** Cheap to read every second, tells you *something* is overheating, but can't tell you *which cylinder* misfired.
- **Logs = Black-Box Flight Transcript:** Explains *what* happened on a specific failed request, but explodes in volume if every passenger screams at once.
- **Traces = GPS Route Map Across Cities:** Shows *where* time was spent across 15 microservice hops.
- **Core Invariant:** **Never put unbounded values (`user_id`, `request_id`, raw URLs) in Metric labels**, and **never let synchronous logging block or OOM your application during an outage**.

---

## 3. How It Works Inside
1. **Instrumentation (OpenTelemetry SDK):** Apps emit metrics, structured logs (with `trace_id`/`span_id`), and spans to a local **OTel Collector** sidecar/DaemonSet.
2. **Metrics Pipeline (Prometheus / Mimir / VictoriaMetrics):** Scrapes or receives OTLP metrics; stores active series in an in-memory head block and flushes compressed 2-hour chunks to object storage.
3. **Logging Pipeline (FluentBit / Vector -> Kafka -> ClickHouse / Loki):** Buffers locally in a bounded ring buffer, drops/samples noisy `DEBUG`/`INFO` or duplicate stack traces during backpressure, and ships asynchronously.

```mermaid
flowchart LR
    APP[App Pod + OTel SDK] -->|Metrics / Logs / Spans| COL[Node OTel Collector]
    COL -->|Bounded Cardinality| TSDB[(Metrics TSDB)]
    COL -->|Async + Rate-Limited| LOG[(Log Store / Loki)]
    COL -->|Sampled| TRC[(Trace Store / Tempo)]
    TSDB -->|Exemplars / trace_id| TRC
    LOG -->|trace_id Correlation| TRC
```
*Legend: Solid lines = telemetry export; Exemplars & `trace_id` link all three pillars for one-click root-cause drilldown.*

---

## 4. Worked Math / Estimation / Simulation
From `E:\Learning\SD-scratch\module08_math.py`:

### A. Metric Cardinality Bomb Math
Suppose you have **50 services**, **20 endpoints**, **5 HTTP status codes**, and **20 pods/service**:
- **Healthy bounded cardinality:**
  $$50 \times 20 \times 5 \times 20 = \mathbf{100{,}000\text{ active time series}}$$
  At ~2 KB RAM per active series in a TSDB head block, this uses just **~190 MiB RAM**.
- **Accidental high-cardinality label (`user_id` with 100,000 active users/hour):**
  $$50 \times 20 \times 5 \times 100{,}000 = \mathbf{500{,}000{,}000\text{ active series}}$$
  $$500{,}000{,}000 \times 2\text{ KB} = \mathbf{931.3\text{ GiB RAM}}$$
  One innocent `labels={"user_id": uid}` deploy **OOM-kills your entire monitoring cluster**!

### B. Outage-Induced Logging Explosion
Suppose baseline traffic is **50,000 RPS** with **0.1% error rate**, where an OK access log is **400 B** and an error log + stack trace is **4,000 B (4 KB)**:
- **Normal steady state:**
  $$50{,}000 \times (0.999 \times 400 + 0.001 \times 4{,}000) = \mathbf{19.25\text{ MB/s}}\; (\mathbf{1.59\text{ TB/day}})$$
- **Outage + 3x retry storm (150,000 RPS, 100% errors with stack traces):**
  $$150{,}000 \times 4{,}000\text{ B} = \mathbf{572.20\text{ MB/s}}\; (\mathbf{2{,}011.7\text{ GiB/hour}})$$
- **Takeaway:** During an outage, log volume jumps **~30x** right when the network and disks are most stressed—saturating NICs, filling `/var/log`, and crashing the logging cluster just when engineers need dashboards!

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
| Load Tier | RPS | Bottleneck | Architectural Adaptation |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 50k RPS | Minimal; single Prometheus + Loki/ES handles ~19 MB/s logs. | Standard OTel Collector -> TSDB + log store. |
| **10x (Spike)** | 500k RPS | Log ingest (192 MB/s normal, 5.7 GB/s in outage) & TSDB scrape CPU saturate. | **Log sampling/deduplication** on `INFO` & repeated errors; **native histograms** (exponential buckets) instead of 20+ fixed-bucket series. |
| **100x (Extreme)** | 5M RPS | Observability cost & bandwidth rival production traffic itself! | **Streaming pre-aggregation** at edge/collector; **drop non-error `INFO` logs** (keep 1% sample + 100% sampled errors capped by per-minute quota); **Exemplars** on metrics instead of high-cardinality labels. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Cardinality Explosion (OOM)** | Prometheus/Mimir OOMs; dashboards go blank during a spike. | Unbounded label (`user_id`, `ip`, `request_id`, unnormalized URL `/users/12345`). | Normalize URL templates (`/users/:id`); enforce **collector-side label drop/limit** and per-team series quotas. |
| **Outage Log Storm** | App pods crash (`DiskPressure`) or stall on `stdout` pipe; SIEM drops packets. | 100% of requests log 4 KB stack traces during a downstream outage + retry storm. | Use **non-blocking ring-buffer logging** (drop on full), **rate-limit identical error logs** (e.g., max 10/sec per error signature), and **never** block app threads on log I/O. |
| **Observability Cascade** | Monitoring outage triggers fake alerts or blocks deploys/autoscaling. | HPA depends on custom metrics from a crashed Prometheus. | Decouple **HPA/core infrastructure** onto resilient fallback metrics (CPU/queue depth) and isolate monitoring in its own failure domain. |
| **Missing `trace_id` Correlation** | Engineers spend 45 minutes grepping timestamps across 10 services. | Logs lack structured `trace_id` / `request_id`. | Inject OTel `trace_id` and `span_id` automatically into every structured log line. |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Three Separate Backends (Mimir + Loki + Tempo)** | Best-in-class compression & cost per signal; links via `trace_id`/Exemplars. | 3 systems to operate (or SaaS bill). | Most production microservice platforms. |
| **Unified Columnar Store (ClickHouse / Honeycomb)** | Arbitrary high-cardinality queries (`GROUP BY user_id`) on wide events without OOMing. | Higher ingest/storage cost than pre-aggregated metrics at 100k+ RPS unless sampled. | Debugging complex "unknown unknowns" on high-cardinality wide events. |
| **SaaS Observability (Datadog / New Relic)** | Zero ops overhead; rich out-of-the-box UI. | Bill explodes 10x–30x during unexpected traffic or outage log storms! | Early-stage / fast-moving teams with strict collector-side ingest caps. |

---

## 8. When to Use (and When NOT to Use)
- **Use OpenTelemetry** for vendor-neutral instrumentation across metrics, logs, and traces.
- **Use Metrics Exemplars** to attach a sample `trace_id` to a latency histogram bucket—giving you `user_id`-level drilldown without paying the cardinality cost.
- **Do NOT put `user_id`, `email`, `order_id`, or raw URLs in Prometheus metric labels**—use logs/traces/wide events for high-cardinality dimensions.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between monitoring and observability, and when do you use metrics vs. logs vs. traces?</summary>

- **Concise Answer:** Monitoring tracks known failure modes via dashboards/alerts; observability lets you diagnose novel failures. Use **metrics** for fast aggregation/alerting, **logs** for discrete error context, and **traces** for cross-service latency breakdowns.
- **Go Deeper:** Connect them using `trace_id` in logs and **Exemplars** on metric histograms.
- **Common Trap:** Trying to use raw logs for real-time alerting at 500k RPS instead of cheap pre-aggregated metrics.
</details>

<details>
<summary>2. [Intermediate] Explain a "cardinality explosion" and how it breaks a TSDB.</summary>

- **Concise Answer:** Each unique combination of `(metric_name, label_key=label_value)` creates a separate time series in RAM; adding an unbounded label like `user_id` multiplies active series by $10^5$–$10^7$, OOM-killing the TSDB.
- **Go Deeper:** Even if a label only has 1,000 values, 5 such labels multiplied together create $10^{15}$ theoretical series.
- **Common Trap:** Assuming a TSDB compresses labels like a SQL table—Prometheus indexes every unique label set in memory.
</details>

<details>
<summary>3. [Intermediate] During a major outage, your error rate jumps from 0.1% to 100% and your logging pipeline crashes. How do you prevent this?</summary>

- **Concise Answer:** Use **non-blocking async logging** with bounded buffers (shed `INFO`/excess `ERROR` logs rather than stalling app threads), **deduplicate repeated stack traces**, and **rate-limit error logs per signature**.
- **Go Deeper:** Also turn off verbose request-body logging in production and separate critical audit logs onto their own guaranteed pipeline.
- **Common Trap:** Writing synchronous logs to `stdout` where a backed-up Docker/containerd log driver blocks the application's event loop!
</details>

<details>
<summary>4. [Advanced] How do you measure p99 latency accurately across 1,000 pods without storing every raw request?</summary>

- **Concise Answer:** Emit **histogram metrics** (or **DDSketch / HDRHistogram / OTel exponential histograms**) per pod and aggregate the bucket counts at query time (`histogram_quantile(0.99, sum by (le) (rate(...)))`).
- **Go Deeper:** Never average pre-computed p99s across pods—the average of p99s is mathematically invalid! Always merge histogram buckets or sketches.
- **Common Trap:** Computing `avg(p99_latency_ms)` across 100 pods in Grafana.
</details>

<details>
<summary>5. [Advanced] How do you debug a spike affecting only one specific enterprise tenant (`tenant_id=acme`) if `tenant_id` is too high-cardinality for metrics?</summary>

- **Concise Answer:** Attach `tenant_id` to **structured logs, traces, and metric Exemplars**, or use a **dynamic sampling/debug rule** that temporarily captures 100% of traces/wide events for `tenant_id=acme`.
- **Go Deeper:** Wide-event columnar stores (ClickHouse/Honeycomb) also allow querying high-cardinality fields on sampled events without pre-indexing every series in RAM.
- **Common Trap:** Adding `tenant_id` to every Prometheus histogram and blowing up TSDB memory.
</details>

---

## 10. Further Reading
- [OpenTelemetry Specification](https://opentelemetry.io/docs/specs/otel/)
- [Prometheus Best Practices — Metric & Label Naming (Cardinality)](https://prometheus.io/docs/practices/naming/)
- [Grafana Exemplars & Three-Pillar Correlation](https://grafana.com/docs/grafana/latest/fundamentals/exemplars/)

---

**Navigation:** [Prev: 04 Audit Logging & Compliance](./04-audit-logging-and-compliance.md) | [Module Index](./README.md) | [Next: 06 Distributed Tracing & Context Propagation](./06-distributed-tracing-and-context-propagation.md)
