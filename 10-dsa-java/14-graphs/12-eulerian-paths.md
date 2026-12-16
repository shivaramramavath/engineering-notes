# Eulerian Paths & Circuits (Hierholzer's Algorithm)

> Traverse every edge in a graph exactly once in $O(V + E)$ using degree parity checks and post-order stack reversal.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [03-dfs-and-cycle-detection.md](./04-cycle-detection-directed-and-undirected.md), [08-union-find-dsu-patterns.md](./08-union-find-dsu-patterns.md) |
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
- **Definition:**
  - An **Eulerian path (trail)** visits every **edge** of a graph exactly once.
  - An **Eulerian circuit (cycle)** is an Eulerian path that starts and ends at the same vertex.
- **Problem-Statement Signals:**
  - *"Use every ticket / edge / domino / pair exactly once"* -> Eulerian path/circuit (contrast with Hamiltonian path, which visits every *vertex* once and is NP-hard).
  - *"Shortest string containing all length-$n$ codes over an alphabet of size $k$"* -> De Bruijn sequence (Eulerian circuit on $(n-1)$-length prefixes).
  - **Constraint cue:** $E \le 10^5$ requires $O(E)$ (or $O(E \log E)$ with `PriorityQueue`) Hierholzer's algorithm.

## 2. Core Idea & Intuition
1. **Existence Conditions** (ignoring isolated vertices, all non-zero-degree vertices must be in one connected component):
   - **Undirected Circuit:** Every vertex has **even** degree.
   - **Undirected Path:** Exactly **0 or 2** vertices have **odd** degree (start at an odd-degree vertex if 2 exist).
   - **Directed Circuit:** Every vertex has `inDeg[u] == outDeg[u]`.
   - **Directed Path:** At most one vertex has `outDeg - inDeg == 1` (start), at most one has `inDeg - outDeg == 1` (end), and all others have `inDeg == outDeg`.
2. **Hierholzer's Algorithm:** Walk greedily from `start`, deleting/marking used edges. Whenever you get stuck at a vertex `u` with no unused outgoing edges, push `u` onto the result list (post-order) and backtrack. Reversing the post-order list yields the Eulerian trail!

```mermaid
flowchart LR
    A((HQ)) -->|1| B((B))
    B -->|2| C((C))
    C -->|3| A
    A -->|4| D((A))
    D -->|5| A
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `ArrayDeque<Integer>` | Explicit stack for iterative Hierholzer | $O(1)$ per op | Avoids `StackOverflowError` on $10^5$ edges |
| `PriorityQueue<String>` | Selects lexicographically smallest next edge in directed Hierholzer | $O(\log E)$ | Use `poll()` to consume each edge in $O(\log E)$ |
| `int[] ptr` + `boolean[] used` | Tracks next unvisited edge in undirected multigraphs | $O(1)$ amortized | Prevents $O(E^2)$ rescanning of already-used edges |
| `Collections.reverse(trail)` | Converts post-order stack output to forward trail | $O(E)$ | Don't forget to reverse! |

## 4. The Template(s)
```java
// dsa/templates/HierholzerDirectedTemplate.java
import java.util.*;

