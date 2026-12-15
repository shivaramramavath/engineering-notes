# Stateless vs. Stateful Services

> Why externalizing state turns fragile pets into elastic cattle—and where sticky sessions, in-memory caches, and local files silently break 10x–100x scaling.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations / Scalability |
| **Level** | Beginner |
| **Prerequisites** | [00 Vertical vs. Horizontal Scaling](./00-vertical-vs-horizontal-scaling.md), [03 Caching](../03-caching/README.md) |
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
- **Stateless Service:** A service where each request is self-contained; any instance can handle any request because durable or shared state (sessions, user profiles, uploaded files, rate-limit counters) lives **outside** the application process (in Redis, a database, object storage, or signed JWTs).
- **Stateful Service:** A service that retains request-spanning state **inside** the node's local RAM or local disk (e.g., in-memory HTTP sessions, WebSocket connection registries, database engines, Kafka brokers, stateful stream processors).
- **Why the Distinction Matters:** Stateless tiers can scale out/in, restart, or drain in seconds behind any load balancer. Stateful tiers require identity, data placement, replication, and careful rebalancing—making them far harder to autoscale under sudden spikes.

## 2. Intuition & Mental Model
- **Analogy:** A **bank teller without a personal notebook** (stateless) vs. **a teller who keeps your ledger in their desk drawer** (stateful). If every teller reads from the central vault ledger, any teller can serve you immediately; if a teller goes on break, another steps in seamlessly. If your ledger is locked in Teller #3's drawer, you *must* wait in Teller #3's line (sticky routing), and if Teller #3 leaves, your session is lost.
- **Core Invariants:**
  1. "Stateless" does not mean the *system* has no state—it means state is **pushed down** to specialized, replicated storage tiers.
  2. Any hidden local state (in-memory session, `/tmp` upload, local cron lock) turns an "elastic" service into a **stateful** one that breaks on scale-in or rolling deploys.

## 3. How It Works Inside

```mermaid
flowchart LR
    C[Client] --> LB[L7 Load Balancer]
    subgraph Stateless ["Stateless App Tier (Elastic N Pods)"]
        A1[App Pod 1]
        A2[App Pod 2]
        A3[App Pod N]
    end
    subgraph State ["Externalized State Tier"]
        R[(Redis 8 / Valkey<br/>Sessions + Counters)]
        DB[(PostgreSQL 18<br/>Durable Data)]
        S3[(Object Storage<br/>Files / Media)]
    end
    LB --> A1
    LB --> A2
    LB --> A3
    A1 --> R
    A2 --> R
    A3 --> R
    A1 --> DB
    A2 --> DB
    A3 --> S3
```
*Legend: Load balancer distributes requests across any stateless pod; pods read/write externalized session, relational, and blob state.*

- **Externalizing Common Hidden State:**
  - **Auth/Sessions:** Store in Redis/Valkey (opaque session token) or use stateless signed JWTs (with short TTL + revocation list for logout).
  - **File Uploads:** Stream directly to object storage via pre-signed URLs instead of buffering on pod local disk.
  - **Scheduled Jobs / Locks:** Use distributed leases or database-backed job queues instead of per-pod cron timers.
- **When State Must Stay Local:** Real-time WebSockets, multiplayer game servers, and databases are inherently stateful. You isolate them behind a **routing/registry layer** (e.g., Redis pub/sub or consistent hashing) and drain connections gracefully on shutdown (`SIGTERM` + connection draining).

## 4. Worked Math / Estimation / Simulation
From `E:\Learning\SD-scratch\scalability_part1_math.py`, consider externalizing HTTP sessions for a 10M DAU application:
- **Assumptions:** 10,000,000 DAU, 5% concurrent active users = **500,000 active sessions**; average session object = **2 KB**; each active user makes 1 authenticated request every 10s = **50,000 QPS**.
- **1x Baseline Session Store:**
  $$500{,}000 \times 2{,}048\text{ B} = 1{,}024{,}000{,}000\text{ B} \approx \mathbf{0.95\text{ GB}}$$
  A single Redis/Valkey primary + replica (16 GB RAM) easily holds this with 50,000 QPS.
- **10x Viral Spike (5,000,000 concurrent sessions, 500,000 QPS):**
  $$5{,}000{,}000 \times 2{,}048\text{ B} \approx \mathbf{9.54\text{ GB}}$$
  Memory fits on one node, **but 500,000 QPS saturates a single-threaded Redis core** (~100k–150k ops/s per core). You must shard Redis Cluster across 4–8 shards (or cache validated JWTs/sessions in L1 app memory for 30s).
