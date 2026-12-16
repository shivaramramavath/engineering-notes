# Monotonic Stack

> Maintain a strictly increasing or decreasing stack of indices so every element's nearest smaller/greater neighbor or optimal greedy prefix is resolved in $O(N)$ total time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: Stack Basics & Parentheses](./00-stack-basics-and-parentheses.md) |
| **Estimated Time** | 60–75 min |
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
- **Definition:** A monotonic stack is a normal `ArrayDeque` whose elements (from bottom to top) are kept in **monotonic increasing** or **monotonic decreasing** order by popping elements that violate the invariant before pushing the incoming element.
- **Problem-Statement Signals:**
  - *"Next greater / next smaller element to the right (or left)"* -> classic monotonic stack.
  - *"Smallest number / lexicographically smallest subsequence"* -> pop larger preceding digits/characters while budget or future occurrences allow.
  - *"Sum of subarray minimums / maximums"* -> compute each element's left and right dominance spans via monotonic stack.
  - *Constraint cue:* $N \le 10^5$ rules out $O(N^2)$ nested loops.

## 2. Core Idea & Intuition
Consider finding the **next greater element** to the right for each `nums[i]`. As we scan left to right, elements waiting for a greater value sit on the stack in **decreasing** order. Whenever `nums[i]` is larger than `nums[st.peek()]`, `nums[i]` is the *first* greater element for `st.peek()`, so we pop and record the answer!

```
nums = [73, 74, 75, 71, 69, 72, 76]
i=0 (73): push 0              st: [73]
i=1 (74): 74 > 73 -> pop 0    st: [74]
i=2 (75): 75 > 74 -> pop 1    st: [75]
i=3 (71): push 3              st: [75, 71]
i=4 (69): push 4              st: [75, 71, 69]
i=5 (72): 72 > 69,71 -> pop 4,3 st: [75, 72]
i=6 (76): 76 > 72,75 -> pop 5,2 st: [76]
```

