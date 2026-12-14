# System Design Interview Question Bank

> **Target Count:** 65+ graded Q&As + 30 rapid-fire one-liners | **Editorial Importance:** Core

---

## 1. How to Structure Your Answer
1. **Direct Answer First:** State the definition or outcome in 1–2 sentences.
2. **Mechanism:** Explain how it works internally or give a concrete example.
3. **Trade-Offs ("It Depends"):** Name the deciding factors and edge cases.

---

## 2. Rapid-Fire One-Liners

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 1 | Vertical vs. Horizontal scaling? | Vertical upgrades one box (simple, hits hardware limit); horizontal adds stateless boxes (fault-tolerant, needs LB). |
| 2 | What is p99 latency? | The latency threshold below which 99% of requests complete, exposing tail outliers hidden by averages. |
| 3 | What is Little's Law? | $L = \lambda \times W$ (concurrency equals arrival rate times average latency). |
| 4 | Layer 4 vs. Layer 7 LB? | L4 routes on IP/port (fast); L7 inspects HTTP/gRPC headers/paths and terminates TLS. |
| 5 | When to use Least Connections? | When request durations vary widely or connections are long-lived (e.g., WebSockets). |
| 6 | Cache-Aside vs. Write-Through? | Cache-Aside lazy-loads on miss; Write-Through synchronously updates cache + DB on every write. |
| 7 | What is a Cache Stampede? | Many concurrent misses on one expired hot key slamming the DB at once (fix with `singleflight`/mutex). |
| 8 | What is Cache Penetration? | Repeated queries for non-existent keys bypassing the cache (fix with Bloom filter or null caching). |
| 9 | What is a Cache Avalanche? | Mass simultaneous key expiration overloading the DB (fix with random TTL jitter). |
| 10 | Do read replicas scale writes? | No—every replica must replay all primary writes; replicas scale reads and availability. |
| 11 | Why does `hash(key) % N` fail? | Changing $N$ remaps nearly all keys; consistent hashing limits movement to $\sim 1/N$. |
| 12 | What are virtual nodes (vnodes)? | Multiple ring positions per physical node to balance key distribution in consistent hashing. |
| 13 | What does CAP theorem state? | Under a network partition (`P`), a distributed store must choose Consistency (`CP`) or Availability (`AP`). |
| 14 | What does PACELC add to CAP? | Even without partitions (`E`), systems trade off Latency (`L`) vs. Consistency (`C`). |
| 15 | Quorum overlap formula? | $R + W > N$ ensures read and write replica sets share at least one up-to-date node. |
| 16 | At-least-once vs. exactly-once? | Networks default to at-least-once; achieve effectively-once processing using idempotent consumers. |
| 17 | What is the Transactional Outbox? | Writing domain state and an outbox event in the same local DB transaction before publishing to a broker. |
| 18 | What is a Dead Letter Queue (DLQ)? | A quarantine queue for poison-pill messages that fail after max retries. |
| 19 | Kafka ordering guarantee? | Strict FIFO ordering is guaranteed *per partition*, not globally across an entire topic. |
| 20 | Cursor vs. Offset pagination? | Cursor uses an indexed seek ($O(\log N)$, stable); Offset scans/discards rows ($O(N)$, drifts on inserts). |
| 21 | How to make `POST` idempotent? | Require a client-generated `Idempotency-Key` stored atomically with the cached response. |
| 22 | REST vs. gRPC vs. GraphQL? | REST for public cacheable APIs, gRPC for fast internal services, GraphQL for flexible client aggregation. |
| 23 | Token Bucket vs. Leaky Bucket? | Token Bucket allows bursts up to capacity $B$; Leaky Bucket drains at a strictly constant rate. |
| 24 | Fixed Window rate-limiter flaw? | Allows a $2\times$ traffic spike across minute/hour boundaries. |
| 25 | Shortcut for seconds per day? | $86{,}400 \approx 10^5\text{ s/day}$ (drop 5 zeros from daily requests to get avg QPS). |
| 26 | Bytes/s to bits/s conversion? | Multiply by 8 ($1\text{ GB/s} = 8\text{ Gbps}$). |
| 27 | SLI vs. SLO vs. SLA? | SLI = metric, SLO = internal target, SLA = external legal contract with penalties. |
| 28 | Three states of a Circuit Breaker? | Closed (normal), Open (fail fast), Half-Open (probe recovery). |
| 29 | Three pillars of observability? | Metrics (what), Distributed Traces (where), and Logs (why). |
| 30 | News feed fan-out strategy? | Hybrid: push `post_id`s to Redis timelines for normal users, pull/merge celebrities at read time. |

---

## 3. Questions by Topic & Difficulty

### Topic 00: Scalability Basics

<details>
<summary>1. [Basic] What is the difference between vertical scaling and horizontal scaling?</summary>

- **Concise Answer:** Vertical scaling adds CPU, RAM, or faster storage to a single server, while horizontal scaling adds more servers to a pool behind a load balancer. Vertical scaling requires no code changes but hits hardware limits and creates a single point of failure; horizontal scaling offers near-linear growth and fault tolerance.
- **Go Deeper:** Most systems start vertically (especially databases) and scale the stateless application tier horizontally first.
- **Likely Follow-Up:** *Why is horizontal scaling harder for databases?* Answer: Because data must be replicated or sharded across nodes, introducing consistency and cross-node query trade-offs.
- **Common Trap:** Claiming horizontal scaling is always superior even for small workloads.
</details>

<details>
<summary>2. [Basic] Why can throughput increase while individual request latency stays the same?</summary>

- **Concise Answer:** Adding parallel workers (e.g., 10 servers instead of 1) allows 10 requests to execute simultaneously, multiplying throughput by 10x even though each individual request still takes the same 50 ms to finish.
- **Go Deeper:** Conversely, batching increases throughput (fewer network round-trips) while *increasing* individual request latency due to batch wait time.
- **Likely Follow-Up:** *When does latency start rising as throughput increases?* Answer: When utilization nears saturation (e.g., >75% CPU) and queuing delays grow nonlinearly.
- **Common Trap:** Assuming $\text{throughput} = 1 / \text{latency}$ for multi-worker systems.
</details>

<details>
<summary>3. [Basic] Why is p99 latency more important than mean latency?</summary>

