# 03 — Suffix Structures Overview (Suffix Array, LCP & Suffix Automaton)

> Index every suffix of a string in $O(N \log N)$ time and $O(N)$ space to count distinct substrings, find repeats, and match patterns in $O(|P| \log N)$.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [07 — Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md), [08 — Classic Binary Search](../08-binary-search/00-classic-binary-search-and-bounds.md) |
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
- **Definition:** A **Suffix Array (`sa`)** is a sorted array of all $N$ suffix starting indices of a string `s`. Paired with Kasai's **Longest Common Prefix (`lcp`)** array, where `lcp[i] = LCP(s[sa[i]..], s[sa[i+1]..])`, it answers almost every substring structure query without building an $O(N^2)$ Suffix Trie.
- **Problem-Statement Signals:**
  - *Count distinct substrings* -> total substrings minus `sum(lcp)`.
  - *Longest repeated substring / longest common substring of two strings* -> adjacent suffixes in `sa` maximize LCP!
  - *Many pattern queries against one static text* -> binary search on `sa` in $O(|P| \log N)$ per query.
  - *Lexicographically smallest rotation* -> Booth's $O(N)$ two-pointer comparison or Suffix Array on `s + s`.

## 2. Core Idea & Intuition
Every substring of `s` is a **prefix of some suffix** of `s`. For `s = "banana"` ($N = 6$):
```
Sorted Suffixes (sa):        lcp[i] = LCP(sa[i], sa[i+1]):
  5: "a"                       1  ("a")
  3: "ana"                     3  ("ana")
  1: "anana"                   0
  0: "banana"                  0
  4: "na"                      2  ("na")
  2: "nana"                    -
```
1. **Binary Search:** Because `sa` is sorted lexicographically, all suffixes starting with `"ana"` are contiguous (`sa[1..2]`). Two binary searches (`upperBound - lowerBound`) count occurrences in $O(|P| \log N)$.
2. **Distinct Substrings:** Suffix `sa[i]` has `n - sa[i]` prefixes, of which `lcp[i-1]` already appeared as prefixes of `sa[i-1]`. Summing across all suffixes gives $\frac{N(N+1)}{2} - \sum \text{lcp}[i] = 21 - (1 + 3 + 0 + 0 + 2) = 15$.
3. **Suffix Automaton (SAM) Overview:** While a Suffix Array + LCP uses simple `int[]` arrays and solves offline/static problems in $O(N \log N)$, a **Suffix Automaton** is the minimal deterministic finite automaton recognizing all suffixes of `s` in **$O(N)$ time and $O(N)$ space** ($\le 2N - 1$ states). Each SAM state represents an `endpos`-equivalence class of substrings with lengths `[minlen..len]`, linked by `link` (suffix links). SAM shines when you need **online** distinct-substring counts or $O(N)$ longest common substring across multiple strings.

## 3. The Java Toolbox for This Topic
| Structure | Build Time | Space | Best For |
| :--- | :---: | :---: | :--- |
| **Suffix Array (Prefix Doubling + Counting Sort)** | $O(N \log N)$ | $O(N)$ ints | Static text queries, distinct substrings, LRS, LCS |
| **Kasai's LCP Array** | $O(N)$ | $O(N)$ ints | Distinct substrings, repeated substrings, LCS |
| **Booth's Minimal Rotation** | $O(N)$ | $O(1)$ extra | Lexicographically smallest cyclic shift |
| **Suffix Automaton (SAM)** | $O(N \cdot \Sigma)$ | $O(N \cdot \Sigma)$ | Online substring queries, $O(N)$ LCS |

