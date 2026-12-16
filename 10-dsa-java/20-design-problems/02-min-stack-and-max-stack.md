# Min Stack & Max Stack

> Augment LIFO stacks and FIFO queues with monotonic state, lazy propagation arrays, or a `TreeMap`-indexed doubly linked list so extreme-value queries run in $O(1)$ or $O(\log N)$ time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Easy to Hard |
| **Prerequisites** | [Module 10: Stacks & Queues](../10-stacks-and-queues/README.md), [Module 09: Linked Lists](../09-linked-lists/README.md) |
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
- **Definition:** Augmented stack and queue structures that support `getMin()` / `getMax()` (or `popMax()` / range increments) alongside standard `push` / `pop` / `enqueue` / `dequeue`.
- **Problem-Statement Signals:**
  - *"Design a stack supporting `push`, `pop`, `top`, and `getMin` in $O(1)$ time"* -> prefix-min state stored per stack frame.
  - *"Achieve $O(1)$ extra space"* -> encode `val - min` as a `long` difference on a single stack.
  - *"Increment the bottom $k$ elements in $O(1)$"* -> lazy difference array propagated downward on `pop`.
  - *"Support `popMax()` in addition to `pop()`"* -> requires arbitrary-position removal, pointing to Doubly Linked List + `TreeMap`.

## 2. Core Idea & Intuition
A stack only adds and removes at **one end** (the top). Because elements below the top never change while above them elements come and go, **each stack frame's prefix minimum (or maximum) is immutable** until that frame is popped.

```
Push: 5, 1, 3, -2
Frame:  [val: 5, min: 5] -> [val: 1, min: 1] -> [val: 3, min: 1] -> [val: -2, min: -2]
Pop -2: top is now [val: 3, min: 1] -> getMin() immediately returns 1!
```

When we need **FIFO queue** min/max (`MinMaxQueue`), we simulate a queue using two augmented stacks (`in` and `out`). When `out` is empty, reversing `in` into `out` recomputes suffix mins/maxes in $O(1)$ **amortized** time per element.

When we need **`popMax()`** (removing an element from the *middle* of the stack), prefix invariants break because an arbitrary element disappears. Pairing a **doubly linked list** (preserving stack order with $O(1)$ unlink) with a **`TreeMap<Integer, Deque<Node>>`** (finding the topmost maximum in $O(\log N)$) solves it cleanly.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `ArrayDeque<int[]>` | Stack of `{val, min}` pairs | $O(1)$ | Never use legacy synchronized `java.util.Stack` |
| `ArrayDeque<Long>` | Difference-encoded $O(1)$ space stack | $O(1)$ | Must use `long` for `val - min` to avoid 32-bit `int` overflow |
| `TreeMap<Integer, Deque<Node>>` | Ordered value buckets for `MaxStack` | $O(\log N)$ | `lastEntry()` gives max; `Deque.removeLast()` gets topmost copy |
| `PriorityQueue<Node>` | Alternative for `MaxStack` with lazy deletion | $O(\log N)$ amortized | `PQ.remove(obj)` is $O(N)$—use lazy `deleted` flags if using a heap |

## 4. The Template(s)
```java
// dsa/templates/MinStackTemplate.java
import java.util.ArrayDeque;
import java.util.Deque;

public class MinStackTemplate {
    // Each frame stores {value, minSoFar}
    private final Deque<int[]> stack = new ArrayDeque<>();

    public void push(int val) {
        int curMin = stack.isEmpty() ? val : Math.min(val, stack.peek()[1]);
        stack.push(new int[]{val, curMin});
    }

    public void pop() {
        stack.pop();
    }

    public int top() {
        return stack.peek()[0];
    }

    public int getMin() {
        return stack.peek()[1];
    }
}
```

## 5. Variations & How the Template Changes
- **$O(1)$ Auxiliary Space:** Replace `Deque<int[]>` with `Deque<Long> diffs` and `long min`. Push `(long) val - min`. Negative entries act as markers indicating `min` was updated at that push, allowing `pop()` to restore the previous `min = min - d`.
- **Lazy Bottom-$k$ Increment:** Maintain fixed arrays `vals[]` and `inc[]`. `increment(k, val)` adds `val` only to `inc[min(k, size) - 1]`. On `pop()`, add `inc[idx]` to the popped value and carry `inc[idx]` down to `inc[idx - 1]`.
- **Two-Stack MinMax Queue:** Use `in` and `out` stacks where each stores `{val, minSoFar, maxSoFar}`. Querying `getMin()`/`getMax()` takes the `Math.min`/`Math.max` of both stack tops.
- **Arbitrary `popMax()`:** Replace the stack with a doubly linked list + `TreeMap<Integer, Deque<Node>>` so any node can be unlinked in $O(1)$ once located via the `TreeMap` in $O(\log N)$.

