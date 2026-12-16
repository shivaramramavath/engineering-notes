# 06 — Shortest Paths

> Select the right shortest-path algorithm by edge weights and graph size: BFS ($w = 1$), 0-1 BFS ($w \in \{0, 1\}$), Dijkstra ($w \ge 0$), Bellman-Ford ($w \in \mathbb{R}$ / $K$-stops), and Floyd-Warshall (all-pairs, $V \le 500$).

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [01: BFS and DFS Patterns](./01-bfs-and-dfs-patterns.md), [Module 11: Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md) |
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
- **Definition:** Finding minimum-weight paths between vertices. The optimal algorithm depends entirely on the **edge-weight domain** and whether you need **single-source** or **all-pairs** distances.
- **Problem-Statement Signals:**
  - *All weights = `1`* -> Standard BFS ($O(V + E)$).
  - *Weights $\in \{0, 1\}$* -> 0-1 BFS with `ArrayDeque` ($O(V + E)$).
  - *Non-negative weights ($w \ge 0$)* -> Dijkstra with `PriorityQueue` ($O((V + E) \log V)$).
  - *Negative weights, negative-cycle check, or at most $K$ edges* -> Bellman-Ford ($O(V \cdot E)$ or $O(K \cdot E)$).
  - *All-pairs shortest paths on small $V \le 500$* -> Floyd-Warshall ($O(V^3)$).

## 2. Core Idea & Intuition
```
Algorithm Decision Tree:
  Unweighted? ---------> BFS (ArrayDeque)                   O(V + E)
  Weights in {0, 1}? --> 0-1 BFS (addFirst / addLast)       O(V + E)
  Non-negative w >= 0? -> Dijkstra (PriorityQueue, long)    O((V + E) log V)
  Negative w or K-stop?-> Bellman-Ford (relax edges)        O(V * E)
  All-pairs, V <= 500? -> Floyd-Warshall (k-i-j triple)     O(V^3)
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `PriorityQueue<long[]>` | Dijkstra min-heap `{dist, node}` | $O(\log V)$ poll/add | Use `Comparator.comparingLong(a -> a[0])`, never subtraction! |
| `ArrayDeque<int[]>` | 0-1 BFS (`addFirst` for `0`, `addLast` for `1`) | $O(1)$ | Check `d > dist[u]` or relax on push |
| `long[] dist` | Prevents `int` overflow when summing weights | $O(V)$ | Guard `dist[u] != Long.MAX_VALUE` before adding |

## 4. The Template(s)
```java
// dsa/templates/ShortestPathsTemplate.java
// 1. Dijkstra with lazy deletion (stale-entry skip)
public long[] dijkstra(int n, List<List<int[]>> adj, int src) {
    long[] dist = new long[n];
    Arrays.fill(dist, Long.MAX_VALUE);
    dist[src] = 0;
    PriorityQueue<long[]> pq = new PriorityQueue<>(Comparator.comparingLong(a -> a[0]));
    pq.add(new long[]{0L, src});
    while (!pq.isEmpty()) {
        long[] top = pq.poll();
        long d = top[0];
        int u = (int) top[1];
        if (d > dist[u]) continue; // skip stale heap entry
        for (int[] e : adj.get(u)) {
            int v = e[0], w = e[1];
            if (d + w < dist[v]) {
                dist[v] = d + w;
                pq.add(new long[]{dist[v], v});
            }
        }
    }
    return dist;
}

