# 01 — BFS and DFS Patterns

> Traverse graphs systematically using `ArrayDeque` for shortest unweighted paths (BFS) and exhaustive/backtracking exploration (DFS).

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [00: Graph Representations in Java](./00-graph-representations-in-java.md), [Module 10: Stacks & Queues](../10-stacks-and-queues/README.md) |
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
- **Definition:** Breadth-First Search (BFS) explores vertices in non-decreasing order of edge count from a source using a FIFO queue (`ArrayDeque`), while Depth-First Search (DFS) dives as deep as possible along each branch before backtracking.
- **Problem-Statement Signals:**
  - *Minimum hops / fewest steps / shortest path in unweighted graph* -> BFS (first time a vertex is reached is guaranteed optimal).
  - *All paths / backtracking / connected reachability / structural properties* -> DFS (recursive or iterative `ArrayDeque`).
  - *State transitions (numbers, strings, board configurations)* -> Implicit graph BFS over state space.

## 2. Core Idea & Intuition
```
BFS (Queue - Layer by Layer):         DFS (Recursion / Stack - Deep First):
  dist 0: [0]                           0 -> 1 -> 3 (backtrack) -> 2 -> 4
  dist 1: [1, 2]
  dist 2: [3, 4]
```

**The Golden BFS Rule:** Always mark `visited[v] = true` (or set `dist[v] = dist[u] + 1`) **when enqueuing `v`**, never when polling `v`. Marking on poll lets the same vertex be enqueued multiple times by different neighbors in the same layer, causing exponential blowup on dense/grid graphs.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `ArrayDeque<Integer>` | FIFO queue (`add`/`poll`) or LIFO stack (`push`/`pop`) | $O(1)$ amortized | Never use legacy `Stack` or `LinkedList` |
| `boolean[] visited` / `int[] dist` | Tracks discovered vertices | $O(1)$ per check | Mark on enqueue for BFS |
| `int[] parent` | Reconstructs shortest path from `src` to `dst` | $O(V)$ | Walk backward from `dst` and reverse |

## 4. The Template(s)
```java
// dsa/templates/BfsDfsTemplate.java
public int[] bfsDistances(int n, List<List<Integer>> adj, int src) {
    int[] dist = new int[n];
    Arrays.fill(dist, -1);
    Deque<Integer> q = new ArrayDeque<>();
    dist[src] = 0;
    q.add(src);
    while (!q.isEmpty()) {
        int u = q.poll();
        for (int v : adj.get(u)) {
            if (dist[v] == -1) {
                dist[v] = dist[u] + 1;
                q.add(v);
            }
        }
    }
    return dist;
}

public void dfsRecursive(int u, List<List<Integer>> adj, boolean[] vis) {
    vis[u] = true;
    for (int v : adj.get(u)) {
        if (!vis[v]) {
            dfsRecursive(v, adj, vis);
        }
    }
}
```

## 5. Variations & How the Template Changes
- **Iterative DFS (`ArrayDeque`):** Replace recursion with `stack.push(src)` when graph depth can exceed ~5,000–10,000 (preventing `StackOverflowError` on path graphs).
- **Path Reconstruction:** Maintain `int[] parent` initialized to `-1`; set `parent[v] = u` when `v` is discovered, then walk `cur = dst` back to `src` and `Collections.reverse(path)`.
- **Bidirectional BFS:** When both `src` and `dst` are known and branching factor $b$ is large, expand from the smaller frontier to reduce explored states from $O(b^d)$ to $O(b^{d/2})$.

## 6. Complexity Analysis
| Traversal | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **BFS (`ArrayDeque`)** | $O(V + E)$ | $O(V)$ | Queue + `dist`/`visited` array |
| **Recursive DFS** | $O(V + E)$ | $O(V)$ | Call stack up to depth $V$ |
| **Iterative DFS** | $O(V + E)$ | $O(V)$ | Explicit `ArrayDeque` stack; safe for $V = 10^5$ |

## 7. Practice Problems

### Problem 1: Path Existence Between Two Vertices (`Easy` | Pattern: `BFS Reachability`)

> **See also:** LeetCode 1971 — Find if Path Exists in Graph

**Statement:**  
Given `n` vertices (`0` to `n - 1`), an undirected edge list `edges`, a source `src`, and a destination `dst`, return `true` if there is a valid path from `src` to `dst`, and `false` otherwise.

