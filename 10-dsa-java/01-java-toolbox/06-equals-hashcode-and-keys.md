# 06 — `equals`, `hashCode` & Keys

> Avoid silent `HashMap` / `HashSet` bugs caused by `Integer` caching (`[-128, 127]`), `int[]` reference keys, and mutating keys after insertion.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00 — Shared Classes](./00-shared-classes.md) |
| **Estimated Time** | 25–35 min |
| **Java Version** | Java 17+ (`record`) — verified on JDK 25.0.1 LTS |
| **Status** | Complete |

## Table of Contents
1. [The `Integer` Cache Trap (`[-128, 127]`)](#1-the-integer-cache-trap--128-127)
2. [The `equals` & `hashCode` Contract](#2-the-equals--hashcode-contract)
3. [Why `int[]` Is a Broken `HashMap` Key (and What to Use Instead)](#3-why-int-is-a-broken-hashmap-key-and-what-to-use-instead)
4. [The Mutable Key Trap](#4-the-mutable-key-trap)
5. [Common Mistakes](#5-common-mistakes)
6. [Quick Revise Card](#6-quick-revise-card)

---

## 1. The `Integer` Cache Trap (`[-128, 127]`)

The Java Language Specification guarantees `Integer.valueOf(int)` caches boxed `Integer` instances for values in **`[-128, 127]`** inclusive. Outside that range, autoboxing allocates distinct objects:

```java
// dsa/toolbox/IntegerCacheTrap.java — == vs .equals() on boxed Integer
Integer a = 127, b = 127;
boolean cached = (a == b);       // TRUE (both point to cached Integer(127))

Integer c = 128, d = 128;
boolean uncached = (c == d);     // FALSE! Different object references
boolean safe = c.equals(d);      // TRUE! Compares numeric value
```

**Rule:** Always compare `Integer` / `Long` objects with `.equals()` or unbox to `int` / `long` first—especially when comparing `map.get(k1) == map.get(k2)`!

---

## 2. The `equals` & `hashCode` Contract

For any `HashMap` / `HashSet` key:
1. If `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` **must** be `true`.
2. Overriding `equals` without `hashCode` breaks `HashMap` (two equal objects land in different buckets).
3. In Java 17+, **`record`** generates `equals`, `hashCode`, and `toString` automatically from all components—making `record` the cleanest composite key.

---

## 3. Why `int[]` Is a Broken `HashMap` Key (and What to Use Instead)

Arrays in Java do **not** override `equals` or `hashCode`; they inherit `Object`'s reference identity!

```java
// dsa/toolbox/CompositeKeys.java — int[] trap vs record vs packed long
// BAD: int[] uses reference equality
Map<int[], String> bad = new HashMap<>();
bad.put(new int[]{1, 2}, "hit");
String miss = bad.get(new int[]{1, 2}); // null!

// GOOD Option 1: Java 17 record (cleanest for interviews)
record Cell(int r, int c) {}
Map<Cell, String> good = new HashMap<>();
good.put(new Cell(1, 2), "hit");
String hit = good.get(new Cell(1, 2)); // "hit"

// GOOD Option 2: List.of(r, c) (quick, immutable, slightly more allocation)
// GOOD Option 3: Bit-packed long key (zero allocation for two 32-bit ints)
long packedKey = (((long) r) << 32) | (c & 0xFFFFFFFFL);
```

---

## 4. The Mutable Key Trap

Never mutate an object **after** inserting it as a key in a `HashMap` or `HashSet`:

```java
// dsa/toolbox/MutableKeyTrap.java — Mutating a HashSet element loses it
List<Integer> key = new ArrayList<>(List.of(1, 2));
Set<List<Integer>> set = new HashSet<>();
set.add(key);       // stored in bucket for hash([1, 2])
key.add(3);         // hashCode changes to hash([1, 2, 3])!
boolean found = set.contains(key); // FALSE! Looks in wrong bucket
```

Use **immutable** keys (`String`, `Integer`, `record`, `List.of(...)`).

**Verified:** `Integer` cache `127` vs `128`, `int[]` lookup miss vs `record Cell` hit, and mutable `ArrayList` key loss in `HashSet` verified on JDK `25.0.1` (`-Xlint:all`).

---

## 5. Common Mistakes

| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| `list.get(i) == list.get(j)` on `List<Integer>` | Passes small tests, fails for values $> 127$ | `.equals()` or unbox to `int` |
| `Set<int[]>` or `Map<int[], V>` | Duplicate coordinates not deduplicated | Use `record`, `List.of(...)`, or packed `long` |
| Mutating a `List` or custom object in a `HashSet` | `contains()` returns `false` for an existing element | Keep keys immutable |

---

## 6. Quick Revise Card

- **`Integer` Cache:** Only `[-128, 127]` is cached; always use `.equals()`.
- **Arrays as Keys:** `int[]` uses identity `equals`/`hashCode`; use `record` or packed `long`.
- **Immutability:** Never mutate a `HashMap`/`HashSet` key after insertion.

---

**Navigation:** [<- Previous](./05-recursion-depth-and-converting-to-iterative.md) | [Module Index](./README.md) | [Next ->](./07-java-pitfalls-in-dsa.md)
