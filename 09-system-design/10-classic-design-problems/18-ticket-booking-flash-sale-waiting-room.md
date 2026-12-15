# Ticket Booking (Flash Sale & Virtual Waiting Room) (Classic System Design Problem)

> Extreme-concurrency reservation system handling 5M users competing for 100K stadium seats at `T=00:00:00`, using an edge virtual waiting room, signed admission tokens, and atomic seat-map locking.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [Caching](../03-caching/README.md), [Scalability & Patterns](../06-scalability-and-patterns/README.md), [Unexpected Traffic](../07-reliability-and-unexpected-traffic/README.md) |
| **Time to Read** | 30–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Storage Choices](#4-data-model--storage-choices)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & Abuse Prevention](#12-security--abuse-prevention)
13. [Observability & SLOs](#13-observability--slos)
14. [Cost & Efficiency](#14-cost--efficiency)
15. [Trade-Offs & Alternatives](#15-trade-offs--alternatives)
16. [Curveball Follow-Up Questions](#16-curveball-follow-up-questions)
17. [Strong vs Weak Interview Answer](#17-strong-vs-weak-interview-answer)
18. [Further Reading](#18-further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
1. **Virtual Waiting Room:** Absorb millions of users before/at on-sale time (`T=0`), assign fair queue positions (or randomized lottery at `T=0`), and drip-feed users into the booking engine.
2. **Interactive Seat Map:** Display real-time seat availability (`AVAILABLE`, `HELD`, `SOLD`) for a `100,000`-seat venue.
3. **Seat Hold & Checkout:** Hold 1–6 seats for `5–8 minutes` while the user pays; release seats immediately on timeout or cancellation.
4. **Bot & Scalper Defense:** Prevent automated scripts from jumping the queue or hoarding all front-row seats.

### Non-Functional Requirements
- **Correctness:** Zero double-sold seats (strict single-owner lock per `seat_id`).
- **Spike Absorption:** Survive `500,000+ RPS` at the edge without collapsing the origin database.
- **Latency:** Queue status poll `< 50 ms`; seat lock `< 150 ms` p99.
- **Scale:** 100K seats, 5M concurrent users at on-sale.

### Clarifying Questions to Ask
- Is the queue strict FIFO from when users opened the page, or a randomized lottery among everyone in the pre-queue at `T=0`? *(Pre-queue lottery at `T=0`, then FIFO for latecomers—reduces advantage of bots connecting 6 hours early.)*
- Do users pick exact seats (e.g., Sec 102, Row C, Seat 4) or "best available" in a price tier? *(Both—exact seat map for reserved seating, counter for GA.)*

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (Illustrative):**
- `100,000` seats in stadium; `5,000,000` concurrent users at `T=00:00:00`.
- Users refresh/click within a `10 s` window -> `500,000 RPS` edge spike.
- Waiting room admits `5,000 sessions/sec` into the seat-selection tier (`20%` conversion -> `1,000 seats/sec` sold).
- Seat record = `64 B`.

| Metric | Formula | Result |
| :--- | :--- | :--- |
| **Edge Spike RPS (T=0)** | `5,000,000 / 10 s` | `500,000 RPS` |
| **Waiting Room Admission** | Tuned to origin capacity | `5,000 sessions/sec` |
| **Estimated Sellout Time** | `100,000 / (5,000 * 0.20)` | `100 seconds` |
| **Seat Map State Memory** | `100,000 * 64 B` | `6.40 MB` (fits in 1 Redis shard!) |

**Illustrative Queue Drain (`classic_problems_16_22_sim.py`, simulation, illustrative):**
- At `5,000` admissions/sec from `5,000,000` queued users:
  - `t=60s`: `300,000` admitted, `4,700,000` remaining.
  - `t=120s`: `600,000` admitted, `4,400,000` remaining (venue likely already sold out!).
  - `t=300s`: `1,500,000` admitted, `3,500,000` remaining.

---

## 3. API Design

```http
POST /v1/events/{event_id}/queue/join
-> 200 OK { "queue_token": "qt_abc123", "position": 48210, "poll_after_ms": 5000 }

GET /v1/events/{event_id}/queue/status?token=qt_abc123
-> 200 OK { "status": "WAITING", "ahead": 12400, "poll_after_ms": 3000 }
# Once admitted:
-> 200 OK { "status": "ADMITTED", "admission_jwt": "eyJ...", "expires_in_s": 480 }

POST /v1/events/{event_id}/seats/hold
Authorization: Bearer <admission_jwt>
Idempotency-Key: <uuid>
{ "seat_ids": ["S102-C-4", "S102-C-5"] }
-> 201 Created { "hold_id": "h_991", "expires_at": "2026-12-15T16:08:00Z" }
```

---

## 4. Data Model & Storage Choices

| Data | Store | Key / Schema | Purpose |
| :--- | :--- | :--- | :--- |
| **Waiting Room Queue** | Edge Workers + Redis Sorted Set / Counter | `queue:{event_id}` (`seq_id` -> `queue_token`) | Tracks queue positions; admission pointer advances monotonically (`admitted_up_to`). |
| **Seat State (Hot)** | Redis Cluster (Partitioned by `section_id`) | `seat:{event_id}:{seat_id}` -> `status:holder:exp` | Sub-ms atomic `SET NX PX` or Lua script for multi-seat holds; `6.4 MB` total. |
| **Tickets & Orders (Truth)** | PostgreSQL (partitioned by `event_id`) | `tickets(event_id, seat_id PK, order_id, status)` | Durable source of truth; `UNIQUE(event_id, seat_id)` guarantees zero double-sales even if Redis fails. |
| **Static Seat Map SVG/JSON** | CDN | `/static/venues/{venue_id}/map.json` | Immutable geometry served 100% from CDN edge. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Users["5M Users"] --> Edge["CDN & Edge Waiting Room"]
    Edge -->|495K RPS: Queue Page/Poll| Edge
    Edge -->|5K/s Admitted w/ JWT| GW["Origin API Gateway"]
    GW --> SeatSvc["Seat & Hold Service"]
    SeatSvc --> Redis[("Redis Seat Locks")]
    SeatSvc --> DB[("Postgres Tickets DB")]
    SeatSvc --> Pay["Payment Service"]
    Redis -->|Avail Snapshot| EdgeCache["CDN Seat Status (1s TTL)"]
    Users -->|Admitted: View Map| EdgeCache
```
*Legend: The Edge Waiting Room absorbs 500K RPS and only forwards requests carrying a valid `admission_jwt` to the Origin API Gateway.*

1. **Waiting Room Flow:** At `T=0`, Edge assigns each user a shuffled `queue_seq` (signed cookie/token). Users poll `/queue/status` with jittered backoff (`poll_after_ms`). An Admission Controller advances `admitted_up_to += 5000` every second based on origin CPU/DB health. When `queue_seq <= admitted_up_to`, Edge mints an `admission_jwt` (HMAC/EdDSA signed, 8-min TTL).
2. **Seat Hold & Checkout Flow:** Gateway verifies `admission_jwt` signature at the edge (zero DB call!). User fetches seat availability from 1-second CDN-cached JSON, selects seats, and calls `/seats/hold`. Seat Service executes an atomic Redis Lua script (`ALL-OR-NOTHING` lock on all requested `seat_ids` with `TTL=300s`), writes `HELD` to Postgres, and routes to Payment.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Edge-Verified Admission Tokens (Zero-Origin-Load Gatekeeping)
If 5M users bypass the waiting room or forge requests, origin collapses.
- **Stateless Cryptographic Gate:** The `admission_jwt` contains `{sub: user_id, event_id, exp, jti}` signed with Ed25519. The API Gateway / CDN Edge drops any `/seats/*` or `/checkout/*` request without a valid, unexpired `admission_jwt` *before* it reaches origin servers.

### 6.2 Atomic Multi-Seat Hold (All-or-Nothing)
A user buying 4 adjacent seats must either get all 4 or none (never 2 of 4).
- **Redis Lua Script (Single-Shard per Event/Section):** Keep all seats of an event in one Redis hash-tag `{event_id}` (only `6.4 MB`!). A Lua script checks all `N` seats in `KEYS`: if all are `AVAILABLE`, it sets all `N` to `HELD:{hold_id}` with `EX 300`; otherwise returns the conflicting `seat_id`s.
- **Postgres Belt-and-Suspenders:** On `/confirm`, execute `UPDATE tickets SET status='SOLD', order_id=$1 WHERE event_id=$2 AND seat_id = ANY($3) AND status='HELD' AND hold_id=$4`. Even if Redis lost state, Postgres `UNIQUE` constraints prevent double-booking.

### 6.3 Real-Time Seat Map Without Crushing Redis
5,000 admitted users refreshing the 100K-seat map every 2 seconds = `2,500` full-map reads/sec (`2,500 * 1 MB = 2.5 GB/s`).
- **Bitset / Delta Snapshots + CDN:** Encode the 100K-seat availability as a `100,000-bit` (`12.5 KB`) bitmask (`1` = available, `0` = unavailable). A background aggregator builds this `12.5 KB` snapshot every `1 second` and pushes it to CDN/Edge (`Cache-Control: max-age=1`). Static geometry (`map.json`) is cached forever on CDN.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Edge RPS | Admitted / sec | Architecture Evolution |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | `500K RPS` | `5K/s` | Edge Waiting Room + 1 Redis Cluster + 1 Postgres primary. |
| **10x (50M users)** | `5M RPS` | `20K/s` | Multi-CDN Edge Workers (Cloudflare/Fastly) running waiting room state in distributed KV/Durable Objects; partition Redis by `{event_id}:{section_id}` if a single venue exceeds 1M seats. |
| **100x (Multiple Concurrent Megastars)** | `50M RPS` | `100K/s` | Dedicated isolated cells per mega-event (`event_id`-pinned Redis + Postgres shard) so a Taylor Swift sale never impacts an NBA game on the same platform. |
| **Multi-Region** | Geo-local Edge | Home-region Origin | **Edge Global, Inventory Local:** All 5M global fans hit their nearest Edge PoP for the waiting room; only the `5K/s` admitted sessions route to the event's home region (e.g., `us-east-1`) for linearizable seat locking. |

---

## 8. Bottlenecks & Hot Spots
1. **Single-Event Hot Key in Redis:** All 5,000/s admitted users hammer `{event_id}` in Redis. **Mitigation:** `6.4 MB` fits in RAM; Redis handles `~100K` ops/sec on one core—well above `5K/s`. If needed, shard by `{event_id}:{section_id}` (since users rarely select seats across 2 different sections in one order).
2. **Thundering Herd at `T=00:00:00`:** Users hitting F5 simultaneously. **Mitigation:** Serve the pre-queue page from CDN static HTML; use WebSocket/SSE or server-dictated `poll_after_ms` with `±25%` random jitter.
3. **Sold-Out Tail Spin:** 99% of seats are `HELD` in carts, leaving 4.9M users in queue. **Mitigation:** Pause admissions when `available_seats == 0` and broadcast "Tickets currently in carts—waiting for expired holds" instead of admitting users into an empty map.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **100x Unannounced Drop / Bot Swarm:**
  - **Dynamic Admission Throttling (PID Controller):** The Admission Controller monitors origin p99 latency and DB connection pool utilization every `5 s`. If p99 > `200 ms`, it automatically halves the admission rate (`5,000/s -> 2,500/s`) or pauses admissions (`0/s`) until origin recovers.
  - **Graceful Degradation:** Disable interactive seat-map SVG rendering under extreme load and switch to "Best Available in Price Tier" (pure atomic counter decrement, 10x faster than seat selection).
- **Payment Provider Timeout:**
  - If Stripe/Adyen slows down, extend active `hold_id` TTLs from `5 min` to `10 min` automatically so legitimate buyers aren't timed out while waiting on 3DS/payment.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Redis Seat-Lock Node Crash** | Active holds for 1 event | Sentinel / Cluster health fail | Promote replica (`< 5 s`); reconcile against Postgres `tickets` table (`HELD` rows) before resuming admissions. |
| **Admission Controller Down** | Queue stops advancing | `admissions_per_sec == 0` alert | Stateless controller restarts; reads `admitted_up_to` from Redis/KV and resumes. |
| **CDN Edge Outage** | Traffic leaks or drops | Multi-CDN health check | DNS failover to secondary CDN; Origin API Gateway enforces emergency rate-limit (`5K RPS`) and drops unauthenticated traffic. |
| **User Closes Tab with Held Seats** | Seats stuck for 5 min | `expires_at` TTL | Redis key expires automatically at `300 s`; Postgres reaper clears `HELD` row so seats return to `available` bitmask. |

---

## 11. Consistency & Correctness Choices
- **Seat Ownership:** Strict linearizability per `seat_id` (Redis Lua + Postgres `UNIQUE` constraint).
- **Queue Position:** Monotonic fairness within a pre-queue lottery; approximate (`±few seconds`) across edge PoPs is acceptable.
- **Seat Map Display:** Eventual consistency (`1 s` CDN snapshot). If a user clicks a seat that was just grabbed `500 ms` ago, `/seats/hold` cleanly returns `409 Conflict` and highlights the next available seat.

---

## 12. Security & Abuse Prevention
- **Scalper Bots:**
  - Require verified phone/account + Turnstile/CAPTCHA *before* entering the `T=0` lottery.
  - Enforce `max_tickets_per_account = 6` and `max_tickets_per_credit_card = 6` (billing-hash check).
  - Rate-limit `/seats/hold` retries per `admission_jwt` (`max 5 attempts`) to stop bots from brute-force grabbing released seats.
- **Queue-Jumping:** `admission_jwt` is bound to `user_id` + TLS fingerprint/IP subnet, preventing token resale on black markets.

---

## 13. Observability & SLOs
- **SLOs:** Waiting room availability `99.99%`, Admitted checkout completion `< 5 s` p95, Double-sold seats `0` (hard invariant).
- **Key Metrics:** `edge_requests_per_sec`, `queue_depth`, `admission_rate_per_sec`, `seat_hold_conflict_rate`, `origin_p99_latency_ms`.

---

## 14. Cost & Efficiency
- **Edge Offloading:** Serving `495K RPS` of queue polls at CDN Edge Workers costs a tiny fraction of running origin EC2/Kubernetes pods for 5M idle connections.
- **Bitmask Compression:** `12.5 KB` gzipped to `~2 KB` for 100K-seat status saves terabytes of CDN egress during a 10-minute flash sale.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why We Chose It |
| :--- | :--- | :--- |
| **Edge Virtual Waiting Room** | Autoscale Origin to 500K RPS | Origin DB cannot scale to 500K concurrent writers for 100K seats; shaping traffic at the edge keeps origin small, cheap, and stable. |
| **Pre-Queue Lottery at `T=0`** | Strict FIFO from `T-2 hours` | Eliminates the advantage of bots opening connections hours in advance. |
| **Redis Lua + Postgres Truth** | Postgres `SELECT FOR UPDATE` only | Redis absorbs 409 conflicts in `< 1 ms` without burning Postgres connections on losing contenders. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What if two users click the exact same seat within 1 millisecond of each other?</summary>
Both requests carry valid `admission_jwt`s and hit Redis. Redis is single-threaded for Lua execution: User A's Lua script runs first, marks the seat `HELD`, and returns `201 Created`. User B's script runs microseconds later, sees `HELD`, and returns `409 Conflict`.
</details>

<details>
<summary>2. How do you prevent a user from hoarding seats forever by refreshing their hold?</summary>
Tie the `admission_jwt` expiration (`8 min`) to the session, forbid extending `hold_id` TTL on the same `seat_id`s, and enforce a cooldown after a hold expires before that user can re-hold seats.
</details>

<details>
<summary>3. How do you handle "General Admission" (standing room, 20,000 tickets, no seat numbers)?</summary>
Instead of 20,000 individual keys, shard the GA counter into `N` buckets (e.g., `64` buckets of `~312` tickets each) in Redis/Postgres. Each buyer picks a random bucket to decrement, increasing write concurrency by 64x.
</details>

<details>
<summary>4. What if a user's payment succeeds at `t=301s`, 1 second after their 5-minute hold expired?</summary>
Check `hold_expires_at > NOW()` inside the `/confirm` Postgres transaction *before* capturing the payment (use Auth-then-Capture!). If the hold expired, void the payment authorization immediately rather than capturing funds for a seat already sold to someone else.
</details>

<details>
<summary>5. How do you synchronize `admitted_up_to` across 300 global CDN edge PoPs?</summary>
The central Admission Controller publishes `admitted_up_to` every `1 s` to Edge KV / CDN purgeable endpoint (`max-age=1`). A `1–2 s` propagation lag across PoPs is harmless and smooths out admission bursts naturally.
</details>

---

## 17. Strong vs Weak Interview Answer
- **Weak:** "Put a load balancer in front of MySQL, use `SELECT FOR UPDATE` on the `seats` table, and autoscale Kubernetes." (DB melts under 500K RPS; autoscaling takes minutes while the flash sale is over in 100 seconds.)
- **Strong:** Places a **Virtual Waiting Room at the CDN Edge** to shed 99% of spike traffic, uses **cryptographic `admission_jwt`s** to gate origin, serves seat maps via **1-second bitmask snapshots**, and enforces **all-or-nothing Redis Lua holds backed by Postgres `UNIQUE` constraints**.

---

## 18. Further Reading
- [Cloudflare Waiting Room Architecture](https://blog.cloudflare.com/)
- [Ticketmaster Tech Blog: High-Concurrency Ticketing](https://tech.ticketmaster.com/)

---

**Navigation:** [Prev: Hotel & Flight Booking Inventory](./17-hotel-and-flight-booking-inventory.md) | [Module Index](./README.md) | [Next: E-Commerce Cart, Checkout & Inventory](./19-ecommerce-cart-checkout-and-inventory.md)
