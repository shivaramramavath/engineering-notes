# Module 15: Recursion & Backtracking

> Master recursive problem decomposition, combinatorial Choose–Explore–Unchoose templates, symmetry and branch-and-bound pruning, constraint satisfaction (N-Queens, Sudoku, Cryptarithmetic), grid/Trie backtracking, string partitioning, and top-down memoisation as the bridge to Dynamic Programming.

| Attribute | Value |
| :--- | :--- |
| **Module** | `15-recursion-and-backtracking` |
| **Level** | Beginner to Hard |
| **Prerequisites** | [Module 03: Complexity & Analysis](../03-complexity-and-analysis/README.md), [Module 10: Stacks & Queues](../10-stacks-and-queues/README.md), [Module 13: Tries & String Structures](../13-tries-and-string-structures/README.md) |
| **Notes** | 7 core notes (`00`–`06`) + 35 verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [Recursion Fundamentals](./00-recursion-fundamentals.md) | Call stack frames, binary exponentiation, linear recurrences, cursor-driven recursive descent | P1–P5 (Easy -> Hard) |
| `01` | [Subsets, Permutations & Combinations](./01-subsets-permutations-and-combinations.md) | Choose–Explore–Unchoose, `start` index vs `boolean[] used`, sorted duplicate skipping, factoradic jump | P1–P5 (Easy -> Hard) |
| `02` | [Backtracking with Pruning](./02-backtracking-with-pruning.md) | Sorted `break` cuts, descending fail-fast ordering, bucket symmetry breaking, branch-and-bound | P1–P5 (Easy -> Hard) |
| `03` | [Constraint Problems (N-Queens, Sudoku)](./03-constraint-problems.md) | Bitmask conflict checks, MRV heuristic, graph $M$-coloring, linear-equation cryptarithmetic | P1–P5 (Easy -> Hard) |
| `04` | [Grid & Word Search Backtracking](./04-grid-and-word-search-backtracking.md) | In-place sentinel marking, lexicographical `D,L,R,U`, Hamiltonian paths, Trie `passCount` pruning | P1–P5 (Easy -> Hard) |
| `05` | [Partition & Generation Problems](./05-partition-and-generation-problems.md) | Catalan parentheses, IPv4 segment bounds, precomputed `isPal[][]`, `*` precedence with `lastMul` | P1–P5 (Easy -> Hard) |
| `06` | [Memoisation: Bridge to DP](./06-memoisation-bridge-to-dp.md) | Pure-function state design, `Boolean[]` / `-1` / offset memo tables, top-down DP transitions | P1–P5 (Easy -> Hard) |

---

## Pattern Selection Cheat Sheet

| Signal in Problem | Pattern | Note |
| :--- | :--- | :---: |
| Self-similar recurrence, nested brackets, arithmetic precedence | Divide-and-conquer / Recursive descent | [`00`](./00-recursion-fundamentals.md) |
| All subsets, combinations, or permutations (with/without duplicates) | `start` index / `boolean[] used` | [`01`](./01-subsets-permutations-and-combinations.md) |
| Target sum, $K$-bucket partition, or min-max load | Sorted `break` / Fail-fast + symmetry | [`02`](./02-backtracking-with-pruning.md) |
| N-Queens, Sudoku, graph coloring, letter-to-digit puzzles | $O(1)$ bitmasks + MRV / suffix bounds | [`03`](./03-constraint-problems.md) |
| Simple paths on 2D grid or multi-word board search | In-place `'#'` / `-1` + Trie `passCount` | [`04`](./04-grid-and-word-search-backtracking.md) |
| Contiguous string splits, IPv4, balanced parentheses, `+`/`-`/`*` insertion | `start..end` partition + `setLength()` | [`05`](./05-partition-and-generation-problems.md) |
| Count ways / min cost / feasibility with overlapping subproblems | Pure-function top-down memoisation | [`06`](./06-memoisation-bridge-to-dp.md) |

---

