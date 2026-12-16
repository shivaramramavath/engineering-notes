# 02. Complexity and Analysis Questions

> Interview Q&A on amortized vs worst-case bounds, hidden $O(n)$ Java collection traps, Dual-Pivot Quicksort vs TimSort, and space/recursion-stack analysis.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [Module 03: Complexity and Analysis](../03-complexity-and-analysis/README.md), [00. Collections Interview Questions](./00-collections-interview-questions-with-answers.md) |
| **Java Version** | Java 17+ (verified against JDK 25.0.1 LTS) |
| **Status** | Complete |

## Contents
1. [Amortized vs Worst-Case Bounds (Q1–Q7)](#1-amortized-vs-worst-case-bounds-q1q7)
2. [Hidden $O(n)$ Collection & String Traps (Q8–Q15)](#2-hidden-on-collection--string-traps-q8q15)
3. [Sorting & Searching Complexity (Q16–Q21)](#3-sorting--searching-complexity-q16q21)
4. [Space Complexity & Recursion Stack (Q22–Q26)](#4-space-complexity--recursion-stack-q22q26)

---

## 1. Amortized vs Worst-Case Bounds (Q1–Q7)

<details>
<summary>1. What is the difference between <em>amortized</em> $O(1)$ and <em>worst-case</em> $O(1)$?</summary>

- **Worst-case $O(1)$:** Every single call completes in bounded constant time (e.g., `ArrayList.get(i)`, `PriorityQueue.peek()`).
- **Amortized $O(1)$:** An individual call may take $O(n)$ (e.g., `ArrayList.add(e)` when resizing, `ArrayDeque.addLast(e)` when growing), but across any sequence of $n$ operations, the **total** cost is $O(n)$, so the average cost per operation is $O(1)$.
In real-time/low-latency systems, occasional $O(n)$ resize spikes matter even when amortized cost is $O(1)$; pre-sizing collections avoids them.

</details>

<details>
<summary>2. Why does geometric resizing (1.5x or 2x) give amortized $O(1)$ append, whereas fixed-increment resizing (+100) gives $O(n)$?</summary>

- **Geometric growth (factor $r > 1$):** Resizes happen at sizes $1, r, r^2, \dots, n$. Total elements copied is $\le n \cdot \frac{r}{r - 1} = O(n)$ (for `ArrayList` 1.5x growth, $\le 3n$; for 2x growth, $\le 2n$). Dividing by $n$ gives $O(1)$ amortized.
- **Fixed-increment growth ($+c$):** Resizes happen at $c, 2c, 3c, \dots, n$. Total elements copied is $c + 2c + \dots + n = \Theta(n^2 / c)$, yielding **$\Theta(n)$ amortized per append**.

</details>

<details>
<summary>3. Explain why a monotonic stack/deque loop with a nested <code>while</code> loop still runs in $O(n)$ total time.</summary>

Even though there is a `while` loop inside a `for` loop over $n$ elements, **each element is pushed onto the `ArrayDeque` at most once and popped at most once**. Total pushes $\le n$ and total pops $\le n$, so the aggregate work across all iterations is $O(n)$, giving $O(1)$ amortized work per element.

</details>

<details>
<summary>4. What is the amortized vs worst-case time complexity of <code>HashMap.put</code> and <code>HashMap.get</code>?</summary>

- **Average / Amortized:** $O(1)$ for both `get` and `put` (even accounting for 2x table resizes).
- **Worst-case single operation:**
  - `get`: $O(\log n)$ if all keys collide into a treeified bucket of `Comparable` keys (or $O(n)$ if keys are non-`Comparable` and `tieBreakOrder` cannot separate them, or if table length $< 64$).
  - `put`: $O(n)$ when a resize is triggered, copying all $n$ entries into the new bucket array.

</details>

<details>
<summary>5. Why is building a heap with <code>new PriorityQueue&lt;&gt;(collection)</code> $O(n)$ instead of $O(n \log n)$?</summary>

Inserting $n$ elements one-by-one via `offer` takes $\sum_{i=1}^n O(\log i) = O(n \log n)$.
`new PriorityQueue<>(collection)` uses **Floyd's bottom-up heapify**, sifting down from the last non-leaf node (`n / 2 - 1`) to `0`. Most nodes are near the bottom and sift at most 1–2 levels:
$$\sum_{h=0}^{\lfloor \log_2 n \rfloor} \frac{n}{2^{h+1}} \cdot h = O(n).$$

</details>

<details>
<summary>6. What is the amortized complexity of Disjoint Set Union (Union-Find) with path compression and union by rank/size?</summary>

$O(\alpha(n))$ per `find` or `union`, where $\alpha(n)$ is the inverse Ackermann function. For any realistic $n$ (up to $10^{80}$), $\alpha(n) \le 4$, making it practically $O(1)$ amortized. Without union by rank/size (path compression alone), it is $O(\log n)$ amortized.

</details>

<details>
<summary>7. Why does a two-pointer sliding window run in $O(n)$ even when the inner <code>while</code> shrinks <code>left</code> multiple times?</summary>

Both `right` and `left` only move **monotonically forward** from `0` to `n - 1`. `right` increments $n$ times total, and `left` increments at most $n$ times total. With $O(1)$ state updates per step, total runtime is $O(n)$.

</details>

---

## 2. Hidden $O(n)$ Collection & String Traps (Q8–Q15)

<details>
<summary>8. Why is <code>PriorityQueue.remove(Object)</code> and <code>PriorityQueue.contains(Object)</code> $O(n)$?</summary>

A binary heap only guarantees partial ordering (`parent <= children`), not a BST total order. `PriorityQueue` has no hash index mapping elements to array slots, so `remove(Object)` and `contains(Object)` must **linearly scan `queue[0..size-1]`** in $O(n)$ time before sifting. In Dijkstra's algorithm, calling `pq.remove(neighbor)` turns $O((V + E)\log V)$ into **$O(VE)$**.

</details>

<details>
<summary>9. Why are <code>ArrayList.add(0, x)</code> and <code>ArrayList.remove(0)</code> $O(n)$?</summary>

`ArrayList` stores elements contiguously in `Object[]`. Inserting or removing at index `0` requires `System.arraycopy` to shift all $n$ (or $n - 1$) elements right or left. Calling `remove(0)` inside an $n$-iteration loop (e.g., simulating a queue with an `ArrayList`) silently degrades to **$O(n^2)$**. Use `ArrayDeque.pollFirst()` ($O(1)$) instead.

</details>

<details>
<summary>10. Why is iterating a <code>LinkedList</code> with <code>for (int i = 0; i &lt; list.size(); i++) list.get(i)</code> $O(n^2)$?</summary>

`LinkedList` does not implement `RandomAccess`. Each `list.get(i)` traverses pointers from the head (or tail if `i > size / 2`) taking $O(\min(i, n - i)) = O(n)$ steps. Doing this for $i = 0 \dots n - 1$ takes $\Theta(n^2)$ steps. Always iterate a `LinkedList` with an enhanced `for` loop or `Iterator` ($O(n)$), or better yet, use `ArrayList` or `ArrayDeque`.

</details>

<details>
<summary>11. What is the hidden complexity trap in <code>String</code> concatenation inside a loop?</summary>

Because Java `String` is immutable, `s = s + c` inside an $n$-iteration loop allocates a new `String` of length $1, 2, \dots, n$ and copies all prior characters on each step, costing $O(n^2)$ time and $O(n^2)$ garbage allocations. Use `StringBuilder` for **$O(n)$** total time.

</details>

<details>
<summary>12. What is the time complexity of <code>String.substring(begin, end)</code> in Java 7u6+ / Java 17+?</summary>

In Java 6, `substring` shared the parent `char[]` in $O(1)$ (which caused memory leaks when a tiny substring retained a huge buffer). Since Java 7u6 (and in Java 9+ Compact Strings), `substring` **copies** the slice into a new backing array, taking **$O(k)$** time and space where $k = \text{end} - \text{begin}$.
In sliding-window or DP problems on strings of length $n$, calling `s.substring(i, j)` inside a nested loop can add an $O(n)$ factor, turning $O(n^2)$ into $O(n^3)$ if not careful.

</details>

<details>
<summary>13. What is the time complexity of <code>Collections.frequency(list, target)</code> and <code>list.contains(x)</code>?</summary>

Both perform a linear scan over the list: **$O(n)$**. Calling `list.contains(x)` inside a loop over $m$ items (e.g., deduplicating into an `ArrayList`) takes $O(mn)$ instead of $O(m + n)$ with a `HashSet`.

</details>

<details>
<summary>14. What is the time complexity of <code>HashMap.keySet().size()</code> vs iterating <code>new HashMap&lt;&gt;(1_000_000)</code> with 5 entries?</summary>

- `size()` is **$O(1)$** (maintained as a field).
- Iterating over `entrySet()` / `keySet()` on a `HashMap` is **$O(\text{capacity} + \text{size})$**! A `HashMap` with capacity `1_048_576` and 5 entries still scans over 1 million empty table slots during iteration.

</details>

<details>
<summary>15. What is the time complexity of <code>TreeMap.subMap(lo, hi).size()</code>?</summary>

**$O(k)$**, where $k$ is the number of entries in `[lo, hi)`! `TreeMap` stores a total `size` for the whole map, **not** subtree sizes on each Red-Black tree node. Calling `subMap(lo, hi).size()` iterates through all $k$ entries in the range to count them. (If you need $O(\log n)$ order-statistic / range counts, use a Fenwick Tree / Segment Tree / balanced BST with subtree sizes.)

</details>

---

## 3. Sorting & Searching Complexity (Q16–Q21)

<details>
<summary>16. Compare the algorithms and complexities of <code>Arrays.sort(int[])</code> vs <code>Arrays.sort(T[])</code> / <code>Collections.sort(List&lt;T&gt;)</code>.</summary>

| Method | Algorithm | Best | Average | Worst | Extra Space | Stable? |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `Arrays.sort(int[])` (primitives) | **Dual-Pivot Quicksort** | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ (rare) | $O(\log n)$ stack | **No** |
| `Arrays.sort(T[])` / `Collections.sort` | **TimSort** (hybrid merge/insertion) | $O(n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ temp array | **Yes** |

</details>

<details>
<summary>17. When can <code>Arrays.sort(int[])</code> degrade, and how do you guarantee $O(n \log n)$ worst-case in competitive programming?</summary>

Dual-Pivot Quicksort in OpenJDK uses heuristics to avoid $O(n^2)$ on already-sorted or equal inputs, but specially crafted adversarial inputs can still trigger $O(n^2)$ behavior on primitive arrays. To guarantee $O(n \log n)$ worst-case on `int[]`:
- Fisher-Yates shuffle the `int[]` before calling `Arrays.sort(arr)` (gives $O(n \log n)$ with overwhelming probability), **or**
- Use `Integer[]` / `List<Integer>` with `Collections.sort` (TimSort guarantees $O(n \log n)$ worst-case, at the cost of boxing memory).

</details>

<details>
<summary>18. Why does TimSort achieve $O(n)$ best-case time on nearly sorted data?</summary>

TimSort scans the array for naturally occurring ascending or strictly descending **runs** (reversing descending runs in-place), uses binary insertion sort to extend tiny runs up to `minRun` (typically 32–64), and merges runs on a stack using galloping mode when one run consistently wins. On an already-sorted array, it finds 1 run of length $n$ in $O(n)$ comparisons and performs zero merges.

</details>

<details>
<summary>19. What is the time complexity of sorting an array of $n$ strings of average length $L$?</summary>

**$O(n \log n \cdot L)$**, not $O(n \log n)$! TimSort performs $O(n \log n)$ comparisons, and each `String.compareTo` takes up to $O(L)$ character comparisons in the worst case (when strings share long prefixes). Similarly, inserting $n$ strings of length $L$ into a `HashSet` takes $O(n L)$ to hash and compare them.

</details>

<details>
<summary>20. Why should binary search midpoints never be written as <code>(left + right) / 2</code>?</summary>

If `left + right > Integer.MAX_VALUE` (e.g., `left = 1_500_000_000`, `right = 1_500_000_000`), `left + right` overflows to a negative `int`, causing `(left + right) / 2` to become negative and throw `ArrayIndexOutOfBoundsException`. Always use:
- `int mid = left + (right - left) / 2;` (safe when `left <= right` and both $\ge 0$), or
- `int mid = (left + right) >>> 1;` (unsigned right shift, works for all non-negative `int` indices up to `Integer.MAX_VALUE`).

</details>

<details>
<summary>21. What is the time complexity of <code>Collections.binarySearch(list, key)</code> on an <code>ArrayList</code> vs a <code>LinkedList</code>?</summary>

- **`ArrayList` (`RandomAccess`):** $O(\log n)$ comparisons and $O(\log n)$ `get(mid)` calls $\implies$ **$O(\log n)$** total.
- **`LinkedList` (non-`RandomAccess`):** `Collections.binarySearch` uses `indexedBinarySearch` vs `iteratorBinarySearch`, advancing a `ListIterator` linearly to `mid` on each probe. Comparisons are $O(\log n)$, but pointer traversal takes $O(n/2 + n/4 + \dots) = O(n)$ $\implies$ **$O(n)$** total!

</details>

---

## 4. Space Complexity & Recursion Stack (Q22–Q26)

<details>
<summary>22. How much space does recursive DFS on a binary tree or graph of $n$ nodes take?</summary>

- **Balanced binary tree:** $O(\log n)$ call-stack frames.
- **Skewed binary tree (linked list shape) or general graph path:** **$O(n)$** call-stack frames.
In Java, the default thread stack size (`-Xss`, typically 512 KB–1 MB) can overflow (`StackOverflowError`) at around $5{,}000$–$15{,}000$ recursive frames! For $n \ge 10^5$ on skewed trees or long graph paths, convert recursion to an explicit `ArrayDeque` stack.

</details>

<details>
<summary>23. What is the space complexity of Merge Sort on an array vs on a singly-linked list?</summary>

- **On `int[]`:** $O(n)$ auxiliary space for the temporary merge buffer + $O(\log n)$ recursion stack = **$O(n)$**.
- **On `ListNode` (singly-linked list):** Top-down Merge Sort uses **$O(\log n)$** recursion stack space (no extra array needed since nodes are relinked in-place); bottom-up iterative Merge Sort uses **$O(1)$** auxiliary space!

</details>

<details>
<summary>24. Estimate the memory footprint of <code>int[1_000_000]</code> vs <code>ArrayList&lt;Integer&gt;</code> vs <code>HashSet&lt;Integer&gt;</code> in Java.</summary>

Approximate heap usage on a 64-bit JVM with compressed OOPs (4-byte references):
- `int[1_000_000]`: **~4 MB** (4 bytes per primitive `int`).
- `ArrayList<Integer>` (1M distinct values): **~20 MB** (~4 MB `Object[]` references + 1M boxed `Integer` objects at 16 bytes each).
- `HashSet<Integer>` (1M distinct values): **~56–64 MB** (`HashMap.Node` = 32 bytes each + `Integer` = 16 bytes each + `Node[]` table at `0.75f` load factor).
For dense integer domains, `int[]` or `BitSet` uses 10x–30x less memory and avoids GC pressure.

</details>

<details>
<summary>25. What is the space complexity of BFS vs DFS on a grid of size $R \times C$?</summary>

- **DFS:** Worst-case stack depth is $O(R \cdot C)$ (e.g., a spiral path visiting all cells).
- **BFS:** The queue holds at most the current frontier (diagonal wave), which is $O(\min(R, C))$ on an empty grid, or up to $O(R \cdot C)$ if a `visited` array/set is used (plus `visited` itself is $O(R \cdot C)$ unless mutating the grid in-place).

</details>

<details>
<summary>26. Does Quickselect (Hoare/Lomuto partition) run in $O(n)$ average time, and what is its worst-case?</summary>

- **Average time:** $T(n) = T(n/2) + O(n) = O(n)$ (geometric series $n + n/2 + n/4 + \dots = 2n$).
- **Worst-case time:** $O(n^2)$ if pivots consistently pick the minimum or maximum element. Randomizing the pivot (`ThreadLocalRandom` or `Random` swap before partitioning) prevents adversarial $O(n^2)$ inputs.
- **Space:** $O(1)$ iterative, $O(\log n)$ average / $O(n)$ worst-case recursive.

</details>

---

**Navigation:** [<- Previous](./01-hashmap-deep-dive-questions.md) | [Module Index](./README.md) | [Next ->](./03-design-and-tradeoff-questions.md)
