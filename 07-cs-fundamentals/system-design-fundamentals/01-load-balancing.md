# Load Balancing

> **Summary:** A load balancer distributes incoming network or application traffic across multiple backend servers to maximize throughput, minimize latency, and eliminate single points of failure.

| Attribute | Details |
| :--- | :--- |
| **Subject** | System Design |
| **Level** | Beginner |
| **Prerequisites** | [Scalability Basics](./00-scalability-basics.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–25 min |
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
A **load balancer (LB)** sits between clients and a pool of backend servers, acting as a single virtual entry point (Virtual IP / domain). It inspects incoming traffic, tracks which backend servers are healthy, and routes each request to an appropriate server according to a routing algorithm.

Load balancers operate primarily at two OSI layers:
- **Layer 4 (Transport):** Routes based on IP address and TCP/UDP port without inspecting payload contents.
- **Layer 7 (Application):** Terminates the connection, inspects HTTP headers, URLs, cookies, or gRPC metadata, and routes intelligently.

---

## 2. Why It Exists
1. **Traffic Distribution:** Prevents any single backend server from being overwhelmed while others sit idle.
2. **High Availability:** Continuously runs **health checks**; if a server crashes, the LB stops sending it traffic within seconds.
3. **Zero-Downtime Deployments:** Allows operators to drain connections from old servers and shift traffic to new versions (rolling, blue-green, or canary deployments).
4. **Security & TLS Termination:** Offloads expensive TLS handshakes from app servers and hides internal server IPs from the public internet.

---

## 3. Intuition & Analogy
Imagine a busy airport security checkpoint with 10 screening lanes:
- **Without a Load Balancer:** Passengers guess which line is shortest, often piling into Lane 1 while Lane 8 is empty. If Lane 1's scanner breaks, everyone in that line is stuck.
- **With a Load Balancer:** A single queue feeds a dispatcher at the front. The dispatcher sends the next passenger to an open lane (**Round Robin** or **Least Connections**), skips any lane whose scanner is offline (**Health Check**), and can even send priority travelers to a dedicated lane (**Layer 7 Path/Header Routing**).

---

## 4. How It Works
Load balancers sit at multiple tiers: DNS/Edge, external L4/L7, and internal service-to-service.

```mermaid
flowchart LR
    C["Client"] --> DNS["DNS / Anycast Edge"]
    DNS --> LB1["Active LB (L4/L7)"]
    LB1 -. "Heartbeat / Keepalived" .- LB2["Standby LB"]
    LB1 -- "/api/users" --> S1["User Service 1"]
    LB1 -- "/api/users" --> S2["User Service 2"]
    LB1 -- "/api/orders" --> S3["Order Service 1"]
    LB1 -. "Health Check Fails (Removed)" .-> S4["Unhealthy Node"]
```

### Routing Algorithms
1. **Round Robin:** Cycles sequentially through servers (`S1 -> S2 -> S3 -> S1`). Simple, assumes uniform request cost and server capacity.
2. **Weighted Round Robin:** Assigns higher weights to beefier servers (e.g., `S1` gets 2x traffic of `S2`).
3. **Least Connections:** Sends the next request to the server with the fewest active connections—ideal when request durations vary widely.
4. **Least Response Time:** Combines active connections and measured latency to favor the fastest node.
5. **IP Hash / Consistent Hashing:** Hashes client IP or request key so the same client/key consistently hits the same backend (useful for local cache affinity).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Layer 4 (L4) LB** | Packet/connection-level balancer using IP + port; fast, payload-agnostic. |
| **Layer 7 (L7) LB** | Application-level reverse proxy inspecting HTTP/gRPC headers, paths, and cookies. |
| **Health Check** | Periodic probe (TCP handshake or HTTP `GET /health`) to detect dead or overloaded backends. |
| **TLS Termination** | Decrypting HTTPS at the load balancer so backends receive plain HTTP over a private VPC. |
| **Sticky Sessions (Affinity)** | Binding a user's session to a specific backend server via cookie or IP hash. |
| **Connection Draining** | Stopping new requests to a server while letting in-flight requests finish before shutdown. |
| **Active-Passive / Active-Active** | HA setups for the LB itself so the LB is not a single point of failure. |

---

## 6. Worked Example / Numerical
**Scenario:** An L7 load balancer fronts 3 heterogeneous servers with capacities:
- `S1` (8 vCPU): Weight = 4
- `S2` (4 vCPU): Weight = 2
- `S3` (4 vCPU): Weight = 2

Total weight = $4 + 2 + 2 = 8$.
For an incoming load of **16,000 RPS**:
- `S1` receives $\frac{4}{8} \times 16{,}000 = 8{,}000\text{ RPS}$
- `S2` receives $\frac{2}{8} \times 16{,}000 = 4{,}000\text{ RPS}$
- `S3` receives $\frac{2}{8} \times 16{,}000 = 4{,}000\text{ RPS}$

Now suppose `S3` fails its health check (3 consecutive `500` responses at 5s intervals = 15s detection). Remaining total weight = $4 + 2 = 6$:
- `S1` automatically absorbs $\frac{4}{6} \times 16{,}000 \approx 10{,}667\text{ RPS}$
- `S2` absorbs $\frac{2}{6} \times 16{,}000 \approx 5{,}333\text{ RPS}$

*(Planning note: Always keep 30–40% headroom per node so surviving nodes don't tip over when one fails!)*

---

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Advantages | Disadvantages |
| :--- | :--- | :--- |
| **L4 Load Balancing** | Ultra-low latency, high throughput (kernel/NIC level), works for any TCP/UDP protocol. | Cannot route by URL/header, cannot terminate TLS or cache HTTP responses. |
| **L7 Load Balancing** | Smart routing (path, host, canary), TLS termination, compression, WAF integration. | Higher CPU/memory overhead per request; must buffer/parse HTTP. |
| **Sticky Sessions** | Supports legacy stateful apps; improves local L1 cache hit rate. | Uneven load ("hot" users); breaks on node failure; complicates autoscaling. |

---

## 8. Comparison Table
| Feature | DNS Round Robin | Layer 4 (Transport) LB | Layer 7 (Application) LB |
| :--- | :--- | :--- | :--- |
| **Operates On** | Domain Name -> IP list | IP + TCP/UDP Port | HTTP/HTTPS/gRPC payloads |
| **Health-Check Speed** | Slow (limited by DNS TTL) | Fast (seconds) | Fast (seconds, deep `/health`) |
| **Content-Based Routing** | No | No | Yes (URL, headers, cookies) |
| **TLS Termination** | No | No (passthrough) | Yes |
| **Throughput / Overhead** | No inline proxy hop | Very high / very low | High / moderate |
| **Example** | Route 53 DNS | AWS NLB, IPVS/LVS | NGINX, HAProxy, Envoy, AWS ALB |

---

## 9. Real-World Usage
- **Two-Tier Edge Architecture:** Large platforms often pair an **L4 LB** (e.g., Maglev/IPVS/AWS NLB) at the edge for massive packet throughput, forwarding to a fleet of **L7 reverse proxies** (Envoy/NGINX) that handle TLS, auth, and path routing.
- **Canary Releases:** L7 LBs route 1% of requests (or users with header `X-Canary: true`) to a new microservice version while 99% stay on stable nodes.
- **Kubernetes Ingress & Service Mesh:** `kube-proxy` provides L4 load balancing for internal ClusterIPs, while Envoy sidecars or Ingress controllers provide L7 routing and retries.

---

## 10. Common Misconceptions
1. **"A load balancer is a single server."**
   - *Reality:* A single LB would be a Single Point of Failure. Production LBs run in active-passive (via VRRP/Keepalived) or active-active clusters behind DNS/BGP Anycast.
2. **"DNS Round Robin is enough for load balancing."**
   - *Reality:* Clients and ISPs cache DNS records ignoring short TTLs, so dead server IPs keep receiving traffic long after failure.
3. **"Round Robin always distributes load evenly."**
   - *Reality:* If one request is a cheap `GET /ping` and another is a heavy report export, Round Robin can still overload a server; **Least Connections** handles variable request costs much better.

---

## 11. Quick Revision
- **L4 LB** routes on IP/Port (fast, protocol-agnostic); **L7 LB** routes on HTTP/gRPC content (smart, supports TLS termination).
- **Algorithms:** Round Robin (uniform), Weighted (heterogeneous), Least Connections (variable duration), IP/Key Hash (affinity).
- **Health checks** automatically pull unhealthy nodes out of rotation.
- **Sticky sessions** hurt scalability and fault tolerance—prefer stateless backends.
- **Avoid LB as SPOF** using Active-Passive or Active-Active + BGP Anycast/DNS.
- **1-Minute Spoken Interview Answer:** "A load balancer distributes incoming requests across a pool of backend servers to improve throughput, latency, and availability. Layer 4 load balancers route fast at the TCP/UDP level using IP and port, while Layer 7 load balancers act as reverse proxies that terminate TLS and route based on HTTP paths or headers. Combined with active health checks and algorithms like Least Connections, load balancers let us scale horizontally and deploy with zero downtime."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a Layer 4 and a Layer 7 load balancer?</summary>

- **Concise Answer (2–5 sentences):** A Layer 4 load balancer operates at the transport layer, routing packets based solely on IP addresses and TCP/UDP ports without inspecting the payload. A Layer 7 load balancer operates at the application layer, terminating the client connection to inspect HTTP headers, URLs, or cookies before forwarding the request. L4 is faster and protocol-agnostic, while L7 enables smart routing and TLS termination.
- **Go Deeper:** In L4 Direct Server Return (DSR), the backend can even reply directly to the client, bypassing the LB on the return path. L7 requires two separate TCP connections (client-to-LB and LB-to-backend), enabling connection pooling, HTTP/2 multiplexing, and WAF inspection.
- **Likely Follow-Up:** *Which should you use for WebSockets or gRPC?* Answer: Both can work, but L7 is often needed for gRPC (HTTP/2 frame-level balancing) because a single long-lived TCP connection on L4 would stick all gRPC streams to one backend.
- **Common Trap:** Saying L4 cannot handle HTTPS—it can pass encrypted TCP packets straight through, it just cannot decrypt or inspect them.
</details>

<details>
<summary>2. [Basic] Why shouldn't you rely solely on DNS Round Robin for load balancing?</summary>

- **Concise Answer (2–5 sentences):** DNS Round Robin returns a rotating list of server IPs, but DNS resolvers, OSes, and browsers aggressively cache records—often ignoring low TTLs. If a server crashes, clients continue hitting the dead IP until caches expire. DNS also has no awareness of server load or active connection counts.
- **Go Deeper:** DNS is great for *global* geographic routing (GeoDNS) to direct users to the nearest data center's load balancer VIP, but inside the data center you need a true L4/L7 LB for sub-second failover.
- **Likely Follow-Up:** *How do global services handle data center failover if DNS is cached?* Answer: Using BGP Anycast at the edge, where multiple regions advertise the same IP prefix and BGP reroutes traffic automatically.
- **Common Trap:** Thinking setting DNS TTL to 1 second guarantees instant failover—many client/ISP resolvers enforce minimum TTL floors (e.g., 30–60s).
</details>

<details>
<summary>3. [Basic] When is Least Connections better than Round Robin?</summary>

- **Concise Answer (2–5 sentences):** Least Connections is better when requests have highly variable processing times or long-lived connections (e.g., file uploads, complex queries, WebSockets). Round Robin sends the same number of requests to every server regardless of how many slow requests are still running on one node, whereas Least Connections routes new work to the least-busy server.
- **Go Deeper:** A variation called **Power of Two Choices (P2C)** picks two servers at random and routes to the one with fewer connections, avoiding the coordination overhead of tracking global state across distributed LB nodes.
- **Likely Follow-Up:** *What happens if a newly restarted server has 0 connections?* Answer: It can get flooded immediately! Use a "slow start" or warm-up ramp so new nodes gradually receive traffic.
- **Common Trap:** Using Least Connections without checking if a failing server is returning `500` errors in 1 ms—fast failures look like "0 active connections" and attract all traffic (the "blackhole" effect).
</details>

<details>
<summary>4. [Intermediate] How do you prevent the load balancer itself from becoming a single point of failure?</summary>

- **Concise Answer (2–5 sentences):** You deploy redundant load balancers in an Active-Passive pair (using VRRP/Keepalived to float a Virtual IP on failure) or an Active-Active cluster behind DNS or BGP Anycast. Cloud providers also run multi-AZ LB fleets that automatically replace unhealthy LB nodes.
- **Go Deeper:** In Active-Passive, the standby monitors the primary via heartbeats and takes over the VIP within milliseconds if heartbeats stop. In Active-Active, multiple LBs share traffic simultaneously via ECMP (Equal-Cost Multi-Path) routing on top-of-rack switches.
- **Likely Follow-Up:** *If an Active-Active LB fleet scales out, how do they avoid breaking TCP connections when routing changes?* Answer: Consistent hashing on the 5-tuple (src IP, src port, dst IP, dst port, protocol) or shared connection-state tables.
- **Common Trap:** Forgetting that an LB inside a single Availability Zone is still vulnerable to a zone outage.
</details>

<details>
<summary>5. [Intermediate] What are sticky sessions, and what problems do they cause?</summary>

- **Concise Answer (2–5 sentences):** Sticky sessions (session affinity) force all requests from a specific user to go to the same backend server, usually via a load-balancer cookie or IP hash. They cause uneven load distribution (e.g., corporate NATs share one IP), break user state if that server crashes, and prevent smooth autoscaling.
- **Go Deeper:** The modern alternative is externalizing session state into Redis or using stateless JWTs. If you *must* use affinity (e.g., for an in-memory cache), use consistent hashing on the request key with graceful fallback rather than hard pinning.
- **Likely Follow-Up:** *When is soft affinity actually useful?* Answer: For ML inference or large in-memory read caches where hitting a warm node saves significant latency, provided any node can still serve the request on a miss.
- **Common Trap:** Using IP hashing for mobile users whose IPs change frequently as they switch between Wi-Fi and cellular towers.
</details>

<details>
<summary>6. [Intermediate] How should a load balancer's health check be designed?</summary>

- **Concise Answer (2–5 sentences):** A health check should verify that the application process is alive and ready to serve traffic (e.g., HTTP `GET /healthz` returning `200 OK`), using thresholds like 2–3 consecutive failures before eviction to avoid flapping. Crucially, differentiate between *liveness* (process up) and *readiness* (ready for traffic).
- **Go Deeper:** Never make `/healthz` query a shared database unless carefully bounded—if the DB blips for 1 second, every app server fails health checks simultaneously and the LB drops the entire fleet! Keep readiness checks lightweight.
- **Likely Follow-Up:** *What is connection draining (graceful shutdown)?* Answer: When removing a server, the LB stops sending *new* requests to it while allowing existing in-flight requests to complete before terminating the instance.
- **Common Trap:** Putting heavy DB/dependency checks inside the LB health endpoint and causing a fleet-wide cascade during a brief dependency hiccup.
</details>

<details>
<summary>7. [Advanced] Why does L4 load balancing fail to balance gRPC traffic effectively?</summary>

- **Concise Answer (2–5 sentences):** gRPC runs over HTTP/2, which multiplexes many concurrent RPC calls over a single long-lived TCP connection. Because an L4 load balancer only balances at TCP connection setup, all RPCs on that persistent connection hit the exact same backend server, causing severe skew when new servers scale out.
- **Go Deeper:** To balance gRPC properly, you need an L7 proxy (like Envoy) that understands HTTP/2 streams and balances per-request, or client-side load balancing (e.g., gRPC client resolving headless DNS and balancing across backend connections).
- **Likely Follow-Up:** *What are the pros and cons of client-side load balancing?* Answer: Zero extra proxy hop (lower latency), but every client language/SDK must implement health checking, discovery, and routing logic.
- **Common Trap:** Assuming HTTP/2 behaves like HTTP/1.1 where clients open multiple short-lived TCP connections.
</details>

<details>
<summary>8. [Advanced] What is Direct Server Return (DSR) and when is it used?</summary>

- **Concise Answer (2–5 sentences):** Direct Server Return is an L4 load-balancing technique where incoming client requests pass through the LB, but backend servers send response packets directly back to the client without going through the LB again. It is used for asymmetric, bandwidth-heavy workloads (like video streaming or large downloads) so the LB doesn't become a bandwidth bottleneck.
- **Go Deeper:** In DSR, the LB rewrites the destination MAC address (or encapsulates the packet) while keeping the Virtual IP as the destination IP. Backends have the VIP configured on a loopback interface (with ARP suppressed) so they can reply directly with the VIP as source IP.
- **Likely Follow-Up:** *Can you do DSR with L7 load balancing?* Answer: No, because L7 terminates the TCP connection at the LB and must proxy both directions.
- **Common Trap:** Ignoring asymmetric routing firewalls that drop return packets not originating from the original ingress hop.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** You have 4 servers behind a load balancer, each rated for 2,500 RPS max. Current peak traffic is 6,000 RPS. If 1 server crashes, will the remaining 3 servers survive? What if 2 crash?
   - **Solution:**
     - 3 servers healthy: $6{,}000 / 3 = 2{,}000\text{ RPS/server} < 2{,}500$ (survives with 20% headroom).
     - 2 servers healthy: $6{,}000 / 2 = 3{,}000\text{ RPS/server} > 2{,}500$ (overloaded -> cascading failure).

2. **Problem:** An L7 LB handles 50,000 RPS. Each TLS handshake takes 2 ms of CPU, and 10% of requests establish a new TLS connection (90% reuse TLS session tickets). How many CPU cores are needed just for TLS handshakes?
   - **Solution:**
     - New TLS handshakes/sec = $50{,}000 \times 0.10 = 5{,}000\text{ handshakes/s}$.
     - CPU time/sec = $5{,}000 \times 2\text{ ms} = 10{,}000\text{ ms} = 10\text{ CPU-seconds/s}$ -> minimum **10 dedicated CPU cores** (plus headroom, ~15 cores).

---

## 14. Further Reading
- [NGINX — What Is Load Balancing?](https://www.nginx.com/resources/glossary/load-balancing/)
- [Envoy Proxy Architecture Overview](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/arch_overview)
- [Google Cloud — Maglev: A Fast and Reliable Software Network Load Balancer](https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/)

---
**Navigation:** [Previous: Scalability Basics](./00-scalability-basics.md) | [Module Index](./README.md) | [Next: Caching](./02-caching.md)
