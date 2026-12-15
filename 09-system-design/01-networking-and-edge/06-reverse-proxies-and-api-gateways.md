# Reverse Proxies & API Gateways

> A reverse proxy sits in front of backend servers to terminate TLS, buffer slow clients, and route traffic; an API gateway adds L7 application concerns—authentication offloading, rate limiting, request transformation, and observability—at the edge.

| Metadata | Value |
| :--- | :--- |
| **Category** | Networking |
| **Level** | Intermediate |
| **Prerequisites** | [Load Balancers](./05-load-balancers.md) |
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
- **Reverse Proxy:** An intermediary server (e.g., **Nginx**, **HAProxy**, **Envoy**) that accepts client connections, terminates TLS/HTTP, and forwards requests to one or more upstream origin servers. Clients only ever see the proxy's IP and certificate.
- **API Gateway:** A specialized L7 reverse proxy (e.g., **Kong**, **Envoy Gateway**, **AWS API Gateway**, **Netflix Zuul**) that centralizes cross-cutting API concerns: JWT/OAuth2 validation, per-tenant rate limiting, routing by path/header/method, payload transformation, circuit breaking, and distributed tracing injection.
- **Why It Exists:** Without a reverse proxy/gateway, every microservice must implement TLS, auth, rate limiting, CORS, and slow-client buffering—creating duplicated security bugs, uneven enforcement, and wasted worker threads waiting on slow mobile networks.

## 2. Intuition & Mental Model
- **Analogy:** A reverse proxy is a hotel concierge and security desk. Guests (clients) do not walk straight into the kitchen or housekeeping rooms (microservices). The desk checks IDs (auth), limits how many requests one guest can make per minute (rate limiting), buffers slow speakers before relaying orders to the kitchen (slowloris protection & connection pooling), and hides the internal room layout.
- **Core Invariants:**
  - **Connection Decoupling:** Client TCP/TLS lifecycles are decoupled from upstream connection pools. One million slow mobile connections can share a few thousand persistent HTTP/2 or keep-alive upstream connections.
  - **Single Policy Enforcement Point:** Auth, rate limits, and WAF rules are evaluated once at the edge before requests consume expensive backend CPU/DB resources.
  - **Non-Blocking Event Loop:** Modern proxies (Nginx, Envoy, HAProxy) use `epoll`/`kqueue`/`io_uring` event loops rather than thread-per-connection so idle keep-alive connections cost kilobytes of RAM, not megabytes of thread stacks.

## 3. How It Works Inside

```mermaid
flowchart LR
    C["Clients (H1/H2/H3)"] --> TLS["TLS Termination & Buffer"]
    TLS --> RL["Rate Limiter (Local / Redis)"]
    RL --> AUTH["Auth Offload (JWT / JWKS)"]
    AUTH --> RTR["L7 Router & Circuit Breaker"]
    RTR --> UP1["Service A Pool"]
    RTR --> UP2["Service B Pool"]
```

*Legend: Clients connect over HTTP/1.1, HTTP/2, or HTTP/3 (QUIC). The gateway terminates TLS, enforces rate limits and JWT verification, and multiplexes onto warm upstream pools.*

1. **Event-Loop Worker Model:** Nginx spawns N worker processes (typically 1 per CPU core) with fixed memory pools; Envoy uses 1 listener thread + N worker threads (`epoll`) with lock-free thread-local storage (TLS) for stats and cluster routing tables; HAProxy uses a single-process multi-threaded event loop (`nbthread`).
2. **Slow-Client Buffering:** A mobile client on 3G may take 2 seconds to upload a 50 KB JSON body. The proxy buffers the full request in memory/disk before opening or using an upstream connection, ensuring backend app workers (e.g., Gunicorn, Node.js, JVM) only spend ~10–20 ms processing the request.
3. **Auth Offloading:** Instead of every service calling an Identity Provider (IdP), the gateway caches the IdP's public **JWKS** (JSON Web Key Set) in memory, verifies JWT signatures locally in ~50–150 us, and injects trusted headers (`X-User-Id`, `X-Tenant-Id`) after stripping any client-spoofed versions of those headers.
4. **Rate Limiting Tiers:**
   - *Local in-memory token bucket:* Zero network hop, microsecond latency, but limits are per-gateway-node (approx `Limit / N` across `N` nodes).
   - *Distributed Redis token bucket / sliding window:* Exact global limit via Lua script (`EVALSHA`), adding ~0.5–2 ms cross-AZ RTT per request unless batched/async-synced.
