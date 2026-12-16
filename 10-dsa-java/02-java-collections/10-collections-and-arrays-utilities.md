# `Collections` and `Arrays` Utilities

> Essential static helper methods in `java.util.Arrays` and `java.util.Collections` for sorting, binary search, filling, copying, rotating, and creating unmodifiable views.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [01-arraylist-and-dynamic-arrays](./01-list-arraylist-linkedlist-and-legacy.md) |
| **Estimated Time** | 30–40 min |
| **Java Version** | Java 17+ (`List.of`, `Arrays.mismatch`); Java 21+ (`Collections.unmodifiableSequencedCollection`) |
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

Both `java.util.Arrays` and `java.util.Collections` are **non-instantiable utility classes** (private constructors, all `static` methods).

```text
java.util.Arrays       -> operates on primitive arrays (int[], long[], ...) & object arrays (T[])
java.util.Collections  -> operates on List<T>, Collection<T>, Set<T>, Map<K, V>
```

---

## 2. Internal Structure & How It Works

### `Arrays` Key Internals
- **`Arrays.sort()`:** Dual-Pivot Quicksort for primitives; TimSort for `Object[]` (covered in detail in [11-comparators-and-sorting](./11-comparators-and-sorting.md)).
- **`Arrays.binarySearch(a, key)`:** Uses overflow-safe midpoint `(low + high) >>> 1`. If found, returns an index $\ge 0$; if not found, returns `-(insertionPoint) - 1` (always $< 0$).
- **`Arrays.asList(T... a)`:** Returns a **fixed-size** `ArrayList` wrapper (`java.util.Arrays$ArrayList`, *not* `java.util.ArrayList`) backed directly by the array `a`. `set(i, v)` mutates `a[i]`, while `add`/`remove` throw `UnsupportedOperationException`.
- **`Arrays.copyOf` / `copyOfRange` / `fill`:** Delegates to native `System.arraycopy` or intrinsic fill loops.
- **`Arrays.mismatch(a, b)` / `Arrays.compare(a, b)` (Java 9+):** Vectorized SIMD comparison for primitive arrays.

### `Collections` Key Internals
- **`Collections.binarySearch(list, key)`:** Uses indexed binary search if `list instanceof RandomAccess`, otherwise falls back to iterator-based traversal ($O(n)$ traversal + $O(\log n)$ comparisons!).
- **`Collections.rotate(list, distance)`:** Uses Juggling / 3-reversal algorithm in $O(n)$ time and $O(1)$ space.
- **`Collections.reverse(list)` / `swap(list, i, j)`:** In-place $O(n)$ / $O(1)$.
- **`Collections.unmodifiableList(list)` vs `List.of(...)` / `List.copyOf(list)`:**
  - `Collections.unmodifiableList(backing)` is a **read-only view**: mutating `backing` still shows up in the view!
  - `List.of(...)` / `List.copyOf(backing)` (Java 9+) creates an **immutable snapshot** that rejects `null` elements and never reflects later changes to `backing`.
  - **Java 21+:** `Collections.unmodifiableSequencedCollection(c)` `(Java 21+)` wraps a `SequencedCollection` while preserving `getFirst()`/`reversed()`. (Java 17 equivalent: `Collections.unmodifiableList(list)` or `Collections.unmodifiableCollection(c)`).

---

## 3. Operation Complexity Table

| Method | Time | Extra Space | Notes |
| :--- | :---: | :---: | :--- |
| `Arrays.binarySearch` | $O(\log n)$ | $O(1)$ | Requires sorted input; negative return = `-(ins) - 1` |
| `Collections.binarySearch` | $O(\log n)$ (`RandomAccess`) | $O(1)$ | $O(n)$ on `LinkedList` due to sequential traversal |
| `Arrays.fill` / `copyOf` | $O(n)$ | $O(1)$ / $O(n)$ | Uses fast intrinsic array ops |
| `Collections.reverse` / `rotate` | $O(n)$ | $O(1)$ | In-place |
| `Collections.frequency(c, o)` | $O(n)$ | $O(1)$ | Linear scan |
| `Collections.disjoint(c1, c2)` | $O(\min(|c_1|, |c_2|))$ or $O(|c_1| + |c_2|)$ | $O(1)$ | Iterates smaller collection, calls `contains` on larger |
| `Collections.min` / `max` | $O(n)$ | $O(1)$ | Single linear pass |

---

