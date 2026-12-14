# Parsing: Top-Down and Bottom-Up

> **Summary:** Syntax analysis (parsing) verifies that a token stream conforms to a Context-Free Grammar and builds a parse tree or AST, using either top-down predictive LL(1) parsers (FIRST/FOLLOW) or bottom-up shift-reduce LR/LALR parsers.

| Attribute | Details |
| :--- | :--- |
| **Subject** | TOC & Compilers |
| **Level** | Intermediate |
| **Prerequisites** | [Context-Free Grammars and PDA](./01-context-free-grammars-and-pda.md), [Lexical Analysis](./05-lexical-analysis.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 35–45 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
**Parsing (Syntax Analysis)** takes the flat stream of tokens from the lexer and reconstructs the hierarchical grammatical structure (a **Parse Tree** or **Abstract Syntax Tree, AST**) according to a Context-Free Grammar. Practical compiler parsers run in $O(n)$ time without backtracking and fall into two families:
1. **Top-Down Parsing (LL):** Starts at the start symbol $S$ and predicts productions to derive the input left-to-right, constructing a **leftmost derivation** (e.g., Recursive Descent, LL(1) table-driven).
2. **Bottom-Up Parsing (LR / Shift-Reduce):** Starts from the input tokens (leaves) and repeatedly **shifts** tokens onto a stack and **reduces** handles back to non-terminals until reaching $S$, tracing a **rightmost derivation in reverse** (e.g., LR(0), SLR(1), LALR(1), LR(1)).

## 2. Why It Exists
- **Validating Structure:** Ensures tokens appear in legal grammatical combinations (catching missing parentheses, misplaced semicolons, invalid statements).
- **Encoding Precedence & Associativity:** Builds an AST where `1 + 2 * 3` groups `*` tighter than `+` so later phases evaluate it correctly.
- **$O(n)$ Speed:** General CFG parsers (CYK, Earley) take $O(n^3)$; deterministic LL/LR parsers run in linear $O(n)$ time.

## 3. Intuition & Analogy
Imagine **building or verifying a family tree**:
- **Top-Down (LL):** You start at the **root ancestor** ($S$) and look at the next clue (1 token of lookahead) to guess which child branch to expand next, working your way down to the leaves.
- **Bottom-Up (LR):** You start with all the **leaves** (tokens) on a conveyor belt. You put them on a stack (**shift**) until the top few items form a complete known family unit (a **handle**), then replace them with their parent (**reduce**), repeating until only the root ancestor remains.

## 4. How It Works
Both families avoid backtracking by using $k$ tokens of lookahead (typically $k = 1$):

```mermaid
flowchart LR
    subgraph LL["Top-Down: LL(1)"]
        direction TB
        L1["Eliminate Left Recursion & Left-Factor"] --> L2["Compute FIRST & FOLLOW Sets"]
        L2 --> L3["Build LL(1) Parsing Table M[A, a]"]
    end
    subgraph LR["Bottom-Up: LR / LALR"]
        direction TB
        R1["Build LR Item Sets (DFA of viable prefixes)"] --> R2["Construct ACTION & GOTO Tables"]
        R2 --> R3["Shift / Reduce Loop on Stack"]
    end
```

### Top-Down: LL(1) Mechanics
- **Eliminate Left Recursion:** `A -> A alpha | beta` loops infinitely in top-down parsers! Rewrite as `A -> beta A'`, `A' -> alpha A' | epsilon`.
- **Left-Factoring:** `A -> alpha beta1 | alpha beta2` becomes `A -> alpha A'`, `A' -> beta1 | beta2`.
- **$\text{FIRST}(\alpha)$:** Set of terminals that can begin strings derived from $\alpha$ (plus $\epsilon$ if $\alpha \Rightarrow^* \epsilon$).
- **$\text{FOLLOW}(A)$:** Set of terminals (and `$` end-marker) that can appear immediately to the right of $A$ in some derivation.
- **Table Rule:** Place $A \to \alpha$ in `M[A, a]` for every $a \in \text{FIRST}(\alpha)$. If $\epsilon \in \text{FIRST}(\alpha)$, also place $A \to \alpha$ in `M[A, b]` for every $b \in \text{FOLLOW}(A)$. If any cell has $\ge 2$ rules, the grammar is **not LL(1)**.

### Bottom-Up: LR / Shift-Reduce Mechanics
- Uses a stack of `(state, symbol)` pairs and two tables: **`ACTION[state, terminal]`** (`shift s`, `reduce A -> beta`, `accept`, `error`) and **`GOTO[state, nonterminal]`**.
- **Conflicts:**
  - **Shift-Reduce Conflict:** Parser can't decide whether to shift the next token or reduce the current stack top (e.g., dangling `else`).
  - **Reduce-Reduce Conflict:** Two different rules match the stack top with the same lookahead (usually a grammar bug/ambiguity).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **LL(1)** | **L**eft-to-right scan, **L**eftmost derivation, **1** token lookahead. |
| **LR(1)** | **L**eft-to-right scan, **R**ightmost derivation in reverse, **1** token lookahead. |
| **Left Recursion** | A production $A \to A\alpha$ (direct) or $A \Rightarrow^+ A\alpha$ (indirect); fatal for top-down parsers. |
| **$\text{FIRST}(X)$ / $\text{FOLLOW}(A)$** | Sets used to fill LL(1) (and SLR(1)) parsing tables without backtracking. |
| **Handle** | A substring on the stack matching a production's RHS whose reduction is a valid step toward $S$. |
| **Shift / Reduce** | **Shift**: push next token onto stack. **Reduce**: pop RHS $\beta$ and push LHS $A$. |
| **SLR(1) / LALR(1)** | **Simple LR** (uses `FOLLOW` sets for reductions); **Lookahead LR** (merges LR(1) states with identical cores—used by Yacc/Bison). |
| **Pratt Parsing** | Top-down operator-precedence parsing using binding powers; popular for expressions in hand-written parsers. |

## 6. Worked Example / Numerical
**Problem:** Compute `FIRST` and `FOLLOW` sets and build the **LL(1) Parsing Table** for the non-left-recursive expression grammar:
1. $E \to T E'$
2. $E' \to + T E' \mid \epsilon$
3. $T \to \text{id}$

**Step 1: Compute `FIRST` sets**
- $\text{FIRST}(T) = \{\text{id}\}$
- $\text{FIRST}(E) = \text{FIRST}(T) = \{\text{id}\}$
- $\text{FIRST}(E') = \{+, \epsilon\}$

**Step 2: Compute `FOLLOW` sets**
- $\text{FOLLOW}(E) = \{\$\}$ (since $E$ is the start symbol)
- $\text{FOLLOW}(E')$: From $E \to T E'$, $\text{FOLLOW}(E') \supseteq \text{FOLLOW}(E) = \{\$\}$. (From $E' \to + T E'$, adds nothing new.) So $\text{FOLLOW}(E') = \{\$\}$.
- $\text{FOLLOW}(T)$: From $E \to T E'$, everything in $\text{FIRST}(E') \setminus \{\epsilon\} = \{+\}$ is in $\text{FOLLOW}(T)$. Since $\epsilon \in \text{FIRST}(E')$, $\text{FOLLOW}(E) = \{\$\}$ is also in $\text{FOLLOW}(T)$. So $\text{FOLLOW}(T) = \{+, \$\}$.

**Step 3: Build LL(1) Table `M[NonTerminal, Terminal]`**

| Non-Terminal | `id` | `+` | `$` |
| :--- | :--- | :--- | :--- |
| **$E$** | $E \to T E'$ | — | — |
| **$E'$** | — | $E' \to + T E'$ | $E' \to \epsilon$ |
| **$T$** | $T \to \text{id}$ | — | — |

Every cell has at most **1** entry $\implies$ the grammar is **LL(1)**!

**Trace on `id + id $`:**
Stack `[$, E]` $\to$ pop `E`, push `E' T` $\to$ pop `T`, push `id` $\to$ match `id` $\to$ at `+`, `E' -> + T E'` $\to$ match `+` $\to$ `T -> id` $\to$ match `id` $\to$ at `$`, `E' -> epsilon` $\to$ match `$` $\to$ **Accept**.

## 7. Advantages, Disadvantages & Trade-Offs
- **LL(1) / Recursive Descent:** Easy to write by hand, clean error messages (you know exactly what token was expected), easy to attach semantic actions. **Trade-off:** Cannot handle left recursion directly; smaller grammar class than LR(1).
- **LR / LALR(1):** Handles left recursion natively (`E -> E + T`), recognizes a much larger class of deterministic grammars. **Trade-off:** Hard to write by hand (requires generator tools like Bison/Yacc), and error messages can be cryptic ("syntax error, unexpected X, expecting Y or Z").

## 8. Comparison Table
| Parser Type | Derivation | Grammar Power | Left Recursion? | Typical Implementation |
| :--- | :--- | :--- | :---: | :--- |
| **Recursive Descent / LL(1)** | Leftmost | Smallest ($LL(1) \subset LR(1)$) | **No** (must rewrite) | Hand-written / ANTLR (`LL(*)`) |
| **LR(0)** | Rightmost (rev.) | Very small (no lookahead) | Yes | Educational / base for SLR |
| **SLR(1)** | Rightmost (rev.) | Medium (uses `FOLLOW`) | Yes | Simple generated tables |
| **LALR(1)** | Rightmost (rev.) | Large (merges LR(1) cores) | Yes | Yacc, Bison, Menhir |
| **LR(1) (Canonical)** | Rightmost (rev.) | Largest deterministic | Yes | Huge tables; rarely needed over LALR |
| **CYK / Earley / GLR** | Any (general CFG) | **All CFGs** (even ambiguous) | Yes | Tree-sitter (GLR), NLP |

## 9. Real-World Usage
- **Hand-Written Recursive Descent + Pratt Parsing:** Used by **GCC** (C/C++), **Clang**, **`rustc`**, **Go**, and **V8** because it gives total control over error recovery, diagnostics, and context-sensitive syntax.
- **LALR(1) Generators:** **Bison/Yacc** (used by PostgreSQL SQL parser, Ruby MRI, PHP, Bash).
- **LL(*) / Adaptive LL:** **ANTLR4** (used in Apache Hive, Presto/Trino, Solidity, and IDE tooling).
- **GLR (Generalized LR):** **Tree-sitter** (powers syntax highlighting and structural editing in Neovim, Zed, GitHub) because it handles arbitrary/ambiguous grammars and incremental re-parsing.

## 10. Common Misconceptions
1. **"LL(1) and LR(1) recognize the same languages."** — False! Every LL(1) grammar is LR(1), but many LR(1) grammars (such as left-recursive expression grammars) are **not** LL(1). Even for languages, DCFL = LR(1) languages $\supsetneq$ LL(1) languages.
2. **"Parse Tree and Abstract Syntax Tree (AST) are the same thing."** — False! A **Parse Tree** (Concrete Syntax Tree) includes every grammar symbol, punctuation (`;`, `(`, `)`), and intermediate non-terminal (`E'`, `Term`). An **AST** strips syntactic sugar/punctuation and keeps only semantic nodes (`Add(1, Mul(2, 3))`).
3. **"LALR(1) has the exact same power as LR(1)."** — False! Merging LR(1) states with identical item cores never introduces a *shift-reduce* conflict, but it **can** introduce a *reduce-reduce* conflict in rare grammars.
4. **"Left-associative operators require an LR parser."** — False! A hand-written recursive descent parser can parse left-associative operators cleanly using a `while` loop (or Pratt parsing) instead of recursion.

## 11. Quick Revision
- **LL(1):** Top-down, leftmost derivation, 1 lookahead; uses `FIRST`/`FOLLOW`; forbids left recursion and requires left-factoring.
- **LR / LALR(1):** Bottom-up, rightmost derivation in reverse, shift-reduce on stack; allows left recursion.
- **Grammar Hierarchy:** $\text{LR}(0) \subset \text{SLR}(1) \subset \text{LALR}(1) \subset \text{LR}(1)$, and $\text{LL}(1) \subset \text{LR}(1)$.
- **Parse Tree vs. AST:** CST = exact grammar derivation; AST = compact semantic tree.
- **1-Minute Spoken Interview Answer:** "Parsing checks that a token stream matches a context-free grammar and builds an AST. Top-down LL(1) parsers start from the start symbol and predict productions using FIRST and FOLLOW sets; they're easy to write by hand as recursive descent, which is why Clang, rustc, and Go use them, though they can't handle left recursion directly. Bottom-up LR and LALR parsers—used by Yacc and Bison—shift tokens onto a stack and reduce handles back to non-terminals, supporting left recursion and a strictly larger class of grammars. While LALR(1) is the sweet spot for parser generators, hand-written recursive descent with Pratt parsing is favored in modern production compilers for superior error messages."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a Parse Tree (CST) and an Abstract Syntax Tree (AST)?</summary>

- **Concise Answer (2–5 sentences):** A **Parse Tree** (Concrete Syntax Tree) is an exact representation of the grammar's derivation: its root is $S$, internal nodes are every non-terminal (like `Expr`, `Term`, `Expr'`), and leaves are every token including `(`, `)`, and `;`. An **AST** is a condensed tree that drops punctuation and grammar-helper nodes, keeping only meaningful operations and operands (e.g., `+` node with children `a` and `b`).
- **Go Deeper:** Later phases (semantic analysis, IR generation) operate on the AST because it is much smaller, faster to traverse, and independent of grammar refactoring (like left-factoring).
- **Likely Follow-Up:** *When is a CST still useful?* In code formatters (`prettier`, `rustfmt`) and refactoring tools, where comments, whitespace, and exact parentheses must be preserved.
- **Common Trap:** Using "parse tree" and "AST" as synonyms.
</details>

<details>
<summary>2. [Basic] Why can't a top-down LL(1) parser handle left recursion, and how do you fix it?</summary>

- **Concise Answer (2–5 sentences):** In a rule like `E -> E + T`, a top-down parser trying to expand `E` immediately calls `parse_E()` again without consuming any input token, causing infinite recursion (stack overflow). You eliminate direct left recursion `A -> A alpha | beta` by rewriting it into right-recursive form: `A -> beta A'` and `A' -> alpha A' | epsilon`.
- **Go Deeper:** In a hand-written recursive descent parser, instead of creating `A'`, you simply use a `while` loop (`while next == '+' { consume(); right = parse_T(); left = Add(left, right); }`), which also preserves left-associativity!
- **Likely Follow-Up:** *What about indirect left recursion (`A -> B a`, `B -> A b`)?* You order the non-terminals and substitute earlier ones into later ones before applying direct left-recursion elimination.
- **Common Trap:** Thinking left-recursion elimination changes the language—it preserves the *exact* same language, though it alters the parse tree shape (right-associative unless handled in AST building).
</details>

<details>
<summary>3. [Intermediate] Define FIRST and FOLLOW sets and explain when FOLLOW is needed in an LL(1) table.</summary>

- **Concise Answer (2–5 sentences):** $\text{FIRST}(\alpha)$ is the set of terminals that can appear as the first symbol of any string derived from $\alpha$ (plus $\epsilon$ if $\alpha$ is nullable). $\text{FOLLOW}(A)$ is the set of terminals (including `$`) that can appear immediately after $A$ in a valid derivation. You only need $\text{FOLLOW}(A)$ when a production $A \to \alpha$ can derive $\epsilon$ ($\epsilon \in \text{FIRST}(\alpha)$), because then $A$ can vanish and the parser must match whatever comes *after* $A$.
- **Go Deeper:** Specifically, for $A \to \epsilon$, we add $A \to \epsilon$ to `M[A, b]` for every $b \in \text{FOLLOW}(A)$.
- **Likely Follow-Up:** *Can `$` ever appear in a `FIRST` set?* No, `$` is the end-of-input marker, so it only appears in `FOLLOW` sets.
- **Common Trap:** Placing $A \to \alpha$ in `FOLLOW(A)` even when $\alpha$ is *not* nullable.
</details>

<details>
<summary>4. [Intermediate] Explain Shift-Reduce parsing and what causes Shift-Reduce vs. Reduce-Reduce conflicts.</summary>

- **Concise Answer (2–5 sentences):** A shift-reduce parser pushes input tokens onto a stack (**shift**) until the top of the stack matches the RHS of a production, at which point it replaces those symbols with the LHS non-terminal (**reduce**). A **shift-reduce conflict** happens when the parser can validly either shift the next token or reduce the current stack top (like the dangling `else`). A **reduce-reduce conflict** happens when two different rules match the stack top with the same lookahead.
- **Go Deeper:** In Yacc/Bison, shift-reduce conflicts are resolved by default in favor of **shift** (which conveniently solves dangling `else` by attaching `else` to the innermost `if`), whereas reduce-reduce conflicts usually indicate a serious grammar ambiguity.
- **Likely Follow-Up:** *What is a "viable prefix"?* Any prefix of a right-sentential form that can appear on the LR parser's stack without extending past the right end of a handle.
- **Common Trap:** Thinking LR parsers never have conflicts on unambiguous grammars—an unambiguous grammar can still fail to be LR(1) if it requires >1 token of lookahead.
</details>

<details>
<summary>5. [Intermediate] Compare LR(0), SLR(1), LALR(1), and Canonical LR(1).</summary>

- **Concise Answer (2–5 sentences):** LR(0) uses no lookahead for reductions and reduces whenever a state has a completed item, causing frequent conflicts. SLR(1) reduces $A \to \beta$ only if the lookahead is in $\text{FOLLOW}(A)$. Canonical LR(1) embeds exact 1-token lookaheads into every item, giving maximum power but huge tables. LALR(1) merges LR(1) states that have the same item cores, keeping LR(1)-sized tables small (same state count as SLR) while resolving almost all SLR conflicts.
- **Go Deeper:** For a typical C/Pascal-sized grammar, LR(1) might have 10,000+ states, whereas LALR(1) has ~500 states—making LALR(1) the standard for Yacc/Bison.
- **Likely Follow-Up:** *Can merging states in LALR(1) ever create a new shift-reduce conflict?* No! Merging states with identical cores can *never* introduce a shift-reduce conflict—only a reduce-reduce conflict.
- **Common Trap:** Claiming LALR(1) is strictly weaker than SLR(1)—it is strictly *stronger* ($\text{SLR}(1) \subset \text{LALR}(1) \subset \text{LR}(1)$).
</details>

<details>
<summary>6. [Intermediate] Why do most modern compilers (Clang, GCC, rustc, Go) use hand-written Recursive Descent instead of Bison/ANTLR?</summary>

- **Concise Answer (2–5 sentences):** Hand-written recursive descent (often paired with Pratt parsing for expressions) gives complete control over **error recovery and human-friendly diagnostics**, handles language-specific context sensitivity cleanly (like C++ `>>` in templates or Rust lifetimes), and avoids build-time code-generation dependencies.
- **Go Deeper:** When a generated LR table hits an unexpected token, it only knows a set of valid terminal numbers; a hand-written parser knows *which construct* it was parsing (e.g., "expected `;` after `let` statement") and can insert a synthetic token to keep parsing the rest of the file for IDE autocomplete.
- **Likely Follow-Up:** *What is Pratt Parsing?* Top-Down Operator Precedence parsing, where each token has a prefix/infix handler and numeric binding power, avoiding deeply nested `Expr -> Term -> Factor` call chains.
- **Common Trap:** Assuming parser generators are always better or faster than hand-written parsers.
</details>

<details>
<summary>7. [Advanced] How does error recovery work in parsers (Panic Mode vs. Phrase-Level)?</summary>

- **Concise Answer (2–5 sentences):** In **Panic-Mode Recovery**, upon hitting a syntax error, the parser discards tokens until it reaches a **synchronizing token** (like `;` or `}`) that marks a safe statement/block boundary, preventing cascading false errors. In **Phrase-Level Recovery**, the parser performs local edits (inserting a missing `;` or deleting an extra token) to continue building a partial AST.
- **Go Deeper:** Modern IDE-oriented parsers (like `rust-analyzer` or TypeScript) use resilient/lossless syntax trees so that incomplete code (`foo.`) still produces an AST node usable for autocomplete.
- **Likely Follow-Up:** *Why is error recovery important in compilers?* Users expect all syntax errors in a file to be reported in one compile, not one error per compile cycle.
- **Common Trap:** Thinking a parser simply exits on the first syntax error.
</details>

<details>
<summary>8. [Advanced] How does an Earley or GLR parser handle arbitrary (even ambiguous) CFGs?</summary>

- **Concise Answer (2–5 sentences):** **GLR (Generalized LR)** runs an LR state machine, but whenever it encounters a shift-reduce or reduce-reduce conflict, it **forks** the parser stack (using a Graph-Structured Stack to share common prefixes) and explores all branches in parallel. **Earley** is a top-down chart parser that tracks dotted rules `(A -> alpha . beta, start_pos)` across input positions using dynamic programming.
- **Go Deeper:** Both run in $O(n)$ on deterministic grammars and $O(n^3)$ worst-case on arbitrary/ambiguous CFGs, making them ideal for languages like C++ (where `A * B;` is genuinely ambiguous without semantic info) or SQL dialects.
- **Likely Follow-Up:** *What is a Graph-Structured Stack (GSS)?* A DAG that merges identical stack prefixes and suffixes across forked GLR branches to avoid exponential blowup.
- **Common Trap:** Thinking GLR runs in exponential time on ambiguous grammars—with a GSS, it stays $O(n^3)$ (for membership/forest construction).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Eliminate left recursion and left-factor the grammar:
$S \to S a \mid S b \mid c d \mid c e$
- **Solution:**
  1. Eliminate left recursion ($A \to A \alpha_1 \mid A \alpha_2 \mid \beta_1 \mid \beta_2$):
     - $S \to c d S' \mid c e S'$
     - $S' \to a S' \mid b S' \mid \epsilon$
  2. Left-factor $S \to c d S' \mid c e S'$:
     - $S \to c S''$
     - $S'' \to d S' \mid e S'$
     - $S' \to a S' \mid b S' \mid \epsilon$

**Problem 2:** Is the grammar $S \to a S b \mid a b$ LL(1)? Why or why not?
- **Solution:** **No.** Both productions start with `a` ($\text{FIRST}(aSb) = \text{FIRST}(ab) = \{a\}$), so `M[S, a]` has two entries. After left-factoring ($S \to a S'$, $S' \to S b \mid b$), $\text{FIRST}(Sb) = \{a\}$ and $\text{FIRST}(b) = \{b\}$ are disjoint, making the factored grammar **LL(1)**!

## 14. Further Reading
- [Stanford CS143 — Compilers (Parsing Lectures)](https://web.stanford.edu/class/cs143/)
- [Crafting Interpreters — Parsing Expressions](https://craftinginterpreters.com/parsing-expressions.html)
- [Eli Bendersky — Top-Down Operator Precedence (Pratt Parsing)](https://eli.thegreenplace.net/2010/01/02/top-down-operator-precedence-parsing)

---
**Navigation:** [Previous: Lexical Analysis](./05-lexical-analysis.md) | [Module Index](./README.md) | [Next: Symbol Tables and Semantic Analysis](./07-symbol-tables-and-semantic-analysis.md)
