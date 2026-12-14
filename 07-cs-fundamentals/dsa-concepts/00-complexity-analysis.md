# Complexity Analysis (Asymptotic, Master Theorem & Amortized)

> **Summary:** Complexity analysis quantifies how an algorithm's time and space requirements scale as input size $n$ grows toward infinity, independent of hardware or compiler specifics.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DSA Concepts |
| **Level** | Beginner |
| **Prerequisites** | Basic algebra, logarithms, and recurrence relations |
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
Complexity analysis is the mathematical framework used to describe the growth rate of an algorithm's resource consumption—primarily **time** (number of elementary operations) and **auxiliary space** (extra memory beyond the input)—as a function of input size $n$. It abstracts away CPU clock speed, language runtime, and constant factors using asymptotic notations: **Big-O ($O$)** for asymptotic upper bounds, **Big-Omega ($\Omega$)** for asymptotic lower bounds, and **Big-Theta ($\Theta$)** for tight asymptotic bounds. It also includes **recurrence analysis** (such as the Master Theorem) for divide-and-conquer algorithms and **amortized analysis** for sequences of operations where occasional expensive steps are offset by many cheap ones.

## 2. Why It Exists
Benchmarking wall-clock execution time on a single machine is fragile: a faster CPU, a different compiler flag, or background OS noise changes the measured milliseconds without changing the algorithm's fundamental scalability. An $O(n^2)$ algorithm can beat an $O(n \log n)$ algorithm for $n = 20$ due to smaller constant factors, yet become unusable at $n = 10^6$. Complexity analysis gives engineers a machine-independent, predictive language to compare algorithms before writing production code, identify bottlenecks at scale, and reason about worst-case, average-case, and amortized guarantees.

## 3. Intuition & Analogy
Imagine shipping a package across a city versus across a country:
- **Constant ($O(1)$):** Teleporting the package—time does not depend on distance or weight.
- **Logarithmic ($O(\log n)$):** Looking up a word in a physical dictionary by repeatedly splitting the remaining pages in half. Doubling the dictionary size adds only **one** extra split.
- **Linear ($O(n)$):** Reading every page of a book to find a specific quote.
- **Linearithmic ($O(n \log n)$):** Sorting a deck of cards by splitting it into halves, sorting each half, and merging.
- **Quadratic ($O(n^2)$):** Handshaking in a room where every person shakes hands with every other person.
- **Amortized $O(1)$:** Buying a coffee punch card where every 10th coffee requires paying for a new card, or paying a large annual rent once a year and dividing the cost per day—the occasional spike is averaged over the sequence.

## 4. How It Works
Asymptotic analysis drops lower-order terms and leading constants because, for sufficiently large $n$, the highest-order term dominates.

```mermaid
flowchart TD
    A["Algorithm / Operation"] --> B{"Iterative or Recursive?"}
    B -- "Iterative" --> C["Count dominant loop/operation steps as f(n)"]
    B -- "Recursive" --> D["Write recurrence T(n) = aT(n/b) + f(n)"]
    D --> E{"Matches Master Theorem form?"}
    E -- "Yes" --> F["Compare n^(log_b a) vs f(n) (Cases 1, 2, 3)"]
    E -- "No (e.g. T(n)=T(n-1)+n)" --> G["Use Recursion Tree or Substitution"]
    C --> H{"Cost varies wildly per call?"}
    H -- "Yes (e.g. dynamic array resize)" --> I["Apply Amortized Analysis (Aggregate / Accounting / Potential)"]
    H -- "No" --> J["Express tightest bound (O, Omega, Theta)"]
    F --> J
    G --> J
    I --> J
```

### Formal Asymptotic Definitions
Let $f(n)$ and $g(n)$ be non-negative functions for sufficiently large $n$:
- **Big-O ($f(n) = O(g(n))$):** $\exists\, c > 0, n_0 \ge 1$ such that $0 \le f(n) \le c \cdot g(n)$ for all $n \ge n_0$. (Upper bound: grows *at most* as fast as $g(n)$.)
- **Big-Omega ($f(n) = \Omega(g(n))$):** $\exists\, c > 0, n_0 \ge 1$ such that $0 \le c \cdot g(n) \le f(n)$ for all $n \ge n_0$. (Lower bound: grows *at least* as fast as $g(n)$.)
- **Big-Theta ($f(n) = \Theta(g(n))$):** $f(n) = O(g(n))$ **and** $f(n) = \Omega(g(n))$. (Tight bound: grows *at the exact same rate* as $g(n)$.)

