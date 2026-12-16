# Closest Pair & Classic Divide and Conquer

> Apply Divide & Conquer to 2D geometry (Closest Pair of Points), skyline envelope merging, $K$-way array merging, majority voting, and operator-tree evaluation.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [Divide & Conquer Patterns](./05-divide-and-conquer-patterns.md), [Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md) |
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
- **Definition:** Classic D&C algorithms go beyond simple 1D array sorting: they partition 2D point sets by median $x$-coordinate, merge piecewise-constant step functions (skylines), balance $K$-way merges into a binary tree of depth $\log K$, or split arithmetic expressions at every operator.
- **Problem-Statement Signals:**
  - *Minimum distance among $N \le 10^5$ 2D points* -> Closest Pair D&C with $y$-sorted strip check ($O(N \log N)$).
  - *Merge $K$ sorted structures* -> Pairwise D&C merge ($O(N \log K)$ without heap overhead).
  - *Upper envelope / contour of rectangles* -> Split buildings in half and two-pointer merge two skylines.
  - *All parenthesizations of an expression* -> Split at each operator `+`, `-`, `*` and take Cartesian product of left/right results.

## 2. Core Idea & Intuition
Why is the **Closest Pair strip check** $O(N)$ instead of $O(N^2)$?
Suppose the left and right halves each have minimum squared distance $\ge d$. Any cross-boundary pair $(p, q)$ closer than $\sqrt{d}$ must have both points inside the vertical strip $|x - \text{midX}| < \sqrt{d}$ and $|y_p - y_q| < \sqrt{d}$. Packing points of minimum pairwise distance $\ge \sqrt{d}$ into a $\sqrt{d} \times 2\sqrt{d}$ rectangle allows at most **7** subsequent points in $y$-sorted order before $(y_q - y_p)^2 \ge d$!

```
   |  strip width 2*sqrt(d)  |
   +------------+------------+
   |  .     .   |   .     .  |  sqrt(d)
   |    p ------+---> q      |
   +------------+------------+
   Only O(1) neighbours in y-order can satisfy dy^2 < d!
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| Pre-sorted `px[][]` & `py[][]` | Maintain $x$-order and $y$-order without re-sorting in recursion | $O(N \log N)$ total | When partitioning `py` around `midX`, handle duplicate `x == midX` using exact left-half quota! |
| `long dx * dx + dy * dy` | Exact squared Euclidean distance | $O(1)$ | Avoid `Math.sqrt` / `double` precision loss during comparisons |
| `Map<String, List<Integer>>` | Memoise repeated sub-expressions in D&C evaluation | Amortized $O(1)$ lookup | Do not mutate cached lists returned from memo |

## 4. The Template(s)
```java
// dsa/templates/PairwiseDCCombineTemplate.java
// Pairwise D&C merge for K sorted arrays (also applies to K sorted lists / skylines)
public final class PairwiseDCCombineTemplate {
    public static int[] mergeK(int[][] arrays, int left, int right) {
        if (left == right) return arrays[left].clone();
        int mid = left + (right - left) / 2;
        int[] a = mergeK(arrays, left, mid);
        int[] b = mergeK(arrays, mid + 1, right);
        int[] res = new int[a.length + b.length];
        int i = 0, j = 0, k = 0;
        while (i < a.length && j < b.length) {
            res[k++] = (a[i] <= b[j]) ? a[i++] : b[j++];
        }
        while (i < a.length) res[k++] = a[i++];
        while (j < b.length) res[k++] = b[j++];
        return res;
    }
}
```

## 5. Variations & How the Template Changes
- **Closest Pair (`O(n log n)`):** Pass `py` down by splitting into `pyLeft` and `pyRight` in $O(n)$ (rather than calling `Arrays.sort` inside recursion, which would degrade to $O(n \log^2 n)$).
- **Skyline Merge:** Track `h1` and `h2` (current active heights of left and right skylines), advance the smaller `x`, and emit `(x, max(h1, h2))` only when height changes.
- **Expression Parenthesization:** Split at every operator index `i` instead of `mid`; base case is a pure number with no operators.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(N \log K)$ | $O(N)$ | Pairwise merge of $K$ arrays totaling $N$ elements |
| **Average** | $O(N \log N)$ | $O(N)$ | Closest Pair (with pre-sorted `py`) and Skyline D&C |
| **Worst** | $O(N \log N)$ | $O(N)$ | Expression parenthesization is Catalan $O(C_m)$ |

## 7. Practice Problems

### Problem 1: Majority Element via Divide & Conquer (`Easy` | Pattern: `D&C Binary Split`)

> **See also:** LeetCode 169 (Majority Element — D&C approach)

**Statement:**  
Given an integer array `nums` of length $n$ in which some value appears strictly more than $\lfloor n / 2 \rfloor$ times, find and return that majority element using Divide & Conquer.

**Examples:**
- **Example 1:** `nums = [3, 2, 3]` -> `output = 3`
- **Example 2:** `nums = [2, 2, 1, 1, 1, 2, 2]` -> `output = 2`

**Constraints:**
- $1 \le n \le 10^5$
- A strict majority element is guaranteed to exist

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Any global majority element of `[left..right]` must be the majority element of at least one of `[left..mid]` or `[mid+1..right]`.
2. **Data structure:** Recursive calls + linear range count.
3. **Algorithm sketch:** If `leftMaj == rightMaj`, return it. Otherwise count occurrences of both candidates in `[left..right]` and return the one with the higher count.

</details>

**Approach:**  
If neither half has `x` as its majority, `x` can appear at most $\lfloor (n/2)/2 \rfloor + \lfloor (n/2)/2 \rfloor \le \lfloor n/2 \rfloor$ times in total—contradicting that `x` is a strict majority. Counting both candidates takes $O(n)$ per level, giving $O(n \log n)$ time. (Boyer-Moore voting achieves $O(n)$ time and $O(1)$ space, while D&C generalizes to distributed map-reduce majority!)

```java
// dsa/problems/dc/MajorityElementDC.java
public static int majorityElementDC(int[] nums) {
    return majorityRec(nums, 0, nums.length - 1);
}

