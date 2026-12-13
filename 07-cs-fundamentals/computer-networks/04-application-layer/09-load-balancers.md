# Load Balancers (L4 vs L7 & Algorithms)

> **Summary:** Load balancers distribute incoming network traffic across multiple backend servers to maximize availability and throughput—operating either at Layer 4 (fast TCP/UDP packet forwarding) or Layer 7 (content-aware HTTP routing, TLS termination, and health checks).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [CDN, Proxies & Reverse Proxies](./08-cdn-proxies-and-reverse-proxies.md), [Transport Layer Module](../03-transport-layer/README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
A **Load Balancer (LB)** is a traffic-distribution component sitting between clients and a pool of backend servers (upstream targets). It prevents any single server from becoming a bottleneck or single point of failure, and falls into two primary tiers:
1. **Layer 4 (L4) Load Balancer:** Routes traffic based on **IP address and TCP/UDP port** without inspecting application payloads (e.g., AWS NLB, IPVS/LVS, HAProxy TCP mode).
2. **Layer 7 (L7) Load Balancer:** Terminates the client connection, decrypts TLS, and routes based on **HTTP URL path, host header, cookies, or gRPC metadata** (e.g., **Nginx**, Envoy, AWS ALB, HAProxy HTTP mode).

> **Hands-On Practice:** For Nginx `upstream` load-balancing directives (`least_conn`, `ip_hash`, health checks), see [Nginx Notes](../../../04-devops/nginx/README.md).

---

## 2. Why It Exists
A single server has hard physical limits (CPU, RAM, NIC bandwidth, file descriptors) and represents a single point of failure (SPOF). Load balancers enable:
- **Horizontal Scaling:** Adding/removing backend instances transparently behind one virtual IP (VIP).
- **High Availability:** Running active/passive health checks (`/healthz`) and automatically draining unhealthy backends.
- **Zero-Downtime Deploys:** Gracefully draining connections from old servers while shifting traffic to new ones (Blue/Green, Canary).

---

## 3. Intuition & Analogy
- **L4 Load Balancer (Airport Baggage Sorter):** Looks *only* at the flight number tag on the outside of the suitcase (IP + Port) and slides it onto Conveyor Belt A, B, or C without ever opening the bag. Ultra-fast, millions of bags per second.
- **L7 Load Balancer (Customs Officer):** Opens the suitcase (terminates TLS, reads HTTP path `/api/v2` or `Cookie`), checks if it's healthy, and routes fragile items to Belt A and oversized items to Belt B—smarter, but takes more CPU per bag.

---

## 4. How It Works

### L4 NAT/DSR vs L7 Terminating Load Balancer
```mermaid
flowchart TB
    subgraph L4["Layer 4 Load Balancer (Single TCP Connection)"]
        C1["Client"] -- "TCP SYN (VIP:443)" --> LB4["L4 LB (NAT / DSR)"]
        LB4 -- "Forwards Packets" --> B1["Backend 1 (Terminates TLS)"]
        LB4 -. "Or" .-> B2["Backend 2 (Terminates TLS)"]
    end

    subgraph L7["Layer 7 Load Balancer (Two Separate TCP Connections)"]
        C2["Client"] -- "TLS/HTTP2 Conn 1" --> LB7["L7 LB (Terminates TLS)"]
        LB7 -- "Conn 2: /api/*" --> API["API Pool"]
        LB7 -- "Conn 2: /static/*" --> ST["Static Pool"]
    end
```

### Common Load-Balancing Algorithms

| Algorithm | How It Works | Best For |
| :--- | :--- | :--- |
| **Round Robin** | Cycles sequentially: S1 -> S2 -> S3 -> S1 | Homogeneous servers, uniform request cost |
| **Weighted Round Robin** | Assigns more requests to higher-capacity servers (e.g., 2x weight) | Mixed hardware sizes / canary rollouts (95% / 5%) |
| **Least Connections** | Picks the server with the fewest active open connections | Variable-duration requests (e.g., slow DB queries, WebSockets) |
| **Least Response Time / EWMA** | Picks server with lowest active connections + fastest recent latency | Heterogeneous/noisy cloud environments |
| **Consistent Hashing** | Hashes `user_id` or `URL` onto a hash ring | Stateful caches (Redis/CDN) to minimize cache misses on node changes |
| **IP Hash / Sticky Sessions** | Maps client IP or session cookie to the same backend | Legacy stateful apps (anti-pattern for modern stateless APIs) |

### Health Checks & High Availability
- **Active Health Checks:** LB periodically probes `GET /healthz` (L7) or TCP SYN (L4) every $N$ seconds; removes a server after $K$ consecutive failures.
- **Passive Health Checks:** LB marks a backend unhealthy immediately if live traffic returns consecutive `502`/`503`/timeouts.
- **Avoiding LB as SPOF:** Run LBs in Active-Active (BGP ECMP / DNS) or Active-Passive pairs (VRRP / `keepalived`).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **VIP (Virtual IP)** | The public IP address exposed by the load balancer to clients. |
| **DSR (Direct Server Return)** | L4 optimization where backends reply *directly* to clients, bypassing the LB on the return path. |
| **Consistent Hashing** | Hashing technique where adding/removing 1 of $N$ servers remaps only $\approx 1/N$ of keys. |
| **Sticky Sessions (Session Affinity)** | Pinning a user's requests to one backend via cookie or IP hash. |
| **Connection Draining** | Stopping *new* requests to a server while letting in-flight requests finish before shutdown. |
| **ECMP (Equal-Cost Multi-Path)** | Network-layer routing that spreads traffic across multiple active L4 load balancers. |

---

## 6. Worked Example / Numerical

**Scenario:** A pool of 3 backend servers (`S1`, `S2`, `S3`) handles requests of varying cost:
- Fast requests (`/ping`): take `10 ms`
- Heavy report requests (`/report`): take `2,000 ms`
Suppose 6 requests arrive in order: `[Heavy, Fast, Fast, Heavy, Fast, Fast]`. Compare **Round Robin** vs **Least Connections** at `t = 5 ms`:
1. **Round Robin:**
   - Req 1 (Heavy) -> `S1`, Req 2 (Fast) -> `S2`, Req 3 (Fast) -> `S3`, Req 4 (Heavy) -> **`S1`** (again!).
   - Now `S1` is stuck running **two** 2-second reports (`4,000 ms` queue!), while `S2` and `S3` finish their fast requests in `10 ms` and sit idle.
2. **Least Connections:**
   - Req 1 (Heavy) -> `S1` (active: `S1=1, S2=0, S3=0`).
   - Req 2 (Fast) -> `S2`, finishes at `10 ms`. Req 3 (Fast) -> `S3`, finishes at `10 ms`.
   - Req 4 (Heavy) -> picks `S2` or `S3` (0 active), **never** `S1` (1 active). Load stays balanced across all servers.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **L4 vs L7:** L4 handles millions of packets/sec with minimal latency and preserves end-to-end TLS encryption to backends, *but* cannot route by HTTP path/headers or multiplex HTTP/2 connections across backends. L7 enables smart routing, WAF, rate limiting, and TLS offload, *but* adds TLS termination CPU cost and a second TCP hop.
- **Sticky Sessions:** Easy way to support legacy in-memory sessions, *but* breaks even load distribution (hot spots) and drops user sessions if that backend crashes. Stateless backends + Redis/JWT are strongly preferred.

---

## 8. Comparison Table

| Feature | Layer 4 Load Balancer | Layer 7 Load Balancer |
| :--- | :--- | :--- |
| **OSI Layer** | Transport (TCP / UDP) | Application (HTTP / gRPC / WS) |
| **Routing Criteria** | IP address & Port | URL path, Host, Headers, Cookies |
| **TLS Termination** | Pass-through (Backend terminates) | **Yes** (LB terminates TLS) |
| **TCP Connections** | 1 end-to-end connection (NAT/DSR) | **2 connections** (Client-LB, LB-Backend) |
| **Throughput / Latency** | **Highest throughput, lowest latency** | Slightly higher CPU & latency |
| **HTTP/2 Multiplexing** | Pins whole TCP conn to 1 backend | **Can distribute individual HTTP/2 streams** |
| **Examples** | AWS NLB, IPVS/LVS, HAProxy (TCP) | Nginx, Envoy, AWS ALB, HAProxy (HTTP) |

---

## 9. Real-World Usage
- **Two-Tier Architecture (L4 + L7):** Large cloud architectures (and Kubernetes `LoadBalancer` + `Ingress`) place an **L4 load balancer** (BGP ECMP / AWS NLB) at the front for massive packet scale and high availability, forwarding to a fleet of **L7 reverse proxies** (Envoy / Nginx / ALB) that terminate TLS and route to microservices.
- **gRPC Load Balancing:** Because gRPC uses long-lived HTTP/2 connections, an **L4 LB** pins the entire HTTP/2 connection to one backend pod (causing uneven load!). gRPC requires an **L7 LB** (like Envoy) or client-side load balancing to distribute individual RPC streams.

---

## 10. Common Misconceptions
- **"Round Robin always distributes load evenly."** False. If request durations vary widely (10 ms vs 5s) or long-lived HTTP/2/gRPC connections are used, Round Robin can overload one server; **Least Connections** or **EWMA** is much better.
- **"Adding a load balancer eliminates all single points of failure."** False—unless the load balancer *itself* is redundant (Active-Active ECMP or Active-Passive VRRP).
- **"L4 load balancers can route `/api` to Service A and `/images` to Service B."** False. L4 only sees encrypted TCP/IP packets and ports; path-based routing requires **L7**.

---

## 11. Quick Revision
- **L4 Load Balancer:** Operates on IP + TCP/UDP port; ultra-fast, TLS pass-through, 1 TCP connection (NAT or DSR).
- **L7 Load Balancer:** Terminates TLS, inspects HTTP/gRPC headers/paths, splits into 2 TCP connections, supports WAF & rate limiting.
- **Algorithms:** Round Robin (uniform), Least Connections (variable latency), Consistent Hashing (stateful caches), Sticky Sessions (avoid if possible).
- **gRPC Trap:** Needs **L7** load balancing because L4 pins long-lived HTTP/2 connections to a single backend.
- **Health Checks + Connection Draining** ensure zero-downtime deployments.
- **1-Minute Spoken Interview Answer:** "Load balancers distribute traffic across backend pools for scalability and high availability. Layer 4 load balancers route at the TCP/UDP level using IP and port without decrypting payloads, offering ultra-high throughput and low latency—often using Direct Server Return. Layer 7 load balancers terminate TLS and inspect HTTP paths, headers, and cookies, enabling content-based routing, rate limiting, and per-stream multiplexing for HTTP/2 and gRPC. For algorithms, Round Robin works for uniform requests, Least Connections handles variable request durations, and Consistent Hashing minimizes cache misses for stateful pools. In production, teams often pair an L4 tier for scale with an L7 tier like Nginx or Envoy for smart routing."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a Layer 4 and a Layer 7 load balancer?</summary>

- **Concise Answer (2–5 sentences):** A Layer 4 load balancer forwards packets based purely on IP addresses and TCP/UDP ports without terminating TLS or reading HTTP content, giving it maximum throughput and minimal latency. A Layer 7 load balancer terminates TLS, parses HTTP/gRPC messages, and routes based on URL paths, headers, or cookies.
- **Go Deeper:** L4 maintains a single end-to-end TCP connection between client and backend, whereas L7 maintains two separate TCP connections (client-to-LB and LB-to-backend) and can pool/reuse backend connections.
- **Likely Follow-Up:** Which one can inspect a `Cookie` or route `/v1` vs `/v2`? (Only Layer 7.)
- **Common Trap:** Saying L4 load balancers terminate HTTPS TLS.
</details>

<details>
<summary>2. [Basic] When should you use Least Connections instead of Round Robin?</summary>

- **Concise Answer (2–5 sentences):** Round Robin assumes every request takes roughly the same time and every server has equal capacity. When request processing times vary widely (e.g., fast cache hits vs slow PDF exports) or connections are long-lived (WebSockets), Round Robin can pile heavy work onto one server; **Least Connections** always routes new requests to the least-busy server.
- **Go Deeper:** Even better in distributed systems is **Power of Two Choices (P2C)** combined with Least Connections or EWMA latency, which avoids herd behavior without scanning all $N$ backends.
- **Likely Follow-Up:** What if servers have different CPU sizes (e.g., 4 vCPU vs 16 vCPU)? (Use **Weighted** Round Robin or Weighted Least Connections.)
- **Common Trap:** Using Round Robin for long-lived WebSocket connections when servers restart unevenly.
</details>

<details>
<summary>3. [Intermediate] Why does gRPC fail to load-balance evenly behind a Layer 4 load balancer?</summary>

- **Concise Answer (2–5 sentences):** gRPC runs over **HTTP/2**, which multiplexes thousands of RPC calls over a single long-lived TCP connection. An L4 load balancer only balances at the *TCP connection* level, so it pins that entire HTTP/2 connection to one backend pod—leaving newly scaled-out pods idle. You need an **L7 load balancer** (like Envoy) or client-side load balancing to distribute individual HTTP/2 streams.
- **Go Deeper:** A partial L4 workaround is setting `max_connection_age` on the gRPC server so clients periodically reconnect and rebalance, though L7 proxying is cleaner.
- **Likely Follow-Up:** Does HTTP/1.1 have this same problem? (Less severely, because HTTP/1.1 opens multiple connections and closes idle ones more often, though keep-alive pooling still benefits from L7.)
- **Common Trap:** Deploying Kubernetes `Service` (which uses L4 kube-proxy/IPVS) for internal gRPC microservices and wondering why Pod 1 is at 100% CPU while Pods 2–5 are at 5%.
</details>

<details>
<summary>4. [Intermediate] What is Direct Server Return (DSR), and why do L4 load balancers use it?</summary>

- **Concise Answer (2–5 sentences):** Normally, both inbound requests and outbound responses pass through the load balancer, making the LB's outbound NIC a bottleneck for video or file downloads. With **DSR**, the L4 LB forwards inbound packets (preserving the client's source IP and VIP), and the backend server replies **directly** to the client, bypassing the LB completely on the return path.
- **Go Deeper:** Because HTTP responses (video, HTML, JSON) are typically 10–100x larger than HTTP requests, DSR multiplies the effective capacity of the load balancer.
- **Likely Follow-Up:** Can an L7 load balancer use DSR? (No—because L7 terminates TCP/TLS and must re-encrypt/proxy the response back to the client.)
- **Common Trap:** Forgetting that DSR requires configuring the VIP on the backend server's loopback interface (`lo`) with ARP suppressed.
</details>

