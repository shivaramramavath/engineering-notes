# Autoscaling (System Design Pattern)

> Dynamically adjust compute capacity to match demand using reactive, scheduled, predictive, and event-driven strategies—while accounting for cold starts, warm pools, and downstream bottlenecks.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Unexpected Traffic |
| **Level** | Intermediate |
| **Prerequisites** | [Capacity Planning & Headroom](./11-capacity-planning-and-headroom.md), [Queue-Based Load Leveling](./09-queue-based-load-leveling.md) |
| **Time to Read** | 25 minutes |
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

Static provisioning forces an ugly trade-off:
- **Provision for peak (10x):** You waste 70–90% of compute spend during off-peak hours.
- **Provision for average (1x):** Daily peaks or unexpected viral spikes overwhelm servers, causing high tail latency and outages.

Autoscaling solves cost-efficiency under predictable cycles, **but naive reactive autoscaling is too slow for sudden 10x–100x spikes** because metric scraping, pod scheduling, image pulling, and JVM/runtime warmup can take **2–10 minutes**—plenty of time for an outage to finish.

---

## 2. Forces & Constraints

| Strategy | Best For | Weakness |
| :--- | :--- | :--- |
| **Reactive (HPA / Target Tracking)** | Gradual diurnal ramps (`2x–3x` over hours). | Lags sudden spikes by `2–10 min` (metric window + boot + warmup). |
| **Scheduled** | Known events (9 AM market open, flash sales, live sports). | Wastes money if traffic doesn't arrive; misses surprise spikes. |
| **Predictive (ML / Historical)** | Recurring weekly/daily patterns. | Fails on black-swan / viral events with no historical precedent. |
| **Event-Driven (KEDA)** | Queue/topic lag, scale-to-zero workers. | Can over-scale workers and crush a non-autoscaling database. |

---

## 3. The Pattern & Diagram

```mermaid
flowchart LR
    M["Metrics / Queue Lag (Prometheus / Kafka)"] -->|"Every 15-30s"| C["Autoscaler (HPA / KEDA)"]
    S["Schedule / Predictive Forecast"] -->|"Pre-warm before spike"| C
    C -->|"Scale Replicas (Min..Max)"| WP["Warm Pool / Pre-pulled Nodes"]
    WP -->|"Fast Attach (<30s)"| P["Active Pods"]
    P -->|"Readiness Probe"| LB["Load Balancer"]
```
*Legend: Reactive metrics (HPA/KEDA) and proactive schedules drive scaling, while warm pools and readiness probes shield users from cold-start latency.*

---

## 4. Step-by-Step Flow

1. **Choose the Right Signal (Avoid CPU-Only Traps):**
   - Scale stateless APIs on **RPS per pod, active concurrency, or p95 latency**—not just CPU (a service blocked on DB I/O has low CPU while dying).
   - Scale async workers on **queue lag / message age** via KEDA.
2. **Kubernetes HPA / VPA / KEDA Roles (Verified 2026):**
   - **HPA (Horizontal Pod Autoscaler):** Scales replica count using CPU, memory, or custom/Prometheus metrics.
   - **VPA (Vertical Pod Autoscaler):** Adjusts pod CPU/memory requests. **Use VPA in `Off` (recommendation-only) mode for stateful or real-time services** so VPA doesn't evict and restart live pods during a spike.
   - **KEDA (Kubernetes Event-driven Autoscaling):** Scales deployments (including scale-from-zero) directly from Kafka consumer lag, SQS depth, or Prometheus queries.
3. **Mitigate Cold Starts:**
   - **Warm Pools (EC2 Auto Scaling / Karpenter over-provisioning):** Keep pre-initialized instances/nodes with container images already pulled and caches warmed, ready to join the LB in seconds.
   - **Pod Disruption Budgets (PDB) & Readiness Probes:** Ensure new pods only receive traffic after JIT/connection-pool warmup completes, and scale-down respects `stabilizationWindowSeconds` to prevent thrashing.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### Cold-Start Gap Math (Illustrative)

Suppose a flash crowd jumps load from `1,000 RPS` (`10 pods` @ `100 RPS/pod`) to `10,000 RPS` (**10x spike**) at $t = 0$:
- **Reactive HPA timeline (no warm pool):**
  - Metric scrape + evaluation window: `45 s`
  - Cluster Autoscaler / Karpenter provisions new VM nodes: `90 s`
  - Image pull + app boot + JIT/cache warmup: `60 s`
  - **Total time to new capacity:** `~195 s` (`3.25 minutes`)
- **During those `195 s`:** Excess arrival is $9,000\text{ RPS} \times 195\text{ s} = \mathbf{1,755,000\text{ excess requests}}$. Without **load shedding / backpressure** or a **warm pool**, the existing `10 pods` are buried and crash before pod #11 ever becomes Ready.

### Behaviour Under 10x & 100x Unexpected Spikes

- **10x Spike:**
  - **With Warm Pool + Shedding:** Existing pods shed `9,000 RPS` immediately (`429`/`503`) to stay healthy at `1,000 RPS`. Pre-warmed standby pods attach in `10–30 s`, ramping capacity toward `10,000 RPS` without an outage.
- **100x Spike (`100,000 RPS`):**
  - **Autoscaling hits hard ceilings:** Cloud API rate limits, VPC IP exhaustion (subnet CIDR full), container registry throttling, and **downstream database limits** (`max_connections`, write IOPS) prevent scaling compute `100x`.
  - **Mandatory `maxReplicas` cap:** Always set a hard `maxReplicas` ceiling below what would overwhelm your downstream DB or exhaust your VPC subnet. Beyond `maxReplicas`, **edge rate limiting, CDN caching, and virtual waiting rooms** must absorb the 100x surge.

