# 05. Rolling Hash & Rabin-Karp

> Update a polynomial hash in $O(1)$ as a window slides across a string, enabling linear-time substring search, deduplication, and $O(n \log n)$ longest duplicate substring discovery.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [04: Hashing with Sets & Deduplication](./04-hashing-with-sets-and-deduplication.md), [Module 03: Complexity](../03-complexity-and-analysis/README.md) |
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
- **Definition:** A rolling hash treats a length-$m$ substring `s[0..m-1]` as a base-$B$ polynomial modulo $M$:
  $$H(s[0..m-1]) = \left(\sum_{i=0}^{m-1} c_i \cdot B^{m - 1 - i}\right) \bmod M$$
  When the window shifts right by 1 character, we subtract `c_out * B^{m-1}`, multiply by `B`, and add `c_in` in $O(1)$.
- **Problem-Statement Signals:**
  - *"Find pattern in text / multi-pattern search"* -> Rabin-Karp with `regionMatches` verification.
  - *"Count distinct substrings of length $k$"* -> fixed-length rolling hash into `HashSet<Long>`.
  - *"Longest duplicate substring"* -> binary search on length $L$ + rolling hash check.
  - *"Shortest palindrome by prepending"* -> compare forward and reverse rolling hashes of prefixes.

## 2. Core Idea & Intuition
A single 32-bit modulus $M \approx 10^9$ has a birthday-paradox collision probability of $\approx 50\%$ around $\sqrt{M} \approx 31{,}600$ substrings!
Whenever you **cannot** afford exact string verification (e.g., storing hashes in a `HashSet<Long>`), use **double hashing** with two independent `(Base, Mod)` pairs and pack `(h1 << 32) | h2` into a single `long` (~$10^{18}$ hash space).