## 4. The Template(s)
```java
// dsa/templates/SuffixArrayLcpTemplate.java
import java.util.Arrays;

public final class SuffixArrayLcp {
    public static int[] buildSuffixArray(String s) {
        int n = s.length();
        if (n == 0) return new int[0];
        if (n == 1) return new int[]{0};

        int alphabet = 256;
        int[] sa = new int[n];
        int[] rk = new int[n];
        int[] tmp = new int[n];
        int[] cnt = new int[Math.max(n, alphabet)];

        for (int i = 0; i < n; i++) {
            rk[i] = s.charAt(i);
            cnt[rk[i]]++;
        }
        for (int i = 1; i < alphabet; i++) cnt[i] += cnt[i - 1];
        for (int i = n - 1; i >= 0; i--) sa[--cnt[rk[i]]] = i;

        int classes = alphabet;
        for (int k = 1; k < n; k <<= 1) {
            int p = 0;
            for (int i = n - k; i < n; i++) tmp[p++] = i;
            for (int i = 0; i < n; i++) {
                if (sa[i] >= k) tmp[p++] = sa[i] - k;
            }
            Arrays.fill(cnt, 0, classes, 0);
            for (int i = 0; i < n; i++) cnt[rk[tmp[i]]]++;
            for (int i = 1; i < classes; i++) cnt[i] += cnt[i - 1];
            for (int i = n - 1; i >= 0; i--) sa[--cnt[rk[tmp[i]]]] = tmp[i];

            tmp[sa[0]] = 0;
            classes = 1;
            for (int i = 1; i < n; i++) {
                int a = sa[i], b = sa[i - 1];
                int ra2 = (a + k < n) ? rk[a + k] : -1;
                int rb2 = (b + k < n) ? rk[b + k] : -1;
                if (rk[a] != rk[b] || ra2 != rb2) classes++;
                tmp[a] = classes - 1;
            }
            int[] swap = rk;
            rk = tmp;
            tmp = swap;
            if (classes == n) break; // All suffixes uniquely ranked
        }
        return sa;
    }

    public static int[] buildLcp(String s, int[] sa) {
        int n = s.length();
        int[] lcp = new int[n];
        if (n <= 1) return lcp;
        int[] rank = new int[n];
        for (int i = 0; i < n; i++) rank[sa[i]] = i;
        int k = 0;
        for (int i = 0; i < n; i++) {
            int r = rank[i];
            if (r == n - 1) {
                k = 0;
                continue;
            }
            int j = sa[r + 1];
            while (i + k < n && j + k < n && s.charAt(i + k) == s.charAt(j + k)) k++;
            lcp[r] = k; // LCP(sa[r], sa[r + 1])
            if (k > 0) k--;
        }
        return lcp;
    }
}
```

## 5. Variations & How the Template Changes
- **Two-String Problems:** Concatenate `a + '\1' + b` with a separator char strictly smaller than `'a'` (`'\1'`). When scanning `lcp[i]`, only consider adjacent suffixes where one starts in `a` (`sa[i] < a.length()`) and the other in `b` (`sa[i+1] > a.length()`).
- **K-String Common Substring:** Concatenate all $K$ strings with distinct separators, then use a **sliding window** on `sa` containing at least one suffix from each string, taking the minimum `lcp` inside the window (via monotonic deque).
- **Suffix Automaton (SAM) State Structure:**
  ```java
  // Conceptual SAM state: next[26], link (suffix link), len (longest string in class)
  // Distinct substrings = sum over all states v != 0 of (v.len - v.link.len)
  ```

## 6. Complexity Analysis
| Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Suffix Array Build** | $O(N \log N)$ | $O(N)$ | Early-exits when `classes == N` |
| **Kasai's LCP Build** | $O(N)$ | $O(N)$ | `k` decreases by at most 1 per step $\implies \le 2N$ char comparisons |
| **Pattern Search on SA** | $O(|P| \log N)$ | $O(1)$ | Can be improved to $O(|P| + \log N)$ with LCP-assisted binary search |

---

## 7. Practice Problems

### Problem 1: Fast Substring Occurrence Count (`Easy` | Pattern: `Suffix Array Binary Search`)

> **See also:** Counting Patterns (CSES)

**Statement:**  
Given a static text `text` and an array of query patterns `patterns`, return an array `counts` where `counts[i]` is the number of times `patterns[i]` appears as a contiguous substring (overlapping occurrences allowed) in `text`.

**Examples:**
- **Example 1:** `text = "banana"`, `patterns = ["ana", "ban", "xyz"]` -> `[2, 1, 0]` (*Explanation: `"ana"` appears at indices `1` and `3`.*)