<details>
<summary>5. [Intermediate] What are Sticky Sessions, and what are their downsides?</summary>

- **Concise Answer (2–5 sentences):** Sticky sessions (session affinity) force all requests from a given user to hit the same backend server, usually via an LB-inserted cookie or client IP hash. The downsides are uneven load distribution (one "heavy" user or corporate NAT IP overloads one server), broken auto-scaling, and lost user state if that specific server crashes.
- **Go Deeper:** Externalizing session state into Redis or using signed stateless JWTs eliminates the need for sticky sessions.
- **Likely Follow-Up:** Why is IP-hash stickiness unreliable for mobile users? (Mobile users switch IPs between Wi-Fi and 5G, and corporate/carrier NATs put thousands of users behind one IP.)
- **Common Trap:** Using IP-based stickiness as a substitute for a shared session store.
</details>

<details>
<summary>6. [Intermediate] How does Consistent Hashing help when load balancing across cache servers?</summary>

- **Concise Answer (2–5 sentences):** Standard `hash(key) % N` remaps almost *every* key when a server is added or removed ($N$ changes to $N \pm 1$), causing a massive cache-miss storm. **Consistent Hashing** maps both servers and keys onto a circular hash ring, so adding or removing 1 server only remaps roughly $1/N$ of the keys.
- **Go Deeper:** Production implementations use **virtual nodes (vnodes)**—placing each physical server at 100+ points around the ring—to prevent uneven key distribution.
- **Likely Follow-Up:** Where is consistent hashing used in practice? (CDNs, Redis Cluster / Memcached clients, Dynamo-style databases, and Nginx `hash $request_uri consistent`.)
- **Common Trap:** Using `hash(key) % N` for a distributed cache cluster.
</details>

