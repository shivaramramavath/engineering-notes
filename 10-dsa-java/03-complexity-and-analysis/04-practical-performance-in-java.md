# Practical Performance in Java

> Two $O(n)$ algorithms can differ by $20\times$ in real wall-clock speed due to boxing, GC pressure, CPU cache misses, and hidden allocations.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [03: Space Complexity & Recursion Stack](./03-space-and-recursion-stack.md) |
| **Estimated Time** | 45–55 min |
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
- **Definition:** Asymptotic notation hides constant factors, memory layout, and object allocation overhead. On the JVM, those "hidden constants" frequently decide whether an $O(n \log n)$ or $O(n)$ solution passes comfortably or hits Time Limit Exceeded (TLE).
- **Problem-Statement Signals:**
  - *Large $N$ ($10^6$–$10^7$) with tight time limits* -> avoid `Integer[]` / `List<Integer>` boxing; use primitive arrays `int[]`, `long[]`.
  - *Building a string inside a loop* -> `String +=` copies the entire string each step ($\Theta(n^2)$); always use `StringBuilder`.
  - *2D grid DP ($2048 \times 2048$)* -> traverse row-major (`mat[i][j]`) so sequential reads hit the same 64-byte CPU cache line.

## 2. Core Idea & Intuition
1. **Boxing & Pointer Chasing (`int[]` vs `Integer[]`):**  
   `int[]` stores 4-byte primitives contiguously in memory. `Integer[]` stores 4/8-byte object references pointing to scattered 16-byte `Integer` objects on the heap (beyond the `[-128, 127]` `Integer.valueOf()` cache). Summing `Integer[]` incurs pointer-chasing cache misses and unboxing overhead, plus GC pressure.
2. **CPU Cache Lines (Row-Major vs Column-Major):**  
   Java stores a 2D array `int[R][C]` as an array of `R` separate `int[C]` row arrays. Modern CPUs fetch memory in **64-byte cache lines** (16 `int`s at a time). Scanning `mat[i][j]` sequentially across `j` uses all 16 `int`s per cache fetch; scanning `mat[j][i]` across `i` jumps between different row arrays on every step, causing cache misses.
3. **`String` Immutability & GC Pressure:**  
   `String` is immutable (backed by a `byte[]` + `coder` byte since Java 9 Compact Strings). `res += ch` inside a loop of length $n$ allocates $n$ intermediate `String` objects of lengths $1, 2, \dots, n$, costing $\Theta(n^2)$ time and $\Theta(n^2)$ garbage bytes.

### Verified Indicative Timings (JDK 25.0.1, `E:\Learning\dsa-java-scratch\`)
| Microbenchmark | Slow Variant | Fast Variant | Speedup (Indicative) |
| :--- | :--- | :--- | :---: |
| Sum $N = 5 \times 10^6$ ints | `Integer[]`: `4.93 ms` | `int[]`: `1.07 ms` | **~4.6x** |
| Concat $N = 30{,}000$ chars | `String +=`: `134.93 ms` | `StringBuilder`: `0.19 ms` | **~710x** |
| Sum $2048 \times 2048$ matrix | Column-major: `25.60 ms` | Row-major: `0.96 ms` | **~26.7x** |

## 3. The Java Toolbox for This Topic
| Choice | Faster Alternative | Why | Pitfalls |
| :--- | :--- | :--- | :--- |
| `String +=` in loop | `StringBuilder(capacity)` | Amortised $O(1)$ append vs $O(n)$ copy | Pre-size `new StringBuilder(n)` when length is known |
| `Integer[]` / `ArrayList<Integer>` | `int[]` / primitive array | Zero boxing, 4x–5x less memory, contiguous | `Arrays.sort(int[])` is Dual-Pivot Quicksort (not stable) |
| `LinkedList` | `ArrayDeque` / `ArrayList` | Contiguous backing array vs per-node heap objects | `LinkedList.get(i)` is $O(n)$ |
| `Scanner` | `BufferedReader` + `StringTokenizer` | Avoids regex parsing on every token | `Scanner` can TLE on $10^5+$ integer inputs |

