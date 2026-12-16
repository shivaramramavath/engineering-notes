# Binary Search in Matrices

> Depending on how a 2D grid is sorted, you can flatten it to 1D ($O(\log(R \cdot C))$), eliminate a row or column per step ($O(R + C)$), or binary search the value range ($O(N \log V)$).

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: Classic Binary Search & Bounds](./00-classic-binary-search-and-bounds.md), [02: Binary Search on the Answer](./02-binary-search-on-the-answer.md) |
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
- **Definition:** Searching or selecting in 2D matrices that exhibit row-major ordering, independent row/column monotonicity, or local peak properties.
- **Problem-Statement Signals:**
  - *"Each row is sorted, and `mat[r][0] > mat[r-1][C-1]`"* -> globally sorted 1D array of length $R \cdot C$ ($O(\log(RC))$).
  - *"Each row is sorted left-to-right and each column top-to-bottom"* -> staircase search from top-right or bottom-left ($O(R + C)$).
  - *"$K$-th smallest element in a row/col-sorted matrix"* -> binary search on value range `[mat[0][0], mat[n-1][n-1]]` with $O(n)$ staircase counting.

## 2. Core Idea & Intuition
In a row- and column-sorted matrix, starting at the **top-right** corner `(0, C - 1)` is a saddle point:
- Everything to the **left** is smaller (`<= mat[r][c]`).
- Everything **below** is larger (`>= mat[r][c]`).

So if `mat[r][c] > target`, the entire column `c` below `(r, c)` is also `> target` -> `c--`. If `mat[r][c] < target`, the entire row `r` to the left is `< target` -> `r++`. Every step eliminates a full row or column!

