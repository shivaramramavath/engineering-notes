# Number Theory Problems

> Solve linear Diophantine equations, compute modular inverses for arbitrary moduli via Extended GCD, sieve Euler's Totient $\phi(n)$, and merge simultaneous congruences with CRT.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [05 — Sieve & Prime Factorisation](./05-sieve-and-prime-factorisation.md), [06 — Fast Exponentiation & Matrix Power](./06-fast-exponentiation-and-matrix-power.md) |
| **Estimated Time** | 60–75 min |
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
- **Definition:** Beyond basic `gcd` and prime sieves, competitive and interview number theory centers on Bézout's identity ($ax + by = \gcd(a, b)$), general modular inverses when the modulus $m$ is composite, Euler's totient function $\phi(n)$ (count of integers in $[1, n]$ coprime to $n$), and the Chinese Remainder Theorem (CRT) for solving systems of congruences.
- **Problem-Statement Signals:**
  - *Find integer $(x, y)$ satisfying $ax + by = c$* -> Extended Euclidean Algorithm.
  - *Modular inverse $a^{-1} \bmod m$ where $m$ is not prime* -> Extended GCD (`extGcd(a, m)`), valid iff $\gcd(a, m) = 1$.
  - *Find $x$ leaving remainder $r_i$ when divided by $m_i$* -> Chinese Remainder Theorem (coprime or general).
  - *Count coprime pairs or reduced fractions up to $N$* -> $\phi(n)$ sieve.

## 2. Core Idea & Intuition
In Euclid's algorithm, `gcd(a, b) = gcd(b, a % b)`. If we already have $(x_1, y_1)$ such that $b x_1 + (a \bmod b) y_1 = g$, substituting $a \bmod b = a - \lfloor a / b \rfloor b$ gives:
$$a \cdot y_1 + b \cdot \left(x_1 - \lfloor a / b \rfloor y_1\right) = g.$$
So each recursive step simply sets `x = y1` and `y = x1 - (a / b) * y1`.

```text
extGcd(a, b):
  if b == 0 -> return {a, 1, 0}       // a*1 + 0*0 = a
  {g, x1, y1} = extGcd(b, a % b)
  return {g, y1, x1 - (a / b) * y1}
```

For CRT with two congruences $x \equiv r_1 \pmod{m_1}$ and $x \equiv r_2 \pmod{m_2}$, write $x = r_1 + k \cdot m_1$, substitute into the second congruence $k \cdot m_1 \equiv r_2 - r_1 \pmod{m_2}$, and solve via Extended GCD. This single merge step works even when $m_1$ and $m_2$ are **not** coprime!

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `extGcd(long a, long b)` | Returns `{gcd, x, y}` for $ax + by = g$ | $O(\log \min(a, b))$ | Reduce negative `%` results via `((x % m) + m) % m` |
| `BigInteger` (`modInverse`, `multiply`) | Safe 64-bit+ intermediate products in CRT | $O(\text{digits}^2)$ | Essential when $m_1 \cdot m_2$ exceeds $3 \times 10^9$ (`long` overflows at $9.22 \times 10^{18}$) |
| `int[] phi` sieve | Precompute $\phi(1 \dots N)$ | $O(N \log \log N)$ | Initialize `phi[i] = i`, then for primes `p`: `phi[j] -= phi[j] / p` |

## 4. The Template(s)
```java
// dsa/templates/NumberTheoryTemplate.java
import java.math.BigInteger;

public final class NumberTheoryTemplate {
    public static long[] extGcd(long a, long b) {
        if (b == 0) return new long[]{a, 1, 0};
        long[] res = extGcd(b, a % b);
        long g = res[0], x1 = res[1], y1 = res[2];
        return new long[]{g, y1, x1 - (a / b) * y1};
    }

    public static long modInverse(long a, long m) {
        long[] eg = extGcd(((a % m) + m) % m, m);
        if (eg[0] != 1) return -1;
        return ((eg[1] % m) + m) % m;
    }

    public static long mulMod(long a, long b, long mod) {
        return BigInteger.valueOf(a)
                .multiply(BigInteger.valueOf(b))
                .mod(BigInteger.valueOf(mod))
                .longValue();
    }

    public static int[] totientSieve(int n) {
        int[] phi = new int[n + 1];
        for (int i = 0; i <= n; i++) phi[i] = i;
        for (int i = 2; i <= n; i++) {
            if (phi[i] == i) {
                for (int j = i; j <= n; j += i) {
                    phi[j] -= phi[j] / i;
                }
            }
        }
        return phi;
    }
}
```

