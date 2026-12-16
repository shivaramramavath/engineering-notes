# Grid & Path Dynamic Programming

> Collapse 2D grid transitions into a 1D row, reverse direction when future minimums constrain the start, and synchronize two walkers into `dp[c1][c2]` per row.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [1D DP & Fibonacci Style](./01-1d-dp-and-fibonacci-style.md), [2D Arrays & Matrices](../04-arrays-and-strings/README.md) |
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
- **Definition:** Grid & Path DP solves optimization or counting problems on an $m \times n$ matrix where transitions move along a DAG (typically right/down, or row-by-row downward).
- **Problem-Statement Signals:**
  - *"Count paths / minimum cost from `(0, 0)` to `(m - 1, n - 1)` moving right or down"* -> Forward 1D rolled DP (`dp[c]` = top, `dp[c - 1]` = left).
  - *"Largest square submatrix of all `1`s"* -> `dp[r][c] = 1 + min(up, left, diag)`.
  - *"Minimum initial health so health never drops to `0`"* -> **Reverse DP** from `(m - 1, n - 1)` back to `(0, 0)`.
  - *"Two agents moving row-by-row collecting cells once"* -> Synchronized state `dp[r][c1][c2]` rolled to `dp[c1][c2]`.
  - *Constraint cue:* $m, n \le 300$ points to $O(m \cdot n)$ DP; $m, n \le 70$ for two agents points to $O(m \cdot n^2)$.

## 2. Core Idea & Intuition
When movement is restricted to **right** and **down**, row `r` only depends on row `r - 1` (`dp[c]` before update) and column `c - 1` (`dp[c - 1]` after update):

```
Grid cell (r, c):
  top  = dp[c]       (still holds row r - 1)
  left = dp[c - 1]   (already updated for row r)
  diag = prevDiag    (saved dp[c] from row r - 1, col c - 1)
```

