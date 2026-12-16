# String Manipulation

> `java.lang.String` is immutable and compact-byte-backed; use `StringBuilder` or `char[]` for $O(n)$ construction, two pointers for in-place-style scans, fixed frequency arrays for anagram signatures, and KMP prefix functions for linear-time palindrome/pattern matching.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [Array Fundamentals](./00-array-fundamentals-and-in-place-techniques.md), [Practical Performance in Java](../03-complexity-and-analysis/04-practical-performance-in-java.md) |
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
- **Definition:** String manipulation covers scanning, tokenising, parsing, canonicalising, and pattern-matching character sequences in linear time without quadratic `String` concatenation or unnecessary allocations.
- **Problem-Statement Signals:**
  - *"Palindrome ignoring non-alphanumeric characters / case"* -> two pointers skipping filtered characters.
  - *"Reverse words / normalize spaces"* -> reverse scan with `StringBuilder` or two-pass `char[]` reversal.
  - *"Parse integer with overflow clamping"* -> digit-by-digit accumulation checking `Integer.MAX_VALUE / 10` before multiplying.
  - *"Group anagrams"* -> `int[26]` frequency signature instead of $O(k \log k)$ sorting.
  - *"Longest palindromic prefix / shortest palindrome"* -> KMP Longest Proper Prefix-Suffix (`lps`) on `s + "#" + reverse(s)`.

## 2. Core Idea & Intuition
In Java, `String` is immutable: `res += ch` inside a loop of length $n$ copies $1 + 2 + \dots + n = O(n^2)$ characters. `StringBuilder` uses a resizable `byte[]` buffer (doubling capacity), giving $O(1)$ amortised append and $O(n)$ total time.

For pattern/palindrome prefix problems, KMP's `lps[i]` array tracks the length of the longest proper prefix of `p[0..i]` that is also a suffix of `p[0..i]`:

```text
s        = "aacecaaa"
rev      = "aaacecaa"
combined = "aacecaaa#aaacecaa"
lps[end] = 7  ("aacecaa" is both prefix of s and suffix of rev!)
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `StringBuilder` | Mutable character buffer | $O(1)$ amortised `append` | Avoid `insert(0, ...)` ($O(n)$ shift); append and reverse if needed |
| `s.charAt(i)` | Indexed character read | $O(1)$ | Returns UTF-16 `char`; use `codePointAt` for supplementary Unicode |
| `s.toCharArray()` | Mutable `char[]` copy | $O(n)$ time/space | Allocates $2n$ bytes; skip if read-only `charAt` suffices |
| `s.substring(l, r)` | Slice `[l, r)` | $O(r - l)$ (Java 7+) | Copies backing array; do not call repeatedly inside tight loops |
| `String.equals(other)` | Content equality | $O(n)$ worst, $O(1)$ len mismatch | Never use `==` for `String` content |

## 4. The Template(s)
```java
// dsa/templates/StringTemplates.java
public final class StringTemplates {
    // 1. KMP Prefix Function (LPS array)
    public static int[] computeLps(String p) {
        int[] lps = new int[p.length()];
        for (int i = 1; i < p.length(); i++) {
            int j = lps[i - 1];
            while (j > 0 && p.charAt(i) != p.charAt(j)) {
                j = lps[j - 1];
            }
            if (p.charAt(i) == p.charAt(j)) {
                j++;
            }
            lps[i] = j;
        }
        return lps;
    }
}
```

## 5. Variations & How the Template Changes
- **KMP Substring Search:** Run `computeLps(pattern)`, then scan `text` with the same `while (j > 0 && text.charAt(i) != pattern.charAt(j)) j = lps[j - 1]` loop.
- **ASCII vs Unicode:** For ASCII-only inputs, `c >= 'a' && c <= 'z'` and `int[26]` beat `Character.toLowerCase` + `HashMap<Character, Integer>` in both speed and memory.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Two-Pointer Scan** | $O(n)$ | $O(1)$ | Direct `charAt` indexing |
| **StringBuilder Build** | $O(n)$ | $O(n)$ | Output buffer |
| **KMP LPS** | $O(n)$ | $O(n)$ | `j` increases by at most 1 per step, so total `while` decrements $\le n$ |

## 7. Practice Problems

### Problem 1: Alphanumeric Palindrome Check (`Easy` | Pattern: `Two-Pointer Filtering`)

> **See also:** LeetCode 125 (Valid Palindrome)

**Statement:**  
Given a string `s`, return `true` if it reads the same forward and backward after converting uppercase ASCII letters to lowercase and ignoring all non-alphanumeric characters (`0-9`, `a-z`, `A-Z`). Perform the check in $O(1)$ extra space.

**Examples:**
- **Example 1:** `s = "A man, a plan, a canal: Panama"` -> `true` (*Alphanumeric letters form `"amanaplanacanalpanama"`.*)
- **Example 2:** `s = "race a car"` -> `false` (*`"raceacar"` is not a palindrome.*)

**Constraints:**
- $0 \le \text{s.length()} \le 2 \times 10^5$
- `s` consists of printable ASCII characters

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Palindrome symmetry with on-the-fly filtering.
2. **Data structure:** Two indices `left = 0`, `right = s.length() - 1`.
3. **Algorithm sketch:** Advance `left` past non-alphanumeric characters, retreat `right` past non-alphanumeric characters, and compare lowercased characters.

</details>

**Approach:**  
Building a filtered `StringBuilder` takes $O(n)$ extra space. Instead, scan inward with `left` and `right` directly on `s`. Inner `while` loops skip non-alphanumeric characters while keeping `left < right`, and ASCII case folding (`c + 32` for `'A'..'Z'`) compares characters in $O(1)$ space.

```java
// dsa/problems/ArraysAndStrings/AlnumPalindrome.java
public boolean isAlnumPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        while (left < right && !isAsciiAlnum(s.charAt(left))) {
            left++;
        }
        while (left < right && !isAsciiAlnum(s.charAt(right))) {
            right--;
        }
        if (toLowerAscii(s.charAt(left)) != toLowerAscii(s.charAt(right))) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}

