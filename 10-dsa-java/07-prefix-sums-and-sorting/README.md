# Module 07: Prefix Sums & Sorting

> Turning $O(N^2)$ range queries, interval updates, and order-statistic problems into $O(N)$ or $O(N \log N)$ solutions.

| Attribute | Value |
| :--- | :--- |
| **Module** | `07-prefix-sums-and-sorting` |
| **Prerequisites** | [Module 06: Two Pointers & Sliding Window](../06-two-pointers-and-sliding-window/README.md) |
| **Java Version** | Java 17+ baseline (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## Module Roadmap (7 Notes)

| # | Note | Focus | Problems |
| :---: | :--- | :--- | :---: |
| `00` | [1D and 2D Prefix Sums](./00-prefix-sums-1d-and-2d.md) | $O(1)$ range sums, `Prefix + HashMap`, modulo remainders, 2D inclusion-exclusion | 5 |
| `01` | [Difference Arrays](./01-difference-arrays.md) | $O(1)$ offline range updates, 1D/2D sweep, parity flip difference arrays | 5 |
| `02` | [Sorting Algorithms](./02-sorting-algorithms.md) | All 9 classic sorts (bubble, selection, insertion, merge, quick, heap, counting, radix, bucket) — stability & use cases | 5 |
| `03` | [Custom Comparators & Sorting Problems](./03-custom-comparators-and-sorting-problems.md) | Overflow-safe comparators, `Toolbox.Interval` merging, greedy scheduling | 5 |
| `04` | [Merge Sort Applications: Counting Inversions](./04-merge-sort-applications-counting-inversions.md) | Inversion counting, index tracking, reverse pairs, range-sum counting | 5 |
| `05` | [Quickselect & Kth Element](./05-quickselect-and-kth-element.md) | Randomized 3-way Quickselect in $O(N)$ expected time, virtual-index wiggle sort | 5 |
| `06` | [Coordinate Compression](./06-coordinate-compression.md) | Mapping sparse $10^9$ coordinates to $[1..M]$ for difference arrays, 2D grids, and Fenwick trees | 5 |

---

## Core DSA Guardrails for This Module

1. **Always use `long` for prefix sums and squared distances:** Summing $10^5$ integers up to $10^9$ overflows 32-bit `int`.
2. **Never use subtraction in a `Comparator`:** `(a, b) -> a - b` overflows on `Integer.MIN_VALUE`; always use `Integer.compare(a, b)`.
3. **Always use `l + (r - l) / 2`:** Never write `(l + r) / 2` when splitting ranges in Merge Sort or Quickselect.
4. **Use 3-way partitioning in Quickselect:** Standard 2-way Lomuto/Hoare degrades to $O(N^2)$ when all elements are equal.

---

**Navigation:** [<- Previous](../06-two-pointers-and-sliding-window/README.md) | [Course Index](../README.md) | [Next ->](./00-prefix-sums-1d-and-2d.md)
