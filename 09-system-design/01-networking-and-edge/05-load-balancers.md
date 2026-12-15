# Load Balancers

> Load balancers distribute incoming traffic across healthy backend pools—using stateless L4 hashing (ECMP + Maglev) for millions of packets per second, and L7 proxies for request-level routing, TLS termination, and graceful draining.

| Metadata | Value |
| :--- | :--- |
| **Category** | Networking |
| **Level** | Intermediate |
| **Prerequisites** | [TCP, TLS, HTTP/1.1, HTTP/2, HTTP/3 & QUIC](./02-tcp-tls-http1-http2-http3-quic.md), [Anycast & Global Load Balancing](./04-anycast-and-global-load-balancing.md) |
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

A **Load Balancer (LB)** sits between clients (or upstream tiers) and a pool of backend servers, exposing a single Virtual IP (VIP) while distributing traffic across healthy backends.

Load balancers exist to provide:
1. **Horizontal Scaling:** Add/remove stateless backends transparently without changing client configuration.
2. **High Availability:** Continuously probe backends and stop routing to crashed or degraded nodes within seconds.
3. **Zero-Downtime Deploys:** Drain in-flight requests from a server before shutting it down.

---

## 2. Intuition & Mental Model

- **L4 Load Balancer (Transport Layer — TCP/UDP):** Like a **mailroom sorter** reading only the envelope's `(src_ip, src_port, dst_ip, dst_port, protocol)` 5-tuple. It never opens the letter (no TLS decryption, no HTTP parsing), so it can forward **millions of packets per second per core**.
- **L7 Load Balancer (Application Layer — HTTP/gRPC):** Like an **executive receptionist** who opens the envelope (terminates TLS), reads the request path (`/api/pay` vs `/static/img`), checks auth headers, and routes each individual HTTP/2 or HTTP/3 request to the best backend.

**Core Invariant:** L4 LBs are cheaper and faster per packet, **but** they cannot split multiplexed HTTP/2/gRPC streams across backends; L7 LBs see every request, **but** pay TLS/HTTP parsing CPU and memory per connection.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    C[Clients] -->|VIP| R[BGP / ECMP Router]
    R -->|Hash 5-Tuple| L4A[L4 LB - Maglev 1]
    R -->|Hash 5-Tuple| L4B[L4 LB - Maglev 2]
    L4A -->|DSR / Consistent Hash| L7A[L7 Proxy / Envoy 1]
    L4B -->|DSR / Consistent Hash| L7B[L7 Proxy / Envoy 2]
    L7A -->|Least-Req / P2C| B1[App Pod 1]
    L7A -->|Least-Req / P2C| B2[App Pod 2]
    L7B -->|Least-Req / P2C| B2
    L7B -->|Least-Req / P2C| B3[App Pod 3]
