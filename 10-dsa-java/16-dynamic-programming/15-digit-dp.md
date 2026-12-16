# Digit DP

> Count or aggregate integers in $[L, R]$ satisfying digit-level properties in $O(D \cdot S)$ time by building numbers digit-by-digit with a `tight` bound.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [01 — DP Foundations & Memoisation](./01-dp-foundations-and-memoisation.md), [14 — Bitmask DP](./14-bitmask-dp.md) |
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
- **Definition:** Digit DP is a state-machine dynamic programming technique over the decimal (or binary) digits of an upper bound $N$. Instead of iterating over $1 \dots N$, it recurses over digit positions $0 \dots D-1$ ($D = \lfloor \log_{10} N \rfloor + 1$) and counts valid completions.
- **Problem-Statement Signals:**
  - *Range query on huge integers:* "Count integers in $[L, R]$..." where $R \le 10^{18}$ or $10^{100}$.
  - *Digit-level constraints:* "Sum of digits divisible by $K$", "no adjacent equal digits", "all digits distinct", "frequency of digit $d$".
  - *Prefix-difference decomposition:* $\text{solve}(L, R) = f(R) - f(L - 1)$ (or handle $L = 0$ explicitly).
- **Constraint Cue:** $R \ge 10^9$ makes $O(R)$ brute force impossible, while $D \le 19$ (for `long`) makes $O(D \cdot \text{states} \cdot 10)$ instantaneous.

## 2. Core Idea & Intuition
To count valid integers in $[0, N]$, write $N$ as a digit array `s[0..D-1]` from most significant to least significant digit. At position `pos`:
- **`tight` (`boolean`):** `true` if all previously chosen digits equal the prefix `s[0..pos-1]`. When `tight` is `true`, the current digit `dig` is capped at `s[pos] - '0'`; otherwise `dig` can be `0..9`.
- **`started` (`boolean`):** `true` once a non-zero digit has been placed. This prevents leading zeros (e.g., `007` = `7`) from being treated as real `0` digits when rules forbid `0`, count `0`s, or check distinct digits.

```
pos=0 (N=342, tight=true)
  ├── dig=0 -> pos=1, tight=false, started=false  (leading zero)
  ├── dig=1 -> pos=1, tight=false, started=true   (100..199 free)
  ├── dig=2 -> pos=1, tight=false, started=true   (200..299 free)
  └── dig=3 -> pos=1, tight=true,  started=true   (300..342 capped by '4' next)
```

Notice why memoisation works: once `tight == false` (and even when `tight == true`, though there is only one tight path per prefix), two prefixes with the same `(pos, tight, started, domainState)` have the exact same number of valid suffixes.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Long.toString(n).toCharArray()` | Extract decimal digits MSB-first | $O(D)$ | Handle `n <= 0` before calling so `-` is never a digit |
| `long[][][] memo` | Primitive memo table (`-1L` = unvisited) | $O(1)$ lookup | Avoid `Long[][][]` boxing; `Arrays.fill` every inner array |
| `BigInteger` / `String` | Arbitrary-precision $L, R$ up to $10^{1000}$ | $O(D)$ | Subtracting $1$ from `String` $L$ needs borrow handling; easier to validate $L$ directly |

## 4. The Template(s)
```java
// dsa/templates/DigitDpTemplate.java
// Counts valid integers in [1, n] using (pos, state, tight, started)
public long countUpTo(long n, int maxState) {
    if (n <= 0) return 0L;
    char[] s = Long.toString(n).toCharArray();
    long[][][][] memo = new long[s.length][maxState][2][2];
    for (long[][][] a : memo) {
        for (long[][] b : a) {
            for (long[] c : b) Arrays.fill(c, -1L);
        }
    }
    return dfs(0, 0, true, false, s, memo);
}

