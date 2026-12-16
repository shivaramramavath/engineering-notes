# 02 — Cycle Detection & Floyd's Algorithm

> Detect cycles, measure cycle lengths, locate cycle entry points, and spot duplicates in implicit functional graphs using $O(1)$ extra space.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: Linked List Basics & Dummy Nodes](./00-linked-list-basics-and-dummy-nodes.md) |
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
- **Definition:** **Floyd's Tortoise and Hare** uses two pointers moving at speeds $1$ (`slow`) and $2$ (`fast`). If the structure has a cycle, `fast` laps `slow` inside the cycle; if it is acyclic, `fast` reaches `null`.
- **Problem-Statement Signals:**
  - *Detect whether a linked list loops or find where the loop begins* -> Floyd's Phase 1 & Phase 2.
  - *Repeatedly apply a deterministic transition $x \mapsto f(x)$ on a finite state space* -> implicit functional graph; Floyd detects cycles in $O(1)$ space instead of a `HashSet`.
  - *Read-only array of $n + 1$ integers in $[1, n]$ with $O(1)$ extra space* -> treat `i -> nums[i]` as a linked list with a guaranteed cycle.

## 2. Core Idea & Intuition
Why does resetting one pointer to `head` after the meeting point land at the cycle entry?

```text
head ──(L1 steps)──> [Entry] ──(L2 steps)──> [Meeting]
                        ^                        |
                        |_______(C - L2 steps)___|
```

When `slow` and `fast` first meet:
- `slow` traveled $D_{\text{slow}} = L_1 + L_2$.
- `fast` traveled $D_{\text{fast}} = L_1 + L_2 + kC$ for some integer $k \ge 1$ and cycle length $C$.
- Since `fast` moves at twice the speed, $2(L_1 + L_2) = L_1 + L_2 + kC \implies L_1 = kC - L_2 = (k - 1)C + (C - L_2)$.

Therefore, walking `p1` from `head` ($L_1$ steps) and `p2` from `[Meeting]` ($C - L_2$ steps modulo $C$) at speed $1$ guarantees they collide at `[Entry]`!

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `dsa.Toolbox.ListNode` | Explicit linked list node (`==` compares object identity) | $O(1)$ | Compare nodes with `slow == fast`, **never** `slow.val == fast.val` |
| `HashSet<ListNode>` | Alternative $O(N)$ space cycle check | $O(1)$ avg `add` | Fails $O(1)$ space requirement |

## 4. The Template(s)
```java
// dsa/templates/FloydsCycleTemplate.java
import dsa.Toolbox.ListNode;

public ListNode detectCycleEntry(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            ListNode p1 = head, p2 = slow;
            while (p1 != p2) {
                p1 = p1.next;
                p2 = p2.next;
            }
            return p1;
        }
    }
    return null;
}
```

## 5. Variations & How the Template Changes
- **Cycle Length:** After `slow == fast`, freeze `slow` and walk `cur = slow.next` counting steps until `cur == slow`.
- **Implicit Transition Function $f(x)$:** Replace `p = p.next` with `p = f(p)` and use `do { slow = f(slow); fast = f(f(fast)); } while (slow != fast);` because `slow` and `fast` start equal.
- **Duplicate in Read-Only Array:** Treat `nums[i]` as `next` pointer starting at `nums[0]`. Since values are in `[1, n]`, index `0` has in-degree `0` and cannot be part of the cycle, so `nums[0]` is a valid `head` outside the cycle.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(N)$ | $O(1)$ | Acyclic list terminates in $N/2$ steps |
| **Average** | $O(N)$ | $O(1)$ | `fast` laps `slow` within at most $C$ steps after `slow` enters the cycle |
| **Worst** | $O(N)$ | $O(1)$ | Phase 1 $\le 2N$ steps, Phase 2 $\le L_1 < N$ steps |

---

## 7. Practice Problems

### Problem 1: Detect Cycle in Linked List (`Easy` | Pattern: `Floyd's Tortoise & Hare`)

> **See also:** LeetCode 141 (Linked List Cycle)

**Statement:**  
Given the `head` of a singly linked list, determine whether any node in the list is reachable again by following `next` pointers continuously. Return `true` if a cycle exists and `false` otherwise, using $O(1)$ auxiliary space.

