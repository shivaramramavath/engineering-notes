# 03 — Arrays & the `Arrays` Class

> Know what `Arrays.sort` actually runs (Dual-Pivot Quicksort vs TimSort), how `Arrays.binarySearch` encodes insertion points, and why `Arrays.asList` vs `List.of` behaves differently.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [02 — Strings, Chars & `StringBuilder`](./02-strings-chars-and-stringbuilder.md) |
| **Estimated Time** | 30–40 min |
| **Java Version** | Java 17+ (`List.of` since Java 9) — verified on JDK 25.0.1 LTS |
| **Status** | Complete |

## Table of Contents
1. [`Arrays.sort`: Dual-Pivot Quicksort vs TimSort](#1-arrayssort-dual-pivot-quicksort-vs-timsort)
2. [`Arrays.binarySearch` & Insertion Point](#2-arraysbinarysearch--insertion-point)
3. [`copyOf`, `copyOfRange`, `fill`, `equals`, `deepEquals`](#3-copyof-copyofrange-fill-equals-deepequals)
4. [`Arrays.asList` Fixed-Size Trap vs `List.of` vs `new ArrayList<>`](#4-arraysaslist-fixed-size-trap-vs-listof-vs-new-arraylist)
5. [Common Mistakes](#5-common-mistakes)
6. [Quick Revise Card](#6-quick-revise-card)

---

## 1. `Arrays.sort`: Dual-Pivot Quicksort vs TimSort

Java's `Arrays.sort` uses **two completely different algorithms** depending on whether the array holds primitives or object references:

| Overload | Algorithm | Best | Average | Worst | Stable? | Extra Space |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `Arrays.sort(int[])` (primitives) | **Dual-Pivot Quicksort** | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ (rare adversarial) | **No** | $O(\log n)$ stack |
| `Arrays.sort(T[], cmp)` / `Collections.sort` | **TimSort** (adaptive merge sort) | $O(n)$ (already sorted) | $O(n \log n)$ | $O(n \log n)$ | **Yes** | $O(n)$ temp |

> **Why it matters:**
> 1. You **cannot** pass a custom `Comparator` to `Arrays.sort(int[])`. To sort `int[]` in descending order, either sort ascending and reverse two-pointer style, negate carefully (watch `Integer.MIN_VALUE`), or box to `Integer[]` / `int[][]`.
> 2. If you need guaranteed $O(n \log n)$ worst-case or **stability** (preserving relative order of ties), use an object array (`T[]`) or `List<T>`.

---

## 2. `Arrays.binarySearch` & Insertion Point

`Arrays.binarySearch(sortedArr, key)` returns:
- `idx >= 0` if `key` is found (if duplicates exist, **any** matching index may be returned—not necessarily the first or last).
- `-(insertionPoint) - 1` (always `< 0`) if `key` is **not** found, where `insertionPoint = -idx - 1` is the index where `key` would be inserted to keep the array sorted.

```java
// dsa/toolbox/ArraysDemo.java — binarySearch & insertion point
int[] arr = {1, 2, 5, 5, 9};
int found = Arrays.binarySearch(arr, 5); // returns 2 or 3 (not guaranteed first)
int missing = Arrays.binarySearch(arr, 6); // returns -5
int insertPos = (missing >= 0) ? missing : -missing - 1; // 4
```

---

## 3. `copyOf`, `copyOfRange`, `fill`, `equals`, `deepEquals`

```java
// dsa/toolbox/ArraysUtilities.java — Essential Arrays helpers
int[] a = {1, 2, 3};
int[] padded = Arrays.copyOf(a, 5);          // {1, 2, 3, 0, 0}
int[] slice = Arrays.copyOfRange(a, 1, 3);   // {2, 3} (to-index exclusive)

int[][] dp = new int[3][4];
for (int[] row : dp) Arrays.fill(row, -1);   // fill 2D DP table

int[][] grid1 = {{1, 2}, {3, 4}};
int[][] grid2 = {{1, 2}, {3, 4}};
boolean bad = Arrays.equals(grid1, grid2);      // FALSE! compares inner int[] references
boolean good = Arrays.deepEquals(grid1, grid2); // TRUE! compares nested contents
```

---

## 4. `Arrays.asList` Fixed-Size Trap vs `List.of` vs `new ArrayList<>`

| Factory | Mutable Elements (`set`)? | Resizable (`add` / `remove`)? | Allows `null`? | Backed by Input Array? |
| :--- | :---: | :---: | :---: | :---: |
| `Arrays.asList(a, b)` | **Yes** | **No** (`UnsupportedOperationException`) | **Yes** | **Yes** (mutating one mutates the other) |
| `List.of(a, b)` (Java 9+) | **No** | **No** (`UnsupportedOperationException`) | **No** (`NullPointerException`) | N/A (unmodifiable) |
| `new ArrayList<>(List.of(a, b))` | **Yes** | **Yes** | **Yes** | No (independent copy) |

```java
// dsa/toolbox/ListFactories.java — Avoiding the Arrays.asList trap
List<Integer> fixed = Arrays.asList(1, 2, 3);
fixed.set(0, 99); // OK: [99, 2, 3]
// fixed.add(4);  // throws UnsupportedOperationException!

// If you need a resizable mutable list:
List<Integer> mutable = new ArrayList<>(List.of(1, 2, 3));
mutable.add(4); // OK: [1, 2, 3, 4]
```

> **Primitive array gotcha:** `Arrays.asList(new int[]{1, 2, 3})` creates a `List<int[]>` of size **1**, not a `List<Integer>` of size 3!

**Verified:** `Arrays.sort`, `Arrays.binarySearch` insertion point (`-5` -> `4`), `Arrays.copyOf`, `Arrays.asList` (`set` vs `add` throwing `UnsupportedOperationException`), and `List.of` (`NullPointerException` on `null`) verified on JDK `25.0.1` (`-Xlint:all`).

---

## 5. Common Mistakes

| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| `Arrays.equals(mat1, mat2)` on `int[][]` | Returns `false` for equal contents | `Arrays.deepEquals(mat1, mat2)` |
| `Arrays.asList(intArr)` | `List<int[]>` of size `1` | Loop or `Arrays.stream(intArr).boxed().toList()` |
| `Arrays.binarySearch` expecting first duplicate | Arbitrary matching index returned | Write manual lower-bound binary search |
| `List.of(x, null)` | `NullPointerException` | Use `Arrays.asList` or `new ArrayList<>()` |

---

## 6. Quick Revise Card

- **Primitive sort:** Dual-Pivot Quicksort ($O(n \log n)$ avg, $O(n^2)$ worst, unstable).
- **Object sort:** TimSort ($O(n \log n)$ worst, $O(n)$ best, stable).
- **`binarySearch` miss:** `insertionPoint = -res - 1`.
- **Lists:** `Arrays.asList` = fixed-size; `List.of` = unmodifiable + no `null`; `new ArrayList<>(List.of(...))` = full mutable.

---

**Navigation:** [<- Previous](./02-strings-chars-and-stringbuilder.md) | [Module Index](./README.md) | [Next ->](./04-primitive-arrays-vs-boxed-collections-performance.md)
