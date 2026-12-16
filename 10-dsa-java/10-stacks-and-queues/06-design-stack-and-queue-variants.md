# Design Stack & Queue Variants

> Augment `ArrayDeque` with parallel extrema stacks, lazy offset arrays, frequency buckets, `TreeMap` + doubly-linked lists, and `TreeSet` index sets for $O(1)$ and $O(\log N)$ custom stack APIs.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [00: Stack Basics & Parentheses](./00-stack-basics-and-parentheses.md), [05: Stacks & Queues from Each Other](./05-stacks-and-queues-from-each-other.md) |
| **Estimated Time** | 65–80 min |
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
- **Definition:** Augmented stack/queue designs combine LIFO/FIFO discipline with secondary metadata—parallel extrema stacks, lazy propagation offsets, frequency buckets, or balanced BSTs (`TreeMap`/`TreeSet`)—to support non-standard queries (`getMin`, `increment`, `popMax`, `popAtStack`) without linear scans.
- **Problem-Statement Signals:**
  - *"$O(1)$ `getMin` / `getMax` alongside `push` and `pop`"* -> parallel extrema stack.
  - *"Add `val` to the bottom `k` elements in $O(1)$"* -> lazy `inc[]` offset propagated downward on `pop`.
  - *"Pop the most frequent element, breaking ties by recency"* -> `freq` map + `buckets[freq]` stacks.
  - *"Pop the maximum element from anywhere in the stack"* -> custom doubly-linked list + `TreeMap<Integer, Deque<Node>>`.
  - *"Push to leftmost non-full stack, pop from rightmost non-empty"* -> `List<Deque<Integer>>` + `TreeSet<Integer>` of available indices.

## 2. Core Idea & Intuition
A plain stack only knows about its **top**. To answer queries about the **entire** stack (minimum, maximum, frequency, or bottom-$k$ offset) in $O(1)$ or $O(\log N)$:
- **Invariant piggybacking (`MinStack`, `CustomStack`):** Store state that only changes at the top (`mins` stack) or lazily defer updates at boundary indices (`inc[k - 1]`) and pass the debt down when popping.
- **Cross-indexed structures (`MaxStack`, `DinnerPlates`):** When an operation can remove from the **middle** (`popMax`, `popAtStack`), pair a sequential structure (custom DLL or `ArrayList` of stacks) with an ordered map/set (`TreeMap` / `TreeSet`) so both positional and value/index lookups stay $O(\log N)$ or $O(1)$.

```
Lazy Bottom-K Increment (CustomStack):
  vals = [10, 20, 30],  inc = [0, 0, 0],  size = 3
  increment(2, +5) -> inc[1] += 5  => inc = [0, 5, 0]
  pop() at idx=2 -> returns 30 + 0 = 30
  pop() at idx=1 -> returns 20 + 5 = 25, carries inc[1]=5 down to inc[0] += 5
  pop() at idx=0 -> returns 10 + 5 = 15
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Deque<Integer> s = new ArrayDeque<>()` | Primary and auxiliary stacks | $O(1)$ | Unbox `int` before `==` comparison (`removed == mins.peek()`) |
| `TreeMap<Integer, Deque<Node>>` | Ordered value-to-nodes index for `MaxStack` | $O(\log N)$ | `lastKey()` throws `NoSuchElementException` if empty |
| `TreeSet<Integer>` | Ordered set of non-full stack indices | $O(\log S)$ | Remove trailing empty stack indices when trimming |
| `HashMap<Integer, Deque<Integer>>` | Frequency-bucketed stacks (`FreqStack`) | $O(1)$ | Decrement `maxFreq` when the top bucket empties |