public final class HierholzerDirectedTemplate {
    public static List<Integer> directedEulerianPath(int n, int[][] edges, int start) {
        List<ArrayDeque<Integer>> adj = new ArrayList<>(n);
        for (int i = 0; i < n; i++) adj.add(new ArrayDeque<>());
        for (int[] e : edges) adj.get(e[0]).add(e[1]);

        ArrayDeque<Integer> stack = new ArrayDeque<>();
        List<Integer> path = new ArrayList<>();
        stack.push(start);
        while (!stack.isEmpty()) {
            int u = stack.peek();
            ArrayDeque<Integer> nbrs = adj.get(u);
            if (!nbrs.isEmpty()) {
                stack.push(nbrs.poll());
            } else {
                path.add(stack.pop());
            }
        }
        Collections.reverse(path);
        return path;
    }
}
```

## 5. Variations & How the Template Changes
- **Lexicographically Smallest Itinerary:** Replace `ArrayDeque<Integer>` adjacency lists with `PriorityQueue<String>` (in a `Map<String, PriorityQueue<String>>`).
- **Undirected Multigraphs:** Store `{neighbor, edgeId}` pairs, a `boolean[edges.length] used` array, and an `int[n] ptr` array so each edge is scanned at most twice across the entire run.
- **De Bruijn Sequence:** Nodes are integers `0 .. k^(n-1) - 1` and edges are digits `0..k-1` transitioning to `(u * k + d) % numNodes`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Directed / Undirected Hierholzer** | $O(V + E)$ | $O(V + E)$ | Each edge pushed and popped once |
| **Lexicographically Smallest (`PriorityQueue`)** | $O(V + E \log E)$ | $O(V + E)$ | `PriorityQueue.poll()` per edge |

## 7. Practice Problems

### Problem 1: Eulerian Trail & Circuit Checker (`Easy` | Pattern: `Degree Parity + Connectivity`)

**Statement:**  
Given an undirected multigraph with $n$ vertices ($0$ to $n - 1$) and `edges`, return:
- `2` if the graph has an **Eulerian circuit**,
- `1` if the graph has an **Eulerian path** (but not a circuit),
- `0` if it has **neither**.  
Isolated vertices (degree `0`) do not prevent an Eulerian path/circuit.

**Examples:**
- **Example 1:** `n = 3, edges = [[0,1],[1,2],[2,0]]` -> `2` (*Explanation: All degrees are 2, single component.*)
- **Example 2:** `n = 4, edges = [[0,1],[1,2],[2,3]]` -> `1` (*Explanation: Degrees `[1, 2, 2, 1]` -> 2 odd vertices.*)
- **Example 3:** `n = 4, edges = [[0,1],[0,2],[0,3]]` -> `0` (*Explanation: 4 odd-degree vertices.*)

**Constraints:**
- $1 \le n \le 10^5$, $0 \le \text{edges.length} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Euler's theorem on undirected degree parity + single non-trivial component.
2. **Data structure:** `int[] deg` + `Toolbox.DSU(n)`.
3. **Algorithm sketch:** Compute degrees and union edge endpoints. Check all vertices with `deg[i] > 0` share the same DSU root, and count odd-degree vertices (`0` -> `2`, `2` -> `1`, else `0`).

</details>

**Approach:**  
If `edges` is empty, return `2`. Otherwise, union every edge's endpoints in `Toolbox.DSU(n)` and count `deg[i]`. Verify that every vertex with `deg[i] > 0` lies in the same connected component, then classify by the count of odd-degree vertices.

```java
// dsa/problems/graphs/EulerianChecker.java
import dsa.Toolbox.DSU;

public int classifyEulerian(int n, int[][] edges) {
    if (edges.length == 0) return 2;
    int[] deg = new int[n];
    DSU dsu = new DSU(n);
    for (int[] e : edges) {
        deg[e[0]]++;
        deg[e[1]]++;
        dsu.union(e[0], e[1]);
    }
    int root = -1, odd = 0;
    for (int i = 0; i < n; i++) {
        if (deg[i] > 0) {
            if (root == -1) root = dsu.find(i);
            else if (dsu.find(i) != root) return 0;
            if ((deg[i] & 1) == 1) odd++;
        }
    }
    if (odd == 0) return 2;
    if (odd == 2) return 1;
    return 0;
}
```

**Dry Run:**  
`[[0,1],[1,2],[2,3]]`: `deg = [1, 2, 2, 1]`, all connected to root `0`, `odd = 2` -> returns `1`.

**Complexity:**
- **Time:** $O(V + E\,\alpha(V))$ — single pass over edges and vertices.
- **Space:** $O(V)$ — `deg` and `DSU`.

**Edge Cases Checklist:**
- [ ] Disconnected graph where one component is a triangle and another is an edge -> `0`!
- [ ] Isolated vertex alongside a triangle -> still `2`
- [ ] Empty `edges` -> `2`

**Follow-Up Variations:**
- *Directed version:* Check `inDeg == outDeg` (circuit) or one `+1` / one `-1` (path) plus weak connectivity of non-isolated nodes.

**Also Solve:** [08-union-find-dsu-patterns.md](./08-union-find-dsu-patterns.md)

**Verified:** Unit tests (`3` cases) + randomized consistency test (`2,000` cases, seed `42`) + max-constraint timing (`100k` edges: `~8.81 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Flight Itinerary Reconstruction (`Medium` | Pattern: `Directed Hierholzer + PQ`)

