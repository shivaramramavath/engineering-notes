# 00 — Linked List Basics & Dummy Nodes

> Eliminate head-pointer edge cases by anchoring every singly linked list mutation to a sentinel `dummy` node before `head`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [Shared Classes (`dsa.Toolbox`)](../01-java-toolbox/00-shared-classes.md), [Big-O & Recurrences](../03-complexity-and-analysis/00-big-o-theta-omega.md) |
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
- **Definition:** A singly linked list is a chain of heap-allocated `ListNode` objects where each node holds an integer `val` and a reference `next` to the successor node (or `null` at the tail). A **dummy (sentinel) node** is a temporary node placed immediately before `head` (`ListNode dummy = new ListNode(0, head)`) so that every real node—including `head` itself—has a non-null predecessor.
- **Problem-Statement Signals:**
  - *Head node might be deleted, replaced, or reordered* -> dummy head removes the `if (head == null)` / `if (removingHead)` special cases.
  - *Build a new list from scratch node-by-node* -> `dummy` + `tail` pointer avoids tracking whether the result list is empty yet.
  - *Split or filter a list while preserving relative order* -> dual dummy heads (`lessDummy`, `geDummy`) let you append in $O(1)$ per node.
  - *Constraint cue* -> $N \le 10^5$ expects $O(N)$ single-pass pointer rewiring with $O(1)$ auxiliary space.

## 2. Core Idea & Intuition
Without a dummy node, inserting before `head` or deleting `head` requires mutating the `head` variable itself, while every other node is mutated via `prev.next`. That forces duplicated logic.

With a dummy node, `dummy.next` always points to the current head of the list:

```text
dummy (0) ──> [1] ──> [2] ──> [6] ──> [3] ──> null
  ^                    ^
  prev                cur (deleting 6: prev.next = cur.next)
```

When you finish, `return dummy.next;` yields the exact updated head—even if the original list was empty or every node was deleted (`dummy.next == null`).

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `dsa.Toolbox.ListNode` | Standard singly linked node (`val`, `next`, `of`, `toArray`) | $O(1)$ field access | Never redefine `ListNode` locally; import from `dsa.Toolbox` |
| `java.util.LinkedList<E>` | JDK doubly linked list | $O(1)$ ends, $O(n)$ `get(i)` | High per-node memory overhead (~40 bytes/node); `get(i)` is linear |
| `ArrayDeque<E>` | Preferred queue/stack over `LinkedList` | $O(1)$ amortized ends | Contiguous circular array; better cache locality than `LinkedList` |

## 4. The Template(s)
```java
// dsa/templates/DummyHeadTemplate.java
import dsa.Toolbox.ListNode;

public ListNode filterOrMutate(ListNode head, int target) {
    ListNode dummy = new ListNode(0, head);
    ListNode cur = dummy;
    while (cur.next != null) {
        if (shouldRemove(cur.next, target)) {
            cur.next = cur.next.next; // unlink without advancing cur
        } else {
            cur = cur.next;           // advance only when kept
        }
    }
    return dummy.next;
}
```

```java
// dsa/templates/BuildListTemplate.java
import dsa.Toolbox.ListNode;

public ListNode buildList(int[] values) {
    ListNode dummy = new ListNode(0);
    ListNode tail = dummy;
    for (int v : values) {
        tail.next = new ListNode(v);
        tail = tail.next;
    }
    return dummy.next;
}
```

## 5. Variations & How the Template Changes
- **Lookahead Group Skip:** When removing runs of duplicates, keep `prev` before the run and advance an inner `cur` pointer until `cur.val != dupVal`, then set `prev.next = cur`.
- **Dual Dummy Heads:** When partitioning nodes into two groups (e.g., `< x` and `>= x`), maintain `lessDummy`/`lessTail` and `geDummy`/`geTail`, detach `cur.next = null` (or terminate `geTail.next = null` at the end) to prevent cycles, and link `lessTail.next = geDummy.next`.
- **Carry Simulation:** When adding digit-by-digit lists, loop `while (l1 != null || l2 != null || carry != 0)` so unequal lengths and final carries are handled uniformly.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(N)$ | $O(1)$ | Single linear pass over $N$ nodes |
| **Average** | $O(N)$ | $O(1)$ | Constant pointer variables + 1–2 stack-allocated dummy nodes |
| **Worst** | $O(N)$ | $O(1)$ | $O(N)$ space only if constructing a brand-new output list (e.g., digit addition) |