```

**Legend:**
- **Two-Tier LB Pattern:** Routers use **ECMP** to spread flows across stateless **L4 LBs** (e.g., Maglev/IPVS), which forward to **L7 proxies** (Envoy/Nginx/ALB), which balance individual HTTP/gRPC requests across App Pods.
- **Direct Server Return (DSR):** In L4 DSR, the LB forwards the packet to the backend without rewriting the source IP (using encapsulation or MAC rewrite), and the backend replies *directly* to the client—preventing the L4 LB from becoming an egress bandwidth bottleneck for video/media.

### Key Mechanisms
1. **Load Balancing Algorithms:**
   - **Round-Robin / Weighted RR:** Simple, assumes identical request cost. Fails when some requests take 5 ms and others take 2,000 ms.
   - **Least Connections / Least Requests:** Routes to the backend with fewest active requests. Adapts automatically to slow or degraded backends.
   - **Power of Two Choices (P2C):** Picks 2 backends at random and sends to the one with fewer active requests—achieves near-optimal balance in $O(1)$ time without global state synchronization across multiple L7 LB instances!
2. **Maglev Consistent Hashing (Eisenbud et al., NSDI 2016):**
   - Naive `hash(5-tuple) % N` breaks **99% of flows** if 1 of 100 L4 backends is added/removed (and ECMP routers also rehash when an L4 LB node fails!).
   - Maglev builds a fixed-size lookup table of prime size $M$ (e.g., $M = 65,537$) using permutations per backend. When a backend fails, only $\sim 1/N$ of flows are disrupted, and every L4 LB computes the exact same table independently without shared state.
3. **Health Checks (Active vs Passive):**
   - **Active:** Periodic `GET /healthz` (every 2–5s). Distinguish **liveness** (process alive) from **readiness** (able to serve traffic). *Trap:* Never have `/healthz` query the database on every probe—100 LBs probing every 1s can DDoS your DB!
   - **Passive (Outlier Detection):** L7 proxy ejects a backend immediately if it returns consecutive `5xx`s or timeouts, catching partial failures faster than active polling.
4. **Connection Draining (Graceful Shutdown):**
   - Mark backend `DRAINING` -> health check fails or `Connection: close` / HTTP/2 `GOAWAY` is sent -> LB stops sending *new* requests -> waits up to `drain_timeout` (e.g., 30–60s) for in-flight requests to finish -> shuts down.

---

## 4. Worked Math / Estimation / Simulation

### Maglev vs Modulo Hashing Disruption (`E:\Learning\SD-scratch\networking_part1_sim.py`)
Suppose we have $N = 100$ backend L7 proxies behind an L4 LB tier, and **1 backend crashes**:
- **Modulo Hashing (`hash % N`):** $\frac{N-1}{N} = \frac{99}{100} = \mathbf{99.0\%}$ of active TCP flows are remapped to a different backend and reset!
- **Maglev Consistent Hashing ($M = 65,537$):** Only $\sim \frac{1}{N} = \mathbf{1.0\%}$ of flows are disrupted.

### Connection Draining Under Normal vs 10x Slow Spike
Using Little's Law ($L = \lambda \times W$) on a single backend instance:
- **Normal:** $5,000\text{ RPS} \times 0.200\text{ s} = \mathbf{1,000}$ active connections to drain.
- **10x Spike + Slow Dependency (2s latency):** $50,000\text{ RPS} \times 2.0\text{ s} = \mathbf{100,000}$ active connections. If `drain_timeout = 30s` and long-lived streams (SSE/WebSockets) remain open, force-closing at 30s triggers a **100,000-connection reconnect storm** against the remaining fleet.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | Bottleneck That Appears | Architectural Adaptation |
| :--- | :--- | :--- |
| **1x (Baseline)** | Single LB is a SPOF | Active-passive or managed cloud L7 LB |
| **10x** | L7 LB TLS/HTTP CPU & connection limits | Scale L7 LB horizontally behind ECMP/L4; switch to **P2C / Least-Requests** |
| **100x** | L4 LB egress bandwidth (media) & conntrack table limits | Stateless **Maglev** L4 tier + **DSR** (Direct Server Return) + eBPF/XDP packet forwarding |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Herd on New/Recovered Pod** | Newly booted pod crashes in 5 seconds | Least-Connections sees `0` active conns on new pod and floods it | **Slow-Start / Warmup** ramp (gradually increase weight over 30–60s) |
| **Health Check Stampede / Flap** | All backends marked unhealthy at once (fail-open or total outage) | `/healthz` depends on a slow shared DB, causing all pods to fail probes simultaneously | Keep `/healthz` local; enable **panic threshold** (if >50% backends fail, route to all anyway) |
| **HTTP/2 Connection Pinning** | 10 new pods added during spike, CPU stays 100% on old pods | L4 LB keeps long-lived HTTP/2 connections pinned to old pods | Use L7 LB for HTTP/2/gRPC or enforce `max_connection_age` + jitter |
| **Conntrack Table Exhaustion** | New connections silently dropped | Stateful L4 LB / NAT runs out of `nf_conntrack` entries under SYN/conn flood | Stateless Maglev/IPVS, increase conntrack limits, drop SYN floods in XDP |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **L4 Load Balancer (Maglev/NLB)** | Ultra-high PPS, low latency, preserves client IP (DSR) | No L7 routing, cannot split HTTP/2 streams | High-throughput ingress, L7 proxy tier front-end, raw TCP/UDP |
| **L7 Load Balancer (Envoy/ALB)** | Path/header routing, TLS termination, HTTP/2 multiplexing, retries | Higher CPU/memory per RPS, terminates TCP | Microservice APIs, gRPC, WAF/rate-limiting |
| **Client-Side LB (e.g., gRPC + xDS)** | Zero extra network hop | Complex client SDKs, harder to upgrade across polyglot fleets | Homogeneous internal gRPC microservices |

---

## 8. When to Use (and When NOT to Use)
- **Use the Two-Tier (ECMP -> L4 Maglev -> L7 Envoy) architecture** for large-scale internet ingress: L4 scales packet forwarding and absorbs connection churn, while L7 handles HTTP/gRPC intelligence.
- **Do NOT put an L4-only LB in front of gRPC/HTTP/2 backends** without client-side connection rotation or an L7 proxy—autoscaling backends won't relieve hot pods.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between L4 and L7 load balancing?</summary>

- **Concise Answer:** L4 balances transport connections based on IP/port (5-tuple) without inspecting payload; L7 terminates the connection, parses HTTP/gRPC headers and paths, and routes individual requests.
- **Go Deeper:** L4 can handle millions of packets/sec with minimal CPU, while L7 enables A/B routing, TLS termination, rate limiting, and per-request balancing across HTTP/2 streams.
- **Common Trap:** Saying L4 "doesn't support HTTPS"—L4 passes encrypted TLS bytes through untouched (TCP passthrough).
</details>

<details>
<summary>2. [Intermediate] Why is Power of Two Choices (P2C) preferred over global Least-Connections in distributed L7 load balancers?</summary>

- **Concise Answer:** When you run 20 independent L7 LB instances, none of them knows the true global connection count of each backend; P2C avoids herd behavior with $O(1)$ local state.
- **Go Deeper:** In distributed Least-Connections, all 20 LBs might see Backend A has the fewest connections and simultaneously flood it. Picking 2 random backends and choosing the less-loaded one prevents synchronization herds (Mitzenmacher's theorem).
- **Common Trap:** Assuming there is only one load balancer instance in production.
</details>

<details>
<summary>3. [Intermediate] How does Maglev consistent hashing prevent connection resets when an L4 backend fails?</summary>

- **Concise Answer:** Maglev uses a deterministic prime-sized lookup table ($M = 65,537$) built from backend permutations so that removing 1 of $N$ backends only remaps $\sim 1/N$ of flows instead of $\sim 99\%$.
- **Go Deeper:** Because every Maglev instance computes the exact same table from the healthy backend list, even if ECMP shifts a packet from Maglev-1 to Maglev-2, Maglev-2 routes it to the exact same L7 backend without shared state.
- **Common Trap:** Confusing Maglev (stateless L4 consistent hashing) with sticky-session cookies at L7.
</details>

<details>
<summary>4. [Advanced] What is a "panic threshold" in load balancer health checking, and why does it save systems during spikes?</summary>

- **Concise Answer:** If the fraction of healthy backends drops below a threshold (e.g., 50%), the LB enters panic mode and routes traffic to *all* backends regardless of health checks, preventing a cascading collapse onto the few remaining nodes.
- **Go Deeper:** During a traffic spike, backends often fail slow health checks simply because they are busy. If the LB removes 80% of pods, the remaining 20% take 5x load and die instantly. Panic mode keeps all capacity in rotation.
- **Common Trap:** Thinking "more aggressive health checks" are always safer—without a panic threshold, aggressive checks accelerate cascading failures.
</details>

<details>
<summary>5. [Advanced] How does Direct Server Return (DSR) work, and why do video/CDN systems rely on it?</summary>

- **Concise Answer:** The L4 LB forwards inbound request packets (tiny) to the backend, and the backend sends the large response packets directly to the client's IP, bypassing the LB on the return path.
- **Go Deeper:** Since HTTP/video traffic is often 10:1 to 100:1 asymmetric (tiny `GET` in, gigabytes out), DSR multiplies effective LB throughput by 10x+ without upgrading LB NICs.
- **Common Trap:** Trying to use DSR with an L7 load balancer—L7 LBs terminate TCP and *must* sit on the return path to encrypt TLS and frame HTTP responses.
</details>

---

## 10. Further Reading
- [Maglev: A Fast and Reliable Software Network Load Balancer (Eisenbud et al., NSDI 2016)](https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/)
- [Envoy Proxy — Load Balancing & Outlier Detection](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/overview)

---

**Navigation:** [Prev: 04 Anycast & Global Load Balancing](./04-anycast-and-global-load-balancing.md) | [Module Index](./README.md) | [Next: 06 Reverse Proxies & API Gateways](./06-reverse-proxies-and-api-gateways.md)