private static int majorityRec(int[] nums, int left, int right) {
    if (left == right) return nums[left];
    int mid = left + (right - left) / 2;
    int leftMaj = majorityRec(nums, left, mid);
    int rightMaj = majorityRec(nums, mid + 1, right);
    if (leftMaj == rightMaj) return leftMaj;
    int leftCount = countRange(nums, leftMaj, left, right);
    int rightCount = countRange(nums, rightMaj, left, right);
    return leftCount > rightCount ? leftMaj : rightMaj;
}

private static int countRange(int[] nums, int target, int left, int right) {
    int cnt = 0;
    for (int i = left; i <= right; i++) {
        if (nums[i] == target) cnt++;
    }
    return cnt;
}
```

**Dry Run:**  
`nums = [3, 2, 3]`:  
- Left `[3, 2]`: `leftMaj=3, rightMaj=2`, counts `1` vs `1` (tie).  
- Right `[3]`: `rightMaj=3`.  
- Root `[3, 2, 3]`: counts `2` (for `3`) vs `2` or `1` -> returns `3`.

**Complexity:**
- **Time:** $O(n \log n)$ — $T(n) = 2T(n/2) + O(n)$.
- **Space:** $O(\log n)$ — recursion stack.

**Edge Cases Checklist:**
- [ ] Single element `[x]` returns `x`
- [ ] Negative values handled identically to positive values

**Follow-Up Variations:**
- *Elements appearing `> n/3` times:* Track 2 candidates per half and verify counts at the root.

**Also Solve:** [Maximum Subarray Sum (Divide & Conquer)](./05-divide-and-conquer-patterns.md#problem-1-maximum-subarray-sum-divide--conquer-easy--pattern-dc-cross-boundary-combine)

**Verified:** Unit tests (`2` cases) + randomized Boyer-Moore cross-check stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Merge K Sorted Arrays (`Medium` | Pattern: `D&C K-Way Merge`)

**Statement:**  
You are given `k` sorted integer arrays `arrays[0..k-1]` (some possibly empty). Merge them into a single non-decreasing `int[]` array using Divide & Conquer.

**Examples:**
- **Example 1:** `arrays = [[1, 4, 5], [1, 3, 4], [2, 6]]` -> `output = [1, 1, 2, 3, 4, 4, 5, 6]`
- **Example 2:** `arrays = []` -> `output = []`

**Constraints:**
- $0 \le k \le 10^4$
- Total elements $N \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Merging sequentially (`0` with `1`, then with `2`, ...) takes $O(N \cdot k)$; pairwise D&C takes $O(N \log k)$.
2. **Data structure:** Recursive binary split `mergeRange(arrays, left, right)` + two-pointer `mergeTwo(a, b)`.
3. **Algorithm sketch:** Base case `left == right` returns `arrays[left].clone()`. Otherwise merge `[left..mid]` and `[mid+1..right]` recursively, then merge the two resulting arrays.

</details>

**Approach:**  
Each element participates in at most $\lceil \log_2 k \rceil$ pairwise merges, giving $O(N \log k)$ total work—matching a min-heap of size $k$ without per-element heap sift overhead.

```java
// dsa/problems/dc/MergeKSortedArrays.java
public static int[] mergeKSortedArrays(int[][] arrays) {
    if (arrays.length == 0) return new int[0];
    return mergeRange(arrays, 0, arrays.length - 1);
}

