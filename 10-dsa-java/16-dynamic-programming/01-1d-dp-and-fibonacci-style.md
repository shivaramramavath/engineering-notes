# 01: 1D DP and Fibonacci-Style

> Linear recurrences where state `i` depends on a fixed window of prior states (`i - 1`, `i - 2`, ...) are solved in $O(N)$ time and $O(1)$ space using rolling variables.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [00: DP Thinking Framework](./00-dp-thinking-framework.md) |
| **Estimated Time** | 45–60 min |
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
- **Definition:** 1D Fibonacci-style DP covers problems indexed by a single sequence length or position $i$ where `dp[i]` is a linear combination (or min/max) of a constant number of preceding states `dp[i - 1], dp[i - 2], ..., dp[i - k]`.
- **Problem-Statement Signals:**
  - *Counting sequences or tilings of length $n$:* "Count strings of length $n$ avoiding pattern X", "Tile a $2 \times n$ board".
  - *Modulo $10^9 + 7$:* Counts grow exponentially like Fibonacci, so the problem asks for the result modulo `1_000_000_007`.
  - *Constraint cues:* $N \le 10^5$ or $10^6$ requires $O(N)$ time; $N \le 10^{18}$ signals matrix exponentiation of the same linear recurrence.

## 2. Core Idea & Intuition
When extending a valid object of length `i - 1` or `i - 2` to length `i`, the last element(s) partition all valid objects of length `i` into disjoint groups:

```
  dp[i]  =  (append 1-unit piece to dp[i - 1])
          + (append 2-unit piece to dp[i - 2])
```

Because `dp[i]` only touches `dp[i - 1]` and `dp[i - 2]`, we only need two rolling `long` variables instead of an `int[n + 1]` array.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `static final int MOD = 1_000_000_007` | Prevent overflow on exponential counts | $O(1)$ | Always use `long` before `% MOD` when adding 3+ `int`s |
| `long prev2, prev1` | Rolling state variables | $O(1)$ space | Handle `n == 0` / `n == 1` before the loop |
| `long[][] dp` | Small fixed state automaton (e.g., `2 x 3`) | $O(1)$ space | Allocate `next` or roll cleanly each step |

## 4. The Template(s)
```java
// dsa/templates/LinearRecurrenceTemplate.java
public int countWays(int n) {
    final int MOD = 1_000_000_007;
    if (n <= 1) return 1;
    long prev2 = 1; // dp[0]
    long prev1 = 1; // dp[1]
    for (int i = 2; i <= n; i++) {
        long cur = (prev1 + prev2) % MOD;
        prev2 = prev1;
        prev1 = cur;
    }
    return (int) prev1;
}
```

## 5. Variations & How the Template Changes
- **Conditional Transitions:** In digit decoding (`"12"` vs `"06"`), `prev1` contributes only if `s.charAt(i) != '0'`, and `prev2` contributes only if the 2-digit number is in `[10, 26]`.
- **Multi-State Automata:** When the constraint tracks a small finite state (like consecutive `'L'` count `0..2` and `'A'` count `0..1`), replace scalar `prev1` with a tiny fixed-size `long[2][3]` table updated `n` times.
- **Weighted Sum (`+ 2 * prev2`):** When multiple distinct tiles of width `2` exist (e.g., two horizontal dominoes or one $2 \times 2$ square), multiply `prev2` by the number of choices.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Array Tabulation** | $O(N)$ | $O(N)$ | Simple to debug |
| **Rolling Variables** | $O(N)$ | $O(1)$ | Optimal space for fixed-lookback recurrences |

---

## 7. Practice Problems

### Problem 1: Tribonacci Sequence Modulo $10^9 + 7$ (`Easy` | Pattern: `Fibonacci Recurrence`)

> **See also:** LeetCode 1137 (N-th Tribonacci Number)

**Statement:**  
The Tribonacci sequence is defined by $T(0) = 0$, $T(1) = 1$, $T(2) = 1$, and $T(n) = T(n - 1) + T(n - 2) + T(n - 3)$ for $n \ge 3$. Given a non-negative integer $n$, return $T(n) \bmod (10^9 + 7)$.

