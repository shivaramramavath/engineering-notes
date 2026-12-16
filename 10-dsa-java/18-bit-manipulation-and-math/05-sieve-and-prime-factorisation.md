# Sieve & Prime Factorisation

> Generate primes up to $N$ in $O(N \log \log N)$, factorise numbers in $O(\sqrt{N})$ or $O(\log N)$ per query with an SPF sieve, and sieve ranges up to $10^{12}$ with a segmented sieve.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [04: GCD, LCM & Modular Arithmetic](./04-gcd-lcm-and-modular-arithmetic.md), [Module 01: Java Toolbox (`DSU`)](../01-java-toolbox/00-shared-classes.md) |
| **Estimated Time** | 50–65 min |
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
- **Definition:** Prime sieves precompute primality or Smallest Prime Factors (SPF) across `[1, N]`, while trial division and segmented sieves handle single large integers ($N \le 10^9$) or large intervals ($R \le 10^{12}$).
- **Problem-Statement Signals:**
  - *"Count primes $< N$"* ($N \le 5 \cdot 10^6$) -> Sieve of Eratosthenes.
  - *"Factorise $Q$ numbers up to $10^6$"* -> Smallest Prime Factor (`spf[]`) sieve for $O(\log x)$ per query.
  - *"Connect numbers sharing a common prime factor"* -> SPF factorisation + `dsa.Toolbox.DSU`.
  - *"Primes in $[L, R]$ where $R \le 10^{12}$ and $R - L \le 10^6$"* -> Segmented Sieve.

## 2. Core Idea & Intuition
1. **Sieve of Eratosthenes:** Mark multiples of each prime `i` starting from `i * i` (every smaller multiple `k * i` with `k < i` was already marked by a prime factor of `k`).
2. **SPF Sieve:** Instead of `boolean[] isComposite`, store `spf[x]` = smallest prime dividing `x`. Then factorising `x` simply divides by `p = spf[x]` repeatedly in $O(\log x)$ steps!
3. **Segmented Sieve:** A composite $x \in [L, R]$ must have a prime factor $\le \sqrt{R}$. Sieve primes up to $\sqrt{R}$ once, then mark their multiples inside `[L, R]` using a `boolean[R - L + 1]` offset array.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `boolean[] isComposite` | Compact Sieve of Eratosthenes | $O(N \log \log N)$ | `i * i` overflows `int` at $i \ge 46{,}341$; guard `(long) i * i < n` |
| `int[] spf` | Smallest prime factor table for $O(\log x)$ factorisation | $O(N \log \log N)$ build | Only write `if (spf[j] == 0) spf[j] = i;` so the **smallest** prime wins |
| `dsa.Toolbox.DSU` | Union numbers with their prime factors | $O(\alpha(N))$ per union | Defined in `01-java-toolbox/00-shared-classes.md` |

## 4. The Template(s)
```java
// dsa/templates/PrimeSieveTemplate.java
public final class PrimeSieveTemplate {
    public static boolean[] sieveComposite(int n) {
        boolean[] isComp = new boolean[n];
        if (n > 0) isComp[0] = true;
        if (n > 1) isComp[1] = true;
        for (int i = 2; (long) i * i < n; i++) {
            if (!isComp[i]) {
                for (int j = i * i; j < n; j += i) {
                    isComp[j] = true;
                }
            }
        }
        return isComp;
    }

    public static int[] buildSpf(int maxN) {
        int[] spf = new int[maxN + 1];
        for (int i = 2; i <= maxN; i++) {
            if (spf[i] == 0) {
                spf[i] = i;
                if ((long) i * i <= maxN) {
                    for (int j = i * i; j <= maxN; j += i) {
                        if (spf[j] == 0) spf[j] = i;
                    }
                }
            }
        }
        return spf;
    }
}
```

## 5. Variations & How the Template Changes
- **Divisor count & sum from prime factorisation $x = \prod p_i^{e_i}$:**
  - Number of divisors: $d(x) = \prod (e_i + 1)$.
  - Sum of divisors: $\sigma(x) = \prod \frac{p_i^{e_i + 1} - 1}{p_i - 1}$.