---

## 6. Where It Breaks

1. **Scaling Compute Into a Fixed Database:** Scaling API pods from `10` to `200` multiplies DB connections `20x`, causing a connection-pool storm that crashes the primary DB.
2. **Thrashing / Flapping:** Aggressive scale-down immediately after a spike causes cold-start pain again 2 minutes later when retries arrive. Always configure a **cooldown / stabilization window** (e.g., 5–10 minutes for scale-down).
3. **Thundering Herd on Startup:** 100 newly booted pods simultaneously query the config service, auth service, and cold Redis keys, causing a self-inflicted DDoS.
4. **Autoscaler Blindness on OOM:** If traffic spikes memory faster than HPA's 15–30s scrape loop, pods OOM-kill and restart—reducing capacity *during* the spike ("death spiral").

---

## 7. Variants & Combining with Other Patterns

- **Buffer Pods (Over-Provisioning):** Run low-priority "pause" placeholder pods in Kubernetes that reserve spare node capacity; when a spike hits, real pods immediately evict placeholders and start in `< 5 s` instead of waiting for cloud VM provisioning.
- **Scheduled Pre-Scaling + Reactive Trim:** Schedule `3x` capacity 15 minutes before a known event (e.g., product drop), then let HPA handle fine-grained adjustments.
- **Autoscaling + Load Shedding:** Shed excess traffic *while* autoscaling catches up; never let existing pods drown waiting for new ones.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Kubernetes HPA, VPA, and KEDA (2026):** Kubernetes documents HPA for horizontal scaling on custom/external metrics and VPA `Off` mode to avoid disruptive pod restarts on stateful or latency-sensitive workloads; KEDA provides event-driven scaling (including scale-to-zero) based on Kafka/SQS/Prometheus lag (https://kubernetes.io/docs/, https://keda.sh/).
- **DOCUMENTED — AWS EC2 Auto Scaling Warm Pools:** AWS provides Warm Pools of pre-initialized, stopped/hibernated EC2 instances with OS and app dependencies pre-loaded so instances join load balancers much faster than cold launches (https://docs.aws.amazon.com/autoscaling/).
- **INFERRED — Live Event Streaming & Ticketing Platforms:** Platforms hosting live sports or ticket drops combine **scheduled pre-warming** (30–60 minutes before kickoff/on-sale) with **virtual waiting rooms** so reactive autoscaling never has to chase a vertical `100x` cliff at `t = 0`.

---

## 9. Interview Questions

<details>
<summary>1. Why can reactive CPU-based autoscaling fail catastrophically during a sudden 10x traffic spike?</summary>

Two reasons: (1) **Lag**—CPU averaging windows + VM/pod startup + warmup take 2–5 minutes, during which existing pods saturate and crash; (2) **Wrong metric**—if pods block on a slow database or external API, CPU stays low (`15%`) even though all worker threads are stuck and latency is `10 s`, so CPU-based HPA never triggers!
</details>

<details>
<summary>2. Why is VPA `Auto` mode dangerous for real-time or stateful services, and what should you use instead?</summary>

VPA `Auto` mode updates a pod's CPU/memory requests by **evicting and recreating the pod**. Under a traffic spike, evicting live pods reduces active capacity right when you need it most (and disrupts stateful connections/caches). Use VPA in **`Off` mode** to generate sizing recommendations for humans/CI, while using HPA/KEDA for live scaling.
</details>

<details>
<summary>3. Your HPA scaled API pods from 10 to 100 during a spike, and suddenly the entire site went down. Why?</summary>

You scaled stateless compute without bounding **downstream stateful dependencies**. Each pod opened a pool of, say, `20` DB connections—jumping from `200` to `2,000` connections—exhausting PostgreSQL `max_connections` and CPU on connection/lock contention. Always cap `maxReplicas` or insert a connection pooler (PgBouncer/Vitess) and queue-based load leveling.
</details>

<details>
<summary>4. How do you eliminate the 90-second cloud VM provisioning delay in Kubernetes without paying for 100% idle peak pods?</summary>

Use **over-provisioning placeholder ("pause") pods** with negative `PriorityClass` (or warm pools). The placeholder pods hold empty room on pre-booted nodes at minimal cost (or run preemptible batch jobs). When a spike arrives, the real API pods immediately preempt the placeholders and schedule onto warm nodes in seconds while Karpenter/Cluster Autoscaler asynchronously replaces the buffer behind the scenes.
</details>

<details>
<summary>5. What happens if scale-down happens as fast as scale-up?</summary>

**Autoscaler thrashing:** traffic dips briefly, HPA kills 30 pods (dropping active connections and warm caches), then traffic ticks up or retries arrive, forcing cold starts again. Configure asymmetric scaling: **fast scale-up** (e.g., +100% per 30s) and **slow scale-down** (e.g., `stabilizationWindowSeconds: 300`, max -10% per minute).
</details>

---

## 10. Further Reading

- [Kubernetes HPA & VPA Documentation](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [KEDA — Kubernetes Event-driven Autoscaling](https://keda.sh/)
- [Capacity Planning & Headroom](./11-capacity-planning-and-headroom.md)

---

**Navigation:** [Prev: Queue-Based Load Leveling](./09-queue-based-load-leveling.md) | [Module Index](./README.md) | [Next: Capacity Planning & Headroom](./11-capacity-planning-and-headroom.md)