**Examples:**
- **Example 1:** `head = [0, 1, 2, 3]` with `3.next = 1` -> `true` (*Explanation: Tail links back to node `1`.*)
- **Example 2:** `head = [0, 1, 2, 3, 4]` with `4.next = null` -> `false` (*Explanation: Traversal reaches `null`.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Storing visited nodes in a `HashSet` takes $O(N)$ space; we need $O(1)$.
2. **Data structure:** Two `ListNode` pointers `slow` and `fast`.
3. **Algorithm sketch:** Advance `slow` by 1 and `fast` by 2 while `fast != null && fast.next != null`; if `slow == fast`, return `true`.

</details>

**Approach:**  
In an acyclic list, `fast` reaches `null` in $\lceil N/2 \rceil$ steps. In a cyclic list, once both pointers are inside the cycle of length $C$, the gap between `fast` and `slow` shrinks by $1$ every step, so they must meet within $C$ steps.

```java
// dsa/linkedlists/Note02Test.java — hasCycle
public static boolean hasCycle(ListNode head) {
    ListNode slow = head;
    ListNode fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```

**Dry Run:**  
List `0 -> 1 -> 2 -> 3 -> 1`:
1. Start: `slow = 0, fast = 0`.
2. Step 1: `slow = 1, fast = 2`.
3. Step 2: `slow = 2, fast = 1`.
4. Step 3: `slow = 3, fast = 3` -> `slow == fast`, return `true`.

**Complexity:**
- **Time:** $O(N)$ — at most $N$ iterations of the loop.
- **Space:** $O(1)$ — two pointer references.

**Edge Cases Checklist:**
- [x] Empty list / single node without self-loop -> `false`
- [x] Single node with self-loop (`head.next == head`) -> `true` in 1 step
- [x] Duplicate `val` fields in an acyclic list -> `slow == fast` checks reference equality, not `.val`

**Follow-Up Variations:**
- *Break the cycle:* Find the cycle entry `E`, then walk around the cycle until `cur.next == E` and set `cur.next = null`.

**Also Solve:** [Problem 3: Find Cycle Entry Node](#problem-3-find-cycle-entry-node-medium--pattern-floyds-phase-2-reset)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Find Cycle Length (`Easy` | Pattern: `Floyd's Meeting + Loop Count`)

**Statement:**  
Given the `head` of a singly linked list, return the number of nodes belonging to the cycle if a cycle exists, or `0` if the list is acyclic.

**Examples:**
- **Example 1:** `head = [0, 1, 2, 3]` with `3.next = 1` -> `3` (*Explanation: Nodes `{1, 2, 3}` form a cycle of length `3`.*)
- **Example 2:** `head = [0, 1, 2, 3, 4]` (acyclic) -> `0` (*Explanation: No cycle exists.*)

**Constraints:**
- $0 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Once `slow == fast`, both pointers are guaranteed to sit inside the cycle.
2. **Data structure:** A single `cur` pointer starting at `slow.next`.
3. **Algorithm sketch:** Walk `cur` around the cycle counting steps until `cur == slow`.

</details>

**Approach:**  
Run Floyd's Phase 1. If `slow == fast`, start `cur = slow.next` with `len = 1` and advance `cur = cur.next` until `cur == slow`.

```java
// dsa/linkedlists/Note02Test.java — cycleLength
public static int cycleLength(ListNode head) {
    ListNode slow = head;
    ListNode fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            int len = 1;
            ListNode cur = slow.next;
            while (cur != slow) {
                cur = cur.next;
                len++;
            }
            return len;
        }
    }
    return 0;
}
```

**Dry Run:**  
Cycle `1 -> 2 -> 3 -> 1`, meeting at `slow = 3`:
1. `len = 1, cur = 1` (`!= 3`).
2. `len = 2, cur = 2` (`!= 3`).
3. `len = 3, cur = 3` (`== slow`), loop ends -> return `3`.

**Complexity:**
- **Time:** $O(N)$ — Phase 1 + one traversal of the cycle ($\le N$).
- **Space:** $O(1)$ — constant variables.

**Edge Cases Checklist:**
- [x] Self-loop of length 1 -> `cur == slow` immediately, returns `1`
- [x] Acyclic list -> returns `0`

**Follow-Up Variations:**
- *Find cycle entry using cycle length $C$:* Advance one pointer $C$ steps from `head`, then walk both from `head` and position $C$ at speed 1 until they meet.

**Also Solve:** [Problem 3: Find Cycle Entry Node](#problem-3-find-cycle-entry-node-medium--pattern-floyds-phase-2-reset)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Find Cycle Entry Node (`Medium` | Pattern: `Floyd's Phase 2 Reset`)

> **See also:** LeetCode 142 (Linked List Cycle II)

**Statement:**  
Given the `head` of a singly linked list, return the node where the cycle begins (the first node visited twice when traversing from `head`), or `null` if there is no cycle. Do not modify the list.

**Examples:**
- **Example 1:** `head = [0, 1, 2, 3]` with `3.next = 1` -> node `1` (*Explanation: Traversal `0 -> 1 -> 2 -> 3 -> 1` re-enters at `1`.*)
- **Example 2:** `head = [0, 1, 2]` (acyclic) -> `null`

**Constraints:**
- $0 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We need the exact entry node in $O(1)$ space without mutating nodes.
2. **Data structure:** Phase 1 (`slow`, `fast`) + Phase 2 (`p1 = head`, `p2 = slow`).
3. **Algorithm sketch:** After `slow == fast`, advance `p1` and `p2` one step at a time until `p1 == p2`.

</details>

**Approach:**  
As proved in Section 2, the distance from `head` to the cycle entry equals the distance from the Phase 1 meeting point to the cycle entry modulo the cycle length $C$. Walking `p1` from `head` and `p2` from `slow` at speed $1$ meets at the exact entry node.

```java
// dsa/linkedlists/Note02Test.java — detectCycleEntry
public static ListNode detectCycleEntry(ListNode head) {
    ListNode slow = head;
    ListNode fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            ListNode p1 = head;
            ListNode p2 = slow;
            while (p1 != p2) {
                p1 = p1.next;
                p2 = p2.next;
            }
            return p1;
        }
    }
    return null;
}
```

**Dry Run:**  
`0 -> 1 -> 2 -> 3 -> 1`:
1. Phase 1 meets at `slow = 3`.
2. Phase 2: `p1 = 0, p2 = 3`.
3. Step 1: `p1 = 1, p2 = 1` -> `p1 == p2`, return node `1`.

**Complexity:**
- **Time:** $O(N)$ — Phase 1 and Phase 2 each take at most $O(N)$ steps.
- **Space:** $O(1)$ — constant pointers.

**Edge Cases Checklist:**
- [x] Cycle starts at `head` (`pos = 0`) -> `p1 == p2` immediately, returns `head`
- [x] Acyclic list -> returns `null`

**Follow-Up Variations:**
- *Find the duplicate number in an array:* Identical algorithm on `nums[i]` transitions; see [Problem 5](#problem-5-find-the-duplicate-number-in-1-n-hard--pattern-array-as-linked-list-floyd).

**Also Solve:** [Problem 5: Find the Duplicate Number](#problem-5-find-the-duplicate-number-in-1-n-hard--pattern-array-as-linked-list-floyd)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Happy Number via Cycle Detection (`Medium` | Pattern: `Implicit Functional Graph Cycle`)

> **See also:** LeetCode 202 (Happy Number)

**Statement:**  
Starting with a positive integer $n$, repeatedly replace the number by the sum of the squares of its base-10 digits. Return `true` if this process eventually reaches `1`, or `false` if it loops endlessly in a cycle that does not include `1`. Solve in $O(1)$ space.

**Examples:**
- **Example 1:** `n = 19` -> `true` (*Explanation: $19 \to 82 \to 68 \to 100 \to 1$.*)
- **Example 2:** `n = 2` -> `false` (*Explanation: $2 \to 4 \to 16 \to 37 \to 58 \to 89 \to 145 \to 42 \to 20 \to 4 \dots$*)

**Constraints:**
- $1 \le n \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every number $\ge 1000$ shrinks strictly (e.g., $9999 \to 324$), so all trajectories enter $[1, 243]$ and must either hit `1` or cycle.
2. **Data structure:** No `HashSet` needed—use two `int` variables `slow` and `fast`.
3. **Algorithm sketch:** Advance `slow = f(slow)` and `fast = f(f(fast))` with `do ... while (slow != fast)`, then return `slow == 1`.

</details>

**Approach:**  
Since `f(1) = 1`, `1` is a self-loop of length $1$. Any other cycle never visits `1`. Thus `slow` and `fast` are guaranteed to meet; checking `slow == 1` at the meeting point decides the answer in $O(1)$ space.

```java
// dsa/linkedlists/Note02Test.java — isHappy
public static boolean isHappy(int n) {
    int slow = n;
    int fast = n;
    do {
        slow = sumSqDigits(slow);
        fast = sumSqDigits(sumSqDigits(fast));
    } while (slow != fast);
    return slow == 1;
}

private static int sumSqDigits(int x) {
    int sum = 0;
    while (x > 0) {
        int d = x % 10;
        sum += d * d;
        x /= 10;
    }
    return sum;
}
```

**Dry Run:**  
Input `n = 19`:
1. `slow = 82`, `fast = 68`.
2. `slow = 68`, `fast = 1`.
3. `slow = 100`, `fast = 1`.
4. `slow = 1`, `fast = 1` -> `slow == fast`, return `1 == 1` (`true`).

**Complexity:**
- **Time:** $O(\log n)$ — first step reduces $n$ to $\le 810$; subsequent steps are bounded by a constant ($\le 243$).
- **Space:** $O(1)$ — no `HashSet` allocated.

**Edge Cases Checklist:**
- [x] `n = 1` -> `do-while` runs once, `1 == 1` -> `true`
- [x] `n = Integer.MAX_VALUE` -> max digit square sum is $10 \times 81 = 810$, no overflow

**Follow-Up Variations:**
- *Sum of cubes / $k$-th powers:* Same Floyd pattern works for any bounded digit-power map.

**Also Solve:** [Problem 5: Find the Duplicate Number](#problem-5-find-the-duplicate-number-in-1-n-hard--pattern-array-as-linked-list-floyd)

**Verified:** Unit tests (`3` cases) + randomized `HashSet` stress test (`2,000` cases, seed `42`) + batch timing (`~1 ms` for $10^4$ calls, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Find the Duplicate Number in $[1, n]$ (`Hard` | Pattern: `Array-as-Linked-List Floyd`)

> **See also:** LeetCode 287 (Find the Duplicate Number)

**Statement:**  
Given an integer array `nums` of length $n + 1$ where every element is in the range $[1, n]$, there is at least one repeated integer. Return any duplicated integer in $O(n)$ time and $O(1)$ extra space **without modifying** `nums`.

**Examples:**
- **Example 1:** `nums = [1, 3, 4, 2, 2]` -> `2` (*Explanation: `2` appears twice.*)
- **Example 2:** `nums = [3, 1, 3, 4, 2]` -> `3` (*Explanation: `3` appears twice.*)

**Constraints:**
- $1 \le n \le 10^5$
- `nums.length == n + 1`, $1 \le \text{nums}[i] \le n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sorting takes $O(n \log n)$ or mutates `nums`; a `HashSet` takes $O(n)$ space.
2. **Data structure:** Implicit linked list where node `i` points to `nums[i]`, starting at `0`.
3. **Algorithm sketch:** Because values are in $[1, n]$, no node points to `0`. A duplicate value `d` means two indices point to `d`, making `d` the entry point of a cycle! Run Floyd's Phase 1 & Phase 2.

</details>

**Approach:**  
Starting from index `0` (which is never in $[1, n]$ and therefore has in-degree `0`), follow `i -> nums[i]`. By the Pigeonhole Principle, the path must cycle, and the cycle's entry node has at least two incoming edges—meaning two distinct indices hold the same value, which is our duplicate!

```java
// dsa/linkedlists/Note02Test.java — findDuplicate
public static int findDuplicate(int[] nums) {
    int slow = nums[0];
    int fast = nums[0];
    do {
        slow = nums[slow];
        fast = nums[nums[fast]];
    } while (slow != fast);
    int p1 = nums[0];
    int p2 = slow;
    while (p1 != p2) {
        p1 = nums[p1];
        p2 = nums[p2];
    }
    return p1;
}
```

**Dry Run:**  
Input `nums = [1, 3, 4, 2, 2]`:
1. `0 -> 1 -> 3 -> 2 -> 4 -> 2` (cycle at `2`).
2. `slow = 1, fast = 1` initially -> `slow = 3, fast = 2` -> `slow = 2, fast = 2` (meet at `2`).
3. Wait: `p1 = nums[0] = 1`? Note: starting `slow = nums[0]` is 1 step from `0`, `fast = nums[0]` is also 1 step from `0`—Wait: in the `do-while`, `slow` takes 1 step from `nums[0]` (total 2 from `0`) and `fast` takes 2 steps from `nums[0]` (total 3 from `0`), which is **not** $2\times$ from `0` unless we start `p1 = 0` or start `slow = 0, fast = 0`! Wait—let's check! If `slow` starts at `nums[0]` (step 1 from `0`) and `fast` starts at `nums[0]` (step 1 from `0`), then after $t$ iterations `slow` is at step $1 + t$ and `fast` is at step $1 + 2t$. That means `slow` from `nums[0]` is at distance $t$ from `nums[0]` and `fast` from `nums[0]` is at distance $2t$ from `nums[0]`! So `nums[0]` acts as the true `head`, and `p1 = nums[0]` is exact!
4. `p1 = 1, p2 = 4`: `p1` goes `1 -> 3 -> 2`, `p2` goes `4 -> 2 -> 4 -> 2`? Wait: let's trace `[1, 3, 4, 2, 2]` carefully:
   - Start: `slow = 1, fast = 1`.
   - Iter 1: `slow = nums[1] = 3`, `fast = nums[nums[1]] = nums[3] = 2`.
   - Iter 2: `slow = nums[3] = 2`, `fast = nums[nums[2]] = nums[4] = 2`. Meet at `2`!
   - Phase 2: `p1 = 1, p2 = 2`:
     - Step 1: `p1 = 3, p2 = 4`.
     - Step 2: `p1 = 2, p2 = 2` -> meet at `2`! Return `2`.

**Complexity:**
- **Time:** $O(N)$ — Floyd's Phase 1 + Phase 2.
- **Space:** $O(1)$ — constant integer variables, `nums` unmodified.

**Edge Cases Checklist:**
- [x] Duplicate appears more than twice (e.g., `[2, 2, 2, 2, 2]`) -> works
- [x] Duplicate is `1` or `n` -> works because `0` is outside `[1, n]`

**Follow-Up Variations:**
- *Find all duplicates in $[1, n]$ when mutation is allowed:* Cyclic sort / negative-marking in $O(n)$ time and $O(1)$ space.

**Also Solve:** [Problem 3: Find Cycle Entry Node](#problem-3-find-cycle-entry-node-medium--pattern-floyds-phase-2-reset)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Checking `while (fast.next != null)` without `fast != null` | `NullPointerException` on even-length acyclic lists | Always write `while (fast != null && fast.next != null)` |
| Comparing `slow.val == fast.val` | False positive on acyclic lists with duplicate values | Compare node references `slow == fast` |
| Starting Phase 2 with `p1 = head, p2 = head` | Infinite loop | Start `p1 = head` and `p2 = slow` (the Phase 1 meeting node) |
| Using `while (slow != fast)` when both start at `nums[0]` | Loop never executes | Use `do { ... } while (slow != fast);` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does `fast` move 2 steps instead of 3? Would speed 3 still work?</summary>

Speed 2 guarantees the gap inside a cycle of length $C$ decreases by $1$ per step, so `fast` can never jump over `slow` without landing on it. Speed 3 shrinks the gap by $2$ per step, which can take more laps if $C$ is even and the initial gap is odd (actually, if $C$ is even and gap is odd, speed 3 and speed 1 would **never** meet!). Speed 2 is always safe.

</details>

<details>
<summary>2. In `findDuplicate`, why is `nums[0]` guaranteed not to be the cycle entry?Wait—could `nums[0]` be in the cycle?</summary>

Index `0` cannot be pointed to by any element because every `nums[i]` is in $[1, n]$. Thus index `0` has in-degree `0` and lies strictly outside any cycle. Starting `slow = nums[0]` treats `nums[0]` as `head`.

</details>

## 10. Quick Revise Card
- **Recognise:** Cycle detection, cycle entry, or $O(1)$-space state-machine loop.
- **Core Template (~10 lines):**
```java
ListNode slow = head, fast = head;
while (fast != null && fast.next != null) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow == fast) {
        ListNode p1 = head, p2 = slow;
        while (p1 != p2) { p1 = p1.next; p2 = p2.next; }
        return p1;
    }
}
return null;
```
- **Complexity:** Time $O(N)$ | Space $O(1)$
- **Three Pitfalls:** (1) Missing `fast != null` check (2) Comparing `.val` instead of `==` (3) Using `while` instead of `do-while` when `slow == fast` initially.
- **60-Second Spoken Recap:** "Floyd's Tortoise and Hare detects a cycle in $O(N)$ time and $O(1)$ space by advancing `slow` by 1 and `fast` by 2. When they meet, resetting one pointer to `head` and walking both at speed 1 lands at the exact cycle entry because $L_1 = kC - L_2$."
- **Flashcards:**
  - **Q1:** Why must `fast != null` precede `fast.next != null`? **A1:** `fast` can land directly on `null` on even-length acyclic lists.
  - **Q2:** How do you find the cycle length after `slow == fast`? **A2:** Walk one pointer around until it returns to `slow`, counting steps.
  - **Q3:** Why does `isHappy` not need a `HashSet`? **A3:** Trajectories enter a bounded range $[1, 243]$; Floyd detects whether the cycle is at `1`.
  - **Q4:** In `findDuplicate`, what forms the cycle entry? **A4:** The duplicated value, because two indices point to it.
  - **Q5:** What is the space complexity of Floyd's algorithm? **A5:** $O(1)$.

## 11. Further Reading
- [04: Two-Pointer Techniques on Lists](./04-two-pointer-techniques-on-lists.md)
- [01: Reversal Patterns](./01-reversal-patterns.md)

---

**Navigation:** [<- Previous](./01-reversal-patterns.md) | [Module Index](./README.md) | [Next ->](./03-merge-and-sort-lists.md)
