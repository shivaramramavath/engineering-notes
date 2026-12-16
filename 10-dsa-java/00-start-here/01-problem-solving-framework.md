# 01 — Problem-Solving Framework

> A repeatable 7-step loop that turns an unfamiliar problem statement into clean, verified Java code without panic.

| Attribute | Value |
| :--- | :--- |
| **Level** | Foundation |
| **Prerequisites** | [00 — How to Use This Track](./00-how-to-use-this-track.md) |
| **Estimated Time** | 25–30 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [Why You Need a Framework](#1-why-you-need-a-framework)
2. [The 7-Step Problem-Solving Loop](#2-the-7-step-problem-solving-loop)
3. [Worked Walkthrough of the 7 Steps](#3-worked-walkthrough-of-the-7-steps)
4. [When You Get Stuck](#4-when-you-get-stuck)
5. [Common Mistakes](#5-common-mistakes)
6. [Quick Revise Card](#6-quick-revise-card)

---

## 1. Why You Need a Framework

Most failed interviews and wrong submissions happen in the **first 3 minutes** (misreading a constraint or jumping into the wrong pattern) or the **last 5 minutes** (skipping edge-case dry runs). A fixed routine removes guesswork and frees your working memory for the actual algorithm.

## 2. The 7-Step Problem-Solving Loop

```text
1. RESTATE   --> Paraphrase input, output, and constraints in your own words.
2. EXAMPLES  --> Trace 1 normal case + 2 edge cases (empty, 1 element, negatives, duplicates).
3. BRUTE     --> State the obvious O(N^2) / O(2^N) solution and its complexity first.
4. OPTIMISE  --> Spot repeated work, check N's complexity budget, pick the pattern.
5. CODE      --> Write clean Java with clear variable names and helper methods.
6. TEST      --> Dry-run your code line by line on edge cases + stress-test locally.
7. COMPLEXITY--> State exact Time and Space complexity (including recursion stack & output).
```

### Step-by-Step Breakdown

1. **Restate & Clarify:**
   - What is the exact return type? (Index, value, boolean, count modulo $10^9 + 7$?)
   - Are values sorted? Unique? Can they be negative or zero?
   - Does the sum/product fit in `int` ($\approx 2.1 \times 10^9$) or does it require `long` ($\approx 9.2 \times 10^{18}$)?
2. **Work Examples by Hand:**
   - Never rely only on the given sample. Create a tiny case ($N = 1, 2$), an all-equal case, and a negative/boundary case.
   - Verify *by hand* what the answer should be before thinking about code.
3. **Brute Force First:**
   - A working brute-force mental model proves you understand the problem and gives you a **correctness oracle** for stress testing later.
   - Say it aloud in 15 seconds: *"A brute-force approach checks all pairs in $O(N^2)$ time and $O(1)$ space; since $N \le 10^5$, we need $O(N \log N)$ or $O(N)$."*
4. **Optimise (Find the Bottleneck):**
   - Ask: *What work am I repeating?*
     - Repeated linear scan $\rightarrow$ `HashMap` / `HashSet` or Binary Search.
     - Repeated subarray/subrange sum $\rightarrow$ Prefix Sum or Sliding Window.
     - Overlapping subproblems $\rightarrow$ Memoization / Dynamic Programming.
     - Need min/max dynamically $\rightarrow$ `PriorityQueue` or Monotonic Stack/Deque.
5. **Code Cleanly:**
   - Keep `solve(...)` focused. Extract small helpers (`isValid(...)`, `dfs(...)`).
   - Guard base cases at the top of the function.
6. **Test & Dry-Run:**
   - Trace variable values on a 3-element input and a boundary input (`n = 0` or `1`, `Integer.MAX_VALUE`).
   - Check loop bounds (`<` vs `<=`), off-by-one indices, and `long` casts before multiplication (`(long) a * b`).
7. **State Complexity:**
   - Always separate **Time** and **Auxiliary Space** (plus recursion stack depth $O(H)$ or $O(V)$).

## 3. Worked Walkthrough of the 7 Steps

**Problem:** Given an integer array `nums` and an integer `k`, return `true` if there exist two distinct indices `i` and `j` such that `nums[i] == nums[j]` and `|i - j| <= k`. ($1 \le N \le 10^5$, $-10^9 \le \text{nums}[i] \le 10^9$, $0 \le k \le 10^5$).

1. **Restate:** Check if any duplicate value appears within distance `k` in `nums`.
2. **Examples:**
   - `[1, 2, 3, 1], k = 3` $\rightarrow$ `true` (indices `0` and `3`, distance `3 <= 3`).
   - `[1, 2, 3, 1, 2, 3], k = 2` $\rightarrow$ `false`.
   - Edge: `[1], k = 0` $\rightarrow$ `false`; `[5, 5], k = 0` $\rightarrow$ `false` (distinct indices require `|i - j| >= 1`).
3. **Brute Force:** For each `i`, check `j` from `i + 1` to `min(n - 1, i + k)`. Time $O(N \cdot k)$, which is $O(N^2)$ when $k \approx N$ — too slow for $N = 10^5$.
4. **Optimise:** We only care about values in the last `k` positions. Maintain a `HashSet<Integer>` of size at most `k` as a sliding window: before adding `nums[i]`, check if it is already in the window; if `i >= k`, remove `nums[i - k]`? Wait — check off-by-one! If `k = 3`, at `i = 3`, `i - 0 = 3 <= 3`, so index `0` must still be in the set when checking `i = 3`, and removed *after* checking `i = 3` (i.e., when `window.size() > k`, remove `nums[i - k]`).
5. **Code:**

```java
// FrameworkExample: Contains Nearby Duplicate
import java.util.HashSet;
import java.util.Set;

class Solution {
    public boolean containsNearbyDuplicate(int[] nums, int k) {
        if (k <= 0) return false;
        Set<Integer> window = new HashSet<>();
        for (int i = 0; i < nums.length; i++) {
            if (!window.add(nums[i])) {
                return true;
            }
            if (window.size() > k) {
                window.remove(nums[i - k]);
            }
        }
        return false;
    }
}
```

6. **Test:** Trace `[1, 2, 3, 1], k = 3`:
   - `i=0`: add `1` -> `{1}` (size 1)
   - `i=1`: add `2` -> `{1, 2}` (size 2)
   - `i=2`: add `3` -> `{1, 2, 3}` (size 3)
   - `i=3`: `window.add(1)` returns `false` -> returns `true`. Correct!
   - Trace `[5, 5], k = 0`: early return `false`. Correct!
7. **Complexity:** Time $O(N)$ average ($N$ hash set operations), Space $O(\min(N, k))$.

## 4. When You Get Stuck

If 5 minutes pass without a clear optimal idea:
1. **Shrink the problem:** Solve for $N = 1, 2, 3$ or assume the array is sorted.
2. **Flip the question:** Instead of *"find the minimum X"*, ask *"can I achieve $\le M$?"* (Binary Search on Answer).
3. **Check the constraints:** What complexity does $N$ allow? That often eliminates 80% of algorithms immediately.
4. **Draw the state:** For trees/graphs/DP, draw the recursion tree for a tiny input and look for identical subproblems.

## 5. Common Mistakes

| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Coding before tracing an example | Off-by-one bugs (`window.size() >= k` vs `> k`) | Always trace `i = 0..k` by hand first |
| Ignoring `int` overflow | Negative sums on large inputs | Check max product/sum; use `long` early |
| Skipping the brute-force step | No baseline to verify tricky optimizations | Always state brute force first |

## 6. Quick Revise Card

- **7 Steps:** Restate $\rightarrow$ Examples $\rightarrow$ Brute Force $\rightarrow$ Optimise $\rightarrow$ Code $\rightarrow$ Test $\rightarrow$ Complexity.
- **Three Questions to Optimise:** What work is repeated? What does $N$ allow? Would sorting/hashing/monotonicity help?
- **60-Second Spoken Recap:** *"I never start coding immediately. I restate the problem and constraints, trace a normal and edge example, state the brute-force complexity, identify the repeated work to pick an optimal pattern within $N$'s budget, code cleanly, dry-run edge cases, and report exact time and space complexity."*

---

**Navigation:** [<- Previous](./00-how-to-use-this-track.md) | [Module Index](./README.md) | [Next ->](./02-pattern-recognition-guide.md)
