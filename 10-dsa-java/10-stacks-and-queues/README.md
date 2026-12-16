# Module 10: Stacks & Queues

> Master LIFO and FIFO discipline with `ArrayDeque`: balanced bracket parsing, monotonic stacks, expression evaluators, histogram areas, sliding-window deques, cross-structure simulations, $O(1)$/`O(\log N)` augmented stacks, and BFS queue patterns.

| Attribute | Value |
| :--- | :--- |
| **Module** | `10-stacks-and-queues` |
| **Level** | Beginner to Advanced |
| **Prerequisites** | [Module 04: Arrays & Strings](../04-arrays-and-strings/README.md), [Module 09: Linked Lists](../09-linked-lists/README.md) |
| **Notes** | 8 core notes (`00`–`07`) + 40 verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [Stack Basics & Parentheses](./00-stack-basics-and-parentheses.md) | `ArrayDeque` LIFO API, bracket matching, cancellation stacks, index boundary tracking | P1–P5 (Easy -> Hard) |
| `01` | [Monotonic Stack](./01-monotonic-stack.md) | Increasing/decreasing invariants, greedy digit/char pruning, subarray contribution bounds | P1–P5 (Easy -> Hard) |
| `02` | [Expression Evaluation & Parsing](./02-expression-evaluation-and-parsing.md) | RPN evaluation, precedence stacks, full infix with parens/unary minus, nested scope stacks | P1–P5 (Easy -> Hard) |
| `03` | [Next Greater & Histogram Problems](./03-next-greater-and-histogram-problems.md) | Circular `2n` wrap-around, online span compression, car fleets, histogram & matrix rectangles | P1–P5 (Easy -> Hard) |
| `04` | [Queue & Deque Problems](./04-queue-and-deque-problems.md) | FIFO window expiry, modular ring buffers, monotonic deques, prefix-sum + deque | P1–P5 (Easy -> Hard) |
| `05` | [Stacks & Queues from Each Other](./05-stacks-and-queues-from-each-other.md) | Amortized two-stack queue, single-queue rotation, balanced two-stack deque, cursor & min-queue | P1–P5 (Easy -> Hard) |
| `06` | [Design Stack & Queue Variants](./06-design-stack-and-queue-variants.md) | Parallel min stack, lazy bottom-$k$ increment, frequency buckets, DLL + `TreeMap`, `TreeSet` plates | P1–P5 (Easy -> Hard) |
| `07` | [BFS Queue Patterns Preview](./07-bfs-queue-patterns-preview.md) | Level-snapshot BFS, 4-dir grid BFS, multi-source spread, 0-1 `ArrayDeque` BFS, state-space ladder | P1–P5 (Easy -> Hard) |

---

## Pattern Selection Cheat Sheet

| Signal in Problem | Pattern | Note |
| :--- | :--- | :---: |
| Nested delimiters, undo/cancel adjacent pairs, longest valid bracket span | Matching / cancellation stack | [`00`](./00-stack-basics-and-parentheses.md) |
| Next smaller/greater element, greedy lexicographical pruning, subarray min/max sum | Monotonic stack + tie-breaking | [`01`](./01-monotonic-stack.md) |
| Postfix tokens, `+ - * /` precedence, nested `k[...]` or `(...)mult` scopes | Operator / scope stack | [`02`](./02-expression-evaluation-and-parsing.md) |
| Circular next greater, online span, largest rectangle in bars or binary matrix | Histogram / boundary monotonic stack | [`03`](./03-next-greater-and-histogram-problems.md) |
| Sliding window max/min, bounded-diff window, shortest subarray $\ge K$ with negatives | Monotonic `ArrayDeque` | [`04`](./04-queue-and-deque-problems.md) |
| Simulate queue/deque/cursor/min-queue using stacks (or stack using queue) | Dual-stack transfer / rotation | [`05`](./05-stacks-and-queues-from-each-other.md) |
| $O(1)$ `getMin`, `increment(k, val)`, `popMax`, `FreqStack`, or multi-stack `popAt` | Auxiliary / lazy / `TreeMap` stack | [`06`](./06-design-stack-and-queue-variants.md) |
| Level-order tree, unweighted shortest path, simultaneous spread, $\{0, 1\}$-weight grid | FIFO / multi-source / 0-1 BFS | [`07`](./07-bfs-queue-patterns-preview.md) |

---

