# Fallacies of Distributed Computing

> Eight false assumptions engineers make when moving from single-machine code to networked systems—explaining why partial failures, tail-latency amplification, and retry storms dominate at scale.

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory |
| **Level** | Beginner |
| **Prerequisites** | [00 — Foundations](../00-foundations/README.md), [01 — Networking & Edge](../01-networking-and-edge/README.md) |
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

Formulated by Peter Deutsch and colleagues at Sun Microsystems in the 1990s, the **Eight Fallacies of Distributed Computing** are assumptions that hold (roughly) inside a single process or local memory bus, but fail catastrophically across a network:

1. **The network is reliable.** Packets drop, switches reboot, and TCP connections hang half-open.
2. **Latency is zero.** A local L1 cache hit takes `~0.5–0.7 ns`; a cross-AZ round-trip takes `~2 ms` (~3 million times slower), and transatlantic RTT is `~150 ms`.
3. **Bandwidth is infinite.** Serialization, TLS, and fan-out replication saturate NICs fast during spikes.
4. **The network is secure.** Every hop is an untrusted boundary requiring mTLS, authz, and input validation.
5. **Topology doesn't change.** Autoscaling, failover, DNS updates, and BGP shifts alter routes continuously.
6. **There is one administrator.** Multi-cloud, third-party APIs, and independent microservices have uncoordinated deploys and rate limits.
7. **Transport cost is zero.** Serialization (JSON/Protobuf), syscalls, and cross-AZ/egress cloud billing add real CPU and dollar cost.
8. **The network is homogeneous.** Heterogeneous hardware, OS kernels, TLS versions, and MTU sizes create subtle incompatibilities.

Unlike single-machine crashes (where the whole process dies together), distributed systems suffer **partial failure**: some nodes are healthy, some are dead, and some are merely slow—and the caller cannot tell the difference between a dead node and a slow network.

---

## 2. Intuition & Mental Model

Think of a single-node function call like handing a note to someone sitting at your desk: either they take it or the whole office has lost power. A distributed RPC is like mailing a letter across town:

- You don't know if the letter was lost in transit, delivered and lost on the return trip, or sitting in a slow sorting facility.
- If you mail a second letter because you didn't hear back in 5 minutes ("retry"), the recipient might process **both** letters.
- If your errand requires 20 different people to mail replies back before you can finish, your errand's speed is dictated by the **slowest** person in the group (tail-latency amplification).

---

## 3. How It Works Inside

When a client request fans out across multiple microservice hops, timeouts and naive retries compound into **cascading retry storms**:

```mermaid
flowchart LR
    C["Client (1x)"] -->|Timeout + 3 Retries| GW["API Gateway (4x)"]
    GW -->|Timeout + 3 Retries| S1["Order Service (16x)"]
    S1 -->|Timeout + 3 Retries| S2["Inventory DB (64x)"]
    S2 -.->|Overloaded / Dropping| S1
```

*Legend: Solid arrows show forward RPCs with naive `3x` retries per hop; dashed arrow shows saturated downstream shedding/failing requests, turning `1x` user traffic into `64x` DB load.*

---

## 4. Worked Math / Estimation / Simulation

Calculations verified in `E:\Learning\SD-scratch\distributed_theory_part1_sim.py`:

1. **Availability Dilution Across Fan-Out:**
   If each microservice has $99.9\%$ availability ($p_{\text{fail}} = 0.001$) and a request requires $N$ independent services:
   $$A_{\text{e2e}} = (1 - 0.001)^N$$
   - $N = 5$: $A_{\text{e2e}} = 99.50\%$ (failure rate $0.50\%$)
   - $N = 20$: $A_{\text{e2e}} = 98.02\%$ (failure rate $1.98\%$)
   - $N = 50$: $A_{\text{e2e}} = 95.12\%$ (failure rate $4.88\%$)

2. **Tail-Latency Amplification:**
   If each service's $p_{99}$ latency is independent, the probability that **at least one** of $N$ parallel calls hits $> p_{99}$ is $1 - 0.99^N$:
   - $N = 5$: $4.90\%$ of requests exceed $p_{99}$
   - $N = 20$: $18.21\%$ of requests exceed $p_{99}$
   - $N = 50$: $39.50\%$ of requests exceed $p_{99}$

3. **Retry Storm Amplification:**
   With $H = 3$ synchronous hops and $R = 3$ retries per hop on timeout:
   $$\text{Max Amplification} = (1 + R)^H = 4^3 = 64\times$$
   A $10\times$ user spike that pushes latency past timeouts becomes a $640\times$ load spike at the leaf database.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Normal):** Cross-AZ RTT (`~2 ms`) and `0.1%` transient errors are invisible; naive retries succeed silently and hide underlying contention.
