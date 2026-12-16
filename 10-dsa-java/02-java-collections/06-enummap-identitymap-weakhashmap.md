# `EnumMap`, `IdentityHashMap`, and `WeakHashMap`

> Specialized `Map` implementations for enum keys (flat ordinal-indexed array), reference-equality keys (`==` + `System.identityHashCode`), and garbage-collected weak keys (`WeakReference`).

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [03-hashmap-internals-and-contracts](./03-hashmap-internals-and-contracts.md), [04-hashset-and-linkedhashmap](./04-hashset-and-linkedhashmap.md) |
| **Estimated Time** | 35–45 min |
| **Java Version** | Java 17+ (`Map` hierarchy; no Java 21+ `SequencedMap` contract on these three) |
| **Status** | Complete |

## Table of Contents
1. [Purpose & Class Hierarchy](#1-purpose--class-hierarchy)
2. [Internal Structure & How It Works](#2-internal-structure--how-it-works)
3. [Operation Complexity Table](#3-operation-complexity-table)
4. [When to Use (and When NOT to Use)](#4-when-to-use-and-when-not-to-use)
5. [Iteration & Modification Rules](#5-iteration--modification-rules)
6. [Common Pitfalls](#6-common-pitfalls)
7. [Usage Snippets](#7-usage-snippets)
8. [DSA Problems That Need It](#8-dsa-problems-that-need-it)
9. [Interview Questions & Answers](#9-interview-questions--answers)
10. [Quick Revise Card](#10-quick-revise-card)
11. [Further Reading](#11-further-reading)

---

## 1. Purpose & Class Hierarchy

All three classes extend `AbstractMap<K, V>` and implement `Map<K, V>`, but each replaces `HashMap`'s general-purpose `equals`/`hashCode` bucket table with a specialized backing mechanism:

```mermaid
classDiagram
    class Map~K, V~ {
        <<interface>>
    }
    class AbstractMap~K, V~ {
        <<abstract>>
    }
    class EnumMap~K extends Enum~K~, V~
    class IdentityHashMap~K, V~
    class WeakHashMap~K, V~

    Map <|.. AbstractMap
    AbstractMap <|-- EnumMap
    AbstractMap <|-- IdentityHashMap
    AbstractMap <|-- WeakHashMap
```

- **`EnumMap<K extends Enum<K>, V>`**: Maps constants of a single `enum` type to values using a flat `Object[]` indexed by `key.ordinal()`. No hashing, no collisions, deterministic enum-declaration iteration order.
- **`IdentityHashMap<K, V>`**: Compares keys strictly by **reference equality (`k1 == k2`)** and hashes with `System.identityHashCode(k)`. Intentionally violates the general `Map` contract (`equals()`).
- **`WeakHashMap<K, V>`**: Stores keys wrapped in `WeakReference`. When a key is no longer strongly reachable elsewhere in the JVM, the garbage collector reclaims it and `WeakHashMap` automatically expunges its entry.

---

## 2. Internal Structure & How It Works

### `EnumMap`: Ordinal-Indexed Flat Array
- Stores `Class<K> keyType`, `K[] keyUniverse` (all constants of `K`), `Object[] vals` (length = `keyUniverse.length`), and `int size`.
- `get(key)` checks `isValidKey(key)` and returns `unmaskNull(vals[((Enum<?>) key).ordinal()])`.
- Because `null` values are allowed while `null` slots represent absent keys, `EnumMap` stores a private sentinel `NULL` object in `vals[ordinal]` when `put(k, null)` is called.
- `null` **keys** are strictly prohibited (`NullPointerException`).

### `IdentityHashMap`: Open-Addressing Linear Probing
- Uses a single alternating `Object[] table` where key `i` sits at `table[2 * i]` and its value at `table[2 * i + 1]` (no `Node` wrapper objects!).
- Hash function: `h = System.identityHashCode(k)` mixed into an even slot index; collisions resolve via **linear probing** (`i = nextKeyIndex(i, len)`).
- Capacity is always a power of 2; grows (doubles) when `size + 1` exceeds `table.length / 3` (load threshold ~66.7% of entry slots).
- `null` keys are allowed via an internal `NULL_KEY` sentinel object.

### `WeakHashMap`: `WeakReference` + `ReferenceQueue`
- Uses a power-of-2 bucket array `Entry<K, V>[] table` (separate chaining, like `HashMap`).
- Each `Entry<K, V>` extends `WeakReference<Object>` (wrapping the key, or `NULL_KEY` for `null`) and registers with `ReferenceQueue<Object> queue`.
- Values are held by **strong** references inside `Entry`.
- Whenever `size()`, `get()`, `put()`, or `resize()` runs, `WeakHashMap` calls `expungeStaleEntries()`, polling `queue` and unlinking any `Entry` whose key was garbage-collected.

---

## 3. Operation Complexity Table

| Collection | `get` / `containsKey` | `put` | `remove` | `size` | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`EnumMap`** | $O(1)$ worst | $O(1)$ worst | $O(1)$ worst | $O(1)$ | Direct array index by `ordinal()`; zero hashing |
| **`IdentityHashMap`** | $O(1)$ avg / $O(n)$ worst | $O(1)$ amortized | $O(1)$ avg | $O(1)$ | Linear probing; no per-entry `Node` allocation |
| **`WeakHashMap`** | $O(1)$ avg / $O(n)$ worst | $O(1)$ amortized | $O(1)$ avg | $O(1)$–$O(n)$ | Calls `expungeStaleEntries()` on access |

---

## 4. When to Use (and When NOT to Use)

- **Use `EnumMap` when:**
  - Keys belong to a single `enum` (e.g., FSM states, compass directions, token types, DP state flags). You get faster lookups and lower memory than `HashMap`.
- **Use `IdentityHashMap` when:**
  - You need object-identity tracking (e.g., deep-cloning cyclic object graphs, serialization, AST/DOM node metadata) or when `equals()`/`hashCode()` are expensive or overridden in a way you must bypass.
- **Use `WeakHashMap` when:**
  - Building an in-memory metadata/canonicalization cache keyed by objects whose lifecycle is controlled externally, so entries disappear once callers drop strong references to the key.
- **Do NOT use them when:**
  - You need standard `equals()`/`hashCode()` semantics $\rightarrow$ use `HashMap` or `LinkedHashMap`.
  - You need thread safety $\rightarrow$ none of these three are synchronized (wrap or use `ConcurrentHashMap` / `EnumMap` with external sync).
  - You expect `WeakHashMap` to evict entries by LRU size or TTL $\rightarrow$ `WeakHashMap` only evicts on GC of unreachable keys; use `LinkedHashMap` (`removeEldestEntry`) for bounded caches.

---

## 5. Iteration & Modification Rules

- **`EnumMap`:** Iterates in **natural enum declaration order** (`ordinal()` order). Iterators are **weakly consistent** (never throw `ConcurrentModificationException`, though concurrent modifications may or may not be reflected). `Iterator.remove()` is supported.
- **`IdentityHashMap`:** Iterates in arbitrary table order. Iterators are **fail-fast** (`ConcurrentModificationException` via `modCount`). Never modify the map inside an enhanced `for` loop; use `Iterator.remove()`.
- **`WeakHashMap`:** Iterators are **fail-fast** (`modCount`), and hold a strong reference to the current key while advancing so it is not collected mid-step. Keys can still disappear between operations.

---

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| **`null` key in `EnumMap`** | Immediate `NullPointerException` on `put(null, v)`. | Guard against `null` keys or use a dedicated enum constant like `NONE`. |
| **`IdentityHashMap` with `Integer` / `String`** | `map.get(new Integer(500))` returns `null` even after `put(500, v)` because `Integer` outside `[-128, 127]` boxes to distinct objects. | Never use `IdentityHashMap` for value types (`Integer`, `String`, `record`); use `HashMap`. |
| **Strong reference to key inside `WeakHashMap` value** | Entries never get garbage-collected, causing a memory leak. | Ensure the value does not hold a strong reference back to its key (or wrap value in `WeakReference`). |
| **`WeakHashMap` with interned `String` literals** | Keys like `"abc"` live in the string pool for the JVM's lifetime and are never GC'd. | Key `WeakHashMap` only with heap objects whose references are actually dropped. |

---

## 7. Usage Snippets

### Snippet 1: `EnumMap` for State Counts & Declaration-Order Iteration

```java
// collections/EnumMapDemo.java
import java.util.*;

public class EnumMapDemo {
    enum State { INIT, RUNNING, PAUSED, DONE }

    public static void main(String[] args) {
        EnumMap<State, Integer> counts = new EnumMap<>(State.class);
        for (State s : State.values()) {
            counts.put(s, 0);
        }
        counts.put(State.RUNNING, counts.get(State.RUNNING) + 3);
        counts.put(State.PAUSED, null); // null values are valid

        System.out.println(counts.containsKey(State.PAUSED)); // true
        System.out.println(counts.keySet()); // [INIT, RUNNING, PAUSED, DONE]
    }
}
```

### Snippet 2: `IdentityHashMap` for Graph / Object-Identity Memoization

```java
// collections/IdentityHashMapDemo.java
import java.util.*;

public class IdentityHashMapDemo {
    static final class GraphNode {
        final int val;
        final List<GraphNode> neighbors = new ArrayList<>();
        GraphNode(int val) { this.val = val; }
    }

    public static GraphNode cloneGraph(GraphNode start) {
        if (start == null) return null;
        Map<GraphNode, GraphNode> cloned = new IdentityHashMap<>();
        Deque<GraphNode> queue = new ArrayDeque<>();
        cloned.put(start, new GraphNode(start.val));
        queue.offerLast(start);

        while (!queue.isEmpty()) {
            GraphNode curr = queue.pollFirst();
            for (GraphNode next : curr.neighbors) {
                if (!cloned.containsKey(next)) {
                    cloned.put(next, new GraphNode(next.val));
                    queue.offerLast(next);
                }
                cloned.get(curr).neighbors.add(cloned.get(next));
            }
        }
        return cloned.get(start);
    }
}
```

### Snippet 3: `WeakHashMap` Metadata Cache Basics

```java
// collections/WeakHashMapDemo.java
import java.util.*;

public class WeakHashMapDemo {
    public static void main(String[] args) {
        WeakHashMap<Object, String> cache = new WeakHashMap<>();
        Object activeKey = new Object();
        cache.put(activeKey, "metadata");
        cache.put(null, "null-key-supported");

        System.out.println(cache.get(activeKey)); // metadata
        System.out.println(cache.size());         // 2 (until activeKey is unreachable + GC runs)
    }
}
```

---

## 8. DSA Problems That Need It

1. **Deep-Clone Cyclic Graph (`IdentityHashMap`):** Track `originalNode -> clonedNode` by object identity even if nodes share equal values ([14-graphs](../14-graphs/README.md); *See also: LeetCode 133 — Clone Graph*).
2. **Deep-Copy Linked List with Random Pointer (`IdentityHashMap`):** Map each original `Node` reference to its copy in $O(1)$ without needing `hashCode()` ([09-linked-lists](../09-linked-lists/README.md); *See also: LeetCode 138 — Copy List with Random Pointer*).
3. **Finite-State Machine / DP Transition Table (`EnumMap`):** Map `State` enum values (e.g., `HOLD`, `SOLD`, `COOLDOWN`) to profits or next states with zero hashing overhead ([16-dynamic-programming](../16-dynamic-programming/README.md)).
4. **Trie / Grid Direction Vectors (`EnumMap`):** Map `Direction { UP, DOWN, LEFT, RIGHT }` to `(dr, dc)` offsets for clean, bug-free BFS/DFS ([14-graphs](../14-graphs/README.md)).
5. **LRU / Canonical Cache Design Comparison (`WeakHashMap` vs `LinkedHashMap`):** Contrast GC-driven eviction (`WeakHashMap`) against capacity-bounded eviction (`LinkedHashMap`) ([20-design-problems](../20-design-problems/README.md)).

---

## 9. Interview Questions & Answers

<details>
<summary>1. Why is EnumMap faster and smaller than HashMap for enum keys?</summary>

`EnumMap` stores values in a plain `Object[]` indexed directly by `key.ordinal()`. It avoids computing `hashCode()`, avoids bucket linked lists/trees, and allocates no `HashMap.Node` wrapper objects. Every `get` and `put` is a single array read/write in strict $O(1)$ worst-case time.

</details>

<details>
<summary>2. How does IdentityHashMap violate the Map interface contract, and why is it intentional?</summary>

`Map`'s general contract defines key equality via `Objects.equals(k1, k2)`. `IdentityHashMap` intentionally uses reference equality (`k1 == k2`) and `System.identityHashCode(k)`. This is essential for topology-preserving algorithms (deep cloning, serialization, cycle detection) where two distinct objects with equal fields must still be treated as separate vertices.

</details>

<details>
<summary>3. Why can a WeakHashMap still leak memory if used carelessly?</summary>

Only the **key** is wrapped in a `WeakReference`; the **value** is held by a strong reference inside `Entry`. If the value holds a strong reference back to the key (e.g., `cache.put(obj, obj.parent)` where `parent` references `obj`), the key remains strongly reachable and is never garbage-collected.

</details>

---

## 10. Quick Revise Card

- **Backing Structure:**
  - `EnumMap`: `Object[] vals` indexed by `enum.ordinal()`.
  - `IdentityHashMap`: Alternating `Object[] table` (`2*i` key, `2*i+1` value) with linear probing.
  - `WeakHashMap`: `Entry extends WeakReference` buckets + `ReferenceQueue` expunging.
- **Key Operations:** `EnumMap` $O(1)$ worst; `IdentityHashMap` / `WeakHashMap` $O(1)$ average.
- **Three Pitfalls:** (1) `null` key throws `NPE` in `EnumMap`; (2) `IdentityHashMap` breaks boxed `Integer` / `String` lookups; (3) `WeakHashMap` values holding strong refs to keys prevent GC.
- **60-Second Spoken Recap:** "`EnumMap` is an ordinal-indexed array for enum keys—strict $O(1)$ with no hashing. `IdentityHashMap` uses `==` and `System.identityHashCode` over an alternating linear-probing array, ideal for cloning cyclic graphs. `WeakHashMap` wraps keys in `WeakReference`s and purges collected entries via a `ReferenceQueue`, useful for non-owning metadata caches."
- **Flashcards:**
  - **Q:** Does `EnumMap` allow `null` keys or `null` values? **A:** `null` values yes (via internal sentinel); `null` keys throw `NullPointerException`.
  - **Q:** In what order does `EnumMap` iterate? **A:** Enum declaration (`ordinal()`) order.
  - **Q:** What equality does `IdentityHashMap` use? **A:** Reference equality (`==`) and `System.identityHashCode`.
  - **Q:** When are stale entries removed from `WeakHashMap`? **A:** Lazily via `expungeStaleEntries()` on map operations (`get`, `put`, `size`, `resize`).
  - **Q:** Does `WeakHashMap` wrap values in `WeakReference`? **A:** No, only keys; values are strong references.

---

## 11. Further Reading

- [Oracle JDK 25 `EnumMap` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/EnumMap.html)
- [Oracle JDK 25 `IdentityHashMap` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/IdentityHashMap.html)
- [Oracle JDK 25 `WeakHashMap` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/WeakHashMap.html)

---

**Navigation:** [<- Previous](./05-treemap-and-navigable-operations.md) | [Module Index](./README.md) | [Next ->](./07-queue-and-deque-arraydeque.md)