private static int[] mergeRange(int[][] arrays, int left, int right) {
    if (left == right) return arrays[left].clone();
    int mid = left + (right - left) / 2;
    int[] a = mergeRange(arrays, left, mid);
    int[] b = mergeRange(arrays, mid + 1, right);
    return mergeTwo(a, b);
}

private static int[] mergeTwo(int[] a, int[] b) {
    int[] res = new int[a.length + b.length];
    int i = 0, j = 0, k = 0;
    while (i < a.length && j < b.length) {
        res[k++] = (a[i] <= b[j]) ? a[i++] : b[j++];
    }
    while (i < a.length) res[k++] = a[i++];
    while (j < b.length) res[k++] = b[j++];
    return res;
}
```

**Dry Run:**  
`[[1, 4, 5], [1, 3, 4], [2, 6]]`:  
- Merge `[1, 4, 5]` and `[1, 3, 4]` -> `[1, 1, 3, 4, 4, 5]`.  
- Merge with `[2, 6]` -> `[1, 1, 2, 3, 4, 4, 5, 6]`.

**Complexity:**
- **Time:** $O(N \log k)$ — $N$ total elements merged across $\lceil \log_2 k \rceil$ tree levels.
- **Space:** $O(N)$ — output arrays at each active level (plus $O(\log k)$ stack).

**Edge Cases Checklist:**
- [ ] `arrays.length == 0` returns `new int[0]`
- [ ] Empty inner arrays `[]` handled seamlessly by `mergeTwo`

**Follow-Up Variations:**
- *Merge K Sorted `ListNode` lists:* Exact same `mergeRange` structure using `dsa.Toolbox.ListNode` in $O(1)$ extra heap space!

**Also Solve:** [The Skyline Contour Problem](#problem-5-the-skyline-contour-problem-hard--pattern-dc-skyline--interval-envelope)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~4 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: All Possible Results from Parenthesizing Expression (`Medium` | Pattern: `D&C on Expression Operators`)

> **See also:** LeetCode 241 (Different Ways to Add Parentheses)

**Statement:**  
Given an arithmetic expression string consisting of non-negative integers and operators `+`, `-`, and `*` (no spaces or parentheses), return a sorted list of all possible integer results obtainable by grouping the operations in every valid parenthesization. (Duplicates are preserved.)

**Examples:**
- **Example 1:** `expression = "2-1-1"` -> `output = [0, 2]` (*Explanation: `((2-1)-1)=0` and `(2-(1-1))=2`.*)
- **Example 2:** `expression = "2*3-4*5"` -> `output = [-34, -14, -10, -10, 10]`

**Constraints:**
- $1 \le \text{expression.length()} \le 20$
- Operators are `+`, `-`, `*`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Choosing which operator is evaluated *last* splits the expression into two independent sub-expressions.
2. **Data structure:** Recursive D&C + `Map<String, List<Integer>>` memoisation.
3. **Algorithm sketch:** For each operator index `i`, compute `left = eval(0..i)` and `right = eval(i+1..end)`, then combine every `(a, b)` pair. Base case: no operators -> `List.of(Integer.parseInt(expr))`.

</details>

**Approach:**  
Splitting at each operator `op` treats `op` as the root of the expression tree. Memoising on the substring key avoids recomputing identical sub-expressions across overlapping parenthesizations.

```java
// dsa/problems/dc/DiffWaysParenthesize.java
public static List<Integer> diffWaysToCompute(String expression) {
    Map<String, List<Integer>> memo = new HashMap<>();
    List<Integer> res = evalExpr(expression, memo);
    Collections.sort(res);
    return res;
}