// 2. Floyd-Warshall (k MUST be the outermost loop!)
public void floydWarshall(long[][] dist, int n, long INF) {
    for (int k = 0; k < n; k++) {
        for (int i = 0; i < n; i++) {
            if (dist[i][k] == INF) continue;
            for (int j = 0; j < n; j++) {
                if (dist[k][j] < INF && dist[i][k] + dist[k][j] < dist[i][j]) {
                    dist[i][j] = dist[i][k] + dist[k][j];
                }
            }
        }
    }
}
```

## 5. Variations & How the Template Changes
- **0-1 BFS:** Push `w == 0` neighbors to the front (`dq.addFirst`) and `w == 1` neighbors to the back (`dq.addLast`). This keeps the deque sorted by distance without a `PriorityQueue`.
- **Bellman-Ford for $K$ Stops:** Clone `dist` into `next` each round (`long[] next = dist.clone()`) so paths don't chain more than 1 edge within a single round.
- **Negative Cycle Detection:** Run one extra ($V$-th) relaxation pass in Bellman-Ford; if any edge still relaxes, a negative cycle is reachable.

## 6. Complexity Analysis
| Algorithm | Time | Space | Edge Weights |
| :--- | :---: | :---: | :--- |
| **BFS** | $O(V + E)$ | $O(V)$ | Unit (`1`) |
| **0-1 BFS** | $O(V + E)$ | $O(V)$ | $\{0, 1\}$ |
| **Dijkstra (`PriorityQueue`)** | $O((V + E) \log V)$ | $O(V + E)$ | Non-negative ($w \ge 0$) |
| **Bellman-Ford** | $O(V \cdot E)$ | $O(V)$ | Any (detects negative cycles) |
| **Floyd-Warshall** | $O(V^3)$ | $O(V^2)$ | Any (no negative cycles) |

## 7. Practice Problems

### Problem 1: Network Signal Delay Time (`Easy` | Pattern: `Dijkstra`)

> **See also:** LeetCode 743 — Network Delay Time

**Statement:**  
There are `n` network nodes labeled `1` to `n` and directed weighted links `times[i] = [u, v, w]` where `w >= 0` is the transmission time from `u` to `v`. A signal is sent from node `k`. Return the minimum time it takes for **all** `n` nodes to receive the signal, or `-1` if at least one node is unreachable.

**Examples:**
- **Example 1:** `times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2` -> `2`
- **Example 2:** `times = [[1,2,1]], n = 2, k = 2` -> `-1`

**Constraints:**
- $1 \le n \le 100$
- $0 \le \text{times.length} \le 6000$, $0 \le w \le 100$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Single-source shortest paths with non-negative weights; answer is `max(dist[1..n])`.
2. **Data structure:** `1`-indexed `List<List<int[]>>` + `PriorityQueue<long[]>` + `long[n + 1] dist`.
3. **Algorithm sketch:** Run Dijkstra from `k`. Skip stale entries with `if (d > dist[u]) continue;`. At the end, if any `dist[i] == Long.MAX_VALUE`, return `-1`.

</details>

**Approach:**  
Java's `PriorityQueue` lacks an $O(\log V)$ `decreaseKey` operation (and `remove(Object)` is $O(V)$), so we push a new `{dist[v], v}` entry on every relaxation and discard stale popped entries with `if (d > dist[u]) continue;`.

```java
// dsa/problems/Graphs/NetworkDelayTime.java
public int networkDelayTime(int[][] times, int n, int k) {
    List<List<int[]>> adj = new ArrayList<>(n + 1);
    for (int i = 0; i <= n; i++) adj.add(new ArrayList<>());
    for (int[] e : times) adj.get(e[0]).add(new int[]{e[1], e[2]});

    long[] dist = new long[n + 1];
    Arrays.fill(dist, Long.MAX_VALUE);
    dist[k] = 0;
    PriorityQueue<long[]> pq = new PriorityQueue<>(Comparator.comparingLong(a -> a[0]));
    pq.add(new long[]{0L, k});
    while (!pq.isEmpty()) {
        long[] top = pq.poll();
        long d = top[0];
        int u = (int) top[1];
        if (d > dist[u]) continue;
        for (int[] edge : adj.get(u)) {
            int v = edge[0], w = edge[1];
            if (d + w < dist[v]) {
                dist[v] = d + w;
                pq.add(new long[]{dist[v], v});
            }
        }
    }
    long ans = 0;
    for (int i = 1; i <= n; i++) {
        if (dist[i] == Long.MAX_VALUE) return -1;
        if (dist[i] > ans) ans = dist[i];
    }
    return (int) ans;
}
```

**Dry Run:**  
`times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2`:
- `dist[2] = 0`, `pq = [(0, 2)]`.
- Poll `(0, 2)`: relax `1 -> 1`, `3 -> 1`.
- Poll `(1, 1)`: no outgoing edges.
- Poll `(1, 3)`: relax `4 -> 2`.
- Poll `(2, 4)`: done. `max(dist[1..4]) = 2`.

**Complexity:**
- **Time:** $O((V + E) \log V)$ — at most $E$ heap pushes.
- **Space:** $O(V + E)$ — adjacency list, `dist`, and heap.

**Edge Cases Checklist:**
- [ ] `n == 1` -> returns `0`
- [ ] Unreachable node -> `dist[i] == Long.MAX_VALUE` -> returns `-1`
- [ ] Zero-weight edges (`w == 0`) -> handled cleanly

**Follow-Up Variations:**
- *Dense graph ($E \approx V^2$):* Use $O(V^2)$ array-scan Dijkstra without a heap.

**Also Solve:** [Problem 5: Number of Shortest Paths](#problem-5-number-of-shortest-paths-modulo-109--7-hard--pattern-dijkstra--path-count-dp)

**Verified:** Unit tests (2 cases) + randomized Bellman-Ford stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 2: Minimum-Cost Grid Path with 0/1 Edge Weights (`Medium` | Pattern: `0-1 BFS`)

> **See also:** LeetCode 1368 — Minimum Cost to Make at Least One Valid Path in a Grid

**Statement:**  
Given an `m x n` grid where each cell contains an arrow (`1` = right, `2` = left, `3` = down, `4` = up), moving from `(r, c)` in the direction of its arrow costs `0`, while changing the arrow to move in any of the other 3 directions costs `1`. Return the minimum cost to travel from `(0, 0)` to `(m - 1, n - 1)`.

**Examples:**
- **Example 1:** `grid = [[1,1,1,1],[2,2,2,2],[1,1,1,1],[2,2,2,2]]` -> `3`
- **Example 2:** `grid = [[1,1,3],[3,2,2],[1,1,4]]` -> `0`

**Constraints:**
- $1 \le m, n \le 100$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every edge weight is strictly `0` or `1`—faster than Dijkstra!
2. **Data structure:** `ArrayDeque<int[]>` + `int[m][n] dist`.
3. **Algorithm sketch:** When relaxing `(r, c) -> (nr, nc)` with weight `w` (`0` if `grid[r][c] == d + 1`, else `1`), if `dist[r][c] + w < dist[nr][nc]`, update `dist` and call `addFirst` if `w == 0`, else `addLast`.

</details>

**Approach:**  
0-1 BFS maintains the deque invariant: all elements at the front have distance `d`, and all elements behind them have distance `d` or `d + 1`. Thus the first time `(m - 1, n - 1)` is polled from the front, `dist[m - 1][n - 1]` is guaranteed optimal in $O(M \cdot N)$ time.

```java
// dsa/problems/Graphs/MinCostGrid01Bfs.java
public int minCostGrid(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    int[][] dirs = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}}; // 1:R, 2:L, 3:D, 4:U
    int[][] dist = new int[m][n];
    for (int[] row : dist) Arrays.fill(row, Integer.MAX_VALUE);
    Deque<int[]> dq = new ArrayDeque<>();
    dist[0][0] = 0;
    dq.addFirst(new int[]{0, 0});
    while (!dq.isEmpty()) {
        int[] cur = dq.pollFirst();
        int r = cur[0], c = cur[1];
        if (r == m - 1 && c == n - 1) return dist[r][c];
        for (int d = 0; d < 4; d++) {
            int nr = r + dirs[d][0], nc = c + dirs[d][1];
            if (nr < 0 || nr >= m || nc < 0 || nc >= n) continue;
            int w = (grid[r][c] == d + 1) ? 0 : 1;
            if (dist[r][c] + w < dist[nr][nc]) {
                dist[nr][nc] = dist[r][c] + w;
                if (w == 0) dq.addFirst(new int[]{nr, nc});
                else dq.addLast(new int[]{nr, nc});
            }
        }
    }
    return dist[m - 1][n - 1];
}
```

**Dry Run:**  
In Example 2 (`[[1,1,3],[3,2,2],[1,1,4]]`), following the `0`-cost arrows `(0,0)->(0,1)->(0,2)->(1,2)->(1,1)->(1,0)->(2,0)->(2,1)->(2,2)` pushes every step via `addFirst`, reaching `(2,2)` with cost `0`.

**Complexity:**
- **Time:** $O(M \cdot N)$ — no $\log(MN)$ heap factor.
- **Space:** $O(M \cdot N)$ — `dist` matrix and deque.

**Edge Cases Checklist:**
- [ ] `1 x 1` grid -> returns `0`
- [ ] Path requiring multiple `1`-cost turns

**Follow-Up Variations:**
- *Arbitrary cell-change costs:* Replace 0-1 BFS with Dijkstra (`PriorityQueue`).

**Also Solve:** [03: Multi-Source BFS and Level BFS](./03-multi-source-bfs-and-level-bfs.md)

**Verified:** Unit tests (2 cases) passed on JDK `25.0.1`.

---

### Problem 3: Cheapest Flight with at Most $K$ Stops (`Medium` | Pattern: `K-Round Bellman-Ford`)

> **See also:** LeetCode 787 — Cheapest Flights Within K Stops

**Statement:**  
There are `n` cities (`0` to `n - 1`) connected by directed `flights[i] = [u, v, price]`. Given `src`, `dst`, and `k`, return the cheapest price from `src` to `dst` using **at most `k` intermediate stops** (i.e., at most `k + 1` flight segments), or `-1` if no such route exists.

**Examples:**
- **Example 1:** `n = 4, flights = [[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]], src = 0, dst = 3, k = 1` -> `700` (*Explanation: `0 -> 1 -> 3` uses 1 stop for `700`; `0 -> 1 -> 2 -> 3` costs `400` but uses 2 stops.*)
- **Example 2:** Same graph with `k = 2` -> `400`

**Constraints:**
- $1 \le n \le 100$
- $0 \le k < n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Edge-count-bounded shortest path = Bellman-Ford for exactly `k + 1` iterations!
2. **Data structure:** `long[n] dist` and a per-round snapshot `long[] next = dist.clone()`.
3. **Algorithm sketch:** Run `k + 1` rounds. In each round, read from `dist` and write into `next` so a single round never chains 2+ edges.

</details>

**Approach:**  
Cloning `dist` into `next` at the start of each iteration guarantees that after `step` rounds, `dist[v]` holds the cheapest cost using at most `step + 1` edges. Early-breaking when `!changed` avoids wasted rounds.

```java
// dsa/problems/Graphs/CheapestFlightKStops.java
public int findCheapestPrice(int n, int[][] flights, int src, int dst, int k) {
    long[] dist = new long[n];
    Arrays.fill(dist, Long.MAX_VALUE);
    dist[src] = 0;
    for (int step = 0; step <= k; step++) {
        long[] next = dist.clone();
        boolean changed = false;
        for (int[] f : flights) {
            int u = f[0], v = f[1], w = f[2];
            if (dist[u] != Long.MAX_VALUE && dist[u] + w < next[v]) {
                next[v] = dist[u] + w;
                changed = true;
            }
        }
        dist = next;
        if (!changed) break;
    }
    return dist[dst] == Long.MAX_VALUE ? -1 : (int) dist[dst];
}
```

**Dry Run:**  
Example 1 (`k = 1`, so 2 rounds):
- Init: `dist = [0, INF, INF, INF]`.
- Round 0 (1 edge): `next = [0, 100, INF, INF]`.
- Round 1 (2 edges): `next[2] = 200`, `next[3] = 700`. Loop stops -> returns `700`.

**Complexity:**
- **Time:** $O(K \cdot E)$ — at most `k + 1` passes over `flights`.
- **Space:** $O(V)$ — `dist` and `next` arrays.

**Edge Cases Checklist:**
- [ ] `k == 0` (direct flight only, 1 round)
- [ ] `dst` unreachable within `k + 1` edges -> returns `-1`

**Follow-Up Variations:**
- *Negative-weight cycle detection:* Run `n - 1` rounds without `clone()` and check if an `n`-th round still improves any edge.

**Also Solve:** [Problem 1: Network Signal Delay Time](#problem-1-network-signal-delay-time-easy--pattern-dijkstra)

**Verified:** Unit tests (2 cases) + randomized Bellman-Ford stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 4: City with Smallest Number of Reachable Neighbors (`Medium` | Pattern: `Floyd-Warshall`)

> **See also:** LeetCode 1334 — Find the City With the Smallest Number of Neighbors at a Threshold Distance

**Statement:**  
Given `n` cities (`0` to `n - 1`), undirected weighted roads `edges[i] = [u, v, w]`, and an integer `distanceThreshold`, count for each city `i` how many other cities `j != i` are reachable with shortest-path distance $\le \text{distanceThreshold}$. Return the city with the **smallest** such count (if multiple cities tie, return the one with the **largest** index).

**Examples:**
- **Example 1:** `n = 4, edges = [[0,1,3],[1,2,1],[1,3,4],[2,3,1]], distanceThreshold = 4` -> `3` (*Explanation: Cities `0` and `3` both reach 2 other cities within distance 4; tie-breaker picks `3 > 0`.*)

**Constraints:**
- $2 \le n \le 100$
- $1 \le w, \text{distanceThreshold} \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** All-pairs shortest paths with $n \le 100$ -> Floyd-Warshall!
2. **Data structure:** `long[n][n] dist` initialized to `INF = Long.MAX_VALUE / 4`, `0` on the diagonal.
3. **Algorithm sketch:** Run `k-i-j` triple loop. Then for each `i`, count `j != i` with `dist[i][j] <= distanceThreshold`, updating `bestCity` on `cnt <= minCount`.

</details>

**Approach:**  
Floyd-Warshall computes all-pairs shortest paths in ~10 lines of $O(N^3)$ code. Using `<=` in `if (cnt <= minCount)` automatically breaks ties in favor of the largest city index `i`.

```java
// dsa/problems/Graphs/SmallestReachableCity.java
public int findTheCity(int n, int[][] edges, int distanceThreshold) {
    long INF = Long.MAX_VALUE / 4;
    long[][] dist = new long[n][n];
    for (int i = 0; i < n; i++) {
        Arrays.fill(dist[i], INF);
        dist[i][i] = 0;
    }
    for (int[] e : edges) {
        dist[e[0]][e[1]] = Math.min(dist[e[0]][e[1]], e[2]);
        dist[e[1]][e[0]] = Math.min(dist[e[1]][e[0]], e[2]);
    }
    for (int k = 0; k < n; k++) {
        for (int i = 0; i < n; i++) {
            if (dist[i][k] == INF) continue;
            for (int j = 0; j < n; j++) {
                if (dist[k][j] < INF && dist[i][k] + dist[k][j] < dist[i][j]) {
                    dist[i][j] = dist[i][k] + dist[k][j];
                }
            }
        }
    }
    int bestCity = -1, minCount = Integer.MAX_VALUE;
    for (int i = 0; i < n; i++) {
        int cnt = 0;
        for (int j = 0; j < n; j++) {
            if (i != j && dist[i][j] <= distanceThreshold) cnt++;
        }
        if (cnt <= minCount) {
            minCount = cnt;
            bestCity = i;
        }
    }
    return bestCity;
}
```

**Dry Run:**  
In Example 1, `dist[0] = [0, 3, 4, 5]` (2 cities $\le 4$), `dist[3] = [5, 2, 1, 0]` (2 cities $\le 4$). `i = 0` sets `minCount = 2, bestCity = 0`; `i = 3` has `2 <= 2` -> `bestCity = 3`.

**Complexity:**
- **Time:** $O(N^3)$ — triple nested loop ($100^3 = 10^6$ ops).
- **Space:** $O(N^2)$ — `dist` matrix.

**Edge Cases Checklist:**
- [ ] Tie-breaking favors largest city index (`cnt <= minCount`)
- [ ] Parallel edges between `(u, v)` -> `Math.min` keeps the shortest

**Follow-Up Variations:**
- *Sparse graph with $N = 1000$:* Run Dijkstra from each of the $N$ vertices in $O(V(V + E) \log V)$.

**Also Solve:** [Problem 1: Network Signal Delay Time](#problem-1-network-signal-delay-time-easy--pattern-dijkstra)

**Verified:** Unit test (1 case) passed on JDK `25.0.1`.

---

### Problem 5: Number of Shortest Paths Modulo $10^9 + 7$ (`Hard` | Pattern: `Dijkstra + Path-Count DP`)

> **See also:** LeetCode 1976 — Number of Ways to Arrive at Destination

**Statement:**  
There are `n` intersections (`0` to `n - 1`) connected by bidirectional weighted roads `roads[i] = [u, v, time]` (`time >= 1`). Return the number of distinct shortest-time paths from intersection `0` to intersection `n - 1`, modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `n = 7, roads = [[0,6,7],[0,1,2],[1,2,3],[1,3,3],[6,3,3],[3,5,1],[6,5,1],[2,5,1],[0,4,5],[4,6,2]]` -> `4` (*Explanation: Shortest time is `7`, achieved by 4 distinct paths.*)

**Constraints:**
- $1 \le n \le 5 \cdot 10^4$
- $1 \le \text{time} \le 10^9$ (use `long` for distances!)

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Positive edge weights mean shortest-path edges form a DAG—so Dijkstra processes vertices in topological order of `dist[]`!
2. **Data structure:** `long[n] dist`, `long[n] ways`, `PriorityQueue<long[]>`.
3. **Algorithm sketch:** When `nd < dist[v]`, set `dist[v] = nd`, `ways[v] = ways[u]`, and push to `pq`. When `nd == dist[v]`, add `ways[v] = (ways[v] + ways[u]) % MOD` (do NOT push to `pq` again).

</details>

**Approach:**  
Because all edge weights are strictly positive ($\ge 1$), every shortest path to `u` is finalized before `u` is popped from `PriorityQueue`. Using `long[]` for `dist` is mandatory because edge weights up to $10^9$ easily overflow 32-bit `int`.

```java
// dsa/problems/Graphs/CountShortestPaths.java
public int countShortestPaths(int n, int[][] roads) {
    final int MOD = 1_000_000_007;
    List<List<int[]>> adj = Toolbox.buildWeightedGraph(n, roads, false);
    long[] dist = new long[n];
    Arrays.fill(dist, Long.MAX_VALUE);
    long[] ways = new long[n];
    dist[0] = 0;
    ways[0] = 1;
    PriorityQueue<long[]> pq = new PriorityQueue<>(Comparator.comparingLong(a -> a[0]));
    pq.add(new long[]{0L, 0});
    while (!pq.isEmpty()) {
        long[] top = pq.poll();
        long d = top[0];
        int u = (int) top[1];
        if (d > dist[u]) continue;
        for (int[] e : adj.get(u)) {
            int v = e[0], w = e[1];
            long nd = d + w;
            if (nd < dist[v]) {
                dist[v] = nd;
                ways[v] = ways[u];
                pq.add(new long[]{nd, v});
            } else if (nd == dist[v]) {
                ways[v] = (ways[v] + ways[u]) % MOD;
            }
        }
    }
    return (int) (ways[n - 1] % MOD);
}
```

**Dry Run:**  
In Example 1:
- `0` (`dist=0, ways=1`) sets `6` (`dist=7, ways=1`), `1` (`dist=2, ways=1`), `4` (`dist=5, ways=1`).
- `1` sets `2` (`5, 1`), `3` (`5, 1`).
- `2` sets `5` (`6, 1`); `3` ties `5` (`6, ways=1+1=2`).
- `4` ties `6` (`7, ways=1+1=2`).
- `5` (`6, 2`) ties `6` (`7, ways=2+2=4`). Returns `4`.

**Complexity:**
- **Time:** $O((V + E) \log V)$ — standard Dijkstra.
- **Space:** $O(V + E)$ — adjacency list, `dist`, `ways`, and heap.

**Edge Cases Checklist:**
- [ ] `n == 1` -> `ways[0] = 1` -> returns `1`
- [ ] Sum of weights exceeds `Integer.MAX_VALUE` -> `long[] dist` handles it safely
- [ ] Stale heap entries (`if (d > dist[u]) continue;`) must be skipped so `ways[u]` isn't double-counted

**Follow-Up Variations:**
- *Zero-weight edges present:* Zero-weight cycles could cause infinite ways; without 0-cycles, run Dijkstra first to build the shortest-path DAG, then DP in topological order.

**Also Solve:** [05: Topological Sort](./05-topological-sort.md)

**Verified:** Unit test (1 case) + max-constraint timing (`n = 50,000`, `~37 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `int[] dist` when edge weights are up to $10^9$ | Integer overflow wraps to negative distances | Always use `long[] dist` and `PriorityQueue<long[]>` |
| Writing `(a, b) -> (int)(a[0] - b[0])` in `Comparator` | Overflow / wrong heap order | Use `Comparator.comparingLong(a -> a[0])` |
| Forgetting `if (d > dist[u]) continue;` in Dijkstra | TLE + double-counting in path-count DP | Always skip stale heap entries |
| Putting `k` as the innermost loop in Floyd-Warshall | Wrong shortest paths | `k` (intermediate vertex) MUST be the outermost loop |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Dijkstra fail on graphs with negative edge weights?</summary>

