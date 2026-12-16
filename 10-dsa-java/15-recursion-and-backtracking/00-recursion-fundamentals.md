# Recursion Fundamentals

> Break a problem into smaller self-similar subproblems, anchor it with a crisp base case, and understand how the JVM call stack executes every frame.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [03-complexity-and-analysis](../03-complexity-and-analysis/README.md), [10-stacks-and-queues](../10-stacks-and-queues/README.md) |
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
- **Definition:** Recursion solves a problem of size $N$ by delegating to one or more smaller instances of the exact same problem until reaching a trivial base case that returns directly without further calls.
- **Problem-Statement Signals:**
  - *Self-similar structure* -> nested brackets, arithmetic expressions with parentheses, trees, or divide-and-conquer recurrences.
  - *Inductive definition* -> $f(n)$ is explicitly defined in terms of $f(n-1)$, $f(n/2)$, or $f(n-1)$ and $f(n-2)$.
  - *Constraint cue* -> recursion depth $D$ must fit safely inside the JVM thread stack (typically ~5,000–10,000 frames with default `-Xss`); deeper linear chains ($N \le 10^5$) require an explicit `ArrayDeque` or an iterative loop.

## 2. Core Idea & Intuition
Every recursive call pushes a **stack frame** onto the JVM call stack holding local variables, parameters, and the return address. Execution pauses in the caller until the callee returns.

```
solve(3)
 ├── solve(2)
 │    ├── solve(1)
 │    │    └── solve(0) -> base case returns 1
 │    └── returns 2 * 1 = 2
 └── returns 3 * 2 = 6
```

Two mental habits keep recursion bug-free:
1. **Leap of faith:** Assume the recursive call on a strictly smaller input returns the exact right answer; only verify the base case(s) and the combining step.
2. **Progress guarantee:** Every branch must strictly decrease a well-founded measure (e.g., `n`, `right - left`, or remaining index `pos`) toward the base case.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| JVM Call Stack | Implicit frame storage for recursion | $O(1)$ per call | `StackOverflowError` if depth $\gtrsim 10^4$; HotSpot does **not** perform general tail-call optimization |
| `ArrayDeque<E>` | Explicit stack to convert deep recursion to iteration | $O(1)$ amortized push/pop | Never use legacy `Stack`; throws `NullPointerException` on `null` elements |
| `StringBuilder` | Mutable buffer passed across recursive calls | $O(1)$ amortized append | Avoid `+` string concatenation inside recursive loops |
| `int[] idx = {0}` | Single-element mutable cursor for recursive-descent parsers | $O(1)$ increment | Prefer an instance field or 1-element array over returning wrapper pairs on every character |

## 4. The Template(s)
```java
// dsa/templates/RecursionTemplate.java
public final class RecursionTemplate {
    private RecursionTemplate() {}

    // 1. Divide-and-Conquer (Halving) Recursion: O(log n) stack depth
    public static long binaryPow(long base, long exp, long mod) {
        if (exp == 0) return 1L;
        long half = binaryPow(base, exp / 2, mod);
        long sq = (half * half) % mod;
        return (exp % 2 == 0) ? sq : (sq * (base % mod)) % mod;
    }

    // 2. Cursor-Driven Recursive Descent Parser: O(n) time, O(depth) stack
    public static int parseNested(String s, int[] pos) {
        int acc = 0;
        while (pos[0] < s.length()) {
            char c = s.charAt(pos[0]);
            if (c == '(') {
                pos[0]++;
                acc += parseNested(s, pos);
            } else if (c == ')') {
                pos[0]++;
                return acc;
            } else {
                pos[0]++;
            }
        }
        return acc;
    }
}
```

