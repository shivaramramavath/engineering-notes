# Module 19: Advanced Data Structures

> Master specialized range-query, offline, and ordered-set data structures in Java: Segment Trees with lazy propagation, Fenwick Trees (BIT), Sparse Tables & $O(1)$ RMQ, Square Root Decomposition & Mo's Algorithm, `TreeMap`/`TreeSet` interval & multiset tricks, Skip Lists & Bloom Filters, Monotonic Deques, Persistent Structures, K-D Trees, and LFU Cache designs.

| Attribute | Value |
| :--- | :--- |
| **Module** | `19-advanced-data-structures` |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [Module 07: Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md), [Module 12: Trees](../12-trees/README.md) |
| **Notes** | 10 core notes (`00`–`09`) + 50 planned practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Part 1 (`00`–`04`) Complete; Part 2 (`05`–`09`) Indexed |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [Segment Tree (Point & Range, Lazy Propagation)](./00-segment-tree.md) | `4 * N` array layout, point updates, lazy add/assign tags, custom node merging | P1–P5 (Easy -> Hard) |
| `01` | [Fenwick Tree (Binary Indexed Tree)](./01-fenwick-tree-bit.md) | `i & -i` LSB jumps, $O(N)$ build, inversion count, dual BIT range-add/sum, binary lifting | P1–P5 (Easy -> Hard) |
| `02` | [Sparse Table and RMQ](./02-sparse-table-and-rmq.md) | Idempotent $O(1)$ RMQ/GCD, binary search + RMQ, non-idempotent $O(\log N)$ decomposition, $O(1)$ LCA | P1–P5 (Easy -> Hard) |
| `03` | [Square Root Decomposition and Mo's Algorithm](./03-sqrt-decomposition-and-mo.md) | $\sqrt{N}$ block decomposition, lazy block offsets, Mo's odd-even block sorting, mode frequency | P1–P5 (Easy -> Hard) |
| `04` | [Ordered Set Tricks with `TreeMap`](./04-ordered-set-tricks-with-treemap.md) | `floor`/`ceiling`, frequency multisets, disjoint interval merging, meeting calendar, dual-`TreeMap` median | P1–P5 (Easy -> Hard) |
| `05` | [Skip List and Bloom Filter Concepts](./05-skip-list-and-bloom-filter-concepts.md) | Probabilistic layered lists, `ConcurrentSkipListMap`, bit-array hashing, false-positive math | P1–P5 (Planned) |
| `06` | [Monotonic Queue and Deque Optimisations](./06-monotonic-queue-and-deque-optimisations.md) | Sliding-window extrema, `ArrayDeque` index maintenance, bounded-subarray & DP speedups | P1–P5 (Planned) |
| `07` | [Persistent and Immutable Structures Overview](./07-persistent-and-immutable-structures-overview.md) | Path-copying nodes, persistent segment trees, $k$-th smallest in range, versioned arrays | P1–P5 (Planned) |
| `08` | [K-D Tree and Spatial Structures Overview](./08-k-d-tree-and-spatial-structures-overview.md) | Alternating axis splits, bounding-box pruning, nearest-neighbor & 2D range search | P1–P5 (Planned) |
| `09` | [LFU Cache and Complex Designs](./09-lfu-cache-and-complex-designs.md) | $O(1)$ LFU frequency buckets, doubly-linked lists, ordered-map + hash designs | P1–P5 (Planned) |

---

## Pattern Selection Cheat Sheet

| Signal in Problem | Pattern | Note |
| :--- | :--- | :---: |
| Dynamic range queries + point or range updates (sum, min, max, subarray) | Segment Tree / Lazy Propagation | [`00`](./00-segment-tree.md) |
| Prefix/range sums with point updates, inversions, or $k$-th order statistic | Fenwick Tree (BIT) | [`01`](./01-fenwick-tree-bit.md) |
| Immutable array with $10^5+$ RMQ, GCD, or static tree LCA queries | Sparse Table | [`02`](./02-sparse-table-and-rmq.md) |
| Offline subarray queries (`distinct`, `mode`, frequency powers) without updates | Mo's Algorithm / Sqrt Blocks | [`03`](./03-sqrt-decomposition-and-mo.md) |
| Dynamic nearest neighbor, disjoint interval merging, or calendar overlap | `TreeSet` / `TreeMap` Tricks | [`04`](./04-ordered-set-tricks-with-treemap.md) |
| Concurrent ordered map or space-efficient probabilistic membership | Skip List / Bloom Filter | [`05`](./05-skip-list-and-bloom-filter-concepts.md) |
| Fixed/variable sliding-window min/max or $O(N)$ DP transition over window | Monotonic Deque | [`06`](./06-monotonic-queue-and-deque-optimisations.md) |
| Querying historical versions of an array or static range $k$-th smallest | Persistent Segment Tree | [`07`](./07-persistent-and-immutable-structures-overview.md) |
| 2D/kD point queries, nearest neighbor, or spatial range counting | K-D Tree | [`08`](./08-k-d-tree-and-spatial-structures-overview.md) |
| Eviction by least frequency + recency in $O(1)$ | LFU Cache | [`09`](./09-lfu-cache-and-complex-designs.md) |

---

## Practice Problems Index (Part 1: `00`–`04`)

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :--- |
| 00.1 | Dynamic Subarray Sum Queries | `Easy` | Point Update + Range Sum | [`00`](./00-segment-tree.md#problem-1-dynamic-subarray-sum-queries-easy--pattern-point-update--range-sum) |
| 00.2 | Range Minimum Tracker with Updates | `Easy` | Point Update + Range Min | [`00`](./00-segment-tree.md#problem-2-range-minimum-tracker-with-updates-easy--pattern-point-update--range-min) |
| 00.3 | Bulk Range Increment and Sum | `Medium` | Lazy Propagation (Range Add) | [`00`](./00-segment-tree.md#problem-3-bulk-range-increment-and-sum-medium--pattern-lazy-propagation-range-add) |
| 00.4 | Range Overwrite and Peak Query | `Medium` | Lazy Propagation (Range Assign) | [`00`](./00-segment-tree.md#problem-4-range-overwrite-and-peak-query-medium--pattern-lazy-propagation-range-assign) |
| 00.5 | Maximum Contiguous Subarray Sum Under Updates | `Hard` | Custom Node Merge Segment Tree | [`00`](./00-segment-tree.md#problem-5-maximum-contiguous-subarray-sum-under-updates-hard--pattern-custom-node-merge-segment-tree) |
| 01.1 | Running Ledger with Point Adjustments | `Easy` | Point Add + Range Sum BIT | [`01`](./01-fenwick-tree-bit.md#problem-1-running-ledger-with-point-adjustments-easy--pattern-point-add--range-sum-bit) |
| 01.2 | Count Out-of-Order Pairs | `Easy` | BIT + Coordinate Compression | [`01`](./01-fenwick-tree-bit.md#problem-2-count-out-of-order-pairs-easy--pattern-bit--coordinate-compression) |
| 01.3 | Range Bonus Distribution | `Medium` | Difference Array + BIT | [`01`](./01-fenwick-tree-bit.md#problem-3-range-bonus-distribution-medium--pattern-difference-array--bit) |
| 01.4 | Dual-BIT Range Increment and Sum | `Medium` | Dual Fenwick Tree | [`01`](./01-fenwick-tree-bit.md#problem-4-dual-bit-range-increment-and-sum-medium--pattern-dual-fenwick-tree) |
| 01.5 | Dynamic K-th Smallest Element in a Multiset | `Hard` | BIT Binary Lifting | [`01`](./01-fenwick-tree-bit.md#problem-5-dynamic-k-th-smallest-element-in-a-multiset-hard--pattern-bit-binary-lifting) |
| 02.1 | Static Range Minimum Queries | `Easy` | Static Idempotent RMQ | [`02`](./02-sparse-table-and-rmq.md#problem-1-static-range-minimum-queries-easy--pattern-static-idempotent-rmq) |
| 02.2 | Static Range Greatest Common Divisor | `Easy` | Static Idempotent Range GCD | [`02`](./02-sparse-table-and-rmq.md#problem-2-static-range-greatest-common-divisor-easy--pattern-static-idempotent-range-gcd) |
| 02.3 | Furthest Reachable Index with Minimum $\ge X$ | `Medium` | Sparse Table + Binary Search | [`02`](./02-sparse-table-and-rmq.md#problem-3-furthest-reachable-index-with-minimum-ge-x-medium--pattern-sparse-table--binary-search) |
| 02.4 | Static Range Product Modulo $10^9 + 7$ | `Medium` | Non-Idempotent Sparse Table | [`02`](./02-sparse-table-and-rmq.md#problem-4-static-range-product-modulo-109--7-medium--pattern-non-idempotent-sparse-table) |
| 02.5 | Offline Lowest Common Ancestor in $O(1)$ per Query | `Hard` | Euler Tour + Sparse Table LCA | [`02`](./02-sparse-table-and-rmq.md#problem-5-offline-lowest-common-ancestor-in-o1-per-query-hard--pattern-euler-tour--sparse-table-lca) |
| 03.1 | Block-Based Range Sum with Point Updates | `Easy` | Sqrt Block Decomposition | [`03`](./03-sqrt-decomposition-and-mo.md#problem-1-block-based-range-sum-with-point-updates-easy--pattern-sqrt-block-decomposition) |
| 03.2 | Block-Based Range Add and Minimum | `Easy` | Lazy Sqrt Block Decomposition | [`03`](./03-sqrt-decomposition-and-mo.md#problem-2-block-based-range-add-and-minimum-easy--pattern-lazy-sqrt-block-decomposition) |
| 03.3 | Offline Distinct Elements in Subarrays | `Medium` | Mo's Algorithm (Distinct Count) | [`03`](./03-sqrt-decomposition-and-mo.md#problem-3-offline-distinct-elements-in-subarrays-medium--pattern-mos-algorithm-distinct-count) |
| 03.4 | Subarray Value-Frequency Squared Sum | `Medium` | Mo's Algorithm (Frequency Power) | [`03`](./03-sqrt-decomposition-and-mo.md#problem-4-subarray-value-frequency-squared-sum-medium--pattern-mos-algorithm-frequency-power) |
| 03.5 | Most Frequent Element Count in Offline Ranges | `Hard` | Mo's Algorithm (Mode Frequency) | [`03`](./03-sqrt-decomposition-and-mo.md#problem-5-most-frequent-element-count-in-offline-ranges-hard--pattern-mos-algorithm-mode-frequency) |
| 04.1 | Nearest Available Value | `Easy` | `TreeSet` `floor`/`ceiling` | [`04`](./04-ordered-set-tricks-with-treemap.md#problem-1-nearest-available-value-easy--pattern-treeset-floorceiling) |
| 04.2 | Dynamic Multiset Extremes | `Easy` | `TreeMap` Frequency Multiset | [`04`](./04-ordered-set-tricks-with-treemap.md#problem-2-dynamic-multiset-extremes-easy--pattern-treemap-frequency-multiset) |
| 04.3 | Online Disjoint Interval Tracker | `Medium` | `TreeMap` Interval Merging | [`04`](./04-ordered-set-tricks-with-treemap.md#problem-3-online-disjoint-interval-tracker-medium--pattern-treemap-interval-merging) |
| 04.4 | Double-Booking-Free Meeting Scheduler | `Medium` | `TreeMap` Overlap Check | [`04`](./04-ordered-set-tricks-with-treemap.md#problem-4-double-booking-free-meeting-scheduler-medium--pattern-treemap-overlap-check) |
| 04.5 | Sliding Window Median with `TreeMap` Multisets | `Hard` | Dual `TreeMap` Multisets | [`04`](./04-ordered-set-tricks-with-treemap.md#problem-5-sliding-window-median-with-treemap-multisets-hard--pattern-dual-treemap-multisets) |

---

**Navigation:** [<- Previous Module](../18-bit-manipulation-and-math/README.md) | [Course Index](../README.md) | [Start Note 00 ->](./00-segment-tree.md)
