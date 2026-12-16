# Module 11: Heaps & Priority Queues

> Access the extreme element in $O(1)$ and update it in $O(\log N)$: master array-backed binary heaps, Floyd's $O(N)$ `heapify`, Top-$K$ filtering, $K$-way merging, dual-heap running medians, greedy event scheduling, lazy deletion, and indexed priority queues.

| Attribute | Value |
| :--- | :--- |
| **Module** | `11-heaps-and-priority-queues` |
| **Level** | Beginner to Advanced |
| **Prerequisites** | [Module 02: Java Collections](../02-java-collections/README.md), [Module 07: Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md), [Module 10: Stacks & Queues](../10-stacks-and-queues/README.md) |
| **Notes** | 7 core notes (`00`–`06`) + 35 verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [Heap Fundamentals & Heapify](./00-heap-fundamentals-and-heapify.md) | Array index math, `siftUp`/`siftDown`, Floyd's $O(N)$ `heapify`, `PriorityQueue` internals & pitfalls | P1–P5 (Easy -> Hard) |
| `01` | [Top-K Patterns](./01-top-k-patterns.md) | Fixed-size $K$ min/max heaps ($O(N \log K)$), custom `Integer.compare` tie-breakers, frequency/distance filtering | P1–P5 (Easy -> Hard) |
| `02` | [K-Way Merge](./02-k-way-merge.md) | Merging $K$ sorted arrays/lists with $O(K)$ heap space, `ListNode` merge, frontier expansion | P1–P5 (Easy -> Hard) |
| `03` | [Two Heaps & Running Median](./03-two-heaps-and-running-median.md) | `maxHeap` + `minHeap` size & order invariants, streaming medians, dynamic percentiles, two-criteria greedy | P1–P5 (Easy -> Hard) |
| `04` | [Scheduling & Greedy with Heaps](./04-scheduling-and-greedy-with-heaps.md) | Interval end-time heaps, cooldown queues, event-driven CPU & multi-room simulation | P1–P5 (Easy -> Hard) |
| `05` | [Heap with Lazy Deletion](./05-heap-with-lazy-deletion.md) | `HashMap` tombstone pruning for amortized $O(\log N)$ delete, sliding window extrema/medians, skyline sweep | P1–P5 (Easy -> Hard) |
| `06` | [Indexed Heaps & Decrease-Key Workarounds](./06-indexed-heaps-and-decrease-key-workarounds.md) | Stale-entry `PriorityQueue` pattern vs `IndexMinPQ` ($O(V)$ space), Dijkstra, Prim's MST, state-space shortest paths | P1–P5 (Easy -> Hard) |

---

## Pattern Selection Cheat Sheet

| Signal in Problem | Pattern | Note |
| :--- | :--- | :---: |
| Repeatedly extract min/max, build heap from static array, Huffman/rope merging | Array heap / `PriorityQueue` + Floyd's $O(N)$ `heapify` | [`00`](./00-heap-fundamentals-and-heapify.md) |
| "Find the $K$ largest / smallest / most frequent / closest" ($K \ll N$) | Size-$K$ opposite-polarity heap ($O(N \log K)$) | [`01`](./01-top-k-patterns.md) |
| Merge $K$ sorted sequences, $K$-th smallest across sorted rows, smallest covering range | $K$-way merge min-heap of `(value, listId, idx)` | [`02`](./02-k-way-merge.md) |
| Running median, dynamic $P$-th percentile, or split-and-pick greedy | Dual heaps (`maxHeap` lower half, `minHeap` upper half) | [`03`](./03-two-heaps-and-running-median.md) |
| Meeting rooms, CPU task scheduling, cooldowns, resource allocation over time | Sort by start + min-heap of end/ready times | [`04`](./04-scheduling-and-greedy-with-heaps.md) |
| Arbitrary element deletion from a heap, sliding window median, skyline heights | Lazy deletion (`HashMap` delayed counts + `prune()`) | [`05`](./05-heap-with-lazy-deletion.md) |
| Graph `decreaseKey` (Dijkstra, Prim), dynamic priority updates | Stale-entry `PriorityQueue` or `IndexMinPQ` (`pq`/`qp`/`keys`) | [`06`](./06-indexed-heaps-and-decrease-key-workarounds.md) |

---

