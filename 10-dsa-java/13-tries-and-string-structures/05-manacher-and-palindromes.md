# 05 — Manacher & Palindromes

> Compute the maximal odd and even palindrome radius at every centre in $O(N)$ time, enabling $O(1)$ palindrome queries, substring counts, and non-overlapping palindrome DP.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [04 — KMP & Z-Algorithm](./04-kmp-and-z-algorithm.md) |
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
- **Definition:** **Manacher's Algorithm** computes two arrays of length $N$ in $O(N)$ time:
  - `d1[i]`: number of odd-length palindromes centred at `i` (so longest odd palindrome at `i` has length `2 * d1[i] - 1`).
  - `d2[i]`: number of even-length palindromes centred between `i - 1` and `i` (so longest even palindrome there has length `2 * d2[i]`).
- **Problem-Statement Signals:**
  - *"Longest palindromic substring"* with $N \le 10^5$ -> $O(N^2)$ expand-around-center risks TLE; Manacher solves it in $O(N)$.
  - *"Count all palindromic substrings"* -> $\sum (d1[i] + d2[i])$ in $O(N)$.
  - *"Is `s[l..r]` a palindrome?"* for $10^5$ queries -> $O(N)$ Manacher + $O(1)$ radius check.
  - *"Two non-overlapping palindromes"* -> Manacher radii + prefix/suffix max sweep.

## 2. Core Idea & Intuition
Like the Z-algorithm, Manacher maintains the rightmost palindrome `[l, r]` discovered so far. If the current centre `i <= r`, its mirror index across the centre of `[l, r]` is `j = l + r - i`. Because `[l, r]` is symmetric, `d1[i]` is immediately at least `min(d1[j], r - i + 1)`. We only expand character-by-character beyond `r`, so `r` advances at most $N$ times in total!

```
Active palindrome [l, r]:
s:  ... [l ..... j ..... mid ..... i ..... r] ...
                 |<-- mirror -->|
d1[i] >= min(d1[l + r - i], r - i + 1)
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[] d1, d2` | Odd and even palindrome radii | $O(N)$ build | Even mirror index is `l + r - i + 1`, not `l + r - i` |
| `long` accumulator | Summing `d1[i] + d2[i]` | $O(1)$ | $N = 10^5$ all-`'a'` string has $\approx 5 \times 10^9$ palindromes (`int` overflows!) |
| Expand-around-center | $O(N^2)$ time, $O(1)$ space DP helper | $O(N^2)$ | Prefer for $N \le 5000$ DP (e.g. min cuts) to avoid $O(N^2)$ table |

## 4. The Template(s)

```java
// dsa/templates/ManacherTemplate.java
public class ManacherTemplate {
    // Returns {d1, d2}: d1[i] = odd radius (>=1), d2[i] = even radius (>=0) at (i-1, i)
    public static int[][] manacher(String s) {
        int n = s.length();
        int[] d1 = new int[n];
        for (int i = 0, l = 0, r = -1; i < n; i++) {
            int k = (i > r) ? 1 : Math.min(d1[l + r - i], r - i + 1);
            while (0 <= i - k && i + k < n && s.charAt(i - k) == s.charAt(i + k)) {
                k++;
            }
            d1[i] = k--;
            if (i + k > r) {
                l = i - k;
                r = i + k;
            }
        }
        int[] d2 = new int[n];
        for (int i = 0, l = 0, r = -1; i < n; i++) {
            int k = (i > r) ? 0 : Math.min(d2[l + r - i + 1], r - i + 1);
            while (0 <= i - k - 1 && i + k < n && s.charAt(i - k - 1) == s.charAt(i + k)) {
                k++;
            }
            d2[i] = k--;
            if (i + k > r) {
                l = i - k - 1;
                r = i + k;
            }
        }
        return new int[][]{d1, d2};
    }
}
```

## 5. Variations & How the Template Changes
- **Sentinel-Padded `#a#b#c#` Version:** Unifies odd and even cases into one loop of length `2N + 1`, at the cost of $2\times$ memory and index translation. Keeping `d1`/`d2` directly avoids extra string allocation.
- **$O(1)$ Substring Check `isPal(l, r)`:** Let `len = r - l + 1`, `mid = l + len / 2`. Odd `len` -> `2 * d1[mid] - 1 >= len`; even `len` -> `2 * d2[mid] >= len`.