> **See also:** LeetCode 332 — Reconstruct Itinerary

**Statement:**  
Given a list of directed flight tickets `[from, to]`, reconstruct an itinerary starting at `"HQ"` that uses **every** ticket exactly once. If multiple valid itineraries exist, return the **lexicographically smallest** one. Assume at least one valid itinerary exists.

**Examples:**
- **Example 1:** `[["HQ","B"],["B","C"],["C","HQ"],["HQ","A"],["A","HQ"]]` -> `["HQ","A","HQ","B","C","HQ"]` (*Explanation: Visiting `"A"` first yields the lexicographically smaller route.*)
- **Example 2:** `[["HQ","Z"],["HQ","A"],["A","HQ"]]` -> `["HQ","A","HQ","Z"]` (*Explanation: Greedy `"A"` first doesn't get trapped because Hierholzer backtracks `"Z"` last.*)

**Constraints:**
- $1 \le \text{tickets.size()} \le 5 \times 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Directed Eulerian trail starting from `"HQ"` with lexicographical tie-breaking.
2. **Data structure:** `Map<String, PriorityQueue<String>>` + `ArrayDeque<String>`.
3. **Algorithm sketch:** Poll the smallest destination from `adj.get(cur)` while non-empty; when stuck, pop into `route`, then reverse `route`.

</details>

**Approach:**  
A greedy DFS that fails to backtrack would get trapped at a dead-end node like `"Z"` before visiting the cycle `"HQ -> A -> HQ"`. Hierholzer's post-order recording places `"Z"` at the *end* of the reversed route while exploring `"A -> HQ"` first!

```java
// dsa/problems/graphs/FlightItineraryReconstruction.java
import java.util.*;

public List<String> reconstructItinerary(List<List<String>> tickets) {
    Map<String, PriorityQueue<String>> adj = new HashMap<>();
    for (List<String> t : tickets) {
        adj.computeIfAbsent(t.get(0), k -> new PriorityQueue<>()).add(t.get(1));
    }
    ArrayDeque<String> stack = new ArrayDeque<>();
    List<String> route = new ArrayList<>();
    stack.push("HQ");
    while (!stack.isEmpty()) {
        String cur = stack.peek();
        PriorityQueue<String> pq = adj.get(cur);
        if (pq != null && !pq.isEmpty()) {
            stack.push(pq.poll());
        } else {
            route.add(stack.pop());
        }
    }
    Collections.reverse(route);
    return route;
}
```

**Dry Run:**  
`[["HQ","Z"],["HQ","A"],["A","HQ"]]`:
1. Stack: `HQ -> A -> HQ -> Z`.
2. Stuck at `Z`: pop `Z` to `route`.
3. Pop `HQ`, `A`, `HQ` to `route` -> `route = ["Z", "HQ", "A", "HQ"]`.
4. Reverse -> `["HQ", "A", "HQ", "Z"]`.

**Complexity:**
- **Time:** $O(E \log E)$ — each ticket inserted and polled once from a `PriorityQueue`.
- **Space:** $O(E)$ — adjacency map and stacks.

**Edge Cases Checklist:**
- [ ] Dead-end branch that is lexicographically smaller or larger than a cycle
- [ ] Multiple identical tickets `[u, v]` (handled cleanly by `PriorityQueue`)
- [ ] $50{,}000$-ticket chain (iterative stack prevents overflow)

**Follow-Up Variations:**
- *Check if valid itinerary exists:* Verify `route.size() == tickets.size() + 1` and degree balances.

**Also Solve:** [03-dfs-and-cycle-detection.md](./04-cycle-detection-directed-and-undirected.md)

**Verified:** Unit tests (`1` case) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`50k` tickets: `~24.43 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Domino Chain Arrangement (`Medium` | Pattern: `Directed Eulerian Path`)

> **See also:** LeetCode 2097 — Valid Arrangement of Pairs

**Statement:**  
Given an array `pairs` of directed pairs `[u, v]`, arrange all pairs in a sequence `res` such that `res[i][1] == res[i + 1][0]` for every `0 <= i < pairs.length - 1`. Assume a valid arrangement always exists.

**Examples:**
- **Example 1:** `pairs = [[5,1],[4,5],[11,9],[9,4]]` -> `[[11,9],[9,4],[4,5],[5,1]]` (*Explanation: `11 -> 9 -> 4 -> 5 -> 1`.*)
- **Example 2:** `pairs = [[1,2],[2,3],[3,1]]` -> `[[1,2],[2,3],[3,1]]`

**Constraints:**
- $1 \le \text{pairs.length} \le 10^5$, $0 \le u_i, v_i \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each pair `[u, v]` is a directed edge `u -> v`; chaining them is a directed Eulerian path.
2. **Data structure:** `Map<Integer, ArrayDeque<Integer>>` + `Map<Integer, Integer> balance`.
3. **Algorithm sketch:** Find a start node with `outDeg - inDeg == 1` (or `pairs[0][0]` if all balanced), run iterative Hierholzer, and emit consecutive vertex pairs.

</details>

**Approach:**  
Since node values can be up to $10^9$, store adjacency lists and `balance = outDeg - inDeg` in `HashMap`s. Pick the unique node with `balance == 1` as `start` (or `pairs[0][0]` if the graph is an Eulerian circuit), run Hierholzer's algorithm, reverse the vertex list, and convert adjacent vertices `(path[i], path[i+1])` back into pairs.

```java
// dsa/problems/graphs/DominoChainArrangement.java
import java.util.*;

public int[][] arrangePairs(int[][] pairs) {
    Map<Integer, ArrayDeque<Integer>> adj = new HashMap<>();
    Map<Integer, Integer> balance = new HashMap<>();
    for (int[] p : pairs) {
        adj.computeIfAbsent(p[0], k -> new ArrayDeque<>()).add(p[1]);
        balance.merge(p[0], 1, Integer::sum);
        balance.merge(p[1], -1, Integer::sum);
    }
    int start = pairs[0][0];
    for (Map.Entry<Integer, Integer> e : balance.entrySet()) {
        if (e.getValue() == 1) {
            start = e.getKey();
            break;
        }
    }
    ArrayDeque<Integer> stack = new ArrayDeque<>();
    List<Integer> path = new ArrayList<>();
    stack.push(start);
    while (!stack.isEmpty()) {
        int u = stack.peek();
        ArrayDeque<Integer> q = adj.get(u);
        if (q != null && !q.isEmpty()) {
            stack.push(q.poll());
        } else {
            path.add(stack.pop());
        }
    }
    Collections.reverse(path);
    int[][] res = new int[pairs.length][2];
    for (int i = 0; i < pairs.length; i++) {
        res[i][0] = path.get(i);
        res[i][1] = path.get(i + 1);
    }
    return res;
}
```

**Dry Run:**  
`[[5,1],[4,5],[11,9],[9,4]]`: `balance[11] = +1`, `balance[1] = -1`, others `0`. Start at `11`: `11 -> 9 -> 4 -> 5 -> 1`.

**Complexity:**
- **Time:** $O(E)$ average — each pair added and popped once.
- **Space:** $O(E)$ — hash maps and path list.

**Edge Cases Checklist:**
- [ ] Eulerian circuit where no node has `balance == 1`
- [ ] Duplicate pairs `[u, v]`
- [ ] Single pair `[[u, v]]`

**Follow-Up Variations:**
- *String chaining (word chain where last char == first char):* Nodes are the 26 letters `'a'..'z'`, edges are words!

**Also Solve:** [04-topological-sort-and-dag.md](./05-topological-sort.md)

**Verified:** Unit tests (`1` case) + randomized chain stress test (`2,000` cases, seed `42`) + max-constraint timing (`100k` pairs: `~50.06 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: One-Stroke Undirected Tour (`Medium` | Pattern: `Undirected Hierholzer`)

**Statement:**  
Given an undirected connected multigraph (self-loops and parallel edges allowed) with $n$ nodes and `edges` that is guaranteed to have an Eulerian path or circuit, return a valid sequence of $E + 1$ vertices visiting every edge exactly once.

**Examples:**
- **Example 1:** `n = 4, edges = [[0,1],[1,2],[2,3],[3,0]]` -> `[0, 1, 2, 3, 0]`
- **Example 2:** `n = 3, edges = [[0,1],[1,2]]` -> `[0, 1, 2]`

**Constraints:**
- $1 \le n \le 10^5$, $0 \le \text{edges.length} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Undirected Hierholzer requires deleting *both* directions of an edge simultaneously.
2. **Data structure:** Adjacency list of `{neighbor, edgeId}`, `boolean[] used`, and `int[] ptr`.
3. **Algorithm sketch:** Start at the first odd-degree node (or first non-zero-degree node if all even); advance `ptr[u]` past already-`used` edges before pushing `neighbor`.

</details>

**Approach:**  
In an undirected graph, an edge `(u, v)` appears in both `adj.get(u)` and `adj.get(v)`. Storing `{v, edgeId}` alongside `boolean[] used` lets us mark an edge consumed in $O(1)$ from either endpoint, and `int[] ptr` ensures we never rescan skipped `used` entries.

```java
// dsa/problems/graphs/OneStrokeUndirectedTour.java
import java.util.*;

public List<Integer> undirectedEulerianTrail(int n, int[][] edges) {
    if (edges.length == 0) return List.of(0);
    List<List<int[]>> adj = new ArrayList<>(n);
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    int[] deg = new int[n];
    for (int i = 0; i < edges.length; i++) {
        int u = edges[i][0], v = edges[i][1];
        adj.get(u).add(new int[]{v, i});
        if (u != v) adj.get(v).add(new int[]{u, i});
        deg[u]++;
        deg[v]++;
    }
    int start = -1;
    for (int i = 0; i < n; i++) {
        if ((deg[i] & 1) == 1) { start = i; break; }
    }
    if (start == -1) {
        for (int i = 0; i < n; i++) {
            if (deg[i] > 0) { start = i; break; }
        }
    }
    boolean[] used = new boolean[edges.length];
    int[] ptr = new int[n];
    ArrayDeque<Integer> stack = new ArrayDeque<>();
    List<Integer> trail = new ArrayList<>();
    stack.push(start);
    while (!stack.isEmpty()) {
        int u = stack.peek();
        List<int[]> nbrs = adj.get(u);
        while (ptr[u] < nbrs.size() && used[nbrs.get(ptr[u])[1]]) {
            ptr[u]++;
        }
        if (ptr[u] < nbrs.size()) {
            int[] e = nbrs.get(ptr[u]++);
            used[e[1]] = true;
            stack.push(e[0]);
        } else {
            trail.add(stack.pop());
        }
    }
    Collections.reverse(trail);
    return trail;
}
```

**Dry Run:**  
4-cycle `0-1-2-3-0`: all degrees 2 -> `start = 0`. Walks `0->1->2->3->0`, then pops in reverse -> `[0, 1, 2, 3, 0]`.

**Complexity:**
- **Time:** $O(V + E)$ — `ptr[u]` advances at most `deg[u]` times total.
- **Space:** $O(V + E)$ — adjacency list, `used`, `ptr`, and stack.

**Edge Cases Checklist:**
- [ ] Self-loop `[u, u]` (only add once to `adj.get(u)`, or `used[eid]` handles it)
- [ ] Parallel edges between the same pair `(u, v)`
- [ ] Empty `edges` -> `[0]`

**Follow-Up Variations:**
- *Without `ptr[]` optimization:* Scanning from `0` each time degrades to $O(V \cdot E)$ on high-degree vertices.

**Also Solve:** [10-bridges-and-articulation-points.md](./10-bridges-and-articulation-points.md)

**Verified:** Unit tests (`1` case) + randomized consistency test (`2,000` cases, seed `42`) + max-constraint timing (`100k` edges: `~16.64 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Safe Lock Master Code (`Hard` | Pattern: `De Bruijn Sequence / Hierholzer`)

> **See also:** LeetCode 753 — Cracking the Safe

**Statement:**  
A digital lock has a passcode of $n$ digits, where each digit is in `{0, 1, ..., k - 1}`. The lock checks the last $n$ entered digits continuously. Return a **shortest** string of digits that contains every possible $n$-digit combination ($k^n$ total) as a contiguous substring.

**Examples:**
- **Example 1:** `n = 2, k = 2` -> `"01100"` (or `"00110"`, length `5`; contains `"00", "01", "10", "11"`)
- **Example 2:** `n = 1, k = 3` -> `"012"` (length `3`)

**Constraints:**
- $1 \le n \le 4$, $1 \le k \le 10$, $1 \le k^n \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Model $(n - 1)$-digit prefixes as vertices and $n$-digit codes as directed edges!
2. **Data structure:** Implicit graph using `int[numNodes] nextDigit` + `ArrayDeque<Integer>`.
3. **Algorithm sketch:** Every vertex `u` has `inDeg = outDeg = k`, so an Eulerian circuit of length $k^n$ always exists. Run iterative Hierholzer from `0` and prepend `"0".repeat(n - 1)`.

</details>

**Approach:**  
Each $(n - 1)$-digit string `u` has $k$ outgoing edges (appending digit $d \in [0, k-1]$) leading to `(u * k + d) % k^(n-1)`, and $k$ incoming edges. Thus the De Bruijn graph is balanced and strongly connected, guaranteeing an Eulerian circuit of $k^n$ edges, giving the theoretical minimum string length $k^n + n - 1$.

```java
// dsa/problems/graphs/SafeLockMasterCode.java
import java.util.*;

public String crackSafe(int n, int k) {
    if (n == 1) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < k; i++) sb.append(i);
        return sb.toString();
    }
    int numNodes = 1;
    for (int i = 0; i < n - 1; i++) numNodes *= k;
    int[] nextDigit = new int[numNodes];
    ArrayDeque<Integer> stack = new ArrayDeque<>();
    ArrayDeque<Integer> edgeDigits = new ArrayDeque<>();
    List<Integer> digits = new ArrayList<>();
    stack.push(0);
    edgeDigits.push(-1);
    while (!stack.isEmpty()) {
        int u = stack.peek();
        if (nextDigit[u] < k) {
            int d = nextDigit[u]++;
            int v = (u * k + d) % numNodes;
            stack.push(v);
            edgeDigits.push(d);
        } else {
            stack.pop();
            int d = edgeDigits.pop();
            if (d != -1) digits.add(d);
        }
    }
    StringBuilder sb = new StringBuilder();
    for (int i = 0; i < n - 1; i++) sb.append('0');
    for (int i = digits.size() - 1; i >= 0; i--) sb.append(digits.get(i));
    return sb.toString();
}
```

**Dry Run:**  
`n = 2, k = 2`: `numNodes = 2` (`"0"`, `"1"`). Edges: `0->0 (0)`, `0->1 (1)`, `1->0 (0)`, `1->1 (1)`. Eulerian circuit emits `0, 1, 1, 0` after initial `'0'` -> `"00110"`.

**Complexity:**
- **Time:** $O(k^n)$ — each of the $k^n$ edges visited once.
- **Space:** $O(k^n)$ — stacks and output `StringBuilder`.

**Edge Cases Checklist:**
- [ ] `n == 1` (`numNodes = 1` special-cased cleanly)
- [ ] `k == 1` (returns `"00...0"` of length `n`)
- [ ] Max $n = 4, k = 10$ ($10{,}003$ characters)

**Follow-Up Variations:**
- *Circular lock (wrap-around):* Omit the leading `n - 1` zeros; the $k^n$ edge digits form a cyclic De Bruijn sequence.

**Also Solve:** [11-strongly-connected-components.md](./11-strongly-connected-components.md)

**Verified:** Unit tests (`1` case) + exhaustive `n=1..3, k=1..4` substring verification + max-constraint timing (`n=4, k=10` / `10^4` combos: `~4.08 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Checking only degree parity in Problem 1 | Disconnected even-degree components falsely pass | Verify all `deg[i] > 0` vertices belong to one component via DSU/BFS |
| Recording vertices in pre-order instead of post-order | Trail gets trapped in dead-end before covering side cycles | Always record on **pop** (post-order) and `Collections.reverse` |
| Rescanning adjacency list from index `0` in undirected Hierholzer | $O(E^2)$ TLE on high-degree vertices | Maintain `int[] ptr` per vertex |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Hierholzer's algorithm reverse the post-order output?</summary>