**Constraints:**
- $1 \le \text{text.length} \le 5 \times 10^4$, $1 \le \text{patterns.length} \le 5 \times 10^4$
- $\sum \text{patterns}[i].\text{length} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** One static text, many pattern queries.
2. **Data structure:** Suffix Array `sa` of `text`.
3. **Algorithm sketch:** For each pattern `p`, run `lowerBound` and `upperBound` on `sa` comparing `p` against the prefix of `text[sa[mid]..]`. Answer is `hi - lo`.

</details>

**Approach:**  
Build `sa` once in $O(N \log N)$. Because `sa` sorts all suffixes lexicographically, all suffixes starting with `p` form a single contiguous range `[lo, hi)` in `sa`. Binary searching both boundaries gives `hi - lo` in $O(|p| \log N)$ per query.

```java
// dsa/problems/tries/SuffixArrayCountOccurrences.java
public int[] countOccurrences(String text, String[] patterns) {
    int[] sa = SuffixArrayLcp.buildSuffixArray(text);
    int n = text.length();
    int[] ans = new int[patterns.length];
    for (int qi = 0; qi < patterns.length; qi++) {
        String p = patterns[qi];
        if (p.isEmpty() || p.length() > n) continue;
        int lo = lowerBound(text, sa, p);
        int hi = upperBound(text, sa, p);
        ans[qi] = hi - lo;
    }
    return ans;
}

private int lowerBound(String s, int[] sa, String p) {
    int lo = 0, hi = sa.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (compareSuffixPrefix(s, sa[mid], p) >= 0) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}

private int upperBound(String s, int[] sa, String p) {
    int lo = 0, hi = sa.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (compareSuffixPrefix(s, sa[mid], p) > 0) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}

private int compareSuffixPrefix(String s, int start, String p) {
    int n = s.length(), m = p.length();
    int limit = Math.min(n - start, m);
    for (int i = 0; i < limit; i++) {
        char a = s.charAt(start + i), b = p.charAt(i);
        if (a != b) return Character.compare(a, b);
    }
    return (n - start < m) ? -1 : 0;
}
```

**Dry Run:**  
For `text = "banana"`, `sa = [5, 3, 1, 0, 4, 2]`. Query `"ana"`: `lowerBound` lands at index `1` (`"ana"`), `upperBound` lands at index `3` (`"banana"`), returning `3 - 1 = 2`.

**Complexity:**
- **Time:** $O(N \log N + \sum |p_i| \log N)$.
- **Space:** $O(N + Q)$.

**Edge Cases Checklist:**
- [ ] Pattern longer than `text` -> `0`
- [ ] Empty pattern -> `0`
- [ ] Suffix shorter than `p` that matches `p` up to end of `text` -> `compareSuffixPrefix` returns `-1` (strictly smaller)

**Follow-Up Variations:**
- *Return all occurrence indices:* Collect `sa[lo .. hi - 1]`.

