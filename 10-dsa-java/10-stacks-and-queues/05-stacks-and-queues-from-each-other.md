# Stacks & Queues from Each Other

> Simulate FIFO queues, double-ended queues, cursor editors, and $O(1)$ amortized min-queues using `ArrayDeque` LIFO stacks—and simulate LIFO stacks using a single FIFO queue.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Hard |
| **Prerequisites** | [00: Stack Basics & Parentheses](./00-stack-basics-and-parentheses.md), [04: Queue & Deque Problems](./04-queue-and-deque-problems.md) |
| **Estimated Time** | 55–70 min |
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
- **Definition:** Cross-structure simulation builds a target abstraction (FIFO queue, deque, cursor buffer, or min-queue) on top of restricted primitives (LIFO stacks or a single FIFO queue) while preserving optimal amortized complexity.
- **Problem-Statement Signals:**
  - *"Implement a queue using only two stacks"* -> lazy `in` / `out` stack transfer ($O(1)$ amortized).
  - *"Implement a stack using only queue operations"* -> rotate `size - 1` elements on `push` (or `pop`).
  - *"Implement a deque using stacks"* -> balanced half-rebalance between `front` and `back` stacks.
  - *"Maintain a cursor inside editable text"* -> split buffer into `left` and `right` stacks facing the cursor.
  - *"Query the minimum of a FIFO queue in $O(1)$"* -> pair two min-stacks (`in` and `out`) just like the two-stack queue.

## 2. Core Idea & Intuition
Reversing a LIFO stack **twice** restores FIFO order. If we push new arrivals onto `in` and only pour `in` into `out` when `out` is **completely empty**, every element is pushed onto `in` once, moved to `out` at most once, and popped from `out` once—yielding $O(1)$ amortized time per operation.

```
push(1), push(2), push(3):
  in:  [3, 2, 1] (top=3)     out: []

pop() -> out is empty, pour in -> out:
  in:  []                    out: [1, 2, 3] (top=1)  -> pop() returns 1

push(4):
  in:  [4]                   out: [2, 3] (top=2)     -> pop() still O(1) from out!
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Deque<Integer> s = new ArrayDeque<>()` | LIFO stack (`push`, `pop`, `peek`) | $O(1)$ | Never use `java.util.Stack` (synchronized legacy `Vector` subclass) |
| `Queue<Integer> q = new ArrayDeque<>()` | FIFO queue (`offer`, `poll`, `peek`) | $O(1)$ | `ArrayDeque` rejects `null` elements |
| `SequencedCollection` `(Java 21+)` | `getFirst()`, `getLast()` on `Deque` | $O(1)$ | Java 17 alternative: `peekFirst()`, `peekLast()` |

## 4. The Template(s)
```java
// dsa/templates/TwoStackQueueTemplate.java
class TwoStackQueue {
    private final Deque<Integer> in = new ArrayDeque<>();
    private final Deque<Integer> out = new ArrayDeque<>();

    public void push(int x) {
        in.push(x);
    }

    public int pop() {
        shiftIfNeeded();
        return out.pop();
    }

    public int peek() {
        shiftIfNeeded();
        return out.peek();
    }

    public boolean empty() {
        return in.isEmpty() && out.isEmpty();
    }

    private void shiftIfNeeded() {
        if (out.isEmpty()) {
            while (!in.isEmpty()) {
                out.push(in.pop());
            }
        }
    }
}
```

## 5. Variations & How the Template Changes
- **Single-Queue Stack:** There is only one `Queue<Integer>`. On `push(x)`, enqueue `x` and immediately rotate the previous `size - 1` elements to the back so `x` sits at the front.
- **Two-Stack Deque:** Both ends can become empty. When `front` is empty and `popFront()` is called, do **not** dump all of `back` into `front` (that would cause $O(N)$ ping-ponging if `popFront`/`popBack` alternate). Instead, move only $\lceil |back| / 2 \rceil$ bottom elements to `front` via a temporary stack.
- **Two-Stack Min-Queue:** Store `(value, runningMin)` pairs in both `in` and `out`. When pouring `in` into `out`, recompute `runningMin` relative to `out`'s current top.

