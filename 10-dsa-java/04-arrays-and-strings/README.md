# Module 04: Arrays & Strings

> Master contiguous memory, in-place pointer compaction, string building and pattern matching, 2D grid traversal, Kadane-family subarray DP, cyclic index-as-hash placement, majority voting, partitioning, and interval/sweep-line geometry.

| Attribute | Value |
| :--- | :--- |
| **Module** | `04-arrays-and-strings` |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [Module 01: Java Toolbox](../01-java-toolbox/README.md), [Module 02: Java Collections](../02-java-collections/README.md), [Module 03: Complexity & Analysis](../03-complexity-and-analysis/README.md) |
| **Notes** | 9 notes (`00`–`08`) |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Active |

---

## Learning Path

| # | Note | Core Concepts | Practice Focus |
| :---: | :--- | :--- | :--- |
| `00` | [Array Fundamentals & In-Place Techniques](./00-array-fundamentals-and-in-place-techniques.md) | Contiguous layout, read/write compaction, reversal trick, prefix-suffix accumulation, circular sliding window | 5 problems (Easy to Hard) |
| `01` | [String Manipulation](./01-string-manipulation.md) | `String` immutability, `StringBuilder`, ASCII frequency keys, overflow-safe parsing, KMP prefix function | 5 problems (Easy to Hard) |
| `02` | [Matrix & Grid Basics](./02-matrix-and-grid-basics.md) | Transpose + reverse rotation, 4-boundary spiral, $O(1)$-space zero flags, staircase search, diagonal zig-zag | 5 problems (Easy to Hard) |
| `03` | [Kadane & Subarray Problems](./03-kadane-and-subarray-problems.md) | 1D Kadane DP, min-max product tracking, circular complement, prefix-sum + `HashMap`, two-subarray split | 5 problems (Easy to Hard) |
| `04` | [Cyclic Sort & Index as Hash](./04-cyclic-sort-and-index-as-hash.md) | Cyclic placement in $[0, n]$ / $[1, n]$, sign-negation marking, Floyd cycle detection on index graph | 5 problems (Easy to Hard) |
| `05` | [Boyer-Moore Voting & Majority](./05-boyer-moore-voting-and-majority.md) | Majority element ($> n/2$), generalized $k$-candidate cancellation ($> n/3$), verification pass | Majority & voting problems |
| `06` | [Dutch National Flag & Partitioning](./06-dutch-national-flag-and-partitioning.md) | Three-way partitioning (`low`/`mid`/`high`), Lomuto vs Hoare partition, parity/sign partitioning | Partitioning problems |
| `07` | [Intervals](./07-intervals.md) | `dsa.Toolbox.Interval`, sort-by-start merging, binary-search/linear insertion, overlap & intersection | Interval problems |
| `08` | [Sweep Line](./08-sweep-line.md) | Event-point decomposition (`+1`/`-1`), tie-breaking rules, active-count peaks, skyline & union length | Sweep-line problems |

---

## Pattern Quick-Selection Guide

| When the Problem Asks For... | Reach For | Note |
| :--- | :--- | :---: |
| Remove/compact elements in-place, $O(1)$ space | Read/Write pointers (`write` lags `read`) | `00` |
| Rearrange or rotate contiguous segments in $O(1)$ space | Triple reversal (`reverse(l, r)`) | `00` |
| Build/transform strings without $O(n^2)$ allocation | `StringBuilder` / `char[]` buffer | `01` |
| Palindrome prefix or exact substring periodicity | KMP LPS (`lps[i]`) | `01` |
| Rotate square matrix, spiral/diagonal walk, sorted 2D search | Transpose+reverse, 4-boundary, saddle search | `02` |
| Max/min contiguous subarray sum or product | Kadane's algorithm / min-max DP | `03` |
| Count subarrays with exact sum $k$ (with negatives) | Prefix sum + `HashMap<Long, Integer>` | `03` |
| Missing/duplicate values in $[1, n]$ with $O(1)$ space | Cyclic sort or sign-negation marking | `04` |
| Read-only duplicate in $[1, n]$ | Floyd's Tortoise & Hare on `nums[i]` | `04` |
| Element(s) appearing $> \lfloor n/k \rfloor$ times in $O(1)$ space | Boyer-Moore candidate cancellation + verify | `05` |
| Group 2 or 3 categories in one pass | Two-way or Dutch National Flag partition | `06` |
| Merge, insert, or count overlapping ranges | Sort by start + greedy merge / sweep line | `07`, `08` |

