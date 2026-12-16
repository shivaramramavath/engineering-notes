# 03 — Big-O of Java Collections Table

> Exact time and space complexity of `java.util` operations, including hidden $O(n)$ traps.

---

## 1. `List` Implementations

| Operation | `ArrayList` | `LinkedList` | Notes |
| :--- | :---: | :---: | :--- |
| `get(int index)` | $O(1)$ | **$O(n)$** | `LinkedList` traverses from head or tail |
| `set(int index, E e)` | $O(1)$ | **$O(n)$** | Same traversal cost for `LinkedList` |
| `add(E e)` (append) | $O(1)$ amort. | $O(1)$ | `ArrayList` resizes ~1.5x (`O(n)` worst) |
| `add(0, E e)` (prepend) | **$O(n)$** | $O(1)$ | `ArrayList` shifts all elements right |
| `add(int i, E e)` | $O(n - i)$ | $O(n)$ | `ArrayList` shifts; `LinkedList` seeks |
| `remove(0)` | **$O(n)$** | $O(1)$ | `ArrayList` shifts all elements left |
| `remove(int i)` | $O(n - i)$ | $O(n)$ | Prefer `ArrayDeque` for head/tail ops |
| `remove(Object o)` | $O(n)$ | $O(n)$ | Linear scan + shift/unlink |
| `contains(Object o)` | $O(n)$ | $O(n)$ | Linear scan |
| **Memory per element** | ~4–8 bytes ref | ~24–32 bytes (`Node` obj) | `LinkedList` has high GC & cache-miss overhead |

---

## 2. `Queue` & `Deque` Implementations

| Operation | `ArrayDeque` | `LinkedList` | `PriorityQueue` |
| :--- | :---: | :---: | :---: |
| `offerFirst` / `addFirst` | $O(1)$ amort. | $O(1)$ | N/A |
| `offerLast` / `offer` | $O(1)$ amort. | $O(1)$ | $O(\log n)$ |
| `pollFirst` / `poll` | $O(1)$ | $O(1)$ | $O(\log n)$ |
| `pollLast` | $O(1)$ | $O(1)$ | N/A |
| `peekFirst` / `peek` | $O(1)$ | $O(1)$ | $O(1)$ |
| `peekLast` | $O(1)$ | $O(1)$ | N/A |
| `remove(Object o)` | $O(n)$ | $O(n)$ | **$O(n)$** |
| `contains(Object o)` | $O(n)$ | $O(n)$ | **$O(n)$** |
| `null` allowed? | **No** | Yes | **No** |

> **Hidden Trap:** `PriorityQueue.remove(Object)` and `PriorityQueue.contains(Object)` perform an $O(n)$ linear scan! Never call `pq.remove(x)` inside a Dijkstra or sliding-window loop—use lazy deletion (`HashMap` count or stale-distance check) or a `TreeMap` multiset.

---

## 3. `Set` Implementations

| Operation | `HashSet` | `LinkedHashSet` | `TreeSet` | `EnumSet` |
| :--- | :---: | :---: | :---: | :---: |
| `add(E e)` | $O(1)$ avg | $O(1)$ avg | $O(\log n)$ | $O(1)$ |
| `remove(Object o)` | $O(1)$ avg | $O(1)$ avg | $O(\log n)$ | $O(1)$ |
| `contains(Object o)` | $O(1)$ avg | $O(1)$ avg | $O(\log n)$ | $O(1)$ |
| `first()` / `last()` | N/A | `(Java 21+)` `getFirst/Last` $O(1)$ | $O(\log n)$ | $O(1)$ |
| `floor` / `ceiling` / `lower` / `higher` | N/A | N/A | $O(\log n)$ | N/A |
| Iteration order | Arbitrary | Insertion order | Sorted | Enum declaration |
| `null` allowed? | Yes (1) | Yes (1) | **No** | **No** |

---

## 4. `Map` Implementations

| Operation | `HashMap` | `LinkedHashMap` | `TreeMap` | `EnumMap` |
| :--- | :---: | :---: | :---: | :---: |
| `put(K, V)` | $O(1)$ avg | $O(1)$ avg | $O(\log n)$ | $O(1)$ |
| `get(K)` / `containsKey(K)` | $O(1)$ avg | $O(1)$ avg | $O(\log n)$ | $O(1)$ |
| `remove(K)` | $O(1)$ avg | $O(1)$ avg | $O(\log n)$ | $O(1)$ |
| `containsValue(V)` | $O(n)$ | $O(n)$ | $O(n)$ | $O(n)$ |
| `floorKey` / `ceilingKey` | N/A | N/A | $O(\log n)$ | N/A |
| `subMap(k1, k2)` | N/A | N/A | $O(\log n)$ view | N/A |
| Worst-case `get`/`put` | $O(\log n)$ (`Comparable` keys) / $O(n)$ | Same as `HashMap` | $O(\log n)$ | $O(1)$ |

---

## 5. Sorting, `String`, and `BitSet`

| Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| `Arrays.sort(int[])` | $O(n \log n)$ avg ($O(n^2)$ rare) | $O(\log n)$ | Dual-Pivot Quicksort; unstable |
| `Arrays.sort(T[])` / `Collections.sort` | $O(n \log n)$ worst, $O(n)$ nearly sorted | $O(n)$ | TimSort; stable |
| `Arrays.binarySearch(arr, k)` | $O(\log n)$ | $O(1)$ | Array must be sorted first |
| `StringBuilder.append(ch)` | $O(1)$ amort. | $O(n)$ | Avoid `str += ch` ($O(n^2)$) |
| `String.substring(i, j)` | $O(j - i)$ | $O(j - i)$ | Copies `byte[]` slice (since Java 7u6+) |
| `BitSet.and` / `or` / `xor` | $O(n / 64)$ | $O(n / 8)$ bytes | Bitwise word-level parallelism |

---

**Navigation:** [<- Previous](./02-complexity-cheat-sheet.md) | [Module Index](./README.md) | [Next ->](./04-pattern-chooser-flowchart.md)
