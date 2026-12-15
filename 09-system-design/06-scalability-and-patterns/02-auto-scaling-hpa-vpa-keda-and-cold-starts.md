# Auto-Scaling: HPA, VPA, KEDA & Cold Starts

> Why reactive autoscaling always trails sudden spikes—and how HPA, VPA (`Off` mode), KEDA, warm pools, and load shedding work together to survive 10x–100x bursts.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Infrastructure |
| **Level** | Intermediate |
| **Prerequisites** | [01 Stateless vs. Stateful Services](./01-stateless-vs-stateful-services.md), [07-10 Autoscaling](../07-reliability-and-unexpected-traffic/10-autoscaling.md) |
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
- **HPA (Horizontal Pod Autoscaler):** Kubernetes controller that adjusts replica count based on CPU, memory, or custom/Prometheus metrics (e.g., RPS per pod, active connections).
- **VPA (Vertical Pod Autoscaler):** Adjusts pod CPU/memory `requests` and `limits`. In production, **`Off` mode** (recommendations only, no automatic pod restarts) is recommended for stateful or real-time services so VPA doesn't evict live pods during a spike.
- **KEDA (Kubernetes Event-Driven Autoscaling):** Extends HPA to scale workloads—including **scale-from-zero**—directly on external event sources such as Kafka consumer lag, SQS/RabbitMQ queue depth, or Prometheus queries.
- **Cold Start:** The total delay from traffic arriving to a new instance serving at full speed (metrics scrape + controller sync + node provisioning + image pull + runtime/JIT/cache warmup).

## 2. Intuition & Mental Model
- **Analogy:** Hiring extra cashiers *after* the store line is already out the door. Even if the manager reacts in 30 seconds, each new cashier takes 60 seconds to walk from the breakroom and log into the register—meanwhile, the queue keeps growing.
- **Core Invariants:**
  1. **Reactive autoscaling cannot absorb an instantaneous spike.** It only shortens the duration of overload.
  2. **Backlog drain takes longer than backlog buildup** unless new capacity exceeds peak arrival rate ($C_{\text{new}} > \lambda_{\text{peak}}$).
  3. **Queue-depth / lag metrics** (KEDA) react much faster for async workers than CPU utilization.

## 3. How It Works Inside

```mermaid
flowchart LR
    T[Traffic / Queue Spike] --> M[Metrics / Event Source<br/>Prometheus or Kafka Lag]
    M --> C{Autoscaler}
    C -->|HPA: CPU / RPS| P[Scale Replicas 10 -> 100]
    C -->|KEDA: Queue Lag| W[Scale Workers 0 -> N]
    C -->|VPA Off Mode| R[Emit Right-Sizing<br/>Recommendations Only]
    P --> L[Cold-Start Lag:<br/>Pull + Boot + Warmup]
    L --> CA[Cluster Autoscaler / Karpenter<br/>if Nodes Full]
```
*Legend: HPA and KEDA drive horizontal replica changes (with cold-start lag and potential node-provisioning delay), while VPA in `Off` mode provides safe sizing recommendations without disrupting live pods.*

- **HPA Formula:**
  $$\text{desiredReplicas} = \left\lceil \text{currentReplicas} \times \frac{\text{currentMetricValue}}{\text{desiredMetricValue}} \right\rceil$$
  Default sync interval is 15s, plus metrics scraping (15–30s), plus stabilization windows (e.g., 5 minutes default for scale-down to prevent flapping).
- **Why VPA `Off` Mode for Stateful / Real-Time:** VPA `Auto` mode evicts and recreates pods to apply new CPU/RAM requests. On a stateful DB or real-time WebSocket/API tier, unexpected evictions during load spikes cause cascading reconnect storms. Running VPA in `Off` mode lets engineers apply right-sized requests during planned deploys.
- **KEDA:** Polls event sources (e.g., Kafka `consumer_lag` or SQS `ApproximateNumberOfMessages`) every few seconds, scales `0 -> 1` when messages arrive, and delegates `1 -> N` scaling to an underlying HPA it manages.