## 4. When to Use (and When NOT to Use)

- **Use `Arrays` / `Collections` when:**
  - You need standard, bug-free building blocks (`binarySearch`, `fill`, `copyOf`, `rotate`, `reverse`, `deepEquals`) instead of hand-rolling loops.
- **Do NOT use them when:**
  - Passing an `int[]` to `Arrays.asList(arr)` expecting `List<Integer>` (it produces `List<int[]>` of size 1!).
  - Calling `Collections.binarySearch` on a `LinkedList` in a tight loop ($O(n)$ per call).
  - Expecting `Collections.nCopies(n, new ArrayList<>())` to create `n` independent lists (it repeats the **same** reference `n` times!).

---

## 5. Iteration & Modification Rules

- `Arrays.asList(...)` allows `set(i, val)` (and `List.replaceAll`), but forbids `add`, `remove`, and `clear`.
- `List.of(...)` / `Set.of(...)` / `Map.of(...)` forbid **all** mutations and forbid `null` elements/keys/values (`NullPointerException`).
- `Collections.synchronizedList(list)` synchronizes individual method calls, **not** compound iteration—you must wrap iteration in `synchronized (syncList) { ... }`.

---

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| **`Arrays.asList(intArray)`** | `Arrays.asList(new int[]{1, 2, 3}).size()` is `1`, not `3`! | Use `Arrays.stream(arr).boxed().toList()` (Java 16+) or a loop. |
| **`Collections.nCopies(n, new ArrayList<>())`** | Modifying row `0` mutates **all** `n` rows simultaneously! | Initialize each row in a loop: `for (int i = 0; i < n; i++) graph.add(new ArrayList<>());`. |
| **`Arrays.fill(dp2D, -1)` on 2D array** | Compile error or wrong type; `Arrays.fill` only fills 1D arrays. | Loop over rows: `for (int[] row : dp) Arrays.fill(row, -1);`. |
| **Using `Arrays.equals` on 2D arrays** | Returns `false` because inner `int[]` references differ. | Use `Arrays.deepEquals(a, b)` and `Arrays.deepToString(a)`. |
| **Ignoring negative `binarySearch` formula** | Treating `-1` as "not found" instead of decoding insertion index. | `int ins = (idx >= 0) ? idx : -(idx) - 1;`. |

---

## 7. Usage Snippets

### Snippet 1: `Arrays.binarySearch` Insertion Point Decoding

```java
// collections/BinarySearchDecode.java
import java.util.*;

public class BinarySearchDecode {
    public static int lowerInsertionIndex(int[] sorted, int target) {
        int idx = Arrays.binarySearch(sorted, target);
        return idx >= 0 ? idx : -(idx) - 1;
    }

    public static void main(String[] args) {
        int[] a = {10, 20, 30, 40};
        System.out.println(lowerInsertionIndex(a, 30)); // 2
        System.out.println(lowerInsertionIndex(a, 25)); // 2
    }
}
```

### Snippet 2: 2D Array Fill, Deep Copy, and `deepEquals`

```java
// collections/Arrays2DOps.java
import java.util.*;

public class Arrays2DOps {
    public static void main(String[] args) {
        int[][] dp = new int[3][4];
        for (int[] row : dp) {
            Arrays.fill(row, -1);
        }

        int[][] copy = new int[dp.length][];
        for (int i = 0; i < dp.length; i++) {
            copy[i] = Arrays.copyOf(dp[i], dp[i].length);
        }
        System.out.println(Arrays.deepEquals(dp, copy)); // true
    }
}
```

### Snippet 3: `Collections.rotate`, `unmodifiableList` View vs `List.copyOf`

```java
// collections/CollectionsHelpersDemo.java
import java.util.*;

public class CollectionsHelpersDemo {
    public static void main(String[] args) {
        List<Integer> nums = new ArrayList<>(List.of(1, 2, 3, 4, 5));
        Collections.rotate(nums, 2); // [4, 5, 1, 2, 3]
        Collections.reverse(nums);   // [3, 2, 1, 5, 4]

        List<String> backing = new ArrayList<>(List.of("a", "b"));
        List<String> view = Collections.unmodifiableList(backing);
        List<String> snapshot = List.copyOf(backing);
        backing.add("c");

        System.out.println(view.size());     // 3 (reflects backing change)
        System.out.println(snapshot.size()); // 2 (independent immutable snapshot)
    }
}
```

---

## 8. DSA Problems That Need It

