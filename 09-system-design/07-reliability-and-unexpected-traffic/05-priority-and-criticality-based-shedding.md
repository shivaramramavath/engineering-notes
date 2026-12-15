# Priority & Criticality-Based Shedding (System Design Pattern)

> During a 10x–100x spike, treating a background telemetry ping the same as a "Play" or "Checkout" request is fatal; classify every request by business criticality and shed low-value traffic first.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability & Unexpected Traffic |
| **Level** | Advanced |
| **Prerequisites** | [Load Shedding & Admission Control](./04-load-shedding-and-admission-control.md), [SLO, SLI, SLA & Error Budgets](../00-foundations/07-slo-sli-sla-and-error-budgets.md) |
| **Time to Read** | 25–30 minutes |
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
Uniform load shedding drops requests randomly: if the system is at `200%` load, it drops `50%` of *everything*—including `50%` of checkouts, logins, and video playback starts, while still spending half its CPU on background analytics, prefetching, and recommendation refreshes!

In real production systems, **requests have wildly unequal business value**:
- **Critical:** Payment capture, playback start, auth login, emergency alerts.
- **Degraded Experience:** Personalized recommendations, viewing history sync, subtitle/language metadata.
- **Non-Critical / Background:** Telemetry logs, client-side prefetching, batch analytics, A/B experiment beacons.

Without **priority-based shedding**, high-volume background or retry traffic starves revenue-generating user actions during spikes and post-outage recovery waves.

---

## 2. Forces & Constraints
- **Client Trust vs. Server Classification:** Never trust an untrusted external client to self-assign `priority=CRITICAL` (every scraper would set `CRITICAL`). Priority must be derived at the **trusted edge gateway** from route, auth scope, and user-initiated vs. background flags.
- **Context Propagation:** Priority decided at the API gateway must be propagated downstream (e.g., `X-Priority-Tier` / gRPC metadata) so internal microservices and databases shed consistently.
- **Starvation vs. Capacity Guarantees:** Under `10x` load, `NON_CRITICAL` traffic can drop to `0%`, but `CRITICAL` traffic must retain its reserved concurrency partition so a spike in background jobs cannot starve it.

---

## 3. The Pattern & Diagram
Assign every incoming request a **criticality tier** (or numeric score `1–100`) at the gateway, propagate it across service hops, and enforce **progressive threshold shedding** + **partitioned concurrency** inside services.

```mermaid
flowchart LR
    Req["Incoming Traffic"] --> GW["Edge Gateway (Classify 1..100)"]
    GW -->|"CRITICAL (1-25)"| P1["User-Initiated Partition (Guaranteed)"]
    GW -->|"DEGRADED (26-60)"| P2["Degraded Partition (Shed at >85% Load)"]
    GW -->|"NON_CRITICAL (61-100)"| P3["Background / Prefetch (Shed First at >70% Load)"]
    P1 --> Core["Core Backend / DB"]
    P2 -->|"Admitted"| Core
    P3 -->|"Excess Capacity Only"| Core
```

**Legend:** As system load crosses progressive thresholds (`70%`, `85%`, `95%`), the gateway and services drop higher numerical scores (`NON_CRITICAL`, then `DEGRADED`) first, preserving `100%` of `CRITICAL` capacity.

---

## 4. Step-by-Step Flow
1. **Define a Strict 3–4 Tier Taxonomy:**
   - `CRITICAL_PLUS` / `CRITICAL`: Core revenue/availability path (e.g., `Play`, `Checkout`, `Auth`).
   - `DEGRADED_EXPERIENCE`: Useful UX, but app remains functional without it (e.g., `Bookmarks`, `Recommendations`).
   - `NON_CRITICAL`: Telemetry, prefetching, background sync, batch jobs.
