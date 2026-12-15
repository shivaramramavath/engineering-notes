# Edge Compute & Serverless at Scale

> Running stateless logic on-demand in V8 isolates or microVMs across hundreds of global PoPs—and surviving cold-start storms and database connection exhaustion under 10x–100x flash crowds.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Serverless & Edge |
| **Level** | Intermediate |
| **Prerequisites** | [13 — Geo-Routing & Data Residency](./13-geo-routing-and-data-residency.md), [SD_FACTS](../SD_FACTS.md) |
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
Traditional servers stay running 24/7, forcing teams to over-provision for peak traffic and manage OS patching and cluster autoscaling.
- **Regional Serverless (FaaS / MicroVMs, e.g., AWS Lambda):** Scales compute automatically per request (`0 -> 10,000` instances) inside a cloud region using lightweight microVMs (Firecracker).
- **Edge Compute (V8 Isolates / Wasm, e.g., Cloudflare Workers, Fastly Compute):** Runs lightweight code in **`200–300+` global PoPs** within milliseconds of the user, with `~5 ms` cold starts instead of `500–1,000 ms` container boots.

---

## 2. Intuition & Mental Model
- **Dedicated Containers/VMs** are like **renting a fleet of buses**: great when full and steady, slow to buy/park new buses during a sudden 100x parade.
- **Serverless MicroVMs** are like **instant rideshares**: you pay per ride and scale fast, though summoning 5,000 cars at the exact same second causes a **dispatch delay (cold start)**.
- **Edge Isolates** are like **e-scooters on every street corner**: `5 ms` to unlock, tiny memory footprint (`~4 MB`), ideal for short trips (`auth`, `routing`, `A/B tests`), *not* for hauling heavy freight (long ML inference or multi-GB joins).

---

## 3. How It Works Inside

```mermaid
flowchart LR
    U[100x Flash Crowd] --> E[Edge PoP: V8 Isolates]
    E -->|Cache Hit / Auth / Rewrite| U
    E -->|Cache Miss| GW[Regional API / Serverless FaaS]
    GW -->|5,000 Concurrent Functions| PGB[Connection Proxy / PgBouncer / RDS Proxy]
    PGB -->|200 Pooled Connections| DB[(Primary DB)]
```

*Legend:* **Edge Isolates** absorb auth, bot filtering, and cached responses globally; **Connection Proxies** sit between auto-scaling FaaS instances and stateful databases to prevent connection exhaustion.

---

## 4. Worked Math / Estimation / Simulation

### Concurrency, Memory & Connection Math (1x → 10x → 100x)
Assume average function execution time is `50 ms` (`0.05 s`), container footprint is `256 MB`, V8 isolate footprint is `4 MB`, and each instance opens `2` DB connections:

$$\text{Concurrency} = \text{RPS} \times \text{Duration (s)}$$

