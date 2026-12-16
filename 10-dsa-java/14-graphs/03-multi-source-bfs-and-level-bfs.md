# 03 — Multi-Source BFS and Level BFS

> Solve simultaneous wavefront expansion, nearest-source distances, and level-counted grid problems in a single $O(M \cdot N)$ pass.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [02: Connected Components and Flood Fill on Grids](./02-connected-components-and-flood-fill-on-grids.md) |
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
- **Definition:** Multi-Source BFS initializes the BFS queue with **all** starting sources at distance `0` simultaneously. Because all sources sit at layer `0`, the wavefront expands synchronously: every cell's first visit gives its shortest distance to the **nearest** source.
- **Problem-Statement Signals:**
  - *Distance to nearest `0` / gate / land / exit* -> Multi-source BFS from all targets in $O(M \cdot N)$ instead of running BFS from each cell.
  - *Time for fire / rot / signal to spread simultaneously* -> Level-size loop (`int sz = q.size()`) with all initial sources enqueued at `t = 0`.
  - *Shortest bridge between two islands* -> DFS/BFS to find Island 1 and push all its cells into the multi-source BFS queue.
  - *Shortest path with up to $K$ overrides/keys* -> State-space BFS tracking `(r, c, remainingK)`.

## 2. Core Idea & Intuition
```
Multi-Source Wavefront:
  Step 0 (enqueue all S):  [S]  .   .  [S]
  Step 1 (layer 1):        [S] (1) (1) [S]
  Step 2 (layer 2):        (1) (2) (2) (1)
```

Think of dropping stones into a pond at every source at $t = 0$. The ripples meet at the exact midpoints, and no cell is ever visited twice.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `ArrayDeque<int[]>` | Holds `(r, c)` or `(r, c, state)` | $O(1)$ per op | Snapshot `int sz = q.size()` before level loop |
| `int[][] dist` | Stores shortest distance (`-1` = unvisited) | $O(1)$ | Initialize non-sources to `-1` |
| `int[][] maxRem` | Best remaining budget seen at `(r, c)` | $O(1)$ | Prune states with `nrem <= maxRem[nr][nc]` |

## 4. The Template(s)
```java
// dsa/templates/MultiSourceBfsTemplate.java
private static final int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

public int[][] multiSourceDistances(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    int[][] dist = new int[m][n];
    Deque<int[]> q = new ArrayDeque<>();
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (grid[r][c] == 0) {
                dist[r][c] = 0;
                q.add(new int[]{r, c});
            } else {
                dist[r][c] = -1;
            }
        }
    }
    while (!q.isEmpty()) {
        int[] cur = q.poll();
        int r = cur[0], c = cur[1];
        for (int[] d : DIRS) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n && dist[nr][nc] == -1) {
                dist[nr][nc] = dist[r][c] + 1;
                q.add(new int[]{nr, nc});
            }
        }
    }
    return dist;
}
```

## 5. Variations & How the Template Changes
- **Level-Counted BFS:** Wrap the inner poll loop in `int sz = q.size(); for (int i = 0; i < sz; i++)` to track exact elapsed minutes/steps.
- **State-Space BFS `(r, c, rem)`:** When a cell can be revisited with a *better* resource budget (e.g., more remaining obstacle eliminations), replace `boolean[][] visited` with `int[][] maxRem` initialized to `-1`, and only enqueue if `nrem > maxRem[nr][nc]`.

## 6. Complexity Analysis
| Variant | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Multi-Source Grid BFS** | $O(M \cdot N)$ | $O(M \cdot N)$ | Each cell enqueued at most once |
| **State-Space BFS ($K$ states)** | $O(M \cdot N \cdot K)$ | $O(M \cdot N)$ or $O(M \cdot N \cdot K)$ | `maxRem[r][c]` keeps visited array $O(M \cdot N)$ |

## 7. Practice Problems

### Problem 1: Nearest Zero Distance in Binary Matrix (`Easy` | Pattern: `Multi-Source BFS`)

> **See also:** LeetCode 542 — 01 Matrix

**Statement:**  
Given an `m x n` binary matrix `mat` containing at least one `0`, return a matrix `dist` of the same dimensions where `dist[r][c]` is the Manhattan distance from `(r, c)` to the nearest `0`.