Dijkstra greedily assumes that once a vertex `u` is popped with minimum distance `dist[u]`, no future path can reach `u` with a smaller distance. With negative edges, a longer path later in the queue can drop below `dist[u]` after `u` has already propagated its outdated distance to neighbors.

</details>

<details>
<summary>2. Why is `if (d > dist[u]) continue;` essential in Java's PriorityQueue Dijkstra?</summary>

Because Java's `PriorityQueue` has no $O(\log V)$ `decreaseKey`, we insert a new `{nd, v}` entry whenever `dist[v]` improves. The old entry remains in the heap; skipping `d > dist[u]` ensures we never re-relax `u`'s edges with an outdated distance.

</details>

## 10. Quick Revise Card
- **Recognise:** $w = 1$ -> BFS; $w \in \{0,1\}$ -> 0-1 BFS; $w \ge 0$ -> Dijkstra; $w < 0$ / $K$ stops -> Bellman-Ford; All-pairs ($V \le 500$) -> Floyd-Warshall.
- **Core Template (~10 lines):**
```java
// dsa/templates/DijkstraQuick.java
PriorityQueue<long[]> pq = new PriorityQueue<>(Comparator.comparingLong(a -> a[0]));
pq.add(new long[]{0L, src});
while (!pq.isEmpty()) {
    long[] top = pq.poll();
    if (top[0] > dist[(int) top[1]]) continue;
    for (int[] e : adj.get((int) top[1])) { /* relax & pq.add */ }
}
```
- **Complexity:** Dijkstra $O((V + E) \log V)$ | 0-1 BFS $O(V + E)$ | Bellman-Ford $O(V \cdot E)$ | Floyd-Warshall $O(V^3)$
- **Three Pitfalls:** (1) `int` overflow on `dist`; (2) Subtraction in `Comparator`; (3) Missing stale-entry skip.
- **60-Second Spoken Recap:** "Pick the shortest-path algorithm by edge weights: BFS for unit weights, 0-1 BFS with `ArrayDeque` for `{0,1}`, Dijkstra with `PriorityQueue<long[]>` and stale-entry skipping for non-negative weights, Bellman-Ford for negative weights or $K$-stop bounds, and Floyd-Warshall's `k-i-j` loop for small all-pairs graphs."
- **Flashcards:**
  - **Q1:** Why use `ArrayDeque` instead of `PriorityQueue` for $\{0, 1\}$ weights? **A1:** `addFirst`/`addLast` runs in $O(1)$, giving $O(V + E)$ total time.
  - **Q2:** Why must `k` be the outer loop in Floyd-Warshall? **A2:** `dp[i][j]` after iteration `k` represents shortest paths using only intermediate vertices in `{0..k}`.
  - **Q3:** How do you prevent chaining $> 1$ edge per round in $K$-stop Bellman-Ford? **A3:** Clone `dist` into `next` at the start of each round.
  - **Q4:** How do you write an overflow-safe `PriorityQueue<long[]>` comparator? **A4:** `Comparator.comparingLong(a -> a[0])`.
  - **Q5:** What happens if Dijkstra sees a negative edge? **A5:** A popped node may later be improved, producing wrong distances.

## 11. Further Reading
- [05: Topological Sort](./05-topological-sort.md)
- [07: Minimum Spanning Tree](./07-minimum-spanning-tree.md)

---

**Navigation:** [<- Previous](./05-topological-sort.md) | [Module Index](./README.md) | [Next ->](./07-minimum-spanning-tree.md)
