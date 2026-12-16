# 07 — Minimum Spanning Tree

> Connect all vertices of a weighted undirected graph at minimum total cost using Kruskal's algorithm (`Toolbox.DSU`) and Prim's algorithm (lazy heap or dense $O(V^2)$).

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [00: Graph Representations in Java](./00-graph-representations-in-java.md), [Module 01: Java Toolbox (`DSU`)](../01-java-toolbox/00-shared-classes.md), [06: Shortest Paths](./06-shortest-paths.md) |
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
- **Definition:** A spanning tree of a connected undirected graph $G = (V, E)$ is a subgraph with $V - 1$ edges that connects all $V$ vertices without cycles. A **Minimum Spanning Tree (MST)** minimizes the sum of edge weights.
- **Problem-Statement Signals:**
  - *Minimum cost to connect all cities / points / servers* -> Kruskal's (`Toolbox.DSU`) or Prim's.
  - *Complete graph on $N$ points (e.g., Manhattan/Euclidean distances)* -> Dense $O(N^2)$ Prim's without a heap (avoids $O(N^2 \log N)$ and $O(N^2)$ edge list).
  - *Node costs + edge costs (e.g., build wells OR lay pipes)* -> Add a **virtual node `0`** with edges `(0, i, nodeCost[i])`, then run MST on $N + 1$ vertices.
  - *Minimize the maximum edge weight on a path (bottleneck)* -> Kruskal's stopping as soon as `dsu.find(u) == dsu.find(v)`.

## 2. Core Idea & Intuition
```
Kruskal (Edge-Centric):                  Prim (Vertex-Centric):
  1. Sort edges by weight ascending.       1. Start at vertex 0.
  2. For each edge (u, v, w):              2. Always pick the cheapest edge
     if dsu.union(u, v): add w.               crossing (Visited) <-> (Unvisited).
  3. Stop when used == V - 1.              3. Repeat until V vertices added.
```

Both algorithms are justified by the **Cut Property**: for any partition of $V$ into $(S, V \setminus S)$, the minimum-weight edge crossing the cut belongs to some MST.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Toolbox.DSU` | Cycle check & merging in Kruskal's | $O(\alpha(V))$ amortized | Always check `used == n - 1` for disconnected graphs |
| `Arrays.sort(edges, Comparator.comparingInt(a -> a[2]))` | Sort edges safely by weight | $O(E \log E)$ | Never use `a[2] - b[2]` |
| `PriorityQueue<int[]>` | Lazy Prim's `{weight, node}` | $O(E \log V)$ | Skip already-visited nodes (`if (vis[u]) continue;`) |

## 4. The Template(s)
```java
// dsa/templates/MstTemplate.java
// 1. Kruskal's MST using Toolbox.DSU
public long kruskalMST(int n, int[][] edges) {
    int[][] sorted = edges.clone();
    Arrays.sort(sorted, Comparator.comparingInt(a -> a[2]));
    Toolbox.DSU dsu = new Toolbox.DSU(n);
    long total = 0;
    int used = 0;
    for (int[] e : sorted) {
        if (dsu.union(e[0], e[1])) {
            total += e[2];
            used++;
            if (used == n - 1) break;
        }
    }
    return used == n - 1 ? total : -1;
}

