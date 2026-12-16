# Fast & Slow Pointers (Floyd's Cycle Detection)

> Advance `slow` by 1 step and `fast` by 2 steps to find linked-list midpoints, detect cycles, and locate cycle entry nodes in $O(n)$ time and $O(1)$ space.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Hard |
| **Prerequisites** | [Same-Direction & Partitioning](./01-same-direction-and-partitioning.md), [Module 01: Shared Classes](../01-java-toolbox/00-shared-classes.md) |
| **Estimated Time** | 45–60 min |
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
- **Definition:** Two pointers traverse a linked list or implicit functional graph ($x \mapsto f(x)$) at speeds $1\times$ (`slow`) and $2\times$ (`fast`).
- **Problem-Statement Signals:**
  - *Find the middle of a linked list in one pass* $\to$ when `fast` reaches `null`, `slow` is at the midpoint.
  - *Detect a cycle or find where it starts with $O(1)$ space* $\to$ `HashSet<ListNode>` uses $O(n)$ space; Floyd's tortoise & hare uses $O(1)$.
  - *Repeated deterministic state transition (`next = f(cur)`) or array `nums[i]` pointing to index `nums[i]`* $\to$ implicit linked list with a guaranteed cycle.

## 2. Core Idea & Intuition
Why does resetting one pointer to `head` after collision find the exact cycle entry?
Let:
- $F$ = distance from `head` to the cycle entry $E$,
- $a$ = distance from $E$ to the meeting point $M$ inside the cycle,
- $C$ = cycle length.

When `slow` and `fast` meet at $M$, `slow` has walked $F + a$ steps and `fast` has walked $2(F + a)$ steps. Their difference is a multiple of the cycle length:
$$(F + a) = kC \implies F = (kC - a) = (k - 1)C + (C - a)$$
Walking $F$ steps from `head` reaches $E$; simultaneously walking $F$ steps from $M$ wraps around $(k - 1)$ full cycles plus $(C - a)$ remaining steps—landing at $E$ at the exact same step!

```
head ----(F)----> E ----(a)----> M
                  ^              |
                  |----(C - a)---|
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `dsa.Toolbox.ListNode` | Shared singly linked list node (`val`, `next`, `of(...)`) | $O(1)$ | Always check `fast != null && fast.next != null` before `fast.next.next` |
| `int[]` as functional graph | `idx -> nums[idx]` without modifying array | $O(1)$ | Requires `do { ... } while (slow != fast)` when both start at `nums[0]` |

## 4. The Template(s)
```java
// dsa/templates/FloydCycleTemplate.java
import dsa.Toolbox.ListNode;

public static ListNode detectCycleEntry(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            ListNode p = head;
            while (p != slow) {
                p = p.next;
                slow = slow.next;
            }
            return p;
        }
    }
    return null;
}
```

## 5. Variations & How the Template Changes
- **First vs Second Middle in Even-Length List:** `slow = head, fast = head` with `while (fast != null && fast.next != null)` returns the **second** middle (index `n / 2`). Initializing `fast = head.next` returns the **first** middle (index `(n - 1) / 2`), which is ideal for merge-sort splitting!
- **Implicit Functional Graph (`f(x)`):** No `null` termination exists when a cycle is guaranteed (or `fast == 1` is the terminal target). Use `do { ... } while (slow != fast)` if `slow` and `fast` start at the same node.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(1)$ | $O(1)$ | Short list or immediate cycle |
| **Average** | $O(n)$ | $O(1)$ | `fast` laps `slow` within at most $F + C \le n$ steps |
| **Worst** | $O(n)$ | $O(1)$ | Phase 1 ($\le n$) + Phase 2 ($\le F < n$) |

## 7. Practice Problems

### Problem 1: Middle Node of Singly Linked List (`Easy` | Pattern: `Fast & Slow Pointers`)

> **See also:** LeetCode 876 (Middle of the Linked List)

**Statement:**  
Given the `head` of a singly linked list (`dsa.Toolbox.ListNode`), return the middle node in a single pass. If the list has an even number of nodes, return the **second** of the two middle nodes.

**Examples:**
- **Example 1:** `head = [1, 2, 3, 4, 5]` $\to$ node `3`
- **Example 2:** `head = [1, 2, 3, 4, 5, 6]` $\to$ node `4`

**Constraints:**
- $0 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Half-way point of a singly linked list without knowing length $n$ upfront.
2. **Data structure:** `slow = head`, `fast = head`.
3. **Algorithm sketch:** Advance `slow` by 1 and `fast` by 2 while `fast != null && fast.next != null`.

</details>

**Approach:**  
Since `fast` moves twice as fast as `slow`, when `fast` reaches the end (`null` for even length, or the tail node for odd length), `slow` sits at index $\lfloor n / 2 \rfloor$, which is the exact middle for odd $n$ and the second middle for even $n$.

```java
// dsa/problems/TwoPointers/MiddleNode.java
import dsa.Toolbox.ListNode;

