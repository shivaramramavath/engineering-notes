# Distributed Tracing & Context Propagation

> Following a single request's **end-to-end causal path** across dozens of microservices, async queues, and databases—while keeping collector memory bounded under 10x–100x span floods.

| Metadata | Value |
| :--- | :--- |
| **Category** | Security & Operations |
| **Level** | Advanced |
| **Prerequisites** | [`05-observability-metrics-logs-traces.md`](./05-observability-metrics-logs-traces.md) |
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
- **Distributed Tracing:** Recording a tree of timed operations (**Spans**) linked by a shared **Trace ID** (`128-bit`) as a request fans out across services, caches, DBs, and message queues.
- **Context Propagation:** Passing the active `trace_id`, `parent_span_id`, and sampling flags across process boundaries via standard headers (**W3C `traceparent`** and `tracestate` / `baggage`).
- **Why it exists:** In a 30-service architecture, a 2-second p99 spike could be caused by one slow Redis lock, a sequential N+1 RPC loop, or queue lag. Metrics only show *which* service is slow; traces show the **critical path** across all of them.

---

## 2. Intuition & Mental Model
- **Trace = FedEx Tracking History; Span = Each Sorting Facility Scan:** Every time the package moves (HTTP call, Kafka produce, SQL query), a new span is stamped with `(trace_id, span_id, parent_span_id, start, duration)`.
- **Head-Based Sampling = Flipping a Coin at Pickup:** You decide at the API gateway (`1%` chance) whether to trace the package. Cheap, but if the 1-in-1,000 package catches fire mid-route, you probably didn't trace it.
- **Tail-Based Sampling = Recording All Scans Temporarily, Keeping Only Crashes & Slow Trips:** You buffer spans for ~30 seconds in a collector, then keep **100% of error/slow traces** and **1% of healthy traces**.

---

## 3. How It Works Inside
1. **Ingress Propagation:** Gateway generates or validates W3C `traceparent: 00-<trace_id>-<parent_id>-<flags>`.
2. **In-Process & Async Propagation:**
   - Synchronous RPCs (HTTP/gRPC) copy `traceparent` to outbound headers.
   - Async queues (Kafka/SQS) inject `traceparent` into **message headers**; consumers create a child span (or **Span Link** for batch consumers processing 100 messages at once).
3. **Trace-ID-Consistent Tail Sampling:** Because spans from 20 services arrive at different collectors, a **Load-Balancing Exporter** hashes `trace_id` to route **all spans of the same trace** to the **same** tail-sampling collector instance.

```mermaid
flowchart LR
    GW[API Gateway] -->|traceparent| A[Service A]
    A -->|traceparent| B[Service B]
    A -->|Kafka Header| Q[Kafka]
    Q -->|Span Link| C[Worker C]
    A -.->|Spans| LB[Trace-ID Hash Router]
    B -.->|Spans| LB
    C -.->|Spans| LB
    LB -->|Same trace_id| TS[Tail-Sampling Collector]
    TS -->|100% Err/Slow + 1% OK| DB[(Tempo / Jaeger)]
```
*Legend: Solid lines = request & async propagation; dashed lines = out-of-band span export routed by `hash(trace_id)`.*

---

## 4. Worked Math / Estimation / Simulation
From `E:\Learning\SD-scratch\module08_math.py`:

### Tail-Based Sampling Collector RAM Math
Suppose baseline traffic is **50,000 RPS**, each request generates **20 spans** (**1,000,000 spans/sec**), each span is **1 KB**, and the tail-sampling collector waits **30 seconds** for slow/async spans before deciding keep vs. drop:
- **1x Baseline (50,000 RPS):**
  $$50{,}000 \times 20 \times 1\text{ KB} \times 30\text{ s} = 30{,}000{,}000\text{ KB} \approx \mathbf{28.61\text{ GiB RAM}}$$
- **10x Traffic Spike (500,000 RPS):**
  $$28.61\text{ GiB} \times 10 = \mathbf{286.1\text{ GiB RAM}}$$
- **Takeaway:** Tail-based sampling requires **massive stateful collector RAM** during 10x–100x spikes! If collectors aren't sized for 10x (or configured with emergency head-sampling shedding), they OOM-crash during the exact spike you need to debug.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
| Load Tier | Span Rate | Bottleneck | Architectural Adaptation |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 1M spans/s | ~29 GiB RAM for 30s tail-sampling buffer. | 2-tier OTel collectors (Trace-ID router -> Tail-sampler). |
| **10x (Spike)** | 10M spans/s | Tail-sampler RAM (286 GiB) & network ingest saturate. | **Adaptive head-sampling** at the gateway (drop healthy trace rate from 1% -> 0.1% dynamically); cap spans per trace. |
| **100x (Extreme)** | 100M spans/s | Even generating/serializing spans in app memory adds measurable CPU/GC pressure. | **Head-only sampling** (`0.01%`) + **debug-flag override** (`X-Debug-Trace: 1` for authenticated canary/synthetic probes); **never** enable tail-sampling at 100M spans/s without pre-filtering. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Tail-Sampler OOM During Spike** | Tracing goes completely blind during a 10x flash crowd. | 30s in-memory trace buffer grows linearly with RPS. | Set `memory_limiter` processor in OTel Collector; dynamically tighten **head-sampling rate** when RPS > 3x baseline. |
| **Broken Context Propagation** | Orphaned traces ("1-span islands") across async workers or third-party proxies. | Custom HTTP client or Kafka consumer forgot to copy `traceparent` header. | Use standardized OTel middleware/interceptors; add CI integration tests asserting single connected trace trees. |
| **Unbounded `baggage` Header Abuse** | HTTP `431 Request Header Fields Too Large` errors. | Developers stuff large JSON payloads or user lists into W3C `baggage` (propagated to every downstream hop!). | Enforce strict byte limits (< 1 KB) and key allowlists on `baggage` at the API gateway. |
| **Fan-Out / Batch Trace Explosion** | Single trace has 50,000+ spans, crashing the UI and collector. | Batch job or N+1 loop creates child spans for 10,000 items under one parent. | Use **Span Links** for batch fan-out instead of parent-child trees; cap `max_spans_per_trace`. |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Head-Based Sampling (1% at Gateway)** | Stateless, zero collector RAM buffer, predictable linear cost. | Misses 99% of rare errors and tail-latency outliers. | Very high RPS (1M+ RPS) where tail-sampling RAM is prohibitive. |
| **Tail-Based Sampling** | Captures ~100% of errors and slow traces while dropping healthy noise. | Stateful, needs `hash(trace_id)` routing and large RAM (28+ GiB at 50k RPS). | Most microservice systems (up to ~100k–200k RPS) needing high error visibility. |
| **Hybrid (Head Cap + Tail Filter + Debug Header)** | Bounds collector RAM during 100x spikes while still catching errors at normal load. | Slightly more complex collector config. | Production systems facing unpredictable 10x–100x traffic spikes. |

