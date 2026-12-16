# 04 — KMP & Z-Algorithm

> Match patterns, detect string periodicity, and compute prefix-suffix borders in strict $O(N + M)$ worst-case time without hashing collisions.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [00 — Trie Implementation & Variations](./00-trie-implementation-and-variations.md), [07 — Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md) |
| **Estimated Time** | 55–70 min |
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
  - **KMP Prefix Function (`pi[i]` / `lps[i]`):** Length of the longest proper prefix of `s[0..i]` that is also a suffix of `s[0..i]`.
  - **Z-Function (`z[i]`):** Length of the longest common prefix (LCP) between `s` and the suffix `s[i..N-1]` (`z[0] = 0` by convention).
- **Problem-Statement Signals:**
  - *"Find all occurrences of `pattern` in `text`"* in deterministic $O(N + M)$ -> KMP or `Z(pattern + '\0' + text)`.
  - *"Is `s` made by repeating a substring $k \ge 2$ times?"* -> KMP period `N - pi[N - 1]`.
  - *"Shortest palindrome by prepending characters"* -> KMP on `s + '\0' + reverse(s)`.
  - *"How many times does each prefix `s[0..i]` occur in `s`?"* -> Z-array + suffix-sum frequency trick.
  - *Constraint cue* -> $N, M \le 10^5$ rules out $O(NM)$ naive matching.

## 2. Core Idea & Intuition
Both algorithms avoid re-comparing characters that are already known to match:
- **KMP (`pi`):** When `text[i]` mismatches `pattern[j]`, `pattern[0..j-1]` has already matched. The fallback `j = pi[j - 1]` jumps `j` to the longest border of `pattern[0..j-1]`, never moving `i` backward. Since `j` increases by at most `1` per outer step and only decreases on `while` iterations (bounded by total increases), total work is $O(N + M)$.
- **Z-Algorithm (`z`):** Maintains the rightmost **Z-box** `[l, r]` where `s[l..r] == s[0..r-l]`. When `i <= r`, we initialise `z[i] = min(r - i + 1, z[i - l])` in $O(1)$ and only extend character-by-character past `r`. Since `r` only moves right, total comparisons are $\le 2N$.

```
Z-box [l, r] invariant:
s:  [0 ..... r-l] ... [l ..... i ... r] ...
     |== same ==|      |== same ==|
    z[i - l] gives a free lower bound up to (r - i + 1)!
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[] pi` | KMP prefix-function array | $O(M)$ build | Off-by-one: `pi[i]` is a **length**, so `j = pi[j - 1]` is the next index to compare |
| `int[] z` | Z-function LCP array | $O(N)$ build | Must use `Math.min(r - i + 1, z[i - l])`; forgetting `r - i + 1` breaks $O(N)$ |
| `'\0'` separator | Joins `pattern + '\0' + text` | $O(N + M)$ | Choose a sentinel not in the input alphabet (`'\0'` for ASCII printable strings) |
| `StringBuilder` | Building reversed/prepended strings | $O(N)$ | Never concatenate `String` in a loop |

## 4. The Template(s)

```java
// dsa/templates/KmpAndZTemplate.java
public class KmpAndZTemplate {
    public static int[] prefixFunction(String s) {
        int n = s.length();
        int[] pi = new int[n];
        for (int i = 1; i < n; i++) {
            int j = pi[i - 1];
            while (j > 0 && s.charAt(i) != s.charAt(j)) {
                j = pi[j - 1];
            }
            if (s.charAt(i) == s.charAt(j)) {
                j++;
            }
            pi[i] = j;
        }
        return pi;
    }

    public static int[] zFunction(String s) {
        int n = s.length();
        int[] z = new int[n];
        int l = 0, r = 0;
        for (int i = 1; i < n; i++) {
            if (i <= r) {
                z[i] = Math.min(r - i + 1, z[i - l]);
            }
            while (i + z[i] < n && s.charAt(z[i]) == s.charAt(i + z[i])) {
                z[i]++;
            }
            if (i + z[i] - 1 > r) {
                l = i;
                r = i + z[i] - 1;
            }
        }
        return z;
    }
}
```

