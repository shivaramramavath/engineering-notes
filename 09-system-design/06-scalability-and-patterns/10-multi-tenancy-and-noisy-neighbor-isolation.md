# Multi-Tenancy & Noisy Neighbor Isolation (System Design Pattern)

> Sharing infrastructure across thousands of customers to maximize utilization while guaranteeing that one tenant's 1,000x spike or runaway query cannot degrade other tenants.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Multi-Tenancy |
| **Level** | Intermediate |
| **Prerequisites** | [09 — API Composition](./09-api-composition-and-aggregation.md), [SD_FACTS](../SD_FACTS.md) |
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
In SaaS platforms (Stripe, Slack, Snowflake, Shopify), provisioning a dedicated cluster, database, and load balancer per customer (**Silo model**) is prohibitively expensive and operationally unmanageable at `10,000+` tenants.

Sharing compute, queues, caches, and databases (**Pool model**) drives high utilization and low unit cost—until a **Noisy Neighbor** arrives:
- Tenant A launches a flash sale or misconfigured cron job, jumping from `5 RPS` to `5,000 RPS` (**1,000x spike**).
- Tenant B runs an unindexed `LIKE '%foo%'` query that saturates DB CPU/IOPS.
- Without isolation, **FIFO shared queues** fill up with Tenant A's requests, causing **80%+ drop rates and `30s` timeouts for all 99 innocent tenants**.

---

## 2. Forces & Constraints
- **Cost Efficiency vs. Blast Radius:** Full pooling maximizes bin-packing; full siloing minimizes blast radius. Most systems need a hybrid (**Bridge** or **Cell/Shuffle-Sharded** model).
- **Multi-Dimensional Contention:** A tenant can exhaust *any* shared resource: API threads, message queue depth, DB connection pools, disk IOPS, cache eviction (LRU pollution), or egress bandwidth.
- **Fairness vs. Burstability:** Strict hard caps waste idle capacity; pure best-effort sharing invites starvation.

---

## 3. The Pattern & Diagram

```mermaid
flowchart LR
    T1[Normal Tenants] --> GW[Edge Rate Limiter / Tenant Token Bucket]
    T2[Noisy Tenant 1000x] --> GW
    GW -->|429 Too Many Requests| T2
    GW -->|Admitted| WFQ[Weighted Fair Queue / Per-Tenant Partition]
    WFQ --> P1[Shared Compute Pool + Bulkheads]
    P1 --> DB[(Pooled DB with Row-Level / Schema Isolation + Query Timeout)]
```

*Legend:* Isolation is enforced at **every layer**—ingress rate limiting, fair queuing, compute bulkheads, and database resource governance.

---

## 4. Step-by-Step Flow
1. **Tenant Identification & Tiering:** Extract `tenant_id` and `tier` (Free, Pro, Enterprise) from the verified JWT/API key at the edge gateway.
2. **Per-Tenant Rate Limiting (Ingress):** Enforce a hierarchical **Token Bucket** (per-tenant RPS + burst allowance) before requests enter application queues. Excess requests from the noisy tenant receive `429 Too Many Requests` with `Retry-After`.
3. **Weighted Fair Queuing (WFQ) / Per-Tenant Queues:** For async jobs (webhooks, exports, ETL), route into per-tenant virtual queues or sharded Kafka/SQS partitions. Workers round-robin or use Deficit Round Robin (DRR) so 100,000 queued jobs from Tenant A do not block 10 jobs from Tenant B.
4. **Compute & Cache Isolation:**
   - Bound concurrency per tenant (semaphore / adaptive concurrency limit).
   - Prefix cache keys (`tenant:{id}:key`) and optionally use per-tier Redis clusters so a free-tier cache scan cannot evict Enterprise keys.
