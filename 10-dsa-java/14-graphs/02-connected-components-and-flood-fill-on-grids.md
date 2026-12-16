# 02 — Connected Components and Flood Fill on Grids

> Partition graphs and 2D grids into connected regions using `DIRS` offsets, border elimination, and component-ID labeling.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [01: BFS and DFS Patterns](./01-bfs-and-dfs-patterns.md) |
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
- **Definition:** A connected component in an undirected graph is a maximal set of mutually reachable vertices. On a 2D grid, cells of the same type sharing a side (4-directional) or corner (8-directional) form components, and traversing one is called **flood fill**.
- **Problem-Statement Signals:**
  - *Count islands / regions / clusters* -> Outer loop over all cells/vertices; launch DFS/BFS whenever an unvisited cell is found.
  - *Recolor a contiguous region* -> Flood fill from `(sr, sc)` matching `oldColor`.
  - *Enclosed regions / surrounded islands* -> Flood-fill from the grid boundary first to eliminate border-touching components.
  - *Flip one cell to merge adjacent islands* -> Label each island with a unique `id >= 2` and store `area[id]`.

## 2. Core Idea & Intuition
```
Grid as an Implicit Graph:
  (r-1, c)
     |
(r, c-1) -- (r, c) -- (r, c+1)
     |
  (r+1, c)

DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}}
```

Instead of building an adjacency list of $m \cdot n$ cells, we compute neighbors on the fly with `DIRS`, checking `nr >= 0 && nr < m && nc >= 0 && nc < n`. Mutating the grid in place (or using `boolean[][] visited`) ensures each cell is visited $O(1)$ times.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `private static final int[][] DIRS` | 4-directional `(dr, dc)` offsets | $O(1)$ | Forgetting bounds check `0 <= nr < m` |
| `ArrayDeque<int[]>` | Iterative BFS/DFS over grid `(r, c)` | $O(1)$ per cell | Avoid recursive DFS on $500 \times 500$ grids (stack overflow) |
| `int[] area` + component IDs (`>= 2`) | Stores area of each labeled island | $O(1)$ lookup | Start IDs at `2` so they don't collide with `0`/`1` |

## 4. The Template(s)
```java
// dsa/templates/GridFloodFillTemplate.java
private static final int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

public int floodComponent(int[][] grid, int sr, int sc) {
    int m = grid.length, n = grid[0].length;
    Deque<int[]> q = new ArrayDeque<>();
    grid[sr][sc] = 0; // mark visited in-place
    q.add(new int[]{sr, sc});
    int area = 0;
    while (!q.isEmpty()) {
        int[] cur = q.poll();
        area++;
        for (int[] d : DIRS) {
            int nr = cur[0] + d[0], nc = cur[1] + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                grid[nr][nc] = 0;
                q.add(new int[]{nr, nc});
            }
        }
    }
    return area;
}
```

## 5. Variations & How the Template Changes
- **8-Directional Connectivity:** Add `{1, 1}, {1, -1}, {-1, 1}, {-1, -1}` to `DIRS`.
- **Preserve Input Grid:** Use `boolean[][] visited = new boolean[m][n]` instead of mutating `grid[r][c]`.
- **Border-First Elimination:** Loop over `r = 0`, `r = m - 1`, `c = 0`, `c = n - 1` and flood-fill any border-connected land before counting interior components.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Graph Components** | $O(V + E)$ | $O(V + E)$ | Adjacency list + `visited[V]` |
| **Grid Flood Fill (In-Place)** | $O(M \cdot N)$ | $O(M \cdot N)$ | Worst-case queue/stack holds all cells |

## 7. Practice Problems

### Problem 1: Count Connected Components in Undirected Graph (`Easy` | Pattern: `Connected Components BFS`)

> **See also:** LeetCode 323 — Number of Connected Components in an Undirected Graph

**Statement:**  
Given `n` vertices (`0` to `n - 1`) and an undirected edge list `edges`, return the number of connected components in the graph.

