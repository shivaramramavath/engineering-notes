# 00 — One-Page Card Per Pattern

> Ultra-compact revision cards for every core DSA pattern: recognition signals, Java toolbox, complexity, top pitfalls, and a 60-second spoken recap.

---

## 1. Two Pointers

- **When to Recognise:** Sorted array/list, pair/triplet sum, palindrome check, in-place partitioning or deduplication, $O(1)$ extra space target.
- **Java Collection / Toolbox:** Primitive arrays (`int[]`), `char[]`, `List<T>`, `Arrays.sort(nums)`.
- **Complexity:** Time $O(n)$ (or $O(n \log n)$ if sorting first) | Space $O(1)$
- **Top 3 Pitfalls:**
  1. Forgetting to skip duplicate values in 3Sum/4Sum after finding a match.
  2. Using `left <= right` instead of `left < right` when indices must be distinct.
  3. Advancing the wrong pointer when trying to shrink or grow a pair sum.
- **60-Second Spoken Recap:** "When the input is sorted—or can be sorted without losing needed indices—two pointers let us eliminate a $O(n^2)$ nested loop. Opposite-end pointers converge by discarding the side that cannot improve the target; same-direction slow/fast pointers partition or compact elements in place in $O(n)$ time and $O(1)$ space."

---

## 2. Sliding Window

- **When to Recognise:** Contiguous subarray or substring; keywords like *longest*, *shortest*, *at most $k$*, *exact $k$*, or *fixed window size $k$*.
- **Java Collection / Toolbox:** `int[128]` / `int[256]` ASCII frequency array, `HashMap<Integer, Integer>`, `ArrayDeque<Integer>` (monotonic window max/min).
- **Complexity:** Time $O(n)$ (each element enters and leaves at most once) | Space $O(k)$ or $O(|\Sigma|)$
- **Top 3 Pitfalls:**
  1. Shrinking with `if` instead of `while` when finding the longest valid window (or vice versa).
  2. Counting "exact $k$ distinct" directly instead of `atMost(k) - atMost(k - 1)`.
  3. Using sliding window when negative numbers break monotonicity (use prefix sum + `HashMap` instead).
- **60-Second Spoken Recap:** "For contiguous subarrays where validity is monotonic as the window expands or shrinks, I expand `right` to include elements and shrink `left` while the window violates (or satisfies, for minimum length) the constraint. Since both pointers only move forward, total work is linear."

---

## 3. Prefix Sum + HashMap

- **When to Recognise:** Subarray sum equals $k$, subarray divisible by $k$, balanced 0/1 subarrays, **negative numbers present** (sliding window fails).
- **Java Collection / Toolbox:** `HashMap<Long, Integer>` (count or earliest index), `long[]` prefix array.
- **Complexity:** Time $O(n)$ | Space $O(n)$
- **Top 3 Pitfalls:**
  1. Forgetting to seed `map.put(0L, 1)` (for counts) or `map.put(0L, -1)` (for max length).
  2. Using `int` for running sum when values can reach $10^5 \times 10^9$ (`long` required).
  3. Handling negative modulo in Java (`(rem % k + k) % k` needed because `-1 % 5 == -1`).
- **60-Second Spoken Recap:** "A subarray sum from `i + 1` to `j` equals `prefix[j] - prefix[i]`. By storing seen prefix sums in a `HashMap` as we scan left to right, checking if `prefix[j] - target` exists gives $O(1)$ lookup per index, turning $O(n^2)$ subarray search into $O(n)$ even with negative numbers."

---

## 4. Binary Search (Index & Answer Space)

- **When to Recognise:** Sorted array, rotated sorted array, peak finding, or *minimize the maximum* / *maximize the minimum* over a monotonic feasibility predicate `can(mid)`.
- **Java Collection / Toolbox:** `Arrays.binarySearch`, custom `lo + (hi - lo) / 2` loop.
- **Complexity:** Time $O(\log n)$ or $O(n \log(\text{range}))$ | Space $O(1)$
- **Top 3 Pitfalls:**
  1. Writing `(lo + hi) / 2` instead of `lo + (hi - lo) / 2` (overflows when `lo + hi > Integer.MAX_VALUE`).
  2. Infinite loop with `lo = mid` when `mid = lo + (hi - lo) / 2` rounds down (use `lo + (hi - lo + 1) / 2` or standard `ans` tracking).
  3. Off-by-one on search bounds (`hi = n` vs `hi = n - 1`) for lower-bound vs exact match.