- **100x Spike (50M sessions, 5M QPS):** External Redis cluster alone becomes a hot bottleneck unless you switch to **stateless JWTs** (verified locally in CPU in ~50 $\mu$s with zero network call) or edge-cached session validation.

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x:** Even sticky sessions or local `/tmp` uploads appear to "work" because node restarts are rare and load is low.
- **10x:** Autoscaling adds and removes pods frequently. Sticky sessions cause **uneven load** (whales/heavy users pin to one pod) and **session drops** on scale-in or spot-instance preemption. Externalizing state to Redis + S3 unlocks effortless horizontal scaling.
- **100x:** The externalized state store itself becomes the bottleneck. You must partition/shard the session store, use **stateless tokens (JWT)** for read-heavy auth, and ensure graceful connection draining (`preStop` hook + `SIGTERM`) so rolling deployments don't drop in-flight requests.

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Sticky-session hotspot** | 1 of 20 pods at 100% CPU while others idle | Corporate NAT/proxy or heavy user pinned to one pod via LB cookie | Remove sticky sessions; externalize session state to Redis or JWT |
| **Scale-in session wipe** | Users logged out mid-checkout during traffic drop | Sessions stored in pod RAM; HPA terminates pods on scale-in | Move sessions to external store; drain in-flight requests before exit |
| **Session store saturation (10x–100x)** | Auth latency spikes across all stateless pods | Every request hits central Redis for session lookup | Use short-lived JWTs or L1 in-process cache with short TTL |
| **Pod disk full on spike** | `ENOSPC` crashes during viral upload | App buffers uploads or logs to local ephemeral disk | Stream uploads via pre-signed S3 URLs; ship logs asynchronously |

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Stateless App + External Store (Redis)** | Instant scale-out/in; immediate session revocation | Network hop per request; Redis scales as a stateful tier | Standard web/API services needing instant logout/revocation |
| **Stateless App + Signed JWTs** | Zero network hop for auth verification; scales to 100x | Cannot easily revoke before TTL expires; larger headers | High-QPS APIs, edge auth, microservices |
| **Stateful App (Sticky / Sharded)** | Sub-ms local memory access; required for WebSockets/DBs | Complex rebalancing, draining, and failover | WebSocket gateways, real-time game servers, databases |

## 8. When to Use (and When NOT to Use)
- **Make services stateless when:** They serve HTTP/gRPC request-response traffic, need rapid autoscaling, or run on spot/preemptible compute.
- **Keep services stateful when:** You are building a database, message broker, distributed cache, or real-time stateful engine (e.g., WebRTC SFU, game server) where moving state over the network on every frame/query is prohibitive.

## 9. Interview Questions

<details>
<summary>1. [Basic] If a stateless service still uses a database and Redis, why do we call it "stateless"?</summary>

- **Concise Answer:** Because the *service instances themselves* hold no request-spanning state—any pod can be killed, replaced, or added without losing user context.
- **Go Deeper:** State is concentrated in specialized, replicated data tiers designed for durability and consensus, keeping the compute tier disposable.
- **Common Trap:** Thinking "stateless" means the application has no database.
</details>

<details>
<summary>2. [Intermediate] Why do sticky sessions (session affinity) hurt both reliability and autoscaling?</summary>

- **Concise Answer:** Sticky sessions defeat load balancing under skewed traffic (one heavy user or corporate NAT pins to one pod) and cause dropped sessions whenever a pod crashes or scales in.
- **Go Deeper:** During a 10x spike, newly added pods sit idle for existing users because their cookies are already pinned to overloaded older pods.
- **Common Trap:** Using sticky sessions as a permanent architecture instead of a temporary migration crutch.
</details>

<details>
<summary>3. [Intermediate] Compare Redis-backed sessions vs. JWTs under a 100x traffic spike.</summary>

- **Concise Answer:** JWTs verify locally in CPU with zero network I/O, surviving 100x spikes easily; Redis-backed sessions add a network hop and can saturate Redis CPU unless sharded or cached.
- **Go Deeper:** A hybrid pattern uses short-lived JWTs (e.g., 5-minute TTL) for stateless verification plus a Redis-backed refresh token for revocation.
- **Common Trap:** Putting 10 KB of user permissions inside every JWT header, bloating every HTTP request's bandwidth.
</details>

<details>
<summary>4. [Advanced] How do you gracefully scale in a stateful WebSocket gateway without dropping 50,000 active users at once?</summary>

- **Concise Answer:** Mark the pod unready so no new connections arrive, send a reconnect/goaway frame or close connections with jittered backoff over a drain window (e.g., 60–300s), and let clients reconnect to healthy pods.
- **Go Deeper:** If all 50,000 clients reconnect in the same second, they trigger a thundering herd on the auth/handshake tier—jittered client reconnects are mandatory.
- **Common Trap:** Letting Kubernetes send `SIGKILL` after the default 30s `terminationGracePeriodSeconds`, severing all sockets simultaneously.
</details>

<details>
<summary>5. [Advanced] Name three "hidden" forms of local state that break horizontal scaling in production.</summary>

- **Concise Answer:** (1) Local `/tmp` file uploads/processing, (2) in-process cron jobs (running $N$ times on $N$ pods), and (3) in-memory rate-limit counters (allowing $N\times$ the intended rate limit).
- **Go Deeper:** Even in-memory L1 caches without bounded size or TTL can cause OOM kills when key cardinality spikes 100x.
- **Common Trap:** Only checking HTTP session storage when auditing a service for statelessness.
</details>

## 10. Further Reading
- [The Twelve-Factor App — VI. Processes](https://12factor.net/processes)
- [Redis Documentation](https://redis.io/)
- [Kubernetes Pod Lifecycle & Termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

---

**Navigation:** [Prev: 00 Vertical vs. Horizontal Scaling](./00-vertical-vs-horizontal-scaling.md) | [Module Index](./README.md) | [Next: 02 Auto-Scaling: HPA, VPA, KEDA & Cold Starts](./02-auto-scaling-hpa-vpa-keda-and-cold-starts.md)
