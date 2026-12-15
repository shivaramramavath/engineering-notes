# Spike Playbooks (System Design Pattern)

> During a live 10x–100x spike, engineers do not have time to invent architecture from scratch; pre-written, scenario-specific playbooks map exact telemetry triggers to reversible, pre-authorized mitigations for viral videos, flash sales, live events, bot floods, and dependency outages.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability / Unexpected Traffic |
| **Level** | Advanced |
| **Prerequisites** | [Module Index](./README.md), [A Checklist for Spike Readiness](./22-a-checklist-for-spike-readiness.md) |
| **Time to Read** | 30–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow (5 Concrete Spike Playbooks)](#4-step-by-step-flow-5-concrete-spike-playbooks)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem

Not all `10x–100x` spikes behave the same way. Applying the wrong mitigation during a spike wastes precious minutes or makes the outage worse:
- Treating a **bot flood** like an organic flash crowd by autoscaling pods just burns cloud money and lets bots melt your database.
- Treating a **flash sale** (high write contention on 1 SKU) like a **viral video** (read-heavy CDN traffic) fails because CDN caching cannot help synchronous inventory decrements.
- Treating a **dependency outage** by retrying harder amplifies a partial brownout into a full cascading failure.

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **Speed vs. Precision** | Playbook steps must execute in `< 3 minutes` via pre-built feature flags/WAF rules, even if coarse-grained (e.g., disabling all personalized feeds temporarily). |
| **Read Spikes vs. Write Contention** | Read spikes (viral video) are solved at CDN/L1 cache; write spikes (flash sale) require queues, waiting rooms, or atomic Redis/sharded counters. |
| **Automated Triggers vs. Human Sign-off** | Bot blocks and circuit breakers should trigger automatically in milliseconds; expensive or user-visible degradations (waiting rooms, static mode) need clear thresholds and fast IC sign-off. |

---

## 3. The Pattern & Diagram

Each playbook follows a **Trigger → Triage → Immediate Mitigation → Recovery/Drain** state machine:

```mermaid
flowchart TD
    Spike["Incoming Spike (10x-100x)"] --> Classify{"Classify Spike Signature"}
    Classify -->|"99% Read / 1 Key"| PB1["Playbook 1: Viral Video"]
    Classify -->|"Write Contention / 1 SKU"| PB2["Playbook 2: Flash Sale"]
    Classify -->|"Synchronized Join / Chat"| PB3["Playbook 3: Live Event"]
    Classify -->|"Low Conversion / High 4xx/ASN"| PB4["Playbook 4: Sudden Bot Flood"]
    Classify -->|"Downstream 5xx / p99 > 2s"| PB5["Playbook 5: Dependency Outage"]
```

**Legend:** Classification takes `< 60 seconds` using a single overview dashboard (Edge RPS, Cache Hit Rate, DB Write Lock Wait, ASN/JA4 Entropy, Downstream Error Rate).

---

## 4. Step-by-Step Flow (5 Concrete Spike Playbooks)

### Playbook 1: Viral Video / Viral Content (`10x–100x` Read-Heavy + Hot-Key)
- **Trigger:** Single `video_id` or `post_id` accounts for `> 30%` of global RPS; Redis single-shard CPU `> 80%`; CDN origin-shield miss rate rising.
- **Immediate Mitigation (`< 3 min`):**
  1. Enable **Origin Shield + Request Collapsing** at CDN so 10,000 concurrent edge misses for the same `.m3u8`/`.ts` segment collapse into `1` origin fetch.
  2. Flip feature flag to **L1 In-Memory Cache (`5 s` TTL)** in app pods for metadata/view-count reads, taking load off the hot Redis shard.
  3. Switch view/like counters to **async Kafka/Redis batched flush** (flush every `2 s`) and disable real-time personalized recommendations on the watch page (serve static/popular fallback).
- **Recovery:** Gradually lower L1 TTL once RPS drops below `3x` baseline.

### Playbook 2: Flash Sale (`10x–100x` Write Contention on Hot SKUs)
- **Trigger:** Checkout/cart `p99 > 1 s`, DB InnoDB/Postgres row-lock waits spiking on `inventory` table, `10x` burst at scheduled drop time.
- **Immediate Mitigation (`< 2 min`):**
  1. Activate **Edge Virtual Waiting Room** (queue excess users at CDN/Edge with a `10–30 s` poll token) so origin receives a flat, sustainable `N` checkouts/sec.
  2. Move inventory reservation from DB row locks to **atomic Redis `DECRBY` (Lua script)** or sharded inventory buckets (`16` sub-counters per SKU) with async DB settlement.
  3. Shed all non-checkout endpoints (order history, search facets, reviews) via gateway priority shedding (`P2/P3 -> 503`).
- **Recovery:** Drain waiting room in `10%` steps after stock reaches zero or burst subsides; reconcile Redis ledger vs. DB.

### Playbook 3: Live Event (Sports / Concert / Keynote — Synchronized Thundering Herd)
- **Trigger:** `100x` connection/auth surge within `30 seconds` of kickoff/start; WebSocket/SSE gateway CPU spiking; live-chat fanout lagging.
- **Immediate Mitigation (`< 3 min`):**
  1. Enforce **Jittered Reconnects** (`delay = base * 2^attempt + rand(0, 30s)`) on mobile/web SDKs if any edge node drops connections.
  2. Degrade live chat / reactions from `100%` real-time fanout to **sampled/batched updates** (e.g., `1` aggregated batch every `2 s` instead of per-message push) or read-only mode for non-verified users.
  3. Serve pre-warmed **HLS/LL-HLS** segments strictly from multi-CDN edges; pin auth/session validation to stateless JWTs at the edge so login DB isn't hit on every reconnect.
- **Recovery:** Scale down pre-warmed WebSocket/SFU pools gradually `30 min` after event end to avoid premature connection storms.

### Playbook 4: Sudden Bot Flood (`10x–100x` Malicious L7 / Credential Stuffing / Scraping)
- **Trigger:** `100x` RPS surge with **zero** corresponding checkout/conversion lift, high `401/404` ratio, or concentrated ASNs / identical JA4 TLS fingerprints.
- **Immediate Mitigation (`< 1 min`):**
  1. Flip WAF to **"Under Attack" / Managed Challenge** (JS/Turnstile) on high-cost endpoints (`/login`, `/search`, `/api/*`).
  2. Deploy strict **rate limits by `(ASN, JA4_fingerprint, path)`** at edge—never block entire mobile carrier `/24` IPs blindly if CGNAT users are mixed in.
  3. Enable **Cache-Key Normalization** (strip unknown query params) so cache-busting bot URLs hit CDN cache instead of origin.
- **Recovery:** Downgrade from global challenge to targeted ASN/JA4 rules once origin RPS returns to `< 1.5x` baseline.

### Playbook 5: Dependency Outage (Payment Gateway, Auth Provider, or Third-Party API Down)
- **Trigger:** Downstream `5xx > 5%` or `p99 > 2 s`; app worker threads/goroutines piling up waiting on external sockets.
- **Immediate Mitigation (`< 2 min`):**
  1. Verify **Circuit Breaker** has tripped open (if not, manually force-open via feature flag) to fail fast in `< 5 ms` instead of waiting for `2 s` timeouts.
  2. Engage **Graceful Fallback**:
     - Auth/User-Profile down → validate existing stateless JWTs / serve cached profile.
     - Recommendations/Shipping-Estimator down → hide widget / show flat-rate fallback.
     - Primary Payment Processor down → route to secondary PSP or queue order in `"Pending Payment"` state.
  3. Clamp **Retry Budget** to `0%` for the dead dependency until synthetic health probes pass for `60 consecutive seconds`.
- **Recovery:** Half-open circuit breaker (`1% → 5% → 25% → 100%` traffic) over `5–10 minutes` so the recovering dependency isn't crushed by a thundering herd.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

*(Illustrative worked comparison across the 5 playbooks)*

| Playbook | 10x Behaviour (With Playbook) | 100x Behaviour (With Playbook) | Primary Bottleneck Protected |
| :--- | :--- | :--- | :--- |
| **1. Viral Video** | CDN `98%` hit rate; L1 cache absorbs metadata; `0` DB impact. | Origin shield collapses `100x` misses to `1x`; Kafka batches view counts. | Hot Redis shard & origin bandwidth |
| **2. Flash Sale** | Redis `DECRBY` handles `10x` stock checks in `< 1 ms`. | Edge waiting room caps origin at `1x–2x` sustainable checkout rate; P2/P3 shed. | Primary DB row locks (`inventory`) |
| **3. Live Event** | Pre-warmed multi-CDN + stateless JWT auth handles `10x` join smoothly. | Jittered reconnects + batched chat fanout prevent WebSocket/auth melt. | Auth DB & pub/sub fanout brokers |
| **4. Bot Flood** | Edge rate limit drops `95%` of bots; `0` origin autoscale waste. | Managed JS challenge + JA4 rules drop `99%` at edge; origin stays `< 1.5x`. | Origin CPU, DB & cloud egress bill |
| **5. Dependency Outage** | Circuit breaker opens in `5 s`; fallback keeps core flow at `99.9%`. | Fail-fast (`< 5 ms`) prevents worker-pool exhaustion under `100x` callers. | App worker threads / connection pools |

---

## 6. Where It Breaks

1. **Unpracticed Playbooks:** A playbook written in a wiki and never tested during a GameDay fails when engineers discover the feature-flag dashboard requires the very auth service that is currently down.
2. **Misclassifying a Hybrid Spike:** A viral flash sale can attract *both* `50x` human buyers and `50x` scalper bots simultaneously—requiring Playbook 2 (Waiting Room) + Playbook 4 (Bot Challenge) together.
3. **Abrupt Recovery:** Turning off a waiting room or re-enabling a circuit breaker from `0%` to `100%` instantaneously creates a post-incident thundering herd. Always ramp recovery in `10%` steps.

---

## 7. Variants & Combining with Other Patterns

- **Automated Runbooks (Self-Healing):** Wire Playbook 4 (WAF rate-limit escalation) and Playbook 5 (circuit breakers) to execute automatically via Prometheus/CloudWatch triggers, leaving human ICs to oversee Playbooks 1–3.
- **Combine with Incident Command (ICS):** Every playbook names an explicit owner (Ops Lead) and reversible rollback command.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Cloudflare Waiting Room & Bot Management (Cloudflare Blog, 2021–2025):** Used during high-demand sneaker drops, ticket sales, and vaccine registrations to queue `100x` flash-sale/event bursts at the edge before they reach origin databases.
- **DOCUMENTED — Netflix Zuul / Hystrix / Prioritized Load Shedding (Netflix Tech Blog):** Uses automated circuit breakers, graceful fallbacks (serving generic/popular titles when personalization fails), and adaptive load shedding during live spikes and dependency brownouts.
- **DOCUMENTED — Twitch / Discord Live-Event Scaling (Public Engineering Blogs):** Documented jittered client reconnects, message-fanout batching, and read-only chat degradation during massive live-stream spikes.
- **INFERRED:** Most teams that survive `100x` surprises do so not because their origin scaled `100x`, but because they had pre-built edge/feature-flag kill switches that reduced origin work by `90%+` within 2 minutes.
- **OUR DESIGN:** Keep all 5 playbooks linked directly from every PagerDuty/Slack alert, test 1 playbook per quarter in a 1-hour GameDay, and enforce gradual `10%` step-up on recovery.

---

## 9. Interview Questions

<details>
<summary>1. Why does a Flash Sale need a different mitigation than a Viral Video?</summary>

A Viral Video is `99%+` read-only and cacheable at the CDN edge (`Origin Shield` collapses `100x` reads to `1x`). A Flash Sale is write-heavy and strongly consistent on a single hot SKU's inventory counter, which cannot be cached at a CDN—requiring an edge waiting room, atomic Redis/sharded counters, and DB lock protection.
</details>

<details>
<summary>2. What happens if 1,000,000 live-event viewers disconnect simultaneously during a brief network blip without jittered reconnects?</summary>

All `1,000,000` clients execute `setTimeout(reconnect, 1000)` at the exact same second, creating a synchronized `100x` thundering herd on TLS handshakes, auth servers, and WebSocket gateways. Exponential backoff with full jitter (`rand(0, 30s)`) spreads the reconnect wave evenly so the cluster recovers cleanly.
</details>

<details>
<summary>3. How do you distinguish a 100x Bot Flood from a 100x Organic Flash Crowd in under 60 seconds?</summary>

Check four signals: (1) **Conversion/Funnel ratio** (bots hit `/search` or `/login` without adding to cart or loading static assets/CSS/JS), (2) **HTTP status mix** (bots generate high `401/403/404`), (3) **ASN & JA4 TLS fingerprint concentration** (bots cluster on datacenter ASNs or share identical headless-browser TLS signatures), and (4) **Referer/Origin headers**.
</details>

<details>
<summary>4. Why must a circuit breaker ramp up gradually (half-open) after a dependency outage?</summary>

A dependency that just restarted often has cold caches, empty connection pools, and un-JITed runtimes. Sending `100%` of traffic back immediately can knock it back offline in seconds. Half-open ramping (`1% → 10% → 50% → 100%`) lets caches warm safely.
</details>

<details>
<summary>5. What is "Request Collapsing" (Origin Shield) and how does it save your origin during a viral video spike?</summary>

When a viral video segment expires in CDN cache, 10,000 edge PoPs or users might request it in the same millisecond. With Request Collapsing at an Origin Shield tier, the shield holds `9,999` identical requests in flight, sends **only 1** fetch to the origin, and fans the response out to all `10,000` waiters.
</details>

---

## 10. Further Reading
- [Google SRE Book — Handling Overload (Ch. 21) & Addressing Cascading Failures (Ch. 22)](https://sre.google/sre-book/)
- [AWS Builders' Library — Timeouts, Retries, and Backoff with Jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Netflix Tech Blog — Fault Tolerance & Load Shedding](https://netflixtechblog.com/)

---

**Navigation:** [Prev: A Checklist for Spike Readiness](./22-a-checklist-for-spike-readiness.md) | [Module Index](./README.md) | [Next: Security and Operations](../08-security-and-operations/README.md)