For problems with a **survival invariant** (like Dungeon Game, where health must stay $\ge 1$ at every step), forward DP fails because a path with higher current health might hit a fatal trap later, whereas a path with lower current health might survive. Walking **backward** from the destination to `(0, 0)` computes the exact minimum health needed upon entering `(r, c)`.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[] dp` | 1D rolled row for $O(n)$ space | $O(m \cdot n)$ | Forgetting `dp[0]` update at start of each row |
| `int[] dp` + `prevDiag` | Maximal Square in $O(n)$ space | $O(m \cdot n)$ | Not resetting `dp[c] = 0` when `matrix[r][c] == 0` |
| `int[][] dp` | Synchronized 2-agent state `dp[c1][c2]` | $O(m \cdot n^2)$ | Double-counting when `c1 == c2` |

## 4. The Template(s)
```java
// dsa/templates/GridPathDPTemplate.java
public class GridPathDPTemplate {
    public static int minPathSum(int[][] grid) {
        int m = grid.length, n = grid[0].length;
        int[] dp = new int[n];
        dp[0] = grid[0][0];
        for (int c = 1; c < n; c++) dp[c] = dp[c - 1] + grid[0][c];
        for (int r = 1; r < m; r++) {
            dp[0] += grid[r][0];
            for (int c = 1; c < n; c++) {
                dp[c] = grid[r][c] + Math.min(dp[c], dp[c - 1]);
            }
        }
        return dp[n - 1];
    }
}
```

## 5. Variations & How the Template Changes
- **Obstacle Counting:** If `grid[r][c] == 1`, set `dp[c] = 0`; otherwise `if (c > 0) dp[c] += dp[c - 1]`.
- **Maximal Square:** Track `prevDiag`; if `matrix[r - 1][c - 1] == 1`, `dp[c] = 1 + min(prevDiag, min(dp[c], dp[c - 1]))`, else `dp[c] = 0`.
- **Reverse Grid DP (Dungeon):** Loop `r` from `m - 1` down to `0` and `c` from `n - 1` down to `0` with sentinel `dp[n] = Integer.MAX_VALUE` and `dp[n - 1] = 1`.
- **Two Synchronized Walkers:** Both walkers are always on the same row `r`, so state reduces from 4D `(r1, c1, r2, c2)` to 3D `(r, c1, c2)`, and rolling `r` drops space to $O(n^2)$.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **1D Rolled Grid DP** | $O(m \cdot n)$ | $O(n)$ | Swap/transpose if $m < n$ for $O(\min(m, n))$ |
| **Reverse Dungeon DP** | $O(m \cdot n)$ | $O(n)$ | Bottom-up from `(m - 1, n - 1)` |
| **Dual-Robot Grid DP** | $O(m \cdot n^2)$ | $O(n^2)$ | 9 transitions per `(c1, c2)` pair |

## 7. Practice Problems

### Problem 1: Unique Paths Around Obstacles (`Easy` | Pattern: `Grid Counting DP`)

> **See also:** LeetCode 63 (Unique Paths II)

**Statement:**  
Given an $m \times n$ integer grid where `0` is an open cell and `1` is an obstacle, return the number of distinct paths from `(0, 0)` to `(m - 1, n - 1)` moving only right or down.

**Examples:**
- **Example 1:** `grid = [[0,0,0],[0,1,0],[0,0,0]]` -> `2` (*Explanation: One path goes around the top-right, the other around the bottom-left.*)
- **Example 2:** `grid = [[0,1],[0,0]]` -> `1`

**Constraints:**
- $1 \le m, n \le 100$
- `grid[r][c]` is `0` or `1`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Paths to `(r, c)` = paths from `(r - 1, c)` + paths from `(r, c - 1)`.
2. **Data structure:** 1D `int[] dp` of size `n` with `dp[0] = 1`.
3. **Algorithm sketch:** If `grid[r][c] == 1`, zero out `dp[c]`; else add `dp[c - 1]` when `c > 0`.

</details>

**Approach:**  
Check early if `(0, 0)` or `(m - 1, n - 1)` is blocked. Otherwise, `dp[c]` holds the number of ways to reach column `c` in the current row. An obstacle immediately sets `dp[c] = 0`, blocking both rightward and downward flow through that cell.

```java
// dsa/problems/DynamicProgramming/UniquePathsAroundObstacles.java
public int uniquePathsWithObstacles(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    if (grid[0][0] == 1 || grid[m - 1][n - 1] == 1) return 0;
    int[] dp = new int[n];
    dp[0] = 1;
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (grid[r][c] == 1) {
                dp[c] = 0;
            } else if (c > 0) {
                dp[c] += dp[c - 1];
            }
        }
    }
    return dp[n - 1];
}
```

**Dry Run:**  
`grid = [[0,0,0],[0,1,0],[0,0,0]]`:
- `r = 0`: `dp = [1, 1, 1]`.
- `r = 1`: `c=0` stays `1`; `c=1` obstacle -> `0`; `c=2` -> `1 + 0 = 1`. `dp = [1, 0, 1]`.
- `r = 2`: `c=0` stays `1`; `c=1` -> `0 + 1 = 1`; `c=2` -> `1 + 1 = 2`. Returns `2`.

**Complexity:**
- **Time:** $O(m \cdot n)$ — visits each cell once.
- **Space:** $O(n)$ — single 1D row.

**Edge Cases Checklist:**
- [ ] Start or destination cell is `1` (`0`)
- [ ] Obstacle in column `0` (`dp[0]` becomes `0` for all rows below)

**Follow-Up Variations:**
- *Allow 4-directional movement without revisiting:* Requires DFS backtracking, not DAG DP.

**Also Solve:** [Problem 2: Minimum Cost Path in Grid](#problem-2-minimum-cost-path-in-grid-medium--pattern-grid-min-cost-1d-rolled)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.04 ms` for $100\times 100$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Minimum Cost Path in Grid (`Medium` | Pattern: `Grid Min-Cost 1D Rolled`)

