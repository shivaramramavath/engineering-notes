# Scalability Basics

> **Summary:** Scalability is a system's ability to handle growing amounts of work—users, requests, or data—by adding resources without degrading performance or reliability.

| Attribute | Details |
| :--- | :--- |
| **Subject** | System Design |
| **Level** | Beginner |
| **Prerequisites** | None (entry point for System Design Fundamentals) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–30 min |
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
Scalability measures how gracefully a software system's capacity (requests per second, concurrent connections, stored bytes) grows when you add hardware or restructure components. A scalable system maintains acceptable **latency** (how fast a single request finishes) as **throughput** (how many requests finish per second) increases.

There are two primary axes of scaling:
- **Vertical Scaling (Scale Up):** Upgrading a single machine with a faster CPU, more RAM, or NVMe SSDs.
- **Horizontal Scaling (Scale Out):** Adding more machines (nodes) to a pool and distributing work across them.

---

## 2. Why It Exists
Every successful application eventually outgrows a single server:
1. **Traffic Spikes:** Product launches, flash sales, or viral content can multiply traffic by 10x–100x in minutes.
2. **Hardware Ceilings:** A single machine has physical limits on CPU cores, memory bus bandwidth, and network interface cards (NICs).
3. **Single Point of Failure (SPOF):** Running on one beefy server means any hardware fault or OS reboot causes total downtime.
4. **Tail Latency Protection:** As CPU utilization crosses ~70–80%, queuing delays cause **p99 latency** (the 99th percentile response time) to spike nonlinearly even if average latency looks fine.

---

## 3. Intuition & Analogy
Imagine a popular coffee shop with one barista:
- **Vertical Scaling:** Hiring a world-champion barista and buying a faster espresso machine. Throughput doubles, but there is still only one person; if they take a break, the shop stops, and eventually even the fastest human hits a physical speed limit.
- **Horizontal Scaling:** Opening three identical espresso stations with three baristas and a host at the door directing customers to the shortest line. You can keep adding stations as the neighborhood grows, though you now need coordination (shared inventory, order tickets, and a host).
- **Latency vs. Throughput & p99:** If each espresso takes 60 seconds to pull, **latency** is 60s. With 1 barista, **throughput** is 1 drink/min; with 3 baristas, throughput is 3 drinks/min—even though each customer still waits 60s. If 99 customers wait 60s, but 1 customer's order requires grinding decaf beans and takes 5 minutes, the **average** looks near 62s, while **p99** exposes that worst-case experience.

---

## 4. How It Works
When traffic grows, systems typically evolve from a single node to a horizontally scaled, stateless tier backed by scaled data stores.

```mermaid
flowchart LR
    C["Clients (Users)"] --> LB["Load Balancer"]
    subgraph Stateless["Stateless App Tier (Scale Out)"]
        A1["App Server 1"]
        A2["App Server 2"]
        A3["App Server N"]
    end
    LB --> A1
    LB --> A2
    LB --> A3
    A1 --> DB["Shared State / Database Tier"]
    A2 --> DB
    A3 --> DB
```

### Core Mechanics
1. **Stateless Application Tier:** App servers do not store user sessions in local RAM. Session state lives in a shared store (e.g., Redis) or signed tokens (JWT), so *any* server can handle *any* request.
2. **Little's Law (Queuing Intuition):**
   - $L = \lambda \times W$, where $L$ is average concurrent requests in the system, $\lambda$ is arrival rate (throughput), and $W$ is average time spent in the system (latency).
   - If latency $W$ doubles under load, concurrent connections $L$ double for the same arrival rate, exhausting thread pools or memory.
3. **Percentiles (p50, p95, p99):**
   - Sort all request latencies in a window. **p50** (median) is the middle value; **p99** means 99% of requests were faster than this value and 1% were slower.
   - Averages hide outliers; p99 reveals tail-latency amplification (especially in microservices where one user request fans out to 10 backend calls—the probability that *at least one* of 10 calls hits a p99 delay is $1 - 0.99^{10} \approx 9.6\%$).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Vertical Scaling (Scale Up)** | Increasing the capacity of a single node (more CPU, RAM, disk IOPS). |
| **Horizontal Scaling (Scale Out)** | Adding more nodes to a distributed pool and splitting traffic/data across them. |
| **Latency** | Time elapsed from sending a request to receiving its response (measured in ms). |
| **Throughput** | Number of operations completed per unit time (QPS, RPS, MB/s). |
| **p50 / p95 / p99 Latency** | Latency percentiles; p99 is the threshold below which 99% of requests complete. |
| **Stateless Service** | A service that stores no client session data between requests on local instance memory. |
| **Amdahl's Law** | Formula bounding speedup when only part of a workload can be parallelized: $S = \frac{1}{(1 - p) + p/N}$. |
| **Tail Latency Amplification** | Phenomenon where fanning out one request to many parallel services makes p99 delays occur far more often than 1%. |

