# Virtual Waiting Rooms & Queueing Users (System Design Pattern)

> When 1,000,000 fans hit "Buy" at T=0 for 10,000 tickets, returning `503` errors drives frantic refreshing; a Virtual Waiting Room parks users in a lightweight edge queue and drips them into checkout at a DB-safe rate.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability & Unexpected Traffic |
| **Level** | Intermediate |
| **Prerequisites** | [Rate Limiting, Quotas & Fairness](./06-rate-limiting-quotas-and-fairness.md), [Load Shedding & Admission Control](./04-load-shedding-and-admission-control.md) |
| **Time to Read** | 20–25 minutes |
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
During **scheduled flash sales, concert ticket drops, sneaker releases, or government benefit portals**, demand at `T=0` exceeds backend transactional capacity by **`100x` to `1,000x`**. Unlike a blog post, checkout/inventory reservations are **uncacheable, strongly consistent writes** contending on hot database rows.

If you simply use load shedding (`503` / `429`), angry humans mash `F5` (Refresh) every 2 seconds—multiplying your ingress load by `5x` while giving a terrible, unfair user experience. A **Virtual Waiting Room (VWR)** replaces raw errors with a **transparent, edge-hosted waiting room** that issues signed queue tokens and admits users into the core origin at a strictly controlled rate.

---

## 2. Forces & Constraints
- **Edge Isolation:** The waiting room page and polling endpoint *must* be hosted at the **CDN/Edge** (e.g., Cloudflare Workers, Akamai EdgeWorkers, Fastly Compute, or a completely isolated static/Redis tier)—never on the same origin cluster it is protecting.
- **Fairness vs. Bot Prevention:** A naive FIFO queue rewards bots that connect at `T = -0.001s`; many drops use a **pre-queue randomized lottery** at `T=0` followed by FIFO for latecomers, plus CAPTCHA/Turnstile/account verification.
- **Token Security:** If queue tokens are predictable (`ticket=1001`), bots will forge `ticket=1` and bypass the line. Tokens must be **HMAC/JWT-signed** at the edge and verified cheaply at the origin gateway.

---

## 3. The Pattern & Diagram
Intercept traffic at the **Edge Proxy / CDN Worker**. Users without a valid **Admission Token** are routed to the static **Waiting Room**; a lightweight **Queue Coordinator** advances the active watermark at `R` users/sec.

```mermaid
flowchart LR
    U["100x Buyers at T=0"] --> Edge["Edge Worker / Gateway"]
    Edge -->|"Has Valid Signed Admission Token"| Origin["Core Checkout & Inventory DB (Steady R/s)"]
    Edge -->|"No Admission Token"| VWR["Edge Waiting Room (Static HTML + Poll/SSE)"]
    VWR -->|"Assign Position / Lottery"| Q["Redis / Edge KV Queue"]
    Q -->|"Advance Watermark @ R/s"| Edge
```

**Legend:** Only users holding an edge-signed Admission Token can reach the origin checkout; everyone else waits on a static CDN-cached waiting room page polling a lightweight position endpoint.

---

## 4. Step-by-Step Flow
1. **Trigger & Activation:** Either pre-scheduled (`T - 15 min` before a ticket drop) or auto-triggered when origin active sessions exceed `max_active_users`.
2. **Pre-Queue & T=0 Lottery (Optional Fairness Step):**
   - Users arriving between `T - 15m` and `T = 0` enter a **pre-queue lobby**.
   - At `T = 0`, all lobby users are assigned a **random queue number** (eliminating millisecond-latency bot advantages). Users arriving *after* `T = 0` are appended FIFO.
3. **Issue Signed Queue Token:**
   - Edge issues a cookie/JWT containing `{queue_id, position, issued_at, hmac_sig}`.
4. **Lightweight Polling / SSE:**
   - The static CDN-served waiting room page polls `/queue-status` every `10–15 seconds` (with jitter!) or holds a lightweight SSE/WebSocket connection at the edge, showing `"4,210 ahead of you — est. wait 4 min"`.
5. **Admission & Session Lease:**
   - As active checkout users finish (or their `10-minute` checkout lease expires), the coordinator increments `admitted_watermark` by `R` users/sec.
   - When `user.position <= admitted_watermark`, `/queue-status` upgrades their cookie to an **Admission Token** (valid for e.g. `15 minutes` to complete checkout) and redirects them to `/checkout`.
6. **Origin Verification:**
   - The origin API gateway verifies the HMAC signature and expiration of the Admission Token in `< 0.1 ms` before forwarding to checkout.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
Suppose an inventory DB can safely process **`500` checkouts/sec** (`30,000/min`), and at `T=0`, **`500,000` users** arrive (`1,000x` a `500/s` steady capacity, or `100x` a `5,000/s` normal peak):
- **Without Virtual Waiting Room:**
  - `500,000` users hit `/checkout` simultaneously -> DB connection pool saturates in `< 1s`, `100%` fail, users spam `F5` (`~250,000 req/s` sustained).
- **With Virtual Waiting Room (`R = 500` admissions/sec, `15s` jittered status poll):**
  - **Origin DB load:** Strictly capped at **`500` checkouts/sec** (`100%` healthy, `< 50 ms` latency).
  - **Edge Waiting Room poll load:** `500,000 users / 15s = ~33,333 req/s` of tiny `200-byte` JSON status checks (`~6.7 MB/s`), easily served by Edge Workers / CDN KV without touching the origin!
  - **Drain time:** `500,000 / 500 = 1,000 seconds` (`~16.7 minutes`) for all half-million users to be admitted smoothly (or faster once inventory sells out and the waiting room displays `"Sold Out"`).

