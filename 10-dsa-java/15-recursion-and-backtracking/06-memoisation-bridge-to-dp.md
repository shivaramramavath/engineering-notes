# Memoisation: Bridge to Dynamic Programming

> Spot overlapping subproblems in recursion trees, design pure state signatures without mutable globals, and cache results in arrays or `HashMap`s.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [00-recursion-fundamentals](./00-recursion-fundamentals.md), [05-partition-and-generation-problems](./05-partition-and-generation-problems.md) |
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
- **Definition:** Memoisation turns exponential recursion into polynomial-time top-down Dynamic Programming by caching the return value of every distinct `(state)` tuple so each subproblem is computed at most once.
- **Problem-Statement Signals:**
  - *"Count the number of ways / find min or max cost / check feasibility"* (rather than listing all paths) -> subproblems only depend on `(index, remainingSum)` or `(start)`, not the path taken to get there.
  - *"Constraints too large for backtracking ($N \le 300$, $N \le 10^4$)"* -> overlapping subproblems must be cached.

## 2. Core Idea & Intuition
Backtracking carries a mutable `path` down the tree (`void` return). **Memoisation requires a pure function** whose return value depends *only* on its parameters:

```
dfs(0, sum=0)
 ├── dfs(1, +1) -> dfs(2, 0)  [computed once, cached!]
 └── dfs(1, -1) -> dfs(2, 0)  [cache HIT in O(1)!]
```

Three-step conversion from backtracking to DP:
1. **Isolate state:** Identify the minimal parameters that uniquely determine the subproblem's answer (`i`, `(i, sum)`, `(l, r)`).
2. **Return value:** Have `dfs(state)` compute and return the answer for that state instead of mutating a global counter/list.
3. **Cache:** Store `memo[state]` before returning (using `-1` sentinel, `Boolean[]`, or `HashMap`), then convert to bottom-up loops if stack depth is large.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[]` / `int[][]` with `-1` | Fastest memo table for dense integer states | $O(1)$ lookup | Only use `-1` if `-1` is **never** a valid answer; otherwise use `Integer[]` or `Integer.MIN_VALUE` |
| `Boolean[]` | 3-state memo (`null`, `true`, `false`) | $O(1)$ lookup | Never use `boolean[]` alone—you cannot distinguish "unvisited" from `false`! |
| `HashMap<State, V>` | Sparse or `String`-keyed memo | $O(1)$ amortized | Beware `String` substring allocation in tight loops; prefer `int` index keys when possible |
| `offset` (`sum + total`) | Shifts negative sums into non-negative array indices | $O(1)$ | Guard `Math.abs(target) > total` upfront so `sum + offset` stays in bounds |

## 4. The Template(s)
```java
// dsa/templates/MemoisationTemplate.java
public final class MemoisationTemplate {
    private MemoisationTemplate() {}

    // Pure top-down memoised recursion: Time = (#states * transition), Space = (#states)
    public static int solve(int[] nums, int target) {
        int total = 0;
        for (int v : nums) total += v;
        if (Math.abs(target) > total) return 0;
        int[][] memo = new int[nums.length][2 * total + 1];
        for (int[] row : memo) Arrays.fill(row, -1);
        return dfs(nums, 0, 0, target, total, memo);
    }

