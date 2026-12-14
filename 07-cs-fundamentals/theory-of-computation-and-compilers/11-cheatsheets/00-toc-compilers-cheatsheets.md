# TOC & Compilers Cheatsheets

> **Summary:** High-density quick-reference tables, formulas, and decision checklists covering Theory of Computation and Compiler Design.

---

## 1. Chomsky Hierarchy & Machine Equivalence

| Type | Language Class | Grammar Production Form | Recognizer | Example |
| :---: | :--- | :--- | :--- | :--- |
| **Type 3** | Regular | $A \to aB \mid a$ (right-linear) | DFA / NFA / RegEx | $(ab)^*$ |
| **Type 2** | Context-Free (CFL) | $A \to \gamma$ ($\gamma \in (V \cup \Sigma)^*$) | NPDA (DPDA $\subsetneq$ NPDA) | $\{a^n b^n \mid n \ge 0\}$ |
| **Type 1** | Context-Sensitive (CSL) | $\alpha A \beta \to \alpha \gamma \beta$ ($|\gamma| \ge 1$) | Linear Bounded Automaton (LBA) | $\{a^n b^n c^n \mid n \ge 0\}$ |
| **Type 0** | Recursively Enumerable (RE) | $\alpha \to \beta$ ($\alpha \ne \epsilon$) | Turing Machine (TM) | $\text{HALT}_{\text{TM}}$ |

---

## 2. Closure & Decidability Matrix

| Operation / Problem | Regular | DCFL | CFL | Decidable | RE |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Union ($L_1 \cup L_2$)** | Yes | **No** | Yes | Yes | Yes |
| **Intersection ($L_1 \cap L_2$)** | Yes | **No** | **No** | Yes | Yes |
| **Complement ($\overline{L}$)** | Yes | **Yes** | **No** | Yes | **No** |
| **Concatenation & Star** | Yes | **No** | Yes | Yes | Yes |
| **Intersection with Regular** | Yes | Yes | **Yes** | Yes | Yes |
| **Membership ($w \in L$?)** | Yes ($O(n)$) | Yes ($O(n)$) | Yes ($O(n^3)$) | Yes | Semi-decidable |
| **Emptiness ($L = \emptyset$?)** | Yes | Yes | Yes | **No** | **No** |
| **Equivalence ($L_1 = L_2$?)** | Yes | **Yes** (Sénizergues) | **No** | **No** | **No** |

---

## 3. Pumping Lemmas (Side-by-Side)

| Feature | Regular Pumping Lemma | CFL Pumping Lemma |
| :--- | :--- | :--- |
| **String Split ($|w| \ge p$)** | $w = xyz$ | $w = uvxyz$ |
| **Length Bound** | $|xy| \le p$ | $|vxy| \le p$ |
| **Non-Empty Pump** | $|y| \ge 1$ | $|vy| \ge 1$ (either $v$ or $y$ may be $\epsilon$, not both) |
| **Pumping Condition** | $xy^i z \in L\;\;\forall i \ge 0$ | $uv^i x y^i z \in L\;\;\forall i \ge 0$ |
| **Usage** | **Only** to prove non-regularity (contradiction) | **Only** to prove non-CFL (contradiction) |

---

## 4. Complexity Classes Quick Reference

```text
P  <=  NP  <=  PSPACE  <=  EXPTIME
       |
   NP-Complete  (in NP AND NP-Hard; e.g., SAT, 3-SAT, Clique, Vertex Cover, TSP-Decision)
       |
   NP-Hard      (all NP reduces to it; need NOT be in NP; e.g., TSP-Opt, HALT_TM)
```

- **2-Step NP-Completeness Proof:** (1) Show $X \in \text{NP}$ (poly-size certificate + poly-time verifier). (2) Reduce **known NPC $\le_p X$**.
- **Sharp Boundaries:** `2-SAT` $\in \text{P}$ vs. `3-SAT` $\in \text{NPC}$; `Shortest Path` $\in \text{P}$ vs. `Longest Path` $\in \text{NPC}$; `Eulerian Tour` $\in \text{P}$ vs. `Hamiltonian Cycle` $\in \text{NPC}$; `0/1 Knapsack` is **weakly NPC** ($O(nW)$ is pseudo-polynomial).

