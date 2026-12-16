# NGINX & Envoy (Component Deep Dive)

> Event-driven L7 reverse proxies and service-mesh data planes that terminate TLS/HTTP/3, route requests, and enforce resilience policies at tens of thousands of concurrent connections per core.

| Metadata | Value |
| :--- | :--- |
| **Category** | Networking |
| **Level** | Intermediate |
| **Prerequisites** | [Load Balancing & Proxies](../01-networking-and-edge/05-load-balancers.md), [HTTP/2, HTTP/3 & gRPC](../01-networking-and-edge/02-tcp-tls-http1-http2-http3-quic.md) |
| **Time to Read** | 25–30 minutes |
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

**NGINX** and **Envoy** are L7 (application-layer) reverse proxies that sit in front of application servers (ingress/API gateway) or beside every service instance (sidecar data plane).

Traditional thread-per-connection servers (e.g., older Apache `prefork`/`worker` models) allocate a kernel thread and stack per TCP connection, collapsing under the **C10K problem** (context-switching overhead and RAM exhaustion at 10,000+ idle keep-alive connections). Both NGINX and Envoy solve this with **non-blocking, event-driven I/O loops** (`epoll` on Linux, `kqueue` on BSD/macOS):

- **NGINX:** Multi-process architecture (1 master + $N$ single-threaded worker processes, pinned 1:1 to CPU cores). Excels as a static-content/edge proxy, TLS terminator, and ingress controller.
- **Envoy:** Single-process, multi-threaded C++ architecture (main control thread + $N$ worker threads with lock-free thread-local storage). Built for dynamic cloud-native environments with **xDS APIs** (hot config updates without reloads), native gRPC/HTTP/2/HTTP/3 multiplexing, and rich L7 observability.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    Client["Client (HTTP/1.1, H2, H3/QUIC)"] --> Listener["Listener + epoll/kqueue"]
    Listener --> TLS["TLS Termination (BoringSSL / OpenSSL)"]
    TLS --> FilterChain["L7 Filter Chain (Auth, Rate Limit, Router)"]
    FilterChain --> LB["Load Balancer (P2C / Maglev / Round-Robin)"]
    LB --> Pool["Upstream Connection Pool (Keep-Alive / H2 Mux)"]
    Pool --> Up1["Upstream Pod A"]
    Pool --> Up2["Upstream Pod B"]
    Control["Control Plane (xDS / NGINX Master)"] -.->|"Hot Config / Reload"| FilterChain