2. **Classify at the Trusted Edge:**
   - Map `(HTTP Method, Route, Client Type, Header/Token)` to a tier/score at the API gateway (e.g., Zuul/Envoy).
   - Sign or overwrite any client-supplied priority header at the perimeter so external callers cannot spoof `CRITICAL`.
3. **Propagate Priority Across Hops:**
   - Attach the tier to request context / trace baggage so downstream services know whether a DB read is serving a live user click (`CRITICAL`) or a background prefetch (`NON_CRITICAL`).
4. **Enforce Progressive Shedding & Partitioned Concurrency:**
   - Compute a dynamic **throttle level** `T` (`0..100`) from local CPU, queue wait, and downstream error rates.
   - Drop any request whose priority score `> (100 - T)`, **or** use partitioned concurrency limits where `CRITICAL` can borrow `100%` of capacity while `PREFETCH` can only use *idle* headroom.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
Consider a service with `1,000 req/s` total capacity and a normal traffic mix of:
- `20%` `CRITICAL` (`200 req/s`)
- `30%` `DEGRADED` (`300 req/s`)
- `50%` `NON_CRITICAL` (`500 req/s` — prefetch, telemetry, background sync)

### Behaviour Under 10x and 100x Load
- **10x Uniform Spike (`10,000 req/s`: `2,000` Critical, `3,000` Degraded, `5,000` Non-Critical):**
  - *Uniform random shedding:* Admits `10%` of each -> only **`200` Critical** survive out of `2,000` (`10%` availability!).
  - *Priority shedding:* Sheds `100%` of `NON_CRITICAL` (`5,000`) and `100%` of `DEGRADED` (`3,000`), dedicating all `1,000 req/s` capacity to `CRITICAL` -> **`1,000` Critical** survive (`5x` higher critical availability; and if the spike was `5x` instead of `10x`, `CRITICAL` stays at **`100%` availability**!).
- **100x Post-Outage Recovery Wave (`100,000 req/s`, heavily skewed toward client background sync/prefetch):**
  - Even if `95%` of the recovery wave is background sync/prefetch (`95,000 req/s`) and `5%` is real user clicks (`5,000 req/s`), priority shedding + partitioned concurrency drops the `95,000 req/s` prefetch storm at the gateway/service boundary while keeping user-initiated actions healthy.

---

## 6. Where It Breaks
- **Criticality Inflation ("Everything is P0"):** If every product team labels their endpoint `CRITICAL`, `90%` of traffic becomes `CRITICAL` and priority shedding stops working. Enforce a **budget cap** (e.g., `<= 25%` of steady-state RPS may be `CRITICAL`).
- **Missing Propagation Through Shared Queues/DBs:** If `CRITICAL` and `NON_CRITICAL` requests share the same single unprioritized Kafka topic or DB connection pool, a backlog of `NON_CRITICAL` messages still blocks `CRITICAL` ones (**head-of-line blocking**). Use separate topics/pools for `CRITICAL` vs. `NON_CRITICAL`.
- **Cascading Retries on Shedded `NON_CRITICAL` Calls:** If mobile SDKs aggressively retry shedded telemetry/prefetch calls, they turn a `1x` background load into a `10x` retry storm. Return `429`/`503` with a long `Retry-After` or tell clients to drop telemetry on `503`.

---

