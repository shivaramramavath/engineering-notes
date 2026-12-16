# Easy Warmups

> Five foundational, interview-ready Easy problems designed for 10–15 minute warmups: clean invariants, zero hidden pitfalls, and $O(n)$ or $O(\log n)$ optimal Java solutions.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [Module 04: Arrays & Strings](../04-arrays-and-strings/README.md), [Module 05: Hashing](../05-hashing/README.md), [Module 08: Binary Search](../08-binary-search/README.md) |
| **Estimated Time** | 60–75 min (12–15 min per problem) |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

### Problem 1: Pair Sum Within Budget (`Easy` | Pattern: `Hashing`)

> **See also:** Two Sum-style pair lookup

**Statement:**  
Given an integer array `prices` and an integer `budget`, find two distinct indices `i` and `j` (`i < j`) such that `prices[i] + prices[j] == budget`. If multiple valid pairs exist, return the pair with the smallest `j` (and smallest `i` to break ties). If no such pair exists, return `new int[]{-1, -1}`.

**Examples:**
- **Example 1:** `prices = [2, 7, 11, 15], budget = 9` -> `[0, 1]` (*Explanation: `prices[0] + prices[1] = 2 + 7 = 9`.*)
- **Example 2:** `prices = [3, 3, 4], budget = 6` -> `[0, 1]` (*Explanation: Indices `0` and `1` sum to `6`.*)

**Constraints:**
- $0 \le \text{prices.length} \le 10^5$
- $-10^9 \le \text{prices}[i] \le 10^9$
- $-2 \cdot 10^9 \le \text{budget} \le 2 \cdot 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Looking up a complement `budget - prices[j]` among previously seen elements.
2. **Data structure:** `HashMap<Integer, Integer>` mapping value to its earliest index.
3. **Algorithm sketch:** Scan `j` from `0` to `n - 1`. Check if `budget - prices[j]` is in the map; if so, return `{map.get(need), j}`. Otherwise, `putIfAbsent(prices[j], j)`.

</details>

**Approach:**  
A brute-force double loop checks every `(i, j)` pair in $O(n^2)$ time. Instead, we scan left to right and maintain a `HashMap` storing the **earliest** index of each seen value. At index `j`, the required complement is `budget - prices[j]`. Because we check the map before inserting `prices[j]`, we never pair an element with itself, and because we return on the first match, `j` is guaranteed to be minimal (and `putIfAbsent` keeps `i` minimal).

```java
// dsa/problems/MockSets/PairSumWithinBudget.java
public int[] pairSum(int[] prices, int budget) {
    Map<Integer, Integer> earliest = new HashMap<>();
    for (int j = 0; j < prices.length; j++) {
        int need = budget - prices[j];
        Integer i = earliest.get(need);
        if (i != null) {
            return new int[]{i, j};
        }
        earliest.putIfAbsent(prices[j], j);
    }
    return new int[]{-1, -1};
}
```

**Dry Run:**  
`prices = [3, 3, 4], budget = 6`:
- `j = 0`: `need = 3`, not in map -> `earliest = {3: 0}`.
- `j = 1`: `need = 3`, found `i = 0` -> return `[0, 1]`.

**Complexity:**
- **Time:** $O(n)$ average — single pass with $O(1)$ average `HashMap` lookup and insertion.
- **Space:** $O(n)$ — stores up to $n$ distinct values in `earliest`.

**Edge Cases Checklist:**
- [ ] Empty array (`[]`) or single element -> returns `[-1, -1]`
- [ ] Duplicate values forming the target (`[3, 3]`, `budget = 6`)
- [ ] Negative values and zero (`[-5, 5, 0]`, `budget = 0`)

**Follow-Up Variations:**
- *Sorted input:* Use opposite-direction two pointers in $O(1)$ extra space (see [Two Sum Family](../05-hashing/01-two-sum-family.md)).

**Also Solve:** [01-two-sum-family.md](../05-hashing/01-two-sum-family.md)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~9 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Palindromic Alphanumeric Check (`Easy` | Pattern: `Two Pointers`)