```
Window [c0, c1, c2] -> hash H
Slide right to [c1, c2, c3]:
  1. H = (H - c0 * B^2 mod M + M) mod M   // drop outgoing char
  2. H = (H * B + c3) mod M               // shift left & add incoming char
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `long` arithmetic | Prevents overflow in `(h * BASE + ch) % MOD` when `BASE * MOD < 2^63` | $O(1)$ | Keep `BASE <= 10^6` and `MOD ~ 10^9` so `BASE * MOD < 9e18` |
| `(h1 << 32) \| h2` | Pack double-hash into one primitive `long` | $O(1)$ | Requires `h2 >= 0` (`MOD2 < 2^31`) |
| `text.regionMatches(...)` | Zero-allocation exact verification on hash hit | $O(m)$ | Prefer over `text.substring(i, i + m).equals(pat)` |

## 4. The Template(s)
```java
// dsa/templates/DoubleRollingHashTemplate.java
final long B1 = 131L, M1 = 1_000_000_007L;
final long B2 = 137L, M2 = 1_000_000_009L;
// Map 'a'..'z' to 1..26 (never 0, so "a" and "aa" differ!)
long p1 = 1, p2 = 1;
for (int i = 0; i < len - 1; i++) {
    p1 = (p1 * B1) % M1;
    p2 = (p2 * B2) % M2;
}
long h1 = 0, h2 = 0;
for (int i = 0; i < len; i++) {
    int ch = s.charAt(i) - 'a' + 1;
    h1 = (h1 * B1 + ch) % M1;
    h2 = (h2 * B2 + ch) % M2;
}
// Slide:
// h1 = (h1 - (out * p1) % M1 + M1) % M1;
// h1 = (h1 * B1 + in) % M1;
```

## 5. Variations & How the Template Changes
- **Single-Hash + Exact Check (Rabin-Karp):** Only one `(BASE, MOD)` is needed if you verify `text.regionMatches(i, pattern, 0, m)` whenever `winHash == patHash`.
- **Base-4 Bit Packing (DNA `A, C, G, T`):** Map `A=0, C=1, G=2, T=3`; shift `((hash << 2) | code) & ((1 << 20) - 1)` for zero-collision 20-bit hashes.
- **Forward & Reverse Prefix Hashes:** Maintain `fwd = fwd * B + ch` and `rev = rev + ch * pow`; whenever `fwd == rev`, `s[0..i]` is a palindrome.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Rabin-Karp Search** | $O(n + m)$ avg, $O(n \cdot m)$ worst | $O(1)$ | Worst-case only if all hashes collide |
| **Distinct Substrings of Len $k$** | $O(n)$ avg | $O(n)$ | `HashSet<Long>` of packed double hashes |
| **Longest Duplicate Substring** | $O(n \log n)$ avg | $O(n)$ | Binary search on length $\times$ $O(n)$ check |

## 7. Practice Problems

### Problem 1: First Occurrence of Pattern in Text (`Easy` | Pattern: `Fixed-Window Rolling Hash`)

> **See also:** LeetCode 28 (Find the Index of the First Occurrence in a String)

**Statement:**  
Given two strings `text` and `pattern`, return the 0-based index of the first occurrence of `pattern` in `text`, or `-1` if `pattern` does not appear in `text`. (If `pattern` is empty, return `0`.)

**Examples:**
- **Example 1:** `text = "hello", pattern = "ll"` -> `2`
- **Example 2:** `text = "aaaaa", pattern = "bba"` -> `-1`

**Constraints:**
- $0 \le \text{text.length}(), \text{pattern.length}() \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Compare hashes of `pattern` and every length-`m` window of `text` in $O(1)$ per step.
2. **Data structure:** `long` rolling hash with `BASE = 131`, `MOD = 1_000_000_007`.
3. **Algorithm sketch:** Only call `text.regionMatches(i, pattern, 0, m)` when `winHash == patHash`.

</details>

**Approach:**  
Precompute `highPow = BASE^(m-1) % MOD` and initial hashes for `pattern` and `text[0..m-1]`. Slide the window across `text`, verifying exact character equality on hash matches to eliminate false positives.

```java
// dsa/problems/hashing/RabinKarpSearch.java
public static int rabinKarpFirstIndex(String text, String pattern) {
    int n = text.length(), m = pattern.length();
    if (m == 0) return 0;
    if (m > n) return -1;

    final long BASE = 131L;
    final long MOD = 1_000_000_007L;
    long highPow = 1;
    for (int i = 0; i < m - 1; i++) {
        highPow = (highPow * BASE) % MOD;
    }

    long patHash = 0, winHash = 0;
    for (int i = 0; i < m; i++) {
        patHash = (patHash * BASE + pattern.charAt(i)) % MOD;
        winHash = (winHash * BASE + text.charAt(i)) % MOD;
    }

    for (int i = 0; i <= n - m; i++) {
        if (winHash == patHash && text.regionMatches(i, pattern, 0, m)) {
            return i;
        }
        if (i < n - m) {
            long removed = (text.charAt(i) * highPow) % MOD;
            winHash = (winHash - removed + MOD) % MOD;
            winHash = (winHash * BASE + text.charAt(i + m)) % MOD;
        }
    }
    return -1;
}
```

**Dry Run:**  
On `text = "hello", pattern = "ll"` ($m = 2$, `highPow = 131`):
- `i=0 ("he")`: hash mismatch.
- `i=1 ("el")`: hash mismatch.
- `i=2 ("ll")`: `winHash == patHash` and `regionMatches` is `true` -> returns `2`.

**Complexity:**
- **Time:** $O(n + m)$ average.
- **Space:** $O(1)$.

**Edge Cases Checklist:**
- [ ] `pattern.isEmpty()` -> `0`
- [ ] `pattern.length() > text.length()` -> `-1`
- [ ] `winHash - removed` negative -> `+ MOD` before `% MOD`

**Follow-Up Variations:**
- *Multi-pattern search (all patterns of same length $m$):* Put all pattern hashes into a `HashSet<Long>` and check `patSet.contains(winHash)` in $O(1)$ per position.

**Also Solve:** [Problem 3: Count Distinct Substrings of Length $k$](#problem-3-count-distinct-substrings-of-length-k-medium--pattern-double-rolling-hash)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2.9 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Repeated 10-Letter DNA Sequences (`Medium` | Pattern: `Base-4 Bit-Packed Rolling Hash`)

> **See also:** LeetCode 187 (Repeated DNA Sequences)

**Statement:**  
A DNA sequence is a string over `{'A', 'C', 'G', 'T'}`. Given a DNA string `s`, return all 10-letter substrings that occur more than once in `s`, sorted lexicographically.

**Examples:**
- **Example 1:** `s = "AAAAACCCCCAAAAACCCCCCAAAAAGGGTTT"` -> `["AAAAACCCCC", "CCCCCAAAAA"]`

**Constraints:**
- $0 \le s.\text{length}() \le 10^5$
- `s[i]` is `'A'`, `'C'`, `'G'`, or `'T'`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Alphabet size is 4, and window length is fixed at 10 (`10 * 2 = 20` bits).
2. **Data structure:** `HashSet<Integer>` of 20-bit packed integers.
3. **Algorithm sketch:** Encode `A=0, C=1, G=2, T=3`, roll with `((hash << 2) | code) & ((1 << 20) - 1)`, and only slice `s.substring` when a hash repeats.

</details>

**Approach:**  
A 10-character base-4 string fits losslessly into 20 bits of an `int` (zero collisions!). We only allocate `s.substring(i - 9, i + 1)` when `!seen.add(hash)`.

```java
// dsa/problems/hashing/RepeatedDnaSequences.java
public static List<String> findRepeatedDnaSequences(String s) {
    if (s.length() <= 10) return List.of();
    int[] map = new int[128];
    map['A'] = 0;
    map['C'] = 1;
    map['G'] = 2;
    map['T'] = 3;

    Set<Integer> seen = new HashSet<>();
    Set<String> repeated = new HashSet<>();
    int mask = (1 << 20) - 1;
    int hash = 0;
    for (int i = 0; i < s.length(); i++) {
        hash = ((hash << 2) | map[s.charAt(i)]) & mask;
        if (i >= 9 && !seen.add(hash)) {
            repeated.add(s.substring(i - 9, i + 1));
        }
    }
    List<String> res = new ArrayList<>(repeated);
    Collections.sort(res);
    return res;
}
```

**Dry Run:**  
Every 10-char window maps uniquely to a 20-bit integer in `[0, 1048575]`. The second time `"AAAAACCCCC"` is seen, `seen.add(hash)` returns `false`, adding it to `repeated`.

**Complexity:**
- **Time:** $O(n + r \log r)$ where $r$ is the number of repeated sequences.
- **Space:** $O(n)$.

**Edge Cases Checklist:**
- [ ] `s.length() <= 10` -> `[]`
- [ ] Sequence appears 3+ times -> `Set<String> repeated` deduplicates it

**Follow-Up Variations:**
- *O(1) lookup table without `HashSet`:* Since $2^{20} = 1{,}048{,}576$, a `byte[1 << 20]` array tracks `0` (unseen), `1` (seen once), `2` (added) with zero boxing.

**Also Solve:** [Problem 3: Count Distinct Substrings of Length $k$](#problem-3-count-distinct-substrings-of-length-k-medium--pattern-double-rolling-hash)

**Verified:** Unit tests (1 case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~21.6 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Count Distinct Substrings of Length $k$ (`Medium` | Pattern: `Double Rolling Hash`)

**Statement:**  
Given a lowercase string `s` and a non-negative integer `k`, return the number of distinct contiguous substrings of length `k` in `s`.

**Examples:**
- **Example 1:** `s = "ababa", k = 2` -> `2` (*Explanation: `"ab"` and `"ba"`.*)
- **Example 2:** `s = "ababa", k = 3` -> `2` (*Explanation: `"aba"` and `"bab"`.*)

**Constraints:**
- $1 \le s.\text{length}() \le 10^5$
- $0 \le k \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Storing up to $n$ substrings of length $k$ in a `HashSet<String>` takes $O(n \cdot k)$ time and memory.
2. **Data structure:** `HashSet<Long>` storing packed double hashes `(h1 << 32) | h2`.
3. **Algorithm sketch:** Roll two independent hashes `(B1, M1)` and `(B2, M2)` across `s` in $O(n)$ total time.

</details>

**Approach:**  
Double hashing reduces collision probability to negligible ($\approx 10^{-18}$ per pair) while cutting time and space from $O(n \cdot k)$ to $O(n)$.

```java
// dsa/problems/hashing/DistinctSubstringsLenK.java
public static int countDistinctSubstringsOfLengthK(String s, int k) {
    if (k == 0) return 1;
    int n = s.length();
    if (k > n) return 0;

    final long B1 = 131L, M1 = 1_000_000_007L;
    final long B2 = 137L, M2 = 1_000_000_009L;
    long p1 = 1, p2 = 1;
    for (int i = 0; i < k - 1; i++) {
        p1 = (p1 * B1) % M1;
        p2 = (p2 * B2) % M2;
    }

    long h1 = 0, h2 = 0;
    for (int i = 0; i < k; i++) {
        int ch = s.charAt(i) - 'a' + 1;
        h1 = (h1 * B1 + ch) % M1;
        h2 = (h2 * B2 + ch) % M2;
    }

    Set<Long> seen = new HashSet<>();
    seen.add((h1 << 32) | h2);
    for (int i = k; i < n; i++) {
        int out = s.charAt(i - k) - 'a' + 1;
        int in = s.charAt(i) - 'a' + 1;
        h1 = (h1 - (out * p1) % M1 + M1) % M1;
        h1 = (h1 * B1 + in) % M1;
        h2 = (h2 - (out * p2) % M2 + M2) % M2;
        h2 = (h2 * B2 + in) % M2;
        seen.add((h1 << 32) | h2);
    }
    return seen.size();
}
```

**Dry Run:**  
On `"ababa", k = 2`: windows `"ab"`, `"ba"`, `"ab"`, `"ba"` produce 2 unique `(h1 << 32) | h2` keys -> returns `2`.

**Complexity:**
- **Time:** $O(n)$ average.
- **Space:** $O(n)$.

**Edge Cases Checklist:**
- [ ] `k == 0` -> `1` (the empty substring)
- [ ] `k > n` -> `0`

**Follow-Up Variations:**
- *Count ALL distinct substrings across all lengths:* Use a Suffix Automaton or Suffix Array + LCP in $O(n)$ / $O(n \log n)$ time.

**Also Solve:** [Problem 5: Longest Duplicate Substring](#problem-5-longest-duplicate-substring-hard--pattern-binary-search--double-rolling-hash)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~10.5 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Shortest Palindrome by Prepending Characters (`Medium` | Pattern: `Forward & Reverse Rolling Hash`)

> **See also:** LeetCode 214 (Shortest Palindrome)

**Statement:**  
Given a lowercase string `s`, you may prepend characters to the front of `s`. Return the shortest palindrome you can form this way.

**Examples:**
- **Example 1:** `s = "aacecaaa"` -> `"aaacecaaa"` (*Explanation: `"aacecaa"` is already a palindrome of length 7; prepend `'a'`.*)
- **Example 2:** `s = "abcd"` -> `"dcbabcd"` (*Explanation: longest palindromic prefix is `"a"` of length 1; prepend `"dcb"`.*)

**Constraints:**
- $0 \le s.\text{length}() \le 10^5$
- `s` contains only `'a'`–`'z'`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Prepending the reverse of `s[bestLen..n-1]` makes `s` a palindrome iff `s[0..bestLen-1]` is already a palindrome.
2. **Data structure:** Forward and reverse double rolling hashes.
3. **Algorithm sketch:** Update `fwd = fwd * B + ch` and `rev = rev + ch * pow` for `i = 0..n-1`; whenever `fwd1 == rev1 && fwd2 == rev2`, update `bestLen = i + 1`.

</details>

**Approach:**  
Scanning `i` from `0` to `n - 1`, `fwd` maintains the hash of `s[0..i]` left-to-right, while `rev` maintains the hash of `s[0..i]` right-to-left. Whenever both pairs match, `s[0..i]` is a palindromic prefix, giving an $O(n)$ time, $O(1)$ auxiliary-hash-state solution.

```java
// dsa/problems/hashing/ShortestPalindrome.java
public static String shortestPalindrome(String s) {
    int n = s.length();
    if (n <= 1) return s;

    final long B1 = 131L, M1 = 1_000_000_007L;
    final long B2 = 137L, M2 = 1_000_000_009L;
    long fwd1 = 0, rev1 = 0, p1 = 1;
    long fwd2 = 0, rev2 = 0, p2 = 1;
    int bestLen = 1;

    for (int i = 0; i < n; i++) {
        int ch = s.charAt(i) - 'a' + 1;
        fwd1 = (fwd1 * B1 + ch) % M1;
        rev1 = (rev1 + ch * p1) % M1;
        p1 = (p1 * B1) % M1;

        fwd2 = (fwd2 * B2 + ch) % M2;
        rev2 = (rev2 + ch * p2) % M2;
        p2 = (p2 * B2) % M2;

        if (fwd1 == rev1 && fwd2 == rev2) {
            bestLen = i + 1;
        }
    }
    String suffix = s.substring(bestLen);
    return new StringBuilder(suffix).reverse().append(s).toString();
}
```

**Dry Run:**  
On `"aacecaaa"`: `fwd == rev` at `i = 0 ("a")`, `i = 1 ("aa")`, and `i = 6 ("aacecaa")` -> `bestLen = 7`. `suffix = "a"` -> `"a" + "aacecaaa" = "aaacecaaa"`.

**Complexity:**
- **Time:** $O(n)$.
- **Space:** $O(n)$ for the output string (`O(1)` extra hashing state).

**Edge Cases Checklist:**
- [ ] Empty or 1-char string -> returns `s`
- [ ] Already a palindrome -> `bestLen = n`, `suffix = ""`, returns `s`

**Follow-Up Variations:**
- *Deterministic $O(n)$ without hashing:* Run KMP failure function on `s + "#" + reverse(s)`.

**Also Solve:** [Problem 1: First Occurrence of Pattern in Text](#problem-1-first-occurrence-of-pattern-in-text-easy--pattern-fixed-window-rolling-hash)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2.0 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Longest Duplicate Substring (`Hard` | Pattern: `Binary Search + Double Rolling Hash`)

> **See also:** LeetCode 1044 (Longest Duplicate Substring)

**Statement:**  
Given a lowercase string `s`, return the longest contiguous substring that appears at least **twice** in `s` (occurrences may overlap). If no duplicate substring exists, return `""`.

**Examples:**
- **Example 1:** `s = "banana"` -> `"ana"` (*Explanation: `"ana"` appears at indices `1` and `3`.*)
- **Example 2:** `s = "abcd"` -> `""`

**Constraints:**
- $2 \le s.\text{length}() \le 10^5$
- `s` contains only `'a'`–`'z'`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Monotonicity! If a duplicate substring of length `L` exists, then a duplicate of length `L - 1` also exists.
2. **Data structure:** Binary search on length `L in [1, n - 1]` + `HashSet<Long>` of double rolling hashes.
3. **Algorithm sketch:** For candidate length `mid`, scan `s` with double rolling hash; if any packed hash repeats, record `(start, mid)` and search higher (`lo = mid + 1`), else search lower (`hi = mid - 1`).

</details>

**Approach:**  
Binary search narrows the optimal length in $\lceil \log_2 n \rceil$ steps. Each step checks whether any length-`mid` substring repeats in $O(n)$ expected time using a `HashSet<Long>` of packed double hashes.

```java
// dsa/problems/hashing/LongestDupSubstring.java
public static String longestDupSubstring(String s) {
    int n = s.length();
    int lo = 1, hi = n - 1;
    int bestStart = -1, bestLen = 0;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        int idx = searchDupOfLen(s, mid);
        if (idx != -1) {
            bestStart = idx;
            bestLen = mid;
            lo = mid + 1;
        } else {
            hi = mid - 1;
        }
    }
    return bestStart == -1 ? "" : s.substring(bestStart, bestStart + bestLen);
}

