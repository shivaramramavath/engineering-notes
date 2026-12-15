# Cascading Failures and How They Start (System Design Pattern)

> Understand how positive feedback loops—retry storms, GC death spirals, cache-stampede cascades, and cascading failovers—turn minor localized blips into total multi-region outages, and how to break the loop.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability / Unexpected Traffic |
| **Level** | Advanced |
| **Prerequisites** | [Circuit Breakers & Timeouts](./13-circuit-breakers-bulkheads-and-timeouts.md), [Retries & Retry Budgets](./14-retries-backoff-jitter-and-retry-budgets.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow](#4-step-by-step-flow)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem

Most catastrophic outages do **not** start with a massive 100x external attack. As documented in **Google SRE Book Chapter 22 ("Addressing Cascading Failures")**, they start with a modest trigger (e.g., 10% of servers crashing, a cache flush, or a 2x traffic bump) that triggers a **positive feedback loop**:
- **Overload -> Latency -> Retries -> More Overload** (retry cascade)
- **Overload -> Long Queues -> Heap Exhaustion -> Stop-the-World GC -> Fewer Healthy Nodes -> More Overload** (GC death spiral)
- **Region A Overloaded -> Failover to Region B -> Region B Overloaded -> Failover to Region C** (cascading failover / "domino effect")

Because positive feedback loops are **self-sustaining**, the outage continues **even after the original trigger disappears** ("metastable failure").

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **Auto-Recovery vs. Domino Effect** | Automatic failover and retries save single-node blips, but amplify cluster-wide overload into multi-region collapse. |
| **Health Checks vs. Overload** | Tight health-check timeouts detect dead nodes fast, but under load they kill *slow-but-working* nodes—shrinking capacity further! |
| **Cold Caches vs. Warm Traffic** | Restarting crashed nodes or failing over to a cold region drops cache hit rates from `99%` to `0%`, multiplying DB load `100x`. |

---

## 3. The Pattern & Diagram

```mermaid
flowchart TD
    T["Trigger: 1 AZ Down / Hot Key / 2x Spike"] --> O["Surviving Nodes >100% Load"]
    O --> Q["Queues & Heap Grow -> GC Pauses / Timeouts"]
    Q --> H["Health Checks Fail -> Nodes Killed / Failover"]
    Q --> R["Clients Retry Without Budget"]
    H -->|"Capacity Shrinks Further"| O
    R -->|"Load Multiplies Further"| O
```
*Legend: The three classic positive feedback loops in a cascading failure—GC/queueing death spirals, aggressive health-check/failover loops, and unbudgeted retry storms.*

---

## 4. Step-by-Step Flow

How a cascading failure unfolds—and where each defense breaks the loop:
1. **Trigger:** One of 3 Availability Zones goes dark (removing `33%` of capacity), or a hot cache key expires.
2. **Loop 1 — Health-Check / OOM Death Spiral:**
   - Remaining nodes hit `110%` load; queues grow, heap fills, GC pauses spike to `5 s`.
   - Load balancer health checks (`timeout = 2 s`) mark those overloaded nodes **unhealthy** and pull them out of rotation—pushing remaining nodes to `150%` until every node is dead!
   - **Break the loop:** Separate lightweight `/healthz` checks (or avoid killing *all* nodes when `> 50%` fail—LB **panic mode**), and enforce **bounded queues + load shedding**.
3. **Loop 2 — Retry & Timeout Cascade:**
   - Slow responses cross client timeouts; clients retry `3x` without jitter/budgets, turning `110%` load into `330%`.
   - **Break the loop:** **10% retry budgets**, exponential backoff + full jitter, and **circuit breakers**.
4. **Loop 3 — Cascading Failover:**
   - Operators or DNS fail over `100%` of Region A's traffic into Region B, which only has `30%` headroom—melting Region B, then Region C.
   - **Break the loop:** **N+2 regional headroom**, **load shedding at Region B's ingress** before accepting failover traffic, and **gradual traffic shifting**.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### Domino Math: Why `80%` Utilization Fails on 1-AZ Loss (Illustrative)

Suppose `3` AZs each handle `3,333 RPS` (`10,000 RPS` total), and each AZ has a max capacity of `4,000 RPS` (`83%` normal utilization, only `20%` headroom):
- **Trigger:** AZ-1 fails.
- **Instant load on AZ-2 and AZ-3:** `5,000 RPS` each (`125%` of `4,000 RPS` safe capacity).
- **Without Load Shedding:**
  - Queues grow by `1,000 RPS` per AZ. Within `10 s`, latency crosses `2 s` timeout.
  - Clients retry `3x` $\rightarrow$ `15,000 RPS` per AZ (`375%` capacity).
  - Even if AZ-1 comes back online at `t = 60 s`, the `375%` retry backlog keeps AZ-1, AZ-2, and AZ-3 pinned at `100%` CPU (**metastable failure**).
- **With Load Shedding + Retry Budget (`10%`):**
  - AZ-2 and AZ-3 shed `1,000 RPS` (`20%`) immediately at `t = 0`, serving `4,000 RPS` (`100%` goodput) at `< 20 ms` latency.
  - Retry budget caps extra load at `+10%`. When AZ-1 recovers at `t = 60 s`, load drops cleanly back to `3,333 RPS` per AZ.

### Behaviour Under 10x & 100x Unexpected Spikes

- **10x & 100x Spikes:** A `10x` or `100x` spike is a **guaranteed cascading-failure trigger** unless positive feedback loops are broken at every layer:
  1. **Edge/CDN absorption** blocks `90–99%` of read spikes before origin.
  2. **Load shedding (`429`/`503` + `Retry-After`)** caps origin goodput at `100%` capacity.
  3. **Circuit breakers + bulkheads** stop slow dependencies from freezing healthy tiers.
  4. **Load balancer panic mode** stops health checks from removing the last surviving replicas.

---

## 6. Where It Breaks

1. **Overly Aggressive Liveness Probes in Kubernetes:** If `livenessProbe` hits `/health` which queries the database, a `5 s` DB hiccup causes Kubernetes to **restart every API pod simultaneously** (`CrashLoopBackOff`), turning a 5-second DB blip into a 15-minute cold-start outage.
2. **Metastable Recovery Trap:** Once a system enters a retry/GC death spiral, simply fixing the original bug (e.g., unlocking a DB row) doesn't restore service—you must **shed/drain traffic** (drop load to `~50%` for a few minutes) to exit the metastable state.
3. **Cache Cold-Start Cascade:** Restarting Redis/Memcached clusters under `10x` traffic sends `100%` cache misses straight to the DB, melting the DB before caches can repopulate.

---

## 7. Variants & Combining with Other Patterns

- **Load Balancer Panic Mode (Envoy):** When `> 50%` of upstream hosts fail health checks, Envoy disables health-check ejection and routes to *all* hosts so it doesn't concentrate `100%` of traffic onto `1` unlucky surviving pod.
- **Liveness vs. Readiness Separation:** `readinessProbe` removes a pod from LB rotation; `livenessProbe` should **only** check if the process itself is deadlocked (never check external DBs/caches in `livenessProbe`!).
- **Shuffle Sharding:** Isolates blast radius so a single poisoned request or noisy tenant only affects `2` of `100` workers instead of all `100`.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Google SRE Book, Ch. 22 "Addressing Cascading Failures" (2016):** Documents the exact anatomy of cascading failures—queueing/GC death spirals, retry amplification, resource exhaustion, and cascading failovers—and prescribes load shedding, deadlines, graceful degradation, and capacity planning as core defenses (https://sre.google/sre-book/addressing-cascading-failures/).
- **DOCUMENTED — Envoy Proxy Panic Threshold (Default `50%`):** Envoy explicitly implements a `healthy_panic_threshold` so that if too many backends fail health checks during an overload event, Envoy stops shrinking the pool and avoids crushing the remaining nodes (https://www.envoyproxy.io/).
- **INFERRED — Major Cloud / SaaS Outage Postmortems:** Repeated industry postmortems show a common pattern: a minor regional network blip triggers aggressive client retries + Kubernetes `livenessProbe` restarts + cold cache misses, keeping the control plane down for hours after the network blip ended until operators manually shed ingress traffic ("brownout" recovery).

---

## 9. Interview Questions

<details>
<summary>1. What is a "metastable failure," and why doesn't fixing the root cause immediately restore the system?</summary>

A metastable failure is a self-sustaining degraded state driven by positive feedback loops (retries, GC pauses, cold caches, connection churn). Even after the original trigger (e.g., a 30-second network blip) is fixed, the backlog of retries and slow GC keeps utilization above `100%`. You often have to **shed 50–80% of traffic** for a brief period to let queues drain and caches warm before resuming 100% load.
</details>

<details>
<summary>2. Why should a Kubernetes `livenessProbe` NEVER check database or Redis connectivity?</summary>

If the DB has a 10-second slowdown, checking the DB in `livenessProbe` causes Kubernetes to kill and restart **every** API pod simultaneously. When the DB recovers 10 seconds later, your entire API fleet is in cold-start / `CrashLoopBackOff`—turning a 10-second blip into a major outage. Use `readinessProbe` (carefully) for dependency readiness, and keep `livenessProbe` strictly local to the process.
</details>

<details>
<summary>3. Explain Load Balancer "Panic Mode" and why it prevents cascading failures.</summary>

Normally, a load balancer ejects unhealthy backends. Under cluster-wide overload, `60%` of backends may fail health checks simply because they are slow. Without panic mode, the LB sends `100%` of traffic to the remaining `40%`, killing them instantly. With panic mode (`healthy_panic_threshold = 50%`), the LB stops ejecting hosts and spreads load across *all* hosts while load shedding sheds the excess.
</details>

<details>
<summary>4. You have 3 regions (`US-East`, `US-West`, `EU`). `US-East` goes down, and DNS fails over `100%` of `US-East` traffic to `US-West`. What happens next if `US-West` wasn't sized for `N+1` regions?</summary>

**Cascading regional failover:** `US-West` saturates and crashes; automated failover then pushes `US-East + US-West` into `EU`, crashing `EU`—turning a 1-region outage into a **global outage**. Prevention: size `N+1`/`N+2` regional headroom, or shed excess failover traffic at `US-West`'s edge before it enters the region.
</details>

<details>
<summary>5. How do you recover a system stuck in a cascading failure right now (incident response)?</summary>

1. **Stop the bleeding / Shed load at the edge:** Drop `50–80%` of traffic (or enable static/degraded mode) so backend load falls well below `100%`.
2. **Stop retry storms:** Temporarily disable retries or push `Retry-After` headers.
3. **Disable non-critical features & clear/TTL stale queues.**
4. **Ramp traffic back gradually** (`10% -> 25% -> 50% -> 100%`) once caches are warm and queues are empty.
</details>

---

## 10. Further Reading

- [Google SRE Book — Addressing Cascading Failures (Ch. 22)](https://sre.google/sre-book/addressing-cascading-failures/)
- [Envoy Proxy — Panic Threshold](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/panic_threshold)
- [Protecting Databases Under Load](./16-protecting-databases-under-load.md)

---

**Navigation:** [Prev: Retries, Backoff, Jitter & Retry Budgets](./14-retries-backoff-jitter-and-retry-budgets.md) | [Module Index](./README.md) | [Next: Protecting Databases Under Load](./16-protecting-databases-under-load.md)