## 6. Complexity Analysis
| Algorithm | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Manacher (`d1`, `d2`)** | $O(N)$ | $O(N)$ | `r` advances at most $N$ times |
| **Batch `isPal(l, r)`** | $O(N + Q)$ | $O(N)$ | $O(1)$ per query |
| **Max Product of 2 Odd Palindromes** | $O(N)$ | $O(N)$ | Manacher `d1` + 2 linear sweeps |
| **Min Cuts Palindrome Partition** | $O(N^2)$ | $O(N)$ | Expand-around-center updates `dp[r]` directly |

## 7. Practice Problems

### Problem 1: Count All Palindromic Substrings (`Easy` | Pattern: `Manacher Radii Sum`)

> **See also:** LeetCode 647 — Palindromic Substrings

**Statement:**  
Given a string `s` of length $N$, return the total number of non-empty palindromic substrings in `s` (substrings with the same characters at different positions are counted separately).

**Examples:**
- **Example 1:** `s = "aaa"` -> `6` (*Explanation: `"a"` (x3), `"aa"` (x2), `"aaa"` (x1).*)
- **Example 2:** `s = "abc"` -> `3` (*Explanation: Only single characters.*)

**Constraints:**
- $1 \le N \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every palindromic substring has a unique centre.
2. **Data structure:** Manacher's `d1` and `d2` arrays + `long` sum.
3. **Algorithm sketch:** `d1[i]` counts odd palindromes centred at `i`, and `d2[i]` counts even palindromes centred between `i - 1` and `i`. Sum them all!

</details>

**Approach:**  
Each radius `d1[i]` represents `d1[i]` distinct odd palindromes (radii `1, 2, ..., d1[i]`) centred at `i`, and `d2[i]` represents `d2[i]` distinct even palindromes centred at `(i - 1, i)`. Summing both arrays in `long` avoids $O(N^2)$ expansion and 32-bit overflow.

```java
// dsa/problems/Strings/CountPalindromicSubstrings.java
public class CountPalindromicSubstrings {
    public long countSubstrings(String s) {
        int[][] m = ManacherTemplate.manacher(s);
        long total = 0;
        for (int x : m[0]) total += x;
        for (int x : m[1]) total += x;
        return total;
    }
}
```

**Dry Run:**  
`s = "aaa"`: `d1 = [1, 2, 1]` (sum 4), `d2 = [0, 1, 1]` (sum 2). Total = `4 + 2 = 6`.

**Complexity:**
- **Time:** $O(N)$ — linear Manacher + linear sum.
- **Space:** $O(N)$ — `d1` and `d2` arrays.

**Edge Cases Checklist:**
- [x] Single character -> `1`
- [x] $N = 10^5$ all identical characters -> $\frac{10^5 \times 100001}{2} > 2^{31}-1$ (requires `long`)

**Follow-Up Variations:**
- *Distinct palindromic substrings:* Combine Manacher with a rolling hash or Eertree (Palindromic Tree), since there are at most $N$ distinct palindromic substrings.

