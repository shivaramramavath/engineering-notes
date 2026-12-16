# Module 17: Greedy & Divide and Conquer

> Prove local choices via exchange arguments and stays-ahead invariants, master interval scheduling, jump frontiers, priority-queue greedy, string/array greedy, and $O(N \log N)$ Divide & Conquer patterns.

| Attribute | Value |
| :--- | :--- |
| **Module** | `17-greedy-and-divide-and-conquer` |
| **Level** | Beginner to Hard |
| **Prerequisites** | [Complexity & Analysis](../03-complexity-and-analysis/README.md), [Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md), [Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md) |
| **Notes** | 7 core notes (`00`–`06`) + 35 verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [Greedy Proofs & Exchange Argument](./00-greedy-proofs-and-exchange-argument.md) | Exchange argument, stays-ahead proof, Smith's ratio sort, 2-city delta sort, DSU job slots | P1–P5 (Easy -> Hard) |
| `01` | [Interval Scheduling & Activity Selection](./01-interval-scheduling-and-activity-selection.md) | Earliest-end selection, arrow stabbing, two-array room sweep, greedy `[0, T]` covering | P1–P5 (Easy -> Hard) |
| `02` | [Jump Game & Gas Station Style](./02-jump-game-and-gas-station-style.md) | Reachability frontier, implicit BFS jumps, circular prefix reset, two-pass candy, max-heap refuel | P1–P5 (Easy -> Hard) |
| `03` | [Huffman & Priority-Queue Greedy](./03-huffman-and-priority-greedy.md) | Optimal rope/Huffman merge, cooldown queue scheduler, regret-greedy deadlines, two-stage capital unlock | P1–P5 (Easy -> Hard) |
| `04` | [Greedy on Strings & Arrays](./04-greedy-on-strings-and-arrays.md) | Last-occurrence partition, monotonic `StringBuilder` stack, concatenation exchange sort, even/odd interleaving | P1–P5 (Easy -> Hard) |
| `05` | [Divide & Conquer Patterns](./05-divide-and-conquer-patterns.md) | Cross-boundary max subarray, binary exponentiation, merge-sort inversions, frequency split, reverse pairs | P1–P5 (Easy -> Hard) |
| `06` | [Closest Pair & Classic Divide and Conquer](./06-closest-pair-and-classic-d-and-c.md) | D&C majority, $K$-way pairwise merge, expression parenthesization, 2D closest pair strip, skyline merge | P1–P5 (Easy -> Hard) |

---

## Pattern Selection Cheat Sheet

| Signal in Problem | Pattern | Note |
| :--- | :--- | :---: |
| Optimal ordering by ratio, difference, or deadline slots | Exchange-argument sort (+ DSU slots) | [`00`](./00-greedy-proofs-and-exchange-argument.md) |
| `Interval(start, end)` selection, piercing, rooms, or range cover | Sort by `end` (select) or `start` (cover) | [`01`](./01-interval-scheduling-and-activity-selection.md) |
| Array jump reachability, circular tour, or retroactive refueling | Frontier / prefix reset / max-heap refuel | [`02`](./02-jump-game-and-gas-station-style.md) |
| Repeatedly merge smallest, cool down tasks, or regret longest item | Min-heap / max-heap + `ArrayDeque` | [`03`](./03-huffman-and-priority-greedy.md) |
| Lexicographical string/digit removal, partitioning, or no-adjacent | `StringBuilder` monotonic stack / `last[]` | [`04`](./04-greedy-on-strings-and-arrays.md) |
| Pair counting `(i < j)`, modular power, or invalid-char split | Merge-sort D&C / binary exponentiation | [`05`](./05-divide-and-conquer-patterns.md) |
| 2D closest points, $K$-way merge, or rectangle skyline contour | Pre-sorted `py` strip / pairwise D&C merge | [`06`](./06-closest-pair-and-classic-d-and-c.md) |

---

