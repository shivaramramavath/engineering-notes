# Fast Exponentiation & Matrix Power

> Compute $a^b \bmod m$ in $O(\log b)$ steps by squaring the base, and lift linear recurrences or graph walk counts to $O(k^3 \log n)$ via $k \times k$ matrix exponentiation.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [05 — Sieve & Prime Factorisation](./05-sieve-and-prime-factorisation.md), [Complexity & Analysis](../03-complexity-and-analysis/README.md) |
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
- **Definition:** Binary exponentiation decomposes an exponent $e$ in base $2$ so that $a^e$ is formed from at most $\lfloor \log_2 e \rfloor + 1$ squarings and multiplications. Matrix exponentiation applies the exact same repeated-squaring loop to a $k \times k$ transition matrix $T$, computing $T^n$ in $O(k^3 \log n)$ instead of $O(n k^2)$.
- **Problem-Statement Signals:**
  - *Compute $a^b \bmod (10^9 + 7)$ where $b \le 10^{18}$* -> direct scalar binary exponentiation.
  - *Find the $n$-th term of a linear recurrence ($f(n) = c_1 f(n-1) + \dots + c_k f(n-k)$) for $n \le 10^{18}$* -> $O(n)$ DP times out; build a $k \times k$ companion matrix and raise it to $n - k + 1$.
  - *Count walks of exact length $K \le 10^{12}$ in a small graph ($V \le 50$)* -> raise the adjacency matrix $A$ to $A^K$.
  - *Constraint cue* -> $n \ge 10^9$ with a fixed small state dimension $k \le 100$ points straight to matrix power.

## 2. Core Idea & Intuition
Instead of multiplying $a$ by itself $13$ times ($13 = 1101_2 = 8 + 4 + 1$), compute $a^1, a^2, a^4, a^8$ by repeated squaring and multiply into `res` whenever the current least-significant bit of `exp` is `1`.

```text
exp = 13 (1101_2), base = a, res = 1
  bit 0 = 1 -> res = 1 * a      = a^1,   base = a^2,  exp = 6 (110_2)
  bit 0 = 0 -> res unchanged,            base = a^4,  exp = 3 (11_2)
  bit 0 = 1 -> res = a^1 * a^4  = a^5,   base = a^8,  exp = 1 (1_2)
  bit 0 = 1 -> res = a^5 * a^8  = a^13,  base = a^16, exp = 0 -> done
```

Because matrix multiplication is associative (even though it is not commutative), the exact same loop works for any square matrix $T$ starting from the identity matrix $I$.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `long` arithmetic (`% MOD`) | Scalar modular power without overflow | $O(\log e)$ | `MOD <= 3e9` so `a * b` fits in signed 64-bit `long` (`9.22e18`) |
| `BigInteger.modPow` | Built-in arbitrary-precision modular power | $O(\log e \cdot \text{digits}^2)$ | Slower than primitive `long` loops for tight inner loops |
| `long[][]` | $k \times k$ transition / adjacency matrix | $O(k^3 \log n)$ | Skip zero entries `if (A[i][k] == 0) continue;` for sparse matrices |

## 4. The Template(s)
```java
// dsa/templates/FastExponentiationTemplate.java
public final class FastExponentiationTemplate {
    public static long modPow(long base, long exp, long mod) {
        long res = 1 % mod;
        base = ((base % mod) + mod) % mod;
        while (exp > 0) {
            if ((exp & 1L) == 1L) {
                res = (res * base) % mod;
            }
            base = (base * base) % mod;
            exp >>= 1;
        }
        return res;
    }

    public static long[][] matMul(long[][] A, long[][] B, long mod) {
        int n = A.length;
        long[][] C = new long[n][n];
        for (int i = 0; i < n; i++) {
            for (int k = 0; k < n; k++) {
                if (A[i][k] == 0) continue;
                long aik = A[i][k];
                for (int j = 0; j < n; j++) {
                    C[i][j] = (C[i][j] + aik * B[k][j]) % mod;
                }
            }
        }
        return C;
    }

    public static long[][] matPow(long[][] A, long exp, long mod) {
        int n = A.length;
        long[][] res = new long[n][n];
        for (int i = 0; i < n; i++) res[i][i] = 1;
        while (exp > 0) {
            if ((exp & 1L) == 1L) res = matMul(res, A, mod);
            A = matMul(A, A, mod);
            exp >>= 1;
        }
        return res;
    }
}
```