- **Concise Answer:** Mean latency hides extreme outliers; if 99% of requests take 10 ms and 1% take 5 seconds, the mean looks fine (~60 ms) while 1 in 100 users suffers terribly. p99 directly captures worst-case tail behavior.
- **Go Deeper:** Power users with large datasets often hit the p99 tail disproportionately, and microservice fan-out multiplies p99 exposure.
- **Likely Follow-Up:** *Can you average p99 values across 5 servers?* Answer: No—percentiles are non-additive; you must merge latency histograms.
- **Common Trap:** Alerting only on average response time.
</details>

<details>
<summary>4. [Intermediate] How does Little's Law ($L = \lambda W$) warn of cascading failures?</summary>

- **Concise Answer:** Little's Law states that concurrent in-flight requests ($L$) equal arrival rate ($\lambda$) times average latency ($W$). If a slow database increases $W$ by 10x while traffic $\lambda$ stays constant, $L$ jumps 10x—exhausting thread pools, memory, and connections.
- **Go Deeper:** Bounding concurrency with timeouts and bulkheads caps $L$ before the server runs out of memory.
- **Likely Follow-Up:** *What happens if $\lambda$ exceeds max service rate?* Answer: Queues grow unboundedly unless load shedding drops excess requests.
- **Common Trap:** Sizing thread pools only for healthy latency.
</details>

<details>
<summary>5. [Intermediate] What makes a service stateless, and why does it enable elasticity?</summary>

- **Concise Answer:** A stateless service keeps no client session data in local process RAM between requests, externalizing state to Redis, a DB, or signed JWTs. Any instance can serve any request, allowing autoscalers to add or terminate instances cleanly.
- **Go Deeper:** Graceful shutdown (connection draining) is still needed when scaling down so in-flight requests finish.
- **Likely Follow-Up:** *How do WebSocket servers scale if they hold open TCP connections?* Answer: They are stateful at the connection layer and use a pub/sub broker (like Redis Pub/Sub) to route messages across gateway nodes.
- **Common Trap:** Confusing "stateless app tier" with "system has no database."
</details>

<details>
<summary>6. [Advanced] Explain tail latency amplification and how hedged requests mitigate it.</summary>

- **Concise Answer:** When one request fans out to $N$ parallel RPCs, the slowest response determines total latency, raising the chance of hitting a p99 delay to $1 - 0.99^N$. Hedged requests send a duplicate request to a second replica if the first hasn't answered by p95, cutting tail latency dramatically.
- **Go Deeper:** Hedge requests should be capped (e.g., max 5% extra traffic) and disabled during global overload so they don't amplify a brownout.
- **Likely Follow-Up:** *What is a simpler alternative to hedging?* Answer: Aggressive timeouts with cached/degraded fallbacks for non-critical branches.
- **Common Trap:** Enabling unlimited retries/hedging without circuit breakers during a cluster-wide slowdown.
</details>

---

### Topic 01: Load Balancing

<details>
<summary>7. [Basic] What is the difference between Layer 4 and Layer 7 load balancers?</summary>

- **Concise Answer:** L4 load balancers route TCP/UDP packets using only IP and port without inspecting payloads. L7 load balancers terminate connections, parse HTTP/gRPC headers, URLs, and cookies, and route based on application content.
- **Go Deeper:** L7 supports TLS termination, canary header routing, and HTTP/2 multiplexing, whereas L4 achieves higher raw packet throughput with lower CPU overhead.
- **Likely Follow-Up:** *Can L4 handle HTTPS?* Answer: Yes, via TCP passthrough (the backend terminates TLS).
- **Common Trap:** Thinking L7 is always better—L4 is often paired in front of L7 proxies at massive scale.
</details>

<details>
<summary>8. [Basic] Why is DNS Round Robin insufficient on its own for load balancing?</summary>

- **Concise Answer:** DNS records are cached by ISPs, OSes, and browsers, often ignoring short TTLs. If a backend crashes, clients keep sending traffic to the dead IP until caches expire, and DNS has no visibility into server load.
- **Go Deeper:** Use GeoDNS to route users to the nearest regional VIP, and use L4/L7 LBs inside each region for fast health-checked failover.
- **Likely Follow-Up:** *How does BGP Anycast improve global edge routing?* Answer: Multiple PoPs advertise the same IP; BGP routes packets to the topologically closest healthy edge.
- **Common Trap:** Assuming a 1-second DNS TTL guarantees 1-second failover.
</details>

<details>
<summary>9. [Intermediate] Compare Round Robin, Least Connections, and Consistent Hashing routing.</summary>

- **Concise Answer:** Round Robin cycles evenly (best for uniform requests); Least Connections routes to the server with fewest active requests (best for variable-duration or long-lived requests); Consistent Hashing maps a key (like `user_id`) to a specific backend (best for local cache affinity).
- **Go Deeper:** Power of Two Choices (P2C) samples two random nodes and picks the one with fewer connections, scaling well across distributed LB fleets.
- **Likely Follow-Up:** *What trap exists with Least Connections?* Answer: A broken node returning `500` in 1 ms has ~0 active connections and attracts all traffic unless health checks evict it.
- **Common Trap:** Using IP Hash for mobile clients whose IPs change across cell towers.
</details>

<details>
<summary>10. [Intermediate] How do you prevent the load balancer from becoming a Single Point of Failure?</summary>

- **Concise Answer:** Deploy redundant LBs in Active-Passive pairs (VRRP/Keepalived floating VIP) or Active-Active clusters behind ECMP switches, BGP Anycast, or multi-AZ cloud load balancers.
- **Go Deeper:** Active-Active LBs share connection state or use consistent 5-tuple hashing so asymmetric routing doesn't break TCP flows.
- **Likely Follow-Up:** *What is connection draining?* Answer: Stopping new traffic to a retiring backend while letting active requests finish before termination.
- **Common Trap:** Putting a single HAProxy/NGINX instance in one Availability Zone.
</details>

<details>
<summary>11. [Intermediate] What are the downsides of sticky sessions (session affinity)?</summary>

- **Concise Answer:** Sticky sessions pin a user to one backend, causing uneven load distribution, losing user state if that server crashes, and preventing smooth autoscaling or rolling restarts.
- **Go Deeper:** Externalize session state to Redis or use stateless JWTs instead.
- **Likely Follow-Up:** *When is soft affinity acceptable?* Answer: For large in-memory read caches where missing a node simply falls back to DB.
- **Common Trap:** Using sticky sessions as a crutch instead of making the app tier stateless.
</details>

<details>
<summary>12. [Advanced] Why does L4 load balancing fail for gRPC, and how do you fix it?</summary>