---

## 8. When to Use (and When NOT to Use)
- **Always propagate W3C `traceparent`** across all HTTP, gRPC, and Kafka boundaries—even when `sampled=0`, so logs still share a common `trace_id`.
- **Do NOT trust external `traceparent` sampling flags (`sampled=1`) from untrusted internet clients**—an attacker can set `sampled=1` on 100% of requests to DoS your tracing backend! Strip/re-sample at the public edge.
- **Do NOT put large data in `baggage`**—it multiplies across every internal microservice hop.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between Head-Based and Tail-Based sampling?</summary>

- **Concise Answer:** Head-based decides whether to keep a trace at the **start** (API gateway) before knowing if it will fail; tail-based buffers all spans and decides at the **end** (keeping 100% of errors/slow traces).
- **Go Deeper:** Tail-based sampling requires a two-tier collector architecture with consistent `hash(trace_id)` routing so all spans of a trace land on the same collector.
- **Common Trap:** Thinking you can do tail-based sampling inside each application pod—pods only see their own spans, not downstream errors.
</details>

<details>
<summary>2. [Intermediate] Why should you strip or override the `sampled=1` bit on `traceparent` headers from public clients?</summary>

- **Concise Answer:** A malicious or buggy client sending `traceparent: ...-01` on every request bypasses your head-sampling rate and forces 100% trace ingestion, causing a tracing DoS and huge SaaS bills.
- **Go Deeper:** You can preserve the `trace_id` for correlation (or generate a new root span with a `Link`) while letting the edge gateway enforce the authoritative sampling decision.
- **Common Trap:** Blindly trusting all incoming W3C `traceparent` headers at the public load balancer.
</details>

<details>
<summary>3. [Intermediate] How do you trace across an asynchronous Kafka batch consumer that reads 500 messages at once?</summary>

- **Concise Answer:** Use **Span Links** instead of making one consumer span a child of 500 parents (or creating 500 synchronous traces).
- **Go Deeper:** Each Kafka message carries its producer's `traceparent` in message headers; the batch consumer starts a new trace and attaches 500 Span Links pointing back to the producers.
- **Common Trap:** Dropping `traceparent` at the Kafka boundary, splitting every async workflow into disconnected traces.
</details>

<details>
<summary>4. [Advanced] Your tail-sampling collectors OOM every time traffic spikes 10x. How do you fix it?</summary>

- **Concise Answer:** Put an **adaptive head-sampler** at the edge (reducing base sample rate under high RPS), shrink the tail-sampling wait window (e.g., 30s -> 10s), and enable OTel `memory_limiter` to shed healthy traces first.
- **Go Deeper:** You can also do **span-level pre-filtering** or edge-side error-only fast-pathing.
- **Common Trap:** Scaling only application pods during a spike while leaving the stateful tail-sampling collector pool at fixed RAM.
</details>

<details>
<summary>5. [Advanced] How does distributed tracing help diagnose "tail at scale" (fan-out latency)?</summary>

- **Concise Answer:** A trace waterfall immediately reveals whether 10 downstream calls are running **sequentially** (sum of latencies) vs. **in parallel** (max of latencies), and highlights which single shard/lock sits on the **critical path**.
- **Go Deeper:** In parallel fan-outs, optimizing a non-critical-path service yields zero end-to-end improvement; only optimizing the critical path reduces p99.
- **Common Trap:** Looking only at per-service average latency metrics and missing sequential N+1 RPC waterfalls.
</details>

---

## 10. Further Reading
- [W3C Trace Context Specification](https://www.w3.org/TR/trace-context/)
- [OpenTelemetry Tail Sampling Processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor)
- [Google Dapper: A Large-Scale Distributed Systems Tracing Infrastructure (2010)](https://research.google/pubs/dapper-a-large-scale-distributed-systems-tracing-infrastructure/)

---

**Navigation:** [Prev: 05 Observability: Metrics, Logs & Traces](./05-observability-metrics-logs-traces.md) | [Module Index](./README.md) | [Next: 07 SLIs, SLOs, SLAs & Error Budgets](./07-slis-slos-slas-and-error-budgets.md)