5. **Protocol Translation:** Terminates HTTP/3 (QUIC) or HTTP/2 at the edge and speaks HTTP/1.1, HTTP/2, or gRPC to internal services.

## 4. Worked Math / Estimation / Simulation
**Scenario:** Sizing an Envoy/Nginx API gateway fleet for a baseline **50,000 RPS** workload, scaling to **10x (500k RPS)** and **100x (5M RPS)**.

**Assumptions:**
- 10% of requests require a new **ECDSA P-256 TLS handshake** (~2,500 handshakes/sec per modern vCPU core); 90% reuse keep-alive/TLS session tickets.
- Proxy L7 routing + header/JWT work: ~25,000 RPS per vCPU core.
- Average concurrent connections: `2 * RPS` (keep-alive connections held open), at **32 KB RAM** per connection (kernel socket buffers + user-space TLS/HTTP state).
- Average upstream service latency `W = 20 ms` (`0.02 s`). By **Little's Law** (`L = lambda * W`), active upstream connections = `RPS * 0.02`.

| Scale | Target RPS | New TLS/s (10%) | TLS Cores | Proxy Cores | Total vCPUs | Concurrent Conns | Connection RAM | Active Upstream Conns |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1x** | 50,000 | 5,000 | 2 | 2 | **4** | 100,000 | **3.1 GB** | 1,000 |
| **10x** | 500,000 | 50,000 | 20 | 20 | **40** | 1,000,000 | **30.5 GB** | 10,000 |
| **100x** | 5,000,000 | 500,000 | 200 | 200 | **400** | 10,000,000 | **305.2 GB** | 100,000 |

*(Calculations verified in `E:\Learning\SD-scratch\networking_part2_math.py`; add 2x headroom for N+1 AZ resilience and spike absorption.)*

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (50k RPS):** A small cluster (e.g., 2–4 gateway instances across 2 AZs) handles traffic easily. Local or single-Redis-shard rate limiting works with negligible latency.
- **10x (500k RPS):**
  - *What saturates first:* Single-node ephemeral ports (`65,535` max per source-IP:dest-IP:dest-port tuple), Redis single-shard rate-limiter CPU (~100k–150k ops/s), and TLS handshake CPU if session resumption drops.
  - *Adaptation:* Enable TLS session tickets (with rotated keys), shard Redis rate-limit keys or switch to local approximate token buckets with async gossip/sync, and use multiple VIPs/L4 NLB targets in front of the gateway fleet.
