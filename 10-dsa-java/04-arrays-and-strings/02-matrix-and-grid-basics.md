# Matrix & Grid Basics

> Two-dimensional arrays (`int[][]`) model grids, images, and tables; coordinate transforms (transpose + reverse), shrinking four-boundary loops, first-row/col flag encoding, and saddle-point staircase walks solve most grid traversal and search problems in $O(1)$ auxiliary space.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [Array Fundamentals](./00-array-fundamentals-and-in-place-techniques.md) |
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
- **Definition:** Matrix/grid problems operate on $m \times n$ 2D arrays using index geometry (rotations, spirals, diagonals), in-place state encoding, or monotonic row/column elimination.
- **Problem-Statement Signals:**
  - *"Rotate matrix 90 degrees in-place"* -> transpose across main diagonal (`r < c`), then reverse each row (clockwise) or each column (counter-clockwise).
  - *"Spiral order"* -> maintain `top`, `bottom`, `left`, `right` boundaries and shrink after each edge.
  - *"Set row/col to zero in $O(1)$ space"* -> repurpose row `0` and column `0` as boolean marker arrays, plus two booleans for row `0` / col `0` themselves.
  - *"Rows and columns are sorted"* -> start at top-right `(0, n - 1)` or bottom-left `(m - 1, 0)` to eliminate one row or column per comparison.

## 2. Core Idea & Intuition
In Java, `int[][] matrix` is an **array of row references** (`matrix[r]` is a separate `int[]`), so row-major traversal (`for r ... for c ... matrix[r][c]`) is cache-friendly while column-major traversal jumps across row objects.

For 90° clockwise rotation of an $n \times n$ matrix, `(r, c) -> (c, n - 1 - r)` factors cleanly into two in-place involutions:
```text
Original       Transpose (r <-> c)     Reverse each row
1 2 3          1 4 7                   7 4 1
4 5 6    -->   2 5 8             -->   8 5 2
7 8 9          3 6 9                   9 6 3
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[][]` | 2D grid (`m` rows, `n` cols) | $O(1)$ cell access | `matrix.length` is rows; `matrix[0].length` is cols (check `matrix.length == 0` first) |
| `Arrays.deepEquals(a, b)` | Compare 2D arrays in tests | $O(mn)$ | `Arrays.equals` only compares row references! |
| `int[] dr, dc` | 4/8-direction offsets | $O(1)$ | Useful for BFS/DFS; boundary-shrinking is cleaner for spirals |

## 4. The Template(s)
```java
// dsa/templates/MatrixTemplates.java
import java.util.ArrayList;
import java.util.List;

public final class MatrixTemplates {
    // 1. 90-degree clockwise rotation in-place (n x n)
    public static void rotate90Clockwise(int[][] m) {
        int n = m.length;
        for (int r = 0; r < n; r++) {
            for (int c = r + 1; c < n; c++) {
                int tmp = m[r][c];
                m[r][c] = m[c][r];
                m[c][r] = tmp;
            }
        }
        for (int r = 0; r < n; r++) {
            int l = 0, rgt = n - 1;
            while (l < rgt) {
                int tmp = m[r][l];
                m[r][l] = m[r][rgt];
                m[r][rgt] = tmp;
                l++;
                rgt--;
            }
        }
    }

    // 2. Four-boundary spiral traversal (m x n)
    public static List<Integer> spiralOrder(int[][] m) {
        List<Integer> res = new ArrayList<>();
        if (m.length == 0 || m[0].length == 0) return res;
        int top = 0, bottom = m.length - 1, left = 0, right = m[0].length - 1;
        while (top <= bottom && left <= right) {
            for (int c = left; c <= right; c++) res.add(m[top][c]);
            top++;
            for (int r = top; r <= bottom; r++) res.add(m[r][right]);
            right--;
            if (top <= bottom) {
                for (int c = right; c >= left; c--) res.add(m[bottom][c]);
                bottom--;
            }
            if (left <= right) {
                for (int r = bottom; r >= top; r--) res.add(m[r][left]);
                left++;
            }
        }
        return res;
    }
}
```