5. **Storage & Connection Pool Governance:**
   - Use **PgBouncer** (transaction pooling) so `10,000` tenants don't require `500,000` DB connections.
   - Enforce `statement_timeout` (e.g., `2s` OLTP) and per-tenant IOPS/CPU quotas (or migrate Enterprise whales to dedicated schemas/shards).

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### Noisy Neighbor Simulation (`"simulation, illustrative"`)
Consider a shared service pool with capacity **1,000 req/tick**:
- **99 normal tenants** sending `5 req/tick` each = **495 req/tick** total.
- **1 noisy tenant** spikes from `5 req/tick` to **5,000 req/tick** (`1,000x` spike for that tenant).

| Isolation Strategy | Normal Tenants Served | Normal Tenant Drop Rate | Noisy Tenant Drop Rate | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| **FIFO Shared Queue** | `90.1 / 495` | **`81.80%`** | `81.80%` | **Catastrophic outage** for all 99 normal tenants |
| **Per-Tenant Token Bucket (`50 req/tick` cap)** | **`495 / 495`** | **`0.00%`** | `99.00%` | **Zero impact** on normal tenants; noisy tenant throttled cleanly |

### Connection Math (Why Silos Break at 10k Tenants)
- If `10,000` tenants each have a dedicated micro-app pool of `50` DB connections: $10,000 \times 50 = \mathbf{500,000\text{ DB connections}}$ (impossible for PostgreSQL, which degrades above `~500–2,000` active backends).
- With **Transaction-Mode Connection Pooling (PgBouncer)** + **Pool/Bridge DB**: `10,000` tenants multiplex onto `200` active DB connections (`2,500x` reduction).

### Behaviour Under Unexpected Traffic (1x → 10x → 100x)
- **1x:** All tenants share idle headroom; burst buckets allow short `3–5x` spikes without throttling.
- **10x (Single-Tenant Spike):** Per-tenant rate limiters + WFQ absorb the spike at the edge (`429`), keeping shared pool utilization `< 60%` and normal tenant `p99` flat.
- **100x (Multi-Tenant / Platform-Wide Event, e.g., Black Friday):** Per-tenant caps alone aren't enough if *all* tenants spike simultaneously (`99 * 50 = 4,950 > 1,000`). **Global adaptive load shedding** + **tier-based priority** (shed `Free` tier before `Enterprise` tier) protects core SLA tenants while autoscaling catches up.

---

## 6. Where It Breaks
1. **Shared Database Lock Contention:** Even with API rate limits, one tenant running a massive `UPDATE` or unindexed `JOIN` can saturate DB disk IOPS or vacuum workers, hurting everyone on that DB shard. **Fix:** Move heavy/Enterprise tenants to dedicated DB instances/cells (**Hybrid Silo-Pool**).
2. **Cache Eviction Pollution:** A noisy tenant scanning millions of cold keys in a shared Redis LRU evicts hot keys belonging to other tenants. **Fix:** Per-tier Redis instances or LFU (`allkeys-lfu`) eviction.
3. **Head-of-Line Blocking in Shared Kafka Topics:** If all tenants share one topic with 12 partitions, a noisy tenant on Partition 3 delays every other tenant hashed to Partition 3. **Fix:** Dedicated high-volume topics or dynamic partition/tier routing.

---

## 7. Variants & Combining with Other Patterns
- **Silo vs. Bridge vs. Pool:**
  - *Silo:* Separate compute + DB per tenant (highest isolation, highest cost; used for regulated/Enterprise tiers).
  - *Bridge:* Shared compute, separate DB schemas/databases per tenant.
  - *Pool:* Shared compute + shared DB tables with `tenant_id` + Row-Level Security (RLS).
- **Shuffle Sharding:** Eliminates single-shard noisy-neighbor overlap across tenants — see [11 — Cell-Based Architecture & Shuffle Sharding](./11-cell-based-architecture-and-shuffle-sharding.md).

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED — AWS SaaS Lens (Silo, Pool, Bridge):** AWS's official SaaS Architecture Lens defines the Silo, Bridge, and Pool models and recommends **per-tenant throttling + tiered isolation** to prevent noisy neighbors.
- **DOCUMENTED — Shopify Pods:** Shopify partitions merchants into isolated **Pods** (each Pod is a self-contained shard of MySQL + Redis + Memcached), bounding any flash-sale merchant's blast radius to a single Pod rather than the entire platform (Shopify Engineering Blog).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Compare Silo, Bridge, and Pool models for multi-tenant storage.</summary>