**Examples:**
- **Example 1:** `n = 5, edges = [[0,1],[1,2],[3,4]]` -> `2`
- **Example 2:** `n = 5, edges = [[0,1],[1,2],[2,3],[3,4]]` -> `1`

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{edges.length} \le 2 \cdot 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Count how many times a fresh traversal must be started to cover all vertices.
2. **Data structure:** `Toolbox.buildUndirectedGraph` + `boolean[n]` + `ArrayDeque<Integer>`.
3. **Algorithm sketch:** Iterate `i = 0..n-1`. If `!vis[i]`, increment `count` and run BFS/DFS to mark all vertices in `i`'s component.

</details>

**Approach:**  
Each BFS from an unvisited vertex `i` marks every vertex in `i`'s connected component. Therefore, the number of BFS launches equals the number of connected components.

```java
// dsa/problems/Graphs/CountComponents.java
public int countComponents(int n, int[][] edges) {
    List<List<Integer>> adj = Toolbox.buildUndirectedGraph(n, edges);
    boolean[] vis = new boolean[n];
    int count = 0;
    Deque<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        if (!vis[i]) {
            count++;
            vis[i] = true;
            q.add(i);
            while (!q.isEmpty()) {
                int u = q.poll();
                for (int v : adj.get(u)) {
                    if (!vis[v]) {
                        vis[v] = true;
                        q.add(v);
                    }
                }
            }
        }
    }
    return count;
}
```

**Dry Run:**  
`n = 5, edges = [[0,1],[1,2],[3,4]]`:
- `i = 0`: unvisited -> `count = 1`, BFS marks `0, 1, 2`.
- `i = 1, 2`: already visited.
- `i = 3`: unvisited -> `count = 2`, BFS marks `3, 4`. Returns `2`.

**Complexity:**
- **Time:** $O(V + E)$ — each vertex and edge is inspected once.
- **Space:** $O(V + E)$ — adjacency list and `vis` array.

**Edge Cases Checklist:**
- [ ] `edges` empty -> returns `n`
- [ ] Single vertex `n = 1` -> returns `1`

**Follow-Up Variations:**
- *Dynamic edge additions:* Use `Toolbox.DSU` and query `dsu.components()` in $O(1)$.

**Also Solve:** [08: Union-Find (DSU) Patterns](./08-union-find-dsu-patterns.md)

**Verified:** Unit tests (2 cases) passed on JDK `25.0.1`.

---

### Problem 2: 4-Directional Flood Fill Recoloring (`Easy` | Pattern: `Grid Flood Fill`)

> **See also:** LeetCode 733 — Flood Fill

**Statement:**  
Given an `m x n` integer matrix `image`, a starting cell `(sr, sc)`, and a target `newColor`, replace the color of `(sr, sc)` and all cells 4-directionally connected to it that share the exact same original color as `image[sr][sc]` with `newColor`. Return the modified `image`.

**Examples:**
- **Example 1:** `image = [[1,1,1],[1,1,0],[1,0,1]], sr = 1, sc = 1, newColor = 2` -> `[[2,2,2],[2,2,0],[2,0,1]]`
- **Example 2:** `image = [[0,0,0],[0,0,0]], sr = 0, sc = 0, newColor = 0` -> `[[0,0,0],[0,0,0]]`

**Constraints:**
- $1 \le m, n \le 500$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Classic 4-directional flood fill on a grid.
2. **Data structure:** `ArrayDeque<int[]>`.
3. **Algorithm sketch:** Guard `if (oldColor == newColor) return image;` first—otherwise BFS/DFS without a `visited` array would loop forever!

</details>

**Approach:**  
Record `oldColor = image[sr][sc]`. If `oldColor == newColor`, return immediately so we don't revisit already-recolored cells. Otherwise, recolor on enqueue and explore 4-directional neighbors matching `oldColor`.