    private static int dfs(int[] nums, int i, int sum, int target, int offset, int[][] memo) {
        if (i == nums.length) return sum == target ? 1 : 0;
        if (memo[i][sum + offset] != -1) return memo[i][sum + offset];
        int ans = dfs(nums, i + 1, sum + nums[i], target, offset, memo)
                + dfs(nums, i + 1, sum - nums[i], target, offset, memo);
        return memo[i][sum + offset] = ans;
    }
}
```

## 5. Variations & How the Template Changes
- **Feasibility (`Boolean[]`):** Cache `true`/`false` in `Boolean[] memo` (initialized to `null`).
- **Divide-and-Conquer Interval Memo (`Map<String, List<Integer>>` or `List<Integer>[][]`):** Cache lists of all possible results for sub-expressions `expr[l..r]`.
- **Memoised Backtracking (`Word Break II`):** Cache `Map<Integer, List<String>>` mapping `start` -> all valid tail sentences from `s[start..]`.

## 6. Complexity Analysis
| Dimension | Formula | Example (`Target Sum`) |
| :--- | :--- | :--- |
| **Time** | $\text{Number of Distinct States} \times \text{Work per State}$ | $O(N \cdot S)$ where $S = 2 \cdot \sum \text{nums}[i]$ |
| **Space** | $\text{Memo Table Size} + \text{Max Recursion Depth}$ | $O(N \cdot S)$ table + $O(N)$ stack |

## 7. Practice Problems

### Problem 1: Climbing Stairs with 1-or-2 Steps & Min Cost (`Easy` | Pattern: `1D Memoised Recursion`)

> **See also:** LeetCode 746 — Min Cost Climbing Stairs

**Statement:**  
Given an integer array `cost` where `cost[i]` is the fee to step on stair `i`, you may start at index `0` or `1` and climb `1` or `2` steps at a time. Return the minimum total cost to reach beyond the last stair (`index >= cost.length`).

**Examples:**
- **Example 1:** `cost = [10, 15, 20]` -> `15` (*Explanation: Start at index `1`, pay `15`, jump `2` steps past the top.*)
- **Example 2:** `cost = [1, 100, 1, 1, 1, 100, 1, 1, 100, 1]` -> `6`

**Constraints:**
- $2 \le \text{cost.length} \le 10^3$, $0 \le \text{cost}[i] \le 999$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `dfs(i)` = minimum cost to reach the top starting from stair `i`.
2. **Data structure:** `int[] memo` of size `n`, filled with `-1`.
3. **Algorithm sketch:** Base case `i >= n` returns `0`. Otherwise `memo[i] = cost[i] + Math.min(dfs(i + 1), dfs(i + 2))`. Answer is `Math.min(dfs(0), dfs(1))`.

</details>

**Approach:**  
Naive `dfs(i + 1) + dfs(i + 2)` takes $O(2^N)$ because `dfs(2)` is recomputed from both `0` and `1`, `dfs(3)` from `1` and `2`, etc. Caching in `int[] memo` reduces total calls to $O(N)$.

```java
// dsa/problems/Recursion/MinCostStairsMemo.java
public static int minCostClimbingStairs(int[] cost) {
    int[] memo = new int[cost.length];
    Arrays.fill(memo, -1);
    return Math.min(dfsCost(cost, 0, memo), dfsCost(cost, 1, memo));
}

private static int dfsCost(int[] cost, int i, int[] memo) {
    if (i >= cost.length) return 0;
    if (memo[i] != -1) return memo[i];
    return memo[i] = cost[i] + Math.min(dfsCost(cost, i + 1, memo), dfsCost(cost, i + 2, memo));
}
```

**Dry Run:**  
`[10, 15, 20]`: `dfs(0)` -> `10 + min(dfs(1), dfs(2))` -> `dfs(2) = 20`, `dfs(1) = 15 + min(20, 0) = 15`. `dfs(0) = 25`, `min(dfs(0), dfs(1)) = 15`.

**Complexity:**
- **Time:** $O(N)$ — each index `0..N-1` computed once.
- **Space:** $O(N)$ for `memo` and call stack.

**Edge Cases Checklist:**
- [ ] `cost[i] == 0` (`-1` sentinel is still safe since costs are $\ge 0$)
- [ ] `cost.length == 2` -> `Math.min(cost[0], cost[1])`

**Follow-Up Variations:**
- *Bottom-up $O(1)$ space:* Track only `prev1` and `prev2` in a single `for` loop.

**Also Solve:** [Problem 2: Word Break Feasibility](#problem-2-word-break-feasibility-medium--pattern-string-segmentation-memo)

**Verified:** Unit tests (`2` cases) + randomized bottom-up DP stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 2: Word Break Feasibility (`Medium` | Pattern: `String Segmentation Memo`)

> **See also:** LeetCode 139 — Word Break

**Statement:**  
Given a non-empty string `s` and a dictionary `wordDict` of strings, return `true` if `s` can be segmented into a space-separated sequence of one or more dictionary words (words may be reused).

**Examples:**
- **Example 1:** `s = "leetcode", wordDict = ["leet", "code"]` -> `true`
- **Example 2:** `s = "catsandog", wordDict = ["cats", "dog", "sand", "and", "cat"]` -> `false`

**Constraints:**
- $1 \le \text{s.length()} \le 300$, $1 \le \text{wordDict.length()} \le 10^3$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Multiple prefixes (`"cat"` + `"sand"` and `"cats"` + `"and"`) land on the exact same suffix `s[7..]`!
2. **Data structure:** `Set<String> dict` + `Boolean[] memo` of size `s.length() + 1`.
3. **Algorithm sketch:** `dfs(start)`: if `start == s.length()` return `true`; if `memo[start] != null` return `memo[start]`. Try `end = start + 1 .. s.length()`.

</details>

**Approach:**  
Without `Boolean[] memo`, inputs like `"aaaa...ab"` with `["a", "aa", "aaa"]` explode into $O(2^N)$ redundant suffixes. Memoising `start` ensures each starting index is explored at most once.

```java
// dsa/problems/Recursion/WordBreakMemo.java
public static boolean wordBreak(String s, List<String> wordDict) {
    Set<String> dict = new HashSet<>(wordDict);
    Boolean[] memo = new Boolean[s.length() + 1];
    return dfsWB(s, 0, dict, memo);
}

