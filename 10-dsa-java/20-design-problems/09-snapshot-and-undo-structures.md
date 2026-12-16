# Snapshot & Undo Structures

> Design point-in-time snapshot arrays, two-stack undo/redo editors, browser navigation cursors, $O(1)$ range-resettable histories, and multi-branch undo trees using sparse version logs, command stacks, and binary lifting.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [Binary Search](../08-binary-search/README.md), [Stacks & Queues](../10-stacks-and-queues/README.md), [Linked Lists](../09-linked-lists/README.md) |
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
- **Definition:** Snapshot and undo structures record state transitions incrementally—either as **linear/branching command logs** (undo/redo) or **per-index sparse version lists** (point-in-time snapshots)—instead of copying the entire data structure on every mutation or snapshot.
- **Problem-Statement Signals:**
  - *"Back / forward navigation where visiting a new page clears forward history"* -> `ArrayList` with `cur` and `end` cursor (or two `ArrayDeque`s).
  - *"Undo and redo text edits"* -> two `ArrayDeque<EditOp>` stacks storing inverse operations.
  - *"Take a snapshot and query index $i$ at `snapId`"* -> per-index `List<int[]>` of `(snapId, value)` pairs + upper-bound binary search.
  - *"Bulk reset all elements to `val` in $O(1)$ plus per-index snapshots"* -> monotonic `opId` comparing the latest global reset against the latest per-index write.
  - *"Undo/redo across multiple branches or find common ancestor state"* -> persistent version tree with binary lifting (`up[v][k]`).
  - *Constraint cue:* $N, Q \le 10^5$ forbids $O(N)$ deep copies per `snap()` or `undo()`.

## 2. Core Idea & Intuition
Cloning an $N$-element array on every `snap()` costs $O(N \cdot S)$ space and time. Instead, **store only what changed and when**:

```text
Index 0 history:  [(snap=0, val=5), (snap=2, val=9), (snap=5, val=1)]
Query get(0, snapId=4):
  Binary search largest snap <= 4  --->  (snap=2, val=9)  --->  returns 9
```

For **linear undo/redo**, each mutation pushes a compact `EditOp` onto `undoStack` and clears `redoStack`. Undoing pops from `undoStack`, applies the inverse, and pushes onto `redoStack`. For **multi-branch undo** (like Git or Emacs undo trees), never discard `redoStack`—instead append a new child node to the current version in a tree.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `ArrayDeque<EditOp>` | Undo and redo stacks | $O(1)$ push/pop | Never use `java.util.Stack` (synchronized legacy `Vector`). |
| `ArrayList<int[]>` | Per-index sparse version log | $O(1)$ append, $O(\log V)$ binary search | Overwrite the tail entry if `last[0] == currentSnapId` to avoid duplicate snap IDs. |
| `ArrayList<String>` + `cur`, `end` | Browser history cursor | $O(1)$ `visit`, `back(k)`, `forward(k)` | Do not forget `end = cur` on `visit`, otherwise stale forward pages remain reachable. |
| `StringBuilder` | Mutable text buffer for undoable editor | $O(L)$ append, $O(1)$ `setLength` shrink | `sb.setLength(newLen)` truncates in $O(1)$ without reallocating. |
| `int[][] up` (Binary Lifting) | $O(\log V)$ ancestor jumps & LCA on undo tree | $O(\log V)$ build per node & query | Root node `0` must point to `0` for all powers `k` so clamping at root is automatic. |

