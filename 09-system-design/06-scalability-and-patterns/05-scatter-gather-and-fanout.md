# Scatter-Gather & Fanout (System Design Pattern)

> Broadcasting one request across $N$ partitions or millions of followers—and controlling the resulting tail-latency amplification and celebrity write storms.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Distributed Computing |
| **Level** | Advanced |
| **Prerequisites** | [04 Sharding & Partitioning Patterns](./04-sharding-and-partitioning-patterns.md), [00-foundations](../00-foundations/README.md) |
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
In distributed search, analytics, and social feeds, a single user action must touch **many** nodes or timelines:
- **Scatter-Gather (Read Fanout):** A search query (`"running shoes"`) doesn't have a single shard key—the coordinator must scatter the query to all $N$ index shards in parallel, gather top-$k$ results, and merge-sort them.
- **Publish Fanout (Write vs. Read):** When a user posts an update, should you push it to all followers' home-feed caches immediately (**fanout-on-write**), or pull and merge from followees when a reader opens the app (**fanout-on-read**)?

## 2. Forces & Constraints
- **Tail-Latency Amplification:** In scatter-gather, the response is only as fast as the **slowest** of $N$ shards ($L_{\text{total}} = \max(L_1, \dots, L_N)$).
- **Amplification Factor:** Every 1 incoming request becomes $N$ internal RPCs. A 10x user spike becomes $10 \times N$ internal RPCs—easily saturating connection pools and CPU.
- **Celebrity Skew:** A user with 10M followers posting once triggers 10M writes under pure fanout-on-write, stalling the feed pipeline for normal users.

## 3. The Pattern & Diagram

```mermaid
flowchart LR
    C[Client] --> Coord[Coordinator / Aggregator]
    subgraph Scatter ["Scatter-Gather (Parallel Read)"]
        Coord -->|Query + Deadline| S1[Shard 1]
        Coord -->|Query + Deadline| S2[Shard 2]
        Coord -->|Query + Deadline| SN[Shard N]
        S1 --> Coord
        S2 --> Coord
        SN -.->|Slow: Hedged or Dropped| Coord
    end
    subgraph Hybrid ["Hybrid Social Fanout"]
        Post[New Post] -->|Normal User| FW[Fanout Workers -> Follower Timelines]
        Post -->|Celebrity > 100k| DB[(Author Outbox)]
        Reader[Feed Reader] --> Merge[Merge Cached Feed + Celebrity Outbox]
        DB --> Merge
    end
```
*Legend: Scatter-Gather queries $N$ shards in parallel under a strict deadline (hedging or dropping stragglers); Hybrid Fanout pushes normal posts to follower timelines while merging celebrity posts at read time.*

## 4. Step-by-Step Flow
### Scatter-Gather (Search / Distributed Query)
1. Coordinator fans out sub-queries in parallel with a **tight per-shard deadline** (e.g., `80 ms` inside a `100 ms` budget).
2. **Hedged Requests:** If a shard hasn't responded by p95 (e.g., `15 ms`), send a duplicate request to a **replica** of that shard and take whichever returns first.
3. **Partial Results Fallback:** If 1 of 50 shards times out before the deadline, merge and return the 49 healthy shards' results with a `partial: true` flag rather than failing the whole request.

### Hybrid Fanout (Social Feeds)
1. **Fanout-on-Write (Push):** For users with $< 100\text{k}$ followers, async workers push the post ID into each active follower's Redis timeline list.
2. **Fanout-on-Read (Pull) for Celebrities:** For users with $\ge 100\text{k}$ followers, skip push fanout entirely—store only in the celebrity's post list.
3. **Read-Time Merge:** When a reader loads their feed, read their pre-computed Redis timeline and merge in the latest posts from the few celebrities they follow.

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
From `E:\Learning\SD-scratch\scalability_part1_math.py`:
Suppose each shard has a `p99` latency of `50 ms` ($P(\text{slow}) = 0.01$ independently). What is the probability that **at least 1 shard** in a scatter-gather query is slow ($> 50\text{ ms}$)?
$$P(\ge 1\text{ slow}) = 1 - (1 - 0.01)^N$$

| Shards ($N$) | $P(\ge 1\text{ shard} > p99)$ | With Hedged Request ($p^2 = 0.0001$) |
| :---: | :---: | :---: |
| `1` | `1.00%` | `0.010%` |
| `10` | `9.56%` | `0.100%` |
| `50` | **`39.50%`** | `0.499%` |
| `100` | **`63.40%`** | `0.995%` |

- **10x -> 100x Spike Impact:**
  - At $N = 100$ shards, **63.4% of all user requests** hit tail latency! Worse, during a 10x spike, *hedging every slow request* can add +100% extra load if all shards are slow simultaneously.
  - **Fix:** Enforce a **hedging retry budget** (e.g., max 5% extra hedged requests cluster-wide) and **partial-result timeouts** so stragglers are dropped under 10x–100x load instead of amplifying a meltdown.

