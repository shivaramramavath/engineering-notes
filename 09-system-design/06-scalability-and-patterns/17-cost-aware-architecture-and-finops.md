# Cost-Aware Architecture & FinOps

> Designing high-scale distributed systems that optimize unit economics—eliminating hidden cross-AZ egress taxes, over-provisioned peak fleets, and runaway autoscaling bills under 10x–100x spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Architecture & Cloud Economics |
| **Level** | Intermediate |
| **Prerequisites** | [14 — Edge Compute & Serverless](./14-edge-compute-and-serverless-at-scale.md), [16 — Zero-Downtime Schema Migrations](./16-zero-downtime-schema-migrations.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-is-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
Every architectural decision has a unit-cost curve. Naive cloud architectures routinely waste **40–70% of their infrastructure spend** on:
- **Cross-AZ & NAT Gateway Data Transfer Taxes:** Chatty microservices bouncing payloads across Availability Zones (`$0.01/GB` each side) or routing S3/DynamoDB calls through NAT Gateways (`$0.045/GB`).
- **Peak-Sized 24/7 Compute:** Running 100% of peak capacity around the clock instead of **Reserved/Savings Plans for baseline + Spot/Autoscaling for bursts**.
- **Unbounded Observability & Storage:** Retaining `1 PB` of debug logs in hot storage instead of tiering or sampling.

**FinOps & Cost-Aware Architecture** embeds **cost-per-request / cost-per-tenant** as a first-class SLO alongside latency and availability.

---

## 2. Intuition & Mental Model
- **Cross-AZ Egress** is like **paying a toll bridge every time two employees in the same company walk across the hall**: if Service A in AZ-1 always calls Service B in AZ-2 instead of AZ-1, you pay a network tax on every single RPC.
- **Compute Purchasing** is like **owning vs. renting**: buy a long-term lease (**Reserved**) for the cars you drive every day, rent **Spot** cars for weekend surges, and never leave 80 buses idling in the parking lot at 3 AM.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    U[Traffic] --> EDGE[CDN / Edge Cache: Offloads 90% Egress]
    EDGE --> AZ1[AZ-1: Topology-Aware Routing]
    AZ1 -->|Local AZ Call: $0.00/GB| S1[Service B in AZ-1]
    AZ1 -.->|Cross-AZ Fallback Only: $0.01/GB| S2[Service B in AZ-2]
    AZ1 --> EP[VPC Gateway Endpoint: $0.00/GB to S3/DDB]
```

*Legend:* **CDN Offload** cuts internet egress; **Topology-Aware Routing** keeps RPCs inside the same AZ (`$0/GB`) unless an AZ is unhealthy; **VPC Endpoints** bypass NAT Gateway data-processing fees.

---

## 4. Worked Math / Estimation / Simulation

### 1. The Hidden Cross-AZ Egress Tax
Suppose a microservice tier handles `10,000 RPS` with `50 KB` internal payloads across 3 Availability Zones. With naive round-robin load balancing, `2/3` (`66%`) of calls cross AZ boundaries (at `$0.01/GB` cross-AZ transfer):
- **Bandwidth:** $10,000 \times 50\text{ KB} = \mathbf{0.477\text{ GB/s}} = \mathbf{1,207\text{ TB/month}}$ (`1,235,962 GB/mo`).
- **Naive Cross-AZ Bill (1x):** $1,235,962 \times 0.66 \times \$0.01 = \mathbf{\$8,157/\text{month}}$.
- **At 10x Traffic:** **`$81,573/month`** (*nearly $1M/year* just for internal east-west network hops!).
- **Fix:** **Topology-Aware Routing** (Envoy/Kubernetes `TrafficDistribution: PreferClose`) keeps `~95%` of calls in-AZ, cutting that bill by **`~90%`**.

### 2. Baseline + Burst Compute Math
Suppose peak requires `100` instances (`$0.20/hr` On-Demand), while 22 hours/day only need `20` instances:
- **Naive 24/7 Peak Fleet:** $100 \times \$0.20 \times 720\text{ hrs} = \mathbf{\$14,400/\text{month}}$.
- **FinOps Hybrid:** `20` Reserved (`$0.12/hr` = `$1,728/mo`) + `80` Spot/Autoscaled for `2 hrs/day` (`$0.06/hr * 60 hrs` = `$288/mo`) = **`$2,016/month`** (**86% cost reduction**).

### 3. Storage Tiering (1 PB Cold Logs)
- `1 PB` (`1,000,000 GB`) in S3 Standard (`$0.023/GB`) = **`$23,000/month`** vs. S3 Glacier Instant Retrieval (`$0.004/GB`) = **`$4,000/month`** (**82.6% savings** with millisecond retrieval).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x:** Reserved baseline handles steady load; topology-aware routing keeps east-west egress near zero.
- **10x (Business Growth / Peak Event):** **Unit economics** (`cost / 1M requests`) should *decrease* or stay flat due to caching and compression (`zstd` / `protobuf`). If unit cost *rises* at 10x, check for cross-AZ chatter, NAT Gateway bottlenecks, or full-rate debug logging.
- **100x (DDoS / Bot Scrape / Runaway Spike):** Uncapped autoscaling during a 100x bot attack can generate a **$100k+ surprise cloud bill in hours**. **Defense:** Edge WAF/bot mitigation before origin autoscaling, **hard max-replica caps** on HPA/KEDA, and per-tenant/global rate limits.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Runaway Autoscaling Bill (DDoS)** | $50k bill overnight | Bot flood triggers K8s HPA/Lambda to `100x` | Edge WAF + rate limiting + **hard `maxReplicas` / concurrency caps** |
| **Observability Bill Explosion** | Datadog/ELK costs > compute | `10x` traffic spike + `5xx` stack traces logged at `DEBUG` | Dynamic **tail-based sampling**; cap log ingestion; drop `DEBUG` in prod |
| **Cross-AZ Fallback Oscillation** | Egress bill triples silently | One AZ slightly overloaded; topology router spills 100% to other AZs | Use weighted locality + scale pods per-AZ evenly |
| **Spot Instance Mass-Reclamation** | `50%` capacity vanishes in 2 min | Cloud Spot market price spike across one instance family | Diversify across **4–6 instance families** (`c6i`, `c6a`, `c7g`) + On-Demand fallback |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Strict Same-AZ Routing** | Zero cross-AZ transfer cost; lowest latency (`< 0.5 ms`) | Less resilience if one AZ has uneven pod capacity | High-throughput east-west microservices, Kafka/Redis clients |
| **Spot + Reserved Hybrid** | `60–85%` compute savings | Spot interruptions (`2-min` notice); requires graceful drain | Stateless web/API tiers, batch/ETL, ML training |
| **Aggressive Edge Caching** | `80–95%` origin & egress savings | Cache invalidation complexity; stale-data risk | Public reads, media, product catalogs |

---

## 8. When to Use (and When NOT to Use)
- **Always apply FinOps hygiene** for storage tiering, VPC Endpoints, Reserved baselines, and log sampling—these are "free money" with zero reliability downside.
- **Be careful with Strict Same-AZ Routing** if your pods are unevenly distributed across AZs; always allow cross-AZ fallback when local AZ endpoints are unhealthy.
- **Do NOT put critical stateful singletons (primary DBs) on Spot instances**—a 2-minute reclamation notice mid-spike will trigger an unnecessary failover.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What are the top three hidden cloud costs in a high-scale microservice architecture?</summary>

- **Concise Answer:** (1) **Cross-AZ & Internet Egress** (east-west traffic + NAT Gateways), (2) **Over-provisioned 24/7 On-Demand compute** sized for peak instead of Reserved + Spot autoscaling, and (3) **Unbounded observability/logs** (high-cardinality metrics & debug logs).
- **Go Deeper:** In many microservice architectures, network egress + observability combined exceed raw EC2/EKS compute spend.
- **Common Trap:** Optimizing CPU by 5% while ignoring `$80k/month` in cross-AZ data transfer and NAT Gateway fees.
</details>

<details>
<summary>2. [Intermediate] How do you prevent a 100x bot/DDoS attack from turning into a $100k cloud bill ("Denial of Wallet")?</summary>

- **Concise Answer:** Terminate and rate-limit at an **Edge WAF/CDN** (flat/predictable pricing) *before* traffic reaches autoscaling origin compute or serverless functions, and enforce **hard `maxReplicas` / concurrency caps** + billing anomaly alerts.
- **Go Deeper:** Never let an unauthenticated endpoint trigger unrestricted Lambda invocations or database writes.
- **Common Trap:** Setting `maxReplicas: 1000` on an unauthenticated API without an edge rate limiter.
</details>

<details>
<summary>3. [Intermediate] How can you safely use Spot instances for a latency-sensitive production API?</summary>

- **Concise Answer:** Keep your **minimum baseline** (`20–30%`) on **Reserved / On-Demand** instances, run burst capacity on **Spot** diversified across **multiple instance families/sizes**, and handle `2-minute` termination notices by draining from the load balancer gracefully.
- **Go Deeper:** Use Pod Disruption Budgets (PDBs) and topology spread constraints so Spot reclamations never take out all replicas in an AZ at once.
- **Common Trap:** Using a single Spot instance type (`m5.large` only)—when AWS reclaims that pool, all your Spot nodes vanish simultaneously.
</details>

<details>
<summary>4. [Advanced] Why does Topology-Aware (Same-AZ) Routing save both money AND p99 latency, and when can it hurt?</summary>

- **Concise Answer:** It eliminates `$0.01/GB` cross-AZ transfer fees and cuts inter-service RTT from `~2 ms` to `< 0.5 ms`. It hurts if one AZ has fewer healthy pods than traffic arriving at its ALB, overloading that AZ's pods while other AZs sit idle.
- **Go Deeper:** Configure **soft locality** (prefer local AZ when healthy and capacity > threshold, spill over gracefully when saturated) and keep AZ replica counts balanced.
- **Common Trap:** Enabling hard `local-only` routing when one AZ has a partial pod crash, causing a single-AZ overload cascade.
</details>

---

## 10. Further Reading
- [FinOps Foundation — Cloud FinOps Framework](https://www.finops.org/framework/)
- [Kubernetes Docs — Topology Aware Routing](https://kubernetes.io/docs/concepts/services-networking/topology-aware-routing/)
- [AWS Architecture Blog — Optimizing Data Transfer Costs](https://aws.amazon.com/blogs/architecture/)

---

**Navigation:** [Prev: 16 — Zero-Downtime Schema Migrations](./16-zero-downtime-schema-migrations.md) | [Module Index](./README.md) | [Next: 07 — Reliability & Unexpected Traffic](../07-reliability-and-unexpected-traffic/README.md)