> **See also:** Valid Palindrome-style two-pointer scan

**Statement:**  
Given a string `s`, return `true` if the sequence of its ASCII alphanumeric characters (letters and digits, compared case-insensitively) reads the same forward and backward, and `false` otherwise.

**Examples:**
- **Example 1:** `s = "A man, a plan, a canal: Panama"` -> `true` (*Explanation: Filtered letters form `"amanaplanacanalpanama"`.*)
- **Example 2:** `s = "race a car"` -> `false` (*Explanation: Filtered letters form `"raceacar"`, which is not a palindrome.*)

**Constraints:**
- $0 \le s.\text{length}() \le 2 \cdot 10^5$
- `s` consists of printable ASCII characters.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Symmetric comparison from both ends while skipping irrelevant characters.
2. **Data structure:** Two integer indices `left` and `right` ($O(1)$ space).
3. **Algorithm sketch:** Advance `left` past non-alphanumeric chars, retreat `right` past non-alphanumeric chars, compare `Character.toLowerCase(...)`, and move inward.

</details>

**Approach:**  
Building a filtered `StringBuilder` and reversing it takes $O(n)$ extra space. Using opposite-direction two pointers avoids any allocation: `left` starts at `0`, `right` starts at `s.length() - 1`, each skips non-alphanumeric characters (`!Character.isLetterOrDigit`), and then we compare lowercased characters.

```java
// dsa/problems/MockSets/PalindromicAlphanumericCheck.java
public boolean isPalindrome(String s) {
    int left = 0;
    int right = s.length() - 1;
    while (left < right) {
        while (left < right && !Character.isLetterOrDigit(s.charAt(left))) {
            left++;
        }
        while (left < right && !Character.isLetterOrDigit(s.charAt(right))) {
            right--;
        }
        if (Character.toLowerCase(s.charAt(left)) != Character.toLowerCase(s.charAt(right))) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```

**Dry Run:**  
`s = "0P"`:
- `left = 0 ('0')`, `right = 1 ('P')`: both alphanumeric.
- `'0' != 'p'` -> returns `false`.

**Complexity:**
- **Time:** $O(n)$ — each pointer visits each index at most once.
- **Space:** $O(1)$ — only two integer indices.

**Edge Cases Checklist:**
- [ ] Empty string or whitespace/punctuation only (`"   "`) -> `true`
- [ ] Digits mixed with letters (`"0P"` -> `false`, `"1a2a1"` -> `true`)
- [ ] Mixed uppercase and lowercase

**Follow-Up Variations:**
- *Allow deleting at most one character:* On the first mismatch, check if `[left + 1, right]` or `[left, right - 1]` is a palindrome.

**Also Solve:** [00-opposite-direction-two-pointers.md](../06-two-pointers-and-sliding-window/00-opposite-direction-two-pointers.md)