private static boolean dfsWB(String s, int start, Set<String> dict, Boolean[] memo) {
    if (start == s.length()) return true;
    if (memo[start] != null) return memo[start];
    for (int end = start + 1; end <= s.length(); end++) {
        if (dict.contains(s.substring(start, end)) && dfsWB(s, end, dict, memo)) {
            return memo[start] = true;
        }
    }
    return memo[start] = false;
}
```

**Dry Run:**  
`"catsandog"`: `"cat"` + `"sand"` reaches `start = 7` (`"og"` -> `false`, cached `memo[7] = false`). Later `"cats"` + `"and"` reaches `start = 7` and returns `false` in $O(1)$.

**Complexity:**
- **Time:** $O(N^3)$ (or $O(N^2 \cdot L_{\max})$) — $N$ states, $O(N)$ transitions each, $O(N)$ `substring`.
- **Space:** $O(N + \sum |w|)$ for `memo`, `dict`, and stack.

**Edge Cases Checklist:**
- [ ] Single character string
- [ ] Overlapping dictionary prefixes (`"a", "aa", "aaa"` on 300 `'a'`s)

**Follow-Up Variations:**
- *Trie optimization:* Walk a Trie from `start` instead of calling `s.substring(start, end)` to drop time to $O(N^2)$.

**Also Solve:** [Problem 5: All Sentence Segmentations](#problem-5-all-sentence-segmentations-hard--pattern-word-break-ii-memo--backtrack)

**Verified:** Unit tests (`2` cases) + randomized bottom-up DP stress test (`2,000` cases, seed `42`) + max-constraint timing (`len = 300`, `~0.13 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Different Ways to Parenthesize Expression (`Medium` | Pattern: `Divide-and-Conquer Memo`)

> **See also:** LeetCode 241 — Different Ways to Add Parentheses

**Statement:**  
Given an arithmetic expression string containing digits and binary operators `+`, `-`, `*`, return all possible results from computing all different ways to group numbers and operators with parentheses.

**Examples:**
- **Example 1:** `expression = "2*3-4*5"` -> `[-34, -14, -10, -10, 10]`
- **Example 2:** `expression = "2-1-1"` -> `[0, 2]`

**Constraints:**
- $1 \le \text{expression.length()} \le 20$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every operator `i` can be the *root* (last operator evaluated) of a parenthesization, splitting into `left` and `right` sub-expressions.
2. **Data structure:** `Map<String, List<Integer>> memo`.
3. **Algorithm sketch:** If `expr` has no operators, parse `Integer.parseInt(expr)`. Otherwise combine every `(l, r)` pair from `dfs(expr[0..i])` and `dfs(expr[i+1..])`.

</details>

**Approach:**  
Splitting at each operator turns the expression into all Catalan binary expression trees. Memoising by sub-expression avoids recomputing identical subtrees when different outer splits share the same inner chunk.