## Practice Problems Index (`00`–`06`)

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :--- |
| 00.1 | Assign Cookies to Children | `Easy` | Greedy Choice / Sorting | [`00`](./00-greedy-proofs-and-exchange-argument.md#problem-1-assign-cookies-to-children-easy--pattern-greedy-choice--sorting) |
| 00.2 | Lemonade Stand Exact Change | `Easy` | Greedy Change / Value Dominance | [`00`](./00-greedy-proofs-and-exchange-argument.md#problem-2-lemonade-stand-exact-change-easy--pattern-greedy-change--value-dominance) |
| 00.3 | Minimum Weighted Completion Time | `Medium` | Exchange Argument (Ratio / Product) | [`00`](./00-greedy-proofs-and-exchange-argument.md#problem-3-minimum-weighted-completion-time-medium--pattern-exchange-argument-ratio--product) |
| 00.4 | Two-City Dispatch Cost Minimization | `Medium` | Exchange Argument (2-Choice Difference) | [`00`](./00-greedy-proofs-and-exchange-argument.md#problem-4-two-city-dispatch-cost-minimization-medium--pattern-exchange-argument-2-choice-difference) |
| 00.5 | Maximum Profit Job Sequencing with Deadlines | `Hard` | Exchange Argument (Deadline + Penalty) | [`00`](./00-greedy-proofs-and-exchange-argument.md#problem-5-maximum-profit-job-sequencing-with-deadlines-hard--pattern-exchange-argument-deadline--penalty) |
| 01.1 | Maximum Non-Overlapping Intervals | `Easy` | Earliest End Time | [`01`](./01-interval-scheduling-and-activity-selection.md#problem-1-maximum-non-overlapping-intervals-easy--pattern-earliest-end-time) |
| 01.2 | Minimum Intervals to Remove for Non-Overlap | `Medium` | Earliest End Time (Removal Count) | [`01`](./01-interval-scheduling-and-activity-selection.md#problem-2-minimum-intervals-to-remove-for-non-overlap-medium--pattern-earliest-end-time-removal-count) |
| 01.3 | Minimum Arrows to Burst Balloons | `Medium` | Point Stabbing / Earliest End | [`01`](./01-interval-scheduling-and-activity-selection.md#problem-3-minimum-arrows-to-burst-balloons-medium--pattern-point-stabbing--earliest-end) |
| 01.4 | Minimum Meeting Rooms Required | `Medium` | Sweep Line / Two-Pointer Sort | [`01`](./01-interval-scheduling-and-activity-selection.md#problem-4-minimum-meeting-rooms-required-medium--pattern-sweep-line--two-pointer-sort) |
| 01.5 | Minimum Intervals to Cover Target Range `[0, T]` | `Hard` | Greedy Interval Covering | [`01`](./01-interval-scheduling-and-activity-selection.md#problem-5-minimum-intervals-to-cover-target-range-0-t-hard--pattern-greedy-interval-covering) |
| 02.1 | Can Reach the End Array | `Easy` | Reachability Frontier | [`02`](./02-jump-game-and-gas-station-style.md#problem-1-can-reach-the-end-array-easy--pattern-reachability-frontier) |
| 02.2 | Minimum Jumps to Reach End | `Medium` | Implicit BFS-Level Greedy | [`02`](./02-jump-game-and-gas-station-style.md#problem-2-minimum-jumps-to-reach-end-medium--pattern-implicit-bfs-level-greedy) |
| 02.3 | Circular Fuel Tour | `Medium` | Circular Prefix Reset | [`02`](./02-jump-game-and-gas-station-style.md#problem-3-circular-fuel-tour-medium--pattern-circular-prefix-reset) |
| 02.4 | Minimum Candies with Rating Constraint | `Medium` | Two-Pass Neighbour Greedy | [`02`](./02-jump-game-and-gas-station-style.md#problem-4-minimum-candies-with-rating-constraint-medium--pattern-two-pass-neighbour-greedy) |
| 02.5 | Minimum Refueling Stops | `Hard` | Greedy Refueling with Max-Heap | [`02`](./02-jump-game-and-gas-station-style.md#problem-5-minimum-refueling-stops-hard--pattern-greedy-refueling-with-max-heap) |
| 03.1 | Minimum Cost to Connect Ropes | `Easy` | Optimal Merge / Min-Heap | [`03`](./03-huffman-and-priority-greedy.md#problem-1-minimum-cost-to-connect-ropes-easy--pattern-optimal-merge--min-heap) |
| 03.2 | Huffman Total Encoded Bits | `Medium` | Huffman Tree / Weighted Path | [`03`](./03-huffman-and-priority-greedy.md#problem-2-huffman-total-encoded-bits-medium--pattern-huffman-tree--weighted-path) |
| 03.3 | Task Scheduler with Cooldown | `Medium` | Max-Heap + Cooldown Queue | [`03`](./03-huffman-and-priority-greedy.md#problem-3-task-scheduler-with-cooldown-medium--pattern-max-heap--cooldown-queue) |
| 03.4 | Maximum Courses Taken Before Deadlines | `Medium` | Sort + Max-Heap Regret | [`03`](./03-huffman-and-priority-greedy.md#problem-4-maximum-courses-taken-before-deadlines-medium--pattern-sort--max-heap-regret) |
| 03.5 | Maximize Capital with K Projects | `Hard` | Sort + Max-Heap Unlock | [`03`](./03-huffman-and-priority-greedy.md#problem-5-maximize-capital-with-k-projects-hard--pattern-sort--max-heap-unlock) |
| 04.1 | Partition String into Disjoint Character Segments | `Easy` | Greedy Last-Occurrence Partition | [`04`](./04-greedy-on-strings-and-arrays.md#problem-1-partition-string-into-disjoint-character-segments-easy--pattern-greedy-last-occurrence-partition) |
| 04.2 | Smallest Number After Removing K Digits | `Medium` | Monotonic Stack + Digit Removal | [`04`](./04-greedy-on-strings-and-arrays.md#problem-2-smallest-number-after-removing-k-digits-medium--pattern-monotonic-stack--digit-removal) |
| 04.3 | Smallest Subsequence of Distinct Characters | `Medium` | Monotonic Stack + Last Index + Seen | [`04`](./04-greedy-on-strings-and-arrays.md#problem-3-smallest-subsequence-of-distinct-characters-medium--pattern-monotonic-stack--last-index--seen) |
| 04.4 | Largest Number Formed by Concatenation | `Medium` | Custom String Exchange Sort | [`04`](./04-greedy-on-strings-and-arrays.md#problem-4-largest-number-formed-by-concatenation-medium--pattern-custom-string-exchange-sort) |
| 04.5 | Reorganize String with No Adjacent Duplicates | `Hard` | Frequency Counting + Interleaving | [`04`](./04-greedy-on-strings-and-arrays.md#problem-5-reorganize-string-with-no-adjacent-duplicates-hard--pattern-frequency-counting--interleaving) |
| 05.1 | Maximum Subarray Sum (Divide & Conquer) | `Easy` | D&C Cross-Boundary Combine | [`05`](./05-divide-and-conquer-patterns.md#problem-1-maximum-subarray-sum-divide--conquer-easy--pattern-dc-cross-boundary-combine) |
| 05.2 | Modular Power `(x^n) mod m` | `Medium` | D&C Binary Exponentiation | [`05`](./05-divide-and-conquer-patterns.md#problem-2-modular-power-xn-mod-m-medium--pattern-dc-binary-exponentiation) |
| 05.3 | Count Inversions in Array | `Medium` | Merge-Sort D&C Counting | [`05`](./05-divide-and-conquer-patterns.md#problem-3-count-inversions-in-array-medium--pattern-merge-sort-dc-counting) |
| 05.4 | Longest Substring with At Least K Repeating Characters | `Medium` | D&C Partition / Frequency Split | [`05`](./05-divide-and-conquer-patterns.md#problem-4-longest-substring-with-at-least-k-repeating-characters-medium--pattern-dc-partition--frequency-split) |
| 05.5 | Count Reverse Pairs (`nums[i] > 2 * nums[j]`) | `Hard` | Merge-Sort D&C Two-Pointer Count | [`05`](./05-divide-and-conquer-patterns.md#problem-5-count-reverse-pairs-nums_i--2--nums_j-hard--pattern-merge-sort-dc-two-pointer-count) |
| 06.1 | Majority Element via Divide & Conquer | `Easy` | D&C Binary Split | [`06`](./06-closest-pair-and-classic-d-and-c.md#problem-1-majority-element-via-divide--conquer-easy--pattern-dc-binary-split) |
| 06.2 | Merge K Sorted Arrays | `Medium` | D&C K-Way Merge | [`06`](./06-closest-pair-and-classic-d-and-c.md#problem-2-merge-k-sorted-arrays-medium--pattern-dc-k-way-merge) |
| 06.3 | All Possible Results from Parenthesizing Expression | `Medium` | D&C on Expression Operators | [`06`](./06-closest-pair-and-classic-d-and-c.md#problem-3-all-possible-results-from-parenthesizing-expression-medium--pattern-dc-on-expression-operators) |
| 06.4 | Closest Pair of Points (Squared Euclidean Distance) | `Hard` | 2D Geometry D&C + Strip Scan | [`06`](./06-closest-pair-and-classic-d-and-c.md#problem-4-closest-pair-of-points-squared-euclidean-distance-hard--pattern-2d-geometry-dc--strip-scan) |
| 06.5 | The Skyline Contour Problem | `Hard` | D&C Skyline / Interval Envelope | [`06`](./06-closest-pair-and-classic-d-and-c.md#problem-5-the-skyline-contour-problem-hard--pattern-dc-skyline--interval-envelope) |

---

**Navigation:** [<- Previous Module](../16-dynamic-programming/README.md) | [00: Greedy Proofs & Exchange Argument ->](./00-greedy-proofs-and-exchange-argument.md) | [Next Module ->](../18-bit-manipulation-and-math/README.md)