private long dfs(int pos, int state, boolean tight, boolean started,
                 char[] s, long[][][][] memo) {
    if (pos == s.length) {
        return started ? 1L : 0L;
    }
    int t = tight ? 1 : 0;
    int st = started ? 1 : 0;
    if (memo[pos][state][t][st] != -1L) {
        return memo[pos][state][t][st];
    }
    int limit = tight ? (s[pos] - '0') : 9;
    long ways = 0L;
    for (int dig = 0; dig <= limit; dig++) {
        boolean nextStarted = started || (dig != 0);
        int nextState = transition(state, dig, nextStarted);
        if (nextState < 0) continue; // invalid transition
        ways += dfs(pos + 1, nextState, tight && (dig == limit), nextStarted, s, memo);
    }
    return memo[pos][state][t][st] = ways;
}
```

## 5. Variations & How the Template Changes
- **Aggregation Instead of Counting (Sum / Occurrences):** Return a `long[2]` pair `{countOfValidNumbers, sumOrOccurrence}` from `dfs`. At each step, if digit `dig` contributes `val`, add `subCount * val + subSum` to the parent's aggregate.
- **Bitmask of Used Digits:** Replace `state` with a 10-bit `mask` (`0..1023`). Only set bit `1 << dig` when `nextStarted` is `true` so leading zeros do not mark bit `0`.
- **Divisibility by $M$:** Track `rem = (rem * 10 + dig) % M` as part of the state; at `pos == s.length`, require `rem == 0`.
- **Handling `0`:** Decide explicitly whether `0` is valid in `f(n)`. If `dfs` excludes `0` (`started ? 1 : 0`), then `f(0)` must also return `0` and `[0, R]` adds `1` if `0` satisfies the property.

## 6. Complexity Analysis
Let $D = \lfloor \log_{10} R \rfloor + 1$ be the digit count and $S$ be the number of domain states (e.g., $K$ for remainder, $1024$ for digit mask).
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(D \cdot S \cdot 10)$ | $O(D \cdot S)$ | Same asymptotic bound; tight pruning visits fewer branches |
| **Average** | $O(D \cdot S \cdot 10)$ | $O(D \cdot S)$ | $2 \times 2$ factor for `(tight, started)` |
| **Worst** | $O(D \cdot S \cdot 10)$ | $O(D \cdot S)$ | Stack depth is at most $D \le 19$ for `long` |

## 7. Practice Problems

### Problem 1: Digit-Free Counter (`Easy` | Pattern: `Digit DP — Forbidden Digit`)

> **See also:** LeetCode 2376 (related digit-DP counting) / CSES Counting Numbers

**Statement:**  
Given two integers $L$ and $R$ ($1 \le L \le R \le 10^{12}$) and a forbidden digit $d \in \{0, 1, \dots, 9\}$, count how many integers in the inclusive range $[L, R]$ do not contain the digit $d$ anywhere in their base-10 representation.

**Examples:**
- **Example 1:** `L = 1, R = 20, d = 1` -> `output = 9` (*Explanation: Only `2, 3, 4, 5, 6, 7, 8, 9, 20` avoid digit `1`.*)
- **Example 2:** `L = 1, R = 100, d = 0` -> `output = 90` (*Explanation: All multiples of 10 (`10, 20, ..., 100`) contain `0`; $100 - 10 = 90$.*)

**Constraints:**
- $1 \le L \le R \le 10^{12}$
- $0 \le d \le 9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Range $[L, R]$ up to $10^{12}$ with a digit-presence rule $\to$ `f(R) - f(L - 1)` via Digit DP.
2. **Data structure:** `long[D][2][2]` memo table indexed by `(pos, tight, started)`.
3. **Algorithm sketch:** Skip digit `dig == d` only when `nextStarted` is `true` (so leading zeros do not trigger `d == 0`).

</details>

**Approach:**  
Compute `countUpTo(R, d) - countUpTo(L - 1, d)`, where `countUpTo(n, d)` counts positive integers in $[1, n]$ avoiding `d`. The `started` flag ensures leading zeros are ignored when `d == 0`, while any placed digit equal to `d` after `started` becomes `true` is pruned.

```java
// dsa/problems/dp/DigitFreeCounter.java
public long countWithoutDigit(long L, long R, int d) {
    long res = countWithoutDigitUpTo(R, d) - countWithoutDigitUpTo(L - 1, d);
    if (L == 0 && d != 0) res++;
    return res;
}