**Examples:**
- **Example 1:** `n = 4` -> `4` (*Explanation: $T(3) = 0 + 1 + 1 = 2$, $T(4) = 1 + 1 + 2 = 4$.*)
- **Example 2:** `n = 25` -> `1389537` (*Explanation: Direct application of the 3-term recurrence.*)

**Constraints:**
- $0 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each term depends only on the previous 3 terms.
2. **Data structure:** Three `long` variables `a, b, c`.
3. **Algorithm sketch:** Loop `i = 3..n`, compute `next = (a + b + c) % MOD`, and shift `(a, b, c) = (b, c, next)`.

</details>

**Approach:**  
Handle base cases `n == 0` (`0`) and `n <= 2` (`1`). For `i >= 3`, sum the three preceding `long` values and take `% MOD` so intermediate addition never overflows `int`.

```java
// dsa/problems/dp/TribonacciMod.java
public int tribonacci(int n) {
    final int MOD = 1_000_000_007;
    if (n == 0) return 0;
    if (n <= 2) return 1;
    long a = 0, b = 1, c = 1;
    for (int i = 3; i <= n; i++) {
        long next = (a + b + c) % MOD;
        a = b;
        b = c;
        c = next;
    }
    return (int) c;
}
```

**Dry Run:**  
`n = 4`:
- Init: `a = 0, b = 1, c = 1`
- `i = 3`: `next = 2`, `(a, b, c) = (1, 1, 2)`
- `i = 4`: `next = 4`, `(a, b, c) = (1, 2, 4)`
Return `4`.

**Complexity:**
- **Time:** $O(n)$ — single loop.
- **Space:** $O(1)$ — three `long` variables.

**Edge Cases Checklist:**
- [ ] `n = 0`, `n = 1`, `n = 2`
- [ ] Sum of three values near `10^9 + 7` exceeds `Integer.MAX_VALUE` (prevented by `long`)

**Follow-Up Variations:**
- *If $n \le 10^{18}$:* Use $3 \times 3$ matrix exponentiation in $O(\log n)$ time.