## 7. Variants & Combining with Other Patterns
- **Token/Quota-Based Criticality:** Paid/enterprise tenants get `CRITICAL` headroom guaranteed, while free-tier traffic is shed first.
- **Combine with:** [Graceful Degradation](./12-graceful-degradation.md) (when `DEGRADED` calls are shed, the UI renders a clean fallback instead of an error modal).

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Netflix TechBlog — *"Keeping Netflix Reliable Using Prioritized Load Shedding"*, 2020):** At the **Zuul** API gateway, Netflix assigns requests a priority score from `1` (highest) to `100` (lowest) across tiers including **`CRITICAL`** (e.g., core playback startup), **`DEGRADED_EXPERIENCE`** (e.g., stop/pause markers, subtitle selection, viewing history), and **`NON_CRITICAL`** (e.g., diagnostic logs, background prefetching). Under rising backend errors, concurrency, or CPU pressure, Zuul progressively drops higher numerical scores first (`https://netflixtechblog.com/`).
- **DOCUMENTED (Netflix TechBlog — *"Enhancing Netflix Reliability with Service-Level Prioritized Load Shedding"*, 2021):** Deeper in the stack, **PlayAPI** (which handles device manifest and license requests) uses Netflix's open-source `concurrency-limits` library with **partitioned concurrency**: a **User-Initiated Partition** (guaranteed up to `100%` capacity) and a **Pre-fetch / Background Partition** (excess capacity only). During post-outage recovery waves where devices flood background syncs, PlayAPI selectively sheds prefetch availability (e.g., down to `20%`) while keeping user-initiated playback availability **above `99.4%`** (`https://netflixtechblog.com/`).
- **INFERRED:** E-commerce platforms during Black Friday classify `GET /recommendations` and `POST /analytics` as `NON_CRITICAL`, shedding them at `80%` load so `POST /checkout` and `POST /payment` retain `100%` DB capacity.

---

## 9. Interview Questions
<details>
<summary>1. How do you prevent teams from marking every endpoint as CRITICAL ("priority inflation")?</summary>

Tie `CRITICAL` status to **error-budget accountability and capacity caps**: (1) require VP/architecture review to add a `CRITICAL` route, (2) enforce a rule that `CRITICAL` traffic cannot exceed `e.g. 25–30%` of normal peak RPS, and (3) require `CRITICAL` services to pay for `N+2` headroom.
</details>

<details>
<summary>2. Why did Netflix add service-level prioritized shedding in PlayAPI even though Zuul already did it at the edge?</summary>

An edge gateway only sees *aggregate* ingress pressure and coarse backend errors; it doesn't know which specific internal microservice CPU/storage partition is hot or whether a post-outage recovery wave is saturating a specific downstream datastore inside PlayAPI. Service-level partitioned concurrency protects the service's own local resources directly.
</details>

<details>
<summary>3. What happens if a CRITICAL request depends on a NON_CRITICAL downstream service?</summary>

That is a **dependency inversion** bug. A `CRITICAL` path must *never* synchronously block on a `NON_CRITICAL` service; either make the dependency asynchronous/optional with a tight timeout and fallback, or promote the dependency to `CRITICAL`.
</details>

<details>
<summary>4. How should an edge gateway handle a client that sends `X-Priority: CRITICAL` in its HTTP headers?</summary>

**Strip and overwrite** all internal priority headers at the untrusted ingress boundary. Compute the priority tier strictly from authenticated route metadata, API key tier, and server-side rules.
</details>

<details>
<summary>5. If you shed 100% of `NON_CRITICAL` telemetry during an outage, won't you fly blind?</summary>

Keep **health/metrics aggregation** (`Prometheus` scrape, `1%` sampled error logs, synthetic canaries) in a separate out-of-band or `CRITICAL` observability channel, while shedding high-volume client-side clickstream/analytics beacons.
</details>

---

## 10. Further Reading
- [Netflix TechBlog](https://netflixtechblog.com/) — *"Keeping Netflix Reliable Using Prioritized Load Shedding"* (2020) & *"Enhancing Netflix Reliability with Service-Level Prioritized Load Shedding"* (2021)
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Prev: Load Shedding & Admission Control](./04-load-shedding-and-admission-control.md) | [Next: Rate Limiting, Quotas & Fairness](./06-rate-limiting-quotas-and-fairness.md)

---

**Navigation:** [Prev: 04 Load Shedding & Admission Control](./04-load-shedding-and-admission-control.md) | [Module Index](./README.md) | [Next: 06 Rate Limiting, Quotas & Fairness](./06-rate-limiting-quotas-and-fairness.md)