---

## 6. Worked Example / Numerical
**Scenario:** An API endpoint handles $\lambda = 2{,}000\text{ RPS}$ with an average latency $W = 50\text{ ms}$ ($0.05\text{ s}$).
1. **Concurrency via Little's Law:**
   $$L = \lambda \times W = 2{,}000 \times 0.05 = 100\text{ concurrent requests}$$
   If each worker thread handles 1 request at a time, you need at least 100 active worker threads across your fleet.
2. **Tail Latency Amplification:**
   Suppose a page render makes $k = 20$ parallel internal RPC calls, each with a 1% chance ($p = 0.01$) of taking $\ge 500\text{ ms}$ (its p99).
   $$\text{Probability page render hits }\ge 500\text{ ms} = 1 - (1 - 0.01)^{20} = 1 - 0.99^{20} \approx 1 - 0.8179 = 18.2\%$$
   Nearly 1 in 5 users experiences the "1% slow" case!
3. **Amdahl's Law Bottleneck:**
   Suppose 10% of a request's execution is strictly serialized (e.g., acquiring a global DB lock, $1 - p = 0.10$) and 90% is parallelizable ($p = 0.90$). Even with $N = \infty$ cores:
   $$S_{\max} = \frac{1}{0.10 + 0} = 10\times$$
   Adding more app servers cannot overcome a 10% serial bottleneck.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Approach | Advantages | Disadvantages |
| :--- | :--- | :--- |
| **Vertical Scaling** | Zero code changes; no distributed state or network hops; simple ops. | Hard hardware ceiling; expensive high-end instances; single point of failure; downtime during upgrades. |
| **Horizontal Scaling** | Near-linear capacity growth; fault tolerance (node loss is survivable); commodity hardware. | Requires stateless design or data partitioning; network latency between nodes; complex deployment, monitoring, and consistency. |

---

## 8. Comparison Table
| Dimension | Vertical Scaling | Horizontal Scaling |
| :--- | :--- | :--- |
| **Unit of Growth** | Bigger machine (CPU/RAM) | More machines (nodes) |
| **Downtime on Upgrade** | Often required (reboot/migrate) | Zero-downtime rolling updates |
| **Fault Tolerance** | Low (SPOF unless paired with standby) | High (traffic shifts to healthy nodes) |
| **Complexity** | Low (single-process memory) | High (load balancing, distributed state) |
| **Cost Curve** | Super-linear at top tier | Linear with commodity nodes |
| **Best Fit** | Early-stage startups, single-node RDBMS | Web/API tiers, distributed caches, Big Data |

---

## 9. Real-World Usage
- **Stateless Web Tiers:** Virtually all modern web backends (e.g., containerized microservices behind Kubernetes/ECS) scale horizontally using autoscaling groups triggered by CPU or request queue depth.
- **Vertical First, Horizontal Later:** Many startups run PostgreSQL vertically up to 64–128 vCPUs and hundreds of GBs of RAM before introducing read replicas or sharding, avoiding premature distributed-systems complexity.
- **SLO Tracking via Percentiles:** Production observability tools (Prometheus, Datadog) alert on p95/p99 latency rather than mean latency so slow tail experiences are caught early.

---

## 10. Common Misconceptions
1. **"Higher throughput always means lower latency."**
   - *Reality:* Batching requests increases throughput (fewer network round-trips) at the cost of higher individual request latency (waiting for the batch to fill).
2. **"Average latency is a good health metric."**
   - *Reality:* Averages mask severe tail pain. If 99% of requests take 10 ms and 1% take 10,000 ms, the mean is ~110 ms, hiding that 1 in 100 users waited 10 seconds.
3. **"Just add more servers to scale any workload."**
   - *Reality:* If the database or a shared lock is the bottleneck, adding app servers only sends more concurrent queries to the bottleneck and makes things worse.

---

## 11. Quick Revision
- **Vertical = Scale Up** (bigger box, simple, hits hardware ceiling & SPOF).
- **Horizontal = Scale Out** (more boxes, fault-tolerant, requires statelessness & load balancing).
- **Latency** = time per request; **Throughput** = requests per second.
- **Little's Law:** $L = \lambda \times W$ connects concurrency, throughput, and latency.
- **p99 matters** because averages hide outliers and fan-out amplifies tail latency.
- **Amdahl's Law** limits speedup by the non-parallelizable (serial) fraction of work.
- **1-Minute Spoken Interview Answer:** "Scalability is a system's ability to handle increased load without degrading latency or reliability. We can scale vertically by upgrading a single machine—which is simple but hits hardware limits and creates a single point of failure—or horizontally by adding stateless nodes behind a load balancer. When measuring performance, we track both throughput (RPS) and tail latency like p99 rather than averages, because fan-out across microservices amplifies rare slowdowns into frequent user-facing delays."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between vertical scaling and horizontal scaling?</summary>

