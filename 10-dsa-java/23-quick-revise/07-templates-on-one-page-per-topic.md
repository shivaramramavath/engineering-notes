# 07 — Templates on One Page Per Topic

> Compact ~10-line muscle-memory Java templates for every core DSA pattern. Memorize the invariants, not just the syntax.

---

## 1. Two Pointers (Opposite-End)

- **Invariant:** Sorted input; discard whichever pointer cannot improve the target. Time $O(n)$, Space $O(1)$.

```java
// dsa/templates/TwoPointers.java
int left = 0, right = nums.length - 1;
while (left < right) {
    int sum = nums[left] + nums[right];
    if (sum == target) return new int[]{left, right};
    if (sum < target) left++;
    else right--;
}
```

---

## 2. Sliding Window (Variable-Length)

- **Invariant:** Expand `right` each step; shrink `left` while invalid (for longest) or while valid (for shortest). Time $O(n)$, Space $O(|\Sigma|)$.

```java
// dsa/templates/SlidingWindow.java
int left = 0, best = 0;
for (int right = 0; right < n; right++) {
    add(nums[right]);
    while (!isValid()) {
        remove(nums[left++]);
    }
    best = Math.max(best, right - left + 1);
}
```

---

## 3. Prefix Sum + `HashMap`

- **Invariant:** Subarray $(i, j]$ has sum `prefix[j] - prefix[i]`. Seed `0L -> 1` (count) or `0L -> -1` (max length). Time $O(n)$, Space $O(n)$.

```java
// dsa/templates/PrefixSumMap.java
Map<Long, Integer> seen = new HashMap<>();
seen.put(0L, 1);
long prefix = 0;
int count = 0;
for (int x : nums) {
    prefix += x;
    count += seen.getOrDefault(prefix - target, 0);
    seen.merge(prefix, 1, Integer::sum);
}
```

---

## 4. Binary Search (Lower Bound & Answer Space)

- **Invariant:** Search `[lo, hi]` for the **first** `mid` where `feasible(mid)` is `true`. Time $O(\log R \cdot T_{\text{check}})$, Space $O(1)$.

```java
// dsa/templates/BinarySearchLowerBound.java
int lo = minAns, hi = maxAns;
while (lo < hi) {
    int mid = lo + (hi - lo) / 2;
    if (feasible(mid)) hi = mid;
    else lo = mid + 1;
}
return lo;
```

---

## 5. Monotonic Stack & Monotonic Deque

- **Invariant:** Stack stores indices in strictly decreasing value order (for Next Greater Element). Time $O(n)$, Space $O(n)$.

```java
// dsa/templates/MonotonicStack.java
int[] nge = new int[n];
Arrays.fill(nge, -1);
Deque<Integer> st = new ArrayDeque<>();
for (int i = 0; i < n; i++) {
    while (!st.isEmpty() && nums[st.peek()] < nums[i]) {
        nge[st.pop()] = nums[i];
    }
    st.push(i);
}
```

- **Sliding Window Maximum (Deque):** Front holds the max index in `[i - k + 1, i]`.

```java
// dsa/templates/MonotonicDeque.java
Deque<Integer> dq = new ArrayDeque<>();
for (int i = 0; i < n; i++) {
    if (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();
    while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) dq.pollLast();
    dq.offerLast(i);
    if (i >= k - 1) ans[i - k + 1] = nums[dq.peekFirst()];
}
```

---

## 6. Linked List (Reverse & Cycle Detection)

- **Invariant:** Reuses `ListNode` from `01-java-toolbox`. Time $O(n)$, Space $O(1)$.

```java
// dsa/templates/LinkedListOps.java
ListNode prev = null, curr = head;
while (curr != null) {
    ListNode next = curr.next;
    curr.next = prev;
    prev = curr;
    curr = next;
}
return prev;
```

---

## 7. Binary Tree DFS & Level-Order BFS

- **Invariant:** Reuses `TreeNode` from `01-java-toolbox`. Post-order combines left/right results; BFS processes level size snapshot. Time $O(n)$, Space $O(h)$ / $O(w)$.

```java
// dsa/templates/TreeBFS.java
Deque<TreeNode> q = new ArrayDeque<>();
if (root != null) q.offer(root);
while (!q.isEmpty()) {
    int sz = q.size();
    for (int i = 0; i < sz; i++) {
        TreeNode node = q.poll();
        if (node.left != null) q.offer(node.left);
        if (node.right != null) q.offer(node.right);
    }
}
```

---

## 8. Grid BFS (4-Directional Shortest Path)

- **Invariant:** Mark `vis[nr][nc] = true` **on enqueue** to prevent duplicate visits. Time $O(R \cdot C)$, Space $O(R \cdot C)$.

```java
// dsa/templates/GridBFS.java
int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
Deque<int[]> q = new ArrayDeque<>();
q.offer(new int[]{sr, sc, 0});
vis[sr][sc] = true;
while (!q.isEmpty()) {
    int[] cur = q.poll();
    for (int[] d : dirs) {
        int nr = cur[0] + d[0], nc = cur[1] + d[1];
        if (nr >= 0 && nr < R && nc >= 0 && nc < C && !vis[nr][nc] && grid[nr][nc] != '#') {
            vis[nr][nc] = true;
            q.offer(new int[]{nr, nc, cur[2] + 1});
        }
    }
}
```