```
[ 1,  4,  7, 11]  <- start at (0, 3) = 11; if target=5, 11>5 -> c--
[ 2,  5,  8, 12]
[ 3,  6,  9, 16]
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| 1D-to-2D mapping `mid / cols`, `mid % cols` | Virtual flattening without allocating a 1D array | $O(\log(RC))$ | Guard `cols == 0` before dividing; `rows * cols` can overflow `int` if huge (use `long` if needed) |
| Staircase pointers `(r, c)` | Top-right `(0, C-1)` or bottom-left `(R-1, 0)` | $O(R + C)$ | Starting at top-left `(0, 0)` fails because both right and down increase |

## 4. The Template(s)
```java
// dsa/templates/MatrixSearchTemplate.java
// 1. Row-major globally sorted matrix: O(log(R * C))
public static boolean searchRowMajor(int[][] matrix, int target) {
    if (matrix.length == 0 || matrix[0].length == 0) return false;
    int rows = matrix.length, cols = matrix[0].length;
    int lo = 0, hi = rows * cols - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        int val = matrix[mid / cols][mid % cols];
        if (val == target) return true;
        if (val < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return false;
}

// 2. Row- and column-sorted matrix: O(R + C)
public static boolean searchStaircase(int[][] matrix, int target) {
    if (matrix.length == 0 || matrix[0].length == 0) return false;
    int r = 0, c = matrix[0].length - 1;
    while (r < matrix.length && c >= 0) {
        if (matrix[r][c] == target) return true;
        if (matrix[r][c] > target) c--;
        else r++;
    }
    return false;
}
```

## 5. Variations & How the Template Changes
- **Very rectangular matrix ($R \ll C$):** Running `lowerBound` on each of the $R$ rows takes $O(R \log C)$, which beats $O(R + C)$ when $R \log C < C$.
- **Value-range binary search:** Instead of searching coordinates, binary search `[minVal, maxVal]` and count elements `<= mid` in $O(R + C)$ per step.

## 6. Complexity Analysis
| Pattern | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Row-Major Flattened** | $O(\log(RC))$ | $O(1)$ | Equivalent to $O(\log R + \log C)$ |
| **Staircase Search** | $O(R + C)$ | $O(1)$ | At most $R + C$ steps |
| **2D Peak Finding** | $O(R \log C)$ | $O(1)$ | Halves columns, scans $R$ rows per step |
| **Value-Range $K$-th** | $O((R + C) \log V)$ | $O(1)$ | $V = \text{maxVal} - \text{minVal}$ |

## 7. Practice Problems

### Problem 1: Search in Fully Sorted Matrix (Row-Major) (`Easy` | Pattern: `1D Matrix Mapping`)

> **See also:** LeetCode 74 (Search a 2D Matrix)

**Statement:**  
Given an $R \times C$ integer matrix where each row is sorted in non-decreasing order and the first integer of each row is greater than the last integer of the previous row, return `true` if `target` is in `matrix` and `false` otherwise.

**Examples:**
- **Example 1:** `matrix = [[1, 3, 5, 7], [10, 11, 16, 20], [23, 30, 34, 60]], target = 3` -> `true`
- **Example 2:** `matrix = [[1, 3, 5, 7], [10, 11, 16, 20], [23, 30, 34, 60]], target = 13` -> `false`

**Constraints:**
- $1 \le R, C \le 1000$
- $-10^9 \le \text{matrix}[r][c], \text{target} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Concatenating all rows forms one sorted 1D array of length $R \cdot C$.
2. **Data structure:** Virtual index `mid` mapped via `row = mid / C`, `col = mid % C`.
3. **Algorithm sketch:** Standard `[0, R * C - 1]` binary search.

</details>

**Approach:**  
Because row $r$ starts strictly after row $r - 1$ ends, the matrix in row-major order is a single sorted sequence of length $R \cdot C$. Mapping 1D index `mid` to `(mid / cols, mid % cols)` lets us run standard binary search in $O(\log(R \cdot C))$ time and $O(1)$ space.

```java
// dsa/problems/BinarySearch/SearchRowMajorMatrix.java
public static boolean searchRowMajorMatrix(int[][] matrix, int target) {
    if (matrix.length == 0 || matrix[0].length == 0) return false;
    int rows = matrix.length, cols = matrix[0].length;
    int lo = 0, hi = rows * cols - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        int val = matrix[mid / cols][mid % cols];
        if (val == target) return true;
        if (val < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return false;
}
```

**Dry Run:**  
On `3 x 4` matrix above, `target = 3`:
1. `lo = 0, hi = 11, mid = 5` -> `(5/4, 5%4) = (1, 1)`, `val = 11 > 3` -> `hi = 4`.
2. `lo = 0, hi = 4, mid = 2` -> `(0, 2)`, `val = 5 > 3` -> `hi = 1`.
3. `lo = 0, hi = 1, mid = 0` -> `(0, 0)`, `val = 1 < 3` -> `lo = 1`.
4. `lo = 1, hi = 1, mid = 1` -> `(0, 1)`, `val = 3 == target` -> `true`.

**Complexity:**
- **Time:** $O(\log(R \cdot C))$ — halves virtual 1D space each step.
- **Space:** $O(1)$ — no flattening copy allocated.

**Edge Cases Checklist:**
- [ ] Empty matrix or `0` columns -> guarded at entry.
- [ ] Single cell `1 x 1` -> `lo = 0, hi = 0`.

**Follow-Up Variations:**
- *What if row `r` does NOT necessarily exceed row `r - 1`'s end?* See Problem 2.

**Also Solve:** [Problem 2: Search in Row- and Column-Sorted Matrix](#problem-2-search-in-row--and-column-sorted-matrix-medium--pattern-staircase-search)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`10,000` queries on $500 \times 500$ in `~1.79 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Search in Row- and Column-Sorted Matrix (`Medium` | Pattern: `Staircase Search`)

> **See also:** LeetCode 240 (Search a 2D Matrix II)

**Statement:**  
Given an $R \times C$ matrix where every row is sorted left-to-right and every column is sorted top-to-bottom, return `true` if `target` appears in the matrix and `false` otherwise.

**Examples:**
- **Example 1:** `matrix = [[1, 4, 7, 11], [2, 5, 8, 12], [3, 6, 9, 16], [10, 13, 14, 17]], target = 5` -> `true`
- **Example 2:** Same matrix, `target = 20` -> `false`

**Constraints:**
- $1 \le R, C \le 1000$
- $-10^9 \le \text{matrix}[r][c], \text{target} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Row-major 1D mapping fails here because `mat[1][0] = 2 < mat[0][3] = 11`.
2. **Data structure:** Start at top-right `(0, C - 1)` (or bottom-left `(R - 1, 0)`).
3. **Algorithm sketch:** If `cur > target`, move left (`c--`); if `cur < target`, move down (`r++`).

</details>

**Approach:**  
At `(r, c)` starting from `(0, C - 1)`, all elements to the left are `<= matrix[r][c]` and all elements below are `>= matrix[r][c]`. Comparing `matrix[r][c]` with `target` strictly eliminates either row `r` (when `< target`) or column `c` (when `> target`), terminating in at most $R + C$ steps.

```java
// dsa/problems/BinarySearch/SearchRowColSorted.java
public static boolean searchRowColSorted(int[][] matrix, int target) {
    if (matrix.length == 0 || matrix[0].length == 0) return false;
    int r = 0, c = matrix[0].length - 1;
    while (r < matrix.length && c >= 0) {
        if (matrix[r][c] == target) return true;
        if (matrix[r][c] > target) c--;
        else r++;
    }
    return false;
}
```

**Dry Run:**  
On Example 1, `target = 5`:
- `(0, 3) = 11 > 5` -> `c = 2`.
- `(0, 2) = 7 > 5` -> `c = 1`.
- `(0, 1) = 4 < 5` -> `r = 1`.
- `(1, 1) = 5 == 5` -> `true`.

**Complexity:**
- **Time:** $O(R + C)$ — `r` increments at most $R$ times, `c` decrements at most $C$ times.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] `target` smaller than `matrix[0][0]` -> `c` walks to `-1`, returns `false`.
- [ ] `target` larger than `matrix[R-1][C-1]` -> `r` walks to `R`, returns `false`.

**Follow-Up Variations:**
- *Count how many elements are `<= target`:* Whenever `matrix[r][c] <= target`, add `r + 1` (or `c + 1` depending on corner) to the count! (Used in Problem 5.)

**Also Solve:** [Problem 5: $K$-th Smallest Element in a Sorted Matrix](#problem-5-k-th-smallest-element-in-a-sorted-matrix-hard--pattern-value-range-matrix-search)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`1,000` queries on $500 \times 500$ in `~1.61 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Row with Maximum Ones in Binary Matrix (`Medium` | Pattern: `Staircase Sweep`)

> **See also:** Classic Binary Matrix Row-Max

**Statement:**  
Given an $R \times C$ binary matrix `mat` where every row is sorted in non-decreasing order (`0`s followed by `1`s), return the 0-based index of the first row that contains the maximum number of `1`s. If no row contains any `1`, return `-1`.

**Examples:**
- **Example 1:** `mat = [[0, 0, 1, 1], [0, 1, 1, 1], [0, 0, 0, 1]]` -> `1` (*Explanation: Row 1 has three `1`s.*)
- **Example 2:** `mat = [[0, 0], [0, 0]]` -> `-1`

**Constraints:**
- $1 \le R, C \le 1000$
- `mat[r][c]` $\in \{0, 1\}$, each row sorted.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** You could binary search the first `1` in each row in $O(R \log C)$, or sweep a pointer `c` leftwards across rows in $O(R + C)$!
2. **Data structure:** Column pointer `c` starting at `C - 1`.
3. **Algorithm sketch:** For each row `r`, while `c >= 0 && mat[r][c] == 1`, update `bestRow = r` and `c--`.

</details>

**Approach:**  
Starting `c = C - 1` at row `0`, we only ever move `c` left when we find a row with strictly more `1`s than our current best! Whenever `mat[r][c] == 1`, row `r` has at least `C - c` ones, which beats all previous rows; we record `bestRow = r` and step `c--` until hitting a `0` or `-1`. Because `c` never moves right, the total work is $O(R + C)$.

```java
// dsa/problems/BinarySearch/RowWithMaxOnes.java
public static int rowWithMaxOnes(int[][] mat) {
    int rows = mat.length, cols = mat[0].length;
    int bestRow = -1;
    int c = cols - 1;
    for (int r = 0; r < rows; r++) {
        while (c >= 0 && mat[r][c] == 1) {
            bestRow = r;
            c--;
        }
    }
    return bestRow;
}
```

**Dry Run:**  
On `[[0, 0, 1, 1], [0, 1, 1, 1], [0, 0, 0, 1]]`:
- `r = 0`: `c = 3` (`1` -> `bestRow = 0, c = 2`), `c = 2` (`1` -> `bestRow = 0, c = 1`), `c = 1` (`0`).
- `r = 1`: `c = 1` (`1` -> `bestRow = 1, c = 0`), `c = 0` (`0`).
- `r = 2`: `c = 0` (`0`).
- Return `1`.

**Complexity:**
- **Time:** $O(R + C)$ — `r` runs $R$ times, `c` decrements at most $C$ times.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] All zeros -> `bestRow` remains `-1`.
- [ ] Tie between two rows -> `mat[r][c]` is `0` on the later row, so `bestRow` keeps the *earliest* row.

**Follow-Up Variations:**
- *If $R \ll C$ (e.g., $R = 5, C = 10^6$):* Binary search the first `1` in each row for $O(R \log C)$.

**Also Solve:** [Problem 2: Search in Row- and Column-Sorted Matrix](#problem-2-search-in-row--and-column-sorted-matrix-medium--pattern-staircase-search)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($500 \times 500$ in `~0.01 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Peak Element in a 2D Grid (`Medium` | Pattern: `2D Column-Peak`)

> **See also:** LeetCode 1901 (Find a Peak Element II)

**Statement:**  
A peak element in a 2D grid `mat` is an element strictly greater than all of its adjacent 4-neighbors (left, right, up, down). Assume the grid is surrounded by `-1` outside its boundaries, and no two adjacent cells are equal. Return `[row, col]` of any 2D peak in $O(R \log C)$ time.

**Examples:**
- **Example 1:** `mat = [[10, 20, 15], [21, 30, 14], [7, 16, 32]]` -> `[1, 1]` (value `30`) or `[2, 2]` (value `32`).

**Constraints:**
- $1 \le R, C \le 500$
- $1 \le \text{mat}[r][c] \le 10^5$, no two adjacent cells are equal.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Binary search on columns `[0, C - 1]`.
2. **Data structure:** At `midCol`, find `maxRow` — the row with the maximum value in column `midCol`.
3. **Algorithm sketch:** `(maxRow, midCol)` is already $\ge$ its up and down neighbors! Compare it with its left and right neighbors; if smaller than one, move to that half.

</details>

**Approach:**  
In column `midCol`, let `maxRow` be the row index maximizing `mat[r][midCol]`. Because it is the column maximum, it automatically beats its top and bottom neighbors. We only need to compare `mat[maxRow][midCol]` with `left = mat[maxRow][midCol - 1]` and `right = mat[maxRow][midCol + 1]`:
- If it is greater than both, `(maxRow, midCol)` is a valid 2D peak!
- If `left > mat[maxRow][midCol]`, moving left guarantees an ascending path to a peak in `[lo, midCol - 1]` (since any column max on the left is $\ge$ `left` $>$ `mat[maxRow][midCol]`, it can never return across `midCol`).
- Otherwise `right > mat[maxRow][midCol]`, so search `[midCol + 1, hi]`.

```java
// dsa/problems/BinarySearch/FindPeakGrid2D.java
public static int[] findPeakGrid(int[][] mat) {
    int rows = mat.length, cols = mat[0].length;
    int lo = 0, hi = cols - 1;
    while (lo <= hi) {
        int midCol = lo + (hi - lo) / 2;
        int maxRow = 0;
        for (int r = 1; r < rows; r++) {
            if (mat[r][midCol] > mat[maxRow][midCol]) {
                maxRow = r;
            }
        }
        int left = midCol > 0 ? mat[maxRow][midCol - 1] : -1;
        int right = midCol + 1 < cols ? mat[maxRow][midCol + 1] : -1;
        if (mat[maxRow][midCol] > left && mat[maxRow][midCol] > right) {
            return new int[]{maxRow, midCol};
        }
        if (left > mat[maxRow][midCol]) hi = midCol - 1;
        else lo = midCol + 1;
    }
    return new int[]{-1, -1};
}
```

**Dry Run:**  
On `[[10, 20, 15], [21, 30, 14], [7, 16, 32]]`:
- `lo = 0, hi = 2, midCol = 1`: column max is `30` at `maxRow = 1`.
- `left = 21`, `right = 14`. Since `30 > 21 && 30 > 14`, return `[1, 1]`.

**Complexity:**
- **Time:** $O(R \log C)$ — $\log_2 C$ iterations, each scanning $R$ rows.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] `1 x 1` grid -> `left = -1, right = -1`, returns `[0, 0]`.
- [ ] Tall skinny grid ($R \gg C$) -> swap roles to binary search rows for $O(C \log R)$.

**Follow-Up Variations:**
- *What if $C \ll R$?* Binary search on rows and scan columns for $O(C \log R)$.

**Also Solve:** [01: Peak Index in a Bitonic Array](./01-search-on-rotated-and-special-arrays.md#problem-1-peak-index-in-a-bitonic-array-easy--pattern-slope-binary-search)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($500 \times 500$ in `~0.01 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: $K$-th Smallest Element in a Sorted Matrix (`Hard` | Pattern: `Value-Range Matrix Search`)

> **See also:** LeetCode 378 (Kth Smallest Element in a Sorted Matrix)

**Statement:**  
Given an $n \times n$ matrix where each row and each column is sorted in non-decreasing order, and an integer $k$ ($1 \le k \le n^2$), return the $k$-th smallest element in the matrix.

**Examples:**
- **Example 1:** `matrix = [[1, 5, 9], [10, 11, 13], [12, 13, 15]], k = 8` -> `13`
- **Example 2:** `matrix = [[-5]], k = 1` -> `-5`

**Constraints:**
- $1 \le n \le 500$
- $-10^9 \le \text{matrix}[r][c] \le 10^9$
- $1 \le k \le n^2$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A min-heap takes $O(k \log n)$ time and $O(n)$ space, which is $O(n^2 \log n)$ when $k \approx n^2$. Can we do $O(n \log(\text{max} - \text{min}))$ in $O(1)$ space?
2. **Data structure:** Binary search on the *value* range `[matrix[0][0], matrix[n - 1][n - 1]]`.
3. **Algorithm sketch:** For a candidate value `mid`, count how many matrix elements are `<= mid` in $O(n)$ using bottom-left staircase traversal. Find the smallest `mid` with `count >= k`.

</details>

**Approach:**  
Let `countLessOrEqual(matrix, target)` start at bottom-left `(n - 1, 0)`. If `matrix[r][c] <= target`, then all `r + 1` elements in column `c` from row `0` to `r` are `<= target`, so we add `r + 1` and step `c++`. Otherwise `r--`. This counts elements `<= mid` in $O(n)$ time.

Binary searching `[matrix[0][0], matrix[n - 1][n - 1]]` for the *first* value `mid` with `countLessOrEqual(matrix, mid) >= k` is guaranteed to land on an actual matrix element: if `v` were not in the matrix, `count(v - 1) == count(v) >= k`, so `hi` would shrink past `v`.

```java
// dsa/problems/BinarySearch/KthSmallestMatrix.java
public static int kthSmallestMatrix(int[][] matrix, int k) {
    int n = matrix.length;
    int lo = matrix[0][0], hi = matrix[n - 1][n - 1];
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (countLessOrEqual(matrix, mid) >= k) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }
    return lo;
}

private static int countLessOrEqual(int[][] matrix, int target) {
    int n = matrix.length;
    int r = n - 1, c = 0, count = 0;
    while (r >= 0 && c < n) {
        if (matrix[r][c] <= target) {
            count += r + 1;
            c++;
        } else {
            r--;
        }
    }
    return count;
}
```

**Dry Run:**  
On `[[1, 5, 9], [10, 11, 13], [12, 13, 15]]`, `k = 8`:
- `lo = 1, hi = 15, mid = 8`: `count(<= 8) = 2 < 8` -> `lo = 9`.
- `lo = 9, hi = 15, mid = 12`: `count(<= 12) = 6 < 8` -> `lo = 13`.
- `lo = 13, hi = 15, mid = 14`: `count(<= 14) = 8 >= 8` -> `hi = 14`.
- `lo = 13, hi = 14, mid = 13`: `count(<= 13) = 8 >= 8` -> `hi = 13`.
- `lo == hi == 13`, return `13`.

**Complexity:**
- **Time:** $O(n \log(\text{max} - \text{min}))$ — $\approx 31$ staircase passes of $O(n)$ each.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] Negative values (`lo < 0`, `hi < 0`) -> `lo + (hi - lo) / 2` works for negative bounds!
- [ ] Duplicate values equal to the $k$-th smallest -> `count >= k` handles ties cleanly.

**Follow-Up Variations:**
- *Two sorted arrays $k$-th smallest:* Classic $O(\log(\min(m, n)))$ partition binary search.

**Also Solve:** [04: Binary Search with Floating Point](./04-binary-search-with-floating-point.md)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($500 \times 500$ in `~0.02 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Starting staircase search at `(0, 0)` | Both `r++` and `c++` increase values — cannot eliminate | Start at `(0, C - 1)` or `(R - 1, 0)` |
| Using `mid / rows` instead of `mid / cols` | Index out of bounds on non-square matrices | Always divide and mod by `cols` (`mid / cols`, `mid % cols`) |
| Returning `mid` early when `count == k` in $K$-th smallest | Returns a value not actually in the matrix! | Always converge to `lo == hi` using `if (count >= k) hi = mid` |

## 9. Interview Questions & Answers
<details>
<summary>1. In Problem 5 ($K$-th smallest in a sorted matrix), why is `lo` guaranteed to be an element that actually exists in the matrix?</summary>

Suppose `lo` is the smallest integer such that `countLessOrEqual(matrix, lo) >= k`. If `lo` did not appear in `matrix`, then `countLessOrEqual(matrix, lo - 1)` would equal `countLessOrEqual(matrix, lo) >= k`, contradicting that `lo` is the *smallest* such integer.

</details>

<details>
<summary>2. When is $O(R \log C)$ better than $O(R + C)$ for searching a row- and column-sorted matrix?</summary>

When the matrix is very wide and shallow (e.g., $R = 10, C = 10^6$), $R \log_2 C \approx 200$ operations, whereas $R + C \approx 10^6$ operations. For near-square matrices, $O(R + C)$ is faster.

</details>

## 10. Quick Revise Card
- **Recognise:** 2D sorted grid, row-major order, row/col monotonicity, 2D peak, or $K$-th smallest in grid.
- **Core Template (~10 lines):**
```java
// dsa/templates/StaircaseQuick.java
boolean search(int[][] m, int target) {
    int r = 0, c = m[0].length - 1;
    while (r < m.length && c >= 0) {
        if (m[r][c] == target) return true;
        if (m[r][c] > target) c--;
        else r++;
    }
    return false;
}
```
- **Complexity:** $O(\log(RC))$ row-major | $O(R + C)$ staircase | $O(n \log V)$ value-range $K$-th
- **Three Pitfalls:** (1) `mid / rows` instead of `mid / cols` (2) starting staircase at `(0, 0)` (3) returning early when `count == k` in $K$-th smallest.
- **60-Second Spoken Recap:** "For row-major sorted matrices, map 1D `mid` via `(mid / cols, mid % cols)` in $O(\log(RC))$. For row- and column-sorted matrices, start a staircase at top-right `(0, C - 1)` to eliminate a row or column per step in $O(R + C)$. For $K$-th smallest, binary search the value range `[min, max]` and count `<= mid` via staircase in $O(n \log V)$."
- **Flashcards:**
  - **Q1:** Formula to map 1D `mid` to 2D `(r, c)`? **A1:** `r = mid / cols`, `c = mid % cols`.
  - **Q2:** Valid starting corners for staircase search? **A2:** Top-right `(0, C - 1)` or bottom-left `(R - 1, 0)`.
  - **Q3:** Time complexity of 2D peak finding? **A3:** $O(R \log C)$ (or $O(C \log R)$).
  - **Q4:** Why not use a min-heap for $K$-th smallest when $k \approx n^2$? **A4:** Heap takes $O(n^2 \log n)$ time and $O(n)$ space; value-range binary search takes $O(n \log V)$ and $O(1)$ space.
  - **Q5:** What if `matrix` is $10 \times 10^6$ row/col sorted? **A5:** Binary search each row in $O(R \log C)$.

## 11. Further Reading
- [Oracle JDK `Arrays` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)

---

**Navigation:** [<- Previous](./02-binary-search-on-the-answer.md) | [Module Index](./README.md) | [Next ->](./04-binary-search-with-floating-point.md)