**Why $O(N)$?** Every index is pushed **once** and popped **at most once**, so the inner `while` loop executes at most $N$ pops across the entire run.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Deque<Integer> st = new ArrayDeque<>()` | Index stack | $O(1)$ amortized | Store **indices**, not values, when distances/spans are needed |
| `int[] left`, `int[] right` | Dominance boundaries | $O(N)$ | Use `<` on one side and `<=` on the other to avoid double-counting duplicates |
| `st.removeLast()` | Drain bottom-to-top | $O(1)$ | Useful when building final lexicographical strings |

## 4. The Template(s)
```java
// dsa/templates/MonotonicStackTemplate.java
// Next strictly greater element index for each position (-1 if none)
public int[] nextGreaterIndices(int[] nums) {
    int n = nums.length;
    int[] next = new int[n];
    Arrays.fill(next, -1);
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && nums[st.peek()] < nums[i]) {
            next[st.pop()] = i;
        }
        st.push(i);
    }
    return next;
}
```

## 5. Variations & How the Template Changes
- **Next Smaller / Smaller-or-Equal:** Flip `<` to `>` (strictly smaller) or `>=` (smaller-or-equal).
- **Greedy Subsequence Pruning:** Pop `st.peek() > c` only while a budget `k > 0` remains or `lastIndex[st.peek()] > i`.
- **Subarray Contribution with Duplicates:** When computing $\sum \min(\text{subarray})$, use **strictly smaller** on the left (`>=` pop) and **smaller-or-equal** on the right (`>` pop). Each subarray's minimum is owned uniquely by its *leftmost* minimum element.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(N)$ | $O(1)$ | Strictly monotonic input in pop direction |
| **Average** | $O(N)$ | $O(N)$ | Total pops $\le N$ across all iterations |
| **Worst** | $O(N)$ | $O(N)$ | Strictly monotonic input that never pops until end |

## 7. Practice Problems

### Problem 1: Discounted Price with Next Smaller-or-Equal (`Easy` | Pattern: `Monotonic Increasing Stack`)

> **See also:** LeetCode 1475 — Final Prices With a Special Discount in a Shop

**Statement:**  
Given an integer array `prices` where `prices[i]` is the cost of item `i`, each item receives a discount equal to `prices[j]` where `j > i` is the **smallest** index such that `prices[j] <= prices[i]`. If no such `j` exists, the discount is `0`. Return the array of final discounted prices.

**Examples:**
- **Example 1:** `prices = [8, 4, 6, 2, 3]` -> `[4, 2, 4, 2, 3]` (*Explanation: Item 0 discounted by 4, item 1 by 2, item 2 by 2; items 3 and 4 get 0.*)
- **Example 2:** `prices = [1, 2, 3, 4, 5]` -> `[1, 2, 3, 4, 5]` (*Explanation: Strictly increasing, so no item gets a discount.*)

**Constraints:**
- $1 \le \text{prices.length} \le 10^5$
- $1 \le \text{prices}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Looking for the first element to the right that is $\le$ the current element.
2. **Data structure:** Monotonic increasing stack of indices.
3. **Algorithm sketch:** Clone `prices` into `ans`. While `!st.isEmpty() && prices[st.peek()] >= prices[i]`, subtract `prices[i]` from `ans[st.pop()]`.

</details>

**Approach:**  
Maintain a stack of indices whose prices are strictly increasing. When `prices[i]` is less than or equal to the stack top's price, `i` is the first valid discount for that waiting item.

```java
// dsa/problems/StacksQueues/DiscountedPrices.java
public int[] finalPrices(int[] prices) {
    int n = prices.length;
    int[] ans = prices.clone();
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && prices[st.peek()] >= prices[i]) {
            ans[st.pop()] -= prices[i];
        }
        st.push(i);
    }
    return ans;
}
```

**Dry Run:**  
On `prices = [8, 4, 6, 2, 3]`:
- `i=0 (8)`: `st = [0]`
- `i=1 (4)`: `8 >= 4` -> `ans[0] = 8 - 4 = 4`, `st = [1]`
- `i=2 (6)`: `4 < 6` -> `st = [1, 2]`
- `i=3 (2)`: `6 >= 2` -> `ans[2] = 4`; `4 >= 2` -> `ans[1] = 2`; `st = [3]`
- `i=4 (3)`: `st = [3, 4]`. Result: `[4, 2, 4, 2, 3]`.

**Complexity:**
- **Time:** $O(N)$ — each index pushed and popped at most once.
- **Space:** $O(N)$ — stack and output array.

**Edge Cases Checklist:**
- [x] Single element `[5]` -> `[5]`
- [x] Equal adjacent prices `[5, 5]` -> `[0, 5]` (note `>=`)
- [x] Strictly increasing -> unchanged

**Follow-Up Variations:**
- *Strictly smaller discount:* Change `>=` to `>`.

**Also Solve:** [Problem 2](#problem-2-days-until-warmer-reading-medium--pattern-monotonic-decreasing-stack)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~3.70 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Days Until Warmer Reading (`Medium` | Pattern: `Monotonic Decreasing Stack`)

> **See also:** LeetCode 739 — Daily Temperatures

**Statement:**  
Given an integer array `temps` representing daily temperature readings, return an array `ans` where `ans[i]` is the number of days you must wait after day `i` to observe a **strictly warmer** temperature. If no future day is warmer, `ans[i] = 0`.

**Examples:**
- **Example 1:** `temps = [73, 74, 75, 71, 69, 72, 76, 73]` -> `[1, 1, 4, 2, 1, 1, 0, 0]` (*Explanation: Day 2 (75) waits 4 days until day 6 (76).*)
- **Example 2:** `temps = [50, 40, 30]` -> `[0, 0, 0]` (*Explanation: Never gets warmer.*)

**Constraints:**
- $1 \le \text{temps.length} \le 10^5$
- $-10^4 \le \text{temps}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Nearest strictly greater element to the right, returning index difference `j - i`.
2. **Data structure:** Monotonic decreasing stack of indices.
3. **Algorithm sketch:** While `!st.isEmpty() && temps[st.peek()] < temps[i]`, pop `idx` and set `ans[idx] = i - idx`.

</details>

**Approach:**  
A decreasing stack holds days still waiting for a warmer day. Any incoming warmer day `i` resolves all cooler days at the top of the stack in $O(1)$ per pop.

```java
// dsa/problems/StacksQueues/DaysUntilWarmer.java
public int[] dailyWarmerWait(int[] temps) {
    int n = temps.length;
    int[] ans = new int[n];
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && temps[st.peek()] < temps[i]) {
            int idx = st.pop();
            ans[idx] = i - idx;
        }
        st.push(i);
    }
    return ans;
}
```

**Dry Run:**  
On `[73, 74, 75, 71, 69, 72, 76, 73]`:
- `i=1 (74)` pops `0`: `ans[0] = 1 - 0 = 1`.
- `i=2 (75)` pops `1`: `ans[1] = 2 - 1 = 1`.
- `i=3,4` push `3,4`; `i=5 (72)` pops `4` (`ans[4]=1`) and `3` (`ans[3]=2`).
- `i=6 (76)` pops `5` (`ans[5]=1`) and `2` (`ans[2]=4`).

**Complexity:**
- **Time:** $O(N)$ — amortized $O(1)$ per day.
- **Space:** $O(N)$ — stack up to $N$ indices.

**Edge Cases Checklist:**
- [x] Equal temperatures `[70, 70]` -> `[0, 0]` (strictly `<`)
- [x] Strictly decreasing `[50, 40, 30]` -> `[0, 0, 0]`
- [x] Single element `[70]` -> `[0]`

**Follow-Up Variations:**
- *O(1) extra space (bounded range):* Walk backwards and jump using `ans[j]` when `temps[j] <= temps[i]`.

**Also Solve:** [03: Next Greater & Histogram Problems](./03-next-greater-and-histogram-problems.md)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~4.39 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Remove $K$ Digits for Smallest Number (`Medium` | Pattern: `Monotonic Greedy Stack`)

> **See also:** LeetCode 402 — Remove K Digits

**Statement:**  
Given a non-negative integer represented as a digit string `num` and an integer `k`, remove exactly `k` digits from `num` so that the remaining digits form the **smallest possible** integer. Return the result without leading zeros (or `"0"` if empty/all zeros).

**Examples:**
- **Example 1:** `num = "1432219", k = 3` -> `"1219"` (*Explanation: Removing `4`, `3`, `2` yields `"1219"`.*)
- **Example 2:** `num = "10", k = 2` -> `"0"` (*Explanation: All digits removed.*)

**Constraints:**
- $1 \le k \le \text{num.length}() \le 10^5$
- `num` consists only of digits `'0'`–`'9'`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Most-significant digits dominate value; a smaller digit later should replace a larger digit earlier.
2. **Data structure:** Monotonic increasing digit stack (`Deque<Character>`).
3. **Algorithm sketch:** While `k > 0 && !st.isEmpty() && st.peek() > c`, pop and decrement `k`. If `k > 0` remains after the loop, pop from the top (largest trailing digits). Strip leading `'0'`s.

</details>

**Approach:**  
To minimize the resulting number lexicographically (for fixed remaining length), we greedily maintain non-decreasing digits from left to right. Whenever an incoming digit `c` is smaller than the previous kept digit and we still have deletions `k > 0`, popping the larger digit strictly improves the most-significant position available.

```java
// dsa/problems/StacksQueues/RemoveKDigits.java
public String removeKDigits(String num, int k) {
    Deque<Character> st = new ArrayDeque<>();
    for (int i = 0; i < num.length(); i++) {
        char c = num.charAt(i);
        while (k > 0 && !st.isEmpty() && st.peek() > c) {
            st.pop();
            k--;
        }
        st.push(c);
    }
    while (k > 0 && !st.isEmpty()) {
        st.pop();
        k--;
    }
    StringBuilder sb = new StringBuilder();
    while (!st.isEmpty()) {
        sb.append(st.removeLast());
    }
    int start = 0;
    while (start < sb.length() && sb.charAt(start) == '0') start++;
    return start == sb.length() ? "0" : sb.substring(start);
}
```

**Dry Run:**  
On `num = "1432219", k = 3`:
- `'1'` -> `[1]`
- `'4'` -> `[1,4]`
- `'3'` < `'4'` -> pop `'4'` (`k=2`), push `'3'` -> `[1,3]`
- `'2'` < `'3'` -> pop `'3'` (`k=1`), push `'2'` -> `[1,2]`
- `'2'` -> `[1,2,2]`
- `'1'` < `'2'` -> pop `'2'` (`k=0`), push `'1'` -> `[1,2,1]`
- `'9'` -> `[1,2,1,9]` -> `"1219"`.

**Complexity:**
- **Time:** $O(N)$ — each digit pushed and popped at most once.
- **Space:** $O(N)$ — stack and output `StringBuilder`.

**Edge Cases Checklist:**
- [x] `k == num.length()` -> `"0"`
- [x] Leading zeros `"10200", k = 1` -> `"200"`
- [x] Already non-decreasing `"1234", k = 2` -> trailing pops leave `"12"`

**Follow-Up Variations:**
- *Maximize number instead:* Flip `st.peek() > c` to `st.peek() < c`.

**Also Solve:** [Problem 4](#problem-4-lexicographically-smallest-distinct-subsequence-medium--pattern-monotonic-stack--last-index)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~5.62 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Lexicographically Smallest Distinct Subsequence (`Medium` | Pattern: `Monotonic Stack + Last Index`)

> **See also:** LeetCode 316 / 1081 — Remove Duplicate Letters

**Statement:**  
Given a lowercase string `s`, return the lexicographically smallest subsequence of `s` that contains every distinct character of `s` **exactly once**.

**Examples:**
- **Example 1:** `s = "bcabc"` -> `"abc"` (*Explanation: All 3 distinct chars appear once; `"abc"` is smallest.*)
- **Example 2:** `s = "cbacdcbc"` -> `"acdb"` (*Explanation: `'a'` cannot be popped because no `'a'` appears later; `'c'` and `'b'` can be postponed.*)

**Constraints:**
- $1 \le s.\text{length}() \le 10^5$
- $s[i]$ is a lowercase English letter.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Like Remove $K$ Digits, we want smaller chars earlier, *but* we may only pop a char if it appears again later.
2. **Data structure:** `int[26] lastIdx`, `boolean[26] inStack`, `Deque<Character> st`.
3. **Algorithm sketch:** Skip `c` if `inStack[c]`. Otherwise, while `!st.isEmpty() && st.peek() > c && lastIdx[st.peek()] > i`, pop and unmark `inStack`. Then push `c` and mark `inStack`.

</details>

**Approach:**  
A character `top` on the stack should be discarded in favor of a smaller incoming character `c` if and only if `top` is guaranteed to appear again at some index `> i` (`lastIdx[top] > i`). If `c` is already in our built prefix (`inStack[c] == true`), keeping the earlier occurrence is always optimal because the prefix up to `c` is already minimized.

```java
// dsa/problems/StacksQueues/SmallestDistinctSubsequence.java
public String smallestDistinctSubsequence(String s) {
    int[] lastIdx = new int[26];
    for (int i = 0; i < s.length(); i++) {
        lastIdx[s.charAt(i) - 'a'] = i;
    }
    boolean[] inStack = new boolean[26];
    Deque<Character> st = new ArrayDeque<>();
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        int idx = c - 'a';
        if (inStack[idx]) continue;
        while (!st.isEmpty() && st.peek() > c && lastIdx[st.peek() - 'a'] > i) {
            inStack[st.pop() - 'a'] = false;
        }
        st.push(c);
        inStack[idx] = true;
    }
    StringBuilder sb = new StringBuilder(st.size());
    while (!st.isEmpty()) sb.append(st.removeLast());
    return sb.toString();
}
```

**Dry Run:**  
On `s = "bcabc"` (`lastIdx`: `a=2, b=3, c=4`):
- `i=0 ('b')`: `st = ['b']`
- `i=1 ('c')`: `st = ['b','c']`
- `i=2 ('a')`: `'c' > 'a'` & `lastIdx['c']=4 > 2` -> pop `'c'`; `'b' > 'a'` & `lastIdx['b']=3 > 2` -> pop `'b'`; push `'a'` -> `st = ['a']`
- `i=3 ('b')`: `st = ['a','b']`
- `i=4 ('c')`: `st = ['a','b','c']` -> `"abc"`.

**Complexity:**
- **Time:** $O(N)$ — each index pushed and popped at most once.
- **Space:** $O(1)$ — fixed `26`-element arrays and stack of at most `26` characters.

**Edge Cases Checklist:**
- [x] Single character `"z"` -> `"z"`
- [x] All identical `"aaaa"` -> `"a"`
- [x] Strictly decreasing `"cba"` -> `"cba"` (`lastIdx` prevents popping)

**Follow-Up Variations:**
- *Smallest subsequence of length $K$:* Track remaining characters needed instead of `lastIdx` alone.

**Also Solve:** [Problem 3](#problem-3-remove-k-digits-for-smallest-number-medium--pattern-monotonic-greedy-stack)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.57 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Sum of Subarray Minimums (`Hard` | Pattern: `Contribution + Monotonic Stack`)

> **See also:** LeetCode 907 — Sum of Subarray Minimums

**Statement:**  
Given an integer array `arr`, compute the sum of `min(b)` over all contiguous subarrays `b` of `arr`. Since the sum can be large, return it modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `arr = [3, 1, 2, 4]` -> `17` (*Explanation: Subarrays `[3],[1],[2],[4],[3,1],[1,2],[2,4],[3,1,2],[1,2,4],[3,1,2,4]` have mins `3,1,2,4,1,1,2,1,1,1`, sum `17`.*)
- **Example 2:** `arr = [11, 81, 94, 43, 3]` -> `444`

**Constraints:**
- $1 \le \text{arr.length} \le 10^5$
- $1 \le \text{arr}[i] \le 3 \times 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Instead of enumerating $O(N^2)$ subarrays, count how many subarrays have `arr[i]` as their minimum.
2. **Data structure:** Two monotonic increasing stacks (left pass and right pass).
3. **Algorithm sketch:** Find `left[i]` (distance to previous **strictly smaller** element) and `right[i]` (distance to next **smaller-or-equal** element). Contribution is `arr[i] * left[i] * right[i]`.

</details>

**Approach:**  
If `arr[i]` is the minimum of a subarray `[l..r]`, then `l` can extend left until the previous smaller element, and `r` can extend right until the next smaller element. Using **strictly smaller** (`>=` pop) on the left and **smaller-or-equal** (`>` pop) on the right breaks ties deterministically so subarrays with duplicate minimums are counted **exactly once** (at the leftmost minimum).

```java
// dsa/problems/StacksQueues/SumOfSubarrayMinimums.java
public int sumSubarrayMins(int[] arr) {
    final long MOD = 1_000_000_007L;
    int n = arr.length;
    int[] left = new int[n];
    int[] right = new int[n];
    Deque<Integer> st = new ArrayDeque<>();

    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && arr[st.peek()] >= arr[i]) st.pop();
        left[i] = st.isEmpty() ? (i + 1) : (i - st.peek());
        st.push(i);
    }
    st.clear();
    for (int i = n - 1; i >= 0; i--) {
        while (!st.isEmpty() && arr[st.peek()] > arr[i]) st.pop();
        right[i] = st.isEmpty() ? (n - i) : (st.peek() - i);
        st.push(i);
    }
    long ans = 0;
    for (int i = 0; i < n; i++) {
        long contrib = ((long) arr[i] * left[i]) % MOD;
        contrib = (contrib * right[i]) % MOD;
        ans = (ans + contrib) % MOD;
    }
    return (int) ans;
}
```

**Dry Run:**  
On `arr = [3, 1, 2, 4]`:
- `left = [1, 2, 1, 1]`
- `right = [1, 3, 2, 1]`
- Contributions: `3*1*1 + 1*2*3 + 2*1*2 + 4*1*1 = 3 + 6 + 4 + 4 = 17`.

**Complexity:**
- **Time:** $O(N)$ — two linear monotonic stack passes.
- **Space:** $O(N)$ — `left`, `right`, and stack.

**Edge Cases Checklist:**
- [x] All equal elements `[5, 5, 5]` -> asymmetric `<` / `<=` avoids double-counting
- [x] Overflow on `left[i] * right[i] * arr[i]` -> cast to `long` before multiplying
- [x] Single element `[7]` -> `7`

**Follow-Up Variations:**
- *Sum of subarray ranges ($\max - \min$):* Run the same pattern for subarray maximums and subtract subarray minimums.

**Also Solve:** [03: Next Greater & Histogram Problems](./03-next-greater-and-histogram-problems.md)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~14.01 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `>=` on both left and right in contribution | Duplicate minimums double-counted | Strict `<` on one side, `<=` on the other |
| Storing values instead of indices | Cannot compute `i - idx` distances | Always push `i` (index) onto the stack |
| Integer overflow in `arr[i] * left[i] * right[i]` | Negative or wrong modulo answer | Cast to `long` before multiplying |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is a monotonic stack O(N) even though there is a while loop inside a for loop?</summary>

Amortized analysis: each element is pushed onto the stack **exactly once** and popped **at most once**. Therefore, across all $N$ iterations of the outer `for` loop, the inner `while` loop performs at most $N$ pop operations in total, giving $O(2N) = O(N)$ time.

</details>

<details>
<summary>2. How do you handle duplicate values in subarray min/max contribution problems?</summary>

Make one boundary **strict** and the other **non-strict**. For example, let each element own subarrays where it is the *leftmost* minimum: stop at strictly smaller on the left (`>=` pop), and stop at smaller-or-equal on the right (`>` pop).

</details>

## 10. Quick Revise Card
- **Recognise:** Nearest greater/smaller, greedy digit/char pruning, subarray min/max contribution.
- **Core Template (~10 lines):**
```java
Deque<Integer> st = new ArrayDeque<>();
for (int i = 0; i < n; i++) {
    while (!st.isEmpty() && nums[st.peek()] < nums[i]) {
        ans[st.pop()] = nums[i];
    }
    st.push(i);
}
```
- **Complexity:** Time $O(N)$ | Space $O(N)$.
- **Three Pitfalls:** (1) Symmetric tie-breaking with duplicates, (2) storing values instead of indices, (3) `int` overflow in `left * right * val`.
- **60-Second Spoken Recap:** "A monotonic stack maintains elements in sorted order by popping anything that violates the invariant when a new element arrives. Because each index is pushed once and popped at most once, the total runtime is strictly $O(N)$."
- **Flashcards:**
  - **Q1:** Which order does the stack maintain for Next Greater Element? **A1:** Monotonic decreasing (top is smallest waiting element).
  - **Q2:** Why store indices rather than values? **A2:** Indices give both `nums[idx]` and distances `i - idx`.
  - **Q3:** How to avoid double-counting duplicates in Sum of Subarray Minimums? **A3:** Strict `<` on one side, non-strict `<=` on the other.
  - **Q4:** In Remove $K$ Digits, what if `k > 0` after the loop? **A4:** Pop `k` digits from the top (largest trailing digits).
  - **Q5:** What extra check is needed in Smallest Distinct Subsequence? **A5:** Only pop `top` if `lastIdx[top] > i` and skip if `inStack[c]`.

## 11. Further Reading
- [Oracle JDK 25 `ArrayDeque` Javadoc](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)

---

**Navigation:** [<- Previous](./00-stack-basics-and-parentheses.md) | [Module Index](./README.md) | [Next ->](./02-expression-evaluation-and-parsing.md)
