# LRU and LFU Cache Implementation (Low-Level Design)

> Generic $O(1)$ LRU and LFU caches using HashMap + Doubly Linked List / Frequency-Bucket List, with striped locking and single-flight stampede protection.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces, generics, locks) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements (Functional & Non-Functional)](#1-requirements-functional--non-functional)
2. [Class Diagram (Mermaid)](#2-class-diagram-mermaid)
3. [Interfaces & Relationships (Java Sketches)](#3-interfaces--relationships-java-sketches)
4. [Design Patterns Used & Why](#4-design-patterns-used--why)
5. [Key Flows (Sequence Diagram)](#5-key-flows-sequence-diagram)
6. [Core Algorithms (Pseudocode / Java)](#6-core-algorithms-pseudocode--java)
7. [Extension Points](#7-extension-points)
8. [Concurrency & Thread-Safety Considerations](#8-concurrency--thread-safety-considerations)
9. [Test Cases](#9-test-cases)
10. [Interview Follow-Ups](#10-interview-follow-ups)

---

## 1. Requirements (Functional & Non-Functional)

### Functional Requirements
1. **Generic Key-Value Store:** `get(K key)` and `put(K key, V value)` with configurable `capacity > 0`.
2. **$O(1)$ Time Complexity:** Both `get` and `put` (including eviction) must run in $O(1)$ average time.
3. **Pluggable Eviction Policy:** Support **LRU** (Least Recently Used) and **LFU** (Least Frequently Used, with LRU tie-breaking for equal frequencies).
4. **Optional TTL Expiration:** Support per-entry or default TTL (`expireAfterWrite` / `expireAfterAccess`) without scanning the entire cache.
5. **Metrics:** Track `hitCount`, `missCount`, and `evictionCount`.

### Non-Functional & Unexpected-Traffic Requirements
1. **Thread-Safety with High Concurrency:** Avoid a single global mutex bottleneck when 64+ threads read/write simultaneously.
2. **10x / 100x Burst & Cache Stampede (Thundering Herd):**
   - **Read-Heavy 100x Spike on Hot Key:** Every `get()` in LRU/LFU mutates recency/frequency metadata; a naive `ReadWriteLock` still serializes `get()` as a write! Use **lock striping** or **lossy/batched recency buffers**.
   - **Hot-Key Expiry Stampede:** When a popular key expires, 1,000 concurrent misses must not all hit the origin DB; use **single-flight (`computeIfAbsent` / `CompletableFuture` coalescing)**.
   - **Scan Pollution:** One-hit-wonder batch scans must not evict hot working-set items (LFU / W-TinyLFU resists scan pollution).

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class Cache~K, V~ {
        <<interface>>
        +get(K key) Optional~V~
        +put(K key, V value)
        +invalidate(K key)
    }
    class StripedCache~K, V~ {
        -CacheShard[] shards
        +get(K key) Optional~V~
        +put(K key, V value)
    }
    class CacheShard~K, V~ {
        -ReentrantLock lock
        -Map~K, Node~ map
        -EvictionPolicy~K, V~ policy
    }
    class EvictionPolicy~K, V~ {
        <<interface>>
        +onAccess(Node)
        +onInsert(Node)
        +evictNext() Node
    }
    class LruPolicy~K, V~ {
        -DoublyLinkedList order
    }
    class LfuPolicy~K, V~ {
        -Map~Integer, DoublyLinkedList~ freqBuckets
        -int minFreq
    }

    Cache <|.. StripedCache
    StripedCache *-- CacheShard : N shards
    CacheShard --> EvictionPolicy
    EvictionPolicy <|.. LruPolicy
    EvictionPolicy <|.. LfuPolicy
```

*Legend:* `StripedCache` hashes keys across $N$ independent `CacheShard`s (each with its own `ReentrantLock` and `EvictionPolicy`) to scale concurrent throughput.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public interface Cache<K, V> {
    Optional<V> get(K key);
    void put(K key, V value);
    void invalidate(K key);
    CacheStats stats();
}

public record CacheStats(long hits, long misses, long evictions) {}

public interface EvictionPolicy<K, V> {
    void onAccess(CacheNode<K, V> node);
    void onInsert(CacheNode<K, V> node);
    void onRemove(CacheNode<K, V> node);
    CacheNode<K, V> evictCandidate();
}

public final class CacheNode<K, V> {
    final K key;
    V value;
    int freq = 1;
    long expiresAtNanos;
    CacheNode<K, V> prev, next;
}
```

---

## 4. Design Patterns Used & Why

| Pattern | Where Applied | Why It Fits |
| :--- | :--- | :--- |
| **Strategy** | `EvictionPolicy` (`LruPolicy`, `LfuPolicy`) | Decouples eviction ordering from storage (`HashMap`) and synchronization (`StripedCache`). |
| **Facade** | `StripedCache` | Presents a unified `Cache<K, V>` API while hiding shard routing, TTL checks, and lock management. |
| **Decorator** | `LoadingCache` / `SingleFlightCache` | Wraps `Cache<K, V>` with `getOrLoad(K, Function<K, V>)` to coalesce concurrent cache misses. |
| **Sentinel / Null Object** | Dummy `head` and `tail` nodes in `DoublyLinkedList` | Eliminates `null` pointer edge cases during head/tail insertion and removal. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    actor Thread1
    participant Striped as StripedCache
    participant Shard as CacheShard
    participant Map as HashMap
    participant LFU as LfuPolicy

    Thread1->>Striped: get(key)
    Striped->>Shard: shardFor(hash(key))
    Shard->>Shard: lock.lock()
    Shard->>Map: get(key)
    alt hit & not expired
        Shard->>LFU: onAccess(node)
        LFU->>LFU: move node from freq f to f+1
        Shard-->>Thread1: Optional.of(value)
    else miss or expired
        Shard-->>Thread1: Optional.empty()
    end
    Shard->>Shard: lock.unlock()
```

---

## 6. Core Algorithms (Pseudocode / Java)

### $O(1)$ LFU `onAccess` and `evictCandidate`
Maintain `Map<Integer, DoublyLinkedList<K, V>> freqBuckets` and `int minFreq`:
```java
public void onAccess(CacheNode<K, V> node) {
    int oldFreq = node.freq;
    DoublyLinkedList<K, V> oldList = freqBuckets.get(oldFreq);
    oldList.remove(node);
    if (oldFreq == minFreq && oldList.isEmpty()) {
        minFreq++;
    }
    node.freq = oldFreq + 1;
    freqBuckets.computeIfAbsent(node.freq, k -> new DoublyLinkedList<>())
               .addFirst(node); // MRU within new frequency bucket
}

public CacheNode<K, V> evictCandidate() {
    DoublyLinkedList<K, V> minList = freqBuckets.get(minFreq);
    CacheNode<K, V> victim = minList.removeLast(); // LRU tie-breaker
    return victim;
}
```
*New Insert:* `node.freq = 1`, `minFreq = 1`, insert at front of `freqBuckets.get(1)`. Every operation is strict $O(1)$.

---

## 7. Extension Points

1. **Weight-Based Eviction (`Weigher<K, V>`):** Evict based on byte size (e.g., `maxWeight = 512 MB`) rather than entry count.
2. **Frequency Aging / W-TinyLFU:** Periodically halve all `freq` counts (or use a 4-bit Count-Min Sketch) so formerly hot items from yesterday do not stay pinned forever.
3. **Write-Through / Write-Behind Loader:** Plug a `CacheLoader<K, V>` and `CacheWriter<K, V>` for backing store integration.

---

## 8. Concurrency & Thread-Safety Considerations

- **Lock Striping (`N = 64` or `nextPowerOfTwo(4 * cores)`):** Partition keyspace into `N` shards (`capacity / N` per shard). Distinct keys rarely contend.
- **Lock-Free Read Approximation (Caffeine-style):** For extreme read concurrency, `get()` reads from `ConcurrentHashMap` *without* locking and appends the key to a bounded ring-buffer (`MpscArrayQueue`); a background/amortized drainer updates the LRU/LFU list in batches.
- **Behavior Under 10x / 100x Load & Unexpected Traffic:**
  - **Cache Stampede (100x concurrent misses on expired hot key):** Wrap `getOrLoad` with a `ConcurrentHashMap<K, CompletableFuture<V>> inFlight`: only the first thread invokes the DB loader; the other 999 await the same `Future`.
  - **One-Hit-Wonder Scan Burst:** LFU naturally protects `freq >= 2` items in higher buckets while new scan keys churn in `freq == 1`.

---

## 9. Test Cases

1. **LRU Ordering:** Capacity 2; `put(1,A)`, `put(2,B)`, `get(1)`, `put(3,C)` -> `2` is evicted, `1` and `3` remain.
2. **LFU + LRU Tie-Breaker:** Capacity 2; `put(1,A)`, `put(2,B)`, `get(1)`, `get(1)`, `get(2)`, `put(3,C)` -> `2` (freq=2) is evicted over `1` (freq=3). If both have `freq=2`, least recently used is evicted.
3. **TTL Expiration:** Insert with `ttl = 50ms`, advance `FakeClock` by `60ms` -> `get()` returns empty and increments `missCount`.
4. **Single-Flight Stampede Test:** 50 threads call `getOrLoad("hot")` concurrently on miss -> underlying loader executes **exactly once**.

---

## 10. Interview Follow-Ups

<details>
<summary>1. Why not just extend Java's `LinkedHashMap(cap, 0.75f, true)`?</summary>

`LinkedHashMap` with `accessOrder = true` implements LRU cleanly for single-threaded use, but wrapping it in `Collections.synchronizedMap` creates a **single global lock** on every `get()`, killing multi-core scalability. Also, `LinkedHashMap` does not support LFU or per-entry TTL.

</details>

<details>
<summary>2. What is the downside of pure LFU, and how does W-TinyLFU fix it?</summary>

Pure LFU suffers from **cache pollution by stale hot keys**: an item accessed 1M times an hour ago stays pinned even if never needed again. **W-TinyLFU** (used in Caffeine) periodically halves frequency counters and uses a small LRU admission window + Count-Min Sketch frequency filter.

</details>

<details>
<summary>3. If you shard the cache into 64 shards, does LRU/LFU become approximate?</summary>

Yes. Each shard enforces LRU/LFU over its own `1/64` slice of keys. With uniform hashing, eviction accuracy is nearly identical to global LRU/LFU while gaining ~64x write scalability.

</details>

<details>
<summary>4. How do you avoid memory leaks from expired TTL keys that are never read again?</summary>

Combine **lazy expiration** on `get()` with an **amortized cleanup** step on `put()` (e.g., check/evict 1–2 expired entries from a timing wheel or FIFO queue per write) or a lightweight scheduled sweeper.

</details>

<details>
<summary>5. How do you handle `null` values or negative caching?</summary>

Wrap cached results in a sentinel `Optional` or `NULL_MARKER` object so "key does not exist in DB" can be cached with a short TTL (negative caching), preventing repeated DB lookups for non-existent IDs.

</details>

---

**Navigation:** [Prev: 04 In-Process Rate Limiter](./04-rate-limiter-in-process.md) | [Module Index](./README.md) | [Next: 06 Splitwise Expense Sharing](./06-splitwise-expense-sharing.md)