- **60-Second Spoken Recap:** "Beyond sorted arrays, binary search applies whenever a boolean predicate `feasible(x)` flips from `false` to `true` (or `true` to `false`) at a single threshold. I define tight `[lo, hi]` bounds, compute `mid = lo + (hi - lo) / 2`, record valid answers, and halve the search space."

---

## 5. Monotonic Stack & Monotonic Deque

- **When to Recognise:** Next greater/smaller element, span/histogram area, trapping water, sliding window maximum/minimum.
- **Java Collection / Toolbox:** `ArrayDeque<Integer>` storing **indices** (never legacy `Stack`).
- **Complexity:** Time $O(n)$ amortized | Space $O(n)$
- **Top 3 Pitfalls:**
  1. Storing values instead of indices (loses distance/width calculation).
  2. Using `<` vs `<=` inconsistently, causing double-counting on duplicate values.
  3. Forgetting to drain remaining elements (or using sentinel `0` / `n` bounds).
- **60-Second Spoken Recap:** "Each index is pushed onto the `ArrayDeque` once and popped at most once. When a new element breaks monotonicity, popping reveals the exact nearest greater/smaller boundary for the popped index, giving linear total time."

---

## 6. Linked List (Fast/Slow & In-Place Reversal)

- **When to Recognise:** Cycle detection, middle node, palindrome list, reverse sublist, merge $k$ lists, LRU cache.
- **Java Collection / Toolbox:** `dsa.Toolbox.ListNode` (`val`, `next`), dummy head node.
- **Complexity:** Time $O(n)$ | Space $O(1)$
- **Top 3 Pitfalls:**
  1. NullPointerException on `fast.next.next` when `fast == null || fast.next == null` is not checked.
  2. Returning `head` instead of `dummy.next` after head-modifying operations.
  3. Losing `next` pointer during in-place reversal (`ListNode nxt = curr.next; curr.next = prev;`).
- **60-Second Spoken Recap:** "A dummy head eliminates edge cases at position 0. Fast/slow pointers (`1x` vs `2x`) find the midpoint or cycle entry in $O(1)$ space, and 3-pointer reversal flips links in place without extra allocation."

---

## 7. Trees (DFS, BFS, BST)

- **When to Recognise:** Hierarchical data, path sums, LCA, diameter, level-order traversal, validate/search BST.
- **Java Collection / Toolbox:** `dsa.Toolbox.TreeNode`, `ArrayDeque<TreeNode>` for BFS/iterative DFS.
- **Complexity:** Time $O(n)$ | Space $O(h)$ DFS recursion stack ($O(n)$ skewed) or $O(w)$ BFS queue
- **Top 3 Pitfalls:**
  1. Confusing global answer update (e.g., diameter through `node`) with value returned to parent (`1 + max(left, right)`).
  2. Validating BST by checking only immediate children instead of passing `(min, max)` `long` bounds.
  3. Returning `null` vs `0` vs `Integer.MIN_VALUE` incorrectly for empty subtrees.
- **60-Second Spoken Recap:** "Most tree problems decompose into post-order DFS: compute left and right subtree results, update a global best if paths can bend through the current node, and return the single-branch extension to the parent. Level-order problems use a `Queue` (`ArrayDeque`) snapshotting `queue.size()` per level."

---

## 8. Heaps / Two Heaps / Top-K

- **When to Recognise:** $k$-th largest/smallest, merge $k$ sorted streams, streaming median, greedy task scheduling.
- **Java Collection / Toolbox:** `PriorityQueue<T>` (min-heap by default), `Integer.compare` / `Comparator.comparingInt`.
- **Complexity:** Time $O(n \log k)$ (Top-$k$) or $O(n \log n)$ | Space $O(k)$ or $O(n)$
- **Top 3 Pitfalls:**
  1. Using `(a, b) -> b - a` for max-heap (overflows on `Integer.MIN_VALUE`; use `Comparator.reverseOrder()` or `(a, b) -> Integer.compare(b, a)`).
  2. Calling `pq.remove(obj)` inside a loop ($O(n)$ linear scan—use lazy deletion instead).
  3. Using a max-heap of size $n$ when a min-heap of size $k$ gives $O(n \log k)$ time and $O(k)$ space.
- **60-Second Spoken Recap:** "To find the Top-$k$ largest elements, maintain a min-heap of size $k$ and evict the smallest whenever size exceeds $k$. For streaming medians, balance a max-heap for the lower half and a min-heap for the upper half so their sizes differ by at most 1."

---

