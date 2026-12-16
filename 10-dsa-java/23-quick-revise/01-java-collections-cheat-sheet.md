# 01 — Java Collections Cheat Sheet (Java 17+ & Java 21+)

> High-frequency `java.util` APIs, idioms, `SequencedCollection` `(Java 21+)` equivalents, and interview-safe patterns.

---

## 1. Quick Selection Guide

| Need | Primary Class | Avoid | Why |
| :--- | :--- | :--- | :--- |
| Dynamic array | `ArrayList<E>` | `Vector`, `LinkedList` | Contiguous array, $O(1)$ `get(i)`, ~1.5x growth |
| Stack (LIFO) | `Deque<E> st = new ArrayDeque<>()` | `Stack` | Unsynchronized, no legacy lock overhead |
| Queue (FIFO) | `Deque<E> q = new ArrayDeque<>()` | `LinkedList` | Circular array, zero node allocation, cache-friendly |
| Unordered set / map | `HashSet<E>` / `HashMap<K, V>` | `Hashtable` | $O(1)$ average, treeifies at bucket $\ge 8$ (len $\ge 64$) |
| Insertion-ordered set / map | `LinkedHashSet` / `LinkedHashMap` | Manual list + map | $O(1)$ lookup + deterministic iteration / LRU |
| Sorted set / map (range queries) | `TreeSet<E>` / `TreeMap<K, V>` | Sorting on every query | Red-Black tree, $O(\log n)$ `floor`/`ceiling`/`lower`/`higher` |
| Min-heap / Max-heap | `PriorityQueue<E>` | Sorting list repeatedly | $O(\log n)$ `offer`/`poll`, $O(1)$ `peek` |
| Compact boolean bit array | `BitSet` | `boolean[]` for set ops | 64 bits per `long`, $O(n/64)$ `and`/`or`/`xor` |

---

## 2. `(Java 21+)` `SequencedCollection` & `SequencedMap` vs Java 17

JEP 431 (`Java 21+`) added `SequencedCollection`, `SequencedSet`, and `SequencedMap` to unify first/last access and reverse views across `List`, `Deque`, `LinkedHashSet`, `TreeSet`, `LinkedHashMap`, and `TreeMap`.

| Operation | `(Java 21+)` API | Java 17 Equivalent |
| :--- | :--- | :--- |
| First element of `List` | `list.getFirst()` | `list.get(0)` |
| Last element of `List` | `list.getLast()` | `list.get(list.size() - 1)` |
| Remove first / last of `List` | `list.removeFirst()` / `list.removeLast()` | `list.remove(0)` / `list.remove(list.size() - 1)` |
| Reverse view of `List` | `list.reversed()` | `Collections.reverse(copy)` or `ListIterator` from `list.size()` |
| First / last of `LinkedHashSet` | `set.getFirst()` / `set.getLast()` | `set.iterator().next()` / iterate or `TreeSet.first()`/`last()` |
| First / last entry of `LinkedHashMap` | `map.firstEntry()` / `map.lastEntry()` | `map.entrySet().iterator().next()` / `TreeMap.firstEntry()` |
| Reverse `TreeMap` / `TreeSet` | `treeMap.reversed()` / `treeSet.reversed()` | `treeMap.descendingMap()` / `treeSet.descendingSet()` |

> **Interview Tip:** If the online judge runs Java 17, stick to `list.get(list.size() - 1)` and `ArrayDeque`'s `peekFirst()`/`peekLast()`.

---

## 3. Core API Cheat Tables

### `List<E>` (`ArrayList`)

| Method | Behavior / Notes |
| :--- | :--- |
| `add(e)` / `add(idx, e)` | Append amortized $O(1)$; insert at `idx` shifts suffix $O(n)$ |
| `get(idx)` / `set(idx, e)` | $O(1)$ random access |
| `remove(int idx)` vs `remove(Object o)` | **Trap:** `list.remove(1)` removes **index** 1; `list.remove(Integer.valueOf(1))` removes **value** 1 |
| `subList(from, to)` | Backed view `[from, to)` — structural edits to parent throw `ConcurrentModificationException` |
| `toArray(new int[0][])` | Cleanest way to convert `List<int[]>` to `int[][]` |

### `Deque<E>` (`ArrayDeque`)

> **Rule:** `ArrayDeque` prohibits `null` elements.

| Role | Push / Enqueue | Pop / Dequeue | Peek |
| :--- | :--- | :--- | :--- |
| **Stack (LIFO)** | `dq.push(x)` (`addFirst`) | `dq.pop()` (`removeFirst`) | `dq.peek()` (`peekFirst`) |
| **Queue (FIFO)** | `dq.offer(x)` (`addLast`) | `dq.poll()` (`pollFirst`) | `dq.peek()` (`peekFirst`) |
| **Monotonic Deque** | `dq.offerLast(x)` / `dq.offerFirst(x)` | `dq.pollLast()` / `dq.pollFirst()` | `dq.peekLast()` / `dq.peekFirst()` |

### `Map<K, V>` (`HashMap` / `LinkedHashMap` / `TreeMap`)

| Method | Idiom |
| :--- | :--- |
| Frequency counter | `map.merge(key, 1, Integer::sum);` or `map.put(k, map.getOrDefault(k, 0) + 1);` |
| Adjacency list / grouping | `adj.computeIfAbsent(u, k -> new ArrayList<>()).add(v);` |
| Safe iteration + removal | `map.entrySet().removeIf(e -> e.getValue() == 0);` |
| `TreeMap` neighbor queries | `floorKey(k)` ($\le k$), `ceilingKey(k)` ($\ge k$), `lowerKey(k)` ($< k$), `higherKey(k)` ($> k$) |
| `LinkedHashMap` LRU | `new LinkedHashMap<>(cap, 0.75f, true)` + override `removeEldestEntry` |

### `PriorityQueue<E>`

| Pattern | Declaration |
| :--- | :--- |
| Min-heap (`int`) | `PriorityQueue<Integer> minH = new PriorityQueue<>();` |
| Max-heap (`int`) | `PriorityQueue<Integer> maxH = new PriorityQueue<>(Comparator.reverseOrder());` |
| Custom tuple (`int[]` by index 0) | `new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]))` |
| Custom `record` | `record Node(int d, int u) {}` + `new PriorityQueue<>(Comparator.comparingInt(Node::d))` |
| **No decrease-key** | Push new `(newDist, u)` and skip stale on `poll()`: `if (d > dist[u]) continue;` |

---

## 4. `Arrays` & `Collections` Essentials

```java
// Sorting & Binary Search
Arrays.sort(arr);                          // Primitives: Dual-Pivot Quicksort (unstable)
Arrays.sort(objs, Comparator.comparingInt(a -> a[0])); // Objects: TimSort (stable)
int idx = Arrays.binarySearch(arr, target); // Returns idx >= 0, or -(insertionPoint) - 1

// Filling & Copying
Arrays.fill(dp, -1);
int[] copy = Arrays.copyOf(arr, newLen);
int[] slice = Arrays.copyOfRange(arr, from, to); // [from, to)

// List <-> Array conversions
List<Integer> list = Arrays.stream(arr).boxed().toList(); // Java 16+ unmodifiable
int[] back = list.stream().mapToInt(Integer::intValue).toArray();
```

---

**Navigation:** [<- Previous](./00-one-page-card-per-pattern.md) | [Module Index](./README.md) | [Next ->](./02-complexity-cheat-sheet.md)
