# Reliability & Observability

> **Summary:** Reliability measures a system's ability to meet its SLIs/SLOs despite faults using patterns like circuit breakers and retries, while observability lets engineers understand internal state via logs, metrics, and traces.

| Attribute | Details |
| :--- | :--- |
| **Subject** | System Design |
| **Level** | Intermediate |
| **Prerequisites** | [Scalability Basics](./00-scalability-basics.md), [Load Balancing](./01-load-balancing.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
- **Reliability** is the probability that a system performs its intended function without failure for a specified period—quantified by **SLIs**, **SLOs**, and **SLAs**, and protected by resilience patterns (**timeouts**, **retries with exponential backoff + jitter**, **circuit breakers**, **bulkheads**).
- **Observability** is how well you can infer a system's internal health from its external outputs, built on three pillars: **Metrics**, **Logs**, and **Distributed Traces**.

---

## 2. Why It Exists
1. **Preventing Cascading Failures:** In microservices, one slow dependency can exhaust thread pools across every upstream caller unless isolated by timeouts, bulkheads, and circuit breakers.
2. **Measurable Quality:** "Fast and reliable" is vague; **SLOs** (e.g., 99.9% availability, p99 < 200 ms) create objective engineering targets and **error budgets** balancing feature velocity vs. stability.
3. **Fast Incident Triage (MTTR):** When a request crosses 15 microservices, metrics alert you *what* broke, traces show *where* it slowed down, and logs tell you *why*.

---

## 3. Intuition & Analogy
- **Circuit Breaker:** Just like an electrical circuit breaker in your house—if an appliance shorts out, the breaker trips **Open** immediately so the wiring doesn't catch fire and burn down the whole house. After a cooldown, you flip it **Half-Open** to test if the fault is fixed.
- **Three Pillars of Observability (Airplane):**
  - **Metrics:** Dashboard gauges (altitude, airspeed, fuel—continuous numbers).
  - **Logs:** The black-box flight recorder (timestamped discrete events).
  - **Traces:** A baggage-tracking tag showing every airport conveyor belt your bag passed through and how long it waited at each stop.

---

## 4. How It Works

### Circuit Breaker State Machine
```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: "Failure rate > threshold"
    Open --> HalfOpen: "Cooldown timer expires"
    HalfOpen --> Closed: "Probe requests succeed"
    HalfOpen --> Open: "Probe request fails"
```

### Resilience Patterns
1. **Timeouts:** Never make an unbounded network call; set connect + read timeouts based on downstream SLOs.
2. **Retries with Exponential Backoff + Jitter:** Retry transient `5xx`/network errors with `delay = min(cap, base * 2^attempt) + random_jitter` so clients don't synchronize into a thundering herd.
3. **Circuit Breaker:** Tracks recent failures; when error rate exceeds a threshold, trips **Open** and fails fast locally (returning cached/fallback data) without hitting the dying dependency.
4. **Bulkheads:** Isolate thread/connection pools per dependency (e.g., Payment pool vs. Recommendations pool) so a slow Recommendation service cannot starve Payment threads.

### SLIs, SLOs, SLAs & Error Budgets
- **SLI (Indicator):** Quantitative measurement (e.g., $\frac{\text{successful HTTP requests}}{\text{total HTTP requests}}$).
- **SLO (Objective):** Internal target for an SLI over a window (e.g., 99.9% over 30 days).
- **SLA (Agreement):** External legal/business contract with customers (usually looser than SLO, e.g., 99.5%, with financial credits on breach).
- **Error Budget:** $100\% - \text{SLO}$ (e.g., $0.1\%$ allowed downtime/errors before freezing risky releases).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **SLI / SLO / SLA** | Service Level Indicator (metric), Objective (internal goal), Agreement (external contract). |
| **Error Budget** | Allowable unreliability ($1 - \text{SLO}$) used to balance reliability work vs. new features. |
| **Circuit Breaker** | Fail-fast pattern with Closed, Open, and Half-Open states protecting failing dependencies. |
| **Bulkhead Pattern** | Partitioning resource pools (threads, connections) to contain failure blast radius. |
| **Exponential Backoff + Jitter** | Doubling retry wait times plus randomness to prevent synchronized retry storms. |
| **MTBF / MTTR** | Mean Time Between Failures / Mean Time To Recovery. |
| **Distributed Tracing** | Tracking a single request across microservices using a shared `trace_id` and `span_id`s. |

---

## 6. Worked Example / Numerical
**Scenario 1: Availability & Error Budget Math**
A service has a **99.9% ("three nines")** monthly availability SLO over a 30-day month:
- Total minutes in 30 days = $30 \times 24 \times 60 = 43{,}200\text{ minutes}$.
- Error budget = $1 - 0.999 = 0.001$ ($0.1\%$).
- Allowed downtime per month = $43{,}200 \times 0.001 = \mathbf{43.2\text{ minutes}}$.
- If traffic is 100M requests/month, allowed failed requests = $100{,}000{,}000 \times 0.001 = \mathbf{100{,}000\text{ errors}}$.

**Scenario 2: Serial vs. Parallel Dependency Availability**
Suppose Service A depends **serially** on Service B (99.9%) and Service C (99.9%):
$$A_{\text{total}} = 0.999 \times 0.999 = 0.998001 \approx \mathbf{99.8\%}$$
*(Every serial dependency lowers composite availability!)*
If Service B has **2 redundant active-active replicas** (each 99.9%):
$$A_{\text{parallel}} = 1 - (1 - 0.999)^2 = 1 - 0.001^2 = \mathbf{99.9999\%}\text{ (six nines!)}$$

---

## 7. Advantages, Disadvantages & Trade-Offs
| Pattern / Pillar | Advantages | Disadvantages |
| :--- | :--- | :--- |
| **Circuit Breakers + Fallbacks** | Prevents cascading timeouts; fast failure UX. | False trips if thresholds are too sensitive; fallback data may be stale. |
| **Metrics** | Tiny storage footprint; instant alerting & dashboards. | Low cardinality (cannot store `user_id` or `request_id` as labels). |
| **Logs** | Rich contextual debugging details. | Expensive to index/store at high QPS; needs structured JSON + sampling. |
| **Distributed Traces** | Pinpoints exact slow span across 20 services. | Overhead & storage cost—usually head/tail sampled (e.g., 1–5% of normal traffic, 100% of errors). |

---

## 8. Comparison Table
| Availability Target | Downtime / Year | Downtime / Month | Downtime / Week |
| :--- | :--- | :--- | :--- |
| **99% (Two Nines)** | 3.65 days | 7.31 hours | 1.68 hours |
| **99.9% (Three Nines)** | 8.77 hours | 43.8 minutes | 10.1 minutes |
| **99.99% (Four Nines)** | 52.6 minutes | 4.38 minutes | 1.01 minutes |
| **99.999% (Five Nines)** | 5.26 minutes | 26.3 seconds | 6.05 seconds |

---

## 9. Real-World Usage
- **Google SRE Error Budgets:** If a team burns its 30-day error budget due to a bad release, new feature launches pause until stability work restores headroom.
- **OpenTelemetry (OTel):** Industry-standard SDK/collector unifying metrics (Prometheus), logs, and traces (Jaeger/Tempo) with propagated `traceparent` HTTP/gRPC headers.
- **Netflix / Envoy Resilience:** Service meshes (Envoy/Istio) implement timeouts, retries, circuit breaking, and outlier detection at the proxy layer without duplicating logic in every language.

---

## 10. Common Misconceptions
1. **"More retries always improve reliability."**
   - *Reality:* Retrying at every layer (browser -> gateway -> Service A -> Service B -> DB) multiplies load by $3^4 = 81\times$ during an outage, turning a minor blip into a self-inflicted DDoS!
2. **"100% availability is the best SLO."**
   - *Reality:* Going from 99.99% to 99.999% costs 10x more engineering and hardware, and leaves zero error budget for deploying new features.
3. **"Monitoring and observability are the same."**
   - *Reality:* Monitoring watches known failure modes via pre-built dashboards; observability lets you ask *arbitrary new questions* about unknown failures using high-context logs and traces.

---

## 11. Quick Revision
- **SLI** = metric; **SLO** = internal target; **SLA** = external contract; **Error Budget** = $1 - \text{SLO}$.
- **Serial dependencies multiply** availability downward; **parallel redundancy** multiplies failure probabilities downward.
- **Circuit Breaker:** Closed -> Open (fail fast) -> Half-Open (probe).
- **Retries:** Always add **exponential backoff + jitter**, and cap total retry budget.
- **Observability:** **Metrics** (what), **Traces** (where), **Logs** (why).
- **1-Minute Spoken Interview Answer:** "Reliability starts with measurable SLIs and SLOs—like 99.9% availability, which gives a 43-minute monthly error budget. To prevent cascading failures across microservices, we enforce strict timeouts, retries with exponential backoff and jitter, bulkheads to isolate thread pools, and circuit breakers that fail fast when a dependency degrades. For observability, we combine metrics for alerting, distributed traces with a `trace_id` to pinpoint slow hops, and structured logs to debug root causes."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain the difference between SLI, SLO, and SLA.</summary>

- **Concise Answer (2–5 sentences):** An **SLI (Service Level Indicator)** is the actual measured metric, such as request success rate or p99 latency. An **SLO (Service Level Objective)** is the internal target threshold for that SLI (e.g., 99.9% of requests succeed over 30 days). An **SLA (Service Level Agreement)** is the formal external contract with customers, specifying penalties or credits if availability drops below a looser threshold (e.g., 99.5%).
- **Go Deeper:** Keeping the internal SLO tighter than the external SLA gives engineers an early warning buffer to fix reliability issues before breaching customer contracts.
- **Likely Follow-Up:** *What is an error budget?* Answer: $100\% - \text{SLO}$ (e.g., 0.1% for 99.9%), representing how much unreliability is acceptable in exchange for shipping features fast.
- **Common Trap:** Setting the SLO equal to the SLA—leaving zero margin for error before owing customer refunds.
</details>

<details>
<summary>2. [Basic] What are the three pillars of observability and when do you use each?</summary>

- **Concise Answer (2–5 sentences):** The three pillars are **Metrics** (numeric time-series like QPS, error rate, p99 latency), **Logs** (timestamped discrete event records), and **Traces** (end-to-end request timelines across services). Metrics tell you *something is wrong* (alerting), traces show *which service/span is slow or failing*, and logs give the *detailed error context* for why it happened.
- **Go Deeper:** Correlating all three using a shared `trace_id` allows an engineer to click from a p99 latency spike on a Grafana metric chart straight to the slow trace and its corresponding error logs.
- **Likely Follow-Up:** *Why shouldn't you put `user_id` or `request_id` as a Prometheus metric label?* Answer: High-cardinality labels cause a metric time-series explosion that can crash Prometheus with OOM.
- **Common Trap:** Logging every single successful request in full JSON at 50,000 RPS and wondering why logging costs more than the database.
</details>

<details>
<summary>3. [Intermediate] How does a Circuit Breaker work, and how is it different from simple retries?</summary>

- **Concise Answer (2–5 sentences):** Retries attempt to recover from *transient* single-request blips, whereas a Circuit Breaker detects *sustained* downstream failure and stops sending requests altogether to prevent cascading resource exhaustion. It transitions from **Closed** (normal) to **Open** (fail fast locally) when failures cross a threshold, and after a timeout enters **Half-Open** to test a few probe requests before closing again.
- **Go Deeper:** Without a circuit breaker, 1,000 RPS hitting a dead dependency with a 5-second timeout holds 5,000 threads hostage (Little's Law), crashing the caller too.
- **Likely Follow-Up:** *What should a service return when a circuit breaker is Open?* Answer: Either a graceful fallback (cached stale data, default recommendations) for non-critical paths, or an immediate `503` error for critical paths.
- **Common Trap:** Retrying aggressively *inside* an open circuit, or setting the circuit breaker's sample window too small (e.g., tripping on 2 out of 2 requests).
</details>

<details>
<summary>4. [Intermediate] Why is "jitter" essential when implementing exponential backoff retries?</summary>

- **Concise Answer (2–5 sentences):** Without jitter, if 10,000 clients fail at the same instant (e.g., a brief DB restart) and all use deterministic backoff ($1\text{s}, 2\text{s}, 4\text{s}$), they all wake up and retry at the exact same millisecond—creating synchronized "thundering herd" waves that keep knocking the recovering server back down. Adding random jitter spreads retries smoothly over time.
- **Go Deeper:** AWS recommends **Full Jitter**: `sleep = random(0, min(cap, base * 2^attempt))`, which minimizes both total completion time and peak contention.
- **Likely Follow-Up:** *What is a "retry storm" across microservice layers?* Answer: When 4 layers in a call chain each retry 3 times, a single bottom-layer failure triggers $3^4 = 81$ retries—prevented by only retrying at one layer or enforcing a global retry budget (e.g., max 10% extra traffic).
- **Common Trap:** Retrying non-idempotent `POST` requests without an idempotency key, or retrying `400 Bad Request` errors.
</details>

<details>
<summary>5. [Intermediate] Explain the Bulkhead pattern with a concrete example.</summary>

- **Concise Answer (2–5 sentences):** Named after ship hull compartments that prevent one leak from sinking the whole vessel, the Bulkhead pattern isolates resources (thread pools, connection pools, queues) per dependency or tenant. For example, if Checkout calls both Payments and Recommendations, giving Recommendations a separate bounded connection pool ensures a hung Recommendation service cannot exhaust connections needed by Payments.
- **Go Deeper:** Bulkheads also apply to multi-tenant queues: separating "free tier" and "enterprise tier" worker pools prevents one noisy free-tier user from starving enterprise customers.
- **Likely Follow-Up:** *What happens when a bulkhead's pool is full?* Answer: New requests to that specific dependency fail fast immediately (shedding load) while all other features continue working normally.
- **Common Trap:** Sharing one global HTTP client connection pool for all outbound microservice calls.
</details>

<details>
<summary>6. [Intermediate] How does distributed tracing work across asynchronous message queues like Kafka?</summary>

- **Concise Answer (2–5 sentences):** For synchronous HTTP/gRPC, the caller injects a `trace_id` and `span_id` into request headers (`traceparent`). For asynchronous queues, the producer injects the trace context into **message headers/metadata**, and the consumer extracts it to create a child (or linked) span when processing the message later.
- **Go Deeper:** Because queue lag can be minutes or hours, async traces often use **span links** rather than strict parent-child nesting so UI timelines stay readable.
- **Likely Follow-Up:** *How do you keep tracing overhead low at 100,000 RPS?* Answer: Head-based sampling (e.g., trace 1% of requests) or tail-based sampling (buffer spans briefly and keep 100% of traces that had errors or high p99 latency).
- **Common Trap:** Dropping trace context at async boundaries, leaving engineers blind to what happened after an event entered Kafka.
</details>

<details>
<summary>7. [Advanced] You have 5 microservices in a serial request path, and the product requires 99.9% end-to-end availability. What availability does each service need?</summary>

- **Concise Answer (2–5 sentences):** Because serial availabilities multiply ($A_{\text{total}} = A^5$), each individual service needs $0.999^{1/5} \approx \mathbf{99.98\%}$ availability—meaning 5x tighter error budget per service! This is why critical paths should minimize serial hard dependencies and use graceful degradation for non-essential calls.
- **Go Deeper:** If 2 of those 5 services are optional (e.g., personalization, analytics), making them fail-gracefully (soft dependencies) removes them from the availability product completely.
- **Likely Follow-Up:** *How does this relate to multi-AZ redundancy?* Answer: If each service runs active-active across 2+ AZs, its per-service availability easily jumps from 99.9% to 99.99%+.
- **Common Trap:** Assuming five 99.9% services in series gives 99.9% total availability ($0.999^5 \approx 99.5\%$, which is 5x worse!).
</details>

<details>
<summary>8. [Advanced] What is "load shedding" and how does it differ from rate limiting?</summary>

- **Concise Answer (2–5 sentences):** Load shedding is when a server proactively drops excess requests (returning `503`) based on its *own* health (CPU, memory, queue depth, or request latency) to avoid collapsing under overload. Rate limiting enforces *per-client* quotas regardless of server health. Under extreme overload, load shedding often drops low-priority traffic first while preserving critical requests (e.g., checkout over recommendations).
- **Go Deeper:** Techniques like **LIFO queuing with request deadlines** (CoDel / Adaptive Concurrency Limits) drop the *oldest* queued requests that have already timed out for the client, saving CPU for fresh requests that can still succeed.
- **Likely Follow-Up:** *Why is FIFO bad during a severe overload?* Answer: In FIFO, every request waits in the queue longer than the client's timeout, so the server spends 100% of its CPU processing requests whose clients already disconnected!
- **Common Trap:** Letting an overloaded server accept unbounded connections until it OOMs and takes minutes to reboot.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A service promises a 99.95% monthly SLO (30 days = 43,200 minutes). During the month, two incidents occur: a 12-minute outage and an 8-minute outage. How much error budget remains?
   - **Solution:**
     - Allowed downtime = $43{,}200 \times (1 - 0.9995) = 43{,}200 \times 0.0005 = 21.6\text{ minutes}$.
     - Used = $12 + 8 = 20\text{ minutes}$.
     - Remaining error budget = $21.6 - 20 = \mathbf{1.6\text{ minutes}}$ (7.4% remaining—freeze risky deploys!).

2. **Problem:** A checkout service depends serially on Auth (99.99%) and Payment (99.9%). Payment has two active-active providers behind a failover router, each 99.9% available. What is the composite availability?
   - **Solution:**
     - Payment availability with 2 parallel providers = $1 - (1 - 0.999)^2 = 0.999999$.
     - Composite availability = $0.9999 \times 0.999999 \approx \mathbf{99.9899\%}$.

---

## 14. Further Reading
- [Google SRE Book — Service Level Objectives & Error Budgets](https://sre.google/sre-book/service-level-objectives/)
- [AWS Builders' Library — Timeouts, Retries, and Backoff with Jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [OpenTelemetry Official Documentation](https://opentelemetry.io/docs/)

---
**Navigation:** [Previous: Back-of-the-Envelope Estimation](./08-back-of-the-envelope-estimation.md) | [Module Index](./README.md) | [Next: Common Design Questions Outlines](./10-common-design-questions-outlines.md)