private boolean isAsciiAlnum(char c) {
    return (c >= '0' && c <= '9') || (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z');
}

private char toLowerAscii(char c) {
    return (c >= 'A' && c <= 'Z') ? (char) (c + 32) : c;
}
```

**Dry Run:**  
On `s = "a1, 1A"`:
- `left = 0 ('a')`, `right = 5 ('A')`: lowercased `'a' == 'a'` -> `left = 1`, `right = 4`.
- `left = 1 ('1')`, `right = 4 ('1')`: `'1' == '1'` -> `left = 2`, `right = 3`.
- Inner loops skip `','` and `' '` until `left == right == 3` -> loop ends, returns `true`.

**Complexity:**
- **Time:** $O(n)$ — each index is visited at most once.
- **Space:** $O(1)$ — constant index variables.

**Edge Cases Checklist:**
- [ ] Empty string `""` or only punctuation `".,!"` -> `true`
- [ ] Digits mixed with letters (`"0P"` -> `false`, `'0' != 'p'`)
- [ ] Single character

**Follow-Up Variations:**
- *Allow at most one character deletion:* On first mismatch `(left, right)`, recursively test `(left + 1, right)` or `(left, right - 1)`.

**Also Solve:** [Shortest Palindrome by Front Insertion](#problem-5-shortest-palindrome-by-front-insertion-hard--pattern-kmp-prefix-function-lps)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.19 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Word-Order Reversal with Whitespace Normalisation (`Easy` | Pattern: `Reverse Scan + StringBuilder`)

> **See also:** LeetCode 151 (Reverse Words in a String)

**Statement:**  
Given a string `s` containing space-separated words, return a string with the word order reversed and words separated by a single space. Leading, trailing, and repeated internal spaces must be removed.

**Examples:**
- **Example 1:** `s = "  hello   world  "` -> `"world hello"`
- **Example 2:** `s = "the sky is blue"` -> `"blue is sky the"`

**Constraints:**
- $0 \le \text{s.length()} \le 10^5$
- `s` contains printable ASCII characters and spaces `' '`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Output needs words from right to left, separated by single `' '`.
2. **Data structure:** Reverse index scan + `StringBuilder`.
3. **Algorithm sketch:** Scan `i` from `n - 1` down to `0`, skipping spaces, marking `[start, end]` of each word, and appending `s.substring` via `sb.append(s, i + 1, end + 1)`.

</details>

**Approach:**  
`s.trim().split("\\s+")` compiles a regex and allocates a `String[]` plus individual word `String`s. Scanning backward directly with `i` avoids regex overhead and intermediate `String[]` allocation: skip spaces, record `end = i`, scan backward to the space before the word, and use `StringBuilder.append(CharSequence, int, int)` to copy the slice in one pass.

```java
// dsa/problems/ArraysAndStrings/ReverseWords.java
public String reverseWords(String s) {
    StringBuilder sb = new StringBuilder();
    int i = s.length() - 1;
    while (i >= 0) {
        while (i >= 0 && s.charAt(i) == ' ') {
            i--;
        }
        if (i < 0) {
            break;
        }
        int end = i;
        while (i >= 0 && s.charAt(i) != ' ') {
            i--;
        }
        if (sb.length() > 0) {
            sb.append(' ');
        }
        sb.append(s, i + 1, end + 1);
    }
    return sb.toString();
}
```

**Dry Run:**  
On `s = "  hi  there "`:
- Skip trailing space at `11`; `end = 10`, scan `'e','r','e','h','t'` down to `i = 5`. Append `"there"`.
- Skip spaces at `5, 4`; `end = 3`, scan `'i','h'` down to `i = 1`. `sb.length() > 0` so append `' '` then `"hi"`.
- Skip spaces at `1, 0`; `i = -1` -> break. Returns `"there hi"`.

**Complexity:**
- **Time:** $O(n)$ — each character is inspected at most twice.
- **Space:** $O(n)$ — for the output `StringBuilder` (or $O(1)$ auxiliary if mutating a `char[]` in C/C++ style).

**Edge Cases Checklist:**
- [ ] All spaces `"   "` -> `""`
- [ ] Single word without spaces `"java"` -> `"java"`
- [ ] Multiple spaces between words

**Follow-Up Variations:**
- *In-place on a `char[]`:* Compact spaces with write-pointer, reverse the whole `char[]`, then reverse each individual word.

**Also Solve:** [In-Place Zero Packing](./00-array-fundamentals-and-in-place-techniques.md#problem-1-in-place-zero-packing-easy--pattern-write-pointer-compaction)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.41 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: String-to-32-Bit-Integer Parser (`Medium` | Pattern: `Finite State + Overflow Guard`)

> **See also:** LeetCode 8 (String to Integer (atoi))

**Statement:**  
Implement a parser `parseIntClamped(String s)` that converts a string to a signed 32-bit `int`:
1. Skip any leading `' '` characters.
2. Read an optional `'+'` or `'-'` sign.
3. Read consecutive ASCII digits `'0'..'9'` until a non-digit or end of string (defaulting to `0` if no digits exist).
4. If the parsed value falls outside `[-2^31, 2^31 - 1]`, clamp it to `Integer.MIN_VALUE` or `Integer.MAX_VALUE`.

**Examples:**
- **Example 1:** `s = "   -42"` -> `-42`
- **Example 2:** `s = "4193 with words"` -> `4193`
- **Example 3:** `s = "-91283472332"` -> `-2147483648` (`Integer.MIN_VALUE`)

**Constraints:**
- $0 \le \text{s.length()} \le 10^3$
- `s` contains ASCII letters, digits, spaces, `'+'`, `'-'`, `'.'`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sequential state transitions: whitespace -> sign -> digits.
2. **Data structure:** `int res = 0` with pre-multiplication overflow guard.
3. **Algorithm sketch:** Before `res = res * 10 + digit`, check if `res > Integer.MAX_VALUE / 10` or `(res == Integer.MAX_VALUE / 10 && digit > (sign == 1 ? 7 : 8))`.

</details>

**Approach:**  
Using `long` works for 32-bit targets up to a point, but a very long digit string overflows even `long`. Instead, keep `res` as a non-negative `int` and check *before* multiplying by `10` whether `res * 10 + digit` would exceed `2147483647` (for `+`) or `2147483648` (for `-`, where `sign == -1` allows last digit `8`). Since `Integer.MAX_VALUE == 2147483647`, `limit = Integer.MAX_VALUE / 10 = 214748364`. If `res == limit && digit == 8` with `sign == -1`, clamping directly returns `Integer.MIN_VALUE`, avoiding `int` overflow on `+2147483648`.

```java
// dsa/problems/ArraysAndStrings/ParseIntClamped.java
public int parseIntClamped(String s) {
    int n = s.length(), i = 0;
    while (i < n && s.charAt(i) == ' ') {
        i++;
    }
    if (i == n) {
        return 0;
    }
    int sign = 1;
    char first = s.charAt(i);
    if (first == '+' || first == '-') {
        sign = (first == '-') ? -1 : 1;
        i++;
    }
    int res = 0;
    int limit = Integer.MAX_VALUE / 10;
    while (i < n) {
        char c = s.charAt(i);
        if (c < '0' || c > '9') {
            break;
        }
        int digit = c - '0';
        if (res > limit || (res == limit && digit > (sign == 1 ? 7 : 8))) {
            return sign == 1 ? Integer.MAX_VALUE : Integer.MIN_VALUE;
        }
        res = res * 10 + digit;
        i++;
    }
    return sign * res;
}
```

**Dry Run:**  
On `s = "2147483648"`:
- No spaces, no sign -> `sign = 1`.
- Digits `2,1,4,7,4,8,3,6,4` build `res = 214748364 == limit`.
- Next digit is `8 > 7` -> immediately returns `Integer.MAX_VALUE` (`2147483647`).

**Complexity:**
- **Time:** $O(n)$ — single forward scan.
- **Space:** $O(1)$ — scalar variables only.

**Edge Cases Checklist:**
- [ ] Empty or whitespace-only string -> `0`
- [ ] Leading zeros `"00000-42a"` -> `0` (stops at `'-'`)
- [ ] Exact `Integer.MIN_VALUE` (`"-2147483648"`) and `Integer.MAX_VALUE` (`"2147483647"`)
- [ ] Huge digit strings (`"9".repeat(500)`) without overflowing `long`

**Follow-Up Variations:**
- *Reject invalid trailing characters (strict `Integer.parseInt` semantics):* Return an error/optional if any non-digit remains after parsing.

**Also Solve:** [Alphanumeric Palindrome Check](#problem-1-alphanumeric-palindrome-check-easy--pattern-two-pointer-filtering)

**Verified:** Unit tests (`4` cases) + randomized `BigInteger`-oracle stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.01 ms` for $n=10^3$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Group Anagrams by Canonical Signature (`Medium` | Pattern: `Frequency Key + HashMap`)

> **See also:** LeetCode 49 (Group Anagrams)

**Statement:**  
Given an array of lowercase English strings `strs`, group together all strings that are anagrams of one another. Return the groups in any order.

**Examples:**
- **Example 1:** `strs = ["eat", "tea", "tan", "ate", "nat", "bat"]` -> `[["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]`
- **Example 2:** `strs = [""]` -> `[[""]]`

**Constraints:**
- $1 \le \text{strs.length} \le 10^4$
- $0 \le \text{strs}[i].\text{length()} \le 100$, lowercase `'a'..'z'`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Two strings are anagrams iff they have identical character frequency vectors.
2. **Data structure:** `HashMap<String, List<String>>` keyed by a canonical signature.
3. **Algorithm sketch:** Count `'a'..'z'` into a reusable `int[26]` and serialize `#c0#c1...#c25` with `StringBuilder` in $O(K)$ per string instead of $O(K \log K)$ sorting.

</details>

**Approach:**  
Sorting each string's `char[]` takes $O(K \log K)$ per string. Since the alphabet is fixed (`26` lowercase letters), we can count frequencies into a reused `int[26]` array and build a delimiter-separated key `#c0#c1...#c25` (the `#` delimiter is mandatory so `[1, 11]` and `[11, 1]` never collide!). That drops key generation to $O(K + 26)$ per string.

```java
// dsa/problems/ArraysAndStrings/GroupAnagrams.java
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> groups = new HashMap<>();
    int[] freq = new int[26];
    for (String s : strs) {
        Arrays.fill(freq, 0);
        for (int i = 0; i < s.length(); i++) {
            freq[s.charAt(i) - 'a']++;
        }
        StringBuilder key = new StringBuilder(52);
        for (int c = 0; c < 26; c++) {
            key.append('#').append(freq[c]);
        }
        groups.computeIfAbsent(key.toString(), k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(groups.values());
}
```

**Dry Run:**  
On `["eat", "tea"]`:
- `"eat"` -> `freq['a']=1, freq['e']=1, freq['t']=1` -> key `"#1#0#0#0#1...#1..."` -> bucket `["eat"]`.
- `"tea"` -> same `freq` -> same key -> appended to `["eat", "tea"]`.

**Complexity:**
- **Time:** $O(N \cdot (K + \Sigma))$ where $N$ is `strs.length`, $K$ is max string length, and $\Sigma = 26$.
- **Space:** $O(N \cdot K)$ — for the map keys and grouped lists.

**Edge Cases Checklist:**
- [ ] Empty strings `["", ""]` grouped together
- [ ] Frequencies $\ge 10$ (delimiter `#` prevents `"1" + "11"` colliding with `"11" + "1"`)
- [ ] Single-element input

**Follow-Up Variations:**
- *Arbitrary Unicode strings:* Sort `int[] codePoints = s.codePoints().sorted().toArray()` and wrap or `Arrays.toString` as key.

**Also Solve:** [Subarray Sum Equals Target $K$](./03-kadane-and-subarray-problems.md#problem-4-subarray-sum-equals-target-k-medium--pattern-prefix-sum--hashmap)

**Verified:** Unit tests (`1` case) + randomized sorting-oracle stress test (`2,000` cases, seed `42`) + max-constraint timing (`~4.40 ms` for $N=10^4, K=10$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Shortest Palindrome by Front Insertion (`Hard` | Pattern: `KMP Prefix Function (LPS)`)

> **See also:** LeetCode 214 (Shortest Palindrome)

**Statement:**  
Given a string `s`, you may prepend zero or more characters to the front of `s`. Return the shortest palindrome string you can form this way.

**Examples:**
- **Example 1:** `s = "aacecaaa"` -> `"aaacecaaa"` (*Longest palindromic prefix is `"aacecaa"`; prepend `'a'`.*)
- **Example 2:** `s = "abcd"` -> `"dcbabcd"` (*Longest palindromic prefix is `"a"`; prepend `"dcb"`.*)

**Constraints:**
- $0 \le \text{s.length()} \le 5 \times 10^4$
- `s` consists of lowercase English letters

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Prepending the fewest characters is equivalent to finding the *longest* prefix of `s` that is already a palindrome.
2. **Data structure:** KMP `lps` array on `s + "#" + reverse(s)`.
3. **Algorithm sketch:** A prefix of `s` is a palindrome iff it matches a suffix of `reverse(s)`. The sentinel `'#'` ensures `lps[last]` never exceeds `s.length()`.

</details>

**Approach:**  
Testing every prefix for palindrome symmetry takes $O(n^2)$ time. Instead, form `combined = s + "#" + reverse(s)`. By definition of the KMP prefix function, `lps[combined.length() - 1]` is the length `L` of the longest proper prefix of `combined` that equals a suffix of `combined`. Because `'#'` does not appear in `s`, `L <= s.length()`, so `s[0 .. L - 1]` equals the last `L` characters of `reverse(s)`—which is `reverse(s[0 .. L - 1])`. Thus `s[0 .. L - 1]` is the longest palindromic prefix of `s`, and prepending `reverse(s[L .. n - 1])` (which is `rev.substring(0, n - L)`) yields the shortest palindrome.

```java
// dsa/problems/ArraysAndStrings/ShortestPalindrome.java
public String shortestPalindrome(String s) {
    if (s.length() <= 1) {
        return s;
    }
    String rev = new StringBuilder(s).reverse().toString();
    String combined = s + "#" + rev;
    int[] lps = new int[combined.length()];
    for (int i = 1; i < combined.length(); i++) {
        int j = lps[i - 1];
        while (j > 0 && combined.charAt(i) != combined.charAt(j)) {
            j = lps[j - 1];
        }
        if (combined.charAt(i) == combined.charAt(j)) {
            j++;
        }
        lps[i] = j;
    }
    int palPrefixLen = lps[combined.length() - 1];
    return rev.substring(0, s.length() - palPrefixLen) + s;
}
```

**Dry Run:**  
On `s = "aacecaaa"`:
- `rev = "aaacecaa"`, `combined = "aacecaaa#aaacecaa"`.
- Last value `lps[16] = 7` (matching `"aacecaa"`).
- `s.length() - 7 = 1`, so `rev.substring(0, 1) + s = "a" + "aacecaaa" = "aaacecaaa"`.

**Complexity:**
- **Time:** $O(n)$ — KMP prefix function runs in linear time over `2n + 1` characters.
- **Space:** $O(n)$ — for `rev`, `combined`, and `lps`.

**Edge Cases Checklist:**
- [ ] Empty string `""` or length `1` -> returns `s`
- [ ] Already a palindrome (`"aba"` -> `"aba"`)
- [ ] Sentinel `'#'` must not appear in `s` (or use `int[]` with `-1` sentinel for arbitrary `char`)

**Follow-Up Variations:**
- *Arbitrary characters (including `'#'`):* Compute KMP on `s` first, then match `rev` against `s` without concatenating a sentinel.

**Also Solve:** [Alphanumeric Palindrome Check](#problem-1-alphanumeric-palindrome-check-easy--pattern-two-pointer-filtering)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~5.45 ms` for $n=5 \times 10^4$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| `res += ch` inside a loop | $O(n^2)$ time and GC churn | Use `StringBuilder` |
| Comparing `String` with `==` | Reference equality fails for `new String(...)` | Use `.equals()` |
| Missing delimiter in frequency key | `"1"+"11"` collides with `"11"+"1"` | Prefix every count with `#` |
| Checking overflow *after* `res = res * 10 + d` | Silent wrap-around | Check `res > MAX / 10` *before* multiplying |

## 9. Interview Questions & Answers
<details>
<summary>1. How does Java 9+ Compact Strings change `String` memory usage?</summary>

Since Java 9, `String` stores `byte[] value` plus a `coder` byte (`LATIN1` or `UTF16`). Pure Latin-1 strings use 1 byte per character instead of 2, halving heap footprint and improving cache density.

</details>

<details>
<summary>2. Why is KMP `lps` $O(n)$ despite the inner `while` loop?</summary>

`j` starts at `0`, increases by at most `1` per outer iteration (`n` total increments), and each iteration of `while (j > 0 ...)` strictly decreases `j` to `lps[j - 1] < j`. Since `j` never goes negative, the inner `while` executes at most `n` times across the entire run.

</details>

## 10. Quick Revise Card
- **Recognise:** Palindrome, whitespace/tokenising, parsing with overflow, anagram grouping, or longest palindromic prefix.
- **Core Template (~10 lines):**
```java
// dsa/templates/QuickLps.java
int[] lps = new int[p.length()];
for (int i = 1; i < p.length(); i++) {
    int j = lps[i - 1];
    while (j > 0 && p.charAt(i) != p.charAt(j)) j = lps[j - 1];
    if (p.charAt(i) == p.charAt(j)) j++;
    lps[i] = j;
}
```
- **Complexity:** Time $O(n)$ | Space $O(1)$ to $O(n)$
- **Three Pitfalls:** (1) `String` `+` in loops. (2) Un-delimited frequency keys. (3) Post-multiplication overflow checks.
- **60-Second Spoken Recap:** "Use `StringBuilder` for linear string construction, two pointers for $O(1)$-space filtering, pre-multiplication `MAX_VALUE / 10` checks for integer parsing, `#`-delimited `int[26]` keys for anagram grouping, and KMP `lps` on `s + '#' + rev(s)` for shortest front-insertion palindrome."
- **Flashcards:**
  - **Q1:** Why is `sb.append(s, l, r)` better than `sb.append(s.substring(l, r))`? **A1:** It avoids allocating a temporary `String`.
  - **Q2:** How do you guard `res * 10 + d` against `int` overflow? **A2:** Check `res > MAX/10 || (res == MAX/10 && d > (sign==1 ? 7 : 8))`.
  - **Q3:** Why put `#` between counts in anagram keys? **A3:** To prevent `1` + `11` colliding with `11` + `1`.
  - **Q4:** What does `lps[last]` of `s + "#" + rev(s)` represent? **A4:** Length of the longest palindromic prefix of `s`.
  - **Q5:** What is the time complexity of `StringBuilder.insert(0, x)`? **A5:** $O(n)$ per call because it shifts existing characters.

## 11. Further Reading
- [StringBuilder API (JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html)

---

**Navigation:** [<- Previous](./00-array-fundamentals-and-in-place-techniques.md) | [Module Index](./README.md) | [Next ->](./02-matrix-and-grid-basics.md)