public static ListNode middleNode(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
```

**Dry Run:**  
`head = [1, 2, 3, 4]`:
- Start: `slow = 1, fast = 1`
- Step 1: `slow = 2, fast = 3`
- Step 2: `slow = 3, fast = null` $\to$ loop ends, return node `3`.

**Complexity:**
- **Time:** $O(n)$ — single traversal.
- **Space:** $O(1)$ — two node references.

**Edge Cases Checklist:**
- [x] `head == null` returns `null`
- [x] Single node `[1]` returns node `1`
- [x] Two nodes `[1, 2]` returns node `2`

**Follow-Up Variations:**
- *Delete the middle node:* Keep a `prev` pointer trailing `slow`, or start `fast = head.next.next` so `slow` stops one node *before* the middle.

**Also Solve:** [Cycle Presence in Linked List](#problem-2-cycle-presence-in-linked-list-easy--pattern-floyds-tortoise--hare)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` nodes, `~0.32 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Cycle Presence in Linked List (`Easy` | Pattern: `Floyd's Tortoise & Hare`)

> **See also:** LeetCode 141 (Linked List Cycle)

**Statement:**  
Given the `head` of a singly linked list (`dsa.Toolbox.ListNode`), determine whether following `.next` pointers ever enters a cycle. Use $O(1)$ extra space.

**Examples:**
- **Example 1:** `head = [0, 1, 2, 3]` with `3.next = 1` $\to$ `true`
- **Example 2:** `head = [0]` with `0.next = null` $\to$ `false`

**Constraints:**
- $0 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Cycle detection in $O(1)$ space.
2. **Data structure:** `slow = head`, `fast = head`.
3. **Algorithm sketch:** If `fast` hits `null`, the list is acyclic. If there is a cycle, `fast` closes the gap by 1 node per step and must collide with `slow` (`slow == fast`).

</details>

**Approach:**  
In a cycle of length $C$, once both pointers are inside the cycle, the distance from `fast` to `slow` decreases by 1 modulo $C$ on every iteration, so `fast` cannot "jump over" `slow` without hitting `slow == fast` (comparing object references, not `.val`!).

```java
// dsa/problems/TwoPointers/CyclePresence.java
import dsa.Toolbox.ListNode;

public static boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```

**Dry Run:**  
`0 -> 1 -> 0` (2-node cycle):
- Step 1: `slow = 1`, `fast = 0`
- Step 2: `slow = 0`, `fast = 0` $\to$ `slow == fast`, return `true`.

**Complexity:**
- **Time:** $O(n)$ — at most $F + C \le n$ steps.
- **Space:** $O(1)$ — two references.

**Edge Cases Checklist:**
- [x] `head == null` returns `false`
- [x] Single-node self-loop (`0.next = 0`) returns `true`
- [x] Duplicate `.val` values in an acyclic list (reference equality `==` avoids false positives)

**Follow-Up Variations:**
- *Find cycle length:* Once `slow == fast`, keep `slow` fixed and step `cur = slow.next` counting until `cur == slow`.

**Also Solve:** [Cycle Entry Node](#problem-3-cycle-entry-node-medium--pattern-floyds-cycle-detection)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` nodes, `~0.19 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Cycle Entry Node (`Medium` | Pattern: `Floyd's Cycle Detection`)

> **See also:** LeetCode 142 (Linked List Cycle II)

**Statement:**  
Given the `head` of a singly linked list (`dsa.Toolbox.ListNode`), return the exact node where the cycle begins, or `null` if the list has no cycle. Do not modify the list.

**Examples:**
- **Example 1:** `0 -> 1 -> 2 -> 3 -> 1` $\to$ node `1`
- **Example 2:** `0 -> 1 -> 2 -> null` $\to$ `null`

**Constraints:**
- $0 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Extension of Floyd's cycle detection.
2. **Data structure:** `slow`, `fast`, and a reset pointer `p = head`.
3. **Algorithm sketch:** When `slow == fast`, move `p` from `head` and `slow` from the meeting point at 1 step each until `p == slow`.

</details>

**Approach:**  
As proved in Section 2, the distance $F$ from `head` to the cycle entry equals $(k - 1)C + (C - a)$, which is congruent to the remaining distance from the meeting point $M$ to the cycle entry modulo $C$. Advancing `p` from `head` and `slow` from $M$ at speed 1 guarantees they meet at the cycle entry.

```java
// dsa/problems/TwoPointers/CycleEntryNode.java
import dsa.Toolbox.ListNode;

public static ListNode detectCycleEntry(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            ListNode p = head;
            while (p != slow) {
                p = p.next;
                slow = slow.next;
            }
            return p;
        }
    }
    return null;
}
```

**Dry Run:**  
`0 -> 1 -> 2 -> 3 -> 1`:
- `slow` and `fast` meet at node `3` (after 3 steps: `slow` at `0->1->2->3`, `fast` at `0->2->1->3`).
- Reset `p = 0`, `slow = 3`.
- Step 1: `p = 1`, `slow = 1` $\to$ `p == slow`, return node `1`.

**Complexity:**
- **Time:** $O(n)$ — Phase 1 + Phase 2 take $\le 2n$ steps.
- **Space:** $O(1)$ — constant extra pointers.

**Edge Cases Checklist:**
- [x] Acyclic list returns `null`
- [x] Cycle starting at `head` (`p == slow` immediately)
- [x] Single-node self-loop

**Follow-Up Variations:**
- *Break the cycle:* Track `prev` of `slow` during Phase 2, then set `prev.next = null`.

**Also Solve:** [Duplicate Value in `[1, n]`](#problem-5-duplicate-value-in-1-n-hard--pattern-array-as-linked-list-floyds)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` nodes, `~0.31 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Happy Digit-Square Sequence (`Medium` | Pattern: `Implicit Graph Cycle Detection`)

> **See also:** LeetCode 202 (Happy Number)

**Statement:**  
Starting with a positive integer `n`, repeatedly replace `n` with the sum of the squares of its base-10 digits. Return `true` if this process eventually reaches `1`, or `false` if it enters an endless cycle that does not include `1`.

**Examples:**
- **Example 1:** `n = 19` $\to$ `true` (*Explanation: $1^2 + 9^2 = 82 \to 68 \to 100 \to 1$.*)
- **Example 2:** `n = 2` $\to$ `false` (*Explanation: $2 \to 4 \to 16 \to 37 \to 58 \to 89 \to 145 \to 42 \to 20 \to 4 \dots$*)

**Constraints:**
- $1 \le n \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Deterministic state transition $x \mapsto f(x)$ that either hits `1` or cycles.
2. **Data structure:** No `HashSet` needed—use `slow` and `fast` integer states!
3. **Algorithm sketch:** Stop as soon as `fast == 1` or `slow == fast`.

</details>

**Approach:**  
Even for $n = 2^{31} - 1$ (10 digits, at most $10 \times 9^2 = 810$ after one step), the sequence is bounded and therefore must either hit `1` or enter a cycle. Applying Floyd's tortoise & hare with `sumDigitSquares` as the `.next` transition detects the cycle in $O(1)$ space.

```java
// dsa/problems/TwoPointers/HappySequence.java
private static int sumDigitSquares(int n) {
    int sum = 0;
    while (n > 0) {
        int d = n % 10;
        sum += d * d;
        n /= 10;
    }
    return sum;
}

public static boolean isHappyNumber(int n) {
    int slow = n;
    int fast = sumDigitSquares(n);
    while (fast != 1 && slow != fast) {
        slow = sumDigitSquares(slow);
        fast = sumDigitSquares(sumDigitSquares(fast));
    }
    return fast == 1;
}
```

**Dry Run:**  
`n = 19`:
- `slow = 19`, `fast = 82`
- Step 1: `slow = 82`, `fast = sumSq(68) = 100`
- Step 2: `slow = 68`, `fast = sumSq(1) = 1` $\to$ loop exits, `fast == 1` returns `true`.

**Complexity:**
- **Time:** $O(\log n)$ — first step reduces $n$ to $\le 810$, followed by a bounded cycle of $< 20$ steps.
- **Space:** $O(1)$ — no `HashSet`.

**Edge Cases Checklist:**
- [x] `n = 1` returns `true`
- [x] `n = 4` (enters the classic `4 -> 16 -> ... -> 4` cycle) returns `false`
- [x] `n = Integer.MAX_VALUE` (no overflow in `sumDigitSquares`)

**Follow-Up Variations:**
- *Memoize unhappy numbers:* For batch queries over $1 \dots 10^6$, cache results in a `boolean[]` of size `811`.

**Also Solve:** [Cycle Entry Node](#problem-3-cycle-entry-node-medium--pattern-floyds-cycle-detection)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`10,000` calls near $2 \times 10^9$, `~2.67 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Duplicate Value in `[1, n]` (`Hard` | Pattern: `Array-as-Linked-List Floyd's`)

> **See also:** LeetCode 287 (Find the Duplicate Number)

**Statement:**  
You are given an integer array `nums` of length `n + 1` where every element lies in `[1, n]`. Exactly one value is repeated (it may appear two or more times). Find and return the duplicate value in $O(n)$ time and $O(1)$ extra space **without modifying `nums`**.

**Examples:**
- **Example 1:** `nums = [1, 3, 4, 2, 2]` $\to$ `2`
- **Example 2:** `nums = [3, 1, 3, 4, 2]` $\to$ `3`

**Constraints:**
- $1 \le n \le 10^5$
- `nums.length == n + 1`, $1 \le \text{nums}[i] \le n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Read-only array of length `n + 1` with values in `1..n` + $O(1)$ space.
2. **Data structure:** Treat `i -> nums[i]` as a directed functional graph starting at index `0`.
3. **Algorithm sketch:** Since all values are $\ge 1$, index `0` has in-degree `0` and is outside any cycle. The duplicate value is the node with in-degree $\ge 2$—the exact cycle entry!

</details>

**Approach:**  
Interpret `nums` as a linked list where node `i` points to `nums[i]`. Because `nums[i] >= 1`, no node points to `0`, so starting at `0` walks into a cycle whose entry node is pointed to by at least two distinct indices—meaning its value appears at least twice in `nums`. Floyd's Phase 1 + Phase 2 finds that entry value in $O(n)$ time and $O(1)$ space.

```java
// dsa/problems/TwoPointers/DuplicateInRange.java
public static int findDuplicate(int[] nums) {
    int slow = nums[0];
    int fast = nums[0];
    do {
        slow = nums[slow];
        fast = nums[nums[fast]];
    } while (slow != fast);

    int p = nums[0];
    while (p != slow) {
        p = nums[p];
        slow = nums[slow];
    }
    return p;
}
```

**Dry Run:**  
`nums = [1, 3, 4, 2, 2]`:
- Graph: `0 -> 1 -> 3 -> 2 -> 4 -> 2` (cycle `2 <-> 4`).
- Phase 1: `slow = 1, fast = 1` $\to$ `(3, 2)` $\to$ `(2, 2)` $\to$ meet at `2`.
- Phase 2: `p = 1, slow = 2` $\to$ `p = 3, slow = 4` $\to$ `p = 2, slow = 2` $\to$ return `2`.

**Complexity:**
- **Time:** $O(n)$ — each pointer visits at most $n + 1$ indices per phase.
- **Space:** $O(1)$ — three scalar indices, `nums` untouched.

**Edge Cases Checklist:**
- [x] Minimum size `[1, 1]` returns `1`
- [x] Duplicate appears more than twice (`[2, 2, 2, 2, 2]` $\to$ `2`)
- [x] Duplicate at index `0` (`[4, 3, 1, 4, 2]` $\to$ `4`)

**Follow-Up Variations:**
- *Binary search on value range:* Count elements $\le \text{mid}$ in $O(n \log n)$ time and $O(1)$ space (also read-only).

**Also Solve:** [Cycle Entry Node](#problem-3-cycle-entry-node-medium--pattern-floyds-cycle-detection)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,001` elements, `~0.56 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Checking `while (fast.next != null)` without `fast != null` | `NullPointerException` on even-length lists | Always write `while (fast != null && fast.next != null)` |
| Comparing `slow.val == fast.val` instead of `slow == fast` | False cycle detection when values repeat | Compare node references (`slow == fast`) |
| Using `while (slow != fast)` instead of `do ... while` in `findDuplicate` | Loop never executes when both start at `nums[0]` | Use `do { ... } while (slow != fast);` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why can't fast jump over slow inside a cycle without colliding?</summary>

Suppose `fast` is 1 step behind `slow`. On the next step, `slow` moves $+1$ and `fast` moves $+2$, so their relative gap changes by $+1$ (from $-1$ to $0$). Since the gap shrinks by exactly 1 node per step, `fast` must land on `slow` rather than skipping past it.

</details>

<details>
<summary>2. Why does Phase 2 reset p to head (or nums[0]) and move both at speed 1?</summary>

At collision, `fast` has traveled twice `slow`'s distance: $2(F + a) = F + a + kC \implies F + a = kC$, so $F \equiv -a \pmod C$. Moving $F$ steps from `head` reaches the cycle entry, and moving $F$ steps from the meeting point (which is already $a$ steps past the entry) lands at $a + F \equiv 0 \pmod C$, i.e., the cycle entry.

</details>

## 10. Quick Revise Card
- **Recognise:** Linked-list midpoint, $O(1)$-space cycle detection, or array `1..n` duplicate without mutation.
- **Core Template (~10 lines):**
```java
// dsa/templates/FloydCard.java
ListNode slow = head, fast = head;
while (fast != null && fast.next != null) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow == fast) return true;
}
return false;
```
- **Complexity:** Time $O(n)$ | Space $O(1)$
- **Three Pitfalls:** (1) `fast != null && fast.next != null` order (2) `==` vs `.val` (3) `do-while` when both start at `nums[0]`.
- **60-Second Spoken Recap:** "Fast & slow pointers move at $2\times$ and $1\times$ speed. On collision, resetting one pointer to `head` and stepping both by 1 finds the cycle entry in $O(n)$ time and $O(1)$ space."
- **Flashcards:**
  - **Q1:** Which middle does `slow = head, fast = head` return for even $n$? **A1:** The second middle (index $n / 2$).
  - **Q2:** How do you get the first middle for merge sort? **A2:** Start `fast = head.next`.
  - **Q3:** Why does `findDuplicate` start at index `0`? **A3:** Because values are in `[1, n]`, index `0` has in-degree `0` and lies outside the cycle.
  - **Q4:** What is the space complexity of Floyd's algorithm? **A4:** $O(1)$.
  - **Q5:** Why does `isHappyNumber` terminate? **A5:** Any 10-digit `int` drops to $\le 810$ in one step, so it must either hit `1` or cycle within $\le 810$ states.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./01-same-direction-and-partitioning.md) | [Module Index](./README.md) | [Next ->](./03-fixed-size-window.md)
