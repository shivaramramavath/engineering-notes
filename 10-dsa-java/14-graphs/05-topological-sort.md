# 05 — Topological Sort

> Order tasks with dependencies in a Directed Acyclic Graph (DAG) using Kahn's `indegree[]` BFS, `PriorityQueue` tie-breaking, DFS postorder, and DAG longest-path DP.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [04: Cycle Detection: Directed and Undirected](./04-cycle-detection-directed-and-undirected.md) |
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
- **Definition:** A topological ordering of a directed graph $G = (V, E)$ is a linear ordering of all vertices such that for every directed edge $u \to v$, $u$ appears before $v$. A topological order exists **if and only if** $G$ is a Directed Acyclic Graph (DAG).
- **Problem-Statement Signals:**
  - *Prerequisites / build order / dependency resolution* -> Kahn's algorithm (`indegree[]` + `ArrayDeque`).
  - *Lexicographically smallest valid order* -> Kahn's algorithm replacing `ArrayDeque` with `PriorityQueue<Integer>`.
  - *Derive alphabet order from sorted dictionary* -> Build character DAG from first mismatch of adjacent words, then Kahn's.
  - *Longest path / minimum parallel completion time in DAG* -> Relax `dp[v] = max(dp[v], dp[u] + weight[v])` in topological order.

## 2. Core Idea & Intuition
```
Kahn's Algorithm (Peeling Zero-Indegree Nodes):
  0 -> 2
  1 -> 2 -> 3

  indegree: [0:0, 1:0, 2:2, 3:1]
  Queue starts with [0, 1] -> pop 0 (indeg[2]=1) -> pop 1 (indeg[2]=0, push 2)
  -> pop 2 (indeg[3]=0, push 3) -> pop 3.
  Order: [0, 1, 2, 3]  (all 4 visited => DAG!)
```

If a directed cycle exists, every node in (or downstream of) the cycle always has `indegree >= 1`, so `visitedCount < n` when the queue empties.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[] indeg` + `ArrayDeque<Integer>` | Kahn's BFS topological sort | $O(V + E)$ | Always check `idx == n` for cycle detection |
| `PriorityQueue<Integer>` | Lexicographically smallest topological order | $O((V + E) \log V)$ | Use `Comparator.reverseOrder()` for lex-largest |
| `Collections.reverse(postorder)` | DFS-based topological sort | $O(V + E)$ | Must still run 3-color cycle check if input may be cyclic |

## 4. The Template(s)
```java
// dsa/templates/TopologicalSortTemplate.java
// 1. Kahn's Algorithm (Iterative BFS)
public int[] kahnTopoSort(int n, List<List<Integer>> adj, int[] indeg) {
    Deque<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        if (indeg[i] == 0) q.add(i);
    }
    int[] order = new int[n];
    int idx = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        order[idx++] = u;
        for (int v : adj.get(u)) {
            if (--indeg[v] == 0) q.add(v);
        }
    }
    return idx == n ? order : new int[0];
}

// 2. DFS Postorder (assumes DAG, or combine with 3-color state[])
public void dfsTopo(int u, List<List<Integer>> adj, boolean[] vis, List<Integer> post) {
    vis[u] = true;
    for (int v : adj.get(u)) {
        if (!vis[v]) dfsTopo(v, adj, vis, post);
    }
    post.add(u); // reverse `post` at the end
}
```

## 5. Variations & How the Template Changes
- **Unique Topological Order Check:** A DAG has a *unique* topological ordering if and only if `q.size() == 1` at every iteration of Kahn's algorithm.
- **DAG Shortest / Longest Path:** Process edges `u -> v` in Kahn's topological order—no Dijkstra or Bellman-Ford needed, even with negative weights!

## 6. Complexity Analysis
| Variant | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Kahn's (`ArrayDeque`)** | $O(V + E)$ | $O(V + E)$ | Iterative; detects cycles via `idx < n` |
| **Kahn's (`PriorityQueue`)** | $O((V + E) \log V)$ | $O(V + E)$ | Heap operations on zero-indegree nodes |
| **DFS Postorder** | $O(V + E)$ | $O(V + E)$ | Reverse postorder at the end |

## 7. Practice Problems

### Problem 1: Course Schedule Feasibility (`Easy` | Pattern: `Kahn's Algorithm`)

> **See also:** LeetCode 207 — Course Schedule