## 5. Variations & How the Template Changes
- **All solutions of $ax + by = c$:** Once you have one solution $(x_0, y_0)$, all integer solutions are $(x_0 + k \cdot \frac{b}{g},\; y_0 - k \cdot \frac{a}{g})$ for $k \in \mathbb{Z}$.
- **Non-coprime CRT:** Merge congruences one by one; if $(r_2 - r_1) \bmod \gcd(m_1, m_2) \neq 0$, return `-1` immediately.
- **Euler's Theorem for huge exponents:** $a^{\phi(m)} \equiv 1 \pmod m$ whenever $\gcd(a, m) = 1$, generalizing Fermat's Little Theorem to composite moduli.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **`extGcd` / `modInverse`** | $O(\log \min(a, b))$ | $O(\log \min(a, b))$ | Iterative version achieves $O(1)$ space |
| **CRT ($k$ congruences)** | $O(k \log M)$ | $O(1)$ | $M$ is the combined modulus / LCM |
| **Totient Sieve** | $O(N \log \log N)$ | $O(N)$ | Same complexity as Sieve of Eratosthenes |

## 7. Practice Problems

### Problem 1: Linear Diophantine Minimum Non-Negative X (`Easy` | Pattern: `Extended GCD`)

**Statement:**  
Given three positive integers $a, b, c$, find the smallest non-negative integer $x \ge 0$ such that there exists an integer $y$ satisfying $a x + b y = c$. If no integer solution exists, return `-1`.

**Examples:**
- **Example 1:** `a = 3, b = 5, c = 1` -> `2` (*Explanation: $3(2) + 5(-1) = 1$, and no $x \in \{0, 1\}$ works.*)
- **Example 2:** `a = 4, b = 6, c = 5` -> `-1` (*Explanation: $\gcd(4, 6) = 2$ does not divide $5$.*)

**Constraints:**
- $1 \le a, b, c \le 10^{15}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $ax + by = c$ has integer solutions iff $\gcd(a, b) \mid c$.
2. **Data structure:** `extGcd(a, b)` + overflow-safe `mulMod`.
3. **Algorithm sketch:** Scale $x_0$ by $c / g$ modulo the step size $s = b / g$ so that $x \in [0, s - 1]$.

</details>

**Approach:**  
Let $g = \gcd(a, b)$ and $a x_0 + b y_0 = g$. If $c \bmod g \neq 0$, return `-1`. Otherwise, any valid $x$ shifts by multiples of $s = b / g$. Reducing $x_0 \bmod s$ and $(c / g) \bmod s$ before multiplying via `mulMod` prevents `long` overflow even when $a, b, c \le 10^{15}$.

```java
// dsa/problems/BitMath/LinearDiophantineMinX.java
public long minNonNegX(long a, long b, long c) {
    long[] eg = extGcd(a, b);
    long g = eg[0];
    if (c % g != 0) return -1;
    long s = b / g;
    long x0 = ((eg[1] % s) + s) % s;
    long rhs = (c / g) % s;
    return mulMod(x0, rhs, s);
}
```

**Dry Run:**  
For `a = 3, b = 5, c = 1`: `extGcd(3, 5)` returns `{1, 2, -1}`. `s = 5 / 1 = 5`, `x0 = 2`, `rhs = 1`. Returns `(2 * 1) % 5 = 2`.

**Complexity:**
- **Time:** $O(\log \min(a, b))$ — Extended GCD.
- **Space:** $O(\log \min(a, b))$ — recursion stack.

**Edge Cases Checklist:**
- [ ] `c % g != 0` returns `-1`
- [ ] Negative `eg[1]` normalized with `((eg[1] % s) + s) % s`
- [ ] Large `c / g` reduced modulo `s` before multiplication

**Follow-Up Variations:**
- *Count solutions with $x \ge 0$ and $y \ge 0$:* Find the minimum $x \ge 0$ and maximum $x \le c / a$ (from $y \ge 0$); count multiples of $s$ in that range.