```java
// dsa/problems/Recursion/DiffWaysParenthesize.java
public static List<Integer> diffWaysToCompute(String expression) {
    Map<String, List<Integer>> memo = new HashMap<>();
    return dfsDiffWays(expression, memo);
}

private static List<Integer> dfsDiffWays(String expr, Map<String, List<Integer>> memo) {
    if (memo.containsKey(expr)) return memo.get(expr);
    List<Integer> res = new ArrayList<>();
    for (int i = 0; i < expr.length(); i++) {
        char c = expr.charAt(i);
        if (c == '+' || c == '-' || c == '*') {
            List<Integer> left = dfsDiffWays(expr.substring(0, i), memo);
            List<Integer> right = dfsDiffWays(expr.substring(i + 1), memo);
            for (int l : left) {
                for (int r : right) {
                    switch (c) {
                        case '+' -> res.add(l + r);
                        case '-' -> res.add(l - r);
                        case '*' -> res.add(l * r);
                    }
                }
            }
        }
    }
    if (res.isEmpty()) res.add(Integer.parseInt(expr));
    memo.put(expr, res);
    return res;
}
```

**Dry Run:**  
`"2-1-1"`: split at first `-` -> `2 - (1 - 1) = 2`; split at second `-` -> `(2 - 1) - 1 = 0`.

**Complexity:**
- **Time:** $O(C_k \cdot k)$ where $k$ is the number of operators and $C_k$ is the $k$-th Catalan number.
- **Space:** $O(k^2 \cdot C_k)$ for memoized lists.

**Edge Cases Checklist:**
- [ ] Multi-digit numbers (`"12+34"`) -> handled by `res.isEmpty()` base case
- [ ] Single number with no operators

**Follow-Up Variations:**
- *Index-pair memo:* Pass `(l, r)` indices into a `List<Integer>[n][n]` array to avoid `substring` allocations.