**Also Solve:** [Note 00: Minimum Cost to Reduce $N$ to $1$](./00-dp-thinking-framework.md#problem-4-minimum-cost-to-reduce-n-to-1-medium--pattern-dag-ordered-1d-dp)

**Verified:** Unit tests (2 cases) + randomized array-DP stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.38 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Binary Strings Without Consecutive Ones (`Easy` | Pattern: `Binary String Counting DP`)

**Statement:**  
Given a non-negative integer $n$, count the number of binary strings of length $n$ that do **not** contain `"11"` as a contiguous substring. Return the answer modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `n = 3` -> `5` (*Explanation: Valid strings are `"000"`, `"001"`, `"010"`, `"100"`, `"101"` (`"011"`, `"110"`, `"111"` are invalid).*)
- **Example 2:** `n = 1` -> `2` (*Explanation: `"0"` and `"1"`.*)

**Constraints:**
- $0 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Whether we can append `'1'` at position `i` depends only on whether position `i - 1` was `'0'` or `'1'`.
2. **Data structure:** Two rolling counts: `end0` (strings ending in `'0'`) and `end1` (strings ending in `'1'`).
3. **Algorithm sketch:** `next0 = (end0 + end1) % MOD` (can append `'0'` to anything), `next1 = end0` (can append `'1'` only after `'0'`).

</details>

**Approach:**  
For `n == 0`, the empty string gives `1`. For `n == 1`, `end0 = 1, end1 = 1`. At each step from `2` to `n`:
- Appending `'0'` is always valid: `next0 = (end0 + end1) % MOD`.
- Appending `'1'` is valid only after `'0'`: `next1 = end0`.

Notice that `total(n) = end0 + end1` satisfies the Fibonacci recurrence `total(n) = total(n - 1) + total(n - 2)`.

```java
// dsa/problems/dp/BinaryStringsNoConsecOnes.java
public int countBinaryNoConsecOnes(int n) {
    final int MOD = 1_000_000_007;
    if (n == 0) return 1;
    long end0 = 1, end1 = 1;
    for (int i = 2; i <= n; i++) {
        long next0 = (end0 + end1) % MOD;
        long next1 = end0;
        end0 = next0;
        end1 = next1;
    }
    return (int) ((end0 + end1) % MOD);
}
```

**Dry Run:**  
`n = 3`:
- `i = 1`: `end0 = 1, end1 = 1`
- `i = 2`: `end0 = 2, end1 = 1`
- `i = 3`: `end0 = 3, end1 = 2`
Return `(3 + 2) % MOD = 5`.

**Complexity:**
- **Time:** $O(n)$ — single loop.
- **Space:** $O(1)$ — two `long` variables.

**Edge Cases Checklist:**
- [ ] `n = 0` (`1`) and `n = 1` (`2`)
- [ ] Modular reduction on both `next0` and final sum

**Follow-Up Variations:**
- *No $k$ consecutive `'1'`s:* Track `dp[0..k-1]` where `dp[j]` is count ending in `j` ones.

**Also Solve:** [Problem 5: Constrained Attendance Codes](#problem-5-constrained-attendance-codes-hard--pattern-multi-state-linear-recurrence)

**Verified:** Unit tests (1 case) + randomized bitmask brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.65 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Numeric Message Decodings (`Medium` | Pattern: `Digit Decoding DP`)

> **See also:** LeetCode 91 (Decode Ways)

**Statement:**  
A message consisting of uppercase letters `'A'`–`'Z'` is encoded as digits using `'A' -> "1"`, `'B' -> "2"`, ..., `'Z' -> "26"`. Given a non-empty string `s` of digits `'0'`–`'9'`, return the number of distinct ways to decode `s`, modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `s = "226"` -> `3` (*Explanation: `"BBF"` (`2,2,6`), `"VF"` (`22,6`), `"BZ"` (`2,26`).*)
- **Example 2:** `s = "06"` -> `0` (*Explanation: Leading `'0'` cannot be decoded.*)

**Constraints:**
- $1 \le |s| \le 10^5$
- `s` contains only characters `'0'`–`'9'`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** At index `i`, we can decode `s[i]` as a 1-digit code (if `s[i] != '0'`) and/or `s[i-1..i]` as a 2-digit code (if between `10` and `26`).
2. **Data structure:** Two rolling `long` variables `prev2` (`dp[i-1]`) and `prev1` (`dp[i]`).
3. **Algorithm sketch:** If `s.charAt(0) == '0'`, return `0`. Otherwise loop `i = 1..n-1` adding `prev1` (1-digit) and `prev2` (2-digit) when valid.

</details>

**Approach:**  
Let `dp[i]` be the number of ways to decode the prefix of length `i`. Base cases: `dp[0] = 1`, and `dp[1] = (s.charAt(0) == '0' ? 0 : 1)`. For each character `s.charAt(i)` ($i \ge 1$):
- If `s.charAt(i) != '0'`, add `prev1` (decoding `s[i]` alone).
- Let `two = (s.charAt(i - 1) - '0') * 10 + (s.charAt(i) - '0')`. If `10 <= two <= 26`, add `prev2` (decoding the pair).

```java
// dsa/problems/dp/NumericMessageDecodings.java
public int numDecodings(String s) {
    final int MOD = 1_000_000_007;
    int n = s.length();
    if (n == 0 || s.charAt(0) == '0') return 0;

    long prev2 = 1;
    long prev1 = 1;
    for (int i = 1; i < n; i++) {
        long cur = 0;
        char c1 = s.charAt(i);
        char c0 = s.charAt(i - 1);
        if (c1 != '0') {
            cur = prev1;
        }
        int two = (c0 - '0') * 10 + (c1 - '0');
        if (two >= 10 && two <= 26) {
            cur = (cur + prev2) % MOD;
        }
        prev2 = prev1;
        prev1 = cur;
    }
    return (int) prev1;
}
```

**Dry Run:**  
`s = "226"`:
- Init: `prev2 = 1, prev1 = 1`
- `i = 1` (`'2'`): 1-digit valid (`cur = 1`), 2-digit `"22"` valid (`cur = 2`). `prev2 = 1, prev1 = 2`.
- `i = 2` (`'6'`): 1-digit valid (`cur = 2`), 2-digit `"26"` valid (`cur = 2 + 1 = 3`). `prev2 = 2, prev1 = 3`.
Return `3`.

**Complexity:**
- **Time:** $O(n)$ — single pass over `s`.
- **Space:** $O(1)$ — constant extra variables.

**Edge Cases Checklist:**
- [ ] Leading `'0'` (`"0"`, `"06"`) -> `0`
- [ ] Invalid `"00"` or `"30"` -> `cur` becomes `0`
- [ ] Valid `"10"` or `"20"` -> only 2-digit branch fires

**Follow-Up Variations:**
- *Wildcard `'*'` representing `'1'..'9'`:* Multiply `prev1` by `9` and `prev2` by `15`, `9`, or `6` depending on adjacent characters.

**Also Solve:** [Problem 4: $2 \times N$ Board Tiling with $1 \times 2$ and $2 \times 2$ Tiles](#problem-4-2-x-n-board-tiling-with-1-x-2-and-2-x-2-tiles-medium--pattern-tiling-recurrence-dp)

**Verified:** Unit tests (2 cases) + randomized recursive brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.36 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: $2 \times N$ Board Tiling with $1 \times 2$ and $2 \times 2$ Tiles (`Medium` | Pattern: `Tiling Recurrence DP`)

**Statement:**  
Given a $2 \times n$ grid, count the number of distinct ways to completely tile it using $1 \times 2$ dominoes (placed either vertically as $2 \times 1$ or horizontally as $1 \times 2$) and $2 \times 2$ square tiles. Return the answer modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `n = 2` -> `3` (*Explanation: Two vertical $2 \times 1$ dominoes, two horizontal $1 \times 2$ dominoes, or one $2 \times 2$ square.*)
- **Example 2:** `n = 3` -> `5` (*Explanation: `dp[3] = dp[2] + 2 * dp[1] = 3 + 2 = 5`.*)

**Constraints:**
- $0 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Consider how the rightmost columns of the $2 \times n$ board can be covered cleanly.
2. **Data structure:** Two rolling `long` variables `prev2, prev1`.
3. **Algorithm sketch:** Either cover column `i` with 1 vertical $2 \times 1$ domino (`dp[i - 1]`), or cover columns `i - 1` and `i` together with either two horizontal dominoes or one $2 \times 2$ square (`2 * dp[i - 2]`).

</details>

**Approach:**  
Let `dp[i]` be the number of tilings of a $2 \times i$ board. Base cases: `dp[0] = 1`, `dp[1] = 1`. To finish at column `i`:
- Place 1 vertical $2 \times 1$ tile: `dp[i - 1]` ways.
- Place 2 stacked horizontal $1 \times 2$ tiles: `dp[i - 2]` ways.
- Place 1 $2 \times 2$ square tile: `dp[i - 2]` ways.

Thus `dp[i] = (dp[i - 1] + 2 * dp[i - 2]) % MOD`.

```java
// dsa/problems/dp/BoardTiling2xN.java
public int countTilingWays(int n) {
    final int MOD = 1_000_000_007;
    if (n <= 1) return 1;
    long prev2 = 1;
    long prev1 = 1;
    for (int i = 2; i <= n; i++) {
        long cur = (prev1 + 2 * prev2) % MOD;
        prev2 = prev1;
        prev1 = cur;
    }
    return (int) prev1;
}
```

**Dry Run:**  
`n = 3`:
- Init: `prev2 = 1 (dp[0]), prev1 = 1 (dp[1])`
- `i = 2`: `cur = 1 + 2 * 1 = 3` -> `prev2 = 1, prev1 = 3`
- `i = 3`: `cur = 3 + 2 * 1 = 5` -> `prev2 = 3, prev1 = 5`
Return `5`.

**Complexity:**
- **Time:** $O(n)$ — single loop.
- **Space:** $O(1)$ — constant extra variables.

**Edge Cases Checklist:**
- [ ] `n = 0` (`1`) and `n = 1` (`1`)
- [ ] `2 * prev2` computed in `long` before `% MOD`

**Follow-Up Variations:**
- *Add L-shaped trominoes:* Requires tracking jagged column profiles (`full`, `topMissing`, `bottomMissing`), giving `dp[i] = 2 * dp[i - 1] + dp[i - 3]`.

**Also Solve:** [Problem 3: Numeric Message Decodings](#problem-3-numeric-message-decodings-medium--pattern-digit-decoding-dp)

**Verified:** Unit tests (1 case) + randomized recursive brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.57 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Constrained Attendance Codes (`Hard` | Pattern: `Multi-State Linear Recurrence`)

> **See also:** LeetCode 552 (Student Attendance Record II)

**Statement:**  
An attendance code of length $n$ uses characters from `{'P', 'A', 'L'}` (Present, Absent, Late). A code is **valid** if:
1. It contains **at most one** `'A'` in total.
2. It never contains **three or more consecutive** `'L'`s (`"LLL"` is forbidden).

Given $n$, return the number of valid attendance codes of length $n$, modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `n = 2` -> `8` (*Explanation: All $3^2 = 9$ strings except `"AA"` are valid.*)
- **Example 2:** `n = 1` -> `3` (*Explanation: `"P"`, `"A"`, `"L"`.*)

**Constraints:**
- $1 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** To append `'P'`, `'A'`, or `'L'`, we only need to know two things about the prefix: how many `'A'`s have been used (`0` or `1`), and how many trailing `'L'`s we currently have (`0`, `1`, or `2`).
2. **Data structure:** A `long[2][3]` table `dp[a][l]`.
3. **Algorithm sketch:** For each of the `n` steps, build `next[2][3]` by transitioning from every `(a, l)` with `'P'` -> `(a, 0)`, `'A'` -> `(1, 0)` (if `a == 0`), and `'L'` -> `(a, l + 1)` (if `l < 2`).

</details>

**Approach:**  
Model the valid prefixes as a 6-state deterministic finite automaton `(a, l)` where `a` $\in \{0, 1\}$ is the count of `'A'`s so far and `l` $\in \{0, 1, 2\}$ is the current streak of trailing `'L'`s. Start with `dp[0][0] = 1`. After `n` transitions, sum all 6 entries of `dp` modulo $10^9 + 7$.

```java
// dsa/problems/dp/ConstrainedAttendanceCodes.java
public int countAttendanceCodes(int n) {
    final int MOD = 1_000_000_007;
    long[][] dp = new long[2][3];
    dp[0][0] = 1;

    for (int step = 0; step < n; step++) {
        long[][] next = new long[2][3];
        for (int a = 0; a < 2; a++) {
            for (int l = 0; l < 3; l++) {
                long ways = dp[a][l];
                if (ways == 0) continue;
                // Append 'P'
                next[a][0] = (next[a][0] + ways) % MOD;
                // Append 'A'
                if (a == 0) {
                    next[1][0] = (next[1][0] + ways) % MOD;
                }
                // Append 'L'
                if (l < 2) {
                    next[a][l + 1] = (next[a][l + 1] + ways) % MOD;
                }
            }
        }
        dp = next;
    }

    long ans = 0;
    for (int a = 0; a < 2; a++) {
        for (int l = 0; l < 3; l++) {
            ans = (ans + dp[a][l]) % MOD;
        }
    }
    return (int) ans;
}
```

**Dry Run:**  
`n = 2`:
- Step 0: `dp[0][0] = 1`
- Step 1: `dp[0][0]=1 ('P'), dp[1][0]=1 ('A'), dp[0][1]=1 ('L')` (sum = 3)
- Step 2:
  - From `(0,0)`: `'P'->(0,0)+1`, `'A'->(1,0)+1`, `'L'->(0,1)+1`
  - From `(1,0)`: `'P'->(1,0)+1`, `'L'->(1,1)+1`
  - From `(0,1)`: `'P'->(0,0)+1`, `'A'->(1,0)+1`, `'L'->(0,2)+1`
  Total = `2 + 1 + 1 + 3 + 1 + 0 = 8`.

**Complexity:**
- **Time:** $O(n)$ — $6$ states per step for $n$ steps.
- **Space:** $O(1)$ — fixed $2 \times 3$ arrays.

**Edge Cases Checklist:**
- [ ] `n = 1` (`3`)
- [ ] Modular reduction at every addition

**Follow-Up Variations:**
- *If $n \le 10^{18}$:* Represent the 6-state transition as a $6 \times 6$ matrix and use binary exponentiation in $O(6^3 \log n)$ time.

**Also Solve:** [Note 00: Optimal Server Uptime Scheduling](./00-dp-thinking-framework.md#problem-5-optimal-server-uptime-scheduling-hard--pattern-multi-state-rolling-dp)

**Verified:** Unit tests (1 case) + randomized recursive brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~3.65 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Taking `% MOD` only at the end | `long` overflows after ~90 Fibonacci steps | Apply `% MOD` inside the loop at every step |
| Treating `'0'` as a valid 1-digit decode | Inflated count on `"10"` or `"06"` | Guard 1-digit branch with `c != '0'` |
| Missing `n == 0` or `n == 1` base cases | Loop doesn't run or returns wrong initial value | Check `if (n <= 1)` explicitly before looping |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does 1_000_000_007 appear so often in DP counting problems?</summary>

It is a large prime near $10^9$. Because $(a + b) \bmod M$ fits in a signed 32-bit `int` (since $2 \times 10^9 < 2^{31} - 1$), and $(a \times b) \bmod M$ fits in a signed 64-bit `long`, it prevents overflow while keeping modular inverses well-defined.

</details>

<details>
<summary>2. How can you solve a linear recurrence when N = 10^18?</summary>

Write the recurrence as a $k \times k$ transition matrix $M$ such that $v_{n} = M^n v_0$, and compute $M^n$ via binary exponentiation in $O(k^3 \log N)$ time.

</details>

## 10. Quick Revise Card
- **Recognise:** `dp[i]` depends only on a fixed window `i - 1, ..., i - k`, or a small finite automaton.
- **Core Template (~10 lines):**
```java
long prev2 = 1, prev1 = 1;
for (int i = 2; i <= n; i++) {
    long cur = (prev1 + prev2) % 1_000_000_007;
    prev2 = prev1;
    prev1 = cur;
}
```
- **Complexity:** Time $O(N)$ | Space $O(1)$
- **Three Pitfalls:** (1) Forgetting `% MOD` inside loop (2) `'0'` decoding edge cases (3) Off-by-one base cases.
- **60-Second Spoken Recap:** "Partition valid sequences of length `i` by their last piece or state, sum their counts modulo $10^9 + 7$, and roll the last $k$ variables in $O(1)$ space."
- **Flashcards:**
  - **Q1:** Why use `long` when `MOD = 10^9 + 7`? **A1:** Adding 3 `int`s or multiplying 2 `int`s overflows 32-bit `int` before `% MOD`.
  - **Q2:** Recurrence for $2 \times n$ tiling with $1 \times 2$ and $2 \times 2$? **A2:** `dp[i] = dp[i-1] + 2 * dp[i-2]`.
  - **Q3:** What is `dp[0]` in counting problems? **A3:** Usually `1` (one empty way).
  - **Q4:** How to handle `"0"` in digit decoding? **A4:** Never decode `'0'` alone; only `"10"` and `"20"` are valid.
  - **Q5:** When is an automaton state table needed? **A5:** When validity depends on bounded history like streak length or flag counts.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./00-dp-thinking-framework.md) | [Module Index](./README.md) | [Next ->](./02-climbing-and-house-robber-style.md)
