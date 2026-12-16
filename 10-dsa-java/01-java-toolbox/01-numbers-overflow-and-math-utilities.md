# 01 — Numbers, Overflow & Math Utilities

> Prevent silent 32-bit integer overflow in binary search, comparators, products, and modular arithmetic.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [00 — Shared Classes](./00-shared-classes.md) |
| **Estimated Time** | 30–40 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [32-Bit vs 64-Bit Bounds](#1-32-bit-vs-64-bit-bounds)
2. [Safe Midpoint in Binary Search](#2-safe-midpoint-in-binary-search)
3. [Overflow-Safe `Comparator` & `Math.*Exact`](#3-overflow-safe-comparator--mathexact)
4. [`long` Promotion & Modular Arithmetic (`1_000_000_007L`)](#4-long-promotion--modular-arithmetic-1_000_000_007l)
5. [GCD, LCM & Fast Modular Exponentiation](#5-gcd-lcm--fast-modular-exponentiation)
6. [Common Mistakes](#6-common-mistakes)
7. [Quick Revise Card](#7-quick-revise-card)

---

## 1. 32-Bit vs 64-Bit Bounds

Java's `int` is signed 32-bit two's complement; `long` is signed 64-bit:

| Type | Minimum | Maximum | Typical DSA Rule |
| :--- | :--- | :--- | :--- |
| `int` | `-2_147_483_648` ($\approx -2.14 \times 10^9$) | `2_147_483_647` ($\approx 2.14 \times 10^9$) | Safe for single values $\le 10^9$; **unsafe** for sums/products of $10^9$ values |
| `long` | $\approx -9.22 \times 10^{18}$ | $\approx 9.22 \times 10^{18}$ | Use for prefix sums, products of two `int`s, and DP counts |

Java does **not** throw an exception on `int` overflow—it wraps around silently (`Integer.MAX_VALUE + 1 == Integer.MIN_VALUE`).

---

## 2. Safe Midpoint in Binary Search

When `left + right > Integer.MAX_VALUE` (e.g., `left = 1_500_000_000`, `right = 2_000_000_000`), `(left + right) / 2` overflows to a negative number and crashes with `ArrayIndexOutOfBoundsException`.

```java
// dsa/toolbox/NumbersAndMath.java — Safe midpoint
int mid = left + (right - left) / 2;
// Alternative for non-negative indices:
int midUnsigned = (left + right) >>> 1;
```

---

## 3. Overflow-Safe `Comparator` & `Math.*Exact`

### Never Subtract in a `Comparator`
If `a = Integer.MIN_VALUE` and `b = 1`, `a - b` overflows to `Integer.MAX_VALUE` (positive!), telling the sort algorithm `Integer.MIN_VALUE > 1`.

```java
// dsa/toolbox/NumbersAndMath.java — Safe Comparator vs overflow trap
// BAD: (a, b) -> a - b   <-- overflows when a = Integer.MIN_VALUE, b = 1!
// GOOD:
Comparator<Integer> safeAsc = Integer::compare;
Comparator<int[]> byFirst = (a, b) -> Integer.compare(a[0], b[0]);
```

### Fail-Fast Arithmetic with `Math.addExact` / `Math.multiplyExact`
When you want an immediate `ArithmeticException` instead of silent wrap-around (for example in bounds checking or custom assertions):

```java
// dsa/toolbox/NumbersAndMath.java — Math.*Exact
int sum = Math.addExact(a, b);       // throws ArithmeticException on overflow
long prod = Math.multiplyExact(x, y); // throws ArithmeticException on 64-bit overflow
```

---

## 4. `long` Promotion & Modular Arithmetic (`1_000_000_007L`)

In Java, `int * int` is evaluated as `int` **before** assignment to a `long`:

```java
// dsa/toolbox/NumbersAndMath.java — Promotion & MOD
final long MOD = 1_000_000_007L;

// BAD: long prod = a * b;            // multiplies as 32-bit int first!
// GOOD: cast at least one operand to long before multiplying
long prod = (long) a * b;
long modProd = ((a % MOD) * (b % MOD)) % MOD;

// Safe modular subtraction (avoids negative remainder in Java)
long modSub = ((a - b) % MOD + MOD) % MOD;
```

> **Note:** In Java, `-3 % 5 == -3` (remainder keeps the dividend's sign). Always add `MOD` and take `% MOD` again after subtraction.

---

## 5. GCD, LCM & Fast Modular Exponentiation

```java
// dsa/toolbox/NumbersAndMath.java — GCD, LCM, and modPow
public static long gcd(long a, long b) {
    while (b != 0) {
        long t = a % b;
        a = b;
        b = t;
    }
    return Math.abs(a);
}

// Divide before multiplying to avoid unnecessary overflow
public static long lcm(long a, long b) {
    if (a == 0 || b == 0) return 0;
    return Math.abs(a / gcd(a, b) * b);
}

public static long modPow(long base, long exp, long mod) {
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

- **Time Complexity:** `gcd` is $O(\log(\min(a, b)))$; `modPow` is $O(\log(\text{exp}))$.
- **Space Complexity:** $O(1)$ iterative.

**Verified:** Unit tests (`Math.addExact`, safe `mid` at $1.5 \times 10^9$–$2.0 \times 10^9$, `Integer.compare` on `MIN_VALUE`/`MAX_VALUE`, `gcd`) + randomized stress test for `modPow` against naive multiplication (`2,000` cases, seed `42`) passed on JDK `25.0.1` (`-Xlint:all`).

---

## 6. Common Mistakes

| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| `(left + right) / 2` | Negative index / `ArrayIndexOutOfBoundsException` | `left + (right - left) / 2` |
| `(a, b) -> a - b` | Wrong sort order on negative extremes | `Integer.compare(a, b)` |
| `long x = a * b;` (`int a, b`) | Silent 32-bit overflow before widening | `long x = (long) a * b;` |
| `(a - b) % MOD` | Negative modular result | `((a - b) % MOD + MOD) % MOD` |

---

## 7. Quick Revise Card

- **Safe `mid`:** `l + (r - l) / 2` or `(l + r) >>> 1`.
- **Safe `Comparator`:** `Integer.compare(a, b)` / `Long.compare(a, b)`.
- **Widen First:** `(long) a * b`, never `(long) (a * b)`.
- **Negative Modulo:** `((x % MOD) + MOD) % MOD`.

---

**Navigation:** [<- Previous](./00-shared-classes.md) | [Module Index](./README.md) | [Next ->](./02-strings-chars-and-stringbuilder.md)