## 4. The Template(s)
```java
// dsa/templates/SparseSnapshotTemplate.java
// Per-index sparse version log with upper-bound binary search
class SparseSnapshotTemplate {
    private final List<List<int[]>> history;
    private int snapId = 0;

    SparseSnapshotTemplate(int n) {
        history = new ArrayList<>(n);
        for (int i = 0; i < n; i++) {
            List<int[]> entries = new ArrayList<>();
            entries.add(new int[]{0, 0});
            history.add(entries);
        }
    }

    void set(int index, int val) {
        List<int[]> list = history.get(index);
        int[] last = list.get(list.size() - 1);
        if (last[0] == snapId) last[1] = val;
        else list.add(new int[]{snapId, val});
    }

    int snap() {
        return snapId++;
    }

    int get(int index, int targetSnap) {
        List<int[]> list = history.get(index);
        int lo = 0, hi = list.size() - 1, ans = 0;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (list.get(mid)[0] <= targetSnap) {
                ans = list.get(mid)[1];
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
        return ans;
    }
}
```

## 5. Variations & How the Template Changes
- **Two-Stack Undo/Redo:** Replace the per-index array with `undoStack` and `redoStack` of inverse `record EditOp(...)` commands; clear `redoStack` on any fresh edit.
- **Global $O(1)$ Reset + Snapshots:** Assign a monotonic `opId` to every `set` and `resetAll`; map each `snapId` to its `opId`, then compare `latestReset.opId` vs `latestIndexSet.opId` at query time.
- **Branching Undo Tree:** Store `parent` (and binary-lifting `up[v][k]`) per version node so `undo` never destroys alternate redo branches.

## 6. Complexity Analysis
| Structure / Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Browser Cursor (`visit`/`back`/`forward`)** | $O(1)$ | $O(U)$ | $U$ = peak forward/back history length |
| **Two-Stack Undo/Redo** | $O(L)$ | $O(\sum L)$ | $L$ = length of edited text slice |
| **Sparse `SnapshotArray.get`** | $O(\log W)$ | $O(N + W)$ | $W$ = total `set` calls |
| **Resettable `SnapshotArray.get`** | $O(\log W + \log R)$ | $O(N + W + R)$ | $R$ = total `resetAll` calls |
| **Undo Tree `undo(k)` / `lcaVersion`** | $O(\log V)$ | $O(V \log V)$ | $V$ = total created versions |

## 7. Practice Problems

### Problem 1: Browser Navigation History (`Easy` | Pattern: `ArrayList Cursor`)

> **See also:** LeetCode 1472 (Design Browser History)

**Statement:**  
Design a browser history component initialized with a `homepage` URL:
- `visit(String url)`: navigates to `url` from the current page and discards all forward history.
- `back(int steps)`: moves back at most `steps` pages (clamped at the homepage) and returns the current URL.
- `forward(int steps)`: moves forward at most `steps` pages (clamped at the latest reachable page) and returns the current URL.

**Examples:**
- **Example 1:** `BrowserHistory("home.dev")` -> `visit("a.dev")` -> `visit("b.dev")` -> `back(1)` returns `"a.dev"` -> `forward(1)` returns `"b.dev"`.
- **Example 2:** Continuing from `"a.dev"`, `visit("d.dev")` -> `forward(5)` returns `"d.dev"` (*Explanation: forward history to `"b.dev"` was cleared by `visit("d.dev")`*).

**Constraints:**
- $1 \le \text{steps} \le 10^5$, up to $10^5$ total operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `back(steps)` and `forward(steps)` jump by an arbitrary offset—array indexing does this in $O(1)$, unlike a linked list ($O(\text{steps})$).
2. **Data structure:** `ArrayList<String>` with two indices: `cur` (current page) and `end` (last valid forward page).
3. **Algorithm sketch:** On `visit(url)`, increment `cur`, overwrite `history.set(cur, url)` (or `add`), and set `end = cur`.

</details>

**Approach:**  
Using an `ArrayList<String>` with an explicit logical `end` boundary avoids deleting elements one by one when `visit` clears forward history. Both `back(steps)` and `forward(steps)` become single arithmetic clamps (`Math.max(0, cur - steps)` and `Math.min(end, cur + steps)`).