---

## 7. Practice Problems

### Problem 1: Remove All Occurrences of Target (`Easy` | Pattern: `Dummy Head + Single Pass`)

> **See also:** LeetCode 203 (Remove Linked List Elements)

**Statement:**  
Given the `head` of a singly linked list and an integer `target`, remove every node whose value equals `target` and return the new head of the list.

**Examples:**
- **Example 1:** `head = [1, 2, 6, 3, 4, 5, 6], target = 6` -> `[1, 2, 3, 4, 5]` (*Explanation: Both nodes with value `6` are unlinked.*)
- **Example 2:** `head = [7, 7, 7], target = 7` -> `[]` (*Explanation: Every node matches `target`, leaving an empty list.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{node.val}, \text{target} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** The head node itself may be removed multiple times in a row.
2. **Data structure:** Sentinel `dummy` node pointing to `head`.
3. **Algorithm sketch:** Walk `cur` starting at `dummy`. If `cur.next.val == target`, bypass `cur.next` via `cur.next = cur.next.next` without advancing `cur`; otherwise advance `cur`.

</details>

**Approach:**  
Using `dummy.next = head` ensures `cur` always sits at a valid predecessor. When `cur.next.val == target`, we unlink `cur.next` and re-check the new `cur.next` on the next iteration—this naturally handles consecutive matching nodes, including at the very front.

```java
// dsa/linkedlists/Note00Test.java — removeAllOccurrences
public static ListNode removeAllOccurrences(ListNode head, int target) {
    ListNode dummy = new ListNode(0, head);
    ListNode cur = dummy;
    while (cur.next != null) {
        if (cur.next.val == target) {
            cur.next = cur.next.next;
        } else {
            cur = cur.next;
        }
    }
    return dummy.next;
}
```

**Dry Run:**  
Input `head = [6, 1, 6]`, `target = 6`:
1. `dummy -> 6 -> 1 -> 6 -> null`, `cur = dummy`.
2. `cur.next` is `6` (`== 6`): `dummy.next = 1`. `cur` stays at `dummy`.
3. `cur.next` is `1` (`!= 6`): `cur` moves to `1`.
4. `cur.next` is `6` (`== 6`): `1.next = null`. `cur` stays at `1`.
5. `cur.next == null`, loop ends. Return `dummy.next` = `[1]`.

**Complexity:**
- **Time:** $O(N)$ — each node is inspected once.
- **Space:** $O(1)$ — only `dummy` and `cur` references are allocated.

**Edge Cases Checklist:**
- [x] Empty list (`head == null`) -> returns `null`
- [x] All nodes equal `target` -> returns `null`
- [x] `target` absent -> list unchanged

**Follow-Up Variations:**
- *Remove only the first occurrence:* Break immediately after `cur.next = cur.next.next;`.

**Also Solve:** [Problem 3: Remove Duplicates (Keep Unique)](#problem-3-remove-duplicates-from-sorted-list-keep-unique-only-medium--pattern-dummy-head--lookahead-skip)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Insert into a Sorted Singly Linked List (`Easy` | Pattern: `Dummy Head + Sorted Insertion`)

**Statement:**  
Given the `head` of a singly linked list sorted in non-decreasing order and an integer `x`, insert a new node with value `x` so that the list remains sorted in non-decreasing order, and return the head.

**Examples:**
- **Example 1:** `head = [1, 3, 5], x = 4` -> `[1, 3, 4, 5]` (*Explanation: `4` is inserted between `3` and `5`.*)
- **Example 2:** `head = [2, 4, 6], x = 1` -> `[1, 2, 4, 6]` (*Explanation: `1` becomes the new head.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{node.val}, x \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Insertion may happen before `head`, in the middle, or after the tail.
2. **Data structure:** Sentinel `dummy` node before `head`.
3. **Algorithm sketch:** Advance `cur` from `dummy` while `cur.next != null && cur.next.val < x`, then splice `new ListNode(x, cur.next)` after `cur`.

</details>

**Approach:**  
Advancing `cur` while `cur.next != null && cur.next.val < x` stops `cur` at the exact predecessor of the insertion point. Splicing `cur.next = new ListNode(x, cur.next)` handles empty lists, new minimums, duplicates, and new maximums with zero branches.

```java
// dsa/linkedlists/Note00Test.java — insertSorted
public static ListNode insertSorted(ListNode head, int x) {
    ListNode dummy = new ListNode(0, head);
    ListNode cur = dummy;
    while (cur.next != null && cur.next.val < x) {
        cur = cur.next;
    }
    cur.next = new ListNode(x, cur.next);
    return dummy.next;
}
```

**Dry Run:**  
Input `head = [2, 4]`, `x = 1`:
1. `dummy -> 2 -> 4`, `cur = dummy`.
2. `cur.next.val` is `2 >= 1`, loop does not advance.
3. `dummy.next = new ListNode(1, 2)`.
4. Return `dummy.next` = `[1, 2, 4]`.

**Complexity:**
- **Time:** $O(N)$ — linear scan to find the insertion slot.
- **Space:** $O(1)$ — one new `ListNode` created.

**Edge Cases Checklist:**
- [x] Empty list -> `[x]`
- [x] `x` smaller than all elements -> inserted at front
- [x] `x` larger than all elements -> inserted at tail

**Follow-Up Variations:**
- *Insert into a sorted circular list:* Covered in [Note 05, Problem 1](./05-doubly-and-circular-lists.md#problem-1-insert-into-a-sorted-circular-singly-linked-list-easy--pattern-circular-traversal--boundary-check).

**Also Solve:** [Note 03, Problem 2: Insertion Sort on a Linked List](./03-merge-and-sort-lists.md#problem-2-insertion-sort-on-a-linked-list-medium--pattern-sorted-prefix--pointer-insertion)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Remove Duplicates from Sorted List (Keep Unique Only) (`Medium` | Pattern: `Dummy Head + Lookahead Skip`)

> **See also:** LeetCode 82 (Remove Duplicates from Sorted List II)

**Statement:**  
Given the `head` of a sorted singly linked list, delete all nodes that have duplicate values, leaving only values that appeared **strictly once** in the original list. Return the resulting sorted list.

**Examples:**
- **Example 1:** `head = [1, 2, 3, 3, 4, 4, 5]` -> `[1, 2, 5]` (*Explanation: `3` and `4` appear multiple times, so all of their nodes are removed.*)
- **Example 2:** `head = [1, 1, 1, 2, 3]` -> `[2, 3]` (*Explanation: All `1`s are removed, changing the head to `2`.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Unlike keeping one copy of each duplicate, here we must erase the *entire* run whenever `cur.val == cur.next.val`.
2. **Data structure:** `dummy` node + `prev` pointer sitting strictly before the current run.
3. **Algorithm sketch:** If `prev.next` and `prev.next.next` share the same value, advance `cur` past all nodes with that value and set `prev.next = cur`. Otherwise advance `prev`.

</details>

**Approach:**  
Because duplicates are adjacent in a sorted list, we inspect `cur = prev.next`. If `cur.next != null && cur.val == cur.next.val`, we record `dupVal = cur.val` and skip every node with `cur.val == dupVal`, linking `prev.next = cur` without advancing `prev` (since the new `prev.next` might itself start another duplicate run). Only when `cur` is unique do we advance `prev = prev.next`.

```java
// dsa/linkedlists/Note00Test.java — deleteDuplicatesKeepUnique
public static ListNode deleteDuplicatesKeepUnique(ListNode head) {
    ListNode dummy = new ListNode(0, head);
    ListNode prev = dummy;
    while (prev.next != null) {
        ListNode cur = prev.next;
        if (cur.next != null && cur.val == cur.next.val) {
            int dupVal = cur.val;
            while (cur != null && cur.val == dupVal) {
                cur = cur.next;
            }
            prev.next = cur;
        } else {
            prev = prev.next;
        }
    }
    return dummy.next;
}
```

**Dry Run:**  
Input `head = [1, 1, 2, 3, 3]`:
1. `prev = dummy`, `cur = 1`: `1 == 1` -> skip all `1`s, `cur = 2`, `dummy.next = 2`.
2. `prev = dummy`, `cur = 2`: `2 != 3` -> `prev = 2`.
3. `prev = 2`, `cur = 3`: `3 == 3` -> skip all `3`s, `cur = null`, `2.next = null`.
4. `prev.next == null`, return `[2]`.

**Complexity:**
- **Time:** $O(N)$ — `cur` only moves forward across the list.
- **Space:** $O(1)$ — constant extra pointers.

**Edge Cases Checklist:**
- [x] Empty list -> `null`
- [x] Duplicate run at the very beginning -> `dummy.next` updated cleanly
- [x] All elements duplicated (`[1, 1, 2, 2]`) -> `null`

**Follow-Up Variations:**
- *Unsorted list, keep first occurrence:* Covered in [Note 05, Problem 2](./05-doubly-and-circular-lists.md#problem-2-remove-duplicates-from-an-unsorted-doubly-linked-list-medium--pattern-dll-unlink--hashset) using a `HashSet`.

**Also Solve:** [Problem 1: Remove All Occurrences](#problem-1-remove-all-occurrences-of-target-easy--pattern-dummy-head--single-pass)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Add Two Numbers (Least-Significant Digit First) (`Medium` | Pattern: `Dummy Head + Carry Simulation`)

> **See also:** LeetCode 2 (Add Two Numbers)

**Statement:**  
Two non-empty singly linked lists represent two non-negative integers. The digits are stored in **reverse order** (the head node holds the ones digit, the next holds the tens digit, and so on), with each node containing a single digit `0..9`. Add the two integers and return the sum as a linked list in the same reverse-digit format.

**Examples:**
- **Example 1:** `l1 = [2, 4, 3], l2 = [5, 6, 4]` -> `[7, 0, 8]` (*Explanation: $342 + 465 = 807$.*)
- **Example 2:** `l1 = [9, 9, 9], l2 = [1]` -> `[0, 0, 0, 1]` (*Explanation: $999 + 1 = 1000$.*)

**Constraints:**
- $1 \le |l_1|, |l_2| \le 10^5$
- $0 \le \text{node.val} \le 9$, no leading zeros except the number `0` itself

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Lists can have up to $10^5$ digits, so converting to `long` or `BigInteger` is slow or overflows.
2. **Data structure:** `dummy` + `tail` pointer to build the output digit by digit.
3. **Algorithm sketch:** Loop while `l1 != null || l2 != null || carry != 0`, summing available digits plus `carry`, appending `sum % 10`, and updating `carry = sum / 10`.

</details>

**Approach:**  
Since digits are ordered least-significant first, we can simulate elementary addition in a single pass. Including `carry != 0` in the `while` condition automatically appends the final carry node (e.g., `999 + 1 = 1000`) without a post-loop `if`.

```java
// dsa/linkedlists/Note00Test.java — addTwoNumbers
public static ListNode addTwoNumbers(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0);
    ListNode tail = dummy;
    int carry = 0;
    while (l1 != null || l2 != null || carry != 0) {
        int sum = carry;
        if (l1 != null) {
            sum += l1.val;
            l1 = l1.next;
        }
        if (l2 != null) {
            sum += l2.val;
            l2 = l2.next;
        }
        tail.next = new ListNode(sum % 10);
        tail = tail.next;
        carry = sum / 10;
    }
    return dummy.next;
}
```

**Dry Run:**  
Input `l1 = [9, 9]`, `l2 = [1]`:
1. `sum = 0 + 9 + 1 = 10` -> append `0`, `carry = 1`, `l1 = [9]`, `l2 = null`.
2. `sum = 1 + 9 + 0 = 10` -> append `0`, `carry = 1`, `l1 = null`.
3. `l1 == null && l2 == null && carry == 1`: `sum = 1` -> append `1`, `carry = 0`.
4. Loop ends, return `[0, 0, 1]`.

**Complexity:**
- **Time:** $O(\max(|l_1|, |l_2|))$ — one step per output digit.
- **Space:** $O(\max(|l_1|, |l_2|))$ — for the newly constructed result list ($O(1)$ auxiliary beyond output).

**Edge Cases Checklist:**
- [x] Lists of unequal lengths
- [x] Cascading carries (`999 + 1`) creating a longer output list
- [x] Both lists `[0]` -> `[0]`

**Follow-Up Variations:**
- *Most-significant digit first:* Reverse both inputs, add, then reverse the result (or use two `ArrayDeque<Integer>` stacks).

**Also Solve:** [Note 01, Problem 1: Reverse a Singly Linked List](./01-reversal-patterns.md#problem-1-reverse-a-singly-linked-list-easy--pattern-three-pointer-iterative-reversal)

**Verified:** Unit tests (`3` cases) + randomized `BigInteger` stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Partition List Around Pivot (`Hard` | Pattern: `Dual Dummy Heads`)

> **See also:** LeetCode 86 (Partition List)

**Statement:**  
Given the `head` of a singly linked list and an integer `x`, rearrange the nodes so that every node with value strictly less than `x` appears before every node with value greater than or equal to `x`. You must preserve the **original relative order** of the nodes in each of the two partitions and do the rearrangement in-place by relinking existing nodes.

**Examples:**
- **Example 1:** `head = [1, 4, 3, 2, 5, 2], x = 3` -> `[1, 2, 2, 4, 3, 5]` (*Explanation: `< 3` nodes `[1, 2, 2]` precede `>= 3` nodes `[4, 3, 5]`.*)
- **Example 2:** `head = [2, 1], x = 2` -> `[1, 2]` (*Explanation: `1 < 2` moves before `2 >= 2`.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{node.val}, x \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Preserving relative order in-place is awkward with swaps, but trivial if we split into two queues/lists and concatenate.
2. **Data structure:** Two dummy heads (`lessDummy`, `geDummy`) and two tail pointers (`lessTail`, `geTail`).
3. **Algorithm sketch:** Detach each node (`cur.next = null`), append to `lessTail` or `geTail`, then link `lessTail.next = geDummy.next`.

</details>

**Approach:**  
We maintain two separate chains: `lessDummy` for nodes `< x` and `geDummy` for nodes `>= x`. Detaching each node (`ListNode next = cur.next; cur.next = null;`) before appending guarantees the final `geTail.next` is `null`—preventing a subtle cycle if the last node of the original list had `val < x`. Finally, `lessTail.next = geDummy.next` stitches the two chains in $O(1)$.

```java
// dsa/linkedlists/Note00Test.java — partitionList
public static ListNode partitionList(ListNode head, int x) {
    ListNode lessDummy = new ListNode(0);
    ListNode geDummy = new ListNode(0);
    ListNode lessTail = lessDummy;
    ListNode geTail = geDummy;
    ListNode cur = head;
    while (cur != null) {
        ListNode next = cur.next;
        cur.next = null;
        if (cur.val < x) {
            lessTail.next = cur;
            lessTail = cur;
        } else {
            geTail.next = cur;
            geTail = cur;
        }
        cur = next;
    }
    lessTail.next = geDummy.next;
    return lessDummy.next;
}
```

**Dry Run:**  
Input `head = [2, 1]`, `x = 2`:
1. `cur = 2` (`>= 2`): `geTail` gets `2`, `ge` = `[2]`.
2. `cur = 1` (`< 2`): `lessTail` gets `1`, `less` = `[1]`.
3. `lessTail.next = geDummy.next` -> `[1, 2]`. Notice `2.next` is `null`, so no cycle!

**Complexity:**
- **Time:** $O(N)$ — single pass relinking nodes.
- **Space:** $O(1)$ — two stack-allocated dummy nodes and four pointers.

**Edge Cases Checklist:**
- [x] Empty list -> `null`
- [x] All nodes `< x` or all nodes `>= x`
- [x] Last node in input `< x` (must not leave a cycle from the `>= x` tail)

**Follow-Up Variations:**
- *Three-way partition (`< x`, `== x`, `> x`):* Use three dummy heads (`less`, `eq`, `gt`); see [Note 03, Problem 3](./03-merge-and-sort-lists.md#problem-3-sort-a-list-of-0s-1s-and-2s-medium--pattern-three-bucket-dummy-heads).

**Also Solve:** [Note 03, Problem 3: Sort a List of 0s, 1s, and 2s](./03-merge-and-sort-lists.md#problem-3-sort-a-list-of-0s-1s-and-2s-medium--pattern-three-bucket-dummy-heads)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Advancing `cur` after deleting `cur.next` | Consecutive target nodes are skipped | Only advance `cur = cur.next` in the `else` branch |
| Forgetting to terminate `geTail.next = null` in partition | Infinite cycle when the last input node moves to the `less` list | Set `cur.next = null` as you detach, or set `geTail.next = null` after the loop |
| Returning `head` instead of `dummy.next` | Deleted/replaced head still appears in output | Always `return dummy.next;` |
| Using `LinkedList.get(i)` in a loop | $O(N^2)$ TLE on $N = 10^5$ | Traverse sequentially with pointers or use `ArrayList`/`ArrayDeque` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does `dummy` have value `0`? Could `0` collide with real node values?</summary>

`dummy.val` is never read—only `dummy.next` is used as an anchor. Any sentinel value works, and `dummy` is discarded when returning `dummy.next`.

</details>

<details>
<summary>2. When should you use `dsa.Toolbox.ListNode` vs `java.util.LinkedList`?</summary>

Interview problems on linked lists give you a custom `ListNode` (`val`, `next`) because they test pointer manipulation and $O(1)$ space relinking. `java.util.LinkedList` encapsulates its nodes privately, so you cannot splice two `LinkedList` instances in $O(1)$ or pass node references directly.

</details>

## 10. Quick Revise Card
- **Recognise:** Head may change, building a new list, or splitting/filtering nodes in-place.
- **Core Template (~10 lines):**
```java
// Dummy-head filter template
ListNode dummy = new ListNode(0, head);
ListNode cur = dummy;
while (cur.next != null) {
    if (cur.next.val == target) cur.next = cur.next.next;
    else cur = cur.next;
}
return dummy.next;
```
- **Complexity:** Time $O(N)$ | Space $O(1)$
- **Three Pitfalls:** (1) Advancing `cur` after deletion (2) Returning `head` instead of `dummy.next` (3) Leaving stale `next` pointers that form cycles when splitting.
- **60-Second Spoken Recap:** "A dummy node placed before `head` gives every real node a non-null predecessor, collapsing head deletions, empty-list edge cases, and tail appends into one loop. When splitting a list into two or more buckets, use one dummy per bucket and detach `cur.next = null` before appending so the final tail never points back into another bucket."
- **Flashcards:**
  - **Q1:** What does `dummy.next` represent at the end of a mutation? **A1:** The new `head` of the list (or `null` if empty).
  - **Q2:** Why not advance `cur` right after `cur.next = cur.next.next`? **A2:** The new `cur.next` has not been inspected yet.
  - **Q3:** How do you avoid a special case for the final carry in digit addition? **A3:** Loop with `while (l1 != null || l2 != null || carry != 0)`.
  - **Q4:** Why detach `cur.next = null` when partitioning a list? **A4:** To guarantee the second partition's tail ends at `null` and cannot form a cycle.
  - **Q5:** What is the time complexity of `java.util.LinkedList.get(i)`? **A5:** $O(n)$, because it traverses from the nearer end.

## 11. Further Reading
- [Official Oracle JDK Docs (`LinkedList`)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedList.html)
- [Shared Toolbox (`dsa.Toolbox.ListNode`)](../01-java-toolbox/00-shared-classes.md)

---

**Navigation:** [<- Previous](../08-binary-search/README.md) | [Module Index](./README.md) | [Next ->](./01-reversal-patterns.md)
