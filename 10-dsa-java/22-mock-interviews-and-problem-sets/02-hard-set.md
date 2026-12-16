# Hard Set

> Four challenging problems representing bar-raiser interview rounds: Monotonic Deque, Dijkstra on Grid, Interval DP, and Minimum Window Substring.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [Module 06: Monotonic Deque](../06-two-pointers-and-sliding-window/06-monotonic-deque-window-maximum.md), [Module 14: Shortest Paths](../14-graphs/06-shortest-paths.md), [Module 16: Interval DP](../16-dynamic-programming/10-matrix-chain-and-interval-dp.md) |
| **Estimated Time** | 120–150 min (30–35 min per problem) |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

### Problem 1: Sliding Window Maximum (`Hard` | Pattern: `Monotonic Deque`)

> **See also:** Sliding Window Maximum

**Statement:**  
Given an integer array `nums` of length `n` and a positive window size `k` (`1 <= k <= n`), return an array of length `n - k + 1` containing the maximum element of every contiguous subarray of length `k`.

**Examples:**
- **Example 1:** `nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3` -> `[3, 3, 5, 5, 6, 7]` (*Explanation: Window maxima are `max(1,3,-1)=3`, `max(3,-1,-3)=3`, etc.*)
- **Example 2:** `nums = [-5, -2, -8], k = 3` -> `[-2]` (*Explanation: Single window covering the whole array.*)

**Constraints:**
- $1 \le k \le n \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Fixed-size sliding window asking for `max` (which cannot be maintained by simple subtraction when an element leaves).
2. **Data structure:** Monotonic decreasing `ArrayDeque<Integer>` storing **indices**.
3. **Algorithm sketch:** Before pushing `i`: (1) `pollFirst()` while `peekFirst() <= i - k`; (2) `pollLast()` while `nums[peekLast()] <= nums[i]`; (3) `offerLast(i)`. Once `i >= k - 1`, record `nums[dq.peekFirst()]`.

</details>

**Approach:**  
A `PriorityQueue` with lazy deletion takes $O(n \log n)$ time. A monotonic decreasing deque keeps only candidates that are both inside the current window and not dominated by a newer, larger element to their right. Because each index enters and leaves the deque at most once, the total time is strictly $O(n)$.

```java
// dsa/problems/MockSets/SlidingWindowMaximum.java
public int[] maxWindow(int[] nums, int k) {
    int n = nums.length;
    if (n == 0 || k == 0) {
        return new int[0];
    }
    int[] ans = new int[n - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!dq.isEmpty() && dq.peekFirst() <= i - k) {
            dq.pollFirst();
        }
        while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) {
            dq.pollLast();
        }
        dq.offerLast(i);
        if (i >= k - 1) {
            ans[i - k + 1] = nums[dq.peekFirst()];
        }
    }
    return ans;
}
```

**Dry Run:**  
`nums = [1, 3, -1, -3, 5], k = 3`:
- `i = 0 (1)`: `dq = [0]`
- `i = 1 (3)`: `1 <= 3` popped -> `dq = [1]`
- `i = 2 (-1)`: `dq = [1, 2]` -> `ans[0] = nums[1] = 3`
- `i = 3 (-3)`: `dq = [1, 2, 3]` -> `ans[1] = nums[1] = 3`
- `i = 4 (5)`: `1 <= 4 - 3` expired; `3, 2` popped -> `dq = [4]` -> `ans[2] = 5`.

**Complexity:**
- **Time:** $O(n)$ — each index is offered and polled at most once.
- **Space:** $O(k)$ — deque never holds more than $k$ indices.

**Edge Cases Checklist:**
- [ ] `k == 1` -> returns a copy of `nums`
- [ ] `k == n` -> returns single-element array `[max(nums)]`
- [ ] Strictly decreasing array -> deque holds `k` indices and expires from the front

**Follow-Up Variations:**
- *Longest subarray with `max - min <= limit`:* Maintain two monotonic deques (one decreasing for max, one increasing for min) inside a variable-size window.

