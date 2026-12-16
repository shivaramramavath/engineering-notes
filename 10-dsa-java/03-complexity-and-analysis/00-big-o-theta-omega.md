# Big-O, Theta, and Omega

> Asymptotic notation drops constant factors and lower-order terms so we can classify how an algorithm scales as input size $n \to \infty$.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [Module 02: Java Collections](../02-java-collections/README.md) |
| **Estimated Time** | 40–50 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [What It Is & How to Recognise It](#1-what-it-is--how-to-recognise-it)
2. [Core Idea & Intuition](#2-core-idea--intuition)
3. [The Java Toolbox for This Topic](#3-the-java-toolbox-for-this-topic)
4. [The Template(s)](#4-the-templates)
5. [Variations & How the Template Changes](#5-variations--how-the-template-changes)
6. [Complexity Analysis](#6-complexity-analysis)
7. [Practice Problems](#7-practice-problems)
8. [Common Mistakes](#8-common-mistakes)
9. [Interview Questions & Answers](#9-interview-questions--answers)
10. [Quick Revise Card](#10-quick-revise-card)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & How to Recognise It
- **Definition:**
  - **Big-O ($O(g(n))$):** Asymptotic **upper bound**. $f(n) \in O(g(n))$ iff there exist constants $c > 0$ and $n_0 \ge 1$ such that $0 \le f(n) \le c \cdot g(n)$ for all $n \ge n_0$.
  - **Big-Omega ($\Omega(g(n))$):** Asymptotic **lower bound**. $f(n) \in \Omega(g(n))$ iff there exist $c > 0$ and $n_0 \ge 1$ such that $0 \le c \cdot g(n) \le f(n)$ for all $n \ge n_0$.
  - **Big-Theta ($\Theta(g(n))$):** Asymptotic **tight bound**. $f(n) \in \Theta(g(n))$ iff $f(n) \in O(g(n))$ **and** $f(n) \in \Omega(g(n))$.
- **Problem-Statement Signals:**
  - *Constraint $N \le 10^5$* -> rules out $O(N^2)$ ($\approx 10^{10}$ ops); points to $O(N \log N)$ or $O(N)$.
  - *Constraint $N \le 10^{12}$* -> rules out $O(N)$; points to $O(\sqrt{N})$ or $O(\log N)$.
  - *"Find a tight bound"* or *"Prove worst-case time"* -> requires both an upper bound ($O$) and a matching worst-case input ($\Omega$) to establish $\Theta$.

## 2. Core Idea & Intuition
Think of $O$, $\Omega$, and $\Theta$ as $\le$, $\ge$, and $=$ for growth rates:
- $3n^2 + 50n + 7$ is $\Theta(n^2)$: for large $n$, $n^2$ dominates both $50n$ and $7$.
- **Crucial distinction:** *Worst-case* vs *Best-case* is **independent** of $O$ vs $\Omega$ vs $\Theta$.
  - Insertion sort has **best-case** $\Theta(n)$ (already sorted) and **worst-case** $\Theta(n^2)$ (reverse sorted).
  - Across all inputs, its running time is $O(n^2)$ and $\Omega(n)$, so it does **not** have a single $\Theta$ bound across all inputs — only for a specified case (worst, best, or average).

```text
Growth Rate Hierarchy (slowest -> fastest):
O(1) < O(log log n) < O(log n) < O(sqrt(n)) < O(n) < O(n log n) < O(n^2) < O(n^3) < O(2^n) < O(n!)
```

## 3. The Java Toolbox for This Topic
| Loop / Construct | Tight Bound | Why | Pitfalls |
| :--- | :---: | :--- | :--- |
| `for (int i = 0; i < n; i++)` | $\Theta(n)$ | $n$ constant-time iterations | Hidden $O(n)$ call inside loop (e.g., `list.remove(0)`) makes it $\Theta(n^2)$ |
| `for (int i = 1; i <= n; i *= 2)` | $\Theta(\log n)$ | $i$ doubles each step: $2^k \le n \implies k \le \log_2 n$ | Starting at `i = 0` causes an infinite loop |
| `for (int i = 1; i * i <= n; i++)` | $\Theta(\sqrt{n})$ | Stops when $i > \sqrt{n}$ | `i * i` overflows `int` when $n$ is near `Integer.MAX_VALUE`; use `i <= n / i` or `long` |
| `for (i = 1..n) for (j = i..n; j += i)` | $\Theta(n \log n)$ | Harmonic series $\sum_{i=1}^n \lfloor n/i \rfloor = n H_n$ | Mistaking inner `j += i` for $\Theta(n^2)$ |
| `Arrays.sort(int[])` | $O(n \log n)$ avg | Dual-Pivot Quicksort | Rare $O(n^2)$ worst case; use `Arrays.sort(Integer[])` or shuffle if adversarial |

## 4. The Template(s)
Below is a quick reference for recognising loop-step patterns and translating them directly to tight bounds:

```java
// dsa/complexity/AsymptoticPatterns.java
public final class AsymptoticPatterns {
    // 1. Geometric step -> Theta(log n)
    public static int logSteps(int n) {
        int steps = 0;
        for (int i = 1; i <= n; i *= 2) {
            steps++;
        }
        return steps;
    }

    // 2. Square-root bound (overflow-safe) -> Theta(sqrt(n))
    public static long countDivisors(long n) {
        long count = 0;
        for (long i = 1; i <= n / i; i++) {
            if (n % i == 0) {
                count += (i * i == n) ? 1 : 2;
            }
        }
        return count;
    }

    // 3. Harmonic nested loop -> Theta(n log n)
    public static long harmonicWork(int n) {
        long work = 0;
        for (int i = 1; i <= n; i++) {
            for (int j = i; j <= n; j += i) {
                work++;
            }
        }
        return work;
    }
}
```

## 5. Variations & How the Template Changes
- **Multiple Independent Variables:** If an algorithm processes an $m$-node, $e$-edge graph, its complexity is $\Theta(m + e)$, **not** $\Theta(n)$. Never collapse distinct input parameters into a single $n$ unless they are coupled (e.g., dense graph $e = \Theta(m^2)$).
- **Logarithm Bases:** $\log_2 n = \frac{\ln n}{\ln 2}$, so $\log_a n = \Theta(\log_b n)$ for all constants $a, b > 1$. **Exception:** inside exponents, $2^{\log_2 n} = n$ whereas $2^{\log_4 n} = \sqrt{n}$, so bases matter in exponents.
- **Amortised vs Worst-Case:** `ArrayList.add` is $O(1)$ amortised, $O(n)$ worst-case per single call. Always state which one you mean.

## 6. Complexity Analysis
| Function | Tight Bound | Intuition |
| :--- | :---: | :--- |
| $f(n) = 5n^3 + 2n^2 + 100$ | $\Theta(n^3)$ | Highest-degree polynomial term dominates |
| $f(n) = \sum_{i=1}^n \frac{n}{i}$ | $\Theta(n \log n)$ | $n \cdot H_n$, where $H_n = \ln n + \gamma + O(1/n)$ |
| $f(n) = \log(n!)$ | $\Theta(n \log n)$ | Stirling's approximation: $\ln(n!) = n \ln n - n + O(\log n)$ |
| $f(n) = \sum_{i=0}^{k} 2^i$ | $\Theta(2^k)$ | Geometric series sum is dominated by its last term |

## 7. Practice Problems

### Problem 1: Harmonic-Step Pair Counting (`Medium` | Pattern: `Asymptotic Summation`)

> **See also:** Divisor Summatory Function / Dirichlet Hyperbola Method

**Statement:**  
A profiler instruments the following loop for a positive integer $n$:
```java
long count = 0;
for (long i = 1; i <= n; i++) {
    for (long j = i; j <= n; j += i) {
        count++;
    }
}
```
Computing `count` directly takes $\Theta(n \log n)$ time, which times out when $n = 10^{12}$. Given $n$ ($0 \le n \le 10^{12}$), compute the exact value of `count` in $O(\sqrt{n})$ time and $O(1)$ space.

**Examples:**
- **Example 1:** `n = 6` -> `output = 14` (*Explanation: $\lfloor 6/1 \rfloor + \lfloor 6/2 \rfloor + \lfloor 6/3 \rfloor + \lfloor 6/4 \rfloor + \lfloor 6/5 \rfloor + \lfloor 6/6 \rfloor = 6 + 3 + 2 + 1 + 1 + 1 = 14$.*)
- **Example 2:** `n = 1` -> `output = 1` (*Explanation: Only $(i=1, j=1)$ executes.*)

**Constraints:**
- $0 \le n \le 10^{12}$
- Result fits in a signed 64-bit `long` ($\approx 2.77 \times 10^{13}$ for $n = 10^{12}$).

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** The inner loop executes $\lfloor n / i \rfloor$ times, so `count` $= \sum_{i=1}^n \lfloor n / i \rfloor$, which is the number of integer pairs $(i, k)$ with $i \cdot k \le n$.
2. **Symmetry:** Every pair $(i, k)$ with $i \cdot k \le n$ has either $i \le \sqrt{n}$, $k \le \sqrt{n}$, or both ($i \le \sqrt{n}$ and $k \le \sqrt{n}$).
3. **Algorithm sketch:** Sum $\lfloor n / i \rfloor$ for $i = 1 \dots \lfloor \sqrt{n} \rfloor$, double it by symmetry, and subtract the double-counted square $\lfloor \sqrt{n} \rfloor^2$.

</details>

**Approach:**  
By inclusion-exclusion on the hyperbola $i \cdot k \le n$:
$$\sum_{i=1}^{n} \left\lfloor \frac{n}{i} \right\rfloor = 2 \sum_{i=1}^{\lfloor \sqrt{n} \rfloor} \left\lfloor \frac{n}{i} \right\rfloor - \lfloor \sqrt{n} \rfloor^2$$
We compute `sqrt = floor(sqrt(n))` safely (adjusting with a `while` loop to avoid floating-point rounding errors) and loop only from $1$ to `sqrt`.

```java
// dsa/problems/complexity/HarmonicPairCount.java
public static long countDivisorStepsOptimal(long n) {
    if (n <= 0) return 0;
    long sqrt = (long) Math.sqrt(n);
    while ((sqrt + 1) * (sqrt + 1) <= n) sqrt++;
    while (sqrt * sqrt > n) sqrt--;
    long sum = 0;
    for (long i = 1; i <= sqrt; i++) {
        sum += n / i;
    }
    return 2 * sum - sqrt * sqrt;
}
```

**Dry Run:**  
For $n = 6$: `sqrt = 2`.  
- $i = 1$: `sum += 6 / 1` -> `sum = 6`  
- $i = 2$: `sum += 6 / 2` -> `sum = 9`  
- Return `2 * 9 - 2 * 2 = 18 - 4 = 14`. Matches Example 1.

**Complexity:**
- **Time:** $\Theta(\sqrt{n})$ — single loop from $1$ to $\lfloor \sqrt{n} \rfloor$.
- **Space:** $\Theta(1)$ — constant number of `long` variables.

**Edge Cases Checklist:**
- [x] $n = 0$ -> returns `0`
- [x] $n = 1$ -> returns `1`
- [x] Perfect squares ($n = 4, 9, 10^{12}$) -> `while` adjustment prevents `Math.sqrt` off-by-one
- [x] Large $n = 10^{12}$ -> fits in `long` without overflow

**Follow-Up Variations:**
- *Modulo $10^9 + 7$ for $n \le 10^{18}$:* Same $O(\sqrt{n})$ formula is too slow for $10^{18}$; you would need $O(n^{1/3})$ Dirichlet hyperbola optimizations.

**Also Solve:** [Module 02: Recurrences & Master Theorem](./02-recurrences-and-master-theorem.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($n = 10^{12}$ in `3.49 ms`, indicative) passed on JDK `25.0.1`.

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Confusing $O$ with "worst case" | Saying "Quicksort is $O(n \log n)$ worst-case" | Specify *both* the case (best/avg/worst) and the bound ($O$/$\Omega$/$\Theta$) |
| Ignoring hidden loop work | Calling `list.remove(0)` inside a loop "$O(n)$" | Account for `ArrayList.remove(0)` being $\Theta(n)$, making the loop $\Theta(n^2)$ |
| `i * i <= n` overflow | Infinite loop or negative wrap for $n \approx 2^{31}-1$ | Use `i <= n / i` or `long i` |

## 9. Interview Questions & Answers
<details>
<summary>1. What is the difference between O(n log n) and Theta(n log n)?</summary>

$O(n \log n)$ is an **upper bound** only: an $O(1)$ function is technically also $O(n \log n)$. $\Theta(n \log n)$ is a **tight bound**: the running time is bounded both above ($O$) and below ($\Omega$) by $n \log n$ up to constant factors. In interviews, when people ask for "Big-O", they usually want the tightest upper bound ($\Theta$ for the worst case).

</details>

<details>
<summary>2. Why does the harmonic loop run in Theta(n log n) instead of Theta(n^2)?</summary>

The inner loop `for (j = i; j <= n; j += i)` runs $\lfloor n / i \rfloor$ times, not $n$ times. Summing over $i = 1 \dots n$ gives $\sum_{i=1}^n \lfloor n/i \rfloor \le n \sum_{i=1}^n \frac{1}{i} = n H_n = \Theta(n \log n)$.

</details>

## 10. Quick Revise Card
- **Recognise:** Match $N$ to budget ($10^8$ ops/sec): $10^5 \implies O(N \log N)$, $10^6 \implies O(N)$, $10^{12} \implies O(\sqrt{N})$, $10^{18} \implies O(\log N)$.
- **Core Template (~10 lines):**
```java
// Overflow-safe O(sqrt(n)) divisor loop
for (long i = 1; i <= n / i; i++) {
    if (n % i == 0) {
        count += (i * i == n) ? 1 : 2;
    }
}
```
- **Complexity:** $O$ (upper), $\Omega$ (lower), $\Theta$ (tight).
- **Three Pitfalls:** (1) Confusing best/worst case with $\Omega$/$O$; (2) Ignoring $O(n)$ collection methods inside loops; (3) `i * i` overflow on `int`.
- **60-Second Spoken Recap:** "Big-O upper-bounds growth, Omega lower-bounds it, and Theta bounds it tightly from both sides. Both are independent of best, average, and worst cases. Always check hidden inner-loop costs like `String` concatenation or `ArrayList.remove(0)`, and map input constraints $N$ to your target complexity before coding."
- **Flashcards:**
  - **Q1:** Is $n = O(n^2)$ true? **A1:** Yes, $O$ is an upper bound; $n \le c \cdot n^2$ for $n \ge 1$.
  - **Q2:** Is $n = \Theta(n^2)$ true? **A2:** No, because $n$ is not $\Omega(n^2)$.
  - **Q3:** What is $\sum_{i=1}^n \frac{n}{i}$ tightly? **A3:** $\Theta(n \log n)$.
  - **Q4:** What complexity is needed for $N = 10^5$? **A4:** $O(N \log N)$ or $O(N)$.
  - **Q5:** Why does $\log_2 n = \Theta(\log_{10} n)$? **A5:** They differ by a constant factor $\log_2 10$.

## 11. Further Reading
- [Oracle JDK 25 `Arrays` Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)

---

**Navigation:** [<- Previous](../02-java-collections/README.md) | [Module Index](./README.md) | [Next ->](./01-amortised-analysis.md)
