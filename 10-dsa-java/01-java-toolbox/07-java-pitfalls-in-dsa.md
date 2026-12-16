# 07 — Java Pitfalls in DSA

> Master checklist of the highest-frequency Java bugs, hidden $O(n)$ traps, and runtime exceptions in DSA interviews and contests—plus their exact fixes.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner -> Intermediate |
| **Prerequisites** | [00](./00-shared-classes.md)–[06](./06-equals-hashcode-and-keys.md) |
| **Estimated Time** | 25–35 min |
| **Java Version** | Java 17+ (Java 21+ `SequencedCollection` noted) — verified on JDK 25.0.1 LTS |
| **Status** | Complete |

## Table of Contents
1. [Master Pitfall Table](#1-master-pitfall-table)
2. [Safe Collection Modification (`Iterator.remove()` & `removeIf`)](#2-safe-collection-modification-iteratorremove--removeif)
3. [`PriorityQueue` Lazy Deletion Instead of `remove(Object)`](#3-priorityqueue-lazy-deletion-instead-of-removeobject)
4. [Java 21+ `SequencedCollection` vs Java 17 Equivalents](#4-java-21-sequencedcollection-vs-java-17-equivalents)
5. [Quick Revise Card](#5-quick-revise-card)

---

## 1. Master Pitfall Table

| Category | Pitfall (Avoid) | Symptom / Hidden Cost | Fix (Use Instead) |
| :--- | :--- | :--- | :--- |
| **Legacy Classes** | `Stack<T>` or `Vector<T>` | Synchronized lock on every call; `Stack` extends `Vector` | `Deque<T> s = new ArrayDeque<>()` |
| **Binary Search** | `(left + right) / 2` | Overflows `int` when `left + right > 2^31 - 1` | `left + (right - left) / 2` or `(left + right) >>> 1` |
| **Comparators** | `(a, b) -> a - b` | Overflows on `Integer.MIN_VALUE` vs positive | `Integer.compare(a, b)` / `Comparator.comparingInt(...)` |
| **Boxed Equality** | `Integer` `==` outside `[-128, 127]` | Reference comparison returns `false` for equal values | `.equals()` or unbox to `int` |
| **Iteration** | `list.remove(...)` inside enhanced `for` | Throws `ConcurrentModificationException` | `Iterator.remove()` or `list.removeIf(...)` |
| **Strings** | `s = s + c` in a loop | $O(n^2)$ time and allocations (TLE) | `StringBuilder` |
| **PriorityQueue** | `pq.remove(obj)` / `pq.contains(obj)` | $O(n)$ linear scan! | Lazy deletion (skip stale entries on `poll`) |
| **ArrayList** | `list.remove(0)` / `list.add(0, x)` | $O(n)$ array shift | `ArrayDeque` (`pollFirst` / `addFirst`) |
| **LinkedList** | `linkedList.get(i)` in a loop | $O(n)$ traversal per call $\to O(n^2)$ total | `ArrayList` or `Iterator` |
| **Hash Keys** | `int[]` as `HashMap`/`HashSet` key | Identity `equals`/`hashCode` misses lookups | `record`, `List.of(...)`, or packed `long` |
| **List Factories** | `Arrays.asList(...)` `.add()` or `List.of(null)` | `UnsupportedOperationException` / `NullPointerException` | `new ArrayList<>(List.of(...))` |
| **Modulo** | `(a - b) % MOD` | Negative remainder in Java | `((a - b) % MOD + MOD) % MOD` |
| **Recursion** | Recursive DFS on $N = 10^5$ skewed tree | `StackOverflowError` | Explicit `ArrayDeque` stack |

---

## 2. Safe Collection Modification (`Iterator.remove()` & `removeIf`)

Modifying a `List`, `Set`, or `Map` structurally inside an enhanced `for` loop triggers fail-fast `ConcurrentModificationException` because the collection's `modCount` changes unexpectedly.

```java
// dsa/toolbox/SafeRemoval.java — Removing elements safely while iterating
List<Integer> nums = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));

// Option 1: removeIf (cleanest, O(n) single pass on ArrayList!)
nums.removeIf(x -> x % 2 == 0); // [1, 3, 5]

// Option 2: explicit Iterator.remove() (works on Map.entrySet() too)
Iterator<Integer> it = nums.iterator();
while (it.hasNext()) {
    if (it.next() == 3) {
        it.remove();
    }
}
```

---

## 3. `PriorityQueue` Lazy Deletion Instead of `remove(Object)`

`PriorityQueue` is an array-backed binary min-heap with **no** hash index. `pq.remove(Object)` and `pq.contains(Object)` scan the backing array linearly in **$O(n)$**. In Dijkstra or sliding-window heap problems, push the updated entry and discard stale entries lazily when they reach the top:

```java
// dsa/toolbox/LazyDeletionPq.java — O(log n) lazy deletion pattern
PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[0]));
pq.offer(new int[]{10, 0}); // stale distance for node 0
pq.offer(new int[]{5, 0});  // fresher distance for node 0

boolean[] settled = new boolean[1];
settled[0] = true; // suppose node 0 was already settled at distance 5
while (!pq.isEmpty() && settled[pq.peek()[1]]) {
    pq.poll(); // discard stale entries in O(log n)
}
```

---

## 4. Java 21+ `SequencedCollection` vs Java 17 Equivalents

Java 21 (JEP 431) added `getFirst()`, `getLast()`, and `reversed()` on `List` / `Deque` via `SequencedCollection`. If targeting Java 17 baselines, use the Java 17 equivalents alongside them:

```java
// dsa/toolbox/Java21Vs17.java — SequencedCollection (Java 21+) vs Java 17
List<Integer> list = List.of(10, 20, 30);

int first21 = list.getFirst();              // (Java 21+)
int first17 = list.get(0);                  // Java 17 equivalent

int last21 = list.getLast();                // (Java 21+)
int last17 = list.get(list.size() - 1);     // Java 17 equivalent
```

**Verified:** `removeIf` safe filtering and `PriorityQueue` lazy deletion pattern compiled with `javac --release 25 -Xlint:all` and passed assertions on JDK `25.0.1`.

---

## 5. Quick Revise Card

- **Three Silent TLEs:** `+` on `String` in a loop ($O(n^2)$), `PriorityQueue.remove(obj)` ($O(n)$), `ArrayList.remove(0)` ($O(n)$).
- **Three Silent Bugs:** `(l + r) / 2`, `(a, b) -> a - b`, `Integer == Integer` outside `[-128, 127]`.
- **Three Runtime Crashes:** `ConcurrentModificationException` (use `removeIf`/`Iterator.remove`), `StackOverflowError` (use `ArrayDeque`), `ArrayDeque.push(null)` (`NullPointerException`).

---

**Navigation:** [<- Previous](./06-equals-hashcode-and-keys.md) | [Module Index](./README.md) | [Next ->](../02-java-collections/README.md)