- **Concise Answer (2–5 sentences):** Vertical scaling (scaling up) adds more CPU, RAM, or faster storage to a single machine. Horizontal scaling (scaling out) adds more machines to a pool and distributes traffic across them. Vertical scaling is simpler because there is no distributed state, while horizontal scaling provides fault tolerance and higher total capacity.
- **Go Deeper:** Vertical scaling requires no application architecture changes—in-memory caches and local locks continue to work. However, you eventually hit physical hardware ceilings and pay steep premiums for top-tier servers. Horizontal scaling requires making the compute tier stateless and introducing load balancers and distributed data strategies.
- **Likely Follow-Up:** *When would you choose vertical scaling over horizontal scaling?* Answer: Early-stage products or relational databases where single-node performance is sufficient and distributed coordination overhead isn't justified yet.
- **Common Trap:** Claiming horizontal scaling is always better—for many workloads, scaling vertically first saves months of engineering complexity.
</details>

<details>
<summary>2. [Basic] Explain the difference between latency and throughput. Can you improve one without the other?</summary>

- **Concise Answer (2–5 sentences):** Latency is the time it takes to process a single request from start to finish, while throughput is the number of requests a system completes per unit time. Yes, they can move independently: adding parallel workers increases throughput without reducing individual request latency, and batching increases throughput while actually increasing latency.
- **Go Deeper:** Think of a highway: adding more lanes increases throughput (cars/hour), while increasing the speed limit reduces latency (travel time). In distributed systems, TCP connection reuse, async I/O, and batching often trade a few milliseconds of latency for massive throughput gains.
- **Likely Follow-Up:** *What happens to latency when throughput approaches 100% of system capacity?* Answer: Queuing delays grow exponentially, causing latency to spike sharply.
- **Common Trap:** Confusing high throughput with low latency, or assuming throughput = 1 / latency (that only holds for a single sequential worker with zero parallelism).
</details>

<details>
<summary>3. [Basic] Why do engineers measure p95 and p99 latency instead of average latency?</summary>

- **Concise Answer (2–5 sentences):** Average latency is easily skewed and hides bad user experiences experienced by the slowest fraction of requests. Percentiles like p99 tell you the worst-case latency experienced by 99% of requests, exposing garbage collection pauses, lock contention, or cold caches.
- **Go Deeper:** In web services, the slowest 1% of requests often belong to your heaviest, most valuable users (who have large carts, long histories, or many friends). Furthermore, if one page load triggers multiple backend calls, the probability of hitting at least one p99 delay grows rapidly.
- **Likely Follow-Up:** *How do you compute p99 across multiple servers?* Answer: You cannot average per-server p99s; you must aggregate latency histograms (e.g., HdrHistogram or Prometheus buckets) and compute the global percentile.
- **Common Trap:** Averaging p99 values across 10 servers—mathematically invalid because percentiles are non-additive.
</details>

<details>
<summary>4. [Intermediate] What makes a service "stateless," and why is it critical for horizontal scaling?</summary>

- **Concise Answer (2–5 sentences):** A stateless service does not store client session or workflow state in the local process memory between requests. Any required state is passed in the request (like a JWT) or stored in an external shared store (like Redis or a database). This allows any server instance to handle any request, enabling effortless autoscaling and zero-downtime restarts.
- **Go Deeper:** If a service is stateful (e.g., storing shopping carts in local RAM), you must use sticky sessions at the load balancer. Sticky sessions cause uneven load distribution, break when an instance crashes, and complicate rolling deployments.
- **Likely Follow-Up:** *Are there cases where stateful services are still used?* Answer: Yes—databases, distributed caches, and real-time WebSocket/game servers often hold state in memory and require specialized routing or partitioning.
- **Common Trap:** Thinking "stateless" means the system has no database—the *application tier* is stateless, while state is pushed down to a dedicated data tier.
</details>

<details>
<summary>5. [Intermediate] How does Little's Law help in capacity planning?</summary>

- **Concise Answer (2–5 sentences):** Little's Law states $L = \lambda \times W$: the average number of concurrent requests in a system ($L$) equals the arrival rate ($\lambda$) multiplied by the average response time ($W$). It lets you calculate how many worker threads or connections you need—and predicts how fast concurrency will exhaust resources if latency spikes.
- **Go Deeper:** If your service handles 1,000 RPS with 100 ms latency, it holds 100 concurrent requests. If a downstream database slows down to 1,000 ms (1 s), concurrency jumps to 1,000—10x more threads and memory—often triggering cascading out-of-memory crashes.
- **Likely Follow-Up:** *What happens if arrival rate $\lambda$ exceeds maximum departure rate?* Answer: The queue grows unboundedly ($L \to \infty$) unless you apply backpressure or load shedding.
- **Common Trap:** Sizing thread pools solely for normal latency without accounting for latency spikes under degraded downstream conditions.
</details>

