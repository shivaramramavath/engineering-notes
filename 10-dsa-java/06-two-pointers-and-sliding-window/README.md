# Module 06: Two Pointers & Sliding Window

> Eliminate nested loops by maintaining a monotonic invariant across two indices—shrinking $O(N^2)$ pair and subarray searches down to $O(N)$ time and $O(1)$–$O(K)$ space.

| Attribute | Value |
| :--- | :--- |
| **Module** | `06-two-pointers-and-sliding-window` |
| **Level** | Beginner to Hard |
| **Prerequisites** | [Module 03: Complexity & Analysis](../03-complexity-and-analysis/README.md), [Module 05: Hashing](../05-hashing/README.md) |
| **Notes** | 8 core notes (`00`–`07`) + 40 verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems (5 each) |
| :---: | :--- | :--- | :--- |
| `00` | [Opposite-Direction Two Pointers](./00-opposite-direction-two-pointers.md) | Converging `left` / `right` bounds, sorted pair search, greedy area/water invariants | P1–P5 (Easy $\to$ Hard) |
| `01` | [Same-Direction & Partitioning](./01-same-direction-and-partitioning.md) | Read/write compaction, Dutch National Flag 3-way partition, two-pass boundary scan | P1–P5 (Easy $\to$ Hard) |
| `02` | [Fast & Slow Pointers](./02-fast-and-slow-pointers.md) | Floyd's tortoise & hare, middle node, cycle entry proof, implicit sequence cycles | P1–P5 (Easy $\to$ Hard) |
| `03` | [Fixed-Size Sliding Window](./03-fixed-size-window.md) | Constant-width $[i - k + 1, i]$ window, `long` sums, circular wrap-around | P1–P5 (Easy $\to$ Hard) |
| `04` | [Variable-Size Sliding Window](./04-variable-size-window.md) | Expand-and-shrink monotonic windows, `right - left + 1` counting, `atMost(K) - atMost(K-1)` | P1–P5 (Easy $\to$ Hard) |
| `05` | [Window with HashMap & Counts](./05-window-with-hashmap-and-counts.md) | `int[128]` / `int[26]` / `HashMap` frequency tracking, `formed == required`, multi-offset word windows | P1–P5 (Easy $\to$ Hard) |
| `06` | [Monotonic Deque & Window Extremes](./06-monotonic-deque-window-maximum.md) | `ArrayDeque<Integer>` storing indices, sliding max/min, dual deques, prefix-sum + deque | P1–P5 (Easy $\to$ Hard) |
| `07` | [Sorted Two Pointers & K-Sum Family](./07-two-pointer-on-sorted-and-three-sum-family.md) | Anchor + converging pair, duplicate skipping, triangle inequality, `long` overflow guards | P1–P5 (Easy $\to$ Hard) |

---

## Pattern Selection Guide

```
Is the input an array/string asking about pairs, triplets, or contiguous subarrays?
├── Pairs / Triplets / Partitioning
│   ├── Sorted (or can sort) & need pair/triplet sum? ──▶ Opposite-Direction (00, 07)
│   ├── In-place filter / 3-way partition?              ──▶ Same-Direction Read/Write (01)
│   └── Linked list middle or cycle detection?          ──▶ Fast & Slow Pointers (02)
└── Contiguous Subarray / Substring
    ├── Window length k is fixed?                       ──▶ Fixed-Size Window (03)
    ├── Monotonic condition (all positives / ≤ k distinct)? ─▶ Variable-Size Window (04, 05)
    └── Need window max/min or prefix-sum with negatives? ─▶ Monotonic Deque (06)
```

---

## Practice Problems Index