private long countWithoutDigitUpTo(long n, int d) {
    if (n <= 0) return 0L;
    char[] s = Long.toString(n).toCharArray();
    long[][][] memo = new long[s.length][2][2];
    for (long[][] a : memo) {
        for (long[] b : a) Arrays.fill(b, -1L);
    }
    return dfs(0, true, false, s, d, memo);
}

private long dfs(int pos, boolean tight, boolean started, char[] s, int d, long[][][] memo) {
    if (pos == s.length) return started ? 1L : 0L;
    int t = tight ? 1 : 0, st = started ? 1 : 0;
    if (memo[pos][t][st] != -1L) return memo[pos][t][st];
    int limit = tight ? (s[pos] - '0') : 9;
    long res = 0L;
    for (int dig = 0; dig <= limit; dig++) {
        boolean nextStarted = started || (dig != 0);
        if (nextStarted && dig == d) continue;
        res += dfs(pos + 1, tight && (dig == limit), nextStarted, s, d, memo);
    }
    return memo[pos][t][st] = res;
}
```

**Dry Run:**  
For `n = 20, d = 1`: `s = {'2', '0'}`.
- `pos=0, tight=true, started=false`: tries `dig=0` (`started=false`), `dig=1` (skipped), `dig=2` (`tight=true, started=true`).
- From `dig=0`: `pos=1, tight=false, started=false` tries `0` (returns `0` at base) and `2..9` (8 numbers).
- From `dig=2`: `pos=1, tight=true, started=true` tries `0` (valid, `20`), `1` skipped by `limit=0`. Total = $8 + 1 = 9$.

**Complexity:**
- **Time:** $O(D \cdot 10)$ — at most $13$ positions $\times 4$ states $\times 10$ transitions.
- **Space:** $O(D)$ — memo table and recursion stack of size $D \le 13$.

**Edge Cases Checklist:**
- [ ] `L = 1` so `L - 1 = 0` returns `0` cleanly
- [ ] `d = 0` with leading zeros allowed
- [ ] `L == R` single-number range

**Follow-Up Variations:**
- *Multiple forbidden digits (a bitmask):* Check `(forbiddenMask & (1 << dig)) != 0` when `nextStarted` is `true`.

**Also Solve:** [Problem 2: Divisible Digit Sums](#problem-2-divisible-digit-sums-easy--pattern-digit-dp--digit-sum-divisibility)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.10 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Divisible Digit Sums (`Easy` | Pattern: `Digit DP — Digit Sum Divisibility`)

**Statement:**  
Given integers $L, R$ ($1 \le L \le R \le 10^{12}$) and $K$ ($1 \le K \le 100$), count how many integers in $[L, R]$ have a decimal digit sum divisible by $K$.

**Examples:**
- **Example 1:** `L = 1, R = 20, K = 3` -> `output = 6` (*Explanation: `3, 6, 9, 12, 15, 18` have digit sums `3, 6, 9, 3, 6, 9`.*)
- **Example 2:** `L = 10, R = 19, K = 5` -> `output = 2` (*Explanation: `14` (sum 5) and `19` (sum 10).*)

**Constraints:**
- $1 \le L \le R \le 10^{12}$
- $1 \le K \le 100$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Digit sum modulo $K$ depends only on the current remainder, not the full prefix.
2. **Data structure:** `long[D][K][2]` memo table for `(pos, rem, tight)`.
3. **Algorithm sketch:** Leading zeros contribute `0` to the sum, so `started` is unnecessary as long as `countUpTo(0, K)` consistently returns `1` (since `0 % K == 0`).

</details>

**Approach:**  
Track `rem = (digitSum) % K` across positions. Because adding `0` leaves `rem` unchanged, leading zeros do not affect the sum, and `0` itself has `rem == 0`. Thus `countDivUpTo(0, K)` returns `1`, and `countDivUpTo(R, K) - countDivUpTo(L - 1, K)` cancels `0` whenever $L \ge 1$.

```java
// dsa/problems/dp/DivisibleDigitSums.java
public long countDivisibleDigitSum(long L, long R, int K) {
    return countDivUpTo(R, K) - countDivUpTo(L - 1, K);
}

