# 02 — Strings, Chars & `StringBuilder`

> Understand Java 9+ Compact Strings (JEP 254), why `+` in a loop is $O(n^2)$, and how `StringBuilder` + `char[]` keep string algorithms $O(n)$.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [01 — Numbers, Overflow & Math Utilities](./01-numbers-overflow-and-math-utilities.md) |
| **Estimated Time** | 30–40 min |
| **Java Version** | Java 17+ (Compact Strings since Java 9) — verified on JDK 25.0.1 LTS |
| **Status** | Complete |

## Table of Contents
1. [JEP 254 Compact Strings & Immutability](#1-jep-254-compact-strings--immutability)
2. [Why `+` in a Loop Is $O(n^2)$](#2-why--in-a-loop-is-on2)
3. [`StringBuilder` Essential API](#3-stringbuilder-essential-api)
4. [`char[]`, ASCII Indexing (`c - 'a'`), & `Character` Helpers](#4-char-ascii-indexing-c---a--character-helpers)
5. [Common Mistakes](#5-common-mistakes)
6. [Quick Revise Card](#6-quick-revise-card)

---

## 1. JEP 254 Compact Strings & Immutability

`String` in Java is **immutable**. Since Java 9 (JEP 254, enabled by default), `String` stores a `byte[]` plus a 1-byte `coder` flag (`LATIN1` = 1 byte/char when all characters fit in ISO-8859-1, or `UTF16` = 2 bytes/char otherwise) instead of always allocating 2 bytes per `char`.

Key consequences for DSA:
- `s.length()` and `s.charAt(i)` are **$O(1)$**.
- `s.substring(l, r)` in Java 7+ **copies** the underlying slice in $O(r - l)$ time and space (it no longer shares the backing array).
- Comparing strings by content requires `s1.equals(s2)`, never `==`.

---

## 2. Why `+` in a Loop Is $O(n^2)$

Because `String` is immutable, `ans = ans + ch` inside a loop allocates a brand-new `String` and copies all previous characters on **every** iteration:

$$\sum_{k=1}^{n} k = \frac{n(n+1)}{2} = O(n^2)$$

For $n = 50{,}000$, appending `'a'` 50,000 times in a loop measured **~150 ms** with `+` vs **~2 ms** with `StringBuilder(n)` on JDK 25.0.1 (indicative). At $n = 2 \times 10^5$, `+` easily times out (TLE).

```java
// dsa/toolbox/StringBuilding.java — O(n) StringBuilder vs O(n^2) concatenation
// BAD: O(n^2) time and allocations
// String bad = "";
// for (int i = 0; i < n; i++) bad = bad + 'a';

// GOOD: O(n) amortized time; pre-sizing avoids internal array resizes
StringBuilder sb = new StringBuilder(n);
for (int i = 0; i < n; i++) {
    sb.append('a');
}
String good = sb.toString();
```

---

## 3. `StringBuilder` Essential API

| Method | Time | Notes |
| :--- | :---: | :--- |
| `new StringBuilder(capacity)` | $O(\text{capacity})$ | Pre-size when final length is known |
| `append(char / String / int)` | $O(1)$ amortized | Resizes backing array when full |
| `charAt(i)` / `setCharAt(i, c)` | $O(1)$ | Direct index access & mutation |
| `deleteCharAt(sb.length() - 1)` | $O(1)$ | Standard backtracking pop! |
| `deleteCharAt(0)` | $O(n)$ | Shifts all remaining characters |
| `reverse()` | $O(n)$ | Reverses in-place |
| `toString()` | $O(n)$ | Copies into a new `String` |

---

## 4. `char[]`, ASCII Indexing (`c - 'a'`), & `Character` Helpers

When mutating characters in-place (two pointers, sliding window, sorting characters), `char[]` is faster and cleaner than `StringBuilder`:

```java
// dsa/toolbox/CharArrayAndFreq.java — O(n) anagram check with int[26]
public static boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    int[] freq = new int[26];
    for (int i = 0; i < s.length(); i++) {
        freq[s.charAt(i) - 'a']++;
        freq[t.charAt(i) - 'a']--;
    }
    for (int f : freq) {
        if (f != 0) return false;
    }
    return true;
}
```

Useful `Character` methods for mixed-alphanumeric problems:
- `Character.isLetterOrDigit(c)`
- `Character.isDigit(c)` and `c - '0'` (convert `'7'` $\to$ `7`)
- `Character.toLowerCase(c)`

**Verified:** `N = 50,000` loop benchmark (`+` ~150 ms vs `StringBuilder` ~2 ms, indicative) + `2,000`-case randomized `isAnagram` stress test against `Arrays.sort(char[])` (seed `42`) passed on JDK `25.0.1` (`-Xlint:all`).

---

## 5. Common Mistakes

| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| `s += c` in a loop | $O(n^2)$ TLE on $n \ge 5 \times 10^4$ | `StringBuilder` |
| `s1 == s2` | `false` on dynamically built strings | `s1.equals(s2)` |
| `sb.deleteCharAt(0)` in loop | $O(n^2)$ shifting | Use `ArrayDeque<Character>` or index pointer |
| `freq[c - 'a']` on uppercase/symbols | `ArrayIndexOutOfBoundsException` | Check input alphabet or use `int[128]` for ASCII |

---

## 6. Quick Revise Card

- **Compact Strings (Java 9+):** `byte[]` + `coder` (`LATIN1` 1B or `UTF16` 2B); `charAt` is $O(1)$, `substring` is $O(\text{len})$.
- **Loop Building:** Always `StringBuilder` (pre-size if known), never `+` in a loop.
- **Backtracking:** `sb.append(c)` + `sb.deleteCharAt(sb.length() - 1)` is $O(1)$.
- **Frequency:** `int[26]` with `c - 'a'` for lowercase English; `int[128]` for general ASCII.

---

**Navigation:** [<- Previous](./01-numbers-overflow-and-math-utilities.md) | [Module Index](./README.md) | [Next ->](./03-arrays-and-the-Arrays-class.md)