```java
// dsa/problems/Graphs/FloodFill.java
public int[][] floodFill(int[][] image, int sr, int sc, int newColor) {
    int oldColor = image[sr][sc];
    if (oldColor == newColor) return image;
    int m = image.length, n = image[0].length;
    Deque<int[]> q = new ArrayDeque<>();
    image[sr][sc] = newColor;
    q.add(new int[]{sr, sc});
    while (!q.isEmpty()) {
        int[] cur = q.poll();
        for (int[] d : DIRS) {
            int nr = cur[0] + d[0], nc = cur[1] + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n && image[nr][nc] == oldColor) {
                image[nr][nc] = newColor;
                q.add(new int[]{nr, nc});
            }
        }
    }
    return image;
}
```

**Dry Run:**  
`image = [[1,1,1],[1,1,0],[1,0,1]], sr = 1, sc = 1, newColor = 2`:
- `oldColor = 1`. Recolor `(1,1)` to `2`, enqueue.
- Neighbors `(0,1), (2,1)`? `(2,1)` is `0`, skipped. `(0,1), (1,0)` are `1`, recolored to `2` and enqueued.
- Continues until `(0,0), (0,2), (2,0)` are also `2`. Bottom-right `1` at `(2,2)` is untouched.

**Complexity:**
- **Time:** $O(M \cdot N)$ — each cell is recolored at most once.
- **Space:** $O(M \cdot N)$ — worst-case queue size.

**Edge Cases Checklist:**
- [ ] `oldColor == newColor` (must early-return!)
- [ ] `1 x 1` grid

**Follow-Up Variations:**
- *Color the boundary only:* Only change cells that have at least one 4-neighbor outside the grid or with a different original color (requires `boolean[][] visited`).