**Examples:**
- **Example 1:** `mat = [[0,0,0],[0,1,0],[1,1,1]]` -> `[[0,0,0],[0,1,0],[1,2,1]]`
- **Example 2:** `mat = [[0,1],[1,1]]` -> `[[0,1],[1,2]]`

**Constraints:**
- $1 \le m, n \le 10^4$, $1 \le m \cdot n \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** "Nearest `0` for every cell" = invert the perspective and start from all `0`s simultaneously.
2. **Data structure:** `int[m][n]` `dist` + `ArrayDeque<int[]>`.
3. **Algorithm sketch:** Enqueue all `(r, c)` where `mat[r][c] == 0` with `dist[r][c] = 0`; set all `1`s to `-1`. Expand 4-directionally.

</details>

**Approach:**  
Running BFS from each `1` would be $O((M \cdot N)^2)$. Seeding the queue with all `0`s at once visits each cell at most once in $O(M \cdot N)$.

```java
// dsa/problems/Graphs/NearestZeroMatrix.java
public int[][] nearestZero(int[][] mat) {
    int m = mat.length, n = mat[0].length;
    int[][] dist = new int[m][n];
    Deque<int[]> q = new ArrayDeque<>();
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (mat[r][c] == 0) {
                dist[r][c] = 0;
                q.add(new int[]{r, c});
            } else {
                dist[r][c] = -1;
            }
        }
    }
    while (!q.isEmpty()) {
        int[] cur = q.poll();
        int r = cur[0], c = cur[1];
        for (int[] d : DIRS) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n && dist[nr][nc] == -1) {
                dist[nr][nc] = dist[r][c] + 1;
                q.add(new int[]{nr, nc});
            }
        }
    }
    return dist;
}
```

**Dry Run:**  
`mat = [[0,0,0],[0,1,0],[1,1,1]]`:
- All `0`s start at `dist = 0`.
- Layer 1 sets `(1,1)`, `(2,0)`, `(2,2)` to `1`.
- Layer 2 sets `(2,1)` to `2`.

**Complexity:**
- **Time:** $O(M \cdot N)$ — each cell is enqueued once.
- **Space:** $O(M \cdot N)$ — `dist` matrix and queue.

**Edge Cases Checklist:**
- [ ] All `0`s -> returns all `0`s
- [ ] Single `0` in corner of `100 x 100` grid

**Follow-Up Variations:**
- *2-pass DP:* Top-left to bottom-right pass followed by bottom-right to top-left pass also solves this in $O(M \cdot N)$ time and $O(1)$ extra space (beyond output).

