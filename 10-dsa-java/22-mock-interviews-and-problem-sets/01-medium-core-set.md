# Medium Core Set

> Five high-yield Medium problems covering the core interview workhorses: Sliding Window + HashMap, Monotonic Stack, Binary Search on the Answer, Grid BFS, and 1D Dynamic Programming.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Module 06: Sliding Window](../06-two-pointers-and-sliding-window/README.md), [Module 08: Binary Search](../08-binary-search/README.md), [Module 10: Stacks & Queues](../10-stacks-and-queues/README.md), [Module 14: Graphs](../14-graphs/README.md), [Module 16: DP](../16-dynamic-programming/README.md) |
| **Estimated Time** | 90–120 min (20–25 min per problem) |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

### Problem 1: Longest Substring With At Most K Distinct Characters (`Medium` | Pattern: `Sliding Window + HashMap`)

> **See also:** Longest Substring with At Most K Distinct Characters

**Statement:**  
Given a string `s` and an integer `k`, return the length of the longest contiguous substring of `s` that contains at most `k` distinct characters.

**Examples:**
- **Example 1:** `s = "eceba", k = 2` -> `3` (*Explanation: `"ece"` has 2 distinct characters (`'e'`, `'c'`) and length 3.*)
- **Example 2:** `s = "abaccc", k = 2` -> `4` (*Explanation: `"accc"` has 2 distinct characters (`'a'`, `'c'`) and length 4.*)

**Constraints:**
- $0 \le s.\text{length}() \le 10^5$
- $0 \le k \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** "Longest contiguous substring" + monotonic validity condition (shrinking a valid window keeps it valid).
2. **Data structure:** `HashMap<Character, Integer>` tracking character frequencies inside `[left, right]`.
3. **Algorithm sketch:** Expand `right` and increment `freq`. While `freq.size() > k`, decrement `s.charAt(left)` (removing the key when count reaches `0`) and advance `left`. Update `best = Math.max(best, right - left + 1)`.

</details>

**Approach:**  
Testing all $O(n^2)$ substrings is too slow for $n = 10^5$. Because adding characters never reduces the distinct count and removing characters never increases it, a variable-size sliding window maintains the invariant `freq.size() <= k` in $O(n)$ total steps: each index enters and leaves the window at most once.

