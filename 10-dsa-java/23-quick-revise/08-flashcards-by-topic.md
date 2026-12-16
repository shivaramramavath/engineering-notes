# 08 — Flashcards by Topic

> High-yield Q/A flashcards across every core DSA topic. Cover the answer, speak your response aloud in under 20 seconds, and verify against the key invariant.

---

## 1. Java Collections & Complexity

1. **Q:** Why should you use `ArrayDeque` instead of `Stack` or `LinkedList` for stacks and queues?
   **A:** `ArrayDeque` is unsynchronized (faster than `Stack`), backed by a contiguous circular array (better cache locality and no per-node allocation unlike `LinkedList`), and gives amortized $O(1)$ at both ends.
2. **Q:** What happens in `HashMap` when many keys hash to the same bucket?
   **A:** When a bucket reaches `TREEIFY_THRESHOLD = 8` and table capacity $\ge 64$ (`MIN_TREEIFY_CAPACITY`), it converts from a linked list to a Red-Black tree, improving worst-case lookup from $O(n)$ to $O(\log n)$ (for `Comparable` keys).
3. **Q:** What is the time complexity of `PriorityQueue.remove(Object)` and `PriorityQueue.contains(Object)`?
   **A:** $O(n)$ linear scan. Use lazy deletion (push updated entry, skip stale entries on `poll`) instead.
4. **Q:** Why does `a == b` sometimes return `false` for two `Integer` objects with value `500`?
   **A:** `Integer.valueOf` only caches `[-128, 127]`. Outside that range, `==` compares object references; use `.equals()` or unbox to `int`.
5. **Q:** How do you get the first/last element of a `List` in Java 17 vs Java 21+?
   **A:** Java 21+ `SequencedCollection` adds `getFirst()`, `getLast()`, and `reversed()`. In Java 17, use `list.get(0)` and `list.get(list.size() - 1)`.

---

## 2. Arrays, Two Pointers & Sliding Window

1. **Q:** When does Sliding Window fail on a contiguous subarray sum problem, and what replaces it?
   **A:** It fails when negative numbers break window monotonicity. Replace it with **Prefix Sum + `HashMap`**.
2. **Q:** How do you count subarrays with **exact** $k$ distinct elements using Sliding Window?
   **A:** Compute `atMost(k) - atMost(k - 1)` because "at most $k$" is monotonic when expanding/shrinking.
3. **Q:** In 3Sum, after finding a valid triplet, what must you do to avoid duplicates in $O(1)$ extra space?
   **A:** Sort first, skip duplicate anchor `nums[i] == nums[i - 1]`, and advance `left`/`right` past repeated values after recording a match.
4. **Q:** What is the difference between `prefix` map seeding `map.put(0L, 1)` vs `map.put(0L, -1)`?
   **A:** `0L -> 1` counts subarrays (a prefix equal to `target` from index `0` adds `1`); `0L -> -1` maximizes subarray length (`i - (-1) = i + 1`).
5. **Q:** Why is `Arrays.sort(int[])` risky on adversarial inputs compared to `Arrays.sort(Integer[])`?
   **A:** `int[]` uses Dual-Pivot Quicksort ($O(n^2)$ rare worst case, unstable), whereas `Integer[]` uses TimSort ($O(n \log n)$ worst case, stable).

---

## 3. Binary Search & Sorting

1. **Q:** Why must binary search compute `lo + (hi - lo) / 2` instead of adding `lo + hi` directly?
   **A:** `lo + hi` can overflow `Integer.MAX_VALUE`, wrapping to a negative index.
2. **Q:** In Binary Search on Answer, what property must the feasibility predicate `can(mid)` satisfy?
   **A:** Monotonicity: all `false` followed by all `true` (or vice versa), so discarding half the search space is always valid.
3. **Q:** In lower-bound binary search (`while (lo < hi)`), why do we set `hi = mid` instead of `hi = mid - 1` when `can(mid)` is `true`?
   **A:** `mid` itself might be the first valid answer, so we cannot exclude it from `[lo, hi]`.
4. **Q:** How do you search in a rotated sorted array without duplicates?
   **A:** At least one half (`[lo, mid]` or `[mid, hi]`) is always sorted; check if `target` lies in the sorted half to decide which half to keep.