1. **Rotate Array:** `Collections.rotate(list, k)` or 3-reversal pattern in $O(n)$ time, $O(1)$ space ([04-arrays-and-strings](../04-arrays-and-strings/README.md); *See also: LeetCode 189 — Rotate Array*).
2. **Longest Increasing Subsequence ($O(n \log n)$):** Maintain `tails` array and use `Arrays.binarySearch(tails, 0, len, x)` to find the replacement index ([16-dynamic-programming](../16-dynamic-programming/README.md); *See also: LeetCode 300 — Longest Increasing Subsequence*).
3. **DP Memoization Table Initialization:** `for (int[] row : memo) Arrays.fill(row, -1);` before top-down DFS ([16-dynamic-programming](../16-dynamic-programming/README.md)).
4. **Search Insert Position:** Direct application of `Arrays.binarySearch` decoding `-(idx) - 1` ([08-binary-search](../08-binary-search/README.md); *See also: LeetCode 35 — Search Insert Position*).
5. **Valid Anagram / Array Equality:** `Arrays.equals(freqA, freqB)` in $O(1)$ for fixed-size 26-char frequency arrays ([04-arrays-and-strings](../04-arrays-and-strings/README.md); *See also: LeetCode 242 — Valid Anagram*).

---

## 9. Interview Questions & Answers

<details>
<summary>1. What is the difference between Arrays.asList(arr) and List.of(arr)?</summary>

`Arrays.asList(T...)` returns a **mutable-element, fixed-size** view backed by the original array (supports `set`, allows `null`, reflects changes both ways, throws `UnsupportedOperationException` on `add`/`remove`). `List.of(T...)` returns an **immutable** list that rejects `null` and does not reflect mutations to any source array. Also, passing `int[]` to `Arrays.asList` creates `List<int[]>` of size 1.

</details>

<details>
<summary>2. How does Arrays.binarySearch encode a missing element's insertion point?</summary>

It returns `-(insertionPoint) - 1`. Subtracting 1 ensures that even an insertion point of `0` returns `-1` (strictly negative), unambiguously distinguishing "not found" from "found at index 0".

</details>

<details>
<summary>3. Why is Collections.nCopies(n, new ArrayList<>()) a bug for adjacency lists?</summary>

`Collections.nCopies(n, obj)` stores the exact same `obj` reference `n` times. Calling `adj.get(0).add(1)` mutates the single shared `ArrayList`, making every vertex appear to have edge `1`.

</details>

---

## 10. Quick Revise Card

- **Backing Structure:** Static utility methods on `Arrays` (arrays) and `Collections` (`Collection`/`List`/`Map`).
- **Key Operations:** `binarySearch` $O(\log n)$ (on arrays/`RandomAccess`), `rotate`/`reverse`/`fill`/`copyOf` $O(n)$.
- **Three Pitfalls:** (1) `Arrays.asList(int[])` gives `List<int[]>`; (2) `Collections.nCopies(n, mutableObj)` shares one reference; (3) `Collections.unmodifiableList` is a live view, unlike `List.copyOf`.
- **60-Second Spoken Recap:** "`Arrays` and `Collections` provide battle-tested helpers for binary search, array copying, 2D deep equality, filling, and rotation. Watch out for three classic traps: `Arrays.asList` on primitives wraps the whole array as one element, `Collections.nCopies` shares a single mutable reference, and `binarySearch` returns `-(insertionPoint) - 1` when absent."
- **Flashcards:**
  - **Q:** What does `Arrays.binarySearch` return if `target` is absent and belongs at index `0`? **A:** `-1` (`-(0) - 1`).
  - **Q:** How do you compare two `int[][]` matrices for value equality? **A:** `Arrays.deepEquals(a, b)`.
  - **Q:** What is the complexity of `Collections.binarySearch` on a `LinkedList`? **A:** $O(n)$ because `LinkedList` does not implement `RandomAccess`.
  - **Q:** Does `List.of` allow `null`? **A:** No (`NullPointerException`).
  - **Q:** Time and space complexity of `Collections.rotate`? **A:** $O(n)$ time, $O(1)$ space.

---

## 11. Further Reading

- [Oracle JDK 25 `Arrays` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)
- [Oracle JDK 25 `Collections` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collections.html)

---

**Navigation:** [<- Previous](./09-bitset.md) | [Module Index](./README.md) | [Next ->](./11-comparators-and-sorting.md)