private static List<Integer> evalExpr(String expr, Map<String, List<Integer>> memo) {
    List<Integer> cached = memo.get(expr);
    if (cached != null) return cached;
    List<Integer> res = new ArrayList<>();
    for (int i = 0; i < expr.length(); i++) {
        char op = expr.charAt(i);
        if (op == '+' || op == '-' || op == '*') {
            List<Integer> left = evalExpr(expr.substring(0, i), memo);
            List<Integer> right = evalExpr(expr.substring(i + 1), memo);
            for (int a : left) {
                for (int b : right) {
                    switch (op) {
                        case '+' -> res.add(a + b);
                        case '-' -> res.add(a - b);
                        case '*' -> res.add(a * b);
                    }
                }
            }
        }
    }
    if (res.isEmpty()) {
        res.add(Integer.parseInt(expr));
    }
    memo.put(expr, res);
    return res;
}
```

**Dry Run:**  
`expr = "2-1-1"`:  
- Split at first `-`: `eval("2")=[2]`, `eval("1-1")=[0]` -> `2 - 0 = 2`.  
- Split at second `-`: `eval("2-1")=[1]`, `eval("1")=[1]` -> `1 - 1 = 0`.  
Sorted result: `[0, 2]`.

**Complexity:**
- **Time:** $O(C_m)$ where $m$ is the number of operators and $C_m = \frac{1}{m+1}\binom{2m}{m}$ is the $m$-th Catalan number.
- **Space:** $O(m \cdot C_m)$ — storing memoised lists.

**Edge Cases Checklist:**
- [ ] Single number `"42"` (no operators) returns `[42]`
- [ ] Multi-digit numbers like `"12+34"` handled by `Integer.parseInt(expr)`

**Follow-Up Variations:**
- *Boolean Parenthesization (`&`, `|`, `^` counting ways to `true`):* Return a `long[2]` pair `[falseWays, trueWays]` instead of enumerating all values, reducing complexity to $O(m^3)$.

**Also Solve:** [Merge K Sorted Arrays](#problem-2-merge-k-sorted-arrays-medium--pattern-dc-k-way-merge)

**Verified:** Unit tests (`2` cases) + randomized Catalan-count stress test (`2,000` cases, seed `42`) + max-constraint timing (`~4 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Closest Pair of Points (Squared Euclidean Distance) (`Hard` | Pattern: `2D Geometry D&C + Strip Scan`)

**Statement:**  
Given $n \ge 2$ points in the 2D integer plane `points[i] = [x_i, y_i]`, return the minimum squared Euclidean distance $(x_i - x_j)^2 + (y_i - y_j)^2$ between any two distinct indices $i \ne j$.

**Examples:**
- **Example 1:** `points = [[0, 0], [3, 4], [1, 1]]` -> `output = 2` (*Explanation: Between `[0, 0]` and `[1, 1]`, $1^2 + 1^2 = 2$.*)
- **Example 2:** `points = [[2, 3], [12, 30], [40, 50], [5, 1], [12, 10], [3, 4]]` -> `output = 2` (*Explanation: Between `[2, 3]` and `[3, 4]`.*)

**Constraints:**
- $2 \le n \le 10^5$
- $-10^6 \le x_i, y_i \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sort once by `x` (`px`) and once by `y` (`py`) before recursion.
2. **Data structure:** `px[][]`, `py[][]`, and a strip list of points within `(p[0] - midX)^2 < d`.
3. **Algorithm sketch:** Partition `py` into `pyLeft` and `pyRight` in $O(n)$ preserving $y$-order (handling duplicate `x == midX` carefully!). Recurse to get `d = min(dLeft, dRight)`. Scan `strip` in $y$-order, breaking the inner loop as soon as `(q[1] - p[1])^2 >= d`.

</details>

**Approach:**  
A common bug in $O(n \log n)$ Closest Pair occurs when multiple points share `x == midX`: simply checking `p[0] <= midX` can put too many points into `pyLeft`, causing an `ArrayIndexOutOfBoundsException`! Counting how many `midX` points belong to `[left..mid]` (`midXEqualOnLeft`) guarantees an exact partition of `py`. Also, working with `long` squared distances avoids all floating-point errors.