- **Concise Answer:** gRPC uses HTTP/2, multiplexing all RPCs over a single persistent TCP connection. An L4 LB only balances at connection setup, pinning every RPC on that connection to one backend server. Fix it with an L7 proxy (Envoy) or client-side load balancing.
- **Go Deeper:** Envoy terminates client HTTP/2 and spreads individual gRPC streams across a pool of backend HTTP/2 connections.
- **Likely Follow-Up:** *Trade-off of client-side LB?* Answer: Zero proxy hop, but requires service discovery and LB logic in every client SDK.
- **Common Trap:** Deploying gRPC behind AWS NLB (L4) and wondering why 1 pod is at 100% CPU while 9 pods are idle.
</details>

---

### Topic 02: Caching

<details>
<summary>13. [Basic] Compare Cache-Aside, Write-Through, and Write-Behind.</summary>

- **Concise Answer:** Cache-Aside reads cache then DB on miss; Write-Through writes synchronously to cache and DB; Write-Behind writes to cache and flushes asynchronously to DB. Cache-Aside is resilient and lazy; Write-Through is consistent; Write-Behind is fastest for writes but risks data loss.
- **Go Deeper:** Write-Behind is ideal for counters/analytics; Cache-Aside is the default for general web apps.
- **Likely Follow-Up:** *In Cache-Aside, should writes update or delete the cache?* Answer: Delete (invalidate) to avoid race-condition stale writes and caching unread data.
- **Common Trap:** Using Write-Behind for durable financial balances.
</details>

<details>
<summary>14. [Basic] When does LFU outperform LRU eviction?</summary>

- **Concise Answer:** LFU (Least Frequently Used) evicts items with the lowest access count, protecting long-term hot keys from being flushed out by a one-time batch scan that would pollute an LRU (Least Recently Used) cache.
- **Go Deeper:** Modern caches like Caffeine use W-TinyLFU to combine recency and frequency with tiny memory overhead.
- **Likely Follow-Up:** *How does Redis implement LRU?* Answer: Approximated LRU via random key sampling to save pointer memory.
- **Common Trap:** Confusing TTL expiration with capacity-based eviction.
</details>

<details>
<summary>15. [Intermediate] How do you prevent a Cache Stampede on a hot key?</summary>

- **Concise Answer:** Use request coalescing (`singleflight` / short-TTL distributed mutex) so only one request recomputes the DB query on a miss while others wait, or refresh hot keys proactively before TTL expiry.
- **Go Deeper:** Probabilistic early expiration (XFetch) triggers background refresh with rising probability as TTL nears zero.
- **Likely Follow-Up:** *What if the lock-holder crashes?* Answer: Always attach a short lease TTL to the mutex key.
- **Common Trap:** Increasing TTL from 5m to 60m and thinking stampedes are solved.
</details>

<details>
<summary>16. [Intermediate] Explain Cache Penetration vs. Cache Avalanche and their fixes.</summary>

- **Concise Answer:** Penetration is repeated queries for non-existent keys bypassing the cache (fix with Bloom filters or short-TTL `null` caching). Avalanche is many keys expiring at once or a cache crash slamming the DB (fix with random TTL jitter and circuit breakers).
- **Go Deeper:** Always pair negative (`null`) caching with short TTLs so newly created records appear promptly.
- **Likely Follow-Up:** *What is the false-positive trade-off of a Bloom filter?* Answer: False positives only cause an unnecessary DB check; false negatives never happen.
- **Common Trap:** Using fixed midnight-aligned TTLs for bulk-loaded data.
</details>

<details>
<summary>17. [Intermediate] How do you solve the "hot key" problem in a sharded Redis cluster?</summary>

- **Concise Answer:** Add a short-lived local in-process cache (L1) on app servers for the top 0.1% hottest keys, or replicate the hot key across $N$ shards using randomized suffixes (`key#1..N`) on reads.
- **Go Deeper:** L1 caching with a 1–5s TTL absorbs 99% of network calls to the overloaded Redis shard.
- **Likely Follow-Up:** *How do you invalidate L1 caches across 100 app servers?* Answer: Keep L1 TTL very short (1–3s) or broadcast invalidations via Redis Pub/Sub.
- **Common Trap:** Adding more Redis shards—a single key still hashes to only one shard.
</details>

<details>
<summary>18. [Advanced] Compare Redis and Memcached for system design.</summary>

- **Concise Answer:** Memcached is multi-threaded, simple, and memory-efficient for pure key-value strings. Redis is single-threaded for command execution and offers rich data structures (Sorted Sets, Lists, Hashes), Lua scripting, and optional persistence.
- **Go Deeper:** Redis's atomic Lua scripts and Sorted Sets make it essential for rate limiters, leaderboards, and sliding windows.
- **Likely Follow-Up:** *How does Redis scale across CPU cores?* Answer: Run multiple shards (Redis Cluster), each pinned to a core.
- **Common Trap:** Treating Redis as a 100% durable primary RDBMS without understanding AOF `fsync` trade-offs.
</details>

---

### Topic 03: Databases at Scale

<details>
<summary>19. [Basic] What is the difference between replication and sharding?</summary>

- **Concise Answer:** Replication copies the same data to multiple nodes (read replicas) to scale reads and high availability. Sharding splits different rows across independent database nodes to scale writes and total storage.
- **Go Deeper:** Production sharded clusters replicate *each* shard into a primary-replica set for HA.
- **Likely Follow-Up:** *Which comes first?* Answer: Optimize queries + cache + vertical scale + read replicas before sharding.
- **Common Trap:** Claiming read replicas scale write throughput.
</details>

<details>
<summary>20. [Basic] How do you guarantee "read-your-own-writes" with async read replicas?</summary>

- **Concise Answer:** Route a user's reads to the primary for a short window (e.g., 2–5s) after they perform a write, or pass the write's WAL/LSN position so the app only reads from replicas that have caught up to that LSN.
- **Go Deeper:** Returning the updated entity directly in the write HTTP response also avoids an immediate stale re-fetch.
- **Likely Follow-Up:** *Why not use synchronous replication everywhere?* Answer: It increases write latency and blocks writes if any replica goes down.
- **Common Trap:** Routing *all* reads to the primary, negating read replicas.
</details>

<details>
<summary>21. [Intermediate] What properties define a good shard key?</summary>

- **Concise Answer:** High cardinality, even write/read distribution (no hotspots), and alignment with the most frequent query patterns so queries hit a single shard rather than scattering across all shards.
- **Go Deeper:** `tenant_id` or `user_id` are common choices; `created_at` is bad because all writes hit the newest shard.
- **Likely Follow-Up:** *How do you handle a celebrity `user_id` hot shard?* Answer: Cache reads heavily or sub-shard hot keys with a random salt.
- **Common Trap:** Sharding by `country` or `timestamp` without checking skew.
</details>