## Practice Problems Index

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :--- |
| 00.1 | Validate Min-Heap Array | `Easy` | Parent-Child Invariant | [`00`](./00-heap-fundamentals-and-heapify.md#problem-1-validate-min-heap-array-easy--pattern-heap-invariant-check) |
| 00.2 | Bottom-Up Min-Heapify & Extract-All | `Easy` | Floyd's $O(N)$ Heapify | [`00`](./00-heap-fundamentals-and-heapify.md#problem-2-bottom-up-min-heapify--extract-all-easy--pattern-floyds-heapify) |
| 00.3 | Minimum Cost to Connect All Ropes | `Medium` | Greedy Min-Heap Merge | [`00`](./00-heap-fundamentals-and-heapify.md#problem-3-minimum-cost-to-connect-all-ropes-medium--pattern-greedy-min-heap) |
| 00.4 | Last Remaining Stone After Collisions | `Medium` | Max-Heap Simulation | [`00`](./00-heap-fundamentals-and-heapify.md#problem-4-last-remaining-stone-after-collisions-medium--pattern-max-heap-simulation) |
| 00.5 | Seat Reservation Manager | `Hard` | Min-Heap + Monotonic Pointer | [`00`](./00-heap-fundamentals-and-heapify.md#problem-5-seat-reservation-manager-hard--pattern-min-heap--monotonic-frontier) |
| 01.1 | $K$-th Largest Element in an Unsorted Array | `Easy` | Size-$K$ Min-Heap | [`01`](./01-top-k-patterns.md#problem-1-k-th-largest-element-in-an-unsorted-array-easy--pattern-size-k-min-heap) |
| 01.2 | $K$-th Largest Element in a Running Stream | `Easy` | Streaming Size-$K$ Min-Heap | [`01`](./01-top-k-patterns.md#problem-2-k-th-largest-element-in-a-running-stream-easy--pattern-streaming-top-k) |
| 01.3 | Top-$K$ Most Frequent Integers | `Medium` | Frequency Map + Min-Heap | [`01`](./01-top-k-patterns.md#problem-3-top-k-most-frequent-integers-medium--pattern-frequency--min-heap) |
| 01.4 | $K$ Closest Points to Origin | `Medium` | Size-$K$ Max-Heap (`long` Dist) | [`01`](./01-top-k-patterns.md#problem-4-k-closest-points-to-origin-medium--pattern-size-k-max-heap) |
| 01.5 | Top-$K$ Frequent Words with Lexicographical Tie-Break | `Hard` | Reverse-Tie Min-Heap | [`01`](./01-top-k-patterns.md#problem-5-top-k-frequent-words-with-lexicographical-tie-break-hard--pattern-reverse-tie-min-heap) |
| 02.1 | Merge $K$ Sorted Arrays | `Easy` | $K$-Way Min-Heap | [`02`](./02-k-way-merge.md#problem-1-merge-k-sorted-arrays-easy--pattern-k-way-merge) |
| 02.2 | Merge $K$ Sorted Linked Lists | `Easy` | `ListNode` Min-Heap | [`02`](./02-k-way-merge.md#problem-2-merge-k-sorted-linked-lists-easy--pattern-listnode-k-way-merge) |
| 02.3 | $K$-th Smallest Element in a Row-Sorted Matrix | `Medium` | Row-Frontier Min-Heap | [`02`](./02-k-way-merge.md#problem-3-k-th-smallest-element-in-a-row-sorted-matrix-medium--pattern-k-way-matrix-merge) |
| 02.4 | $K$ Pairs with Smallest Sums | `Medium` | Row-Head Frontier Merge | [`02`](./02-k-way-merge.md#problem-4-k-pairs-with-smallest-sums-medium--pattern-frontier-k-way-merge) |
| 02.5 | Smallest Range Covering All $K$ Lists | `Hard` | Min-Heap + Running Max | [`02`](./02-k-way-merge.md#problem-5-smallest-range-covering-all-k-lists-hard--pattern-k-way-window-range) |
| 03.1 | Running Median of an Integer Stream | `Easy` | Dual-Heap Balance | [`03`](./03-two-heaps-and-running-median.md#problem-1-running-median-of-an-integer-stream-easy--pattern-two-heaps-median) |
| 03.2 | Sum of All Running Lower Medians | `Easy` | Streaming Lower Median | [`03`](./03-two-heaps-and-running-median.md#problem-2-sum-of-all-running-lower-medians-easy--pattern-two-heaps-prefix-sum) |
| 03.3 | Maximize Capital After $K$ Projects (IPO) | `Medium` | Sort + Max-Profit Heap | [`03`](./03-two-heaps-and-running-median.md#problem-3-maximize-capital-after-k-projects-medium--pattern-two-criteria-greedy-heap) |
| 03.4 | Dynamic $P$-th Percentile Tracker | `Medium` | Generalized Dual Heaps | [`03`](./03-two-heaps-and-running-median.md#problem-4-dynamic-p-th-percentile-tracker-medium--pattern-variable-ratio-two-heaps) |
| 03.5 | Maximum Performance of a Team | `Hard` | Efficiency Sort + Min-Speed Heap | [`03`](./03-two-heaps-and-running-median.md#problem-5-maximum-performance-of-a-team-hard--pattern-sort--size-k-min-heap) |
| 04.1 | Minimum Meeting Rooms Required | `Easy` | Interval End-Time Min-Heap | [`04`](./04-scheduling-and-greedy-with-heaps.md#problem-1-minimum-meeting-rooms-required-easy--pattern-interval-end-min-heap) |
| 04.2 | Furthest Building You Can Reach | `Easy` | Ladder-Swap Min-Heap | [`04`](./04-scheduling-and-greedy-with-heaps.md#problem-2-furthest-building-you-can-reach-easy--pattern-greedy-resource-heap) |
| 04.3 | Task Scheduler with Cooldown $N$ | `Medium` | Max-Heap + Cooldown Queue | [`04`](./04-scheduling-and-greedy-with-heaps.md#problem-3-task-scheduler-with-cooldown-n-medium--pattern-cooldown-simulation) |
| 04.4 | Single-Threaded CPU Task Order | `Medium` | Arrival + Shortest-Job Heap | [`04`](./04-scheduling-and-greedy-with-heaps.md#problem-4-single-threaded-cpu-task-order-medium--pattern-event-driven-sjf-heap) |
| 04.5 | Most Booked Meeting Room | `Hard` | Free-Room + Busy-Room Heaps | [`04`](./04-scheduling-and-greedy-with-heaps.md#problem-5-most-booked-meeting-room-hard--pattern-dual-resource-heaps) |
| 05.1 | Dynamic Multiset Minimum with Delete | `Easy` | Tombstone Map + Min-Heap | [`05`](./05-heap-with-lazy-deletion.md#problem-1-dynamic-multiset-minimum-with-delete-easy--pattern-lazy-deletion-heap) |
| 05.2 | Sliding Window Maximum via Lazy Heap | `Easy` | Index-Stamped Max-Heap | [`05`](./05-heap-with-lazy-deletion.md#problem-2-sliding-window-maximum-via-lazy-heap-easy--pattern-index-lazy-heap) |
| 05.3 | Stock Price Fluctuation Tracker | `Medium` | Dual Lazy Heaps + Map | [`05`](./05-heap-with-lazy-deletion.md#problem-3-stock-price-fluctuation-tracker-medium--pattern-timestamp-lazy-validation) |
| 05.4 | Sliding Window Median | `Medium` | Dual Heaps + Lazy Deletion | [`05`](./05-heap-with-lazy-deletion.md#problem-4-sliding-window-median-medium--pattern-dual-heap-lazy-deletion) |
| 05.5 | Building Skyline Key Points | `Hard` | Sweep-Line + Lazy Max-Heap | [`05`](./05-heap-with-lazy-deletion.md#problem-5-building-skyline-key-points-hard--pattern-sweep-line-lazy-heap) |
| 06.1 | Indexed Min-Heap (`IndexMinPQ`) | `Easy` | `pq` / `qp` / `keys` Arrays | [`06`](./06-indexed-heaps-and-decrease-key-workarounds.md#problem-1-indexed-min-heap-indexminpq-easy--pattern-indexed-binary-heap) |
| 06.2 | Shortest Path via Stale-Entry Dijkstra | `Easy` | Stale-Entry `PriorityQueue` | [`06`](./06-indexed-heaps-and-decrease-key-workarounds.md#problem-2-shortest-path-via-stale-entry-dijkstra-easy--pattern-stale-entry-dijkstra) |
| 06.3 | Minimum Cost to Connect All Points | `Medium` | Prim's MST + `IndexMinPQ` | [`06`](./06-indexed-heaps-and-decrease-key-workarounds.md#problem-3-minimum-cost-to-connect-all-points-medium--pattern-prims-mst-with-indexminpq) |
| 06.4 | Dynamic Item Rating System | `Medium` | Category Stale-Entry Max-Heap | [`06`](./06-indexed-heaps-and-decrease-key-workarounds.md#problem-4-dynamic-item-rating-system-medium--pattern-stale-entry-priority-update) |
| 06.5 | Shortest Path with $K$ Halved Edges | `Hard` | State-Space Dijkstra | [`06`](./06-indexed-heaps-and-decrease-key-workarounds.md#problem-5-shortest-path-with-k-halved-edges-hard--pattern-state-space-dijkstra) |

---

**Navigation:** [<- Previous Module](../10-stacks-and-queues/README.md) | [00: Heap Fundamentals & Heapify ->](./00-heap-fundamentals-and-heapify.md) | [Next Module ->](../12-trees/README.md)