## 5. Variations & How the Template Changes
- **Streaming KMP (No Combined String):** Keep `pi` of `pattern` ($O(M)$ space) and scan `text` character-by-character; ideal when `text` is a huge stream.
- **KMP Automaton (`next[state][char]`):** Precompute transitions in $O(M \cdot \Sigma)$ for DP on strings avoiding a forbidden substring.
- **Z-Array vs KMP:** Z-array directly gives `LCP(s, s[i..])`, making prefix-occurrence counting effortless; KMP directly gives border lengths for periodicity and DP transitions.

## 6. Complexity Analysis
| Algorithm | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **KMP Search** | $O(N + M)$ | $O(M)$ | Worst-case linear; no hash collisions |
| **Z-Algorithm Search** | $O(N + M)$ | $O(N + M)$ | Concatenates `pattern + '\0' + text` |
| **Periodicity / Shortest Palindrome** | $O(N)$ | $O(N)$ | Single `pi` array pass |
| **All Prefix Frequencies** | $O(N)$ | $O(N)$ | Single `z` array + reverse suffix sum |

## 7. Practice Problems

### Problem 1: Exact Substring Search via Prefix Function (`Easy` | Pattern: `KMP First Occurrence`)

> **See also:** LeetCode 28 — Find the Index of the First Occurrence in a String

**Statement:**  
Given two strings `text` and `pattern`, return the 0-based index of the first occurrence of `pattern` in `text`, or `-1` if `pattern` does not appear in `text` (return `0` if `pattern` is empty). Implement this in deterministic $O(N + M)$ worst-case time without `String.indexOf`.

**Examples:**
- **Example 1:** `text = "ababcabcabababd"`, `pattern = "ababd"` -> `10` (*Explanation: `"ababd"` starts at index 10.*)
- **Example 2:** `text = "hello"`, `pattern = "world"` -> `-1` (*Explanation: Not present.*)

**Constraints:**
- $0 \le |text|, |pattern| \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Naive matching takes $O(NM)$ on inputs like `"aaa...ab"` inside `"aaa...a"`.
2. **Data structure:** KMP prefix array `pi` of length `pattern.length()`.
3. **Algorithm sketch:** Walk `i` through `text` and `j` through `pattern`; on mismatch with `j > 0`, jump `j = pi[j - 1]`. When `j == pattern.length()`, return `i - pattern.length() + 1`.

</details>

**Approach:**  
Precomputing `pi` on `pattern` lets us skip redundant comparisons whenever a partial match fails, guaranteeing `i` never decrements and `j` drops at most as many times as it incremented.

```java
// dsa/problems/Strings/KmpFirstMatch.java
public class KmpFirstMatch {
    public int strStr(String text, String pattern) {
        if (pattern.isEmpty()) return 0;
        int[] pi = KmpAndZTemplate.prefixFunction(pattern);
        int j = 0;
        for (int i = 0; i < text.length(); i++) {
            while (j > 0 && text.charAt(i) != pattern.charAt(j)) {
                j = pi[j - 1];
            }
            if (text.charAt(i) == pattern.charAt(j)) {
                j++;
            }
            if (j == pattern.length()) {
                return i - pattern.length() + 1;
            }
        }
        return -1;
    }
}
```

**Dry Run:**  
`pattern = "ababd"`, `pi = [0, 0, 1, 2, 0]`.
In `text = "ababc..."`: at `i = 4` (`'c'` vs `'d'`), `j = 4` falls back to `pi[3] = 2`, then `pi[1] = 0`. At `i = 10..14`, `j` reaches `5` -> returns `14 - 5 + 1 = 10`.

**Complexity:**
- **Time:** $O(N + M)$ — $O(M)$ to build `pi`, $O(N)$ to scan `text`.
- **Space:** $O(M)$ — only `pi` of size `pattern.length()` is allocated.

**Edge Cases Checklist:**
- [x] Empty `pattern` -> `0`
- [x] `pattern` longer than `text` -> `-1`
- [x] Highly repetitive input (`"aaaa...b"`)

**Follow-Up Variations:**
- *Find all matches:* Instead of returning on `j == m`, record `i - m + 1` and set `j = pi[j - 1]` to continue finding overlapping matches.