<details>
<summary>22. [Intermediate] How does consistent hashing minimize resharding pain?</summary>

- **Concise Answer:** By placing both shards (via virtual nodes) and keys on a circular hash ring, adding or removing a shard only transfers keys from its immediate clockwise neighbor (~$1/N$ of total keys) instead of remapping nearly 100% of keys like `hash % N`.
- **Go Deeper:** Virtual nodes (100–200 per physical server) prevent uneven ring segments and support heterogeneous hardware weights.
- **Likely Follow-Up:** *Does consistent hashing support range queries?* Answer: No, hashing scatters adjacent keys around the ring.
- **Common Trap:** Forgetting virtual nodes when explaining consistent hashing.
</details>

<details>
<summary>23. [Intermediate] How do you support secondary-index lookups in a sharded database?</summary>

- **Concise Answer:** Either scatter-gather across all shards (slow), denormalize/embed the shard key inside the secondary ID, or maintain an asynchronous global secondary index / Elasticsearch index via CDC.
- **Go Deeper:** Embedding `shard_id` in generated IDs (e.g., Snowflake-style) lets you route `GET /orders/{order_id}` directly to the right shard in 1 hop.
- **Likely Follow-Up:** *Why is `OFFSET 10000 LIMIT 20` terrible across shards?* Answer: Every shard must sort and return 10,020 rows to the coordinator.
- **Common Trap:** Assuming SQL joins work seamlessly across shards.
</details>

<details>
<summary>24. [Advanced] What is split-brain in database failover and how is it prevented?</summary>

- **Concise Answer:** Split-brain happens when a network partition causes a replica to promote itself to primary while the old primary is still accepting writes, creating divergent histories. It is prevented via majority quorum consensus (Raft/Paxos on odd node counts) and fencing tokens/STONITH.
- **Go Deeper:** Fencing tokens increase monotonically with each leader term so storage rejects stale writes from a deposed leader.
- **Likely Follow-Up:** *Why use 3 or 5 consensus nodes instead of 2 or 4?* Answer: Even counts can split 50/50 with no strict majority.
- **Common Trap:** Relying on simple heartbeat timeouts without quorum or fencing.
</details>

---

### Topic 04: CAP Theorem & Consistency

<details>
<summary>25. [Basic] Explain the CAP theorem and why "CA" isn't realistic in distributed systems.</summary>

- **Concise Answer:** CAP says a distributed store can guarantee at most two of Consistency (linearizability), Availability, and Partition Tolerance. Because network partitions (`P`) are inevitable in real networks, systems must choose CP (block minority during partition) or AP (serve potentially stale data during partition).
- **Go Deeper:** A single-node DB is "CA" only because it isn't distributed across a network.
- **Likely Follow-Up:** *Is CAP's "C" the same as ACID's "C"?* Answer: No—CAP C is linearizability; ACID C is schema/invariant validity.
- **Common Trap:** Claiming a distributed database is "CA."
</details>

<details>
<summary>26. [Basic] Strong consistency vs. Eventual consistency: when to choose each?</summary>

- **Concise Answer:** Choose strong consistency (linearizability) when stale reads cause correctness bugs (bank balances, seat inventory, auth permissions). Choose eventual consistency when availability and low latency matter more than instant freshness (social feeds, likes, analytics).
- **Go Deeper:** Many systems use eventual consistency globally while giving users "read-your-own-writes" for their own session.
- **Likely Follow-Up:** *Does eventual consistency mean data can be lost?* Answer: No, it means replicas converge asynchronously once writes stop.
- **Common Trap:** Over-using strong consistency for non-critical counters and hurting latency.
</details>

<details>
<summary>27. [Intermediate] What is PACELC and why does it matter?</summary>

- **Concise Answer:** PACELC states: if there is a Partition (`P`), choose `A` vs. `C`; **Else** (`E`, normal operation), choose Latency (`L`) vs. Consistency (`C`). It captures the everyday cost of waiting for cross-node replication even when the network is healthy.
- **Go Deeper:** Cassandra/DynamoDB are `PA/EL`; Spanner/etcd are `PC/EC`.
- **Likely Follow-Up:** *Why is Spanner `PC/EC`?* Answer: Every write pays Paxos consensus latency across replicas even without partitions.
- **Common Trap:** Discussing CAP as if partitions are the only time consistency costs latency.
</details>

<details>
<summary>28. [Intermediate] Explain quorum reads and writes ($R + W > N$).</summary>

- **Concise Answer:** With $N$ replicas, if writes wait for $W$ acks and reads query $R$ nodes, setting $R + W > N$ guarantees at least one node in the read set holds the latest write.
- **Go Deeper:** For $N=3$, $W=2, R=2$ tolerates 1 node failure for both reads and writes; $W=3, R=1$ optimizes read speed at the cost of write availability.
- **Likely Follow-Up:** *Does $R + W > N$ guarantee linearizability alone?* Answer: Not during concurrent writes unless paired with read repair/versioning.
- **Common Trap:** Setting $W=1, R=1$ on $N=3$ and expecting strong consistency.
</details>

<details>
<summary>29. [Intermediate] How do AP systems resolve conflicting concurrent writes?</summary>

- **Concise Answer:** Using Last-Write-Wins (LWW) timestamps, Vector Clocks (tracking causality and returning siblings for client merge), or CRDTs (Conflict-free Replicated Data Types) that merge deterministically.
- **Go Deeper:** LWW is simple (Cassandra) but can silently drop writes under NTP clock skew; CRDTs work great for distributed counters and sets.
- **Likely Follow-Up:** *What is a Sloppy Quorum / Hinted Handoff?* Answer: Writing to a temporary fallback node during a partition and handing data back once the home node recovers.
- **Common Trap:** Trusting unsynchronized wall clocks for financial conflict resolution.
</details>

<details>
<summary>30. [Advanced] What is Causal Consistency and why is it special?</summary>

- **Concise Answer:** Causal consistency guarantees that causally linked operations (e.g., posting a question and its answer) appear in order to all nodes, while unrelated concurrent writes can appear in any order. It is the strongest consistency model achievable alongside high availability during partitions.
- **Go Deeper:** Implemented via Lamport/vector timestamps or session causality tokens.
- **Likely Follow-Up:** *Is linearizability stronger than causal consistency?* Answer: Yes, strictly stronger.
- **Common Trap:** Confusing causal consistency with sequential consistency (which enforces a single global order for *all* operations).
</details>