```java
// dsa/problems/MockSets/LongestKDistinctSubstring.java
public int longestKDistinct(String s, int k) {
    if (k <= 0 || s.isEmpty()) {
        return 0;
    }
    Map<Character, Integer> freq = new HashMap<>();
    int left = 0;
    int best = 0;
    for (int right = 0; right < s.length(); right++) {
        char rc = s.charAt(right);
        freq.put(rc, freq.getOrDefault(rc, 0) + 1);
        while (freq.size() > k) {
            char lc = s.charAt(left);
            int cnt = freq.get(lc) - 1;
            if (cnt == 0) {
                freq.remove(lc);
            } else {
                freq.put(lc, cnt);
            }
            left++;
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Dry Run:**  
`s = "eceba", k = 2`:
- `right = 0 ('e')`: `{e:1}`, `best = 1`
- `right = 1 ('c')`: `{e:1, c:1}`, `best = 2`
- `right = 2 ('e')`: `{e:2, c:1}`, `best = 3`
- `right = 3 ('b')`: `{e:2, c:1, b:1}` -> shrink `left=0 ('e')` -> `{e:1, c:1, b:1}` -> shrink `left=1 ('c')` -> `{e:1, b:1}`, `best = 3`
- `right = 4 ('a')`: shrinks to `"ba"`, `best = 3`.

**Complexity:**
- **Time:** $O(n)$ — `left` and `right` each advance at most $n$ times.
- **Space:** $O(\min(n, k))$ — at most $k + 1$ keys in `freq`.

**Edge Cases Checklist:**
- [ ] `k == 0` or empty string -> returns `0`
- [ ] `k >= s.length()` -> returns `s.length()`
- [ ] Forgetting `freq.remove(lc)` when count hits `0` (causes `freq.size()` to stay inflated)

**Follow-Up Variations:**
- *ASCII-only input:* Replace `HashMap` with `int[128]` and a `distinct` counter for zero boxing overhead.

**Also Solve:** [05-window-with-hashmap-and-counts.md](../06-two-pointers-and-sliding-window/05-window-with-hashmap-and-counts.md)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~7 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Next Warmer Day Wait (`Medium` | Pattern: `Monotonic Stack`)

> **See also:** Daily Temperatures-style next greater element

**Statement:**  
Given an integer array `temps` representing daily temperatures, return an array `ans` of the same length where `ans[i]` is the number of days you must wait after day `i` to observe a strictly warmer temperature (`temps[j] > temps[i]`, `j > i`). If no future day is warmer, set `ans[i] = 0`.

**Examples:**
- **Example 1:** `temps = [73, 74, 75, 71, 69, 72, 76, 73]` -> `[1, 1, 4, 2, 1, 1, 0, 0]` (*Explanation: Day 2 (`75`) waits 4 days for day 6 (`76`).*)
- **Example 2:** `temps = [30, 30, 30]` -> `[0, 0, 0]` (*Explanation: Strictly warmer means `>` not `>=`.*)

**Constraints:**
- $0 \le \text{temps.length} \le 10^5$
- $-10^4 \le \text{temps}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** "First strictly greater element to the right" for every index.
2. **Data structure:** Monotonic decreasing `ArrayDeque<Integer>` storing unresolved **indices**.
3. **Algorithm sketch:** For each day `i`, while `!stack.isEmpty() && temps[i] > temps[stack.peek()]`, pop `prev` and set `ans[prev] = i - prev`. Then `stack.push(i)`.

</details>

**Approach:**  
A brute-force inner scan takes $O(n^2)$ on decreasing arrays. By keeping a stack of indices whose temperatures are non-increasing from bottom to top, any new warmer temperature `temps[i]` resolves all cooler days waiting on top of the stack in one amortized $O(n)$ pass.

```java
// dsa/problems/MockSets/NextWarmerDayWait.java
public int[] nextWarmer(int[] temps) {
    int n = temps.length;
    int[] ans = new int[n];
    Deque<Integer> stack = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() && temps[i] > temps[stack.peek()]) {
            int prev = stack.pop();
            ans[prev] = i - prev;
        }
        stack.push(i);
    }
    return ans;
}
```

**Dry Run:**  
`temps = [73, 74, 75, 71, 69, 72, 76, 73]`:
- `i = 0 (73)`: stack `[0]`
- `i = 1 (74)`: pops `0` (`ans[0] = 1`), stack `[1]`
- `i = 2 (75)`: pops `1` (`ans[1] = 1`), stack `[2]`
- `i = 3 (71)`, `i = 4 (69)`: stack `[4, 3, 2]`
- `i = 5 (72)`: pops `4` (`ans[4] = 1`), pops `3` (`ans[3] = 2`), stack `[5, 2]`
- `i = 6 (76)`: pops `5` (`ans[5] = 1`), pops `2` (`ans[2] = 4`), stack `[6]`.

**Complexity:**
- **Time:** $O(n)$ — each index is pushed once and popped at most once.
- **Space:** $O(n)$ — worst case strictly decreasing input stores all $n$ indices.

**Edge Cases Checklist:**
- [ ] Empty array or single element -> `[]` or `[0]`
- [ ] All equal temperatures -> `[0, 0, ...]` (must use `>`, not `>=`)
- [ ] Strictly decreasing temperatures -> all `0`s

**Follow-Up Variations:**
- *Circular array:* Iterate `2 * n` indices with `i % n` and only push during the first pass (`i < n`).

**Also Solve:** [01-monotonic-stack.md](../10-stacks-and-queues/01-monotonic-stack.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Minimum Shipping Capacity Within D Days (`Medium` | Pattern: `Binary Search on Answer`)

> **See also:** Capacity To Ship Packages Within D Days

**Statement:**  
A conveyor belt holds `n` packages that must be loaded onto a ship in their exact given order (`weights[0..n-1]`). Each day, the ship carries a contiguous prefix of remaining packages whose total weight does not exceed the ship's capacity `C`. Given `days`, return the minimum integer capacity `C` needed to ship all packages within `days` days.

**Examples:**
- **Example 1:** `weights = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10], days = 5` -> `15` (*Explanation: `[1..5]=15, [6,7]=13, [8]=8, [9]=9, [10]=10`.*)
- **Example 2:** `weights = [3, 2, 2, 4, 1, 4], days = 3` -> `6` (*Explanation: `[3,2]=5, [2,4]=6, [1,4]=5`.*)

**Constraints:**
- $1 \le \text{days} \le \text{weights.length} \le 5 \cdot 10^4$
- $1 \le \text{weights}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** "Minimize the maximum / minimum feasible capacity" + monotonic `canShip(C)` predicate.
2. **Search space:** `left = max(weights)` (must fit heaviest single package), `right = sum(weights)` (ship everything in 1 day).
3. **Algorithm sketch:** Binary search with `long` bounds using `mid = left + (right - left) / 2`. Greedily pack each day as full as possible without exceeding `mid`.

</details>

**Approach:**  
If capacity `C` works in `<= days`, any larger capacity `C' > C` also works. This monotonicity lets us binary search over `[max(weights), sum(weights)]`. Using `long` for `left`, `right`, and `curLoad` prevents overflow when summing $5 \cdot 10^4$ weights.