## 5. Variations & How the Template Changes
- **90° Counter-Clockwise:** Reverse each row first, then transpose (or transpose, then reverse each column).
- **180° Rotation:** Reverse the order of rows, then reverse each row.
- **Anti-Diagonal Grouping:** Every cell `(r, c)` belongs to anti-diagonal `d = r + c` (`0 <= d <= m + n - 2`); main diagonals have constant `r - c`.

## 6. Complexity Analysis
| Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **In-Place Rotation / Zeroes** | $O(mn)$ | $O(1)$ | Every cell touched a constant number of times |
| **Spiral / Diagonal Walk** | $O(mn)$ | $O(1)$ aux | $O(mn)$ for output list/array |
| **Staircase Search** | $O(m + n)$ | $O(1)$ | Eliminates 1 row or 1 col per step |

## 7. Practice Problems

### Problem 1: Boundary-Layer Matrix Transpose & 90° Clockwise Rotation (`Easy` | Pattern: `Transpose + Row Reversal`)

> **See also:** LeetCode 48 (Rotate Image)

**Statement:**  
Given an $n \times n$ integer matrix `matrix`, rotate it by 90 degrees clockwise in-place without allocating another 2D matrix.

**Examples:**
- **Example 1:** `[[1,2,3],[4,5,6],[7,8,9]]` -> `[[7,4,1],[8,5,2],[9,6,3]]`
- **Example 2:** `[[5,1,9,11],[2,4,8,10],[13,3,6,7],[15,14,12,16]]` -> `[[15,13,2,5],[14,3,4,1],[12,6,8,9],[16,7,10,11]]`

**Constraints:**
- $1 \le n \le 500$
- $-10^9 \le \text{matrix}[r][c] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Element `(r, c)` moves to `(c, n - 1 - r)`.
2. **Data structure:** In-place 2D array.
3. **Algorithm sketch:** Step 1: swap `matrix[r][c]` with `matrix[c][r]` for `c > r`. Step 2: reverse each row.

</details>

**Approach:**  
A naive solution allocates an $n \times n$ copy (`res[c][n - 1 - r] = matrix[r][c]`), using $O(n^2)$ extra space. Transposing across the main diagonal (`c > r`, so each pair is swapped once, not twice!) maps `(r, c)` to `(c, r)`. Reversing each row then maps `(c, r)` to `(c, n - 1 - r)`, achieving the exact 90° clockwise rotation in $O(1)$ space.

```java
// dsa/problems/ArraysAndStrings/RotateMatrix90.java
public void rotate90Clockwise(int[][] matrix) {
    int n = matrix.length;
    for (int r = 0; r < n; r++) {
        for (int c = r + 1; c < n; c++) {
            int tmp = matrix[r][c];
            matrix[r][c] = matrix[c][r];
            matrix[c][r] = tmp;
        }
    }
    for (int r = 0; r < n; r++) {
        int left = 0, right = n - 1;
        while (left < right) {
            int tmp = matrix[r][left];
            matrix[r][left] = matrix[r][right];
            matrix[r][right] = tmp;
            left++;
            right--;
        }
    }
}
```

**Dry Run:**  
On `[[1, 2], [3, 4]]`:
- Transpose (`r = 0, c = 1`): swap `2` and `3` -> `[[1, 3], [2, 4]]`.
- Reverse row `0` -> `[3, 1]`; reverse row `1` -> `[4, 2]`. Result: `[[3, 1], [4, 2]]`.

**Complexity:**
- **Time:** $O(n^2)$ — each cell is swapped at most twice.
- **Space:** $O(1)$ — in-place.

**Edge Cases Checklist:**
- [ ] $1 \times 1$ matrix (loops do zero swaps)
- [ ] Inner loop starts at `c = r + 1` (starting at `0` would swap twice and undo the transpose!)