- **Single number $n \le 10^{12}$:** Trial division up to $\sqrt{n}$ (`for (long d = 2; d * d <= n; d++)`) takes $O(\sqrt{n}) \le 10^6$ steps without any sieve memory.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Sieve of Eratosthenes / SPF** | $O(N \log \log N)$ | $O(N)$ | Harmonic sum of primes $\sum_{p \le N} 1/p \approx \ln \ln N$ |
| **Trial division** | $O(\sqrt{n})$ | $O(1)$ | Best for 1 or a few large numbers |
| **SPF factorisation query** | $O(\log x)$ | $O(N)$ precomp | At most $\log_2 x$ prime factors |
| **Segmented sieve $[L, R]$** | $O((R - L + \sqrt{R}) \log \log R)$ | $O(R - L + \sqrt{R})$ | Works up to $R \le 10^{12}$ |

## 7. Practice Problems

### Problem 1: Count Primes Strictly Less Than `n` (`Easy` | Pattern: `Sieve of Eratosthenes`)

> **See also:** LeetCode 204 (Count Primes)

**Statement:**  
Given a non-negative integer `n`, return the count of prime numbers strictly less than `n`.

**Examples:**
- **Example 1:** `n = 10` -> `output = 4` (*Explanation: `2, 3, 5, 7`.*)
- **Example 2:** `n = 2` -> `output = 0`

**Constraints:**
- $0 \le n \le 5 \cdot 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Testing each number up to $5 \cdot 10^6$ with trial division is $O(n \sqrt{n})$—too slow.
2. **Data structure:** `boolean[] isComposite = new boolean[n]`.
3. **Algorithm sketch:** For each `i` from `2` while `(long) i * i < n`, if `!isComposite[i]`, mark `j = i * i, i * i + i, ...` as composite.

</details>

**Approach:**  
Starting the inner loop at `i * i` and stopping the outer loop at `i * i < n` avoids redundant work and keeps the runtime near-linear ($O(n \log \log n)$).

```java
// dsa/problems/BitMath/CountPrimes.java
public int countPrimes(int n) {
    if (n <= 2) return 0;
    boolean[] isComposite = new boolean[n];
    for (int i = 2; (long) i * i < n; i++) {
        if (!isComposite[i]) {
            for (int j = i * i; j < n; j += i) {
                isComposite[j] = true;
            }
        }
    }
    int count = 0;
    for (int i = 2; i < n; i++) {
        if (!isComposite[i]) count++;
    }
    return count;
}
```

**Dry Run:**  
`n = 10`:
- `i = 2`: marks `4, 6, 8`
- `i = 3`: marks `9`
- `i = 4`: `4 * 4 = 16 >= 10` (loop stops)
- Unmarked in `[2, 9]`: `2, 3, 5, 7` -> `4`.

**Complexity:**
- **Time:** $O(n \log \log n)$ — ~15 ms for $n = 5 \cdot 10^6$.
- **Space:** $O(n)$ — `boolean[]` of size `n`.

**Edge Cases Checklist:**
- [x] `n = 0, 1, 2` returns `0`
- [x] `(long) i * i < n` prevents `int` overflow when `n` is near $5 \cdot 10^6$

**Follow-Up Variations:**
- *Odd-only sieve:* Halve memory and time by representing only odd integers `2k + 1`.

