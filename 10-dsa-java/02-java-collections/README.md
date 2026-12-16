# Module 02: Java Collections for DSA

> Mastering the Java Collections Framework (`java.util`) from internals to interview-grade complexity trade-offs.

| Attribute | Value |
| :--- | :--- |
| **Module** | `02-java-collections` |
| **Prerequisites** | [Module 01: Java Toolbox](../01-java-toolbox/README.md) |
| **Java Version** | Java 17+ baseline; Java 21+ `SequencedCollection` / `SequencedMap` tagged `(Java 21+)` |
| **Language Reference** | [Java 08 — Collections (Language Track)](../../01-languages/java/08-collections/README.md) |
| **Status** | Active |

---

## Module Roadmap (18 Notes)

| # | Note | Focus |
| :---: | :--- | :--- |
| `00` | [Collections Framework Map](./00-collections-framework-map.md) | `Collection` vs `Map` hierarchy, `RandomAccess`, `SequencedCollection` `(Java 21+)`, interface-first design |
| `01` | [List: ArrayList, LinkedList, and Legacy](./01-list-arraylist-linkedlist-and-legacy.md) | Dynamic array growth (`1.5x`), `subList` traps, why `LinkedList` and `Stack`/`Vector` lose in DSA |
| `02` | [Set: HashSet, LinkedHashSet, TreeSet](./02-set-hashset-linkedhashset-treeset.md) | Hashing vs insertion-ordered vs Red-Black tree sets, `NavigableSet` range queries |
| `03` | [Map: HashMap Internals](./03-map-hashmap-internals.md) | Buckets, `(n - 1) & hash`, load factor `0.75f`, treeification (`8`/`6`/`64`), `computeIfAbsent` |
| `04` | [LinkedHashMap and LRU Cache](./04-linkedhashmap-and-lru.md) | Insertion vs access order, `removeEldestEntry`, $O(1)$ custom LRU cache |
| `05` | [TreeMap and Navigable Operations](./05-treemap-and-navigable-operations.md) | Red-Black tree maps, `floor`/`ceiling`/`lower`/`higher`, sweep-line & multiset patterns |
| `06` | [EnumMap, IdentityHashMap, WeakHashMap](./06-enummap-identitymap-weakhashmap.md) | Specialized maps: array-backed enum maps, `==` identity keys, GC-aware caches |
| `07` | [Queue and Deque: ArrayDeque](./07-queue-and-deque-arraydeque.md) | Circular array deque, BFS queues, monotonic deques, stack replacement |
| `08` | [PriorityQueue Internals and Comparators](./08-priorityqueue-internals-and-comparators.md) | Binary min-heap, `O(n)` `remove(Object)`, lazy deletion for missing decrease-key |
| `09` | [BitSet](./09-bitset.md) | Compact bit arrays, `O(n/64)` set operations, subset-sum and sieve optimizations |
| `10` | [Collections and Arrays Utilities](./10-collections-and-arrays-utilities.md) | `Arrays.sort`, `binarySearch`, `fill`, `copyOf`, `Collections.frequency`, `disjoint` |
| `11` | [Comparators and Sorting](./11-comparators-and-sorting.md) | `Comparable` vs `Comparator`, overflow-safe `Integer.compare`, Dual-Pivot Quicksort vs TimSort |
| `12` | [Iterators, Fail-Fast, and ConcurrentModification](./12-iterators-fail-fast-and-concurrentmodification.md) | `modCount`, `ConcurrentModificationException`, safe `Iterator.remove()` and `removeIf()` |
| `13` | [Immutable and Unmodifiable Collections](./13-immutable-and-unmodifiable-collections.md) | `List.of` / `Map.of` vs `Collections.unmodifiableList`, defensive copies, `null` rules |
| `14` | [Streams for DSA: When Not To](./14-streams-for-dsa-when-not-to.md) | Allocation/boxing overhead in tight loops vs clean conversions (`int[]` ↔ `List<Integer>`) |
| `15` | [Concurrent Collections Overview](./15-concurrent-collections-overview.md) | `ConcurrentHashMap`, `CopyOnWriteArrayList`, `BlockingQueue` (system/concurrency interviews) |
| `16` | [Choosing the Right Collection](./16-choosing-the-right-collection.md) | Decision matrix by operation, ordering, nullability, and memory footprint |
| `17` | [Building Your Own Collections](./17-building-your-own-collections.md) | Implementing custom `HashMap`, `ArrayList`, `LRUCache`, and `IndexedHeap` from scratch |

---

## Core DSA Guardrails for This Module

1. **Never use `Stack` or `Vector`:** Both are legacy synchronized classes from Java 1.0; use `ArrayDeque` for stacks/queues and `ArrayList` for dynamic lists.
2. **Never use subtraction in `Comparator`:** `(a, b) -> a - b` overflows on `Integer.MIN_VALUE`; always use `Integer.compare(a, b)` or `Comparator.comparingInt(...)`.
3. **Never compare `Integer` with `==`:** `Integer.valueOf` only guarantees caching for `[-128, 127]`.
4. **Never mutate a collection inside an enhanced `for` loop:** Use `Iterator.remove()`, `removeIf()`, or collect keys first.
5. **Know the hidden $O(n)$ traps:** `PriorityQueue.remove(Object)`, `ArrayList.remove(0)`, and `LinkedList.get(i)` are all linear time.

---

**Navigation:** [<- Previous](../01-java-toolbox/README.md) | [Course Index](../README.md) | [Next ->](./00-collections-framework-map.md)