**Follow-Up Variations:**
- *Counter-clockwise 90°:* Reverse each row first, then transpose.

**Also Solve:** [Spiral Traversal of Rectangular Matrix](#problem-2-spiral-traversal-of-rectangular-matrix-medium--pattern-four-boundary-shrinking)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~3.29 ms` for $500 \times 500$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Spiral Traversal of Rectangular Matrix (`Medium` | Pattern: `Four-Boundary Shrinking`)

> **See also:** LeetCode 54 (Spiral Matrix)

**Statement:**  
Given an $m \times n$ integer matrix `matrix`, return all elements of the matrix in clockwise spiral order starting from `(0, 0)`.

**Examples:**
- **Example 1:** `[[1,2,3],[4,5,6],[7,8,9]]` -> `[1, 2, 3, 6, 9, 8, 7, 4, 5]`
- **Example 2:** `[[1,2,3,4],[5,6,7,8],[9,10,11,12]]` -> `[1, 2, 3, 4, 8, 12, 11, 10, 9, 5, 6, 7]`

**Constraints:**
- $1 \le m, n \le 500$
- $-10^9 \le \text{matrix}[r][c] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Peel the outer rectangular ring one edge at a time.
2. **Data structure:** Four integer bounds: `top`, `bottom`, `left`, `right`.
3. **Algorithm sketch:** Walk top row (`top++`), right col (`right--`), then *only if `top <= bottom`* walk bottom row (`bottom--`), and *only if `left <= right`* walk left col (`left++`).

</details>

**Approach:**  
A direction-vector simulation with `boolean[][] visited` uses $O(mn)$ extra space. Maintaining four shrinking boundaries `top`, `bottom`, `left`, `right` uses $O(1)$ auxiliary space. The crucial detail for non-square matrices is checking `if (top <= bottom)` before the bottom-row pass and `if (left <= right)` before the left-column pass, preventing duplicate reads on single-row or single-column inner cores.

```java
// dsa/problems/ArraysAndStrings/SpiralTraversal.java
public List<Integer> spiralOrder(int[][] matrix) {
    List<Integer> res = new ArrayList<>();
    if (matrix.length == 0 || matrix[0].length == 0) {
        return res;
    }
    int top = 0, bottom = matrix.length - 1;
    int left = 0, right = matrix[0].length - 1;
    while (top <= bottom && left <= right) {
        for (int c = left; c <= right; c++) {
            res.add(matrix[top][c]);
        }
        top++;
        for (int r = top; r <= bottom; r++) {
            res.add(matrix[r][right]);
        }
        right--;
        if (top <= bottom) {
            for (int c = right; c >= left; c--) {
                res.add(matrix[bottom][c]);
            }
            bottom--;
        }
        if (left <= right) {
            for (int r = bottom; r >= top; r--) {
                res.add(matrix[r][left]);
            }
            left++;
        }
    }
    return res;
}
```

**Dry Run:**  
On `[[1, 2, 3], [4, 5, 6]]` (`2 x 3`):
- `top=0, bottom=1, left=0, right=2`:
  - Top row: `1, 2, 3`; `top = 1`.
  - Right col: `6`; `right = 1`.
  - `top <= bottom` (`1 <= 1`): bottom row `5, 4`; `bottom = 0`.
  - `left <= right` (`0 <= 1`), but `bottom < top` (`0 < 1`): left-col loop runs 0 times; `left = 1`.
- Loop ends (`top > bottom`), returns `[1, 2, 3, 6, 5, 4]`.

**Complexity:**
- **Time:** $O(mn)$ — every cell is added once.
- **Space:** $O(1)$ auxiliary (excluding the output `List<Integer>`).

**Edge Cases Checklist:**
- [ ] $1 \times n$ single row and $m \times 1$ single column
- [ ] $1 \times 1$ matrix
- [ ] Empty matrix

**Follow-Up Variations:**
- *Generate spiral matrix $1..n^2$:* Replace `res.add(matrix[r][c])` with `matrix[r][c] = val++`.

**Also Solve:** [Diagonal Zig-Zag Traversal](#problem-5-diagonal-zig-zag-traversal-hard--pattern-parity-alternating-diagonal-walk)

**Verified:** Unit tests (`1` case) + randomized visited-oracle stress test (`2,000` cases, seed `42`) + max-constraint timing (`~4.54 ms` for $500 \times 500$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: In-Place Zero-Propagation Matrix (`Medium` | Pattern: `First-Row/Col Marker Flags`)

> **See also:** LeetCode 73 (Set Matrix Zeroes)

**Statement:**  
Given an $m \times n$ integer matrix `matrix`, if any entry `matrix[r][c]` is `0`, set every cell in row `r` and column `c` to `0`. Perform this update in-place using $O(1)$ extra space.

**Examples:**
- **Example 1:** `[[1,1,1],[1,0,1],[1,1,1]]` -> `[[1,0,1],[0,0,0],[1,0,1]]`
- **Example 2:** `[[0,1,2,0],[3,4,5,2],[1,3,1,5]]` -> `[[0,0,0,0],[0,4,5,0],[0,3,1,0]]`

**Constraints:**
- $1 \le m, n \le 500$
- $-2^{31} \le \text{matrix}[r][c] \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Using `boolean[] rowZero` and `boolean[] colZero` takes $O(m + n)$ space; can we store those flags inside `matrix` itself?
2. **Data structure:** Row `0` and column `0` act as the marker arrays, plus two booleans `firstRowZero` and `firstColZero`.
3. **Algorithm sketch:** Record whether row `0` or col `0` originally had a `0`. Scan `(1..m-1, 1..n-1)` and mark `matrix[r][0] = 0`, `matrix[0][c] = 0`. Zero out inner cells from markers, then zero row `0` and col `0` if their flags are true.

</details>

**Approach:**  
Sentinel values like `-1` or `Integer.MIN_VALUE` fail because any `int` can legitimately appear in `matrix`. Instead, row `0` and column `0` serve as the `O(1)`-space marker arrays for rows `1..m-1` and columns `1..n-1`, while two boolean flags (`firstRowZero`, `firstColZero`) preserve whether row `0` or column `0` itself originally contained a zero.

```java
// dsa/problems/ArraysAndStrings/SetMatrixZeroes.java
public void setZeroes(int[][] matrix) {
    int m = matrix.length, n = matrix[0].length;
    boolean firstRowZero = false, firstColZero = false;
    for (int c = 0; c < n; c++) {
        if (matrix[0][c] == 0) {
            firstRowZero = true;
            break;
        }
    }
    for (int r = 0; r < m; r++) {
        if (matrix[r][0] == 0) {
            firstColZero = true;
            break;
        }
    }
    for (int r = 1; r < m; r++) {
        for (int c = 1; c < n; c++) {
            if (matrix[r][c] == 0) {
                matrix[r][0] = 0;
                matrix[0][c] = 0;
            }
        }
    }
    for (int r = 1; r < m; r++) {
        for (int c = 1; c < n; c++) {
            if (matrix[r][0] == 0 || matrix[0][c] == 0) {
                matrix[r][c] = 0;
            }
        }
    }
    if (firstRowZero) {
        for (int c = 0; c < n; c++) {
            matrix[0][c] = 0;
        }
    }
    if (firstColZero) {
        for (int r = 0; r < m; r++) {
            matrix[r][0] = 0;
        }
    }
}
```

**Dry Run:**  
On `[[1, 1, 1], [1, 0, 1], [1, 1, 1]]`:
- `firstRowZero = false`, `firstColZero = false`.
- Inner cell `(1, 1) == 0` -> sets `matrix[1][0] = 0` and `matrix[0][1] = 0`.
- Inner fill: `(1, 1), (1, 2), (2, 1)` see a `0` marker -> become `0`.
- Row `0` and col `0` flags are `false`, so `(0, 0), (0, 2), (2, 0)` stay `1`. Result: `[[1, 0, 1], [0, 0, 0], [1, 0, 1]]`.

**Complexity:**
- **Time:** $O(mn)$ — two passes over the matrix.
- **Space:** $O(1)$ — two boolean flags.

**Edge Cases Checklist:**
- [ ] `matrix[0][0] == 0` (sets both `firstRowZero` and `firstColZero`)
- [ ] $1 \times n$ or $m \times 1$ matrix
- [ ] No zeros at all

**Follow-Up Variations:**
- *Game of Life in-place:* Encode `(old, new)` states in 2 bits (`0, 1, 2, 3`), then right-shift `>> 1`.

**Also Solve:** [In-Place Zero Packing](./00-array-fundamentals-and-in-place-techniques.md#problem-1-in-place-zero-packing-easy--pattern-write-pointer-compaction)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.95 ms` for $500 \times 500$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Staircase Search in Row-and-Column-Sorted Matrix (`Medium` | Pattern: `Top-Right Saddle Search`)

> **See also:** LeetCode 240 (Search a 2D Matrix II)

**Statement:**  
Given an $m \times n$ integer matrix `matrix` where every row is sorted non-decreasingly left-to-right and every column is sorted non-decreasingly top-to-bottom, return `true` if `target` exists in `matrix` and `false` otherwise.

**Examples:**
- **Example 1:** `matrix = [[1,4,7,11],[2,5,8,12],[3,6,9,16],[10,13,14,17]]`, `target = 5` -> `true`
- **Example 2:** Same matrix, `target = 15` -> `false`

**Constraints:**
- $1 \le m, n \le 10^3$
- $-10^9 \le \text{matrix}[r][c], \text{target} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** From top-left `(0, 0)`, both right and down are larger (ambiguous). Which corner has one smaller neighbor and one larger neighbor?
2. **Data structure:** Two pointers `(r, c)` starting at `(0, n - 1)`.
3. **Algorithm sketch:** If `matrix[r][c] > target`, column `c` below `r` is also `> target`, so `c--`. If `matrix[r][c] < target`, row `r` left of `c` is also `< target`, so `r++`.

</details>

**Approach:**  
Binary searching each row takes $O(m \log n)$. Starting at the top-right corner `(0, n - 1)` exploits the saddle property: everything to the left is $\le$ `matrix[r][c]` and everything below is $\ge$ `matrix[r][c]`. Each comparison eliminates an entire row or column, finishing in at most $m + n$ steps.

```java
// dsa/problems/ArraysAndStrings/StaircaseSearch.java
public boolean searchSortedMatrix(int[][] matrix, int target) {
    int m = matrix.length, n = matrix[0].length;
    int r = 0, c = n - 1;
    while (r < m && c >= 0) {
        int val = matrix[r][c];
        if (val == target) {
            return true;
        }
        if (val > target) {
            c--;
        } else {
            r++;
        }
    }
    return false;
}
```

**Dry Run:**  
Searching `target = 5` in `[[1,4,7,11],[2,5,8,12],[3,6,9,16],[10,13,14,17]]`:
- `(0, 3) = 11 > 5` -> `c = 2`.
- `(0, 2) = 7 > 5` -> `c = 1`.
- `(0, 1) = 4 < 5` -> `r = 1`.
- `(1, 1) = 5 == 5` -> returns `true`.

**Complexity:**
- **Time:** $O(m + n)$ — `r` increments at most `m` times and `c` decrements at most `n` times.
- **Space:** $O(1)$ — two index variables.

**Edge Cases Checklist:**
- [ ] `target` smaller than `matrix[0][0]` or larger than `matrix[m-1][n-1]`
- [ ] $1 \times 1$ matrix
- [ ] Duplicate values along rows/columns

**Follow-Up Variations:**
- *Strictly row-major sorted matrix (`matrix[r][0] > matrix[r-1][n-1]`):* Treat as a single flattened array of length $mn$ and binary search in $O(\log(mn))$.

**Also Solve:** [Spiral Traversal of Rectangular Matrix](#problem-2-spiral-traversal-of-rectangular-matrix-medium--pattern-four-boundary-shrinking)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.04 ms` for $1000 \times 1000$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Diagonal Zig-Zag Traversal (`Hard` | Pattern: `Parity-Alternating Diagonal Walk`)

> **See also:** LeetCode 498 (Diagonal Traverse)

**Statement:**  
Given an $m \times n$ integer matrix `matrix`, return an `int[]` of all elements visited along anti-diagonals (`r + c = d`), alternating direction: even `d` travels up-right (`r--, c++`), and odd `d` travels down-left (`r++, c--`).

**Examples:**
- **Example 1:** `[[1,2,3],[4,5,6],[7,8,9]]` -> `[1, 2, 4, 7, 5, 3, 6, 8, 9]`
- **Example 2:** `[[1,2],[3,4]]` -> `[1, 2, 3, 4]`

**Constraints:**
- $1 \le m, n \le 500$
- $-10^9 \le \text{matrix}[r][c] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Direction depends on `(r + c) & 1`, and boundary hits turn the walk onto the next diagonal.
2. **Data structure:** Direct `(r, c)` simulation writing into `int[m * n]`.
3. **Algorithm sketch:** When moving up-right, check `c == n - 1` *before* `r == 0` (at top-right corner, you must go down `r++`, not right!). Symmetrically, when moving down-left, check `r == m - 1` *before* `c == 0`.

</details>

**Approach:**  
Grouping elements into `m + n - 1` lists by `r + c` and reversing even diagonals uses $O(mn)$ extra space. Direct simulation walks `(r, c)` in $O(1)$ auxiliary space. The corner-case order is critical: at `(0, n - 1)` while moving up-right, both `r == 0` and `c == n - 1` are true; checking `c == n - 1` first moves down (`r++`) instead of stepping out of bounds (`c++`). Similarly, at `(m - 1, 0)` while moving down-left, checking `r == m - 1` first moves right (`c++`).

```java
// dsa/problems/ArraysAndStrings/DiagonalZigZag.java
public int[] diagonalZigZag(int[][] matrix) {
    int m = matrix.length, n = matrix[0].length;
    int[] res = new int[m * n];
    int r = 0, c = 0;
    for (int idx = 0; idx < res.length; idx++) {
        res[idx] = matrix[r][c];
        if (((r + c) & 1) == 0) { // up-right
            if (c == n - 1) {
                r++;
            } else if (r == 0) {
                c++;
            } else {
                r--;
                c++;
            }
        } else { // down-left
            if (r == m - 1) {
                c++;
            } else if (c == 0) {
                r++;
            } else {
                r++;
                c--;
            }
        }
    }
    return res;
}
```

**Dry Run:**  
On `[[1, 2, 3], [4, 5, 6], [7, 8, 9]]`:
- `(0,0)=1` (even, `r==0`) -> `c=1`.
- `(0,1)=2` (odd, `c!=0, r!=2`) -> `(1,0)=4` (odd, `c==0`) -> `r=2`.
- `(2,0)=7` (even) -> `(1,1)=5` -> `(0,2)=3` (even, `c==n-1`) -> `r=1`.
- `(1,2)=6` (odd) -> `(2,1)=8` (odd, `r==m-1`) -> `c=2`.
- `(2,2)=9`. Result: `[1, 2, 4, 7, 5, 3, 6, 8, 9]`.

**Complexity:**
- **Time:** $O(mn)$ — visits every cell once.
- **Space:** $O(1)$ auxiliary (excluding output `int[m * n]`).

**Edge Cases Checklist:**
- [ ] Top-right corner `(0, n - 1)` and bottom-left corner `(m - 1, 0)`
- [ ] $1 \times n$ and $m \times 1$ matrices
- [ ] Rectangular ($m \neq n$) matrices

**Follow-Up Variations:**
- *Return diagonals as `List<List<Integer>>` without zig-zag:* Group by `r + c` using `ArrayList` buckets.

**Also Solve:** [Spiral Traversal of Rectangular Matrix](#problem-2-spiral-traversal-of-rectangular-matrix-medium--pattern-four-boundary-shrinking)

**Verified:** Unit tests (`1` case) + randomized bucket-oracle stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.85 ms` for $500 \times 500$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Transposing with `c = 0` instead of `c = r + 1` | Swaps each pair twice, leaving matrix unchanged | Loop `c = r + 1 .. n - 1` |
| Missing `if (top <= bottom)` in spiral | Re-reads middle row/col on non-square matrices | Guard bottom and left passes |
| Checking `r == 0` before `c == n - 1` in zig-zag | `ArrayIndexOutOfBoundsException` at top-right corner | Always check `c == n - 1` first (and `r == m - 1` first when going down-left) |
| Using `Arrays.equals` on `int[][]` | Compares row object references, returns `false` | Use `Arrays.deepEquals` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is row-major traversal faster than column-major traversal in Java?</summary>

Each row `matrix[r]` is a contiguous `int[]` on the heap. Iterating across `c` reads sequential addresses within the same CPU cache line, whereas iterating across `r` at fixed `c` dereferences a different `int[]` object on every step, causing cache misses.

</details>

<details>
<summary>2. How can you search an $m \times n$ row-and-column-sorted matrix if $m \ll n$?</summary>

Staircase search is $O(m + n)$. If $m \ll n$ (e.g., $m = 5, n = 10^6$), binary searching each of the $m$ rows takes $O(m \log n)$, which is asymptotically faster than $O(m + n)$.

</details>

## 10. Quick Revise Card
- **Recognise:** 2D rotation, spiral/diagonal walk, in-place row/col zeroing, or sorted row+col search.
- **Core Template (~10 lines):**
```java
// dsa/templates/QuickStaircase.java
int r = 0, c = matrix[0].length - 1;
while (r < matrix.length && c >= 0) {
    if (matrix[r][c] == target) return true;
    if (matrix[r][c] > target) c--;
    else r++;
}
```
- **Complexity:** Time $O(mn)$ for full-grid ops, $O(m + n)$ for staircase search | Space $O(1)$
- **Three Pitfalls:** (1) Transpose `c = 0` double-swap. (2) Un-guarded spiral return legs. (3) Corner check order in diagonal zig-zag.
- **60-Second Spoken Recap:** "Rotate clockwise by transposing (`c > r`) then reversing rows; shrink four boundaries with `top <= bottom` and `left <= right` guards for spirals; use row 0 and col 0 plus two booleans for $O(1)$-space zero propagation; and start at `(0, n - 1)` for $O(m + n)$ sorted-matrix search."
- **Flashcards:**
  - **Q1:** How do you rotate 90° counter-clockwise in-place? **A1:** Reverse each row, then transpose (or transpose, then reverse columns).
  - **Q2:** Why do we need `firstRowZero` and `firstColZero` in `setZeroes`? **A2:** Because `matrix[0][0]` cannot independently distinguish row 0 from col 0.
  - **Q3:** Which two corners work as starting points for staircase search? **A3:** Top-right `(0, n - 1)` and bottom-left `(m - 1, 0)`.
  - **Q4:** What is the invariant for an anti-diagonal in an $m \times n$ grid? **A4:** `r + c` is constant along each anti-diagonal.
  - **Q5:** Why use `Arrays.deepEquals` for `int[][]`? **A5:** `Arrays.equals` compares `int[]` references rather than element contents.

## 11. Further Reading
- [Java Arrays API (JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)

---

**Navigation:** [<- Previous](./01-string-manipulation.md) | [Module Index](./README.md) | [Next ->](./03-kadane-and-subarray-problems.md)