## 4. Worked Math / Estimation / Simulation
From `E:\Learning\SD-scratch\scalability_part1_math.py` (`simulation, illustrative`):
- **Baseline:** 10 pods, each serving **100 RPS** (total capacity = **1,000 RPS**).
- **Spike at $t = 0$:** Traffic jumps **10x** to **10,000 RPS**.
- **Cold-Start Lag Breakdown (No Warm Pool):**
  - Metrics scrape + HPA sync: `30s`
  - Pod scheduling + image pull + app startup/JVM warmup: `45s`
  - **Total reaction lag = `75s`**
- **Backlog & Drain Math:**
  - During `75s`, excess arrival = $10{,}000 - 1{,}000 = 9{,}000\text{ RPS}$.
  - If queued (unbounded), backlog at $t = 75\text{s}$ = $9{,}000 \times 75 = \mathbf{675{,}000\text{ requests}}$.
  - HPA targets 80% utilization -> scales to `125` pods (**12,500 RPS** capacity).
  - Net drain rate = $12{,}500 - 10{,}000 = 2{,}500\text{ RPS}$.
  - **Time to drain backlog** = $675{,}000 / 2{,}500 = \mathbf{270\text{ seconds (4.5 minutes)}}$ *after* pods are ready!
- **With Pre-Warmed Pool / Fast Lag (`15s` total lag):**
  - Backlog = $9{,}000 \times 15 = \mathbf{135{,}000\text{ requests}}$; drain time drops to **54 seconds**.

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x:** Standard HPA on CPU/RPS with `minReplicas >= 2` (multi-AZ) handles diurnal traffic smoothly.
- **10x:** CPU-based HPA lags behind I/O-bound or queue-bound workloads. Switch HPA to **custom RPS / concurrency / queue-lag metrics (KEDA)** and maintain **20–30% headroom** (target utilization 60–70% instead of 90%).
- **100x:**
  - Pod autoscaling hits **node capacity limits**—waiting 2–5 minutes for Cluster Autoscaler / Karpenter to boot new VMs is fatal for latency SLOs.
  - Use **warm node pools / over-provisioned pause pods**, **bounded queues + load shedding** (so backlog doesn't grow to 675,000 requests), and **predictive pre-scaling** for known events (live sports, flash sales).

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Death spiral on CPU HPA** | Pods OOM/crash before HPA scales | Pod enters GC thrashing or blocks on downstream; CPU looks low or metrics scrape times out | Scale on **inflight concurrency / RPS / queue lag**; set readiness probes + load shedding |
| **VPA `Auto` eviction storm** | Rolling outages during peak traffic | VPA evicts pods to resize CPU/RAM mid-spike | Set VPA to **`Off` mode** for stateful/real-time tiers |
| **KEDA scale-from-zero cold start** | First 1,000 events wait 30–60s | Container image pull + runtime init on cold node | Keep `minReplicas = 1` for latency-sensitive queues; pre-pull images |
| **Scale-down flapping** | Pods constantly created/terminated | Aggressive scale-down stabilization window | Use default 5-minute scale-down stabilization; scale up fast, scale down slow |
| **100x spike starves node pool** | Pods stuck in `Pending` state | Underlying EC2/GCE nodes exhausted; VM boot takes minutes | Maintain low-priority "buffer/pause" pods that evict instantly for real pods |

## 7. Trade-Offs & Alternatives

| Mechanism | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **HPA (CPU / Custom Metrics)** | Built-in to K8s; great for gradual/diurnal HTTP load | 30–90s reaction lag; CPU is a poor proxy for I/O wait | Stateless HTTP/gRPC APIs with custom RPS/latency metrics |
| **VPA (`Off` Mode)** | Zero disruption; data-driven right-sizing | Requires manual/CI apply; doesn't handle bursts | Stateful services, databases, real-time gateways |
| **KEDA** | Scales on exact queue/topic lag; supports scale-to-zero | Cold-start penalty from zero; polling interval overhead | Async workers (Kafka, SQS, RabbitMQ), batch/AI jobs |
| **Static Headroom + Load Shedding** | Zero cold-start lag; predictable cost | Pays for idle capacity during off-peak | Extreme low-latency tiers or 100x flash-crowd absorbers |

## 8. When to Use (and When NOT to Use)
- **Use HPA + Custom Metrics** for stateless request-serving tiers, paired with load shedding for the first 30–60s of a spike.
- **Use KEDA** for event-driven consumers (Kafka, SQS) where queue lag—not CPU—measures true backlog.
- **Use VPA in `Off` mode** to audit and right-size resource requests without risking mid-spike pod evictions.
- **Do NOT** run HPA and VPA `Auto` on the *same* CPU metric—they will fight each other in an infinite feedback loop.

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is CPU utilization often a bad autoscaling metric for web APIs?</summary>

- **Concise Answer:** Most web APIs are I/O-bound (waiting on DBs, caches, or downstream RPCs), so thread pools and queues saturate long before CPU hits 80%.
- **Go Deeper:** Conversely, during a GC pause or downstream timeout, CPU can drop while latency explodes.
- **Common Trap:** Relying on default 80% CPU HPA for every microservice.
</details>

<details>
<summary>2. [Intermediate] Why is VPA `Off` mode recommended for stateful or real-time services?</summary>

- **Concise Answer:** VPA `Auto` mode must evict and restart pods to change CPU/memory requests, which causes downtime or connection storms on stateful/real-time tiers.
- **Go Deeper:** In `Off` mode, VPA still observes actual usage and publishes recommendations so teams can apply them safely during planned maintenance windows.
- **Common Trap:** Enabling VPA `Auto` on a database or WebSocket gateway in production.
</details>

<details>
<summary>3. [Intermediate] How does KEDA improve on standard HPA for Kafka or SQS workers?</summary>

- **Concise Answer:** KEDA scales directly on external event metrics (like Kafka consumer lag or SQS queue depth) and supports scaling to and from zero replicas.
- **Go Deeper:** Remember that in Kafka, max useful consumer replicas are bounded by the **number of topic partitions**—scaling KEDA past partition count leaves extra pods idle.
- **Common Trap:** Setting KEDA `maxReplicas: 100` on a Kafka topic with only 12 partitions.
</details>

<details>
<summary>4. [Advanced] Walk through what happens in the first 60 seconds of an instant 10x traffic spike with HPA.</summary>

- **Concise Answer:** For the first ~60–75s (scrape + sync + pod boot + warmup), capacity stays at 1x while arrival is 10x. Unbounded queues build massive backlogs that take minutes to drain even after scaling completes.
- **Go Deeper:** Bounded queues + priority load shedding drop excess traffic immediately so p99 for admitted requests stays within SLO while new pods boot.
- **Common Trap:** Assuming autoscaling eliminates the need for rate limiting or load shedding.
</details>

<details>
<summary>5. [Advanced] How do you eliminate VM/node provisioning delay during a 100x spike?</summary>

- **Concise Answer:** Use over-provisioning "pause" pods (low-priority dummy pods reserving warm node headroom) that are immediately preempted when real workload pods scale up.
- **Go Deeper:** Combine pause pods with fast node provisioners (like Karpenter) and pre-pulled container images.
- **Common Trap:** Waiting 3–5 minutes for a cold cloud VM to boot, join the cluster, and pull a 2 GB container image during an outage.
</details>

## 10. Further Reading
- [Kubernetes Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Kubernetes Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)
- [KEDA — Kubernetes Event-driven Autoscaling](https://keda.sh/)

---

**Navigation:** [Prev: 01 Stateless vs. Stateful Services](./01-stateless-vs-stateful-services.md) | [Module Index](./README.md) | [Next: 03 Read/Write Splitting & CQRS](./03-read-write-splitting-and-cqrs.md)