## 6. Complexity Analysis
| Structure | `push` / `enqueue` | `pop` / `dequeue` | `getMin` / `peekMax` | `popMax` | Space |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Paired MinStack** | $O(1)$ | $O(1)$ | $O(1)$ | — | $O(N)$ |
| **Diff-Encoded MinStack** | $O(1)$ | $O(1)$ | $O(1)$ | — | $O(1)$ aux |
| **LazyIncStack** | $O(1)$ | $O(1)$ | — | — | $O(\text{maxSize})$ |
| **Two-Stack MinMaxQueue** | $O(1)$ | $O(1)$ amortized | $O(1)$ | — | $O(N)$ |
| **DLL + `TreeMap` MaxStack** | $O(\log N)$ | $O(\log N)$ | $O(\log N)$ | $O(\log N)$ | $O(N)$ |

## 7. Practice Problems

### Problem 1: Min Stack with $O(1)$ Query (`Easy` | Pattern: `Paired Value-Min Stack`)

> **See also:** LeetCode 155 (Min Stack)

**Statement:**  
Design a stack `MinStack` supporting `push(int val)`, `pop()`, `top()`, and `getMin()`, where every operation runs in $O(1)$ worst-case time.

**Examples:**
- **Example 1:** `push(-2)`, `push(0)`, `push(-3)` -> `getMin() = -3`; `pop()` -> `top() = 0`, `getMin() = -2`.

**Constraints:**
- $-2^{31} \le \text{val} \le 2^{31} - 1$; `pop`, `top`, and `getMin` are only called on non-empty stacks; up to $3 \cdot 10^4$ calls.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Stack elements below the top never change until exposed.
2. **Data structure:** `ArrayDeque<int[]>` storing `{val, minSoFar}`.
3. **Algorithm sketch:** On `push(val)`, compute `curMin = stack.isEmpty() ? val : Math.min(val, stack.peek()[1])`.

</details>

**Approach:**  
Storing `{val, curMin}` in each frame of an `ArrayDeque<int[]>` guarantees that `stack.peek()[1]` is always the exact minimum of all elements currently in the stack. Unlike `java.util.Stack`, `ArrayDeque` is unsynchronized and backed by a resizable circular array.