<details>
<summary>6. [Intermediate] Why does adding more app servers sometimes fail to increase system throughput?</summary>

- **Concise Answer (2–5 sentences):** By Amdahl's Law and bottleneck theory, adding app servers only speeds up the app tier; if the shared database, a global lock, or external API is saturated, throughput plateaus or even drops due to extra contention. More app servers can actually worsen a bottleneck by opening more connections and retries against an overloaded database.
- **Go Deeper:** Common downstream bottlenecks include single-writer databases, connection pool exhaustion, distributed locks, and shared cache hot keys. To scale past them, you must cache reads, shard writes, or queue async work.
- **Likely Follow-Up:** *How do you identify where the bottleneck is?* Answer: Inspect CPU, memory, disk I/O, network saturation, and per-hop distributed traces to see which tier's queue depth or latency is growing.
- **Common Trap:** Blindly enabling aggressive autoscaling on the web tier without protecting the database with connection limits or circuit breakers.
</details>

<details>
<summary>7. [Advanced] Explain tail latency amplification and how to mitigate it.</summary>

- **Concise Answer (2–5 sentences):** When a single user request fans out to $N$ parallel backend calls, the overall latency is dictated by the slowest call, so the probability of experiencing a p99 delay becomes $1 - 0.99^N$. At $N=50$, roughly 39% of user requests hit a tail delay. Mitigation techniques include hedged requests, timeouts with fallbacks, caching, and reducing fan-out depth.
- **Go Deeper:** Hedged requests (sending a duplicate request to another replica if the first doesn't respond within p95) dramatically cut tail latency at a small cost in extra traffic (typically <5%). Other defenses include circuit breakers and returning partial/stale results when a non-critical dependency lags.
- **Likely Follow-Up:** *What is the danger of hedged requests during an outage?* Answer: If the backend is overloaded rather than hitting a random single-node hiccup, hedging doubles traffic and accelerates collapse—so hedging must be rate-limited or disabled under high load.
- **Common Trap:** Assuming a 99% SLA per microservice gives a 99% SLA for the composite user request.
</details>

<details>
<summary>8. [Advanced] Distinguish between scalability, elasticity, and high availability.</summary>

- **Concise Answer (2–5 sentences):** Scalability is the ability to handle growing load by adding resources; elasticity is the ability to automatically scale resources both up and down in real time to match demand; high availability is the ability to remain operational despite component failures. A system can be scalable without being elastic (manual provisioning) or highly available without being scalable (active-passive single node).
- **Go Deeper:** True elasticity requires fast startup times (containers/serverless), automated health checks, and graceful connection draining when scaling in. High availability relies on redundancy, fault isolation, and automated failover.
- **Likely Follow-Up:** *Why is scaling down harder than scaling up?* Answer: Scaling down risks dropping in-flight requests, killing long-lived WebSockets, or causing cache cold-starts if not drained gracefully.
- **Common Trap:** Using "scalability" and "high availability" interchangeably—adding more nodes for capacity doesn't automatically guarantee availability if they share a single point of failure.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A service processes 5,000 RPS. Each request takes 40 ms on average, and each worker thread can handle 1 request concurrently. How many active worker threads are needed? If a downstream dependency degrades and average latency jumps to 200 ms, how many concurrent requests will be in flight?
   - **Solution:**
     - Normal: $L = 5{,}000 \times 0.04\text{ s} = 200$ active worker threads.
     - Degraded: $L = 5{,}000 \times 0.20\text{ s} = 1{,}000$ concurrent requests (5x surge in concurrency).

2. **Problem:** A search aggregator fans out to 30 shard servers in parallel. Each shard has a p99 latency of 250 ms and p50 of 20 ms. What percentage of search queries will wait $\ge 250\text{ ms}$?
   - **Solution:**
     - $P(\text{at least one shard} \ge 250\text{ ms}) = 1 - (0.99)^{30} \approx 1 - 0.7397 = 26.03\%$.

---

## 14. Further Reading
- [Designing Data-Intensive Applications — Chapter 1 (Reliable, Scalable, and Maintainable Applications)](https://dataintensive.net/)
- [The Tail at Scale — Jeffrey Dean & Luiz André Barroso (Communications of the ACM)](https://research.google/pubs/the-tail-at-scale/)
- [System Design Primer — Performance vs Scalability](https://github.com/donnemartin/system-design-primer)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Load Balancing](./01-load-balancing.md)