5. **Q:** What is the worst-case vs average-case time of Quickselect for $k$-th largest?
   **A:** $O(n)$ average, $O(n^2)$ worst case (mitigated by random pivot or `PriorityQueue` $O(n \log k)$ guaranteed).

---

## 4. Stacks, Queues & Monotonic Structures

1. **Q:** What problem signals point to a Monotonic Stack?
   **A:** "Next greater/smaller element", "previous smaller", histogram largest rectangle, or daily temperatures.
2. **Q:** Why do we store **indices** rather than values in a Monotonic Stack or Deque?
   **A:** Indices let us both look up `nums[idx]` and compute distances (`i - idx`) or window expiration (`idx <= i - k`).
3. **Q:** How does a Min-Stack support `getMin()` in $O(1)$?
   **A:** Store `(value, currentMin)` pairs (or a second parallel stack) so each pop restores the previous minimum.
4. **Q:** What is the amortized time of implementing a Queue using two `ArrayDeque` stacks?
   **A:** $O(1)$ amortized per `offer`/`poll` because each element moves from `inStack` to `outStack` at most once.

---

## 5. Linked Lists & Trees

1. **Q:** How do you find the start of a cycle in a linked list in $O(1)$ space?
   **A:** Run Floyd's slow/fast pointers until they meet; reset one pointer to `head` and advance both 1 step at a time until they meet at the cycle entry.
2. **Q:** Why is a dummy head node useful in linked list problems?
   **A:** It eliminates special-case `null` checks when the head itself is deleted, merged, or reordered.
3. **Q:** What property distinguishes a BST from a general binary tree?
   **A:** An **in-order** traversal of a BST yields values in strictly increasing order (and each node must satisfy `(min, max)` range bounds, not just immediate child comparisons).
4. **Q:** How do you find the Lowest Common Ancestor (LCA) in a general binary tree?
   **A:** Post-order DFS: return `root` if `root == p || root == q`; if both left and right subtrees return non-null, `root` is the LCA; otherwise return the non-null child.
5. **Q:** What is the space complexity of recursive DFS on a binary tree of $n$ nodes?
   **A:** $O(h)$ where $h$ is tree height: $O(\log n)$ for balanced trees, $O(n)$ worst case for a skewed chain.

---

## 6. Heaps & Priority Queues

1. **Q:** To find the **$k$-th largest** element in a stream, do you use a min-heap or a max-heap of size $k$?
   **A:** A **min-heap** of size $k$: `peek()` is the $k$-th largest, and anything smaller than `peek()` can be discarded.
2. **Q:** How do you maintain a streaming median in $O(\log n)$ per insertion?
   **A:** Two heaps: a max-heap for the lower half and a min-heap for the upper half, kept balanced within size difference $\le 1$.
3. **Q:** What is the time complexity of heapifying an existing array of $n$ elements (`new PriorityQueue<>(collection)`)?
   **A:** $O(n)$ bottom-up Floyd's heapify, not $O(n \log n)$.
4. **Q:** How do you merge $k$ sorted lists of total $N$ nodes?
   **A:** Push the $k$ list heads into a min-heap; repeatedly poll the smallest node and push `node.next`. Time $O(N \log k)$, Space $O(k)$.

---

## 7. Graphs: BFS, DFS & Topological Sort

1. **Q:** Why must BFS mark `visited[next] = true` on **enqueue** rather than on dequeue?
   **A:** Marking on dequeue allows multiple neighbors to enqueue the same node before it is processed, causing redundant work and potential TLE/MLE.
2. **Q:** When should you use Multi-Source BFS?
   **A:** When finding shortest distance from **any** of several starting cells/nodes (e.g., rotting oranges, 0/1 matrix): enqueue all sources at distance `0` initially.
3. **Q:** How does Kahn's algorithm detect a cycle in a directed graph?
   **A:** After processing all `indegree == 0` nodes, if `processedCount < V`, at least one cycle exists.
4. **Q:** When is 0-1 BFS faster than Dijkstra?
   **A:** When all edge weights are in $\{0, 1\}$: use an `ArrayDeque` (`offerFirst` for weight `0`, `offerLast` for weight `1`) in $O(V + E)$ time.

---

## 8. Shortest Paths, MST & DSU

1. **Q:** Why does Dijkstra fail with negative edge weights?
   **A:** Once a node is popped from the min-heap, Dijkstra assumes its distance is final; a later negative edge could still reduce it.