## 4. The Template(s)
```java
// dsa/templates/FastIoAndBuilderTemplate.java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.StringTokenizer;

public final class FastIoAndBuilderTemplate {
    public static String joinInts(int[] arr) {
        StringBuilder sb = new StringBuilder(arr.length * 4);
        for (int i = 0; i < arr.length; i++) {
            if (i > 0) sb.append(',');
            sb.append(arr[i]);
        }
        return sb.toString();
    }

    public static int[] readInts(BufferedReader br, int n) throws IOException {
        int[] res = new int[n];
        int idx = 0;
        while (idx < n) {
            String line = br.readLine();
            if (line == null) break;
            StringTokenizer st = new StringTokenizer(line);
            while (st.hasMoreTokens() && idx < n) {
                res[idx++] = Integer.parseInt(st.nextToken());
            }
        }
        return res;
    }
}
```

## 5. Variations & How the Template Changes
- **Pre-sizing `HashMap`:** `new HashMap<>(expectedSize * 4 / 3 + 1)` prevents intermediate rehashes when inserting a known number of keys.
- **`Integer` Equality Trap:** Never compare `Integer` objects with `==` outside `[-128, 127]`. `Integer.valueOf(127) == Integer.valueOf(127)` is `true` (cached), whereas `Integer.valueOf(128) == Integer.valueOf(128)` is `false`. Always use `.equals()` or unbox to `int`.

## 6. Complexity Analysis
| Operation | Asymptotic Time | Practical Constant Factor |
| :--- | :---: | :--- |
| `String +=` ($n$ appends) | $\Theta(n^2)$ | Very high (GC churn) |
| `StringBuilder.append` ($n$ appends) | $\Theta(n)$ | Very low (contiguous `byte[]`) |
| Row-major 2D array scan ($R \times C$) | $\Theta(RC)$ | ~1x (sequential cache hits) |
| Column-major 2D array scan ($R \times C$) | $\Theta(RC)$ | ~25x slower on large grids (cache misses) |

## 7. Practice Problems

### Problem 6: Run-Length String Compression (`Easy` | Pattern: `StringBuilder O(n) vs String O(n^2)`)

> **See also:** String Compression

**Statement:**  
Given a string `s` of lowercase English letters of length $n$ ($0 \le n \le 10^5$), encode consecutive runs of identical characters as `<char><count>` and return the resulting string.

**Examples:**
- **Example 1:** `s = "aaabbc"` -> `output = "a3b2c1"`
- **Example 2:** `s = ""` -> `output = ""`

**Constraints:**
- $0 \le n \le 10^5$
- `s` contains only `'a'`–`'z'`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Scanning runs with two pointers takes $O(n)$ time, but building the output with `res += ...` degrades to $O(n^2)$.
2. **Data structure:** Use `StringBuilder` pre-sized to `s.length()`.
3. **Algorithm sketch:** Advance pointer `j` while `s.charAt(j) == s.charAt(i)`, append `c` and `j - i` to `StringBuilder`, then set `i = j`.

</details>

**Approach:**  
A two-pointer scan identifies each maximal run `[i, j)` in a single pass. Appending to a pre-sized `StringBuilder` guarantees $\Theta(n)$ total time and avoids allocating $O(n)$ intermediate `String` objects.

```java
// dsa/problems/complexity/RunLengthCompression.java
public static String compressString(String s) {
    if (s == null || s.isEmpty()) return "";
    StringBuilder sb = new StringBuilder(s.length());
    int i = 0;
    int n = s.length();
    while (i < n) {
        char c = s.charAt(i);
        int j = i + 1;
        while (j < n && s.charAt(j) == c) {
            j++;
        }
        sb.append(c).append(j - i);
        i = j;
    }
    return sb.toString();
}
```

**Dry Run:**  
`s = "aaabbc"`:  
- `i = 0 ('a')`: `j` advances to `3` -> `sb` = `"a3"`, `i = 3`.  
- `i = 3 ('b')`: `j` advances to `5` -> `sb` = `"a3b2"`, `i = 5`.  
- `i = 5 ('c')`: `j` advances to `6` -> `sb` = `"a3b2c1"`, `i = 6`.  
Return `"a3b2c1"`.