// 2. Lazy Prim's MST
public long primMST(int n, List<List<int[]>> adj) {
    boolean[] vis = new boolean[n];
    PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[0]));
    pq.add(new int[]{0, 0});
    long total = 0;
    int count = 0;
    while (!pq.isEmpty() && count < n) {
        int[] top = pq.poll();
        int w = top[0], u = top[1];
        if (vis[u]) continue;
        vis[u] = true;
        total += w;
        count++;
        for (int[] e : adj.get(u)) {
            if (!vis[e[0]]) pq.add(new int[]{e[1], e[0]});
        }
    }
    return count == n ? total : -1;
}
```

## 5. Variations & How the Template Changes
- **Dense Prim's ($O(V^2)$ time, $O(V)$ space):** For complete graphs ($E = \binom{V}{2}$), maintain `int[] minDist` and scan for the minimum unvisited vertex each iteration instead of materializing $O(V^2)$ edges.
- **Maximum Spanning Tree:** Sort edges descending (`Comparator.comparingInt((int[] a) -> a[2]).reversed()`).
- **Virtual Root Node `0`:** Converts "pick at least one root/well" + "connect via edges" into a standard MST on $N + 1$ vertices.

## 6. Complexity Analysis
| Algorithm | Time | Space | Best When |
| :--- | :---: | :---: | :--- |
| **Kruskal (`Toolbox.DSU`)** | $O(E \log E)$ | $O(V + E)$ | Sparse graphs or edge list already given |
| **Lazy Prim (`PriorityQueue`)** | $O(E \log V)$ | $O(V + E)$ | Sparse graphs with adjacency list |
| **Dense Prim (Array Scan)** | $O(V^2)$ | $O(V)$ | Complete / dense graphs ($E \approx V^2$) |

## 7. Practice Problems

### Problem 1: Minimum Cost to Connect All Cities (`Easy` | Pattern: `Kruskal's MST`)

> **See also:** LeetCode 1135 — Connecting Cities With Minimum Cost

**Statement:**  
There are `n` cities (`0` to `n - 1`) and bidirectional candidate roads `edges[i] = [u, v, cost]`. Return the minimum total cost to connect all `n` cities, or `-1` if it is impossible to connect every city.

**Examples:**
- **Example 1:** `n = 4, edges = [[0,1,1],[1,2,2],[2,3,3],[0,3,10]]` -> `6`
- **Example 2:** `n = 3, edges = [[0,1,5]]` -> `-1` (*Explanation: City `2` cannot be reached.*)

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{edges.length} \le 2 \cdot 10^5$
- $1 \le \text{cost} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Direct Minimum Spanning Tree on an edge list.
2. **Data structure:** `Toolbox.DSU(n)` + `Arrays.sort` by `cost`.
3. **Algorithm sketch:** Sort edges ascending, greedily `dsu.union(u, v)`, accumulate `long total`, and verify `used == n - 1` at the end.

</details>

**Approach:**  
Kruskal's algorithm works directly on the `int[][]` edge list without building an adjacency list. Using `long` for `total` prevents overflow when summing costs up to $10^9$.

```java
// dsa/problems/Graphs/ConnectCitiesKruskal.java
public long kruskalMST(int n, int[][] edges) {
    int[][] sorted = edges.clone();
    Arrays.sort(sorted, Comparator.comparingInt(a -> a[2]));
    Toolbox.DSU dsu = new Toolbox.DSU(n);
    long total = 0;
    int used = 0;
    for (int[] e : sorted) {
        if (dsu.union(e[0], e[1])) {
            total += e[2];
            used++;
            if (used == n - 1) break;
        }
    }
    return used == n - 1 ? total : -1;
}
```

**Dry Run:**  
`n = 4, edges = [[0,1,1],[1,2,2],[2,3,3],[0,3,10]]`:
- Sorted: `[0,1,1], [1,2,2], [2,3,3], [0,3,10]`.
- Union `(0,1)` (+1), `(1,2)` (+2), `(2,3)` (+3). `used == 3 == n - 1` -> break and return `6`.

**Complexity:**
- **Time:** $O(E \log E)$ — dominated by sorting `edges`.
- **Space:** $O(V + E)$ — `DSU` arrays and `sorted` copy.

**Edge Cases Checklist:**
- [ ] `n == 1` (`used == 0 == n - 1`) -> returns `0`
- [ ] Disconnected graph -> `used < n - 1` -> returns `-1`
- [ ] Total cost > `Integer.MAX_VALUE` -> `long` prevents overflow

**Follow-Up Variations:**
- *Edges already sorted:* Runs in $O(E \cdot \alpha(V))$.

