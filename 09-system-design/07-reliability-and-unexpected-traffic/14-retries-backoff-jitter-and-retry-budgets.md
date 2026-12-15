# Retries, Backoff, Jitter & Retry Budgets (System Design Pattern)

> Recover from transient failures safely using exponential backoff with full jitter, idempotency keys, and strict retry budgets—preventing synchronized retry storms and multi-hop retry amplification.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability / Unexpected Traffic |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [Circuit Breakers, Bulkheads & Timeouts](./13-circuit-breakers-bulkheads-and-timeouts.md), [Idempotency Patterns](../../06-project-patterns/README.md) |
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

Retries are a double-edged sword:
- For **isolated transient faults** (a single dropped packet or pod restart), retrying once raises success rate from `99.9%` to `99.9999%`.
- For **overload or brownouts**, naive retries are **gasoline on a fire**:
  1. **Synchronized Retry Storms:** If `1,000` clients fail at `t = 0` and all retry at fixed `1 s`, `2 s`, `4 s` intervals *without jitter*, they slam the recovering server in synchronized waves.
  2. **Multi-Hop Retry Amplification:** If every tier in a `4`-hop call chain retries `3` times, `1` failing user request becomes $3^4 = 81$ leaf database calls!

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **Availability vs. Load Amplification** | Retrying increases single-request success probability, but multiplies aggregate load during brownouts. |
| **Fast Recovery vs. Collision** | Short backoff recovers faster for isolated blips; longer exponential backoff with jitter prevents herd collisions. |
| **Safety (Idempotency) vs. Simplicity** | Retrying non-idempotent mutations (`POST /charge`) without an `idempotency_key` causes duplicate charges or corrupt state. |

---

## 3. The Pattern & Diagram

```mermaid
flowchart LR
    C["Client (Idempotency-Key)"] -->|"1. Attempt"| GW["API Gateway"]
    GW -->|"2. Check Retry Budget (<=10%)"| SA["Service A"]
    SA -->|"3. Transient 503"| GW
    GW -->|"4. Wait random(0, min(cap, base*2^n))"| GW
    GW -.->|"5. Budget Exhausted? Fail Fast"| C
```
*Legend: Retries are gated by a per-client/per-cluster retry budget (e.g., max 10% extra traffic) and spaced with exponential backoff + full jitter.*

---

## 4. Step-by-Step Flow

1. **Verify Idempotency First:** Only retry safe reads (`GET`) or mutations carrying a client-generated `Idempotency-Key` stored server-side.
2. **Classify Errors:**
   - **Retryable:** Network timeouts, `502`/`503`/`504` (unless `X-Overload-Shed` says stop), `429` (only after honoring `Retry-After`).
   - **Non-retryable:** `400`, `401`, `403`, `404`, `422` (fail immediately).
3. **Apply Exponential Backoff + Full Jitter (AWS Architecture Blog):**
   - Formula: `sleep = random(0, min(cap, base * 2^attempt))`
   - Randomizing over `[0, backoff]` spreads retries uniformly across time instead of clustering at powers of 2.
4. **Enforce a Retry Budget (and Retry Only at One Layer):**
   - Cap retries to **10–20% of normal request volume** (e.g., token bucket / sliding ratio of retries to successes). Once the budget is empty, **fail fast**—because if `50%` of requests are failing, retrying won't help and will only prolong the outage.
   - **Retry at the edge/client, not at every intermediate hop** (or propagate `retry_count` / remaining deadline).

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### Retry Storm: No Jitter vs. Exponential Backoff + Full Jitter (Simulation, Illustrative)

From `E:\Learning\SD-scratch\sim_results.json` (`retry_storm`: `1,000` clients, `3` retries each = `4,000` total attempts, `"simulation, illustrative"`):

| Strategy | Total Attempts | Peak RPS (1s Window) | Behaviour |
| :--- | :--- | :--- | :--- |
| **No Jitter (Fixed / Synchronized)** | `4,000` | **`4,000 RPS`** | All `1,000` clients collide in the same `1 s` window (`4x` spike). |
| **Exp Backoff + Full Jitter (`1s, 2s, 4s`)** | `4,000` | **`~2,750 RPS`** (and spreads further across `2s`–`4s` windows) | Peak collision drops immediately; subsequent retries spread across wider intervals. |

### Multi-Hop Retry Amplification Math (Simulation, Illustrative)

From `E:\Learning\SD-scratch\part2_reliability_sim.py` (`sim_retry_amplification`, `"simulation, illustrative"`):
- **4-hop serial chain:** `Gateway -> Service A -> Service B -> Database`
- **Naive retries (`3` attempts = `1 + 2` retries per hop):**
  - Leaf DB calls per user request = $3^4 = \mathbf{81\text{x}}$ amplification! A `2x` spike that causes timeouts turns into **`162x` load** on the database.
- **With `10%` Per-Hop Retry Budget:**
  - Effective amplification per hop is capped at `1.1x` $\rightarrow$ $1.1^4 = \mathbf{1.4641\text{x}}$ max leaf load!

### Behaviour Under 10x & 100x Unexpected Traffic