| Load Tier | RPS | Concurrency | Container RAM (`256 MB`) | Isolate RAM (`4 MB`) | Naive DB Connections (`2/inst`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1x (Normal)** | `1,000` | **`50`** | `12.5 GB` | `0.20 GB` | `100` |
| **10x Spike** | `10,000` | **`500`** | `125.0 GB` | `1.95 GB` | `1,000` *(Danger for Postgres)* |
| **100x Spike** | `100,000` | **`5,000`** | **`1,250.0 GB`** | **`19.53 GB`** | **`10,000`** *(DB Crash!)* |

- **Cold Start Storm:** Jumping from `1x` to `100x` in `5 seconds` requires spawning **`4,950` new instances** simultaneously. At `800 ms` container cold start, thousands of requests queue or time out; at `5 ms` isolate cold start, the burst is nearly invisible.
- **Connection Storm:** `10,000` direct DB connections instantly exceed PostgreSQL's `max_connections` (typically `200–500`). A **Connection Proxy (PgBouncer / RDS Proxy)** or **HTTP Data API** is mandatory.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x:** Warm instances handle requests in `< 5 ms` overhead; cost is tiny because idle time is zero.
- **10x:** Serverless scales concurrency smoothly, but **downstream stateful bottlenecks** (Postgres connections, Redis max clients, third-party API rate limits) become the new failure point.
- **100x:**
  - *Compute:* Hits platform **account concurrency quotas** (e.g., default `1,000` concurrent Lambdas per region unless pre-raised) or burst limits (`500–3,000/min`).
  - *Cost:* Sustained `100x` serverless compute becomes **2x–5x more expensive** than reserved containers/EC2 at high steady utilization.
  - *Edge Offload:* Moving auth, rate limiting, and HTML/API caching to Edge Isolates drops regional FaaS invocations by `80–95%`.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Cold-Start Cascade** | `p99` jumps from `50 ms` to `3s+` on spike | New instances boot heavy runtimes (JVM/.NET) + VPC ENIs | Use V8 Isolates / Go / Rust / SnapStart; **Provisioned Concurrency** for baseline |
| **DB Connection Exhaustion** | `FATAL: sorry, too many clients already` | `5,000` FaaS instances each open private DB pools | Put **PgBouncer / RDS Proxy** or HTTP-based DB proxy in front of DB |
| **Retry Amplification on Timeout** | Platform hits concurrency cap & throttles | Slow DB causes FaaS `timeout`, client retries, spawning more instances | Set **Reserved Concurrency** caps + strict DB `statement_timeout` |
| **Edge-to-Origin Latency Tax** | Edge function is *slower* than regional server | Edge function makes `5` sequential round-trips back to a distant DB | Keep DB calls to `0–1` per request; co-locate read replicas or use Edge KV/D1 |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Edge Compute (V8 Isolates)** | `~5 ms` cold start; global `< 30 ms` TTFB; tiny RAM | Strict CPU/RAM/runtime limits (`10–50 ms` CPU); far from central DB | Auth, JWT validation, A/B routing, bot protection, edge caching |
| **Regional Serverless (FaaS)** | Scale-to-zero; rich runtime/VPC access; event triggers | Cold starts (`100 ms–2s`); expensive at high steady load; DB pooling | Spiky/unpredictable workloads, webhooks, async ETL, cron |
| **Containers (K8s + HPA/KEDA)** | Predictable cost at steady load; persistent pools; no cold start | Slower scale-out (`30–90s`); ops overhead; idle baseline cost | Steady high-QPS services, stateful/heavy compute |

---

## 8. When to Use (and When NOT to Use)
- **Use Edge Compute** for stateless, latency-sensitive work at the perimeter (auth, geo-routing, feature-flag evaluation, response caching).
- **Use Regional Serverless** for spiky, event-driven workloads (`0 -> 10k` bursts) and low-to-medium steady QPS where ops simplicity wins.
- **Do NOT use Serverless/Edge** for:
  - High-utilization, steady 24/7 compute (containers/VMs are cheaper).
  - Chatty DB workloads making 10+ sequential queries across regions from the edge.
  - Long-running GPU/CPU batch jobs exceeding FaaS execution limits.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why do Edge Workers (V8 Isolates) have ~5 ms cold starts compared to 500–1,000 ms for containers?</summary>

- **Concise Answer:** Containers boot a separate OS user-space and language runtime per instance, whereas V8 Isolates share a single already-running V8 process and only spin up an isolated memory heap/execution context.
- **Go Deeper:** Isolates use `~4 MB` per context vs `128–512 MB` per container, allowing thousands of multi-tenant functions on one edge server.
- **Common Trap:** Thinking Edge Isolates can run arbitrary Linux binaries or heavy Python C-extensions—they are restricted to JS/Wasm sandboxes.
</details>

<details>
<summary>2. [Intermediate] How does a serverless 100x traffic spike crash a relational database that worked fine on EC2/Kubernetes?</summary>

- **Concise Answer:** Traditional servers share a bounded connection pool (e.g., 10 pods * 20 conns = 200). Serverless spawns `5,000` independent instances, each opening its own connections (`10,000` total), exhausting DB `max_connections` and RAM.
- **Go Deeper:** Put **RDS Proxy / PgBouncer** in transaction-pooling mode between FaaS and Postgres, and cap FaaS max concurrency so it never exceeds DB capacity.
- **Common Trap:** Increasing `max_connections` in Postgres to `10,000`—context switching and per-backend memory will still crash the DB.
</details>

<details>
<summary>3. [Intermediate] When is Edge Compute actually SLOWER than a regional server?</summary>

- **Concise Answer:** When the edge function must make multiple sequential round-trips (`3–5 * 100 ms = 500 ms`) back to a centralized database in `us-east-1`.
- **Go Deeper:** In that case, terminate TLS at the edge and forward the request *once* to a regional service co-located with the DB (`< 1 ms` RTT per query).
- **Common Trap:** Blindly moving DB-heavy API endpoints to the edge without moving or caching the data.
</details>

<details>
<summary>4. [Advanced] At what point does serverless become more expensive than containers, and how do you architect the hybrid?</summary>

- **Concise Answer:** When utilization is steady and high (typically `> 30–50%` sustained load), per-invocation serverless pricing exceeds Reserved/Spot EC2/Kubernetes by `2x–5x`.
- **Go Deeper:** Use a **hybrid**: run baseline steady traffic on Reserved K8s nodes, and burst overflow (or async spikes) onto Serverless / KEDA-scaled Spot nodes.
- **Common Trap:** Assuming "pay-per-use" is always cheaper at 100M+ requests/day.
</details>

---

## 10. Further Reading
- [Cloudflare Workers — How Isolates Work](https://developers.cloudflare.com/workers/reference/how-workers-works/)
- [AWS Lambda — Understanding Scaling & Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html)
- [Kubernetes KEDA (Event-Driven Autoscaling)](https://keda.sh/)

---

**Navigation:** [Prev: 13 — Geo-Routing & Data Residency](./13-geo-routing-and-data-residency.md) | [Module Index](./README.md) | [Next: 15 — Feature Flags, Canary & Blue-Green](./15-feature-flags-canary-and-blue-green.md)