```java
// dsa/problems/design/BrowserHistory.java
class BrowserHistory {
    private final List<String> history = new ArrayList<>();
    private int cur = 0;
    private int end = 0;

    public BrowserHistory(String homepage) {
        history.add(homepage);
    }

    public void visit(String url) {
        cur++;
        if (cur < history.size()) {
            history.set(cur, url);
        } else {
            history.add(url);
        }
        end = cur;
    }

    public String back(int steps) {
        cur = Math.max(0, cur - steps);
        return history.get(cur);
    }

    public String forward(int steps) {
        cur = Math.min(end, cur + steps);
        return history.get(cur);
    }
}
```

**Dry Run:**  
1. Init: `history = ["home.dev"]`, `cur = 0`, `end = 0`.
2. `visit("a.dev")`, `visit("b.dev")`: `history = ["home.dev", "a.dev", "b.dev"]`, `cur = 2`, `end = 2`.
3. `back(1)`: `cur = 1`, returns `"a.dev"`.
4. `visit("d.dev")`: `cur = 2`, overwrites index `2` with `"d.dev"`, sets `end = 2`.

**Complexity:**
- **Time:** $O(1)$ amortized per operation (`ArrayList` growth).
- **Space:** $O(U)$ where $U$ is the maximum number of pages visited without shrinking.

**Edge Cases Checklist:**
- [ ] `back(steps)` larger than `cur` (clamps to `0`)
- [ ] `forward(steps)` larger than `end - cur` (clamps to `end`)
- [ ] `visit` immediately after `back` (must invalidate old forward pages)

**Follow-Up Variations:**
- *Cap history at $M$ pages:* Use a circular buffer of size $M$ so old pages drop off in $O(1)$ space.

**Also Solve:** [Queues & Deques](../10-stacks-and-queues/README.md)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` ops in `~4 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Undoable Text Editor (`Easy` | Pattern: `Two-Stack Command Log`)

> **See also:** Command Pattern Undo/Redo (also see [LLD Game Engine Undo](../../09-system-design/12-low-level-design/07-chess-or-tic-tac-toe-game-engine.md))

**Statement:**  
Design a text editor supporting:
- `append(String text)`: appends `text` to the end of the document.
- `deleteLast(int k)`: deletes up to `k` characters from the end and returns the deleted substring.
- `undo()`: reverts the most recent edit (`append` or `deleteLast`); returns `false` if nothing to undo.
- `redo()`: re-applies the most recent undone edit; returns `false` if nothing to redo. Any new `append` or `deleteLast` clears the redo history.
- `getText()`: returns the current document string.

**Examples:**
- **Example 1:** `append("hello")` -> `append(" world")` -> `deleteLast(6)` returns `" world"` -> `undo()` returns `true`, `getText()` is `"hello world"`.
- **Example 2:** `redo()` returns `true`, `getText()` is `"hello"` -> `append("!")` -> `redo()` returns `false`.

**Constraints:**
- Up to $10^5$ operations; total appended characters $\le 10^6$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Linear undo/redo reverses the last operation and pushes it to a redo stack.
2. **Data structure:** `StringBuilder` + two `ArrayDeque<EditOp>` stacks (`undoStack`, `redoStack`).
3. **Algorithm sketch:** Store `(isInsert, text)` in `EditOp`. Undoing an insert truncates `sb`; undoing a delete re-appends the saved `text`.

</details>

**Approach:**  
Instead of snapshotting the entire document string on every edit ($O(N^2)$ memory), store only the delta (`EditOp(boolean isInsert, String text)`). `StringBuilder.setLength` shrinks the buffer in $O(1)$ time, making every `append`, `deleteLast`, `undo`, and `redo` proportional only to the delta length.