### Behaviour Under 10x and 100x Load
- **10x Load (`5,000` buyers/s):** Queue drains in seconds–minutes; edge absorbs `90%` of polling traffic.
- **100x Load (`500,000` buyers at `T=0`):** Origin checkout tier experiences **0x** spike—it only ever sees the admitted `500/s` trickle. The bottleneck shifts entirely to the **Edge Worker + Queue Watermark**, which scales horizontally across global PoPs.

---

## 6. Where It Breaks
- **Origin Bypass (Direct-to-Origin IP / Unprotected Endpoints):** If attackers discover the origin's direct IP or hit `/api/v1/cart` directly without going through the CDN/Edge Worker, they bypass the waiting room completely. Lock origin security groups/mTLS to **only** accept traffic from the CDN/Edge.
- **Refresh Stampede on `/queue-status`:** If `500,000` browsers all poll `/queue-status` at exact `10.0s` intervals synchronized to `T=0`, you get `500,000 req/s` spikes every `10s`. Always add **random client-side polling jitter** (`10s + random(0..5s)`).
- **Abandoned Leases / Zombie Slots:** If admission is based on "active checkout slots" and users close their browser tab without logging out, slots leak. Always enforce a **hard TTL** (e.g., `10–15 min`) on Admission Tokens.

---

## 7. Variants & Combining with Other Patterns
- **FIFO Queue vs. Randomized Lottery:** Use **Lottery** for high-value limited drops (concerts, sneakers) to neutralize bot speed; use **FIFO** for general site-wide overload (tax filing deadlines, airline disruption rebooking).
- **Combine with:** [Rate Limiting, Quotas & Fairness](./06-rate-limiting-quotas-and-fairness.md) (per-account purchase limits) and [Backpressure End-to-End](./08-backpressure-end-to-end.md) (dynamically slowing `R` if origin DB latency rises).

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Cloudflare Waiting Room / Queue-it):** Edge-native waiting rooms (such as Cloudflare Waiting Room) run on global Anycast edge workers, issuing signed cookies and advancing queue watermarks without sending unqueued traffic to customer origins (`https://developers.cloudflare.com/waiting-room/`).
- **INFERRED:** Major ticketing platforms (Ticketmaster, AXS) and sneaker-drop platforms use pre-queue lobbies + randomized T=0 queue assignment + signed session tokens so inventory row locks in the core database only see a steady, bounded stream of buyers.

---

## 9. Interview Questions
<details>
<summary>1. Why must the Virtual Waiting Room run at the CDN/Edge rather than as a microservice inside your main Kubernetes cluster?</summary>

If the waiting room runs on the same cluster/VPC/ingress as your core origin, `500,000` waiting users polling every `10s` will still saturate your load balancers, NAT gateways, and cluster ingress before reaching checkout. Hosting it at the CDN edge keeps `99%+` of traffic completely outside your origin network.
</details>

<details>
<summary>2. How do you prevent bots from forging an Admission Token or skipping the line?</summary>

Sign the token with **HMAC-SHA256** (or Ed25519 JWT) using a secret shared only between the Edge Worker and Origin Gateway, bind it to a session/device fingerprint, give it a short TTL (`10–15 min`), and lock down the origin firewall/mTLS so users cannot bypass the CDN to hit the origin IP directly.
</details>

<details>
<summary>3. Why do many ticket drops use a "pre-queue lobby + randomized lottery at T=0" instead of pure FIFO?</summary>

In pure FIFO, automated bots with co-located servers and `1 ms` RTT always claim the first `10,000` positions at `T=0.001s` before real humans on mobile networks even finish their TLS handshake. A pre-queue lobby (`T-15m` to `T=0`) followed by a randomized shuffle gives every human an equal chance.
</details>

<details>
<summary>4. How should the queue admission rate `R` be controlled if the checkout database slows down mid-sale?</summary>

Connect the waiting room coordinator to **origin health feedback (backpressure)**: if checkout `p99` latency rises above SLO or error rate increases, automatically throttle `R` down (e.g., `500/s -> 250/s`) until the database recovers.
</details>

<details>
<summary>5. What happens when the 10,000 tickets sell out while 400,000 people are still in the waiting room?</summary>

The inventory service pushes an `"event_sold_out"` state flag to the edge KV store; on the next `/queue-status` poll, all `400,000` waiting browsers immediately display `"Sold Out"` and stop polling—preventing pointless queue drain.
</details>

---

## 10. Further Reading
- [Cloudflare Waiting Room Architecture](https://developers.cloudflare.com/waiting-room/)
- [Prev: Rate Limiting, Quotas & Fairness](./06-rate-limiting-quotas-and-fairness.md) | [Next: Backpressure End-to-End](./08-backpressure-end-to-end.md)

---

**Navigation:** [Prev: 06 Rate Limiting, Quotas & Fairness](./06-rate-limiting-quotas-and-fairness.md) | [Module Index](./README.md) | [Next: 08 Backpressure End-to-End](./08-backpressure-end-to-end.md)