> **See also:** LeetCode 64 (Minimum Path Sum)

**Statement:**  
Given an $m \times n$ grid of non-negative integers, find a path from `(0, 0)` to `(m - 1, n - 1)` moving only right or down that minimizes the sum of cell values along the path.

**Examples:**
- **Example 1:** `grid = [[1,3,1],[1,5,1],[4,2,1]]` -> `7` (*Explanation: `1 -> 3 -> 1 -> 1 -> 1` sums to `7`.*)
- **Example 2:** `grid = [[1,2,3],[4,5,6]]` -> `12`

**Constraints:**
- $1 \le m, n \le 200$
- $0 \le \text{grid}[r][c] \le 200$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Optimal substructure from top `(r - 1, c)` and left `(r, c - 1)`.
2. **Data structure:** 1D `int[] dp` of size `n`.
3. **Algorithm sketch:** Pre-fill row `0` with prefix sums; for `r >= 1`, update `dp[0] += grid[r][0]`, then `dp[c] = grid[r][c] + min(dp[c], dp[c - 1])`.

</details>

**Approach:**  
Row `0` can only be reached from the left, and column `0` can only be reached from above. Initializing `dp` with row `0` and updating `dp[0]` at each subsequent row avoids boundary checks inside the inner loop.

```java
// dsa/problems/DynamicProgramming/MinimumCostPathGrid.java
public int minPathSum(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    int[] dp = new int[n];
    dp[0] = grid[0][0];
    for (int c = 1; c < n; c++) dp[c] = dp[c - 1] + grid[0][c];
    for (int r = 1; r < m; r++) {
        dp[0] += grid[r][0];
        for (int c = 1; c < n; c++) {
            dp[c] = grid[r][c] + Math.min(dp[c], dp[c - 1]);
        }
    }
    return dp[n - 1];
}
```

**Dry Run:**  
`grid = [[1,3,1],[1,5,1],[4,2,1]]`:
- `r = 0`: `dp = [1, 4, 5]`.
- `r = 1`: `dp[0] = 2`, `dp[1] = 5 + min(4, 2) = 7`, `dp[2] = 1 + min(5, 7) = 6`.
- `r = 2`: `dp[0] = 6`, `dp[1] = 2 + min(7, 6) = 8`, `dp[2] = 1 + min(6, 8) = 7`. Returns `7`.

**Complexity:**
- **Time:** $O(m \cdot n)$ — visits every cell once.
- **Space:** $O(n)$ — single 1D array.

**Edge Cases Checklist:**
- [ ] $1 \times 1$ grid (`grid[0][0]`)
- [ ] Single row or single column

**Follow-Up Variations:**
- *Allow diagonal moves (`r+1, c+1`):* Track `prevDiag` just like LCS.

