# Module 20: Design Problems

> Master data-structure design problems: combining hash tables, doubly linked lists, frequency buckets, monotonic stacks, lazy iterators, swap-with-last arrays, and fan-out/heap-merge pipelines to hit strict $O(1)$ or $O(\log N)$ latency contracts.

| Attribute | Value |
| :--- | :--- |
| **Module** | `20-design-problems` |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [Module 05: Hashing](../05-hashing/README.md), [Module 09: Linked Lists](../09-linked-lists/README.md), [Module 10: Stacks & Queues](../10-stacks-and-queues/README.md), [Module 11: Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md), [Module 13: Tries](../13-tries-and-string-structures/README.md) |
| **Notes** | 12 core notes (`00`–`11`) + verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **LLD Companion** | [System Design — Low-Level Design (LLD)](../../09-system-design/12-low-level-design/README.md) (for SOLID, GoF patterns, and locking/concurrency) |
| **Status** | Active (Part 1 `00`–`05` Complete) |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [LRU Cache](./00-lru-cache.md) | `LinkedHashMap` access-order, HashMap + Doubly Linked List, TTL expiry, Segmented LRU, weight-bounded eviction | P1–P5 (Easy -> Hard) |
| `01` | [LFU Cache](./01-lfu-cache.md) | `minFreq` pointer, doubly-linked frequency buckets, `AllOne` $O(1)$ buckets, frequency-capped arrays, Window-LRU + Main-LFU | P1–P5 (Easy -> Hard) |
| `02` | [Min Stack & Max Stack](./02-min-stack-and-max-stack.md) | Paired value-min stack, `long`-encoded difference stack, lazy bottom-$k$ increment, two-stack MinMax queue, DLL + `TreeMap` `MaxStack` | P1–P5 (Easy -> Hard) |
| `03` | [Iterator Design](./03-iterator-design.md) | One-element lookahead buffer, explicit `ListIterator` stack, 2D empty-row skip cursor, RLE cursor, $k$-way min-heap merge | P1–P5 (Easy -> Hard) |
| `04` | [RandomizedSet & Insert-Delete-GetRandom](./04-randomized-set-and-insert-delete-getrandom.md) | Swap-with-last array + `HashMap`, prefix-sum binary search, multiset index sets, blacklist tail remapping, 2D rectangle lattice sampling | P1–P5 (Easy -> Hard) |
| `05` | [Twitter Feed & News Feed Design](./05-twitter-feed-and-news-feed-design.md) | Tombstone post store, pull $k$-way heap merge, push bounded `ArrayDeque` timeline, hybrid celebrity threshold, engagement-ranked feed | P1–P5 (Easy -> Hard) |
| `06` | [Hit Counter & Rate Limiter Design](./06-hit-counter-and-rate-limiter-design.md) | Circular time-bucket ring buffer, sliding window log, token bucket, leaky bucket, per-key rate limiting | P1–P5 (Easy -> Hard) |
| `07` | [Time-Based Key-Value Store](./07-time-based-key-value-store.md) | Monotonic timestamp lists + binary search, `TreeMap.floorEntry`, versioned snapshots, TTL-pruned history | P1–P5 (Easy -> Hard) |
| `08` | [Trie & Autocomplete Design](./08-trie-and-autocomplete-design.md) | Prefix trie, top-$k$ cached nodes, wildcard `.` DFS, frequency-ranked search history, compressed radix nodes | P1–P5 (Easy -> Hard) |
| `09` | [Snapshot & Undo Structures](./09-snapshot-and-undo-structures.md) | Sparse per-index version history (`SnapshotArray`), command undo/redo stacks, browser history doubly-linked/two-stack cursor | P1–P5 (Easy -> Hard) |
| `10` | [File System & In-Memory Database Design](./10-file-system-and-in-memory-database-design.md) | Hierarchical path trie, `ls`/`mkdir`/`addContent`, in-memory table indexing, SQL-like projection/filtering, transactional rollbacks | P1–P5 (Easy -> Hard) |
| `11` | [Parking-Lot-Style Data Structure Problems](./11-parking-lot-style-data-structure-problems.md) | Multi-tier slot allocation (`TreeSet` / `PriorityQueue`), reservation interval overlap, underground/transit average tracking, elevator/locker dispatch | P1–P5 (Easy -> Hard) |