- **100x (5M RPS):**
  - *What saturates first:* L4 load balancer / NAT gateway PPS limits, NIC interrupt queues, and centralized auth/config control planes.
  - *Adaptation:* Push TLS termination and static/cacheable rate-limiting to **Anycast CDN edge POPs**, use Maglev/ECMP L4 load balancers (`DSR` — Direct Server Return on ingress where applicable), and isolate gateway control plane (xDS / config push) from data plane so control-plane hiccups never drop data-plane traffic.

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **TLS Handshake Storm** | Gateway CPU hits 100%, p99 jumps from 5 ms to 5 s | 100k+ clients reconnect simultaneously without TLS session resumption | Enable TLS 1.3 session tickets, shed unauthenticated traffic at L4/SYN-cookie, use ECDSA certs (faster than RSA-2048) |
| **Redis Rate-Limiter Outage** | Every API request blocks or returns 500 | Synchronous Redis call in hot path times out (`200 ms+`) | Fail-open to local in-memory rate-limit fallback with short circuit-breaker timeout (`5 ms`) |
| **Slowloris / Slow-POST Attack** | Gateway hits `max_connections`, healthy users get 503 | Attackers open thousands of connections sending 1 byte/10s | Aggressive `client_header_timeout` / `client_body_timeout` (e.g., 5–10s), minimum body rate enforcement |
| **Upstream Brownout + Pool Exhaustion** | Gateway threads/sockets fill waiting on one slow service, taking down *all* routes | Shared upstream connection pool + no per-route circuit breaker | Per-upstream connection caps, strict upstream timeouts, outlier detection / circuit breaking |
| **JWKS Cache Miss Stampede** | IdP crashes when key rotates | Every gateway worker fetches `/.well-known/jwks.json` simultaneously | Single-flight (request coalescing) background JWKS refresh + serve stale keys during grace window |

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Nginx / OpenResty** | Extremely low memory footprint, battle-tested, Lua extensibility | Static config reload quirks (old workers linger), weaker native dynamic xDS | High-throughput edge proxy, static/simple L7 routing, cost-sensitive fleets |
| **Envoy Proxy** | Native gRPC/HTTP3, dynamic xDS API, rich observability & circuit breaking | Higher baseline RAM than Nginx, steeper operational curve | Cloud-native/K8s API gateways, gRPC-heavy microservices, dynamic routing |
| **HAProxy** | Ultra-fast L4/L7 C-based event loop, rock-solid health checks & stick tables | Less rich plugin ecosystem for custom auth/transforms than Envoy/Kong | Pure L4/L7 high-PPS load balancing, stick-table rate limiting without Redis |
| **Managed Cloud Gateway (AWS API GW)** | Zero infra management, built-in IAM/Cognito/WAF | Higher per-million-request cost at >10k RPS, 29s hard timeout, cold config limits | Early-stage products, serverless (Lambda) backends, spiky low-baseline APIs |

## 8. When to Use (and When NOT to Use)
- **Use a Reverse Proxy / API Gateway when:**
  - You expose multiple backend services behind a unified domain/API surface.
  - You need centralized TLS termination, JWT validation, rate limiting, and slow-client buffering.
  - You want canary/blue-green traffic splitting without redeploying application code.
- **Do NOT use (or bypass) a heavy API Gateway when:**
  - **Ultra-low-latency internal RPCs** (`< 1 ms` budget) between trusted services in the same VPC—use direct client-side LB or L4/mesh instead.
  - **Large binary/video streaming or bulk S3 transfers**—don't proxy gigabytes through an L7 gateway; issue **presigned URLs** so clients upload/download directly to object storage.
  - **Business logic inside the gateway**—keep the gateway thin; putting domain orchestration ("API gateway as monolith") creates a single point of failure and deployment bottleneck.

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between a reverse proxy and an API gateway?</summary>

- **Concise Answer:** A reverse proxy primarily handles transport and HTTP plumbing (TLS termination, caching, compression, load balancing, buffering). An API gateway is a specialized L7 reverse proxy that adds API-lifecycle and business-boundary features: JWT/OAuth2 validation, per-key rate limiting, schema validation, request/response transformation, and developer portal/monetization hooks.
- **Go Deeper:** In practice, modern tools blur the line—Envoy and Nginx are reverse proxies that power API gateways like Envoy Gateway, Kong, and Apisix.
- **Common Trap:** Treating them as two separate network hops by default. Usually one tier (the edge gateway) performs both roles to avoid extra latency.
</details>

<details>
<summary>2. [Intermediate] How do you implement distributed rate limiting at 500,000 RPS without making Redis a bottleneck?</summary>