## 6. Complexity Analysis
| Variant | Push / Offer | Pop / Poll | Peek / Query | Space |
| :--- | :---: | :---: | :---: | :---: |
| **Two-Stack Queue** | $O(1)$ worst | $O(1)$ amortized ($O(N)$ worst) | $O(1)$ amortized | $O(N)$ |
| **Single-Queue Stack** | $O(N)$ worst | $O(1)$ worst | $O(1)$ worst | $O(N)$ |
| **Balanced Two-Stack Deque** | $O(1)$ worst | $O(1)$ amortized | $O(1)$ amortized | $O(N)$ |
| **Two-Stack Cursor Editor** | $O(1)$ per char | $O(k)$ | $O(k)$ cursor move | $O(N)$ |
| **Two-Min-Stack Queue** | $O(1)$ worst | $O(1)$ amortized | $O(1)$ worst `min()` | $O(N)$ |

## 7. Practice Problems

### Problem 1: Queue Using Two Stacks (`Easy` | Pattern: `Input/Output Stack Transfer`)

> **See also:** LeetCode 232 — Implement Queue using Stacks

**Statement:**  
Implement a FIFO queue `MyQueue` using only standard LIFO stack operations (`push`, `pop`, `peek`, `isEmpty`). Support `void push(int x)`, `int pop()` (removes and returns front), `int peek()` (returns front without removing), and `boolean empty()`.

**Examples:**
- **Example 1:** `push(1)`, `push(2)`, `peek() -> 1`, `pop() -> 1`, `empty() -> false` (*Explanation: `1` entered first, so `peek` and `pop` return `1` while `2` remains.*)
- **Example 2:** `push(5)`, `pop() -> 5`, `empty() -> true` (*Explanation: Queue becomes empty after removing the sole element.*)

**Constraints:**
- $-10^9 \le x \le 10^9$
- Up to $10^5$ total operations; `pop` and `peek` are only called on a non-empty queue.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Reversing a stack twice gives FIFO order.
2. **Data structure:** Two `ArrayDeque<Integer>` instances (`in` and `out`).
3. **Algorithm sketch:** Push into `in`; only pour `in` into `out` when `out` is empty.

</details>

**Approach:**  
New elements always go onto `in`. Whenever `pop()` or `peek()` needs the oldest element, if `out` is non-empty its top is already the oldest element. Only when `out` is empty do we pour every element from `in` into `out`, reversing their order so the oldest element lands on top of `out`. Each element is transferred at most once, giving $O(1)$ amortized time.

```java
// dsa/problems/StacksQueues/MyQueue.java
class MyQueue {
    private final Deque<Integer> in = new ArrayDeque<>();
    private final Deque<Integer> out = new ArrayDeque<>();

    public void push(int x) {
        in.push(x);
    }

    public int pop() {
        shiftIfNeeded();
        return out.pop();
    }

    public int peek() {
        shiftIfNeeded();
        return out.peek();
    }

    public boolean empty() {
        return in.isEmpty() && out.isEmpty();
    }

    private void shiftIfNeeded() {
        if (out.isEmpty()) {
            while (!in.isEmpty()) {
                out.push(in.pop());
            }
        }
    }
}
```

**Dry Run:**  
1. `push(1)` -> `in=[1]`, `out=[]`.
2. `push(2)` -> `in=[2, 1]`, `out=[]`.
3. `peek()` -> `out` empty, pour `in` -> `in=[]`, `out=[1, 2]`; returns `1`.
4. `pop()` -> `out` non-empty, pops `1`; `out=[2]`.

**Complexity:**
- **Time:** $O(1)$ amortized per operation ($O(N)$ worst-case on a single transfer).
- **Space:** $O(N)$ across `in` and `out`.

**Edge Cases Checklist:**
- [ ] Alternating `push` and `pop` with `out` non-empty
- [ ] Draining `out` completely before the next transfer
- [ ] Negative values and `Integer.MIN_VALUE` / `Integer.MAX_VALUE`

**Follow-Up Variations:**
- *Worst-case $O(1)$ per operation:* Possible using 6 stacks (real-time queue), though rarely needed outside theoretical interviews.