**Complexity:**
- **Time:** $\Theta(n)$ — each character is inspected once; `StringBuilder.append` is $O(1)$ amortised.
- **Space:** $\Theta(n)$ — output `StringBuilder` buffer (up to $2n$ characters when no characters repeat).

**Edge Cases Checklist:**
- [x] Empty string `""` -> returns `""`
- [x] Single character `"a"` -> `"a1"`
- [x] All distinct characters (`n = 10^5`) -> output length `200,000`, no quadratic slowdown

**Follow-Up Variations:**
- *In-place `char[]` compression (omit count `1`):* Write directly into `chars[write++]` using $O(1)$ auxiliary space.

**Also Solve:** [Module 04: Arrays & Strings](../04-arrays-and-strings/README.md)

**Verified:** Unit tests (`2` cases) + randomized reference stress test (`2,000` cases, seed `42`) + max-constraint timing ($n = 10^5$ in `1.03 ms`, indicative) passed on JDK `25.0.1`.

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| `res += ch` in a loop | $\Theta(n^2)$ runtime and GC thrashing | Use `StringBuilder` |
| Comparing `Integer` with `==` | Works in tests up to 127, fails silently at 128+ | Use `.equals()` or unbox to `int` |
| Column-major traversal on `int[N][N]` | 20x+ slower due to L1/L2 cache misses | Make the inner loop vary the last index `mat[i][j]` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does String += inside a loop cause O(n^2) time complexity?</summary>

`String` is immutable in Java. Each `res += x` allocates a new `String` and copies all existing characters plus `x`. Over $n$ iterations of length $1, 2, \dots, n$, total characters copied is $\frac{n(n+1)}{2} = \Theta(n^2)$.

</details>

<details>
<summary>2. Why is int[] significantly faster than Integer[] for large arrays?</summary>

`int[]` packs 32-bit primitives contiguously in memory, maximizing CPU cache-line utilization. `Integer[]` stores references to heap-allocated `Integer` objects (each with a 12-byte object header + 4-byte value), causing 4x memory bloat, pointer-chasing cache misses, and GC overhead.

</details>

## 10. Quick Revise Card
- **Recognise:** Same $O(n)$ asymptotic bound, huge wall-clock gap -> check boxing, `String +=`, cache locality, and I/O.
- **Core Template (~10 lines):**
```java
StringBuilder sb = new StringBuilder(n);
for (int i = 0; i < n; i++) {
    sb.append(arr[i]); // O(1) amortised, never String +=
}
return sb.toString();
```
- **Complexity:** `StringBuilder` $\Theta(n)$ | `String +=` $\Theta(n^2)$ | Row-major cache-friendly $\Theta(RC)$.
- **Three Pitfalls:** (1) `String +=` in loops; (2) Boxing `int` into `Integer[]` / `List<Integer>` unnecessarily; (3) `Integer == Integer` outside `[-128, 127]`.
- **60-Second Spoken Recap:** "Big-O hides Java's constant factors: boxing into `Integer[]` adds pointer-chasing and GC pressure, column-major 2D loops thrash CPU cache lines, and `String +=` in loops turns $O(n)$ into $O(n^2)$. Prefer primitive arrays, row-major traversal, `StringBuilder`, and `ArrayDeque`."
- **Flashcards:**
  - **Q1:** What range does `Integer.valueOf()` cache? **A1:** `[-128, 127]` inclusive.
  - **Q2:** Why is row-major `mat[i][j]` faster than column-major `mat[j][i]`? **A2:** Sequential elements share 64-byte CPU cache lines.
  - **Q3:** What is Java's Compact Strings representation (Java 9+)? **A3:** `byte[]` + 1-byte `coder` (`LATIN1` or `UTF16`).
  - **Q4:** Why avoid `Scanner` for $10^5+$ inputs? **A4:** Regex overhead; `BufferedReader` + `StringTokenizer` is much faster.
  - **Q5:** What is the time complexity of $n$ `String +=` operations? **A5:** $\Theta(n^2)$.

## 11. Further Reading
- [JEP 254: Compact Strings](https://openjdk.org/jeps/254)
- [Oracle JDK 25 `StringBuilder` Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html)

---

**Navigation:** [<- Previous](./03-space-and-recursion-stack.md) | [Module Index](./README.md) | [Next ->](../04-arrays-and-strings/README.md)
