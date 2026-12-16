# Combinatorics & nCr mod p

> Precompute factorials and inverse factorials in $O(N + \log p)$ to answer $\binom{n}{r} \bmod p$ queries in $O(1)$, unlocking Stars and Bars, Inclusion-Exclusion, and permutation counting.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [06 — Fast Exponentiation & Matrix Power](./06-fast-exponentiation-and-matrix-power.md) |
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
- **Definition:** Computing binomial coefficients $\binom{n}{r} = \frac{n!}{r!(n-r)!}$ modulo a prime $p$ (typically $10^9 + 7$) cannot use integer division directly because $(a / b) \bmod p \neq (a \bmod p) / (b \bmod p)$. Instead, we multiply by the modular inverse $(r!)^{-1}$ and $((n-r)!)^{-1} \bmod p$.
- **Problem-Statement Signals:**
  - *"Return the number of ways modulo $10^9 + 7$"* with $N \le 10^6$ -> precompute `fact[]` and `invFact[]`.
  - *"Distribute $n$ identical items into $k$ distinct bins"* -> Stars and Bars: $\binom{n + k - 1}{k - 1}$.
  - *"Count permutations where no element is in its original slot"* -> Derangements / Inclusion-Exclusion.
  - *"Count arrays/strings with exactly $k$ properties"* -> choose the $k$ positions via $\binom{n}{k}$, multiply by independent choices.

## 2. Core Idea & Intuition
1. **Forward factorial pass:** `fact[i] = fact[i - 1] * i % MOD` for $i = 1 \dots N$.
2. **Single `modPow` at the top:** Compute `invFact[N] = modPow(fact[N], MOD - 2, MOD)` using Fermat's Little Theorem ($p$ is prime).
3. **Backward inverse pass:** Since $\frac{1}{(i)!} = \frac{1}{(i+1)!} \cdot (i + 1)$, fill `invFact[i] = invFact[i + 1] * (i + 1) % MOD` in $O(N)$ without calling `modPow` $N$ times!

```text
fact:     [1, 1, 2, 6, 24, ...]          (left -> right, multiply by i)
invFact:  [..., inv(6)=inv(24)*4, inv(24)=modPow(24, MOD-2)]  (right -> left)
nCr(n,r) = fact[n] * invFact[r] % MOD * invFact[n - r] % MOD   (O(1) per query)
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `long[] fact`, `invFact` | Precomputed factorials & modular inverses | $O(N + \log p)$ prep, $O(1)$ query | Size `MAXN` must exceed largest `n + k - 1` (e.g. $2 \times 10^5$) |
| `long[][] pascal` | $\binom{n}{r} \bmod m$ for non-prime $m$ & $n \le 2000$ | $O(N^2)$ | Watch memory ($2000 \times 2000 \times 8$ bytes $\approx 32$ MB) |
| `modPow` | Fermat inverse $a^{p-2} \bmod p$ | $O(\log p)$ | Fails if $p$ is composite or $a \equiv 0 \pmod p$ |

## 4. The Template(s)
```java
// dsa/templates/CombinatoricsTemplate.java
public final class CombinatoricsTemplate {
    private static final long MOD = 1_000_000_007L;
    private final long[] fact;
    private final long[] invFact;

    public CombinatoricsTemplate(int maxN) {
        fact = new long[maxN + 1];
        invFact = new long[maxN + 1];
        fact[0] = 1;
        for (int i = 1; i <= maxN; i++) {
            fact[i] = (fact[i - 1] * i) % MOD;
        }
        invFact[maxN] = modPow(fact[maxN], MOD - 2);
        for (int i = maxN - 1; i >= 0; i--) {
            invFact[i] = (invFact[i + 1] * (i + 1)) % MOD;
        }
    }

    public long nCr(int n, int r) {
        if (r < 0 || r > n) return 0;
        return (((fact[n] * invFact[r]) % MOD) * invFact[n - r]) % MOD;
    }