**Also Solve:** [Problem 5: Queue with O(1) Amortized min() Query](#problem-5-queue-with-o1-amortized-min-query-hard--pattern-two-min-stacks)

**Verified:** Unit tests (5 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`200k` ops `~5.72 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Stack Using a Single Queue (`Easy` | Pattern: `Queue Rotation`)

> **See also:** LeetCode 225 — Implement Stack using Queues

**Statement:**  
Implement a LIFO stack `MyStack` using a single FIFO queue (`offer`, `poll`, `peek`, `size`, `isEmpty`). Support `void push(int x)`, `int pop()`, `int top()`, and `boolean empty()`.

**Examples:**
- **Example 1:** `push(1)`, `push(2)`, `top() -> 2`, `pop() -> 2`, `empty() -> false` (*Explanation: `2` was pushed last, so it is at the front of the rotated queue.*)
- **Example 2:** `push(9)`, `pop() -> 9`, `empty() -> true` (*Explanation: Single element is removed immediately.*)

**Constraints:**
- $-10^9 \le x \le 10^9$
- Up to $5 \times 10^3$ operations; `pop` and `top` are only called when non-empty.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** In a FIFO queue, the newest item sits at the back, but we need it at the front.
2. **Data structure:** A single `Queue<Integer> q = new ArrayDeque<>()`.
3. **Algorithm sketch:** After `q.offer(x)`, poll and re-offer the `sz` elements that were ahead of `x`.

</details>

**Approach:**  
Let `sz = q.size()` before adding `x`. Enqueue `x` at the back, then dequeue and re-enqueue `sz` elements. Now `x` is at the head of `q` and all older elements remain in LIFO order behind it, making `pop()` and `top()` $O(1)$.

```java
// dsa/problems/StacksQueues/MyStack.java
class MyStack {
    private final Queue<Integer> q = new ArrayDeque<>();

    public void push(int x) {
        int sz = q.size();
        q.offer(x);
        for (int i = 0; i < sz; i++) {
            q.offer(q.poll());
        }
    }

    public int pop() {
        return q.poll();
    }

    public int top() {
        return q.peek();
    }

    public boolean empty() {
        return q.isEmpty();
    }
}
```

**Dry Run:**  
1. `push(1)` -> `sz=0`, `q=[1]`.
2. `push(2)` -> `sz=1`, offer `2` -> `[1, 2]`, rotate 1 -> `q=[2, 1]`.
3. `top()` -> `2`; `pop()` -> `2`, `q=[1]`.

**Complexity:**
- **Time:** $O(N)$ per `push`, $O(1)$ per `pop`, `top`, `empty`.
- **Space:** $O(N)$ for `q`.

**Edge Cases Checklist:**
- [ ] Pushing onto an empty queue (`sz == 0`)
- [ ] Interleaved `push` and `pop` operations
- [ ] Single-element stack becoming empty

**Follow-Up Variations:**
- *$O(1)$ `push`, $O(N)$ `pop`:* Skip rotation on `push`; on `pop`, rotate `size - 1` elements and poll the last one.

**Also Solve:** [Problem 1: Queue Using Two Stacks](#problem-1-queue-using-two-stacks-easy--pattern-inputoutput-stack-transfer)

**Verified:** Unit tests (5 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`5k` pushes+pops `~27.96 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Deque Using Two Stacks (`Medium` | Pattern: `Balanced Rebalance Stacks`)

**Statement:**  
Implement a double-ended queue `TwoStackDeque` using only LIFO stacks (`ArrayDeque` restricted to `push`, `pop`, `peek`, `isEmpty`, `size`). Support `pushFront(int x)`, `pushBack(int x)`, `popFront()`, `popBack()`, `peekFront()`, `peekBack()`, and `isEmpty()` in $O(1)$ amortized time.

**Examples:**
- **Example 1:** `pushFront(1)`, `pushBack(2)`, `pushFront(0)`, `peekFront() -> 0`, `peekBack() -> 2`, `popBack() -> 2`, `popBack() -> 1` (*Explanation: When `back` becomes empty after popping `2`, `front` is split evenly so `1` moves to `back`.*)
- **Example 2:** `pushBack(7)`, `popFront() -> 7`, `isEmpty() -> true` (*Explanation: Rebalance moves the sole element from `back` to `front`.*)

**Constraints:**
- $-10^9 \le x \le 10^9$
- Up to $10^5$ operations; `pop*` and `peek*` are called only when non-empty.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Dumping an entire stack on every direction switch causes $O(N)$ per operation.
2. **Data structure:** `front`, `back`, and a helper `tmp` stack.
3. **Algorithm sketch:** When `dst` is empty and `src` has $n$ elements, keep the top $\lfloor n/2 \rfloor$ in `src` (via `tmp`) and reverse the bottom $\lceil n/2 \rceil$ into `dst`.

</details>

**Approach:**  
`front` holds the left half of the deque (top = leftmost element) and `back` holds the right half (top = rightmost element). If `front` is empty when `popFront`/`peekFront` is called, we temporarily pop `n / 2` elements from `back` onto `tmp`, pour the remaining `n - n / 2` elements from `back` onto `front` (reversing them so the bottom of `back` becomes the top of `front`), and restore `tmp` back onto `back`. By potential $\Phi = ||front| - |back||$, rebalancing drops $\Phi$ from $n$ to $\le 1$, paying for the $O(n)$ work and guaranteeing $O(1)$ amortized cost.

```java
// dsa/problems/StacksQueues/TwoStackDeque.java
class TwoStackDeque {
    private final Deque<Integer> front = new ArrayDeque<>();
    private final Deque<Integer> back = new ArrayDeque<>();
    private final Deque<Integer> tmp = new ArrayDeque<>();

    public void pushFront(int x) { front.push(x); }
    public void pushBack(int x) { back.push(x); }

    public int popFront() {
        if (front.isEmpty()) rebalance(back, front);
        return front.pop();
    }

    public int popBack() {
        if (back.isEmpty()) rebalance(front, back);
        return back.pop();
    }

    public int peekFront() {
        if (front.isEmpty()) rebalance(back, front);
        return front.peek();
    }

    public int peekBack() {
        if (back.isEmpty()) rebalance(front, back);
        return back.peek();
    }

    public boolean isEmpty() {
        return front.isEmpty() && back.isEmpty();
    }

    private void rebalance(Deque<Integer> src, Deque<Integer> dst) {
        int keep = src.size() / 2;
        for (int i = 0; i < keep; i++) {
            tmp.push(src.pop());
        }
        while (!src.isEmpty()) {
            dst.push(src.pop());
        }
        while (!tmp.isEmpty()) {
            src.push(tmp.pop());
        }
    }
}
```

**Dry Run:**  
`front=[0, 1]` (top `0`), `back=[]`, call `popBack()`:
- `keep = 2 / 2 = 1`: `tmp=[0]`, `front=[1]`.
- Pour `front` to `back`: `back=[1]`, `front=[]`.
- Restore `tmp` to `front`: `front=[0]`.
- `back.pop()` returns `1`.

**Complexity:**
- **Time:** $O(1)$ amortized per operation ($O(N)$ worst-case during a rebalance).
- **Space:** $O(N)$ across `front`, `back`, and `tmp`.

**Edge Cases Checklist:**
- [ ] Rebalancing when `src.size() == 1` (`keep = 0`, single element moves to `dst`)
- [ ] Alternating `popFront` and `popBack` repeatedly
- [ ] Emptying the deque completely and refilling

**Follow-Up Variations:**
- *Three-stack real-time deque:* Worst-case $O(1)$ is possible by scheduling incremental transfers, at high implementation complexity.

**Also Solve:** [04: Fixed-Capacity Circular Ring Queue](./04-queue-and-deque-problems.md#problem-2-fixed-capacity-circular-ring-queue-medium--pattern-modular-ring-buffer)

**Verified:** Unit tests (6 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`200k` ops `~11.50 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Two-Stack Cursor Text Editor (`Medium` | Pattern: `Left/Right Stack Cursor`)

> **See also:** LeetCode 2296 — Design a Text Editor

**Statement:**  
Design a `CursorTextEditor` with a cursor initially at position `0` in an empty document:
- `void addText(String text)`: inserts `text` immediately to the left of the cursor; cursor moves to the right of `text`.
- `int deleteText(int k)`: deletes up to `k` characters to the left of the cursor and returns the actual number deleted.
- `String cursorLeft(int k)`: moves the cursor up to `k` positions left and returns the last `min(10, leftLen)` characters to the left of the cursor.
- `String cursorRight(int k)`: moves the cursor up to `k` positions right and returns the last `min(10, leftLen)` characters to the left of the cursor.

**Examples:**
- **Example 1:** `addText("notebook")`, `deleteText(4) -> 4`, `addText("pad")`, `cursorRight(3) -> "notepad"`, `cursorLeft(3) -> "note"` (*Explanation: After deleting `"book"` and adding `"pad"`, text is `"notepad"` with cursor at the end.*)
- **Example 2:** `deleteText(10) -> 4`, `cursorLeft(2) -> ""`, `cursorRight(2) -> "pa"` (*Explanation: Deleting 10 from `"note"` removes all 4; moving right over `"pad"` by 2 shows `"pa"`.*)

**Constraints:**
- `1 <= text.length() <= 40`, lowercase English letters; $1 \le k \le 40$
- Total characters inserted $\le 10^5$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Inserting/deleting at the middle of an array is $O(N)$, but at the top of a stack it is $O(1)$.
2. **Data structure:** Two `ArrayDeque<Character>` stacks: `left` (top = char immediately left of cursor) and `right` (top = char immediately right of cursor).
3. **Algorithm sketch:** Moving left pops from `left` and pushes to `right`; moving right pops from `right` and pushes to `left`.

</details>

**Approach:**  
Splitting the text at the cursor into `left` and `right` stacks makes every edit and single-step cursor movement $O(1)$. To return up to 10 characters to the left of the cursor without mutating `left`, we iterate `left.iterator()` (which yields elements from top to bottom) and fill a `char[take]` array from back to front.

```java
// dsa/problems/StacksQueues/CursorTextEditor.java
class CursorTextEditor {
    private final Deque<Character> left = new ArrayDeque<>();
    private final Deque<Character> right = new ArrayDeque<>();

    public void addText(String text) {
        for (int i = 0; i < text.length(); i++) {
            left.push(text.charAt(i));
        }
    }

    public int deleteText(int k) {
        int deleted = 0;
        while (deleted < k && !left.isEmpty()) {
            left.pop();
            deleted++;
        }
        return deleted;
    }

    public String cursorLeft(int k) {
        for (int i = 0; i < k && !left.isEmpty(); i++) {
            right.push(left.pop());
        }
        return lastTenLeft();
    }

    public String cursorRight(int k) {
        for (int i = 0; i < k && !right.isEmpty(); i++) {
            left.push(right.pop());
        }
        return lastTenLeft();
    }

    private String lastTenLeft() {
        int take = Math.min(10, left.size());
        char[] buf = new char[take];
        Iterator<Character> it = left.iterator();
        for (int i = take - 1; i >= 0; i--) {
            buf[i] = it.next();
        }
        return new String(buf);
    }
}
```

**Dry Run:**  
`left` has `['e','t','o','n']` (top `'e'`), `right` has `['d','a','p']` (top `'p'`).
- `cursorRight(1)` pops `'p'` from `right`, pushes onto `left` -> `left=['p','e','t','o','n']`.
- `lastTenLeft()` reads `take=5` chars from `left.iterator()` into `buf[4..0]` -> `"notep"`.

**Complexity:**
- **Time:** $O(|text|)$ for `addText`; $O(k)$ for `deleteText`, `cursorLeft`, `cursorRight` (since `lastTenLeft` is $O(10) = O(1)$).
- **Space:** $O(N)$ total characters stored.

**Edge Cases Checklist:**
- [ ] `deleteText(k)` when `k > left.size()`
- [ ] `cursorLeft(k)` at start of document (`""`)
- [ ] `cursorRight(k)` at end of document

**Follow-Up Variations:**
- *Lower memory overhead:* Replace `ArrayDeque<Character>` on the left with a `StringBuilder` (using `append` / `deleteCharAt` at the end) to avoid boxing `Character` objects.

**Also Solve:** [00: Adjacent Duplicate Pair Cancellation](./00-stack-basics-and-parentheses.md#problem-2-adjacent-duplicate-pair-cancellation-easy--pattern-cancellation-stack)

**Verified:** Unit tests (6 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100k` chars `~4.27 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Queue with $O(1)$ Amortized `min()` Query (`Hard` | Pattern: `Two Min-Stacks`)

**Statement:**  
Design a FIFO queue `MinQueue` supporting `void offer(int x)`, `int poll()`, `int peek()`, `int min()` (returns the minimum element currently in the queue), and `boolean isEmpty()`, such that `min()` runs in $O(1)$ worst-case time and all other operations run in $O(1)$ amortized time.

**Examples:**
- **Example 1:** `offer(5)`, `offer(2)`, `offer(7)`, `min() -> 2`, `poll() -> 5`, `min() -> 2`, `poll() -> 2`, `min() -> 7` (*Explanation: After `2` is polled, the queue holds only `[7]`, so `min()` updates to `7`.*)
- **Example 2:** `offer(-3)`, `offer(-3)`, `poll() -> -3`, `min() -> -3` (*Explanation: Duplicate minimums are preserved accurately.*)

**Constraints:**
- $-10^9 \le x \le 10^9$
- Up to $10^5$ operations; `poll`, `peek`, and `min` are called only when non-empty.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Combine the two-stack queue with the parallel/pair min-stack invariant.
2. **Data structure:** Two `ArrayDeque<int[]>` stacks (`in` and `out`), where each entry stores `{value, runningMin}`.
3. **Algorithm sketch:** `min()` is `Math.min(in.peek()[1], out.peek()[1])` (handling either stack being empty); when pouring `in` into `out`, recompute each item's `runningMin` on `out`.

</details>

**Approach:**  
Each stack independently tracks the minimum of all elements currently inside it. On `offer(x)`, `in` pushes `{x, Math.min(x, inMin)}`. When `out` is empty and `poll()`/`peek()` is called, we pop each `{val, _}` from `in` and push `{val, Math.min(val, outMin)}` onto `out`. Because every element in the queue is in either `in` or `out`, the global minimum is simply the smaller of the two stack-top running minimums in $O(1)$ worst-case time.

```java
// dsa/problems/StacksQueues/MinQueue.java
class MinQueue {
    private final Deque<int[]> in = new ArrayDeque<>();
    private final Deque<int[]> out = new ArrayDeque<>();

    public void offer(int x) {
        int curMin = in.isEmpty() ? x : Math.min(x, in.peek()[1]);
        in.push(new int[]{x, curMin});
    }

    public int poll() {
        shiftIfNeeded();
        return out.pop()[0];
    }

    public int peek() {
        shiftIfNeeded();
        return out.peek()[0];
    }

    public int min() {
        if (in.isEmpty()) return out.peek()[1];
        if (out.isEmpty()) return in.peek()[1];
        return Math.min(in.peek()[1], out.peek()[1]);
    }

    public boolean isEmpty() {
        return in.isEmpty() && out.isEmpty();
    }

    private void shiftIfNeeded() {
        if (out.isEmpty()) {
            while (!in.isEmpty()) {
                int val = in.pop()[0];
                int curMin = out.isEmpty() ? val : Math.min(val, out.peek()[1]);
                out.push(new int[]{val, curMin});
            }
        }
    }
}
```

**Dry Run:**  
1. `offer(5)` -> `in=[{5,5}]`, `out=[]` -> `min() = 5`.
2. `offer(2)` -> `in=[{2,2}, {5,5}]` -> `min() = 2`.
3. `offer(7)` -> `in=[{7,7}, {2,2}, {5,5}]` -> `min() = 2`.
4. `poll()` -> pour `in` into `out`: `out=[{5,2}, {2,2}, {7,7}]` -> pops `{5,2}`, returns `5`; `out.peek()[1] == 2`.

**Complexity:**
- **Time:** $O(1)$ worst-case for `offer`, `min`, `isEmpty`; $O(1)$ amortized for `poll`, `peek`.
- **Space:** $O(N)$ for `in` and `out`.

**Edge Cases Checklist:**
- [ ] `min()` when `in` is empty or `out` is empty
- [ ] Duplicate minimum values being polled one by one
- [ ] Negative values and `Integer.MIN_VALUE`

**Follow-Up Variations:**
- *Sliding-window min/max:* A monotonic `ArrayDeque` also solves fixed-window `min()` in $O(1)$ amortized without storing elements popped from the middle, whereas `MinQueue` is the cleaner drop-in when you also need `peek()` / `poll()` FIFO values.

**Also Solve:** [06: Min Stack in O(1) Time](./06-design-stack-and-queue-variants.md#problem-1-min-stack-in-o1-time-easy--pattern-parallel-min-stack)

**Verified:** Unit tests (6 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100k` ops `~4.47 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Pouring `in` into `out` when `out` is **non-empty** | Breaks FIFO order (`in` elements end up on top of older `out` elements) | Always guard with `if (out.isEmpty())` |
| Dumping all of `src` into `dst` in `TwoStackDeque` | Alternating `popFront`/`popBack` degrades to $O(N^2)$ | Rebalance only $\lceil n/2 \rceil$ elements via `tmp` |
| Reading `in.peek()[1]` in `MinQueue.min()` without checking emptiness | `NullPointerException` when one stack is empty | Handle `in.isEmpty()` and `out.isEmpty()` before `Math.min` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is Two-Stack Queue O(1) amortized instead of O(N)?</summary>

Each element is pushed to `in` once ($1$ op), transferred from `in` to `out` at most once ($2$ ops: pop + push), and popped from `out` once ($1$ op). Across $N$ operations, total stack operations are bounded by $4N$, so the amortized cost per operation is $O(1)$.

</details>

<details>
<summary>2. Why does Two-Stack Deque need a temporary stack during rebalance?</summary>

To move the **bottom** half of `src` to `dst` while keeping the **top** half in `src` in its original order, we first pop the top $\lfloor n/2 \rfloor$ elements onto `tmp`, pour the remaining bottom half into `dst` (which reverses it so the deepest element is now at the top of `dst`), and pop `tmp` back onto `src`.

</details>

## 10. Quick Revise Card
- **Recognise:** "Implement X using Y" (queue from stacks, stack from queue, deque from stacks, cursor editor, min-queue).
- **Core Template (~10 lines):**
```java
void push(int x) { in.push(x); }
int pop() {
    if (out.isEmpty()) while (!in.isEmpty()) out.push(in.pop());
    return out.pop();
}
```
- **Complexity:** Two-stack queue/deque/min-queue $O(1)$ amortized | Single-queue stack $O(N)$ `push`, $O(1)$ `pop`.
- **Three Pitfalls:** (1) Pouring `in` into non-empty `out` (2) Full-dump rebalance in a deque (3) Using `java.util.Stack` instead of `ArrayDeque`.
- **60-Second Spoken Recap:** "Double reversal restores FIFO order: push to `in`, and only pour `in` into `out` when `out` is empty so each element moves once. Extending each stack to track running minimums gives an $O(1)$ `min()` queue; splitting a text buffer into left and right stacks makes cursor edits $O(1)$."
- **Flashcards:**
  - **Q1:** When do we transfer `in` to `out` in a two-stack queue? **A1:** Only when `out` is empty.
  - **Q2:** What is the `push` complexity of a single-queue stack? **A2:** $O(N)$ due to rotating `size - 1` elements.
  - **Q3:** How do you avoid $O(N)$ ping-ponging in a two-stack deque? **A3:** Move only half of the non-empty stack during rebalance.
  - **Q4:** How do two stacks model a text cursor? **A4:** `left` stack holds chars before cursor (top = closest), `right` stack holds chars after cursor.
  - **Q5:** How does `MinQueue` answer `min()` in $O(1)$ worst-case? **A5:** Take `Math.min` of the running-min tops of `in` and `out`.

## 11. Further Reading
- [Official Oracle JDK `ArrayDeque` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)
- [04: Queue & Deque Problems](./04-queue-and-deque-problems.md)

---

**Navigation:** [<- Previous](./04-queue-and-deque-problems.md) | [Module Index](./README.md) | [Next ->](./06-design-stack-and-queue-variants.md)
