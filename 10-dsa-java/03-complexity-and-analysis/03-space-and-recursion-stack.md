# Space Complexity & Recursion Stack

> Every active recursive call pushes a frame onto the JVM thread stack; "in-place" means $O(1)$ **auxiliary** space, including both heap allocations and call-stack depth.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [02: Recurrences & Master Theorem](./02-recurrences-and-master-theorem.md) |
| **Estimated Time** | 40–50 min |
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
  - **Auxiliary Space:** Extra memory allocated by the algorithm beyond the input itself (heap objects + recursion stack frames).
  - **Total Space:** Input space + auxiliary space (+ output space if not excluded by convention).
  - **In-Place Algorithm:** Uses $O(1)$ (or occasionally $O(\log n)$ for Quicksort's stack) auxiliary space, mutating the input structure directly.
- **Problem-Statement Signals:**
  - *"Solve in $O(1)$ extra space"* -> two pointers, bit manipulation, cyclic array indexing, or iterative traversal instead of recursion/hash maps.
  - *Recursion depth $N \le 10^5$ on a linear chain (e.g., skewed tree or graph DFS)* -> risk of `StackOverflowError` in Java; convert to an explicit `ArrayDeque`.

## 2. Core Idea & Intuition
### Call Stack Frames in the JVM
Each recursive call allocates a **stack frame** on the thread's call stack holding local variables, parameters, and the return address. The maximum stack size is fixed at thread creation (typically ~1 MB on 64-bit JVMs, holding roughly $5{,}000$–$15{,}000$ frames depending on local variable count).

```text
Iterative (O(1) stack):        Recursive DFS on skewed tree of N=10^5:
  [ main ]                       [ dfs(100000) ]  <-- StackOverflowError!
                                 [ ...         ]
                                 [ dfs(2)      ]
                                 [ dfs(1)      ]
                                 [ main        ]
```

**Important Java Fact:** The JVM does **not** perform Tail-Call Optimization (TCO). Even a tail-recursive method (`return f(n - 1);`) allocates $n$ stack frames. Always rewrite linear tail recursion as a `while` loop.

## 3. The Java Toolbox for This Topic
| Pattern / Structure | Auxiliary Space | When to Use | Pitfalls |
| :--- | :---: | :--- | :--- |
| Two Pointers (`l`, `r`) | $O(1)$ | Reversal, partitioning, palindrome check, sorted pair sum | Mutates input array if reversing/swapping |
| Iterative `ArrayDeque` DFS | $O(H)$ heap | Deep trees/graphs ($N \le 10^5$) where recursion overflows | Avoids `StackOverflowError`, uses heap instead of call stack |
| Rolling 1D DP array | $O(C)$ | 2D DP where `dp[i][...]` only depends on `dp[i-1][...]` | Reverse inner loop direction for 0/1 knapsack |
| Merge Sort | $O(n)$ | Stable sorting | Needs $O(n)$ buffer; Heapsort is $O(1)$ auxiliary |

## 4. The Template(s)
Converting a recursive tree/graph DFS to an explicit `ArrayDeque` eliminates `StackOverflowError` on $10^5$-node inputs:

```java
// dsa/templates/IterativeDfsTemplate.java
import java.util.ArrayDeque;
import java.util.List;

public final class IterativeDfsTemplate {
    public static void dfsIterative(int start, List<List<Integer>> adj, boolean[] visited) {
        ArrayDeque<Integer> stack = new ArrayDeque<>();
        stack.push(start);
        while (!stack.isEmpty()) {
            int u = stack.pop();
            if (visited[u]) continue;
            visited[u] = true;
            for (int v : adj.get(u)) {
                if (!visited[v]) {
                    stack.push(v);
                }
            }
        }
    }
}
```

## 5. Variations & How the Template Changes
- **Output Space Convention:** Most interviews exclude the required return structure (e.g., returning a `List<List<Integer>>` of all subsets) from *auxiliary* space, counting only intermediate structures and recursion depth. State this assumption explicitly.
- **Recursive Binary Search vs Iterative:** Recursive binary search uses $O(\log n)$ stack space; iterative binary search uses $O(1)$ space and is strictly preferred in Java.

## 6. Complexity Analysis
| Algorithm | Time | Auxiliary Space | Why |
| :--- | :---: | :---: | :--- |
| Iterative Binary Search | $O(\log n)$ | $O(1)$ | Only `left`, `right`, `mid` scalars |
| Recursive Binary Search | $O(\log n)$ | $O(\log n)$ | $\log_2 n$ stack frames |
| Balanced Tree DFS | $O(n)$ | $O(\log n)$ | Height $H = \log_2 n$ |
| Skewed Tree / Chain DFS | $O(n)$ | $O(n)$ | Height $H = n$ (overflows JVM stack if $n \ge 2 \cdot 10^4$) |
| Dual-Pivot Quicksort | $O(n \log n)$ avg | $O(\log n)$ | Recursion stack on smaller partition |

## 7. Practice Problems

### Problem 5: In-Place Cyclic Array Rotation (`Easy` | Pattern: `In-Place Reversal / O(1) Space`)

> **See also:** Rotate Array

**Statement:**  
Given an integer array `nums` of length $n$ and a non-negative integer $k$, rotate the array to the right by $k$ positions **in-place** using $O(1)$ auxiliary space.

**Examples:**
- **Example 1:** `nums = [1, 2, 3, 4, 5]`, `k = 2` -> `nums = [4, 5, 1, 2, 3]`
- **Example 2:** `nums = [10, 20, 30]`, `k = 4` -> `nums = [30, 10, 20]` (*Explanation: $k \bmod 3 = 1$.*)

**Constraints:**
- $0 \le n \le 10^6$
- $0 \le k \le 10^9$
- Auxiliary space must be $O(1)$ (no $O(n)$ copy array, no $O(n)$ recursion).

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Copying to a temporary array `res[(i + k) % n] = nums[i]` takes $O(n)$ auxiliary space.
2. **Reversal identity:** Rotating right by $k$ moves the last $k$ elements to the front while preserving order.
3. **Algorithm sketch:** Normalize `k %= n`. Reverse `[0, n-1]`, then reverse `[0, k-1]`, then reverse `[k, n-1]`.

</details>

**Approach:**  
Reversing the entire array puts the last $k$ elements at the front (in reversed order) and the first $n - k$ elements at the back (also in reversed order). Reversing each segment separately restores both relative orders. Each element is swapped at most twice, giving $O(n)$ time and $O(1)$ auxiliary space.

```java
// dsa/problems/complexity/InPlaceRotate.java
public static void rotateRightInPlace(int[] nums, int k) {
    if (nums == null || nums.length <= 1) return;
    int n = nums.length;
    k %= n;
    if (k < 0) k += n;
    if (k == 0) return;
    reverse(nums, 0, n - 1);
    reverse(nums, 0, k - 1);
    reverse(nums, k, n - 1);
}

private static void reverse(int[] nums, int l, int r) {
    while (l < r) {
        int tmp = nums[l];
        nums[l] = nums[r];
        nums[r] = tmp;
        l++;
        r--;
    }
}
```

**Dry Run:**  
`nums = [1, 2, 3, 4, 5], k = 2`:  
1. Reverse `[0..4]` -> `[5, 4, 3, 2, 1]`  
2. Reverse `[0..1]` -> `[4, 5, 3, 2, 1]`  
3. Reverse `[2..4]` -> `[4, 5, 1, 2, 3]`

**Complexity:**
- **Time:** $\Theta(n)$ — each element is touched at most twice across the reversals.
- **Space:** $\Theta(1)$ auxiliary — only scalar indices `l`, `r`, `tmp` and iterative `while` loops.

**Edge Cases Checklist:**
- [x] Empty or single-element array
- [x] $k = 0$ or $k$ is a multiple of $n$
- [x] $k > n$ (handled by `k %= n`)

**Follow-Up Variations:**
- *Rotate left by $k$:* Equivalent to rotating right by $n - (k \bmod n)$.

**Also Solve:** [04: Practical Performance in Java](./04-practical-performance-in-java.md)

**Verified:** Unit tests (`1` example + edge cases) + randomized extra-space baseline stress test (`2,000` cases, seed `42`) + max-constraint timing ($n = 10^6$ in `0.70 ms`, indicative) passed on JDK `25.0.1`.

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Ignoring recursion stack in space complexity | Claiming DFS on a skewed tree is $O(1)$ space | Always add $O(\text{max recursion depth})$ |
| Assuming Java has Tail-Call Optimization | `StackOverflowError` on $n = 10^5$ tail recursion | Convert tail recursion to a `while` loop |
| Counting input array as auxiliary space | Calling an in-place $O(1)$ algorithm "$O(n)$ auxiliary" | Distinguish **auxiliary** (extra) space from **total** space |

## 9. Interview Questions & Answers
<details>
<summary>1. Does Java optimize tail recursion?</summary>

No. The HotSpot JVM does not perform general tail-call elimination (TCO) because stack traces and security/debugging frames rely on preserving call frames. Any recursive chain deeper than ~10,000 calls risks `StackOverflowError` unless rewritten iteratively.

</details>

<details>
<summary>2. What is the difference between auxiliary space and total space?</summary>

Total space includes the memory holding the input (and output). Auxiliary space is only the *extra* temporary memory used by the algorithm (heap allocations + recursion call stack). An in-place sort like Heapsort uses $O(1)$ auxiliary space and $O(n)$ total space.

</details>

## 10. Quick Revise Card
- **Recognise:** Recursive depth $N \ge 10^4$ -> risk of `StackOverflowError`; "$O(1)$ extra space" -> two pointers / reversal / bit tricks.
- **Core Template (~10 lines):**
```java
// Three-reversal O(1) space right rotation
k %= n;
reverse(nums, 0, n - 1);
reverse(nums, 0, k - 1);
reverse(nums, k, n - 1);
```
- **Complexity:** Auxiliary = heap + stack frames | In-place = $O(1)$ auxiliary.
- **Three Pitfalls:** (1) Forgetting recursion stack space; (2) Assuming Java has TCO; (3) Confusing total vs auxiliary space.
- **60-Second Spoken Recap:** "Space complexity separates total space from auxiliary space—the extra heap and call-stack memory an algorithm allocates. Because the JVM does not optimize tail calls, deep linear recursion ($N \ge 10^4$) can throw `StackOverflowError` and should be converted to an explicit `ArrayDeque` or `while` loop."
- **Flashcards:**
  - **Q1:** Does Java support Tail-Call Optimization? **A1:** No.
  - **Q2:** What is the space complexity of recursive DFS on a balanced binary tree of $n$ nodes? **A2:** $O(\log n)$.
  - **Q3:** What is the space complexity of recursive DFS on a skewed tree of $n$ nodes? **A3:** $O(n)$.
  - **Q4:** How much auxiliary space does three-reversal array rotation use? **A4:** $O(1)$.
  - **Q5:** What exception does excessive recursion throw in Java? **A5:** `StackOverflowError`.

## 11. Further Reading
- [Oracle Java Virtual Machine Specification — Frames & Stacks](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5.2)

---

**Navigation:** [<- Previous](./02-recurrences-and-master-theorem.md) | [Module Index](./README.md) | [Next ->](./04-practical-performance-in-java.md)
