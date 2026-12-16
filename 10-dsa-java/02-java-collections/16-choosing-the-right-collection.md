# Choosing the Right Collection

> A complete DSA decision matrix, Big-O cheat sheet, primitive vs boxed trade-offs, and the "never use" list for Java 17–25.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [Collections Framework Overview](./01-collections-framework-overview.md) through [Concurrent Collections](./15-concurrent-collections-overview.md) |
| **Estimated Time** | 20–30 min |
| **Java Version** | Java 17+ (notes Java 21+ `SequencedCollection` APIs) |
| **Status** | Complete |

## Table of Contents
1. [Decision Flowchart](#1-decision-flowchart)
2. [Master Complexity & Feature Matrix](#2-master-complexity--feature-matrix)
3. [Scenario-by-Scenario Picks for DSA](#3-scenario-by-scenario-picks-for-dsa)
4. [Primitive Arrays vs Boxed Collections](#4-primitive-arrays-vs-boxed-collections)
5. [The "Never Use in Modern Java DSA" List](#5-the-never-use-in-modern-java-dsa-list)
6. [Usage Snippets](#6-usage-snippets)
7. [Quick Revise Card](#7-quick-revise-card)
8. [Further Reading](#8-further-reading)

---

## 1. Decision Flowchart

```mermaid
flowchart TD
    Start["What do you need?"] --> Q1{"Key-Value pairs?"}
    Q1 -->|Yes| M1{"Need sorted keys or floor/ceiling?"}
    M1 -->|Yes| TreeMap["TreeMap&lt;K,V&gt; O(log n)"]
    M1 -->|No| M2{"Need insertion/access order?"}
    M2 -->|Yes| LHM["LinkedHashMap&lt;K,V&gt; O(1)"]
    M2 -->|No| M3{"Enum keys?"}
    M3 -->|Yes| EnumMap["EnumMap&lt;K,V&gt; O(1) array"]
    M3 -->|No| HashMap["HashMap&lt;K,V&gt; O(1) avg"]

    Q1 -->|No| Q2{"Unique elements only?"}
    Q2 -->|Yes| S1{"Sorted / range queries?"}
    S1 -->|Yes| TreeSet["TreeSet&lt;E&gt; O(log n)"]
    S1 -->|No| S2{"Insertion order?"}
    S2 -->|Yes| LHS["LinkedHashSet&lt;E&gt; O(1)"]
    S2 -->|No| HashSet["HashSet&lt;E&gt; O(1) avg"]

    Q2 -->|No| Q3{"Priority / min-max extraction?"}
    Q3 -->|Yes| PQ["PriorityQueue&lt;E&gt; O(log n)"]
    Q3 -->|No| Q4{"Stack / Queue / Deque?"}
    Q4 -->|Yes| AD["ArrayDeque&lt;E&gt; O(1) amortized"]
    Q4 -->|No| AL["ArrayList&lt;E&gt; or primitive[]"]
```

## 2. Master Complexity & Feature Matrix

| Collection | Access / Lookup | Insert / Remove (End) | Insert / Remove (Middle) | Ordered? | Nulls? |
| :--- | :---: | :---: | :---: | :--- | :---: |
| `ArrayList` | $O(1)$ by index | $O(1)$ amortized | $O(n)$ | Insertion | Yes |
| `LinkedList` | $O(n)$ by index | $O(1)$ ends | $O(1)$ *with iterator* | Insertion | Yes |
| `ArrayDeque` | $O(1)$ ends only | $O(1)$ amortized | N/A | Ends only | **No** |
| `PriorityQueue` | $O(1)$ `peek()` | $O(\log n)$ `offer`/`poll` | $O(n)$ `remove(obj)` | Heap order | **No** |
| `HashSet` / `HashMap` | $O(1)$ avg, $O(\log n)$ tree bin | $O(1)$ avg | $O(1)$ avg | Unordered | 1 null key |
| `LinkedHashSet` / `Map` | $O(1)$ avg | $O(1)$ avg | $O(1)$ avg | Insertion / Access | 1 null key |
| `TreeSet` / `TreeMap` | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | Sorted | No (natural) |
| `EnumSet` / `EnumMap` | $O(1)$ bitmask / array | $O(1)$ | $O(1)$ | Enum ordinal | **No** |

## 3. Scenario-by-Scenario Picks for DSA

1. **Stack (DFS, Monotonic Stack, Parentheses):** `ArrayDeque<Integer>` (`push`/`pop`/`peek`) or `int[]` + `top` pointer. Never `Stack`.
2. **Queue / Deque (BFS, 0-1 BFS, Sliding Window Maximum):** `ArrayDeque<Integer>` (`offerLast`/`pollFirst`/`peekLast`). Faster and less memory than `LinkedList`.
3. **Top-$K$ / Dijkstra / Scheduling:** `PriorityQueue<T>` (with `Comparator.comparingInt(...)` — never subtraction!). For Dijkstra decrease-key, push a new entry and use **lazy deletion** (skip stale entries on `poll()`).
4. **Frequency Map / Two-Sum / Prefix-Sum Counts:** `HashMap<K, Integer>` (or `int[]` when domain is small like `[0..25]` or `[0..10^5]`).
5. **LRU Cache:** `LinkedHashMap` with `accessOrder = true` and `removeEldestEntry`, or custom `HashMap` + doubly-linked list.
6. **Predecessor / Successor / Sweep-Line / Range Count:** `TreeMap<K, V>` / `TreeSet<E>` (`floorKey`, `ceilingKey`, `lowerKey`, `higherKey`, `subMap`).
7. **26-letter / Small Finite Enum States:** `int` bitmask, `boolean[26]`, `EnumSet`, or `EnumMap`.

## 4. Primitive Arrays vs Boxed Collections

In Java, an `Integer` object consumes ~16 bytes (+ 4–8 bytes reference), whereas an `int` in `int[]` consumes 4 bytes contiguously in L1/L2 cache:
- **Prefer `int[]` / `long[]` / `boolean[]` when:** size is fixed or bounded ($n \le 10^6$), e.g., DP tables, prefix sums, `visited[]`, frequency arrays over ASCII (`int[128]`), or competitive-programming graph CSR / adjacency arrays.
- **Prefer `ArrayList` / `HashMap` when:** size is unknown/dynamic, keys are sparse or non-integer (`String`, `record`), or you need `NavigableMap` / `HashMap` operations.

## 5. The "Never Use in Modern Java DSA" List

| Legacy / Trap | Why Avoid | Modern Replacement |
| :--- | :--- | :--- |
| `java.util.Stack` | Extends `Vector`, synchronized on every call, $O(1)$ extra lock overhead | `ArrayDeque` (or `int[]` stack) |
| `java.util.Vector` / `Hashtable` | Coarse synchronization on every method | `ArrayList` / `HashMap` (or `ConcurrentHashMap` if concurrent) |
| `LinkedList` as Stack/Queue/List | Per-node allocation (32+ bytes/node), poor cache locality, $O(n)$ `get(i)` | `ArrayDeque` (queue/deque) or `ArrayList` (list) |
| `PriorityQueue.remove(obj)` | $O(n)$ linear scan | Lazy deletion (track valid/latest state in array/map) |
| `ArrayList.remove(0)` in a loop | $O(n)$ shift $\implies O(n^2)$ total | `ArrayDeque.pollFirst()` ($O(1)$) |

## 6. Usage Snippets

### 6.1 `EnumSet` & `EnumMap` + `PriorityQueue` Lazy Deletion
```java
// dsa/collections/ChoosingRightCollectionDemo.java
enum Day { MON, TUE, WED, THU, FRI }

EnumSet<Day> workdays = EnumSet.range(Day.MON, Day.FRI); // Single long bitmask!
EnumMap<Day, Integer> hours = new EnumMap<>(Day.class);  // Flat int/Object array
hours.put(Day.MON, 8);

// PriorityQueue lazy deletion (e.g. Dijkstra / versioned updates)
PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[0]));
Map<Integer, Integer> latestVersion = new HashMap<>();
pq.offer(new int[]{10, 1, 1}); // {dist, node, version}
latestVersion.put(1, 1);
pq.offer(new int[]{5, 1, 2});  // better dist, version 2
latestVersion.put(1, 2);

while (!pq.isEmpty()) {
    int[] top = pq.poll();
    if (top[2] != latestVersion.getOrDefault(top[1], -1)) continue; // Skip stale O(log n)
    // Process valid entry: top[0] == 5
}
```

**Verified:** Unit tests in `CollectionsPart3SnippetsTest.testNote16Choosing()` compiled with `javac --release 25 -Xlint:all` and passed all assertions (`EnumSet`, `EnumMap`, `PriorityQueue` lazy deletion).

## 7. Quick Revise Card

- **Stack / Queue / Deque:** `ArrayDeque` (never `Stack` or `LinkedList`).
- **Map:** `HashMap` ($O(1)$ avg) $\to$ `LinkedHashMap` (order) $\to$ `TreeMap` (sorted/$O(\log n)$) $\to$ `EnumMap` (enum keys).
- **Avoid:** `Stack`, `Vector`, `Hashtable`, `LinkedList` for random access, `PriorityQueue.remove(obj)`.
- **60-Second Spoken Recap:** "Pick `ArrayList` or primitive arrays for indexed data, `ArrayDeque` for stacks and queues, `HashMap`/`HashSet` for $O(1)$ membership, `TreeMap`/`TreeSet` when sorted order or `floor`/`ceiling` queries are needed, and `PriorityQueue` with lazy deletion for min/max extraction."

## 8. Further Reading

- [Oracle JDK 25 Collections Framework Overview](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/doc-files/coll-overview.html)

---

**Navigation:** [<- Previous](./15-concurrent-collections-overview.md) | [Module Index](./README.md) | [Next ->](./17-building-your-own-collections.md)
