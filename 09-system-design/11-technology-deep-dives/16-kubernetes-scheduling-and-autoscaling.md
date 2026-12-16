# Kubernetes Scheduling & Autoscaling (Component Deep Dive)

> Declarative container orchestration control plane pairing bin-packing scheduling with reactive autoscaling (HPA, VPA, KEDA, Cluster Autoscaler / Karpenter)—effective for gradual growth, but constrained by pod startup latency and control-plane API limits during 10x–100x flash crowds.

| Metadata | Value |
| :--- | :--- |
| **Category** | Compute / Orchestration |
| **Level** | Intermediate |
| **Prerequisites** | [etcd & ZooKeeper](./12-etcd-and-zookeeper.md), [Prometheus & OpenTelemetry](./15-prometheus-and-opentelemetry.md) |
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

Running microservices on static VMs leads to either **under-utilization** (paying for peak capacity 24/7) or **outages** when traffic surges. Manual capacity planning also fails when queue backlogs or custom business metrics spike unpredictably.

**Kubernetes Scheduling & Autoscaling** automates placement and elasticity across three layers:
1. **kube-scheduler:** Places pods onto nodes based on resource `requests`, affinity, taints/tolerations, and topology spread.
2. **Pod Autoscalers:** **HPA** (horizontal replicas on CPU/custom Prometheus metrics), **VPA** (vertical CPU/RAM sizing), and **KEDA** (event-driven scale-from-zero on queue/topic lag).
3. **Node Autoscalers:** **Karpenter** or **Cluster Autoscaler** provisions right-sized cloud VMs when pods become `Pending`.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    Metrics["Metrics Server / Prometheus / Kafka Lag"] -->|"Poll (15s)"| Auto["HPA / KEDA / VPA"]
    Auto -->|"Update Replicas"| API["kube-apiserver + etcd"]
    API -->|"Watch Pending Pods"| Sched["kube-scheduler (Filter & Score)"]
    Sched -->|"Bind Pod"| Node["Existing Node (kubelet)"]
    Sched -.->|"Unschedulable (Pending)"| NodeAuto["Karpenter / Cluster Autoscaler"]
    NodeAuto -->|"Provision VM (30–90s)"| Cloud["Cloud Provider API"]