## 6. Where It Breaks
- **Unbounded Hedging Storm:** If all 100 shards are slow because of a 10x spike (correlated overload, not random jitter), hedging doubles traffic to every shard and collapses the cluster.
- **Deep Pagination (`OFFSET 10000`):** Scatter-gather for page 500 requires each of $N$ shards to return $10{,}000 + \text{page\_size}$ rows to the coordinator—$O(N \times \text{offset})$ memory/network blowup. Use **cursor/keyset pagination**.
- **Fanout Queue Starvation:** A single celebrity posting 5 times in a minute under pure fanout-on-write creates 50M+ queue jobs, starving normal users' posts for minutes.

## 7. Variants & Combining with Other Patterns
- **Two-Phase Scatter-Gather (IDs First):** Shards return only `(doc_id, score)` in Phase 1; coordinator merges top-20 IDs and fetches full documents only for those 20 in Phase 2.
- **Tree / Hierarchical Aggregation:** For $N > 1000$ shards, use a 2-level coordinator tree so one node doesn't manage 1,000+ open sockets.
- **Prioritized Fanout:** Only fan out on write to **recently active** followers (e.g., active in last 7 days); inactive users fall back to fanout-on-read on return.

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Google — "The Tail at Scale", Dean & Barroso, CACM 2013):** Quantifies how fanout across 100 servers turns a 1% per-server tail into a 63% request tail, and introduces **hedged requests** (with a small retry budget) and **tied requests** to cut p99 dramatically.
- **INFERRED:** Major social networks (e.g., X/Twitter, Instagram) use **hybrid fanout**: fanout-on-write into in-memory timeline caches for regular accounts, and fanout-on-read merge for high-follower celebrity accounts so a single viral tweet doesn't stall the write pipeline.

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does scatter-gather across 100 shards hurt p99 latency even if each shard is fast 99% of the time?</summary>

- **Concise Answer:** Because $1 - 0.99^{100} = 63.4\%$ of requests will hit at least one shard experiencing a tail-latency event, turning the 1% tail into the majority experience.
- **Go Deeper:** The coordinator must wait for `max(latency_1..100)` unless you use hedged requests or accept partial results.
- **Common Trap:** Assuming average shard latency determines coordinator latency.
</details>

<details>
<summary>2. [Intermediate] When should you use hedged requests, and when can they cause an outage?</summary>

- **Concise Answer:** Use hedged requests when tail latency is caused by isolated per-node jitter (GC pause, noisy neighbor). Disable or cap them (via a retry budget) during global overload, where extra requests amplify the outage.
- **Go Deeper:** Delay sending the hedge until the primary request exceeds p95 (so only ~5% of requests ever hedge), and cancel the slower copy once one returns.
- **Common Trap:** Sending 2 parallel requests for *every* query unconditionally—doubling baseline infrastructure cost and load.
</details>

<details>
<summary>3. [Intermediate] Compare fanout-on-write vs. fanout-on-read for a social media feed.</summary>

- **Concise Answer:** Fanout-on-write gives $O(1)$ fast reads from pre-computed timelines but explodes on celebrity posts; fanout-on-read makes writes $O(1)$ but slows reads for users following thousands of accounts.
- **Go Deeper:** Production systems use **hybrid fanout**: push for normal users, pull-merge for celebrities, and skip pushing to inactive followers.
- **Common Trap:** Picking pure fanout-on-write without addressing the 10M-follower celebrity problem.
</details>

<details>
<summary>4. [Advanced] Under a 100x search traffic spike, how do you degrade scatter-gather gracefully?</summary>

- **Concise Answer:** Tighten per-shard deadlines, accept **partial results** (e.g., return once 90% of shards respond or deadline hits), disable hedged requests once the retry budget is hit, and serve cached results for top queries.
- **Go Deeper:** Also cap `max_offset` / deep pagination and shed expensive facets/aggregations first.
- **Common Trap:** Failing the entire search page with `500` if 1 of 50 shards times out.
</details>

<details>
<summary>5. [Advanced] Why does deep pagination (`OFFSET 50000`) break scatter-gather?</summary>

- **Concise Answer:** Each of $N$ shards must sort and return `50,000 + limit` rows because any shard could hold the global top items—multiplying network and coordinator memory by $N \times \text{offset}$.
- **Go Deeper:** Replace offset pagination with **keyset/cursor pagination** (`WHERE (score, id) < (last_score, last_id) LIMIT 20`), which only fetches 20 rows per shard.
- **Common Trap:** Passing `LIMIT 20 OFFSET 50000` directly to every shard.
</details>

## 10. Further Reading
- [Dean & Barroso — The Tail at Scale (CACM 2013)](https://research.google/pubs/the-tail-at-scale/)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: 04 Sharding & Partitioning Patterns](./04-sharding-and-partitioning-patterns.md) | [Module Index](./README.md) | [Next: 06 Strangler Fig & Legacy Migration](./06-strangler-fig-and-legacy-migration.md)