---

## Pattern Selection Cheat Sheet

| Signal in Problem | Pattern | Note |
| :--- | :--- | :---: |
| Fixed capacity, evict least recently used in $O(1)$ | `HashMap` + Doubly Linked List (or `LinkedHashMap`) | [`00`](./00-lru-cache.md) |
| Evict least frequently used, tie-break by recency in $O(1)$ | `keyMap` + `freqMap` of DLLs + `minFreq` | [`01`](./01-lfu-cache.md) |
| Stack/Queue with $O(1)$ `getMin` / `getMax` or $O(\log N)$ `popMax` | Auxiliary monotonic state or DLL + `TreeMap` | [`02`](./02-min-stack-and-max-stack.md) |
| Lazy streaming over nested, jagged, RLE, or $k$ sorted sources | Lookahead buffer, explicit stack, or $k$-way min-heap | [`03`](./03-iterator-design.md) |
| $O(1)$ `insert`, `remove`, and uniform/weighted `getRandom` | Swap-with-last `ArrayList` + `HashMap` / prefix sums | [`04`](./04-randomized-set-and-insert-delete-getrandom.md) |
| Social timeline, follow/unfollow, top-$k$ recent or ranked posts | Pull $k$-way merge vs Push ring buffer vs Hybrid fan-out | [`05`](./05-twitter-feed-and-news-feed-design.md) |
| Count events in last $W$ seconds; throttle bursts | Ring-buffer buckets, sliding log, token bucket | [`06`](./06-hit-counter-and-rate-limiter-design.md) |
| Query key value at or before timestamp $t$ | Per-key `(time, val)` list + binary search / `TreeMap` | [`07`](./07-time-based-key-value-store.md) |
| Prefix search, top-$k$ suggestions, wildcard matching | Trie with per-node top-$k$ cache or DFS | [`08`](./08-trie-and-autocomplete-design.md) |
| Point-in-time array snapshots, undo/redo, browser navigation | Per-index version list + binary search / two stacks | [`09`](./09-snapshot-and-undo-structures.md) |
| Path-based directories/files, in-memory records & queries | Path trie + sorted children / secondary hash & tree indices | [`10`](./10-file-system-and-in-memory-database-design.md) |
| Assign/release numbered resources, track transit averages | `PriorityQueue` / `TreeSet` free pools + state maps | [`11`](./11-parking-lot-style-data-structure-problems.md) |

---