```

**Legend:**
- **kube-scheduler (Filter → Score):** Filters out nodes lacking `requests`, failing taints, or violating topology spread; scores remaining nodes (e.g., `LeastAllocated` vs `MostAllocated` bin-packing) and binds the pod in `etcd`.
- **HPA (Horizontal Pod Autoscaler):** Polls metrics every 15s (default) and computes `desiredReplicas = ceil[currentReplicas * (currentMetric / desiredMetric)]`, applying stabilization windows (default 5 min for scale-down) to prevent flapping.
- **VPA (Vertical Pod Autoscaler):** Observes historical CPU/memory usage. **`Off` mode** is recommended for stateful or real-time services (emits recommendations without evicting/restarting pods mid-traffic); `Auto` mode evicts pods to apply new `requests`.
- **KEDA:** Bridges external event sources (Kafka consumer lag, SQS depth, Redis lists) to HPA, enabling **scale-from-zero (`0 -> N`)** for bursty async workers.

---

## 3. Key Configuration & Design Decisions

| Decision | Guidance | Impact |
| :--- | :--- | :--- |
| **Requests vs Limits** | Set `requests` accurately (`memory request == limit` for Guaranteed QoS; avoid strict CPU `limits` if latency-sensitive) | CPU `limits` trigger CFS throttling even when node has idle CPU; inaccurate `requests` break HPA math |
| **VPA Mode** | Use `updateMode: "Off"` for stateful/real-time workloads; never run VPA on CPU/RAM alongside HPA on the same metric | Prevents VPA and HPA from fighting each other and avoids unexpected pod evictions |
| **Topology Spread** | `topologySpreadConstraints` across AZs (`maxSkew: 1`) | Survives single-AZ failure without losing >33% capacity |
| **PodDisruptionBudget (PDB)** | Set `minAvailable` or `maxUnavailable` on stateful/critical services | Protects availability during node drains and rolling upgrades |
| **Karpenter vs Cluster Autoscaler** | Karpenter for fast, instance-diverse provisioning (~30–45s); CA for fixed Auto Scaling Groups | Karpenter eliminates pre-defined node-group bottlenecks and consolidates fragmented nodes |

### Worked Sizing Example (Illustrative)
1. **HPA Scaling:** A service has `10` pods, target CPU = `50%`, and current CPU = `85%`:
   - `desiredReplicas = ceil(10 * (85 / 50)) = ceil(17.0) = 17 pods`.
2. **KEDA Queue Lag Scaling:** A Kafka consumer group has `50,000` lagged messages with KEDA threshold = `1,000` messages/pod:
   - `desiredReplicas = ceil(50,000 / 1,000) = 50 pods` (clamped by `maxReplicaCount`).

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Horizontal Scale (1x → 10x):** HPA + Karpenter smoothly scales stateless services and async workers from tens to hundreds of pods within 1–3 minutes.
- **Where It Stops (10x → 100x):**
  1. **Cold-Start & Image-Pull Latency:** Even with Karpenter, provisioning a new VM (30–60s) + pulling a 2 GB container image (20–60s) + JVM/app warmup (15–30s) = **1–2.5 minutes** before a new pod passes `readinessProbe`.
  2. **etcd & kube-apiserver Watch Storms:** Scaling thousands of pods simultaneously floods `kube-apiserver` and `etcd` with list/watch events, slowing down scheduling throughput (~100–200 pods/s).
  3. **IP Exhaustion:** VPC CNI (e.g., AWS EKS) assigns an ENI/IP per pod; rapid 100x scaling can exhaust subnet CIDR IPs.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Symptom | Mitigation |
| :--- | :--- | :--- |
| **HPA + VPA Thrashing** | Pods scale out and get evicted/restarted in a loop | Never target CPU/RAM in both HPA and VPA; keep VPA in **`Off` mode** for recommendations only |
| **OOMKill Cascade** | Under-estimated `memory limits` kill pods during spikes, shifting load to remaining pods | Size memory `requests == limits` from load tests; configure **load shedding** before memory saturates |
| **PDB Blocks Node Drain** | `minAvailable: 100%` or `1` on a 1-replica pod prevents cluster upgrades/scale-in | Always leave `maxUnavailable >= 1` (or `minAvailable < replicas`) |
| **Flapping Scale-Down** | Pods scale down too fast after a brief dip, then suffer cold-start on next wave | Tune HPA `stabilizationWindowSeconds: 300` (5 min) for scale-down |

---

## 6. Behaviour Under Traffic Spikes

- **10x Spike (Gradual or 1–2 min Ramp):**
  - HPA (polling every 15s) detects CPU/custom RPS surge and scales pods. If nodes have **headroom (buffer pods)**, new pods start in 10–30s. If nodes are full, Karpenter provisions VMs in ~45s.
- **100x Spike (Instant Flash Crowd / Live Event):**
  - **HPA is too slow** for instantaneous 100x spikes: a 10x–100x jump in 5 seconds overwhelms existing pods during the **60–120s** control-loop + node-boot + image-pull window, causing OOMKills and retry storms.
  - **Survival Patterns:**
    1. **Over-provisioned Buffer Pods (Balloon Pods):** Run low-priority pause pods (`PriorityClass: -1`) that reserve warm nodes; real pods preempt them in **<5 seconds** without waiting for cloud VM boot.
    2. **Pre-warming:** Scale out ahead of known events (sports, product drops) via scheduled `minReplicas`.
    3. **Edge Rate Limiting & Shedding:** Shed excess traffic at the API Gateway/Envoy layer so existing pods stay healthy while autoscaling catches up.

---

## 7. Trade-Offs & Alternatives

| Approach | Cold Start | Operational Control | Best Fit |
| :--- | :--- | :--- | :--- |
| **Kubernetes (HPA + KEDA + Karpenter)** | 15s–2 min (node/image) | High (custom networking, GPUs, sidecars) | General microservices, stateful workloads, ML/batch workers |
| **AWS Lambda / Cloud Run** | 50 ms–2s | Low (execution limits, no custom kernel/DaemonSets) | Spiky, unpredictable, short-lived HTTP/event handlers |
| **Nomad** | 5–30s | Medium | Simpler operational footprint than K8s without CRD/etcd complexity |

---

## 8. When to Use (and When NOT to Use)

**Use Kubernetes Autoscaling (HPA / VPA `Off` / KEDA) when:**
- You run multi-service workloads needing **predictable cost**, **bin-packing**, **custom metrics scaling** (Prometheus/KEDA), and **multi-cloud portability**.

**Do NOT rely solely on reactive K8s autoscaling when:**
- Traffic jumps **100x in <10 seconds** without warning—pair with **balloon buffer pods**, **API rate limiting**, or **serverless functions** at the edge.

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** Kubernetes, HPA, VPA (`Off` mode), KEDA, Karpenter / Cluster Autoscaler, Prometheus Adapter, Metrics Server.
- **Critical Monitoring Signals:**
  - `kube_pod_status_phase{phase="Pending"}` duration (alerts on node provisioning delays or IP exhaustion).
  - `kube_horizontalpodautoscaler_status_desired_replicas` vs `current_replicas` (detects `maxReplicas` ceiling hits).
  - `container_cpu_cfs_throttled_periods_total` (detects CPU limit throttling).
  - `scheduler_pending_pods` & `apiserver_request_duration_seconds`.
- **Cost Notes:** Over-sized `requests` waste 30–50% of cluster spend; Karpenter **consolidation** (`WhenUnderutilized`) + **Spot instances** for stateless/KEDA workers typically cuts compute bills by 40–70%.

---

## 10. Interview Questions

<details>
<summary>1. Why does reactive HPA fail during an instant 100x flash crowd, and how do you solve it?</summary>

HPA has a cumulative lag: metrics scrape (15–30s) + HPA sync loop (15s) + node provisioning (45s) + image pull & readiness probe (20–60s) = **~2 minutes**. Existing pods crash before new ones are ready. Solve it with **low-priority balloon/pause pods** (pre-warmed warm capacity), **circuit breaking / load shedding** at the gateway, and **pre-scaling** for scheduled events.

</details>

<details>
<summary>2. Why is VPA `Off` mode recommended for stateful or real-time services?</summary>

VPA `Auto` mode applies new CPU/memory `requests` by **evicting and restarting** running pods. For stateful sets (databases, Kafka) or latency-sensitive real-time services, unexpected pod evictions cause leader elections, cache cold-starts, and SLA breaches. `Off` mode safely outputs right-sizing recommendations for controlled rollout during maintenance windows.

</details>

<details>
<summary>3. When should you use KEDA instead of standard HPA?</summary>

Standard HPA cannot scale a Deployment **to or from zero (`0 <-> N`)** and only natively understands CPU/memory without custom metric adapters. **KEDA** natively polls 60+ event sources (Kafka lag, SQS, RabbitMQ, Prometheus) and scales from `0` to `N` when work arrives—ideal for bursty async workers and GPU batch jobs.

</details>

<details>
<summary>4. Why do many production teams avoid setting CPU `limits` on latency-sensitive pods?</summary>

Linux CFS (Completely Fair Scheduler) enforces CPU `limits` over strict 100 ms quota periods. A bursty thread that uses its 100 ms quota in 10 ms gets **throttled for the remaining 90 ms**, spiking p99 tail latency even when the host node has 70% idle CPU. Keeping CPU `requests` accurate while omitting CPU `limits` (while still setting `memory requests == limits`) avoids CFS throttling.

</details>

<details>
<summary>5. How does Karpenter improve on the traditional Cluster Autoscaler?</summary>

Cluster Autoscaler relies on pre-configured Cloud Auto Scaling Groups (ASGs) of fixed instance types. **Karpenter** talks directly to cloud EC2/VM APIs, inspects the exact `requests` and `affinity` of `Pending` pods, provisions the cheapest optimal instance mix in ~30–45s, and continuously **consolidates** underutilized nodes.

</details>

---

## 11. Further Reading

- Kubernetes Autoscaling Documentation (HPA, VPA): https://kubernetes.io/docs/concepts/workloads/autoscaling/
- KEDA (Kubernetes Event-driven Autoscaling): https://keda.sh/
- Karpenter Best Practices: https://karpenter.sh/docs/

---

**Navigation:** [Prev: Prometheus & OpenTelemetry](./15-prometheus-and-opentelemetry.md) | [Module Index](./README.md) | [Next: Cloudflare Workers & Edge KV](./17-cloudflare-workers-and-edge-kv.md)