- **10x Spike:** Without retry budgets, `10x` traffic hitting timeouts becomes `30x–810x` at the database. With a `10%` retry budget + circuit breaker, aggregate load is capped at `~11x` at the edge and `~1.5x` amplification, keeping the database alive.
- **100x Spike:** When `99%` of requests are being shed (`429`/`503`) at the edge, **disable retries completely** (`Retry-After` > spike window, or client SDK honors `X-Do-Not-Retry: true`). Retrying during a `100x` surge only converts a `100x` spike into a `300x` spike.

---

## 6. Where It Breaks

1. **Retrying Inside Every Microservice Layer:** Even with jitter, `3` retries at 4 layers creates $3^4 = 81\times$ work—and inner retries often finish *after* the outer layer already timed out.
2. **No Jitter (or "Equal Jitter" Under Heavy Contention):** Deterministic exponential backoff (`1s, 2s, 4s`) without randomness just shifts the thundering herd by 1, 2, and 4 seconds—it does not flatten it.
3. **Retrying Without Idempotency:** Retrying a `POST /orders` timeout creates duplicate orders when the first attempt actually succeeded on the server right before the response packet dropped.
4. **Infinite / Long Retry Loops on Mobile SDKs:** Offline-capable mobile apps that queue failed requests forever can unleash a massive "queued retry storm" when connectivity or the backend returns.

---

## 7. Variants & Combining with Other Patterns

- **Decorrelated Jitter:** `sleep = min(cap, random(base, prev_sleep * 3))` — useful when you want retries tightly coupled to recent backoff state.
- **Hedged Requests (Speculative Retries):** For tail-latency-sensitive *idempotent reads* only, send a second request to another replica if the first hasn't responded by `p95` latency—**strictly gated by a `<= 5–10%` retry budget** so it doesn't cause a storm under overload.
- **Google SRE Client-Side Adaptive Throttling:** Clients track `requests` vs. `accepts` over a 2-minute window and probabilistically drop requests locally before sending them when acceptance rate drops.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — AWS Architecture Blog "Exponential Backoff And Jitter" (Marc Brooker, 2015):** Demonstrated via simulation that **Full Jitter** (`random(0, min(cap, base * 2^attempt))`) achieves the lowest total server work and fastest completion under high contention compared to no jitter or equal jitter (https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/).
- **DOCUMENTED — Google SRE Book, Ch. 21 & 22 ("Handling Overload" & "Addressing Cascading Failures"):** Google documents **retry budgets** (e.g., per-request retry limits + cluster-wide 10% retry ratio) and **adaptive client throttling** to prevent multi-layer retry amplification (https://sre.google/sre-book/handling-overload/).
- **DOCUMENTED — Linkerd & Envoy Retry Budgets:** Both Linkerd and Envoy support configuring retry budgets (e.g., max `20%` of active requests may be retries plus a minimum `retries_per_second` allowance) so retries cannot cause cascading overload (https://www.envoyproxy.io/).

---

## 9. Interview Questions

<details>
<summary>1. Why is exponential backoff WITHOUT jitter still dangerous during an outage?</summary>

If `10,000` clients all time out around `t = 0` and use deterministic exponential backoff (`1s, 2s, 4s, 8s`), they all wake up at the **exact same millisecond** `1s`, `2s`, `4s` later—creating synchronized hammer waves ("thundering herds") that repeatedly knock the recovering server back down.
</details>

<details>
<summary>2. Explain retry amplification in a 4-tier microservice architecture and how to stop it.</summary>

If Gateway -> Service A -> Service B -> DB each retry `3` times on timeout, one failing request triggers up to $3^4 = 81$ DB calls. Stop it by: (1) **retrying at only one layer** (typically the edge/client) or passing a `retry_attempt` header; (2) enforcing **deadline propagation**; and (3) capping retries with a **10% retry budget**.
</details>

<details>
<summary>3. What is a retry budget, and why is it better than a fixed `max_retries = 3`?</summary>

A fixed `max_retries = 3` per request still allows **300% total traffic (`3x`)** when 100% of requests fail—which is fatal during an overload outage. A **retry budget** caps retries as a percentage of total traffic (e.g., `10%`), so during a widespread brownout, total load only rises by `1.1x` instead of `3x`.
</details>

<details>
<summary>4. When are "hedged requests" useful, and when do they cause an outage?</summary>

Hedged requests (sending a duplicate idempotent read after `p95` delay) cut `p99` tail latency dramatically when *one* replica is slow (e.g., GC pause). However, if the *entire* cluster is overloaded, hedging doubles traffic (`2x`) right at peak—so hedging **must** share the `<= 5–10%` retry budget and disable itself when error/latency rates rise globally.
</details>

<details>
<summary>5. How do you make a `POST /payments` endpoint safe to retry?</summary>

Require the client to generate a UUIDv4/UUIDv7 **`Idempotency-Key`** once per user action and send it in the header. On the server, atomically check/insert `(user_id, idempotency_key)` in a transactional DB table (or Redis + DB unique constraint): if it already succeeded, return the stored `200/201` response without charging the card again.
</details>

---

## 10. Further Reading

- [AWS Architecture Blog — Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Cascading Failures and How They Start](./15-cascading-failures-and-how-they-start.md)

---

**Navigation:** [Prev: Circuit Breakers, Bulkheads & Timeouts](./13-circuit-breakers-bulkheads-and-timeouts.md) | [Module Index](./README.md) | [Next: Cascading Failures and How They Start](./15-cascading-failures-and-how-they-start.md)