<details>
<summary>7. [Advanced] How do you ensure the Load Balancer itself is not a Single Point of Failure (SPOF)?</summary>

- **Concise Answer (2–5 sentences):** In an **Active-Passive** setup, two LBs share a Virtual IP using VRRP (`keepalived`), where the standby takes over within seconds if the primary stops sending heartbeats. In high-scale **Active-Active** setups, multiple LBs advertise the same VIP via **BGP ECMP (Equal-Cost Multi-Path)** so routers spread flows across all healthy LBs simultaneously.
- **Go Deeper:** Cloud LBs (AWS ALB/NLB) abstract this away by spanning multiple Availability Zones and scaling nodes behind DNS/Anycast VIPs.
- **Likely Follow-Up:** What happens to existing TCP connections if an Active-Passive failover occurs without state sync? (Existing connections reset unless connection-tracking state is replicated via `conntrackd`.)
- **Common Trap:** Placing one single Nginx VM in front of 20 app servers and calling the architecture "High Availability."
</details>

<details>
<summary>8. [Advanced] Explain Connection Draining (Graceful Shutdown) during a rolling deployment.</summary>

- **Concise Answer (2–5 sentences):** Before terminating a backend server during a deploy, the orchestrator marks it as "draining" (or fails its readiness probe) at the load balancer. The LB immediately stops sending *new* requests to that server, while allowing *in-flight* requests to finish within a drain timeout before closing sockets and shutting down the process.
- **Go Deeper:** Because health checks and LB config propagation are asynchronous, backends should also wait a few seconds (`preStop` sleep in Kubernetes) after failing `/readyz` before closing their listening socket so in-flight packets aren't dropped with `502 Bad Gateway`.
- **Likely Follow-Up:** What is the difference between a Kubernetes `livenessProbe` and `readinessProbe` in relation to load balancing? (`readinessProbe` controls whether the pod receives LB traffic; `livenessProbe` restarts a deadlocked container.)
- **Common Trap:** Sending `SIGKILL` immediately to backend containers during a deploy, causing `502` errors for active users.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** You have a 4-node Redis cache cluster (`N = 4`) behind a load balancer using `hash(user_id) % N`. One node crashes (`N = 3`). Roughly what fraction of cached keys now map to a *different* server? How does Consistent Hashing change this?
   - **Solution:**
     - With `hash(k) % N`: Changing `% 4` to `% 3` remaps roughly **75%** ($1 - \frac{1}{4}$, actually $\approx 75\%$) of keys, causing a massive cache miss spike.
     - With **Consistent Hashing**: Only keys belonging to the dead node are redistributed, remapping only **25%** ($1/N$) of keys.

2. **Problem:** A team runs 10 gRPC microservice pods in Kubernetes behind a standard L4 `ClusterIP` Service. CPU monitoring shows Pod #1 at 95% CPU and Pods #2–10 at 2% CPU. Explain why and how to fix it.
   - **Solution:**
     - **Why:** gRPC multiplexes all requests over a single persistent HTTP/2 TCP connection, and L4 `ClusterIP` (iptables/IPVS) load-balances only when a new TCP connection is opened—pinning the entire connection to Pod #1.
     - **Fix:** Introduce an **L7 gRPC-aware load balancer/service mesh** (e.g., Envoy / Linkerd / Istio) or enable **client-side load balancing** (gRPC `round_robin` resolver with headless DNS).

---

## 14. Further Reading
- [Nginx Load Balancing & Upstream Docs](../../../04-devops/nginx/README.md)
- [Envoy Proxy: Architecture & Load Balancing Overview](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/overview)
- [HAProxy Architecture Guide](https://www.haproxy.org/)

---
**Navigation:** [Previous: CDN, Proxies & Reverse Proxies](./08-cdn-proxies-and-reverse-proxies.md) | [Module Index](./README.md) | Next: —