## 4. The Template(s)
```java
// dsa/templates/ParallelMinStackTemplate.java
class MinStack {
    private final Deque<Integer> values = new ArrayDeque<>();
    private final Deque<Integer> mins = new ArrayDeque<>();

    public void push(int val) {
        values.push(val);
        if (mins.isEmpty() || val <= mins.peek()) {
            mins.push(val);
        }
    }

    public void pop() {
        int removed = values.pop();
        if (removed == mins.peek()) {
            mins.pop();
        }
    }

    public int top() {
        return values.peek();
    }

    public int getMin() {
        return mins.peek();
    }
}
```

## 5. Variations & How the Template Changes
- **Single-Stack Difference Encoding:** Store `val - min` on a single `Deque<Long>` to save space, but requires `long` arithmetic to avoid overflow when `val` and `min` span `Integer.MIN_VALUE..Integer.MAX_VALUE`. The parallel `mins` stack is cleaner and overflow-free.
- **Max Stack (`popMax`):** A parallel max-stack cannot remove an arbitrary middle element in $O(1)$ when `popMax` is called, so we upgrade to a doubly-linked list + `TreeMap<Integer, Deque<Node>>`.
- **Frequency Stack (`FreqStack`):** Replace value ordering with frequency buckets `Map<Integer, Deque<Integer>>` so `pop()` is $O(1)$ instead of $O(\log N)$.

## 6. Complexity Analysis
| Design | `push` | `pop` | Special Query | Space |
| :--- | :---: | :---: | :---: | :---: |
| **Parallel MinStack** | $O(1)$ | $O(1)$ | `getMin()`: $O(1)$ | $O(N)$ |
| **Lazy Increment Stack** | $O(1)$ | $O(1)$ | `increment(k, val)`: $O(1)$ | $O(N)$ |
| **FreqStack** | $O(1)$ | $O(1)$ | — | $O(N)$ |
| **DLL + `TreeMap` MaxStack** | $O(\log N)$ | $O(\log N)$ | `peekMax()`: $O(\log N)$, `popMax()`: $O(\log N)$ | $O(N)$ |
| **DinnerPlates** | $O(\log S)$ | $O(\log S)$ amortized | `popAtStack(i)`: $O(\log S)$ | $O(N)$ |

## 7. Practice Problems

### Problem 1: Min Stack in $O(1)$ Time (`Easy` | Pattern: `Parallel Min Stack`)

> **See also:** LeetCode 155 — Min Stack

**Statement:**  
Design a stack `MinStack` supporting `void push(int val)`, `void pop()`, `int top()`, and `int getMin()`, where every operation runs in $O(1)$ worst-case time.

**Examples:**
- **Example 1:** `push(-2)`, `push(0)`, `push(-3)`, `getMin() -> -3`, `pop()`, `top() -> 0`, `getMin() -> -2` (*Explanation: Popping `-3` also removes it from the auxiliary min stack, exposing `-2`.*)
- **Example 2:** `push(4)`, `push(4)`, `pop()`, `getMin() -> 4` (*Explanation: Using `<=` when pushing onto `mins` ensures duplicate minimums are retained.*)

**Constraints:**
- $-2^{31} \le \text{val} \le 2^{31} - 1$
- Up to $10^5$ operations; `pop`, `top`, and `getMin` are called only when non-empty.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** The minimum only changes when a new minimum is pushed or the current minimum is popped.
2. **Data structure:** Two `ArrayDeque<Integer>` stacks: `values` and `mins`.
3. **Algorithm sketch:** Push onto `mins` whenever `val <= mins.peek()`. On `pop()`, if the popped `int` equals `mins.peek()`, pop `mins` too.

</details>

**Approach:**  
Maintain `values` for all elements and `mins` for non-increasing prefixes of minimums. Because `val <= mins.peek()` records duplicate minimums, popping one copy of the minimum leaves the earlier copy intact on `mins`. Crucially, unbox `int removed = values.pop()` before comparing `removed == mins.peek()` so Java compares primitive `int` values rather than `Integer` object references.

