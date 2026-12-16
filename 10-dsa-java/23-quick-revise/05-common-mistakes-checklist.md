# 05 — Common Mistakes Checklist

> Pre-submission and interview audit checklist for Java DSA: catch integer overflow, comparator bugs, hidden $O(n)$ collection traps, mutating iteration, and boundary errors before running code.

---

## 1. Integer Overflow & Arithmetic Traps

| Bug Pattern | Why It Fails | Safe Java Fix |
| :--- | :--- | :--- |
| Midpoint addition `lo + hi` divided by `2` | Overflows `int` when `lo + hi > Integer.MAX_VALUE` ($2^{31} - 1$), turning negative | `lo + (hi - lo) / 2` or `(lo + hi) >>> 1` |
| `int` prefix sums / products | $10^5$ elements up to $10^9$ sum to $10^{14}$, exceeding `int` | Use `long` for accumulators and `1L * a * b` before casting/mod |
| `Integer.MAX_VALUE + weight` | Adding any positive edge weight wraps around to `Integer.MIN_VALUE` | Use `final int INF = 1_000_000_000;` or `Long.MAX_VALUE / 4` |
| Negative modulo `x % k` | In Java, `-7 % 3 == -1` (keeps sign of dividend) | `((x % k) + k) % k` |
| `Math.abs(Integer.MIN_VALUE)` | Returns `Integer.MIN_VALUE` (negative!) because $+2^{31}$ does not fit in `int` | Promote to `long` first: `Math.abs((long) x)` |
| `1 << k` for `k >= 32` | `int` shift masks `k` by `& 31` (`1 << 32 == 1`) | Use `1L << k` when $k \in [0, 62]$ |

---

## 2. Comparators, Equality & Sorting

- **Never subtract in a `Comparator`:** Subtracting `a - b` overflows when `a` is negative and `b` is positive (e.g., `Integer.MIN_VALUE - 1` wraps to `Integer.MAX_VALUE`, reversing sort order).
  ```java
  // PitfallFix: Overflow-Safe Comparators
  Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
  PriorityQueue<int[]> minHeap = new PriorityQueue<>(Comparator.comparingInt(a -> a[1]));
  ```
- **Never compare boxed `Integer` with `==`:** `Integer.valueOf(int)` only caches `[-128, 127]`. Outside that range, `a == b` compares object references and returns `false` for equal values. Always use `.equals()` or unbox with `.intValue()`.
- **Know `Arrays.sort` stability & worst case:**
  - `Arrays.sort(int[])` uses **Dual-Pivot Quicksort** — **not stable**, $O(n \log n)$ average, rare $O(n^2)$ adversarial worst case.
  - `Arrays.sort(T[])` and `Collections.sort(List<T>)` use **TimSort** — **stable**, $O(n \log n)$ worst case, $O(n)$ on nearly sorted data.

---

## 3. Collections, Nulls & Iteration

- **Use `ArrayDeque`, never legacy `Stack` or `Vector`:** `Stack` and `Vector` synchronize every method call. `ArrayDeque` is faster, contiguous-array backed, and unsynchronized.
- **`ArrayDeque` prohibits `null`:** Calling `deque.offer(null)` throws `NullPointerException`. Use a sentinel or wrapper if you need to represent missing values (e.g., level-order tree serialization).
- **Never modify a collection inside an enhanced `for` loop:** Removing from a `List`, `Set`, or `Map` during `for (var x : col)` throws `ConcurrentModificationException`.
  ```java
  // PitfallFix: Safe Removal During Iteration
  Iterator<Map.Entry<Integer, Integer>> it = map.entrySet().iterator();
  while (it.hasNext()) {
      if (it.next().getValue() == 0) {
          it.remove();
      }
  }
  // Or simply: map.entrySet().removeIf(e -> e.getValue() == 0);
  ```
- **Avoid hidden $O(n)$ collection traps:**
  - `PriorityQueue.remove(Object)` and `contains(Object)` are **$O(n)$** linear scans (and `PriorityQueue` has **no decrease-key** — use lazy deletion with a `dist[]` check on `poll()`).
  - `ArrayList.remove(0)` and `add(0, x)` are **$O(n)$** shifts — use `ArrayDeque` or an index pointer.
  - `LinkedList.get(i)` is **$O(n)$** traversal — use `ArrayList` for random access.
- **Beware `HashMap` worst-case collisions:** If keys are not `Comparable` (or share poor `hashCode()`), buckets degrade; for custom keys, implement `equals` and `hashCode` properly (or use `record`, which generates both).

---

## 4. Strings & I/O

- **Never concatenate `String` in a loop:** `s += ch` allocates a new `String` each iteration, turning $O(n)$ into $O(n^2)$. Always use `StringBuilder`.
- **Avoid `String.split()` in hot loops:** `split(regex)` compiles a regex `Pattern` on each call unless it's a single non-regex char fast-path; prefer manual index scanning with `indexOf` or `charAt`.
- **Large stdin/stdout:** `Scanner` is slow for $n \ge 10^5$. Use `BufferedReader` + `StringTokenizer` and batch output with `StringBuilder`.

---

## 5. Indexing, Boundaries & Algorithm Invariants

- **Empty / single-element inputs:** Always trace `n == 0`, `n == 1`, all-equal elements, strictly increasing, and strictly decreasing inputs.
- **Binary search termination & bounds:**
  - Exact match: `while (lo <= hi)` with `lo = mid + 1` / `hi = mid - 1`.
  - Lower bound (first `true`): `while (lo < hi)` with `hi = mid` / `lo = mid + 1` (never `hi = mid - 1` when `mid` could be the answer).
- **BFS `visited` timing:** Mark `visited[next] = true` **when enqueueing**, not when polling — otherwise the same node gets enqueued multiple times, blowing up time and memory to exponential/TLE.
- **DP table sizing & base cases:** Verify whether `dp[i]` means "first `i` elements" (size `n + 1`, `dp[0]` = empty base) or "ending at index `i`" (size `n`), and never mix `0`-indexed input with `1`-indexed DP without `i - 1`.
- **Disconnected graphs:** In DFS/BFS/DSU problems, loop `for (int i = 0; i < n; i++)` instead of assuming node `0` reaches everything.
- **Java 17 vs Java 21+:** `list.getFirst()`, `list.getLast()`, and `list.reversed()` require **(Java 21+)** `SequencedCollection`. For Java 17 compatibility, use `list.get(0)`, `list.get(list.size() - 1)`, or `deque.peekFirst()` / `deque.peekLast()`.

---

## 6. 60-Second Pre-Submit Audit

1. [ ] Checked `n = 0`, `n = 1`, duplicates, and negative values?
2. [ ] Used `long` for sums, products, and `INF` arithmetic?
3. [ ] Safe binary search midpoint (`lo + (hi - lo) / 2`)?
4. [ ] Safe comparator (`Integer.compare`, never subtraction)?
5. [ ] No `==` on boxed `Integer` beyond `[-128, 127]`?
6. [ ] `ArrayDeque` instead of legacy `Stack`/`Vector`, and no `null` pushed?
7. [ ] No collection mutation inside enhanced `for`?
8. [ ] `StringBuilder` for string building in loops?
9. [ ] BFS marks `visited` on enqueue, not dequeue?
10. [ ] Complexity fits constraints ($n \le 10^5 \implies O(n \log n)$ or $O(n)$)?

---

**Navigation:** [<- Previous](./04-pattern-chooser-flowchart.md) | [Module Index](./README.md) | [Next ->](./06-bit-tricks-and-math-formula-sheet.md)
