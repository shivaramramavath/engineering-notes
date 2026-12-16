# Pattern-Mixed Timed Sets

> Four blind, timed mixed-pattern sets (45–60 minutes each) designed to train **cold pattern recognition**—no pattern tags are shown upfront. Commit to your approach and complexity target before opening any reveal block.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate -> Advanced |
| **Prerequisites** | [00-easy-warmups.md](./00-easy-warmups.md), [01-medium-core-set.md](./01-medium-core-set.md), [Pattern Chooser Flowchart](../23-quick-revise/04-pattern-chooser-flowchart.md) |
| **Estimated Time** | 45–60 min per set |
| **Java Version** | Java 17+ (JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## Time Budget & Scoring Rubric

### Standard 60-Minute Set Pacing
| Phase | Target Window | Goal |
| :--- | :---: | :--- |
| **1. Triage & Clarify** | `0:00 – 0:04` | Read all problems, state constraints, pick solve order (usually shortest/clearest first). |
| **2. Problem A (Warmup / Core)** | `0:04 – 0:22` | 3 min design + 10 min clean Java + 5 min dry-run & edge cases. |
| **3. Problem B (Core / Stretch)** | `0:22 – 0:52` | 6 min design + 16 min clean Java + 8 min dry-run & edge cases. |
| **4. Final Audit** | `0:52 – 1:00` | Check overflow (`long`), comparator safety, `ArrayDeque` vs `Stack`, off-by-one bounds. |

### 20-Point Self-Scoring Rubric (Per Problem)
| Criterion | Max Points | Full-Credit Standard |
| :--- | :---: | :--- |
| **Pattern & Correctness** | 8 | Optimal or near-optimal algorithm; handles all normal and boundary cases. |
| **Complexity Rigor** | 4 | Exact Time & Space bounds stated upfront (including auxiliary vs output space). |
| **Java Code Hygiene** | 4 | Compiles cleanly; uses `ArrayDeque`, `Integer.compare`, `left + (right - left) / 2`, `StringBuilder`. |
| **Edge Cases & Dry Run** | 4 | Manually traced at least 1 normal + 2 boundary cases before finishing. |

- **34–40 / 40:** Interview-ready for this difficulty tier.
- **26–33 / 40:** Solid core; log the slowest step or missed edge case into [05-weekly-revision-sets.md](./05-weekly-revision-sets.md).
- **< 26 / 40:** Revisit the revealed topic note and re-solve cold in 3 days.

---

## Mixed Set A: Linear & Window Thinking (`45 min` | 2 Problems)

> **Rules:** Start a 45-minute timer. Do **not** expand `<details>` until you have written both solutions or the timer expires.

### Set A — Task 1 (`15 min` | Target: $O(n)$ Time, $O(n)$ Space)
Given an integer array `nums` of length $n \le 10^5$ and an integer `k`, count the total number of contiguous subarrays whose sum equals `k` (elements may be negative or zero).

### Set A — Task 2 (`30 min` | Target: $O(n)$ Time, $O(n)$ Space)
Given a string `s` ($n \le 10^5$), find the length of the longest contiguous substring with no repeated characters.

<details>
<summary>Reveal Patterns, Key Invariants & Topic Links (Set A)</summary>

1. **Task 1 — Pattern:** `Prefix Sum + HashMap` (negative numbers break sliding window!).
   - **Invariant:** `prefixCount` maps each prefix sum `pref` seen so far to its frequency (seeded with `0 -> 1`). At index `i`, add `prefixCount.getOrDefault(pref - k, 0)` to `ans`, then increment `prefixCount[pref]`.
   - **Topic Note:** [03-subarray-sum-with-hashmap.md](../05-hashing/03-subarray-sum-with-hashmap.md) and [00-prefix-sums-1d-and-2d.md](../07-prefix-sums-and-sorting/00-prefix-sums-1d-and-2d.md).
2. **Task 2 — Pattern:** `Variable-Size Sliding Window` (`lastSeen` index jump).
   - **Invariant:** `left = Math.max(left, lastSeen[c] + 1)` jumps past the previous occurrence of `c` in $O(1)$.
   - **Topic Note:** [04-variable-size-window.md](../06-two-pointers-and-sliding-window/04-variable-size-window.md).

</details>

---

## Mixed Set B: Search & Intervals (`50 min` | 2 Problems)

### Set B — Task 1 (`20 min` | Target: $O(n \log n)$ Time)
Given a list of closed intervals `intervals` ($n \le 10^5$), merge all overlapping intervals and return the minimal sorted list of disjoint intervals.

### Set B — Task 2 (`30 min` | Target: $O(\log n)$ Time, $O(1)$ Space)
Given a strictly increasing array rotated at an unknown pivot (e.g., `[4, 5, 6, 7, 0, 1, 2]`) and a `target`, return the index of `target` or `-1` if absent.

<details>
<summary>Reveal Patterns, Key Invariants & Topic Links (Set B)</summary>

1. **Task 1 — Pattern:** `Sorting + Interval Sweep`.
   - **Invariant:** Sort by `Integer.compare(a.start, b.start)` (never subtraction!). Extend `current.end = Math.max(current.end, next.end)` when `next.start <= current.end`; otherwise emit `current`.
   - **Topic Note:** [07-intervals.md](../04-arrays-and-strings/07-intervals.md).
2. **Task 2 — Pattern:** `Modified Binary Search` (one half is always sorted).
   - **Invariant:** Compute `mid = left + (right - left) / 2`. If `nums[left] <= nums[mid]`, the left half `[left..mid]` is sorted—check if `nums[left] <= target && target < nums[mid]`; otherwise search right. Mirror for the sorted right half.
   - **Topic Note:** [01-search-on-rotated-and-special-arrays.md](../08-binary-search/01-search-on-rotated-and-special-arrays.md).

</details>

---

## Mixed Set C: Trees, Heaps & Graphs (`60 min` | 2 Problems)

### Set C — Task 1 (`25 min` | Target: $O(n \log k)$ Time, $O(k)$ Space)
Given an unsorted integer array `nums` ($n \le 10^5$) and `k` (`1 <= k <= n`), return the `k`-th largest element in `nums`.

### Set C — Task 2 (`35 min` | Target: $O(V + E)$ Time, $O(V + E)$ Space)
Given `numCourses` (`0..numCourses-1`) and directed prerequisite pairs `[course, prereq]`, return a valid ordering to finish all courses, or an empty array if a cycle makes completion impossible.

<details>
<summary>Reveal Patterns, Key Invariants & Topic Links (Set C)</summary>

1. **Task 1 — Pattern:** `Min-Heap of Size k` (or Quickselect $O(n)$ average).
   - **Invariant:** Maintain a `PriorityQueue<Integer>` (min-heap) of size at most `k`; `poll()` whenever `pq.size() > k`. At the end, `pq.peek()` is the `k`-th largest.
   - **Topic Note:** [01-top-k-patterns.md](../11-heaps-and-priority-queues/01-top-k-patterns.md) and [05-quickselect-and-kth-element.md](../07-prefix-sums-and-sorting/05-quickselect-and-kth-element.md).
2. **Task 2 — Pattern:** `Topological Sort (Kahn's BFS)`.
   - **Invariant:** Build adjacency list `prereq -> course` and `indegree[course]`. Enqueue all nodes with `indegree == 0` in `ArrayDeque`. Pop, append to `order`, decrement neighbors' `indegree`, and enqueue when `0`. Valid iff `order.size() == numCourses`.
   - **Topic Note:** [05-topological-sort.md](../14-graphs/05-topological-sort.md).

</details>

---

## Mixed Set D: DP & Design Stretch (`60 min` | 2 Problems)

### Set D — Task 1 (`30 min` | Target: $O(n \cdot \text{amount})$ Time, $O(\text{amount})$ Space)
Given coin denominations `coins` (unlimited supply) and a target `amount` ($\le 10^4$), return the fewest number of coins needed to make `amount`, or `-1` if impossible.

### Set D — Task 2 (`30 min` | Target: $O(1)$ `get` and `put`)
Design an LRU Cache with fixed positive `capacity` supporting `int get(int key)` and `void put(int key, int value)` in $O(1)$ average time per operation.

<details>
<summary>Reveal Patterns, Key Invariants & Topic Links (Set D)</summary>

1. **Task 1 — Pattern:** `Unbounded Knapsack (1D Bottom-Up DP)`.
   - **Invariant:** Initialize `dp[0] = 0`, `dp[1..amount] = amount + 1` (safe sentinel, avoiding `Integer.MAX_VALUE + 1` overflow). For each `x = 1..amount` and each `c <= x`, `dp[x] = Math.min(dp[x], dp[x - c] + 1)`.
   - **Topic Note:** [04-unbounded-knapsack-and-coin-change.md](../16-dynamic-programming/04-unbounded-knapsack-and-coin-change.md).
2. **Task 2 — Pattern:** `HashMap + Doubly Linked List` (or `LinkedHashMap` with `removeEldestEntry`).
   - **Invariant:** Dummy `head` and `tail` sentinels eliminate null checks during `remove(node)` and `insertFirst(node)`.
   - **Topic Note:** [00-lru-cache.md](../20-design-problems/00-lru-cache.md) and [04-linkedhashmap-and-lru.md](../02-java-collections/04-linkedhashmap-and-lru.md).

</details>

---

**Navigation:** [<- Previous](./02-hard-set.md) | [Module Index](./README.md) | [Next ->](./04-150-must-do-problems-by-pattern.md)