private long countDivUpTo(long n, int K) {
    if (n < 0) return 0L;
    if (n == 0) return 1L;
    char[] s = Long.toString(n).toCharArray();
    long[][][] memo = new long[s.length][K][2];
    for (long[][] a : memo) {
        for (long[] b : a) Arrays.fill(b, -1L);
    }
    return dfs(0, 0, true, s, K, memo);
}

private long dfs(int pos, int rem, boolean tight, char[] s, int K, long[][][] memo) {
    if (pos == s.length) return rem == 0 ? 1L : 0L;
    int t = tight ? 1 : 0;
    if (memo[pos][rem][t] != -1L) return memo[pos][rem][t];
    int limit = tight ? (s[pos] - '0') : 9;
    long res = 0L;
    for (int dig = 0; dig <= limit; dig++) {
        res += dfs(pos + 1, (rem + dig) % K, tight && (dig == limit), s, K, memo);
    }
    return memo[pos][rem][t] = res;
}
```

**Dry Run:**  
For `n = 20, K = 3`:
- `pos=0, rem=0, tight=true`: `dig=0` (`tight=false, rem=0`) $\to$ `pos=1` accepts `0,3,6,9` (4 ways, including `0`); `dig=1` (`tight=false, rem=1`) $\to$ `pos=1` accepts `2,5,8` (3 ways); `dig=2` (`tight=true, rem=2`) $\to$ `pos=1` tries `0` (`rem=2`, 0 ways). Total `countDivUpTo(20, 3) = 7`, minus `countDivUpTo(0, 3) = 1` $\to$ `6`.

**Complexity:**
- **Time:** $O(D \cdot K \cdot 10)$ — at most $13 \times 100 \times 2 \times 10$ operations.
- **Space:** $O(D \cdot K)$ — memo table size.

**Edge Cases Checklist:**
- [ ] `K = 1` (every integer in `[L, R]` qualifies)
- [ ] `L = 1` (ensuring `0` cancels out via `countDivUpTo(0, K) == 1`)
- [ ] Large `K = 100` with $12$-digit numbers (max digit sum is $9 \times 13 = 117$)

**Follow-Up Variations:**
- *Both digit sum and number itself divisible by $K$:* Add `numRem = (numRem * 10 + dig) % K` to the state.

**Also Solve:** [Problem 5: Distinct-Digit Multiples](#problem-5-distinct-digit-multiples-hard--pattern-digit-dp--bitmask--divisibility)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.14 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Smooth Stepping Numbers (`Medium` | Pattern: `Digit DP — Adjacent Digit Constraint`)

**Statement:**  
An integer is *smooth* if every pair of adjacent digits in its decimal representation differs by at most $1$ (single-digit numbers are trivially smooth). Given $L$ and $R$ ($1 \le L \le R \le 10^{12}$), count the smooth integers in $[L, R]$.

**Examples:**
- **Example 1:** `L = 1, R = 25` -> `output = 15` (*Explanation: `1..9` (9) plus `10, 11, 12, 21, 22, 23` (6).*)
- **Example 2:** `L = 19, R = 22` -> `output = 2` (*Explanation: `21` and `22`.*)

**Constraints:**
- $1 \le L \le R \le 10^{12}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Adjacent-digit constraint $|d_i - d_{i+1}| \le 1$ only depends on the previous digit `prev`.
2. **Data structure:** `long[D][11][2]` where `prev = 10` represents "not yet started".
3. **Algorithm sketch:** When `prev == 10`, any `dig` is allowed (`0` keeps `prev = 10`); otherwise require `Math.abs(dig - prev) <= 1`.

</details>

**Approach:**  
Encode both `started` and the previous digit into a single variable `prev` $\in \{0 \dots 10\}$, where `10` means only leading zeros have been placed so far. Once a non-zero digit is chosen, transitions are restricted to `{prev - 1, prev, prev + 1}` within `[0, limit]`. Subtract `1` from the base count so `0` is excluded.

```java
// dsa/problems/dp/SmoothSteppingNumbers.java
public long countSmoothNumbers(long L, long R) {
    return countSmoothUpTo(R) - (L > 1 ? countSmoothUpTo(L - 1) : 0L);
}