**Also Solve:** [Problem 2](#problem-2-modular-multiplicative-inverse-for-general-modulus-easy--pattern-extended-gcd)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.016 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Modular Multiplicative Inverse for General Modulus (`Easy` | Pattern: `Extended GCD`)

**Statement:**  
Given an integer $a \ge 0$ and a modulus $m \ge 2$ (not necessarily prime), find an integer $x \in [0, m - 1]$ such that $(a \cdot x) \equiv 1 \pmod m$. Return `-1` if no such inverse exists.

**Examples:**
- **Example 1:** `a = 3, m = 11` -> `4` (*Explanation: $3 \times 4 = 12 \equiv 1 \pmod{11}$.*)
- **Example 2:** `a = 6, m = 9` -> `-1` (*Explanation: $\gcd(6, 9) = 3 \neq 1$.*)

**Constraints:**
- $0 \le a \le 10^{15}$, $2 \le m \le 10^{15}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $m$ may be composite, so Fermat's Little Theorem $a^{m-2}$ is invalid.
2. **Data structure:** `extGcd(a % m, m)`.
3. **Algorithm sketch:** $a x + m y = 1$ has a solution iff $\gcd(a, m) = 1$; normalize $x$ into $[0, m - 1]$.

</details>

**Approach:**  
Solve $a x + m y = \gcd(a, m)$ with `extGcd`. If $\gcd(a, m) \neq 1$, return `-1`. Otherwise, $a x \equiv 1 \pmod m$, so `((x % m) + m) % m` is the unique inverse in $[0, m - 1]$.

```java
// dsa/problems/BitMath/GeneralModInverse.java
public long modInverse(long a, long m) {
    long[] eg = extGcd(((a % m) + m) % m, m);
    if (eg[0] != 1) return -1;
    return ((eg[1] % m) + m) % m;
}
```

**Dry Run:**  
For `a = 7, m = 10`: `extGcd(7, 10)` returns `{1, 3, -2}`. Since `eg[0] == 1`, returns `(3 % 10 + 10) % 10 = 3` ($7 \times 3 = 21 \equiv 1 \pmod{10}$).

**Complexity:**
- **Time:** $O(\log m)$ — Euclidean algorithm steps.
- **Space:** $O(\log m)$ — recursion depth.

**Edge Cases Checklist:**
- [ ] `a == 0` gives `gcd(0, m) = m >= 2`, returning `-1`
- [ ] `a >= m` reduced upfront

**Follow-Up Variations:**
- *Batch inverses of $a_1, \dots, a_n \bmod p$:* Compute prefix products and a single `modPow` in $O(n + \log p)$.

**Also Solve:** [Problem 3](#problem-3-chinese-remainder-theorem-coprime-moduli-medium--pattern-chinese-remainder-theorem)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.000 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Chinese Remainder Theorem (Coprime Moduli) (`Medium` | Pattern: `Chinese Remainder Theorem`)

**Statement:**  
Given $k$ congruences $x \equiv r_i \pmod{m_i}$ where the moduli $m_0, \dots, m_{k-1}$ are pairwise coprime and their product $M = \prod m_i \le 10^{18}$, find the unique non-negative integer $x \in [0, M - 1]$ satisfying all congruences.

**Examples:**
- **Example 1:** `r = [2, 3, 2], m = [3, 5, 7]` -> `23` (*Explanation: $23 \bmod 3 = 2$, $23 \bmod 5 = 3$, $23 \bmod 7 = 2$.*)
- **Example 2:** `r = [1, 4], m = [3, 5]` -> `4` (*Explanation: $4 \bmod 3 = 1$, $4 \bmod 5 = 4$.*)

**Constraints:**
- $1 \le k \le 10$, $m_i \ge 1$ pairwise coprime
- $\prod m_i \le 10^{18}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Construct each term so it contributes $r_i \bmod m_i$ and $0 \bmod m_j$ for all $j \neq i$.
2. **Data structure:** `modInverse` + `mulMod` (via `BigInteger` to avoid 64-bit overflow when $M$ is up to $10^{18}$).
3. **Algorithm sketch:** Let $M_i = M / m_i$ and $y_i = M_i^{-1} \bmod m_i$; sum $r_i \cdot y_i \cdot M_i \bmod M$.

</details>

**Approach:**  
Since the moduli are pairwise coprime, $M_i = M / m_i$ is coprime to $m_i$, so its modular inverse $y_i = M_i^{-1} \bmod m_i$ always exists. Each term $r_i y_i M_i$ vanishes modulo every $m_j$ ($j \neq i$) and equals $r_i \pmod{m_i}$. Summing all terms modulo $M$ yields the unique solution.

```java
// dsa/problems/BitMath/CoprimeCRT.java
public long crtCoprime(long[] r, long[] m) {
    long M = 1;
    for (long mod : m) M *= mod;
    long ans = 0;
    for (int i = 0; i < r.length; i++) {
        long mi = m[i];
        long Mi = M / mi;
        long inv = modInverse(Mi, mi);
        long term = mulMod(((r[i] % mi) + mi) % mi, inv, mi);
        ans = (ans + mulMod(term, Mi, M)) % M;
    }
    return ans;
}
```

**Dry Run:**  
For `r = [2, 3, 2], m = [3, 5, 7]`: $M = 105$.
- $i=0$: $M_0 = 35$, $35^{-1} \bmod 3 = 2^{-1} \bmod 3 = 2$, term $= (2 \cdot 2 \bmod 3) \cdot 35 = 35$.
- $i=1$: $M_1 = 21$, $21^{-1} \bmod 5 = 1$, term $= 3 \cdot 21 = 63$.
- $i=2$: $M_2 = 15$, $15^{-1} \bmod 7 = 1$, term $= 2 \cdot 15 = 30$.
Sum $= (35 + 63 + 30) \bmod 105 = 128 \bmod 105 = 23$.

**Complexity:**
- **Time:** $O(k \log M)$ — one `modInverse` per congruence.
- **Space:** $O(1)$ — scalar accumulators.

**Edge Cases Checklist:**
- [ ] Intermediate products use `mulMod` so $M \le 10^{18}$ never overflows `long`
- [ ] `r[i]` normalized modulo `m[i]`

**Follow-Up Variations:**
- *Moduli not pairwise coprime:* Use iterative merging (see Problem 5).

**Also Solve:** [Problem 5](#problem-5-general-crt-for-non-coprime-moduli-hard--pattern-extended-gcd--crt-merging)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.061 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Count Reduced Proper Fractions up to N (`Medium` | Pattern: `Euler Totient Sieve`)

**Statement:**  
Given an integer $N$, count the number of reduced proper fractions $\frac{a}{b}$ such that $1 \le a < b \le N$ and $\gcd(a, b) = 1$.

**Examples:**
- **Example 1:** `N = 4` -> `5` (*Explanation: $1/2, 1/3, 2/3, 1/4, 3/4$.*)
- **Example 2:** `N = 5` -> `9` (*Explanation: Adds $1/5, 2/5, 3/5, 4/5$.*)

**Constraints:**
- $1 \le N \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** For each fixed denominator $b \ge 2$, the valid numerators are integers in $[1, b - 1]$ coprime to $b$.
2. **Data structure:** `int[] phi` of size $N + 1$.
3. **Algorithm sketch:** Compute $\phi(2 \dots N)$ with a sieve and sum them into a `long`.

</details>

**Approach:**  
By definition, $\phi(b)$ is the number of integers $a \in [1, b]$ with $\gcd(a, b) = 1$ (for $b \ge 2$, $a = b$ is never coprime to $b$). Thus the total count of reduced proper fractions is $\sum_{b=2}^{N} \phi(b)$. Using the multiplicative sieve $\phi(n) = n \prod_{p \mid n} (1 - 1/p)$ computes all values in $O(N \log \log N)$.

```java
// dsa/problems/BitMath/CountReducedFractions.java
public long countReducedFractions(int n) {
    if (n < 2) return 0;
    int[] phi = new int[n + 1];
    for (int i = 0; i <= n; i++) phi[i] = i;
    for (int i = 2; i <= n; i++) {
        if (phi[i] == i) {
            for (int j = i; j <= n; j += i) {
                phi[j] -= phi[j] / i;
            }
        }
    }
    long sum = 0;
    for (int i = 2; i <= n; i++) sum += phi[i];
    return sum;
}
```

**Dry Run:**  
For `N = 4`: `phi[2] = 1`, `phi[3] = 2`, `phi[4] = 2`. Sum $= 1 + 2 + 2 = 5$.

**Complexity:**
- **Time:** $O(N \log \log N)$ — harmonic prime sum.
- **Space:** $O(N)$ — `phi` array.

**Edge Cases Checklist:**
- [ ] `N < 2` returns `0`
- [ ] `sum` is `long` (for $N = 10^5$, $\sum \phi(b) \approx 3.04 \times 10^9 > \text{Integer.MAX\_VALUE}$)

**Follow-Up Variations:**
- *Coprime pairs $(a, b)$ with $1 \le a, b \le N$:* Equal to $2 \sum_{b=2}^N \phi(b) + 1$.

**Also Solve:** [05 — Sieve & Prime Factorisation](./05-sieve-and-prime-factorisation.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`200` cases, seed `42`) + max-constraint timing (`~1.383 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: General CRT for Non-Coprime Moduli (`Hard` | Pattern: `Extended GCD + CRT Merging`)

**Statement:**  
Given $k$ congruences $x \equiv r_i \pmod{m_i}$ where the moduli $m_i \ge 1$ are **not necessarily pairwise coprime**, find the smallest non-negative integer $x$ satisfying all congruences, or return `-1` if the system is inconsistent. Assume $\operatorname{lcm}(m_0, \dots, m_{k-1}) \le 10^{18}$.

**Examples:**
- **Example 1:** `r = [1, 3], m = [4, 6]` -> `9` (*Explanation: $9 \bmod 4 = 1$ and $9 \bmod 6 = 3$.*)
- **Example 2:** `r = [1, 2], m = [4, 6]` -> `-1` (*Explanation: $x \equiv 1 \pmod 4$ is odd, $x \equiv 2 \pmod 6$ is even — impossible.*)

**Constraints:**
- $1 \le k \le 20$, $m_i \ge 1$
- $\operatorname{lcm}(m_0, \dots, m_{k-1}) \le 10^{18}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** When $\gcd(m_1, m_2) > 1$, $M_i^{-1} \bmod m_i$ does not exist; merge two congruences at a time instead.
2. **Data structure:** Rolling `(r1, m1)` state + `extGcd` + `mulMod`.
3. **Algorithm sketch:** To merge $x \equiv r_1 \pmod{m_1}$ and $x \equiv r_2 \pmod{m_2}$, solve $k \cdot m_1 \equiv r_2 - r_1 \pmod{m_2}$. It is solvable iff $g = \gcd(m_1, m_2)$ divides $(r_2 - r_1)$; the merged modulus is $\operatorname{lcm}(m_1, m_2)$.

</details>

**Approach:**  
Maintain the running solution $x \equiv r_1 \pmod{m_1}$. To incorporate $x \equiv r_2 \pmod{m_2}$, write $x = r_1 + k \cdot m_1$, giving $k \cdot m_1 + t \cdot m_2 = r_2 - r_1$. Using `extGcd(m1, m2)` we get $g = \gcd(m_1, m_2)$ and $m_1 p + m_2 q = g$. If $(r_2 - r_1) \bmod g \neq 0$, return `-1`. Otherwise, $k \equiv p \cdot \frac{r_2 - r_1}{g} \pmod{m_2 / g}$, and the new state is $r_1' = (r_1 + k \cdot m_1) \bmod \operatorname{lcm}(m_1, m_2)$ with $m_1' = \operatorname{lcm}(m_1, m_2)$.

```java
// dsa/problems/BitMath/GeneralCRT.java
public long crtGeneral(long[] r, long[] m) {
    long r1 = ((r[0] % m[0]) + m[0]) % m[0];
    long m1 = m[0];
    for (int i = 1; i < r.length; i++) {
        long r2 = ((r[i] % m[i]) + m[i]) % m[i];
        long m2 = m[i];
        long[] eg = extGcd(m1, m2);
        long g = eg[0];
        if ((r2 - r1) % g != 0) return -1;
        long lcm = (m1 / g) * m2;
        long step = m2 / g;
        long diffDivG = (((r2 - r1) / g) % step + step) % step;
        long k = mulMod(((eg[1] % step) + step) % step, diffDivG, step);
        r1 = (r1 + mulMod(k, m1, lcm)) % lcm;
        m1 = lcm;
    }
    return r1;
}
```

**Dry Run:**  
For `r = [1, 3], m = [4, 6]`: `r1 = 1, m1 = 4`. Merge `(3, 6)`: `extGcd(4, 6)` -> `{2, -1, 1}`. `(3 - 1) % 2 == 0`. `lcm = (4 / 2) * 6 = 12`, `step = 6 / 2 = 3`. `diffDivG = 1`, `eg[1] mod 3 = 2`, `k = (2 * 1) % 3 = 2`. `r1 = (1 + 2 * 4) % 12 = 9`, `m1 = 12`. Returns `9`.

**Complexity:**
- **Time:** $O(k \log(\operatorname{lcm}))$ — one `extGcd` per congruence.
- **Space:** $O(\log(\operatorname{lcm}))$ — recursion stack of `extGcd`.

**Edge Cases Checklist:**
- [ ] Inconsistent remainders `(r2 - r1) % g != 0` return `-1`
- [ ] `(r2 - r1)` may be negative; normalize `diffDivG` modulo `step`
- [ ] Compute `lcm = (m1 / g) * m2` to avoid intermediate overflow

**Follow-Up Variations:**
- *Find smallest positive solution $x > 0$:* If `r1 == 0`, return `m1`.

**Also Solve:** [Problem 3](#problem-3-chinese-remainder-theorem-coprime-moduli-medium--pattern-chinese-remainder-theorem)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.031 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `% m` on a negative `long` without `+ m` | Negative remainder returned | Always normalize with `((x % m) + m) % m` |
| Multiplying `k * m1` in `long` when `m1 ~ 10^12` | Silent 64-bit overflow | Use `mulMod(k, m1, lcm)` via `BigInteger` |
| Computing `sum += phi[i]` in `int` for $N = 10^5$ | Integer overflow ($3.04 \times 10^9$) | Accumulate in `long sum` |

## 9. Interview Questions & Answers
<details>
<summary>1. When can you use Fermat's Little Theorem vs Extended GCD for modular inverse?</summary>

Fermat's Little Theorem ($a^{m-2} \bmod m$) only works when $m$ is **prime** and $m \nmid a$. Extended GCD works for **any** modulus $m \ge 2$ (prime or composite) as long as $\gcd(a, m) = 1$, and automatically detects when no inverse exists.

</details>

<details>
<summary>2. Why does the totient sieve initialize `phi[i] = i` and update `phi[j] -= phi[j] / p`?</summary>

Euler's product formula is $\phi(n) = n \prod_{p \mid n} \left(1 - \frac{1}{p}\right)$. Multiplying a running value by $(1 - 1/p)$ is identical to subtracting `val / p` once for each distinct prime factor $p$ of $n$.

</details>

## 10. Quick Revise Card
- **Recognise:** Linear equations $ax + by = c$, composite-modulus inverses, coprime counts, or simultaneous congruences.
- **Core Template (~10 lines):**
```java
// dsa/templates/ExtGcdCompact.java
long[] extGcd(long a, long b) {
    if (b == 0) return new long[]{a, 1, 0};
    long[] r = extGcd(b, a % b);
    return new long[]{r[0], r[2], r[1] - (a / b) * r[2]};
}
long modInverse(long a, long m) {
    long[] r = extGcd(((a % m) + m) % m, m);
    return r[0] != 1 ? -1 : ((r[1] % m) + m) % m;
}
```
- **Complexity:** `extGcd` $O(\log \min(a,b))$ | Totient sieve $O(N \log \log N)$.
- **Three Pitfalls:** (1) Negative `%` in Java, (2) 64-bit overflow in CRT products, (3) `int` overflow summing $\phi(n)$.
- **60-Second Spoken Recap:** "Extended GCD solves $ax + by = \gcd(a, b)$, which immediately gives solvability of Diophantine equations, general modular inverses when $\gcd(a, m) = 1$, and the merge step for non-coprime CRT."
- **Flashcards:**
  - **Q1:** Condition for $ax + by = c$ to have integer solutions? **A1:** $\gcd(a, b) \mid c$.
  - **Q2:** Condition for $a^{-1} \bmod m$ to exist? **A2:** $\gcd(a, m) = 1$.
  - **Q3:** What is $\phi(p)$ for prime $p$? **A3:** $p - 1$.
  - **Q4:** When are two congruences $x \equiv r_1 \pmod{m_1}$ and $x \equiv r_2 \pmod{m_2}$ consistent? **A4:** $\gcd(m_1, m_2) \mid (r_2 - r_1)$.
  - **Q5:** What is the step size between consecutive solutions $x$ of $ax + by = c$? **A5:** $b / \gcd(a, b)$.

## 11. Further Reading
- [Official Oracle JDK Docs — `BigInteger.modInverse`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigInteger.html#modInverse(java.math.BigInteger))

---

**Navigation:** [<- Previous](./07-combinatorics-and-ncr-mod-p.md) | [Module Index](./README.md) | [Next ->](./09-geometry-basics.md)