---

## 9. Topological Sort (Kahn's Algorithm)

- **Invariant:** Repeatedly peel `indegree == 0` nodes; if `processed < n`, a cycle exists. Time $O(V + E)$, Space $O(V + E)$.

```java
// dsa/templates/KahnTopoSort.java
Deque<Integer> q = new ArrayDeque<>();
for (int i = 0; i < n; i++) if (indeg[i] == 0) q.offer(i);
List<Integer> order = new ArrayList<>();
while (!q.isEmpty()) {
    int u = q.poll();
    order.add(u);
    for (int v : adj.get(u)) if (--indeg[v] == 0) q.offer(v);
}
```

---

## 10. Dijkstra's Shortest Path (Lazy Deletion)

- **Invariant:** Skip stale heap entries (`d > dist[u]`) since `PriorityQueue` has no decrease-key. Time $O((V + E) \log V)$, Space $O(V + E)$.

```java
// dsa/templates/Dijkstra.java
long[] dist = new long[n];
Arrays.fill(dist, Long.MAX_VALUE / 4);
dist[src] = 0;
PriorityQueue<long[]> pq = new PriorityQueue<>(Comparator.comparingLong(a -> a[0]));
pq.offer(new long[]{0L, src});
while (!pq.isEmpty()) {
    long[] cur = pq.poll();
    long d = cur[0];
    int u = (int) cur[1];
    if (d > dist[u]) continue;
    for (int[] e : adj.get(u)) {
        if (d + e[1] < dist[e[0]]) {
            dist[e[0]] = d + e[1];
            pq.offer(new long[]{dist[e[0]], e[0]});
        }
    }
}
```

---

## 11. Disjoint Set Union (DSU)

- **Invariant:** Path compression + union by rank/size gives $O(\alpha(n))$ amortized per operation (reuses `dsa.Toolbox.DSU` in solutions).

```java
// dsa/templates/DSUCompact.java
int find(int x) {
    return parent[x] == x ? x : (parent[x] = find(parent[x]));
}
boolean union(int a, int b) {
    int ra = find(a), rb = find(b);
    if (ra == rb) return false;
    if (size[ra] < size[rb]) { int t = ra; ra = rb; rb = t; }
    parent[rb] = ra;
    size[ra] += size[rb];
    return true;
}
```

---

## 12. Backtracking (Subsets / Combinations)

- **Invariant:** Choose -> Recurse -> Unchoose; pass `start` index to avoid duplicate sets. Time $O(n \cdot 2^n)$, Space $O(n)$.

```java
// dsa/templates/BacktrackSubsets.java
void dfs(int start, int[] nums, List<Integer> path, List<List<Integer>> res) {
    res.add(new ArrayList<>(path));
    for (int i = start; i < nums.length; i++) {
        path.add(nums[i]);
        dfs(i + 1, nums, path, res);
        path.remove(path.size() - 1);
    }
}
```

---

## 13. Dynamic Programming (0/1 Knapsack Rolling 1D)

- **Invariant:** Iterate capacity **backwards** (`W` down to `w[i]`) so each item is used at most once. Time $O(n W)$, Space $O(W)$.

```java
// dsa/templates/Knapsack01.java
int[] dp = new int[W + 1];
for (int i = 0; i < n; i++) {
    for (int cap = W; cap >= weight[i]; cap--) {
        dp[cap] = Math.max(dp[cap], dp[cap - weight[i]] + val[i]);
    }
}
```

---

## 14. Trie (Prefix Tree)

- **Invariant:** Fixed `TrieNode[26]` array for lowercase English letters. Time $O(L)$ per word, Space $O(\text{total chars} \cdot 26)$.

```java
// dsa/templates/TrieOps.java
void insert(TrieNode root, String word) {
    TrieNode cur = root;
    for (int i = 0; i < word.length(); i++) {
        int idx = word.charAt(i) - 'a';
        if (cur.children[idx] == null) cur.children[idx] = new TrieNode();
        cur = cur.children[idx];
    }
    cur.isEnd = true;
}
```

---

## 15. Fenwick Tree (Binary Indexed Tree)

- **Invariant:** `1`-indexed array; `i += i & -i` updates ancestors, `i -= i & -i` sums prefix `[1..i]`. Time $O(\log n)$, Space $O(n)$.

```java
// dsa/templates/FenwickTree.java
void add(int i, long delta) {
    for (; i < tree.length; i += i & -i) tree[i] += delta;
}
long query(int i) {
    long sum = 0;
    for (; i > 0; i -= i & -i) sum += tree[i];
    return sum;
}
```

---

**Navigation:** [<- Previous](./06-bit-tricks-and-math-formula-sheet.md) | [Module Index](./README.md) | [Next ->](./08-flashcards-by-topic.md)