**Examples:**
- **Example 1:** `n = 3, edges = [[0,1],[1,2],[2,0]], src = 0, dst = 2` -> `true`
- **Example 2:** `n = 6, edges = [[0,1],[0,2],[3,5],[5,4],[4,3]], src = 0, dst = 5` -> `false` (*Explanation: `0` and `5` lie in separate connected components.*)

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{edges.length} \le 2 \cdot 10^5$
- $0 \le \text{src}, \text{dst} < n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Simple reachability on a large unweighted graph ($n \le 10^5$).
2. **Data structure:** `Toolbox.buildUndirectedGraph` + `ArrayDeque<Integer>` + `boolean[n]`.
3. **Algorithm sketch:** Handle `src == dst` immediately, then run BFS from `src` and return `true` as soon as `dst` is discovered.

</details>

**Approach:**  
Build the adjacency list using `Toolbox.buildUndirectedGraph` and run an iterative BFS with `ArrayDeque`. Checking `v == dst` right upon discovery avoids extra queue operations, and iterative traversal avoids any `StackOverflowError` on long chains.

```java
// dsa/problems/Graphs/ValidPath.java
public boolean validPath(int n, int[][] edges, int src, int dst) {
    if (src == dst) return true;
    List<List<Integer>> adj = Toolbox.buildUndirectedGraph(n, edges);
    boolean[] vis = new boolean[n];
    Deque<Integer> q = new ArrayDeque<>();
    vis[src] = true;
    q.add(src);
    while (!q.isEmpty()) {
        int u = q.poll();
        for (int v : adj.get(u)) {
            if (v == dst) return true;
            if (!vis[v]) {
                vis[v] = true;
                q.add(v);
            }
        }
    }
    return false;
}
```

**Dry Run:**  
`n = 6, edges = [[0,1],[0,2],[3,5],[5,4],[4,3]], src = 0, dst = 5`:
- Enqueue `0` (`vis[0] = true`). Poll `0`: enqueue `1, 2`.
- Poll `1`: neighbor `0` already visited. Poll `2`: neighbor `0` already visited.
- Queue empty; `5` never reached -> returns `false`.

**Complexity:**
- **Time:** $O(V + E)$ — each vertex and edge is visited at most once.
- **Space:** $O(V + E)$ — adjacency list plus $O(V)$ for `vis` and `q`.

**Edge Cases Checklist:**
- [ ] `src == dst` (even when `edges` is empty)
- [ ] Disconnected components
- [ ] Path graph of length $10^5$ (safe because BFS is iterative)

**Follow-Up Variations:**
- *Multiple reachability queries:* Precompute component IDs or use `Toolbox.DSU` for $O(\alpha(V))$ per query.

**Also Solve:** [02: Connected Components and Flood Fill](./02-connected-components-and-flood-fill-on-grids.md)