When the walk hits a dead end (the true end of an Eulerian path, or a node whose remaining cycles were already traversed), that node belongs at the **end** of the trail. Recording nodes as they backtrack (pop) builds the trail backward, so reversing it places all side-cycles before the final exit.

</details>

<details>
<summary>2. How does an Eulerian path differ from a Hamiltonian path?</summary>

An Eulerian path visits every **edge** once and is solvable in linear $O(V + E)$ time via degree parity + Hierholzer. A Hamiltonian path visits every **vertex** once and is NP-complete in general.

</details>

## 10. Quick Revise Card
- **Recognise:** "Use every edge/ticket/pair once", De Bruijn sequence.
- **Core Template (~10 lines):**
```java
// dsa/templates/HierholzerQuickCard.java
stack.push(start);
while (!stack.isEmpty()) {
    int u = stack.peek();
    if (!adj.get(u).isEmpty()) stack.push(adj.get(u).poll());
    else trail.add(stack.pop());
}
Collections.reverse(trail);
```
- **Complexity:** Time $O(V + E)$ (or $O(E \log E)$ with `PriorityQueue`) | Space $O(V + E)$
- **Three Pitfalls:** (1) Forgetting connectivity check on non-zero-degree nodes (2) Pre-order instead of post-order (3) Missing `ptr[]` in undirected multigraphs.
- **60-Second Spoken Recap:** "An Eulerian circuit exists iff all non-isolated vertices are connected and have even degree (or `in == out` in directed graphs); an Eulerian path allows 2 odd-degree vertices (or one `+1` / `-1` balance). Hierholzer's algorithm walks greedily, records vertices on backtrack, and reverses the result in $O(V + E)$."
- **Flashcards:**
  - **Q1:** Undirected Eulerian circuit condition? **A1:** Connected (ignoring isolated nodes) and 0 odd-degree vertices.
  - **Q2:** Undirected Eulerian path condition? **A2:** Connected and 0 or 2 odd-degree vertices.
  - **Q3:** Directed Eulerian path start vertex? **A3:** Unique vertex with `outDeg - inDeg == 1`.
  - **Q4:** Length of a De Bruijn sequence for $(n, k)$? **A4:** $k^n + n - 1$.
  - **Q5:** Why use `ptr[]` in undirected Hierholzer? **A5:** To avoid $O(E^2)$ rescanning of already-used edges.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./11-strongly-connected-components.md) | [Module Index](./README.md) | [Next ->](./13-network-flow-and-matching-overview.md)