**Statement:**  
There are `numCourses` courses labeled `0` to `numCourses - 1` and a list of prerequisite pairs `prerequisites[i] = [a, b]`, meaning you must take course `b` before course `a` (`b -> a`). Return `true` if it is possible to finish all courses, or `false` if a circular dependency prevents it.

**Examples:**
- **Example 1:** `numCourses = 2, prerequisites = [[1, 0]]` -> `true`
- **Example 2:** `numCourses = 2, prerequisites = [[1, 0], [0, 1]]` -> `false`

**Constraints:**
- $1 \le \text{numCourses} \le 10^5$
- $0 \le \text{prerequisites.length} \le 2 \cdot 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Feasibility of prerequisites = checking whether the directed graph is a DAG.
2. **Data structure:** Adjacency list (`b -> a`), `int[] indeg`, and `ArrayDeque<Integer>`.
3. **Algorithm sketch:** Run Kahn's algorithm and return `visited == numCourses`.

</details>

**Approach:**  
Watch the edge direction: `[a, b]` means `b -> a`, so `indeg[a]++` and `adj.get(b).add(a)`. Kahn's BFS counts how many courses can be unlocked; if `visited == numCourses`, no cycle exists.

```java
// dsa/problems/Graphs/CourseScheduleFeasible.java
public boolean canFinish(int numCourses, int[][] prerequisites) {
    List<List<Integer>> adj = new ArrayList<>(numCourses);
    for (int i = 0; i < numCourses; i++) adj.add(new ArrayList<>());
    int[] indeg = new int[numCourses];
    for (int[] p : prerequisites) {
        adj.get(p[1]).add(p[0]);
        indeg[p[0]]++;
    }
    Deque<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < numCourses; i++) {
        if (indeg[i] == 0) q.add(i);
    }
    int visited = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        visited++;
        for (int v : adj.get(u)) {
            if (--indeg[v] == 0) q.add(v);
        }
    }
    return visited == numCourses;
}
```

**Dry Run:**  
`prerequisites = [[1, 0], [0, 1]]`:
- `indeg = [1, 1]`. Queue is initially empty. `visited = 0 != 2` -> returns `false`.

**Complexity:**
- **Time:** $O(V + E)$ — linear in courses and prerequisites.
- **Space:** $O(V + E)$ — adjacency list and `indeg` array.

**Edge Cases Checklist:**
- [ ] No prerequisites -> returns `true`
- [ ] Self-prerequisite `[0, 0]` -> `indeg[0] = 1`, returns `false`

**Follow-Up Variations:**
- *Minimum semesters (all available courses per semester):* Use level-size `sz = q.size()` batching in Kahn's BFS.