---

### Topic 05: Message Queues & Async Processing

<details>
<summary>31. [Basic] Point-to-Point Queue vs. Pub/Sub: what's the difference?</summary>

- **Concise Answer:** In Point-to-Point (work queue), each message is consumed by *one* worker in a pool. In Pub/Sub, each published event is delivered to *multiple* independent subscriber groups (e.g., billing, email, analytics).
- **Go Deeper:** Kafka supports both: multiple consumer groups give Pub/Sub, while consumers *within* one group share partitions like a work queue.
- **Likely Follow-Up:** *When do you use async queues over sync HTTP?* Answer: Slow tasks, traffic spike smoothing, decoupling, and multi-service fan-out.
- **Common Trap:** Using a single work queue when two different microservices both need the same event.
</details>

<details>
<summary>32. [Basic] What is a Dead Letter Queue (DLQ) and how should it be operated?</summary>

- **Concise Answer:** A DLQ stores messages that repeatedly fail processing after max retries, preventing poison-pill messages from blocking healthy traffic. In production, DLQs must have alerting and a replay mechanism after bug fixes.
- **Go Deeper:** Always retry transient errors with exponential backoff before sending to the DLQ.
- **Likely Follow-Up:** *What causes a poison pill?* Answer: Malformed schemas, unexpected nulls, or downstream permanent `4xx` rejections.
- **Common Trap:** Letting a DLQ silently fill up with no alerts or replay tooling.
</details>

<details>
<summary>33. [Intermediate] Explain the Transactional Outbox pattern.</summary>

- **Concise Answer:** To avoid the dual-write bug (DB commit succeeds, Kafka publish fails), write both the domain row and an `outbox` event row in the *same* local ACID DB transaction. A separate relay or Debezium CDC tails the outbox and publishes to the broker.
- **Go Deeper:** Because the relay uses at-least-once delivery, downstream consumers still deduplicate by `event_id`.
- **Likely Follow-Up:** *Polling outbox vs. CDC (Debezium)?* Answer: Polling is simpler to start; CDC reads the WAL with lower latency and less DB query load.
- **Common Trap:** Calling `kafka.send()` inside the DB transaction before `COMMIT`.
</details>

<details>
<summary>34. [Intermediate] How do you achieve "effectively-once" processing with at-least-once delivery?</summary>

- **Concise Answer:** Make consumers **idempotent** by recording processed `message_id`s in a unique-constrained table or Redis set atomically alongside the business state update, safely ignoring duplicate deliveries.
- **Go Deeper:** Network timeouts on `ACK` make at-least-once unavoidable in distributed messaging.
- **Likely Follow-Up:** *Does Kafka's EOS cover external HTTP/DB calls?* Answer: No, Kafka EOS only covers Kafka-to-Kafka streams.
- **Common Trap:** Assuming a broker flag eliminates the need for idempotent consumer logic.
</details>

<details>
<summary>35. [Intermediate] How does Kafka scale throughput while preserving message order?</summary>

- **Concise Answer:** Kafka splits topics into partitions and guarantees strict FIFO ordering *within each partition*. Setting a partition key (like `order_id`) keeps related events ordered while allowing different keys to process in parallel across partitions.
- **Go Deeper:** Max consumer parallelism in a group equals the number of partitions.
- **Likely Follow-Up:** *What if one partition key gets 50% of traffic?* Answer: That single partition bottlenecks; split the key or drop ordering if not strictly needed.
- **Common Trap:** Believing Kafka guarantees global ordering across an entire multi-partition topic.
</details>

<details>
<summary>36. [Advanced] What is backpressure and how do pull-based queues handle it?</summary>

- **Concise Answer:** Backpressure prevents fast producers from overwhelming slow consumers. Pull-based consumers (Kafka, SQS) naturally apply backpressure by fetching only as many messages as their worker pool can handle (`max.poll.records`), letting the broker buffer excess on disk.
- **Go Deeper:** Monitor **consumer lag** to trigger worker autoscaling, and tune `max.poll.interval.ms` to avoid rebalance storms during slow batches.
- **Likely Follow-Up:** *What happens if a push-based consumer has no backpressure?* Answer: In-memory buffers overflow and trigger OOM kills.
- **Common Trap:** Pulling 10,000 messages into an unbounded in-memory queue inside the consumer process.
</details>

---

### Topic 06: API Design Basics

<details>
<summary>37. [Basic] When would you choose REST vs. gRPC vs. GraphQL?</summary>

- **Concise Answer:** Use REST for public, cacheable CRUD APIs; gRPC for low-latency, strongly typed internal microservices and streaming; GraphQL for mobile/web BFFs needing flexible multi-entity queries without over-fetching.
- **Go Deeper:** Many systems expose REST/GraphQL at the API Gateway and translate to gRPC internally.
- **Likely Follow-Up:** *Why isn't gRPC used directly in browsers?* Answer: Browsers lack low-level HTTP/2 framing control, requiring a gRPC-Web proxy.
- **Common Trap:** Using GraphQL for simple file-upload or cache-heavy public endpoints where HTTP caching shines.
</details>

<details>
<summary>38. [Basic] Why is cursor pagination preferred over offset pagination?</summary>

- **Concise Answer:** Offset pagination (`OFFSET 50000`) scans and discards skipped rows ($O(N)$) and shifts items when new rows are inserted. Cursor pagination (`WHERE (ts, id) < cursor LIMIT 20`) uses an index seek ($O(\log N)$) and stays stable under concurrent writes.
- **Go Deeper:** Always include a unique tie-breaker column (like `id`) in the cursor when sorting by timestamps.
- **Likely Follow-Up:** *When is offset pagination still okay?* Answer: Small admin tables (<10K rows) needing "jump to page 5" UIs.
- **Common Trap:** Using `OFFSET` for infinite-scroll social feeds.
</details>

<details>
<summary>39. [Intermediate] How do you implement idempotency for a `POST /payments` API?</summary>

- **Concise Answer:** Require a client `Idempotency-Key` UUID header. Atomically lock/store `(user_id, key)` in Redis/DB: if new, execute and save the response; if already completed, return the saved response without charging again.
- **Go Deeper:** Return `409` if an identical key is currently `IN_PROGRESS`, and `422` if reused with a different request payload hash.
- **Likely Follow-Up:** *How long should keys be retained?* Answer: 24–48 hours with TTL/cleanup.
- **Common Trap:** Checking the idempotency table *without* an atomic lock/unique constraint.
</details>