**Also Solve:** [Problem 2: Longest Palindromic Substring](#problem-2-longest-palindromic-substring-in-on-medium--pattern-manacher-longest-palindrome)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000$: `~2.48 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Longest Palindromic Substring in $O(N)$ (`Medium` | Pattern: `Manacher Longest Palindrome`)

> **See also:** LeetCode 5 — Longest Palindromic Substring

**Statement:**  
Given a string `s`, return its longest palindromic substring. If multiple palindromic substrings share the maximum length, return the one with the smallest starting index.

**Examples:**
- **Example 1:** `s = "babad"` -> `"bab"` (*Explanation: `"bab"` and `"aba"` both have length 3; `"bab"` starts earlier.*)
- **Example 2:** `s = "cbbd"` -> `"bb"`

**Constraints:**
- $0 \le N \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We need the longest palindrome at any centre in $O(N)$ worst-case time.
2. **Data structure:** Manacher's `d1` and `d2` arrays.
3. **Algorithm sketch:** For each `i`, odd length is `2 * d1[i] - 1` starting at `i - d1[i] + 1`; even length is `2 * d2[i]` starting at `i - d2[i]`. Track best `(len, start)`.

</details>

**Approach:**  
Scanning `d1` and `d2` checks every possible odd and even palindrome centre in $O(1)$ each, breaking ties by smaller starting index.

```java
// dsa/problems/Strings/LongestPalindromeManacher.java
public class LongestPalindromeManacher {
    public String longestPalindrome(String s) {
        if (s.isEmpty()) return "";
        int[][] m = ManacherTemplate.manacher(s);
        int[] d1 = m[0], d2 = m[1];
        int bestStart = 0, bestLen = 1;
        for (int i = 0; i < s.length(); i++) {
            int len1 = 2 * d1[i] - 1;
            int start1 = i - d1[i] + 1;
            if (len1 > bestLen || (len1 == bestLen && start1 < bestStart)) {
                bestLen = len1;
                bestStart = start1;
            }
            int len2 = 2 * d2[i];
            int start2 = i - d2[i];
            if (len2 > bestLen || (len2 == bestLen && start2 < bestStart)) {
                bestLen = len2;
                bestStart = start2;
            }
        }
        return s.substring(bestStart, bestStart + bestLen);
    }
}
```

**Dry Run:**  
`s = "babad"`: `d1 = [1, 2, 2, 1, 1]`.
- `i = 1`: `len1 = 3`, `start1 = 0` (`"bab"`).
- `i = 2`: `len1 = 3`, `start1 = 1` (tie, `1 > 0` so keep `0`).
Returns `"bab"`.

**Complexity:**
- **Time:** $O(N)$ — linear Manacher + linear scan.
- **Space:** $O(N)$ — `d1` and `d2` arrays.

**Edge Cases Checklist:**
- [x] Empty string -> `""`
- [x] Even-length longest palindrome (`"cbbd"`)
- [x] Tie-breaking by earliest start index

**Follow-Up Variations:**
- *O(1) extra space (when $N \le 5000$):* Expand around each of the $2N - 1$ centres without storing `d1`/`d2`.

**Also Solve:** [Problem 3: Batch $O(1)$ Palindrome Queries](#problem-3-batch-substring-palindrome-queries-in-o1-medium--pattern-manacher-o1-query)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000$: `~3.73 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Batch Substring Palindrome Queries in $O(1)$ (`Medium` | Pattern: `Manacher O(1) Query`)

**Statement:**  
Given a string `s` of length $N$ and $Q$ queries `[l, r]` ($0 \le l \le r < N$), return a `boolean[]` where entry `q` is `true` if `s[l..r]` is a palindrome and `false` otherwise.

**Examples:**
- **Example 1:** `s = "abacaba"`, `queries = [[0,6],[0,2],[1,4]]` -> `[true, true, false]` (*Explanation: `"abacaba"` and `"aba"` are palindromes; `"baca"` is not.*)

**Constraints:**
- $1 \le N, Q \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `s[l..r]` is a palindrome iff the maximal palindrome centred at `(l + r) / 2` has length $\ge r - l + 1$.
2. **Data structure:** Manacher's `d1` and `d2` arrays.
3. **Algorithm sketch:** Let `len = r - l + 1`, `mid = l + len / 2`. If `len` is odd, check `2 * d1[mid] - 1 >= len`; else check `2 * d2[mid] >= len`.

</details>

**Approach:**  
Any substring `s[l..r]` has a unique centre: `mid = l + len / 2` for odd length (checking `d1[mid]`), or between `mid - 1` and `mid` for even length (checking `d2[mid]`). Thus every query runs in $O(1)$ after $O(N)$ preprocessing.

```java
// dsa/problems/Strings/BatchPalindromeQueries.java
public class BatchPalindromeQueries {
    public boolean[] solve(String s, int[][] queries) {
        int[][] m = ManacherTemplate.manacher(s);
        int[] d1 = m[0], d2 = m[1];
        boolean[] ans = new boolean[queries.length];
        for (int q = 0; q < queries.length; q++) {
            int l = queries[q][0], r = queries[q][1];
            int len = r - l + 1;
            int mid = l + (len >> 1);
            ans[q] = ((len & 1) == 1)
                    ? (2 * d1[mid] - 1) >= len
                    : (2 * d2[mid]) >= len;
        }
        return ans;
    }
}
```

**Dry Run:**  
`s = "abacaba"`:
- `[0, 6]`: `len=7`, `mid=3`, `2*d1[3]-1 = 7 >= 7` -> `true`.
- `[1, 4]`: `len=4`, `mid=3`, `2*d2[3] = 0 < 4` -> `false`.

**Complexity:**
- **Time:** $O(N + Q)$ — $O(N)$ Manacher, $O(1)$ per query.
- **Space:** $O(N)$ — `d1` and `d2`.

**Edge Cases Checklist:**
- [x] Single-character query (`l == r`) -> always `true`
- [x] Whole string (`[0, n - 1]`)
- [x] Even-length vs odd-length queries

**Follow-Up Variations:**
- *Dynamic character updates:* Replace Manacher with a Fenwick Tree maintaining forward & backward rolling hashes!

**Also Solve:** [06 — String Hashing & Matching](./06-string-hashing-and-matching.md)

**Verified:** Unit tests (`1` case, 3 queries) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000, Q = 100{,}000$: `~4.03 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Maximum Product of Two Non-Overlapping Odd Palindromes (`Hard` | Pattern: `Manacher + Prefix/Suffix Sweep`)

> **See also:** LeetCode 1960 — Maximum Product of the Length of Two Palindromic Substrings

**Statement:**  
Given a string `s` of length $N \ge 2$, find two **non-overlapping** odd-length palindromic substrings `p1` and `p2` such that `p1` ends strictly before `p2` starts, and return the maximum possible product `len(p1) * len(p2)`.

**Examples:**
- **Example 1:** `s = "ababbb"` -> `9` (*Explanation: `"aba"` (length 3) and `"bbb"` (length 3) do not overlap; `3 * 3 = 9`.*)
- **Example 2:** `s = "zaaaxbbby"` -> `9` (*Explanation: `"aaa"` (3) and `"bbb"` (3).*)

**Constraints:**
- $2 \le N \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** For every split index `i`, we want `(longest odd pal ending <= i) * (longest odd pal starting >= i + 1)`.
2. **Data structure:** Manacher `d1` + `maxEnd[i]` and `maxStart[i]` arrays.
3. **Algorithm sketch:** Record each palindrome's length at its endpoints `i + r` and `i - r`, then propagate inward by `-2` (`maxEnd[i] = max(maxEnd[i], maxEnd[i+1] - 2)`), then take prefix/suffix maxes.

</details>

**Approach:**  
A palindrome of length `2r + 1` ending at `j` also induces a palindrome of length `2r - 1` ending at `j - 1` (by peeling off one character from each end). Propagating `maxEnd[i] = max(maxEnd[i], maxEnd[i + 1] - 2)` right-to-left fills in the longest odd palindrome ending **at** every index `i` in $O(N)$, and a prefix-max pass converts it to ending **at or before** `i`. Symmetrically for `maxStart`.

```java
// dsa/problems/Strings/MaxProductTwoOddPalindromes.java
import java.util.*;

public class MaxProductTwoOddPalindromes {
    public long maxProduct(String s) {
        int n = s.length();
        if (n < 2) return 0;
        int[] d1 = ManacherTemplate.manacher(s)[0];
        int[] maxEnd = new int[n];
        int[] maxStart = new int[n];
        Arrays.fill(maxEnd, 1);
        Arrays.fill(maxStart, 1);

        for (int i = 0; i < n; i++) {
            int r = d1[i] - 1;
            int len = 2 * r + 1;
            maxEnd[i + r] = Math.max(maxEnd[i + r], len);
            maxStart[i - r] = Math.max(maxStart[i - r], len);
        }
        for (int i = n - 2; i >= 0; i--) {
            maxEnd[i] = Math.max(maxEnd[i], maxEnd[i + 1] - 2);
        }
        for (int i = 1; i < n; i++) {
            maxStart[i] = Math.max(maxStart[i], maxStart[i - 1] - 2);
        }
        for (int i = 1; i < n; i++) {
            maxEnd[i] = Math.max(maxEnd[i], maxEnd[i - 1]);
        }
        for (int i = n - 2; i >= 0; i--) {
            maxStart[i] = Math.max(maxStart[i], maxStart[i + 1]);
        }

        long best = 0;
        for (int i = 0; i < n - 1; i++) {
            best = Math.max(best, (long) maxEnd[i] * maxStart[i + 1]);
        }
        return best;
    }
}
```

**Dry Run:**  
`s = "ababbb"`:
- `"aba"` at `[0..2]` sets `maxEnd[2] = 3`; `"bbb"` at `[3..5]` sets `maxStart[3] = 3`.
- At split `i = 2`: `maxEnd[2] * maxStart[3] = 3 * 3 = 9`.

**Complexity:**
- **Time:** $O(N)$ — Manacher plus 5 linear sweeps.
- **Space:** $O(N)$ — `d1`, `maxEnd`, `maxStart`.

**Edge Cases Checklist:**
- [x] `n = 2` -> `1`
- [x] Product exceeding `Integer.MAX_VALUE` (cast to `long`)
- [x] Overlapping long palindromes (e.g. `"aaaaa"`)

**Follow-Up Variations:**
- *Allow even-length palindromes too:* Also propagate `d2` lengths into `maxEnd` and `maxStart`.

**Also Solve:** [Problem 1: Count All Palindromic Substrings](#problem-1-count-all-palindromic-substrings-easy--pattern-manacher-radii-sum)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000$: `~6.86 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Minimum Cuts to Partition String into Palindromes (`Hard` | Pattern: `Expand-Around-Center + DP`)

> **See also:** LeetCode 132 — Palindrome Partitioning II

**Statement:**  
Given a string `s` of length $N$, return the minimum number of cuts needed to partition `s` into substrings such that every substring is a palindrome.

**Examples:**
- **Example 1:** `s = "aab"` -> `1` (*Explanation: Cut once into `"aa"` and `"b"`.*)
- **Example 2:** `s = "aba"` -> `0` (*Explanation: Already a palindrome.*)

**Constraints:**
- $1 \le N \le 5{,}000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `dp[r]` = minimum cuts for prefix `s[0..r]`.
2. **Data structure:** 1D `int[] dp` of size $N$.
3. **Algorithm sketch:** Expand around every odd and even centre `(l, r)`. Whenever `s[l..r]` is a palindrome, relax `dp[r] = min(dp[r], l == 0 ? 0 : dp[l - 1] + 1)`.

</details>

**Approach:**  
Precomputing an $N \times N$ `isPal` table uses $O(N^2)$ memory. Expanding around each centre `(l, r)` in order of `center = 0..N-1` visits all palindromes in $O(N^2)$ time and only $O(N)$ space, updating `dp[r]` on the fly (`dp[l - 1]` is already finalised because `l <= center`).

```java
// dsa/problems/Strings/MinPalindromeCuts.java
public class MinPalindromeCuts {
    public int minCut(String s) {
        int n = s.length();
        if (n <= 1) return 0;
        int[] dp = new int[n];
        for (int i = 0; i < n; i++) dp[i] = i;

        for (int center = 0; center < n; center++) {
            for (int l = center, r = center; l >= 0 && r < n && s.charAt(l) == s.charAt(r); l--, r++) {
                dp[r] = Math.min(dp[r], l == 0 ? 0 : dp[l - 1] + 1);
            }
            for (int l = center, r = center + 1; l >= 0 && r < n && s.charAt(l) == s.charAt(r); l--, r++) {
                dp[r] = Math.min(dp[r], l == 0 ? 0 : dp[l - 1] + 1);
            }
        }
        return dp[n - 1];
    }
}
```

**Dry Run:**  
`s = "aab"`: `dp = [0, 1, 2]`.
- `center = 0`: `(0,0)` -> `dp[0]=0`; `(0,1)` (`"aa"`) -> `dp[1]=0`.
- `center = 1`: `(1,1)` -> `dp[1]=0`.
- `center = 2`: `(2,2)` (`"b"`) -> `dp[2] = min(2, dp[1]+1) = 1`.

**Complexity:**
- **Time:** $O(N^2)$ — expand-around-center across $2N - 1$ centres.
- **Space:** $O(N)$ — only `dp[0..N-1]`.

**Edge Cases Checklist:**
- [x] Single character -> `0`
- [x] Whole string is a palindrome -> `0`
- [x] All distinct characters -> `N - 1`

**Follow-Up Variations:**
- *O(N log N) cuts:* Possible using the Palindromic Tree (Eertree) + series decomposition of palindrome borders.

**Also Solve:** [Problem 1: Count All Palindromic Substrings](#problem-1-count-all-palindromic-substrings-easy--pattern-manacher-radii-sum)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 5{,}000$: `~0.18 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `d2[l + r - i]` instead of `d2[l + r - i + 1]` | Wrong even-palindrome radii | Remember even centre `(i - 1, i)` shifts mirror by `+1` |
| Summing `d1[i] + d2[i]` in `int` | Negative overflow on $N = 10^5$ repetitive strings | Use `long` accumulator |
| Forgetting `maxEnd[i] = max(maxEnd[i], maxEnd[i+1] - 2)` | Misses shorter odd palindromes ending at `i` | Peel-and-propagate before taking prefix max |

## 9. Interview Questions & Answers
<details>
<summary>1. Why can a string of length N have at most N distinct palindromic substrings?</summary>

Whenever we extend a string by 1 character `s[i]`, only the **longest** new palindrome ending at `i` can be brand new; every shorter palindrome ending at `i` is symmetric inside that longest palindrome and therefore already appeared as a mirror earlier in the string.

</details>

<details>
<summary>2. How does Manacher achieve O(N) time despite the nested `while` loop?</summary>

Every iteration of the `while` loop that succeeds beyond `r` strictly increases `r` by `1`. Since `r` starts at `-1` and never exceeds `N - 1`, total successful expansions beyond `r` are at most $N$.

</details>

## 10. Quick Revise Card
- **Recognise:** $O(N)$ longest palindrome, count all palindromes, $O(1)$ `isPal(l, r)` queries, or non-overlapping palindrome DP.
- **Core Template (~10 lines):**
```java
int[] d1 = new int[n];
for (int i = 0, l = 0, r = -1; i < n; i++) {
    int k = (i > r) ? 1 : Math.min(d1[l + r - i], r - i + 1);
    while (0 <= i - k && i + k < n && s.charAt(i - k) == s.charAt(i + k)) k++;
    d1[i] = k--;
    if (i + k > r) { l = i - k; r = i + k; }
}
```
- **Complexity:** Time $O(N)$ | Space $O(N)$
- **Three Pitfalls:** (1) Off-by-one `d2` mirror `l + r - i + 1`; (2) `int` overflow in count; (3) Missing `-2` inward propagation in P4.
- **60-Second Spoken Recap:** "Manacher's algorithm computes odd (`d1`) and even (`d2`) palindrome radii at every centre in $O(N)$ by mirroring inside the rightmost palindrome `[l, r]`. Summing `d1[i] + d2[i]` counts all palindromic substrings in $O(N)$, and checking `2*d1[mid]-1 >= len` or `2*d2[mid] >= len` answers any substring palindrome query in $O(1)$."
- **Flashcards:**
  - **Q1:** Longest odd palindrome length at centre `i`? **A1:** `2 * d1[i] - 1`.
  - **Q2:** Longest even palindrome length at `(i - 1, i)`? **A2:** `2 * d2[i]`.
  - **Q3:** Mirror index in `d1` vs `d2`? **A3:** `l + r - i` for `d1`; `l + r - i + 1` for `d2`.
  - **Q4:** Space complexity of `MinPalindromeCuts` with expand-around-center? **A4:** $O(N)$ (no $N \times N$ boolean table).
  - **Q5:** Maximum number of palindromic substrings in length $N$? **A5:** $N(N+1)/2$ total, at most $N$ distinct.

## 11. Further Reading
- [06 — String Hashing & Matching](./06-string-hashing-and-matching.md)
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./04-kmp-and-z-algorithm.md) | [Module Index](./README.md) | [Next ->](./06-string-hashing-and-matching.md)