## Practice Problems Index (`00`–`06`)

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :--- |
| 00.1 | Fast Power with Negative Exponents | `Easy` | Binary Exponentiation | [`00`](./00-recursion-fundamentals.md#problem-1-fast-power-with-negative-exponents-easy--pattern-binary-exponentiation) |
| 00.2 | Josephus Elimination Survivor | `Easy` | Linear Recurrence | [`00`](./00-recursion-fundamentals.md#problem-2-josephus-elimination-survivor-easy--pattern-linear-recurrence) |
| 00.3 | Tower of Hanoi Move Sequence | `Medium` | Divide-and-Conquer Recursion | [`00`](./00-recursion-fundamentals.md#problem-3-tower-of-hanoi-move-sequence-medium--pattern-divide-and-conquer-recursion) |
| 00.4 | Recursive Nested Bracket Expander | `Medium` | Recursive Descent Parsing | [`00`](./00-recursion-fundamentals.md#problem-4-recursive-nested-bracket-expander-medium--pattern-recursive-descent-parsing) |
| 00.5 | Recursive Descent Arithmetic Evaluator | `Hard` | Grammar Recursive Descent | [`00`](./00-recursion-fundamentals.md#problem-5-recursive-descent-arithmetic-evaluator-hard--pattern-grammar-recursive-descent) |
| 01.1 | All Distinct Subsets | `Easy` | Power Set | [`01`](./01-subsets-permutations-and-combinations.md#problem-1-all-distinct-subsets-easy--pattern-power-set) |
| 01.2 | All $k$-Element Combinations from $1..n$ | `Easy` | Combinations | [`01`](./01-subsets-permutations-and-combinations.md#problem-2-all-k-element-combinations-from-1n-easy--pattern-combinations) |
| 01.3 | Unique Subsets from Multiset | `Medium` | Subsets with Duplicates | [`01`](./01-subsets-permutations-and-combinations.md#problem-3-unique-subsets-from-multiset-medium--pattern-subsets-with-duplicates) |
| 01.4 | Unique Permutations of Multiset | `Medium` | Permutations with Duplicates | [`01`](./01-subsets-permutations-and-combinations.md#problem-4-unique-permutations-of-multiset-medium--pattern-permutations-with-duplicates) |
| 01.5 | $K$-th Lexicographical Permutation | `Hard` | Factoradic Pruning | [`01`](./01-subsets-permutations-and-combinations.md#problem-5-k-th-lexicographical-permutation-hard--pattern-factoradic-pruning) |
| 02.1 | Target Sum with Unlimited Picks | `Easy` | Combination Sum (Reuse Allowed) | [`02`](./02-backtracking-with-pruning.md#problem-1-target-sum-with-unlimited-picks-easy--pattern-combination-sum-reuse-allowed) |
| 02.2 | Unique Target Combinations | `Medium` | Combination Sum (Single Use + Duplicates) | [`02`](./02-backtracking-with-pruning.md#problem-2-unique-target-combinations-medium--pattern-combination-sum-single-use--duplicates) |
| 02.3 | $K$ Distinct Digits $1..9$ Summing to Target | `Medium` | K-Sum Combinations | [`02`](./02-backtracking-with-pruning.md#problem-3-k-distinct-digits-19-summing-to-target-medium--pattern-k-sum-combinations) |
| 02.4 | Partition Array into $K$ Equal-Sum Buckets | `Medium` | Fail-Fast Partitioning | [`02`](./02-backtracking-with-pruning.md#problem-4-partition-array-into-k-equal-sum-buckets-medium--pattern-fail-fast-partitioning) |
| 02.5 | Minimum Maximum Workload Across $K$ Workers | `Hard` | Branch-and-Bound Pruning | [`02`](./02-backtracking-with-pruning.md#problem-5-minimum-maximum-workload-across-k-workers-hard--pattern-branch-and-bound-pruning) |
| 03.1 | Count Valid $N$-Queens Arrangements | `Easy` | Bitmask Conflict Check | [`03`](./03-constraint-problems.md#problem-1-count-valid-n-queens-arrangements-easy--pattern-bitmask-conflict-check) |
| 03.2 | Generate All $N$-Queens Boards | `Medium` | CSP Board Construction | [`03`](./03-constraint-problems.md#problem-2-generate-all-n-queens-boards-medium--pattern-csp-board-construction) |
| 03.3 | $M$-Coloring of an Undirected Graph | `Medium` | Graph Coloring Backtracking | [`03`](./03-constraint-problems.md#problem-3-m-coloring-of-an-undirected-graph-medium--pattern-graph-coloring-backtracking) |
| 03.4 | Valid 9x9 Sudoku Solver | `Medium` | Constraint Propagation | [`03`](./03-constraint-problems.md#problem-4-valid-9x9-sudoku-solver-medium--pattern-constraint-propagation) |
| 03.5 | Verbal Arithmetic Puzzle Solver | `Hard` | Cryptarithmetic CSP | [`03`](./03-constraint-problems.md#problem-5-verbal-arithmetic-puzzle-solver-hard--pattern-cryptarithmetic-csp) |
| 04.1 | Word Search in Character Grid | `Easy` | Grid Path Existence | [`04`](./04-grid-and-word-search-backtracking.md#problem-1-word-search-in-character-grid-easy--pattern-grid-path-existence) |
| 04.2 | Rat in a Maze All Paths | `Medium` | Lexicographical Grid Paths | [`04`](./04-grid-and-word-search-backtracking.md#problem-2-rat-in-a-maze-all-paths-medium--pattern-lexicographical-grid-paths) |
| 04.3 | Maximum Gold Path in Grid | `Medium` | Grid Max-Collect Backtracking | [`04`](./04-grid-and-word-search-backtracking.md#problem-3-maximum-gold-path-in-grid-medium--pattern-grid-max-collect-backtracking) |
| 04.4 | Count Paths Visiting Every Open Cell Once | `Medium` | Hamiltonian Grid Path | [`04`](./04-grid-and-word-search-backtracking.md#problem-4-count-paths-visiting-every-open-cell-once-medium--pattern-hamiltonian-grid-path) |
| 04.5 | Multi-Word Dictionary Search on Board | `Hard` | Trie + Grid Backtracking | [`04`](./04-grid-and-word-search-backtracking.md#problem-5-multi-word-dictionary-search-on-board-hard--pattern-trie--grid-backtracking) |
| 05.1 | Generate All Valid Parentheses | `Easy` | Balanced Generation | [`05`](./05-partition-and-generation-problems.md#problem-1-generate-all-valid-parentheses-easy--pattern-balanced-generation) |
| 05.2 | Restore Valid IPv4 Addresses | `Medium` | Bounded Segment Partition | [`05`](./05-partition-and-generation-problems.md#problem-2-restore-valid-ipv4-addresses-medium--pattern-bounded-segment-partition) |
| 05.3 | All Palindromic Splits of a String | `Medium` | Palindrome Partitioning | [`05`](./05-partition-and-generation-problems.md#problem-3-all-palindromic-splits-of-a-string-medium--pattern-palindrome-partitioning) |
| 05.4 | Phone Keypad Letter Combinations | `Medium` | Digit-to-Letter Cartesian Product | [`05`](./05-partition-and-generation-problems.md#problem-4-phone-keypad-letter-combinations-medium--pattern-digit-to-letter-cartesian-product) |
| 05.5 | Insert `+`, `-`, `*` to Reach Target | `Hard` | Expression Operator Insertion | [`05`](./05-partition-and-generation-problems.md#problem-5-insert----to-reach-target-hard--pattern-expression-operator-insertion) |
| 06.1 | Climbing Stairs with 1-or-2 Steps & Min Cost | `Easy` | 1D Memoised Recursion | [`06`](./06-memoisation-bridge-to-dp.md#problem-1-climbing-stairs-with-1-or-2-steps--min-cost-easy--pattern-1d-memoised-recursion) |
| 06.2 | Word Break Feasibility | `Medium` | String Segmentation Memo | [`06`](./06-memoisation-bridge-to-dp.md#problem-2-word-break-feasibility-medium--pattern-string-segmentation-memo) |
| 06.3 | Different Ways to Parenthesize Expression | `Medium` | Divide-and-Conquer Memo | [`06`](./06-memoisation-bridge-to-dp.md#problem-3-different-ways-to-parenthesize-expression-medium--pattern-divide-and-conquer-memo) |
| 06.4 | Target Sum `+`/`-` Assignment Count | `Medium` | Index + Target Memo | [`06`](./06-memoisation-bridge-to-dp.md#problem-4-target-sum---assignment-count-medium--pattern-index--target-memo) |
| 06.5 | All Sentence Segmentations | `Hard` | Word Break II (Memo + Backtrack) | [`06`](./06-memoisation-bridge-to-dp.md#problem-5-all-sentence-segmentations-hard--pattern-word-break-ii-memo--backtrack) |

---

**Navigation:** [<- Previous Module](../14-graphs/README.md) | [00: Recursion Fundamentals ->](./00-recursion-fundamentals.md) | [Next Module ->](../16-dynamic-programming/README.md)