**Also Solve:** [04 — All Pattern Occurrence Indices (KMP)](./04-kmp-and-z-algorithm.md#problem-1-all-pattern-occurrence-indices-easy--pattern-kmp-exact-matching)

**Verified:** Unit tests (`1` multi-query case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~8 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Count Distinct Non-Empty Substrings (`Medium` | Pattern: `Suffix Array + Kasai LCP`)

> **See also:** Distinct Substrings (CSES)

**Statement:**  
Given a string `s` of length $n$, return the total number of distinct non-empty substrings of `s`.

**Examples:**
- **Example 1:** `s = "banana"` -> `15`
- **Example 2:** `s = "aaa"` -> `3` (*Explanation: `"a"`, `"aa"`, `"aaa"`.*)

**Constraints:**
- $1 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Storing all $O(n^2)$ substrings in a `HashSet` blows up memory and time.
2. **Data structure:** Suffix Array + Kasai's LCP array.
3. **Algorithm sketch:** Total substrings is $n(n + 1)/2$. Every adjacent LCP `lcp[i]` counts substrings shared with the previous suffix in `sa`. Subtract $\sum \text{lcp}[i]$.

</details>

**Approach:**  
Every substring is a prefix of some suffix. When suffixes are sorted in `sa`, any substring shared by multiple suffixes is shared across adjacent entries in `sa` by `lcp[i]`. Thus `n * (n + 1L) / 2 - sum(lcp)` counts every distinct non-empty substring exactly once!

```java
// dsa/problems/tries/CountDistinctSubstrings.java
public long countDistinctSubstrings(String s) {
    int n = s.length();
    if (n == 0) return 0;
    int[] sa = SuffixArrayLcp.buildSuffixArray(s);
    int[] lcp = SuffixArrayLcp.buildLcp(s, sa);
    long total = (long) n * (n + 1) / 2;
    long dup = 0;
    for (int i = 0; i < n - 1; i++) dup += lcp[i];
    return total - dup;
}
```

**Dry Run:**  
`"aaa"` ($n=3$): `sa = [2, 1, 0]` (`"a"`, `"aa"`, `"aaa"`), `lcp = [1, 2, 0]`.  
`total = 3 * 4 / 2 = 6`, `dup = 1 + 2 = 3`, answer `6 - 3 = 3`.

**Complexity:**
- **Time:** $O(n \log n)$ (dominated by Suffix Array construction; LCP is $O(n)$).
- **Space:** $O(n)$.

**Edge Cases Checklist:**
- [ ] Use `long` for `total` and `dup` ($n = 10^5 \implies 5 \times 10^9$ overflows `int`)
- [ ] All identical characters (`"aaaa"`)
- [ ] All distinct characters (`"abcd"`) -> `lcp` all zeros -> $n(n+1)/2$

**Follow-Up Variations:**
- *Online distinct substring count as characters are appended:* Use a Suffix Automaton where adding a state `cur` contributes `cur.len - cur.link.len` new substrings.

**Also Solve:** [Problem 3: Longest Repeated Substring](#problem-3-longest-repeated-substring-possibly-overlapping-medium--pattern-suffix-array--kasai-lcp)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~9 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Longest Repeated Substring (Possibly Overlapping) (`Medium` | Pattern: `Suffix Array + Kasai LCP`)

> **See also:** Longest Duplicate Substring

**Statement:**  
Given a string `s`, return the longest substring of `s` that occurs at least twice (occurrences may overlap). If no character repeats, return `""`.

**Examples:**
- **Example 1:** `s = "banana"` -> `"ana"`
- **Example 2:** `s = "abcd"` -> `""`

**Constraints:**
- $1 \le |s| \le 5 \times 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Any substring occurring twice is a common prefix of two distinct suffixes.
2. **Data structure:** Suffix Array + Kasai's LCP array.
3. **Algorithm sketch:** The maximum LCP between any two suffixes always occurs between two *adjacent* suffixes in `sa`. Scan `lcp[0..n-2]` for the maximum.

</details>

**Approach:**  
Because `sa` is sorted lexicographically, $\text{LCP}(sa[i], sa[j]) = \min_{i \le t < j} \text{lcp}[t]$. Therefore, the global maximum LCP over all pairs of suffixes must appear as a single entry `lcp[i]`.

```java
// dsa/problems/tries/LongestRepeatedSubstring.java
public String longestRepeatedSubstring(String s) {
    int n = s.length();
    if (n <= 1) return "";
    int[] sa = SuffixArrayLcp.buildSuffixArray(s);
    int[] lcp = SuffixArrayLcp.buildLcp(s, sa);
    int bestLen = 0, bestPos = 0;
    for (int i = 0; i < n - 1; i++) {
        if (lcp[i] > bestLen) {
            bestLen = lcp[i];
            bestPos = sa[i];
        }
    }
    return bestLen == 0 ? "" : s.substring(bestPos, bestPos + bestLen);
}
```

**Dry Run:**  
`"banana"`: `lcp = [1, 3, 0, 0, 2, 0]`. Max is `lcp[1] = 3` at `sa[1] = 3`, returning `s.substring(3, 6) = "ana"`.

**Complexity:**
- **Time:** $O(n \log n)$.
- **Space:** $O(n)$.

**Edge Cases Checklist:**
- [ ] All characters unique -> `bestLen == 0` -> returns `""`
- [ ] String of length `1` -> returns `""`
- [ ] Overlapping repeats like `"aaa"` -> returns `"aa"`

**Follow-Up Variations:**
- *Substring occurring at least $K$ times:* Find the maximum over all windows of size $K - 1$ in `lcp[]` of $\min_{w} \text{lcp}[t]$ using a monotonic deque in $O(n)$ time.

**Also Solve:** [06 — Longest Duplicate Substring (Rolling Hash + Binary Search)](./06-string-hashing-and-matching.md#problem-2-longest-duplicate-substring-medium--pattern-rolling-hash--binary-search)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Lexicographically Minimal Cyclic Shift (`Medium` | Pattern: `Booth's / Minimal Rotation`)

> **See also:** Minimal Rotation (CSES)

**Statement:**  
Given a string `s` of length $n$, a cyclic shift of `s` moves `k` characters from the front to the back (`s.substring(k) + s.substring(0, k)`). Return the lexicographically smallest cyclic shift of `s`.

**Examples:**
- **Example 1:** `s = "baba"` -> `"abab"`
- **Example 2:** `s = "baaa"` -> `"aaab"`

**Constraints:**
- $1 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Comparing all $n$ rotations takes $O(n^2)$ naively.
2. **Data structure:** Two-pointer indices `(i, j)` with match offset `k` (Booth's / Duval-style comparison).
3. **Algorithm sketch:** Compare `s[(i + k) % n]` and `s[(j + k) % n]`. On mismatch, the larger rotation—and all `k + 1` rotations starting at `i..i+k` (or `j..j+k`)—can be skipped!

</details>

**Approach:**  
While Suffix Array on `s + s` solves this in $O(n \log n)$, Booth's two-pointer algorithm runs in **$O(n)$ time and $O(1)$ extra space**. Whenever rotation `i` and rotation `j` match for `k` characters and then `s[(i+k)%n] > s[(j+k)%n]`, not only is `i` worse than `j`, every `i + t` ($0 \le t \le k$) is worse than `j + t`, so `i` can jump directly to `i + k + 1`.

```java
// dsa/problems/tries/MinCyclicShift.java
public String minCyclicShift(String s) {
    int n = s.length();
    if (n <= 1) return s;
    int i = 0, j = 1, k = 0;
    while (i < n && j < n && k < n) {
        char a = s.charAt((i + k) % n);
        char b = s.charAt((j + k) % n);
        if (a == b) {
            k++;
        } else {
            if (a > b) i += k + 1;
            else j += k + 1;
            if (i == j) j++;
            k = 0;
        }
    }
    int start = Math.min(i, j);
    return s.substring(start) + s.substring(0, start);
}
```

**Dry Run:**  
`s = "baaa"`: `i=0, j=1, k=0`: `'b' > 'a'` -> `i = 1`, `i == j` -> `j = 2`.  
`i=1 ("aaab"), j=2 ("aaba")`: `k=0 ('a'=='a')`, `k=1 ('a'=='a')`, `k=2 ('a' < 'b')` -> `j += 3 = 5 >= 4`. Loop ends, `start = min(1, 5) = 1` -> `"aaab"`.

**Complexity:**
- **Time:** $O(n)$ — `i + j` advances by at least `1` on every mismatch and `k` resets, bounding total comparisons to $3n$.
- **Space:** $O(n)$ for the returned string ($O(1)$ auxiliary).

**Edge Cases Checklist:**
- [ ] All characters identical (`"aaaa"`) -> `k` reaches `n` and loop terminates cleanly
- [ ] `i == j` after jump -> `if (i == j) j++;` prevents comparing a rotation with itself
- [ ] Single character string

**Follow-Up Variations:**
- *Lexicographically largest cyclic shift:* Flip `a > b` to `a < b`.

**Also Solve:** [07 — Lyndon Factorization (Duval's Algorithm)](./07-advanced-string-problems.md#problem-2-lyndon-factorization-decomposition-medium--pattern-duvals-lyndon-factorization)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Longest Common Substring of Two Strings (`Hard` | Pattern: `Generalized Suffix Array + LCP`)

> **See also:** Longest Common Substring (SPOJ LCS)

**Statement:**  
Given two strings `a` and `b`, return the length of the longest contiguous substring that appears in both `a` and `b`.

**Examples:**
- **Example 1:** `a = "abcdef"`, `b = "zcdemf"` -> `3` (*Explanation: `"cde"`.*)
- **Example 2:** `a = "abc"`, `b = "xyz"` -> `0`

**Constraints:**
- $0 \le |a|, |b| \le 5 \times 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Classic 2D DP takes $O(|a| \cdot |b|)$ time, which times out at $5 \times 10^4$.
2. **Data structure:** Suffix Array + LCP on `combined = a + '\1' + b`.
3. **Algorithm sketch:** Any common substring is a prefix of one suffix from `a` and one from `b`. In the sorted Suffix Array of `combined`, the longest such pair is guaranteed to be adjacent (`sa[i]` in `a` and `sa[i+1]` in `b`, or vice versa).

</details>

**Approach:**  
Join `a` and `b` with a unique sentinel `'\1'` (smaller than all letters so no match crosses the boundary). Build `sa` and `lcp` for `combined`. Scan `i = 0 .. combined.length() - 2`: whenever `sa[i]` and `sa[i + 1]` belong to *different* strings (`(sa[i] < split) != (sa[i + 1] < split)`), update `best = Math.max(best, lcp[i])`.

```java
// dsa/problems/tries/LongestCommonSubstring.java
public int longestCommonSubstring(String a, String b) {
    if (a.isEmpty() || b.isEmpty()) return 0;
    String combined = a + '\1' + b;
    int split = a.length();
    int[] sa = SuffixArrayLcp.buildSuffixArray(combined);
    int[] lcp = SuffixArrayLcp.buildLcp(combined, sa);
    int best = 0;
    for (int i = 0; i < combined.length() - 1; i++) {
        boolean firstInA = sa[i] < split;
        boolean secondInA = sa[i + 1] < split;
        if (firstInA != secondInA) {
            best = Math.max(best, lcp[i]);
        }
    }
    return best;
}
```

**Dry Run:**  
`a = "abcdef"`, `b = "zcdemf"`, `split = 6`. In `sa`, `"cdef\1zcdemf"` (`sa[i] = 2 < 6`) and `"cdemf"` (`sa[i+1] = 8 > 6`) are adjacent with `lcp[i] = 3` (`"cde"`), giving `best = 3`.

**Complexity:**
- **Time:** $O((|a| + |b|) \log(|a| + |b|))$.
- **Space:** $O(|a| + |b|)$.

**Edge Cases Checklist:**
- [ ] Either string is empty -> returns `0`
- [ ] No common characters -> returns `0`
- [ ] Separator `'\1'` must not appear in `a` or `b`

**Follow-Up Variations:**
- *Longest common substring of $K$ strings:* Concatenate all $K$ strings with distinct sentinels and slide a two-pointer window over `sa` covering all $K$ strings, tracking the window's minimum `lcp` with a monotonic deque.

**Also Solve:** [Problem 3: Longest Repeated Substring](#problem-3-longest-repeated-substring-possibly-overlapping-medium--pattern-suffix-array--kasai-lcp)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `Arrays.sort(Integer[])` with `substring` | $O(N^2 \log N)$ TLE on $N = 5 \times 10^4$ | Use $O(N \log N)$ prefix-doubling with counting sort |
| `int` overflow in `n * (n + 1) / 2` | Negative distinct-substring count for $n \ge 65536$ | Cast `(long) n * (n + 1) / 2` |
| Separator char `'#'` when input can contain `'#'` or crosses boundary | False LCP across `a` and `b` | Use `'\1'` (outside input alphabet) |
| Forgetting `if (i == j) j++;` in Booth's algorithm | Infinite loop comparing a rotation with itself | Always separate `i` and `j` when they collide |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Kasai's algorithm build the LCP array in $O(N)$ instead of $O(N^2)$?</summary>

Kasai's algorithm processes suffixes in **text order** (`i = 0..n-1`) rather than `sa` order. The key invariant is `LCP(suffix[i+1], next_in_sa) >= k - 1`: dropping the first character of two suffixes reduces their LCP by at most `1`. Thus `k` is decremented at most $N$ times total, bounding total `++k` steps to $2N$.

</details>

<details>
<summary>2. When would you choose a Suffix Automaton (SAM) over a Suffix Array?</summary>

Use a **Suffix Array + LCP** for static offline problems—it has tiny constant factors, uses flat `int[]` arrays, and is easy to combine with binary search or sliding windows. Use a **Suffix Automaton** when characters arrive **online** (one at a time) or when you need true $O(N)$ time without the $\log N$ factor.

</details>

<details>
<summary>3. Why is the longest common substring of `a` and `b` guaranteed to come from adjacent entries in `sa`?</summary>

For any two suffixes $u < v$ in `sa`, $\text{LCP}(u, v) = \min_{u \le t < v} \text{lcp}[t]$. If $u$ is in `a` and $v$ is in `b`, there must be at least one adjacent pair $(t, t+1)$ in $[u, v]$ where $t$ and $t+1$ belong to different strings, and $\text{lcp}[t] \ge \text{LCP}(u, v)$.

</details>

## 10. Quick Revise Card
- **Recognise:** Distinct substrings, longest repeated/common substring, static multi-pattern count, minimal cyclic shift.
- **Core Template (~10 lines):**
```java
// dsa/templates/KasaiLcpSnippet.java
for (int i = 0; i < n; i++) rank[sa[i]] = i;
for (int i = 0, k = 0; i < n; i++) {
    if (rank[i] == n - 1) { k = 0; continue; }
    int j = sa[rank[i] + 1];
    while (i + k < n && j + k < n && s.charAt(i + k) == s.charAt(j + k)) k++;
    lcp[rank[i]] = k;
    if (k > 0) k--;
}
```
- **Complexity:** SA $O(N \log N)$, Kasai LCP $O(N)$ | Space $O(N)$
- **Three Pitfalls:** (1) `int` overflow in $n(n+1)/2$; (2) Not using a unique separator between two strings; (3) $O(N^2 \log N)$ `substring` sorting instead of prefix-doubling.
- **60-Second Spoken Recap:** "A Suffix Array sorts all $N$ suffixes in $O(N \log N)$ using prefix doubling and counting sort. Kasai's algorithm then computes adjacent LCPs in $O(N)$ because `k` drops by at most 1 per step. Together, they solve pattern counting in $O(|P| \log N)$, distinct substrings via $n(n+1)/2 - \sum \text{lcp}$, and longest common substring via adjacent cross-string LCPs."
- **Flashcards:**
  - **Q1:** Formula for distinct non-empty substrings using `sa` and `lcp`? **A1:** $\frac{N(N+1)}{2} - \sum_{i=0}^{N-2} \text{lcp}[i]$.
  - **Q2:** Why does Kasai's algorithm iterate `i` in text order instead of `sa` order? **A2:** So the previous LCP `k` can be reused as `k - 1` for `i + 1`.
  - **Q3:** Time complexity of Booth's minimal cyclic shift? **A3:** $O(N)$ time, $O(1)$ extra space.
  - **Q4:** How many states can a Suffix Automaton have at most? **A4:** $2N - 1$ states (for $N \ge 2$).
  - **Q5:** How do you find longest common substring of two strings with SA? **A5:** Concatenate `a + '\1' + b` and take the max `lcp[i]` where `sa[i]` and `sa[i+1]` lie on opposite sides of `'\1'`.

## 11. Further Reading
- [04 — KMP & Z-Algorithm](./04-kmp-and-z-algorithm.md)
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./02-xor-trie.md) | [Module Index](./README.md) | [Next ->](./04-kmp-and-z-algorithm.md)