2. **Q:** When do you choose Bellman-Ford vs Floyd-Warshall?
   **A:** Bellman-Ford ($O(VE)$) for single-source with negative edges / negative-cycle detection; Floyd-Warshall ($O(V^3)$) for all-pairs shortest paths when $V \le 400$.
3. **Q:** What two optimizations make Disjoint Set Union (DSU) run in $O(\alpha(n))$ amortized time?
   **A:** **Path compression** in `find` and **union by rank/size** in `union`.
4. **Q:** How does Kruskal's MST algorithm work?
   **A:** Sort all edges by weight ascending, iterate through them, and `union(u, v)` in DSU if they are in different components until $V - 1$ edges are chosen.

---

## 9. Tries & Strings

1. **Q:** When is a Trie better than a `HashSet<String>`?
   **A:** When you need prefix queries (`startsWith`), lexicographical traversal, autocomplete, or bitwise XOR maximization (`0/1` Trie).
2. **Q:** What is the key idea of KMP string matching?
   **A:** Precompute the LPS (Longest Proper Prefix which is also Suffix) array in $O(m)$ so mismatches never move the text pointer backward, achieving $O(n + m)$ total time.
3. **Q:** Why should rolling hash (Rabin-Karp) verify exact character equality on hash match?
   **A:** To eliminate false positives from hash collisions (or use double hashing with two independent moduli).

---

## 10. Recursion & Backtracking

1. **Q:** How do you avoid duplicate subsets/permutations when the input contains duplicate values?
   **A:** Sort the input first, and skip `nums[i] == nums[i - 1]` when `i > start` (subsets/combinations) or when `!used[i - 1]` (permutations).
2. **Q:** What constraint size $n$ usually signals Backtracking or Bitmask DP?
   **A:** $n \le 20$ (for $2^n$ subsets/bitmask) or $n \le 10$ (for $n!$ permutations).
3. **Q:** Why must you copy `new ArrayList<>(path)` when recording a backtracking solution?
   **A:** `path` is mutated in place as recursion unwinds; adding `path` directly would leave all results pointing to an empty list.

---

## 11. Dynamic Programming

1. **Q:** What are the two prerequisites for Dynamic Programming?
   **A:** **Optimal substructure** (optimal solution builds from optimal subproblems) and **overlapping subproblems**.
2. **Q:** In 0/1 Knapsack vs Unbounded Knapsack 1D space optimization, which direction does the capacity loop run?
   **A:** **Backwards** (`W` down to `w[i]`) for 0/1 Knapsack (each item used once); **forwards** (`w[i]` up to `W`) for Unbounded Knapsack (unlimited reuse).
3. **Q:** How do you compute Longest Increasing Subsequence (LIS) in $O(n \log n)$?
   **A:** Maintain a `tails` array where `tails[k]` is the smallest ending value of an increasing subsequence of length `k + 1`, updating via binary search (`lowerBound`).
4. **Q:** When can a 2D DP `dp[i][j]` be compressed to 1D?
   **A:** When row `i` only depends on row `i - 1` (and possibly the current row `i`).

---

## 12. Bit Manipulation, Math & Range Queries

1. **Q:** What does `x & -x` compute, and where is it used?
   **A:** Isolates the lowest set bit of `x`; used to jump between parent/child indices in a Fenwick Tree (BIT).
2. **Q:** What is the total time complexity of iterating over all submasks of all masks in $[0, 2^n)$?
   **A:** $O(3^n)$, because each of the $n$ bits has 3 states: not in `mask`, in `mask` but not `sub`, or in both.
3. **Q:** When do you choose a Fenwick Tree (BIT) over a Segment Tree?
   **A:** Choose Fenwick for invertible prefix queries (sum, XOR) with point updates (simpler, ~10 lines, lower constant factor); choose Segment Tree for non-invertible range queries (`min`, `max`, `gcd`) or lazy range updates.
4. **Q:** Why do we divide **before** multiplying in `lcm(a, b) = (a / gcd(a, b)) * b`?
   **A:** To prevent `a * b` from overflowing before the division shrinks the result.

---

**Navigation:** [<- Previous](./07-templates-on-one-page-per-topic.md) | [Module Index](./README.md) | [Next ->](./09-last-day-revision-plan.md)