```

*Legend: Solid lines show the non-blocking request data path; dashed line shows out-of-band configuration updates.*

### Core Mechanics
1. **NGINX Process Model:** The master process binds sockets, reads `nginx.conf`, and forks worker processes. Each worker runs its own `epoll` loop. Config reload (`nginx -s reload`) spawns *new* workers with the updated config while *old* workers drain active connections—which can temporarily double memory usage if long-lived WebSocket/SSE connections linger.
2. **Envoy Thread-Local Model:** A single process runs a main thread (handles **xDS** gRPC streams from Istio/Cilium/custom control planes, health checks, and stats aggregation) and $N$ worker threads. Each worker owns independent connection pools and **Thread-Local Storage (TLS)** snapshots of routing tables, avoiding cross-thread mutexes on the hot path.
3. **HTTP/2 & HTTP/3 (QUIC):** Envoy natively terminates HTTP/3 (RFC 9114 over QUIC/UDP, RFC 9000), eliminating TCP head-of-line blocking on lossy mobile networks, and multiplexes downstream requests onto upstream HTTP/2 or HTTP/1.1 connection pools.

---

## 3. Key Configuration & Design Decisions

| Decision | NGINX | Envoy |
| :--- | :--- | :--- |
| **Config Reload** | File-based + `SIGHUP` (graceful worker fork/drain) | Dynamic **xDS** (LDS, RDS, CDS, EDS) via gRPC with zero worker restarts |
| **Load Balancing** | Round-robin, `least_conn`, IP hash (EWMA in Plus/Lua) | **Peak EWMA**, **Power of Two Choices (P2C)**, Maglev, Ring Hash |
| **Circuit Breaking** | Passive (`max_fails` + `fail_timeout`) | Active outlier detection + `max_connections`, `max_pending_requests`, `max_retries` |
| **Retry Budgets** | `proxy_next_upstream` (per-request, easy to cause retry storms) | Global **retry budget** (e.g., max 20% of active requests may be retries) |
| **Connection Pooling** | `keepalive` per worker (no cross-worker sharing) | Per-worker-thread upstream pools; H2 `max_concurrent_streams` |

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

### Tuning & Sizing Math
- **Connection Memory Footprint:**
  - **NGINX:** ~2.5–10 KB per idle TLS/HTTP/1.1 connection. At **1,000,000 concurrent connections** (~5 KB avg):
    $$\text{RAM} \approx 10^6 \times 5\text{ KB} \approx 4.77\text{ GiB}$$
  - **Envoy:** ~30–60 KB per HTTP/2 connection (larger per-stream buffers, filter state, and stats). At **1,000,000 concurrent connections** (~40 KB avg):
    $$\text{RAM} \approx 10^6 \times 40\text{ KB} \approx 38.15\text{ GiB}$$
- **CPU Bottleneck:** TLS handshakes (RSA/ECDSA signing) dominate CPU—not proxying bytes. Enabling **TLS session resumption (tickets/IDs)** and **keep-alive** reduces TLS CPU by 5–10x.
- **Where It Stops Scaling:**
  1. **Ephemeral Port Exhaustion:** A single proxy IP connecting to a single upstream `IP:port` is capped at ~64K (actually `ip_local_port_range`, default ~28K) concurrent TCP connections per 4-tuple. Fix: HTTP/2 multiplexing upstream, multiple local IPs, or multiple upstream endpoints.
  2. **xDS Fan-Out (Envoy):** Pushing full EDS (Endpoint Discovery Service) snapshots for 10,000 services to 5,000 sidecars creates $O(\text{services} \times \text{sidecars})$ control-plane CPU/bandwidth. Fix: **Delta/Incremental xDS** and **Sidecar** scoping (`egress` hosts).

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Root Cause | Mitigation |
| :--- | :--- | :--- |
| **Worker Drain OOM (NGINX)** | Frequent `nginx -s reload` with long-lived WebSockets leaves multiple generations of old workers alive | Set `worker_shutdown_timeout`; offload dynamic routing to OpenResty/Envoy |
| **Retry Storm** | `proxy_next_upstream` / Envoy retries multiply load 3–5x when upstreams slow down | Enforce Envoy **retry budgets** (<= 20% retry ratio), **per-try timeouts**, and exponential backoff |
| **Connection Pool Exhaustion** | Slow upstream stalls all pooled connections; new requests queue until OOM | Set strict `max_pending_requests` (fail fast with `503`), upstream `connect_timeout`, and circuit breakers |
| **xDS Config Blackhole** | Control plane pushes empty EDS/RDS or stale cluster state | Enable **Envoy config validation**, gradual EDS warm-up, and `ignore_health_on_host_removal` |

---

## 6. Behaviour Under Traffic Spikes

- **10x Load (Flash Crowd):**
  - Event loops absorb higher concurrency cleanly if connections are reused.
  - If new clients arrive simultaneously (cold TLS handshakes), CPU saturates on asymmetric crypto. **Mitigation:** TLS session tickets, ECDSA certs (faster than RSA-2048), and horizontal autoscaling of ingress pods on CPU/RPS.
- **100x Load (Viral Spike / DDoS / Thundering Herd):**
  - Kernel `somaxconn` and `net.ipv4.tcp_max_syn_backlog` overflow before NGINX/Envoy even see the socket, causing SYN drops.
  - **Envoy Adaptive Concurrency & Load Shedding:** Envoy's **Adaptive Concurrency** filter dynamically lowers concurrency limits when upstream p95 latency rises, shedding excess traffic with `503` at the edge in < 1 ms rather than letting queues build in backend services.
  - **NGINX:** Uses `limit_req_zone` (leaky bucket) and `limit_conn_zone` in shared memory across workers to shed excess requests early.

---

## 7. Trade-Offs & Alternatives

| Proxy | Strengths | Weaknesses |
| :--- | :--- | :--- |
| **NGINX** | Ultra-low memory footprint, rock-solid static/media serving, simple config | Static config requires reload; weaker built-in L7 telemetry & retry budgets |
| **Envoy** | Dynamic xDS, native H2/H3/gRPC, P2C load balancing, rich metrics/tracing, retry budgets | Higher RAM/CPU per connection; steep operational complexity (often via Istio/Cilium/Contour) |
| **HAProxy** | Best-in-class L4 + L7 connection-level performance, stick tables, minimal RAM | Less cloud-native xDS integration than Envoy (uses Data Plane API) |

---

## 8. When to Use (and When NOT to Use)

- **Use NGINX** for edge static asset serving, simple TLS termination, caching reverse proxies, or Kubernetes Ingress where config changes infrequently.
- **Use Envoy** as an API Gateway, gRPC/HTTP/3 proxy, or service-mesh sidecar where dynamic service discovery (xDS), circuit breaking, and per-route observability are required.
- **Do NOT use either** for pure L4 packet forwarding at multi-100 Gbps scale—use **L4 DSR / XDP / Maglev** (see [01 HAProxy & L4 Load Balancing](./01-haproxy-and-l4-load-balancing.md)).

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** NGINX OSS / NGINX Plus / OpenResty; Envoy / Istio / Cilium / Contour / Emissary.
- **Key Metrics:**
  - `envoy_http_downstream_rq_xx` (`4xx`, `5xx`, `503` overflow), `upstream_rq_time` (p50/p99), `upstream_cx_overflow` (circuit breaker trips), `ssl_handshake` CPU %.
  - NGINX: `stub_status` (`Active connections`, `Reading/Writing/Waiting`), worker RSS memory.
- **Cost Notes:** Sidecar meshes (1 Envoy per pod) can consume **5–15% of cluster CPU/RAM** at scale; consider **ambient/node-level proxies** (e.g., Istio Ambient / Cilium) when sidecar overhead dominates compute bills.

---

## 10. Interview Questions

<details>
<summary>1. Why does Envoy use Power of Two Choices (P2C) instead of pure Least-Connections?</summary>

In a distributed fleet of proxies, pure `least_conn` causes **herd behaviour**: every proxy sees the same newly-healthy or lightly-loaded backend and floods it simultaneously before its connection count updates. **P2C** picks two random backends and chooses the one with fewer active requests/connections, achieving near-optimal load balance with $O(1)$ overhead and no herd synchronization.
</details>

<details>
<summary>2. How do you prevent a retry storm in Envoy when an upstream service degrades?</summary>

Configure a **global retry budget** (e.g., `budget` circuit breaker capping retries at 20% of active requests + `retry_concurrency` limit), set **per-try timeouts** shorter than the overall route timeout, use **jittered exponential backoff**, and only retry idempotent methods (`GET`, `HEAD`, or explicit idempotency keys).
</details>

<details>
<summary>3. Why can frequent `nginx -s reload` cause an OOM kill in Kubernetes?</summary>

`nginx -s reload` forks a fresh set of worker processes while keeping old workers alive until their active connections close. If clients hold long-lived WebSocket/SSE/gRPC streams, 3–4 generations of workers accumulate in RAM simultaneously. Fix by setting `worker_shutdown_timeout` or switching to Envoy xDS.
</details>

<details>
<summary>4. What happens at 100x TLS connection spikes, and how do you protect the proxy?</summary>

Asymmetric TLS handshakes saturate CPU long before network bandwidth. You protect the proxy via **TLS session resumption (tickets)**, **ECDSA certificates** (much faster signing than RSA-2048), **kernel SYN cookies**, and **edge rate limiting / adaptive concurrency shedding** (`503` fast-fail).
</details>

<details>
<summary>5. Why does Envoy support HTTP/3 (QUIC) on the client side while often using HTTP/2 or HTTP/1.1 upstream?</summary>

Client-to-edge networks (mobile/Wi-Fi) suffer packet loss where TCP head-of-line blocking stalls all HTTP/2 streams; **HTTP/3 over QUIC (UDP)** isolates stream loss. Inside the datacenter, packet loss is near zero and TCP/HTTP/2 benefits from kernel offloading and mature connection pooling.
</details>

---

## 11. Further Reading
- [Envoy Proxy Architecture & Threading Model](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/arch_overview)
- [NGINX Architecture (Inside NGINX)](https://www.nginx.com/blog/inside-nginx-how-we-designed-for-performance-scale/)
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: Module 10 — Classic Design Problems](../10-classic-design-problems/README.md) | [Module Index](./README.md) | [Next: 01 HAProxy & L4 Load Balancing](./01-haproxy-and-l4-load-balancing.md)