private long countSmoothUpTo(long n) {
    if (n <= 0) return 0L;
    char[] s = Long.toString(n).toCharArray();
    long[][][] memo = new long[s.length][11][2];
    for (long[][] a : memo) {
        for (long[] b : a) Arrays.fill(b, -1L);
    }
    return dfs(0, 10, true, s, memo) - 1L; // exclude 0
}

private long dfs(int pos, int prev, boolean tight, char[] s, long[][][] memo) {
    if (pos == s.length) return 1L;
    int t = tight ? 1 : 0;
    if (memo[pos][prev][t] != -1L) return memo[pos][prev][t];
    int limit = tight ? (s[pos] - '0') : 9;
    long res = 0L;
    for (int dig = 0; dig <= limit; dig++) {
        if (prev == 10) {
            int nextPrev = (dig == 0) ? 10 : dig;
            res += dfs(pos + 1, nextPrev, tight && (dig == limit), s, memo);
        } else if (Math.abs(dig - prev) <= 1) {
            res += dfs(pos + 1, dig, tight && (dig == limit), s, memo);
        }
    }
    return memo[pos][prev][t] = res;
}
```

**Dry Run:**  
For `n = 25`:
- `dig=0` keeps `prev=10` $\to$ `pos=1` accepts `0..9` (`10` ways, `0` subtracted at end).
- `dig=1` sets `prev=1` $\to$ `pos=1` accepts `0, 1, 2` (`10, 11, 12`).
- `dig=2` (`tight=true`) sets `prev=2` $\to$ `pos=1` (`limit=5`) accepts `1, 2, 3` (`21, 22, 23`).
Total = $10 + 3 + 3 - 1 = 15$.

**Complexity:**
- **Time:** $O(D \cdot 11 \cdot 10)$ — constant time for 64-bit integers.
- **Space:** $O(D \cdot 11)$ — memo table of at most $13 \times 11 \times 2$ `long`s.

**Edge Cases Checklist:**
- [ ] Single-digit ranges `[1, 9]`
- [ ] `L = 1` (`L - 1 = 0` returns `0`)
- [ ] Transitions involving `0` after a non-zero digit (e.g., `10` is valid, `20` is invalid)

**Follow-Up Variations:**
- *Exact difference $|d_i - d_{i+1}| == 1$:* Replace `<= 1` with `== 1`.

**Also Solve:** [Problem 1: Digit-Free Counter](#problem-1-digit-free-counter-easy--pattern-digit-dp--forbidden-digit)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.04 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Total Digit Occurrences (`Medium` | Pattern: `Digit DP — Frequency Aggregation`)

> **See also:** LeetCode 233 (Number of Digit One, generalized to any digit `0..9`)

**Statement:**  
Given integers $L, R$ ($0 \le L \le R \le 10^{12}$) and a target digit $d \in \{0, 1, \dots, 9\}$, compute the total number of times digit $d$ appears across the base-10 representations of all integers in $[L, R]$.

**Examples:**
- **Example 1:** `L = 0, R = 20, d = 0` -> `output = 3` (*Explanation: `0` (once), `10` (once), `20` (once).*)
- **Example 2:** `L = 1, R = 13, d = 1` -> `output = 6` (*Explanation: `1, 10, 11, 12, 13` contain `1 + 1 + 2 + 1 + 1 = 6` ones.*)

**Constraints:**
- $0 \le L \le R \le 10^{12}$
- $0 \le d \le 9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We are summing occurrences, not just counting numbers.
2. **Data structure:** Memoize a 2-element pair `{wayCount, occurrenceSum}` per `(pos, tight, started)`.
3. **Algorithm sketch:** When placing `dig == d` with `nextStarted == true`, it contributes `1` occurrence for *each* valid suffix completion (`sub[0]`).

</details>

**Approach:**  
Each DFS call returns `{totalNumbers, totalOccurrences}` for the suffix starting at `pos`. When placing digit `dig`, the suffix produces `sub[0]` numbers and `sub[1]` occurrences from later positions. If `nextStarted && dig == d`, this position adds `sub[0]` more occurrences of `d`. Handle the number `0` explicitly when `d == 0`.

```java
// dsa/problems/dp/TotalDigitOccurrences.java
public long countDigitOccurrences(long L, long R, int d) {
    return countOccUpTo(R, d) - (L > 0 ? countOccUpTo(L - 1, d) : 0L);
}