## Practice Problems Index

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :--- |
| 00.1 | Balanced Multi-Bracket Validator | `Easy` | Matching Stack | [`00`](./00-stack-basics-and-parentheses.md#problem-1-balanced-multi-bracket-validator-easy--pattern-matching-stack) |
| 00.2 | Adjacent Duplicate Pair Cancellation | `Easy` | Cancellation Stack | [`00`](./00-stack-basics-and-parentheses.md#problem-2-adjacent-duplicate-pair-cancellation-easy--pattern-cancellation-stack) |
| 00.3 | Minimum Deletions to Balance Parentheses | `Medium` | Index-Tracking Stack | [`00`](./00-stack-basics-and-parentheses.md#problem-3-minimum-deletions-to-balance-parentheses-medium--pattern-index-tracking-stack) |
| 00.4 | Minimum Reversals to Make Bracket String Valid | `Medium` | Greedy Balance Count | [`00`](./00-stack-basics-and-parentheses.md#problem-4-minimum-reversals-to-make-bracket-string-valid-medium--pattern-greedy-balance-count) |
| 00.5 | Longest Contiguous Valid Bracket Substring | `Hard` | Boundary-Index Stack | [`00`](./00-stack-basics-and-parentheses.md#problem-5-longest-contiguous-valid-bracket-substring-hard--pattern-boundary-index-stack) |
| 01.1 | Discounted Price with Next Smaller-or-Equal | `Easy` | Monotonic Increasing Stack | [`01`](./01-monotonic-stack.md#problem-1-discounted-price-with-next-smaller-or-equal-easy--pattern-monotonic-increasing-stack) |
| 01.2 | Days Until Warmer Reading | `Medium` | Monotonic Decreasing Stack | [`01`](./01-monotonic-stack.md#problem-2-days-until-warmer-reading-medium--pattern-monotonic-decreasing-stack) |
| 01.3 | Remove $K$ Digits for Smallest Number | `Medium` | Monotonic Greedy Stack | [`01`](./01-monotonic-stack.md#problem-3-remove-k-digits-for-smallest-number-medium--pattern-monotonic-greedy-stack) |
| 01.4 | Lexicographically Smallest Distinct Subsequence | `Medium` | Monotonic Stack + Last Index | [`01`](./01-monotonic-stack.md#problem-4-lexicographically-smallest-distinct-subsequence-medium--pattern-monotonic-stack--last-index) |
| 01.5 | Sum of Subarray Minimums | `Hard` | Contribution + Monotonic Stack | [`01`](./01-monotonic-stack.md#problem-5-sum-of-subarray-minimums-hard--pattern-contribution--monotonic-stack) |
| 02.1 | Evaluate Reverse Polish Notation | `Easy` | Operand Stack | [`02`](./02-expression-evaluation-and-parsing.md#problem-1-evaluate-reverse-polish-notation-easy--pattern-operand-stack) |
| 02.2 | Infix Arithmetic with `+`, `-`, `*`, `/` | `Medium` | Precedence Sign Stack | [`02`](./02-expression-evaluation-and-parsing.md#problem-2-infix-arithmetic-with----and--medium--pattern-precedence-sign-stack) |
| 02.3 | Full Infix Calculator with Parentheses | `Medium` | Value + Operator Stack | [`02`](./02-expression-evaluation-and-parsing.md#problem-3-full-infix-calculator-with-parentheses-medium--pattern-value--operator-stack) |
| 02.4 | Nested Repeat-String Decoder | `Medium` | Count & Builder Stack | [`02`](./02-expression-evaluation-and-parsing.md#problem-4-nested-repeat-string-decoder-medium--pattern-count--builder-stack) |
| 02.5 | Nested Chemical Formula Atom Counter | `Hard` | Scope-Map Stack | [`02`](./02-expression-evaluation-and-parsing.md#problem-5-nested-chemical-formula-atom-counter-hard--pattern-scope-map-stack) |
| 03.1 | Next Greater Element in Circular Array | `Easy` | Circular Monotonic Stack | [`03`](./03-next-greater-and-histogram-problems.md#problem-1-next-greater-element-in-circular-array-easy--pattern-circular-monotonic-stack) |
| 03.2 | Online Consecutive Span Tracker | `Medium` | Monotonic Pair Stack | [`03`](./03-next-greater-and-histogram-problems.md#problem-2-online-consecutive-span-tracker-medium--pattern-monotonic-pair-stack) |
| 03.3 | Car Fleet Groups on Single-Lane Road | `Medium` | Sort + Monotonic Time Stack | [`03`](./03-next-greater-and-histogram-problems.md#problem-3-car-fleet-groups-on-single-lane-road-medium--pattern-sort--monotonic-time-stack) |
| 03.4 | Largest Rectangle in a Histogram | `Hard` | Monotonic Histogram Stack | [`03`](./03-next-greater-and-histogram-problems.md#problem-4-largest-rectangle-in-a-histogram-hard--pattern-monotonic-histogram-stack) |
| 03.5 | Maximal Rectangle in a Binary Matrix | `Hard` | Row Histogram + Monotonic Stack | [`03`](./03-next-greater-and-histogram-problems.md#problem-5-maximal-rectangle-in-a-binary-matrix-hard--pattern-row-histogram--monotonic-stack) |
| 04.1 | Recent Request Counter in Sliding Time Window | `Easy` | FIFO Window Queue | [`04`](./04-queue-and-deque-problems.md#problem-1-recent-request-counter-in-sliding-time-window-easy--pattern-fifo-window-queue) |
| 04.2 | Fixed-Capacity Circular Ring Queue | `Medium` | Modular Ring Buffer | [`04`](./04-queue-and-deque-problems.md#problem-2-fixed-capacity-circular-ring-queue-medium--pattern-modular-ring-buffer) |
| 04.3 | Sliding Window Maximum | `Medium` | Monotonic Decreasing Deque | [`04`](./04-queue-and-deque-problems.md#problem-3-sliding-window-maximum-medium--pattern-monotonic-decreasing-deque) |
| 04.4 | Longest Subarray with Absolute Diff $\le$ Limit | `Medium` | Dual Monotonic Deques | [`04`](./04-queue-and-deque-problems.md#problem-4-longest-subarray-with-absolute-diff--limit-medium--pattern-dual-monotonic-deques) |
| 04.5 | Shortest Subarray with Sum at Least $K$ | `Hard` | Prefix Sum + Monotonic Deque | [`04`](./04-queue-and-deque-problems.md#problem-5-shortest-subarray-with-sum-at-least-k-hard--pattern-prefix-sum--monotonic-deque) |
| 05.1 | Queue Using Two Stacks | `Easy` | Input/Output Stack Transfer | [`05`](./05-stacks-and-queues-from-each-other.md#problem-1-queue-using-two-stacks-easy--pattern-inputoutput-stack-transfer) |
| 05.2 | Stack Using a Single Queue | `Easy` | Queue Rotation | [`05`](./05-stacks-and-queues-from-each-other.md#problem-2-stack-using-a-single-queue-easy--pattern-queue-rotation) |
| 05.3 | Deque Using Two Stacks | `Medium` | Balanced Rebalance Stacks | [`05`](./05-stacks-and-queues-from-each-other.md#problem-3-deque-using-two-stacks-medium--pattern-balanced-rebalance-stacks) |
| 05.4 | Two-Stack Cursor Text Editor | `Medium` | Left/Right Stack Cursor | [`05`](./05-stacks-and-queues-from-each-other.md#problem-4-two-stack-cursor-text-editor-medium--pattern-leftright-stack-cursor) |
| 05.5 | Queue with $O(1)$ Amortized `min()` Query | `Hard` | Two Min-Stacks | [`05`](./05-stacks-and-queues-from-each-other.md#problem-5-queue-with-o1-amortized-min-query-hard--pattern-two-min-stacks) |
| 06.1 | Min Stack in $O(1)$ Time | `Easy` | Parallel Min Stack | [`06`](./06-design-stack-and-queue-variants.md#problem-1-min-stack-in-o1-time-easy--pattern-parallel-min-stack) |
| 06.2 | Stack with $O(1)$ Bottom-$K$ Increment | `Medium` | Lazy Offset Array Stack | [`06`](./06-design-stack-and-queue-variants.md#problem-2-stack-with-o1-bottom-k-increment-medium--pattern-lazy-offset-array-stack) |
| 06.3 | Maximum Frequency Stack | `Hard` | Frequency-Bucketed Stacks | [`06`](./06-design-stack-and-queue-variants.md#problem-3-maximum-frequency-stack-hard--pattern-frequency-bucketed-stacks) |
| 06.4 | Max Stack with $O(\log N)$ `popMax` | `Hard` | DLL + `TreeMap` | [`06`](./06-design-stack-and-queue-variants.md#problem-4-max-stack-with-olog-n-popmax-hard--pattern-dll--treemap) |
| 06.5 | Multi-Stack Plate Dispenser | `Hard` | Array of Stacks + `TreeSet` | [`06`](./06-design-stack-and-queue-variants.md#problem-5-multi-stack-plate-dispenser-hard--pattern-array-of-stacks--treeset) |
| 07.1 | Binary Tree Level-Order Traversal | `Easy` | Level-Snapshot BFS | [`07`](./07-bfs-queue-patterns-preview.md#problem-1-binary-tree-level-order-traversal-easy--pattern-level-snapshot-bfs) |
| 07.2 | Shortest Path in Binary Grid (4-Directional) | `Medium` | Grid BFS | [`07`](./07-bfs-queue-patterns-preview.md#problem-2-shortest-path-in-binary-grid-4-directional-medium--pattern-grid-bfs) |
| 07.3 | Multi-Source Grid Spread Time | `Medium` | Multi-Source BFS | [`07`](./07-bfs-queue-patterns-preview.md#problem-3-multi-source-grid-spread-time-medium--pattern-multi-source-bfs) |
| 07.4 | Minimum Cost to Make Valid Grid Path | `Hard` | 0-1 BFS with `ArrayDeque` | [`07`](./07-bfs-queue-patterns-preview.md#problem-4-minimum-cost-to-make-valid-grid-path-hard--pattern-0-1-bfs-with-arraydeque) |
| 07.5 | Word Ladder Shortest Transformation | `Hard` | State-Space BFS | [`07`](./07-bfs-queue-patterns-preview.md#problem-5-word-ladder-shortest-transformation-hard--pattern-state-space-bfs) |

---

**Navigation:** [<- Previous Module](../09-linked-lists/README.md) | [00: Stack Basics & Parentheses ->](./00-stack-basics-and-parentheses.md) | [Next Module ->](../11-heaps-and-priority-queues/README.md)
