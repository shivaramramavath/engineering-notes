# Ticketmaster, BookMyShow & IRCTC: Virtual Waiting Rooms & Seat Inventory (Real-World Case Study)

> Designing a high-contention ticketing platform that absorbs millions of simultaneous on-sale users via edge virtual waiting rooms while guaranteeing zero double-booked seats.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Project Patterns](../../06-project-patterns/README.md), [Stripe & Payment Ledgers](./25-stripe-and-payment-ledgers.md) |
| **Time to Read** | 35–45 minutes |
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
18. [DOCUMENTED / INFERRED / OUR DESIGN](#18-documented--inferred--our-design)
19. [Sources & Further Reading](#19-sources--further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
- **Event & Seat Discovery:** Browse venues, interactive seat maps (sections, rows, seats), and real-time availability.
- **Virtual Waiting Room:** Absorb massive T=0 on-sale bursts (e.g., stadium concerts, IPL finals, IRCTC Tatkal 10:00 AM bookings) and admit users at a controlled rate with live queue position updates.
- **Seat Hold (Reservation):** Temporarily lock 1–6 selected seats for a fixed TTL (e.g., 8–10 minutes) while the user completes payment.
- **Checkout & Ticketing:** Idempotent payment integration, atomic confirmation of held seats to `BOOKED`, and QR/barcoded ticket issuance.

### Non-Functional Requirements
- **Strict Consistency on Seat Ownership:** Zero double-bookings. A seat can never be sold twice.
- **Extreme Burst Absorption:** Handle a 100x–1,000x traffic cliff at `T = 0` (e.g., 5M users arriving within 10 seconds for 80,000 seats) without cascading database failure.
- **Fairness & Anti-Bot:** Prevent queue-jumping, replay attacks, and automated scalping bots.
- **Low Latency (Post-Admission):** `< 150 ms` p99 for seat-map reads and `< 300 ms` p99 for seat-hold mutations.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** All figures below are **illustrative** for a Tier-1 mega-event (e.g., 80,000-seat stadium concert or Tatkal booking window).

| Metric | Assumption / Formula | Result |
| :--- | :--- | :--- |
| **T=0 Concurrent Users** | 5,000,000 users hit the event page at `T = 0` | `5.00M` users |
| **Available Inventory** | 1 mega-stadium event | `80,000` seats |
| **Contention Ratio** | `5,000,000 / 80,000` | `62.5 : 1` |
| **Safe Backend Admission Rate** | Tuned to DB & payment gateway capacity | `500` users/sec (`30K/min`) |
| **Full Queue Drain Time** | `5,000,000 / 500 / 60` | `166.7 min` (sold out much earlier) |
| **SSE / WebSocket Memory** | `5M conns * 16 KB` per connection (Go/epoll) | `76.3 GB` RAM across edge cluster |
| **Redis Queue ZSET Memory** | `5M entries * ~96 bytes` (user token + score) | `457.8 MB` |
| **Seat-Map Payload** | Static SVG/JSON geometry (~150 KB, CDN) + dynamic bitset (`80,000 bits = 10 KB`) | `10 KB` dynamic delta |

### Spike Simulation (Illustrative)
Running an admission-cap simulation (`E:\Learning\SD-scratch\sim_26_32.py`, simulation, illustrative) where each admitted user generates 5 backend requests:
- **1x load (`50K` edge RPS):** Backend capped at `2.50K RPS`.
- **10x load (`500K` edge RPS):** Backend capped at `2.50K RPS`.
- **100x load (`5.00M` edge RPS):** Backend capped at `2.50K RPS`; excess 99.95% stays in edge waiting room.

---

## 3. API Design

```http
# 1. Join Waiting Room (Edge Worker)
POST /v1/events/{event_id}/queue/join
Headers: X-Turnstile-Token: <bot_challenge_proof>
Response 202: { "queue_token": "qt_abc123", "position": 142850, "sse_url": "/v1/queue/stream?t=qt_abc123" }

# 2. Live Queue Position (SSE) -> Emits signed Admission JWT when admitted
GET /v1/queue/stream?t=qt_abc123
Event: admitted -> { "admission_token": "eyJhbGciOiJFZERTQSIs...", "expires_in": 600 }

# 3. Fetch Dynamic Seat Availability (Requires Admission JWT)
GET /v1/events/{event_id}/seats/status?section=A1
Headers: Authorization: Bearer <admission_token>
Response 200: { "version": 8912, "seats": { "A1-1": "AVAILABLE", "A1-2": "HELD" } }

# 4. Hold Seats (Atomic Lock + Idempotency Key)
POST /v1/events/{event_id}/holds
Headers: Authorization: Bearer <admission_token>, Idempotency-Key: <uuid_v7>
Body: { "seat_ids": ["A1-1", "A1-2"] }
Response 201: { "hold_id": "hold_9981", "expires_at": "2026-12-15T10:10:00Z" }

# 5. Confirm Booking (After Payment Webhook / Intent)
POST /v1/bookings
Headers: Idempotency-Key: <uuid_v7>
Body: { "hold_id": "hold_9981", "payment_intent_id": "pi_4421" }
Response 201: { "booking_id": "bk_7712", "status": "CONFIRMED" }
```

---

## 4. Data Model & Storage Choices

| Data | Storage Engine | Schema / Key Design | Rationale |
| :--- | :--- | :--- | :--- |
| **Waiting Room Queue** | Redis Cluster (per-event shard) | `ZSET queue:{event_id}` (`score = enqueue_ts_ns` or randomized lottery score, `member = queue_token`) | `O(log N)` rank lookup (`ZRANK`) and batch pop (`ZPOPMIN`). |
| **Admission State** | Stateless EdDSA JWT + Redis revocation set | Claims: `{sub, event_id, exp, jti}` | Edge API Gateway verifies signature in `< 0.1 ms` with zero DB lookup. |
| **Seat Inventory (Truth)** | Sharded PostgreSQL (sharded by `event_id`) | `seats(event_id, seat_id, status, version, hold_id, hold_expires_at)` + `UNIQUE(event_id, seat_id)` | Strict ACID transactions, row-level locking (`FOR UPDATE SKIP LOCKED`), optimistic concurrency. |
| **Fast Seat-Hold Guard** | Redis (optional write-through lock) | `SET hold:{event_id}:{seat_id} {user_id} NX EX 600` | Absorbs lock contention before hitting PostgreSQL; DB remains final source of truth. |
| **Seat-Map Geometry** | Object Storage + CDN | Static SVG/JSON per `venue_id` | Immutable, 100% cacheable at CDN edge. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    U[5M Users at T=0] --> CDN[CDN & Bot WAF]
    CDN -->|No Admission JWT| WR[Edge Waiting Room + SSE]
    WR -->|ZADD / ZPOPMIN| RQ[(Redis Queue ZSET)]
    WR -->|Signed Admission JWT| U
    CDN -->|Valid Admission JWT| GW[API Gateway]
    GW --> INV[Inventory & Hold Service]
    GW --> PAY[Checkout & Payment Service]
    INV --> RLOCK[(Redis Seat Hold Cache)]
    INV --> PG[(Sharded PostgreSQL)]
    PAY --> PG
    PAY --> K[Kafka Order Events]
    K --> TKT[Ticket & QR Worker]
```

**Legend:**
- **Edge Waiting Room + SSE:** Terminates 5M concurrent connections and drips users into the core via signed EdDSA JWTs.
- **API Gateway:** Rejects any booking/seat-map request lacking a valid `Admission JWT` at the perimeter.
- **Sharded PostgreSQL:** Final ACID authority on `AVAILABLE -> HELD -> BOOKED` state transitions.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Virtual Waiting Room: Pre-Queue Lottery vs. Strict FIFO
- **Strict FIFO** rewards bots that hammer the endpoint at `T = 0.001s` and encourages aggressive pre-sale polling.
- **Pre-Queue + Randomized Lottery:** Users arriving between `T - 15m` and `T = 0` enter a pre-waiting room. At `T = 0`, all pre-queue tokens are assigned a cryptographically random score in the Redis `ZSET`; users arriving *after* `T = 0` are appended in FIFO order behind the randomized batch. This eliminates the incentive to DDoS the join endpoint at `T = 0`.

### 6.2 Seat Hold & Zero Double-Booking
1. User requests `POST /holds` for `["A1-1", "A1-2"]`.
2. **PostgreSQL Transaction:**
   ```sql
   UPDATE seats
   SET status = 'HELD', hold_id = $1, hold_expires_at = NOW() + INTERVAL '10 minutes', version = version + 1
   WHERE event_id = $2 AND seat_id = ANY($3)
     AND (status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires_at < NOW()));
   ```
3. If `ROW_COUNT != array_length($3)`, `ROLLBACK` immediately (all-or-nothing) and return `409 Conflict` with updated seat statuses.
4. **TTL Expiry:** Expired holds are immediately reclaimable via the `OR (status = 'HELD' AND hold_expires_at < NOW())` predicate without waiting for a background sweeper, though an async reaper cleans up orphaned `hold_id` rows every 30s.

### 6.3 IRCTC-Style "Best Available" vs. Interactive Seat Map
- In **BookMyShow/Ticketmaster**, users pick exact seats on a visual map (`A1-1`, `A1-2`), which creates hot-spot contention on "front-row center" seats.
- In **IRCTC**, users specify *quota + class + preference* (e.g., `3AC, Lower Berth`). The backend assigns seats sequentially from a partitioned berth pool (`FOR UPDATE SKIP LOCKED`), avoiding user-driven hot spots on the same row.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (10K concurrent)** | Single API cluster, single PostgreSQL primary + read replica, simple Redis rate limiter. |
| **10x (100K concurrent)** | Introduce Edge CDN for static seat maps, Redis-backed Virtual Waiting Room, read replicas for seat-map status. |
| **100x (5M+ concurrent)** | Dedicated Edge Waiting Room (Cloudflare Workers / Go SSE fleet), EdDSA Admission JWTs, PostgreSQL sharded by `event_id`, dynamic seat-status bitsets cached in Redis for 1–2s. |
| **Multi-Region** | Waiting room runs at global edge PoPs (anycast). Each `event_id` is **homed** in a single primary region (closest to venue) for ACID seat locks, avoiding cross-region distributed locks. |

---

## 8. Bottlenecks & Hot Spots

1. **Single-Event Hot Shard:** One Taylor Swift or Coldplay event hits a single `event_id` shard in PostgreSQL. **Mitigation:** The Waiting Room caps concurrency *per `event_id`* (e.g., max 2,000 active buyers inside the store for that event), keeping PostgreSQL lock contention flat regardless of external demand.
2. **Seat-Map Read Amplification:** 20,000 admitted users refreshing the seat map every 2 seconds = `10K QPS` on the same event. **Mitigation:** Cache compressed seat-status bitsets (`10 KB` for 80K seats) in Redis / CDN edge with a `1s` micro-TTL; serve stale-while-revalidate.
3. **SSE Connection Exhaustion:** 5M open SSE streams exhaust ephemeral ports (`65,535` per IP) if not careful. **Mitigation:** Terminate TLS/SSE on multiple virtual IPs across edge nodes; tune `fs.file-max` and `somaxconn`.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x / 100x T=0 Flash Crowd:** The Waiting Room absorbs 100% of excess connections at the edge. The admission controller monitors downstream PostgreSQL `p99` latency and active connection pool utilization; if DB `p99 > 150 ms`, admission rate automatically throttles down from `500/s` to `100/s` (AIMD feedback loop).
- **Retry Storms (Clients Hammering `/holds`):** Return `429 Too Many Requests` with `Retry-After` + jitter; client SDKs enforce exponential backoff.
- **Graceful Degradation Ladder:**
  1. Disable personalized seat recommendations ("best value" ML badges).
  2. Switch seat-map updates from WebSocket push to `5s` cached polling.
  3. Pause non-critical analytics/audit writes to secondary stores.
  4. Freeze new admissions (`0/s`) while allowing in-flight payments to complete.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Mitigation |
| :--- | :--- | :--- | :--- |
| **Redis Queue Shard Down** | Waiting room for affected event stalls | Redis healthcheck / sentinel failover `< 5s` | Failover to replica; if total loss, fallback to stateless probabilistic admission (hash of `user_id` mod `N`) at edge. |
| **Payment Gateway Timeout** | Held seats stuck in `HELD` until TTL | PSP `p99 > 5s` or `5xx > 2%` | Async webhook reconciliation; extend hold TTL by 5 min if payment is `PENDING` to avoid double-selling while PSP settles. |
| **SSE Fleet Overload** | Users lose live queue UI updates | Edge CPU/RAM > 80% | Shed SSE connections and downgrade clients to `30s` HTTP polling with `Cache-Control: max-age=15`. |
| **Admitted User Abandons Cart** | Seats locked for 10 min | `hold_expires_at < NOW()` | Automatic inline reclamation on next `UPDATE`; notify next waiting-room batch. |

---

## 11. Consistency & Correctness Choices

- **Queue Position:** *Eventual / Approximate.* Users care about fairness and steady progress, not exact millisecond-accurate rank across replicas.
- **Seat-Map Display:** *Bounded Staleness (1–2s).* Seeing an already-held seat as available for 1s is acceptable; the atomic DB `UPDATE` resolves the race cleanly with `409 Conflict`.
- **Seat Ownership & Payment:** *Strict Linearizability / ACID.* Enforced in PostgreSQL with `Idempotency-Key` on both `/holds` and `/bookings`.

---

## 12. Security & Abuse Prevention

- **Pre-Queue Bot Challenges:** Enforce Turnstile/reCAPTCHA + TLS fingerprinting (JA3/JA4) *before* issuing a `queue_token`.
- **Token Binding:** Bind `queue_token` and `admission_token` to a hashed `user_id` + device fingerprint so scalpers cannot resell admission links.
- **Rate Limiting:** Per-IP, per-account, and per-credit-card velocity limits on `/holds` (e.g., max 4 holds per user per event).

---

## 13. Observability & SLOs

- **SLOs:**
  - Zero double-booked seats (`0` invariant violations).
  - Edge Waiting Room availability: `99.99%`.
  - Seat-hold API `p99 < 300 ms` for admitted users.
- **Key Dashboards:** Queue depth per `event_id`, admission drip rate vs. DB CPU/lock-wait time, hold-to-booking conversion rate, `409 Conflict` ratio.

---

## 14. Cost & Efficiency

- **Edge Offload:** Keeping 5M users on static CDN waiting-room pages + lightweight SSE nodes avoids provisioning `100x` over-scaled PostgreSQL and payment microservices that would sit idle 99% of the week.
- **Auto-Scaling:** Pre-warm edge SSE/API pods 30 minutes before scheduled on-sale (`T - 30m`) using scheduled KEDA/HPA scaling; reactive autoscaling is too slow for a 5-second `T = 0` cliff.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Queue Admission** | Pre-queue + randomized lottery at `T=0` | Pure FIFO | Lottery removes bot timing advantage; slight user confusion if arrival order isn't strict. |
| **Seat Locking** | Optimistic `UPDATE` in PostgreSQL | Pessimistic `SELECT FOR UPDATE` or Redis-only locks | Optimistic `UPDATE` avoids long-held DB locks and guarantees ACID truth without Redis split-brain risk. |
| **Admission Verification** | Stateless EdDSA JWT at API Gateway | Central Redis lookup per request | JWT scales to millions of RPS with zero network hop; requires short TTL (10 min) since revocation is harder. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What happens if a user's payment succeeds at T=10:01, 1 second after their 10-minute seat hold expired and another user grabbed the seat?</summary>

**Answer:** Never sell the seat twice. Before confirming, the booking service attempts an atomic `UPDATE seats SET status = 'BOOKED' WHERE hold_id = $1 AND (status = 'HELD' AND (hold_expires_at > NOW() OR NOT EXISTS_OTHER_HOLD))`. If the seat was already reclaimed and booked by someone else, the booking fails cleanly and immediately triggers an **automated full refund** via the payment ledger + apologizes to the user. To minimize this, hold TTL at checkout should be slightly longer than the payment gateway timeout (e.g., 10 min hold, 8 min payment window).

</details>

<details>
<summary>2. How do you prevent scalpers from opening 10,000 browser tabs to farm admission tokens?</summary>

**Answer:** Require authenticated accounts + phone/OTP verification for high-demand events *before* entering the pre-queue, bind `queue_token` to `account_id` (1 active queue slot per account per event), and layer device/TLS fingerprinting at the WAF.

</details>

<details>
<summary>3. Why not use a distributed lock manager like ZooKeeper or etcd for seat locks?</summary>

**Answer:** ZooKeeper/etcd are designed for low-throughput cluster metadata (thousands of keys, not millions of seat locks/sec) and store state in memory/WAL with Raft consensus overhead. PostgreSQL sharded by `event_id` already provides ACID row locks alongside durable relational state (orders, holds, payments) in a single transaction.

</details>

<details>
<summary>4. How do you handle "adjacent seat" selection (e.g., 4 seats together) under high contention?</summary>

**Answer:** Pass all 4 `seat_id`s in a single atomic `UPDATE ... WHERE seat_id = ANY($3)` and verify `ROW_COUNT = 4` before committing. Sort `seat_id`s lexicographically before locking if using multi-row `SELECT FOR UPDATE` to prevent deadlocks between overlapping requests (e.g., User A wants `[1,2]` and User B wants `[2,1]`).

</details>

<details>
<summary>5. What if the event sells out while 4.5M people are still in the waiting room?</summary>

**Answer:** The Inventory Service publishes an `EVENT_SOLD_OUT` state flag to the edge config/CDN (propagating in `< 2s`). The Waiting Room immediately broadcasts a `sold_out` SSE event and closes connections gracefully, freeing `76+ GB` of SSE RAM within seconds.

</details>

<details>
<summary>6. How does IRCTC's Tatkal architecture differ from Ticketmaster?</summary>

**Answer:** Ticketmaster allows interactive seat selection on a 2D map, requiring fast seat-status bitset reads and multi-seat contention resolution. IRCTC assigns berths automatically based on coach/berth preference, so the backend can use `FOR UPDATE SKIP LOCKED` on available berth pools—eliminating read-then-pick race conditions—while the bottleneck shifts heavily to payment gateway latency and passenger-list validation.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Put a load balancer in front of MySQL, use Redis `SETNX` for seats, and autoscale Kubernetes when traffic spikes." (Fails at `T=0` because reactive autoscaling takes minutes, 5M unthrottled users still DDoS the API/Redis, and Redis-only locks risk overselling on failover.)
- **Strong Answer:** Separates **admission control** (Edge Waiting Room + pre-queue lottery + stateless EdDSA Admission JWTs) from **seat inventory** (single-region homed sharded PostgreSQL with atomic conditional `UPDATE` + `Idempotency-Key`), tunes admission rate via AIMD feedback from DB latency, and explains graceful degradation under 100x load.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - Virtual waiting rooms (e.g., Queue-it, Cloudflare Waiting Room) intercept flash-crowd traffic at the CDN/edge and issue cryptographically signed admission tokens at a controlled drip rate to protect origin databases (Cloudflare Waiting Room Architecture, 2021–2024, https://developers.cloudflare.com/waiting-room/).
  - Separating queue admission from seat inventory locking (using short-lived TTL holds in Redis/SQL) is standard across high-demand ticketing platforms (Ticketmaster/BookMyShow engineering breakdowns).
- **INFERRED:**
  - Exact shard keys, internal SSE fleet sizes, and proprietary anti-bot heuristics used by Ticketmaster, BookMyShow, and IRCTC are not publicly disclosed; we infer per-event sharding and edge token verification from standard distributed systems constraints.
- **OUR DESIGN:**
  - The 5M-user worked capacity math, `16 KB` SSE memory footprint, Redis `ZSET` pre-queue lottery + EdDSA Admission JWT, and PostgreSQL atomic `UPDATE ... WHERE status = 'AVAILABLE'` state machine are our complete first-principles design.

---

## 19. Sources & Further Reading
- Cloudflare Waiting Room Documentation (2021–2024): https://developers.cloudflare.com/waiting-room/
- Google SRE Book — Handling Overload (Ch. 21): https://sre.google/sre-book/handling-overload/
- Stripe Engineering — Idempotency & Safe Retries: https://stripe.com/blog/idempotency

---

**Navigation:** [Prev: Stripe & Payment Ledgers](./25-stripe-and-payment-ledgers.md) | [Module Index](./README.md) | [Next: Hotstar Live Cricket](./27-hotstar-live-cricket-millions-concurrent.md)