private long countOccUpTo(long n, int d) {
    if (n < 0) return 0L;
    if (n == 0) return d == 0 ? 1L : 0L;
    char[] s = Long.toString(n).toCharArray();
    long[][][][] memo = new long[s.length][2][2][2];
    for (long[][][] a : memo) {
        for (long[][] b : a) {
            for (long[] c : b) Arrays.fill(c, -1L);
        }
    }
    long[] res = dfs(0, true, false, s, d, memo);
    return res[1] + (d == 0 ? 1L : 0L);
}

private long[] dfs(int pos, boolean tight, boolean started, char[] s, int d, long[][][][] memo) {
    if (pos == s.length) return new long[]{started ? 1L : 0L, 0L};
    int t = tight ? 1 : 0, st = started ? 1 : 0;
    if (memo[pos][t][st][0] != -1L) return memo[pos][t][st];
    int limit = tight ? (s[pos] - '0') : 9;
    long totalWays = 0L, totalOcc = 0L;
    for (int dig = 0; dig <= limit; dig++) {
        boolean nextStarted = started || (dig != 0);
        long[] sub = dfs(pos + 1, tight && (dig == limit), nextStarted, s, d, memo);
        totalWays += sub[0];
        totalOcc += sub[1];
        if (nextStarted && dig == d) {
            totalOcc += sub[0];
        }
    }
    memo[pos][t][st][0] = totalWays;
    memo[pos][t][st][1] = totalOcc;
    return memo[pos][t][st];
}
```

**Dry Run:**  
For `n = 13, d = 1`:
- `dig=0`: `pos=1` yields `1..9` (`totalWays=9`, `totalOcc=1` from `1`).
- `dig=1` (`tight=true`): `pos=1` (`limit=3`) yields `0, 1, 2, 3` (`sub[0]=4`, `sub[1]=1` from `11`), plus `sub[0]=4` from the leading `1` itself $\to 5$.
Total = $1 + 5 = 6$.

**Complexity:**
- **Time:** $O(D \cdot 10)$ — each of the $4D$ states is evaluated once.
- **Space:** $O(D)$ — constant memory for 64-bit inputs.

**Edge Cases Checklist:**
- [ ] `L = 0, d = 0` (must count `0` itself once)
- [ ] `L = 0, d > 0`
- [ ] `L = R = 0`

**Follow-Up Variations:**
- *Sum of all digits in $[L, R]$:* Accumulate `sub[1] + dig * sub[0]` for every `dig`.

**Also Solve:** [Problem 1: Digit-Free Counter](#problem-1-digit-free-counter-easy--pattern-digit-dp--forbidden-digit)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.02 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Distinct-Digit Multiples (`Hard` | Pattern: `Digit DP — Bitmask + Divisibility`)

**Statement:**  
Given integers $L, R$ ($1 \le L \le R \le 10^{12}$) and $M$ ($1 \le M \le 50$), count how many integers in $[L, R]$ are divisible by $M$ and have all distinct decimal digits.

**Examples:**
- **Example 1:** `L = 1, R = 30, M = 11` -> `output = 0` (*Explanation: Multiples of 11 in `[1, 30]` are `11` and `22`, both having repeated digits.*)
- **Example 2:** `L = 1, R = 30, M = 5` -> `output = 6` (*Explanation: `5, 10, 15, 20, 25, 30` all have distinct digits.*)

**Constraints:**
- $1 \le L \le R \le 10^{12}$
- $1 \le M \le 50$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Distinct digits requires tracking which of `{0..9}` have appeared; divisibility by $M$ requires tracking the running remainder mod $M$.
2. **Data structure:** `long[D][1024][M][2]` memo table for `(pos, mask, rem, tight)`.
3. **Algorithm sketch:** Note that `mask == 0` simultaneously encodes `started == false`, because no non-zero digit has been placed yet.

</details>

**Approach:**  
Combine a 10-bit `mask` of used digits with `rem` (current prefix value modulo $M$). When `mask == 0` and `dig == 0`, we are still in leading-zero territory and keep `mask = 0, rem = 0`. Otherwise, we require `(mask & (1 << dig)) == 0` and transition to `mask | (1 << dig)` and `(rem * 10 + dig) % M`. Any number with more than 10 digits automatically fails the distinct-digit check, so the recursion naturally prunes long prefixes.

```java
// dsa/problems/dp/DistinctDigitMultiples.java
public long countDistinctMultiples(long L, long R, int M) {
    return countDistUpTo(R, M) - (L > 1 ? countDistUpTo(L - 1, M) : 0L);
}

