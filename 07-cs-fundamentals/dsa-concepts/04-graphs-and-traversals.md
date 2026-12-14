# Graphs & Traversals (BFS, DFS, Shortest Paths, Topological Sort & Union-Find)

> **Summary:** Graphs model arbitrary pairwise relationships $G = (V, E)$, and their core algorithms systematically explore connectivity, dependencies, and shortest paths using queues, stacks/recursion, priority queues, and disjoint sets.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DSA Concepts |
| **Level** | Intermediate |
| **Prerequisites** | [Trees & Heaps](./03-trees-and-heaps.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 35–45 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
A **graph** $G = (V, E)$ consists of vertices (nodes) $V$ and edges $E$ connecting pairs of vertices. Graphs can be **directed** or **undirected**, **weighted** or **unweighted**, **cyclic** or **acyclic** (e.g., **DAG** — Directed Acyclic Graph). Core graph algorithms include:
- **BFS (Breadth-First Search):** Level-by-level traversal using a queue; finds shortest paths in unweighted graphs.
- **DFS (Depth-First Search):** Deep-branch exploration using recursion/stack; powers cycle detection, connected components, and topological sort.
- **Dijkstra's Algorithm:** Greedy single-source shortest path for graphs with **non-negative** edge weights.
- **Bellman-Ford Algorithm:** Dynamic-programming/relaxation shortest path supporting **negative** edge weights and detecting negative cycles.
- **Topological Sort:** Linear ordering of a DAG's vertices such that for every directed edge $u \to v$, $u$ appears before $v$.
- **Union-Find (Disjoint Set Union / DSU):** Maintains dynamic connected components with near-$O(1)$ `find` and `union` using **path compression** and **union by rank/size**.

## 2. Why It Exists
Trees enforce a strict single-parent hierarchy without cycles, which cannot represent road networks, social graphs, dependency DAGs, or network topologies. Graph algorithms generalize traversal, dependency resolution, and optimization to arbitrary networks—often expressed in terms of $|V|$ and $|E|$ so engineers can choose representations and algorithms suited to sparse ($|E| \approx |V|$) vs. dense ($|E| \approx |V|^2$) graphs.

## 3. Intuition & Analogy
- **BFS:** Ripples spreading outward when you drop a pebble in a pond—every ring of distance $d$ is reached before any node at distance $d+1$.
- **DFS:** Navigating a maze by always taking the first unexplored corridor and marking intersections with chalk until you hit a dead end, then backtracking.
- **Dijkstra:** Water flowing through pipes of different lengths—whichever junction the water reaches *first* is guaranteed to have its shortest path finalized (provided water never flows backward in negative time!).
- **Topological Sort:** Getting dressed or building software—you must put on socks before shoes, and compile library `A` before binary `B`.
- **Union-Find:** Merging social circles—each circle has a group leader; checking if two people are in the same circle just checks if they share the same leader.

## 4. How It Works

```mermaid
flowchart TD
    G["Graph Problem"] --> R{"Representation"}
    R -- "Sparse |E| << |V|^2" --> AL["Adjacency List: O(V + E) space"]
    R -- "Dense or O(1) edge check" --> AM["Adjacency Matrix: O(V^2) space"]
    G --> Q{"Goal?"}
    Q -- "Unweighted shortest path" --> BFS["BFS: O(V + E)"]
    Q -- "Connectivity / Cycles" --> DFS["DFS: O(V + E) or Union-Find: O(alpha(V))"]
    Q -- "Weighted shortest path" --> W{"Negative weights?"}
    W -- "No" --> DIJ["Dijkstra (Min-Heap): O((V + E) log V)"]
    W -- "Yes" --> BF["Bellman-Ford: O(V * E)"]
    Q -- "DAG Ordering" --> TOPO["Kahn's BFS or DFS Postorder: O(V + E)"]
```

### Core Mechanics
- **BFS:** Mark `visited` *when enqueueing* (not when dequeuing!) to prevent duplicate enqueues.
- **DFS Cycle Detection:**
  - *Undirected:* A cycle exists if DFS sees an already-visited neighbor that is **not** the immediate parent.
  - *Directed:* Track 3 states (`Unvisited`, `Visiting` on current recursion stack, `Visited` finished). A back-edge to a `Visiting` node proves a directed cycle.
- **Dijkstra's Relaxation:** Pop vertex $u$ with smallest tentative distance from a Min-Heap. For each neighbor $v$ with weight $w(u, v) \ge 0$, if `dist[u] + w < dist[v]`, update `dist[v]` and push `(dist[v], v)`.
- **Bellman-Ford:** Relax *all* $|E|$ edges $|V| - 1$ times. A $|V|$-th pass that still reduces any distance proves a reachable **negative-weight cycle**.
- **Topological Sort:**
  - *Kahn's Algorithm (BFS):* Repeatedly dequeue nodes with `in-degree == 0` and decrement neighbors' in-degrees. If fewer than $|V|$ nodes are output, a cycle exists.
  - *DFS Postorder:* Append a vertex after all its outgoing neighbors finish, then reverse the list.
- **Union-Find:** `find(x)` follows parent pointers and flattens them directly to the root (**path compression**); `union(x, y)` attaches the smaller/shorter tree under the larger/taller root (**union by rank/size**), achieving $O(\alpha(V))$ amortized time per operation (inverse Ackermann, $\le 4$ for all practical inputs).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Adjacency List** | Array/map of lists storing each vertex's neighbors; $O(V + E)$ space. |
| **Adjacency Matrix** | $|V| \times |V|$ boolean/weight grid; $O(V^2)$ space, $O(1)$ edge existence check. |
| **DAG** | Directed Acyclic Graph; the only directed graphs that admit a topological ordering. |
| **Edge Relaxation** | Updating `dist[v] = min(dist[v], dist[u] + w(u, v))` when a shorter path via $u$ is found. |
| **Negative Cycle** | Cycle whose edge weights sum to $< 0$; makes shortest paths undefined ($-\infty$). |
| **MST (Minimum Spanning Tree)** | Subset of $|V|-1$ edges connecting all vertices of an undirected weighted graph with minimum total weight (Kruskal's / Prim's). |
| **Path Compression & Union by Rank** | DSU optimizations yielding $O(\alpha(n))$ amortized time per operation. |
| **Bipartite Graph** | Graph whose vertices can be 2-colored with no adjacent same-color vertices (equivalently, no odd-length cycles). |

## 6. Worked Example / Numerical
**Dijkstra vs. Negative Edge Failure:**
Consider vertices $S, A, B$ with directed edges:
- $S \to A$ (weight $5$)
- $S \to B$ (weight $2$)
- $A \to B$ (weight $-10$)

**Dijkstra's execution from $S$:**
1. Initialize `dist[S]=0, dist[A]=∞, dist[B]=∞`. Pop `S`: relax `A` (`5`) and `B` (`2`).
2. Min-Heap pops `B` (`dist=2`) and **finalizes** `B` as `2`.
3. Later, Min-Heap pops `A` (`dist=5`), sees $5 + (-10) = -5 < 2$, which violates Dijkstra's invariant that popped vertices are final! Standard Dijkstra with a `visited` set skips `B` and outputs wrong distance `2` instead of `-5`.
**Bellman-Ford:** Relaxes all edges $|V|-1 = 2$ times, propagating `S -> A -> B` to find `dist[B] = -5` accurately.

## 7. Advantages, Disadvantages & Trade-Offs
- **Adjacency List vs. Matrix:** Lists win on sparse graphs ($O(V+E)$ space and fast neighbor iteration); matrices win on dense graphs and $O(1)$ edge lookup.
- **Dijkstra vs. Bellman-Ford:** Dijkstra is much faster ($O((V+E)\log V)$ vs. $O(VE)$) when weights $\ge 0$; Bellman-Ford handles negative weights and detects negative cycles.
- **Union-Find vs. DFS for Connectivity:** DFS is $O(V+E)$ for static graphs; Union-Find excels when edges arrive dynamically (e.g., Kruskal's MST, incremental connectivity) in $O(\alpha(V))$ per edge.

## 8. Comparison Table
| Algorithm | Graph Type | Time Complexity | Space | Key Limitation |
| :--- | :--- | :---: | :---: | :--- |
| **BFS** | Unweighted | $O(V + E)$ | $O(V)$ | Cannot handle unequal weights |
| **DFS** | Any | $O(V + E)$ | $O(V)$ | Does not find shortest paths |
| **Dijkstra (Heap)** | Non-negative weights | $O((V + E) \log V)$ | $O(V + E)$ | Fails on negative weights |
| **Bellman-Ford** | General weighted | $O(V \cdot E)$ | $O(V)$ | Slow on large dense graphs |
| **Topological Sort** | DAG only | $O(V + E)$ | $O(V)$ | Undefined if cycle exists |
| **Union-Find** | Undirected dynamic | $O(E \cdot \alpha(V))$ | $O(V)$ | Does not support edge deletion easily |

## 9. Real-World Usage
- **BFS:** Social network degrees of separation, web crawlers, shortest path in unweighted grids.
- **Dijkstra / A\*:** GPS navigation, OSPF network routing, game pathfinding.
- **Bellman-Ford:** RIP routing protocol, currency arbitrage detection (finding negative-log-rate cycles).
- **Topological Sort:** Build systems (`make`, Bazel), package managers (`npm`, `pip`), task/DAG schedulers (Airflow), spreadsheet formula evaluation.
- **Union-Find:** Kruskal's MST, image segmentation, network connectivity, equivalence class merging.
- For language-specific implementations, see [Java Notes](../../01-languages/java/README.md) and [Python Notes](../../01-languages/python/02-data-structures/README.md).

## 10. Common Misconceptions
1. **"DFS finds the shortest path if you just stop when you hit the target."** False—DFS finds *a* path, not necessarily the shortest one.
2. **"Dijkstra works with negative edge weights as long as there is no negative cycle."** False—a single negative edge can invalidate an already-finalized node, and without a `visited` guard, Dijkstra can degrade to exponential time on crafted negative-edge graphs.
3. **"Union-Find takes $O(1)$ worst-case time."** It takes $O(\alpha(n))$ *amortized* time (effectively constant, $\le 4$), while a single `find` before compression can take $O(\log n)$.

## 11. Quick Revision
- **Adjacency List** ($O(V+E)$) is default for sparse graphs; **Matrix** ($O(V^2)$) for dense graphs.
- **BFS** = unweighted shortest path; **DFS** = cycles, components, topological postorder.
- **Dijkstra** = $O((V+E)\log V)$ for non-negative weights; **Bellman-Ford** = $O(VE)$ for negative weights & negative cycle detection.
- **Topological Sort** works iff graph is a **DAG** (Kahn's BFS or DFS postorder).
- **Union-Find** with path compression + union by rank runs in $O(\alpha(n))$ amortized.
- **1-Minute Spoken Interview Answer:** "Graphs model general networks using adjacency lists for sparse graphs ($O(V+E)$ space) or matrices for dense ones ($O(V^2)$). BFS explores level by level to find unweighted shortest paths in $O(V+E)$, while DFS explores deep branches for cycle detection and connected components. For weighted shortest paths, Dijkstra greedily finalizes the closest node via a min-heap in $O((V+E)\log V)$ when weights are non-negative, whereas Bellman-Ford relaxes all edges $V-1$ times in $O(VE)$ to handle negative weights and detect negative cycles. Topological sort orders DAG dependencies via Kahn's in-degree BFS or DFS postorder, and Union-Find tracks dynamic undirected connectivity in near-constant $O(\alpha(V))$ amortized time using path compression and union by rank."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] When should you represent a graph as an Adjacency List vs. an Adjacency Matrix?</summary>

- **Concise Answer (2–5 sentences):** Use an Adjacency List for sparse graphs ($|E| \ll |V|^2$), as it uses $O(V + E)$ space and lets you iterate over a vertex's actual neighbors in $O(\text{deg}(v))$ time. Use an Adjacency Matrix for dense graphs ($|E| \approx |V|^2$) or when you frequently need $O(1)$ checks for whether a specific edge $(u, v)$ exists.
- **Go Deeper:** For $10^5$ vertices and $2 \times 10^5$ edges, an adjacency matrix would allocate $10^{10}$ entries (~10 GB) and fail immediately, whereas an adjacency list takes only a few megabytes.
- **Likely Follow-Up:** What is the time complexity of BFS on an adjacency matrix? $O(V^2)$, because finding neighbors of each vertex requires scanning an entire row of length $V$.
- **Common Trap:** Assuming BFS is always $O(V+E)$ regardless of representation.
</details>

<details>
<summary>2. [Basic] Why does BFS guarantee the shortest path in an unweighted graph while DFS does not?</summary>

- **Concise Answer (2–5 sentences):** BFS uses a FIFO queue to explore all vertices at distance $d$ from the source before any vertex at distance $d+1$. Thus, the very first time BFS reaches a target vertex, it is guaranteed to have arrived via a minimum-edge path. DFS plunges arbitrarily deep down one branch and may reach the target via a long detour first.
- **Go Deeper:** In a weighted graph with positive integer weights, BFS can still fail unless you split edges of weight $w$ into $w$ unit edges—or better, use Dijkstra (or 0-1 BFS with a deque when weights are only `0` and `1`).
- **Likely Follow-Up:** How does **0-1 BFS** work? Push weight-`0` neighbors to the *front* of a deque and weight-`1` neighbors to the *back*, achieving $O(V+E)$ without a heap.
- **Common Trap:** Marking nodes as visited when *popping* from the BFS queue instead of when *pushing*, which causes duplicate entries and can blow up queue size.
</details>

<details>
<summary>3. [Basic] How does cycle detection differ between undirected and directed graphs in DFS?</summary>

- **Concise Answer (2–5 sentences):** In an undirected graph, an edge $(u, v)$ appears in both directions, so seeing an already-visited neighbor $v$ is only a cycle if $v$ is not $u$'s immediate DFS parent. In a directed graph, reaching a finished (`Visited`) node via a cross/forward edge is *not* a cycle; a cycle exists only if you hit a node currently on the active recursion stack (`Visiting`).
- **Go Deeper:** That is why directed cycle detection uses 3 colors/states (White/Unvisited, Gray/Visiting, Black/Visited) while undirected only needs 2 states plus `parent`.
- **Likely Follow-Up:** How can you detect cycles without DFS? Union-Find for undirected graphs; Kahn's topological sort (`processed_count < V`) for directed graphs.
- **Common Trap:** Using a 2-state `visited` boolean for directed cycle detection (e.g., a diamond DAG $A \to B \to D$ and $A \to C \to D$ would falsely report a cycle at $D$).
</details>

<details>
<summary>4. [Intermediate] Why does Dijkstra's algorithm fail on negative edge weights, and what do you use instead?</summary>

- **Concise Answer (2–5 sentences):** Dijkstra relies on the greedy invariant that once a vertex $u$ is popped as the minimum-distance unvisited node, `dist[u]` cannot be improved later—which only holds if all future edges add $\ge 0$ to the path. A negative edge can later create a shorter path to $u$ through a node that initially looked farther away. Use Bellman-Ford ($O(VE)$) instead.
- **Go Deeper:** If you remove the `visited` check so nodes can be re-pushed, Dijkstra can re-relax nodes exponentially many times on adversarial negative-weight DAGs.
- **Likely Follow-Up:** What if the graph is a DAG with negative edge weights? You can find shortest paths in **$O(V+E)$** by processing vertices in topological order and relaxing outgoing edges once!
- **Common Trap:** Saying Dijkstra only fails when there is a negative *cycle*—even a single negative edge without any cycle breaks standard Dijkstra.
</details>

<details>
<summary>5. [Intermediate] Compare Kahn's Algorithm (BFS) and DFS Postorder for Topological Sort.</summary>

- **Concise Answer (2–5 sentences):** Kahn's algorithm tracks in-degrees, repeatedly outputs zero-in-degree vertices, and decrements neighbors' in-degrees; it naturally detects cycles if fewer than $V$ vertices are processed. DFS postorder runs DFS, appends each vertex *after* all its outgoing neighbors finish, and reverses the result; it requires an explicit 3-state cycle check. Both run in $O(V + E)$ time and $O(V)$ space.
- **Go Deeper:** Kahn's algorithm makes it trivial to find the *lexicographically smallest* topological order simply by replacing the FIFO queue with a Min-Heap ($O((V+E)\log V)$).
- **Likely Follow-Up:** When is a topological ordering unique? When the ordering forms a Hamiltonian path (every consecutive pair has a directed edge, equivalently Kahn's queue always has size 1).
- **Common Trap:** Forgetting to reverse the DFS postorder list (or outputting preorder instead of postorder).
</details>

<details>
<summary>6. [Intermediate] Explain Path Compression and Union by Rank in Union-Find.</summary>

- **Concise Answer (2–5 sentences):** **Union by Rank** (or Size) always attaches the shallower/smaller tree under the root of the deeper/larger tree, keeping tree height $O(\log n)$. **Path Compression** flattens the tree during `find(x)` by pointing every visited node directly to the root. Together, they reduce amortized time per operation to $O(\alpha(n))$, where $\alpha$ is the inverse Ackermann function ($\le 4$ for all practical $n$).
- **Go Deeper:** Path compression alone gives $O(\log n)$ amortized; union by rank alone gives $O(\log n)$ worst-case; combining both unlocks $O(\alpha(n))$.
- **Likely Follow-Up:** Where is Union-Find used in graph algorithms? Kruskal's Minimum Spanning Tree algorithm (checking if adding the next lightest edge creates a cycle) and dynamic connected components.
- **Common Trap:** Calling `union` on arbitrary nodes instead of their `find` roots, which corrupts the forest.
</details>

<details>
<summary>7. [Advanced] Compare Prim's and Kruskal's algorithms for Minimum Spanning Trees (MST).</summary>

- **Concise Answer (2–5 sentences):** Kruskal's sorts all edges ($O(E \log E)$) and greedily adds the lightest edge that doesn't form a cycle using Union-Find; it excels on **sparse** graphs. Prim's grows an MST from a single start vertex using a Min-Heap of crossing edges ($O((V+E)\log V)$ with binary heap, or $O(V^2)$ without heap on dense graphs); it excels on **dense** graphs.
- **Go Deeper:** Both algorithms are justified by the **Cut Property**: the minimum-weight edge crossing any cut of the graph is safe to include in an MST (assuming distinct weights, the MST is unique).
- **Likely Follow-Up:** What if the graph is disconnected? Kruskal's naturally produces a Minimum Spanning Forest across all components, while Prim's only covers the component of the start vertex.
- **Common Trap:** Confusing MST (minimizes *total* edge weight to connect all vertices) with Dijkstra's Shortest Path Tree (minimizes distance from *one* source).
</details>

<details>
<summary>8. [Advanced] How does Bidirectional BFS speed up shortest-path search, and when is it applicable?</summary>

- **Concise Answer (2–5 sentences):** Bidirectional BFS runs two simultaneous BFS searches—one forward from `start` and one backward from `target`—and stops as soon as their frontiers intersect. In a graph with branching factor $b$ and shortest path length $d$, standard BFS explores $O(b^d)$ nodes, whereas Bidirectional BFS explores $O(b^{d/2})$ nodes, an exponential reduction.
- **Go Deeper:** Always expand the *smaller* frontier at each step to keep both sides balanced. It requires knowing the exact target state upfront and being able to generate reverse transitions (predecessors).
- **Likely Follow-Up:** Why can't Bidirectional BFS be used as easily when there are many possible target states? You would have to seed the backward BFS with all target states (multi-source BFS).
- **Common Trap:** Stopping the moment a node is *generated* without finishing the current level or checking if a shorter path exists in weighted variants.
</details>

## 13. Practice Problems with Solutions
1. **A graph has $V = 1{,}000$ vertices and $E = 2{,}500$ edges. Compare space and Dijkstra time for Adjacency List vs. Matrix.**
   - *Solution:* Adjacency List uses $O(V + E) \approx 3{,}500$ units and Dijkstra takes $O((V+E)\log V) \approx 35{,}000$ ops. Adjacency Matrix uses $10^6$ entries and Dijkstra takes $O(V^2) = 10^6$ ops.
2. **In Kahn's algorithm, what does it mean if multiple nodes have `in-degree == 0` simultaneously?**
   - *Solution:* Those tasks have no dependencies on each other and can be executed in any relative order (or in parallel!).
3. **If you run Bellman-Ford on a graph with $5$ vertices and no negative cycles, what is the maximum number of passes needed?**
   - *Solution:* At most $V - 1 = 4$ passes, because any simple shortest path has at most $V - 1$ edges. (An early-exit check stops sooner if a pass makes zero relaxations.)

## 14. Further Reading
- [MIT 6.006: Graphs, BFS, DFS, Shortest Paths](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
- [CLRS — Ch. 20–24 (Elementary Graph Algorithms, MST, Shortest Paths)](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/)
- [CP-Algorithms: Graph Theory & Disjoint Set Union](https://cp-algorithms.com/)

---
**Navigation:** [Previous: Trees & Heaps](./03-trees-and-heaps.md) | [Module Index](./README.md) | [Next: Sorting & Searching](./05-sorting-and-searching.md)
