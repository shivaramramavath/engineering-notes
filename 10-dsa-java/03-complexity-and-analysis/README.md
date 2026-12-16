# Module 03: Complexity & Asymptotic Analysis

> Measure before you code: map problem constraints to target time/space bounds, prove amortised and recursive costs rigorously, and avoid Java's hidden performance traps.

| Attribute | Value |
| :--- | :--- |
| **Module** | `03-complexity-and-analysis` |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [Module 01: Java Toolbox](../01-java-toolbox/README.md), [Module 02: Java Collections](../02-java-collections/README.md) |
| **Notes** | 5 core notes (`00`–`04`) + 6 verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## Learning Path

| # | Note | Core Concepts | Practice Problem(s) |
| :---: | :--- | :--- | :--- |
| `00` | [Big-O, Theta, and Omega](./00-big-o-theta-omega.md) | $O$, $\Omega$, $\Theta$ formal bounds, growth hierarchy, constraint-to-complexity table | P1: Harmonic-Step Pair Counting ($O(\sqrt{n})$) |
| `01` | [Amortised Analysis](./01-amortised-analysis.md) | Aggregate, accounting, potential methods; `ArrayList` 1.5x growth, `ArrayDeque`, two-stack queue | P2: Two-Stack Queue with Amortised $O(1)$ Min |
| `02` | [Recurrences & Master Theorem](./02-recurrences-and-master-theorem.md) | Recursion trees, Master Theorem (3 cases), binary search, merge sort, Karatsuba, Fibonacci | P3: Matrix-Exponentiation Fibonacci; P4: Inversion Count |
| `03` | [Space Complexity & Recursion Stack](./03-space-and-recursion-stack.md) | Auxiliary vs total space, JVM call-stack frames, tail recursion, in-place algorithms | P5: In-Place Cyclic Array Rotation |
| `04` | [Practical Performance in Java](./04-practical-performance-in-java.md) | Hidden constants, boxing/unboxing, GC pressure, CPU cache lines, `String` vs `StringBuilder` | P6: Run-Length String Compression |

---

## Constraint-to-Complexity Cheat Sheet

Assuming a modern single-core budget of roughly $10^7$–$10^8$ simple primitive operations per second in Java:

| Input Size ($N$) | Target Time Complexity | Typical Algorithms / Patterns |
| :---: | :---: | :--- |
| $N \le 10$ | $O(N!)$ | Permutations, travelling-salesperson brute force |
| $N \le 20$ | $O(2^N)$ or $O(N \cdot 2^N)$ | Subsets, backtracking, bitmask DP |
| $N \le 500$ | $O(N^3)$ | Floyd-Warshall, matrix multiplication, interval DP |
| $N \le 5{,}000$ | $O(N^2)$ | Pairwise comparisons, 2D DP, insertion/selection sort |
| $N \le 10^5$ | $O(N \log N)$ | Sorting, binary search + sweep, merge sort, segment tree, heap |
| $N \le 10^6$ | $O(N)$ | Two pointers, sliding window, prefix sums, monotonic stack/deque, `HashMap` |
| $N \le 10^{12}$ | $O(\sqrt{N})$ | Trial division, divisor enumeration, Dirichlet hyperbola |
| $N \le 10^{18}$ | $O(\log N)$ or $O(1)$ | Binary search on answer, binary/matrix exponentiation, closed-form math |

---

## Practice Problems Index

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :--- |
| P1 | Harmonic-Step Pair Counting | `Medium` | Asymptotic Summation / Quotient Grouping | [`00`](./00-big-o-theta-omega.md#problem-1-harmonic-step-pair-counting-medium--pattern-asymptotic-summation) |
| P2 | Two-Stack Queue with Amortised $O(1)$ Min | `Medium` | Amortised Analysis / Two-Stack Queue | [`01`](./01-amortised-analysis.md#problem-2-two-stack-queue-with-amortised-o1-minimum-medium--pattern-amortised-analysis--two-stack-queue) |
| P3 | Fast Matrix-Exponentiation Fibonacci | `Medium` | Divide & Conquer / Recurrence Reduction | [`02`](./02-recurrences-and-master-theorem.md#problem-3-fast-matrix-exponentiation-fibonacci-medium--pattern-divide--conquer--recurrence-reduction) |
| P4 | Inversion Count via Divide & Conquer | `Medium` | Master Theorem Case 2 ($O(n \log n)$) | [`02`](./02-recurrences-and-master-theorem.md#problem-4-inversion-count-via-divide--conquer-medium--pattern-master-theorem-case-2) |
| P5 | In-Place Cyclic Array Rotation | `Easy` | In-Place Reversal / $O(1)$ Space | [`03`](./03-space-and-recursion-stack.md#problem-5-in-place-cyclic-array-rotation-easy--pattern-in-place-reversal--o1-space) |
| P6 | Run-Length String Compression | `Easy` | `StringBuilder` $O(n)$ vs `String` $O(n^2)$ | [`04`](./04-practical-performance-in-java.md#problem-6-run-length-string-compression-easy--pattern-stringbuilder-on-vs-string-on2) |

---

**Navigation:** [<- Previous Module](../02-java-collections/README.md) | [00: Big-O, Theta, Omega ->](./00-big-o-theta-omega.md) | [Next Module ->](../04-arrays-and-strings/README.md)