**Verified:** Unit tests (`6` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~5 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Balanced Bracket Validator (`Easy` | Pattern: `Stack`)

> **See also:** Valid Parentheses-style LIFO matching

**Statement:**  
Given a string `s` consisting solely of the six characters `'('`, `')'`, `'['`, `']'`, `'{'`, and `'}'`, return `true` if every opening bracket is closed by a bracket of the same type in proper last-in-first-out (LIFO) order, and `false` otherwise.

**Examples:**
- **Example 1:** `s = "([{}])"` -> `true` (*Explanation: Each closing bracket matches the most recent unclosed opening bracket.*)
- **Example 2:** `s = "([)]"` -> `false` (*Explanation: `')'` cannot close `'['`.*)

**Constraints:**
- $0 \le s.\text{length}() \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Most recent unclosed opener must match the next closer (LIFO).
2. **Data structure:** `Deque<Character>` implemented with `ArrayDeque<>()` (never legacy `Stack`).
3. **Algorithm sketch:** Push opening brackets; on a closing bracket, fail if the stack is empty or `stack.pop()` does not match. At the end, return `stack.isEmpty()`.

</details>

**Approach:**  
Repeatedly stripping `"()"`, `"[]"`, `"{}"` takes $O(n^2)$ time. A single pass with an `ArrayDeque` processes each character in $O(1)$ time, pushing openers and popping to verify closers.

```java
// dsa/problems/MockSets/BalancedBracketValidator.java
public boolean isValidBrackets(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if (c == '(' || c == '[' || c == '{') {
            stack.push(c);
        } else {
            if (stack.isEmpty()) {
                return false;
            }
            char open = stack.pop();
            if ((c == ')' && open != '(')
                    || (c == ']' && open != '[')
                    || (c == '}' && open != '{')) {
                return false;
            }
        }
    }
    return stack.isEmpty();
}
```

**Dry Run:**  
`s = "([)]"`:
- `'('` -> stack `['(']`
- `'['` -> stack `['[', '(']`
- `')'` -> pops `'['`, `'[' != '('` -> returns `false`.

**Complexity:**
- **Time:** $O(n)$ — single pass, $O(1)$ per push/pop on `ArrayDeque`.
- **Space:** $O(n)$ — worst case all characters are opening brackets.

**Edge Cases Checklist:**
- [ ] Empty string -> `true`
- [ ] Odd length / single opener `"("` -> `false`
- [ ] Closing bracket when stack is empty `")("` -> `false`

**Follow-Up Variations:**
- *Minimum insertions to balance:* Count unmatched openers and unmatched closers without needing the full stack when only one bracket type is present.

**Also Solve:** [00-stack-basics-and-parentheses.md](../10-stacks-and-queues/00-stack-basics-and-parentheses.md)

**Verified:** Unit tests (`6` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: First Position At Least Target (`Easy` | Pattern: `Binary Search`)

> **See also:** Search Insert Position / lower-bound binary search

**Statement:**  
Given a sorted non-decreasing integer array `nums` and an integer `target`, return the smallest index `i` (`0 <= i < nums.length`) such that `nums[i] >= target`. If every element in `nums` is strictly less than `target`, return `nums.length`.

**Examples:**
- **Example 1:** `nums = [1, 3, 5, 6], target = 2` -> `1` (*Explanation: `nums[1] = 3` is the first element `>= 2`.*)
- **Example 2:** `nums = [2, 2, 2, 2], target = 2` -> `0` (*Explanation: Index `0` is the earliest position `>= 2`.*)

**Constraints:**
- $0 \le \text{nums.length} \le 2 \cdot 10^5$
- $-10^9 \le \text{nums}[i], \text{target} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sorted array + "smallest index satisfying a monotonic predicate `nums[i] >= target`".
2. **Data structure:** Half-open search interval `[left, right)` initialized to `[0, nums.length]`.
3. **Algorithm sketch:** Compute `mid = left + (right - left) / 2`. If `nums[mid] >= target`, `right = mid`; else `left = mid + 1`.

</details>

**Approach:**  
A linear scan takes $O(n)$ time. Because `nums` is sorted, the predicate `nums[i] >= target` is monotonic (`false, ..., false, true, ..., true`). Using the half-open interval `[left, right)` with `right = nums.length` naturally handles empty arrays and targets larger than all elements without special cases, and `left + (right - left) / 2` avoids integer overflow.

```java
// dsa/problems/MockSets/FirstPositionAtLeastTarget.java
public int lowerBound(int[] nums, int target) {
    int left = 0;
    int right = nums.length;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] >= target) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }
    return left;
}
```

**Dry Run:**  
`nums = [1, 3, 5, 6], target = 2`:
- `left = 0, right = 4`, `mid = 2` (`nums[2] = 5 >= 2`) -> `right = 2`.
- `left = 0, right = 2`, `mid = 1` (`nums[1] = 3 >= 2`) -> `right = 1`.
- `left = 0, right = 1`, `mid = 0` (`nums[0] = 1 < 2`) -> `left = 1`.
- Loop ends (`left == right == 1`) -> returns `1`.

**Complexity:**
- **Time:** $O(\log n)$ — search space halves each iteration.
- **Space:** $O(1)$ — constant extra variables.

**Edge Cases Checklist:**
- [ ] Empty array -> returns `0`
- [ ] Target smaller than all elements -> returns `0`
- [ ] Target larger than all elements -> returns `nums.length`
- [ ] All elements equal to target -> returns `0`

**Follow-Up Variations:**
- *Upper bound (`nums[i] > target`):* Change `>=` to `>`; then `upperBound - lowerBound` gives the frequency of `target`.

**Also Solve:** [00-classic-binary-search-and-bounds.md](../08-binary-search/00-classic-binary-search-and-bounds.md)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1 ms` for 10,000 queries, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Maximum Depth of a Binary Tree (`Easy` | Pattern: `Tree BFS`)

> **See also:** Maximum Depth of Binary Tree (using `Toolbox.TreeNode`)

**Statement:**  
Given the `root` of a binary tree (`Toolbox.TreeNode`), return the number of nodes along the longest path from `root` down to any leaf node. An empty tree has depth `0`.

**Examples:**
- **Example 1:** `root = [3, 9, 20, null, null, 15, 7]` -> `3` (*Explanation: Longest path `3 -> 20 -> 15` has 3 nodes.*)
- **Example 2:** `root = []` -> `0` (*Explanation: Empty tree.*)

**Constraints:**
- $0 \le \text{number of nodes} \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Tree height equals the number of BFS levels (or `1 + max(left, right)`).
2. **Data structure:** `Deque<TreeNode>` via `ArrayDeque` to avoid `StackOverflowError` on skewed trees of size $10^5$.
3. **Algorithm sketch:** Process level by level: snapshot `levelSize = queue.size()`, increment `depth`, poll `levelSize` nodes, and enqueue non-null children.

</details>

**Approach:**  
Recursive DFS is 3 lines (`1 + Math.max(depth(left), depth(right))`), but on a skewed tree with $10^5$ nodes it can trigger `StackOverflowError` under default JVM stack sizes. Iterative level-order BFS using `ArrayDeque` runs safely in heap memory with the same $O(n)$ time.

```java
// dsa/problems/MockSets/MaxDepthBinaryTree.java
public int maxDepth(TreeNode root) {
    if (root == null) {
        return 0;
    }
    Deque<TreeNode> queue = new ArrayDeque<>();
    queue.offer(root);
    int depth = 0;
    while (!queue.isEmpty()) {
        int levelSize = queue.size();
        depth++;
        for (int i = 0; i < levelSize; i++) {
            TreeNode cur = queue.poll();
            if (cur.left != null) {
                queue.offer(cur.left);
            }
            if (cur.right != null) {
                queue.offer(cur.right);
            }
        }
    }
    return depth;
}
```

**Dry Run:**  
`root = [3, 9, 20, null, null, 15, 7]`:
- Level 1 (`depth = 1`): poll `3`, enqueue `9, 20`.
- Level 2 (`depth = 2`): poll `9, 20`, enqueue `15, 7`.
- Level 3 (`depth = 3`): poll `15, 7`, queue empty -> return `3`.

**Complexity:**
- **Time:** $O(n)$ — every node is enqueued and polled once.
- **Space:** $O(w) \le O(n)$ — where $w$ is the maximum width of the tree.

**Edge Cases Checklist:**
- [ ] `root == null` -> returns `0`
- [ ] Single node -> returns `1`
- [ ] Skewed chain of $10^5$ nodes -> no `StackOverflowError`

**Follow-Up Variations:**
- *Minimum depth to nearest leaf:* Return `depth` immediately on the first node where `cur.left == null && cur.right == null`.

**Also Solve:** [01-level-order-and-bfs-on-trees.md](../12-trees/01-level-order-and-bfs-on-trees.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`<1 ms`, indicative) passed on JDK `25.0.1`.

---

**Navigation:** [<- Previous](../21-java-interview-questions-on-collections-and-dsa/README.md) | [Module Index](./README.md) | [Next ->](./01-medium-core-set.md)
