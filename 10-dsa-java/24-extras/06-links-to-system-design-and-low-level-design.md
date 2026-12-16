# 06 — Links to System Design and Low-Level Design

> How core DSA primitives power real-world distributed systems, storage engines, and object-oriented Low-Level Design (LLD)—with direct cross-links to System Design, LLD, and CS Fundamentals.

| Attribute | Value |
| :--- | :--- |
| **Level** | All Levels (Bridge) |
| **Prerequisites** | [05 — From LeetCode-Style to Production Code](./05-from-leetcode-style-to-production-code.md) |
| **Estimated Time** | 20–25 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [DSA-to-System-Design Mapping](#1-dsa-to-system-design-mapping)
2. [DSA-to-LLD Bridge: Sliding-Window Rate Limiter](#2-dsa-to-lld-bridge-sliding-window-rate-limiter)
3. [Where to Go Next (Cross-Links)](#3-where-to-go-next-cross-links)
4. [Quick Revise Card](#4-quick-revise-card)

---

## 1. DSA-to-System-Design Mapping

Every classic data structure in this track appears directly inside large-scale infrastructure:

| DSA Primitive / Pattern | System Design / Infrastructure Application | Why This Structure? |
| :--- | :--- | :--- |
| `HashMap` + Doubly Linked List | **LRU / LFU Caches** (Redis, CDN edge caches, in-memory app caches) | $O(1)$ lookup + $O(1)$ recency promotion & eviction |
| `TreeMap` / Binary Search on Ring | **Consistent Hashing** (distributed caches, Dynamo/Cassandra partitioning) | $O(\log N)$ clockwise successor (`ceilingEntry`) with minimal key movement on node join/leave |
| `Trie` / Radix Tree | **Autocomplete, HTTP/URL Routing, IP Longest-Prefix Match** | Shared-prefix compression and $O(L)$ lookup independent of dictionary size |
| `PriorityQueue` (Min-Heap) | **Timer Wheels / Job Schedulers, K-Way Merge in LSM-Tree Compaction** | $O(\log K)$ next-earliest event or smallest sorted-run key |
| `Deque` (Monotonic / Sliding Window) | **Sliding-Window Rate Limiter, Real-Time Stream Aggregations** | Amortized $O(1)$ expiration of out-of-window timestamps |
| `DSU` (Union-Find) | **Connected Components in Network/Social Graphs, Kruskal's MST** | Nearly $O(1)$ amortized ($\alpha(N)$) dynamic connectivity |
| Topological Sort (DAG) | **Workflow & Build Schedulers (Airflow, Bazel), Dependency Resolution** | Respects prerequisite edges and detects cycles in $O(V + E)$ |
| `BitSet` / Hashing | **Bloom Filters in LSM-Trees (RocksDB/Cassandra SSTables)** | Fast probabilistic membership check to skip unnecessary disk reads |

---

## 2. DSA-to-LLD Bridge: Sliding-Window Rate Limiter

In Low-Level Design (LLD) interviews, you wrap a DSA primitive behind a clean, extensible API—and then reason about concurrency (`ConcurrentHashMap`, per-key locking, or atomic primitives) and memory bounds (evicting idle keys):

```java
// dsa/extras/SlidingWindowRateLimiter.java
public static final class SlidingWindowRateLimiter {
    private final int maxRequests;
    private final long windowMillis;
    private final Map<String, Deque<Long>> clientTimestamps = new HashMap<>();

    public SlidingWindowRateLimiter(int maxRequests, long windowMillis) {
        if (maxRequests <= 0 || windowMillis <= 0) {
            throw new IllegalArgumentException("maxRequests and windowMillis must be positive");
        }
        this.maxRequests = maxRequests;
        this.windowMillis = windowMillis;
    }

    public boolean allowRequest(String clientId, long nowMillis) {
        Objects.requireNonNull(clientId, "clientId must not be null");
        Deque<Long> q = clientTimestamps.computeIfAbsent(clientId, k -> new ArrayDeque<>());
        long cutoff = nowMillis - windowMillis;
        while (!q.isEmpty() && q.peekFirst() <= cutoff) {
            q.pollFirst();
        }
        if (q.size() < maxRequests) {
            q.addLast(nowMillis);
            return true;
        }
        return false;
    }
}
```

**From LLD to Distributed System:**
- *Single-node concurrent:* Swap `HashMap` for `ConcurrentHashMap` and synchronize per-client `Deque` (or use a `Semaphore` / token bucket).
- *Distributed:* Move the sliding window log/counter to Redis (`ZSET` with `ZREMRANGEBYSCORE` + `ZCARD` inside a Lua script for atomicity).

**Verified:** Compiled and verified on JDK 25 (`ExtrasPart2Verification.testSystemDesignBridge`: sliding window allow/reject/expiry boundary checks).

---

## 3. Where to Go Next (Cross-Links)

Continue from DSA into architecture, object-oriented design, and systems internals:

- **[System Design Index](../../09-system-design/README.md)** — Distributed caching, consistent hashing, rate limiting, message queues, and storage engines (LSM-Trees, B-Trees).
- **[Low-Level Design (LLD) Index](../../09-system-design/12-low-level-design/README.md)** — Object-oriented design patterns, concurrency in Java, and machine-coding problems.
- **[CS Fundamentals Index](../../07-cs-fundamentals/README.md)** — Operating systems, CPU caches & virtual memory, networking, and database internals that explain *why* cache locality and $O(1)$ vs $O(\log n)$ matter in real systems.

---

## 4. Quick Revise Card

- **Caches:** `HashMap` + doubly linked list = LRU; `TreeMap.ceilingEntry` = Consistent Hashing.
- **Storage & Routing:** `Trie`/Radix Tree = URL/IP routing; `PriorityQueue` = LSM-tree K-way merge & task schedulers.
- **LLD -> Distributed:** Wrap DSA primitives behind clean interfaces, guard concurrency per key, and bound memory (eviction/TTL).

---

**Navigation:** [<- Previous](./05-from-leetcode-style-to-production-code.md) | [Module Index](./README.md) | [Next ->](../README.md)