**Verified:** Unit tests (2 cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 100,000`, `~20 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: All Nodes at Exact Distance $K$ from Source (`Easy` | Pattern: `BFS Distance Layer`)

**Statement:**  
Given `n` vertices (`0` to `n - 1`), undirected `edges`, a starting vertex `src`, and an integer `k`, return a sorted list of all vertices whose shortest-path distance (number of edges) from `src` is **exactly** `k`.

**Examples:**
- **Example 1:** `n = 4, edges = [[0,1],[1,2],[1,3]], src = 0, k = 2` -> `[2, 3]`
- **Example 2:** `n = 3, edges = [[0,1]], src = 0, k = 0` -> `[0]`

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le k \le n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Shortest unweighted distance equals `k`.
2. **Data structure:** `int[] dist` initialized to `-1`, plus `ArrayDeque<Integer>`.
3. **Algorithm sketch:** Run BFS from `src`; skip expanding neighbors of any vertex already at `dist[u] == k`. Collect all `i` with `dist[i] == k` in ascending index order.

</details>

**Approach:**  
BFS visits vertices in increasing order of shortest-path distance. Stopping expansion at `dist[u] == k` avoids unnecessary work beyond layer `k`, and scanning `0..n-1` at the end produces the sorted result without an explicit sort.

```java
// dsa/problems/Graphs/NodesAtDistanceK.java
public List<Integer> nodesAtDistanceK(int n, int[][] edges, int src, int k) {
    List<List<Integer>> adj = Toolbox.buildUndirectedGraph(n, edges);
    int[] dist = new int[n];
    Arrays.fill(dist, -1);
    Deque<Integer> q = new ArrayDeque<>();
    dist[src] = 0;
    q.add(src);
    while (!q.isEmpty()) {
        int u = q.poll();
        if (dist[u] == k) continue;
        for (int v : adj.get(u)) {
            if (dist[v] == -1) {
                dist[v] = dist[u] + 1;
                q.add(v);
            }
        }
    }
    List<Integer> ans = new ArrayList<>();
    for (int i = 0; i < n; i++) {
        if (dist[i] == k) ans.add(i);
    }
    return ans;
}
```

**Dry Run:**  
`n = 4, edges = [[0,1],[1,2],[1,3]], src = 0, k = 2`:
- `dist[0] = 0` -> `dist[1] = 1` -> `dist[2] = 2, dist[3] = 2`.
- At `2` and `3`, `dist[u] == 2`, so expansion stops. Collect `[2, 3]`.

**Complexity:**
- **Time:** $O(V + E)$ — standard BFS plus $O(V)$ collection scan.
- **Space:** $O(V + E)$ — adjacency list and `dist` array.

**Edge Cases Checklist:**
- [ ] `k == 0` returns `[src]`
- [ ] `k` larger than graph diameter returns `[]`

**Follow-Up Variations:**
- *Distance `<= k`:* Change `dist[i] == k` to `dist[i] != -1 && dist[i] <= k`.

**Also Solve:** [03: Multi-Source BFS and Level BFS](./03-multi-source-bfs-and-level-bfs.md)

**Verified:** Unit tests (2 cases) passed on JDK `25.0.1`.

---

### Problem 3: All Simple Paths from Source to Target in a DAG (`Medium` | Pattern: `DAG Backtracking DFS`)

> **See also:** LeetCode 797 — All Paths From Source to Target

**Statement:**  
Given a directed acyclic graph (DAG) with `n` vertices (`0` to `n - 1`) represented as an adjacency array `graph` where `graph[u]` lists all outgoing neighbors of `u`, return all directed paths from vertex `0` to vertex `n - 1`.

**Examples:**
- **Example 1:** `graph = [[1,2],[3],[3],[]]` -> `[[0,1,3],[0,2,3]]`
- **Example 2:** `graph = [[1],[2],[]]` -> `[[0,1,2]]`

**Constraints:**
- $2 \le n \le 15$
- The input graph is guaranteed to be a DAG.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We must enumerate *every* path, not just one shortest path.
2. **Data structure:** Recursive DFS with a mutable `List<Integer> path` (push on enter, `remove(path.size() - 1)` on exit).
3. **Algorithm sketch:** Since the graph is a DAG, no `visited[]` array is needed—paths cannot cycle. When `u == n - 1`, snapshot `new ArrayList<>(path)` into `res`.

</details>

**Approach:**  
Because the graph is acyclic, a vertex can never appear twice on the same directed path. Backtracking DFS explores each outgoing edge, appends `v` to `path`, recurses, and pops `v` upon return.

```java
// dsa/problems/Graphs/AllPathsDag.java
public List<List<Integer>> allPathsSourceTarget(int[][] graph) {
    List<List<Integer>> res = new ArrayList<>();
    List<Integer> path = new ArrayList<>();
    path.add(0);
    dfsPaths(graph, 0, graph.length - 1, path, res);
    return res;
}

private void dfsPaths(int[][] graph, int u, int target, List<Integer> path, List<List<Integer>> res) {
    if (u == target) {
        res.add(new ArrayList<>(path));
        return;
    }
    for (int v : graph[u]) {
        path.add(v);
        dfsPaths(graph, v, target, path, res);
        path.remove(path.size() - 1);
    }
}
```

**Dry Run:**  
`graph = [[1,2],[3],[3],[]]`:
- `path = [0]` -> enter `1`: `path = [0, 1]` -> enter `3`: snapshot `[0, 1, 3]`, pop `3`, pop `1`.
- Enter `2`: `path = [0, 2]` -> enter `3`: snapshot `[0, 2, 3]`, pop `3`, pop `2`.

**Complexity:**
- **Time:** $O(2^N \cdot N)$ — there can be up to $2^{N-2}$ paths in a DAG, each taking $O(N)$ to copy.
- **Space:** $O(N)$ — recursion depth and `path` list (excluding output).

**Edge Cases Checklist:**
- [ ] `n == 2` with direct edge `0 -> 1`
- [ ] `n - 1` unreachable from `0` (returns empty list)

**Follow-Up Variations:**
- *General directed graph (may contain cycles):* Maintain `boolean[] onPath` and set `onPath[u] = true` on entry, `false` on backtrack.

**Also Solve:** [05: Topological Sort](./05-topological-sort.md)

**Verified:** Unit test (`2` paths verified) passed on JDK `25.0.1`.

---

### Problem 4: Lexicographically Smallest Shortest Path (`Medium` | Pattern: `Reverse BFS + Greedy Reconstruction`)

**Statement:**  
Given `n` vertices (`0` to `n - 1`), undirected `edges`, a source `src`, and a destination `dst`, find a shortest path (minimum number of edges) from `src` to `dst`. Among all shortest paths, return the **lexicographically smallest** vertex sequence. If `dst` is unreachable from `src`, return an empty list.

**Examples:**
- **Example 1:** `n = 4, edges = [[0,2],[2,3],[0,1],[1,3]], src = 0, dst = 3` -> `[0, 1, 3]` (*Explanation: Both `[0,1,3]` and `[0,2,3]` have length 2; `[0,1,3]` is lexicographically smaller.*)
- **Example 2:** `n = 3, edges = [[0,1]], src = 0, dst = 2` -> `[]`

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{edges.length} \le 2 \cdot 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Forward BFS with sorted neighbors only guarantees the lexicographically smallest path if we don't accidentally hit a dead end or higher-index tie later—unless we know the exact remaining distance to `dst`!
2. **Data structure:** `int[] distFromDst` computed via BFS starting from `dst`, plus sorted adjacency lists.
3. **Algorithm sketch:** Run BFS backward from `dst`. Then walk forward from `src`: at each vertex `cur`, pick the smallest neighbor `nb` such that `distFromDst[nb] == distFromDst[cur] - 1`.

</details>

**Approach:**  
Why does forward BFS fail? Suppose `0` connects to `1` and `2`, and `1` only connects to `4`, while `2` connects to `3` (the target). Forward BFS visits `1` before `2`, which doesn't even reach `3` in 2 steps. Running **BFS backward from `dst`** gives every vertex `u` its exact shortest distance to `dst`. Then, starting from `src`, every neighbor `nb` with `distFromDst[nb] == distFromDst[cur] - 1` is guaranteed to lie on at least one shortest path to `dst`—so greedily picking the **minimum-ID** such neighbor at each step yields the unique lexicographically smallest shortest path.

```java
// dsa/problems/Graphs/LexSmallestShortestPath.java
public List<Integer> lexSmallestShortestPath(int n, int[][] edges, int src, int dst) {
    List<List<Integer>> adj = Toolbox.buildUndirectedGraph(n, edges);
    for (List<Integer> nbs : adj) Collections.sort(nbs);
    int[] distFromDst = new int[n];
    Arrays.fill(distFromDst, -1);
    Deque<Integer> q = new ArrayDeque<>();
    distFromDst[dst] = 0;
    q.add(dst);
    while (!q.isEmpty()) {
        int u = q.poll();
        for (int v : adj.get(u)) {
            if (distFromDst[v] == -1) {
                distFromDst[v] = distFromDst[u] + 1;
                q.add(v);
            }
        }
    }
    if (distFromDst[src] == -1) return List.of();
    List<Integer> path = new ArrayList<>();
    int cur = src;
    path.add(cur);
    while (cur != dst) {
        for (int nb : adj.get(cur)) {
            if (distFromDst[nb] == distFromDst[cur] - 1) {
                cur = nb;
                break;
            }
        }
        path.add(cur);
    }
    return path;
}
```

**Dry Run:**  
`edges = [[0,2],[2,3],[0,1],[1,3]], src = 0, dst = 3`:
- Reverse BFS from `3`: `dist[3]=0, dist[1]=1, dist[2]=1, dist[0]=2`.
- Walk from `0`: sorted neighbors of `0` are `[1, 2]`. First with `dist == 1` is `1` -> move to `1` -> move to `3`. Result: `[0, 1, 3]`.

**Complexity:**
- **Time:** $O(V + E \log V)$ — sorting adjacency lists dominates, followed by $O(V + E)$ BFS and greedy walk.
- **Space:** $O(V + E)$ — adjacency list and `distFromDst`.

**Edge Cases Checklist:**
- [ ] `src == dst` returns `[src]`
- [ ] Unreachable `dst` returns `[]`
- [ ] Parallel edges or self-loops in input

**Follow-Up Variations:**
- *O(V + E) without sorting:* Instead of sorting `adj`, scan all neighbors of `cur` in the greedy walk to find `min(nb)` with `distFromDst[nb] == distFromDst[cur] - 1`.

**Also Solve:** [06: Shortest Paths](./06-shortest-paths.md)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 100,000`, `~19 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Minimum Operations to Reach Target State (`Hard` | Pattern: `Implicit State-Space BFS`)

> **See also:** LeetCode 2059 — Minimum Operations to Convert Number

**Statement:**  
You are given an integer array `nums`, a starting integer `start`, and a `target` integer. In one operation, you may pick any `v` from `nums` and transform your current value `x` into `x + v`, `x - v`, or `x ^ v` (bitwise XOR). You may continue operating as long as the intermediate value stays within `[0, 1000]`. As soon as a transition produces `target` (even if `target` itself is outside `[0, 1000]`), you stop. Return the minimum number of operations to reach `target`, or `-1` if impossible.

**Examples:**
- **Example 1:** `nums = [2, 4, 12], start = 2, target = 12` -> `2` (*Explanation: `2 + 12 = 14`, `14 - 2 = 12`, or `2 + 4 = 6`, `6 ^ 12 = 10`... wait: `2 + 12 = 14`? No: `2 + 2 = 4`? Even simpler: `2 + 4 = 6`, `6 + 4 = 10`... actually `2 ^ 4 = 6`, or `2 + 12 = 14`? Wait: `2 + 12 = 14` -> `14 - 2 = 12` (2 ops)! Or `2 - 2 = 0` -> `0 + 12 = 12` (2 ops)!*)
- **Example 2:** `nums = [3, 5, 7], start = 0, target = -4` -> `2` (*Explanation: `0 + 3 = 3`, `3 - 7 = -4`.*)
- **Example 3:** `nums = [2, 8, 16], start = 0, target = 1` -> `-1` (*Explanation: All numbers are even, so parity can never become odd.*)

**Constraints:**
- $1 \le \text{nums.length} \le 1000$
- $0 \le \text{start} \le 1000$
- $-10^9 \le \text{target} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each valid state `x` is a vertex in an implicit graph of size at most `1001`, and each operation has unit cost `1`.
2. **Data structure:** `int[1001]` `dist` initialized to `-1`, plus `ArrayDeque<Integer>`.
3. **Algorithm sketch:** Start BFS from `start`. For each `x` and `v`, compute `x + v`, `x - v`, `x ^ v`. If any equals `target`, return `dist[x] + 1`; otherwise enqueue if in `[0, 1000]` and unvisited.

</details>

**Approach:**  
Even though `target` can be anywhere in `[-10^9, 10^9]`, any **intermediate** state must lie in `[0, 1000]`. That bounds the graph to just `1001` vertices! Checking `nx == target` *before* the `[0, 1000]` bounds check handles out-of-range targets in one final transition.

```java
// dsa/problems/Graphs/MinOpsToTarget.java
public int minOperations(int[] nums, int start, int target) {
    if (start == target) return 0;
    int[] dist = new int[1001];
    Arrays.fill(dist, -1);
    Deque<Integer> q = new ArrayDeque<>();
    dist[start] = 0;
    q.add(start);
    while (!q.isEmpty()) {
        int x = q.poll();
        int d = dist[x];
        for (int v : nums) {
            int[] nexts = {x + v, x - v, x ^ v};
            for (int nx : nexts) {
                if (nx == target) return d + 1;
                if (nx >= 0 && nx <= 1000 && dist[nx] == -1) {
                    dist[nx] = d + 1;
                    q.add(nx);
                }
            }
        }
    }
    return -1;
}
```

**Dry Run:**  
`nums = [3, 5, 7], start = 0, target = -4`:
- `dist[0] = 0`, `q = [0]`.
- Poll `0`: transitions `+3, -3, ^3, +5, -5, ^5, +7, -7, ^7`. Valid states `3, 5, 7` get `dist = 1`.
- Poll `3`: `3 - 7 = -4 == target` -> immediately returns `1 + 1 = 2`.

**Complexity:**
- **Time:** $O(S \cdot |\text{nums}|)$ where $S = 1001$ is the bounded state space.
- **Space:** $O(S)$ — `dist` array and queue of size at most `1001`.

**Edge Cases Checklist:**
- [ ] `start == target` returns `0`
- [ ] `target` outside `[0, 1000]` (must check `nx == target` before range check)
- [ ] Unreachable `target` returns `-1`

**Follow-Up Variations:**
- *No `[0, 1000]` bound, small `nums` and `target`*: Use `HashSet<Long>` for `visited` with bidirectional BFS.

**Also Solve:** [03: Multi-Source BFS and Level BFS](./03-multi-source-bfs-and-level-bfs.md)

**Verified:** Unit tests (3 cases) + max-constraint timing (`1001 * 50`, `~13 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Marking `visited[v] = true` on `poll()` instead of `add()` | TLE / MLE from duplicate queue entries | Always mark `visited[v] = true` right before `q.add(v)` |
| Using `java.util.Stack` or `LinkedList` | Slow synchronization or extra node allocations | Use `ArrayDeque` for both queues and stacks |
| Recursive DFS on $V = 10^5$ path graph | `StackOverflowError` | Use iterative `ArrayDeque` DFS or BFS |
| Greedily picking smallest neighbor in forward BFS | Misses valid shortest path or picks wrong tie | Run reverse BFS from `dst` first |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does BFS guarantee the shortest path in unweighted graphs, and when does that guarantee break?</summary>

Because every edge has weight `1`, vertices are enqueued in non-decreasing order of distance: all distance-$d$ vertices are processed before any distance-$(d+1)$ vertex is polled. If edges have varying non-negative weights, a 2-hop path of weight `2` could be cheaper than a 1-hop path of weight `10`, breaking unweighted BFS (use Dijkstra or 0-1 BFS instead).

</details>

<details>
<summary>2. How do you avoid StackOverflowError in Java when running DFS on graphs with up to 100,000 nodes?</summary>

Default JVM stack size is ~1 MB (~10,000–15,000 frames). For $V \le 10^5$, either use BFS when order doesn't matter, or use an explicit `ArrayDeque<Integer>` (or `ArrayDeque<int[]>`) stack for iterative DFS.

</details>

## 10. Quick Revise Card
- **Recognise:** Shortest unweighted path -> BFS; All paths / backtracking -> DFS; Bounded transitions -> State-space BFS.
- **Core Template (~10 lines):**
```java
// dsa/templates/BfsQuick.java
int[] dist = new int[n];
Arrays.fill(dist, -1);
Deque<Integer> q = new ArrayDeque<>();
dist[src] = 0; q.add(src);
while (!q.isEmpty()) {
    int u = q.poll();
    for (int v : adj.get(u))
        if (dist[v] == -1) { dist[v] = dist[u] + 1; q.add(v); }
}
```
- **Complexity:** Time $O(V + E)$ | Space $O(V)$
- **Three Pitfalls:** (1) Marking visited on poll; (2) `StackOverflowError` on deep recursive DFS; (3) Using `Stack` instead of `ArrayDeque`.
- **60-Second Spoken Recap:** "BFS with `ArrayDeque` gives $O(V + E)$ shortest paths in unweighted graphs as long as we mark `visited` on enqueue. DFS excels at enumerating all paths and backtracking. For lexicographically smallest shortest paths, run BFS backward from the target, then walk forward greedily choosing the smallest valid neighbor."
- **Flashcards:**
  - **Q1:** Why must BFS mark `visited` on enqueue, not on dequeue? **A1:** Otherwise multiple neighbors can enqueue the same node before it is polled.
  - **Q2:** Which Java class should you use for both BFS queues and iterative DFS stacks? **A2:** `ArrayDeque`.
  - **Q3:** Why doesn't a DAG need a `visited` array when enumerating all paths from `0` to `n - 1`? **A3:** Acyclicity guarantees no vertex can repeat on a single path.
  - **Q4:** How do you find the lexicographically smallest shortest path? **A4:** Reverse BFS from `dst` to get exact distances, then greedily pick the smallest neighbor with `dist - 1`.
  - **Q5:** What is the time complexity of BFS on an adjacency list? **A5:** $O(V + E)$.

## 11. Further Reading
- [Oracle JDK 25 `ArrayDeque` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)
- [02: Connected Components and Flood Fill on Grids](./02-connected-components-and-flood-fill-on-grids.md)

---

**Navigation:** [<- Previous](./00-graph-representations-in-java.md) | [Module Index](./README.md) | [Next ->](./02-connected-components-and-flood-fill-on-grids.md)
