# Common Follow-Up Curveballs Bank

> Twelve high-frequency interviewer probes designed to test whether your architecture survives real-world production messiness.

| Metadata | Value |
| :--- | :--- |
| **Category** | Deep-Dive Preparation |
| **Level** | Senior / Staff |
| **Prerequisites** | [`04-distributed-systems-theory`](../04-distributed-systems-theory/README.md), [`07-reliability-and-unexpected-traffic`](../07-reliability-and-unexpected-traffic/README.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Data & Storage Curveballs](#1-data--storage-curveballs)
2. [Caching & Consistency Curveballs](#2-caching--consistency-curveballs)
3. [Reliability & Distributed Systems Curveballs](#3-reliability--distributed-systems-curveballs)
4. [Operations, Multi-Region & Compliance Curveballs](#4-operations-multi-region--compliance-curveballs)
5. [Caching & Stampede Curveballs](#5-caching--stampede-curveballs)

---

## 1. Data & Storage Curveballs

<details>
<summary>1. [Sharding] "Your shard key is user_id, and one power-user/tenant generates 100x the traffic of everyone else. Now what?"</summary>

- **Concise Answer:** Use **key salting** (e.g., `user_id + "_" + hash(item) % N`) or dedicated **isolated shards** for VIP/hot tenants.
- **Go Deeper:** For write-heavy hot keys, append a random suffix `0..N-1` (e.g., `N=16`) to spread writes across 16 shards, and scatter-gather reads across those `N` keys (or maintain a pre-aggregated rollup). For multi-tenant SaaS, move noisy tenants to a dedicated shard/cell so they don't degrade shared p99 latency.
- **Common Trap:** Saying "just add more shards"—consistent hashing moves *other* keys, not the single hot key itself.
</details>

<details>
<summary>2. [Migrations] "How do you migrate a live 20 TB table to a new schema or sharded database with zero downtime?"</summary>

- **Concise Answer:** Use the **Expand-and-Contract** pattern with **dual-write + CDC backfill + shadow-read verification**.
- **Go Deeper:** (1) Add new table/columns without breaking old code. (2) Dual-write new mutations (or stream via CDC/Debezium) while backfilling historical rows in throttled batches. (3) Shadow-read and diff old vs new. (4) Flip read traffic via feature flag, then stop old writes and drop old columns.
- **Common Trap:** Running `ALTER TABLE ... LOCK` or doing a big-bang cutover without a rollback path.
</details>

<details>
<summary>3. [Transactions] "How do you guarantee a DB write and a Kafka event publish stay atomic without 2PC?"</summary>

- **Concise Answer:** Use the **Transactional Outbox Pattern** + CDC (or polling relay) + idempotent consumers.
- **Go Deeper:** Write the domain row *and* an `outbox` row inside the **same local ACID transaction**. A separate relay (e.g., Debezium reading the WAL) publishes to Kafka at-least-once, and downstream consumers deduplicate using the event's `event_id` / `idempotency_key`.
- **Common Trap:** Calling `db.commit()` then `kafka.send()` in application code—if the pod crashes between them, state diverges permanently.
</details>

---

## 2. Caching & Consistency Curveballs

<details>
<summary>4. [Cache Failure] "Your Redis cluster just went down (or lost 30% of its nodes). What happens to your database?"</summary>

- **Concise Answer:** Without protection, the DB gets hit by a **thundering herd** and dies in seconds. Protect it with **L1 in-process cache + singleflight + circuit breaker + bounded DB connection pool**.
- **Go Deeper:** (1) Consistent hashing limits key movement on partial node loss to `1/N`. (2) Use `singleflight` (request coalescing) so 10,000 concurrent misses on the same key trigger 1 DB query. (3) Enforce strict DB connection pool limits (e.g., PgBouncer) and shed non-critical reads if DB CPU > 80%. (4) Serve stale-while-error from L1 cache if acceptable.
- **Common Trap:** Assuming "auto-scaling the DB" will save you—DBs scale in minutes/hours, while a cache-miss storm kills a DB in seconds.
</details>

<details>
<summary>5. [Consistency] "A user updates their profile/order, refreshes immediately, and sees stale data from a read replica. How do you fix it?"</summary>

- **Concise Answer:** Guarantee **Read-Your-Own-Writes (RYOW)** by routing the user's reads to the primary (or pinning a replication LSN/GTID) for a short window after a write.
- **Go Deeper:** Store a short-lived cookie/token (`last_write_lsn` or `wrote_at` timestamp, e.g., 5s TTL) on write. On read, either route to primary if within the window, or pass `min_lsn` to the replica so it waits briefly (or falls back to primary) before serving.
- **Common Trap:** Turning *all* global reads into primary reads—destroying read-replica scaling.
</details>

<details>
<summary>6. [Cache Invalidation] "DB update succeeded, but cache delete failed. Now your cache is stale forever."</summary>

- **Concise Answer:** Combine **short TTLs** as a safety net with **CDC-driven cache invalidation** (or async retry queue) so missed deletes self-heal.
- **Go Deeper:** Relying purely on app-level `cache.del()` is fragile under network blips. Streaming DB WAL changes via CDC to a cache-invalidator worker decouples invalidation from the request path and retries cleanly.
- **Common Trap:** Updating the cache *before* the DB write (classic race condition where concurrent readers overwrite the new value with stale data).
</details>

---

## 3. Reliability & Distributed Systems Curveballs

<details>
<summary>7. [Idempotency] "Clients are retrying timed-out POST /payments requests. How do you prevent double-charging?"</summary>

- **Concise Answer:** Require a client-generated **`Idempotency-Key` (UUIDv4/v7)** stored atomically with the payment state in the DB.
- **Go Deeper:** On first request, insert `(idempotency_key, status=IN_PROGRESS, request_hash)` with a unique constraint. Return `409` if payload hash differs, `202/425` if still in flight, or the cached response if `COMPLETED`.
- **Common Trap:** Checking Redis *without* a DB unique constraint—if Redis evicts the key or expires TTL, double-charges happen.
</details>

<details>
<summary>8. [Clocks] "How do you order events or issue distributed locks if server clocks drift?"</summary>

- **Concise Answer:** Never rely on wall-clock timestamps (`NTP`) for strict ordering or lock safety; use **monotonic sequences, Lamport/hybrid logical clocks, or fencing tokens**.
- **Go Deeper:** For distributed locks (e.g., Redis/etcd), issue a monotonically increasing **fencing token** on every lock acquisition. The storage layer rejects any write whose fencing token is lower than the highest seen token—preventing a paused-GC client from corrupting state after its lease expired.
- **Common Trap:** Saying "NTP keeps clocks synced"—NTP can jump backward and has millisecond+ skew.
</details>

<details>
<summary>9. [Queues] "A poison-pill message is crashing every consumer pod in a loop. How do you stop the bleed?"</summary>

- **Concise Answer:** Cap retries with exponential backoff and route repeatedly failing messages to a **Dead-Letter Queue (DLQ)** with alerting.
- **Go Deeper:** Track `retry_count` in headers or retry topics (`retry-1m`, `retry-10m`, `dlq`). Ensure deserialization errors go straight to DLQ without retrying, and isolate DLQ replay behind an operator tool.
- **Common Trap:** Infinite `nack()` / immediate requeue—which turns 1 bad message into 100% CPU saturation across the consumer fleet.
</details>

---

## 4. Operations, Multi-Region & Compliance Curveballs

<details>
<summary>10. [Multi-Region] "We're expanding to EU and APAC. Active-Passive or Active-Active, and why?"</summary>

- **Concise Answer:** Default to **Active-Active for reads** (geo-routed edge/replicas) and **region-pinned Active-Active (home region per user)** or **Active-Passive** for writes, unless low-latency global writes are mandatory.
- **Go Deeper:** Full multi-master active-active writes introduce cross-ocean conflict resolution (LWW loses updates; CRDTs only fit specific types; Spanner/Paxos adds ~150ms cross-region RTT). Pinning EU users' home writes to `eu-central` gives local write latency, clean GDPR data residency, and simple failover.
- **Common Trap:** Casually saying "multi-master active-active everywhere" without explaining conflict resolution or cross-region RTT.
</details>

<details>
<summary>11. [Compliance] "GDPR requires deleting a user's data within 30 days, including from immutable Kafka logs and backups."</summary>

- **Concise Answer:** Use **crypto-shredding** (per-user encryption keys) + **Kafka log compaction / tombstones** + short retention on raw logs.
- **Go Deeper:** Encrypt PII payloads with a per-user DEK stored in a centralized Key Vault. Deleting the user's DEK renders all historical backups and immutable log entries unreadable immediately, while compacted topics remove active state via tombstone records.
- **Common Trap:** Trying to rewrite petabytes of immutable S3 backups or Kafka segments in place.
</details>

<details>
<summary>12. [Multi-Tenancy] "One enterprise customer's batch job is starving latency for all other tenants."</summary>

- **Concise Answer:** Enforce **per-tenant rate limiting**, **shuffle sharding** (or dedicated cells), and **fair-queuing / priority lanes**.
- **Go Deeper:** Separate interactive vs batch queues; use token buckets per `tenant_id` at the API gateway; for large clusters, **shuffle sharding** assigns each tenant a random subset of `k` workers out of `N`, shrinking blast radius exponentially.
- **Common Trap:** Global FIFO queues and global rate limits, which let one noisy tenant consume 100% of worker capacity.
</details>

---

## 5. Caching & Stampede Curveballs

<details>
<summary>13. [Failure Modes] "Explain the difference between Cache Stampede, Breakdown, Penetration, and Avalanche—and why one fix doesn't solve all four."</summary>

- **Concise Answer:** **Stampede** = concurrent misses on the *same* key; **Breakdown** = a *single ultra-hot key* expiring under heavy load; **Penetration** = queries for *non-existent* keys bypassing the cache; **Avalanche** = *many distinct keys* expiring together (or an entire cache tier dying).
- **Go Deeper:** Each demands a different defence: **Stampede/Breakdown** need `singleflight` coalescing, distributed lease locks, `XFetch`, or `stale-while-revalidate`; **Penetration** needs a **Bloom/Cuckoo filter** + short-TTL negative caching (`NULL` sentinel); **Avalanche** needs **TTL jitter**, staggered warm-up, circuit breakers, and `stale-if-error`. (See [Cache Failure Modes Taxonomy](../03-caching/07-cache-failure-modes-taxonomy.md).)
- **Common Trap:** Adding TTL jitter to fix a single-key Breakdown—jitter spreads *multiple* keys, not one hot key.
</details>

<details>
<summary>14. [Multi-Level Cache] "You added an in-process L1 cache in front of Redis (L2) to survive a 100x hot-key spike. Now pods serve stale data after a DB write. How do you invalidate L1 across 200 pods?"</summary>

- **Concise Answer:** Pair a **short L1 safety TTL (`1–5 s`)** with either **Redis `CLIENT TRACKING`** (RESP3 server-assisted invalidation, or `BCAST` prefix mode), **Redis Pub/Sub** (`cache:inv`), or **versioned keys**.
- **Go Deeper:** Standard Pub/Sub is fire-and-forget—if a pod reconnects, it misses deletes until the short L1 TTL expires. `CLIENT TRACKING ON` tracks read keys per connection (or broadcasts prefixes in `BCAST` mode) and pushes invalidations directly from Redis/Valkey. Always bound L1 size (`LRU`/`W-TinyLFU`) to avoid pod OOM. (See [Local, Distributed & Multi-Level Caches](../03-caching/11-local-distributed-and-multi-level-caches.md).)
- **Common Trap:** Using `CLIENT TRACKING` without bounding L1 memory or without a fallback TTL during network blips.
</details>

<details>
<summary>15. [Eviction Policy] "We store both API cache entries and job queues/sessions in the same Redis instance. Suddenly background jobs are vanishing. Why?"</summary>

- **Concise Answer:** Your `maxmemory-policy` is likely `allkeys-lru` or `allkeys-lfu`, so when cache entries fill RAM, Redis silently evicts queue/session keys.
- **Go Deeper:** Never co-locate evictable caches with durable queues, locks, or sessions. Switching to `volatile-lru` is also dangerous: if cache keys lack TTLs (or all TTL keys are evicted), writes hit `OOM` errors. Run **dedicated Redis instances**: `allkeys-lfu` for the cache tier, and `noeviction` + `AOF` + 70% memory alerts for queues/sessions. (See [Eviction Policies](../03-caching/05-eviction-policies.md).)
- **Common Trap:** Assuming Redis `volatile-*` protects queues forever without auditing that every cache key has an `EXPIRE` and headroom remains.
</details>

---

**Navigation:** [Prev: 03 Estimation Drills](./03-back-of-the-envelope-estimation-drills.md) | [Module Index](./README.md) | [Next: 05 Unexpected Traffic Questions](./05-unexpected-traffic-interview-questions.md)
