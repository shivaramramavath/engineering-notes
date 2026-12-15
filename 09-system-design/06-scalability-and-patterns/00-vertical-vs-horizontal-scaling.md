# Vertical vs. Horizontal Scaling

> Choosing between bigger machines (scale-up) and more machines (scale-out), and why coordination overhead—not hardware—sets your true ceiling at 10x–100x load.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations / Scalability |
| **Level** | Beginner |
| **Prerequisites** | [00-foundations](../00-foundations/README.md) |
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
- **Vertical Scaling (Scale-Up):** Adding more CPU cores, RAM, faster NVMe disks, or higher NIC bandwidth to a **single node** (e.g., migrating a PostgreSQL primary from 8 vCPU / 32 GB RAM to 64 vCPU / 256 GB RAM).
- **Horizontal Scaling (Scale-Out):** Adding **more nodes** behind a load balancer or partition router (e.g., scaling an API tier from 4 pods to 40 pods, or sharding a database across 16 nodes).
- **Why Both Exist:** Vertical scaling preserves single-machine simplicity (local memory, ACID transactions, zero network serialization) until you hit hardware or cost walls. Horizontal scaling removes the single-machine ceiling and provides fault isolation, at the price of distributed coordination, network hops, and partial failures.

## 2. Intuition & Mental Model
- **Analogy:** Moving cargo with **one giant freight train** (vertical) vs. **a fleet of 50 delivery vans** (horizontal). One train needs no convoy coordination and has zero inter-vehicle communication, but if the locomotive breaks, all cargo stops—and eventually no bridge can hold a heavier train. A fleet of vans survives individual breakdowns and scales to 100x volume, but requires dispatchers, routing, and traffic coordination.
- **Core Invariants:**
  1. Vertical scaling is bounded by **physical hardware limits** and **superlinear cost** at the top end.
  2. Horizontal scaling is bounded by **Amdahl's Law** (serial bottlenecks) and **Gunther's Universal Scalability Law (USL)** (cross-node coherency/synchronization).

## 3. How It Works Inside

```mermaid
flowchart LR
    C[Client Traffic] --> LB[Load Balancer]
    subgraph Vertical ["Vertical Scale-Up (1 Node)"]
        V1["64 vCPU / 256 GB RAM<br/>Local IPC + Single ACID DB"]
    end
    subgraph Horizontal ["Horizontal Scale-Out (N Nodes)"]
        H1["Node 1 (4 vCPU)"]
        H2["Node 2 (4 vCPU)"]
        HN["Node N (4 vCPU)"]
        S[(Shared / Sharded State)]
        H1 --> S
        H2 --> S
        HN --> S
    end
    LB --> V1
    LB --> H1
    LB --> H2
    LB --> HN
```
*Legend: Vertical scaling keeps state and compute co-located on one machine; horizontal scaling distributes compute across $N$ nodes that must coordinate over a network for shared or sharded state.*

- **Amdahl's Law:** If a fraction $s$ of work is strictly serial (e.g., acquiring a global lock, writing to a single-leader WAL), maximum speedup with $N$ nodes is:
  $$S(N) = \frac{1}{s + \frac{1 - s}{N}}$$
- **Universal Scalability Law (USL):** Neil Gunther adds a **coherency penalty** $\beta$ (cross-node cache invalidation, Raft/Paxos consensus, distributed locks) alongside contention $\alpha$:
  $$C(N) = \frac{N}{1 + \alpha(N - 1) + \beta N(N - 1)}$$
  Unlike Amdahl's Law (which plateaus), USL **peaks at $N^* = \sqrt{\frac{1 - \alpha}{\beta}}$ and then degrades**—adding more nodes actually *reduces* throughput ("retrograde scaling").

## 4. Worked Math / Estimation / Simulation
Using `E:\Learning\SD-scratch\scalability_part1_math.py`, compare Amdahl's Law ($s = 5\%$) against USL ($\alpha = 0.02$ contention, $\beta = 0.0005$ coherency):

| Nodes ($N$) | Amdahl Speedup ($s=5\%$) | USL Speedup ($\alpha=0.02, \beta=0.0005$) | Interpretation |
| :---: | :---: | :---: | :--- |
| `1` | `1.00x` | `1.00x` | Baseline single node |
| `4` | `3.48x` | `3.75x` | Near-linear scaling |
| `16` | `9.14x` | `11.27x` | Healthy scale-out |
| `44` ($N^*$) | — | **`15.68x`** | **USL Peak ($N^* = 44.3$)** |
| `64` | `15.42x` | `14.97x` | Past peak; coherency slows cluster |
| `128` | `17.41x` | `10.97x` | Retrograde scaling (2x nodes, -27% throughput) |
| `256` | `18.62x` | `6.61x` | Severe coordination thrashing |