```java
// dsa/problems/MockSets/MinShippingCapacity.java
public int minCapacity(int[] weights, int days) {
    long left = 0;
    long right = 0;
    for (int w : weights) {
        left = Math.max(left, w);
        right += w;
    }
    while (left < right) {
        long mid = left + (right - left) / 2;
        if (canShip(weights, days, mid)) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }
    return (int) left;
}

private boolean canShip(int[] weights, int days, long cap) {
    int usedDays = 1;
    long curLoad = 0;
    for (int w : weights) {
        if (curLoad + w > cap) {
            usedDays++;
            curLoad = w;
        } else {
            curLoad += w;
        }
    }
    return usedDays <= days;
}
```

**Dry Run:**  
`weights = [3, 2, 2, 4, 1, 4], days = 3`:
- `left = 4, right = 16`.
- `mid = 10`: `canShip` needs 2 days (`<= 3`) -> `right = 10`.
- `mid = 7`: `canShip` needs 3 days (`<= 3`) -> `right = 7`.
- `mid = 5`: `canShip` needs 4 days (`> 3`) -> `left = 6`.
- `mid = 6`: `canShip` needs 3 days -> `right = 6` -> returns `6`.

**Complexity:**
- **Time:** $O(n \log(\sum \text{weights}))$ — each of $O(\log S)$ binary search steps runs a $O(n)$ greedy check.
- **Space:** $O(1)$ — constant extra variables.

**Edge Cases Checklist:**
- [ ] `days == 1` -> returns `sum(weights)`
- [ ] `days == weights.length` -> returns `max(weights)`
- [ ] Single package `[10], days = 1` -> returns `10`

**Follow-Up Variations:**
- *Split Array Largest Sum:* Identical algorithm and recurrence.