**Also Solve:** [06-monotonic-deque-window-maximum.md](../06-two-pointers-and-sliding-window/06-monotonic-deque-window-maximum.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~3 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Minimum Effort Grid Crossing (`Hard` | Pattern: `Dijkstra on Grid`)

> **See also:** Path With Minimum Effort

**Statement:**  
You are given an `m x n` grid `heights` of non-negative integers. Moving between 4-adjacent cells `(r1, c1)` and `(r2, c2)` incurs step cost `|heights[r1][c1] - heights[r2][c2]|`. The **effort** of a path from `(0, 0)` to `(m - 1, n - 1)` is the **maximum** step cost along that path. Return the minimum possible effort over all valid paths.

**Examples:**
- **Example 1:** `heights = [[1,2,2],[3,8,2],[5,3,5]]` -> `2` (*Explanation: Path `(0,0)->(1,0)->(2,0)->(2,1)->(2,2)` has max step difference `|3-1|=2`.*)
- **Example 2:** `heights = [[1,2,3],[3,8,4],[5,3,5]]` -> `1` (*Explanation: `(0,0)->(0,1)->(0,2)->(1,2)->(2,2)` has max step difference `1`.*)

**Constraints:**
- $1 \le m, n \le 200$
- $0 \le \text{heights}[r][c] \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Minimax path ("minimize the maximum edge weight along a path").
2. **Data structure:** Min-heap `PriorityQueue<int[]>` ordered by `effort[r][c]` using `Comparator.comparingInt(a -> a[0])`.
3. **Algorithm sketch:** Relax edge `(u -> v)` with `nextEff = Math.max(eff, Math.abs(h[v] - h[u]))`. Return immediately when `(m - 1, n - 1)` is popped.

</details>

**Approach:**  
Because `max` over non-negative edge weights is monotonically non-decreasing along any path, Dijkstra's greedy invariant holds: the first time `(r, c)` is popped from the min-heap, its recorded effort is optimal. (Alternatively, binary search on the answer + BFS also works in $O(mn \log H)$.)

```java
// dsa/problems/MockSets/MinEffortGridCrossing.java
public int minEffort(int[][] heights) {
    int m = heights.length;
    int n = heights[0].length;
    int[][] effort = new int[m][n];
    for (int[] row : effort) {
        Arrays.fill(row, Integer.MAX_VALUE);
    }
    effort[0][0] = 0;

    PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[0]));
    pq.offer(new int[]{0, 0, 0});
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        int eff = cur[0], r = cur[1], c = cur[2];
        if (eff > effort[r][c]) {
            continue; // Stale heap entry
        }
        if (r == m - 1 && c == n - 1) {
            return eff;
        }
        for (int[] d : dirs) {
            int nr = r + d[0];
            int nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n) {
                int nextEff = Math.max(eff, Math.abs(heights[nr][nc] - heights[r][c]));
                if (nextEff < effort[nr][nc]) {
                    effort[nr][nc] = nextEff;
                    pq.offer(new int[]{nextEff, nr, nc});
                }
            }
        }
    }
    return effort[m - 1][n - 1];
}
```

**Dry Run:**  
`heights = [[1,2,2],[3,8,2],[5,3,5]]`:
- Pop `(0, 0, 0)`: pushes `(1, 0, 1)` and `(2, 1, 0)`.
- Pop `(1, 0, 1)`: pushes `(1, 0, 2)` and `(6, 1, 1)`.
- Pop `(1, 0, 2)`: pushes `(1, 1, 2)`.
- Pop `(1, 1, 2)`: pushes `(3, 2, 2)`.
- Pop `(2, 1, 0)` -> `(2, 2, 0)` -> `(2, 2, 1)` -> `(2, 2, 2)` updates `effort[2][2]` from `3` to `2`.
- Pop `(2, 2, 2)` -> returns `2`.

**Complexity:**
- **Time:** $O(mn \log(mn))$ — standard Dijkstra on a grid graph with $V = mn, E \le 4mn$.
- **Space:** $O(mn)$ — `effort` matrix and priority queue.

**Edge Cases Checklist:**
- [ ] `1 x 1` grid -> returns `0`
- [ ] Stale entries skipped via `if (eff > effort[r][c]) continue;`
- [ ] Safe comparator `Comparator.comparingInt(a -> a[0])` (never subtraction)

**Follow-Up Variations:**
- *Kruskal / DSU approach:* Sort all $2mn - m - n$ grid edges by `|h[u] - h[v]|` and union endpoints until `(0, 0)` and `(m - 1, n - 1)` connect.

**Also Solve:** [06-shortest-paths.md](../14-graphs/06-shortest-paths.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~3 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Minimum Interval Merge Cost (`Hard` | Pattern: `Interval DP`)

> **See also:** Merge Stones / Matrix-Chain-style Interval DP

**Statement:**  
You are given `n` piles of stones arranged in a row, where `stones[i]` is the number of stones in the `i`-th pile. In one move, you must merge two **adjacent** piles into a single pile at a cost equal to the sum of stones in the two merged piles. Repeat until only one pile remains. Return the minimum possible total cost.

**Examples:**
- **Example 1:** `stones = [1, 2, 3, 4]` -> `19` (*Explanation: Merge `(1,2)->3` (cost 3), `(3,3)->6` (cost 6), `(6,4)->10` (cost 10); total `19`.*)
- **Example 2:** `stones = [3, 2, 4, 1]` -> `20` (*Explanation: Merge `(3,2)->5` (5), `(4,1)->5` (5), `(5,5)->10` (10); total `20`.*)

**Constraints:**
- $1 \le \text{stones.length} \le 150$
- $1 \le \text{stones}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Adjacent merges only -> the final merge combines a contiguous left block `[i..k]` and right block `[k+1..j]`.
2. **State:** `dp[i][j]` = minimum cost to merge subarray `stones[i..j]` into a single pile.
3. **Transition:** `dp[i][j] = min_{i <= k < j} (dp[i][k] + dp[k+1][j]) + sum(i..j)`, computed using a prefix-sum array `pref`.

</details>

**Approach:**  
Greedy merging of the smallest adjacent pair fails on `[3, 2, 4, 1]` (or larger asymmetric arrays). Because merging two adjacent blocks leaves their combined sum `pref[j + 1] - pref[i]` as the final merge cost regardless of how each half was formed, the problem has optimal substructure over contiguous intervals `[i, j]`. Filling `dp[i][j]` in increasing order of interval length `len = 2..n` ensures subproblems are ready.

```java
// dsa/problems/MockSets/MinIntervalMergeCost.java
public long minMergeCost(int[] stones) {
    int n = stones.length;
    if (n <= 1) {
        return 0;
    }
    long[] pref = new long[n + 1];
    for (int i = 0; i < n; i++) {
        pref[i + 1] = pref[i] + stones[i];
    }

    long[][] dp = new long[n][n];
    for (int len = 2; len <= n; len++) {
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1;
            dp[i][j] = Long.MAX_VALUE;
            long segSum = pref[j + 1] - pref[i];
            for (int k = i; k < j; k++) {
                dp[i][j] = Math.min(dp[i][j], dp[i][k] + dp[k + 1][j] + segSum);
            }
        }
    }
    return dp[0][n - 1];
}
```

**Dry Run:**  
`stones = [3, 2, 4, 1]`:
- `len = 2`: `dp[0][1] = 5`, `dp[1][2] = 6`, `dp[2][3] = 5`.
- `len = 3`: `dp[0][2] = min(0+6, 5+0) + 9 = 14`; `dp[1][3] = min(0+5, 6+0) + 7 = 12`.
- `len = 4`: `dp[0][3] = min(0+12, 5+5, 14+0) + 10 = 10 + 10 = 20`.

**Complexity:**
- **Time:** $O(n^3)$ — $O(n^2)$ intervals, $O(n)$ split points each.
- **Space:** $O(n^2)$ — `dp` table.

**Edge Cases Checklist:**
- [ ] `n == 1` -> `0` (already one pile)
- [ ] `n == 2` -> `stones[0] + stones[1]`
- [ ] Use `long` for `pref` and `dp` to avoid overflow

**Follow-Up Variations:**
- *Merge `K` adjacent piles per move:* Possible iff `(n - 1) % (K - 1) == 0`; `dp[i][j]` tracks minimum cost to reduce `[i..j]` as much as possible, adding `sum(i..j)` only when `(j - i) % (K - 1) == 0`.

**Also Solve:** [10-matrix-chain-and-interval-dp.md](../16-dynamic-programming/10-matrix-chain-and-interval-dp.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Minimum Window Covering All Target Characters (`Hard` | Pattern: `Sliding Window + Frequency Counts`)

> **See also:** Minimum Window Substring

**Statement:**  
Given two ASCII strings `s` and `t`, return the shortest contiguous substring of `s` that contains every character of `t` with at least the same multiplicity as in `t`. If no such substring exists, return `""`. (If multiple shortest windows exist, return any of them.)

**Examples:**
- **Example 1:** `s = "ADOBECODEBANC", t = "ABC"` -> `"BANC"` (*Explanation: `"BANC"` has length 4 and contains `'A'`, `'B'`, `'C'`.*)
- **Example 2:** `s = "a", t = "aa"` -> `""` (*Explanation: `s` has only one `'a'`.*)

**Constraints:**
- $1 \le s.\text{length}() \le 10^5$
- $1 \le t.\text{length}() \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Shortest contiguous substring satisfying a character-count requirement.
2. **Data structure:** Fixed `int[128]` arrays `need` and `have`, plus `required` (distinct chars in `t`) and `formed` (how many distinct chars currently meet `have[c] >= need[c]`).
3. **Algorithm sketch:** Expand `right` until `formed == required`; then shrink `left` while `formed == required`, recording the minimum window before dropping below `required`.

</details>

**Approach:**  
Checking all substrings takes $O(|s|^2 \cdot |t|)$. By tracking `formed == required`, we check window validity in $O(1)$ without scanning the 128-entry alphabet on every step. Each pointer moves at most $|s|$ times, yielding linear time.

```java
// dsa/problems/MockSets/MinWindowCoveringTarget.java
public String minWindow(String s, String t) {
    if (t.isEmpty() || s.length() < t.length()) {
        return "";
    }
    int[] need = new int[128];
    int required = 0;
    for (int i = 0; i < t.length(); i++) {
        char c = t.charAt(i);
        if (need[c] == 0) {
            required++;
        }
        need[c]++;
    }

    int[] have = new int[128];
    int formed = 0;
    int left = 0;
    int bestLen = Integer.MAX_VALUE;
    int bestStart = 0;

    for (int right = 0; right < s.length(); right++) {
        char rc = s.charAt(right);
        have[rc]++;
        if (need[rc] > 0 && have[rc] == need[rc]) {
            formed++;
        }
        while (formed == required) {
            if (right - left + 1 < bestLen) {
                bestLen = right - left + 1;
                bestStart = left;
            }
            char lc = s.charAt(left);
            if (need[lc] > 0 && have[lc] == need[lc]) {
                formed--;
            }
            have[lc]--;
            left++;
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestStart, bestStart + bestLen);
}
```

**Dry Run:**  
`s = "ADOBECODEBANC", t = "ABC"`:
- Expands `right` to `5` (`"ADOBEC"`): `formed == 3` -> `best = "ADOBEC" (6)`, shrinks `left` to `1`.
- Expands `right` to `10` (`"DOBECODEBA"`): shrinks `left` to `5` (`"CODEBA"`, len 6).
- Expands `right` to `12` (`"C"`): shrinks `left` to `9` (`"BANC"`, len 4) -> `best = "BANC"`.

**Complexity:**
- **Time:** $O(|s| + |t|)$ — single pass over `t` plus two-pointer scan over `s`.
- **Space:** $O(1)$ — fixed 128-element frequency arrays.

**Edge Cases Checklist:**
- [ ] `s.length() < t.length()` -> `""`
- [ ] Duplicate characters in `t` (`t = "aa"`) -> only increments `formed` when `have[c] == need[c]`
- [ ] Unicode input -> replace `int[128]` with `HashMap<Character, Integer>` and use `.equals()` (never `==` on `Integer`)

**Follow-Up Variations:**
- *Minimum window subsequence (order matters):* Use two pointers forward/backward or DP rather than frequency counts.

**Also Solve:** [05-window-with-hashmap-and-counts.md](../06-two-pointers-and-sliding-window/05-window-with-hashmap-and-counts.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`<1 ms`, indicative) passed on JDK `25.0.1`.

---

**Navigation:** [<- Previous](./01-medium-core-set.md) | [Module Index](./README.md) | [Next ->](./03-pattern-mixed-sets.md)