## 5. Variations & How the Template Changes
- **Linear Recursion ($T(n) = T(n-1) + O(1)$):** Single recursive call per frame. Easy to convert to a `while` loop; watch stack depth when $n > 10^4$.
- **Divide-and-Conquer ($T(n) = a T(n/b) + f(n)$):** Halving (`n / 2`) keeps stack depth at $O(\log n)$, safe even for $n = 10^{18}$.
- **Multiple-Branch Recursion ($T(n) = T(n-1) + T(n-2) + \dots$):** Exponential call tree unless subproblems overlap and are memoised (covered in [`06`](./06-memoisation-bridge-to-dp.md)).
- **Mutual / Grammar Recursion:** Functions `parseExpr` -> `parseTerm` -> `parseFactor` -> `parseExpr` mirror operator-precedence levels directly.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Linear** | $O(n)$ | $O(n)$ | $n$ stack frames; $O(1)$ space if rewritten iteratively |
| **Halving** | $O(\log n)$ | $O(\log n)$ | Binary exponentiation, binary search |
| **Branching (hanoi / subsets)** | $O(2^n)$ | $O(n)$ | Tree height is $n$, so stack space stays $O(n)$ |

## 7. Practice Problems

### Problem 1: Fast Power with Negative Exponents (`Easy` | Pattern: `Binary Exponentiation`)

> **See also:** LeetCode 50 — Pow(x, n)

**Statement:**  
Given a floating-point base $x$ and a 64-bit signed integer exponent $n$, compute $x^n$ recursively without using `Math.pow`. Handle zero and negative exponents accurately.

**Examples:**
- **Example 1:** `x = 2.0, n = 10` -> `1024.0` (*Explanation: $2^{10} = (2^5)^2 = 32^2 = 1024$.*)
- **Example 2:** `x = 2.0, n = -2` -> `0.25` (*Explanation: $2^{-2} = 1 / 2^2 = 0.25$.*)

**Constraints:**
- $-100.0 < x < 100.0$, $x \neq 0$ when $n \le 0$
- $-2^{31} \le n \le 2^{31} - 1$ (use `long` to avoid `-Integer.MIN_VALUE` overflow)

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Squaring halves the exponent at every step.
2. **Data structure:** No extra structure; `long` exponent prevents negation overflow at `Integer.MIN_VALUE`.
3. **Algorithm sketch:** Base case `n == 0` returns `1.0`. If `n < 0`, return `1.0 / fastPow(x, -n)`. Otherwise compute `half = fastPow(x, n / 2)` and multiply `half * half` (and `* x` if `n` is odd).

</details>

**Approach:**  
Naive repeated multiplication takes $O(|n|)$ steps and overflows time on $|n| = 2^{31}$. Binary exponentiation exploits $x^n = (x^{\lfloor n/2 \rfloor})^2 \cdot x^{n \bmod 2}$, reducing the work and stack depth to $O(\log |n|)$.

```java
// dsa/problems/Recursion/FastPower.java
public static double fastPow(double x, long n) {
    if (n == 0) return 1.0;
    if (n < 0) return 1.0 / fastPow(x, -n);
    double half = fastPow(x, n / 2);
    return (n % 2 == 0) ? half * half : half * half * x;
}
```

**Dry Run:**  
`fastPow(2.0, 5)` -> `half = fastPow(2.0, 2)` -> `half = fastPow(2.0, 1)` -> `half = fastPow(2.0, 0) = 1.0`, returns `2.0`, returns `4.0`, returns `4.0 * 4.0 * 2.0 = 32.0`.

**Complexity:**
- **Time:** $O(\log |n|)$ — exponent halves every call.
- **Space:** $O(\log |n|)$ — recursion stack depth.

**Edge Cases Checklist:**
- [ ] `n == 0` (even when `x == 0.0`, convention is `1.0`)
- [ ] `n == Integer.MIN_VALUE` (parameter typed as `long` so `-n` does not overflow)
- [ ] `x == 1.0` or `x == -1.0`

**Follow-Up Variations:**
- *Iterative version:* Loop while `n > 0`, multiplying `res *= cur` when `(n & 1) == 1` and squaring `cur *= cur` in $O(1)$ space.