```java
// dsa/problems/StacksQueues/MinStack.java
class MinStack {
    private final Deque<Integer> values = new ArrayDeque<>();
    private final Deque<Integer> mins = new ArrayDeque<>();

    public void push(int val) {
        values.push(val);
        if (mins.isEmpty() || val <= mins.peek()) {
            mins.push(val);
        }
    }

    public void pop() {
        int removed = values.pop();
        if (removed == mins.peek()) {
            mins.pop();
        }
    }

    public int top() {
        return values.peek();
    }

    public int getMin() {
        return mins.peek();
    }
}
```

**Dry Run:**  
1. `push(5)` -> `values=[5]`, `mins=[5]`.
2. `push(3)` -> `values=[3, 5]`, `mins=[3, 5]`.
3. `push(3)` -> `3 <= 3`, `values=[3, 3, 5]`, `mins=[3, 3, 5]`.
4. `pop()` -> `removed=3 == 3`, `values=[3, 5]`, `mins=[3, 5]`; `getMin()` still returns `3`.

**Complexity:**
- **Time:** $O(1)$ worst-case for all four operations.
- **Space:** $O(N)$ across `values` and `mins`.

**Edge Cases Checklist:**
- [ ] Duplicate minimum values pushed consecutively
- [ ] `Integer.MIN_VALUE` and `Integer.MAX_VALUE` (no `Integer == Integer` reference bug)
- [ ] Strictly decreasing vs strictly increasing push sequences

**Follow-Up Variations:**
- *Track both min and max:* Add a third `maxs` stack with `val >= maxs.peek()`.