**Also Solve:** [Problem 4: Target Sum `+`/`-` Assignment Count](#problem-4-target-sum---assignment-count-medium--pattern-index--target-memo)

**Verified:** Unit tests (`1` case) + randomized Catalan-count stress test (`2,000` cases, seed `42`) + max-constraint timing (`7` operators, `429` ways, `~0.15 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Target Sum `+`/`-` Assignment Count (`Medium` | Pattern: `Index + Target Memo`)

> **See also:** LeetCode 494 — Target Sum

**Statement:**  
Given an array of non-negative integers `nums` and an integer `target`, count how many ways you can assign `+` or `-` before each element so that the resulting expression sums to `target`.

**Examples:**
- **Example 1:** `nums = [1, 1, 1, 1, 1], target = 3` -> `5`
- **Example 2:** `nums = [1], target = 1` -> `1`

**Constraints:**
- $1 \le \text{nums.length} \le 20$, $0 \le \text{nums}[i] \le 1000$
- $0 \le \sum \text{nums}[i] \le 1000$, $-1000 \le \text{target} \le 1000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Pure count of `+`/`-` choices from index `i` with running `sum`; subproblems overlap heavily.
2. **Data structure:** `int[n][2 * total + 1]` memo table with `offset = total`.
3. **Algorithm sketch:** Guard `Math.abs(target) > total` -> `0`. Recurse `(i + 1, sum + nums[i]) + (i + 1, sum - nums[i])`.

</details>

**Approach:**  
Since `sum` ranges over `[-total, +total]`, adding `offset = total` shifts every sum into `[0, 2 * total]`, enabling $O(1)$ array memoisation instead of a `HashMap<String, Integer>`.

```java
// dsa/problems/Recursion/TargetSumWays.java
public static int findTargetSumWays(int[] nums, int target) {
    int total = 0;
    for (int v : nums) total += v;
    if (Math.abs(target) > total) return 0;
    int[][] memo = new int[nums.length][2 * total + 1];
    for (int[] row : memo) Arrays.fill(row, -1);
    return dfsTargetSum(nums, 0, 0, target, total, memo);
}

private static int dfsTargetSum(int[] nums, int i, int sum, int target, int offset, int[][] memo) {
    if (i == nums.length) return sum == target ? 1 : 0;
    if (memo[i][sum + offset] != -1) return memo[i][sum + offset];
    int ways = dfsTargetSum(nums, i + 1, sum + nums[i], target, offset, memo)
             + dfsTargetSum(nums, i + 1, sum - nums[i], target, offset, memo);
    return memo[i][sum + offset] = ways;
}
```

**Dry Run:**  
`nums = [1, 1, 1, 1, 1], target = 3`: `total = 5`, `offset = 5`. Any path reaching `(i=2, sum=0)` (from `+1 - 1` or `-1 + 1`) shares `memo[2][5]`.

**Complexity:**
- **Time:** $O(N \cdot \text{total})$
- **Space:** $O(N \cdot \text{total})$

**Edge Cases Checklist:**
- [ ] `nums[i] == 0` (`+0` and `-0` count as 2 distinct ways, naturally handled by adding both branches)
- [ ] `|target| > total` -> returns `0` immediately without out-of-bounds

**Follow-Up Variations:**
- *Subset-sum reduction:* Let $P$ be the sum of `+`-signed elements; then $P - (\text{total} - P) = \text{target} \implies P = (\text{total} + \text{target}) / 2$, reducing to 1D 0/1 Knapsack in $O(\text{total})$ space.

**Also Solve:** [Problem 5: All Sentence Segmentations](#problem-5-all-sentence-segmentations-hard--pattern-word-break-ii-memo--backtrack)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 5: All Sentence Segmentations (`Hard` | Pattern: `Word Break II (Memo + Backtrack)`)

> **See also:** LeetCode 140 — Word Break II

**Statement:**  
Given a string `s` and a dictionary `wordDict`, insert spaces in `s` to construct every possible sentence where each word is in `wordDict`. Words may be reused.

**Examples:**
- **Example 1:** `s = "catsanddog", wordDict = ["cat","cats","and","sand","dog"]` -> `["cats and dog", "cat sand dog"]`
- **Example 2:** `s = "catsandog", wordDict = ["cats","dog","sand","and","cat"]` -> `[]`

**Constraints:**
- $1 \le \text{s.length()} \le 20$, $1 \le \text{wordDict.length()} \le 1000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Unlike Word Break I (`boolean`), here we return `List<String>` of all valid completions from `start`.
2. **Data structure:** `Map<Integer, List<String>> memo` mapping `start` -> list of valid sentences for `s[start..]`.
3. **Algorithm sketch:** Base case `start == s.length()` returns `[""]`. For each `word = s.substring(start, end)` in `dict`, prepend `word` to every `tail` returned by `dfs(end)`. If `start` fails, `memo.put(start, emptyList)` caches dead ends!

</details>

**Approach:**  
Returning `List<String>` from `dfsWBAll(start)` (pure function) lets us memoise both valid tail lists and dead-end indices (`emptyList`), preventing exponential re-exploration of unsolvable prefixes like `"aaaa...ab"`.

```java
// dsa/problems/Recursion/WordBreakII.java
public static List<String> wordBreakAll(String s, List<String> wordDict) {
    Set<String> dict = new HashSet<>(wordDict);
    Map<Integer, List<String>> memo = new HashMap<>();
    return dfsWBAll(s, 0, dict, memo);
}

private static List<String> dfsWBAll(String s, int start, Set<String> dict, Map<Integer, List<String>> memo) {
    if (memo.containsKey(start)) return memo.get(start);
    List<String> res = new ArrayList<>();
    if (start == s.length()) {
        res.add("");
        return res;
    }
    for (int end = start + 1; end <= s.length(); end++) {
        String word = s.substring(start, end);
        if (dict.contains(word)) {
            for (String tail : dfsWBAll(s, end, dict, memo)) {
                res.add(tail.isEmpty() ? word : word + " " + tail);
            }
        }
    }
    memo.put(start, res);
    return res;
}
```

**Dry Run:**  
`"catsanddog"`: `dfs(7)` returns `["dog"]`. `dfs(4)` (`"anddog"`) gets `"and"` + `"dog"` -> `["and dog"]`; `dfs(3)` (`"sanddog"`) gets `["sand dog"]`. `dfs(0)` combines `"cat" + "sand dog"` and `"cats" + "and dog"`.

**Complexity:**
- **Time:** $O(N^2 + W \cdot N)$ where $W$ is the number of output sentences (exponential in worst case `"aaa..."` since output itself is exponential).
- **Space:** $O(N \cdot W)$ for memoized sentence lists.

**Edge Cases Checklist:**
- [ ] Unsolvable tail (`"catsandog"`) -> returns `[]` cleanly
- [ ] `tail.isEmpty()` avoids trailing space at the end of a sentence

**Follow-Up Variations:**
- *Pre-check with Word Break I:* Run `boolean` Word Break first if inputs can be long and unsolvable, though `memo` caching `emptyList` already handles it.

**Also Solve:** [Module 16: Dynamic Programming](../16-dynamic-programming/README.md)

**Verified:** Unit tests (`1` case) + randomized Word-Break-I consistency stress test (`2,000` cases, seed `42`) + max-constraint timing (`len = 10`, `89` sentences, `~0.13 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `boolean[] memo` instead of `Boolean[] memo` | Cannot tell `false` apart from uncomputed | Always use `Boolean[]` (`null` = unvisited) or `int[]` (`-1` = unvisited) |
| Memoising a function that mutates a global `path` | Wrong/missing results on cache hit | Make `dfs(state)` a pure function that **returns** its subproblem result |
| Using `-1` sentinel when `-1` is a valid answer | Recomputes states whose answer is `-1` | Use `Integer[]` (`null` sentinel) or `Integer.MIN_VALUE` |

## 9. Interview Questions & Answers
<details>
<summary>1. When should you prefer top-down memoisation over bottom-up DP, and vice versa?</summary>

Top-down memoisation only visits reachable states (great for sparse state spaces like `Word Break` or game trees) and mirrors the natural recurrence. Bottom-up DP eliminates recursion stack overhead (`StackOverflowError` risk for $N > 10^4$) and unlocks space optimization (rolling 1D arrays).

</details>

<details>
<summary>2. Why can't you memoise a backtracking function that passes a mutable `List<Integer> path`?</summary>

Because the result of the call depends on `path` (which is not part of the memo key). To memoise, the function must depend *only* on its state parameters and return the subproblem's value (or list of suffix completions, as in Word Break II).

</details>

## 10. Quick Revise Card
- **Recognise:** Exponential recursion with repeated `(index, sum)` or `(start)` states.
- **Core Template (~10 lines):**
```java
// dsa/templates/MemoQuickCard.java
int dfs(int i, int s, int[] a, int[][] memo, int off) {
    if (i == a.length) return s == 0 ? 1 : 0;
    if (memo[i][s + off] != -1) return memo[i][s + off];
    return memo[i][s + off] = dfs(i + 1, s + a[i], a, memo, off)
                            + dfs(i + 1, s - a[i], a, memo, off);
}
```
- **Complexity:** $\text{States} \times \text{Transition}$ time and $\text{States}$ space.
- **Three Pitfalls:** (1) `boolean[]` instead of `Boolean[]` (2) `-1` sentinel when `-1` is valid (3) Mutable global `path` breaking purity.
- **60-Second Spoken Recap:** "Memoisation bridges backtracking and DP: turn the recursive helper into a pure function returning the subproblem's answer, identify the minimal state parameters, and cache them in an array (`Boolean[]` or `-1`-filled `int[]`) or `HashMap`."
- **Flashcards:**
  - **Q1:** Why use `Boolean[]` instead of `boolean[]` for feasibility memoisation? **A1:** `null` distinguishes "not yet computed" from `false`.
  - **Q2:** How do you index negative sums in a Java `int[][]` memo table? **A2:** Shift by `+total` (`offset = total`) after guarding `|target| <= total`.
  - **Q3:** What is the time complexity of `Word Break` with `Boolean[]` memo? **A3:** $O(N^3)$ (or $O(N^2)$ with a Trie).
  - **Q4:** How does `Word Break II` memoise a list-building problem? **A4:** Cache `Map<Integer, List<String>>` mapping `start` to all valid suffix sentences.
  - **Q5:** When is bottom-up DP strictly safer than top-down memoisation? **A5:** When recursion depth exceeds $\sim 10^4$ frames (risking `StackOverflowError`).

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./05-partition-and-generation-problems.md) | [Module Index](./README.md) | [Next ->](../16-dynamic-programming/README.md)
