# Graph Databases

> Graph databases store entities (nodes) and relationships (edges) as first-class citizens with index-free adjacency, turning multi-hop traversals (fraud rings, social graphs, recommendations) from expensive `O(log N)` join cascades into `O(1)` pointer hops.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [Relational Databases](./00-relational-databases-and-when-they-win.md), [Key-Value Stores](./02-key-value-stores.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Plain-English Definition:** A graph database (e.g., Neo4j, Amazon Neptune, TigerGraph) natively stores **nodes** (vertices), **directed typed edges** (relationships), and key-value **properties** on both, optimized for traversing connections across 2 to 6+ hops in milliseconds.
- **Formal Precision:** Native graph engines implement **index-free adjacency**—each node record holds direct physical pointers (memory/disk offsets) to its adjacent edges, so traversing `k` hops touches only the visited neighborhood (`O(d^k)`), independent of total graph size `|V|`.
- **Why It Exists:** In an RDBMS, a 4-hop query ("friends of friends who bought X and share a device ID with a flagged account") requires recursive self-joins across a giant edge table, probing B-tree indexes (`O(log N)`) millions of times and blowing up latency as the table grows.

---

## 2. Intuition & Mental Model
Think of a **subway map** versus a **bus timetable**:
- In an RDBMS, to travel 3 stations, you look up Station A in a giant alphabetical index (`O(log N)`), read the next station ID, then go back to the giant alphabetical index (`O(log N)`) again for every single transfer.
- In a **native graph DB**, every station has physical **track tunnels** wired directly to its neighboring stations (`O(1)` pointer follow). Whether the city has 100 stations or 100 million stations, walking 3 stops takes the exact same time—unless you hit **Grand Central Station (a supernode)** with 50,000 tracks!

---

## 3. How It Works Inside

```mermaid
flowchart LR
    Q[Cypher / Gremlin Query] --> Index[Entry Index Lookup: Start Node]
    Index --> N1((Node A))
    N1 -->|Direct Ptr| E1[Edge: OWNS_DEVICE]
    E1 -->|Direct Ptr| N2((Device D))
    N2 -->|Direct Ptr| E2[Edge: USED_BY]
    E2 -->|Direct Ptr| N3((Node B: Flagged))
```

*Legend:* `Index` = B-tree/hash lookup only for the starting node(s); `Direct Ptr` = index-free adjacency pointers between node and edge records in RAM/page cache.

1. **Property Graph Model:** Nodes carry labels (`:User`, `:Account`) and properties; edges carry a type (`:TRANSFERRED_TO`), direction, and properties (`amount`, `timestamp`).
2. **Storage Layout:** Fixed-size node records store an offset to their first edge record; edge records form doubly-linked lists per node, allowing constant-time traversal in either direction.
3. **Distributed Graphs (Sharding Challenge):** Unlike KV stores, graphs are hard to shard cleanly because arbitrary traversals cross partition boundaries (the **min-cut problem**). Distributed engines either replicate read-only graphs across machines or accept network hops between shards (e.g., Meta's **TAO** caches adjacency lists in RAM over sharded MySQL).

---

## 4. Worked Math / Estimation / Simulation
Consider a social/fraud graph with average node degree `d = 150` and **5 billion edges**:
- **Exponential Hop Fan-Out:** Starting from 1 node, a breadth-first traversal without pruning explodes as:
  $$\text{1-hop} = 150,\quad \text{2-hop} = 150^2 = 22{,}500,\quad \text{3-hop} = 150^3 = 3{,}375{,}000\text{ edges}$$
  Even at `100 ns` per RAM pointer follow, touching `3.375M` edges takes `~337 ms` of pure pointer chasing—before property filtering! Thus, real-time graph queries must use **bidirectional BFS**, edge-type filtering, and degree caps.
- **In-Memory Graph Footprint:** If each edge record + adjacency metadata takes `~64 bytes`:
  $$\text{5B Edges RAM} = \frac{5{,}000{,}000{,}000 \times 64\text{ B}}{1024^3} = 298.0\text{ GB RAM}$$
  A single high-memory server (`512 GB` RAM) can hold the entire 5B-edge topology in memory, avoiding random NVMe seeks during traversals.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Scale | Architecture | Query & Data Strategy | What Saturates First |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | Single-node native Graph DB (Neo4j / Memgraph) | Keep entire topology + hot properties in page cache RAM | Unbounded `MATCH` depth, missing start-node index |
| **10x** | Vertical RAM scale-up (`512 GB–1 TB`) + Read Replicas | Bidirectional BFS, edge-type partitioning, offload heavy properties to KV/RDBMS | Write throughput on single leader, supernode traversals |
| **100x** | Distributed Graph (TigerGraph/Neptune) or Adjacency-Cache + Sharded DB (Meta TAO) | Co-locate community clusters; precompute 2-hop/3-hop materializations | Cross-shard network RTTs (`500 us` per hop vs `100 ns` RAM), supernode hot spots |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Supernode Explosion** | Query hangs, OOMs, or times out in seconds | Traversal hits a celebrity/hub node with `10M+` edges | Cap max degree traversed per hop, sample/paginate edges, split supernodes into virtual sub-nodes |
| **Unbounded Depth Spike** | CPU 100% across all worker threads | Client sends `[*1..8]` traversal during traffic spike | Enforce strict query timeouts, max hop limits (`<= 4`), and path-count limits |
| **Cold Page Cache Thrash** | P99 jumps from `5 ms` to `2,000 ms` | Graph topology exceeds RAM, causing random NVMe seeks per hop | Keep topology in RAM; store large text/blobs externally in S3/KV |
| **Cross-Shard Ping-Pong** | High network saturation, slow distributed queries | Poor graph partitioning forces every hop across network | Partition by community/tenant (`min-cut`) or replicate read-heavy graph |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Native Graph DB (Neo4j)** | Fastest multi-hop traversals (`O(1)` adjacency), expressive Cypher/Gremlin | Hard to shard writes horizontally; RAM-bound for large graphs | Fraud rings, knowledge graphs, IAM permissions, supply-chain dependencies |
| **Adjacency Cache + Sharded SQL (TAO pattern)** | Scales to billions of users & 10M+ QPS horizontally | Only handles 1–2 hop lookups cleanly; no arbitrary Cypher queries | Social feeds, follower lists (`1-hop` / `2-hop` reads) |
| **RDBMS (`WITH RECURSIVE`)** | Zero extra infrastructure, full ACID | Slows down sharply past 2–3 hops on large edge tables | Small/medium graphs (`< 10M` edges) or shallow hierarchies |

---

## 8. When to Use (and When NOT to Use)
- **Use a Graph DB when:** The core business value is discovering or traversing **multi-hop relationships** (fraud detection, identity resolution, authorization graphs like Google Zanzibar, recommendation paths) and the topology fits in a cluster's RAM.
- **Do NOT use a Graph DB when:** You only need 1-hop lookups ("get user's orders" -> use RDBMS/KV), need high-volume time-series ingestion (use TSDB), or store large blobs/documents.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What does "index-free adjacency" mean, and why is it faster than SQL joins?</summary>

- **Concise Answer:** Every node directly stores physical pointers to its connected edges in memory/storage, so following an edge is `O(1)` regardless of total graph size—whereas SQL joins must probe a B-tree index (`O(log N)`) at every hop.
- **Go Deeper:** Over 4 hops with 1,000 intermediate paths, `O(1)` pointer chasing in RAM takes microseconds, while thousands of `O(log N)` B-tree probes take tens or hundreds of milliseconds.
- **Common Trap:** Thinking graph DBs don't use indexes at all—they still use B-tree/hash indexes to find the *starting* node(s).
</details>

<details>
<summary>2. [Intermediate] What is the "supernode problem" and how do you mitigate it?</summary>

- **Concise Answer:** A supernode is a vertex with millions of edges (e.g., a celebrity account or a shared public IP in fraud detection). Traversing through it explodes the search space (`10^7` paths) and exhausts CPU/RAM.
- **Go Deeper:** Mitigations include stopping/pruning high-degree nodes during BFS, indexing edges by `(type, timestamp)` so you only scan recent edges, or using bidirectional search from the low-degree side first.
- **Common Trap:** Letting a single unpruned `MATCH` query traverse through a supernode in production—one request can stall the whole engine.
</details>

<details>
<summary>3. [Intermediate] Why are graph databases notoriously hard to shard horizontally?</summary>

- **Concise Answer:** Graph traversals jump unpredictably between nodes. Splitting a graph across 10 servers turns `100 ns` RAM pointer follows into `500 us` network RPCs (5,000x slower) at every hop that crosses a shard boundary.
- **Go Deeper:** Finding an optimal graph partition (minimum edge cut) is NP-hard and constantly shifts as new edges arrive. That is why Meta's TAO caches adjacency lists heavily and restricts queries to 1–2 hops.
- **Common Trap:** Assuming you can shard a graph by `hash(node_id)` like a KV store and still run fast 4-hop queries.
</details>

<details>
<summary>4. [Advanced] How does Bidirectional BFS speed up shortest-path queries?</summary>

- **Concise Answer:** Searching from both the source and target simultaneously meets in the middle, reducing visited nodes from `O(d^k)` to `O(2 * d^(k/2))`.
- **Go Deeper:** With `d = 150` and `k = 4`, `150^4 = 506M` edges, whereas `2 * 150^2 = 45,000` edges—over **11,000x** less work!
- **Common Trap:** Running unidirectional BFS for "degrees of separation" queries.
</details>

<details>
<summary>5. [Advanced] When would you choose Meta's TAO pattern (MySQL + Graph Cache) over Neo4j?</summary>

- **Concise Answer:** When you have billions of nodes, tens of millions of QPS, and mostly 1-hop or 2-hop social reads—horizontal sharding + RAM caching beats single-leader graph engines.
- **Go Deeper:** Neo4j excels at complex 3–6 hop pattern matching (fraud, knowledge graphs) on tens of billions of edges; TAO excels at massive-scale simple graph reads.
- **Common Trap:** Using a complex graph engine for a simple `followers` list that a sharded KV/RDBMS + Redis cache handles effortlessly.
</details>

---

## 10. Further Reading
- [TAO: Facebook's Distributed Data Store for the Social Graph (USENIX ATC 2013)](https://www.usenix.org/conference/atc13/technical-sessions/presentation/bronson)
- [Neo4j Graph Data Platform Docs](https://neo4j.com/docs/)

---

**Navigation:** [Prev: 03 Wide-Column Stores](./03-wide-column-stores.md) | [Module Index](./README.md) | [Next: 05 Time-Series Databases](./05-time-series-databases.md)