- **Concise Answer:** **Silo** gives each tenant a dedicated database (max isolation, high cost); **Bridge** shares the DB server with separate schemas/DBs per tenant; **Pool** shares tables using a `tenant_id` column (lowest cost, highest noisy-neighbor risk).
- **Go Deeper:** In Pool mode on PostgreSQL, always pair application-level filtering with **Row-Level Security (RLS)** as defense-in-depth against cross-tenant data leaks.
- **Common Trap:** Choosing Silo for a B2C/SMB SaaS with 100,000 free-tier users—schema migrations and connection management will collapse.
</details>

<details>
<summary>2. [Intermediate] How do you prevent a noisy neighbor from starving an async background job queue (e.g., email/webhook workers)?</summary>

- **Concise Answer:** Replace a single FIFO queue with per-tenant queues (or sharded queues) consumed via **Weighted Fair Queuing (WFQ)** or **Deficit Round Robin**, plus per-tenant concurrency caps.
- **Go Deeper:** If Tenant A dumps 1M jobs, the scheduler still alternates between Tenant A and Tenant B so Tenant B's 5 jobs finish in seconds instead of hours.
- **Common Trap:** Thinking API rate limiting alone solves this—a single valid `POST /export-all` API call can enqueue 100,000 internal background tasks.
</details>

<details>
<summary>3. [Intermediate] What happens when 500 normal tenants all spike 10x at the exact same time (e.g., 9:00 AM Monday)?</summary>

- **Concise Answer:** Per-tenant limits won't stop aggregate overload. You need **global adaptive load shedding** combined with **priority tiers** (e.g., drop `Free` / background traffic first, preserve `Enterprise` / checkout traffic) while autoscaling spins up capacity.
- **Go Deeper:** Use Little's Law / CoDel-style queue delay monitoring to shed load *before* queues exceed timeout thresholds.
- **Common Trap:** Relying purely on static per-tenant RPS limits without a global capacity ceiling.
</details>

<details>
<summary>4. [Advanced] Why can a shared Redis LRU cache fail under multi-tenancy even if API QPS is rate-limited?</summary>

- **Concise Answer:** A tenant performing a batch scan of unique keys causes cache churn, evicting other tenants' hot working sets under LRU, which triggers a **cache-miss storm** against the shared database.
- **Go Deeper:** Use **LFU (`allkeys-lfu`)** so one-hit-wonder scans don't evict frequently accessed keys, or shard Redis by tenant tier.
- **Common Trap:** Ignoring cache hit-rate per tenant in observability dashboards.
</details>

<details>
<summary>5. [Advanced] How do you safely graduate a fast-growing tenant from a shared Pool to a dedicated Silo without downtime?</summary>

- **Concise Answer:** Dual-write or CDC-stream that tenant's rows to the target Silo DB, backfill historical rows, verify checksums, and atomically flip the tenant's routing metadata (`tenant_id -> shard_id`) during a brief write-pause or idempotent cutover.
- **Go Deeper:** Maintain a **Tenant Routing Directory** (cached at the edge/service layer with fast invalidation) so compute remains stateless and agnostic to where a tenant's data lives.
- **Common Trap:** Hardcoding shard logic (`hash(tenant_id) % N`) without a lookup table, which makes live tenant migration painful.
</details>

---

## 10. Further Reading
- [AWS SaaS Architecture Lens — Tenant Isolation](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/tenant-isolation.html)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Shopify Engineering — Podding Architecture](https://shopify.engineering/)

---

**Navigation:** [Prev: 09 — API Composition & Aggregation](./09-api-composition-and-aggregation.md) | [Module Index](./README.md) | [Next: 11 — Cell-Based Architecture & Shuffle Sharding](./11-cell-based-architecture-and-shuffle-sharding.md)