## 5. Variations & How the Template Changes
- **Negative integer exponent (`double x, int n`):** Widen `n` to `long exp = n` before negating (`Integer.MIN_VALUE` overflows `int` on `-n`), then set `x = 1.0 / x; exp = -exp;`.
- **Modular inverse via Fermat's Little Theorem:** When `mod` is prime and `a % mod != 0`, $a^{-1} \equiv a^{\text{mod} - 2} \pmod{\text{mod}}$.
- **Large exponent given as a digit array:** Process digits left-to-right: `res = modPow(res, 10) * modPow(a, digit) % mod`.
- **Affine / constant-term recurrences:** For $f(n) = a f(n-1) + c$, append a constant `1` to the state vector $\begin{bmatrix} f(n) \\ 1 \end{bmatrix}$ and use a $2 \times 2$ matrix $\begin{bmatrix} a & c \\ 0 & 1 \end{bmatrix}$.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Scalar `modPow`** | $O(\log e)$ | $O(1)$ | At most $63$ squarings for 64-bit `exp` |
| **Matrix `matPow` ($k \times k$)** | $O(k^3 \log n)$ | $O(k^2)$ | Allocates $O(\log n)$ temporary matrices unless buffers are reused |

## 7. Practice Problems

### Problem 1: Power Function with Negative Exponents (`Easy` | Pattern: `Binary Exponentiation`)

> **See also:** LeetCode 50 (Pow(x, n))

**Statement:**  
Given a floating-point number $x$ and a 32-bit signed integer $n$, compute $x^n$ in $O(\log |n|)$ multiplications without overflowing on extreme negative exponents.

**Examples:**
- **Example 1:** `x = 2.0, n = 10` -> `1024.0` (*Explanation: $2^{10} = 1024$.*)
- **Example 2:** `x = 2.0, n = -2` -> `0.25` (*Explanation: $2^{-2} = 1 / 4 = 0.25$.*)

**Constraints:**
- $-100.0 < x < 100.0$
- $-2^{31} \le n \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Repeated multiplication takes $O(|n|)$ and times out for $n = 2^{31} - 1$; halving $n$ takes $O(\log |n|)$.
2. **Data structure:** A single `long` variable `exp` holds $|n|$ safely.
3. **Algorithm sketch:** If `exp < 0`, invert `x = 1.0 / x` and negate `exp`; then run binary exponentiation.

</details>

**Approach:**  
Negating `Integer.MIN_VALUE` (`-2147483648`) as an `int` wraps around to itself. Casting `n` to `long` first avoids the overflow, and the standard squaring loop finishes in at most 32 iterations.

```java
// dsa/problems/BitMath/PowerWithNegativeExponents.java
public double myPow(double x, int n) {
    long exp = n;
    if (exp < 0) {
        x = 1.0 / x;
        exp = -exp;
    }
    double res = 1.0;
    while (exp > 0) {
        if ((exp & 1L) == 1L) {
            res *= x;
        }
        x *= x;
        exp >>= 1;
    }
    return res;
}
```

**Dry Run:**  
For `x = 2.0, n = -2`: `exp = 2, x = 0.5, res = 1.0`. Iteration 1 (`exp = 2`, bit 0 is `0`): `x = 0.25, exp = 1`. Iteration 2 (`exp = 1`, bit 0 is `1`): `res = 0.25, x = 0.0625, exp = 0`. Returns `0.25`.

**Complexity:**
- **Time:** $O(\log |n|)$ — `exp` halves every iteration.
- **Space:** $O(1)$ — constant scalar variables.

**Edge Cases Checklist:**
- [ ] `n = 0` returns `1.0`
- [ ] `n = Integer.MIN_VALUE` handled via `long exp = n`
- [ ] `x = 1.0` or `x = -1.0` with `Integer.MIN_VALUE` returns `1.0`

**Follow-Up Variations:**
- *Recursive implementation:* Uses $O(\log |n|)$ call stack; iterative uses $O(1)$ space.