**Also Solve:** [05: Queue with O(1) Amortized min() Query](./05-stacks-and-queues-from-each-other.md#problem-5-queue-with-o1-amortized-min-query-hard--pattern-two-min-stacks)

**Verified:** Unit tests (5 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`200k` ops `~4.09 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Stack with $O(1)$ Bottom-$K$ Increment (`Medium` | Pattern: `Lazy Offset Array Stack`)

> **See also:** LeetCode 1381 — Design a Stack With Increment Operation

**Statement:**  
Design a bounded stack `CustomStack(int maxSize)` supporting:
- `void push(int x)`: pushes `x` if the stack has fewer than `maxSize` elements (otherwise does nothing).
- `int pop()`: pops and returns the top element, or `-1` if empty.
- `void increment(int k, int val)`: adds `val` to the bottom `k` elements (or all elements if fewer than `k` exist).
All operations must run in $O(1)$ time.

**Examples:**
- **Example 1:** `CustomStack(3)`, `push(1)`, `push(2)`, `pop() -> 2`, `push(2)`, `push(3)`, `push(4)`, `increment(5, 100)`, `increment(2, 100)`, `pop() -> 103`, `pop() -> 202`, `pop() -> 201`, `pop() -> -1` (*Explanation: `4` is ignored at capacity 3; `increment(5, 100)` adds 100 to all 3, and `increment(2, 100)` adds 100 more to the bottom 2.*)

**Constraints:**
- $1 \le \text{maxSize} \le 1000$, $0 \le x, \text{val} \le 1000$, $1 \le k \le 1000$
- Up to $10^5$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** You only need the incremented value of an element when it is popped.
2. **Data structure:** Fixed arrays `int[] vals` and `int[] inc` of length `maxSize`, plus `int size`.
3. **Algorithm sketch:** Record `+val` at `inc[Math.min(k, size) - 1]`; on `pop()`, add `inc[idx]` to `vals[idx]` and carry `inc[idx]` down to `inc[idx - 1]`.

</details>

**Approach:**  
`inc[i]` represents a lazy delta to be added to all elements at indices `0..i`. When `increment(k, val)` runs, we only update `inc[Math.min(k, size) - 1] += val` in $O(1)$. When `pop()` removes index `idx = --size`, we return `vals[idx] + inc[idx]`, add `inc[idx]` to `inc[idx - 1]` (if `idx > 0`) so deeper elements still receive it, and reset `inc[idx] = 0`.

```java
// dsa/problems/StacksQueues/CustomStack.java
class CustomStack {
    private final int[] vals;
    private final int[] inc;
    private int size;

    public CustomStack(int maxSize) {
        this.vals = new int[maxSize];
        this.inc = new int[maxSize];
        this.size = 0;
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
        int idx = Math.min(k, size) - 1;
        if (idx >= 0) {
            inc[idx] += val;
        }
    }
}
```

**Dry Run:**  
1. Stack `[1, 2, 3]` (`size=3`), `inc=[0, 0, 0]`.
2. `increment(5, 100)` -> `idx = min(5,3)-1 = 2` -> `inc=[0, 0, 100]`.
3. `increment(2, 100)` -> `idx = min(2,3)-1 = 1` -> `inc=[0, 100, 100]`.
4. `pop()` (`idx=2`): `res = 3 + 100 = 103`, `inc[1] += 100` -> `inc=[0, 200, 0]`.

**Complexity:**
- **Time:** $O(1)$ worst-case for `push`, `pop`, and `increment`.
- **Space:** $O(\text{maxSize})$.

**Edge Cases Checklist:**
- [ ] `increment` on an empty stack (`size == 0` -> `idx == -1`)
- [ ] `push` when stack is full (`size == maxSize`)
- [ ] Forgetting to reset `inc[idx] = 0` before a later `push` reuses slot `idx`

**Follow-Up Variations:**
- *Unbounded stack:* Replace fixed arrays with `ArrayList<Integer>` or a dynamic doubling array.

**Also Solve:** [04: Fixed-Capacity Circular Ring Queue](./04-queue-and-deque-problems.md#problem-2-fixed-capacity-circular-ring-queue-medium--pattern-modular-ring-buffer)

**Verified:** Unit tests (8 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100k` ops `~0.88 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Maximum Frequency Stack (`Hard` | Pattern: `Frequency-Bucketed Stacks`)

> **See also:** LeetCode 895 — Maximum Frequency Stack

**Statement:**  
Design a stack-like structure `FreqStack` supporting `void push(int val)` and `int pop()`, where `pop()` removes and returns the most frequent element in the stack. If multiple elements tie for highest frequency, `pop()` returns the one pushed most recently (closest to the top).

**Examples:**
- **Example 1:** `push(5), push(7), push(5), push(7), push(4), push(5)`, `pop() -> 5`, `pop() -> 7`, `pop() -> 5`, `pop() -> 4` (*Explanation: `5` has freq 3; next `7` and `5` tie at freq 2 with `7` pushed more recently at freq 2.*)

**Constraints:**
- $0 \le \text{val} \le 10^9$
- Up to $5 \times 10^4$ `push` and `pop` calls; `pop` is only called when non-empty.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** When `5` appears 3 times, it belongs to frequency levels 1, 2, and 3 simultaneously.
2. **Data structure:** `Map<Integer, Integer> freq`, `Map<Integer, Deque<Integer>> buckets`, and `int maxFreq`.
3. **Algorithm sketch:** On `push(val)`, increment `f = freq[val]`, update `maxFreq`, and push `val` onto `buckets[f]`. On `pop()`, pop from `buckets[maxFreq]`.

</details>

**Approach:**  
Instead of moving `val` between buckets on `push`, keep `val` in **every** bucket `1..freq[val]`. Each bucket is a LIFO `ArrayDeque`, so within the highest frequency `maxFreq`, the top of `buckets.get(maxFreq)` is guaranteed to be the most recently pushed element at that frequency. When `buckets.get(maxFreq)` becomes empty after `pop()`, decrement `maxFreq` by `1`.

```java
// dsa/problems/StacksQueues/FreqStack.java
class FreqStack {
    private final Map<Integer, Integer> freq = new HashMap<>();
    private final Map<Integer, Deque<Integer>> buckets = new HashMap<>();
    private int maxFreq = 0;

    public void push(int val) {
        int f = freq.getOrDefault(val, 0) + 1;
        freq.put(val, f);
        maxFreq = Math.max(maxFreq, f);
        buckets.computeIfAbsent(f, k -> new ArrayDeque<>()).push(val);
    }

    public int pop() {
        Deque<Integer> topBucket = buckets.get(maxFreq);
        int val = topBucket.pop();
        if (topBucket.isEmpty()) {
            buckets.remove(maxFreq);
            maxFreq--;
        }
        int f = freq.get(val) - 1;
        if (f == 0) {
            freq.remove(val);
        } else {
            freq.put(val, f);
        }
        return val;
    }
}
```

**Dry Run:**  
After `[5, 7, 5, 7, 4, 5]`:
- `buckets[1] = [4, 7, 5]`, `buckets[2] = [7, 5]`, `buckets[3] = [5]`, `maxFreq = 3`.
- `pop()` pops `5` from `buckets[3]`, `buckets[3]` empties -> `maxFreq = 2`.
- Next `pop()` pops `7` from `buckets[2]` (since `7` was pushed at freq 2 after `5`).

**Complexity:**
- **Time:** $O(1)$ average (expected) for `push` and `pop`.
- **Space:** $O(N)$ where $N$ is the number of active elements.

**Edge Cases Checklist:**
- [ ] All distinct elements (degenerates to a standard LIFO stack)
- [ ] All identical elements
- [ ] Emptying a bucket and re-pushing the same value later

**Follow-Up Variations:**
- *Remove any specific element:* Requires a doubly-linked list + `HashMap` per bucket (similar to LFU cache).

**Also Solve:** [Problem 4: Max Stack with O(log N) popMax](#problem-4-max-stack-with-olog-n-popmax-hard--pattern-dll--treemap)

**Verified:** Unit tests (4 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100k` ops `~16.65 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Max Stack with $O(\log N)$ `popMax` (`Hard` | Pattern: `DLL + TreeMap`)

> **See also:** LeetCode 716 — Max Stack

**Statement:**  
Design a stack `MaxStack` supporting `push(int x)`, `pop()`, `top()`, `peekMax()` (returns maximum element), and `popMax()` (removes and returns the maximum element; if multiple exist, removes the one closest to the top). Achieve $O(\log N)$ time for `push`, `pop`, `peekMax`, and `popMax`, and $O(1)$ for `top`.

**Examples:**
- **Example 1:** `push(5)`, `push(1)`, `push(5)`, `top() -> 5`, `popMax() -> 5`, `top() -> 1`, `peekMax() -> 5`, `pop() -> 1`, `top() -> 5` (*Explanation: `popMax()` removes the top `5`, leaving `[5, 1]`.*)

**Constraints:**
- $-10^7 \le x \le 10^7$
- Up to $5 \times 10^4$ operations; `pop`, `top`, `peekMax`, `popMax` are called only when non-empty.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `popMax` deletes an arbitrary middle node, which a plain `ArrayDeque` cannot unlink in $O(1)$.
2. **Data structure:** A custom doubly-linked list (`head` / `tail` sentinels) for stack order + `TreeMap<Integer, Deque<Node>>` for value lookup.
3. **Algorithm sketch:** Append new nodes to `tail.prev` and `map.get(x).addLast(node)`. On `popMax()`, unlink `map.lastEntry().getValue().pollLast()` from the DLL.

</details>

**Approach:**  
A doubly-linked list preserves exact insertion order so `top()` is `tail.prev.val` in $O(1)$ and any node can be unlinked in $O(1)$. Pairing it with `TreeMap<Integer, Deque<Node>>` lets us locate the maximum key in $O(\log N)$ and get its most recently pushed `Node` via `pollLast()` in $O(1)$. When the `Deque<Node>` for a key becomes empty, remove the key from `TreeMap`.

```java
// dsa/problems/StacksQueues/MaxStack.java
class MaxStack {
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
        appendToTail(node);
        map.computeIfAbsent(x, k -> new ArrayDeque<>()).addLast(node);
    }

    public int pop() {
        Node node = tail.prev;
        unlink(node);
        Deque<Node> dq = map.get(node.val);
        dq.pollLast();
        if (dq.isEmpty()) map.remove(node.val);
        return node.val;
    }

    public int top() {
        return tail.prev.val;
    }

    public int peekMax() {
        return map.lastKey();
    }

    public int popMax() {
        int maxVal = map.lastKey();
        Deque<Node> dq = map.get(maxVal);
        Node node = dq.pollLast();
        if (dq.isEmpty()) map.remove(maxVal);
        unlink(node);
        return maxVal;
    }

    private void appendToTail(Node node) {
        Node prev = tail.prev;
        prev.next = node;
        node.prev = prev;
        node.next = tail;
        tail.prev = node;
    }

    private void unlink(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
}
```

**Dry Run:**  
1. `push(5), push(1), push(5)` -> DLL: `head <-> 5a <-> 1 <-> 5b <-> tail`; `map: {1:[1], 5:[5a, 5b]}`.
2. `popMax()` -> `maxVal=5`, `pollLast()` removes `5b`, unlinks `5b` from DLL -> `head <-> 5a <-> 1 <-> tail`.
3. `top()` -> `1`; `peekMax()` -> `5`.

**Complexity:**
- **Time:** $O(1)$ for `top`; $O(\log N)$ for `push`, `pop`, `peekMax`, `popMax`.
- **Space:** $O(N)$ for DLL nodes and `TreeMap`.

**Edge Cases Checklist:**
- [ ] Duplicate maximum values (always pop the newest one via `pollLast()`)
- [ ] Removing the last key entry from `TreeMap` when its deque empties
- [ ] `popMax()` when the max is at the very bottom or very top

**Follow-Up Variations:**
- *Lazy deletion with `PriorityQueue`:* Store `(val, id)` in a max-heap and a `Deque` with a `Set<Integer> removedIds` for $O(\log N)$ amortized `push`/`popMax` and $O(1)$ `top` without writing a custom DLL.

**Also Solve:** [Problem 3: Maximum Frequency Stack](#problem-3-maximum-frequency-stack-hard--pattern-frequency-bucketed-stacks)

**Verified:** Unit tests (6 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100k` ops `~22.04 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Multi-Stack Plate Dispenser (`Hard` | Pattern: `Array of Stacks + TreeSet`)

> **See also:** LeetCode 1172 — Dinner Plate Stacks

**Statement:**  
Design a plate dispenser `DinnerPlates(int capacity)` managing an unbounded row of stacks indexed `0, 1, 2, ...`, each with maximum size `capacity`:
- `void push(int val)`: pushes `val` onto the **leftmost** stack with size `< capacity`.
- `int pop()`: pops and returns the top of the **rightmost** non-empty stack, or `-1` if all stacks are empty.
- `int popAtStack(int index)`: pops and returns the top of stack `index`, or `-1` if `index` is out of bounds or that stack is empty.

**Examples:**
- **Example 1:** `DinnerPlates(2)`, `push(1..5)` -> stacks `[1,2], [3,4], [5]`; `popAtStack(0) -> 2`, `push(20)` -> goes into stack `0`, `push(21)` -> goes into stack `2`, `popAtStack(0) -> 20`, `pop() -> 21` (*Explanation: `push` always fills the leftmost gap created by `popAtStack`.*)

**Constraints:**
- $1 \le \text{capacity} \le 2 \times 10^4$, $1 \le \text{val} \le 2 \times 10^4$, $0 \le \text{index} \le 10^5$
- Up to $5 \times 10^4$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We need the minimum index of a non-full stack for `push`, and the rightmost non-empty stack for `pop`.
2. **Data structure:** `List<Deque<Integer>> stacks` + `TreeSet<Integer> available` (indices of stacks with `size < capacity`).
3. **Algorithm sketch:** In `push`, pick `available.first()` (or append a new stack). In `pop`, trim trailing empty stacks (also removing them from `available`) and delegate to `popAtStack(stacks.size() - 1)`.

</details>

**Approach:**  
`available` keeps all indices `i < stacks.size()` whose stack has room (`size < capacity`). On `push(val)`, if `available` is empty we create a new stack at `stacks.size()` (adding its index to `available` only if `capacity > 1`); otherwise we push onto `stacks.get(available.first())` and remove that index if it reaches `capacity`. On `pop()`, we first trim any trailing empty stacks from `stacks` (and remove their indices from `available` so `available` never holds stale indices) before popping from the last stack.

```java
// dsa/problems/StacksQueues/DinnerPlates.java
class DinnerPlates {
    private final int capacity;
    private final List<Deque<Integer>> stacks = new ArrayList<>();
    private final TreeSet<Integer> available = new TreeSet<>();

    public DinnerPlates(int capacity) {
        this.capacity = capacity;
    }

    public void push(int val) {
        if (available.isEmpty()) {
            int idx = stacks.size();
            Deque<Integer> st = new ArrayDeque<>(capacity);
            st.push(val);
            stacks.add(st);
            if (capacity > 1) {
                available.add(idx);
            }
        } else {
            int idx = available.first();
            Deque<Integer> st = stacks.get(idx);
            st.push(val);
            if (st.size() == capacity) {
                available.pollFirst();
            }
        }
    }

    public int pop() {
        while (!stacks.isEmpty() && stacks.get(stacks.size() - 1).isEmpty()) {
            int lastIdx = stacks.size() - 1;
            available.remove(lastIdx);
            stacks.remove(lastIdx);
        }
        if (stacks.isEmpty()) return -1;
        return popAtStack(stacks.size() - 1);
    }

    public int popAtStack(int index) {
        if (index < 0 || index >= stacks.size()) return -1;
        Deque<Integer> st = stacks.get(index);
        if (st.isEmpty()) return -1;
        int val = st.pop();
        if (st.size() < capacity) {
            available.add(index);
        }
        return val;
    }
}
```

**Dry Run:**  
`capacity=2`, `push(1..5)` -> `stacks=[[2,1],[4,3],[5]]`, `available={2}`.
- `popAtStack(0)` -> returns `2`, `stacks.get(0)` has size 1 `< 2`, `available={0, 2}`.
- `push(20)` -> `available.first() == 0`, pushes `20` to stack `0` (now full), `available={2}`.

**Complexity:**
- **Time:** $O(\log S)$ for `push` and `popAtStack`, $O(\log S)$ amortized for `pop` (each trimmed stack was created once), where $S$ is the number of stacks.
- **Space:** $O(N)$ total elements.

**Edge Cases Checklist:**
- [ ] `capacity == 1` (a newly created stack is immediately full, so don't add it to `available`)
- [ ] `pop()` after `popAtStack` emptied several trailing stacks
- [ ] `popAtStack(index)` with `index >= stacks.size()`

**Follow-Up Variations:**
- *Min-heap instead of `TreeSet`:* A `PriorityQueue<Integer>` of available indices also works if you deduplicate/skip stale full indices, though `TreeSet` is cleaner because `available.remove(lastIdx)` is $O(\log S)$.

**Also Solve:** [Problem 4: Max Stack with O(log N) popMax](#problem-4-max-stack-with-olog-n-popmax-hard--pattern-dll--treemap)

**Verified:** Unit tests (8 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100k` ops `~9.64 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Comparing `values.peek() == mins.peek()` | Fails for values outside `[-128, 127]` due to `Integer` cache | Unbox to `int` first (`int removed = values.pop(); if (removed == mins.peek())`) |
| Forgetting `inc[idx] = 0` in `CustomStack.pop()` | Re-pushed elements inherit stale increments | Always zero `inc[idx]` after propagating to `inc[idx - 1]` |
| Leaving trimmed indices in `DinnerPlates.available` | `IndexOutOfBoundsException` on next `push` | Call `available.remove(lastIdx)` whenever trimming `stacks` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does FreqStack store an element in multiple buckets instead of moving it?</summary>

If `5` is pushed three times, it appears in buckets `1`, `2`, and `3`. When `pop()` removes `5` from bucket `3`, `5` is **already** sitting at its exact prior position in bucket `2`, so we never need to search or remove from the middle of a bucket—keeping `push` and `pop` $O(1)$.

</details>

<details>
<summary>2. How would you choose between DLL + TreeMap vs PriorityQueue + lazy deletion for MaxStack?</summary>

`DLL + TreeMap` gives strict $O(\log N)$ per operation with $O(N)$ exact memory. `PriorityQueue + Set<Integer> removedIds` avoids writing a custom doubly-linked list and is faster in practice for `push`/`top` ($O(1)$ `top`, $O(\log N)$ amortized `popMax`), at the cost of keeping deleted nodes in the heap until they surface.

</details>

## 10. Quick Revise Card
- **Recognise:** Custom stack/queue APIs requiring $O(1)$ or $O(\log N)$ extrema, lazy range increments, frequency pops, or middle removals.
- **Core Template (~10 lines):**
```java
// Lazy bottom-k increment
void increment(int k, int val) {
    int idx = Math.min(k, size) - 1;
    if (idx >= 0) inc[idx] += val;
}
int pop() {
    if (size == 0) return -1;
    int idx = --size, res = vals[idx] + inc[idx];
    if (idx > 0) inc[idx - 1] += inc[idx];
    inc[idx] = 0;
    return res;
}
```
- **Complexity:** `MinStack` / `CustomStack` / `FreqStack` $O(1)$ | `MaxStack` / `DinnerPlates` $O(\log N)$.
- **Three Pitfalls:** (1) `Integer == Integer` boxing bug (2) Stale `inc[idx]` on reuse (3) Stale indices in `DinnerPlates.available`.
- **60-Second Spoken Recap:** "Augmenting a stack is about choosing the right secondary structure: a parallel stack for `getMin`, a downward-carried `inc[]` array for bottom-$k$ increments, frequency-bucketed stacks for `FreqStack`, and a doubly-linked list paired with `TreeMap` when `popMax` needs $O(\log N)$ middle deletion."
- **Flashcards:**
  - **Q1:** Why push `val <= mins.peek()` instead of `<` in `MinStack`? **A1:** So duplicate minimums stay tracked when one copy is popped.
  - **Q2:** Where does `CustomStack.increment(k, val)` add `val`? **A2:** To `inc[Math.min(k, size) - 1]`.
  - **Q3:** What is the tie-breaker in `FreqStack`? **A3:** Most recently pushed (top of `buckets.get(maxFreq)`).
  - **Q4:** Why does `MaxStack` need a custom DLL instead of `ArrayDeque`? **A4:** `ArrayDeque` cannot unlink an arbitrary middle node in $O(1)$.
  - **Q5:** What happens in `DinnerPlates.pop()` before calling `popAtStack`? **A5:** Trim trailing empty stacks and remove their indices from `available`.

## 11. Further Reading
- [Official Oracle JDK `TreeMap` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html)
- [05: Stacks & Queues from Each Other](./05-stacks-and-queues-from-each-other.md)

---

**Navigation:** [<- Previous](./05-stacks-and-queues-from-each-other.md) | [Module Index](./README.md) | [Next ->](./07-bfs-queue-patterns-preview.md)