```java
// dsa/problems/Design/MinStack.java
// Uses MinStackTemplate from Section 4
public class MinStack extends MinStackTemplate {}
```
*(See [Section 4](#4-the-templates) for the complete `MinStackTemplate` implementation.)*

**Dry Run:**  
1. `push(-2)` -> `stack: [{-2, -2}]`.
2. `push(0)` -> `stack: [{0, -2}, {-2, -2}]`.
3. `push(-3)` -> `stack: [{-3, -3}, {0, -2}, {-2, -2}]` -> `getMin() = -3`.
4. `pop()` -> removes `{-3, -3}`; `top() = 0`, `getMin() = -2`.

**Complexity:**
- **Time:** $O(1)$ per operation.
- **Space:** $O(N)$ for $N$ pushed elements.

**Edge Cases Checklist:**
- [ ] `Integer.MIN_VALUE` and `Integer.MAX_VALUE` handled without overflow
- [ ] Duplicate minimums: popping one copy leaves the earlier `{val, curMin}` intact

**Follow-Up Variations:**
- *O(1) auxiliary space:* Encode differences in a single `Deque<Long>` (see Problem 2).

**Also Solve:** [Problem 2: $O(1)$ Auxiliary-Space Min Stack](#problem-2-o1-auxiliary-space-min-stack-easy--pattern-long-encoded-difference-stack)

**Verified:** Unit tests (12 assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~8 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 2: $O(1)$ Auxiliary-Space Min Stack (`Easy` | Pattern: `Long-Encoded Difference Stack`)

> **See also:** Space-optimized variant of LeetCode 155 (Min Stack)

**Statement:**  
Implement `SpaceOptMinStack` supporting `push(int val)`, `pop()`, `top()`, and `getMin()` in $O(1)$ time using **only a single stack of primitives/longs and one `min` variable** ($O(1)$ auxiliary space beyond storing the stack itself). Your solution must handle `Integer.MIN_VALUE` and `Integer.MAX_VALUE` without overflow.

**Examples:**
- **Example 1:** `push(Integer.MAX_VALUE)`, `push(Integer.MIN_VALUE)` -> `getMin() = Integer.MIN_VALUE`, `top() = Integer.MIN_VALUE`; `pop()` -> `top() = Integer.MAX_VALUE`, `getMin() = Integer.MAX_VALUE`.

**Constraints:**
- Full 32-bit signed `int` range $[-2^{31}, 2^{31} - 1]$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Instead of storing both `val` and `oldMin`, store `d = (long) val - oldMin`.
2. **Data structure:** `Deque<Long> diffs` + `long min`.
3. **Algorithm sketch:** When `val < oldMin`, `d < 0` and `min` becomes `val`. On `pop()`, if `d < 0`, restore `oldMin = min - d`.

</details>

**Approach:**  
Let `min` be the current minimum as a `long`. When pushing `val`:
- If empty, push `0L` and set `min = val`.
- Otherwise, push `d = (long) val - min`. If `val < min`, update `min = val`.

Notice that `d < 0` **if and only if** `val` strictly improved `min`!
- In `top()`: if `d < 0`, the pushed value *was* the new `min`, so return `(int) min`; else return `(int) (min + d)`.
- In `pop()`: if `d < 0`, `d = newMin - oldMin`, so `oldMin = min - d`.

Using `long` prevents overflow when computing `Integer.MAX_VALUE - Integer.MIN_VALUE`.

```java
// dsa/problems/Design/SpaceOptMinStack.java
import java.util.ArrayDeque;
import java.util.Deque;

public class SpaceOptMinStack {
    private final Deque<Long> diffs = new ArrayDeque<>();
    private long min;

    public void push(int val) {
        if (diffs.isEmpty()) {
            diffs.push(0L);
            min = val;
        } else {
            long d = (long) val - min;
            diffs.push(d);
            if (val < min) {
                min = val;
            }
        }
    }

    public void pop() {
        long d = diffs.pop();
        if (d < 0) {
            min = min - d;
        }
    }

    public int top() {
        long d = diffs.peek();
        return d < 0 ? (int) min : (int) (min + d);
    }

    public int getMin() {
        return (int) min;
    }
}
```

**Dry Run:**  
1. `push(-2)`: `diffs=[0]`, `min=-2`.
2. `push(0)`: `d = 0 - (-2) = 2`, `diffs=[2, 0]`, `min=-2`.
3. `push(-3)`: `d = -3 - (-2) = -1 < 0`, `diffs=[-1, 2, 0]`, `min=-3`.
4. `top()`: `d=-1 < 0` -> returns `-3`.
5. `pop()`: `d=-1 < 0` -> `min = -3 - (-1) = -2`. `diffs=[2, 0]`, `top() = -2 + 2 = 0`.

**Complexity:**
- **Time:** $O(1)$ per operation.
- **Space:** $O(1)$ auxiliary overhead beyond the $N$ encoded stack entries.

**Edge Cases Checklist:**
- [ ] `push(Integer.MIN_VALUE)` followed by `push(Integer.MAX_VALUE)` -> `d = 2^32 - 1` fits in `long`
- [ ] Duplicate minimums (`val == min`): `d = 0` is non-negative, so `pop()` leaves `min` unchanged

**Follow-Up Variations:**
- *O(1)-space Max Stack:* Push `(long) val - max`; `d > 0` signals a new maximum, and `pop()` restores `max = max - d` when `d > 0`.

**Also Solve:** [Problem 1: Min Stack with $O(1)$ Query](#problem-1-min-stack-with-o1-query-easy--pattern-paired-value-min-stack)

**Verified:** Unit tests (12 assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~3 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Stack with $O(1)$ Bottom-$k$ Lazy Increment (`Medium` | Pattern: `Lazy Bottom-k Increment Array`)

> **See also:** LeetCode 1381 (Design a Stack With Increment Operation)

**Statement:**  
Design `LazyIncStack(int maxSize)` supporting:
- `void push(int x)`: Push `x` onto the top if current size `< maxSize`; otherwise ignore.
- `int pop()`: Pop and return the top element, or `-1` if empty.
- `void increment(int k, int val)`: Add `val` to the bottom `k` elements of the stack (or all elements if `size < k`).

All three operations must run in $O(1)$ worst-case time.

**Examples:**
- **Example 1:** `maxSize = 3`: `push(1)`, `push(2)`, `pop() -> 2`, `push(2)`, `push(3)`, `push(4)` (ignored), `increment(5, 100)`, `increment(2, 100)` -> `pop() -> 103`, `pop() -> 202`, `pop() -> 201`, `pop() -> -1`.

**Constraints:**
- $1 \le \text{maxSize} \le 10^5$, $0 \le k, \text{val} \le 10^4$, up to $10^5$ calls.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Updating $k$ elements eagerly takes $O(k)$; defer the work until `pop()`.
2. **Data structure:** `int[] vals` and `int[] inc` of length `maxSize`.
3. **Algorithm sketch:** Record `+val` at `inc[Math.min(k, size) - 1]`. When popping `idx`, pass `inc[idx]` down to `inc[idx - 1]`.

</details>

**Approach:**  
Maintain a lazy delta array `inc[0..maxSize-1]` where `inc[i]` means "add `inc[i]` to all elements at indices `0..i`." On `increment(k, val)`, we only touch a single index `idx = Math.min(k, size) - 1`. On `pop()` at `idx = --size`, we add `inc[idx]` to `vals[idx]`, propagate `inc[idx]` down to `inc[idx - 1]` (if `idx > 0`), and reset `inc[idx] = 0`.

```java
// dsa/problems/Design/LazyIncStack.java
public class LazyIncStack {
    private final int[] vals;
    private final int[] inc;
    private int size;

    public LazyIncStack(int maxSize) {
        this.vals = new int[maxSize];
        this.inc = new int[maxSize];
    }

    public void push(int x) {
        if (size < vals.length) {
            vals[size++] = x;
        }
    }

    public int pop() {
        if (size == 0) return -1;
        int idx = --size;
        int res = vals[idx] + inc[idx];
        if (idx > 0) {
            inc[idx - 1] += inc[idx];
        }
        inc[idx] = 0;
        return res;
    }

    public void increment(int k, int val) {
        if (size == 0 || k <= 0) return;
        int idx = Math.min(k, size) - 1;
        inc[idx] += val;
    }
}
```

**Dry Run:**  
After `push(1), push(2), push(3)`: `vals=[1,2,3], inc=[0,0,0], size=3`.
1. `increment(5, 100)` -> `idx = min(5,3)-1 = 2` -> `inc=[0,0,100]`.
2. `increment(2, 100)` -> `idx = min(2,3)-1 = 1` -> `inc=[0,100,100]`.
3. `pop()` at `idx=2` -> `res = 3 + 100 = 103`, `inc[1] += 100` (`inc[1]=200`), `inc[2]=0`.
4. `pop()` at `idx=1` -> `res = 2 + 200 = 202`, `inc[0] += 200`, `inc[1]=0`.
5. `pop()` at `idx=0` -> `res = 1 + 200 = 201`.

**Complexity:**
- **Time:** $O(1)$ worst-case for `push`, `pop`, and `increment`.
- **Space:** $O(\text{maxSize})$.

**Edge Cases Checklist:**
- [ ] `increment(k, val)` when `size == 0` or `k == 0`: guard prevents negative index `idx = -1`
- [ ] Always reset `inc[idx] = 0` on `pop()` so future `push()` at `idx` does not inherit stale increments

**Follow-Up Variations:**
- *Large values:* Use `long[] inc` if cumulative increments can exceed `Integer.MAX_VALUE`.

**Also Solve:** [Problem 4: FIFO Queue with $O(1)$ Amortized Min & Max](#problem-4-fifo-queue-with-o1-amortized-min--max-medium--pattern-two-stack-amortized-o1-queue)

**Verified:** Unit tests (6 assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 4: FIFO Queue with $O(1)$ Amortized Min & Max (`Medium` | Pattern: `Two-Stack Amortized $O(1)$ Queue`)

> **See also:** Classic two-stack queue augmentation (used in $O(N)$ sliding-window min/max)

**Statement:**  
Design a FIFO queue `MinMaxQueue` supporting `enqueue(int val)`, `dequeue()`, `getMin()`, and `getMax()`, where every operation runs in **$O(1)$ amortized time**.

**Examples:**
- **Example 1:** `enqueue(5)`, `enqueue(1)`, `enqueue(8)` -> `getMin() = 1`, `getMax() = 8`; `dequeue() -> 5`, `getMin() = 1`; `dequeue() -> 1`, `getMin() = 8`.

**Constraints:**
- `dequeue`, `getMin`, and `getMax` are only called when the queue is non-empty; up to $10^5$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We already know how to do $O(1)$ min/max on a **stack** (Problem 1).
2. **Data structure:** Two augmented stacks `in` and `out`, each storing `{val, minSoFar, maxSoFar}`.
3. **Algorithm sketch:** Push onto `in`. When `dequeue()` needs an element and `out` is empty, pour all elements from `in` to `out` (recomputing `out`'s running min/max).

</details>

**Approach:**  
Each element enters `in` once and is transferred to `out` at most once before being dequeued, giving $O(1)$ amortized time per operation. At any moment, the queue's contents are the union of `in` and `out`, so `getMin()` is `min(in.min, out.min)` and `getMax()` is `max(in.max, out.max)`.

```java
// dsa/problems/Design/MinMaxQueue.java
import java.util.ArrayDeque;
import java.util.Deque;

public class MinMaxQueue {
    private final Deque<int[]> in = new ArrayDeque<>();
    private final Deque<int[]> out = new ArrayDeque<>();

    public void enqueue(int val) {
        int min = in.isEmpty() ? val : Math.min(val, in.peek()[1]);
        int max = in.isEmpty() ? val : Math.max(val, in.peek()[2]);
        in.push(new int[]{val, min, max});
    }

    public int dequeue() {
        shiftIfEmpty();
        return out.pop()[0];
    }

    public int getMin() {
        if (in.isEmpty()) return out.peek()[1];
        if (out.isEmpty()) return in.peek()[1];
        return Math.min(in.peek()[1], out.peek()[1]);
    }

    public int getMax() {
        if (in.isEmpty()) return out.peek()[2];
        if (out.isEmpty()) return in.peek()[2];
        return Math.max(in.peek()[2], out.peek()[2]);
    }

    private void shiftIfEmpty() {
        if (out.isEmpty()) {
            while (!in.isEmpty()) {
                int val = in.pop()[0];
                int min = out.isEmpty() ? val : Math.min(val, out.peek()[1]);
                int max = out.isEmpty() ? val : Math.max(val, out.peek()[2]);
                out.push(new int[]{val, min, max});
            }
        }
    }
}
```

**Dry Run:**  
1. `enqueue(5), enqueue(1), enqueue(8)` -> `in: [{8,1,8}, {1,1,5}, {5,5,5}]`, `out: []`.
2. `getMin() = 1`, `getMax() = 8`.
3. `dequeue()` -> `out` is empty, pours `in` into `out`: `out: [{5,1,8}, {1,1,8}, {8,8,8}]`. Pops `5`.
4. `dequeue()` -> pops `1` from `out`; new `out.peek()` is `{8,8,8}`, so `getMin()` is now `8`.

**Complexity:**
- **Time:** $O(1)$ amortized for `enqueue` and `dequeue` (each element is moved at most twice); $O(1)$ worst-case for `getMin` and `getMax`.
- **Space:** $O(N)$ for $N$ live elements.

**Edge Cases Checklist:**
- [ ] `getMin()` / `getMax()` when either `in` or `out` is empty
- [ ] `shiftIfEmpty()` must only run when `out.isEmpty()` (otherwise FIFO order is corrupted)

**Follow-Up Variations:**
- *Sliding-window min/max:* Combine with a fixed window size by dequeuing whenever `size > k`.

**Also Solve:** [Problem 1: Min Stack with $O(1)$ Query](#problem-1-min-stack-with-o1-query-easy--pattern-paired-value-min-stack)

**Verified:** Unit tests (6 assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~5 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Max Stack with $O(\log N)$ `popMax` (`Hard` | Pattern: `Doubly Linked List + TreeMap`)

> **See also:** LeetCode 716 (Max Stack)

**Statement:**  
Design `MaxStack` supporting:
- `void push(int x)`: Push `x` onto the stack.
- `int pop()`: Remove and return the top element.
- `int top()`: Return the top element without removing it.
- `int peekMax()`: Return the maximum element in the stack.
- `int popMax()`: Remove and return the maximum element; if multiple copies of the maximum exist, remove the **topmost** (most recently pushed) one.

All operations must run in $O(\log N)$ time or better.

**Examples:**
- **Example 1:** `push(5)`, `push(1)`, `push(5)` -> `top() = 5`, `popMax() = 5` (removes the second `5`), `top() = 1`, `peekMax() = 5`, `pop() = 1`, `top() = 5`.

**Constraints:**
- $-10^7 \le x \le 10^7$, up to $10^5$ calls; `pop`, `top`, `peekMax`, `popMax` are only called on non-empty stacks.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `popMax()` removes from the middle of the stack, breaking prefix-max invariants.
2. **Data structure:** Doubly linked list of `Node(val)` + `TreeMap<Integer, Deque<Node>>`.
3. **Algorithm sketch:** `Deque<Node>` per value stores nodes in push order, so `bucket.removeLast()` always picks the topmost copy in $O(1)$, and `unlink(target)` removes it from the DLL in $O(1)$.

</details>

**Approach:**  
A doubly linked list between dummy `head` and `tail` preserves exact stack order (`tail.prev` is always `top`), while `TreeMap<Integer, Deque<Node>>` maps each distinct value to a `Deque` of its `Node` references in push order.
- `push(x)`: append `Node(x)` before `tail` ($O(1)$) and `addLast` to `map.get(x)` ($O(\log N)$).
- `pop()`: unlink `tail.prev` ($O(1)$) and `removeLast` from its `TreeMap` bucket ($O(\log N)$).
- `popMax()`: take `map.lastKey()`, `removeLast` from its `Deque` (getting the topmost occurrence), delete the key from `map` if the bucket empties, and unlink that `Node` from the DLL ($O(\log N)$).

```java
// dsa/problems/Design/MaxStack.java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.TreeMap;

public class MaxStack {
    private static final class Node {
        final int val;
        Node prev, next;
        Node(int val) { this.val = val; }
    }

    private final Node head = new Node(0);
    private final Node tail = new Node(0);
    private final TreeMap<Integer, Deque<Node>> map = new TreeMap<>();

    public MaxStack() {
        head.next = tail;
        tail.prev = head;
    }

    public void push(int x) {
        Node node = new Node(x);
        addLast(node);
        map.computeIfAbsent(x, k -> new ArrayDeque<>()).addLast(node);
    }

    public int pop() {
        Node last = tail.prev;
        unlink(last);
        Deque<Node> bucket = map.get(last.val);
        bucket.removeLast();
        if (bucket.isEmpty()) {
            map.remove(last.val);
        }
        return last.val;
    }

    public int top() {
        return tail.prev.val;
    }

    public int peekMax() {
        return map.lastKey();
    }

    public int popMax() {
        int max = map.lastKey();
        Deque<Node> bucket = map.get(max);
        Node target = bucket.removeLast();
        if (bucket.isEmpty()) {
            map.remove(max);
        }
        unlink(target);
        return max;
    }

    private void addLast(Node node) {
        node.prev = tail.prev;
        node.next = tail;
        tail.prev.next = node;
        tail.prev = node;
    }

    private void unlink(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
        node.prev = null;
        node.next = null;
    }
}
```

**Dry Run:**  
1. `push(5), push(1), push(5)` -> DLL: `head <-> 5a <-> 1 <-> 5b <-> tail`. `map = {1:[1], 5:[5a, 5b]}`.
2. `popMax()` -> `lastKey() = 5`, `bucket.removeLast()` pops `5b`, `unlink(5b)` -> DLL: `head <-> 5a <-> 1 <-> tail`.
3. `top()` -> `tail.prev.val = 1`.
4. `peekMax()` -> `map.lastKey() = 5`.

**Complexity:**
- **Time:** $O(1)$ for `top()`; $O(\log N)$ for `push`, `pop`, `peekMax`, and `popMax`.
- **Space:** $O(N)$ for $N$ live nodes.

**Edge Cases Checklist:**
- [ ] Duplicate max values: `removeLast()` on `Deque` guarantees the *topmost* copy is popped
- [ ] Deleting empty buckets from `TreeMap` so `lastKey()` never sees an empty `Deque`

**Follow-Up Variations:**
- *Lazy-deletion Heap + Stack:* Push `(val, id)` to both a stack and a max-heap, marking popped IDs in a `Set<Integer>` and skipping deleted entries lazily.

**Also Solve:** [01: LFU Cache (Problem 1: Frequency-Tracked Key Min/Max Store)](./01-lfu-cache.md#problem-1-frequency-tracked-key-minmax-store-easy--pattern-frequency-map--sorted-buckets)

**Verified:** Unit tests (6 assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~25 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `int` for `val - min` in diff-encoded MinStack | Overflow on `Integer.MAX_VALUE - Integer.MIN_VALUE` | Use `long` for `diffs` and `min` |
| Using `java.util.Stack` | Unnecessary synchronization overhead & legacy `Vector` heritage | Always use `ArrayDeque` |
| Pouring `in` into `out` when `out` is non-empty | FIFO order is scrambled | Only pour `in` into `out` when `out.isEmpty()` |
| Forgetting `inc[idx] = 0` on `pop()` in `LazyIncStack` | Subsequent pushes inherit old lazy increments | Always clear `inc[idx] = 0` after propagating |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is Two-Stack MinMaxQueue O(1) amortized instead of O(1) worst-case?</summary>

A single `dequeue()` that finds `out` empty will pour all $k$ elements from `in` to `out` in $O(k)$ worst-case time. However, each element is pushed to `in` once, moved to `out` at most once, and popped from `out` once—at most 3 stack operations per element across its lifetime, yielding $O(1)$ amortized time.

</details>

<details>
<summary>2. Can MaxStack support popMax() in O(1) worst-case time?</summary>

No—if `push`, `pop`, and `popMax` all ran in $O(1)$ worst-case time, you could sort $N$ numbers in $O(N)$ time by pushing all $N$ elements and calling `popMax()` $N$ times, violating the $\Omega(N \log N)$ comparison-sorting lower bound.

</details>

## 10. Quick Revise Card
- **Recognise:** "$O(1)$ min/max on stack/queue", "bottom-$k$ increment", or "$O(\log N)$ `popMax`".
- **Core Template (~10 lines):**
```java
// Paired MinStack
private final Deque<int[]> stack = new ArrayDeque<>();
public void push(int val) {
    int curMin = stack.isEmpty() ? val : Math.min(val, stack.peek()[1]);
    stack.push(new int[]{val, curMin});
}
public int getMin() { return stack.peek()[1]; }
```
- **Complexity:** $O(1)$ for MinStack/LazyIncStack/MinMaxQueue; $O(\log N)$ for `MaxStack`.
- **Three Pitfalls:** (1) `int` overflow in diff-encoded stack (2) forgetting `inc[idx] = 0` (3) pouring `in` into non-empty `out`.
- **60-Second Spoken Recap:** "Stack prefix minimums never change until popped, so storing `{val, minSoFar}` per frame gives $O(1)$ `getMin`. To save space, store `long` differences `val - min`. For a FIFO queue, pair two min/max stacks (`in` and `out`). For `popMax()`, pair a doubly linked list with a `TreeMap<Integer, Deque<Node>>`."
- **Flashcards:**
  - **Q1:** Why does `SpaceOptMinStack` use `long`? **A1:** `val - min` can overflow 32-bit `int`.
  - **Q2:** How do you restore `min` in `SpaceOptMinStack.pop()` when `d < 0`? **A2:** `min = min - d`.
  - **Q3:** Where does `LazyIncStack.increment(k, val)` write? **A3:** `inc[Math.min(k, size) - 1] += val`.
  - **Q4:** How does `MaxStack.popMax()` pick the topmost copy of `max`? **A4:** `bucket.removeLast()` from `TreeMap.lastEntry()`.
  - **Q5:** Why can't `MaxStack` be $O(1)$ for all ops? **A5:** Comparison-sorting lower bound $\Omega(N \log N)$.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)
- [Module 10: Stacks & Queues](../10-stacks-and-queues/README.md)

---

**Navigation:** [<- Previous](./01-lfu-cache.md) | [Module Index](./README.md) | [Next ->](./03-iterator-design.md)