**Also Solve:** [Problem 3: Largest Island Area](#problem-3-largest-island-area-medium--pattern-grid-component-area)

**Verified:** Unit test (3 rows verified) passed on JDK `25.0.1`.

---

### Problem 3: Largest Island Area (`Medium` | Pattern: `Grid Component Area`)

> **See also:** LeetCode 695 — Max Area of Island

**Statement:**  
Given an `m x n` binary grid where `1` represents land and `0` represents water, an island is a maximal 4-directionally connected group of `1`s. Return the maximum area (number of cells) of any island in `grid`, or `0` if there is no land.

**Examples:**
- **Example 1:** `grid = [[0,1,1,0],[0,1,1,0],[0,0,0,1]]` -> `4`
- **Example 2:** `grid = [[0,0],[0,0]]` -> `0`

**Constraints:**
- $1 \le m, n \le 500$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Compute the size of every `1`-component and take the maximum.
2. **Data structure:** `ArrayDeque<int[]>` iterative DFS (safe for $500 \times 500$ grids).
3. **Algorithm sketch:** Scan every `(r, c)`. When `grid[r][c] == 1`, sink it to `0`, push onto stack, and count popped cells.

</details>

**Approach:**  
Using an explicit `ArrayDeque` stack avoids `StackOverflowError` on a $500 \times 500$ snaking island (depth $250{,}000$). Sinking `grid[nr][nc] = 0` right before pushing guarantees each land cell is pushed once.

```java
// dsa/problems/Graphs/MaxAreaIsland.java
public int maxAreaOfIsland(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    int best = 0;
    Deque<int[]> stack = new ArrayDeque<>();
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (grid[r][c] == 1) {
                grid[r][c] = 0;
                stack.push(new int[]{r, c});
                int area = 0;
                while (!stack.isEmpty()) {
                    int[] cur = stack.pop();
                    area++;
                    for (int[] d : DIRS) {
                        int nr = cur[0] + d[0], nc = cur[1] + d[1];
                        if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                            grid[nr][nc] = 0;
                            stack.push(new int[]{nr, nc});
                        }
                    }
                }
                if (area > best) best = area;
            }
        }
    }
    return best;
}
```

**Dry Run:**  
`grid = [[0,1,1,0],[0,1,1,0],[0,0,0,1]]`:
- First land at `(0,1)`: sinks `(0,1), (0,2), (1,1), (1,2)` -> `area = 4`, `best = 4`.
- Next land at `(2,3)`: sinks `(2,3)` -> `area = 1`, `best` stays `4`.

**Complexity:**
- **Time:** $O(M \cdot N)$ — each cell is visited at most once.
- **Space:** $O(M \cdot N)$ — explicit stack in the worst case.

**Edge Cases Checklist:**
- [ ] All zeros -> returns `0`
- [ ] Entire grid is `1`s -> returns `m * n`

**Follow-Up Variations:**
- *Read-only grid:* Use a `boolean[m][n]` `visited` array instead of mutating `grid`.

**Also Solve:** [Problem 5: Making a Large Island](#problem-5-making-a-large-island-by-flipping-one-water-cell-hard--pattern-component-id-labeling)

**Verified:** Unit tests (2 cases) passed on JDK `25.0.1`.

---

### Problem 4: Count Closed Islands (`Medium` | Pattern: `Border Elimination Flood Fill`)

> **See also:** LeetCode 1254 — Number of Closed Islands

**Statement:**  
Given an `m x n` grid where `0` represents land and `1` represents water, a **closed island** is a 4-directionally connected component of `0`s that is completely surrounded by `1`s (i.e., none of its cells lie on the top, bottom, left, or right border of the grid). Return the number of closed islands.

**Examples:**
- **Example 1:** `grid = [[1,1,1,1,1],[1,0,0,0,1],[1,0,1,0,1],[1,1,1,1,1]]` -> `1` (*Explanation: The ring of `0`s is entirely inside the border of `1`s.*)
- **Example 2:** `grid = [[0,0,1],[1,0,1],[1,1,1]]` -> `0` (*Explanation: The `0`-component touches the top/left border.*)

**Constraints:**
- $1 \le m, n \le 500$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Any `0`-component touching the border is disqualified.
2. **Data structure:** In-place flood fill with `ArrayDeque<int[]>`.
3. **Algorithm sketch:** First flood-fill (convert `0 -> 1`) every `0` on the 4 borders. Then count remaining `0`-components in the interior.

</details>

**Approach:**  
Eliminating all border-connected `0`s first turns the problem into standard island counting on the interior `[1..m-2] x [1..n-2]`. Every remaining `0`-component is guaranteed to be strictly surrounded by water.

```java
// dsa/problems/Graphs/ClosedIslands.java
public int closedIsland(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    for (int r = 0; r < m; r++) {
        if (grid[r][0] == 0) markWater(grid, r, 0);
        if (grid[r][n - 1] == 0) markWater(grid, r, n - 1);
    }
    for (int c = 0; c < n; c++) {
        if (grid[0][c] == 0) markWater(grid, 0, c);
        if (grid[m - 1][c] == 0) markWater(grid, m - 1, c);
    }
    int count = 0;
    for (int r = 1; r < m - 1; r++) {
        for (int c = 1; c < n - 1; c++) {
            if (grid[r][c] == 0) {
                count++;
                markWater(grid, r, c);
            }
        }
    }
    return count;
}
```

**Dry Run:**  
In Example 1, all 4 borders contain only `1`s, so the border pass changes nothing. In the interior, `(1, 1)` triggers `count = 1` and `markWater` fills the entire `0`-ring. Returns `1`.

**Complexity:**
- **Time:** $O(M \cdot N)$ — each cell is flipped at most once.
- **Space:** $O(M \cdot N)$ — BFS queue inside `markWater`.

**Edge Cases Checklist:**
- [ ] `m <= 2` or `n <= 2` -> every cell is on a border, returns `0`
- [ ] All `0`s -> border pass converts all to `1`, returns `0`

**Follow-Up Variations:**
- *Surrounded Regions:* Same two-pass pattern—protect border `'O'`s by marking them `'#'`, flip remaining `'O'`s to `'X'`, then restore `'#'` to `'O'`.

**Also Solve:** [Problem 3: Largest Island Area](#problem-3-largest-island-area-medium--pattern-grid-component-area)

**Verified:** Unit test (1 case) passed on JDK `25.0.1`.

---

### Problem 5: Making a Large Island by Flipping One Water Cell (`Hard` | Pattern: `Component-ID Labeling`)

> **See also:** LeetCode 827 — Making A Large Island

**Statement:**  
Given an `n x n` binary grid (`1` = land, `0` = water), you are allowed to change **at most one** `0` to `1`. Return the maximum possible area of a 4-directionally connected island after this operation.

**Examples:**
- **Example 1:** `grid = [[1,0],[0,1]]` -> `3` (*Explanation: Flipping either `0` merges the two size-1 islands into size 3.*)
- **Example 2:** `grid = [[1,1],[1,0]]` -> `4`
- **Example 3:** `grid = [[1,1],[1,1]]` -> `4` (*Explanation: No `0` exists to flip.*)

**Constraints:**
- $1 \le n \le 500$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Trying each `0` and running a fresh BFS would take $O(N^4)$, too slow for $N = 500$.
2. **Data structure:** Label each island with a unique ID `2, 3, ...` directly in `grid`, and record its size in `int[] area`.
3. **Algorithm sketch:** Pass 1: label every island and compute `best = max(area[id])`. Pass 2: for every `0` cell, sum `1 +` the areas of **distinct** neighboring island IDs (at most 4 neighbors).

</details>

**Approach:**  
Precomputing component IDs (`id >= 2`) and `area[id]` reduces each candidate `0`-flip to an $O(1)$ check of its 4 neighbors. Because two neighbors of the same `0` cell might belong to the *same* island, we deduplicate the up to 4 neighbor IDs using a tiny 4-element `seen` array (avoiding `HashSet<Integer>` boxing overhead).

```java
// dsa/problems/Graphs/LargestIslandAfterFlip.java
public int largestIsland(int[][] grid) {
    int n = grid.length;
    int[] area = new int[n * n + 2];
    int id = 2;
    int best = 0;
    Deque<int[]> q = new ArrayDeque<>();
    for (int r = 0; r < n; r++) {
        for (int c = 0; c < n; c++) {
            if (grid[r][c] == 1) {
                grid[r][c] = id;
                q.add(new int[]{r, c});
                int sz = 0;
                while (!q.isEmpty()) {
                    int[] cur = q.poll();
                    sz++;
                    for (int[] d : DIRS) {
                        int nr = cur[0] + d[0], nc = cur[1] + d[1];
                        if (nr >= 0 && nr < n && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                            grid[nr][nc] = id;
                            q.add(new int[]{nr, nc});
                        }
                    }
                }
                area[id] = sz;
                if (sz > best) best = sz;
                id++;
            }
        }
    }
    int[] seen = new int[4];
    for (int r = 0; r < n; r++) {
        for (int c = 0; c < n; c++) {
            if (grid[r][c] == 0) {
                int cnt = 0, total = 1;
                for (int[] d : DIRS) {
                    int nr = r + d[0], nc = c + d[1];
                    if (nr >= 0 && nr < n && nc >= 0 && nc < n && grid[nr][nc] > 1) {
                        int nid = grid[nr][nc];
                        boolean dup = false;
                        for (int i = 0; i < cnt; i++) {
                            if (seen[i] == nid) { dup = true; break; }
                        }
                        if (!dup) {
                            seen[cnt++] = nid;
                            total += area[nid];
                        }
                    }
                }
                if (total > best) best = total;
            }
        }
    }
    return best;
}
```

**Dry Run:**  
`grid = [[1,0],[0,1]]`:
- Pass 1: `(0,0)` labeled `2` (`area[2] = 1`); `(1,1)` labeled `3` (`area[3] = 1`); `best = 1`.
- Pass 2: at `(0,1)`, neighbors are `2` and `3` (distinct) -> `total = 1 + 1 + 1 = 3` -> `best = 3`.

**Complexity:**
- **Time:** $O(N^2)$ — two linear grid passes.
- **Space:** $O(N^2)$ — `area` array and BFS queue.

**Edge Cases Checklist:**
- [ ] All `1`s (no `0`s to flip; Pass 1 sets `best = n * n`)
- [ ] All `0`s (Pass 2 returns `1`)
- [ ] A `0` touching the same island on two sides (deduplicated via `seen`)

**Follow-Up Variations:**
- *Allow flipping `k` cells:* Cannot be solved by simple component-ID merging; requires dynamic connectivity or shortest bridge/DP depending on `k`.

**Also Solve:** [03: Multi-Source BFS and Level BFS](./03-multi-source-bfs-and-level-bfs.md)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`500 x 500`, `~5 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Recursive DFS on $500 \times 500$ grid | `StackOverflowError` | Use iterative `ArrayDeque` BFS or DFS |
| Not guarding `oldColor == newColor` in flood fill | Infinite loop | Early-return when `oldColor == newColor` |
| Counting duplicate neighbor island IDs when flipping `0` | Overcounted merged island area | Deduplicate the up to 4 neighbor IDs |
| Starting component IDs at `1` | Collides with unvisited land value `1` | Start component IDs at `2` |

## 9. Interview Questions & Answers
<details>
<summary>1. When should you prefer iterative BFS/DFS over recursive DFS on grids?</summary>

Always prefer iterative `ArrayDeque` when $M \cdot N > 10{,}000$ (e.g., $500 \times 500 = 250{,}000$), because a snaking island can recurse $250{,}000$ frames deep and crash with `StackOverflowError` on the JVM's default ~1 MB stack.

</details>

<details>
<summary>2. Why start component IDs at 2 in Making a Large Island?</summary>

Because `0` represents water and `1` represents unvisited land. Starting IDs at `2` lets us reuse the input `grid` both as the visited marker and the component-ID lookup table with zero extra $N \times N$ allocation.

</details>

## 10. Quick Revise Card
- **Recognise:** Islands/regions -> Grid flood fill; Surrounded regions -> Border-first flood fill; Merge on 1 flip -> Component-ID labeling.
- **Core Template (~10 lines):**
```java
// dsa/templates/GridBfsQuick.java
private static final int[][] DIRS = {{1,0},{-1,0},{0,1},{0,-1}};
// Mark grid[nr][nc] = 0 BEFORE q.add(new int[]{nr, nc});
```
- **Complexity:** Time $O(M \cdot N)$ | Space $O(M \cdot N)$
- **Three Pitfalls:** (1) `StackOverflowError` from recursion; (2) `oldColor == newColor` infinite loop; (3) Duplicate neighbor island IDs.
- **60-Second Spoken Recap:** "Grid connectivity problems treat cells as vertices with implicit 4-directional `DIRS` edges. We use iterative `ArrayDeque` to avoid stack overflow, flood-fill from borders first for closed-island problems, and label islands with IDs `>= 2` when merging components."
- **Flashcards:**
  - **Q1:** Why use `ArrayDeque` instead of recursion on $500 \times 500$ grids? **A1:** Worst-case path depth is $250{,}000$, which overflows the JVM call stack.
  - **Q2:** How do you find closed islands? **A2:** Flood-fill all `0`s touching the 4 borders first, then count remaining `0`-components.
  - **Q3:** What is the time complexity of `Making a Large Island` using component-ID labeling? **A3:** $O(N^2)$.
  - **Q4:** Why check `oldColor == newColor` in flood fill? **A4:** Without it, in-place recoloring loops infinitely.
  - **Q5:** How many distinct islands can a single flipped `0` cell merge? **A5:** At most 4 (top, bottom, left, right).

## 11. Further Reading
- [03: Multi-Source BFS and Level BFS](./03-multi-source-bfs-and-level-bfs.md)
- [08: Union-Find (DSU) Patterns](./08-union-find-dsu-patterns.md)

---

**Navigation:** [<- Previous](./01-bfs-and-dfs-patterns.md) | [Module Index](./README.md) | [Next ->](./03-multi-source-bfs-and-level-bfs.md)
