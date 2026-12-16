# Hot Keys & Big Keys

> Diagnosing and mitigating single-shard saturation when a 100% cache hit rate still takes down your cluster—using Valkey `HOTKEYS`, Redis `OBJECT FREQ`, L1 replication, key splitting, compression, and chunking.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching / Scalability |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md), [Penetration & Avalanche Defences](./09-penetration-and-avalanche-defences.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (Redis 8 / Valkey 9.2 commands documented from official docs; `SDC_BLOCKERS.md`) |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside (Detection & Mitigations)](#3-how-it-works-inside-detection--mitigations)
4. [Worked Math / Estimation](#4-worked-math--estimation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists

Most engineers assume a `99%` cache hit rate means the cache is healthy. **Hot Keys** and **Big Keys** prove otherwise: both cause severe latency spikes and timeouts **on cache hits** because a distributed cache like Redis Cluster maps each key to a **single master shard** running a **single-threaded command loop**.

- **Hot Key:** One key receives extreme QPS (e.g., `100,000 req/s` on a celebrity post or global feature flag), maxing out one shard's CPU while the other 15 shards sit at `5%` CPU.
- **Big Key:** One key holds an oversized payload (e.g., a `2 MB` JSON blob or a `500,000`-element `HASH`/`ZSET`), stalling the shard's event loop during serialization/deletion and saturating its NIC.

---

## 2. Intuition & Mental Model

- **Hot Key:** A 16-lane highway where 15 lanes are empty and 10,000 cars are queued at **Lane 3** because the only tollbooth for "Breaking News" is in Lane 3. Adding more highway lanes (more Redis Cluster shards) does **nothing**—the hash slot still routes every request to Lane 3.
- **Big Key:** One oversized freight truck wedged inside Lane 3's tollbooth—even if only 50 trucks arrive per second, every normal sedan behind it is blocked waiting for the truck to clear.

---

## 3. How It Works Inside (Detection & Mitigations)

```mermaid
flowchart LR
    APP["App Pods (L1 Cache)"] -->|"1. Hot Key: L1 Hit (99%)"| OK["Local Return"]
    APP -->|"2. Miss / Sharded Key: key#0..N"| R1["Redis Shard 1"]
    APP -->|"Sharded Key"| R2["Redis Shard 2..N"]
    APP -->|"3. Big Key: zstd + Chunked"| R3["Chunk 0..K / CDN"]
    MON["Valkey HOTKEYS / Redis OBJECT FREQ"] -.->|"Detects Skew"| APP
```

*Legend: Detection (`MON`) identifies skewed keys. **Hot Keys** are absorbed in-process via L1 replication (`1`) or fanned out across shards via key splitting (`2`). **Big Keys** are shrunk via compression (`zstd`/`lz4`), split into bounded chunks, or offloaded to object storage + CDN (`3`).*

### Detection (Documented from Redis 8 / Valkey 9.2 Docs)

1. **Valkey `HOTKEYS` (`9.2.0+`, BSD-3-Clause):** Valkey added native hot-key tracking (`HOTKEYS` / `HOTKEYS GET`) to report top accessed keys by CPU/network impact without scanning the entire keyspace.
2. **Redis `OBJECT FREQ <key>` (Redis 8, `allkeys-lfu` / `volatile-lfu`):** Reads the 8-bit logarithmic LFU counter (`0`–`255`) for a key; combined with `redis-cli --hotkeys` (which scans keys under LFU) or `--bigkeys` (which samples collection lengths and string byte sizes), operators can pinpoint skewed keys.
3. **Client-Side / Proxy Telemetry:** Count per-prefix or per-key QPS and payload bytes in the application or Envoy/Twemproxy layer—safe even when Redis `maxmemory-policy` is LRU rather than LFU.

### Hot Key Mitigations

- **L1 In-Process Replication:** Cache the top hot keys in each application pod's local memory (`Map` / LRU) with a short TTL (`1–5 s`) or `CLIENT TRACKING` invalidation. `50` pods each serving `2,000 req/s` from RAM means Redis sees only `50` refreshes every few seconds (`~10–50 req/s`).
- **Key Splitting (Sharded Keys / Salted Suffixes):** Duplicate a hot key across `N` shards: write `promo:banner#0` .. `promo:banner#9`, and have readers pick `Math.floor(Math.random() * N)`. For write-heavy **sharded counters**, increment `counter:id#{0..N-1}` and sum all `N` shards on read.
- **Read Replicas:** Route read-only hot-key traffic across `R` Redis read replicas (accepting asynchronous replication lag).
- **Per-Key Rate Limits:** Shed or queue abusive per-key bursts at the gateway before they starve unrelated tenants on the same shard.

### Big Key Mitigations

- **Compression:** Compress payloads `> 1–4 KB` client-side with `lz4` or `zstd` (typical `3x–5x` reduction on JSON), cutting Redis memory and NIC egress simultaneously.
- **Splitting / Pagination:** Break a `5 MB` user feed or `200,000`-item hash into bounded pages/buckets (e.g., `feed:u1:page:0`, `feed:u1:page:1`, `<= 100` items each) or hash-partitioned sub-keys.
- **Pointer + Object Storage / CDN:** Store immutable blobs (`> 100 KB`) in S3/CDN and cache only the metadata + signed URL (`< 1 KB`) in Redis.
- **Async Deletion:** Always use `UNLINK` (and enable `lazyfree-lazy-expire` / `lazyfree-lazy-eviction` in Redis) so freeing a Big Key never blocks the main event loop.

---

## 4. Worked Math / Estimation

1. **Hot Key Saturation vs L1 Replication:**
   - Suppose a single Redis master shard handles `100,000 ops/s` max. A viral key hits `150,000 req/s` -> shard saturates, `p99` jumps from `1 ms` to `> 500 ms`.
   - With `50` app pods holding an **L1 cache (`TTL = 2 s`)**, Redis receives at most `50 / 2 = 25 req/s` for that key—a **`6,000x` reduction** on the Redis shard.
2. **Big Key NIC & Event-Loop Math:**
   - A `2 MB` uncompressed JSON key read at `2,000 req/s` requires `2,000 * 2 MB = 4 GB/s = 32 Gbps` of egress, saturating a `10 Gbps` or `25 Gbps` NIC.
   - Compressing with `zstd` (`4x` -> `500 KB`) and splitting into `10` paginated `50 KB` chunks (reading only page `0` on `90%` of requests) drops egress from `32 Gbps` to `2,000 * 50 KB = 100 MB/s = 0.8 Gbps` (**`40x` bandwidth reduction**).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | Hot Key Behaviour | Big Key Behaviour | Adaptation |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | Single Redis shard easily serves `5,000 req/s`. | `50 KB` payloads cause negligible `< 1 ms` jitter. | Standard Redis Cluster; monitor `--hotkeys` / `HOTKEYS`. |
| **10x (Spike)** | One shard hits `70–100%` CPU; sibling shards idle. | `500 KB–2 MB` values push `p99` > `50 ms` for all keys on shard. | Enable L1 cache (`1–5 s` TTL) for hot keys; compress payloads `> 4 KB`. |
| **100x (Viral Event)** | Shard drops connections; cascade timeouts. | NIC saturates (`> 25 Gbps`); `DEL` or eviction stalls shard for seconds. | Key splitting across `N` shards + read replicas + per-key rate limits; split/offload Big Keys to CDN + `UNLINK`. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Hot Key After Cluster Reshard** | Adding shards does not lower CPU on the hot shard. | Consistent hashing pins `hash(key) % 16384` to one slot/master. | L1 replication or salted key splitting (`key#0..N`). |
| **Big Key OOM / Eviction Storm** | Writing one `10 MB` key evicts thousands of normal keys. | `maxmemory` hit; Redis evicts small keys to fit one huge value. | Cap max value size in client (`<= 100 KB`), compress, or offload to S3/CDN. |
| **Sharded Counter Read Amplification** | Reads slow down as `N` grows (`N = 100` shards). | Reader must `MGET` 100 keys across multiple shards. | Keep `N` modest (`8–16`), or aggregate asynchronously into a single cached summary key. |
| **L1 Stale Window on Hot Key** | Users see `2 s` old config/price after an update. | L1 caches do not receive immediate Redis `SET` updates. | Use Redis `CLIENT TRACKING` push invalidations or accept bounded `1–2 s` staleness. |

---

## 7. Trade-Offs & Alternatives

| Technique | Solves | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **L1 In-Process Cache** | Hot Keys | Zero network hop; infinite horizontal read scaling with pod count. | Eventual consistency (`1–5 s` lag) unless paired with `CLIENT TRACKING`. |
| **Key Splitting (`key#0..N`)** | Hot Keys (Read & Write counters) | Spreads load across all Redis shards; works for writes too. | `N x` memory for replicated reads; `N` fetches to sum sharded counters. |
| **Read Replicas** | Hot Keys (Reads) | No app-code key-salting logic. | Replication lag; extra cluster cost; does not help hot writes. |
| **Compression + Chunking** | Big Keys | Cuts RAM & NIC `3x–40x`; keeps Redis single-thread fast. | CPU cost for `zstd`/`lz4`; multi-key read if full object is needed. |

---

## 8. When to Use (and When NOT to Use)

- **Use L1 replication** when a read-heavy key exceeds ~`10,000–20,000 req/s` on a single shard and `1–5 s` staleness (or `CLIENT TRACKING` invalidation) is acceptable.
- **Use key splitting** for viral **write** counters (likes, views, inventory buckets) where L1 caching cannot help.
- **Do NOT compress tiny keys (`< 512 B`)**—compression headers and CPU overhead cost more than they save.
- **Do NOT use Redis as a blob store**—anything `> 100 KB–1 MB` belongs in object storage/CDN, with only a pointer in Redis.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why doesn't adding more Redis Cluster master shards fix a Hot Key?</summary>

- **Concise Answer:** Redis Cluster routes every key deterministically via `CRC16(key) mod 16384` to **one** hash slot on **one** master shard, so all traffic for that key still hits the same single-threaded node.
- **Go Deeper:** Scaling out shards only helps when traffic is distributed across many keys. To scale a single hot key, you must either absorb reads *before* Redis (L1 in-process cache), spread reads across read replicas, or salt the key (`key#0..N`) so different suffixes hash to different shards.
- **Common Trap:** Answering "enable Redis Cluster auto-sharding"—sharding partitions the *keyspace*, not individual keys.
</details>

<details>
<summary>2. [Intermediate] How do you detect Hot Keys and Big Keys in Valkey vs Redis without blocking production?</summary>

- **Concise Answer:** In **Valkey `9.2+`**, use native `HOTKEYS` / `HOTKEYS GET`; in **Redis**, use `OBJECT FREQ` (under LFU) or `redis-cli --hotkeys` / `--bigkeys` (which use `SCAN` rather than `KEYS *`), or measure key QPS/bytes at the client/proxy layer.
- **Go Deeper:** Never run `KEYS *` in production—it blocks the single-threaded event loop for `O(N)`. Even `redis-cli --bigkeys` issues `SCAN` + `STRLEN`/`HLEN`/`ZCARD` across the keyspace, so run it against a replica or with `-i` sleep throttling during off-peak hours.
- **Common Trap:** Calling `OBJECT FREQ` when `maxmemory-policy` is `allkeys-lru`—Redis returns an error because LFU frequency counters are only maintained under LFU policies (`allkeys-lfu` / `volatile-lfu`).
</details>

<details>
<summary>3. [Intermediate] How do you scale a viral write-heavy counter (e.g., 100,000 likes/sec on one post) in Redis?</summary>

- **Concise Answer:** Use **sharded counters (key splitting)**: split `likes:post1` into `N` keys (`likes:post1#0`..`likes:post1#15`), route each `INCR` to a random suffix, and sum the `N` keys on read.
- **Go Deeper:** Use hash tags only if you *want* them on the same shard (which you do *not* here—you want them on *different* shards!). Cache the summed total in an L1 cache or a separate summary key refreshed every `1 s` so readers do not execute `16` cross-shard `GET`s on every page view.
- **Common Trap:** Putting `{post1}` in curly braces (`likes:{post1}#0`)—Redis Cluster hash tags force all `16` keys back onto the **same** shard, defeating the split!
</details>

<details>
<summary>4. [Advanced] Why can a single Big Key hurt latency for completely unrelated keys on the same Redis shard?</summary>

- **Concise Answer:** Redis executes commands on a single main thread; reading, serializing, or synchronously deleting (`DEL`) a multi-MB key occupies that thread and the NIC, queuing every other client's `1 ms` `GET` behind it.
- **Go Deeper:** Even if the Big Key is only accessed `10` times per second, each `5 ms` stall causes `p99` latency spikes across the entire shard. Mitigate with client-side compression, chunking, `UNLINK` for async deletion, and `lazyfree-lazy-expire yes`.
- **Common Trap:** Assuming a low-QPS Big Key is harmless because it isn't a Hot Key.
</details>

<details>
<summary>5. [Advanced] What happens if you combine Hot Key L1 caching with a naive fixed TTL across 100 pods?</summary>

- **Concise Answer:** If all 100 pods start together and cache the hot key with the exact same L1 TTL, they will all expire together and send 100 simultaneous refreshes to Redis (an L1-synchronized stampede).
- **Go Deeper:** Add `+/-20%` jitter to the L1 TTL and wrap L1 refreshes in per-pod single-flight, or use Redis `CLIENT TRACKING` for push-based invalidation with jittered fallback TTLs.
- **Common Trap:** Treating L1 as a "set and forget" `Map` without eviction bounds (`maxEntries`), which causes Node.js V8 heap OOM on high-cardinality keys.
</details>

---

## 10. Further Reading

- [Valkey 9.2 Documentation (`HOTKEYS`)](https://valkey.io/)
- [Redis `OBJECT FREQ` & Eviction Policies](https://redis.io/docs/latest/operate/oss_and_stack/reference/eviction/)
- [Redis `CLIENT TRACKING`](https://redis.io/docs/latest/commands/client-tracking/)
- [Redis `UNLINK` & Lazy Freeing](https://redis.io/docs/latest/commands/unlink/)

---

**Navigation:** [Prev: Penetration & Avalanche Defences](./09-penetration-and-avalanche-defences.md) | [Module Index](./README.md) | [Next: Local, Distributed & Multi-Level Caches](./11-local-distributed-and-multi-level-caches.md)