- **10x (Spike):** Downstream queue depths grow; $p_{99}$ crosses client timeout thresholds. Retries fire while original requests are still running in-flight, multiplying CPU and connection pool usage.
- **100x (Flash Crowd):** Connection pools exhaust, thread-pools block on socket I/O, and cascading retry amplification (`64x`) collapses healthy replicas. Only **retry budgets**, **circuit breakers**, **hedged requests** (bounded), and **load shedding** prevent total outage.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Retry Storm** | Leaf DB CPU at 100% long after user spike subsides | Multi-hop synchronous retries multiplying load $(1+R)^H$ | Retry only at edge or with **retry budgets** (e.g., max 10% extra traffic); exponential backoff + jitter |
| **Tail-Latency Collapse** | Median latency is 10 ms, $p_{99}$ is 5 s | Fan-out to $N$ shards/services where 1 slow node blocks all | **Hedged requests** (send backup after $p_{95}$ delay) + strict per-hop **deadline propagation** |
| **Partial Failure / Zombie Call** | Client sees timeout, but server still mutates state | Network drops ACK; server completes work after client gives up | **Idempotency keys** + deadline checks before committing |
| **Topology / DNS Stale Cache** | Traffic keeps hitting terminated pod IPs | JVM/client caches DNS TTL forever | Respect short DNS TTLs; use service mesh / L7 load balancers with active health checks |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Synchronous RPC Fan-Out** | Simple request/response mental model; immediate result | Amplifies tail latency and failure rates; tight coupling | Low fan-out ($N \le 5$), strict interactive reads |
| **Async Queues / Event-Driven** | Absorbs 10x–100x spikes; decouples availability | Eventual consistency; harder debugging and tracing | Writes, workflows, non-blocking side effects |
| **Co-located / Modular Monolith** | In-process calls (`ns` latency); zero network partial failure | Single deployment unit; shared blast radius | Early stage or tightly coupled high-throughput hot paths |

---

## 8. When to Use (and When NOT to Use)

Use distributed network boundaries **only when** scaling, fault isolation, or organizational ownership justifies the cost:
- **Do distribute** when data exceeds one node, multi-AZ fault tolerance is required, or independent scaling (e.g., GPU inference vs web API) is needed.
- **Do NOT distribute** merely for "clean architecture" inside a low-QPS domain—every added network hop taxes availability, tail latency, and operational complexity.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why can't a client distinguish a crashed server from a slow network?</summary>

- **Concise Answer:** Because both look identical to the caller: no response arrives before the timeout expires (the fundamental asynchronous-network indistinguishability result).
- **Go Deeper:** In an asynchronous network without bounded message delivery time, waiting longer never gives 100% certainty. Protocols either wait (blocking availability) or declare timeout and risk duplicate execution or split-brain.
- **Common Trap:** Assuming TCP keepalives or `ICMP` pings solve this—packets can be delayed in buffers or dropped asymmetrically while the process is still alive.
</details>

<details>
<summary>2. [Intermediate] Your service calls 20 downstream services in parallel, each with a 10 ms p50 and 100 ms p99. Why is your p99 much worse than 100 ms?</summary>

- **Concise Answer:** Because the parent waits for the `max` of all 20 calls. With independent $p_{99}$s, $1 - 0.99^{20} = 18.21\%$ of requests hit at least one $> 100\text{ ms}$ tail!
- **Go Deeper:** Even if each service has a small $1\%$ tail, fan-out turns $p_{99}$ into roughly $p_{82}$ for the caller. Mitigate with **hedged requests** (tail-at-scale) and **response caching / degraded fallbacks**.
- **Common Trap:** Adding latencies or averaging them instead of taking the `max` order statistic.
</details>

<details>
<summary>3. [Intermediate] How do retries turn a small brownout into a full outage?</summary>

- **Concise Answer:** Retries multiply traffic at the exact moment a downstream service is slowest, and multi-hop retries compound exponentially ($(1+R)^H$).
- **Go Deeper:** If a server takes 2 s to fail and clients time out at 1 s with 3 retries, the server receives 4x load while still holding resources for the timed-out requests. Use **retry budgets** (e.g., Envoy/Google SRE style: cap retries to 10% of active requests) and **deadline propagation**.
- **Common Trap:** Setting identical fixed retry delays across all clients, creating synchronized thundering herds.
</details>

<details>
<summary>4. [Advanced] What is deadline propagation, and why does it prevent wasted work during spikes?</summary>

- **Concise Answer:** Each incoming request carries an absolute deadline (e.g., `now + 200 ms`); every downstream hop receives the remaining budget (`deadline - now`) and aborts immediately if `remaining <= 0`.
- **Go Deeper:** Without deadline propagation, Service C may spend 500 ms running a heavy DB query for a request whose edge client already disconnected at 200 ms.
- **Common Trap:** Propagating *relative* timeouts (`timeout=200ms`) instead of *remaining* time, which lets a 5-hop chain spend $5 \times 200\text{ ms} = 1\text{ s}$.
</details>

<details>
<summary>5. [Advanced] Under a 100x traffic spike, when should you shed load instead of retrying or queuing?</summary>

- **Concise Answer:** Shed immediately at the edge/ingress when queue wait time + processing time would exceed the client's deadline, or when CPU/concurrency limits saturate.
- **Go Deeper:** Queuing past the deadline creates "goodput collapse"—the system spends 100% of CPU processing already-expired requests and delivers 0% useful responses. Prioritized load shedding (dropping low-priority/retry traffic first) preserves core availability.
- **Common Trap:** Using unbounded in-memory queues in front of worker pools, causing OOMs and multi-second latency spikes.
</details>

---

## 10. Further Reading
- [Google SRE Book — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
- [The Tail at Scale (Dean & Barroso, CACM 2013)](https://research.google/pubs/the-tail-at-scale/)

---

**Navigation:** [Module Index](./README.md) | [Next: Time, Clocks, and Ordering](./01-time-clocks-and-ordering.md)