### The Master Theorem
For divide-and-conquer recurrences of the form $T(n) = a\,T(n/b) + f(n)$ where $a \ge 1, b > 1$, let $c_{\text{crit}} = \log_b a$ (the leaf-work exponent, representing $n^{\log_b a}$):
1. **Case 1 (Leaves dominate):** If $f(n) = O(n^{c_{\text{crit}} - \epsilon})$ for some $\epsilon > 0$, then $T(n) = \Theta(n^{\log_b a})$.
2. **Case 2 (Balanced work across levels):** If $f(n) = \Theta(n^{c_{\text{crit}}} \log^k n)$ for $k \ge 0$, then $T(n) = \Theta(n^{\log_b a} \log^{k+1} n)$.
3. **Case 3 (Root dominates):** If $f(n) = \Omega(n^{c_{\text{crit}} + \epsilon})$ for some $\epsilon > 0$ **and** the regularity condition $a\,f(n/b) \le k\,f(n)$ holds for some $k < 1$ and large $n$, then $T(n) = \Theta(f(n))$.

### Amortized Analysis Methods
1. **Aggregate Method:** Compute total cost $T(n)$ of $n$ operations in the worst case; amortized cost per operation is $T(n) / n$.
2. **Accounting (Banker's) Method:** Assign an artificial *amortized cost* $\hat{c}_i$ to each operation. If $\hat{c}_i > c_i$, the surplus is stored as *credit* to pay for future expensive operations ($\sum \hat{c}_i \ge \sum c_i$ must always hold).
3. **Potential Method:** Define a potential function $\Phi(D_i) \ge 0$ mapping data structure state $D_i$ to stored energy. Amortized cost is $\hat{c}_i = c_i + \Phi(D_i) - \Phi(D_{i-1})$.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Big-O ($O$)** | Asymptotic upper bound; describes worst-case or ceiling growth rate. |
| **Big-Omega ($\Omega$)** | Asymptotic lower bound; describes best-case or floor growth rate. |
| **Big-Theta ($\Theta$)** | Asymptotic tight bound; both upper and lower bounds match up to constant factors. |
| **Little-o ($o$) / Little-omega ($\omega$)** | Strictly loose bounds ($f(n)$ grows strictly slower than $g(n)$ for $o$, strictly faster for $\omega$). |
| **Time Complexity** | Number of elementary operations executed as a function of input size $n$. |
| **Auxiliary Space** | Extra memory allocated by an algorithm *excluding* the input itself (includes recursion call stack). |
| **Space Complexity** | Total memory used by an algorithm, including both input space and auxiliary space. |
| **Recurrence Relation** | Equation expressing $T(n)$ in terms of its value on smaller inputs (e.g., $T(n) = 2T(n/2) + \Theta(n)$). |
| **Amortized Complexity** | Worst-case average cost per operation over any valid sequence of operations (no probability assumed). |
| **Expected Complexity** | Average cost over random choices made by a randomized algorithm (or a probability distribution over inputs). |

## 6. Worked Example / Numerical

### Example A: Master Theorem
Solve $T(n) = 4\,T(n/2) + n^2$:
1. Identify parameters: $a = 4$, $b = 2$, $f(n) = n^2$.
2. Compute $n^{\log_b a} = n^{\log_2 4} = n^2$.
3. Compare $f(n) = n^2$ with $n^{\log_b a} = n^2$: they match ($k = 0$ in $\Theta(n^2 \log^0 n)$).
4. By **Case 2**, $T(n) = \Theta(n^2 \log n)$.

Now solve $T(n) = 4\,T(n/2) + n$:
1. $n^{\log_2 4} = n^2$, while $f(n) = n = O(n^{2 - 1})$ ($\epsilon = 1 > 0$).
2. By **Case 1**, $T(n) = \Theta(n^2)$.

### Example B: Amortized Analysis of Dynamic Array Doubling
Suppose a dynamic array starts at capacity $1$ and doubles capacity whenever full. Inserting $n$ elements from empty:
- Element $i$ costs $1$ for the write, plus a copy cost of $2^k$ whenever $i - 1 = 2^k$ (for $k = 0, 1, \dots, \lfloor \log_2(n-1) \rfloor$).
- Total cost for $n$ insertions:
  $$T(n) = n + \sum_{k=0}^{\lfloor \log_2(n-1) \rfloor} 2^k < n + 2n = 3n$$
- Amortized cost per insertion: $T(n) / n < 3 = O(1)$.
- **Accounting view:** Charge $3$ credits per insertion ($1$ pays for the write, $2$ are saved on the element to pay for copying itself and one older element at the next resize).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Hardware-independent comparison; exposes scalability cliffs early; cleanly separates algorithmic structure from micro-optimizations.
- **Disadvantages:** Ignores constant factors, CPU cache locality, branch mispredictions, and memory allocation overhead. An $O(n \log n)$ algorithm with poor cache behavior can lose to $O(n^2)$ for small $n$ (e.g., Insertion Sort vs. Merge Sort for $n \le 32$).
- **Amortized vs. Worst-Case Trade-off:** Amortized $O(1)$ guarantees fast *throughput* over many operations, but individual operations can still spike to $O(n)$—which may violate strict tail-latency SLAs in real-time systems unless incremental resizing is used.

## 8. Comparison Table
| Complexity Class | Name | Operations at $n = 10^6$ (approx.) | Typical Example |
| :--- | :--- | :--- | :--- |
| $O(1)$ | Constant | $1$ | Hash table lookup (average), array index access |
| $O(\log n)$ | Logarithmic | $\approx 20$ | Binary search, balanced BST lookup |
| $O(n)$ | Linear | $10^6$ | Linear scan, two-pointer traversal |
| $O(n \log n)$ | Linearithmic | $\approx 2 \times 10^7$ | Merge Sort, Heap Sort |
| $O(n^2)$ | Quadratic | $10^{12}$ | Bubble/Insertion Sort, all-pairs check |
| $O(2^n)$ | Exponential | $> 10^{300{,}000}$ | Naive subset enumeration, unmemoized Fibonacci |
| $O(n!)$ | Factorial |Astronomical | Naive permutation enumeration |

## 9. Real-World Usage
- **Competitive & Production Budgets:** On modern CPUs (~$10^8$ simple operations/sec), $n = 10^5$ requires $O(n \log n)$ or better; $O(n^2)$ ($10^{10}$ ops) times out.
- **Database Query Planners:** Estimate $O(n)$ sequential scan vs. $O(\log n)$ B+ Tree index seek vs. $O(n + m)$ hash join to choose execution plans.
- **Dynamic Containers:** `ArrayList` / `std::vector` / Python `list` rely on geometric growth ($1.5\times$ or $2\times$) for amortized $O(1)$ append.
- For language-specific container complexity guarantees, see [Java Notes](../../01-languages/java/README.md) and [Python Notes](../../01-languages/python/02-data-structures/README.md).

## 10. Common Misconceptions
1. **"Big-O means worst-case."** False. Big-O is a mathematical *upper bound* that can be applied to best-case, average-case, or worst-case functions (e.g., Quick Sort's best-case is $O(n \log n)$ and worst-case is $O(n^2)$).
2. **"Amortized $O(1)$ equals average-case $O(1)$."** False. Average-case relies on a probability distribution over inputs or random choices; amortized $O(1)$ is a *deterministic* guarantee over *any* worst-case sequence of operations.
3. **"Recursive algorithms always take $O(1)$ space if they don't allocate arrays."** False. The call stack consumes $O(\text{max recursion depth})$ auxiliary space (unless tail-call optimized by the compiler/runtime).
4. **"$O(n)$ is always faster than $O(n \log n)$."** False for small $n$ or when $O(n)$ has huge constant factors (e.g., disk I/O vs. RAM).

## 11. Quick Revision
- **$O$ = upper bound, $\Omega$ = lower bound, $\Theta$ = tight bound** (both $O$ and $\Omega$).
- **Master Theorem** solves $T(n) = aT(n/b) + f(n)$ by comparing $f(n)$ against leaf work $n^{\log_b a}$.
- **Amortized analysis** (Aggregate, Accounting, Potential) proves $O(1)$ average cost over *any* sequence—no randomness required.
- **Auxiliary space** excludes the input; **stack depth** counts toward auxiliary space.
- Drop constants and lower-order terms, but **never** drop distinct variables (e.g., $O(V + E)$, not $O(n)$).
- **1-Minute Spoken Interview Answer:** "Complexity analysis measures how an algorithm's time and auxiliary space scale as input size $n$ grows, independent of hardware. We use Big-O for asymptotic upper bounds, Big-Omega for lower bounds, and Big-Theta for tight bounds. For divide-and-conquer recurrences like $T(n) = aT(n/b) + f(n)$, the Master Theorem compares the work at the leaves $n^{\log_b a}$ against the combine work $f(n)$ to determine whether leaves, levels, or the root dominates. Finally, amortized analysis—using aggregate, accounting, or potential methods—lets us prove a deterministic $O(1)$ cost per operation over a sequence even when occasional operations like dynamic array resizing cost $O(n)$."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Big-O, Big-Omega, and Big-Theta?</summary>

- **Concise Answer (2–5 sentences):** Big-O ($O$) gives an asymptotic upper bound, meaning the function grows no faster than the bound up to a constant factor. Big-Omega ($\Omega$) gives an asymptotic lower bound, meaning it grows at least as fast. Big-Theta ($\Theta$) is a tight bound that holds when a function is both $O(g(n))$ and $\Omega(g(n))$.
- **Go Deeper:** Think of $O$ as $\le$, $\Omega$ as $\ge$, and $\Theta$ as $=$ in asymptotic growth rates. In interviews, people often say "Big-O" casually when they actually mean a tight $\Theta$ bound.
- **Likely Follow-Up:** Can an algorithm have a Big-O bound that is not tight? Yes: binary search is $O(n)$ technically, because $\log n \le n$, even though $\Theta(\log n)$ is the tight bound.
- **Common Trap:** Equating Big-O with "worst-case" and Big-Omega with "best-case." Bounds and input cases are orthogonal concepts.
</details>

<details>
<summary>2. [Basic] What is the difference between Space Complexity and Auxiliary Space?</summary>

- **Concise Answer (2–5 sentences):** Space complexity is the total memory an algorithm uses, including both the input data and any extra memory it allocates. Auxiliary space is only the *extra* temporary memory used by the algorithm beyond the input itself. In interviews, "space complexity" usually refers to auxiliary space unless stated otherwise.
- **Go Deeper:** For example, Merge Sort on an array of size $n$ takes $O(n)$ auxiliary space for the temporary merge buffer, whereas Heap Sort sorts in-place using $O(1)$ auxiliary space, even though both hold an $O(n)$ input array.
- **Likely Follow-Up:** Does recursion stack space count toward auxiliary space? Yes—a recursive traversal of depth $h$ uses $O(h)$ auxiliary space.
- **Common Trap:** Claiming an in-place recursive algorithm like Quick Sort uses $O(1)$ space; its call stack uses $O(\log n)$ average and $O(n)$ worst-case auxiliary space.
</details>

<details>
<summary>3. [Basic] Why do we ignore constant factors in asymptotic analysis, and when do they still matter?</summary>

- **Concise Answer (2–5 sentences):** We ignore constant factors because they depend on hardware, compiler optimizations, and instruction sets, whereas asymptotic notation captures how growth scales as $n \to \infty$. However, constants matter enormously in practice for small-to-medium $n$, cache locality, and real-time latency budgets.
- **Go Deeper:** For $n = 16$, an $O(n^2)$ insertion sort with tight sequential memory access beats an $O(n \log n)$ merge sort that allocates temporary arrays. That is why hybrid sorts (Timsort, Introsort) switch to insertion sort below a small threshold.
- **Likely Follow-Up:** How do you compare two $O(n)$ algorithms in production? Benchmark them on realistic data sizes, checking cache misses, allocations, and branch mispredictions.
- **Common Trap:** Assuming $O(n)$ is always faster than $O(n \log n)$ for every input size $n$.
</details>

<details>
<summary>4. [Intermediate] Explain the Master Theorem and when it cannot be applied.</summary>

- **Concise Answer (2–5 sentences):** The Master Theorem solves recurrences of the form $T(n) = aT(n/b) + f(n)$ ($a \ge 1, b > 1$) by comparing the leaf work $n^{\log_b a}$ against the non-recursive work $f(n)$. Depending on which dominates—leaves (Case 1), all levels equally (Case 2), or the root (Case 3)—it yields a closed-form $\Theta$ bound. It cannot be applied when subproblems are unequal sizes, $a$ or $b$ is not constant, or $f(n)$ falls in the polynomial gap between cases without matching $\log^k n$.
- **Go Deeper:** Classic examples where Master Theorem fails include $T(n) = T(n-1) + n$ (subtractive, not divisive—gives $\Theta(n^2)$), $T(n) = T(n/3) + T(2n/3) + n$ (unequal splits—use Akra-Bazzi or recursion tree), and $T(n) = 2T(n/2) + n / \log n$ (falls between Case 1 and Case 2—gives $\Theta(n \log \log n)$).
- **Likely Follow-Up:** What do you use when the Master Theorem fails? A recursion tree to guess the bound, followed by the substitution method (induction) to prove it.
- **Common Trap:** Forgetting the regularity condition $a f(n/b) \le k f(n)$ in Case 3, or misidentifying $T(n) = 2T(n/2) + n \log n$ as Case 3 instead of Case 2 with $k=1$ (which gives $\Theta(n \log^2 n)$).
</details>

<details>
<summary>5. [Intermediate] How does amortized analysis differ from average-case analysis?</summary>

- **Concise Answer (2–5 sentences):** Average-case analysis computes the expected cost over a probability distribution of inputs or random choices. Amortized analysis makes no probabilistic assumptions; it guarantees that the *average cost per operation over any worst-case sequence of $n$ operations* is bounded. Thus, an amortized bound cannot be defeated by an adversarial input sequence.
- **Go Deeper:** In a dynamic array that doubles on overflow, an adversary knows exactly which insertions trigger resizing, yet over $n$ insertions the total cost is still $< 3n$, giving amortized $O(1)$. By contrast, randomized Quick Sort's $O(n \log n)$ is an *expected* bound over random pivot choices.
- **Likely Follow-Up:** What are the three standard methods for amortized analysis? Aggregate, Accounting (Banker's), and Potential methods.
- **Common Trap:** Saying "amortized $O(1)$ means every operation takes $O(1)$ most of the time." A single operation can still take $O(n)$—amortized only bounds the total over a sequence.
</details>

<details>
<summary>6. [Intermediate] Why does a dynamic array use geometric growth (e.g., $2\times$) instead of additive growth (e.g., $+100$)?</summary>

- **Concise Answer (2–5 sentences):** With additive growth by a constant $c$, resizing occurs every $c$ insertions, copying $c + 2c + 3c + \dots + n = \Theta(n^2/c)$ elements over $n$ insertions, which is $\Theta(n)$ amortized per insertion. With geometric growth by a factor $r > 1$ (like $2\times$ or $1.5\times$), copy sizes form a geometric series whose sum is $O(n)$, yielding $O(1)$ amortized per insertion.
- **Go Deeper:** Why do some implementations (like C++ MSVC `std::vector` or Java `ArrayList`) use $1.5\times$ instead of $2\times$? A growth factor $< 2$ (specifically $< \phi \approx 1.618$) allows previously freed memory blocks to be reused by future allocations, reducing memory fragmentation and peak memory waste.
- **Likely Follow-Up:** What happens if you also shrink the array when elements are deleted? If you halve capacity at 50% full, alternating insert/delete at the boundary causes $O(n)$ thrashing; shrinking at 25% full restores amortized $O(1)$.
- **Common Trap:** Thinking $+1000$ fixes the asymptotic complexity; any constant additive increment is still $\Theta(n)$ amortized per append.
</details>

<details>
<summary>7. [Advanced] Using the Potential Method, prove that a stack with `multipop(k)` has $O(1)$ amortized cost per operation.</summary>

- **Concise Answer (2–5 sentences):** Define the potential function $\Phi(D_i)$ as the number of elements currently in the stack ($\Phi(D_0) = 0$ and $\Phi(D_i) \ge 0$). A `push` has actual cost $1$ and increases $\Phi$ by $1$, so amortized cost is $1 + 1 = 2$. A `multipop(k)` pops $k' = \min(k, |D|)$ elements with actual cost $k'$ and decreases $\Phi$ by $k'$, so amortized cost is $k' + (-k') = 0$.
- **Go Deeper:** Because $\Phi(D_n) \ge \Phi(D_0) = 0$, the sum of amortized costs upper-bounds the sum of actual costs: $\sum c_i \le \sum \hat{c}_i \le 2n$. Every operation—even a `multipop(n)`—has $O(1)$ amortized cost.
- **Likely Follow-Up:** What if `push` had to double an underlying array too? You would combine the potential functions (e.g., $\Phi = 2 \cdot \text{size} - \text{capacity}$).
- **Common Trap:** Choosing a potential function that can become negative, which breaks the telescoping upper-bound guarantee $\sum \hat{c}_i \ge \sum c_i$.
</details>

<details>
<summary>8. [Advanced] What is the time complexity of $\sum_{i=1}^{n} \frac{n}{i}$ and where does it appear in DSA?</summary>

- **Concise Answer (2–5 sentences):** The sum $\sum_{i=1}^{n} \frac{n}{i} = n \sum_{i=1}^{n} \frac{1}{i} = n H_n$, where $H_n$ is the $n$-th harmonic number, which is $\Theta(\ln n)$. Therefore, the total complexity is $\Theta(n \log n)$.
- **Go Deeper:** This harmonic series appears in the Sieve of Eratosthenes (without optimization: $\sum_{i=2}^n n/i = \Theta(n \log n)$, and over primes it is $\Theta(n \log \log n)$), in iterating over all multiples of $i$ up to $n$, and in the expected number of comparisons of Randomized Quick Sort.
- **Likely Follow-Up:** Why is $\sum_{i=1}^n 1/i = \Theta(\log n)$? By bounding the discrete sum above and below with the integral $\int_1^n \frac{1}{x}\,dx = \ln n$.
- **Common Trap:** Guessing $\Theta(n^2)$ because there is a nested loop, missing that the inner loop steps by $i$ rather than $1$.
</details>

## 13. Practice Problems with Solutions
1. **Determine the tight bound of $T(n) = 2T(n/2) + n \log n$.**
   - *Solution:* $a=2, b=2 \implies n^{\log_2 2} = n$. Here $f(n) = n \log^1 n$, which matches Master Theorem Case 2 with $k=1$. Thus $T(n) = \Theta(n \log^2 n)$.
2. **Determine the time complexity of a loop where `i` starts at `1` and doubles (`i *= 2`) until `n`, and an inner loop runs `i` times.**
   - *Solution:* Total work is $1 + 2 + 4 + \dots + 2^{\lfloor \log_2 n \rfloor} < 2n = \Theta(n)$. Even though the outer loop runs $\log n$ times and the inner loop can reach $n$, the geometric sum is dominated by the final iteration, giving $\Theta(n)$.
3. **Solve $T(n) = T(n-1) + \frac{1}{n}$.**
   - *Solution:* Unrolling gives $T(n) = T(0) + \sum_{k=1}^n \frac{1}{k} = \Theta(\log n)$.

## 14. Further Reading
- [MIT OpenCourseWare 6.006: Asymptotic Notation & Recurrences](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
- [CLRS (Cormen et al.) — Introduction to Algorithms, Ch. 3, 4, 17](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/)
- [Big-O Cheat Sheet (Complexity Reference)](https://www.bigocheatsheet.com/)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Arrays, Strings & Linked Lists](./01-arrays-strings-linked-lists.md)