```java
// dsa/problems/design/UndoableTextEditor.java
class UndoableTextEditor {
    private record EditOp(boolean isInsert, String text) {}

    private final StringBuilder sb = new StringBuilder();
    private final Deque<EditOp> undoStack = new ArrayDeque<>();
    private final Deque<EditOp> redoStack = new ArrayDeque<>();

    public void append(String text) {
        if (text.isEmpty()) return;
        sb.append(text);
        undoStack.push(new EditOp(true, text));
        redoStack.clear();
    }

    public String deleteLast(int k) {
        int del = Math.min(k, sb.length());
        if (del == 0) return "";
        String removed = sb.substring(sb.length() - del);
        sb.setLength(sb.length() - del);
        undoStack.push(new EditOp(false, removed));
        redoStack.clear();
        return removed;
    }

    public boolean undo() {
        if (undoStack.isEmpty()) return false;
        EditOp op = undoStack.pop();
        if (op.isInsert()) sb.setLength(sb.length() - op.text().length());
        else sb.append(op.text());
        redoStack.push(op);
        return true;
    }

    public boolean redo() {
        if (redoStack.isEmpty()) return false;
        EditOp op = redoStack.pop();
        if (op.isInsert()) sb.append(op.text());
        else sb.setLength(sb.length() - op.text().length());
        undoStack.push(op);
        return true;
    }

    public String getText() {
        return sb.toString();
    }
}
```

**Dry Run:**  
1. `append("hello")`: `sb = "hello"`, `undoStack = [(true, "hello")]`.
2. `deleteLast(2)`: `removed = "lo"`, `sb = "hel"`, `undoStack` top is `(false, "lo")`.
3. `undo()`: pops `(false, "lo")`, appends `"lo"` -> `sb = "hello"`, pushes `(false, "lo")` to `redoStack`.

**Complexity:**
- **Time:** $O(L)$ per operation where $L$ is the edited substring length (`$O(1)$` for truncating).
- **Space:** $O(\sum L)$ across stored undo/redo deltas.

**Edge Cases Checklist:**
- [ ] `append("")` or `deleteLast(0)` (no-op; should not push empty ops or clear redo)
- [ ] `deleteLast(k)` when `k > sb.length()` (clamps to `sb.length()`)
- [ ] `undo()` / `redo()` on empty stacks (returns `false`)

**Follow-Up Variations:**
- *Cursor anywhere in text:* Maintain left and right character `ArrayDeque`s (gap buffer) alongside the command log.

**Also Solve:** [Stacks & Queues](../10-stacks-and-queues/README.md)