## Practice Problems Index (`00`–`05`)

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :--- |
| 00.1 | Access-Ordered Cache via `LinkedHashMap` | `Easy` | `LinkedHashMap` Access-Order | [`00`](./00-lru-cache.md#problem-1-access-ordered-cache-via-linkedhashmap-easy--pattern-linkedhashmap-access-order) |
| 00.2 | Custom Doubly-Linked-List LRU Cache | `Easy` | HashMap + Doubly Linked List | [`00`](./00-lru-cache.md#problem-2-custom-doubly-linked-list-lru-cache-easy--pattern-hashmap--doubly-linked-list) |
| 00.3 | TTL-Aware LRU Cache | `Medium` | LRU + TTL Expiration | [`00`](./00-lru-cache.md#problem-3-ttl-aware-lru-cache-medium--pattern-lru--ttl-expiration) |
| 00.4 | Probation-Protected Segmented LRU Cache | `Medium` | Two-Level Segmented LRU (SLRU) | [`00`](./00-lru-cache.md#problem-4-probation-protected-segmented-lru-cache-medium--pattern-two-level-segmented-lru-slru) |
| 00.5 | Weight-Bounded LRU Cache | `Hard` | Byte-Weighted LRU Cache | [`00`](./00-lru-cache.md#problem-5-weight-bounded-lru-cache-hard--pattern-byte-weighted-lru-cache) |
| 01.1 | Frequency-Tracked Key Min/Max Store | `Easy` | Frequency Map + Sorted Buckets | [`01`](./01-lfu-cache.md#problem-1-frequency-tracked-key-minmax-store-easy--pattern-frequency-map--sorted-buckets) |
| 01.2 | $O(1)$ LFU Cache | `Medium` | HashMap + Doubly-Linked Frequency Buckets | [`01`](./01-lfu-cache.md#problem-2-o1-lfu-cache-medium--pattern-hashmap--doubly-linked-frequency-buckets) |
| 01.3 | All-One $O(1)$ Inc/Dec String Tracker | `Medium` | $O(1)$ Doubly-Linked Frequency Buckets | [`01`](./01-lfu-cache.md#problem-3-all-one-o1-incdec-string-tracker-medium--pattern-o1-doubly-linked-frequency-buckets) |
| 01.4 | Frequency-Capped Array-Bucket LFU Cache | `Hard` | Bounded-Frequency Array Buckets | [`01`](./01-lfu-cache.md#problem-4-frequency-capped-array-bucket-lfu-cache-hard--pattern-bounded-frequency-array-buckets) |
| 01.5 | Two-Tier Window-LRU + Main-LFU Cache | `Hard` | Window-LRU + Main-LFU Admission | [`01`](./01-lfu-cache.md#problem-5-two-tier-window-lru--main-lfu-cache-hard--pattern-window-lru--main-lfu-admission) |
| 02.1 | Min Stack with $O(1)$ Query | `Easy` | Paired Value-Min Stack | [`02`](./02-min-stack-and-max-stack.md#problem-1-min-stack-with-o1-query-easy--pattern-paired-value-min-stack) |
| 02.2 | $O(1)$ Auxiliary-Space Min Stack | `Easy` | Long-Encoded Difference Stack | [`02`](./02-min-stack-and-max-stack.md#problem-2-o1-auxiliary-space-min-stack-easy--pattern-long-encoded-difference-stack) |
| 02.3 | Stack with $O(1)$ Bottom-$k$ Lazy Increment | `Medium` | Lazy Bottom-$k$ Increment Array | [`02`](./02-min-stack-and-max-stack.md#problem-3-stack-with-o1-bottom-k-lazy-increment-medium--pattern-lazy-bottom-k-increment-array) |
| 02.4 | FIFO Queue with $O(1)$ Amortized Min & Max | `Medium` | Two-Stack Amortized $O(1)$ Queue | [`02`](./02-min-stack-and-max-stack.md#problem-4-fifo-queue-with-o1-amortized-min--max-medium--pattern-two-stack-amortized-o1-queue) |
| 02.5 | Max Stack with $O(\log N)$ `popMax` | `Hard` | Doubly Linked List + `TreeMap` | [`02`](./02-min-stack-and-max-stack.md#problem-5-max-stack-with-olog-n-popmax-hard--pattern-doubly-linked-list--treemap) |
| 03.1 | Peeking Iterator | `Easy` | One-Element Lookahead Buffer | [`03`](./03-iterator-design.md#problem-1-peeking-iterator-easy--pattern-one-element-lookahead-buffer) |
| 03.2 | Nested Integer List Flattener | `Easy` | Explicit Stack of `ListIterator`s | [`03`](./03-iterator-design.md#problem-2-nested-integer-list-flattener-easy--pattern-explicit-stack-of-listiterators) |
| 03.3 | 2D Jagged Vector Iterator | `Medium` | 2D Cursor + Empty-Row Skip | [`03`](./03-iterator-design.md#problem-3-2d-jagged-vector-iterator-medium--pattern-2d-cursor--empty-row-skip) |
| 03.4 | Run-Length Encoded Sequence Iterator | `Medium` | Run-Length Decoding Cursor | [`03`](./03-iterator-design.md#problem-4-run-length-encoded-sequence-iterator-medium--pattern-run-length-decoding-cursor) |
| 03.5 | Sorted $k$-List Merging Iterator | `Hard` | $k$-Way Min-Heap Iterator | [`03`](./03-iterator-design.md#problem-5-sorted-k-list-merging-iterator-hard--pattern-k-way-min-heap-iterator) |
| 04.1 | Unique Randomized Set | `Easy` | `ArrayList` + `HashMap` Swap-with-Last | [`04`](./04-randomized-set-and-insert-delete-getrandom.md#problem-1-unique-randomized-set-easy--pattern-arraylist--hashmap-swap-with-last) |
| 04.2 | Weighted Random Index Picker | `Easy` | Prefix Sums + Binary Search | [`04`](./04-randomized-set-and-insert-delete-getrandom.md#problem-2-weighted-random-index-picker-easy--pattern-prefix-sums--binary-search) |
| 04.3 | Randomized Multiset (Duplicates Allowed) | `Medium` | `ArrayList` + `HashMap<Val, Set<Index>>` | [`04`](./04-randomized-set-and-insert-delete-getrandom.md#problem-3-randomized-multiset-duplicates-allowed-medium--pattern-arraylist--hashmapval-setindex) |
| 04.4 | Random Pick Avoiding Blacklist | `Medium` | `HashMap` Remapping to Tail | [`04`](./04-randomized-set-and-insert-delete-getrandom.md#problem-4-random-pick-avoiding-blacklist-medium--pattern-hashmap-remapping-to-tail) |
| 04.5 | Uniform Random Point in Non-Overlapping Rectangles | `Hard` | Area-Weighted Prefix Sums + Lattice Decoding | [`04`](./04-randomized-set-and-insert-delete-getrandom.md#problem-5-uniform-random-point-in-non-overlapping-rectangles-hard--pattern-area-weighted-prefix-sums--lattice-decoding) |
| 05.1 | Single-User Post & Recent Feed Store | `Easy` | Per-User Post List + Tombstone Set | [`05`](./05-twitter-feed-and-news-feed-design.md#problem-1-single-user-post--recent-feed-store-easy--pattern-per-user-post-list--tombstone-set) |
| 05.2 | Pull-Model News Feed ($k$-Way Heap Merge) | `Medium` | Pull-on-Read $k$-Way Heap Merge | [`05`](./05-twitter-feed-and-news-feed-design.md#problem-2-pull-model-news-feed-k-way-heap-merge-medium--pattern-pull-on-read-k-way-heap-merge) |
| 05.3 | Push-Model Bounded Timeline Feed | `Medium` | Fan-Out-on-Write Bounded Timeline | [`05`](./05-twitter-feed-and-news-feed-design.md#problem-3-push-model-bounded-timeline-feed-medium--pattern-fan-out-on-write-bounded-timeline) |
| 05.4 | Hybrid Fan-Out News Feed (Celebrity Threshold) | `Hard` | Hybrid Fan-Out with Celebrity Threshold | [`05`](./05-twitter-feed-and-news-feed-design.md#problem-4-hybrid-fan-out-news-feed-celebrity-threshold-hard--pattern-hybrid-fan-out-with-celebrity-threshold) |
| 05.5 | Engagement-Ranked Feed (Recency + Likes) | `Hard` | Engagement-Ranked Min-Heap Merge | [`05`](./05-twitter-feed-and-news-feed-design.md#problem-5-engagement-ranked-feed-recency--likes-hard--pattern-engagement-ranked-min-heap-merge) |

---

**Navigation:** [<- Previous Module](../19-advanced-data-structures/README.md) | [Course Index](../README.md) | [Start Note 00 ->](./00-lru-cache.md)