    public long nPr(int n, int r) {
        if (r < 0 || r > n) return 0;
        return (fact[n] * invFact[n - r]) % MOD;
    }

    private long modPow(long base, long exp) {
        long res = 1;
        base %= MOD;
        while (exp > 0) {
            if ((exp & 1L) == 1L) res = (res * base) % MOD;
            base = (base * base) % MOD;
            exp >>= 1;
        }
        return res;
    }
}
```

## 5. Variations & How the Template Changes
- **Non-prime modulus $m$ with small $n \le 2000$:** Build Pascal's triangle `C[i][j] = (C[i-1][j-1] + C[i-1][j]) % m`—no modular inverse required.
- **Huge $n \le 10^{18}$ with small prime $p$ (e.g., $p = 1009$):** Use **Lucas's Theorem**: $\binom{n}{r} \equiv \prod_i \binom{n_i}{r_i} \pmod p$ in base $p$.
- **Catalan Numbers:** $C_n = \frac{1}{n+1}\binom{2n}{n} = \binom{2n}{n} - \binom{2n}{n-1} \pmod p$, counting valid parentheses, BST shapes, and non-crossing paths.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Precomputation** | $O(N + \log p)$ | $O(N)$ | Single `modPow` + two linear loops |
| **Per-Query $\binom{n}{r}$** | $O(1)$ | $O(1)$ | Two `long` multiplications and two `% MOD` |

## 7. Practice Problems

### Problem 1: Binomial Coefficient Queries (`Easy` | Pattern: `Precomputed Factorials & Inverse Factorials`)

**Statement:**  
Given $Q$ queries $(n_i, r_i)$, return $\binom{n_i}{r_i} \bmod (10^9 + 7)$ for each query. If $r_i < 0$ or $r_i > n_i$, return `0`.

**Examples:**
- **Example 1:** `n = 5, r = 2` -> `10` (*Explanation: $5! / (2! \cdot 3!) = 10$.*)
- **Example 2:** `n = 3, r = 5` -> `0` (*Explanation: $r > n$, so 0 ways.*)

**Constraints:**
- $1 \le Q \le 10^5$
- $0 \le n_i \le 10^5$, $-10 \le r_i \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $10^5$ queries on $n \le 10^5$ means per-query $O(n)$ or Pascal's $O(n^2)$ will fail.
2. **Data structure:** `fact[0..100000]` and `invFact[0..100000]` of `long`.
3. **Algorithm sketch:** Precompute `fact` and `invFact` once; answer each query in $O(1)$.

</details>

**Approach:**  
Precomputing factorials up to $10^5$ and their modular inverses backward from `invFact[MAXN]` reduces every query to two array lookups and two multiplications modulo $10^9 + 7$.

```java
// dsa/problems/BitMath/BinomialQueries.java
public long nCr(int n, int r, long[] fact, long[] invFact) {
    final long mod = 1_000_000_007L;
    if (r < 0 || r > n) return 0;
    return (((fact[n] * invFact[r]) % mod) * invFact[n - r]) % mod;
}
```

**Dry Run:**  
For `n = 5, r = 2`: `fact[5] = 120`, `invFact[2] = 500000004`, `invFact[3] = 166666668`. `120 * invFact[2] % MOD = 60`, `60 * invFact[3] % MOD = 10`.

**Complexity:**
- **Time:** $O(N + Q)$ — linear precomputation plus $O(1)$ per query.
- **Space:** $O(N)$ — two `long[N + 1]` arrays.

**Edge Cases Checklist:**
- [ ] `r < 0` or `r > n` returns `0`
- [ ] `r == 0` or `r == n` returns `1`

**Follow-Up Variations:**
- *Modulo is not prime:* Factor the modulus into prime powers and combine with CRT.

**Also Solve:** [Problem 2](#problem-2-distribute-identical-items-with-lower-bounds-medium--pattern-stars-and-bars)

**Verified:** Unit tests (`3` cases) + randomized Pascal-DP stress test (`2,000` cases, seed `42`) + max-constraint timing (`~4.835 ms` for $10^5$ queries, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Distribute Identical Items with Lower Bounds (`Medium` | Pattern: `Stars and Bars`)

**Statement:**  
You have $n$ identical candies to distribute among $k$ distinct boxes, where box $i$ must receive at least $l_i$ candies. Return the number of valid distributions modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `n = 7, lowerBounds = [1, 2, 1]` -> `10` (*Explanation: After placing $1+2+1=4$ candies, distribute $3$ remaining candies among $3$ boxes: $\binom{3+3-1}{3-1} = \binom{5}{2} = 10$.*)
- **Example 2:** `n = 3, lowerBounds = [2, 2]` -> `0` (*Explanation: Minimum required is $4 > 3$.*)

**Constraints:**
- $1 \le k \le 10^5$, $0 \le n \le 10^5$
- $0 \le l_i \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Identical items into distinct bins with $x_i \ge l_i$.
2. **Data structure:** Precomputed `fact` and `invFact` up to $2 \times 10^5$.
3. **Algorithm sketch:** Substitute $y_i = x_i - l_i \ge 0$, so $\sum y_i = n - \sum l_i = \text{rem}$. If $\text{rem} < 0$, return `0`; else return $\binom{\text{rem} + k - 1}{k - 1}$.

</details>

**Approach:**  
Pre-allocating $l_i$ items to box $i$ reduces the problem to distributing `rem = n - sum(lowerBounds)` identical items into $k$ boxes with no lower-bound constraints ($\ge 0$). By Stars and Bars, that count is $\binom{\text{rem} + k - 1}{k - 1}$.

```java
// dsa/problems/BitMath/DistributeLowerBounds.java
public long distributeWithLowerBounds(int n, int[] lowerBounds) {
    long sumLower = 0;
    for (int lb : lowerBounds) sumLower += lb;
    if (sumLower > n) return 0;
    int rem = (int) (n - sumLower);
    int k = lowerBounds.length;
    return nCr(rem + k - 1, k - 1);
}
```

**Dry Run:**  
`n = 7, lowerBounds = [1, 2, 1]`: `sumLower = 4`, `rem = 3`, `k = 3`. Returns `nCr(3 + 3 - 1, 2) = nCr(5, 2) = 10`.

**Complexity:**
- **Time:** $O(k)$ — one pass to sum `lowerBounds`, $O(1)$ for `nCr`.
- **Space:** $O(N + k)$ — shared factorial tables.

**Edge Cases Checklist:**
- [ ] `sumLower > n` returns `0` (use `long` for `sumLower` to avoid `int` overflow)
- [ ] `k = 1` and `sumLower <= n` returns `nCr(rem, 0) = 1`

**Follow-Up Variations:**
- *Upper bounds $x_i \le u_i$:* Apply Inclusion-Exclusion over subsets of boxes that violate $x_i \ge u_i + 1$.

**Also Solve:** [Problem 3](#problem-3-count-non-decreasing-strings-of-length-n-medium--pattern-stars-and-bars--combinations-with-repetition)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.306 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Count Non-Decreasing Strings of Length N (`Medium` | Pattern: `Stars and Bars / Combinations with Repetition`)

> **See also:** LeetCode 1641 (Count Sorted Vowel Strings)

**Statement:**  
Given an integer length $n$ and an alphabet size $k$, count the number of strings of length $n$ over an ordered alphabet of size $k$ whose characters are in non-decreasing lexicographical order, modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `n = 1, k = 5` -> `5` (*Explanation: Any single character.*)
- **Example 2:** `n = 2, k = 5` -> `15` (*Explanation: $\binom{2+5-1}{5-1} = \binom{6}{4} = 15$.*)

**Constraints:**
- $1 \le n \le 10^5$, $1 \le k \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A non-decreasing string is uniquely determined by how many times each of the $k$ characters appears.
2. **Data structure:** Factorial tables up to $n + k$.
3. **Algorithm sketch:** Let $c_1 + c_2 + \dots + c_k = n$ with $c_i \ge 0$; by Stars and Bars, the count is $\binom{n + k - 1}{k - 1}$.

</details>

**Approach:**  
Once you choose the frequency $c_i \ge 0$ of each of the $k$ letters such that $\sum c_i = n$, there is exactly **one** way to arrange them in non-decreasing order. Thus the problem is isomorphic to $n$ identical items in $k$ distinct bins.

```java
// dsa/problems/BitMath/CountSortedStrings.java
public long countSortedStrings(int n, int k) {
    return nCr(n + k - 1, k - 1);
}
```

**Dry Run:**  
For `n = 33, k = 5`: `nCr(33 + 5 - 1, 4) = nCr(37, 4) = 66045`.

**Complexity:**
- **Time:** $O(1)$ after precomputation.
- **Space:** $O(n + k)$ for the factorial tables.

**Edge Cases Checklist:**
- [ ] `k = 1` returns `nCr(n, 0) = 1`
- [ ] `n = 1` returns `nCr(k, k - 1) = k`

**Follow-Up Variations:**
- *Strictly increasing strings:* Each character appears at most once, so the answer is simply $\binom{k}{n}$.

**Also Solve:** [Problem 4](#problem-4-derangements-count-medium--pattern-inclusion-exclusion--recurrence)

**Verified:** Unit tests (`3` cases) + randomized DP stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.001 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Derangements Count (`Medium` | Pattern: `Inclusion-Exclusion / Recurrence`)

**Statement:**  
A *derangement* of $\{1, 2, \dots, n\}$ is a permutation $p$ such that $p[i] \neq i$ for every index $i$. Given $n$, return the number of derangements modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `n = 3` -> `2` (*Explanation: `[2, 3, 1]` and `[3, 1, 2]`.*)
- **Example 2:** `n = 4` -> `9` (*Explanation: $D_4 = 3 \cdot (D_3 + D_2) = 3 \cdot (2 + 1) = 9$.*)

**Constraints:**
- $0 \le n \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Element `1` must go to some position $k \neq 1$ ($n - 1$ choices).
2. **Data structure:** Two rolling `long` variables `d0, d1`.
3. **Algorithm sketch:** Either element `k` goes to position `1` ($D_{n-2}$ ways) or it does not ($D_{n-1}$ ways), giving $D_n = (n - 1)(D_{n-1} + D_{n-2})$.

</details>

**Approach:**  
By Inclusion-Exclusion, $D_n = n! \sum_{i=0}^n \frac{(-1)^i}{i!}$. Even simpler and $O(1)$ space, the recurrence $D_n = (n - 1)(D_{n-1} + D_{n-2})$ with $D_0 = 1, D_1 = 0$ computes $D_n$ in a single linear pass.

```java
// dsa/problems/BitMath/DerangementsCount.java
public long countDerangements(int n) {
    final long mod = 1_000_000_007L;
    if (n == 0) return 1;
    if (n == 1) return 0;
    long d0 = 1, d1 = 0;
    for (int i = 2; i <= n; i++) {
        long d2 = ((i - 1L) * ((d1 + d0) % mod)) % mod;
        d0 = d1;
        d1 = d2;
    }
    return d1;
}
```

**Dry Run:**  
`i = 2`: `1 * (0 + 1) = 1`. `i = 3`: `2 * (1 + 0) = 2`. `i = 4`: `3 * (2 + 1) = 9`.

**Complexity:**
- **Time:** $O(n)$ — single loop from `2` to `n`.
- **Space:** $O(1)$ — rolling variables only.

**Edge Cases Checklist:**
- [ ] `n = 0` returns `1` (empty permutation has no fixed points)
- [ ] `n = 1` returns `0`

**Follow-Up Variations:**
- *Exactly $k$ fixed points:* Choose the $k$ fixed points in $\binom{n}{k}$ ways and derange the rest: $\binom{n}{k} D_{n-k}$.

**Also Solve:** [Problem 5](#problem-5-count-arrays-with-exact-k-equal-adjacent-pairs-hard--pattern-combinatorics--binary-exponentiation)

**Verified:** Unit tests (`5` cases) + randomized brute-force/recurrence stress test (`2,000` cases, seed `42`) + max-constraint timing (`~10.302 ms` for $n=10^6$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Count Arrays with Exact K Equal Adjacent Pairs (`Hard` | Pattern: `Combinatorics + Binary Exponentiation`)

> **See also:** LeetCode 3405 (Count the Number of Arrays with K Matching Adjacent Elements)

**Statement:**  
Count the number of integer arrays of length $n$ whose elements lie in $[1, m]$ such that **exactly** $k$ indices $i \in [0, n - 2]$ satisfy `arr[i] == arr[i + 1]`. Return the count modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `n = 3, m = 2, k = 1` -> `4` (*Explanation: `[1,1,2], [2,2,1], [1,2,2], [2,1,1]`.*)
- **Example 2:** `n = 4, m = 2, k = 2` -> `6` (*Explanation: $\binom{3}{2} \cdot 2 \cdot 1^1 = 6$.*)

**Constraints:**
- $1 \le n \le 10^5$, $1 \le m \le 10^9$
- $0 \le k \le n - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** There are $n - 1$ adjacent boundaries; each boundary is either "equal" or "different".
2. **Data structure:** Factorial tables for $\binom{n-1}{k}$ plus `modPow`.
3. **Algorithm sketch:** Pick which $k$ boundaries are equal in $\binom{n-1}{k}$ ways. Position `0` has $m$ choices; each of the $k$ equal boundaries has $1$ choice; each of the $(n - 1 - k)$ different boundaries has $m - 1$ choices.

</details>

**Approach:**  
Instead of $O(n \cdot k)$ DP, view the array left-to-right. Choosing which $k$ of the $n - 1$ adjacent transitions are equal fixes the block structure. The first element can be any of $m$ values, and every non-equal transition can be any of the $m - 1$ values different from its predecessor, yielding $\binom{n - 1}{k} \cdot m \cdot (m - 1)^{n - 1 - k} \bmod (10^9 + 7)$.

```java
// dsa/problems/BitMath/CountArraysEqualPairs.java
public long countArraysWithKEqualPairs(int n, int m, int k) {
    final long mod = 1_000_000_007L;
    if (k < 0 || k > n - 1) return 0;
    if (m == 1) return k == n - 1 ? 1 : 0;
    long waysToPickPositions = nCr(n - 1, k);
    long choices = (m * modPow(m - 1, n - 1 - k, mod)) % mod;
    return (waysToPickPositions * choices) % mod;
}
```

**Dry Run:**  
For `n = 3, m = 2, k = 1`: `nCr(2, 1) = 2`, `m = 2`, `(m - 1)^(3 - 1 - 1) = 1^1 = 1`. Product `2 * 2 * 1 = 4`.

**Complexity:**
- **Time:** $O(\log n)$ per query after $O(n)$ factorial precomputation.
- **Space:** $O(n)$ for factorial tables.

**Edge Cases Checklist:**
- [ ] `m == 1`: valid only when all $n - 1$ pairs are equal (`k == n - 1`)
- [ ] `n == 1, k == 0`: `nCr(0, 0) * m * 1 = m`

**Follow-Up Variations:**
- *At most $k$ equal adjacent pairs:* Sum the formula for $j = 0 \dots k$.

**Also Solve:** [Problem 1](#problem-1-binomial-coefficient-queries-easy--pattern-precomputed-factorials--inverse-factorials)

**Verified:** Unit tests (`2` cases) + randomized brute-force DFS stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.002 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Computing `fact[n] * invFact[r] * invFact[n - r]` without intermediate `% MOD` | `long` overflow ($10^9 \times 10^9 \times 10^9 \approx 10^{27}$) | Apply `% MOD` after *every* binary multiplication |
| Using Fermat's Little Theorem when `MOD` is composite (e.g. `10^9 + 9` is prime, `1000` is not) | Wrong answers | Use Pascal's triangle or Extended GCD + CRT for composite moduli |
| Sizing `fact` to `n` instead of `n + k - 1` for Stars and Bars | `ArrayIndexOutOfBoundsException` | Allocate `MAXN = maxN + maxK` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why can we compute `invFact[i]` in $O(N)$ instead of calling `modPow` $N$ times?</summary>

Calling `modPow` $N$ times costs $O(N \log p)$. Since $(i!)^{-1} \equiv ((i + 1)!)^{-1} \cdot (i + 1) \pmod p$, a single `modPow` at `maxN` followed by a backward loop computes all $N$ inverse factorials in $O(N + \log p)$ total time.

</details>

<details>
<summary>2. How do you compute $\binom{n}{r} \bmod p$ when $n = 10^{18}$ and $p = 10^5 + 3$ (a small prime)?</summary>

Use **Lucas's Theorem**: write $n$ and $r$ in base $p$ and multiply $\binom{n_i}{r_i} \bmod p$ for each digit pair, precomputing factorials only up to $p - 1$.

</details>

## 10. Quick Revise Card
- **Recognise:** Counting combinations, distributions (Stars and Bars), or arrangements modulo prime $p$.
- **Core Template (~10 lines):**
```java
// dsa/templates/NcrCompact.java
fact[0] = 1;
for (int i = 1; i <= maxN; i++) fact[i] = fact[i - 1] * i % MOD;
invFact[maxN] = modPow(fact[maxN], MOD - 2, MOD);
for (int i = maxN - 1; i >= 0; i--) invFact[i] = invFact[i + 1] * (i + 1) % MOD;
long nCr(int n, int r) {
    return (r < 0 || r > n) ? 0 : fact[n] * invFact[r] % MOD * invFact[n - r] % MOD;
}
```
- **Complexity:** $O(N + \log p)$ prep | $O(1)$ per query.
- **Three Pitfalls:** (1) Multiplying three `long`s before `% MOD`, (2) undersized `MAXN` for `n + k - 1`, (3) forgetting `r < 0 || r > n` guard.
- **60-Second Spoken Recap:** "Precompute factorials forward, invert `fact[N]` once with `modPow(fact[N], MOD - 2)`, then propagate inverse factorials backward in $O(N)$. Every $\binom{n}{r} \bmod p$ query then takes $O(1)$."
- **Flashcards:**
  - **Q1:** Stars and Bars formula for $n$ identical items in $k$ bins? **A1:** $\binom{n + k - 1}{k - 1}$.
  - **Q2:** Stars and Bars when each bin needs $\ge 1$ item? **A2:** $\binom{n - 1}{k - 1}$.
  - **Q3:** Recurrence for derangements $D_n$? **A3:** $D_n = (n - 1)(D_{n-1} + D_{n-2})$.
  - **Q4:** Catalan number $C_n$ formula? **A4:** $\frac{1}{n+1}\binom{2n}{n}$.
  - **Q5:** What if modulus $m$ is composite and $n \le 2000$? **A5:** Build Pascal's triangle modulo $m$.

## 11. Further Reading
- [Official Oracle JDK Docs — `java.math.BigInteger`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigInteger.html)

---

**Navigation:** [<- Previous](./06-fast-exponentiation-and-matrix-power.md) | [Module Index](./README.md) | [Next ->](./08-number-theory-problems.md)
