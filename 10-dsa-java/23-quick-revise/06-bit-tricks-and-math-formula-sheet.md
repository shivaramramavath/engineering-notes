# 06 — Bit Tricks & Math Formula Sheet

> High-yield bitwise identities, modular arithmetic, number theory, combinatorics, and coordinate geometry formulas in Java.

---

## 1. Bitwise Identities & Java Bit Intrinsics

| Expression | Meaning / Effect | Notes |
| :--- | :--- | :--- |
| `x & 1` | `1` if odd, `0` if even | Works for negative `int` too (unlike `x % 2 == 1`) |
| `x & (x - 1)` | Clears the lowest set bit | Basis of Brian Kernighan's bit-count loop |
| `x & -x` | Isolates the lowest set bit | Used in Fenwick Tree (`i += i & -i`) |
| `x > 0 && (x & (x - 1)) == 0` | Checks if `x` is a power of 2 | Must guard `x > 0` (`0` and `Integer.MIN_VALUE` edge cases) |
| `(mask >> i) & 1` | Reads bit `i` (`0` or `1`) | Use `(mask >>> i) & 1L` for 64-bit `long` masks |
| `mask \| (1 << i)` | Sets bit `i` | Use `1L << i` if `i >= 32` |
| `mask & ~(1 << i)` | Clears bit `i` | — |
| `mask ^ (1 << i)` | Toggles bit `i` | `x ^ x == 0`, `x ^ 0 == x` |
| `Integer.bitCount(x)` | Population count ($O(1)$ CPU instruction) | Also `Long.bitCount(x)` |
| `Integer.numberOfLeadingZeros(x)` | Leading zeros (`31 - floor(log2(x))` for `x > 0`) | Also `numberOfTrailingZeros(x)` |

### Enumerating All Non-Empty Submasks of `mask`

Total work across all `mask` in $[0, 2^n)$ is $O(3^n)$, not $O(4^n)$.

```java
// dsa/math/BitmaskSubsets.java
for (int sub = mask; sub > 0; sub = (sub - 1) & mask) {
    // process non-empty submask `sub`
}
```

---

## 2. Modular Arithmetic

Let $M = 10^9 + 7$ (prime) or $998244353$ (prime).

- **Addition:** `(a + b) % M` (if `a, b < M`, `(a + b >= M ? a + b - M : a + b)` avoids `%`).
- **Subtraction:** `((a - b) % M + M) % M`.
- **Multiplication:** `(long) a * b % M` (always widen to `long` first).
- **Division ($a / b \bmod M$, prime $M$):** $a \cdot b^{M - 2} \bmod M$ (Fermat's Little Theorem, requires $\gcd(b, M) = 1$).

```java
// dsa/math/ModPow.java
static long modPow(long base, long exp, long mod) {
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

---

## 3. GCD, LCM & Primes

- **Euclidean GCD:** $\gcd(a, b) = \gcd(b, a \bmod b)$, $\gcd(a, 0) = |a|$. Time: $O(\log(\min(a, b)))$.
- **Overflow-Safe LCM:** $\text{lcm}(a, b) = (a / \gcd(a, b)) \times b$ (divide **before** multiplying!).
- **Bézout's Identity:** $ax + by = c$ has integer solutions iff $\gcd(a, b) \mid c$.
- **Sieve of Eratosthenes:** Marks composites up to $N$ in $O(N \log \log N)$ time, $O(N)$ space.

```java
// dsa/math/NumberTheory.java
static long gcd(long a, long b) {
    while (b != 0) {
        long t = a % b;
        a = b;
        b = t;
    }
    return Math.abs(a);
}

static boolean[] sieve(int n) {
    boolean[] isPrime = new boolean[n + 1];
    Arrays.fill(isPrime, 2, n + 1, true);
    for (int p = 2; (long) p * p <= n; p++) {
        if (isPrime[p]) {
            for (int m = p * p; m <= n; m += p) {
                isPrime[m] = false;
            }
        }
    }
    return isPrime;
}
```

- **Divisor Formulas:** If $n = \prod p_i^{e_i}$, then:
  - Number of divisors: $d(n) = \prod (e_i + 1)$ (bounded by $\approx 2\sqrt{n}$, typically $\le 1344$ for $n \le 10^9$).
  - Sum of divisors: $\sigma(n) = \prod \frac{p_i^{e_i + 1} - 1}{p_i - 1}$.

---

## 4. Combinatorics & Series

| Formula | Expression | Notes |
| :--- | :--- | :--- |
| Arithmetic progression sum | $\frac{n (a_1 + a_n)}{2} = \frac{n (2a_1 + (n - 1)d)}{2}$ | First $n$ integers: $\frac{n(n+1)}{2}$ |
| Sum of squares | $\sum_{i=1}^n i^2 = \frac{n(n+1)(2n+1)}{6}$ | — |
| Geometric progression sum | $a \frac{r^n - 1}{r - 1}$ ($r \ne 1$) | Infinite ($|r| < 1$): $\frac{a}{1 - r}$ |
| Combinations | $\binom{n}{k} = \frac{n!}{k!(n - k)!}$ | Pascal's identity: $\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$ |
| Stars and Bars | $\binom{n + k - 1}{k - 1}$ | $n$ identical items into $k$ distinct bins (empty allowed) |
| Catalan Number | $C_n = \frac{1}{n + 1} \binom{2n}{n}$ | Valid parens, BST shapes, full binary trees ($1, 1, 2, 5, 14, 42, \dots$) |
| Inclusion-Exclusion | $\|A \cup B\| = \|A\| + \|B\| - \|A \cap B\|$ | Generalized: alternating sum over non-empty intersections |

```java
// dsa/math/CombMod.java
static long nCr(int n, int r, long[] fact, long[] invFact, long mod) {
    if (r < 0 || r > n) return 0;
    return fact[n] * invFact[r] % mod * invFact[n - r] % mod;
}
```

---

## 5. Geometry & Grid Distances

- **Euclidean Distance Squared:** $(x_1 - x_2)^2 + (y_1 - y_2)^2$ (keep squared to avoid `double` precision loss).
- **Manhattan Distance ($L_1$):** $|x_1 - x_2| + |y_1 - y_2|$ (4-directional grid steps).
- **Chebyshev Distance ($L_\infty$):** $\max(|x_1 - x_2|, |y_1 - y_2|)$ (8-directional grid steps).
  - *Trick:* Rotating $(x, y) \mapsto (x + y, x - y)$ converts Manhattan distance to Chebyshev distance!
- **2D Cross Product (Orientation):** For $A, B, C$, compute $\text{cross} = (x_B - x_A)(y_C - y_A) - (y_B - y_A)(x_C - x_A)$ (use `long`):
  - $> 0$: counter-clockwise (left turn)
  - $< 0$: clockwise (right turn)
  - $= 0$: collinear
- **Shoelace Formula (Polygon Area):** $2 \cdot \text{Area} = \left|\sum_{i=0}^{n-1} (x_i y_{(i+1)\bmod n} - y_i x_{(i+1)\bmod n})\right|$.

---

**Navigation:** [<- Previous](./05-common-mistakes-checklist.md) | [Module Index](./README.md) | [Next ->](./07-templates-on-one-page-per-topic.md)