```java
// dsa/problems/dc/ClosestPairPoints.java
public static long closestPairDistSq(int[][] points) {
    int n = points.length;
    int[][] px = new int[n][2];
    for (int i = 0; i < n; i++) {
        px[i][0] = points[i][0];
        px[i][1] = points[i][1];
    }
    Arrays.sort(px, (a, b) -> {
        int c = Integer.compare(a[0], b[0]);
        return c != 0 ? c : Integer.compare(a[1], b[1]);
    });
    int[][] py = px.clone();
    Arrays.sort(py, (a, b) -> {
        int c = Integer.compare(a[1], b[1]);
        return c != 0 ? c : Integer.compare(a[0], b[0]);
    });
    return closestRec(px, py, 0, n - 1);
}

private static long closestRec(int[][] px, int[][] py, int left, int right) {
    int count = right - left + 1;
    if (count <= 3) {
        long best = Long.MAX_VALUE;
        for (int i = left; i <= right; i++) {
            for (int j = i + 1; j <= right; j++) {
                best = Math.min(best, distSq(px[i], px[j]));
            }
        }
        return best;
    }
    int mid = left + (right - left) / 2;
    int midX = px[mid][0];
    int leftSize = mid - left + 1;
    int[][] pyLeft = new int[leftSize][];
    int[][] pyRight = new int[count - leftSize][];

    int midXEqualOnLeft = 0;
    for (int i = left; i <= mid; i++) {
        if (px[i][0] == midX) midXEqualOnLeft++;
    }
    int lIdx = 0, rIdx = 0, equalSeen = 0;
    for (int[] p : py) {
        if (p[0] < midX) {
            pyLeft[lIdx++] = p;
        } else if (p[0] > midX) {
            pyRight[rIdx++] = p;
        } else if (equalSeen < midXEqualOnLeft) {
            pyLeft[lIdx++] = p;
            equalSeen++;
        } else {
            pyRight[rIdx++] = p;
        }
    }

    long d = Math.min(closestRec(px, pyLeft, left, mid), closestRec(px, pyRight, mid + 1, right));
    if (d == 0L) return 0L;

    List<int[]> strip = new ArrayList<>();
    for (int[] p : py) {
        long dx = (long) p[0] - midX;
        if (dx * dx < d) strip.add(p);
    }
    for (int i = 0; i < strip.size(); i++) {
        int[] p = strip.get(i);
        for (int j = i + 1; j < strip.size(); j++) {
            int[] q = strip.get(j);
            long dy = (long) q[1] - p[1];
            if (dy * dy >= d) break;
            d = Math.min(d, distSq(p, q));
        }
    }
    return d;
}

private static long distSq(int[] a, int[] b) {
    long dx = (long) a[0] - b[0];
    long dy = (long) a[1] - b[1];
    return dx * dx + dy * dy;
}
```

**Dry Run:**  
`points = [[0, 0], [3, 4], [1, 1]]` (`n = 3 <= 3`):  
Base case checks `(0,0)-(1,1) -> 2`, `(0,0)-(3,4) -> 25`, `(1,1)-(3,4) -> 13`. Minimum is `2`.

**Complexity:**
- **Time:** $O(n \log n)$ — pre-sorting takes $O(n \log n)$ and each level of recursion does $O(n)$ work.
- **Space:** $O(n)$ — `px`, `py`, and strip arrays.

**Edge Cases Checklist:**
- [ ] Duplicate points (`[x, y]` twice) return `0L`
- [ ] Vertical collinear points (many points with `x == midX`) handled by `midXEqualOnLeft`
- [ ] `long` arithmetic for `dx * dx + dy * dy` (up to $8 \times 10^{12}$)

**Follow-Up Variations:**
- *Line-sweep alternative:* Sort by `x`, maintain a `TreeSet` ordered by `y` of active points within `sqrt(d)`, and query `[y - sqrt(d), y + sqrt(d)]` in $O(n \log n)$.

