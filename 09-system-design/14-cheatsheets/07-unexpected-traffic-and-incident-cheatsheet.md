# 07 — Unexpected Traffic & Incident Cheatsheet

> On-call and interview playbook for 10x–100x flash crowds, viral spikes, thundering herds, retry storms, load shedding, and autoscaling.

---

## 1. Unexpected Traffic Anatomy & Immediate Mitigations

| Spike Type | Signature | Why Systems Collapse | First-5-Minute Mitigation |
| :--- | :--- | :--- | :--- |
| **Flash Crowd / Live Event** | `10x–100x` QPS in `< 60 s` (ticket drop, sports goal) | Autoscaling takes `2–5 min`; cold pods & cold caches drop | Pre-warm capacity, edge CDN caching, **virtual waiting room** / queue |
| **Viral Hot Key** | `1` item gets `80%+` of traffic | Single cache/DB shard saturates NIC & CPU | L1 in-process cache (`1–5 s` TTL) + key splitting (`key#0..N`) |
| **Thundering Herd** | Synchronized clients reconnect or miss cache at exact same second | Connection/TLS handshake + DB storm OOMs servers | **Full jitter** on reconnect/TTL, **Singleflight** request coalescing |
| **Retry Storm** | High error rate triggers client retries -> `4x–64x` load | Origin cannot drain queue even after root cause heals | **Shed load at edge (`503`)**, disable retries on `429`/`503`, retry budgets |
| **DDoS / Bot Scrape** | High QPS on uncached search/expensive endpoints | Exhausts DB/LLM GPUs at zero business value | WAF / IP + ASN rate limit, JS/challenge gate, cache negative lookups |

---

## 2. Incident Triage & Load-Shedding Decision Tree

```mermaid
flowchart TD
    A["Alert: p99 Latency / 5xx Spike"] --> B{"Traffic Spike or<br/>Dependency Down?"}
    B -->|Traffic Spike| C["1. Enable Edge Rate Limit & CDN Stale-While-Error"]
    C --> D["2. Shed Low-Priority Traffic (LIFO + Priority)"]
    D --> E["3. Scale Stateless Tiers (HPA / KEDA)"]
    B -->|Dependency Down| F["1. Open Circuit Breaker -> Serve Stale / Default"]
    F --> G["2. Pause Non-Critical Consumers / Cron Jobs"]
    G --> H["3. Rollback Recent Deploy if Correlated"]
```
*Legend: Stabilize (shed load / serve stale) BEFORE debugging root cause; never restart all pods at once (causes cold-cache avalanche).*

---

## 3. Prioritized Load Shedding & Graceful Degradation

*Baseline: Google SRE Book Ch. 21–22 & Netflix Prioritized Load Shedding.*

| Priority Tier | Example Traffic | Action Under 10x Overload | Action Under 100x Overload |
| :--- | :--- | :--- | :--- |
| **P0 (Critical)** | Checkout, auth, health checks, payments | Always admit | Admit; shed all P1–P3 |
| **P1 (Core UX)** | Feed reads, search, playback | Admit | Serve cached/stale or simplified response |
| **P2 (Enhancement)** | Recommendations, personalization, LLM summaries | Degrade to static/popular fallback | **Shed (`503`)** |
| **P3 (Background)** | Analytics, email digests, backfill jobs | **Pause / defer to queue** | **Drop / pause** |

- **LIFO Queueing Under Overload:** When a bounded queue is backed up, serve **LIFO (newest first)** and drop expired requests (`deadline_exceeded`) so fresh users succeed instead of timing out every request in FIFO order.

---

## 4. Kubernetes Autoscaling Baseline (2026)

| Mechanism | Signal | Best For | Pitfall Under 10x–100x Spike |
| :--- | :--- | :--- | :--- |
| **HPA** (Horizontal Pod Autoscaler) | CPU / Memory / Custom Prometheus QPS | Stateless API pods | Too slow (`1–3 min` cold start) for sudden 100x spikes without headroom |
| **VPA** (Vertical Pod Autoscaler) | Historical CPU/Mem usage | Right-sizing requests/limits (`Off` mode for stateful/real-time) | Pod restart required to apply new resources |
| **KEDA** | Kafka lag, SQS depth, HTTP queue | Event-driven workers (**scale-from-zero**) | Downstream DB melts if KEDA scales workers from `0 -> 500` instantly -> cap `maxReplicaCount` |

---

## 5. Quick Failure-Mode Checklist
- **Health check (`/healthz`) queries the DB?** During a DB hiccup, K8s kills all healthy app pods in a death spiral; keep `/healthz` shallow (process alive) and `/readyz` careful.
- **Restarting pods to "fix" high CPU?** Destroys L1/connection pools and triggers a thundering herd on boot.
- **No Brownout / Feature-Flag Kill Switches?** Every expensive feature (LLM, recs, heavy analytics) needs an instant runtime kill switch.

---

**Navigation:** [Previous: 06 Rate Limiting & Resilience Cheatsheet](./06-rate-limiting-and-resilience-cheatsheet.md) | [Module Index](./README.md) | [Next: 08 Networking & Protocols Cheatsheet](./08-networking-and-protocols-cheatsheet.md)