---

## Practice Problems Index (`00`–`04`)

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :---: |
| 00.1 | In-Place Zero Packing | `Easy` | Write-Pointer Compaction | [`00`](./00-array-fundamentals-and-in-place-techniques.md#problem-1-in-place-zero-packing-easy--pattern-write-pointer-compaction) |
| 00.2 | At-Most-Twice Deduplication in Sorted Array | `Easy` | Read/Write Pointers | [`00`](./00-array-fundamentals-and-in-place-techniques.md#problem-2-at-most-twice-deduplication-in-sorted-array-easy--pattern-readwrite-pointers) |
| 00.3 | Next Lexicographical Permutation | `Medium` | Suffix Pivot & Reversal | [`00`](./00-array-fundamentals-and-in-place-techniques.md#problem-3-next-lexicographical-permutation-medium--pattern-suffix-pivot--reversal) |
| 00.4 | Product of Array Except Self | `Medium` | Prefix-Suffix Accumulation | [`00`](./00-array-fundamentals-and-in-place-techniques.md#problem-4-product-of-array-except-self-medium--pattern-prefix-suffix-accumulation) |
| 00.5 | Minimum Swaps to Group All Ones Together (Circular) | `Hard` | Fixed Sliding Window + Circular | [`00`](./00-array-fundamentals-and-in-place-techniques.md#problem-5-minimum-swaps-to-group-all-ones-together-circular-hard--pattern-fixed-sliding-window--circular-array) |
| 01.1 | Alphanumeric Palindrome Check | `Easy` | Two-Pointer Filtering | [`01`](./01-string-manipulation.md#problem-1-alphanumeric-palindrome-check-easy--pattern-two-pointer-filtering) |
| 01.2 | Word-Order Reversal with Whitespace Normalisation | `Easy` | Reverse Scan + `StringBuilder` | [`01`](./01-string-manipulation.md#problem-2-word-order-reversal-with-whitespace-normalisation-easy--pattern-reverse-scan--stringbuilder) |
| 01.3 | String-to-32-Bit-Integer Parser | `Medium` | Finite State + Overflow Guard | [`01`](./01-string-manipulation.md#problem-3-string-to-32-bit-integer-parser-medium--pattern-finite-state--overflow-guard) |
| 01.4 | Group Anagrams by Canonical Signature | `Medium` | Frequency Key + `HashMap` | [`01`](./01-string-manipulation.md#problem-4-group-anagrams-by-canonical-signature-medium--pattern-frequency-key--hashmap) |
| 01.5 | Shortest Palindrome by Front Insertion | `Hard` | KMP Prefix Function (LPS) | [`01`](./01-string-manipulation.md#problem-5-shortest-palindrome-by-front-insertion-hard--pattern-kmp-prefix-function-lps) |
| 02.1 | Boundary-Layer Matrix Transpose & 90° Rotation | `Easy` | Transpose + Row Reversal | [`02`](./02-matrix-and-grid-basics.md#problem-1-boundary-layer-matrix-transpose--90-clockwise-rotation-easy--pattern-transpose--row-reversal) |
| 02.2 | Spiral Traversal of Rectangular Matrix | `Medium` | Four-Boundary Shrinking | [`02`](./02-matrix-and-grid-basics.md#problem-2-spiral-traversal-of-rectangular-matrix-medium--pattern-four-boundary-shrinking) |
| 02.3 | In-Place Zero-Propagation Matrix | `Medium` | First-Row/Col Marker Flags | [`02`](./02-matrix-and-grid-basics.md#problem-3-in-place-zero-propagation-matrix-medium--pattern-first-rowcol-marker-flags) |
| 02.4 | Staircase Search in Row-and-Column-Sorted Matrix | `Medium` | Top-Right Saddle Search | [`02`](./02-matrix-and-grid-basics.md#problem-4-staircase-search-in-row-and-column-sorted-matrix-medium--pattern-top-right-saddle-search) |
| 02.5 | Diagonal Zig-Zag Traversal | `Hard` | Parity-Alternating Diagonal Walk | [`02`](./02-matrix-and-grid-basics.md#problem-5-diagonal-zig-zag-traversal-hard--pattern-parity-alternating-diagonal-walk) |
| 03.1 | Maximum Contiguous Subarray Sum | `Easy` | Kadane's Algorithm | [`03`](./03-kadane-and-subarray-problems.md#problem-1-maximum-contiguous-subarray-sum-easy--pattern-kadanes-algorithm) |
| 03.2 | Maximum Product Subarray | `Medium` | Min-Max DP Tracking | [`03`](./03-kadane-and-subarray-problems.md#problem-2-maximum-product-subarray-medium--pattern-min-max-dp-tracking) |
| 03.3 | Maximum Circular Subarray Sum | `Medium` | Kadane + Total - Min Subarray | [`03`](./03-kadane-and-subarray-problems.md#problem-3-maximum-circular-subarray-sum-medium--pattern-kadane--total---min-subarray) |
| 03.4 | Subarray Sum Equals Target $K$ | `Medium` | Prefix Sum + `HashMap` | [`03`](./03-kadane-and-subarray-problems.md#problem-4-subarray-sum-equals-target-k-medium--pattern-prefix-sum--hashmap) |
| 03.5 | Maximum Sum of Two Non-Overlapping Subarrays | `Hard` | Prefix-Suffix Kadane Split | [`03`](./03-kadane-and-subarray-problems.md#problem-5-maximum-sum-of-two-non-overlapping-subarrays-hard--pattern-prefix-suffix-kadane-split) |
| 04.1 | Missing Number in $[0, n]$ | `Easy` | Cyclic Placement | [`04`](./04-cyclic-sort-and-index-as-hash.md#problem-1-missing-number-in-0-n-easy--pattern-cyclic-placement) |
| 04.2 | Find All Disappeared Numbers in $[1, n]$ | `Easy` | Sign-Negation Marking | [`04`](./04-cyclic-sort-and-index-as-hash.md#problem-2-find-all-disappeared-numbers-in-1-n-easy--pattern-sign-negation-marking) |
| 04.3 | Find All Duplicate Numbers in $[1, n]$ | `Medium` | Index-as-Hash Sign Negation | [`04`](./04-cyclic-sort-and-index-as-hash.md#problem-3-find-all-duplicate-numbers-in-1-n-medium--pattern-index-as-hash-sign-negation) |
| 04.4 | Single Duplicate in Read-Only Array | `Medium` | Floyd's Tortoise & Hare | [`04`](./04-cyclic-sort-and-index-as-hash.md#problem-4-single-duplicate-in-read-only-array-medium--pattern-floyds-tortoise--hare-on-index-graph) |
| 04.5 | First Missing Positive Integer | `Hard` | Cyclic Sort on $[1, n]$ | [`04`](./04-cyclic-sort-and-index-as-hash.md#problem-5-first-missing-positive-integer-hard--pattern-cyclic-sort-on-1-n) |

---

**Navigation:** [<- Previous Module](../03-complexity-and-analysis/README.md) | [00: Array Fundamentals ->](./00-array-fundamentals-and-in-place-techniques.md) | [Next Module ->](../06-two-pointers-and-sliding-window/README.md)