## 9. Graphs (BFS, DFS, Topo Sort, Shortest Path, Union-Find)

- **When to Recognise:** Grids, networks, prerequisites/dependencies, connected components, shortest unweighted/weighted paths.
- **Java Collection / Toolbox:** `List<List<Integer>>` / `List<List<int[]>>`, `ArrayDeque`, `PriorityQueue<int[]>`, `dsa.Toolbox.DSU`.
- **Complexity:** BFS/DFS/Topo: $O(V + E)$ | Dijkstra: $O((V + E) \log V)$ | DSU: $O((V + E) \cdot \alpha(V))$
- **Top 3 Pitfalls:**
  1. Marking `visited` on **pop** instead of on **enqueue** in BFS (causes exponential duplicate enqueues).
  2. Using Dijkstra with negative edge weights (use Bellman-Ford $O(VE)$).
  3. Forgetting stale-entry skip (`if (d > dist[u]) continue;`) in lazy-deletion Dijkstra.
- **60-Second Spoken Recap:** "Unweighted shortest path uses BFS with visited-on-push. Weighted non-negative shortest path uses Dijkstra with a min-heap and stale-entry skipping. DAG ordering uses Kahn's BFS topological sort with `indegree == 0` queue. Dynamic connectivity uses `DSU` with path compression and union by rank."

---

## 10. Backtracking

- **When to Recognise:** Generate all subsets, permutations, combinations, N-Queens, word search; small $n$ ($n \le 15$–$20$).
- **Java Collection / Toolbox:** `List<Integer> path`, `boolean[] used`, `StringBuilder`.
- **Complexity:** Time $O(2^n)$ subsets / $O(n!)$ permutations | Space $O(n)$ recursion depth
- **Top 3 Pitfalls:**
  1. Adding `path` directly to `res` instead of `new ArrayList<>(path)` (stores mutable reference).
  2. Forgetting duplicate pruning (`if (i > start && nums[i] == nums[i - 1]) continue;` after sorting).
  3. Missing state restoration (`used[i] = false; path.remove(path.size() - 1);`) on early return.
- **60-Second Spoken Recap:** "Backtracking explores a decision tree via `choose -> explore -> unchoose`. Sorting first lets us skip duplicate branches at the same depth, and copying `new ArrayList<>(path)` at base cases preserves the snapshot."

---

## 11. Dynamic Programming (1D, 2D, Knapsack, Interval, DAG)

- **When to Recognise:** Counting ways, min/max cost, optimal substructure + overlapping subproblems, choices at step `i` depend on previous states.
- **Java Collection / Toolbox:** `int[]` / `long[]` / `int[][]`, `Arrays.fill(dp, INF)`.
- **Complexity:** Time $O(\text{states} \times \text{transition})$ | Space $O(\text{states})$ (often reducible by 1 dimension)
- **Top 3 Pitfalls:**
  1. Iterating 0/1 Knapsack capacity **forward** instead of **backward** (turns 0/1 into unbounded).
  2. Integer overflow when adding `INF` (`INF + cost` wraps negative; use `INF = 1_000_000_000` or `long`).
  3. Wrong loop order in interval DP (outer loop must be length `len`, not start index `i`).
- **60-Second Spoken Recap:** "I define the state meaning, base cases, and recurrence clearly first—often via top-down memoization—then convert to bottom-up DP if stack depth or constant factors matter, compressing dimensions when row `i` only depends on row `i - 1`."

---

## 12. Greedy & Intervals

- **When to Recognise:** Activity selection, merge intervals, minimum arrows/platforms, Huffman/jump game, local choice provably optimal.
- **Java Collection / Toolbox:** `Arrays.sort(intervals, (a, b) -> Integer.compare(a[1], b[1]))` or `a[0]`.
- **Complexity:** Time $O(n \log n)$ | Space $O(1)$ to $O(n)$
- **Top 3 Pitfalls:**
  1. Sorting by start time when non-overlapping selection requires sorting by **end time**.
  2. Using `(a, b) -> a[0] - b[0]` comparator (overflows on extreme coordinates).
  3. Assuming greedy works without checking counterexamples (e.g., coin change with arbitrary denominations needs DP).
- **60-Second Spoken Recap:** "Interval merging sorts by start time; interval scheduling (max non-overlapping) sorts by earliest end time. Always verify greedy with an exchange argument or small counterexample before committing."

---

**Navigation:** [<- Previous](../22-mock-interviews-and-problem-sets/README.md) | [Module Index](./README.md) | [Next ->](./01-java-collections-cheat-sheet.md)