**Also Solve:** [Problem 4: Farthest Water Cell from Any Land](#problem-4-farthest-water-cell-from-any-land-medium--pattern-multi-source-wavefront)

**Verified:** Unit test (3 rows) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100 x 100`, `~0 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Time for Signal to Spread Across Grid (`Medium` | Pattern: `Level-Order Multi-Source BFS`)

> **See also:** LeetCode 994 — Rotting Oranges

**Statement:**  
You are given an `m x n` grid where `0` is an empty cell, `1` is an unreached node, and `2` is an active transmitter. Every minute, every active transmitter activates all 4-directionally adjacent unreached nodes (`1 -> 2`). Return the minimum number of minutes until no `1`s remain, or `-1` if some `1` can never be reached.

**Examples:**
- **Example 1:** `grid = [[2,1,1],[1,1,0],[0,1,1]]` -> `4`
- **Example 2:** `grid = [[2,1,1],[0,1,1],[1,0,1]]` -> `-1` (*Explanation: Bottom-left `1` is isolated.*)

**Constraints:**
- $1 \le m, n \le 500$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Synchronous minute-by-minute spread from multiple sources.
2. **Data structure:** `ArrayDeque<int[]>` + `int fresh` counter.
3. **Algorithm sketch:** Count `fresh` (`1`s) and enqueue all `2`s. Loop `while (!q.isEmpty() && fresh > 0)` processing `sz = q.size()` nodes per minute.

</details>

**Approach:**  
Guarding the outer loop with `&& fresh > 0` prevents an extra trailing minute increment after the last `1` has already been converted.

```java
// dsa/problems/Graphs/SignalSpreadTime.java
public int minSpreadTime(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    Deque<int[]> q = new ArrayDeque<>();
    int fresh = 0;
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (grid[r][c] == 2) q.add(new int[]{r, c});
            else if (grid[r][c] == 1) fresh++;
        }
    }
    if (fresh == 0) return 0;
    int minutes = 0;
    while (!q.isEmpty() && fresh > 0) {
        int sz = q.size();
        minutes++;
        for (int i = 0; i < sz; i++) {
            int[] cur = q.poll();
            for (int[] d : DIRS) {
                int nr = cur[0] + d[0], nc = cur[1] + d[1];
                if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                    grid[nr][nc] = 2;
                    fresh--;
                    q.add(new int[]{nr, nc});
                }
            }
        }
    }
    return fresh == 0 ? minutes : -1;
}
```

**Dry Run:**  
`grid = [[2,1,1],[1,1,0],[0,1,1]]`:
- `fresh = 6`, `q = [(0,0)]`.
- Minute 1: `(0,1), (1,0)` activated (`fresh = 4`).
- Minute 2: `(0,2), (1,1)` activated (`fresh = 2`).
- Minute 3: `(2,1)` activated (`fresh = 1`).
- Minute 4: `(2,2)` activated (`fresh = 0`). Loop ends, returns `4`.

**Complexity:**
- **Time:** $O(M \cdot N)$ — each cell is enqueued at most once.
- **Space:** $O(M \cdot N)$ — BFS queue.

**Edge Cases Checklist:**
- [ ] `fresh == 0` initially -> returns `0`
- [ ] No `2`s while `fresh > 0` -> returns `-1`

**Follow-Up Variations:**
- *Walls & Gates:* Same pattern with `-1` as wall and `0` as gate.

**Also Solve:** [Problem 1: Nearest Zero Distance](#problem-1-nearest-zero-distance-in-binary-matrix-easy--pattern-multi-source-bfs)

**Verified:** Unit tests (2 cases) passed on JDK `25.0.1`.

---

### Problem 3: Shortest Bridge Between Two Islands (`Medium` | Pattern: `DFS Seed + Multi-Source BFS`)

> **See also:** LeetCode 934 — Shortest Bridge

**Statement:**  
Given an `n x n` binary grid containing **exactly two** 4-directionally connected islands of `1`s (separated by `0`s), return the minimum number of `0`s you must flip to `1` to connect the two islands into one.

**Examples:**
- **Example 1:** `grid = [[0,1],[1,0]]` -> `1`
- **Example 2:** `grid = [[0,1,0],[0,0,0],[0,0,1]]` -> `2`

**Constraints:**
- $2 \le n \le 100$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Find the minimum Manhattan-like grid distance between two disjoint sets of cells.
2. **Data structure:** `ArrayDeque<int[]>` for iterative DFS (to mark Island 1 as `2`) + `ArrayDeque<int[]>` for multi-source BFS.
3. **Algorithm sketch:** Locate the first `1`, mark its entire island as `2` while pushing all its cells into `bfsQ`. Then expand level-by-level until reaching any `1` (Island 2).

</details>

**Approach:**  
Combining **Flood Fill** (Note `02`) with **Multi-Source BFS** (Note `03`): first isolate Island 1 and seed the BFS queue with every cell of Island 1. Expanding outward through `0`s layer-by-layer guarantees the first `1` encountered belongs to Island 2 at the exact minimum bridge length.

```java
// dsa/problems/Graphs/ShortestBridge.java
public int shortestBridge(int[][] grid) {
    int n = grid.length;
    Deque<int[]> q = new ArrayDeque<>();
    boolean found = false;
    for (int r = 0; r < n && !found; r++) {
        for (int c = 0; c < n && !found; c++) {
            if (grid[r][c] == 1) {
                markFirstIsland(grid, r, c, q);
                found = true;
            }
        }
    }
    int steps = 0;
    while (!q.isEmpty()) {
        int sz = q.size();
        for (int i = 0; i < sz; i++) {
            int[] cur = q.poll();
            for (int[] d : DIRS) {
                int nr = cur[0] + d[0], nc = cur[1] + d[1];
                if (nr >= 0 && nr < n && nc >= 0 && nc < n) {
                    if (grid[nr][nc] == 1) return steps;
                    if (grid[nr][nc] == 0) {
                        grid[nr][nc] = 2;
                        q.add(new int[]{nr, nc});
                    }
                }
            }
        }
        steps++;
    }
    return -1;
}
```

**Dry Run:**  
`grid = [[0,1,0],[0,0,0],[0,0,1]]`:
- First `1` at `(0,1)` marked `2`, `q = [(0,1)]`.
- `steps = 0`: expands to `(0,0), (0,2), (1,1)` -> `steps = 1`.
- `steps = 1`: `(1,1)` expands to `(1,2)` and `(2,1)` -> `steps = 2`.
- `steps = 2`: `(1,2)` sees `(2,2) == 1` -> returns `2`.

**Complexity:**
- **Time:** $O(N^2)$ — each cell is visited at most once across DFS + BFS.
- **Space:** $O(N^2)$ — queues for DFS and BFS.

**Edge Cases Checklist:**
- [ ] Islands already separated by 1 diagonal (`[[0,1],[1,0]]` -> `1`)
- [ ] Large snake-shaped Island 1 (safe via iterative `ArrayDeque` DFS)

**Follow-Up Variations:**
- *More than two islands:* Label all islands first, or run multi-source BFS between specific target components.

**Also Solve:** [02: Connected Components and Flood Fill](./02-connected-components-and-flood-fill-on-grids.md)

**Verified:** Unit tests (2 cases) passed on JDK `25.0.1`.

---

### Problem 4: Farthest Water Cell from Any Land (`Medium` | Pattern: `Multi-Source Wavefront`)

> **See also:** LeetCode 1162 — As Far from Land as Possible

**Statement:**  
Given an `n x n` grid where `1` represents land and `0` represents water, find a water cell (`0`) whose distance to the **nearest** land cell (`1`) is maximized, and return that distance. If the grid contains only land or only water, return `-1`.

**Examples:**
- **Example 1:** `grid = [[1,0,1],[0,0,0],[1,0,1]]` -> `2` (*Explanation: Center `(1,1)` is distance 2 from every corner land cell.*)
- **Example 2:** `grid = [[0,0],[0,0]]` -> `-1`

**Constraints:**
- $1 \le n \le 500$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** The *last* layer reached by a multi-source BFS from all land cells is the farthest water cell.
2. **Data structure:** `ArrayDeque<int[]>` seeded with all `1`s.
3. **Algorithm sketch:** If `q.isEmpty()` or `q.size() == n * n`, return `-1`. Otherwise run level-order BFS converting `0 -> 1`; the number of expansion waves minus 1 (since wave 0 is land itself) is the answer.

</details>

**Approach:**  
By initializing `dist = -1` and incrementing `dist++` at the start of each level, wave `0` processes the initial land cells (reaching distance `1` water cells), wave `1` reaches distance `2`, and so on. When the queue empties, `dist` holds the maximum distance.

```java
// dsa/problems/Graphs/FarthestWaterCell.java
public int maxDistanceFromLand(int[][] grid) {
    int n = grid.length;
    Deque<int[]> q = new ArrayDeque<>();
    for (int r = 0; r < n; r++) {
        for (int c = 0; c < n; c++) {
            if (grid[r][c] == 1) q.add(new int[]{r, c});
        }
    }
    if (q.isEmpty() || q.size() == n * n) return -1;
    int dist = -1;
    while (!q.isEmpty()) {
        int sz = q.size();
        dist++;
        for (int i = 0; i < sz; i++) {
            int[] cur = q.poll();
            for (int[] d : DIRS) {
                int nr = cur[0] + d[0], nc = cur[1] + d[1];
                if (nr >= 0 && nr < n && nc >= 0 && nc < n && grid[nr][nc] == 0) {
                    grid[nr][nc] = 1;
                    q.add(new int[]{nr, nc});
                }
            }
        }
    }
    return dist;
}
```

**Dry Run:**  
`grid = [[1,0,1],[0,0,0],[1,0,1]]`:
- `q` starts with 4 corners. `dist = -1`.
- Level 1 (`dist = 0`): corners enqueue `(0,1), (1,0), (1,2), (2,1)`.
- Level 2 (`dist = 1`): those 4 enqueue `(1,1)`.
- Level 3 (`dist = 2`): `(1,1)` has no unvisited `0` neighbors. Loop ends, returns `2`.

**Complexity:**
- **Time:** $O(N^2)$ — each cell is enqueued at most once.
- **Space:** $O(N^2)$ — BFS queue.

**Edge Cases Checklist:**
- [ ] All `0`s (`q.isEmpty()`) -> `-1`
- [ ] All `1`s (`q.size() == n * n`) -> `-1`

**Follow-Up Variations:**
- *Return coordinates of the farthest cell:* Track `lastPolled` inside the BFS loop.

**Also Solve:** [Problem 1: Nearest Zero Distance](#problem-1-nearest-zero-distance-in-binary-matrix-easy--pattern-multi-source-bfs)

**Verified:** Unit tests (2 cases) passed on JDK `25.0.1`.

---

### Problem 5: Shortest Path in Grid with Up to $K$ Obstacle Eliminations (`Hard` | Pattern: `State-Space BFS`)

> **See also:** LeetCode 1293 — Shortest Path in a Grid with Obstacles Elimination

**Statement:**  
Given an `m x n` binary grid (`0` = open cell, `1` = obstacle) and an integer `k`, you start at `(0, 0)` and want to reach `(m - 1, n - 1)` in the minimum number of 4-directional steps. You may pass through at most `k` obstacles along the path. Return the minimum number of steps, or `-1` if impossible.

**Examples:**
- **Example 1:** `grid = [[0,0,0],[1,1,0],[0,0,0],[0,1,1],[0,0,0]], k = 1` -> `6`
- **Example 2:** `grid = [[0,1,1],[1,1,1],[1,0,0]], k = 1` -> `-1`

**Constraints:**
- $1 \le m, n \le 40$
- $0 \le k \le m \cdot n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Visiting `(r, c)` with more remaining eliminations `rem` is strictly better than visiting `(r, c)` with fewer remaining eliminations.
2. **Data structure:** `int[m][n]` `maxRem` initialized to `-1` + `ArrayDeque<int[]>` storing `{r, c, rem}`.
3. **Algorithm sketch:** If `k >= m + n - 2`, the Manhattan path itself is valid in `m + n - 2` steps! Otherwise run level BFS; only enqueue `(nr, nc, nrem)` if `nrem >= 0 && nrem > maxRem[nr][nc]`.

</details>

**Approach:**  
A naive `boolean[m][n]` visited array fails because a longer path that saves eliminations might be needed to break through a wall near the destination. Storing `maxRem[r][c]` (the highest remaining `k` seen at `(r, c)` so far) prunes any strictly worse state in $O(1)$ while keeping space $O(M \cdot N)$.

```java
// dsa/problems/Graphs/ShortestPathWithKEliminations.java
public int shortestPathWithK(int[][] grid, int k) {
    int m = grid.length, n = grid[0].length;
    if (m == 1 && n == 1) return 0;
    if (k >= m + n - 2) return m + n - 2;
    int[][] maxRem = new int[m][n];
    for (int[] row : maxRem) Arrays.fill(row, -1);
    Deque<int[]> q = new ArrayDeque<>();
    maxRem[0][0] = k;
    q.add(new int[]{0, 0, k});
    int steps = 0;
    while (!q.isEmpty()) {
        int sz = q.size();
        steps++;
        for (int i = 0; i < sz; i++) {
            int[] cur = q.poll();
            int r = cur[0], c = cur[1], rem = cur[2];
            for (int[] d : DIRS) {
                int nr = r + d[0], nc = c + d[1];
                if (nr < 0 || nr >= m || nc < 0 || nc >= n) continue;
                int nrem = rem - grid[nr][nc];
                if (nrem < 0 || nrem <= maxRem[nr][nc]) continue;
                if (nr == m - 1 && nc == n - 1) return steps;
                maxRem[nr][nc] = nrem;
                q.add(new int[]{nr, nc, nrem});
            }
        }
    }
    return -1;
}
```

**Dry Run:**  
In Example 1 (`k = 1`), `(0,0) -> (0,1) -> (0,2) -> (1,2) -> (2,2)` reaches `(2,2)` with `rem = 1`, or `(0,0) -> (1,0)` uses `1` obstacle (`rem = 0`) and goes `(2,0) -> (3,0) -> (4,0)`? Wait: `(0,0)->(1,0)->(2,0)->(3,0)->(4,0)->(4,1)->(4,2)` takes `6` steps and uses only `1` elimination at `(1,0)`.

**Complexity:**
- **Time:** $O(M \cdot N \cdot K)$ — each cell can be improved at most $K + 1$ times.
- **Space:** $O(M \cdot N)$ — `maxRem` is $M \times N$, and queue size is bounded by $O(M \cdot N \cdot K)$.

**Edge Cases Checklist:**
- [ ] `1 x 1` grid -> returns `0`
- [ ] `k >= m + n - 2` -> immediate $O(1)$ shortcut `m + n - 2`

**Follow-Up Variations:**
- *Weighted obstacle costs:* Switch from BFS to Dijkstra (`PriorityQueue`) minimizing total cost.

**Also Solve:** [06: Shortest Paths](./06-shortest-paths.md)

**Verified:** Unit tests (2 cases) + max-constraint timing (`40 x 40, k = 20`, `~0 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Running single-source BFS from every cell | $O((M \cdot N)^2)$ TLE | Seed all sources into the queue at `t = 0` |
| Incrementing `minutes` even when `fresh == 0` | Off-by-one (`+1`) answer | Guard `while (!q.isEmpty() && fresh > 0)` |
| Using `boolean[m][n]` for `(r, c, rem)` state BFS | Misses valid path needing more remaining `k` | Use `int[][] maxRem` initialized to `-1` |
| Forgetting `q.isEmpty()` check in farthest-land problem | Returns `0` instead of `-1` | Check `q.isEmpty() || q.size() == n * n` first |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is multi-source BFS equivalent to adding a virtual super-source connected to all sources with weight 0?</summary>

A virtual super-source at distance `0` would relax all actual sources to distance `0` in one step. Enqueuing all actual sources at `dist = 0` skips the virtual node and produces the exact same BFS layers.

</details>

<details>
<summary>2. Why does maxRem[r][c] work in Problem 5 instead of a 3D boolean[m][n][k+1]?</summary>

Because BFS explores in non-decreasing order of `steps`. Any later visit to `(r, c)` has `steps >= earlierSteps`, so it can only ever beat the earlier visit if it arrives with **strictly more** remaining eliminations (`nrem > maxRem[nr][nc]`).

</details>

## 10. Quick Revise Card
- **Recognise:** Nearest source / simultaneous spread -> Multi-source BFS; `t` minutes -> `sz = q.size()`; Resource budget -> `maxRem[r][c]`.
- **Core Template (~10 lines):**
```java
// dsa/templates/MultiSourceQuick.java
// Enqueue all sources with dist = 0, then:
while (!q.isEmpty() && remaining > 0) {
    int sz = q.size();
    steps++;
    for (int i = 0; i < sz; i++) { /* expand 4-dirs */ }
}
```
- **Complexity:** Time $O(M \cdot N)$ ($O(M \cdot N \cdot K)$ with $K$ states) | Space $O(M \cdot N)$
- **Three Pitfalls:** (1) Single-source loop TLE; (2) Off-by-one minute count; (3) `boolean[m][n]` on state-space BFS.
- **60-Second Spoken Recap:** "Multi-source BFS enqueues all starting sources at layer 0 so the wavefront reaches every cell from its nearest source in one $O(M \cdot N)$ pass. Level-size batching tracks exact time steps, and `maxRem[r][c]` prunes dominated states in $K$-elimination grid paths."
- **Flashcards:**
  - **Q1:** What is the time complexity of finding the nearest `0` for every cell in an $M \times N$ grid? **A1:** $O(M \cdot N)$.
  - **Q2:** Why snapshot `int sz = q.size()` before the inner loop? **A2:** To separate the current wavefront layer from newly enqueued next-layer cells.
  - **Q3:** How do you find the shortest bridge between two islands? **A3:** DFS/BFS one island to enqueue all its cells, then run multi-source BFS until hitting the second island.
  - **Q4:** What is the $O(1)$ shortcut in $K$-obstacle elimination? **A4:** If `k >= m + n - 2`, return `m + n - 2`.
  - **Q5:** Why must `maxRem` check `nrem <= maxRem[nr][nc]`? **A5:** Equal or fewer remaining eliminations at a later/equal step is strictly dominated.

## 11. Further Reading
- [02: Connected Components and Flood Fill on Grids](./02-connected-components-and-flood-fill-on-grids.md)
- [06: Shortest Paths](./06-shortest-paths.md)

---

**Navigation:** [<- Previous](./02-connected-components-and-flood-fill-on-grids.md) | [Module Index](./README.md) | [Next ->](./04-cycle-detection-directed-and-undirected.md)