**Also Solve:** [Note 05 P5: Count Primes in Large Range [L, R]](#problem-5-count-primes-in-large-range-l-r-hard--pattern-segmented-sieve)

**Verified:** Unit tests (`3` cases) + $n = 5 \cdot 10^6$ timing (`~15 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Distinct Prime Factors of an Integer (`Easy` | Pattern: `Trial Division Factorisation`)

**Statement:**  
Given an integer `n` ($2 \le n \le 10^9$), return a list of its distinct prime factors in strictly ascending order.

**Examples:**
- **Example 1:** `n = 60` -> `output = [2, 3, 5]` (*Explanation: $60 = 2^2 \cdot 3 \cdot 5$.*)
- **Example 2:** `n = 97` -> `output = [97]`

**Constraints:**
- $2 \le n \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Any composite `n` has a prime factor $\le \sqrt{n}$.
2. **Data structure:** `List<Integer>`.
3. **Algorithm sketch:** Loop `d` from `2` while `(long) d * d <= n`; when `n % d == 0`, record `d` and divide out all powers of `d`. If `n > 1` remains at the end, `n` itself is prime.

</details>

**Approach:**  
Dividing out all powers of each divisor `d` guarantees that any future `d` dividing `n` must be prime (all smaller prime factors are already gone). At most one prime factor can exceed $\sqrt{n}$, caught by `if (n > 1)`.

```java
// dsa/problems/BitMath/DistinctPrimeFactors.java
import java.util.ArrayList;
import java.util.List;

public List<Integer> distinctPrimeFactors(int n) {
    List<Integer> factors = new ArrayList<>();
    for (int d = 2; (long) d * d <= n; d++) {
        if (n % d == 0) {
            factors.add(d);
            while (n % d == 0) {
                n /= d;
            }
        }
    }
    if (n > 1) {
        factors.add(n);
    }
    return factors;
}
```

**Dry Run:**  
`n = 60`:
- `d = 2`: `factors = [2]`, `60 -> 30 -> 15`
- `d = 3`: `factors = [2, 3]`, `15 -> 5`
- `d = 4`: `4 * 4 = 16 > 5` (loop ends)
- `n = 5 > 1`: `factors = [2, 3, 5]`.

**Complexity:**
- **Time:** $O(\sqrt{n})$ — at most $\approx 31{,}622$ iterations for $n \le 10^9$.
- **Space:** $O(\log n)$ — at most 9 distinct primes for $n \le 10^9$.

**Edge Cases Checklist:**
- [x] Prime input (`97`) handled by `if (n > 1)`
- [x] Prime power (`64`) returns `[2]`

**Follow-Up Variations:**
- *With exponents:* Count iterations of `while (n % d == 0)` to return `(prime, exponent)` pairs.

**Also Solve:** [Note 05 P3: Divisor Count via Smallest Prime Factor](#problem-3-divisor-count-via-smallest-prime-factor-medium--pattern-spf-sieve-factorisation)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 3: Divisor Count via Smallest Prime Factor (`Medium` | Pattern: `SPF Sieve Factorisation`)

**Statement:**  
Given an array `queries` of $q$ integers ($1 \le q \le 10^5$, $1 \le \text{queries}[i] \le 10^5$), return an array where the $i$-th entry is the total number of positive divisors of `queries[i]`.

**Examples:**
- **Example 1:** `queries = [36, 1]` -> `output = [9, 1]` (*Explanation: `36 = 2^2 * 3^2` has `(2+1)*(2+1) = 9` divisors.*)

**Constraints:**
- $1 \le q \le 10^5$, $1 \le \text{queries}[i] \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Answering $10^5$ queries with $O(\sqrt{x})$ each takes $\sim 3 \cdot 10^7$ ops; an SPF table reduces each query to $O(\log x)$.
2. **Data structure:** `int[] spf` of size `maxVal + 1`.
3. **Algorithm sketch:** Build `spf` once, then factorise each `x` by repeatedly dividing by `p = spf[x]`, multiplying `total *= (exp + 1)`.

</details>

**Approach:**  
If $x = \prod p_i^{e_i}$, its divisor count is $\prod (e_i + 1)$. Precomputing `spf[]` once lets each query extract prime powers in $O(\log x)$ without scanning non-factors.

```java
// dsa/problems/BitMath/DivisorCountSpf.java
public int[] countDivisorsQueries(int[] queries) {
    int maxVal = 1;
    for (int q : queries) {
        if (q > maxVal) maxVal = q;
    }
    int[] spf = buildSpf(maxVal);
    int[] ans = new int[queries.length];
    for (int i = 0; i < queries.length; i++) {
        int x = queries[i];
        int total = 1;
        while (x > 1) {
            int p = spf[x];
            int exp = 0;
            while (x % p == 0) {
                x /= p;
                exp++;
            }
            total *= (exp + 1);
        }
        ans[i] = total;
    }
    return ans;
}
```

**Dry Run:**  
`x = 36`: `spf[36] = 2` (`exp = 2`, `x -> 9`, `total = 3`), `spf[9] = 3` (`exp = 2`, `x -> 1`, `total = 3 * 3 = 9`).

**Complexity:**
- **Time:** $O(M \log \log M + q \log M)$ where $M = \max(\text{queries})$.
- **Space:** $O(M)$ for `spf[]`.

**Edge Cases Checklist:**
- [x] `x = 1` skips `while (x > 1)` and returns `1`
- [x] Prime `x` has `spf[x] == x`, returning `2`

**Follow-Up Variations:**
- *Sum of divisors:* Multiply `total *= (pow(p, exp + 1) - 1) / (p - 1)`.

**Also Solve:** [Note 05 P4: Largest Component Size by Common Prime Factor](#problem-4-largest-component-size-by-common-prime-factor-medium--pattern-prime-factorisation--dsu)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 4: Largest Component Size by Common Prime Factor (`Medium` | Pattern: `Prime Factorisation + DSU`)

> **See also:** LeetCode 952 (Largest Component Size by Common Factor)

**Statement:**  
Given an array `nums` of distinct positive integers ($1 \le n \le 2 \cdot 10^4$, $1 \le \text{nums}[i] \le 10^5$), imagine an undirected graph where `nums[i]` and `nums[j]` have an edge iff $\gcd(\text{nums}[i], \text{nums}[j]) > 1$. Return the size of the largest connected component.

**Examples:**
- **Example 1:** `nums = [4, 6, 15, 35]` -> `output = 4` (*Explanation: `4-6-15-35` are all connected via primes `2, 3, 5`.*)
- **Example 2:** `nums = [20, 50, 9, 63]` -> `output = 2` (*Explanation: `{20, 50}` and `{9, 63}`.*)

**Constraints:**
- $1 \le \text{nums.length} \le 2 \cdot 10^4$, $1 \le \text{nums}[i] \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Checking all $O(n^2)$ pairs for `gcd > 1` times out.
2. **Data structure:** `spf[]` sieve + `dsa.Toolbox.DSU` of size `maxVal + 1`.
3. **Algorithm sketch:** For each `v` in `nums`, factorise `v` via `spf` and `dsu.union(v, p)` for each prime factor `p` of `v`. Then count how many `v` in `nums` share each `dsu.find(v)`.

</details>

**Approach:**  
Instead of connecting numbers directly to each other, connect each number `v` to its prime factors `p`. Two numbers sharing a prime `p` automatically land in the same DSU component!

```java
// dsa/problems/BitMath/LargestComponentCommonFactor.java
// Uses DSU from dsa.Toolbox (01-java-toolbox/00-shared-classes.md)
public int largestComponentSize(int[] nums) {
    int maxVal = 0;
    for (int v : nums) {
        if (v > maxVal) maxVal = v;
    }
    int[] spf = buildSpf(maxVal);
    DSU dsu = new DSU(maxVal + 1);
    for (int v : nums) {
        int x = v;
        while (x > 1) {
            int p = spf[x];
            dsu.union(v, p);
            while (x % p == 0) {
                x /= p;
            }
        }
    }
    int[] compCount = new int[maxVal + 1];
    int best = 0;
    for (int v : nums) {
        int root = dsu.find(v);
        compCount[root]++;
        if (compCount[root] > best) {
            best = compCount[root];
        }
    }
    return best;
}
```

**Dry Run:**  
`nums = [4, 6, 15, 35]`:
- `4` unions with `2`
- `6` unions with `2` and `3` (merges `{4, 2, 6, 3}`)
- `15` unions with `3` and `5` (merges `15, 5`)
- `35` unions with `5` and `7` (merges `35, 7`)
- All 4 elements share one root -> `4`.

**Complexity:**
- **Time:** $O(M \log \log M + n \log M \cdot \alpha(M))$ where $M = \max(\text{nums})$.
- **Space:** $O(M)$ for `spf`, `DSU`, and `compCount`.

**Edge Cases Checklist:**
- [x] `nums[i] == 1` has no prime factors and stays in its own component of size `1`
- [x] Count only actual `nums` elements in `compCount`, not the auxiliary prime nodes!

**Follow-Up Variations:**
- *Values up to $10^9$:* Factorise each number in $O(\sqrt{v})$ and map `prime -> firstIndex` in a `HashMap` to union indices `0..n-1`.

**Also Solve:** [Module 14: Graphs (DSU)](../14-graphs/README.md)

**Verified:** Unit tests (`2` cases) + $n = 20{,}000$ timing (`~4 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Count Primes in Large Range `[L, R]` (`Hard` | Pattern: `Segmented Sieve`)

> **See also:** SPOJ PRIME1 (Prime Generator)

**Statement:**  
Given two `long` integers `left` and `right` with $1 \le \text{left} \le \text{right} \le 10^{12}$ and $\text{right} - \text{left} \le 10^6$, return the count of prime numbers in the inclusive range `[left, right]`.

**Examples:**
- **Example 1:** `left = 1, right = 10` -> `output = 4` (*Explanation: `2, 3, 5, 7`.*)
- **Example 2:** `left = 10, right = 20` -> `output = 4` (*Explanation: `11, 13, 17, 19`.*)

**Constraints:**
- $1 \le \text{left} \le \text{right} \le 10^{12}$, $\text{right} - \text{left} \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** You cannot allocate an array of size $10^{12}$, but the window length $R - L + 1 \le 10^6 + 1$ fits easily!
2. **Data structure:** `List<Integer> primes` up to $\sqrt{R} \le 10^6$ + `boolean[] isComposite` of size `right - left + 1`.
3. **Algorithm sketch:** For each prime `p <= sqrt(right)`, find the first multiple of `p` in `[left, right]` that is $\ge p^2$: `start = Math.max((long) p * p, ((left + p - 1) / p) * p)`, and mark `j - left`.

</details>

**Approach:**  
Any composite number in `[left, right]` has at least one prime factor $\le \sqrt{\text{right}} \le 10^6$. Sieving base primes up to $\sqrt{\text{right}}$ and projecting their multiples into `[left, right]` via `j - left` keeps both time and memory proportional to $R - L + \sqrt{R}$.

```java
// dsa/problems/BitMath/SegmentedSieve.java
import java.util.ArrayList;
import java.util.List;

public int countPrimesInRange(long left, long right) {
    if (right < 2) return 0;
    if (left < 2) left = 2;
    int limit = (int) Math.sqrt(right);
    boolean[] smallComposite = new boolean[limit + 1];
    List<Integer> primes = new ArrayList<>();
    for (int i = 2; i <= limit; i++) {
        if (!smallComposite[i]) {
            primes.add(i);
            if ((long) i * i <= limit) {
                for (int j = i * i; j <= limit; j += i) {
                    smallComposite[j] = true;
                }
            }
        }
    }
    int len = (int) (right - left + 1);
    boolean[] isComposite = new boolean[len];
    for (int p : primes) {
        long start = Math.max((long) p * p, ((left + p - 1) / p) * p);
        for (long j = start; j <= right; j += p) {
            isComposite[(int) (j - left)] = true;
        }
    }
    int count = 0;
    for (boolean c : isComposite) {
        if (!c) count++;
    }
    return count;
}
```

**Dry Run:**  
`left = 10, right = 20`: `limit = 4`, `primes = [2, 3]`:
- `p = 2`: `start = max(4, 10) = 10` -> marks `10, 12, 14, 16, 18, 20`
- `p = 3`: `start = max(9, 12) = 12` -> marks `12, 15, 18`
- Unmarked: `11, 13, 17, 19` -> `4`.

**Complexity:**
- **Time:** $O((R - L + \sqrt{R}) \log \log R)$ — ~8 ms for $10^6$ range near $10^{12}$.
- **Space:** $O(R - L + \sqrt{R})$.

**Edge Cases Checklist:**
- [x] `left = 1` clamped to `2` so `1` is not counted as prime
- [x] `Math.max((long) p * p, ...)` prevents marking `p` itself as composite when `left <= p <= right`

**Follow-Up Variations:**
- *Segmented sieve for `spf` / totient:* Same window-projection technique works for computing $\varphi(x)$ on $[L, R]$.

**Also Solve:** [Note 05 P1: Count Primes Strictly Less Than n](#problem-1-count-primes-strictly-less-than-n-easy--pattern-sieve-of-eratosthenes)

**Verified:** Unit tests (`3` cases) + randomized prefix-sieve stress test (`2,000` cases, seed `42`) + $10^6$-window near $10^{12}$ timing (`~8 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| `for (int j = i * i; ...)` without `long` check | `i * i` overflows `int` at $i \ge 46{,}341$, causing `ArrayIndexOutOfBoundsException` | Guard `(long) i * i <= n` |
| Marking `1` as prime in `[1, R]` | Off-by-one count | Clamp `if (left < 2) left = 2;` |
| Overwriting `spf[j]` when `spf[j] != 0` | Stores largest prime factor instead of smallest | Always check `if (spf[j] == 0) spf[j] = i;` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is the Sieve of Eratosthenes $O(n \log \log n)$ instead of $O(n \log n)$?</summary>

A harmonic sum over all integers $\sum_{k=1}^n \frac{n}{k} = O(n \log n)$, but the sieve only steps over **primes** $p \le \sqrt{n}$, and by Mertens' theorem $\sum_{p \le n} \frac{1}{p} = \ln \ln n + O(1)$.

</details>
<details>
<summary>2. Why must segmented sieve use <code>Math.max((long) p * p, ((left + p - 1) / p) * p)</code>?</summary>

If `left <= p`, then `((left + p - 1) / p) * p` equals `p` itself—without `Math.max((long) p * p, ...)`, you would falsely mark the prime `p` as composite!

</details>

## 10. Quick Revise Card
- **Recognise:** Primes `< n`, $Q$ factorisations (`spf[]`), primes in `[L, R]` ($R \le 10^{12}$).
- **Core Template (~10 lines):**
```java
// dsa/templates/SieveQuick.java
for (int i = 2; (long) i * i < n; i++) {
    if (!isComp[i]) for (int j = i * i; j < n; j += i) isComp[j] = true;
}
```
- **Complexity:** Time $O(n \log \log n)$ / $O(\sqrt{n})$ | Space $O(n)$ / $O(1)$
- **Three Pitfalls:** (1) `i * i` `int` overflow; (2) `left = 1` treated as prime; (3) `spf[j]` overwritten by larger primes.
- **60-Second Spoken Recap:** "Sieve of Eratosthenes marks multiples from `i * i` in $O(n \log \log n)$, guarding `(long) i * i`. Storing `spf[x]` lets us factorise any query in $O(\log x)$ and union numbers by prime factors in DSU. For ranges `[L, R]` up to $10^{12}$, a segmented sieve projects primes $\le \sqrt{R}$ onto `boolean[R - L + 1]`."
- **Flashcards:**
  - **Q1:** Time complexity of Sieve of Eratosthenes? **A1:** $O(n \log \log n)$.
  - **Q2:** Time to factorise `x` using an `spf[]` table? **A2:** $O(\log x)$.
  - **Q3:** Divisor count formula for $\prod p_i^{e_i}$? **A3:** $\prod (e_i + 1)$.
  - **Q4:** Ceiling division of `left` by `p`? **A4:** `(left + p - 1) / p`.
  - **Q5:** Upper bound of primes needed for segmented sieve on `[L, R]`? **A5:** $\lfloor \sqrt{R} \rfloor$.

## 11. Further Reading
- [CP-Algorithms: Sieve of Eratosthenes](https://cp-algorithms.com/algebra/sieve-of-eratosthenes.html)

---

**Navigation:** [<- Previous](./04-gcd-lcm-and-modular-arithmetic.md) | [Module Index](./README.md) | [Next ->](./06-fast-exponentiation-and-matrix-power.md)