**Also Solve:** [The Skyline Contour Problem](#problem-5-the-skyline-contour-problem-hard--pattern-dc-skyline--interval-envelope)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~267 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: The Skyline Contour Problem (`Hard` | Pattern: `D&C Skyline / Interval Envelope`)

> **See also:** LeetCode 218 (The Skyline Problem)

**Statement:**  
Given $n$ rectangular buildings `buildings[i] = [left, right, height]` standing on the $x$-axis ($y = 0$), return the outer skyline contour as a list of `[x, height]` key points ordered by `x`, where each key point marks the left endpoint of a horizontal segment (and the final point ends with height `0`). No two consecutive key points may have the same height.

**Examples:**
- **Example 1:** `buildings = [[2, 9, 10], [3, 7, 15], [5, 12, 12], [15, 20, 10], [19, 24, 8]]` -> `output = [[2, 10], [3, 15], [7, 12], [12, 0], [15, 10], [20, 8], [24, 0]]`

**Constraints:**
- $0 \le n \le 10^4$
- $0 \le \text{left} < \text{right} \le 10^9$
- $1 \le \text{height} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A single building is a 2-point skyline `[[left, height], [right, 0]]`. Merging two skylines is just a two-pointer sweep tracking `max(h1, h2)`!
2. **Data structure:** Recursive `skylineDC(buildings, left, right)` + two-pointer `mergeSkylines`.
3. **Algorithm sketch:** At each step, pick the smaller `x` between `s1[i]` and `s2[j]` (if equal, advance both!), update `h1` or `h2`, and append `[x, max(h1, h2)]` only if it differs from the previous height in `res`.

</details>

**Approach:**  
Dividing `buildings` in half and merging two valid skylines mirrors Merge Sort. When merging `s1` and `s2`, `h1` and `h2` hold the latest active heights of the two skylines; advancing the smaller `x` (or both when `x1 == x2`) ensures the combined contour height `max(h1, h2)` is always up to date, and deduplicating consecutive equal heights keeps the key-point invariant intact.

```java
// dsa/problems/dc/SkylineDC.java
public static List<int[]> getSkyline(int[][] buildings) {
    if (buildings.length == 0) return List.of();
    return skylineDC(buildings, 0, buildings.length - 1);
}

private static List<int[]> skylineDC(int[][] b, int left, int right) {
    if (left == right) {
        return List.of(new int[]{b[left][0], b[left][2]}, new int[]{b[left][1], 0});
    }
    int mid = left + (right - left) / 2;
    return mergeSkylines(skylineDC(b, left, mid), skylineDC(b, mid + 1, right));
}

private static List<int[]> mergeSkylines(List<int[]> s1, List<int[]> s2) {
    List<int[]> res = new ArrayList<>();
    int i = 0, j = 0, h1 = 0, h2 = 0;
    while (i < s1.size() && j < s2.size()) {
        int x;
        if (s1.get(i)[0] < s2.get(j)[0]) {
            x = s1.get(i)[0];
            h1 = s1.get(i)[1];
            i++;
        } else if (s2.get(j)[0] < s1.get(i)[0]) {
            x = s2.get(j)[0];
            h2 = s2.get(j)[1];
            j++;
        } else {
            x = s1.get(i)[0];
            h1 = s1.get(i)[1];
            h2 = s2.get(j)[1];
            i++;
            j++;
        }
        int maxH = Math.max(h1, h2);
        if (res.isEmpty() || res.get(res.size() - 1)[1] != maxH) {
            res.add(new int[]{x, maxH});
        }
    }
    while (i < s1.size()) appendSkyline(res, s1.get(i++));
    while (j < s2.size()) appendSkyline(res, s2.get(j++));
    return res;
}

private static void appendSkyline(List<int[]> res, int[] pt) {
    if (res.isEmpty() || res.get(res.size() - 1)[1] != pt[1]) {
        res.add(pt);
    }
}
```

**Dry Run:**  
Merge `[[2, 10], [9, 0]]` and `[[3, 15], [7, 0]]`:  
- `x=2`: `h1=10, h2=0 -> [2, 10]`  
- `x=3`: `h1=10, h2=15 -> [3, 15]`  
- `x=7`: `h1=10, h2=0 -> [7, 10]`  
- `x=9`: `h1=0, h2=0 -> [9, 0]`.

**Complexity:**
- **Time:** $O(n \log n)$ — each building produces 2 key points, and merging takes linear time per level.
- **Space:** $O(n)$ — key-point lists and $O(\log n)$ stack.

**Edge Cases Checklist:**
- [ ] Empty `buildings` returns `List.of()`
- [ ] Coincident `x` coordinates (`s1[i][0] == s2[j][0]`) advance *both* pointers before computing `max(h1, h2)`
- [ ] Adjacent buildings of equal height merge into a single flat segment

**Follow-Up Variations:**
- *Sweep-line with `TreeMap<Integer, Integer>` height counts:* Equivalent $O(n \log n)$ complexity, often slightly more verbose for coincident `x` events.

**Also Solve:** [Merge K Sorted Arrays](#problem-2-merge-k-sorted-arrays-medium--pattern-dc-k-way-merge)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~14 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Calling `Arrays.sort(strip)` inside Closest Pair recursion | Degrades runtime to $O(N \log^2 N)$ | Pre-sort `py` once and partition `py` in $O(N)$ |
| `p[0] <= midX` when splitting `py` in Closest Pair | `ArrayIndexOutOfBoundsException` when multiple points share `x == midX` | Track `midXEqualOnLeft` quota and split `p[0] == midX` exactly |
| Not advancing both `i` and `j` when `x1 == x2` in Skyline | Emits redundant intermediate height at the same `x` | Handle `x1 == x2` in an `else` branch updating both `h1` and `h2` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why are there at most 7 points to check after `p` in the Closest Pair strip?</summary>

Divide the $\sqrt{d} \times 2\sqrt{d}$ rectangle above `p.y` into eight $\frac{\sqrt{d}}{2} \times \frac{\sqrt{d}}{2}$ squares (4 on the left of `midX`, 4 on the right). Because all points on the left are $\ge \sqrt{d}$ apart and all points on the right are $\ge \sqrt{d}$ apart, each half-square can hold at most 1 point, and the diagonal of a $\frac{\sqrt{d}}{2}$ square is $\frac{\sqrt{d}}{\sqrt{2}} < \sqrt{d}$. Thus at most 8 points (including `p`) fit in the rectangle.

</details>

<details>
<summary>2. Why is pairwise D&C merge faster in practice than a `PriorityQueue` for `MergeKSortedArrays`?</summary>

Both are $O(N \log k)$, but pairwise `mergeTwo` scans contiguous primitive `int[]` arrays sequentially (maximizing CPU cache locality and avoiding object boxing `Integer` / `int[]` heap nodes).

</details>

## 10. Quick Revise Card
- **Recognise:** 2D closest points, $K$-way merges, skyline contours, or all expression parenthesizations.
- **Core Template (~10 lines):**
```java
int mid = left + (right - left) / 2;
long d = Math.min(closest(px, pyL, left, mid), closest(px, pyR, mid + 1, right));
for (int i = 0; i < strip.size(); i++)
    for (int j = i + 1; j < strip.size(); j++) {
        long dy = (long) strip.get(j)[1] - strip.get(i)[1];
        if (dy * dy >= d) break;
        d = Math.min(d, distSq(strip.get(i), strip.get(j)));
    }
```
- **Complexity:** Time $O(N \log N)$ (or $O(N \log K)$) | Space $O(N)$
- **Three Pitfalls:** (1) Re-sorting `py` inside recursion (2) Duplicate `x == midX` partition overflow (3) Coincident `x` in Skyline merge.
- **60-Second Spoken Recap:** "Classic D&C extends beyond 1D sorting. Closest Pair pre-sorts by $x$ and $y$, partitions `py` in $O(n)$, and scans a $y$-sorted strip where `dy^2 >= d` breaks in $O(1)$ per point. Skyline D&C merges two contours in $O(n)$ by tracking `h1` and `h2`. Pairwise `mergeK` merges $K$ arrays in $O(N \log K)$ with great cache locality."
- **Flashcards:**
  - **Q1:** Why use squared distance in Closest Pair? **A1:** Avoids `Math.sqrt` floating-point rounding and stays exact in `long`.
  - **Q2:** What is the complexity of merging `k` sorted arrays of total size `N` via D&C? **A2:** $O(N \log k)$.
  - **Q3:** How many points can lie in the Closest Pair $\sqrt{d} \times 2\sqrt{d}$ box? **A3:** At most 8 (so at most 7 checks after `p`).
  - **Q4:** When merging two skylines, when do we append `[x, maxH]`? **A4:** Only when `res.isEmpty()` or `res.get(res.size() - 1)[1] != maxH`.
  - **Q5:** What bounds the number of parenthesizations of `m` operators? **A5:** The $m$-th Catalan number $C_m$.

## 11. Further Reading
- [Module 15: Recursion & Backtracking](../15-recursion-and-backtracking/README.md)

---

**Navigation:** [<- Previous](./05-divide-and-conquer-patterns.md) | [Module Index](./README.md) | [Next ->](../18-bit-manipulation-and-math/README.md)
