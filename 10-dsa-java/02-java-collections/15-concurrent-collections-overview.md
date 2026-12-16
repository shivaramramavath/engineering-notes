# Concurrent Collections Overview

> Thread-safe collections in `java.util.concurrent`: `ConcurrentHashMap`, `CopyOnWriteArrayList`, `BlockingQueue`, and why `Collections.synchronized*` & `Vector`/`Hashtable` fall short.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [Iterators & Fail-Fast](./12-iterators-fail-fast-and-concurrentmodification.md), [HashMap & LinkedHashMap](./05-hashmap-and-linkedhashmap.md) |
| **Estimated Time** | 30–40 min |
| **Java Version** | Java 17+ |
| **Status** | Complete |

## Table of Contents
1. [Purpose & Class Hierarchy](#1-purpose--class-hierarchy)
2. [Internal Structure & How It Works](#2-internal-structure--how-it-works)
3. [Operation Complexity & Concurrency Table](#3-operation-complexity--concurrency-table)
4. [When to Use (and When NOT to Use)](#4-when-to-use-and-when-not-to-use)
5. [Iteration & Atomicity Rules](#5-iteration--atomicity-rules)
6. [Common Pitfalls](#6-common-pitfalls)
7. [Usage Snippets](#7-usage-snippets)
8. [DSA & Concurrency Design Problems](#8-dsa--concurrency-design-problems)
9. [Interview Questions & Answers](#9-interview-questions--answers)
10. [Quick Revise Card](#10-quick-revise-card)
11. [Further Reading](#11-further-reading)

---

## 1. Purpose & Class Hierarchy

In single-threaded DSA solutions, `ArrayList`, `HashMap`, and `ArrayDeque` are optimal. When multiple threads share a collection, `java.util.concurrent` provides lock-striped, CAS-based (Compare-And-Swap), and copy-on-write structures that avoid coarse global locking.

```mermaid
classDiagram
    class ConcurrentMap~K,V~ {
        <<interface>>
        +putIfAbsent(K, V) V
        +computeIfAbsent(K, Function) V
        +merge(K, V, BiFunction) V
    }
    class BlockingQueue~E~ {
        <<interface>>
        +put(E) void
        +take() E
        +offer(E, long, TimeUnit) boolean
        +poll(long, TimeUnit) E
    }
    ConcurrentMap~K,V~ <|.. ConcurrentHashMap~K,V~
    ConcurrentMap~K,V~ <|.. ConcurrentSkipListMap~K,V~
    BlockingQueue~E~ <|.. ArrayBlockingQueue~E~
    BlockingQueue~E~ <|.. LinkedBlockingQueue~E~
    List~E~ <|.. CopyOnWriteArrayList~E~
    Queue~E~ <|.. ConcurrentLinkedQueue~E~
```

## 2. Internal Structure & How It Works

1. **`ConcurrentHashMap<K, V>` (Java 8+):**
   - Uses a `Node[]` table (with Red-Black `TreeNode` bins when bucket size $\ge 8$ and table length $\ge 64$, like `HashMap`).
   - **CAS + Per-Bin Locking:** Inserts into an empty bin use lock-free **CAS**; updates to an occupied bin synchronize **only on the head node of that bucket** (`synchronized (f)`), allowing high concurrency across buckets.
   - **Reads (`get`) are lock-free** (`volatile` node values and `next` pointers).
   - **Null-hostile:** Neither `null` keys nor `null` values are allowed (to prevent ambiguity between "absent" and "mapped to `null`" during lock-free `get()`).
2. **`CopyOnWriteArrayList<E>`:**
   - Stores a `volatile Object[]` array. Every write (`add`, `set`, `remove`) acquires a lock, copies the entire array ($O(n)$), mutates the copy, and swaps the `volatile` reference.
   - Reads and iterators are completely lock-free and never throw `ConcurrentModificationException` because they read a fixed snapshot.
3. **`BlockingQueue<E>` (`ArrayBlockingQueue`, `LinkedBlockingQueue`):**
   - Producer-consumer queues that block on `put()` when full and `take()` when empty.
   - `ArrayBlockingQueue`: bounded circular array with a single `ReentrantLock` and two `Condition`s (`notEmpty`, `notFull`).
   - `LinkedBlockingQueue`: optionally bounded linked nodes with **separate** `putLock` and `takeLock` for higher throughput.
4. **`ConcurrentLinkedQueue<E>` & `ConcurrentSkipListMap<K, V>`:**
   - Lock-free CAS-based queue and sorted skip-list map ($O(\log n)$).
5. **Legacy Synchronized Wrappers (`Collections.synchronizedList`, `Hashtable`, `Vector`):**
   - Wrap every method in a **single coarse `synchronized (mutex)`** lock. Compound actions (`if (!map.containsKey(k)) map.put(k, v)`) are **still not atomic**, and iteration still requires manual `synchronized (list) { for (...) }`. Avoid `Vector`/`Hashtable` completely.

## 3. Operation Complexity & Concurrency Table

| Collection | Lookup / Read | Insert / Remove | Nulls? | Concurrency Strategy |
| :--- | :---: | :---: | :---: | :--- |
| `ConcurrentHashMap` | $O(1)$ avg (lock-free) | $O(1)$ avg | No | CAS + per-bucket `synchronized` |
| `ConcurrentSkipListMap` | $O(\log n)$ | $O(\log n)$ | No | Lock-free CAS skip list |
| `CopyOnWriteArrayList` | $O(1)$ (lock-free) | $O(n)$ (array copy) | Yes | Copy entire array on write |
| `ArrayBlockingQueue` | $O(1)$ (`peek`) | $O(1)$ (`offer`/`poll`) | No | Bounded array, 1 `ReentrantLock` |
| `LinkedBlockingQueue` | $O(1)$ (`peek`) | $O(1)$ (`offer`/`poll`) | No | Separate head/tail `ReentrantLock`s |
| `ConcurrentLinkedQueue` | $O(1)$ (`peek`) | $O(1)$ (`offer`/`poll`) | No | Lock-free Michael-Scott CAS queue |

## 4. When to Use (and When NOT to Use)

- **Use `ConcurrentHashMap` when:** multiple threads read/write a shared map, or building thread-safe caches/counters (`merge`, `computeIfAbsent`).
- **Use `CopyOnWriteArrayList` when:** reads vastly outnumber writes (e.g., event listener lists, configuration snapshots).
- **Use `BlockingQueue` when:** implementing producer-consumer pipelines or bounded thread-pool task queues.
- **Do NOT use concurrent collections in single-threaded DSA problems:** they add `volatile` memory barriers, CAS/lock overhead, and disallow `null`s (`ConcurrentHashMap`), making them slower than `HashMap` / `ArrayList` / `ArrayDeque`.

## 5. Iteration & Atomicity Rules

- **Compound actions must use atomic methods:** Even with `ConcurrentHashMap`, `if (!map.containsKey(k)) map.put(k, v)` is a race condition! Always use `putIfAbsent`, `computeIfAbsent`, `compute`, or `merge`.
- **Keep `computeIfAbsent` lambdas fast & side-effect-free:** `ConcurrentHashMap` holds the bucket lock while the mapping function runs; never recursively modify the same `ConcurrentHashMap` inside `computeIfAbsent` (can deadlock or throw `IllegalStateException`).
- **`size()` on `ConcurrentLinkedQueue` is $O(n)$:** It traverses the linked nodes; use `isEmpty()` instead of `size() == 0`.

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| Check-then-act on `ConcurrentHashMap` (`get` + `put`) | Lost updates under concurrency | Use `merge(k, 1, Integer::sum)` or `computeIfAbsent`. |
| Inserting `null` key/value into `ConcurrentHashMap` or `ArrayBlockingQueue` | `NullPointerException` | Use sentinel objects or `Optional` wrappers. |
| Using `CopyOnWriteArrayList` for write-heavy workloads | $O(n)$ array copy on every write $\to$ $O(n^2)$ total + GC | Use `ConcurrentLinkedQueue` or `ConcurrentHashMap.newKeySet()`. |
| Calling `ConcurrentLinkedQueue.size()` in a loop | $O(n)$ traversal per call | Use `isEmpty()` or maintain an `AtomicInteger`. |
| Iterating `Collections.synchronizedList` without a `synchronized` block | `ConcurrentModificationException` | Wrap the entire iteration in `synchronized (syncList) { ... }` or use `CopyOnWriteArrayList`. |

## 7. Usage Snippets

### 7.1 Atomic Multi-Threaded Frequency Counter (`ConcurrentHashMap.merge`)
```java
// dsa/collections/ConcurrentMapMergeDemo.java
ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();
// Safe across threads without external locking:
counts.merge("key", 1, Integer::sum);

// Concurrent Set via ConcurrentHashMap:
Set<String> concurrentSet = ConcurrentHashMap.newKeySet();
concurrentSet.add("node-1");
```

### 7.2 Bounded Producer-Consumer Queue (`ArrayBlockingQueue`)
```java
// dsa/collections/BlockingQueueDemo.java
BlockingQueue<Integer> bq = new ArrayBlockingQueue<>(2);
boolean ok1 = bq.offer(10); // true
boolean ok2 = bq.offer(20); // true
boolean ok3 = bq.offer(30); // false (full, non-blocking offer)
Integer first = bq.poll();  // 10 (non-blocking)
```

**Verified:** Unit tests in `CollectionsPart3SnippetsTest.testNote15Concurrent()` (4 threads $\times$ 5,000 `ConcurrentHashMap.merge` updates + `ArrayBlockingQueue` capacity/poll checks) compiled with `javac --release 25 -Xlint:all` and passed.

## 8. DSA & Concurrency Design Problems

1. **Thread-Safe Bounded Blocking Queue** — Implement `enqueue`/`dequeue` with `ReentrantLock` + `Condition`s. *(See also: LeetCode 1188)*
2. **Thread-Safe LRU Cache / Concurrent Rate Limiter** — Partitioned locks or `ConcurrentHashMap` + `AtomicLong` / `Deque`.
3. **Web Crawler Multithreaded** — `ConcurrentHashMap.newKeySet()` for visited URLs + `BlockingQueue` or `CompletableFuture`. *(See also: LeetCode 1242)*

## 9. Interview Questions & Answers

<details>
<summary>1. Why does <code>ConcurrentHashMap</code> forbid <code>null</code> keys and values while <code>HashMap</code> allows them?</summary>

In `HashMap`, `get(k) == null` can be disambiguated with `containsKey(k)` in a single thread. In `ConcurrentHashMap`, between `get(k)` and `containsKey(k)` another thread could insert or remove `k`, making `null` ambiguous. Forbidding `null` guarantees that `get(k) == null` unambiguously means "not present at that moment."

</details>

<details>
<summary>2. How did <code>ConcurrentHashMap</code> evolve from Java 7 to Java 8+?</summary>

Java 7 used fixed `Segment` locks (16 segments by default). Java 8+ replaced segments with a flat `Node[]` table using lock-free CAS for empty bins and `synchronized` on only the individual bucket head node for occupied bins, plus Red-Black treeification for high-collision buckets.

</details>

<details>
<summary>3. When would you choose <code>CopyOnWriteArrayList</code> over <code>Collections.synchronizedList</code>?</summary>

Choose `CopyOnWriteArrayList` when reads and iterations are frequent and writes are rare (e.g., observer/listener lists), because reads and iterators are lock-free and never throw `ConcurrentModificationException`.

</details>

## 10. Quick Revise Card

- **Map:** `ConcurrentHashMap` (CAS + per-bin lock, no `null`s, use `merge`/`computeIfAbsent`).
- **Sorted Map:** `ConcurrentSkipListMap` ($O(\log n)$ lock-free skip list).
- **Read-Heavy List:** `CopyOnWriteArrayList` ($O(1)$ lock-free read, $O(n)$ write).
- **Queue:** `ArrayBlockingQueue` / `LinkedBlockingQueue` (blocking), `ConcurrentLinkedQueue` (lock-free, `size()` is $O(n)$).
- **60-Second Spoken Recap:** "Use `java.util.concurrent` collections instead of `Vector`, `Hashtable`, or `Collections.synchronized*`. `ConcurrentHashMap` uses CAS plus per-bucket locking and atomic `merge`/`computeIfAbsent`; `CopyOnWriteArrayList` trades $O(n)$ write copies for lock-free snapshot reads; and `BlockingQueue` coordinates producers and consumers."

## 11. Further Reading

- [Oracle JDK 25 `java.util.concurrent` Package Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/package-summary.html)
- [Oracle JDK 25 `ConcurrentHashMap` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)

---

**Navigation:** [<- Previous](./14-streams-for-dsa-when-not-to.md) | [Module Index](./README.md) | [Next ->](./16-choosing-the-right-collection.md)