**Also Solve:** [08: Union-Find (DSU) Patterns](./08-union-find-dsu-patterns.md)

**Verified:** Unit tests (2 cases) + randomized Prim's vs Kruskal's stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 2: Minimum Cost to Connect Points on a 2D Plane (`Medium` | Pattern: `Dense Prim's MST`)

> **See also:** LeetCode 1584 — Min Cost to Connect All Points

**Statement:**  
Given `n` points `points[i] = [x, y]` on a 2D plane, the cost to connect two points is their Manhattan distance $|x_1 - x_2| + |y_1 - y_2|$. Return the minimum total cost to make all points connected.

**Examples:**
- **Example 1:** `points = [[0,0],[2,2],[3,10],[5,2],[7,0]]` -> `20`

**Constraints:**
- $1 \le n \le 1000$
- $-10^6 \le x_i, y_i \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** This is a complete graph of $N$ vertices and $\approx N^2 / 2$ edges—materializing all edges for Kruskal takes $O(N^2)$ memory and $O(N^2 \log N)$ time.
2. **Data structure:** `boolean[n] inMst` and `int[n] minDist` (dense Prim's).
3. **Algorithm sketch:** Repeat `n` times: pick unvisited `u` with smallest `minDist[u]`, add `minDist[u]` to `total`, mark `inMst[u] = true`, and relax `minDist[v]` for all unvisited `v`.

</details>

**Approach:**  
Dense Prim's algorithm computes distances on the fly in $O(N^2)$ time and $O(N)$ space—both faster and far leaner in memory than building and sorting $\approx 500{,}000$ edges for Kruskal's.

```java
// dsa/problems/Graphs/MinCostConnectPoints.java
public int minCostConnectPoints(int[][] points) {
    int n = points.length;
    boolean[] inMst = new boolean[n];
    int[] minDist = new int[n];
    Arrays.fill(minDist, Integer.MAX_VALUE);
    minDist[0] = 0;
    int total = 0;
    for (int iter = 0; iter < n; iter++) {
        int u = -1;
        for (int i = 0; i < n; i++) {
            if (!inMst[i] && (u == -1 || minDist[i] < minDist[u])) u = i;
        }
        inMst[u] = true;
        total += minDist[u];
        for (int v = 0; v < n; v++) {
            if (!inMst[v]) {
                int d = Math.abs(points[u][0] - points[v][0]) + Math.abs(points[u][1] - points[v][1]);
                if (d < minDist[v]) minDist[v] = d;
            }
        }
    }
    return total;
}
```

**Dry Run:**  
`points = [[0,0],[2,2],[3,10],[5,2],[7,0]]`:
- Pick `0` `(0,0)` (cost `0`), updates `minDist = [0, 4, 13, 7, 7]`.
- Pick `1` `(2,2)` (cost `4`), updates `minDist[2]=9, minDist[3]=3`.
- Pick `3` `(5,2)` (cost `3`), updates `minDist[4]=4`.
- Pick `4` `(7,0)` (cost `4`).
- Pick `2` `(3,10)` (cost `9`). Total = `0 + 4 + 3 + 4 + 9 = 20`.

**Complexity:**
- **Time:** $O(N^2)$ — $N$ iterations, each scanning $O(N)$ vertices.
- **Space:** $O(N)$ — `inMst` and `minDist` arrays.

**Edge Cases Checklist:**
- [ ] `n == 1` -> returns `0`
- [ ] Coincident points (`d == 0`)

**Follow-Up Variations:**
- *Large $N \le 10^5$ with Manhattan distance:* Only nearest neighbors in 8 octants can be in the MST, reducing edges to $O(N)$ and total time to $O(N \log N)$.

**Also Solve:** [Problem 1: Minimum Cost to Connect All Cities](#problem-1-minimum-cost-to-connect-all-cities-easy--pattern-kruskals-mst)

**Verified:** Unit test (1 case) + max-constraint timing (`n = 1,000`, `~16 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Optimize Water Distribution with Wells and Pipes (`Medium` | Pattern: `Virtual Source MST`)

> **See also:** LeetCode 1168 — Optimize Water Distribution in a Village

**Statement:**  
There are `n` houses (`1` to `n`). You can supply water to house `i` either by building a well directly at house `i` for cost `wells[i - 1]`, or by laying a bidirectional pipe `pipes[j] = [u, v, cost]` connecting it to another house that already has water. Return the minimum total cost to supply water to all `n` houses.

**Examples:**
- **Example 1:** `n = 3, wells = [1, 2, 2], pipes = [[1, 2, 1], [2, 3, 1]]` -> `3` (*Explanation: Build a well at house 1 (cost `1`), then connect `1-2` (cost `1`) and `2-3` (cost `1`).*)

**Constraints:**
- $1 \le n \le 10^4$
- $0 \le \text{pipes.length} \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We have both vertex costs (`wells`) and edge costs (`pipes`). How do we turn vertex costs into edge costs?
2. **Data structure:** Virtual node `0` representing the underground water table, plus `Toolbox.DSU(n + 1)`.
3. **Algorithm sketch:** Add an edge `[0, i, wells[i - 1]]` for every house `1..n`, combine with `pipes`, and run Kruskal's MST on `n + 1` vertices.

</details>

**Approach:**  
Adding a virtual vertex `0` with edge `(0, i, wells[i - 1])` makes building a well at house `i` identical to connecting house `i` to the water source `0`. Any spanning tree on `{0, 1, ..., n}` guarantees every house is connected to `0` (via at least one well) at minimum total cost.

```java
// dsa/problems/Graphs/WaterDistributionMst.java
public int minCostToSupplyWater(int n, int[] wells, int[][] pipes) {
    List<int[]> edges = new ArrayList<>(n + pipes.length);
    for (int i = 0; i < n; i++) edges.add(new int[]{0, i + 1, wells[i]});
    for (int[] p : pipes) edges.add(p);
    edges.sort(Comparator.comparingInt(a -> a[2]));
    Toolbox.DSU dsu = new Toolbox.DSU(n + 1);
    int total = 0, used = 0;
    for (int[] e : edges) {
        if (dsu.union(e[0], e[1])) {
            total += e[2];
            used++;
            if (used == n) break;
        }
    }
    return total;
}
```

**Dry Run:**  
`n = 3, wells = [1, 2, 2], pipes = [[1,2,1],[2,3,1]]`:
- Edges sorted: `[0,1,1], [1,2,1], [2,3,1], [0,2,2], [0,3,2]`.
- First 3 edges union `(0,1), (1,2), (2,3)` -> `used = 3 = n`, `total = 3`.

**Complexity:**
- **Time:** $O((N + P) \log(N + P))$ — sorting all well + pipe edges.
- **Space:** $O(N + P)$ — edge list and `DSU(n + 1)`.

**Edge Cases Checklist:**
- [ ] `pipes` empty -> builds wells at all houses
- [ ] Cheaper to build 2 separate wells than 1 expensive pipe -> virtual node `0` handles disconnected pipe components automatically

**Follow-Up Variations:**
- *1-indexed vs 0-indexed:* Here `0` is the virtual node, so `1..n` map directly to `DSU(n + 1)`.

**Also Solve:** [Problem 1: Minimum Cost to Connect All Cities](#problem-1-minimum-cost-to-connect-all-cities-easy--pattern-kruskals-mst)

**Verified:** Unit test (1 case) passed on JDK `25.0.1`.

---

### Problem 4: Minimum-Bottleneck Path Between Two Vertices (`Medium` | Pattern: `Kruskal Bottleneck MST`)

**Statement:**  
Given `n` vertices (`0` to `n - 1`), undirected weighted `edges[i] = [u, v, w]`, and two vertices `u` and `v`, the **bottleneck** of a path is the maximum edge weight along that path. Return the minimum possible bottleneck among all paths from `u` to `v` (`0` if `u == v`, or `-1` if `v` is unreachable from `u`).

**Examples:**
- **Example 1:** `n = 4, edges = [[0,1,5],[0,2,2],[2,3,3],[1,3,4]], u = 0, v = 3` -> `3` (*Explanation: Path `0 -> 2 -> 3` has max edge `3`, beating `0 -> 1 -> 3` with max edge `5`.*)

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{edges.length} \le 2 \cdot 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** By the MST Cycle Property, the minimum-bottleneck path between any two vertices lies on the MST—or equivalently, is the smallest threshold `W` such that edges with weight $\le W$ connect `u` and `v`.
2. **Data structure:** `Toolbox.DSU(n)` + sorted `edges`.
3. **Algorithm sketch:** Sort `edges` ascending by weight and `dsu.union(e[0], e[1])`. The very first edge after which `dsu.find(u) == dsu.find(v)` gives the answer `e[2]`.

</details>

**Approach:**  
Instead of running binary search + BFS ($O(E \log W)$), Kruskal's algorithm sweeps the threshold `W` upward in a single pass and stops the instant `u` and `v` become connected.

```java
// dsa/problems/Graphs/MinBottleneckPath.java
public int minBottleneckPath(int n, int[][] edges, int u, int v) {
    if (u == v) return 0;
    int[][] sorted = edges.clone();
    Arrays.sort(sorted, Comparator.comparingInt(a -> a[2]));
    Toolbox.DSU dsu = new Toolbox.DSU(n);
    for (int[] e : sorted) {
        dsu.union(e[0], e[1]);
        if (dsu.find(u) == dsu.find(v)) return e[2];
    }
    return -1;
}
```

**Dry Run:**  
`edges = [[0,1,5],[0,2,2],[2,3,3],[1,3,4]], u = 0, v = 3`:
- Sorted weights: `[0,2,2]` (`find(0) != find(3)`), `[2,3,3]` (`dsu.union(2,3)` -> now `find(0) == find(3)`) -> returns `3`.

**Complexity:**
- **Time:** $O(E \log E)$ — sorting edges dominates.
- **Space:** $O(V + E)$ — `DSU` and sorted copy.

**Edge Cases Checklist:**
- [ ] `u == v` -> returns `0`
- [ ] Disconnected `u` and `v` -> returns `-1`

**Follow-Up Variations:**
- *Many `(u, v)` bottleneck queries ($Q \le 10^5$):* Build the MST once, then answer max-edge-on-tree-path queries using Binary Lifting (Module 12 Note `09`) or Kruskal Reconstruction Tree!

**Also Solve:** [08: Union-Find (DSU) Patterns](./08-union-find-dsu-patterns.md)

**Verified:** Unit test (1 case) passed on JDK `25.0.1`.

---

### Problem 5: Critical and Pseudo-Critical Edges in MST (`Hard` | Pattern: `MST Sensitivity Analysis`)

> **See also:** LeetCode 1489 — Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree

**Statement:**  
Given a connected undirected weighted graph with `n` vertices and `edges[i] = [u, v, w]`:
- An edge is **critical** if deleting it increases the MST weight (or disconnects the graph), meaning it appears in *every* MST.
- An edge is **pseudo-critical** if it is not critical, yet it can appear in *at least one* MST.

Return two sorted lists `[critical, pseudoCritical]` of original edge indices.

**Examples:**
- **Example 1:** `n = 5, edges = [[0,1,1],[1,2,1],[2,3,2],[0,3,2],[0,4,3],[3,4,3],[1,4,6]]` -> `[[0, 1], [2, 3, 4, 5]]` (*Explanation: Edges `0, 1` are in every MST; edges `2, 3, 4, 5` can be swapped in/out of equal-weight MSTs; edge `6` is never in any MST.*)

**Constraints:**
- $2 \le n \le 100$
- $n - 1 \le \text{edges.length} \le 200$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** First compute the baseline `baseWeight = MST(graph)`. Then test each edge `i` individually.
2. **Data structure:** Helper `mstWithEdge(n, sortedEdges, skipIdx, forceIdx)` using `Toolbox.DSU`.
3. **Algorithm sketch:** For each edge `i`:
   - If `mstWithEdge(skip = i) > baseWeight`, edge `i` is **critical**.
   - Else if `mstWithEdge(force = i) == baseWeight`, edge `i` is **pseudo-critical**.

</details>

**Approach:**  
Sorting `edges` once while preserving each edge's original index `origIdx` avoids re-sorting inside the $O(E)$ loop. Excluding an edge tests criticality; forcing an edge first (before running Kruskal on the rest) tests whether it can participate in an optimal MST.

```java
// dsa/problems/Graphs/CriticalPseudoCriticalMst.java
public List<List<Integer>> findCriticalAndPseudoCriticalEdges(int n, int[][] edges) {
    int m = edges.length;
    int[][] indexed = new int[m][4];
    for (int i = 0; i < m; i++) {
        indexed[i] = new int[]{edges[i][0], edges[i][1], edges[i][2], i};
    }
    Arrays.sort(indexed, Comparator.comparingInt(a -> a[2]));
    int baseWeight = mstWithEdge(n, indexed, -1, -1);

    List<Integer> critical = new ArrayList<>();
    List<Integer> pseudo = new ArrayList<>();
    for (int i = 0; i < m; i++) {
        int origIdx = indexed[i][3];
        if (mstWithEdge(n, indexed, i, -1) > baseWeight) {
            critical.add(origIdx);
        } else if (mstWithEdge(n, indexed, -1, i) == baseWeight) {
            pseudo.add(origIdx);
        }
    }
    Collections.sort(critical);
    Collections.sort(pseudo);
    return List.of(critical, pseudo);
}

private int mstWithEdge(int n, int[][] sortedEdges, int skipIdx, int forceIdx) {
    Toolbox.DSU dsu = new Toolbox.DSU(n);
    int weight = 0, used = 0;
    if (forceIdx != -1) {
        int[] e = sortedEdges[forceIdx];
        dsu.union(e[0], e[1]);
        weight += e[2];
        used++;
    }
    for (int i = 0; i < sortedEdges.length; i++) {
        if (i == skipIdx || i == forceIdx) continue;
        int[] e = sortedEdges[i];
        if (dsu.union(e[0], e[1])) {
            weight += e[2];
            used++;
            if (used == n - 1) break;
        }
    }
    return used == n - 1 ? weight : Integer.MAX_VALUE;
}
```

**Dry Run:**  
In Example 1, `baseWeight = 7`.
- Removing edge `0` (`[0,1,1]`) forces using a weight-2 or weight-6 edge -> `without > 7` -> critical.
- Removing edge `2` (`[2,3,2]`) still achieves `7` via `[0,3,2]`; forcing edge `2` achieves `7` -> pseudo-critical.
- Edge `6` (`[1,4,6]`) has `without == 7` and `with > 7` -> neither.

**Complexity:**
- **Time:** $O(E \log E + E^2 \cdot \alpha(V))$ — sorting once, then up to $2E$ linear Kruskal scans.
- **Space:** $O(V + E)$ — `indexed` array and `DSU`.

**Edge Cases Checklist:**
- [ ] Removing a bridge disconnects the graph -> `used < n - 1` returns `Integer.MAX_VALUE > baseWeight` (critical!)
- [ ] All edges have distinct weights -> every MST edge is critical, zero pseudo-critical edges

**Follow-Up Variations:**
- *Tarjan bridges per weight group:* Solvable in $O(E \log E)$ for large $E$ by processing equal-weight edges in batches and finding bridges on the contracted component graph.

**Also Solve:** [10: Bridges and Articulation Points](./10-bridges-and-articulation-points.md)

**Verified:** Unit test (1 case verifying both critical and pseudo-critical lists) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Forgetting `used == n - 1` check in Kruskal's | Returns partial forest weight on disconnected graph | Return `-1` if `used != n - 1` |
| Using Kruskal's on $N = 1000$ complete graph | $O(N^2 \log N)$ and unnecessary edge list | Use Dense Prim's ($O(N^2)$ time, $O(N)$ space) |
| Using `(a, b) -> a[2] - b[2]` in edge comparator | Overflow on large weights | Use `Comparator.comparingInt(a -> a[2])` |
| Confusing MST with Shortest Path Tree | Minimizes total edge sum, not path from root `0` | Use Dijkstra for shortest paths, Kruskal/Prim for MST |

## 9. Interview Questions & Answers
<details>
<summary>1. When do you choose Kruskal's vs Prim's algorithm?</summary>

Choose **Kruskal's** when the graph is sparse or already given as an edge list—it's clean with `Toolbox.DSU` and runs in $O(E \log E)$. Choose **Dense Prim's** ($O(V^2)$) when the graph is complete or very dense ($E \approx V^2$, like all-pairs points on a plane) to avoid allocating and sorting $O(V^2)$ edges.

</details>

<details>
<summary>2. Why is an MST edge set unique when all edge weights are distinct?</summary>

By the Cut Property, if all edge weights are distinct, the minimum-weight edge crossing every cut is **strictly unique**, so every MST must include the exact same set of $V - 1$ edges.

</details>

## 10. Quick Revise Card
- **Recognise:** Connect all nodes min-cost -> Kruskal (`Toolbox.DSU`); Dense/complete graph -> $O(N^2)$ Prim's; Vertex + edge costs -> Virtual node `0`.
- **Core Template (~10 lines):**
```java
// dsa/templates/KruskalQuick.java
Arrays.sort(edges, Comparator.comparingInt(a -> a[2]));
Toolbox.DSU dsu = new Toolbox.DSU(n);
long total = 0; int used = 0;
for (int[] e : edges)
    if (dsu.union(e[0], e[1])) { total += e[2]; if (++used == n - 1) break; }
```
- **Complexity:** Kruskal $O(E \log E)$ | Lazy Prim $O(E \log V)$ | Dense Prim $O(V^2)$
- **Three Pitfalls:** (1) Missing `used == n - 1` check; (2) Subtraction in comparator; (3) Confusing MST with shortest path tree.
- **60-Second Spoken Recap:** "Kruskal's sorts edges by weight and merges components with `Toolbox.DSU` in $O(E \log E)$—great for sparse graphs and edge lists. Dense Prim's skips edge creation to run in $O(V^2)$ time and $O(V)$ space on complete graphs. Adding a virtual node `0` reduces vertex-plus-edge cost problems to standard MST."
- **Flashcards:**
  - **Q1:** How many edges does an MST of a connected $V$-vertex graph have? **A1:** $V - 1$.
  - **Q2:** How do you handle disconnected graphs in Kruskal's? **A2:** Check `used == n - 1` at the end; if false, no spanning tree exists.
  - **Q3:** Which MST algorithm is best for a complete graph of $1000$ 2D points? **A3:** Dense Prim's ($O(N^2)$ time, $O(N)$ space).
  - **Q4:** How do you model node-activation costs (e.g. wells) alongside edge costs? **A4:** Add a virtual node `0` connected to each node `i` with weight `cost[i]`.
  - **Q5:** What is the difference between a critical and a pseudo-critical MST edge? **A5:** Critical is in *every* MST; pseudo-critical is in *at least one* MST.

## 11. Further Reading
- [06: Shortest Paths](./06-shortest-paths.md)
- [08: Union-Find (DSU) Patterns](./08-union-find-dsu-patterns.md)

---

**Navigation:** [<- Previous](./06-shortest-paths.md) | [Module Index](./README.md) | [Next ->](./08-union-find-dsu-patterns.md)
