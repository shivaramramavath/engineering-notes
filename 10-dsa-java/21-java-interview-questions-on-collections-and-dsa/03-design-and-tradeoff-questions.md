# 03. Design and Trade-Off Questions

> Scenario-based Java DSA & Collections design Q&A: choosing the right collection, LRU/LFU cache trade-offs, lazy deletion vs indexed heap, `BitSet` vs `HashSet`, and concurrent data structure designs.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [01. HashMap Deep-Dive](./01-hashmap-deep-dive-questions.md), [02. Complexity and Analysis](./02-complexity-and-analysis-questions.md) |
| **Java Version** | Java 17+ (`SequencedCollection` / `SequencedMap` tagged `(Java 21+)`; verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Contents
1. [Collection Selection Trade-Offs (Q1–Q7)](#1-collection-selection-trade-offs-q1q7)
2. [Cache & Key-Value Design: LRU, LFU, TTL (Q8–Q13)](#2-cache--key-value-design-lru-lfu-ttl-q8q13)
3. [Heap & Priority Queue Trade-Offs (Q14–Q17)](#3-heap--priority-queue-trade-offs-q14q17)
4. [Memory & Primitive Specialization (Q18–Q21)](#4-memory--primitive-specialization-q18q21)
5. [Concurrency & Thread-Safe Designs (Q22–Q25)](#5-concurrency--thread-safe-designs-q22q25)

---

## 1. Collection Selection Trade-Offs (Q1–Q7)

<details>
<summary>1. When would you choose <code>TreeMap</code> over <code>HashMap</code> (and vice versa)?</summary>

- **Choose `HashMap`:** You only need exact-key lookup, insertion, and deletion in $O(1)$ average time, keys do not need ordering, and keys have good `hashCode()`/`equals()`.
- **Choose `TreeMap`:** You need **sorted key iteration**, **range queries** (`subMap(lo, hi)`), or **nearest-neighbor queries** (`floorKey`, `ceilingKey`, `lowerKey`, `higherKey`) in guaranteed $O(\log n)$ time—or you need worst-case $O(\log n)$ bounds without hash-collision risk.

</details>

<details>
<summary>2. When would you choose <code>LinkedHashMap</code> over <code>HashMap</code> + <code>ArrayList</code>?</summary>

If you need **$O(1)$ key lookup** *plus* **deterministic insertion order** (or LRU access order) and **$O(1)$ deletion**, `LinkedHashMap` handles both in one structure. Maintaining a separate `HashMap` + `ArrayList` makes deletion $O(n)$ (shifting the `ArrayList`), whereas `LinkedHashMap` unlinks the node in $O(1)$.

</details>

<details>
<summary>3. Compare <code>ArrayDeque</code> vs <code>LinkedList</code> when implementing a Queue, Stack, or Sliding-Window Deque.</summary>

`ArrayDeque` wins in almost every scenario:
- Contiguous circular `Object[]` array gives better CPU cache locality and zero per-node object allocation.
- No `List` overhead (`get(i)` is not needed for queue/stack/deque).
Only choose `LinkedList` if you specifically need **`null` elements** inside the queue/deque, or you hold a `ListIterator` to insert/remove in the middle in $O(1)$ after positioning.

</details>

<details>
<summary>4. You need a collection supporting $O(1)$ <code>insert</code>, $O(1)$ <code>remove</code>, and $O(1)$ <code>getRandom</code>. How do you design it?</summary>

Combine an **`ArrayList<T>`** and a **`HashMap<T, Integer>`** (mapping value $\to$ index in `ArrayList`):
- **`insert(val)`:** Append `val` to the end of `ArrayList` and record `map.put(val, list.size() - 1)` in $O(1)$ amortized.
- **`remove(val)`:** Look up `idx = map.get(val)`. **Swap** `list.get(idx)` with the last element `last = list.get(list.size() - 1)`, update `map.put(last, idx)`, then `list.remove(list.size() - 1)` and `map.remove(val)` in $O(1)$!
- **`getRandom()`:** Pick `list.get(rand.nextInt(list.size()))` in $O(1)$.
*(If duplicates are allowed, map `T -> Set<Integer>` of indices.)*

</details>

<details>
<summary>5. How do you choose between <code>List.of</code>, <code>Collections.unmodifiableList</code>, and <code>List.copyOf</code>?</summary>

- **`List.of(a, b, c)`:** Fixed-size immutable list from known elements; rejects `null`.
- **`List.copyOf(existingList)` (Java 10+):** Creates an independent immutable snapshot; safe against later mutations to `existingList`; rejects `null`.
- **`Collections.unmodifiableList(existingList)`:** Creates a read-only **view** (zero copy); allows `null`, but changes to `existingList` remain visible through the view. Use only when you control `existingList` or intentionally want a live read-only view.

</details>

<details>
<summary>6. When is <code>IdentityHashMap</code> the right choice over <code>HashMap</code>?</summary>

Use `IdentityHashMap` when **object identity (`==`)** matters more than value equality (`equals()`):
- Cycle detection during deep-cloning or graph serialization (two distinct objects may be `.equals()`, e.g., two empty `ArrayList`s, but are different nodes in the object graph).
- Attaching metadata to specific object instances without invoking potentially expensive or buggy `equals()`/`hashCode()`.

</details>

<details>
<summary>7. How do you model a sparse matrix or sparse graph adjacency list in Java?</summary>

- **Sparse graph ($V$ vertices, $E \ll V^2$ edges):** `List<List<int[]>>` (or `ArrayList<int[]>[]`) for dense vertex IDs `0..V-1`, or `HashMap<Integer, List<int[]>>` for arbitrary sparse vertex IDs.
- **Sparse 2D matrix:** `HashMap<Long, Integer>` packing `(row, col)` into a single `long` key `((long) row << 32) | (col & 0xFFFFFFFFL)` (avoids allocating `Pair` objects per cell!).

</details>

---

## 2. Cache & Key-Value Design: LRU, LFU, TTL (Q8–Q13)

<details>
<summary>8. Compare implementing an LRU Cache with <code>LinkedHashMap</code> vs a custom <code>HashMap</code> + Doubly-Linked List.</summary>

- **`LinkedHashMap` (`accessOrder = true` + `removeEldestEntry`):** ~15 lines of code, $O(1)$ `get`/`put`, battle-tested in the JDK. Best for production Java when standard LRU semantics suffice.
- **Custom `HashMap<K, Node>` + Doubly-Linked List (with sentinel `head`/`tail`):** Explicit control over node lifecycle, easier to extend to **LFU**, **TTL expiration**, **weighted eviction** (by byte size instead of entry count), or **sharded locking**. In coding interviews, interviewers usually expect the custom `HashMap` + DLL to verify pointer-manipulation skills.

</details>

<details>
<summary>9. Why is an LFU (Least Frequently Used) cache harder than LRU, and how do you achieve $O(1)$ for both <code>get</code> and <code>put</code>?</summary>

In LRU, every access moves the node to a single fixed end (`tail`). In LFU, an access increments `freq` by `1`, so the node must move to the bucket for `freq + 1`, and eviction must find the **minimum frequency** `minFreq` in $O(1)$.
**$O(1)$ Design:**
1. `keyToNode`: `HashMap<K, Node>` storing `(key, val, freq)`.
2. `freqToList`: `HashMap<Integer, DoublyLinkedList>` (or `LinkedHashSet<Node>`) where each frequency bucket maintains insertion/recency order for FIFO/LRU tie-breaking.
3. Track `int minFreq`: incremented only when `freqToList.get(minFreq)` becomes empty on an access; reset to `1` whenever a brand-new key is inserted.

</details>

<details>
<summary>10. What are the trade-offs between LRU and LFU in real-world caching?</summary>

- **LRU:** Adapts quickly to changing working sets, simple $O(1)$ implementation. **Weakness:** A single sequential scan (e.g., full table scan) larger than cache capacity flushes out hot items ("cache pollution").
- **LFU:** Protects truly hot items from one-off scans. **Weakness:** "Frequency pollution" — an item that was hot an hour ago retains a high frequency count and refuses to be evicted even when no longer needed (mitigated in practice by aging/decay or TinyLFU).

</details>

<details>
<summary>11. How do you add TTL (Time-To-Live) expiration to an in-memory cache?</summary>

Two complementary mechanisms:
1. **Lazy expiration on read:** Store `expiresAtNanos` in each entry; on `get(key)`, if `System.nanoTime() > entry.expiresAtNanos`, delete and return `null`.
2. **Active background/amortized cleanup:**
   - If all entries share a **fixed TTL**, entries expire in insertion order — use a `LinkedHashMap` / `ArrayDeque` and evict expired entries from the head in $O(1)$ amortized!
   - If entries have **per-key variable TTLs**, maintain a min-heap (`PriorityQueue`) keyed by `expiresAtNanos` (with lazy deletion or version counters on updates) to purge expired keys in $O(\log n)$.

</details>

<details>
<summary>12. Why use <code>System.nanoTime()</code> instead of <code>System.currentTimeMillis()</code> for TTL and elapsed-time checks?</summary>

`System.currentTimeMillis()` reads wall-clock time, which can **jump backward or forward** due to NTP clock sync or DST/manual adjustments. `System.nanoTime()` is a **monotonic** high-resolution timer meant specifically for measuring elapsed intervals and expirations.

</details>

<details>
<summary>13. How do you design a <code>TimeMap</code> (key-value store with timestamped <code>set</code> and floor-timestamp <code>get</code>)?</summary>

Since timestamps for a given key typically arrive in non-decreasing order:
- **Option A (`HashMap<String, List<Pair>>` + binary search):** Append `(timestamp, value)` in $O(1)$; `get(key, t)` binary-searches for the largest timestamp `<= t` in $O(\log k)$. Lower memory overhead and faster cache locality than `TreeMap`.
- **Option B (`HashMap<String, TreeMap<Integer, String>>`):** Supports out-of-order `set` timestamps via `tree.floorEntry(t)` in $O(\log k)$, at higher per-node memory cost.

</details>

---

## 3. Heap & Priority Queue Trade-Offs (Q14–Q17)

<details>
<summary>14. In Dijkstra's algorithm or dynamic Top-K, compare Lazy Deletion with <code>PriorityQueue</code> vs an Indexed Binary Heap vs <code>TreeSet</code>.</summary>

| Approach | Decrease-Key / Update | Pop Min | Memory & Complexity | Best When |
| :--- | :--- | :---: | :--- | :--- |
| **`PriorityQueue` + Lazy Deletion** | $O(\log E)$ (push new entry) | $O(\log E)$ (skip stale) | Simple; duplicates stay in heap until popped | Sparse graphs, interviews, competitive programming |
| **Custom Indexed Binary Heap** | $O(\log V)$ (in-place sift-up) | $O(\log V)$ | Needs `pos[v]` array; zero stale entries | Dense graphs or strict memory limits |
| **`TreeSet` (or `TreeMap`)** | $O(\log V)$ (`remove` + `add`) | $O(\log V)$ | High constant factor (RB-tree nodes); requires unique tie-breaking | Need both min and max (`pollFirst` + `pollLast`) |

</details>

<details>
<summary>15. How do you find the Top-K largest elements from a stream of $N$ items ($N \gg K$): min-heap of size $K$ vs sorting vs Quickselect?</summary>

- **Full sort:** $O(N \log N)$ time, $O(N)$ space — wasteful if $K \ll N$.
- **Quickselect:** $O(N)$ average time, $O(1)$ space — **requires all $N$ elements in memory** (offline, not streaming).
- **Min-heap (`PriorityQueue`) of size $K$:** $O(N \log K)$ time, **$O(K)$ space** — works on unbounded streams without storing all $N$ elements!

</details>

<details>
<summary>16. How do you design a Sliding Window Median data structure?</summary>

Use **two heaps** (a max-heap `lo` for the smaller half, a min-heap `hi` for the larger half):
- **Option A (`PriorityQueue` + Lazy Deletion HashMap):** Maintain `loSize` and `hiSize` (valid counts excluding lazily deleted items), rebalance based on valid sizes, and prune stale tops before `peek()`/`poll()`. Fast constant factor, $O(n \log k)$ total.
- **Option B (Two `TreeSet<Integer>` storing indices):** Break ties by index (`Integer.compare(nums[a], nums[b])` then `Integer.compare(a, b)`). `remove(outgoingIndex)` is true $O(\log k)$ with no stale elements, at slightly higher RB-tree constant factor.

</details>

<details>
<summary>17. When should you use a Bucket / Counting approach instead of a <code>PriorityQueue</code> for Top-K Frequent Elements?</summary>

When frequencies are bounded by $n$ (the array length):
- `PriorityQueue` takes $O(n \log k)$ time.
- **Bucket Sort** (`List<Integer>[] buckets = new List[n + 1]`) groups elements by frequency and scans from `n` down to `1`, running in **$O(n)$** worst-case time!

</details>

---

## 4. Memory & Primitive Specialization (Q18–Q21)

<details>
<summary>18. Compare <code>BitSet</code> vs <code>boolean[]</code> vs <code>HashSet&lt;Integer&gt;</code> for tracking seen integers in $[0, 10^7)$.</summary>

- **`HashSet<Integer>`:** ~560 MB+ (boxed `Integer` + `HashMap.Node` + table), slow GC. **Avoid** for dense integer ranges.
- **`boolean[10_000_000]`:** ~10 MB (1 byte per `boolean` in HotSpot), $O(1)$ array indexing.
- **`BitSet(10_000_000)`:** **~1.25 MB** (1 bit per element, packed in `long[]`), plus $O(n / 64)$ bitwise `and`, `or`, `xor`, and `cardinality()` (popcount)!
Use `BitSet` for dense non-negative integer sets (e.g., Sieve of Eratosthenes, subset-sum bitset DP, graph reachability bitsets).

</details>

<details>
<summary>19. Why use <code>EnumSet</code> and <code>EnumMap</code> instead of <code>HashSet</code> and <code>HashMap</code> for enum keys?</summary>

- **`EnumSet`:** Represented as a 64-bit `long` bitmask (or `long[]` for $>64$ constants). Zero hashing, zero object allocation per element, $O(1)$ set operations.
- **`EnumMap`:** Backed by a flat `Object[]` indexed by `key.ordinal()`. Zero hashing, zero collisions, predictable cache-friendly memory layout, and iteration in enum declaration order.

</details>

<details>
<summary>20. Why do high-performance Java DSA solutions prefer flat <code>int[]</code> arrays (e.g., CSR / forward-star or <code>int[n]</code>) over <code>List&lt;Integer&gt;</code>?</summary>

`List<Integer>` boxes every `int` into a heap-allocated `Integer` object (16 bytes + 4-byte reference = 20 bytes vs 4 bytes for `int`), causes pointer chasing (cache misses), and triggers GC pauses. Flat `int[]` arrays (or `int[26]` for lowercase letters instead of `HashMap<Character, Integer>`) are typically 5x–10x faster and use 5x less memory.

</details>

<details>
<summary>21. How do you represent a Trie node when the alphabet is lowercase English letters vs arbitrary Unicode?</summary>

- **Lowercase English (`'a'..'z'`):** Fixed `TrieNode[26]` child array — $O(1)$ lookup, no hashing.
- **Arbitrary Unicode / large sparse alphabet:** `HashMap<Character, TrieNode>` (or `Int2Object` / sorted array for small degree) — avoids allocating 65,536-slot arrays per node.

</details>

---

## 5. Concurrency & Thread-Safe Designs (Q22–Q25)

<details>
<summary>22. How do you build a thread-safe hit counter or frequency map under high concurrency?</summary>

Use `ConcurrentHashMap<String, LongAdder>` with:
```java
// Thread-safe atomic increment without lock contention on the value
counts.computeIfAbsent(key, k -> new LongAdder()).increment();
```
`LongAdder` stripes increments across internal cells under contention, outperforming `AtomicLong` and avoiding `ConcurrentHashMap.merge(key, 1L, Long::sum)` bucket-lock contention on hot keys.

</details>

<details>
<summary>23. Compare <code>CopyOnWriteArrayList</code> vs <code>Collections.synchronizedList</code> vs <code>ConcurrentLinkedQueue</code>.</summary>

- **`CopyOnWriteArrayList`:** Best when reads/iterations vastly outnumber writes (e.g., event listeners). Lock-free reads, $O(n)$ array copy on every write.
- **`Collections.synchronizedList`:** Single coarse mutex on every method; requires external `synchronized (list)` around iteration. Poor scalability.
- **`ConcurrentLinkedQueue`:** Lock-free CAS-based FIFO queue for multi-producer / multi-consumer unbounded queues (`size()` is $O(n)$!).

</details>

<details>
<summary>24. When would you choose <code>ReentrantReadWriteLock</code> (or <code>StampedLock</code>) over <code>synchronized</code> for a custom cache?</summary>

When the workload is **read-heavy** (e.g., 95% `get`, 5% `put`), `synchronized` serializes all readers. A `ReentrantReadWriteLock` allows **multiple concurrent readers** while still giving writers exclusive access. (Note: an LRU cache that mutates linked-list pointers on `get` turns reads into writes—in that case, sharded locks across $K$ segments or a `ConcurrentHashMap` + approximate/batched LRU buffer is preferred.)

</details>

<details>
<summary>25. How do you design a bounded blocking queue for a Producer-Consumer system?</summary>

- **Using JDK built-ins:** `ArrayBlockingQueue` (fixed capacity, single lock, zero node allocation) or `LinkedBlockingQueue` (separate `putLock`/`takeLock` for higher producer/consumer parallelism).
- **From scratch:** Circular `Object[]` buffer + `ReentrantLock` + **two `Condition`s** (`notFull` and `notEmpty`). Always await conditions inside a **`while` loop** (never `if`) to guard against spurious wakeups, and use `signal()` / `signalAll()` appropriately.

</details>

---

**Navigation:** [<- Previous](./02-complexity-and-analysis-questions.md) | [Module Index](./README.md) | [Next ->](./04-output-based-java-snippet-questions.md)
