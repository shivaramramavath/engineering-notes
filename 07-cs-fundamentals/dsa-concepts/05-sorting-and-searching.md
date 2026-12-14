# Sorting & Searching

> **Summary:** Comparison-based sorting is bounded below by $\Omega(n \log n)$ via decision trees, while non-comparison sorts (Counting, Radix) achieve $O(n)$ on bounded integer keys; binary search halves monotonic search spaces in $O(\log n)$.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DSA Concepts |
| **Level** | Intermediate |
| **Prerequisites** | [Complexity Analysis](./00-complexity-analysis.md), [Trees & Heaps](./03-trees-and-heaps.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
- **Sorting** rearranges elements into a total order (ascending/descending). Algorithms fall into two families:
  - **Comparison-based:** Rely solely on pairwise comparisons (`<`, `<=`): **Insertion Sort**, **Merge Sort**, **Quick Sort**, **Heap Sort**.
  - **Non-comparison (Linear-time):** Exploit integer/digit structure: **Counting Sort**, **Radix Sort**, **Bucket Sort**.
- **Searching** locates a target or boundary in a collection: **Linear Search** ($O(n)$), **Binary Search** ($O(\log n)$ on sorted or monotonic predicates), and **Quickselect** ($O(n)$ expected for $K$-th order statistic).

## 2. Why It Exists
Sorting is the most common preprocessing step in computing—enabling $O(\log n)$ binary search, duplicate removal, interval merging, and join algorithms. Understanding *which* sort to pick depends on stability, worst-case vs. average-case guarantees, in-place memory limits, cache locality, and whether the data is nearly sorted or fits in RAM.

## 3. Intuition & Analogy
- **Merge Sort:** Splitting a messy stack of exam papers in half until each person holds 1 paper, then zipping two sorted halves together cleanly.
- **Quick Sort:** Picking a pivot card, throwing smaller cards left and larger cards right, then repeating on each pile—no extra table needed!
- **Heap Sort:** Repeatedly crowning the tallest person in a tournament bracket (heap) and placing them at the back of the line.
- **Counting / Radix Sort:** Sorting mail into labeled zip-code bins instead of comparing envelopes one-on-one.
- **Binary Search:** Opening a phone book to the middle; if the name is alphabetically after, throw away the entire first half and repeat.

## 4. How It Works

```mermaid
flowchart TD
    S["Sorting Problem"] --> C{"Comparison-based?"}
    C -- "Yes: Lower bound Omega(n log n)" --> CB{"Priority?"}
    CB -- "Guaranteed O(n log n) + Stable" --> MS["Merge Sort / Timsort"]
    CB -- "Fastest in-place average + Cache" --> QS["Quick Sort / Introsort"]
    CB -- "Strict O(1) aux space + O(n log n)" --> HS["Heap Sort"]
    CB -- "Small n or Nearly Sorted" --> IS["Insertion Sort"]
    C -- "No: Bounded Keys / Digits" --> NC["Counting / Radix Sort: O(n + k) or O(d(n + b))"]
```

### The $\Omega(n \log n)$ Comparison Lower Bound
Any comparison-based sort can be modeled as a binary **decision tree** where each internal node is a comparison $a_i \le a_j$ and each leaf is one of the $n!$ possible permutations of the input.
- A binary tree of height $h$ has at most $2^h$ leaves.
- Therefore $2^h \ge n! \implies h \ge \log_2(n!) = \Theta(n \log n)$ (by Stirling's approximation).
- Thus, **no** comparison sort can beat $\Omega(n \log n)$ worst-case (or average-case) comparisons.

### Binary Search on Answer (Predicate Binary Search)
Binary search is not limited to sorted arrays—it works on *any* monotonic boolean predicate `P(x)` that transitions from `false` to `true` (e.g., `false, false, true, true, true`):
- Find the minimum `x` where `P(x) == true` (lower bound) or maximum `x` where `P(x) == false` in $O(\log(\text{range}) \cdot \text{cost}(P))$.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Stability** | Preserving the relative order of elements with equal keys (`a == b` stays in original order). |
| **In-Place** | Using $O(1)$ (or $O(\log n)$ stack) auxiliary memory beyond the input array. |
| **Adaptive Sort** | Runs faster on partially/nearly sorted inputs (e.g., Insertion Sort, Timsort run in $O(n)$ on sorted data). |
| **Partitioning (Lomuto / Hoare)** | Rearranging elements around a pivot in $O(n)$ time and $O(1)$ space; core of Quick Sort and Quickselect. |
| **Introsort** | Hybrid sort starting with Quick Sort, switching to Heap Sort if recursion depth exceeds $2\log n$ (preventing $O(n^2)$), and using Insertion Sort for small subarrays. |
| **Timsort** | Hybrid stable sort (Merge + Insertion) exploiting natural already-sorted "runs" in real-world data. |
| **Inversion Count** | Number of pairs $(i < j)$ with $A[i] > A[j]$; measures how "unsorted" an array is ($0$ to $n(n-1)/2$). |

## 6. Worked Example / Numerical

### Example A: Counting Sort & Radix Sort Scaling
Suppose we sort $n = 10^6$ 32-bit integers using **Radix Sort** in base $b = 256$ ($8$ bits per digit):
- Number of digits $d = 32 / 8 = 4$ passes.
- Each pass runs Counting Sort over $b = 256$ buckets in $O(n + b)$ time.
- Total operations $\approx 4 \times (10^6 + 256) \approx 4 \times 10^6$, compared to $n \log_2 n \approx 2 \times 10^7$ comparisons in Merge/Quick Sort.

### Example B: Quickselect vs. Full Sort for $K$-th Smallest
Find the median of $n = 10^6$ elements:
- Full sort: $O(n \log n) \approx 2 \times 10^7$ ops.
- Quickselect (recurses on *only one* partition side): $T(n) = T(n/2) + n \implies \Theta(n) \approx 2 \times 10^6$ ops expected ($10\times$ fewer), though worst-case is $O(n^2)$ without randomized pivot or median-of-medians.

## 7. Advantages, Disadvantages & Trade-Offs
- **Quick Sort:** Best cache locality and small constants in practice; unstable and $O(n^2)$ worst-case without randomization/Introsort.
- **Merge Sort:** Guaranteed $O(n \log n)$ worst-case, stable, great for linked lists and external disk sorting; requires $O(n)$ auxiliary buffer on arrays.
- **Heap Sort:** Guaranteed $O(n \log n)$ worst-case and strict $O(1)$ auxiliary space; unstable and poor cache locality (jumps around the array).
- **Counting / Radix Sort:** Breaks $\Omega(n \log n)$ for bounded integer/fixed-length keys; requires $O(n + k)$ extra space and does not generalize to arbitrary comparable objects.

## 8. Comparison Table
| Algorithm | Best Time | Average Time | Worst Time | Aux Space | Stable? |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Insertion Sort** | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Yes |
| **Merge Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ (array) | Yes |
| **Quick Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ | $O(\log n)$ avg | No |
| **Heap Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(1)$ | No |
| **Counting Sort** | $O(n + k)$ | $O(n + k)$ | $O(n + k)$ | $O(n + k)$ | Yes |
| **Radix Sort** | $O(d(n+b))$ | $O(d(n+b))$ | $O(d(n+b))$ | $O(n + b)$ | Yes |

## 9. Real-World Usage
- **Python `sort()` / Java `Arrays.sort(Object[])`:** **Timsort** (stable, adaptive $O(n \log n)$ worst-case, $O(n)$ on nearly sorted data).
- **C++ `std::sort`:** **Introsort** (Quick Sort + Heap Sort fallback + Insertion Sort for small subarrays).
- **Java `Arrays.sort(int[])`:** **Dual-Pivot Quicksort** (fast in-place for primitives where stability isn't observable).
- **External Sorting (Databases / Big Data):** **External K-Way Merge Sort** sorts chunks that fit in RAM, then merges sorted runs from disk using a Min-Heap.
- For language-specific sorting APIs, see [Java Notes](../../01-languages/java/README.md) and [Python Notes](../../01-languages/python/02-data-structures/README.md).

## 10. Common Misconceptions
1. **"Quick Sort is $O(1)$ space."** False—its recursion stack uses $O(\log n)$ average space and up to $O(n)$ worst-case space (unless tail-call optimized on the larger partition, which bounds stack to $O(\log n)$).
2. **"Radix Sort is always faster than Quick Sort."** Only when key length $d$ is small; for long variable-length strings or huge integers, $d$ can exceed $\log n$, and extra memory allocations hurt cache performance.
3. **"Binary Search only works on sorted arrays."** It works on *any* monotonic function or rotated/bitonic structure where one half can be provably discarded per step.

## 11. Quick Revision
- **Comparison lower bound:** $\Omega(n \log n)$ via decision tree ($\log_2(n!)$).
- **Merge Sort** = stable + $O(n \log n)$ worst-case + $O(n)$ space; **Quick Sort** = fastest average in-place + unstable; **Heap Sort** = $O(1)$ space + $O(n \log n)$ worst-case + unstable.
- **Timsort** (stable hybrid) & **Introsort** (in-place hybrid) dominate standard libraries.
- **Counting/Radix** beat $O(n \log n)$ using key structure, not comparisons.
- **Binary Search** applies to any monotonic predicate (`mid = lo + (hi - lo) / 2` avoids overflow).
- **1-Minute Spoken Interview Answer:** "Comparison-based sorting has a mathematical lower bound of $\Omega(n \log n)$ because a decision tree must distinguish $n!$ permutations. Within that bound, Merge Sort guarantees $O(n \log n)$ worst-case and stability using $O(n)$ extra space; Quick Sort is fastest in practice due to cache locality and in-place partitioning, though it risks $O(n^2)$ worst-case without randomization or an Introsort fallback to Heap Sort; and Heap Sort guarantees $O(n \log n)$ with $O(1)$ space at the cost of stability and cache locality. For bounded integer keys, Counting and Radix Sort run in linear time without comparisons. On sorted or monotonic search spaces, Binary Search halves candidates in $O(\log n)$ time."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What does "stability" mean in sorting, and when does it matter?</summary>

- **Concise Answer (2–5 sentences):** A sort is stable if elements with equal keys preserve their original relative order in the output. Stability matters whenever you sort objects by multiple keys sequentially—for example, sorting a spreadsheet by `Department` after already sorting by `Name`, or in Radix Sort where stability across digit passes is mandatory for correctness.
- **Go Deeper:** For primitive integers, stability is invisible because two `5`s are indistinguishable; for object references, stability is observable and often required by language specs (e.g., Python and Java `Object[]`).
- **Likely Follow-Up:** How can you make *any* unstable sort stable? Tag each element with its original index `(key, original_index)` as a tiebreaker, at the cost of extra memory.
- **Common Trap:** Thinking Merge Sort is unstable or Quick Sort is stable.
</details>

<details>
<summary>2. [Basic] Why is Quick Sort usually faster in practice than Merge Sort or Heap Sort despite both being $O(n \log n)$?</summary>

- **Concise Answer (2–5 sentences):** Quick Sort operates in-place with sequential memory scans during partitioning, giving it exceptional CPU cache locality and minimal memory allocation overhead. Merge Sort allocates and copies $O(n)$ auxiliary buffers, while Heap Sort jumps across indices `i` and `2i+1`, causing frequent cache misses.
- **Go Deeper:** Quick Sort also has a very tight inner loop with few instructions per comparison.
- **Likely Follow-Up:** How do you prevent Quick Sort's $O(n^2)$ worst case? Choose a randomized pivot or median-of-three, and fall back to Heap Sort if recursion depth exceeds $2 \log_2 n$ (Introsort).
- **Common Trap:** Claiming Quick Sort has better asymptotic complexity than Merge Sort.
</details>

<details>
<summary>3. [Basic] Why is `mid = lo + (hi - lo) / 2` preferred over `(lo + hi) / 2` in Binary Search?</summary>

- **Concise Answer (2–5 sentences):** In fixed-width integer languages like Java or C++, if `lo + hi` exceeds `INT_MAX` ($2^{31}-1$), it overflows to a negative number, causing an out-of-bounds crash or infinite loop. Computing `lo + (hi - lo) / 2` stays strictly within `[lo, hi]` and never overflows (for non-negative indices).
- **Go Deeper:** This classic bug famously existed in early JDK `Arrays.binarySearch` implementations for years before being patched.
- **Likely Follow-Up:** What is the difference between `lo < hi` and `lo <= hi` loop conditions in binary search? `lo <= hi` searches for an exact match (returning inside the loop); `lo < hi` converges `lo == hi` onto a boundary/lower-bound predicate.
- **Common Trap:** Updating `lo = mid` instead of `lo = mid + 1` when `mid = (lo + hi) / 2` (floor), causing an infinite loop when `hi == lo + 1`.
</details>

<details>
<summary>4. [Intermediate] Prove why no comparison-based sorting algorithm can beat $\Omega(n \log n)$ in the worst case.</summary>

- **Concise Answer (2–5 sentences):** Any comparison sort can be represented as a binary decision tree where each internal node is a comparison and each leaf is a permutation output. To sort any of the $n!$ possible input permutations, the tree must have at least $n!$ leaves. A binary tree of height $h$ has at most $2^h$ leaves, so $h \ge \log_2(n!) = \Omega(n \log n)$.
- **Go Deeper:** Even for *average-case* comparisons over all $n!$ permutations, the average leaf depth in a binary tree with $n!$ leaves is at least $\log_2(n!) = \Omega(n \log n)$.
- **Likely Follow-Up:** How do Counting Sort and Radix Sort bypass this lower bound? They do not use pairwise comparisons; they use array indexing/bucketing directly on key values or digits.
- **Common Trap:** Claiming the lower bound applies to *all* sorting algorithms rather than specifically *comparison-based* ones.
</details>

<details>
<summary>5. [Intermediate] Why is Merge Sort preferred over Quick Sort for sorting Linked Lists and External (Disk) Data?</summary>

- **Concise Answer (2–5 sentences):** On a linked list, Merge Sort can split using fast/slow pointers and merge in-place by rewiring `next` pointers with **$O(1)$** auxiliary space (no $O(n)$ array needed), whereas Quick Sort suffers from poor random access. For external disk data larger than RAM, External Merge Sort reads sequential chunks, sorts them in RAM, and streams sequential K-way merges without random disk seeks.
- **Go Deeper:** Sequential disk I/O is orders of magnitude faster than random seeks (especially on HDDs), and a $K$-way merge with a Min-Heap minimizes passes over disk.
- **Likely Follow-Up:** How many passes does External Merge Sort need? Roughly $1 + \lceil \log_K(N/M) \rceil$ passes, where $M$ is RAM size and $K$ is the merge fan-in.
- **Common Trap:** Saying Merge Sort always needs $O(n)$ extra space—for linked lists it needs only $O(\log n)$ recursion stack (or $O(1)$ bottom-up).
</details>

<details>
<summary>6. [Intermediate] Explain how Timsort works and why Python and Java use it.</summary>

- **Concise Answer (2–5 sentences):** Timsort is a hybrid stable sort combining Merge Sort and Insertion Sort. It scans the array for naturally occurring sorted runs (extending short runs with Insertion Sort) and merges them using a stack invariant with "galloping" mode when one run consistently beats the other. It achieves $O(n \log n)$ worst-case, $O(n)$ on already-sorted or reverse-sorted data, and guarantees stability.
- **Go Deeper:** Real-world data is rarely random—it often contains long already-sorted segments (logs, timestamps, concatenated lists), which Timsort exploits directly.
- **Likely Follow-Up:** What is the space complexity of Timsort? $O(n)$ worst-case for the temporary merge buffer.
- **Common Trap:** Thinking Timsort is faster than Quick Sort on purely random primitive arrays—Dual-Pivot Quicksort usually wins there because it avoids $O(n)$ buffer copies.
</details>

<details>
<summary>7. [Advanced] Explain "Binary Search on Answer" with a concrete example.</summary>

- **Concise Answer (2–5 sentences):** When an optimization problem asks for the minimum feasible capacity/threshold $X$ (or maximum feasible $X$) and feasibility is monotonic—if $X$ works, all $X' > X$ also work—you can binary search the answer space $[L, R]$ instead of indices. Each step tests `canAchieve(mid)` in $O(n)$, solving the problem in $O(n \log(R - L))$.
- **Go Deeper:** Classic examples include "Allocate Minimum Pages," "Koko Eating Bananas," and "Capacity to Ship Packages Within D Days."
- **Likely Follow-Up:** How do you verify that Binary Search on Answer applies? Prove the monotonicity property: `feasible(x) => feasible(x + 1)` (for minimization) or `feasible(x) => feasible(x - 1)` (for maximization).
- **Common Trap:** Trying to binary search on an objective that is *not* monotonic (where you might need Ternary Search on unimodal functions or DP/Greedy instead).
</details>

<details>
<summary>8. [Advanced] Why does Quickselect run in $O(n)$ expected time, and how do you guarantee $O(n)$ worst-case?</summary>

- **Concise Answer (2–5 sentences):** Unlike Quick Sort, Quickselect only recurses into *one* side of the partition (the side containing index $k$). With a random pivot, the expected subarray size shrinks geometrically ($n + \frac{3}{4}n + \dots$), summing to $O(n)$. To guarantee $O(n)$ worst-case deterministically, use the **Median-of-Medians** (BFPRT) algorithm to pick a pivot guaranteed to discard at least $30\%$ of elements each step.
- **Go Deeper:** Median-of-Medians groups elements into 5s, finds each group's median, and recursively finds the median of those medians: $T(n) \le T(n/5) + T(7n/10) + O(n) = O(n)$. In practice, randomized Quickselect or Introselect is faster due to smaller constants.
- **Likely Follow-Up:** Why does $T(n/5) + T(7n/10) + O(n)$ solve to $O(n)$? Because $\frac{1}{5} + \frac{7}{10} = \frac{9}{10} < 1$, so work decreases geometrically at each recursion level.
- **Common Trap:** Confusing Quickselect's $O(n)$ expected time with $O(n)$ worst-case without Median-of-Medians.
</details>

## 13. Practice Problems with Solutions
1. **Can you sort an array of $10^7$ integers in the range $[0, 1000]$ faster than $O(n \log n)$?**
   - *Solution:* Yes—Counting Sort takes $O(n + k) = O(10^7 + 1000)$ time and only $O(k)$ space for the frequency array, which is significantly faster than $n \log_2 n \approx 2.3 \times 10^8$.
2. **Given a sorted array rotated at an unknown pivot (distinct elements), how fast can you find a target?**
   - *Solution:* $O(\log n)$ using modified Binary Search: at least one half (`[lo..mid]` or `[mid..hi]`) is always sorted, letting you check if the target lies in the sorted half and discard the other.
3. **What is the minimum number of comparisons needed to find both the minimum and maximum of $n$ elements?**
   - *Solution:* $\lceil 3n/2 \rceil - 2$ comparisons by comparing elements in pairs first, then comparing the smaller with current min and larger with current max.

## 14. Further Reading
- [MIT 6.006: Sorting & Linear-Time Sorts](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
- [CLRS — Ch. 6–9 (Heapsort, Quicksort, Sorting in Linear Time, Medians)](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/)
- [CP-Algorithms: Binary Search](https://cp-algorithms.com/num_methods/binary_search.html)

---
**Navigation:** [Previous: Graphs & Traversals](./04-graphs-and-traversals.md) | [Module Index](./README.md) | [Next: Recursion, DP, Greedy & Backtracking](./06-recursion-dp-greedy-backtracking.md)