| Note | Problem | Difficulty | Pattern |
| :---: | :--- | :---: | :--- |
| `00` | [Sorted Pair Target Sum](./00-opposite-direction-two-pointers.md#problem-1-sorted-pair-target-sum-easy--pattern-opposite-direction-two-pointers) | `Easy` | Opposite-Direction Two Pointers |
| `00` | [Alphanumeric Mirror Check](./00-opposite-direction-two-pointers.md#problem-2-alphanumeric-mirror-check-easy--pattern-opposite-direction-two-pointers) | `Easy` | Opposite-Direction Two Pointers |
| `00` | [Maximum Water Basin](./00-opposite-direction-two-pointers.md#problem-3-maximum-water-basin-medium--pattern-opposite-direction-two-pointers--greedy) | `Medium` | Greedy Two Pointers |
| `00` | [Sorted Squares](./00-opposite-direction-two-pointers.md#problem-4-sorted-squares-medium--pattern-opposite-direction-two-pointers) | `Medium` | Reverse-Fill Two Pointers |
| `00` | [Rainwater Reservoir](./00-opposite-direction-two-pointers.md#problem-5-rainwater-reservoir-hard--pattern-opposite-direction-two-pointers--prefix-suffix-max) | `Hard` | $O(1)$-Space Two Pointers |
| `01` | [In-Place Unique Compaction](./01-same-direction-and-partitioning.md#problem-1-in-place-unique-compaction-easy--pattern-read-write-two-pointers) | `Easy` | Read-Write Two Pointers |
| `01` | [Zero-End Partition](./01-same-direction-and-partitioning.md#problem-2-zero-end-partition-easy--pattern-read-write-two-pointers) | `Easy` | Read-Write Two Pointers |
| `01` | [Three-Way Flag Partition](./01-same-direction-and-partitioning.md#problem-3-three-way-flag-partition-medium--pattern-dutch-national-flag-3-pointer) | `Medium` | Dutch National Flag |
| `01` | [At-Most-Two Duplicates Compaction](./01-same-direction-and-partitioning.md#problem-4-at-most-two-duplicates-compaction-medium--pattern-read-write-two-pointers) | `Medium` | Read-Write Two Pointers |
| `01` | [Minimum Unsorted Span](./01-same-direction-and-partitioning.md#problem-5-minimum-unsorted-span-hard--pattern-two-pass-boundary-scan) | `Hard` | Two-Pass Boundary Scan |
| `02` | [Middle Node of Singly Linked List](./02-fast-and-slow-pointers.md#problem-1-middle-node-of-singly-linked-list-easy--pattern-fast--slow-pointers) | `Easy` | Fast & Slow Pointers |
| `02` | [Cycle Presence in Linked List](./02-fast-and-slow-pointers.md#problem-2-cycle-presence-in-linked-list-easy--pattern-floyds-tortoise--hare) | `Easy` | Floyd's Tortoise & Hare |
| `02` | [Cycle Entry Node](./02-fast-and-slow-pointers.md#problem-3-cycle-entry-node-medium--pattern-floyds-cycle-detection) | `Medium` | Floyd's Cycle Detection |
| `02` | [Happy Digit-Square Sequence](./02-fast-and-slow-pointers.md#problem-4-happy-digit-square-sequence-medium--pattern-implicit-graph-cycle-detection) | `Medium` | Implicit Graph Cycle |
| `02` | [Duplicate Value in `[1, n]`](./02-fast-and-slow-pointers.md#problem-5-duplicate-value-in-1-n-hard--pattern-array-as-linked-list-floyds) | `Hard` | Array-as-Linked-List Floyd's |
| `03` | [Maximum Sum Subarray of Length K](./03-fixed-size-window.md#problem-1-maximum-sum-subarray-of-length-k-easy--pattern-fixed-size-sliding-window) | `Easy` | Fixed-Size Window |
| `03` | [Threshold-Average Subarrays](./03-fixed-size-window.md#problem-2-threshold-average-subarrays-easy--pattern-fixed-size-sliding-window) | `Easy` | Fixed-Size Window |
| `03` | [Maximum Vowels in Length-K Window](./03-fixed-size-window.md#problem-3-maximum-vowels-in-length-k-window-medium--pattern-fixed-size-sliding-window) | `Medium` | Fixed-Size Window |
| `03` | [Bounded Distinct-Window Maximum Sum](./03-fixed-size-window.md#problem-4-bounded-distinct-window-maximum-sum-medium--pattern-fixed-size-window--frequency-map) | `Medium` | Fixed Window + Frequency Map |
| `03` | [Minimum Swaps to Group Ones](./03-fixed-size-window.md#problem-5-minimum-swaps-to-group-ones-hard--pattern-circular-fixed-size-sliding-window) | `Hard` | Circular Fixed Window |
| `04` | [Shortest Subarray Reaching Target Sum](./04-variable-size-window.md#problem-1-shortest-subarray-reaching-target-sum-easy--pattern-variable-size-window-shrinkable) | `Easy` | Shrinkable Variable Window |
| `04` | [Longest Binary Ones After K Flips](./04-variable-size-window.md#problem-2-longest-binary-ones-after-k-flips-medium--pattern-variable-size-window) | `Medium` | Variable-Size Window |
| `04` | [Two-Basket Harvest](./04-variable-size-window.md#problem-3-two-basket-harvest-medium--pattern-variable-size-window-at-most-2-distinct) | `Medium` | At-Most-2 Distinct Window |
| `04` | [Subarray Product Strictly Below Limit](./04-variable-size-window.md#problem-4-subarray-product-strictly-below-limit-medium--pattern-variable-size-window-counting) | `Medium` | Window Subarray Counting |
| `04` | [Exact-K Distinct Subarrays](./04-variable-size-window.md#problem-5-exact-k-distinct-subarrays-hard--pattern-atmostk---atmostk---1) | `Hard` | `AtMost(K) - AtMost(K-1)` |
| `05` | [Longest All-Unique Substring](./05-window-with-hashmap-and-counts.md#problem-1-longest-all-unique-substring-easy--pattern-window--last-seen-index) | `Easy` | Window + Last-Seen Index |
| `05` | [Anagram Start Positions](./05-window-with-hashmap-and-counts.md#problem-2-anagram-start-positions-medium--pattern-fixed-window--26-freq-diff) | `Medium` | Fixed Window + `int[26]` Diff |
| `05` | [Longest Equalized Substring](./05-window-with-hashmap-and-counts.md#problem-3-longest-equalized-substring-medium--pattern-non-shrinking-window--maxfreq) | `Medium` | Non-Shrinking Window + `maxFreq` |
| `05` | [Minimum Covering Substring](./05-window-with-hashmap-and-counts.md#problem-4-minimum-covering-substring-hard--pattern-variable-window--matched-counter) | `Hard` | Variable Window + `formed` |
| `05` | [Substring Concatenation of Equal-Length Words](./05-window-with-hashmap-and-counts.md#problem-5-substring-concatenation-of-equal-length-words-hard--pattern-multi-offset-word-window--hashmap) | `Hard` | Multi-Offset Word Window |
| `06` | [Sliding Window Maximum](./06-monotonic-deque-window-maximum.md#problem-1-sliding-window-maximum-medium--pattern-monotonic-decreasing-deque) | `Medium` | Monotonic Decreasing Deque |
| `06` | [Sliding Window Minimum](./06-monotonic-deque-window-maximum.md#problem-2-sliding-window-minimum-easy--pattern-monotonic-increasing-deque) | `Easy` | Monotonic Increasing Deque |
| `06` | [Bounded-Difference Longest Subarray](./06-monotonic-deque-window-maximum.md#problem-3-bounded-difference-longest-subarray-medium--pattern-dual-monotonic-deques--variable-window) | `Medium` | Dual Monotonic Deques |
| `06` | [Constrained Jump Score](./06-monotonic-deque-window-maximum.md#problem-4-constrained-jump-score-medium--pattern-monotonic-deque--dp) | `Medium` | Monotonic Deque + DP |
| `06` | [Shortest Subarray with Sum At Least K (With Negatives)](./06-monotonic-deque-window-maximum.md#problem-5-shortest-subarray-with-sum-at-least-k-with-negatives-hard--pattern-prefix-sums--monotonic-increasing-deque) | `Hard` | Prefix Sums + Monotonic Deque |
| `07` | [Unique Pair Sum Count](./07-two-pointer-on-sorted-and-three-sum-family.md#problem-1-unique-pair-sum-count-easy--pattern-sort--two-pointers--dedup) | `Easy` | Sort + Two Pointers + Dedup |
| `07` | [Zero-Sum Triplets](./07-two-pointer-on-sorted-and-three-sum-family.md#problem-2-zero-sum-triplets-medium--pattern-sort--fixed-anchor--two-pointers) | `Medium` | 3Sum (Anchor + Two Pointers) |
| `07` | [Closest Triplet Sum](./07-two-pointer-on-sorted-and-three-sum-family.md#problem-3-closest-triplet-sum-medium--pattern-sort--two-pointers) | `Medium` | 3Sum Closest |
| `07` | [Valid Triangle Triplets](./07-two-pointer-on-sorted-and-three-sum-family.md#problem-4-valid-triangle-triplets-medium--pattern-sort--reverse-two-pointers) | `Medium` | Reverse Two Pointers |
| `07` | [Unique Quadruplets (4Sum)](./07-two-pointer-on-sorted-and-three-sum-family.md#problem-5-unique-quadruplets-4sum-hard--pattern-sort--nested-anchor--two-pointers-long) | `Hard` | 4Sum (`long` + Pruning) |

---

**Navigation:** [<- Previous Module](../05-hashing/README.md) | [00: Opposite-Direction Two Pointers ->](./00-opposite-direction-two-pointers.md) | [Next Module ->](../07-prefix-sums-and-sorting/README.md)