<details>
<summary>40. [Intermediate] How do you evolve an API without breaking old mobile app versions?</summary>

- **Concise Answer:** Prefer additive, backward-compatible changes (new optional fields, never renaming/deleting existing ones). For true breaking changes, version via URL (`/v2/`) or headers and deprecate old versions only after telemetry confirms clients upgraded.
- **Go Deeper:** In Protobuf, never reuse field tag numbers.
- **Likely Follow-Up:** *How does GraphQL handle evolution?* Answer: Additive fields + `@deprecated` directives instead of `/v2/` endpoints.
- **Common Trap:** Renaming a JSON field in place and breaking un-updated mobile apps.
</details>

<details>
<summary>41. [Intermediate] How do you prevent the N+1 query problem and DoS queries in GraphQL?</summary>

- **Concise Answer:** Use `DataLoader` to batch per-request child lookups into `WHERE id IN (...)` queries, and enforce query depth limits, complexity/cost budgets, and timeouts to block malicious nested queries.
- **Go Deeper:** Persisted queries (allowlisting pre-approved query hashes) also eliminate arbitrary ad-hoc query abuse in production.
- **Likely Follow-Up:** *Should DataLoader cache across different users' requests?* Answer: No, scope DataLoader per-request to avoid data leaks and staleness.
- **Common Trap:** Exposing an unbounded `/graphql` endpoint directly to the public internet.
</details>

<details>
<summary>42. [Advanced] What is HTTP/2 head-of-line blocking, and how does HTTP/3 fix it?</summary>

- **Concise Answer:** HTTP/2 multiplexes streams over one TCP connection, eliminating HTTP-level blocking—but a single dropped TCP packet stalls *all* streams in the kernel until retransmitted. HTTP/3 runs over QUIC (UDP), giving each stream independent packet loss recovery.
- **Go Deeper:** QUIC also merges TLS 1.3 into the transport handshake for faster 1-RTT/0-RTT connection setup.
- **Likely Follow-Up:** *Why do mobile apps benefit most from HTTP/3?* Answer: QUIC connection IDs survive Wi-Fi-to-cellular IP switches without dropping connections.
- **Common Trap:** Claiming HTTP/2 has zero head-of-line blocking.
</details>

---

### Topic 07: Rate Limiting

<details>
<summary>43. [Basic] Compare Token Bucket vs. Leaky Bucket.</summary>

- **Concise Answer:** Token Bucket refills at rate $r$ up to capacity $B$, allowing short bursts up to $B$. Leaky Bucket queues requests and drains at a strict constant rate $r$, smoothing all bursts.
- **Go Deeper:** Token Bucket needs only $O(1)$ memory per user (`tokens`, `last_ts`) via lazy refill calculation.
- **Likely Follow-Up:** *Which is better for a public REST API?* Answer: Token Bucket, because real user traffic is naturally bursty.
- **Common Trap:** Thinking Token Bucket requires a background timer per user.
</details>

<details>
<summary>44. [Basic] Why does Fixed Window rate limiting suffer from boundary spikes?</summary>

- **Concise Answer:** Because counters reset at fixed intervals (e.g., `:00`), a client can send 100% of their quota at `12:00:59` and another 100% at `12:01:01`, achieving $2\times$ the limit in 2 seconds.
- **Go Deeper:** Sliding Window Counter fixes this in $O(1)$ memory using a weighted average of the previous and current windows.
- **Likely Follow-Up:** *Why not Sliding Window Log everywhere?* Answer: Storing every timestamp costs $O(\text{limit})$ RAM per user.
- **Common Trap:** Using Fixed Window for strict anti-brute-force login limits.
</details>

<details>
<summary>45. [Intermediate] How do you make a distributed Redis rate limiter race-free?</summary>

- **Concise Answer:** Execute the read-refill-decrement logic inside a single **Redis Lua script** (or atomic `INCR`+`EXPIRE`), because Redis runs Lua scripts atomically without interleaving concurrent gateway calls.
- **Go Deeper:** Avoid distributed locks (`Redlock`) on the hot API path—one Lua round-trip takes <1 ms.
- **Likely Follow-Up:** *How do you scale past one Redis shard?* Answer: Partition keys across Redis Cluster by `user_id` or `IP`.
- **Common Trap:** Doing `GET` in app code, checking the limit, and then `SET`—classic TOCTOU race.
</details>

<details>
<summary>46. [Intermediate] Fail-open vs. fail-closed when the rate limiter's Redis fails?</summary>

- **Concise Answer:** Most consumer APIs **fail open** (allow traffic + alert) so a Redis blip doesn't take down the entire product, optionally falling back to a coarse local in-memory limiter on each gateway. High-risk endpoints (OTP/SMS/payments) may **fail closed**.
- **Go Deeper:** Always put a 3–5 ms timeout on the Redis call so a hanging Redis never stalls all API threads.
- **Likely Follow-Up:** *What headers should a `429` response include?* Answer: `Retry-After`, `X-RateLimit-Limit`, and `X-RateLimit-Remaining`.
- **Common Trap:** Letting Redis network timeouts block API gateways for 30 seconds.
</details>

<details>
<summary>47. [Intermediate] Should you rate limit by IP, User ID, or API Key?</summary>

- **Concise Answer:** Rate limit unauthenticated routes (login, signup) by **IP** (with WAF/subnet rules), and authenticated routes by **User ID or API Key** so users behind a shared corporate/mobile NAT don't block each other.
- **Go Deeper:** Layer both: coarse IP/DDoS protection at the CDN edge + fine per-tenant quotas at the API Gateway.
- **Likely Follow-Up:** *How do you handle varying endpoint costs?* Answer: Weighted Token Bucket (e.g., 1 token for `GET`, 50 tokens for CSV export).
- **Common Trap:** Rate limiting an enterprise SaaS API solely by IP.
</details>

<details>
<summary>48. [Advanced] How do you scale a rate limiter to millions of RPS without hitting Redis on every request?</summary>

- **Concise Answer:** Buffer increments locally in gateway RAM and sync batches to Redis every 100–500 ms, and cache already-blocked client keys locally in memory until their `Retry-After` expires so abusive floods are dropped in nanoseconds.
- **Go Deeper:** The trade-off is a tiny temporary over-admission window during the batch sync interval.
- **Likely Follow-Up:** *When is local buffering unacceptable?* Answer: Strict financial/security quotas where even 1% over-admission is forbidden.
- **Common Trap:** Sending every packet of a 1M RPS bot attack to Redis.
</details>

---

### Topic 08: Back-of-the-Envelope Estimation