---

## 5. Compiler Pipeline & Phase Error Map

| Phase | Stage | Input $\to$ Output | Typical Errors Caught |
| :--- | :--- | :--- | :--- |
| **1. Lexer** | Front-End | Chars $\to$ Tokens | Illegal character, unterminated string |
| **2. Parser** | Front-End | Tokens $\to$ CST / AST | Missing `;`, unmatched `(`, unexpected token |
| **3. Semantic** | Front-End | AST $\to$ Typed AST | Undeclared var, type mismatch, bad `return` |
| **4. IR Gen** | Front-End | Typed AST $\to$ TAC / SSA | (Internal lowering) |
| **5. Optimiser** | Middle-End | SSA IR $\to$ Optimised SSA | (Warnings: unreachable code, constant div-by-0) |
| **6. Code Gen** | Back-End | SSA IR $\to$ Machine Code | Out of stack/code limits, inline asm errors |

---

## 6. LL(1) & LR Parsing Rules

### Left-Recursion Elimination & Left-Factoring
- **Direct Left Recursion:** $A \to A\alpha \mid \beta \implies A \to \beta A',\; A' \to \alpha A' \mid \epsilon$.
- **Left-Factoring:** $A \to \alpha \beta_1 \mid \alpha \beta_2 \implies A \to \alpha A',\; A' \to \beta_1 \mid \beta_2$.

### `FIRST` & `FOLLOW` Rules
1. $\text{FIRST}(a) = \{a\}$ for terminal $a$.
2. If $X \to Y_1 Y_2 \dots Y_k$, add $\text{FIRST}(Y_1) \setminus \{\epsilon\}$; if $\epsilon \in \text{FIRST}(Y_1)$, continue to $Y_2$, etc. Add $\epsilon$ iff all $Y_i$ are nullable.
3. $\$\in \text{FOLLOW}(S)$ for start symbol $S$.
4. For $A \to \alpha B \beta$: $\text{FOLLOW}(B) \supseteq \text{FIRST}(\beta) \setminus \{\epsilon\}$; if $\beta \Rightarrow^* \epsilon$, also $\text{FOLLOW}(B) \supseteq \text{FOLLOW}(A)$.

### Parser Hierarchy
$$\text{LL}(1) \subset \text{LR}(1), \qquad \text{LR}(0) \subset \text{SLR}(1) \subset \text{LALR}(1) \subset \text{LR}(1)$$

---

## 7. SSA, Optimisations & Back-End Formulas

- **Basic Block Leaders:** (1) First instruction, (2) Any jump/branch target, (3) Any instruction immediately after a jump/branch.
- **$\phi$-Node Placement:** At the **Iterated Dominance Frontier ($\text{DF}^+$)** of blocks defining a variable.
- **Key Optimisations:**
  - *Local/Scalar:* Constant Folding, Constant Propagation, Copy Propagation, Algebraic Simplification, Strength Reduction (`x * 8` $\to$ `x << 3`).
  - *Global/Loop:* CSE, GVN, DCE, LICM (requires 0-trip safety), Function Inlining.
- **Liveness Dataflow Equations:**
  - $\text{LiveOut}[B] = \bigcup_{S \in \text{succ}(B)} \text{LiveIn}[S]$
  - $\text{LiveIn}[B] = \text{Use}[B] \cup (\text{LiveOut}[B] \setminus \text{Def}[B])$
- **Register Allocation:**
  - *Chaitin-Briggs:* Simplify degree $< K$ nodes $\to$ push stack; if stuck, pick min(`spill_cost / degree`) $\to$ pop & color.
  - *Linear Scan:* Sort live intervals `[start, end]`, greedily assign in $O(n \log n)$ (JITs).

---
**Navigation:** [Module Index](../README.md) | [Interview Bank](../10-interview-bank/README.md)