**Also Solve:** [02-binary-search-on-the-answer.md](../08-binary-search/02-binary-search-on-the-answer.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`<1 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Shortest Grid Path With Obstacles (`Medium` | Pattern: `Grid BFS`)

> **See also:** Shortest Path in Binary Matrix (4-directional variant)

**Statement:**  
Given an `m x n` integer grid where `0` represents an open cell and `1` represents an impassable wall, return the minimum number of 4-directional steps required to travel from `(0, 0)` to `(m - 1, n - 1)`. Return `-1` if either endpoint is blocked or no valid path exists.

**Examples:**
- **Example 1:** `grid = [[0,0,0],[1,1,0],[0,0,0]]` -> `4` (*Explanation: `(0,0)->(0,1)->(0,2)->(1,2)->(2,2)` takes 4 steps.*)
- **Example 2:** `grid = [[0,1],[1,0]]` -> `-1` (*Explanation: Diagonal moves are not allowed.*)

**Constraints:**
- $1 \le m, n \le 500$
- `grid[r][c]` is `0` or `1`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Unweighted shortest path on a 2D grid.
2. **Data structure:** `ArrayDeque<int[]>` storing `{r, c, dist}` plus `boolean[][] visited`.
3. **Algorithm sketch:** Mark `(0, 0)` visited *upon enqueue* (not upon dequeue!) to prevent duplicate queue entries, and return `dist + 1` as soon as `(m - 1, n - 1)` is reached.

</details>

**Approach:**  
All edges have unit weight `1`, so BFS explores cells in non-decreasing order of distance from `(0, 0)`. Marking `visited[nr][nc] = true` immediately when enqueuing ensures every cell enters the queue at most once.

```java
// dsa/problems/MockSets/ShortestGridPath.java
public int shortestPath(int[][] grid) {
    int m = grid.length;
    int n = grid[0].length;
    if (grid[0][0] == 1 || grid[m - 1][n - 1] == 1) {
        return -1;
    }
    if (m == 1 && n == 1) {
        return 0;
    }

    boolean[][] visited = new boolean[m][n];
    Deque<int[]> queue = new ArrayDeque<>();
    queue.offer(new int[]{0, 0, 0});
    visited[0][0] = true;
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

    while (!queue.isEmpty()) {
        int[] cur = queue.poll();
        int r = cur[0], c = cur[1], dist = cur[2];
        for (int[] d : dirs) {
            int nr = r + d[0];
            int nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n
                    && !visited[nr][nc] && grid[nr][nc] == 0) {
                if (nr == m - 1 && nc == n - 1) {
                    return dist + 1;
                }
                visited[nr][nc] = true;
                queue.offer(new int[]{nr, nc, dist + 1});
            }
        }
    }
    return -1;
}
```

**Dry Run:**  
`grid = [[0,0,0],[1,1,0],[0,0,0]]`:
- Start `(0,0,0)` -> enqueues `(0,1,1)`.
- `(0,1,1)` -> enqueues `(0,2,2)`.
- `(0,2,2)` -> enqueues `(1,2,3)`.
- `(1,2,3)` -> reaches `(2,2)` -> returns `3 + 1 = 4`.

**Complexity:**
- **Time:** $O(m \cdot n)$ — each cell is visited at most once.
- **Space:** $O(m \cdot n)$ — `visited` table and BFS queue.

**Edge Cases Checklist:**
- [ ] `1 x 1` open grid `[[0]]` -> returns `0`
- [ ] Start or destination cell is `1` -> returns `-1`
- [ ] Completely disconnected destination -> returns `-1`

**Follow-Up Variations:**
- *Allow breaking up to `k` walls:* Extend visited state to `visited[r][c][remainingK]` or track `bestRemainingK[r][c]`.

**Also Solve:** [02-connected-components-and-flood-fill-on-grids.md](../14-graphs/02-connected-components-and-flood-fill-on-grids.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~11 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Non-Adjacent House Loot (`Medium` | Pattern: `1D Dynamic Programming`)

> **See also:** House Robber-style non-adjacent maximum sum

**Statement:**  
Given an array `loot` of non-negative integers representing the value at each house along a street, return the maximum total value you can collect without selecting any two adjacent indices.

**Examples:**
- **Example 1:** `loot = [2, 7, 9, 3, 1]` -> `12` (*Explanation: Pick indices `0, 2, 4` for `2 + 9 + 1 = 12`.*)
- **Example 2:** `loot = [2, 1, 1, 2]` -> `4` (*Explanation: Pick indices `0` and `3` for `2 + 2 = 4`.*)

**Constraints:**
- $0 \le \text{loot.length} \le 10^5$
- $0 \le \text{loot}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sequential choice ("take or skip") with an adjacency constraint.
2. **State transition:** `dp[i] = Math.max(dp[i - 1], dp[i - 2] + loot[i])`.
3. **Space optimization:** Only the last two states (`prev2`, `prev1`) are needed; use `long` because total sum can exceed `Integer.MAX_VALUE`.

</details>

**Approach:**  
At house `i`, we either skip it (keeping `prev1 = dp[i - 1]`) or take it (adding `loot[i]` to `prev2 = dp[i - 2]`). Rolling two `long` variables achieves $O(1)$ space and avoids 32-bit overflow when summing up to $10^5$ values of $10^9$.

```java
// dsa/problems/MockSets/NonAdjacentHouseLoot.java
public long maxLoot(int[] loot) {
    long prev2 = 0;
    long prev1 = 0;
    for (int val : loot) {
        long cur = Math.max(prev1, prev2 + val);
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
```

**Dry Run:**  
`loot = [2, 7, 9, 3, 1]`:
- `val = 2`: `cur = 2`, `prev2 = 0, prev1 = 2`
- `val = 7`: `cur = max(2, 0 + 7) = 7`, `prev2 = 2, prev1 = 7`
- `val = 9`: `cur = max(7, 2 + 9) = 11`, `prev2 = 7, prev1 = 11`
- `val = 3`: `cur = max(11, 7 + 3) = 11`, `prev2 = 11, prev1 = 11`
- `val = 1`: `cur = max(11, 11 + 1) = 12` -> returns `12`.

**Complexity:**
- **Time:** $O(n)$ — single linear pass.
- **Space:** $O(1)$ — two `long` accumulators.

**Edge Cases Checklist:**
- [ ] Empty array `[]` -> `0`
- [ ] Single element `[5]` -> `5`
- [ ] Large values causing 32-bit `int` overflow -> handled by `long`

**Follow-Up Variations:**
- *Circular street:* Compute `max(solve(0..n-2), solve(1..n-1))` when `n > 1`.

**Also Solve:** [02-climbing-and-house-robber-style.md](../16-dynamic-programming/02-climbing-and-house-robber-style.md)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`<1 ms`, indicative) passed on JDK `25.0.1`.

---

**Navigation:** [<- Previous](./00-easy-warmups.md) | [Module Index](./README.md) | [Next ->](./02-hard-set.md)