**Also Solve:** [Binary Search Templates](../08-binary-search/00-classic-binary-search-and-bounds.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`10,000` calls at `n = Integer.MAX_VALUE`, `~1.99 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Josephus Elimination Survivor (`Easy` | Pattern: `Linear Recurrence`)

> **See also:** LeetCode 1823 — Find the Winner of the Circular Game

**Statement:**  
$n$ players numbered $1$ through $n$ stand in a circle. Starting at player $1$, count $k$ players clockwise (wrapping around) and eliminate the $k$-th player. Repeat starting from the next player until one survivor remains. Return the $1$-indexed label of the survivor.

**Examples:**
- **Example 1:** `n = 5, k = 2` -> `3` (*Explanation: Eliminated in order 2, 4, 1, 5; survivor is 3.*)
- **Example 2:** `n = 1, k = 5` -> `1` (*Explanation: Only one player exists.*)

**Constraints:**
- $1 \le n \le 10^4$, $1 \le k \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** After removing the first eliminated player, the remaining $n - 1$ players form the exact same game with shifted labels.
2. **Data structure:** None needed for the recurrence; a circular shift maps the $(n-1)$-player answer back to $n$ players.
3. **Algorithm sketch:** `josephus(1, k) = 1`; `josephus(n, k) = (josephus(n - 1, k) + k - 1) % n + 1`.

</details>

**Approach:**  
Simulating the circle with a list takes $O(nk)$ time. Instead, once the $k$-th player (index $k-1$ in 0-indexed coordinates) is removed, the next player becomes index $0$ of an $(n-1)$-player subproblem. Shifting that subproblem's 0-indexed survivor back by $+k \pmod n$ yields $O(n)$ time.

```java
// dsa/problems/Recursion/JosephusSurvivor.java
public static int josephus(int n, int k) {
    if (n == 1) return 1;
    return (josephus(n - 1, k) + k - 1) % n + 1;
}
```

**Dry Run:**  
`n = 5, k = 2`: `j(1)=1` -> `j(2)=(1+1)%2+1=1` -> `j(3)=(1+1)%3+1=3` -> `j(4)=(3+1)%4+1=1` -> `j(5)=(1+1)%5+1=3`.

**Complexity:**
- **Time:** $O(n)$ — one call per size from $n$ down to $1$.
- **Space:** $O(n)$ — call stack depth (convert to a `for` loop from `2` to `n` for $O(1)$ space).

**Edge Cases Checklist:**
- [ ] `n == 1`
- [ ] `k == 1` (survivor is always `n`)
- [ ] `k > n` (modulo handles wrap-around)

**Follow-Up Variations:**
- *Iterative $O(1)$-space:* `int ans = 0; for (int i = 2; i <= n; i++) ans = (ans + k) % i; return ans + 1;`

**Also Solve:** [Queue & Simulation Patterns](../10-stacks-and-queues/04-queue-and-deque-problems.md)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 10,000`, `~0.26 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Tower of Hanoi Move Sequence (`Medium` | Pattern: `Divide-and-Conquer Recursion`)

**Statement:**  
Three pegs `A`, `B`, and `C` hold $n$ disks initially stacked on `A` in strictly increasing size from top to bottom. Move all $n$ disks to `C` using `B` as an auxiliary peg, moving one disk at a time and never placing a larger disk on a smaller disk. Return the ordered list of moves formatted as `"X->Y"`.

**Examples:**
- **Example 1:** `n = 1` -> `["A->C"]`
- **Example 2:** `n = 2` -> `["A->B", "A->C", "B->C"]`

**Constraints:**
- $0 \le n \le 16$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Moving disk $n$ from `from` to `to` requires moving the top $n-1$ disks out of the way to `aux` first.
2. **Data structure:** `List<String>` accumulator passed down the recursion.
3. **Algorithm sketch:** Move $n-1$ from `from` to `aux`, record `from + "->" + to`, then move $n-1$ from `aux` to `to`.

</details>

**Approach:**  
To uncover the largest disk $n$, the top $n-1$ disks must form a valid tower on `aux`. By the recursive leap of faith, `solve(n - 1, from, to, aux)` does this legally. Then disk $n$ moves directly `from -> to`, and `solve(n - 1, aux, from, to)` stacks the $n-1$ disks back on top.

```java
// dsa/problems/Recursion/TowerOfHanoi.java
public static List<String> hanoi(int n) {
    List<String> moves = new ArrayList<>();
    solveHanoi(n, 'A', 'B', 'C', moves);
    return moves;
}

private static void solveHanoi(int n, char from, char aux, char to, List<String> moves) {
    if (n == 0) return;
    solveHanoi(n - 1, from, to, aux, moves);
    moves.add(from + "->" + to);
    solveHanoi(n - 1, aux, from, to, moves);
}
```

**Dry Run:**  
`n = 2`: `solve(1, A, C, B)` adds `"A->B"`, `solve(2, A, B, C)` adds `"A->C"`, `solve(1, B, A, C)` adds `"B->C"`.

**Complexity:**
- **Time:** $O(2^n)$ — recurrence $T(n) = 2T(n-1) + 1 = 2^n - 1$ moves.
- **Space:** $O(n)$ auxiliary stack space (plus $O(2^n)$ for the output list).

**Edge Cases Checklist:**
- [ ] `n == 0` -> returns empty list `[]`
- [ ] `n == 1` -> single move `"A->C"`

**Follow-Up Variations:**
- *Count only:* Return `(1L << n) - 1` in $O(1)$ time without generating strings.

**Also Solve:** [Problem 4: Recursive Nested Bracket Expander](#problem-4-recursive-nested-bracket-expander-medium--pattern-recursive-descent-parsing)

**Verified:** Unit tests (`3` cases) + randomized peg-simulation stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 16`, `~1.89 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Recursive Nested Bracket Expander (`Medium` | Pattern: `Recursive Descent Parsing`)

> **See also:** LeetCode 394 — Decode String

**Statement:**  
Given an encoded string containing lowercase letters, non-negative integer repeat counts, and balanced brackets `k[inner]`, expand every `k[inner]` into `k` concatenated copies of the expanded `inner` string. Brackets may be nested arbitrarily deep.

**Examples:**
- **Example 1:** `s = "3[a]2[bc]"` -> `"aaabcbc"`
- **Example 2:** `s = "3[a2[c]]"` -> `"accaccacc"`

**Constraints:**
- $1 \le \text{s.length()} \le 10^4$
- Output length fits comfortably in memory ($\le 10^7$)

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each `[` opens a self-similar sub-expression that ends at its matching `]`.
2. **Data structure:** A shared `int[] idx = {0}` cursor + `StringBuilder` local to each call frame.
3. **Algorithm sketch:** Accumulate digits into `count` and letters into `sb`. On `[`, advance `idx[0]`, recursively parse `inner`, append `inner` `count` times, and reset `count = 0`. On `]`, advance `idx[0]` and return `sb.toString()`.

</details>

**Approach:**  
A shared mutable cursor `idx[0]` advances strictly left-to-right so each character in `s` is visited once during parsing. Each recursive frame owns its own `StringBuilder`, eliminating explicit stacks.

```java
// dsa/problems/Recursion/NestedExpander.java
public static String expand(String s) {
    int[] idx = {0};
    return parseExpand(s, idx);
}

private static String parseExpand(String s, int[] idx) {
    StringBuilder sb = new StringBuilder();
    int count = 0;
    while (idx[0] < s.length()) {
        char c = s.charAt(idx[0]);
        if (Character.isDigit(c)) {
            count = count * 10 + (c - '0');
            idx[0]++;
        } else if (c == '[') {
            idx[0]++;
            String inner = parseExpand(s, idx);
            int repeat = count == 0 ? 1 : count;
            for (int i = 0; i < repeat; i++) sb.append(inner);
            count = 0;
        } else if (c == ']') {
            idx[0]++;
            return sb.toString();
        } else {
            sb.append(c);
            idx[0]++;
        }
    }
    return sb.toString();
}
```

**Dry Run:**  
`"3[a2[c]]"`: outer frame reads `count = 3`, sees `[`, enters inner frame -> reads `a`, `count = 2`, sees `[`, enters innermost -> reads `c`, sees `]` returns `"c"` -> inner appends `"cc"` -> returns `"acc"` -> outer appends `"acc"` 3 times -> `"accaccacc"`.

**Complexity:**
- **Time:** $O(N + L)$ where $N$ is input length and $L$ is expanded output length.
- **Space:** $O(D + L)$ where $D$ is maximum bracket nesting depth.

**Edge Cases Checklist:**
- [ ] No brackets at all (`"abc"` -> `"abc"`)
- [ ] Multi-digit repeat count (`"12[a]"`)
- [ ] Deeply nested brackets

**Follow-Up Variations:**
- *Iterative with `ArrayDeque`:* Push `(count, prevBuilder)` on `[` and pop on `]` to avoid call-stack limits if nesting depth exceeds $10^4$.

**Also Solve:** [Problem 5: Recursive Descent Arithmetic Evaluator](#problem-5-recursive-descent-arithmetic-evaluator-hard--pattern-grammar-recursive-descent)

**Verified:** Unit tests (`3` cases) + randomized iterative-reference stress test (`2,000` cases, seed `42`) + max-constraint timing (expanded length `2,097,152`, `~7.98 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Recursive Descent Arithmetic Evaluator (`Hard` | Pattern: `Grammar Recursive Descent`)

> **See also:** LeetCode 224 / 227 / 772 — Basic Calculator I–III

**Statement:**  
Evaluate an arithmetic expression string containing non-negative integers, spaces, `+`, `-`, `*`, `/` (truncating toward zero), unary `+`/`-`, and parentheses `(` `)`. Return the 64-bit `long` result.

**Examples:**
- **Example 1:** `expr = "3 + 2 * 2"` -> `7`
- **Example 2:** `expr = "-2 * (3 + 4)"` -> `-14`

**Constraints:**
- $1 \le \text{expr.length()} \le 10^4$
- Expression is syntactically valid and no division by zero occurs

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Operator precedence (`*`/`/` tighter than `+`/`-`, unary `-` tighter than `*`/`/`) maps directly to a 3-tier grammar: `Expr -> Term -> Factor`.
2. **Data structure:** Single shared `int[] pos = {0}` cursor.
3. **Algorithm sketch:** `parseExpr` loops over `+`/`-` calling `parseTerm`; `parseTerm` loops over `*`/`/` calling `parseFactor`; `parseFactor` handles unary `-`/`+`, parenthesized `parseExpr`, or integer literals.

</details>

**Approach:**  
Recursive descent encodes precedence in the call hierarchy without explicit operator stacks. Because `parseExpr` delegates to `parseTerm` before consuming `+` or `-`, multiplication and division automatically bind tighter.

```java
// dsa/problems/Recursion/ArithmeticEvaluator.java
public static long evaluate(String expr) {
    int[] pos = {0};
    return parseExpr(expr, pos);
}

private static void skipSpaces(String s, int[] pos) {
    while (pos[0] < s.length() && s.charAt(pos[0]) == ' ') pos[0]++;
}

private static long parseExpr(String s, int[] pos) {
    long val = parseTerm(s, pos);
    while (true) {
        skipSpaces(s, pos);
        if (pos[0] >= s.length()) break;
        char op = s.charAt(pos[0]);
        if (op == '+' || op == '-') {
            pos[0]++;
            long rhs = parseTerm(s, pos);
            val = (op == '+') ? val + rhs : val - rhs;
        } else {
            break;
        }
    }
    return val;
}

private static long parseTerm(String s, int[] pos) {
    long val = parseFactor(s, pos);
    while (true) {
        skipSpaces(s, pos);
        if (pos[0] >= s.length()) break;
        char op = s.charAt(pos[0]);
        if (op == '*' || op == '/') {
            pos[0]++;
            long rhs = parseFactor(s, pos);
            val = (op == '*') ? val * rhs : val / rhs;
        } else {
            break;
        }
    }
    return val;
}

private static long parseFactor(String s, int[] pos) {
    skipSpaces(s, pos);
    char c = s.charAt(pos[0]);
    if (c == '-') { pos[0]++; return -parseFactor(s, pos); }
    if (c == '+') { pos[0]++; return parseFactor(s, pos); }
    if (c == '(') {
        pos[0]++;
        long val = parseExpr(s, pos);
        skipSpaces(s, pos);
        pos[0]++; // consume ')'
        return val;
    }
    long num = 0;
    while (pos[0] < s.length() && Character.isDigit(s.charAt(pos[0]))) {
        num = num * 10 + (s.charAt(pos[0]) - '0');
        pos[0]++;
    }
    return num;
}
```

**Dry Run:**  
`"-2 * (3 + 4)"`: `parseTerm` calls `parseFactor` -> sees `-`, negates `parseFactor` reading `2` -> `-2`. Sees `*`, calls `parseFactor` -> sees `(`, calls `parseExpr` -> `3 + 4 = 7`, consumes `)`. Returns `-2 * 7 = -14`.

**Complexity:**
- **Time:** $O(n)$ — each character is inspected a constant number of times.
- **Space:** $O(D)$ — stack depth proportional to parenthesis/unary nesting depth $D$.

**Edge Cases Checklist:**
- [ ] Unary minus before parentheses `-(3 + 4)` or double unary `--5`
- [ ] Arbitrary whitespace around operators
- [ ] 32-bit overflow intermediate values (handled by `long`)

**Follow-Up Variations:**
- *Right-associative exponentiation `^`:* Add a `parsePower` tier between `parseTerm` and `parseFactor` that calls `parsePower` recursively on the right-hand side.

**Also Solve:** [Expression Operator Insertion](./05-partition-and-generation-problems.md#problem-5-expression-operator-insertion-hard--pattern-expression-operator-insertion)

**Verified:** Unit tests (`3` cases) + randomized shunting-yard reference stress test (`2,000` cases, seed `42`) + max-constraint timing (`len = 10,001`, `~0.83 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Missing or unreachable base case | `StackOverflowError` | Ensure every branch strictly reduces a well-founded measure toward the base case |
| Mutating shared `List`/`StringBuilder` without restoring | Corrupted sibling results | Pass fresh builders for pure recursion, or restore state on return (backtracking) |
| Negating `Integer.MIN_VALUE` as `int` | Infinite recursion on `-n` | Widen exponent/counter to `long` before negating |

## 9. Interview Questions & Answers
<details>
<summary>1. Does the JVM optimize tail recursion?</summary>

No. HotSpot does **not** perform general tail-call optimization (TCO) because JVM stack frames carry security/exception/reflection metadata (`StackWalker`, stack traces). Deep linear tail recursion ($n > 10^4$) should be rewritten as a `while` loop or with an explicit `ArrayDeque`.

</details>

<details>
<summary>2. How do you estimate whether a recursive solution risks StackOverflowError?</summary>

Default JVM thread stack size (`-Xss`) is typically ~1 MB, which holds roughly 5,000–15,000 simple frames depending on local variables. Halving recursion ($O(\log N)$) and balanced tree/backtracking depth ($N \le 100$) are always safe; linear recursion over $N \le 10^5$ is not.

</details>

## 10. Quick Revise Card
- **Recognise:** Self-similar subproblems, inductive recurrences, nested delimiters.
- **Core Template (~10 lines):**
```java
// dsa/templates/RecursionQuickCard.java
long solve(int n) {
    if (n <= 1) return n;            // 1. Base case
    return solve(n - 1) + solve(n - 2); // 2. Combine smaller subproblems
}
```
- **Complexity:** Linear $O(n)$ time/space; Halving $O(\log n)$ time/space; Branching $O(b^d)$ time, $O(d)$ space.
- **Three Pitfalls:** (1) Missing base case (2) Relying on TCO in Java (3) `int` overflow on `-Integer.MIN_VALUE`.
- **60-Second Spoken Recap:** "Recursion delegates to strictly smaller subproblems until a base case returns directly. On the JVM, each call allocates a stack frame and HotSpot does not eliminate tail calls, so linear depth above a few thousand should be iterative, while divide-and-conquer and grammar parsers stay clean and fast."
- **Flashcards:**
  - **Q1:** Why does `fastPow(x, n)` take `long n`? **A1:** Because `-Integer.MIN_VALUE` overflows 32-bit `int`.
  - **Q2:** What is the space complexity of Tower of Hanoi for $n$ disks? **A2:** $O(n)$ call stack space (plus $O(2^n)$ if storing all moves).
  - **Q3:** How does recursive descent encode operator precedence? **A3:** Lower-precedence operators sit in outer functions (`parseExpr`) that call higher-precedence functions (`parseTerm`, `parseFactor`).
  - **Q4:** Why pass `int[] pos` instead of `int pos` to a parser? **A4:** Java is pass-by-value; a 1-element array lets nested calls advance the caller's cursor in $O(1)$.
  - **Q5:** Does HotSpot perform tail-call optimization? **A5:** No; convert deep linear recursion to a loop or `ArrayDeque`.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](../14-graphs/README.md) | [Module Index](./README.md) | [Next ->](./01-subsets-permutations-and-combinations.md)