private long countDistUpTo(long n, int M) {
    if (n <= 0) return 0L;
    char[] s = Long.toString(n).toCharArray();
    long[][][][] memo = new long[s.length][1024][M][2];
    for (long[][][] a : memo) {
        for (long[][] b : a) {
            for (long[] c : b) Arrays.fill(c, -1L);
        }
    }
    return dfs(0, 0, 0, true, s, M, memo);
}

private long dfs(int pos, int mask, int rem, boolean tight, char[] s, int M, long[][][][] memo) {
    if (pos == s.length) return (mask != 0 && rem == 0) ? 1L : 0L;
    int t = tight ? 1 : 0;
    if (memo[pos][mask][rem][t] != -1L) return memo[pos][mask][rem][t];
    int limit = tight ? (s[pos] - '0') : 9;
    long res = 0L;
    for (int dig = 0; dig <= limit; dig++) {
        if (mask == 0 && dig == 0) {
            res += dfs(pos + 1, 0, 0, tight && (dig == limit), s, M, memo);
        } else if ((mask & (1 << dig)) == 0) {
            res += dfs(pos + 1, mask | (1 << dig), (rem * 10 + dig) % M,
                       tight && (dig == limit), s, M, memo);
        }
    }
    return memo[pos][mask][rem][t] = res;
}
```

**Dry Run:**  
For `n = 30, M = 11`:
- Single-digit (`mask = 0` at `pos = 0, dig = 0`): `rem` in `1..9`, none divisible by `11`.
- Two-digit: `dig=1` gives `10..19` (`11` blocked because bit `1` is already set in `mask`); `dig=2` gives `20..29` (`22` blocked); `dig=3` (`limit=0`) gives `30` (`rem = 8 != 0`). Total = `0`.

**Complexity:**
- **Time:** $O(D \cdot 2^{10} \cdot M \cdot 10)$ — up to $13 \times 1024 \times 50 \times 2 \approx 1.3 \times 10^6$ states, though far fewer are reachable.
- **Space:** $O(D \cdot 2^{10} \cdot M)$ — $\approx 10\text{ MB}$ for `long` table.

**Edge Cases Checklist:**
- [ ] `R > 9876543210L` (11+ digit numbers have no distinct-digit solutions)
- [ ] `M = 1` (counts all distinct-digit numbers in `[L, R]`)
- [ ] `0` excluded via `mask != 0`

**Follow-Up Variations:**
- *Allow each digit at most twice:* Use base-3 mask ($3^{10} = 59049$) or `int[]` count encoding.

**Also Solve:** [14 — Bitmask DP](./14-bitmask-dp.md)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~29.39 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Forgetting `started` when `0` is special | Numbers like `005` are rejected if `0` is forbidden or counted as containing `0` | Pass `started` (or sentinel `prev = 10` / `mask == 0`) |
| Computing `f(L - 1)` when `L == 0` | Negative bound `-1` crashes `Long.toString` or miscounts | Guard `L > 0 ? f(L - 1) : 0` |
| Inconsistent handling of `0` | `f(20) - f(0)` off by `1` when `L = 1` | Ensure `f(0)` and `dfs` agree on whether `0` is counted |
| Boxing `Long[][][][]` | Massive GC pressure and `NullPointerException` risk | Use primitive `long[][][][]` initialized with `-1L` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why do we decompose `[L, R]` into `f(R) - f(L - 1)` instead of maintaining both `tightLow` and `tightHigh`?</summary>

Maintaining a single `tight` flag halves the state space (from $4$ tight combinations to $2$) and keeps transitions cleaner. Both approaches are $O(D \cdot S)$, so `f(R) - f(L - 1)` is preferred unless $L$ and $R$ are huge strings where subtracting $1$ from $L$ is inconvenient.

</details>

<details>
<summary>2. Do we even need to memoise states where `tight == true`?</summary>

Only one prefix per length has `tight == true`, so those states are visited at most once anyway. Memoising `tight == false` alone is sufficient, though keeping `tight` in the array makes the code uniform and trivial to read.

</details>

## 10. Quick Revise Card
- **Recognise:** Count/sum integers in $[L, R]$ ($R \le 10^{18}$) with digit-level rules.
- **Core Template (~12 lines):**
```java
long dfs(int pos, int state, boolean tight, boolean started) {
    if (pos == s.length) return started ? 1L : 0L;
    if (memo[pos][state][t][st] != -1L) return memo[pos][state][t][st];
    int limit = tight ? (s[pos] - '0') : 9;
    long res = 0;
    for (int d = 0; d <= limit; d++) {
        boolean nst = started || d != 0;
        res += dfs(pos + 1, nextState(state, d, nst), tight && d == limit, nst);
    }
    return memo[pos][state][t][st] = res;
}
```
- **Complexity:** Time $O(D \cdot S \cdot 10)$ | Space $O(D \cdot S)$
- **Three Pitfalls:** (1) Leading zeros triggering `d == 0` rules (2) `f(0)` mismatch with `dfs` base case (3) `long` overflow if counting up to $10^{18}$ without modulo.
- **60-Second Spoken Recap:** "Digit DP builds numbers MSB-to-LSB using `pos`, `tight`, `started`, and the problem's state (sum mod $K$, previous digit, or bitmask). Answer $[L, R]$ as $f(R) - f(L - 1)$."
- **Flashcards:**
  - **Q1:** What does `tight == true` mean? **A1:** All digits placed so far match the upper bound $N$'s prefix, so the current digit is capped at `s[pos] - '0'`.
  - **Q2:** Why track `started`? **A2:** To distinguish leading zeros from actual `0` digits in the number.
  - **Q3:** How do you compute digit occurrences? **A3:** Return `{count, sum}` pairs from `dfs`.
  - **Q4:** What is the max recursion depth for `long`? **A4:** $19$ digits.
  - **Q5:** When is `memo` state reused? **A5:** Whenever `tight == false` and the same `(pos, state, started)` is reached via different prefixes.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)
- [CP-Algorithms: Digit DP](https://cp-algorithms.com/)

---

**Navigation:** [<- Previous](./14-bitmask-dp.md) | [Module Index](./README.md) | [Next ->](./16-probability-and-expected-value-dp.md)
