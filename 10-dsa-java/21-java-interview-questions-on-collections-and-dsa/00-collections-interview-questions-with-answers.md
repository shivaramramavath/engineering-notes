# 00. Collections Interview Questions with Answers

> 64 grouped Java Collections & DSA interview questions in collapsible `<details>` blocks for active recall.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Advanced |
| **Prerequisites** | [Module 02: Java Collections](../02-java-collections/README.md) |
| **Java Version** | Java 17+ (Java 21+ features tagged `(Java 21+)`; verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Contents
1. [List (Q1–Q10)](#1-list-q1q10)
2. [Set (Q11–Q19)](#2-set-q11q19)
3. [Map (Q20–Q30)](#3-map-q20q30)
4. [Queue & Deque (Q31–Q40)](#4-queue--deque-q31q40)
5. [Internals (Q41–Q50)](#5-internals-q41q50)
6. [Concurrency (Q51–Q57)](#6-concurrency-q51q57)
7. [Comparators & Sorting (Q58–Q64)](#7-comparators--sorting-q58q64)

---

## 1. List (Q1–Q10)

<details>
<summary>1. Why does <code>ArrayList</code> beat <code>LinkedList</code> in almost every DSA and production workload?</summary>

`ArrayList` is backed by a contiguous `Object[]` array, giving $O(1)$ random access (`get(i)`), zero per-element node allocations, and strong CPU cache locality. `LinkedList` allocates a `Node` object (item + `prev` + `next` references) per element, suffers pointer-chasing cache misses, and takes $O(n)$ for `get(i)`. Even for frequent insertions/deletions at both ends, `ArrayDeque` outperforms `LinkedList`.

</details>

<details>
<summary>2. What is the default initial capacity of <code>ArrayList</code>, when is it allocated, and how does it grow?</summary>

In OpenJDK, `new ArrayList<>()` starts with a shared empty array (`DEFAULTCAPACITY_EMPTY_ELEMENTDATA`) and lazily allocates an array of capacity **`10`** on the first `add`. When full, it grows using `oldCapacity + (oldCapacity >> 1)` (~1.5x).

</details>

<details>
<summary>3. Why is <code>ArrayList.add(E)</code> amortized $O(1)$ even though resizing copies $O(n)$ elements?</summary>

Because capacity grows geometrically (~1.5x), the total number of element copies across $n$ appends is bounded by a geometric series: $n \cdot (1 + 2/3 + 4/9 + \dots) \le 3n$. Dividing $O(n)$ total resize work across $n$ insertions yields $O(1)$ amortized cost per `add`.

</details>

<details>
<summary>4. What is the time complexity of <code>ArrayList.remove(0)</code> vs <code>ArrayList.remove(last)</code>?</summary>

`remove(0)` is **$O(n)$** because all remaining $n - 1$ elements must be shifted left via `System.arraycopy`. `remove(list.size() - 1)` is **$O(1)$** because no elements shift.

</details>

<details>
<summary>5. What is the difference between <code>Arrays.asList(arr)</code> and <code>List.of(...)</code>?</summary>

- `Arrays.asList(arr)` returns a **fixed-size list backed by the original array**: `set(i, v)` mutates both the list and `arr`, `add`/`remove` throw `UnsupportedOperationException`, and `null` elements are allowed.
- `List.of(...)` (Java 9+) returns an **unmodifiable immutable list**: `set`, `add`, and `remove` all throw `UnsupportedOperationException`, and `null` elements throw `NullPointerException`.

</details>

<details>
<summary>6. What happens if you modify the parent list structurally after calling <code>list.subList(from, to)</code>?</summary>

`subList` returns a **backed view**, not a copy. Mutating the sublist mutates the parent list. However, if you structurally modify the **parent** list directly (e.g., `add` or `remove` outside the sublist) and then access the sublist, the sublist throws `ConcurrentModificationException` because its expected `modCount` no longer matches the parent's.

</details>

<details>
<summary>7. Why should you avoid <code>Stack</code> and <code>Vector</code> in Java?</summary>

Both are Java 1.0 legacy classes whose methods are `synchronized`, adding unnecessary lock overhead in single-threaded code. Furthermore, `Stack` extends `Vector`, exposing index-based `get(i)`/`insertElementAt` operations that break stack abstraction. Use `ArrayDeque` for a stack/queue and `ArrayList` for a dynamic list.

</details>

<details>
<summary>8. What does the <code>RandomAccess</code> marker interface do, and which lists implement it?</summary>

`RandomAccess` is a marker interface indicating $O(1)$ indexed access. Algorithms like `Collections.binarySearch` and `Collections.reverse` inspect `list instanceof RandomAccess` to choose indexed loops (`get(i)`) for `ArrayList` vs iterator traversal for `LinkedList` (avoiding $O(n^2)$ behavior).

</details>

<details>
<summary>9. How do you remove elements matching a predicate from a <code>List</code> safely during iteration?</summary>

Never call `list.remove(x)` inside an enhanced `for` loop (it throws `ConcurrentModificationException`). Instead, use `list.removeIf(predicate)` (cleanest and $O(n)$ on `ArrayList` instead of $O(n^2)$ repeated shifting) or an explicit `Iterator<E>` with `it.remove()`.

</details>

<details>
<summary>10. How do <code>getFirst()</code>, <code>getLast()</code>, and <code>reversed()</code> work on <code>List</code> in Java 21+ vs Java 17?</summary>

In **(Java 21+)**, `List` extends `SequencedCollection`, providing `list.getFirst()`, `list.getLast()`, and `list.reversed()` (a reversed view backed by the original list). For **Java 17** compatibility, use `list.get(0)` and `list.get(list.size() - 1)`.

</details>

---

## 2. Set (Q11–Q19)

<details>
<summary>11. Compare <code>HashSet</code>, <code>LinkedHashSet</code>, and <code>TreeSet</code> across ordering, complexity, and <code>null</code> support.</summary>

| Implementation | Ordering | Lookup / Insert / Delete | `null` Allowed? |
| :--- | :--- | :---: | :---: |
| `HashSet` | Unordered | $O(1)$ average | Yes (one `null`) |
| `LinkedHashSet` | Insertion order | $O(1)$ average | Yes (one `null`) |
| `TreeSet` | Sorted (natural or `Comparator`) | $O(\log n)$ worst-case | No (natural order throws `NullPointerException`) |

</details>

<details>
<summary>12. How is <code>HashSet</code> implemented internally in Java?</summary>

`HashSet<E>` is a thin wrapper around a `HashMap<E, Object>`. Each element is stored as a **key** in the `HashMap`, mapped to a single shared dummy constant `PRESENT = new Object()`.

</details>

<details>
<summary>13. Why does <code>TreeSet</code> reject duplicates using <code>compareTo</code> / <code>compare</code> rather than <code>equals</code>?</summary>

`TreeSet` (backed by `TreeMap`) navigates its Red-Black tree exclusively via `compareTo` (or `Comparator.compare`). If `compare(a, b) == 0`, `TreeSet` treats `a` and `b` as the **same key** and does not insert `b`, even if `a.equals(b)` is `false`. Therefore, a `Comparator` used with `TreeSet` should be *consistent with `equals`*.

</details>

<details>
<summary>14. What happens if you mutate a field of an object while it is stored inside a <code>HashSet</code>?</summary>

If the mutated field participates in `hashCode()` or `equals()`, the object's bucket index or equality changes while it remains sitting in the old bucket. Subsequent `contains(obj)` and `remove(obj)` calls will likely look in the wrong bucket and return `false`, causing a silent memory leak.

</details>

<details>
<summary>15. What are the <code>NavigableSet</code> methods on <code>TreeSet</code> and their exact semantics?</summary>

- `lower(x)`: greatest element strictly `< x` (or `null`).
- `floor(x)`: greatest element `<= x` (or `null`).
- `ceiling(x)`: smallest element `>= x` (or `null`).
- `higher(x)`: smallest element strictly `> x` (or `null`).
- `pollFirst()` / `pollLast()`: retrieve and remove the smallest / largest element in $O(\log n)$.

</details>

<details>
<summary>16. How does <code>LinkedHashSet</code> maintain insertion order with $O(1)$ operations?</summary>

`LinkedHashSet` wraps a `LinkedHashMap`, which maintains a **doubly-linked list** threading through all `HashMap` entries in insertion order. Iteration follows the linked list in $O(n)$ (proportional to `size`, not capacity).

</details>

<details>
<summary>17. When should you use <code>EnumSet</code> instead of <code>HashSet</code>?</summary>

Whenever the elements are constants of a single `enum`. `EnumSet` is backed by a compact bit vector (`RegularEnumSet` uses a single `long` for $\le 64$ enum constants; `JumboEnumSet` uses `long[]`). Operations like `contains`, `add`, `remove`, and bulk set operations take $O(1)$ bitwise time with minimal memory.

</details>

<details>
<summary>18. What is the time complexity of <code>setA.retainAll(setB)</code> (set intersection)?</summary>

`AbstractCollection.retainAll` iterates over `setA` and calls `setB.contains(e)` for each element, taking $O(|A|)$ average time if `setB` is a `HashSet` (or $O(|A| \log |B|)$ if `setB` is a `TreeSet`). Always iterate over the **smaller** set and probe the **larger** `HashSet`.

</details>

<details>
<summary>19. Does <code>Set.of(...)</code> preserve insertion order or allow duplicates?</summary>

`Set.of(...)` (Java 9+) does **not** guarantee iteration order (it randomizes iteration order per JVM run to prevent order-dependence bugs), rejects `null` (`NullPointerException`), and throws `IllegalArgumentException` if duplicate elements are passed to `Set.of(...)`.

</details>

---

## 3. Map (Q20–Q30)

<details>
<summary>20. Compare <code>HashMap</code>, <code>LinkedHashMap</code>, and <code>TreeMap</code>.</summary>

- `HashMap`: Hash table; unordered; $O(1)$ average `get`/`put`; allows one `null` key and multiple `null` values.
- `LinkedHashMap`: Hash table + doubly-linked list; insertion order (or access order when `accessOrder = true`); $O(1)$ average; allows `null` key/values.
- `TreeMap`: Red-Black tree; sorted keys; $O(\log n)$ guaranteed `get`/`put`/`floorKey`/`ceilingKey`; disallows `null` keys under natural ordering.

</details>

<details>
<summary>21. What is the difference between <code>Map.putIfAbsent(k, v)</code> and <code>Map.computeIfAbsent(k, mappingFunction)</code>?</summary>

1. **Lazy vs Eager:** `putIfAbsent(k, new ArrayList<>())` always allocates the `ArrayList` even when `k` is already present. `computeIfAbsent(k, key -> new ArrayList<>())` only invokes the lambda when `k` is absent (or mapped to `null`).
2. **Return value:** `putIfAbsent` returns the *previous* value (which is `null` if `k` was absent). `computeIfAbsent` returns the *current* (existing or newly computed) value.
3. **`null` handling:** If the mapping function in `computeIfAbsent` returns `null`, no entry is inserted.

</details>

<details>
<summary>22. How does <code>Map.merge(key, value, remappingFunction)</code> simplify frequency counting?</summary>

`map.merge(key, 1, Integer::sum)` inserts `(key, 1)` if `key` is absent (or mapped to `null`), and otherwise replaces the existing value `oldVal` with `Integer.sum(oldVal, 1)`. If the remapping function returns `null`, `merge` removes the key from the map.

</details>

<details>
<summary>23. Why does <code>LinkedHashMap</code> make implementing an $O(1)$ LRU cache straightforward?</summary>

Constructing `new LinkedHashMap<>(cap, 0.75f, true)` enables **access-order** mode, moving any entry accessed via `get` or `put` to the tail of the doubly-linked list. Overriding `removeEldestEntry(Map.Entry<K, V> eldest)` to return `size() > capacity` automatically evicts the least-recently-used entry (at the head) in $O(1)$ time.

</details>

<details>
<summary>24. What is <code>IdentityHashMap</code> and when is it used?</summary>

`IdentityHashMap` compares keys using reference equality (`k1 == k2`) and `System.identityHashCode(k)` instead of `equals()` and `hashCode()`. It is used in serialization, object-graph traversal (detecting exact object cycles), and proxy/metadata caches where two distinct instances that are `.equals()` must remain separate keys.

</details>

<details>
<summary>25. What is <code>WeakHashMap</code> and what common trap occurs with <code>String</code> keys?</summary>

`WeakHashMap` wraps keys in `WeakReference`s so an entry is automatically eligible for removal once its key has no strong references elsewhere. **Trap:** String literals (e.g., `"key"`) are interned in the JVM string pool and stay strongly referenced, so entries with literal keys are never collected.

</details>

<details>
<summary>26. What is <code>EnumMap</code> and why is it faster than <code>HashMap</code> for enum keys?</summary>

`EnumMap<K extends Enum<K>, V>` is backed by a plain `Object[]` indexed by `key.ordinal()`. It performs zero hashing, zero boxing, zero collision handling, and guarantees $O(1)$ worst-case lookup in enum declaration order.

</details>

<details>
<summary>27. What are the differences between <code>Map.of(...)</code> and <code>Collections.unmodifiableMap(map)</code>?</summary>

- `Collections.unmodifiableMap(map)` is an **unmodifiable view** over `map`: callers cannot mutate it through the wrapper, but mutations to the underlying `map` still show through! It also permits `null` keys/values if `map` does.
- `Map.of(...)` / `Map.copyOf(map)` creates an **independent immutable map** that rejects `null` keys and `null` values (`NullPointerException`) and cannot reflect later external changes.

</details>

<details>
<summary>28. Can a <code>HashMap</code> contain a <code>null</code> key? What about <code>TreeMap</code> and <code>ConcurrentHashMap</code>?</summary>

- `HashMap`: Yes, **one `null` key** (hashed to `0`) and any number of `null` values.
- `TreeMap`: **No `null` keys** with natural ordering (`NullPointerException` on `compareTo`); a custom `Comparator` that explicitly handles `null` can allow it, though it is discouraged. `null` values are allowed.
- `ConcurrentHashMap`: **Neither `null` keys nor `null` values** (disallowing `null` eliminates ambiguity in concurrent `get(k) == null` between "absent" and "mapped to `null`").

</details>

<details>
<summary>29. How do you iterate over a <code>Map</code> efficiently when you need both keys and values?</summary>

Iterate over `map.entrySet()` (`for (var entry : map.entrySet())`). Iterating over `map.keySet()` and calling `map.get(key)` inside the loop performs an extra hash lookup (or tree traversal in `TreeMap`) on every iteration.

</details>

<details>
<summary>30. What happens if you call <code>map.put(k, v)</code> while iterating over <code>map.entrySet()</code> with an enhanced <code>for</code> loop?</summary>

If `k` is a **new key** (structural modification), `HashMap`/`TreeMap` increments `modCount`, and the next iterator step throws `ConcurrentModificationException`. (Updating the value of an *existing* key via `entry.setValue(v)` or `put` on an existing key is not structural, though `entry.setValue(v)` is the clean way.)

</details>

---

## 4. Queue & Deque (Q31–Q40)

<details>
<summary>31. Why is <code>ArrayDeque</code> preferred over <code>LinkedList</code> for queues and over <code>Stack</code> for stacks?</summary>

`ArrayDeque` uses a resizable circular `Object[]` array: no per-node allocation, superior cache locality, and no `synchronized` lock overhead. Both ends (`addFirst`/`addLast`/`pollFirst`/`pollLast`) run in $O(1)$ amortized time. Note: `ArrayDeque` prohibits `null` elements.

</details>

<details>
<summary>32. Why does <code>ArrayDeque</code> forbid <code>null</code> elements?</summary>

Because `poll()`, `pollFirst()`, and `pollLast()` return `null` as a sentinel to signal that the deque is empty. Allowing `null` elements would make an empty deque indistinguishable from a deque containing `null`.

</details>

<details>
<summary>33. Explain the difference between throwing vs sentinel-returning methods in <code>Queue</code> and <code>Deque</code>.</summary>

- **Throw exception on failure:** `add(e)`, `remove()`, `element()` (and `addFirst`/`removeFirst`/`getFirst`).
- **Return `false` / `null` on failure:** `offer(e)`, `poll()`, `peek()` (and `offerFirst`/`pollFirst`/`peekFirst`).
In DSA problems, `offer`/`poll`/`peek` are generally preferred so empty checks are clean.

</details>

<details>
<summary>34. Is Java's <code>PriorityQueue</code> a min-heap or a max-heap by default, and how do you create a max-heap?</summary>

`PriorityQueue` is a **min-heap** by default (smallest element at the head). To create a max-heap, pass `Comparator.reverseOrder()` (or `(a, b) -> Integer.compare(b, a)` for `Integer`). Never use `(a, b) -> b - a` because it overflows on extreme `int` values.

</details>

<details>
<summary>35. What are the time complexities of <code>PriorityQueue</code> operations, including the hidden $O(n)$ trap?</summary>

- `offer(e)` / `add(e)`: $O(\log n)$
- `poll()`: $O(\log n)$
- `peek()`: $O(1)$
- `remove(Object)` and `contains(Object)`: **$O(n)$** because `PriorityQueue` must linearly scan its backing array to locate the object before sifting.
- Heapifying an existing `Collection` via `new PriorityQueue<>(collection)`: **$O(n)$** (Floyd's bottom-up heapify).

</details>

<details>
<summary>36. Does iterating over a <code>PriorityQueue</code> (or calling <code>toString()</code>) yield elements in sorted order?</summary>

**No.** `PriorityQueue.iterator()` traverses the internal heap array (`queue[]`), which only satisfies the heap property (`parent <= children`), not total sorted order. To extract elements in sorted order, repeatedly call `poll()`.

</details>

<details>
<summary>37. Does Java's <code>PriorityQueue</code> support an $O(\log n)$ decrease-key operation?</summary>

**No.** Standard `PriorityQueue` has no handle/index tracking, so `remove(old) + offer(updated)` is $O(n)$. In algorithms like Dijkstra or dynamic top-K, use **lazy deletion** (push the new `(dist, node)` pair and skip stale entries when popped) or build a custom indexed binary heap.

</details>

<details>
<summary>38. Is <code>PriorityQueue</code> stable for elements with equal priority?</summary>

**No.** Heap sift-up and sift-down swaps do not preserve insertion order among equal-priority elements. If FIFO tie-breaking is required, attach a monotonically increasing sequence number `seq` to each entry and break ties using `Long.compare(a.seq, b.seq)`.

</details>

<details>
<summary>39. How does <code>ArrayDeque</code> behave when used as a stack (<code>push</code>/<code>pop</code>/<code>peek</code>) vs a queue (<code>offer</code>/<code>poll</code>/<code>peek</code>)?</summary>

- As a **stack** (LIFO): `push(e)` calls `addFirst(e)`, `pop()` calls `removeFirst()`, and `peek()` calls `peekFirst()`.
- As a **queue** (FIFO): `offer(e)` calls `offerLast(e)`, `poll()` calls `pollFirst()`, and `peek()` calls `peekFirst()`.
Avoid mixing stack and queue methods on the same `ArrayDeque` unless intentionally using it as a double-ended deque.

</details>

<details>
<summary>40. What is a monotonic deque, and why is <code>ArrayDeque</code> ideal for it?</summary>

A monotonic deque maintains elements in increasing or decreasing order by popping dominated elements from the back (`pollLast()`) and expired elements from the front (`pollFirst()`). `ArrayDeque` gives $O(1)$ amortized operations at both ends with contiguous memory, making sliding-window min/max run in $O(n)$ total time.

</details>

---

## 5. Internals (Q41–Q50)

<details>
<summary>41. What are <code>HashMap</code>'s default initial capacity, load factor, and treeification thresholds?</summary>

- Default initial capacity: **`16`** (always a power of two).
- Default load factor: **`0.75f`** (resize threshold = `capacity * loadFactor`, initially `12`).
- `TREEIFY_THRESHOLD = 8`: bucket converts from linked list to Red-Black tree when bucket size $\ge 8$ **and** table length $\ge 64$.
- `MIN_TREEIFY_CAPACITY = 64`: if table length $< 64$, `HashMap` resizes instead of treeifying.
- `UNTREEIFY_THRESHOLD = 6`: tree reverts to a linked list during resize if a split bucket shrinks to $\le 6$ nodes.

</details>

<details>
<summary>42. Why does <code>HashMap</code> always keep its table length a power of two?</summary>

When `n` is a power of two, `hash % n` simplifies to the fast bitwise operation `(n - 1) & hash`. It also makes resizing by 2x clean: during a resize from `oldCap` to `2 * oldCap`, every node either stays at `index` or moves to `index + oldCap`, determined solely by testing `(e.hash & oldCap) == 0`.

</details>

<details>
<summary>43. Why does <code>HashMap</code> apply <code>(h = key.hashCode()) ^ (h >>> 16)</code>?</summary>

Because `(n - 1) & hash` only uses the **lowest bits** of the hash when `n` is small. XORing the upper 16 bits into the lower 16 bits spreads high-bit entropy downward, reducing collisions for keys whose `hashCode()` varies mainly in the upper bits (such as `Float` or custom hashes).

</details>

<details>
<summary>44. Explain the contract between <code>equals()</code> and <code>hashCode()</code>.</summary>

1. If `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` **must** be `true`.
2. If `a.hashCode() == b.hashCode()`, `a.equals(b)` is **not** required to be `true` (hash collision).
3. Calling `hashCode()` repeatedly on an unmodified object must return the same `int`.
Violating (1) breaks `HashMap` and `HashSet`: equal keys land in different buckets and are never found.

</details>

<details>
<summary>45. What does <code>fail-fast</code> mean in Java iterators, and how is it implemented?</summary>

Collections like `ArrayList`, `HashMap`, and `TreeSet` maintain an integer `modCount` incremented on every structural modification (add/remove/resize). When an `Iterator` is created, it snapshots `expectedModCount = modCount`. On every `next()` or `remove()`, if `modCount != expectedModCount`, it throws `ConcurrentModificationException` on a best-effort basis.

</details>

<details>
<summary>46. What is the difference between <code>fail-fast</code> and <code>fail-safe</code> (weakly consistent) iterators?</summary>

- **Fail-fast** (`ArrayList`, `HashMap`): detect concurrent structural modifications via `modCount` and throw `ConcurrentModificationException`.
- **Weakly consistent / snapshot** (`ConcurrentHashMap`, `CopyOnWriteArrayList`): never throw `ConcurrentModificationException`. `CopyOnWriteArrayList` iterates over an immutable snapshot taken when the iterator was created; `ConcurrentHashMap` reflects some or all updates made after creation.

</details>

<details>
<summary>47. What is the <code>Integer.valueOf()</code> cache range, and why does <code>==</code> fail outside it?</summary>

The JLS/JDK guarantees caching of `Integer` instances in **`[-128, 127]`** inclusive. Autoboxing (`Integer a = 128; Integer b = 128;`) calls `Integer.valueOf(128)`, creating two distinct objects, so `a == b` is `false`. Always compare boxed numbers with `.equals()` or unbox to `int`.

</details>

<details>
<summary>48. How are Java <code>String</code>s stored internally since Java 9 (Compact Strings)?</summary>

Since Java 9 (JEP 254), `String` stores a `byte[] value` plus a `byte coder` (`LATIN1` = 1 byte/char, `UTF16` = 2 bytes/char) instead of `char[]`. ASCII/Latin-1 strings use half the memory of Java 8 `char[]` strings.

</details>

<details>
<summary>49. Why is <code>String</code> concatenation inside a loop $O(n^2)$?</summary>

`String` is immutable. Doing `s += ch` inside an $n$-iteration loop allocates a new `String` and copies all existing characters on every iteration, totaling $1 + 2 + \dots + n = O(n^2)$ character copies. Always use `StringBuilder` ($O(n)$ total).

</details>

<details>
<summary>50. How does <code>Arrays.binarySearch(int[], key)</code> encode a missing key's insertion point?</summary>

If `key` is found, it returns its index `>= 0`. If not found, it returns `-(insertionPoint) - 1`, which is always `< 0` (even when `insertionPoint == 0`, returning `-1`). You can recover `insertionPoint` with `int pos = ~idx;` or `-(idx + 1)`.

</details>

---

## 6. Concurrency (Q51–Q57)

<details>
<summary>51. How does <code>ConcurrentHashMap</code> (Java 8+) achieve high concurrency without locking the entire map?</summary>

Java 8+ replaced Java 7's `Segment` locks with **CAS (Compare-And-Swap)** on empty bucket heads and **fine-grained `synchronized` locking on the first node** of a non-empty bucket. Reads (`get`) are lock-free (`volatile` node fields and table reference), so readers rarely block writers or each other.

</details>

<details>
<summary>52. Why is <code>ConcurrentHashMap</code> faster and safer than <code>Collections.synchronizedMap(new HashMap<>())</code>?</summary>

`Collections.synchronizedMap` wraps every method in a single mutex lock on the entire map, serializing all reads and writes. It also requires manual external synchronization during iteration. `ConcurrentHashMap` allows concurrent lock-free reads, per-bucket write locking, and weakly consistent iterators that never throw `ConcurrentModificationException`.

</details>

<details>
<summary>53. Why does <code>ConcurrentHashMap</code> disallow <code>null</code> keys and <code>null</code> values?</summary>

In a single-threaded `HashMap`, `containsKey(k)` followed by `get(k)` can distinguish "key absent" from "key mapped to `null`". In a concurrent map, another thread can mutate the key between `containsKey` and `get`, making a `null` return from `get(k)` ambiguous. Disallowing `null` guarantees `get(k) == null` unambiguously means absent.

</details>

<details>
<summary>54. Are compound operations like <code>if (!map.containsKey(k)) map.put(k, v)</code> thread-safe on <code>ConcurrentHashMap</code>?</summary>

**No.** Individual `containsKey` and `put` calls are atomic, but the check-then-act sequence has a race condition between them. Use atomic compound methods instead: `putIfAbsent`, `computeIfAbsent`, `compute`, or `merge`.

</details>

<details>
<summary>55. How does <code>CopyOnWriteArrayList</code> work, and when is it a terrible choice?</summary>

Every mutating operation (`add`, `set`, `remove`) acquires a lock, copies the entire backing array, applies the change to the copy, and swaps the `volatile` array reference. Reads and iterators are lock-free and never throw `ConcurrentModificationException`. It is great for tiny, read-heavy listener lists, and **terrible** for write-heavy or large lists ($O(n)$ copy per write).

</details>

<details>
<summary>56. Compare <code>ArrayBlockingQueue</code> and <code>LinkedBlockingQueue</code>.</summary>

- `ArrayBlockingQueue`: Bounded, backed by a circular array, uses a **single** `ReentrantLock` for both `put` and `take`, zero node allocation.
- `LinkedBlockingQueue`: Optionally bounded (default `Integer.MAX_VALUE`), uses **two separate locks** (`putLock` and `takeLock`) so producers and consumers can operate concurrently, at the cost of per-node allocation.

</details>

<details>
<summary>57. What is <code>ConcurrentSkipListMap</code> and when do you use it over <code>TreeMap</code>?</summary>

`ConcurrentSkipListMap` is a thread-safe, lock-free sorted `ConcurrentNavigableMap` implemented as a concurrent skip list ($O(\log n)$ expected time). Use it when you need sorted keys or range queries (`subMap`, `floorEntry`, `ceilingEntry`) under concurrent access where `TreeMap` (not thread-safe) would require coarse locking.

</details>

---

## 7. Comparators & Sorting (Q58–Q64)

<details>
<summary>58. Why is <code>(a, b) -> a - b</code> a bug in a Java <code>Comparator</code>?</summary>

Signed 32-bit `int` subtraction **overflows** when `a` and `b` have opposite signs and large magnitudes. For example, `Integer.MIN_VALUE - 1` wraps around to `Integer.MAX_VALUE` (positive!), falsely claiming `Integer.MIN_VALUE > 1`. Always use `Integer.compare(a, b)` or `Comparator.comparingInt(...)`.

</details>

<details>
<summary>59. What is the difference between <code>Comparable</code> and <code>Comparator</code>?</summary>

- `Comparable<T>` (`compareTo(T other)`) defines a class's **natural ordering** inside the class itself (e.g., `String`, `Integer`).
- `Comparator<T>` (`compare(T a, T b)`) defines an **external/custom ordering** outside the class, allowing multiple sort criteria without modifying `T`.

</details>

<details>
<summary>60. Which sorting algorithms do <code>Arrays.sort()</code> and <code>Collections.sort()</code> use?</summary>

- **Primitives** (`int[]`, `long[]`, `double[]`): **Dual-Pivot Quicksort** — $O(n \log n)$ average, $O(1)$ / $O(\log n)$ auxiliary stack space, **not stable**.
- **Objects** (`T[]`, `List<T>`): **TimSort** (adaptive iterative merge sort) — $O(n \log n)$ worst-case, $O(n)$ best-case on already-sorted or nearly-sorted data, **stable**.

</details>

<details>
<summary>61. How do you sort a primitive <code>int[]</code> in descending order in Java?</summary>

`Arrays.sort(int[])` does not accept a `Comparator`. Three clean options:
1. Sort ascending with `Arrays.sort(a)` and reverse in-place with two pointers ($O(n \log n)$, zero boxing).
2. Negate values if safe from `Integer.MIN_VALUE` overflow (risky — avoid `Integer.MIN_VALUE`!).
3. Box to `Integer[]` and use `Arrays.sort(arr, Comparator.reverseOrder())` (only when boxing overhead is acceptable).

</details>

<details>
<summary>62. What makes a sorting algorithm <em>stable</em>, and why does it matter in DSA?</summary>

A stable sort preserves the relative order of elements that compare as equal (`compare(a, b) == 0`). It matters for multi-key sorting (sort by secondary key, then stable-sort by primary key) and when tie-breaking by original index is required.

</details>

<details>
<summary>63. What happens if a <code>Comparator</code> violates antisymmetry or transitivity?</summary>

If `compare(a, b)` is inconsistent (e.g., `compare(a, b) > 0` and `compare(b, a) > 0`, or returning `0` inconsistently, or `NaN` comparisons without `Double.compare`), `TimSort` can throw `IllegalArgumentException: Comparison method violates its general contract!`.

</details>

<details>
<summary>64. How do you write a multi-field <code>Comparator</code> cleanly in Java 17+?</summary>

Chain `Comparator.comparingInt` / `comparing` with `.thenComparingInt` / `.thenComparing`:
```java
// Multi-field comparator: primary ascending, secondary descending
Comparator<int[]> cmp = Comparator
    .comparingInt((int[] p) -> p[0])
    .thenComparing(Comparator.comparingInt((int[] p) -> p[1]).reversed());
```
This avoids subtraction overflow and stays readable.

</details>

---

**Navigation:** [<- Previous](../20-design-problems/README.md) | [Module Index](./README.md) | [Next ->](./01-hashmap-deep-dive-questions.md)