**Also Solve:** [Problem 3: All Occurrences via Z-Array](#problem-3-count-all-occurrences-using-the-z-array-medium--pattern-z-algorithm-all-matches)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000$: `~1.91 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Shortest Repeating Seed of a String (`Medium` | Pattern: `KMP Periodicity`)

> **See also:** LeetCode 459 — Repeated Substring Pattern

**Statement:**  
Given a non-empty string `s` of length $N$, return the length of the shortest string `t` such that `s` equals `t` concatenated one or more times (`s = t + t + ... + t`). If `s` cannot be decomposed into a shorter repeating seed, return $N$.

**Examples:**
- **Example 1:** `s = "ababab"` -> `2` (*Explanation: `"ab"` repeated 3 times forms `"ababab"`.*)
- **Example 2:** `s = "ababa"` -> `5` (*Explanation: No strict prefix divides `s` evenly.*)

**Constraints:**
- $1 \le N \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** If `s` has period `p`, then `s[0..N-p-1] == s[p..N-1]`, which is a border of length `N - p`!
2. **Data structure:** KMP prefix array `pi` on `s`.
3. **Algorithm sketch:** Let `p = n - pi[n - 1]`. `p` is the smallest period iff `pi[n - 1] > 0 && n % p == 0`.

</details>

**Approach:**  
By the Fine and Wilf / KMP border theorem, `p = n - pi[n - 1]` is the smallest period of `s` (meaning `s[i] == s[i + p]` for all valid `i`). For `s` to be an exact integer multiple of `s[0..p-1]`, `p` must also divide `n` evenly (`n % p == 0`) with `pi[n - 1] > 0`.

```java
// dsa/problems/Strings/ShortestRepeatingSeed.java
public class ShortestRepeatingSeed {
    public int shortestSeedLength(String s) {
        int n = s.length();
        if (n == 0) return 0;
        int[] pi = KmpAndZTemplate.prefixFunction(s);
        int period = n - pi[n - 1];
        return (pi[n - 1] > 0 && n % period == 0) ? period : n;
    }
}
```

**Dry Run:**  
- `"ababab"` ($N = 6$): `pi = [0, 0, 1, 2, 3, 4]`. `period = 6 - 4 = 2`. `6 % 2 == 0` -> `2`.
- `"ababa"` ($N = 5$): `pi = [0, 0, 1, 2, 3]`. `period = 5 - 3 = 2`. `5 % 2 != 0` -> `5`.

**Complexity:**
- **Time:** $O(N)$ — single `prefixFunction` pass.
- **Space:** $O(N)$ — `pi` array.

**Edge Cases Checklist:**
- [x] Single-character string (`n = 1`) -> `1`
- [x] All identical characters (`"aaaaa"`) -> `1`
- [x] Border exists but `n % period != 0` (`"ababa"`) -> `n`

**Follow-Up Variations:**
- *Check if `s` is a rotation of `t`:* Run KMP searching `t` inside `s + s` (when `s.length() == t.length()`).

**Also Solve:** [Problem 4: Shortest Palindrome by Prepending](#problem-4-shortest-palindrome-by-prepending-characters-medium--pattern-kmp-border)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000$: `~0.77 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Count All Occurrences Using the Z-Array (`Medium` | Pattern: `Z-Algorithm All Matches`)

**Statement:**  
Given `text` and non-empty `pattern`, return a `List<Integer>` of all 0-based starting indices in `text` where `pattern` occurs (including overlapping matches), in ascending order.

**Examples:**
- **Example 1:** `text = "aaaaa"`, `pattern = "aa"` -> `[0, 1, 2, 3]` (*Explanation: Overlapping matches at indices 0, 1, 2, 3.*)
- **Example 2:** `text = "abc"`, `pattern = "abcd"` -> `[]`

**Constraints:**
- $0 \le |text| \le 10^5$, $1 \le |pattern| \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `z[i]` measures how many characters starting at `i` match the prefix of the string.
2. **Data structure:** Combined string `pattern + '\0' + text` and its Z-array.
3. **Algorithm sketch:** Any index `i > pattern.length()` with `z[i] == pattern.length()` marks an exact match at `i - pattern.length() - 1`.

</details>

**Approach:**  
Placing the sentinel `'\0'` (guaranteed absent from printable text) between `pattern` and `text` caps every `z[i]` at `pattern.length()`. Wherever `z[i] == m`, `text` matches `pattern` completely starting at `i - m - 1`.

```java
// dsa/problems/Strings/ZAllMatches.java
import java.util.*;

public class ZAllMatches {
    public List<Integer> findAll(String text, String pattern) {
        List<Integer> res = new ArrayList<>();
        int m = pattern.length(), n = text.length();
        if (m == 0) {
            for (int i = 0; i <= n; i++) res.add(i);
            return res;
        }
        if (m > n) return res;
        String combined = pattern + '\0' + text;
        int[] z = KmpAndZTemplate.zFunction(combined);
        for (int i = m + 1; i < combined.length(); i++) {
            if (z[i] == m) {
                res.add(i - m - 1);
            }
        }
        return res;
    }
}
```

**Dry Run:**  
`combined = "aa\0aaaaa"` (length 8, `m = 2`):
`z = [0, 1, 0, 2, 2, 2, 2, 1]`.
Indices `3, 4, 5, 6` have `z[i] == 2` -> `i - 3` gives `[0, 1, 2, 3]`.

**Complexity:**
- **Time:** $O(N + M)$ — single Z-array computation.
- **Space:** $O(N + M)$ — combined string and `z` array.

**Edge Cases Checklist:**
- [x] Overlapping matches (`"aaaaa"` / `"aa"`)
- [x] `pattern` longer than `text` -> `[]`
- [x] No matches -> `[]`

**Follow-Up Variations:**
- *Wildcard / 1-mismatch matching:* Compute `z1 = Z(pat + '\0' + text)` and `z2 = Z(rev(pat) + '\0' + rev(text))`; a match with $\le 1$ mismatch exists at `i` iff `z1[i] + z2[mirror] >= m - 1`.

**Also Solve:** [Problem 5: Frequency of Every Prefix](#problem-5-frequency-of-every-prefix-across-the-string-hard--pattern-z-array-prefix-frequency)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000$: `~1.20 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Shortest Palindrome by Prepending Characters (`Medium` | Pattern: `KMP Border`)

> **See also:** LeetCode 214 — Shortest Palindrome

**Statement:**  
Given a string `s`, return the shortest palindrome you can form by prepending zero or more characters to the beginning of `s`.

**Examples:**
- **Example 1:** `s = "aacecaaa"` -> `"aaacecaaa"` (*Explanation: `"aacecaa"` is already a palindrome of length 7; prepend `'a'`.*)
- **Example 2:** `s = "abcd"` -> `"dcbabcd"` (*Explanation: Only `"a"` is a palindromic prefix; prepend `"dcb"`.*)

**Constraints:**
- $0 \le |s| \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Minimising prepended characters = maximising the **longest palindromic prefix** of `s`.
2. **Data structure:** KMP prefix array `pi` on `s + '\0' + reverse(s)`.
3. **Algorithm sketch:** A prefix of `s` is a palindrome iff it equals a suffix of `reverse(s)`. Thus `pi[last]` is the exact length of the longest palindromic prefix!

</details>

**Approach:**  
Checking every prefix of `s` naively takes $O(N^2)$. By forming `s + '\0' + reverse(s)`, any border of the combined string must be a prefix of `s` that equals a suffix of `reverse(s)` — which is by definition a palindrome! The sentinel `'\0'` prevents the match from exceeding `s.length()`.

```java
// dsa/problems/Strings/ShortestPalindromePrepend.java
public class ShortestPalindromePrepend {
    public String shortestPalindrome(String s) {
        if (s.length() <= 1) return s;
        String rev = new StringBuilder(s).reverse().toString();
        String combined = s + '\0' + rev;
        int[] pi = KmpAndZTemplate.prefixFunction(combined);
        int palPrefixLen = pi[combined.length() - 1];
        return rev.substring(0, s.length() - palPrefixLen) + s;
    }
}
```

**Dry Run:**  
`s = "aacecaaa"`, `rev = "aaacecaa"`.
`combined = "aacecaaa\0aaacecaa"`.
`pi[last] = 7` (`"aacecaa"`). `rev.substring(0, 8 - 7) = "a"`. Result: `"aaacecaaa"`.

**Complexity:**
- **Time:** $O(N)$ — linear reverse, concatenation, and KMP `pi`.
- **Space:** $O(N)$ — `combined` and `pi` of length $2N + 1$.

**Edge Cases Checklist:**
- [x] Empty or single-character string
- [x] Already a palindrome (`palPrefixLen == s.length()`)
- [x] No palindromic prefix longer than 1

**Follow-Up Variations:**
- *Append characters to the end:* Run KMP on `reverse(s) + '\0' + s` to find the longest palindromic suffix.

**Also Solve:** [05 — Manacher & Palindromes](./05-manacher-and-palindromes.md)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000$: `~1.99 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Frequency of Every Prefix Across the String (`Hard` | Pattern: `Z-Array Prefix Frequency`)

> **See also:** Codeforces 432D — Prefixes and Suffixes (Core Counting Step)

**Statement:**  
Given a string `s` of length $N$, return an `int[]` of length $N$ where `ans[i]` is the total number of times the prefix `s[0..i]` occurs as a substring inside `s`.

**Examples:**
- **Example 1:** `s = "ababa"` -> `[3, 2, 2, 1, 1]` (*Explanation: `"a"` occurs 3 times, `"ab"` 2 times, `"aba"` 2 times, `"abab"` 1 time, `"ababa"` 1 time.*)
- **Example 2:** `s = "aaaa"` -> `[4, 3, 2, 1]`

**Constraints:**
- $1 \le N \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** At every index `i`, `z[i]` tells us the **longest** prefix starting at `i` — which implies every shorter prefix `1..z[i]` also starts at `i`!
2. **Data structure:** Frequency bucket `freq[1..N]` + reverse suffix sum.
3. **Algorithm sketch:** Increment `freq[z[i]]` for each `i >= 1` (plus `freq[N] = 1` for `i = 0`), then sweep `len = N - 1` down to `1` doing `freq[len] += freq[len + 1]`.

</details>

**Approach:**  
If a prefix of length `L = z[i]` starts at index `i`, then every shorter prefix of length `1, 2, ..., L` also starts at `i`. Instead of incrementing `1..L` in a loop ($O(N^2)$), we only increment `freq[L]` and accumulate suffix sums from `N` down to `1` in $O(N)$!

```java
// dsa/problems/Strings/PrefixFrequencies.java
public class PrefixFrequencies {
    public int[] countPrefixOccurrences(String s) {
        int n = s.length();
        if (n == 0) return new int[0];
        int[] z = KmpAndZTemplate.zFunction(s);
        int[] freq = new int[n + 1];
        freq[n] = 1; // full string s[0..n-1] occurs once at index 0
        for (int i = 1; i < n; i++) {
            if (z[i] > 0) freq[z[i]]++;
        }
        for (int len = n - 1; len >= 1; len--) {
            freq[len] += freq[len + 1];
        }
        int[] ans = new int[n];
        for (int i = 0; i < n; i++) {
            ans[i] = freq[i + 1];
        }
        return ans;
    }
}
```

**Dry Run:**  
`s = "ababa"`, `z = [0, 0, 3, 0, 1]`.
- `freq[5] = 1`, `freq[3]++` (from `z[2]=3`), `freq[1]++` (from `z[4]=1`) -> `freq = [0, 1, 0, 1, 0, 1]`.
- Reverse suffix sum: `freq[4]=1, freq[3]=2, freq[2]=2, freq[1]=3`.
- Output: `[3, 2, 2, 1, 1]`.

**Complexity:**
- **Time:** $O(N)$ — Z-array plus two linear passes.
- **Space:** $O(N)$ — `z`, `freq`, and `ans` arrays.

**Edge Cases Checklist:**
- [x] Single character -> `[1]`
- [x] All identical characters (`"aaaa"`) -> `[4, 3, 2, 1]`
- [x] All distinct characters (`"abcd"`) -> `[1, 1, 1, 1]`

**Follow-Up Variations:**
- *Prefix-Suffixes only:* Filter indices where `z[i] == n - i` (i.e. `i + z[i] == n`), then look up `freq[n - i]`.

**Also Solve:** [Problem 3: All Occurrences via Z-Array](#problem-3-count-all-occurrences-using-the-z-array-medium--pattern-z-algorithm-all-matches)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000$: `~2.05 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `if (text.charAt(i) != ...)` instead of `while (j > 0 && ...)` | Skips valid shorter borders on mismatch | Always use `while (j > 0 && ...)` for KMP fallback |
| Forgetting `'\0'` separator in Z / KMP combined string | Matches bleed across `pattern` into `text` | Insert a sentinel character not in the alphabet |
| Omitting `r - i + 1` cap in `z[i] = Math.min(r - i + 1, z[i - l])` | Degrades to $O(N^2)$ or reads stale Z-box | Always cap `z[i]` at `r - i + 1` |

## 9. Interview Questions & Answers
<details>
<summary>1. When should you prefer KMP over Z-Algorithm, or vice versa?</summary>

**KMP** uses $O(M)$ extra space (only `pi` of the pattern) and streams `text` without concatenating strings. **Z-Algorithm** is cleaner when you need `LCP(s, s[i..])` directly (e.g., prefix frequencies or 1-mismatch matching). Both are $O(N + M)$ worst-case time.

</details>

<details>
<summary>2. Why is KMP guaranteed $O(N + M)$ even with the inner `while` loop?</summary>

Potential-function argument: each iteration of the outer `for` loop increases `j` by at most `1` (at most $N$ times total). Each iteration of the inner `while` loop strictly decreases `j` (`pi[j - 1] < j`), and `j >= 0`, so the `while` loop can execute at most $N$ times across the entire run.

</details>

## 10. Quick Revise Card
- **Recognise:** Deterministic $O(N + M)$ pattern matching, string periodicity, prefix-suffix borders, or prefix occurrence counts.
- **Core Template (~10 lines):**
```java
int[] pi = new int[n];
for (int i = 1; i < n; i++) {
    int j = pi[i - 1];
    while (j > 0 && s.charAt(i) != s.charAt(j)) j = pi[j - 1];
    if (s.charAt(i) == s.charAt(j)) j++;
    pi[i] = j;
}
```
- **Complexity:** Time $O(N + M)$ | Space $O(M)$ (KMP) or $O(N + M)$ (Z)
- **Three Pitfalls:** (1) `if` instead of `while` in KMP; (2) Missing sentinel `'\0'`; (3) Missing `r - i + 1` cap in Z-box.
- **60-Second Spoken Recap:** "KMP's prefix function `pi[i]` stores the longest proper border of `s[0..i]`, letting mismatches jump directly via `j = pi[j - 1]` in $O(N + M)$ total time and giving the smallest period `n - pi[n-1]`. The Z-algorithm maintains the rightmost matching box `[l, r]` to compute `LCP(s, s[i..])` in $O(N)$, which also counts all prefix frequencies via a reverse suffix sum."
- **Flashcards:**
  - **Q1:** What does `pi[i]` represent in KMP? **A1:** Length of the longest proper prefix of `s[0..i]` that is also a suffix.
  - **Q2:** When is `s` periodic with seed length `p = n - pi[n-1]`? **A2:** When `pi[n-1] > 0 && n % p == 0`.
  - **Q3:** What does `z[i]` represent? **A3:** Length of the longest common prefix of `s` and `s[i..n-1]`.
  - **Q4:** Why do we use `'\0'` in `pattern + '\0' + text`? **A4:** To ensure no match spans across the boundary.
  - **Q5:** Space complexity of streaming KMP? **A5:** $O(M)$ where $M = |pattern|$.

## 11. Further Reading
- [05 — Manacher & Palindromes](./05-manacher-and-palindromes.md)
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./03-suffix-structures-overview.md) | [Module Index](./README.md) | [Next ->](./05-manacher-and-palindromes.md)