**Key Takeaway:** If you have a shared lock or synchronous cross-node cache invalidation ($\beta > 0$), throwing 100x more nodes at the problem *destroys* throughput unless you eliminate shared state.

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Baseline, e.g., 1,000 RPS):** A single medium/large node (or 2 nodes for HA) handles all traffic cleanly. Vertical scaling is fastest to ship and cheapest to operate.
- **10x (10,000 RPS):** Stateless web/API tiers scale horizontally behind an L7 load balancer. Databases often **scale vertically first** (bigger primary + read replicas) because sharding adds major application complexity.
- **100x (100,000 RPS):**
  - Vertical scaling hits hard ceilings (largest cloud instances, single-NIC PPS limits, reboot/failover blast radius).
  - Horizontal scaling is mandatory—and **shared-nothing** or **sharded** architectures are required so $\beta \to 0$ (no global locks, no cross-node chatty state).

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Vertical-only 10x flash crowd** | CPU 100%, p99 explodes, OOM kill | Single-node ceiling; resize requires instance restart (minutes of downtime) | Keep stateless tiers horizontal; pre-size DB headroom or add read replicas |
| **Retrograde horizontal scaling** | Adding pods *drops* RPS and spikes latency | High $\beta$ (distributed lock contention, DB connection storm, mesh chatty sync) | Eliminate shared locks; use connection pooling (PgBouncer/Vitess); shard state |
| **Single-node blast radius** | 100% outage on hardware fault | Vertically scaled monolith has no peer to take over immediately | Run at least $N+1$ / $N+2$ nodes across Availability Zones |
| **Connection storm on scale-out** | App tier scales 10x -> DB crashes | 100 app pods $\times$ 50 pool connections = 5,000 DB connections | Bound per-pod pools; place connection pooler in front of DB |

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Vertical Scaling** | Zero code changes; local ACID; low latency (no network hop) | Hard hardware ceiling; expensive top-tier instances; downtime on resize | Early-stage systems; primary OLTP DBs up to tens of thousands of QPS |
| **Horizontal Scaling** | Virtually unbounded ceiling; fault tolerance; elastic cost | Distributed complexity; network serialization; partial failures | Stateless services; high-throughput reads/writes; multi-AZ HA |
| **Hybrid (Scale-Up Data + Scale-Out App)** | Balances operational simplicity with elastic compute | DB primary eventually becomes the bottleneck | Most production web apps before sharding is truly needed |

## 8. When to Use (and When NOT to Use)
- **Scale Vertically when:** You are bottlenecked on a stateful primary database that fits on a larger instance, your team is small, and $N+1$ failover (standby replica) satisfies your availability SLO.
- **Scale Horizontally when:** You need >99.95% availability (zero-downtime rolling deploys/failover), traffic varies 5x–100x over the day, or a single machine cannot hold the working set or bandwidth.
- **Do NOT scale horizontally** by simply multiplying stateless pods if they all hammer one unsharded, unpooled database—you will only move the bottleneck and trigger a connection storm.

## 9. Interview Questions

<details>
<summary>1. [Basic] Why can't we just keep scaling a database vertically forever?</summary>

- **Concise Answer:** You hit physical hardware ceilings (max cores/RAM/NIC bandwidth), superlinear pricing at the top end, long failover/reboot times, and a single-point-of-failure blast radius.
- **Go Deeper:** Even on a 192-vCPU machine, NUMA (Non-Uniform Memory Access) latency and kernel lock contention degrade per-core efficiency.
- **Common Trap:** Saying "vertical scaling is always bad." In practice, scaling a PostgreSQL primary vertically from 8 to 64 vCPUs is often the highest-ROI move before taking on sharding complexity.
</details>

<details>
<summary>2. [Intermediate] What is the difference between Amdahl's Law and the Universal Scalability Law (USL)?</summary>

- **Concise Answer:** Amdahl's Law models serial contention ($\alpha$) and predicts throughput plateaus asymptotically. USL adds cross-node coherency overhead ($\beta$), predicting that throughput peaks at $N^*$ and *drops* if you add more nodes.
- **Go Deeper:** Coherency ($\beta$) comes from distributed locks, synchronous replication quorums, cache-line bouncing, or all-to-all cluster gossip.
- **Common Trap:** Assuming adding 2x nodes always gives >= 1x throughput. Past $N^*$, adding nodes actively slows the system down.
</details>

<details>
<summary>3. [Intermediate] Our API tier scaled horizontally from 10 to 100 pods during a 10x spike, and the database immediately crashed. Why?</summary>

- **Concise Answer:** Connection and query amplification: 100 pods opened 10x more DB connections and retried timed-out queries, exhausting DB memory and CPU.
- **Go Deeper:** Each PostgreSQL backend process consumes ~5–10 MB RAM plus context-switching overhead. 5,000 active connections can thrash CPU even on a huge instance.
- **Common Trap:** Blaming the database hardware instead of missing connection pooling (e.g., PgBouncer), retry budgets, and load shedding.
</details>

<details>
<summary>4. [Advanced] Under a sudden 100x traffic spike, which scales faster: vertical or horizontal?</summary>

- **Concise Answer:** Neither reacts instantly on its own, but horizontal scaling with pre-warmed pools/edge caching absorbs 100x spikes without downtime, whereas vertical resizing typically requires a node restart or failover.
- **Go Deeper:** Horizontal autoscaling still has a cold-start lag (metrics scrape + pod boot), so 100x spikes require edge/CDN absorption, load shedding, and warm capacity.
- **Common Trap:** Claiming Kubernetes HPA handles a 100x instant spike with zero dropped requests.
</details>

<details>
<summary>5. [Advanced] How do you design a horizontally scaled system so $\beta \approx 0$ in USL?</summary>

- **Concise Answer:** Use a shared-nothing architecture: partition data by tenant/user/key so each node processes its shard independently without cross-node locks or synchronous broadcast.
- **Go Deeper:** Minimize cross-shard transactions, use asynchronous replication or event logs for derived views, and keep metadata/routing tables cached locally with eventual refresh.
- **Common Trap:** Putting a synchronous distributed lock (e.g., ZooKeeper/etcd lock on every request) in the hot path of a "horizontally scaled" service.
</details>

## 10. Further Reading
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Vitess Documentation — Horizontal MySQL Scaling](https://vitess.io/docs/)
- [Neil Gunther — Guerrilla Capacity Planning (Universal Scalability Law)](http://www.perfdynamics.com/Manifesto/USLscalability.html)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 Stateless vs. Stateful Services](./01-stateless-vs-stateful-services.md)