- **Concise Answer:** Do not make a synchronous Redis round-trip on every single request. Use **local in-memory token buckets** on each gateway node that batch-sync counters to Redis asynchronously (e.g., every 100–500 ms), or shard Redis by tenant/user key across a Redis Cluster.
- **Go Deeper:** For strict global accuracy on low-volume/high-value endpoints (e.g., `/login`, `/payments`), use a Redis Lua script (`EVALSHA`). For high-volume endpoints, eventual-consistency batching trades ~1–5% overshoot during a 100 ms window for 100x lower Redis load and sub-millisecond gateway latency.
- **Common Trap:** Failing closed when Redis is unreachable—if Redis blips, the entire API goes down. Always configure a fail-open local fallback.
</details>

<details>
<summary>3. [Intermediate] Why do we put Nginx/Envoy in front of Node.js, Gunicorn, or Tomcat if those servers already speak HTTP?</summary>

- **Concise Answer:** Application runtimes are bad at handling thousands of slow, untrusted internet connections. Gunicorn (sync workers) or Tomcat (thread-per-request) will exhaust their worker pool if 500 slow-3G clients take 5 seconds each to upload a body. The reverse proxy buffers the slow I/O in an `epoll` event loop and only dispatches complete requests to app workers for fast (~10 ms) execution.
- **Go Deeper:** Proxies also handle TLS offloading, HTTP/2->HTTP/1.1 translation, static asset serving, and graceful zero-downtime reloads.
- **Common Trap:** Assuming Node.js's single-threaded event loop makes a reverse proxy unnecessary—Node still lacks multi-core TLS scaling, WAF/rate-limit isolation, and zero-downtime blue/green upstream draining.
</details>

<details>
<summary>4. [Advanced] During a 100x flash crowd, your gateway's `TIME_WAIT` sockets and ephemeral ports exhaust. Why, and how do you fix it?</summary>

- **Concise Answer:** If the gateway opens a *new* TCP connection to upstream per request and closes it, each closed connection lingers in `TIME_WAIT` for 60s (`2 * MSL`), exhausting the `~28k–64k` ephemeral ports per `(src_ip, dst_ip, dst_port)` tuple. Fix it by enabling **upstream HTTP keep-alive / HTTP/2 multiplexing** so thousands of requests reuse a small pool of persistent connections.
- **Go Deeper:** If you still hit port limits (e.g., connecting to one upstream VIP), bind multiple local source IPs on the gateway or scale out upstream pods/IPs so the 4-tuple `(src_ip, src_port, dst_ip, dst_port)` has more combinations.
- **Common Trap:** Recommending `net.ipv4.tcp_tw_recycle`—it was removed in Linux 4.12 because it breaks NATted clients.
</details>

<details>
<summary>5. [Advanced] How does an API gateway prevent a slow downstream service from causing a cascading failure across unrelated APIs?</summary>

- **Concise Answer:** Through **bulkheading** (per-upstream connection/concurrency limits), **aggressive timeouts**, **circuit breaking** (outlier detection that ejects failing hosts), and **load shedding** (returning `429` or `503` immediately when queue depth exceeds a threshold).
- **Go Deeper:** Without per-route concurrency caps, a 10s hang in `RecommendationsService` holds open gateway sockets and worker memory until `CheckoutService` also starts dropping requests.
- **Common Trap:** Setting retry policies on the gateway without a **retry budget**—retrying every timed-out request 3x turns a 1x brownout into a 4x self-inflicted DDoS.
</details>

## 10. Further Reading
- [Envoy Proxy Architecture & Threading Model](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/intro/threading_model)
- [Nginx: Inside NGINX — How We Designed for Performance & Scale](https://www.nginx.com/blog/inside-nginx-how-we-designed-for-performance-scale/)
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- Cross-link: [DevOps & Nginx/Infra Notes](../../04-devops/README.md)

---

**Navigation:** [Prev: Load Balancers](./05-load-balancers.md) | [Module Index](./README.md) | [Next: Service Mesh & Sidecars](./07-service-mesh-and-sidecars.md)
