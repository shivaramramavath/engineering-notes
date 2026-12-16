# Module 08: Binary Search

> Halve the search space at every step: master exact bounds, rotated and bitonic invariants, monotonic answer spaces, matrix searches, floating-point precision, ternary optimization, and dynamic `TreeMap` bisect queries.

| Attribute | Value |
| :--- | :--- |
| **Module** | `08-binary-search` |
| **Level** | Beginner to Advanced |
| **Prerequisites** | [Module 04: Arrays & Strings](../04-arrays-and-strings/README.md), [Module 07: Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md) |
| **Notes** | 7 core notes (`00`–`06`) + 35 verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [Classic Binary Search & Bounds](./00-classic-binary-search-and-bounds.md) | Exact match, `lowerBound`, `upperBound`, `Arrays.binarySearch` insertion point, loop invariants | P1–P5 (Easy -> Hard) |
| `01` | [Search on Rotated & Special Arrays](./01-search-on-rotated-and-special-arrays.md) | Bitonic peak, rotated unique & duplicate arrays, parity-based single element | P1–P5 (Easy -> Hard) |
| `02` | [Binary Search on the Answer](./02-binary-search-on-the-answer.md) | Monotonic predicates `ok(x)`, Minimax/Maximin patterns, `long` bound safety | P1–P5 (Easy -> Hard) |
| `03` | [Binary Search in Matrices](./03-binary-search-in-matrices.md) | 1D index mapping, $O(R + C)$ staircase search, 2D peak finding, value-range $K$-th smallest | P1–P5 (Easy -> Hard) |
| `04` | [Binary Search with Floating Point](./04-binary-search-with-floating-point.md) | Fixed-iteration loops vs `eps` traps, IEEE-754 precision, prefix-sum average check | P1–P5 (Easy -> Hard) |
| `05` | [Ternary Search](./05-ternary-search.md) | Unimodal functions, continuous thirds, discrete `hi - lo >= 3` + linear scan | P1–P5 (Easy -> Hard) |
| `06` | [Bisect-Style with `TreeMap`](./06-bisect-style-with-treemap.md) | `TreeSet`/`TreeMap` `floor`/`ceiling`/`lower`/`higher`, dynamic interval merging & `RangeModule` | P1–P5 (Easy -> Hard) |

---

## Pattern Selection Cheat Sheet

| Signal in Problem | Pattern | Note |
| :--- | :--- | :---: |
| Sorted array, first/last index, count of `target`, insertion slot | `lowerBound` / `upperBound` | [`00`](./00-classic-binary-search-and-bounds.md) |
| Sorted array rotated at an unknown pivot, or mountain/bitonic shape | Half-sorted invariant / slope check | [`01`](./01-search-on-rotated-and-special-arrays.md) |
| "Minimize the maximum..." or "Maximize the minimum..." with monotonic feasibility | Binary search on answer `ok(mid)` | [`02`](./02-binary-search-on-the-answer.md) |
| Sorted rows/columns, $K$-th smallest in matrix, 2D peak | 1D mapping / staircase / value-range search | [`03`](./03-binary-search-in-matrices.md) |
| Continuous real-valued threshold within $10^{-6}$ or $10^{-9}$ | Fixed-iteration floating-point search | [`04`](./04-binary-search-with-floating-point.md) |
| Strictly unimodal (convex U-shape or concave $\cap$-shape) objective | Continuous or discrete ternary search | [`05`](./05-ternary-search.md) |
| Dynamic stream needing `floor`/`ceiling` or overlapping interval queries | `TreeSet` / `TreeMap` navigation | [`06`](./06-bisect-style-with-treemap.md) |

---