**Also Solve:** [Problem 2: Valid Course Order](#problem-2-valid-course-order-medium--pattern-kahns-topological-order)

**Verified:** Unit tests (2 cases) passed on JDK `25.0.1`.

---

### Problem 2: Valid Course Order (`Medium` | Pattern: `Kahn's Topological Order`)

> **See also:** LeetCode 210 — Course Schedule II

**Statement:**  
Given `numCourses` (`0` to `numCourses - 1`) and `prerequisites[i] = [a, b]` (`b` must precede `a`), return any valid ordering of all courses that satisfies every prerequisite. If no valid ordering exists, return an empty array `new int[0]`.

**Examples:**
- **Example 1:** `numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]` -> `[0, 1, 2, 3]` (or `[0, 2, 1, 3]`)
- **Example 2:** `numCourses = 2, prerequisites = [[1,0],[0,1]]` -> `[]`

**Constraints:**
- $1 \le \text{numCourses} \le 10^5$
- $0 \le \text{prerequisites.length} \le 2 \cdot 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Same as Problem 1, except we record each popped vertex into `order[idx++]`.
2. **Data structure:** `int[numCourses] order` + `ArrayDeque<Integer>`.
3. **Algorithm sketch:** Return `idx == numCourses ? order : new int[0]`.

</details>

**Approach:**  
Recording nodes as they are polled from Kahn's zero-indegree queue naturally produces a valid topological ordering in $O(V + E)$ without recursion.

```java
// dsa/problems/Graphs/CourseOrder.java
public int[] findOrder(int numCourses, int[][] prerequisites) {
    List<List<Integer>> adj = new ArrayList<>(numCourses);
    for (int i = 0; i < numCourses; i++) adj.add(new ArrayList<>());
    int[] indeg = new int[numCourses];
    for (int[] p : prerequisites) {
        adj.get(p[1]).add(p[0]);
        indeg[p[0]]++;
    }
    Deque<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < numCourses; i++) {
        if (indeg[i] == 0) q.add(i);
    }
    int[] order = new int[numCourses];
    int idx = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        order[idx++] = u;
        for (int v : adj.get(u)) {
            if (--indeg[v] == 0) q.add(v);
        }
    }
    return idx == numCourses ? order : new int[0];
}
```

**Dry Run:**  
`numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]`:
- `indeg = [0, 1, 1, 2]`, `q = [0]`.
- Poll `0` -> `order = [0]`, `1` and `2` drop to `0` -> `q = [1, 2]`.
- Poll `1` -> `order = [0, 1]`, `indeg[3]` drops to `1`.
- Poll `2` -> `order = [0, 1, 2]`, `indeg[3]` drops to `0` -> `q = [3]`.
- Poll `3` -> `order = [0, 1, 2, 3]`, `idx == 4` -> returns `[0, 1, 2, 3]`.

**Complexity:**
- **Time:** $O(V + E)$ — single pass over all vertices and edges.
- **Space:** $O(V + E)$ — adjacency list, `indeg`, `order`, and queue.

**Edge Cases Checklist:**
- [ ] `numCourses = 1, prerequisites = []` -> `[0]`
- [ ] Cycle in a subset of courses -> `idx < numCourses` -> returns `new int[0]`

**Follow-Up Variations:**
- *Check if ordering is unique:* Track `if (q.size() > 1) unique = false;` at the top of the `while` loop.

**Also Solve:** [Problem 3: Lexicographically Smallest Topological Order](#problem-3-lexicographically-smallest-topological-order-medium--pattern-priority-queue-kahns)

**Verified:** Unit test (1 case) passed on JDK `25.0.1`.

---

### Problem 3: Lexicographically Smallest Topological Order (`Medium` | Pattern: `Priority-Queue Kahn's`)

**Statement:**  
Given `n` tasks (`0` to `n - 1`) and directed dependency edges `edges` where `[u, v]` means `u` must precede `v`, return the **lexicographically smallest** valid topological ordering of all `n` tasks. If no valid ordering exists, return `new int[0]`.

**Examples:**
- **Example 1:** `n = 4, edges = [[0,2],[1,3]]` -> `[0, 1, 2, 3]` (*Explanation: At step 2, both `1` and `2` are available; `1 < 2` so `1` is chosen first.*)
- **Example 2:** `n = 3, edges = [[1,0],[0,2]]` -> `[1, 0, 2]`

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{edges.length} \le 2 \cdot 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Whenever multiple tasks have `indegree == 0`, we must always pick the smallest-numbered available task.
2. **Data structure:** Replace `ArrayDeque` with `PriorityQueue<Integer>` (natural min-heap).
3. **Algorithm sketch:** Seed `pq` with all `indeg[i] == 0`. Poll `u = pq.poll()`, append to `order`, decrement `indeg[v]`, and add `v` to `pq` when `indeg[v] == 0`.

</details>

**Approach:**  
Greedily choosing the minimum-ID vertex among all currently available (`indegree == 0`) vertices minimizes the first differing position in the output array, which is the exact definition of lexicographically smallest.

```java
// dsa/problems/Graphs/LexSmallestTopoOrder.java
public int[] lexSmallestTopoOrder(int n, int[][] edges) {
    List<List<Integer>> adj = Toolbox.buildDirectedGraph(n, edges);
    int[] indeg = new int[n];
    for (int[] e : edges) indeg[e[1]]++;
    PriorityQueue<Integer> pq = new PriorityQueue<>();
    for (int i = 0; i < n; i++) {
        if (indeg[i] == 0) pq.add(i);
    }
    int[] order = new int[n];
    int idx = 0;
    while (!pq.isEmpty()) {
        int u = pq.poll();
        order[idx++] = u;
        for (int v : adj.get(u)) {
            if (--indeg[v] == 0) pq.add(v);
        }
    }
    return idx == n ? order : new int[0];
}
```

**Dry Run:**  
`n = 4, edges = [[0,2],[1,3]]`:
- `indeg = [0, 0, 1, 1]`, `pq = {0, 1}`.
- Poll `0`: `indeg[2]` becomes `0` -> `pq = {1, 2}`.
- Poll `1`: `indeg[3]` becomes `0` -> `pq = {2, 3}`.
- Poll `2`, then `3` -> `[0, 1, 2, 3]`.

**Complexity:**
- **Time:** $O((V + E) \log V)$ — each vertex enters and leaves `PriorityQueue` at most once.
- **Space:** $O(V + E)$ — adjacency list, `indeg`, and heap.

**Edge Cases Checklist:**
- [ ] Disconnected components (heap interleaves smallest available IDs across components)
- [ ] Cycle present -> returns `new int[0]`

**Follow-Up Variations:**
- *Lexicographically largest:* Use `new PriorityQueue<>(Comparator.reverseOrder())`.

**Also Solve:** [01: BFS and DFS Patterns (Lexicographically Smallest Shortest Path)](./01-bfs-and-dfs-patterns.md#problem-4-lexicographically-smallest-shortest-path-medium--pattern-reverse-bfs--greedy-reconstruction)

**Verified:** Unit tests (2 cases) + randomized validity stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 4: Alien Dictionary Character Ordering (`Medium` | Pattern: `Character DAG Topological Sort`)

> **See also:** LeetCode 269 — Alien Dictionary

**Statement:**  
You are given an array of lowercase English strings `words` sorted lexicographically according to an unknown alien alphabet. Derive a valid ordering of all distinct characters appearing in `words`. If no valid ordering exists (due to a cycle or an invalid prefix order like `["abc", "ab"]`), return `""`.

**Examples:**
- **Example 1:** `words = ["wrt", "wrf", "er", "ett", "rftt"]` -> `"wertf"`
- **Example 2:** `words = ["abc", "ab"]` -> `""` (*Explanation: `"abc"` cannot precede its strict prefix `"ab"`.*)

**Constraints:**
- $1 \le \text{words.length} \le 100$
- $1 \le \text{words}[i].\text{length} \le 100$, lowercase `'a'`–`'z'`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Adjacent words `(words[i], words[i + 1])` determine at most one directed constraint `c1 -> c2` at their first differing index.
2. **Data structure:** `boolean[26] present`, `List<List<Integer>>` of size `26`, `int[26] indeg`, `ArrayDeque<Integer>`.
3. **Algorithm sketch:** Scan all characters to mark `present`. Compare consecutive pairs `(a, b)`: if `a` is longer than `b` and `b` is a prefix of `a`, return `""`. Otherwise add `a[j] -> b[j]` at the first mismatch and run Kahn's algorithm.

</details>

**Approach:**  
Only the *first* differing character between adjacent words `words[i]` and `words[i + 1]` gives an ordering edge; later characters don't constrain the order. Checking `!diff && a.length() > b.length()` catches the illegal prefix case immediately before running Kahn's BFS.

```java
// dsa/problems/Graphs/AlienDictionary.java
public String alienOrder(String[] words) {
    boolean[] present = new boolean[26];
    int totalChars = 0;
    for (String w : words) {
        for (int i = 0; i < w.length(); i++) {
            int c = w.charAt(i) - 'a';
            if (!present[c]) {
                present[c] = true;
                totalChars++;
            }
        }
    }
    List<List<Integer>> adj = new ArrayList<>(26);
    for (int i = 0; i < 26; i++) adj.add(new ArrayList<>());
    int[] indeg = new int[26];
    for (int i = 0; i < words.length - 1; i++) {
        String a = words[i], b = words[i + 1];
        int minLen = Math.min(a.length(), b.length());
        boolean diff = false;
        for (int j = 0; j < minLen; j++) {
            if (a.charAt(j) != b.charAt(j)) {
                int u = a.charAt(j) - 'a', v = b.charAt(j) - 'a';
                adj.get(u).add(v);
                indeg[v]++;
                diff = true;
                break;
            }
        }
        if (!diff && a.length() > b.length()) return "";
    }
    Deque<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < 26; i++) {
        if (present[i] && indeg[i] == 0) q.add(i);
    }
    StringBuilder sb = new StringBuilder();
    while (!q.isEmpty()) {
        int u = q.poll();
        sb.append((char) ('a' + u));
        for (int v : adj.get(u)) {
            if (--indeg[v] == 0) q.add(v);
        }
    }
    return sb.length() == totalChars ? sb.toString() : "";
}
```

**Dry Run:**  
`words = ["wrt", "wrf", "er", "ett", "rftt"]`:
- Edges: `t -> f` (`wrt` vs `wrf`), `w -> e` (`wrf` vs `er`), `r -> t` (`er` vs `ett`), `e -> r` (`ett` vs `rftt`).
- `indeg` among `{w, e, r, t, f}`: `w:0, e:1, r:1, t:1, f:1`.
- Kahn's emits `w -> e -> r -> t -> f` -> `"wertf"`.

**Complexity:**
- **Time:** $O(C)$ where $C$ is the total number of characters across all words (alphabet size $26$ is constant).
- **Space:** $O(1)$ (fixed alphabet size $26$ + output `StringBuilder`).

**Edge Cases Checklist:**
- [ ] Prefix violation `["abc", "ab"]` -> returns `""`
- [ ] Single word `["z"]` -> returns `"z"`
- [ ] Cycle like `["a", "b", "a"]` -> `sb.length() < totalChars` -> returns `""`

**Follow-Up Variations:**
- *Unique ordering required:* Verify `q.size() == 1` at every step.

**Also Solve:** [Problem 2: Valid Course Order](#problem-2-valid-course-order-medium--pattern-kahns-topological-order)

**Verified:** Unit tests (2 cases) passed on JDK `25.0.1`.

---

### Problem 5: Minimum Time to Complete Parallel Courses (`Hard` | Pattern: `DAG Longest-Path DP`)

> **See also:** LeetCode 2050 — Parallel Courses III

**Statement:**  
There are `n` courses labeled `1` to `n`. You are given `relations[i] = [prev, next]` meaning course `prev` must be finished before `next` can start, and `time[i]` (`0`-indexed) giving the months required to complete course `i + 1`. Courses with all prerequisites satisfied may be taken in parallel. Return the minimum number of months to finish all courses (guaranteed to be a DAG).

**Examples:**
- **Example 1:** `n = 3, relations = [[1,3],[2,3]], time = [3,2,5]` -> `8` (*Explanation: Courses 1 (3 mo) and 2 (2 mo) run in parallel; course 3 starts at month 3 and finishes at `3 + 5 = 8`.*)
- **Example 2:** `n = 5, relations = [[1,5],[2,5],[3,5],[3,4],[4,5]], time = [1,2,3,4,5]` -> `12` (*Explanation: `3 -> 4 -> 5` takes `3 + 4 + 5 = 12`.*)

**Constraints:**
- $1 \le n \le 5 \cdot 10^4$
- $0 \le \text{relations.length} \le \min(5 \cdot 10^4, \frac{n(n-1)}{2})$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** The total time is the **longest weighted path** (critical path) in the DAG.
2. **Data structure:** `int[n] finish` (earliest completion time of course `i`) + Kahn's `ArrayDeque<Integer>`.
3. **Algorithm sketch:** For `indeg[i] == 0`, set `finish[i] = time[i]`. When relaxing `u -> v`, update `finish[v] = max(finish[v], finish[u] + time[v])`.

</details>

**Approach:**  
In a DAG, a course `v` can start only after *all* of its prerequisites `u` finish, so its earliest start time is $\max_{(u \to v)} \text{finish}[u]$, and its earliest completion time is $\text{start}[v] + \text{time}[v]$. Processing nodes in Kahn's topological order ensures `finish[u]` is finalized before `u` relaxes `v`.

```java
// dsa/problems/Graphs/ParallelCoursesTime.java
public int minimumTime(int n, int[][] relations, int[] time) {
    List<List<Integer>> adj = new ArrayList<>(n);
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    int[] indeg = new int[n];
    for (int[] r : relations) {
        int u = r[0] - 1, v = r[1] - 1;
        adj.get(u).add(v);
        indeg[v]++;
    }
    int[] finish = new int[n];
    Deque<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        if (indeg[i] == 0) {
            finish[i] = time[i];
            q.add(i);
        }
    }
    int maxTime = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        if (finish[u] > maxTime) maxTime = finish[u];
        for (int v : adj.get(u)) {
            if (finish[u] + time[v] > finish[v]) {
                finish[v] = finish[u] + time[v];
            }
            if (--indeg[v] == 0) q.add(v);
        }
    }
    return maxTime;
}
```

**Dry Run:**  
`n = 3, relations = [[1,3],[2,3]], time = [3,2,5]`:
- `0`-indexed: `0 -> 2`, `1 -> 2`. `finish = [3, 2, 0]`, `q = [0, 1]`.
- Poll `0`: `maxTime = 3`, `finish[2] = max(0, 3 + 5) = 8`, `indeg[2] = 1`.
- Poll `1`: `finish[2] = max(8, 2 + 5) = 8`, `indeg[2] = 0` -> `q.add(2)`.
- Poll `2`: `maxTime = 8`. Returns `8`.

**Complexity:**
- **Time:** $O(V + E)$ — single Kahn's topological pass.
- **Space:** $O(V + E)$ — adjacency list, `indeg`, `finish`, and queue.

**Edge Cases Checklist:**
- [ ] `relations` empty -> returns `max(time)`
- [ ] `1`-indexed relations (`r[0] - 1, r[1] - 1`)

**Follow-Up Variations:**
- *At most `k` courses per semester (with `time[i] = 1`):* Requires bitmask DP ($N \le 15$), since greedy Kahn's is not optimal under a concurrency cap.

**Also Solve:** [06: Shortest Paths](./06-shortest-paths.md)

**Verified:** Unit tests (2 cases) + max-constraint timing (`n = 50,000`, `~13 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Reversing `[a, b]` prerequisite direction (`a -> b` instead of `b -> a`) | Output order is backward | Read carefully: if `b` is prerequisite of `a`, edge is `b -> a` |
| Forgetting `idx == n` cycle check in Kahn's | Returns partial order on cyclic graphs | Return `new int[0]` when `idx != n` |
| Missing `a.length() > b.length()` prefix check in Alien Dictionary | Invalid `["abc", "ab"]` returns `"abc"` | Return `""` if no mismatch found and `a.length() > b.length()` |
| Using `ArrayDeque` when lexicographically smallest order is required | Arbitrary valid order instead of min-ID | Use `PriorityQueue<Integer>` |

## 9. Interview Questions & Answers
<details>
<summary>1. When should you choose Kahn's algorithm over DFS postorder for topological sort?</summary>

Kahn's algorithm is iterative (no `StackOverflowError` on $V = 10^5$ chains), detects cycles naturally via `visited < n`, supports lexicographical tie-breaking with `PriorityQueue`, and computes level/semester counts directly. DFS postorder is slightly shorter to write when the graph is small and guaranteed acyclic.

</details>

<details>
<summary>2. How do you find the shortest or longest path in a DAG with negative edge weights?</summary>

Run Kahn's topological sort and relax every outgoing edge `u -> v` as `u` is popped. Because every predecessor of `u` has already been processed, one $O(V + E)$ pass finds exact shortest (or longest) paths even with negative weights—faster than Bellman-Ford's $O(V \cdot E)$.

</details>

## 10. Quick Revise Card
- **Recognise:** Dependencies/prerequisites -> Kahn's; Lex-smallest order -> `PriorityQueue` Kahn's; Critical path -> DAG DP in topo order.
- **Core Template (~10 lines):**
```java
// dsa/templates/KahnQuick.java
Deque<Integer> q = new ArrayDeque<>();
for (int i = 0; i < n; i++) if (indeg[i] == 0) q.add(i);
int idx = 0;
while (!q.isEmpty()) {
    int u = q.poll(); order[idx++] = u;
    for (int v : adj.get(u)) if (--indeg[v] == 0) q.add(v);
}
```
- **Complexity:** Time $O(V + E)$ ($O((V + E) \log V)$ with `PriorityQueue`) | Space $O(V + E)$
- **Three Pitfalls:** (1) Backwards edge `[a, b]`; (2) Missing `idx == n` cycle check; (3) Missing prefix check in Alien Dictionary.
- **60-Second Spoken Recap:** "Topological sort orders a DAG so every edge goes forward. Kahn's algorithm maintains `indegree[]` and peels zero-indegree nodes with `ArrayDeque` in $O(V + E)$—or `PriorityQueue` for lexicographical order—and detects cycles whenever fewer than $V$ nodes are processed."
- **Flashcards:**
  - **Q1:** Which graphs have a topological ordering? **A1:** Directed Acyclic Graphs (DAGs).
  - **Q2:** How does Kahn's algorithm detect a cycle? **A2:** Fewer than $V$ vertices are polled before the queue empties.
  - **Q3:** How do you get the lexicographically smallest topological order? **A3:** Replace `ArrayDeque` with `PriorityQueue<Integer>` in Kahn's algorithm.
  - **Q4:** How do you check if a topological ordering is unique? **A4:** `q.size() == 1` at every step of Kahn's algorithm.
  - **Q5:** What is the time complexity of finding the longest path in a DAG? **A5:** $O(V + E)$ via DP in topological order.

## 11. Further Reading
- [04: Cycle Detection: Directed and Undirected](./04-cycle-detection-directed-and-undirected.md)
- [06: Shortest Paths](./06-shortest-paths.md)

---

**Navigation:** [<- Previous](./04-cycle-detection-directed-and-undirected.md) | [Module Index](./README.md) | [Next ->](./06-shortest-paths.md)