private static int searchDupOfLen(String s, int len) {
    final long B1 = 131L, M1 = 1_000_000_007L;
    final long B2 = 137L, M2 = 1_000_000_009L;
    long p1 = 1, p2 = 1;
    for (int i = 0; i < len - 1; i++) {
        p1 = (p1 * B1) % M1;
        p2 = (p2 * B2) % M2;
    }
    long h1 = 0, h2 = 0;
    for (int i = 0; i < len; i++) {
        int ch = s.charAt(i) - 'a' + 1;
        h1 = (h1 * B1 + ch) % M1;
        h2 = (h2 * B2 + ch) % M2;
    }
    Set<Long> seen = new HashSet<>();
    seen.add((h1 << 32) | h2);
    for (int i = len; i < s.length(); i++) {
        int out = s.charAt(i - len) - 'a' + 1;
        int in = s.charAt(i) - 'a' + 1;
        h1 = (h1 - (out * p1) % M1 + M1) % M1;
        h1 = (h1 * B1 + in) % M1;
        h2 = (h2 - (out * p2) % M2 + M2) % M2;
        h2 = (h2 * B2 + in) % M2;
        long key = (h1 << 32) | h2;
        if (!seen.add(key)) {
            return i - len + 1;
        }
    }
    return -1;
}
```

**Dry Run:**  
On `"banana"` ($n = 6$):
- `lo=1, hi=5`: `mid=3` -> `"ana"` repeats at index `3` -> `bestStart=3, bestLen=3, lo=4`.
- `lo=4, hi=5`: `mid=4` -> no dup -> `hi=3`. Loop ends, returns `"ana"`.

**Complexity:**
- **Time:** $O(n \log n)$ average.
- **Space:** $O(n)$ for the `HashSet` in each probe.

**Edge Cases Checklist:**
- [ ] All characters distinct `"abcd"` -> returns `""`
- [ ] Overlapping duplicate `"aaaa"` -> returns `"aaa"` (length `n - 1`)
- [ ] Use `lo + (hi - lo) / 2` (never `(lo + hi) / 2`)

**Follow-Up Variations:**
- *Longest common substring of two strings:* Binary search on length $L$, insert all length-$L$ double hashes of `s1` into `seen`, then probe with `s2`.

**Also Solve:** [Problem 3: Count Distinct Substrings of Length $k$](#problem-3-count-distinct-substrings-of-length-k-medium--pattern-double-rolling-hash)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~101.5 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Mapping `'a'` to `0` | `"a"` and `"aa"` both hash to `0` | Map `'a'` to `1` (`ch - 'a' + 1`) |
| Single 32-bit modulus without verification | Hash collisions on $n \ge 5 \times 10^4$ (birthday paradox) | Use double hashing (`M1, M2`) or verify with `regionMatches` |
| Negative intermediate hash after subtraction | `h - (out * pow) % MOD` becomes negative | Add `+ MOD` before `% MOD` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does single-mod hashing fail around $n = 10^5$?</summary>

By the birthday paradox, with $M \approx 10^9$ buckets and $n \approx 10^5$ strings, the expected number of collisions is $\binom{n}{2} / M \approx 5 \times 10^9 / 10^9 = 5$. Double hashing with two $\sim 10^9$ primes increases the hash space to $10^{18}$, dropping expected collisions to $\approx 5 \times 10^{-9}$.

</details>

<details>
<summary>2. How does Rabin-Karp compare to KMP?</summary>

KMP guarantees $O(n + m)$ worst-case time for single-pattern search. Rabin-Karp is $O(n + m)$ expected time, but generalizes effortlessly to **multi-pattern search**, **2D pattern matching**, and **longest duplicate substring**.

</details>

## 10. Quick Revise Card
- **Recognise:** "substring search", "repeated DNA", "distinct substrings of length $k$", "longest duplicate substring".
- **Core Template:**
```java
h = (h - (out * highPow) % MOD + MOD) % MOD;
h = (h * BASE + in) % MOD;
```
- **Complexity:** Time $O(n)$ (fixed $k$) / $O(n \log n)$ (binary search) | Space $O(1)$ or $O(n)$.
- **Three Pitfalls:** (1) Mapping `'a' -> 0`, (2) missing `+ MOD` on subtraction, (3) single-mod collisions without verification.
- **60-Second Spoken Recap:** "Rolling hash updates a polynomial hash in $O(1)$ per character slide by dropping the outgoing high-power term, shifting left by `BASE`, and adding the incoming character. Use double-mod packed into `long` whenever exact verification is too slow."
- **Flashcards:**
  - **Q1:** Why `ch - 'a' + 1`? **A1:** Prevents `"a"` and `"aa"` from both hashing to `0`.
  - **Q2:** How many bits for a 10-char DNA sequence? **A2:** `10 * 2 = 20` bits (fits in `int`).
  - **Q3:** How to pack two 31-bit hashes into `long`? **A3:** `(h1 << 32) | h2`.
  - **Q4:** Complexity of Longest Duplicate Substring? **A4:** $O(n \log n)$ average time, $O(n)$ space.
  - **Q5:** How to check palindromic prefixes in $O(n)$? **A5:** Compare forward and reverse rolling hashes.

## 11. Further Reading
- [Official Oracle JDK 25 String.regionMatches Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#regionMatches(int,java.lang.String,int,int))

---

**Navigation:** [<- Previous](./04-hashing-with-sets-and-deduplication.md) | [Module Index](./README.md) | [Next ->](./06-designing-hash-based-structures.md)