**Also Solve:** [Problem 2](#problem-2-modular-power-with-large-array-exponent-medium--pattern-binary-exponentiation--digit-folding)

**Verified:** Unit tests (`5` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.000 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Modular Power with Large Array Exponent (`Medium` | Pattern: `Binary Exponentiation / Digit Folding`)

> **See also:** LeetCode 372 (Super Pow)

**Statement:**  
Given a positive integer $a$ and an array of decimal digits `b` representing a non-negative integer $B$ (most-significant digit first), compute $a^B \bmod 1337$.

**Examples:**
- **Example 1:** `a = 2, b = [3]` -> `8` (*Explanation: $2^3 \bmod 1337 = 8$.*)
- **Example 2:** `a = 2, b = [1, 0]` -> `1024` (*Explanation: $2^{10} \bmod 1337 = 1024$.*)

**Constraints:**
- $1 \le a \le 2^{31} - 1$
- $1 \le b.\text{length} \le 2 \times 10^4$, $0 \le b[i] \le 9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $B$ has up to $20{,}000$ digits, so it does not fit in `long`.
2. **Data structure:** No big-integer class needed; use Horner's rule in the exponent.
3. **Algorithm sketch:** Since $a^{10 k + d} = (a^k)^{10} \cdot a^d$, scan `b` left-to-right updating `res = res^10 * a^d % 1337`.

</details>

**Approach:**  
Horner's rule turns $B = (\dots((d_0 \cdot 10 + d_1) \cdot 10 + d_2)\dots)$ into nested powers: raising the running result to the 10th power and multiplying by $a^{d_i}$ modulo `1337`. Each digit step takes $O(\log 10) = O(1)$ modular multiplications.

```java
// dsa/problems/BitMath/SuperPow.java
public int superPow(int a, int[] b) {
    final int mod = 1337;
    a %= mod;
    int res = 1;
    for (int digit : b) {
        res = (modPowInt(res, 10, mod) * modPowInt(a, digit, mod)) % mod;
    }
    return res;
}

private int modPowInt(int base, int exp, int mod) {
    int res = 1;
    base %= mod;
    while (exp > 0) {
        if ((exp & 1) == 1) res = (res * base) % mod;
        base = (base * base) % mod;
        exp >>= 1;
    }
    return res;
}
```

**Dry Run:**  
For `a = 2, b = [1, 0]`: initially `res = 1`. Digit `1`: `res = (1^10 * 2^1) % 1337 = 2`. Digit `0`: `res = (2^10 * 2^0) % 1337 = 1024`.

**Complexity:**
- **Time:** $O(L)$ where $L = b.\text{length}$ (each digit does constant work).
- **Space:** $O(1)$ — no extra arrays.

**Edge Cases Checklist:**
- [ ] `a >= 1337` reduced upfront via `a %= 1337`
- [ ] `digit = 0` returns `1` from `modPowInt`
- [ ] `a % 1337 == 0` with `b = [0]` gives `1` ($0^0 \equiv 1$)

**Follow-Up Variations:**
- *Prime modulus:* Reduce $B \bmod (p - 1)$ via Fermat's Little Theorem first if $\gcd(a, p) = 1$.

**Also Solve:** [Problem 3](#problem-3-count-valid-digit-strings-by-position-parity-medium--pattern-modular-binary-exponentiation)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.685 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Count Valid Digit Strings by Position Parity (`Medium` | Pattern: `Modular Binary Exponentiation`)

> **See also:** LeetCode 1922 (Count Good Numbers)

**Statement:**  
A numeric string of length $n$ (leading zeros allowed) is *parity-valid* if every even-indexed character (`0, 2, 4, ...`) is an even digit (`0, 2, 4, 6, 8`) and every odd-indexed character (`1, 3, 5, ...`) is a prime digit (`2, 3, 5, 7`). Return the count of parity-valid strings of length $n$ modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `n = 1` -> `5` (*Explanation: Only index 0 exists, with 5 even digits.*)
- **Example 2:** `n = 4` -> `400` (*Explanation: $5 \times 4 \times 5 \times 4 = 400$.*)

**Constraints:**
- $1 \le n \le 10^{15}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Positions are independent; the answer is a product of $5$s and $4$s.
2. **Data structure:** Pure `long` arithmetic with `MOD = 1_000_000_007L`.
3. **Algorithm sketch:** There are $\lceil n / 2 \rceil = (n + 1) / 2$ even indices and $\lfloor n / 2 \rfloor = n / 2$ odd indices. Compute $5^{(n+1)/2} \cdot 4^{n/2} \bmod (10^9 + 7)$.

</details>

**Approach:**  
Since each position's choice is independent of all others, the total count is $5^{\lceil n/2 \rceil} \cdot 4^{\lfloor n/2 \rfloor} \bmod (10^9 + 7)$. With $n \le 10^{15}$, an $O(n)$ loop would time out, while two calls to `modPow` finish in ~100 operations.

```java
// dsa/problems/BitMath/CountParityValidStrings.java
public int countGoodStrings(long n) {
    final long mod = 1_000_000_007L;
    long evenCount = (n + 1) / 2;
    long oddCount = n / 2;
    long ans = (modPow(5, evenCount, mod) * modPow(4, oddCount, mod)) % mod;
    return (int) ans;
}

private long modPow(long base, long exp, long mod) {
    long res = 1;
    base %= mod;
    while (exp > 0) {
        if ((exp & 1L) == 1L) res = (res * base) % mod;
        base = (base * base) % mod;
        exp >>= 1;
    }
    return res;
}
```

**Dry Run:**  
For `n = 4`: `evenCount = 2`, `oddCount = 2`. `modPow(5, 2) = 25`, `modPow(4, 2) = 16`. `(25 * 16) % MOD = 400`.

**Complexity:**
- **Time:** $O(\log n)$ — two binary exponentiations.
- **Space:** $O(1)$ — scalar variables only.

**Edge Cases Checklist:**
- [ ] `n = 1` gives `oddCount = 0`, `4^0 = 1`, returning `5`
- [ ] `n = 10^15` uses `long` for `n` and `evenCount`

**Follow-Up Variations:**
- *Adjacent digits must differ:* Switch from independent multiplication to a $10 \times 10$ or $2 \times 2$ matrix power.

**Also Solve:** [Problem 4](#problem-4-nth-tribonacci-like-linear-recurrence-medium--pattern-matrix-exponentiation)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.001 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Nth Tribonacci-Like Linear Recurrence (`Medium` | Pattern: `Matrix Exponentiation`)

**Statement:**  
Given initial values $f(0), f(1), f(2)$ and non-negative integer coefficients $a, b, c$, a sequence is defined for $n \ge 3$ by:
$$f(n) = (a \cdot f(n-1) + b \cdot f(n-2) + c \cdot f(n-3)) \bmod (10^9 + 7).$$
Find $f(n)$ for a given $n$ up to $10^{18}$.

**Examples:**
- **Example 1:** `n = 4, f0 = 0, f1 = 1, f2 = 1, a = 1, b = 1, c = 1` -> `4` (*Explanation: $f(3)=2, f(4)=4$.*)
- **Example 2:** `n = 25, f0 = 0, f1 = 1, f2 = 1, a = 1, b = 1, c = 1` -> `1389537` (*Explanation: 25th standard Tribonacci number.*)

**Constraints:**
- $0 \le n \le 10^{18}$
- $0 \le f(0), f(1), f(2), a, b, c \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Linear recurrence of order $3$ with $n \le 10^{18}$.
2. **Data structure:** $3 \times 3$ transition matrix `trans` over `long[][]`.
3. **Algorithm sketch:** $\begin{bmatrix} f(k) \\ f(k-1) \\ f(k-2) \end{bmatrix} = T^{k-2} \begin{bmatrix} f(2) \\ f(1) \\ f(0) \end{bmatrix}$ where row 0 of $T$ is $[a, b, c]$.

</details>

**Approach:**  
Handle base cases $n \in \{0, 1, 2\}$ directly. For $n \ge 3$, raise the $3 \times 3$ companion matrix to the power $n - 2$ and take the dot product of its top row with $[f(2), f(1), f(0)]^T$ modulo $10^9 + 7$.

```java
// dsa/problems/BitMath/TribonacciRecurrence.java
public int solveRecurrence(long n, long f0, long f1, long f2, long a, long b, long c) {
    final long mod = 1_000_000_007L;
    if (n == 0) return (int) (f0 % mod);
    if (n == 1) return (int) (f1 % mod);
    if (n == 2) return (int) (f2 % mod);

    long[][] trans = {
        {a % mod, b % mod, c % mod},
        {1, 0, 0},
        {0, 1, 0}
    };
    long[][] powered = matPow(trans, n - 2, mod);
    long ans = (powered[0][0] * (f2 % mod) % mod
              + powered[0][1] * (f1 % mod) % mod
              + powered[0][2] * (f0 % mod) % mod) % mod;
    return (int) ans;
}
```

**Dry Run:**  
For `n = 4, f0 = 0, f1 = 1, f2 = 1, a = b = c = 1`: `n - 2 = 2`. $T^2$ has top row `[2, 2, 1]`. Dot product with `[1, 1, 0]` is `2*1 + 2*1 + 1*0 = 4`.

**Complexity:**
- **Time:** $O(3^3 \log n) = O(\log n)$ — constant-size $3 \times 3$ matrices.
- **Space:** $O(1)$ — fixed $3 \times 3$ arrays.

**Edge Cases Checklist:**
- [ ] `n = 0, 1, 2` return `f0 % MOD`, `f1 % MOD`, `f2 % MOD`
- [ ] Inputs $> 10^9$ reduced modulo `MOD` before multiplication

**Follow-Up Variations:**
- *Prefix sum of recurrence $\sum_{i=0}^n f(i)$:* Add a 4th state `sum` to the vector and expand the matrix to $4 \times 4$.

**Also Solve:** [Problem 5](#problem-5-count-fixed-length-walks-in-a-directed-graph-hard--pattern-adjacency-matrix-power)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.014 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Count Fixed-Length Walks in a Directed Graph (`Hard` | Pattern: `Adjacency Matrix Power`)

**Statement:**  
Given a directed graph with $V$ vertices (represented as an $V \times V$ adjacency matrix `adj` where `adj[u][v]` is the number of directed edges from $u$ to $v$), a start vertex $s$, a target vertex $t$, and an integer $K$, return the number of distinct walks of exact length $K$ from $s$ to $t$ modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `V = 3, K = 2, adj = [[0,1,1],[1,0,1],[1,1,0]], s = 0, t = 0` -> `2` (*Explanation: $0 \to 1 \to 0$ and $0 \to 2 \to 0$.*)
- **Example 2:** `V = 3, K = 3, s = 0, t = 1` -> `3` (*Explanation: Three length-3 walks end at vertex 1.*)

**Constraints:**
- $1 \le V \le 50$, $0 \le s, t < V$
- $0 \le K \le 10^{12}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Counting paths/walks of exact length $K$ where $K$ is huge ($10^{12}$) and $V$ is small ($\le 50$).
2. **Data structure:** $V \times V$ `long[][]` matrix.
3. **Algorithm sketch:** Entry $(s, t)$ of $A^K$ equals the number of walks of length $K$ from $s$ to $t$.

</details>

**Approach:**  
By induction on $K$, $(A^K)_{u, v} = \sum_w (A^{K-1})_{u, w} \cdot A_{w, v}$ counts every length-$K$ walk from $u$ to $v$. For $K = 0$, $A^0 = I$, which gives `1` if $s = t$ and `0` otherwise. Computing $A^K$ by binary exponentiation takes $O(V^3 \log K)$.

```java
// dsa/problems/BitMath/CountFixedLengthWalks.java
public int countWalks(int n, int[][] adj, int s, int t, long k) {
    final long mod = 1_000_000_007L;
    long[][] mat = new long[n][n];
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            mat[i][j] = adj[i][j] % mod;
        }
    }
    long[][] powered = matPow(mat, k, mod);
    return (int) powered[s][t];
}
```

**Dry Run:**  
On the 3-cycle-complete graph (`adj` with 0 on diagonal, 1 off-diagonal), $A^2$ has `2` on the diagonal (e.g., $(0,0)$ from $0 \to 1 \to 0$ and $0 \to 2 \to 0$) and `1` off-diagonal.

**Complexity:**
- **Time:** $O(V^3 \log K)$ — $\approx 40$ matrix multiplications of size $50 \times 50$ ($\approx 5 \times 10^6$ ops).
- **Space:** $O(V^2)$ — storing the $V \times V$ matrices.

**Edge Cases Checklist:**
- [ ] `k = 0` returns `1` when `s == t`, `0` otherwise
- [ ] Self-loops (`adj[u][u] > 0`) and parallel edges (`adj[u][v] > 1`) work naturally

**Follow-Up Variations:**
- *Walks of length $\le K$:* Add a sink/accumulator column or double the matrix to $2V \times 2V$ to accumulate $\sum_{i=0}^K A^i$.

**Also Solve:** [Problem 4](#problem-4-nth-tribonacci-like-linear-recurrence-medium--pattern-matrix-exponentiation)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~4.484 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Negating `int n = Integer.MIN_VALUE` directly | Infinite loop or `0` returned | Cast `long exp = n;` before `exp = -exp;` |
| Accumulating `C[i][j] += A[i][k] * B[k][j]` without `% MOD` inside inner loop | `long` overflow when $k$ is large | Take `% MOD` on every addition (or use `128`-bit/deferred mod only when safe) |
| Multiplying `res = matMul(res, A)` in wrong order for non-square / vector ops | Wrong recurrence term | Keep $T \cdot v$ consistent: row $i$ of $T$ defines new state $i$ |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does `modPow` require `MOD <= 3 * 10^9` when multiplying two `long` values?</summary>

Signed 64-bit `long` maxes out at $\approx 9.22 \times 10^{18}$. Since $(M - 1)^2$ must not overflow before `% M` is applied, we need $M \le \lfloor \sqrt{9.22 \times 10^{18}} \rfloor \approx 3.03 \times 10^9$. For larger moduli up to $10^{18}$, use `BigInteger.modPow` or modular multiplication via Russian peasant / `Math.multiplyHigh`.

</details>

<details>
<summary>2. How do you optimize `matMul` in Java for cache locality and sparse matrices?</summary>

Iterate in `i - k - j` order instead of `i - j - k` so both `C[i]` and `B[k]` are accessed sequentially in row-major order, and add `if (A[i][k] == 0) continue;` to skip empty transitions.

</details>

## 10. Quick Revise Card
- **Recognise:** Huge exponent ($b \le 10^{18}$) or huge step count ($n \le 10^{18}$) with small fixed state dimension $k$.
- **Core Template (~10 lines):**
```java
// dsa/templates/ModPowCompact.java
long modPow(long base, long exp, long mod) {
    long res = 1;
    base %= mod;
    while (exp > 0) {
        if ((exp & 1L) == 1L) res = (res * base) % mod;
        base = (base * base) % mod;
        exp >>= 1;
    }
    return res;
}
```
- **Complexity:** Scalar $O(\log e)$ time / $O(1)$ space | Matrix $O(k^3 \log n)$ time / $O(k^2)$ space.
- **Three Pitfalls:** (1) `Integer.MIN_VALUE` negation overflow, (2) forgetting `% mod` on `base` or intermediate sums, (3) wrong base-case exponent offset (`n - 2` vs `n`).
- **60-Second Spoken Recap:** "Square the base while halving the exponent; whenever the exponent's low bit is 1, multiply the current base into the result. Because matrix multiplication is associative, the same loop raises any $k \times k$ transition matrix to $n$ in $O(k^3 \log n)$."
- **Flashcards:**
  - **Q1:** Why use `long exp = n` in `myPow(x, n)`? **A1:** `-Integer.MIN_VALUE` overflows 32-bit `int`.
  - **Q2:** What is $a^{-1} \bmod p$ for prime $p$? **A2:** $a^{p-2} \bmod p$ via Fermat's Little Theorem.
  - **Q3:** What does $(A^K)_{u,v}$ represent for adjacency matrix $A$? **A3:** Number of walks of exact length $K$ from $u$ to $v$.
  - **Q4:** Best loop order for `matMul` in Java? **A4:** `i -> k -> j` for sequential row access and zero-skipping.
  - **Q5:** How to handle a constant term $+c$ in matrix recurrence? **A5:** Append a `1` entry to the state vector.

## 11. Further Reading
- [Official Oracle JDK Docs — `BigInteger.modPow`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigInteger.html#modPow(java.math.BigInteger,java.math.BigInteger))

---

**Navigation:** [<- Previous](./05-sieve-and-prime-factorisation.md) | [Module Index](./README.md) | [Next ->](./07-combinatorics-and-ncr-mod-p.md)