## Practice Problems Index

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :--- |
| 00.1 | Insertion Slot & Membership Check | `Easy` | `lowerBound` | [`00`](./00-classic-binary-search-and-bounds.md#problem-1-insertion-slot--membership-check-easy--pattern-lowerbound) |
| 00.2 | Count Occurrences in Sorted Array | `Easy` | `upperBound - lowerBound` | [`00`](./00-classic-binary-search-and-bounds.md#problem-2-count-occurrences-in-sorted-array-easy--pattern-bounds-difference) |
| 00.3 | First & Last Position of Value Range | `Medium` | `lowerBound` + `upperBound` | [`00`](./00-classic-binary-search-and-bounds.md#problem-3-first--last-position-of-value-range-medium--pattern-first--last-bound) |
| 00.4 | Smallest Element Strictly Greater (Wrap-Around) | `Medium` | `upperBound` + Modulo | [`00`](./00-classic-binary-search-and-bounds.md#problem-4-smallest-element-strictly-greater-than-target-wrap-around-medium--pattern-upperbound--wrap) |
| 00.5 | $K$-th Missing Positive Integer | `Hard` | Index-Value Gap Monotonicity | [`00`](./00-classic-binary-search-and-bounds.md#problem-5-k-th-missing-positive-integer-in-sorted-array-hard--pattern-index-gap-binary-search) |
| 01.1 | Peak Index in a Bitonic Array | `Easy` | Slope Binary Search | [`01`](./01-search-on-rotated-and-special-arrays.md#problem-1-peak-index-in-a-bitonic-array-easy--pattern-slope-binary-search) |
| 01.2 | Minimum in Rotated Sorted Array | `Medium` | Right-Boundary Pivot | [`01`](./01-search-on-rotated-and-special-arrays.md#problem-2-minimum-in-rotated-sorted-array-unique-medium--pattern-rotated-pivot) |
| 01.3 | Search in Rotated Sorted Array | `Medium` | Half-Sorted Invariant | [`01`](./01-search-on-rotated-and-special-arrays.md#problem-3-search-in-rotated-sorted-array-unique-medium--pattern-half-sorted-invariant) |
| 01.4 | Single Non-Duplicate in Sorted Pairs | `Medium` | Even-Parity Pair Check | [`01`](./01-search-on-rotated-and-special-arrays.md#problem-4-single-non-duplicate-in-sorted-pairs-medium--pattern-parity-binary-search) |
| 01.5 | Search in Rotated Sorted Array with Duplicates | `Hard` | Ambiguous-Endpoint Shrink | [`01`](./01-search-on-rotated-and-special-arrays.md#problem-5-search-in-rotated-sorted-array-with-duplicates-hard--pattern-rotated-with-duplicates) |
| 02.1 | Integer Square Root (Floor) | `Easy` | Monotonic Predicate (`long` Safe) | [`02`](./02-binary-search-on-the-answer.md#problem-1-integer-square-root-floor-easy--pattern-answer-space-search) |
| 02.2 | Minimum Eating Rate for Harvest Piles | `Medium` | Feasibility + Ceiling Division | [`02`](./02-binary-search-on-the-answer.md#problem-2-minimum-eating-rate-for-harvest-piles-medium--pattern-monotonic-rate) |
| 02.3 | Minimum Ship Capacity Over $D$ Days | `Medium` | Greedy Partition Feasibility | [`02`](./02-binary-search-on-the-answer.md#problem-3-minimum-ship-capacity-over-d-days-medium--pattern-minimax-partition) |
| 02.4 | Maximize Minimum Distance Between $K$ Stations | `Medium` | Maximin Greedy Placement | [`02`](./02-binary-search-on-the-answer.md#problem-4-maximize-minimum-distance-between-k-stations-medium--pattern-maximin-placement) |
| 02.5 | Split Array into $M$ Subarrays Minimizing Max Sum | `Hard` | `long` Minimax Partition | [`02`](./02-binary-search-on-the-answer.md#problem-5-split-array-into-m-contiguous-subarrays-minimizing-max-sum-hard--pattern-minimax-partition) |
| 03.1 | Search in Fully Sorted Matrix | `Easy` | Flattened 1D Mapping | [`03`](./03-binary-search-in-matrices.md#problem-1-search-in-fully-sorted-matrix-row-major-easy--pattern-1d-matrix-mapping) |
| 03.2 | Search in Row- & Column-Sorted Matrix | `Medium` | Staircase Elimination $O(R+C)$ | [`03`](./03-binary-search-in-matrices.md#problem-2-search-in-row--and-column-sorted-matrix-medium--pattern-staircase-search) |
| 03.3 | Row with Maximum Ones | `Medium` | Staircase / Row `lowerBound` | [`03`](./03-binary-search-in-matrices.md#problem-3-row-with-maximum-ones-in-binary-matrix-medium--pattern-staircase-sweep) |
| 03.4 | Peak Element in a 2D Grid | `Medium` | Column-Max Binary Search | [`03`](./03-binary-search-in-matrices.md#problem-4-peak-element-in-a-2d-grid-medium--pattern-2d-column-peak) |
| 03.5 | $K$-th Smallest Element in Sorted Matrix | `Hard` | Value-Range + Staircase Count | [`03`](./03-binary-search-in-matrices.md#problem-5-k-th-smallest-element-in-a-sorted-matrix-hard--pattern-value-range-matrix-search) |
| 04.1 | Real Cube Root to Precision | `Easy` | Fixed-Iteration Float Search | [`04`](./04-binary-search-with-floating-point.md#problem-1-real-cube-root-to-precision-easy--pattern-continuous-binary-search) |
| 04.2 | Maximum Ribbon Length for $K$ Equal Pieces | `Medium` | Continuous Feasibility | [`04`](./04-binary-search-with-floating-point.md#problem-2-maximum-ribbon-length-for-k-equal-pieces-medium--pattern-continuous-maximization) |
| 04.3 | Minimum Time for All Walkers to Meet | `Medium` | Interval Intersection Check | [`04`](./04-binary-search-with-floating-point.md#problem-3-minimum-time-for-all-walkers-to-meet-medium--pattern-interval-intersection) |
| 04.4 | Maximum Average Subarray of Length $\ge K$ | `Medium` | Transformed Prefix-Sum Check | [`04`](./04-binary-search-with-floating-point.md#problem-4-maximum-average-subarray-of-length--k-medium--pattern-prefix-sum-feasibility) |
| 04.5 | Minimize Max Gas Station Distance | `Hard` | Continuous Gap Partition | [`04`](./04-binary-search-with-floating-point.md#problem-5-minimize-max-gas-station-distance-with-k-additions-hard--pattern-continuous-minimax) |
| 05.1 | Minimum of a Convex Quadratic on $[L, R]$ | `Easy` | Continuous Ternary Search | [`05`](./05-ternary-search.md#problem-1-minimum-of-a-convex-quadratic-on-l-r-easy--pattern-continuous-ternary-search) |
| 05.2 | Minimum Weighted Euclidean Distance | `Medium` | Convex Sum Ternary Search | [`05`](./05-ternary-search.md#problem-2-minimum-weighted-euclidean-distance-to-a-line-point-medium--pattern-convex-ternary-search) |
| 05.3 | Optimal Integer Target with Asymmetric Costs | `Medium` | Discrete Ternary Search | [`05`](./05-ternary-search.md#problem-3-optimal-integer-target-to-equalize-array-with-asymmetric-costs-medium--pattern-discrete-ternary-search) |
| 05.4 | Peak of a Discrete Unimodal Array | `Medium` | Discrete Ternary + Scan | [`05`](./05-ternary-search.md#problem-4-peak-of-a-discrete-unimodal-array-via-ternary-search-medium--pattern-discrete-ternary-search) |
| 05.5 | Closest Point on Parabola $y = x^2$ | `Hard` | Domain-Split Ternary Search | [`05`](./05-ternary-search.md#problem-5-closest-point-on-a-parabola-y--x2-hard--pattern-unimodal-domain-reduction) |
| 06.1 | Nearest Floor & Ceiling Query Stream | `Easy` | `TreeSet` Navigation | [`06`](./06-bisect-style-with-treemap.md#problem-1-nearest-floor--ceiling-query-stream-easy--pattern-treeset-navigation) |
| 06.2 | Non-Overlapping Calendar Booking | `Medium` | `TreeMap` `floorEntry`/`ceilingEntry` | [`06`](./06-bisect-style-with-treemap.md#problem-2-non-overlapping-calendar-booking-medium--pattern-treemap-overlap-check) |
| 06.3 | Time-Based Key-Value Store | `Medium` | `HashMap` + `TreeMap.floorEntry` | [`06`](./06-bisect-style-with-treemap.md#problem-3-time-based-key-value-store-medium--pattern-treemap-floor-lookup) |
| 06.4 | Disjoint Interval Merger | `Medium` | `TreeMap` Adjacent Merging | [`06`](./06-bisect-style-with-treemap.md#problem-4-disjoint-interval-merger-summary-ranges-medium--pattern-treemap-interval-merge) |
| 06.5 | Range Module (Add, Query, Remove) | `Hard` | `TreeMap` Interval Split/Merge | [`06`](./06-bisect-style-with-treemap.md#problem-5-range-module-add-query-remove-hard--pattern-treemap-range-module) |

---

**Navigation:** [<- Previous Module](../07-prefix-sums-and-sorting/README.md) | [00: Classic Binary Search & Bounds ->](./00-classic-binary-search-and-bounds.md) | [Next Module ->](../09-linked-lists/README.md)
