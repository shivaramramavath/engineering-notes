# Context-Free Grammars and Pushdown Automata

> **Summary:** Context-Free Grammars (CFGs) and Pushdown Automata (PDAs) define the class of Context-Free Languages by adding an unbounded LIFO stack to finite automata, enabling nested and recursive syntax.

| Attribute | Details |
| :--- | :--- |
| **Subject** | TOC & Compilers |
| **Level** | Intermediate |
| **Prerequisites** | [Finite Automata and Regular Expressions](./00-finite-automata-and-regular-expressions.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 30–40 min |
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
A **Context-Free Grammar (CFG)** is a 4-tuple $G = (V, \Sigma, R, S)$ where:
- $V$ is a finite set of **non-terminal** (variable) symbols.
- $\Sigma$ is a finite set of **terminal** symbols ($V \cap \Sigma = \emptyset$).
- $R$ is a finite set of **production rules** of the form $A \to \alpha$, where $A \in V$ and $\alpha \in (V \cup \Sigma)^*$.
- $S \in V$ is the **start symbol**.

"Context-free" means the left-hand side of every rule is a single non-terminal $A$—it can be expanded regardless of the symbols surrounding it.

A **Pushdown Automaton (PDA)** is an NFA augmented with an unbounded **stack** (LIFO memory), formally a 6-tuple $(Q, \Sigma, \Gamma, \delta, q_0, F)$ where $\Gamma$ is the stack alphabet and transitions read an input symbol (or $\epsilon$), pop a stack symbol (or $\epsilon$), and push a stack symbol (or $\epsilon$). CFGs and non-deterministic PDAs (NPDAs) recognize the exact same class of **Context-Free Languages (CFLs)**.

## 2. Why It Exists
- **Expressing Nested Structure:** Regular expressions cannot match arbitrarily deep nesting (balanced parentheses, `if { if { ... } }`, JSON objects, arithmetic expressions).
- **Syntax Specification:** Programming language grammars (in BNF/EBNF) are written as CFGs because they cleanly capture hierarchical structure via parse trees.
- **Deterministic Parsing Foundation:** Subclasses of CFGs (like LL(1) and LR(1)) power fast, linear-time compiler parsers.

## 3. Intuition & Analogy
Imagine **Russian nesting dolls** or **tracking open folders**:
- A finite automaton can't remember how many folders you opened if there's no upper limit.
- A **PDA** gives the automaton a **stack of sticky notes**: every time you see `(`, you push a note onto the stack; every time you see `)`, you pop one off. If the stack is empty at the end, the parentheses were balanced!
- A **CFG** is the **blueprint** for building valid nested structures from the top down: "An expression is either a number, or `(expression + expression)`."

## 4. How It Works
A CFG generates strings via **derivations** (producing a **parse tree**), while a PDA recognizes strings by matching input against stack contents:

```mermaid
flowchart LR
    A["CFG G = (V, Sigma, R, S)"] -->|"Eliminate epsilon, unit, useless rules"| B["Chomsky Normal Form (CNF)<br/>A -> BC or A -> a"]
    B -->|"Dynamic Programming"| C["CYK Parser<br/>O(n^3 * |G|)"]
    A -->|"Top-down / Bottom-up simulation"| D["Nondeterministic PDA<br/>(Finite Control + Unbounded Stack)"]
```

- **Leftmost vs. Rightmost Derivation:** Always expanding the leftmost (or rightmost) non-terminal at each step.
- **Ambiguity:** A grammar is **ambiguous** if some string has two or more distinct parse trees (equivalently, two distinct leftmost derivations).
- **Chomsky Normal Form (CNF):** Every production has the form $A \to BC$ (two non-terminals) or $A \to a$ (one terminal), plus optionally $S \to \epsilon$. Any CFG can be converted to CNF, enabling the $O(n^3)$ CYK membership algorithm.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Non-terminal ($V$)** | Placeholder symbol representing a syntactic category (e.g., `Expr`, `Stmt`). |
| **Terminal ($\Sigma$)** | Literal token from the alphabet that appears in the final string. |
| **Parse Tree** | Ordered tree whose root is $S$, internal nodes are non-terminals, and leaves read left-to-right form the derived string. |
| **Ambiguous Grammar** | A CFG where at least one string has $\ge 2$ distinct parse trees (e.g., `E -> E + E | E * E | id`). |
| **Inherently Ambiguous Language** | A CFL for which *every* CFG is ambiguous (e.g., $\{a^i b^j c^k \mid i=j \text{ or } j=k\}$). |
| **DPDA vs. NPDA** | Deterministic PDA allows at most one transition per `(state, input/epsilon, stack-top)`; strictly *weaker* than NPDA! |
| **Chomsky Normal Form (CNF)** | All rules are $A \to BC$ or $A \to a$ (and $S \to \epsilon$ if $\epsilon \in L$). |
| **CFL Pumping Lemma** | Any sufficiently long $w \in L$ ($|w| \ge p$) splits into $uvxyz$ with $|vxy| \le p$, $|vy| \ge 1$, and $uv^i x y^i z \in L$ for all $i \ge 0$. |

## 6. Worked Example / Numerical
**Problem:** Convert the following CFG for balanced/nested `a`s and `b`s into **Chomsky Normal Form (CNF)**:
$$S \to aSb \mid \epsilon$$

**Step 1: Add a new start symbol $S_0$** (so $S$ doesn't appear on the RHS if $\epsilon$ is needed):
- $S_0 \to S$
- $S \to aSb \mid \epsilon$

**Step 2: Eliminate $\epsilon$-productions** (except $S_0 \to \epsilon$):
- $S$ is nullable. Replacing $S$ with $\epsilon$ in $S \to aSb$ gives $ab$; in $S_0 \to S$ gives $S_0 \to \epsilon$.
- Rules become: $S_0 \to S \mid \epsilon$, $S \to aSb \mid ab$.

**Step 3: Eliminate unit productions** ($S_0 \to S$):
- Replace $S_0 \to S$ with all productions of $S$:
- $S_0 \to aSb \mid ab \mid \epsilon$
- $S \to aSb \mid ab$

**Step 4: Replace terminals in mixed/long rules with new non-terminals** ($A \to a$, $B \to b$):
- $S_0 \to A S B \mid A B \mid \epsilon$
- $S \to A S B \mid A B$
- $A \to a$, $B \to b$

**Step 5: Break rules with $>2$ non-terminals on the RHS** ($A S B \to A C$ where $C \to S B$):
- $S_0 \to A C \mid A B \mid \epsilon$
- $S \to A C \mid A B$
- $C \to S B$
- $A \to a$, $B \to b$

Every rule is now in CNF ($X \to YZ$, $X \to t$, or $S_0 \to \epsilon$).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Cleanly models nested/recursive syntax; supports automated parser generation; CNF enables polynomial-time ($O(n^3)$) general parsing via CYK or Earley.
- **Disadvantages:** General CFL parsing is $O(n^3)$—too slow for large source files, so compilers restrict grammars to deterministic subclasses like LL(1) or LALR(1) ($O(n)$). CFLs are **not** closed under intersection or complement, complicating language composition.

## 8. Comparison Table
| Property | Regular Languages (DFA/NFA) | Deterministic CFLs (DPDA) | Context-Free Languages (NPDA/CFG) |
| :--- | :--- | :--- | :--- |
| **Memory Model** | Finite states only | Finite states + 1 deterministic stack | Finite states + 1 non-deterministic stack |
| **Example Language** | $(ab)^*$ | $\{a^n b^n \mid n \ge 0\}$ | $\{w w^R \mid w \in \{a,b\}^*\}$ (palindromes) |
| **Closed Under Union?** | Yes | No | Yes |
| **Closed Under Intersection?** | Yes | No | **No** (closed with Regular!) |
| **Closed Under Complement?** | Yes | **Yes** | **No** |
| **Membership Complexity** | $O(n)$ | $O(n)$ | $O(n^3)$ (CYK / Earley) |

## 9. Real-World Usage
- **Programming Language Grammars:** C, Java, Python, and Rust specify their syntax using CFG-based BNF/EBNF notations.
- **Data Formats:** JSON, XML, and HTML (nested tags) are context-free structures.
- **Parser Generators:** ANTLR (LL(*)), Bison/Yacc (LALR(1)), and Tree-sitter (GLR) take CFG rules and generate parsers.
- **Natural Language Processing:** Constituency parsing in NLP uses probabilistic CFGs (PCFGs) to analyze sentence structure.

## 10. Common Misconceptions
1. **"Deterministic PDAs and Nondeterministic PDAs have the same power."** — False! Unlike DFAs and NFAs, **DPDAs are strictly weaker than NPDAs**. For example, even-length palindromes $\{ww^R\}$ can be recognized by an NPDA (guess the midpoint) but NOT by any DPDA.
2. **"CFLs are closed under intersection."** — False! $\{a^n b^n c^m\} \cap \{a^m b^n c^n\} = \{a^n b^n c^n\}$, which is NOT context-free. (However, the intersection of a CFL and a *Regular* language is always a CFL.)
3. **"Every ambiguous grammar can be rewritten into an unambiguous one."** — False! Some languages are *inherently ambiguous*—every CFG generating them is ambiguous.
4. **"A PDA can count three independent things, like $a^n b^n c^n$."** — False! A single stack can only match two dependent counts (push $a$'s, pop on $b$'s). Matching three ($a^n b^n c^n$) requires two stacks (equivalent to a Turing Machine).

## 11. Quick Revision
- **CFG:** $(V, \Sigma, R, S)$ with single non-terminal on LHS ($A \to \alpha$).
- **PDA:** Finite control + unbounded LIFO stack; NPDA $\equiv$ CFG, while DPDA $\subsetneq$ NPDA.
- **Ambiguity:** Multiple parse trees for the same string; fixed in compilers via precedence/associativity rules.
- **CNF:** Rules are $A \to BC$ or $A \to a$; enables $O(n^3)$ CYK parsing.
- **Closure:** CFLs are closed under union, concatenation, Kleene star, reversal, and intersection with Regular languages—but **NOT** intersection or complement.
- **1-Minute Spoken Interview Answer:** "Context-Free Grammars and Pushdown Automata extend finite automata with an unbounded LIFO stack, allowing them to recognize nested and recursive structures like balanced parentheses or arithmetic expressions. Unlike finite automata, deterministic PDAs are strictly weaker than nondeterministic PDAs—for instance, recognizing palindromes requires guessing the midpoint nondeterministically. In compilers, we use CFGs to specify language syntax, resolve ambiguities like operator precedence, and restrict the grammar to deterministic subclasses like LL(1) or LR(1) so parsing runs in linear $O(n)$ time instead of the general $O(n^3)$ CYK bound."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why are Pushdown Automata needed when we already have Finite Automata?</summary>

- **Concise Answer (2–5 sentences):** Finite automata have fixed, bounded memory and cannot track arbitrarily deep nesting or match equal counts of symbols like $a^n b^n$. A Pushdown Automaton adds an unbounded LIFO stack, enabling it to push symbols on the way in and pop them on the way out.
- **Go Deeper:** In compiler design, this is why lexical analysis (tokens, identifiers) uses finite automata/regexes, while syntax analysis (nested expressions, blocks, function calls) requires CFGs and PDAs.
- **Likely Follow-Up:** *What happens if you give a PDA a second stack?* A 2-stack PDA has the full computational power of a Turing Machine.
- **Common Trap:** Thinking a PDA can access elements deep inside the stack—it can only inspect, pop, and push at the *top* of the stack.
</details>

<details>
<summary>2. [Basic] What is an ambiguous grammar, and how do you fix it for arithmetic expressions?</summary>

- **Concise Answer (2–5 sentences):** A grammar is ambiguous if at least one string has two or more distinct parse trees. For example, `E -> E + E | E * E | id` parses `id + id * id` in two ways. We fix it by introducing separate non-terminals per precedence level (`Expr -> Expr + Term | Term`, `Term -> Term * Factor | Factor`) and enforcing left-recursion for left-associativity.
- **Go Deeper:** Another classic example is the "dangling else" problem (`if E then if E then S else S`), which is resolved either by rewriting the grammar to match `else` with the closest `if` or via parser-generator precedence rules.
- **Likely Follow-Up:** *Is it decidable whether an arbitrary CFG is ambiguous?* No, checking ambiguity of an arbitrary CFG is undecidable.
- **Common Trap:** Confusing *ambiguity* (multiple parse trees) with *multiple derivations* (every grammar has both a leftmost and rightmost derivation for the same parse tree).
</details>

<details>
<summary>3. [Intermediate] Why is a DPDA strictly weaker than an NPDA, unlike DFA vs. NFA?</summary>

- **Concise Answer (2–5 sentences):** In a finite automaton, you can track all active states simultaneously as a subset because the state set is finite. In a PDA, different nondeterministic branches can have completely different unbounded stack contents, so a single deterministic stack cannot simulate all branches at once.
- **Go Deeper:** Concrete proof: the language of even-length palindromes $L = \{w w^R \mid w \in \{a, b\}^*\}$ is accepted by an NPDA (nondeterministically guess the center and start popping) but cannot be accepted by any DPDA.
- **Likely Follow-Up:** *What class of languages do DPDAs recognize?* Deterministic Context-Free Languages (DCFLs), which are closed under complement and parseable in $O(n)$ time.
- **Common Trap:** Assuming Kleene/Rabin-Scott equivalence ("deterministic = nondeterministic") holds for PDAs just because it holds for FAs.
</details>

<details>
<summary>4. [Intermediate] Prove that Context-Free Languages are NOT closed under intersection.</summary>

- **Concise Answer (2–5 sentences):** Consider $L_1 = \{a^n b^n c^m \mid n, m \ge 0\}$ and $L_2 = \{a^m b^n c^n \mid n, m \ge 0\}$. Both are context-free (a PDA can match $a$'s with $b$'s in $L_1$, and $b$'s with $c$'s in $L_2$). However, their intersection is $L_1 \cap L_2 = \{a^n b^n c^n \mid n \ge 0\}$, which is known to be non-context-free by the CFL Pumping Lemma.
- **Go Deeper:** By De Morgan's Law ($L_1 \cap L_2 = \overline{\overline{L_1} \cup \overline{L_2}}$), since CFLs *are* closed under union, non-closure under intersection immediately implies CFLs are also **not** closed under complement.
- **Likely Follow-Up:** *What about the intersection of a CFL and a Regular language?* That *is* always a CFL, proven by running the PDA and DFA in parallel (product construction).
- **Common Trap:** Thinking CFLs are closed under intersection because Regular languages are.
</details>

<details>
<summary>5. [Intermediate] What is Chomsky Normal Form (CNF) and why is it important?</summary>

- **Concise Answer (2–5 sentences):** A CFG is in Chomsky Normal Form if every production is either $A \to BC$ (two non-terminals) or $A \to a$ (one terminal), with $S \to \epsilon$ allowed only for the start symbol. CNF guarantees every parse tree is a binary tree of height at most $2n-1$, which enables the $O(n^3)$ CYK dynamic programming parsing algorithm.
- **Go Deeper:** Converting to CNF follows a fixed order: add new start $S_0$, eliminate $\epsilon$-rules, eliminate unit rules ($A \to B$), isolate terminals in long rules, and binarize rules of length $\ge 3$.
- **Likely Follow-Up:** *How long is a derivation in CNF for a string of length $n \ge 1$?* Exactly $2n - 1$ steps ($n-1$ binary splits + $n$ terminal productions).
- **Common Trap:** Eliminating unit rules *before* $\epsilon$-rules, which can reintroduce new unit rules when non-terminals become nullable.
</details>

<details>
<summary>6. [Intermediate] How does the CFL Pumping Lemma differ from the Regular Pumping Lemma?</summary>

- **Concise Answer (2–5 sentences):** The Regular Pumping Lemma splits $w = xyz$ with one pumped substring $y$. The CFL Pumping Lemma splits $w = uvxyz$ with *two* coupled pumped substrings $v$ and $y$, satisfying $|vxy| \le p$, $|vy| \ge 1$, and $uv^i x y^i z \in L$ for all $i \ge 0$.
- **Go Deeper:** Intuitively, in a large enough parse tree, some non-terminal $A$ must repeat along a root-to-leaf path, producing an outer pair $(v, y)$ that grows or shrinks together whenever $A$ is substituted into itself.
- **Likely Follow-Up:** *Why does $|vxy| \le p$ hold?* Because the repeated non-terminal $A$ is chosen near the bottom of the parse tree, so the subtree rooted at the upper $A$ has height at most $p$ (in CNF), bounding its yield $vxy$ to length $\le 2^{p-1}$ (or $p$ in the standard formulation).
- **Common Trap:** Forgetting that $v$ and $y$ are pumped *together* ($v^i$ and $y^i$ with the same $i$) and that one of $v$ or $y$ can be empty (just not both: $|vy| \ge 1$).
</details>

<details>
<summary>7. [Advanced] How does the CYK algorithm parse a string in $O(n^3)$ time?</summary>

- **Concise Answer (2–5 sentences):** CYK (Cocke-Younger-Kasami) is a bottom-up dynamic programming algorithm that requires the grammar in CNF. It fills an $n \times n$ table where `table[i][j]` stores all non-terminals that can derive the substring `w[i..j]`, combining pairs `(w[i..k], w[k+1..j])` via rules $A \to BC$.
- **Go Deeper:** For each substring length $l = 2 \dots n$, start index $i$, and split point $k$, it checks if $B \in \text{table}[i][k]$ and $C \in \text{table}[k+1][i+l-1]$ for any rule $A \to BC$. This gives $O(n^3 \cdot |G|)$ time and $O(n^2)$ space.
- **Likely Follow-Up:** *Why don't compilers use CYK for Java or C++?* $O(n^3)$ is far too slow for a 10,000-line file ($10^{12}$ operations), whereas LL/LR parsers run in $O(n)$.
- **Common Trap:** Trying to run CYK on a grammar that still has $\epsilon$-rules or rules of length 3 without converting to CNF first.
</details>

<details>
<summary>8. [Advanced] Compare acceptance by final state vs. acceptance by empty stack in a PDA.</summary>

- **Concise Answer (2–5 sentences):** A PDA can accept either by reaching a state in $F$ when the input finishes, or by emptying its stack when the input finishes. For NPDAs, the two definitions are equivalent in expressive power—any final-state NPDA can be converted to an empty-stack NPDA and vice versa.
- **Go Deeper:** However, for **DPDAs**, acceptance by empty stack is strictly *weaker* than acceptance by final state! An empty-stack DPDA cannot accept any language where one valid string is a proper prefix of another (the prefix property), because once the stack empties, the machine cannot continue.
- **Likely Follow-Up:** *How do you convert a final-state NPDA to an empty-stack NPDA?* Add a new bottom-of-stack marker $Z_0$, and add $\epsilon$-transitions from every accepting state to a "drain" state that pops everything until empty.
- **Common Trap:** Assuming empty-stack and final-state equivalence holds for DPDAs as well as NPDAs.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Write a CFG for $L = \{a^i b^j c^k \mid i = j \text{ or } j = k,\; i,j,k \ge 0\}$.
- **Solution:** Since CFLs are closed under union, split into $S \to S_1 \mid S_2$:
  - $S_1 \to A C$ where $A \to aAb \mid \epsilon$ and $C \to cC \mid \epsilon$ (handles $i = j$)
  - $S_2 \to X B$ where $X \to aX \mid \epsilon$ and $B \to bBc \mid \epsilon$ (handles $j = k$)
  *(Note: $L$ is a classic example of an inherently ambiguous CFL because strings with $i = j = k$ can be derived via both $S_1$ and $S_2$.)*

**Problem 2:** Show that $L = \{w w \mid w \in \{a, b\}^*\}$ is NOT context-free using the CFL Pumping Lemma.
- **Solution:** Assume $L$ is context-free with pumping length $p$. Pick $s = a^p b^p a^p b^p \in L$. Any split $s = uvxyz$ with $|vxy| \le p$ and $|vy| \ge 1$ must have $vxy$ contained within at most two adjacent blocks (e.g., first $a^p b^p$, middle $b^p a^p$, or last $a^p b^p$). Pumping down ($i = 0$, removing $vy$) changes the character counts in only one half (or breaks the boundary), making it impossible for the resulting string $uxz$ to have the form $ww$. Thus $L$ is not context-free.

## 14. Further Reading
- [MIT OpenCourseWare 18.404J — Context-Free Languages (Lecture Notes)](https://ocw.mit.edu/courses/18-404j-theory-of-computation-fall-2020/)
- [Stanford CS103 — Context-Free Grammars](https://web.stanford.edu/class/cs103/)
- [Wikipedia — Chomsky Normal Form & CYK Algorithm](https://en.wikipedia.org/wiki/CYK_algorithm)

---
**Navigation:** [Previous: Finite Automata and Regular Expressions](./00-finite-automata-and-regular-expressions.md) | [Module Index](./README.md) | [Next: Turing Machines and Decidability](./02-turing-machines-and-decidability.md)