<details>
<summary>49. [Basic] What is the quickest way to convert daily requests to QPS?</summary>

- **Concise Answer:** Approximate $86{,}400\text{ seconds/day} \approx 10^5$ and drop 5 zeros from the daily request count (e.g., $500\text{M}/10^5 = 5{,}000\text{ avg QPS}$), then multiply by 2x–5x for peak QPS.
- **Go Deeper:** Always state your peak factor explicitly in interviews.
- **Likely Follow-Up:** *How many seconds in a year?* Answer: $\approx 3.15 \times 10^7$ (or $\sim 3.65 \times 10^7$ using $10^5 \times 365$).
- **Common Trap:** Confusing $10^6$ (million) and $10^9$ (billion) in mental division.
</details>

<details>
<summary>50. [Basic] Why must you multiply Bytes/s by 8 when sizing network bandwidth?</summary>

- **Concise Answer:** Storage/payloads are in **Bytes**, while network links (NICs, cloud egress) are rated in **bits/sec** (Mbps, Gbps). $1\text{ GB/s} = 8\text{ Gbps}$.
- **Go Deeper:** Also leave ~20% margin for TCP/IP/TLS framing overhead.
- **Likely Follow-Up:** *What happens if a 10 Gbps NIC is saturated?* Answer: Packet queuing spikes p99 latency even with low CPU.
- **Common Trap:** Comparing 2 GB/s payload traffic directly against a 10 Gbps link without multiplying by 8 (it's 16 Gbps—overloaded!).
</details>

<details>
<summary>51. [Intermediate] How do you size Redis RAM for a read-heavy service?</summary>

- **Concise Answer:** Use the 80/20 rule: size RAM for ~20% of the *daily active* read dataset (not 5-year cold archives), add ~50–100 bytes per key for Redis metadata overhead, and add 25% memory headroom.
- **Go Deeper:** If 20M daily items at 1 KB = 20 GB, provision ~25–30 GB usable RAM (plus replicas for HA).
- **Likely Follow-Up:** *What if access is completely uniform (no hot set)?* Answer: Caching becomes less effective; focus on DB read replicas and SSDs.
- **Common Trap:** Sizing Redis to hold 100% of 5 years of historical data.
</details>

<details>
<summary>52. [Intermediate] What multipliers convert raw DB row size into actual provisioned disk?</summary>

- **Concise Answer:** Add B-tree/secondary indexes (+20–40%), WAL/compaction overhead (+20%), replication factor (typically 3x), and 25–30% disk headroom—meaning provisioned disk is often 4x–5x raw data size.
- **Go Deeper:** Never run SSDs at >80% capacity due to write amplification and compaction spikes.
- **Likely Follow-Up:** *Does S3 require you to multiply by 3x?* Answer: No, S3 handles durability replication transparently in its pricing/capacity.
- **Common Trap:** Provisioning exact raw row bytes of disk.
</details>

<details>
<summary>53. [Intermediate] Estimate QPS and 5-year storage for 50M DAU posting 2 tweets/day (avg 300B), reading 50 tweets/day.</summary>

- **Concise Answer:** Writes: $10^8/\text{day} \div 10^5 = 1{,}000\text{ avg QPS}$ (~3K peak). Reads: $2.5\times 10^9/\text{day} \div 10^5 = 25{,}000\text{ avg QPS}$ (~75K peak). 5-year text storage: $10^8 \times 300\text{ B} \times 1{,}825 \approx 55\text{ TB}$ raw.
- **Go Deeper:** 55 TB raw text needs DB sharding; 75K peak read QPS requires Redis timeline caching.
- **Likely Follow-Up:** *What if 10% of tweets include a 1 MB image?* Answer: $10^7 \times 1\text{ MB/day} = 10\text{ TB/day} \approx 18\text{ PB}$ over 5 years -> S3 + CDN!
- **Common Trap:** Storing media blobs in the sharded SQL database.
</details>

<details>
<summary>54. [Advanced] When do back-of-the-envelope averages fail?</summary>

- **Concise Answer:** Averages fail under extreme key skew (one viral celebrity generating 80% of load), synchronized micro-bursts (flash sales / top-of-hour crons), and write fan-out amplification.
- **Go Deeper:** Always sanity-check the *worst-case single-second* and *worst-case hot-key* load.
- **Likely Follow-Up:** *How do you protect against 50x 1-second flash-sale bursts?* Answer: Edge CDN, rate limiting, and async queues.
- **Common Trap:** Assuming daily traffic arrives smoothly 24/7.
</details>

---

### Topic 09: Reliability & Observability

<details>
<summary>55. [Basic] Differentiate SLI, SLO, SLA, and Error Budget.</summary>

- **Concise Answer:** SLI is the measured metric (e.g., success rate), SLO is the internal reliability goal (e.g., 99.9%), SLA is the external legal contract (e.g., 99.5% with credits), and Error Budget is $1 - \text{SLO}$ (allowed unreliability before freezing risky releases).
- **Go Deeper:** Keeping SLO tighter than SLA gives teams a buffer before breaching customer contracts.
- **Likely Follow-Up:** *How much monthly downtime is 99.9%?* Answer: ~43.8 minutes.
- **Common Trap:** Making SLO and SLA identical.
</details>

<details>
<summary>56. [Basic] Explain the three pillars of observability.</summary>

- **Concise Answer:** **Metrics** (numeric time-series for alerting *what* broke), **Traces** (end-to-end request spans showing *where* latency/errors occurred), and **Logs** (detailed event records explaining *why*).
- **Go Deeper:** Propagate a shared `trace_id` across all services and logs for instant correlation.
- **Likely Follow-Up:** *Why avoid `user_id` as a Prometheus metric label?* Answer: High cardinality explodes memory and crashes the metrics DB.
- **Common Trap:** Relying solely on unstructured text logs at high QPS.
</details>

<details>
<summary>57. [Intermediate] How does a Circuit Breaker prevent cascading failures?</summary>

- **Concise Answer:** When downstream errors cross a threshold, the Circuit Breaker trips from **Closed** to **Open**, failing fast locally without waiting on timeouts. After a cooldown, it enters **Half-Open** to probe recovery before closing again.
- **Go Deeper:** Failing fast frees caller threads immediately (Little's Law) and gives the struggling dependency breathing room to recover.
- **Likely Follow-Up:** *What should an Open circuit return?* Answer: Cached fallback data for non-critical paths, or immediate `503` for critical paths.
- **Common Trap:** Retrying inside an Open circuit breaker.
</details>

<details>
<summary>58. [Intermediate] Why must exponential backoff retries include jitter?</summary>

- **Concise Answer:** Without random jitter, clients that fail together synchronize on identical backoff intervals ($1\text{s}, 2\text{s}, 4\text{s}$), creating thundering herd waves that repeatedly knock down a recovering service.
- **Go Deeper:** Cap total retries across layers using a global retry budget (e.g., max 10% extra traffic).
- **Likely Follow-Up:** *Which HTTP codes should you NOT retry?* Answer: `400`, `401`, `403`, `404`, `422` (non-transient client errors).
- **Common Trap:** Retrying at every microservice hop ($3^4 = 81\times$ amplification).
</details>

<details>
<summary>59. [Intermediate] What is the Bulkhead pattern?</summary>

- **Concise Answer:** Isolating thread pools, connection pools, or worker queues per dependency or tenant so one slow/broken dependency cannot exhaust shared resources needed by healthy features.
- **Go Deeper:** Example: separate HTTP client pools for Payment vs. Recommendations.
- **Likely Follow-Up:** *What happens when a bulkhead pool fills up?* Answer: Requests to that dependency fail fast immediately while other endpoints stay healthy.
- **Common Trap:** Using one shared global connection pool for all outbound calls.
</details>

<details>
<summary>60. [Advanced] Why is LIFO + deadlines (load shedding) better than FIFO during severe overload?</summary>

- **Concise Answer:** Under severe overload, a FIFO queue forces every request to wait longer than the client's timeout—so the server wastes 100% of its CPU on expired requests. LIFO with deadlines (or CoDel) processes fresh requests that can still succeed and drops stale ones immediately.
- **Go Deeper:** Pair with priority shedding (keep checkout, drop analytics/recommendations first).
- **Likely Follow-Up:** *How is load shedding different from rate limiting?* Answer: Load shedding protects server health globally; rate limiting enforces per-client quotas.
- **Common Trap:** Using unbounded FIFO queues in front of overloaded workers.
</details>

---

### Topic 10: Common Design Question Outlines

<details>
<summary>61. [Basic] URL Shortener: 301 vs. 302 redirect and Base62 key generation?</summary>

- **Concise Answer:** Use `301` to let browsers cache redirects (lower server load) or `302` to hit the server every time for click analytics. Generate 7-char Base62 codes ($62^7 \approx 3.5\text{T}$) from non-overlapping KGS/ZooKeeper ID ranges for zero collisions.
- **Go Deeper:** Cache hot `short_code -> long_url` in Redis for 100:1 read-heavy traffic, and log clicks asynchronously via Kafka.
- **Likely Follow-Up:** *Why not `MD5(url)[:7]`?* Answer: High collision probability and requires a DB read-before-write check.
- **Common Trap:** Updating a SQL `click_count` row synchronously on every redirect.
</details>

<details>
<summary>62. [Intermediate] News Feed: Why Hybrid Fan-Out?</summary>

- **Concise Answer:** Pure Push explodes write load when a celebrity with 20M followers posts; Pure Pull makes reads slow for users following many people. Hybrid Fan-Out pushes `post_id`s to Redis timelines for normal users and pulls/merges celebrity posts at read time.
- **Go Deeper:** Store only `(post_id, author_id, ts)` in Redis timelines and hydrate post content separately; skip pushing to inactive users.
- **Likely Follow-Up:** *How do you handle post deletion?* Answer: Delete from Post DB/cache and skip missing IDs lazily during read hydration.
- **Common Trap:** Storing full post JSON inside millions of followers' Redis lists.
</details>

<details>
<summary>63. [Intermediate] Notification System: How do you ensure reliability and prevent duplicates?</summary>

- **Concise Answer:** Validate and deduplicate via `idempotency_key`, route to separate priority and per-channel queues (Push/SMS/Email) so slow vendors don't block other channels, apply per-user frequency caps, and use retries + DLQs.
- **Go Deeper:** Check user timezone/quiet hours before dispatching non-urgent marketing messages, using a delayed schedule queue if needed.
- **Likely Follow-Up:** *Should OTPs expire in the queue?* Answer: Yes—attach a short TTL so stale OTPs aren't delivered hours late.
- **Common Trap:** Sharing one queue across marketing blasts and urgent security OTPs.
</details>

<details>
<summary>64. [Intermediate] Distributed Rate Limiter: Where does it live and how does it stay fast?</summary>

- **Concise Answer:** Run it as middleware in the API Gateway backed by Redis executing atomic Lua scripts (Token Bucket or Sliding Window Counter), with a 3–5 ms timeout and fail-open local fallback.
- **Go Deeper:** Cache rule configs in gateway RAM and cache blocked keys locally to drop DDoS floods without hitting Redis.
- **Likely Follow-Up:** *How do you return rate limit status to clients?* Answer: `429` status + `Retry-After` and `X-RateLimit-Remaining` headers.
- **Common Trap:** Placing the rate limiter *behind* heavy auth/DB calls instead of at the edge/gateway.
</details>

<details>
<summary>65. [Intermediate] Pastebin vs. URL Shortener: What is the key architectural difference?</summary>

- **Concise Answer:** Both use Base62 KGS + Redis caching for metadata, but Pastebin stores up to 10 MB text blobs—which belong in **Object Storage (S3) + CDN**, never inside the relational database or Redis.
- **Go Deeper:** Compress pastes (gzip) before storing in S3 to cut storage and egress costs by 70%+.
- **Likely Follow-Up:** *How do you handle paste expiration?* Answer: S3 lifecycle rules + lazy TTL checks on metadata reads.
- **Common Trap:** Storing 10 MB text blobs in Postgres `TEXT` columns.
</details>

<details>
<summary>66. [Advanced] Multi-Region URL Shortener: How do you avoid cross-ocean write coordination?</summary>

- **Concise Answer:** Assign disjoint KGS ID prefixes per region (e.g., US=`01...`, EU=`02...`) so each region generates globally unique short codes locally with zero cross-region locking, and replicate URL mappings asynchronously across regions.
- **Go Deeper:** GeoDNS/Anycast routes readers to the nearest region's Redis/DB for <20 ms redirects.
- **Likely Follow-Up:** *What happens if a user creates a link in US and clicks it in EU 100 ms later?* Answer: If EU misses locally, it can optionally fall back to the US region once (via prefix routing) before returning `404`.
- **Common Trap:** Requiring global synchronous consensus on every URL creation.
</details>

---
**Navigation:** [Module Index](../README.md) | [Interview Bank Index](./README.md)