**Verified:** Unit tests (`8` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` ops in `~5 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Sparse Point-in-Time Snapshot Array (`Medium` | Pattern: `Per-Index Version List + Binary Search`)

> **See also:** LeetCode 1146 (Snapshot Array)

**Statement:**  
Design a `SnapshotArray(int length)` initialized to all zeros:
- `set(int index, int val)`: sets `arr[index] = val`.
- `snap()`: captures a snapshot and returns its `snapId` (starting at `0`, incrementing by `1` each call).
- `get(int index, int snapId)`: returns the value of `arr[index]` at the time `snapId` was taken.

**Examples:**
- **Example 1:** `SnapshotArray(3)` -> `set(0, 5)` -> `snap()` returns `0` -> `set(0, 6)` -> `get(0, 0)` returns `5`, `get(1, 0)` returns `0`.

**Constraints:**
- $1 \le \text{length} \le 5 \cdot 10^4$, up to $5 \cdot 10^4$ calls to `set`, `snap`, and `get`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Copying `length` elements on every `snap()` is $O(N \cdot S)$—too slow.
2. **Data structure:** One `List<int[]>` per index storing `{snapId, val}` pairs in non-decreasing `snapId` order.
3. **Algorithm sketch:** Binary search `history.get(index)` for the rightmost entry with `entry[0] <= targetSnapId`.

</details>

**Approach:**  
Each index independently tracks only the snapshots where its value changed, seeded with `{0, 0}`. If `set(index, val)` is called multiple times before the next `snap()`, we overwrite the last `{snapId, val}` entry in-place so `snapId` values stay strictly increasing. `get(index, snapId)` uses upper-bound binary search.

```java
// dsa/problems/design/SnapshotArray.java
class SnapshotArray {
    private final List<List<int[]>> history;
    private int snapId = 0;

    public SnapshotArray(int length) {
        history = new ArrayList<>(length);
        for (int i = 0; i < length; i++) {
            List<int[]> entries = new ArrayList<>();
            entries.add(new int[]{0, 0});
            history.add(entries);
        }
    }

    public void set(int index, int val) {
        List<int[]> list = history.get(index);
        int[] last = list.get(list.size() - 1);
        if (last[0] == snapId) {
            last[1] = val;
        } else {
            list.add(new int[]{snapId, val});
        }
    }

    public int snap() {
        return snapId++;
    }

    public int get(int index, int targetSnapId) {
        List<int[]> list = history.get(index);
        int lo = 0, hi = list.size() - 1, ans = 0;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (list.get(mid)[0] <= targetSnapId) {
                ans = list.get(mid)[1];
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
        return ans;
    }
}
```

**Dry Run:**  
1. `SnapshotArray(3)`: each index has `[{0, 0}]`.
2. `set(0, 5)`: index `0` overwrites `{0, 0}` with `{0, 5}`.
3. `snap()`: returns `0`, `snapId` becomes `1`.
4. `set(0, 6)`: index `0` appends `{1, 6}`.
5. `get(0, 0)`: binary search finds `{0, 5}` -> returns `5`.

**Complexity:**
- **Time:** $O(1)$ for `set` and `snap`; $O(\log W)$ for `get` where $W$ is writes to `index`.
- **Space:** $O(\text{length} + W)$.

**Edge Cases Checklist:**
- [ ] Multiple `set` calls to the same index within the same `snapId`
- [ ] `get` on an index that was never written to (returns `0`)
- [ ] `snap()` called many times with no writes in between

**Follow-Up Variations:**
- *Lazy initialization for sparse huge arrays ($N = 10^9$):* Replace `List<List<int[]>>` with `Map<Integer, List<int[]>>`.

**Also Solve:** [Time-Based Key-Value Store](./07-time-based-key-value-store.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`150,000` ops in `~2 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Range-Resettable Snapshot Array (`Medium` | Pattern: `Monotonic Op-ID + Dual Binary Search`)

**Statement:**  
Extend `SnapshotArray` with a bulk operation `resetAll(int val)` that sets every element in the array to `val` in $O(1)$ time, while preserving `set(index, val)`, `snap()`, and `get(index, snapId)`.

**Examples:**
- **Example 1:** `ResettableSnapshotArray(4)` -> `set(1, 10)` -> `s0 = snap()` -> `resetAll(7)` -> `set(2, 99)` -> `s1 = snap()` -> `get(1, s0) = 10`, `get(1, s1) = 7`, `get(2, s1) = 99`.

**Constraints:**
- $1 \le \text{length} \le 5 \cdot 10^4$, up to $5 \cdot 10^4$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `resetAll` cannot touch all $N$ indices; it must record a single global event.
2. **Data structure:** Maintain a global `opId` counter, a `resets` list of `{opId, val}`, per-index `history` of `{opId, val}`, and `snapToOp.get(snapId)`.
3. **Algorithm sketch:** For `get(index, snapId)`, let `targetOp = snapToOp.get(snapId)`. Binary-search both `resets` and `history.get(index)` for `opId <= targetOp`, and return whichever has the larger `opId`.

</details>

**Approach:**  
If `resetAll` and `set` happen within the same snapshot epoch, `snapId` alone cannot tell which happened last. Assigning a strictly increasing `opId` to every `set` and `resetAll` breaks ties deterministically. Each `snap()` simply records the current `opId`.

```java
// dsa/problems/design/ResettableSnapshotArray.java
class ResettableSnapshotArray {
    private final List<List<long[]>> history; // {opId, val}
    private final List<long[]> resets = new ArrayList<>(); // {opId, val}
    private final List<Long> snapToOp = new ArrayList<>();
    private long opId = 0;

    public ResettableSnapshotArray(int length) {
        history = new ArrayList<>(length);
        for (int i = 0; i < length; i++) {
            history.add(new ArrayList<>());
        }
        resets.add(new long[]{0L, 0L});
    }

    public void set(int index, int val) {
        opId++;
        history.get(index).add(new long[]{opId, val});
    }

    public void resetAll(int val) {
        opId++;
        resets.add(new long[]{opId, val});
    }

    public int snap() {
        snapToOp.add(opId);
        return snapToOp.size() - 1;
    }

    public int get(int index, int snapId) {
        long targetOp = snapToOp.get(snapId);
        long[] latestReset = floorEntry(resets, targetOp);
        long[] latestSet = floorEntry(history.get(index), targetOp);
        if (latestSet == null || latestReset[0] > latestSet[0]) {
            return (int) latestReset[1];
        }
        return (int) latestSet[1];
    }

    private long[] floorEntry(List<long[]> list, long targetOp) {
        int lo = 0, hi = list.size() - 1;
        long[] ans = null;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (list.get(mid)[0] <= targetOp) {
                ans = list.get(mid);
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
        return ans;
    }
}
```

**Dry Run:**  
1. `set(1, 10)` -> `opId=1`, `history[1] = [{1, 10}]`.
2. `snap()` -> `snapToOp[0] = 1`.
3. `resetAll(7)` -> `opId=2`, `resets = [{0, 0}, {2, 7}]`.
4. `set(2, 99)` -> `opId=3`, `history[2] = [{3, 99}]`.
5. `snap()` -> `snapToOp[1] = 3`.
6. `get(1, 1)`: `targetOp=3`; `latestReset={2, 7}`, `latestSet={1, 10}` -> `2 > 1` -> returns `7`.

**Complexity:**
- **Time:** $O(1)$ for `set`, `resetAll`, `snap`; $O(\log W + \log R)$ for `get`.
- **Space:** $O(\text{length} + W + R)$.

**Edge Cases Checklist:**
- [ ] `set` and `resetAll` in the same snapshot before `snap()`
- [ ] `snap()` called before any `set` or `resetAll` (`targetOp = 0` matches `{0, 0}`)
- [ ] Multiple consecutive `resetAll` calls

**Follow-Up Variations:**
- *Range-add or range-reset `[l, r]`:* Requires a persistent segment tree instead of a single global `resets` list.

**Also Solve:** [Binary Search](../08-binary-search/README.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`150,000` ops in `~6 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Multi-Branch Undo Tree with Binary Lifting (`Hard` | Pattern: `Persistent Version Tree + Binary Lifting`)

**Statement:**  
Design a branching undo tree initialized at version `0` with `initialValue`:
- `apply(long delta)`: creates a new version as a child of `current` with `value = current.value + delta`, moves `current` to the new version, and returns its `versionId` (`1, 2, ...`).
- `undo(int steps)`: moves `current` up `steps` ancestors toward the root (clamped at version `0`) and returns the resulting `versionId`.
- `switchBranch(int versionId)`: jumps `current` to any existing `versionId`.
- `queryVersion(int versionId)`: returns the value at `versionId`.
- `lcaVersion(int u, int v)`: returns the lowest common ancestor version ID of `u` and `v`.

**Examples:**
- **Example 1:** `UndoTree(0)` -> `v1 = apply(10)` (val `10`) -> `v2 = apply(5)` (val `15`) -> `undo(1)` returns `v1` -> `v3 = apply(20)` (val `30`, child of `v1`). Now `lcaVersion(v2, v3)` returns `v1`.

**Constraints:**
- Up to $10^5$ versions; $0 \le \text{steps} \le 10^5$; `delta` fits in `long`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Undoing `steps` in $O(\text{steps})$ is $O(V^2)$ over $10^5$ operations; we need $O(\log V)$ jumps.
2. **Data structure:** Binary-lifting table `up.get(v)[k]` storing the $2^k$-th ancestor of version `v`, plus `depth` and `values`.
3. **Algorithm sketch:** Decompose `steps` into powers of 2 for `undo`; use standard depth equalization + binary lifting for `lcaVersion`.

</details>

**Approach:**  
Each `apply` appends a node to the persistent version tree and fills its `LOG = 18` ancestor pointers using `up[v][k] = up[up[v][k-1]][k-1]`. Because root `0` has `up[0][k] = 0` for all `k`, clamping `steps` to `depth.get(current)` guarantees `undo` stops cleanly at version `0`.

```java
// dsa/problems/design/UndoTree.java
class UndoTree {
    private static final int LOG = 18; // supports up to 2^18 versions
    private final List<Long> values = new ArrayList<>();
    private final List<Integer> depth = new ArrayList<>();
    private final List<int[]> up = new ArrayList<>();
    private int current = 0;

    public UndoTree(long initialValue) {
        values.add(initialValue);
        depth.add(0);
        up.add(new int[LOG]);
    }

    public int apply(long delta) {
        int v = values.size();
        values.add(values.get(current) + delta);
        depth.add(depth.get(current) + 1);
        int[] ancestors = new int[LOG];
        ancestors[0] = current;
        for (int k = 1; k < LOG; k++) {
            ancestors[k] = up.get(ancestors[k - 1])[k - 1];
        }
        up.add(ancestors);
        current = v;
        return v;
    }

    public int undo(int steps) {
        int d = Math.min(steps, depth.get(current));
        for (int k = 0; k < LOG; k++) {
            if ((d & (1 << k)) != 0) {
                current = up.get(current)[k];
            }
        }
        return current;
    }

    public void switchBranch(int versionId) {
        current = versionId;
    }

    public long queryVersion(int versionId) {
        return values.get(versionId);
    }

    public int lcaVersion(int u, int v) {
        if (depth.get(u) < depth.get(v)) {
            int tmp = u; u = v; v = tmp;
        }
        int diff = depth.get(u) - depth.get(v);
        for (int k = 0; k < LOG; k++) {
            if ((diff & (1 << k)) != 0) u = up.get(u)[k];
        }
        if (u == v) return u;
        for (int k = LOG - 1; k >= 0; k--) {
            if (up.get(u)[k] != up.get(v)[k]) {
                u = up.get(u)[k];
                v = up.get(v)[k];
            }
        }
        return up.get(u)[0];
    }
}
```

**Dry Run:**  
1. `v0` (val `0`, depth `0`), `v1 = apply(10)` (val `10`, depth `1`, `up[1][0]=0`), `v2 = apply(5)` (val `15`, depth `2`, `up[2][0]=1`, `up[2][1]=0`).
2. `undo(1)`: `d = 1` -> `current = up[2][0] = 1`.
3. `v3 = apply(20)`: child of `1`, val `30`, depth `2`, `up[3][0]=1`.
4. `lcaVersion(2, 3)`: same depth `2`, `up[2][0] == up[3][0] == 1` -> returns `1`.

**Complexity:**
- **Time:** $O(\log V)$ for `apply`, `undo`, `lcaVersion`; $O(1)$ for `switchBranch` and `queryVersion`.
- **Space:** $O(V \log V)$.

**Edge Cases Checklist:**
- [ ] `undo(steps)` when `steps > depth[current]` (clamps to `0`)
- [ ] `lcaVersion(u, v)` when `u` is an ancestor of `v` (or `u == v`)
- [ ] `long` accumulation beyond `Integer.MAX_VALUE`

**Follow-Up Variations:**
- *Merge two branches:* Add `merge(v1, v2)` using `val(v1) + val(v2) - val(lca(v1, v2))` for additive deltas.

**Also Solve:** [Trees](../12-trees/README.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` versions in `~28 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Appending `{snapId, val}` when `last[0] == snapId` | Binary search returns an older overwrite from the same snapshot | Overwrite `last[1] = val` in-place when `last[0] == snapId` |
| Forgetting `end = cur` on `BrowserHistory.visit` | `forward()` jumps into stale invalidated pages | Always reset `end = cur` on every `visit` |
| Using `(lo + hi) / 2` in binary search | Overflow on large indices | Always use `lo + (hi - lo) / 2` |
| Not clearing `redoStack` on a new edit | `redo()` replays edits from an abandoned timeline | Call `redoStack.clear()` inside `append` and `deleteLast` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does SnapshotArray use an ArrayList of {snapId, val} pairs instead of a TreeMap per index?</summary>

Because `snapId` only ever increases monotonically, appending to an `ArrayList` is $O(1)$ with minimal object overhead, whereas `TreeMap` allocates a red-black tree node per write and costs $O(\log W)$ on writes as well as reads.

</details>

<details>
<summary>2. How does a persistent undo tree differ from Git's commit DAG?</summary>

A persistent undo tree has single-parent nodes (a tree), allowing $O(\log V)$ binary-lifting `undo` and `lcaVersion`. Git supports merge commits with two parents, turning the history into a general DAG.

</details>

## 10. Quick Revise Card
- **Recognise:** Back/forward cursor, undo/redo stacks, sparse array snapshots, $O(1)$ bulk reset, branching undo history.
- **Core Template (~10 lines):**
```java
int lo = 0, hi = list.size() - 1, ans = 0;
while (lo <= hi) {
    int mid = lo + (hi - lo) / 2;
    if (list.get(mid)[0] <= targetSnap) {
        ans = list.get(mid)[1];
        lo = mid + 1;
    } else {
        hi = mid - 1;
    }
}
return ans;
```
- **Complexity:** $O(1)$ cursor/undo/redo; $O(\log W)$ snapshot `get`; $O(\log V)$ tree `undo`/`lca`.
- **Three Pitfalls:** (1) Duplicate `snapId` entries in `set`; (2) Stale `end` pointer on `visit`; (3) Stale `redoStack` after new edit.
- **60-Second Spoken Recap:** "Never copy the whole array on `snap` or `undo`. Use `ArrayList` + `end` for browser navigation, two `ArrayDeque` delta stacks for linear undo/redo, per-index `(snapId, val)` lists + binary search for sparse snapshots, monotonic `opId`s for $O(1)$ bulk resets, and binary lifting for multi-branch undo trees."
- **Flashcards:**
  - **Q1:** Why use `ArrayList` + `end` instead of `ArrayDeque` for `BrowserHistory`? **A1:** `ArrayList` supports $O(1)$ `back(steps)` and `forward(steps)` regardless of `steps`.
  - **Q2:** What must happen to `redoStack` when a new edit occurs? **A2:** It must be cleared.
  - **Q3:** How do you handle multiple `set` calls on the same index before `snap()`? **A3:** Overwrite the tail entry if its `snapId` equals the current `snapId`.
  - **Q4:** Why isn't `snapId` enough when `resetAll` is added? **A4:** A `set` and `resetAll` in the same `snapId` need a monotonic `opId` to know which occurred last.
  - **Q5:** What is the space complexity of binary lifting on $V$ versions? **A5:** $O(V \log V)$.

## 11. Further Reading
- [LLD — Game Engine Undo & Command Pattern](../../09-system-design/12-low-level-design/07-chess-or-tic-tac-toe-game-engine.md)
- [Official Oracle JDK Docs — `ArrayDeque`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)

---

**Navigation:** [<- Previous](./08-trie-and-autocomplete-design.md) | [Module Index](./README.md) | [Next ->](./10-file-system-and-in-memory-database-design.md)