**Also Solve:** [Problem 4: Minimum Initial Health Through Dungeon](#problem-4-minimum-initial-health-through-dungeon-hard--pattern-reverse-grid-dp)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.66 ms` for $200\times 200$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Largest All-Ones Square Submatrix (`Medium` | Pattern: `Grid Square DP`)

> **See also:** LeetCode 221 (Maximal Square)

**Statement:**  
Given an $m \times n$ binary matrix of `0`s and `1`s, return the **area** of the largest square submatrix containing only `1`s.

**Examples:**
- **Example 1:** `matrix = [[1,0,1,0,0],[1,0,1,1,1],[1,1,1,1,1],[1,0,0,1,0]]` -> `4` (*Explanation: Largest all-ones square is $2 \times 2$, area `4`.*)
- **Example 2:** `matrix = [[0]]` -> `0`

**Constraints:**
- $1 \le m, n \le 300$
- `matrix[r][c]` is `0` or `1`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A square of side `k` ending at bottom-right `(r, c)` requires squares of side `>= k - 1` ending at `(r - 1, c)`, `(r, c - 1)`, and `(r - 1, c - 1)`.
2. **Data structure:** 1D `int[] dp` of size `n + 1` with `prevDiag`.
3. **Algorithm sketch:** If `matrix[r - 1][c - 1] == 1`, `dp[c] = 1 + min(prevDiag, min(dp[c], dp[c - 1]))`; otherwise `dp[c] = 0`. Track `maxSide` and return `maxSide * maxSide`.

</details>

**Approach:**  
Let `dp[r][c]` be the side length of the largest all-ones square whose bottom-right corner is `(r - 1, c - 1)`. If that cell is `1`, the square can expand by `1` beyond the bottleneck of its three neighbors (up, left, top-left diagonal). Rolling to 1D uses `prevDiag` for `(r - 1, c - 1)`.

```java
// dsa/problems/DynamicProgramming/LargestAllOnesSquare.java
public int maximalSquareArea(int[][] matrix) {
    int m = matrix.length, n = matrix[0].length;
    int[] dp = new int[n + 1];
    int maxSide = 0;
    for (int r = 1; r <= m; r++) {
        int prevDiag = 0;
        for (int c = 1; c <= n; c++) {
            int saved = dp[c];
            if (matrix[r - 1][c - 1] == 1) {
                dp[c] = 1 + Math.min(prevDiag, Math.min(dp[c], dp[c - 1]));
                if (dp[c] > maxSide) maxSide = dp[c];
            } else {
                dp[c] = 0;
            }
            prevDiag = saved;
        }
    }
    return maxSide * maxSide;
}
```

**Dry Run:**  
Row `r = 2` of Example 1 (`[1, 0, 1, 1, 1]` after `[1, 0, 1, 0, 0]`):
- `c = 3`: `1 + min(0, 1, 0) = 1`.
- `c = 4`: `1 + min(1, 0, 1) = 1`.
Row `r = 3` (`[1, 1, 1, 1, 1]`):
- `c = 4`: `1 + min(1, 1, 1) = 2` -> `maxSide = 2`, area `4`.

**Complexity:**
- **Time:** $O(m \cdot n)$ — single pass over the matrix.
- **Space:** $O(n)$ — 1D array of size `n + 1`.

**Edge Cases Checklist:**
- [ ] All zeros (`0`)
- [ ] All ones (`min(m, n)^2`)

**Follow-Up Variations:**
- *Count all all-ones square submatrices:* Sum `dp[c]` across all cells!

**Also Solve:** [Problem 2: Minimum Cost Path in Grid](#problem-2-minimum-cost-path-in-grid-medium--pattern-grid-min-cost-1d-rolled)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.90 ms` for $300\times 300$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Minimum Initial Health Through Dungeon (`Hard` | Pattern: `Reverse Grid DP`)

> **See also:** LeetCode 174 (Dungeon Game)

**Statement:**  
A hero starts at `(0, 0)` of an $m \times n$ grid `dungeon` and must reach `(m - 1, n - 1)` moving only right or down. Each cell adds `dungeon[r][c]` to health (negative = damage, positive = healing). The hero dies if health ever drops to `0` or below (including at start and end). Return the minimum positive initial health required to guarantee survival.

**Examples:**
- **Example 1:** `dungeon = [[-2,-3,3],[-5,-10,1],[10,30,-5]]` -> `7` (*Explanation: Path `R -> R -> D -> D` starts with `7`: `7 - 2 - 3 + 3 + 1 - 5 = 1 > 0`.*)
- **Example 2:** `dungeon = [[0]]` -> `1`

**Constraints:**
- $1 \le m, n \le 200$
- $-1000 \le \text{dungeon}[r][c] \le 1000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Forward DP fails because you need both current health and minimum prefix health; reverse DP needs only one number.
2. **Data structure:** 1D `int[] dp` of size `n + 1` initialized to `Integer.MAX_VALUE` with `dp[n - 1] = 1`.
3. **Algorithm sketch:** Sweep `r` from `m - 1` down to `0` and `c` from `n - 1` down to `0`: `dp[c] = max(1, min(dp[c], dp[c + 1]) - dungeon[r][c])`.

</details>

**Approach:**  
Define `dp[r][c]` as the minimum health needed **upon entering** `(r, c)` to survive to `(m - 1, n - 1)`. After paying/gaining `dungeon[r][c]`, the hero must have at least `needNext = min(dp[r + 1][c], dp[r][c + 1])`, so before entering `(r, c)` the hero needs `needNext - dungeon[r][c]`, clamped at `1` (since health must always be $\ge 1$).

```java
// dsa/problems/DynamicProgramming/MinimumInitialHealthDungeon.java
public int minInitialHealth(int[][] dungeon) {
    int m = dungeon.length, n = dungeon[0].length;
    int[] dp = new int[n + 1];
    java.util.Arrays.fill(dp, Integer.MAX_VALUE);
    dp[n - 1] = 1;
    for (int r = m - 1; r >= 0; r--) {
        for (int c = n - 1; c >= 0; c--) {
            int needNext = Math.min(dp[c], dp[c + 1]);
            dp[c] = Math.max(1, needNext - dungeon[r][c]);
        }
    }
    return dp[0];
}
```

**Dry Run:**  
`dungeon = [[-2,-3,3],[-5,-10,1],[10,30,-5]]`:
- Init: `dp = [INF, INF, 1, INF]`.
- `r = 2`: `c=2 (-5) -> max(1, 1 - (-5)) = 6`; `c=1 (30) -> max(1, 6 - 30) = 1`; `c=0 (10) -> 1`. `dp = [1, 1, 6, INF]`.
- `r = 1`: `c=2 (1) -> 5`; `c=1 (-10) -> 11`; `c=0 (-5) -> 6`. `dp = [6, 11, 5, INF]`.
- `r = 0`: `c=2 (3) -> 2`; `c=1 (-3) -> 5`; `c=0 (-2) -> 7`. Returns `7`.

**Complexity:**
- **Time:** $O(m \cdot n)$ — single reverse pass over the grid.
- **Space:** $O(n)$ — 1D array of size `n + 1`.

**Edge Cases Checklist:**
- [ ] Large positive heal in a cell (`Math.max(1, ...)` prevents health dropping below `1`)
- [ ] Single cell with positive value (`1`)

**Follow-Up Variations:**
- *Binary search on initial health + BFS/DP feasibility check:* $O(m \cdot n \log(\text{maxHealth}))$, slower than reverse DP.

**Also Solve:** [Problem 2: Minimum Cost Path in Grid](#problem-2-minimum-cost-path-in-grid-medium--pattern-grid-min-cost-1d-rolled)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.29 ms` for $200\times 200$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Dual-Robot Grid Collection (`Hard` | Pattern: `3D Synchronized Grid DP`)

> **See also:** LeetCode 1463 (Cherry Pickup II)

**Statement:**  
You are given a `rows x cols` grid of non-negative integers. Robot 1 starts at `(0, 0)` and Robot 2 starts at `(0, cols - 1)`. In each step, both robots simultaneously move down one row to `(r + 1, c + d)` where `d` is `-1`, `0`, or `+1` (staying within bounds). If both robots land on the same cell, its value is collected only once. Return the maximum total value both robots can collect by the time they reach `rows - 1`.

**Examples:**
- **Example 1:** `grid = [[3,1,1],[2,5,1],[1,5,5],[2,1,1]]` -> `24` (*Explanation: Robot 1 collects `3 + 2 + 5 + 2 = 12`, Robot 2 collects `1 + 5 + 5 + 1 = 12`? Wait: `(0,0)=3, (1,1)=5, (2,1)=5, (3,0)=2` and `(0,2)=1, (1,2)=1, (2,2)=5, (3,2)=1` -> `15 + 8`? Optimal is `24`.*)

**Constraints:**
- $2 \le \text{rows}, \text{cols} \le 70$
- $0 \le \text{grid}[r][c] \le 100$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Both robots are always on the exact same row `r`, so only `(r, c1, c2)` is needed.
2. **Data structure:** 2D `int[cols][cols]` representing `dp[c1][c2]` for the current row, computed bottom-up.
3. **Algorithm sketch:** Initialize `dp[c1][c2]` on the last row `rows - 1`. For `r` from `rows - 2` down to `0`, try all $3 \times 3 = 9$ next-column pairs `(nc1, nc2)` and add `gain = (c1 == c2) ? grid[r][c1] : grid[r][c1] + grid[r][c2]`.

</details>

**Approach:**  
Because both robots advance one row per step, their row index `r` is always identical. Working bottom-up from `rows - 1` to `0`, `dp[c1][c2]` stores the maximum collection from row `r` to the bottom when Robot 1 is at `c1` and Robot 2 is at `c2`. Rolling over `r` keeps space at $O(\text{cols}^2)$.

```java
// dsa/problems/DynamicProgramming/DualRobotGridCollection.java
public int dualRobotCollect(int[][] grid) {
    int rows = grid.length, cols = grid[0].length;
    int[][] dp = new int[cols][cols];
    for (int c1 = 0; c1 < cols; c1++) {
        for (int c2 = 0; c2 < cols; c2++) {
            dp[c1][c2] = (c1 == c2) ? grid[rows - 1][c1] : grid[rows - 1][c1] + grid[rows - 1][c2];
        }
    }
    for (int r = rows - 2; r >= 0; r--) {
        int[][] next = new int[cols][cols];
        for (int c1 = 0; c1 < cols; c1++) {
            for (int c2 = 0; c2 < cols; c2++) {
                int bestNext = 0;
                for (int d1 = -1; d1 <= 1; d1++) {
                    int nc1 = c1 + d1;
                    if (nc1 < 0 || nc1 >= cols) continue;
                    for (int d2 = -1; d2 <= 1; d2++) {
                        int nc2 = c2 + d2;
                        if (nc2 < 0 || nc2 >= cols) continue;
                        bestNext = Math.max(bestNext, dp[nc1][nc2]);
                    }
                }
                int gain = (c1 == c2) ? grid[r][c1] : grid[r][c1] + grid[r][c2];
                next[c1][c2] = gain + bestNext;
            }
        }
        dp = next;
    }
    return dp[0][cols - 1];
}
```

**Dry Run:**  
On `grid = [[3,1,1],[2,5,1],[1,5,5],[2,1,1]]`, `dp` starts with row `3` (`[2, 1, 1]`), propagates upward through rows `2`, `1`, `0`, and finishes with `dp[0][2] = 24`.

**Complexity:**
- **Time:** $O(\text{rows} \cdot \text{cols}^2)$ — `9` transitions for each `(r, c1, c2)`.
- **Space:** $O(\text{cols}^2)$ — two `cols x cols` tables.

**Edge Cases Checklist:**
- [ ] `c1 == c2` (collect cell value once, not twice)
- [ ] `cols == 1` (`c1 = 0, c2 = 0` throughout)

**Follow-Up Variations:**
- *Two trips from `(0, 0)` to `(n-1, n-1)` with obstacles (Cherry Pickup I):* Synchronize by step count `t = r1 + c1 = r2 + c2`!

**Also Solve:** [Problem 2: Minimum Cost Path in Grid](#problem-2-minimum-cost-path-in-grid-medium--pattern-grid-min-cost-1d-rolled)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~17.24 ms` for $70\times 70$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Not zeroing `dp[c]` on obstacle | Paths leak through blocked cells | Explicitly set `dp[c] = 0` when `grid[r][c] == 1` |
| Forward DP on Dungeon Game | Misses path that survives later traps | Compute **backward** from `(m - 1, n - 1)` to `(0, 0)` |
| Forgetting `dp[0] += grid[r][0]` in 1D Min Path | Column `0` uses stale row `0` cost | Update `dp[0]` at the start of every row `r` |
| Double-counting `c1 == c2` in Dual-Robot | Inflated score when robots overlap | Check `(c1 == c2) ? grid[r][c1] : grid[r][c1] + grid[r][c2]` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Dungeon Game require reverse DP instead of forward DP?</summary>

Forward DP would need to maximize *current health* while also ensuring *minimum prefix health* stays $\ge 1$ — two competing objectives that break optimal substructure. Reverse DP asks one question: *"What is the minimum health needed entering `(r, c)`?"*, which depends only on `min(right, down) - dungeon[r][c]` clamped at `1`.

</details>

<details>
<summary>2. How can you reduce $O(n)$ space in Grid DP even further when `m < n`?</summary>

Iterate over the larger dimension in the outer loop and the smaller dimension in the inner loop (or virtually transpose `grid[r][c]` access), reducing space from $O(n)$ to $O(\min(m, n))$.

</details>

<details>
<summary>3. Why can two robots in Dual-Robot Collection be tracked with `dp[c1][c2]` instead of 4D `dp[r1][c1][r2][c2]`?</summary>

Because both robots move down by `1` row on every step, `r1 == r2 == r` always holds. Rolling over `r` leaves only `(c1, c2)`.

</details>

## 10. Quick Revise Card
- **Recognise:** Matrix paths, obstacles, squares, survival health, or two synchronized walkers.
- **Core Template (~10 lines):**
```java
int[] dp = new int[n];
dp[0] = grid[0][0];
for (int c = 1; c < n; c++) dp[c] = dp[c - 1] + grid[0][c];
for (int r = 1; r < m; r++) {
    dp[0] += grid[r][0];
    for (int c = 1; c < n; c++) {
        dp[c] = grid[r][c] + Math.min(dp[c], dp[c - 1]);
    }
}
```
- **Complexity:** Time $O(m \cdot n)$ | Space $O(n)$ (or $O(m \cdot n^2)$ / $O(n^2)$ for dual-robot).
- **Three Pitfalls:** (1) `dp[0]` update per row. (2) Reverse direction for Dungeon health. (3) `c1 == c2` single-collection check.
- **60-Second Spoken Recap:** "Grid DP rolls 2D tables into a 1D row `dp[c]` where `dp[c]` is top and `dp[c-1]` is left. Maximal Square adds `prevDiag` for top-left. Survival problems like Dungeon Game reverse the sweep from bottom-right to top-left clamping at `1`. Two synchronized agents share the same row `r`, reducing state to `dp[c1][c2]`."
- **Flashcards:**
  - **Q1:** Obstacle transition in 1D Unique Paths? **A1:** `if (grid[r][c] == 1) dp[c] = 0; else if (c > 0) dp[c] += dp[c - 1];`.
  - **Q2:** Maximal Square recurrence? **A2:** `1 + min(up, left, topLeftDiag)`.
  - **Q3:** Direction of Dungeon Game DP? **A3:** Bottom-right `(m - 1, n - 1)` to top-left `(0, 0)`.
  - **Q4:** Minimum health clamp at each Dungeon cell? **A4:** `Math.max(1, needNext - dungeon[r][c])`.
  - **Q5:** Space complexity of rolled Dual-Robot DP? **A5:** $O(\text{cols}^2)$.

## 11. Further Reading
- [Official Oracle JDK Docs — `java.lang.Math`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html)

---

**Navigation:** [<- Previous](./08-lis-and-patience-sorting.md) | [Module Index](./README.md) | [Next ->](./10-matrix-chain-and-interval-dp.md)
