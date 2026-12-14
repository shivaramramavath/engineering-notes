# TOC & Compilers Interview Question Bank

> **Target Count:** 68 graded `<details>` Q&As + 30 rapid-fire one-liners | **Editorial Judgement:** Core / Common / Advanced

## 1. How to Structure Your Answer
1. **Direct Answer First:** State the definition or outcome in 1–2 sentences.
2. **Mechanism:** Explain how it works internally or give a concrete example.
3. **Trade-Offs ("It Depends"):** Name the deciding factors, complexity bounds, and edge cases.

## 2. Rapid-Fire One-Liners
| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 1 | Are NFAs more powerful than DFAs? | No; both recognize the exact same class of Regular Languages, though NFAs can be exponentially smaller. |
| 2 | What is the worst-case state blowup from NFA ($k$ states) to DFA? | $2^k$ states via Subset Construction. |
| 3 | Can the Pumping Lemma prove a language *is* regular? | No; it is only a necessary condition used by contradiction to prove non-regularity. |
| 4 | Which theorem gives the exact minimum DFA state count? | The Myhill-Nerode Theorem (number of prefix equivalence classes). |
| 5 | Are DPDAs equivalent in power to NPDAs? | No; DPDAs are strictly weaker (e.g., even-length palindromes need an NPDA). |
| 6 | Are CFLs closed under intersection and complement? | No (though the intersection of a CFL with a Regular language *is* a CFL). |
| 7 | What is the time complexity of the CYK algorithm? | $O(n^3 \cdot |G|)$ using a CFG in Chomsky Normal Form. |
| 8 | What is the difference between Decidable and RE? | Decidable TMs always halt on all inputs; RE TMs accept $w \in L$ and may loop forever on $w \notin L$. |
| 9 | What does Rice's Theorem say? | Every non-trivial semantic property of $L(M)$ for a Turing Machine $M$ is undecidable. |
| 10 | If $L$ and $\overline{L}$ are both RE, what is $L$? | Decidable (run both recognizers in parallel). |
| 11 | What does NP stand for? | Nondeterministic Polynomial time (NOT "Non-Polynomial"). |
| 12 | What is an NP-Complete problem? | A decision problem that is both in NP and NP-Hard. |
| 13 | Can an NP-Hard problem be outside NP? | Yes—for example, TSP optimization or the undecidable Halting Problem. |
| 14 | Why doesn't $O(nW)$ Knapsack DP prove $\text{P} = \text{NP}$? | $W$ is exponential in its bit-length $\log_2 W$, so $O(nW)$ is pseudo-polynomial. |
| 15 | How does a shared IR solve the $M \times N$ compiler problem? | $M$ front-ends + $N$ back-ends = $M + N$ components instead of $M \times N$. |
| 16 | What is Maximal Munch in a lexer? | Always matching the longest possible valid token prefix. |
| 17 | How are ties broken if two token patterns match the same length? | By rule priority (e.g., keywords listed before generic identifiers). |
| 18 | What is the difference between a Parse Tree (CST) and an AST? | CST includes every grammar symbol and punctuation; AST keeps only semantic operators/operands. |
| 19 | Why is left recursion fatal for top-down LL parsers? | Expanding $A \to A\alpha$ recurses infinitely without consuming any input token. |
| 20 | When is $\text{FOLLOW}(A)$ used in an LL(1) parsing table? | When a production $A \to \alpha$ is nullable ($\epsilon \in \text{FIRST}(\alpha)$). |
| 21 | Which is larger: LL(1), SLR(1), LALR(1), or LR(1)? | $\text{LL}(1) \subset \text{LR}(1)$, and $\text{LR}(0) \subset \text{SLR}(1) \subset \text{LALR}(1) \subset \text{LR}(1)$. |
| 22 | What data structure supports nested scopes and shadowing? | A stack of hash tables (or parent-linked scope tree) in the Symbol Table. |
| 23 | Static vs. Dynamic scoping? | Static resolves names via lexical source nesting; Dynamic resolves via the runtime call stack. |
| 24 | What is a Basic Block? | Maximal straight-line code with one entry (top) and one exit (bottom). |
| 25 | What defines Static Single Assignment (SSA) form? | Every variable has exactly one static assignment, using $\phi$ nodes at CFG merges. |
| 26 | Where are $\phi$ nodes placed in Minimal SSA? | At the Iterated Dominance Frontier ($\text{DF}^+$) of defining blocks. |
| 27 | What is Liveness Analysis used for? | Building the interference graph for register allocation and dead-code elimination. |
| 28 | What is Chaitin-Briggs register allocation? | A polynomial-time $K$-coloring heuristic on the interference graph with stack spilling. |
| 29 | Why do JITs often prefer Linear Scan over Graph Coloring? | $O(n \log n)$ compile speed beats $O(V^2)$ coloring on the runtime critical path. |
| 30 | What is the Phase-Ordering Problem in the back-end? | Pre-RA scheduling increases register pressure (spills); post-RA scheduling hits false register dependencies. |

---

## 3. Questions by Topic & Difficulty

### Topic 1: Finite Automata & Regular Expressions (Questions 1–9)

<details>
<summary>1. [Basic] Define a DFA formally and explain how it processes an input string.</summary>

- **Concise Answer:** A DFA is a 5-tuple $(Q, \Sigma, \delta, q_0, F)$ where $\delta: Q \times \Sigma \to Q$ maps each `(state, symbol)` pair to a single next state. Starting at $q_0$, it reads one symbol at a time, updates its state via $\delta$, and accepts iff the final state after the last symbol is in $F$.
- **Go Deeper:** Because $\delta$ is a total function, every DFA processes a string of length $n$ in exact $O(n)$ time and $O(1)$ auxiliary space.
- **Likely Follow-Up:** *What happens if a transition is missing in a diagram?* It implicitly goes to a non-accepting dead/trap state.
- **Common Trap:** Allowing $\epsilon$-transitions or multiple outgoing arrows on the same symbol in a DFA.
</details>

<details>
<summary>2. [Basic] Why are NFAs and DFAs equivalent in expressive power?</summary>

- **Concise Answer:** Every DFA is already a restricted NFA, and every NFA with $k$ states can be converted into an equivalent DFA with at most $2^k$ states via Subset Construction. Thus both recognize the exact same class of Regular Languages.
- **Go Deeper:** Each DFA state represents the subset of NFA states reachable after reading the current prefix (including $\epsilon$-closures).
- **Likely Follow-Up:** *Why use NFAs if DFAs are $O(n)$?* Thompson's construction builds an $O(|R|)$-state $\epsilon$-NFA directly from a regex $R$, whereas a DFA can blow up exponentially.
- **Common Trap:** Claiming NFAs can recognize non-regular languages.
</details>

<details>
<summary>3. [Basic] Give a regular expression and DFA idea for binary strings divisible by 2.</summary>

- **Concise Answer:** Binary strings divisible by 2 simply end in `0` (or `"0"` alone), so the regex is `(0|1)*0`. A 2-state DFA tracks whether the last bit seen was `0` (accepting) or `1` (non-accepting).
- **Go Deeper:** In general, divisibility by $m$ in base $b$ requires at most $m$ states (tracking remainder $r \leftarrow (b \cdot r + d) \bmod m$).
- **Likely Follow-Up:** *Is the set of binary strings representing prime numbers regular?* No—proved via the Pumping Lemma / Dirichlet's theorem.
- **Common Trap:** Forgetting that `"0"` itself is divisible by 2.
</details>

<details>
<summary>4. [Intermediate] Walk through Thompson's Construction for converting a regex to an $\epsilon$-NFA.</summary>

- **Concise Answer:** Thompson's Construction recursively builds small $\epsilon$-NFAs with one start and one accept state for base characters, then combines them using $\epsilon$-transitions for concatenation (connect accept to start), union (new start splitting via $\epsilon$ to both, both joining via $\epsilon$ to new accept), and Kleene star (loopback $\epsilon$ + bypass $\epsilon$).
- **Go Deeper:** It guarantees at most $2|R|$ states and $O(|R|)$ transitions, making NFA simulation $O(|R| \cdot n)$ worst-case.
- **Likely Follow-Up:** *How do you convert the resulting $\epsilon$-NFA to a DFA?* Compute $\epsilon$-closure($q_0$) as the start state and apply Subset Construction.
- **Common Trap:** Omitting the $\epsilon$ bypass arrow in Kleene star $R^*$ (which would forbid matching $\epsilon$).
</details>

<details>
<summary>5. [Intermediate] Prove $\{a^n b^n \mid n \ge 0\}$ is not regular using the Pumping Lemma.</summary>

- **Concise Answer:** Assume $L$ is regular with pumping length $p$. Choose $w = a^p b^p \in L$. For any split $w = xyz$ with $|xy| \le p$ and $|y| \ge 1$, $y$ lies entirely in the `a` block ($y = a^k$, $k \ge 1$). Pumping with $i = 2$ gives $xy^2 z = a^{p+k} b^p \notin L$, contradicting the Pumping Lemma.
- **Go Deeper:** Notice why $|xy| \le p$ is essential: it forces $y$ into the first $p$ characters (all `a`s) so we don't have to worry about $y$ straddling `a`s and `b`s.
- **Likely Follow-Up:** *What if we used $i = 0$ instead of $i = 2$?* $xy^0 z = a^{p-k} b^p \notin L$ also works!
- **Common Trap:** Choosing $w = a^n b^n$ without tying $n$ to $p$, or assuming a specific split $xyz$.
</details>

<details>
<summary>6. [Intermediate] How do you construct the DFA for $L_1 \cap L_2$ or $\overline{L}$?</summary>

- **Concise Answer:** For complement $\overline{L}$, take a complete DFA for $L$ and flip accepting and non-accepting states ($F' = Q \setminus F$). For intersection $L_1 \cap L_2$, use **product construction** with states $Q_1 \times Q_2$, start $(q_{0,1}, q_{0,2})$, transitions $\delta((p, q), a) = (\delta_1(p, a), \delta_2(q, a))$, and accept set $F_1 \times F_2$.
- **Go Deeper:** For $L_1 \cup L_2$ via product construction, use accept set $(F_1 \times Q_2) \cup (Q_1 \times F_2)$.
- **Likely Follow-Up:** *Why can't you flip final states on an NFA to get $\overline{L}$?* An NFA accepts if *at least one* path accepts, so flipping final states accepts strings that have *at least one* non-accepting path, not *zero* accepting paths.
- **Common Trap:** Forgetting to complete partial DFAs (adding the trap state) before complementing.
</details>

<details>
<summary>7. [Intermediate] Explain the Myhill-Nerode Theorem and how it relates to DFA minimization.</summary>

- **Concise Answer:** Two strings $x, y$ are Myhill-Nerode equivalent ($x \equiv_L y$) if for all suffixes $z$, $xz \in L \iff yz \in L$. The theorem states $L$ is regular iff $\equiv_L$ has finitely many equivalence classes, and this count equals the exact number of states in the unique minimal DFA.
- **Go Deeper:** Hopcroft's $O(|Q| \log |Q|)$ algorithm and Moore's $O(|Q|^2)$ table-filling algorithm compute these exact equivalence classes by merging indistinguishable states.
- **Likely Follow-Up:** *Are two minimal DFAs for the same language always identical?* Yes, up to state renaming (isomorphism).
- **Common Trap:** Thinking Pumping Lemma is "if and only if"—only Myhill-Nerode is both necessary and sufficient.
</details>

<details>
<summary>8. [Advanced] Give a language that satisfies the Pumping Lemma but is NOT regular.</summary>

- **Concise Answer:** Consider $L = \{a^i b^j c^k \mid i,j,k \ge 0,\; \text{if } i = 1 \text{ then } j = k\}$. It is non-regular (intersecting with $a b^* c^*$ gives $ab^n c^n$), yet it satisfies the Pumping Lemma with $p = 2$ (strings starting with $a^0$ or $a^{\ge 2}$ can pump the first symbol freely, and for $a^1 b^j c^j$ you can pump $y = a$ with $i=0$ or $i \ge 2$ to escape the $i=1$ condition!).
- **Go Deeper:** This proves the Pumping Lemma is strictly a *necessary* condition for regularity, not sufficient.
- **Likely Follow-Up:** *How DO you prove $L$ is non-regular then?* Intersect $L$ with the regular language $a b^* c^*$ (regular languages are closed under intersection) and pump $a b^n c^n$, or use Myhill-Nerode.
- **Common Trap:** Claiming the Pumping Lemma is an "if and only if" characterization.
</details>

<details>
<summary>9. [Advanced] Why do backtracking regex engines suffer from ReDoS, and how does Thompson's NFA simulation prevent it?</summary>

- **Concise Answer:** Backtracking engines (PCRE, Python, JS) do DFS over ambiguous NFA paths, taking $O(2^n)$ time on patterns like `(a+)+b` against `aaa...c`. Thompson's NFA simulation tracks the *set* of all active NFA states at each character in lockstep, guaranteeing $O(|R| \cdot n)$ worst-case time.
- **Go Deeper:** Engines like `RE2` and `ripgrep` combine Thompson's simulation with a lazy DFA cache for near-$O(n)$ speed, at the cost of disallowing backreferences (`\1`).
- **Likely Follow-Up:** *What class of languages do regexes with backreferences recognize?* Beyond Context-Free! (E.g., `(.*)\1` matches $\{ww\}$, which isn't even a CFL.)
- **Common Trap:** Assuming `/regex/` in JavaScript or Python runs in linear time.
</details>

---

### Topic 2: Context-Free Grammars & PDAs (Questions 10–17)

<details>
<summary>10. [Basic] What distinguishes a Context-Free Grammar from a Regular Grammar?</summary>

- **Concise Answer:** A CFG allows productions $A \to \alpha$ where $\alpha$ can contain arbitrary combinations of terminals and non-terminals (including center-embedding like $S \to aSb$), whereas a Regular Grammar restricts productions to right-linear ($A \to aB \mid a$) or left-linear ($A \to Ba \mid a$) form.
- **Go Deeper:** Center-embedding ($S \to aSb$) requires an unbounded stack to match outer `a`s with `b`s, which exceeds finite automata.
- **Likely Follow-Up:** *If a CFG has both left-linear and right-linear rules (e.g., $S \to aSb$), is it regular?* Not necessarily—mixing left and right recursion creates non-regular CFLs like $\{a^n b^n\}$.
- **Common Trap:** Thinking every CFG is non-regular—every regular language *is* also context-free ($\text{REG} \subset \text{CFL}$).
</details>

<details>
<summary>11. [Basic] What is an ambiguous CFG, and how does ambiguity affect compilers?</summary>

- **Concise Answer:** A CFG is ambiguous if some string has two or more distinct parse trees. In a compiler, ambiguity means an expression like `1 + 2 * 3` or `if (a) if (b) s1 else s2` has two different meanings, so the compiler wouldn't know which AST/code to generate.
- **Go Deeper:** Ambiguity is resolved either by rewriting the grammar (precedence levels, associativity) or by parser-generator precedence declarations (`%left`, `%right` in Bison).
- **Likely Follow-Up:** *Is there an algorithm to check if any arbitrary CFG is ambiguous?* No, CFG ambiguity is undecidable.
- **Common Trap:** Confusing "two derivations" (leftmost vs. rightmost of the *same* tree) with "two parse trees."
</details>

<details>
<summary>12. [Intermediate] Why is DPDA strictly weaker than NPDA?</summary>

- **Concise Answer:** Unlike DFAs and NFAs, a deterministic PDA cannot simulate all nondeterministic stack branches simultaneously because each branch can have a completely different unbounded stack. For instance, $\{ww^R \mid w \in \{a, b\}^*\}$ (even palindromes) is accepted by an NPDA (guess the midpoint) but not by any DPDA.
- **Go Deeper:** If you add a distinct center marker `#` ($\{w\#w^R\}$), it becomes deterministic (DCFL) because the DPDA knows exactly when to stop pushing and start popping.
- **Likely Follow-Up:** *Are DCFLs closed under complement?* Yes! (Unlike general CFLs, which are *not* closed under complement.)
- **Common Trap:** Assuming determinism = nondeterminism for PDAs.
</details>

<details>
<summary>13. [Intermediate] Explain the 5 steps to convert a CFG to Chomsky Normal Form (CNF).</summary>

- **Concise Answer:** (1) Add new start symbol $S_0 \to S$; (2) Eliminate $\epsilon$-productions ($A \to \epsilon$); (3) Eliminate unit productions ($A \to B$); (4) Replace terminals inside rules of length $\ge 2$ with dedicated non-terminals ($A \to a$); (5) Binarize rules of length $> 2$ by chaining new non-terminals ($A \to BCD$ becomes $A \to BE, E \to CD$).
- **Go Deeper:** Removing $\epsilon$-rules *before* unit rules is crucial because substituting $\epsilon$ can create new unit rules.
- **Likely Follow-Up:** *Why do we convert to CNF?* To run the $O(n^3)$ CYK dynamic programming parser or prove the CFL Pumping Lemma.
- **Common Trap:** Eliminating unit rules before $\epsilon$-rules.
</details>

<details>
<summary>14. [Intermediate] Prove $\{a^n b^n c^n \mid n \ge 0\}$ is not context-free.</summary>

- **Concise Answer:** Assume $L$ is context-free with pumping length $p$. Pick $s = a^p b^p c^p \in L$. Any split $s = uvxyz$ with $|vxy| \le p$ and $|vy| \ge 1$ can span at most two adjacent character blocks (either $a$'s/$b$'s or $b$'s/$c$'s, never both $a$'s and $c$'s). Pumping $i = 2$ increases at most two letter counts while leaving the third at $p$, producing a string outside $L$.
- **Go Deeper:** This also immediately proves CFLs are not closed under intersection, since $\{a^n b^n c^m\} \cap \{a^m b^n c^n\} = \{a^n b^n c^n\}$.
- **Likely Follow-Up:** *What machine CAN recognize $\{a^n b^n c^n\}$?* A Linear Bounded Automaton (LBA) or a 2-stack PDA / Turing Machine.
- **Common Trap:** Forgetting to state $|vxy| \le p$—that bound is what prevents $vxy$ from touching both `a`s and `c`s!
</details>

<details>
<summary>15. [Intermediate] Is the intersection of a Context-Free Language and a Regular Language context-free?</summary>

- **Concise Answer:** **Yes.** Given a PDA for CFL $L_1$ and a DFA for Regular $L_2$, we can run them in parallel using a product construction on states $(q_{\text{PDA}}, q_{\text{DFA}})$ while keeping the single PDA stack intact. Since the DFA needs no stack, one stack suffices.
- **Go Deeper:** This is a super useful trick for proving languages non-CFL (intersect with a carefully chosen regular language to simplify it to $a^n b^n c^n$).
- **Likely Follow-Up:** *Why doesn't this work for intersecting two CFLs?* Because two PDAs would require two independent stacks, which equals a Turing Machine!
- **Common Trap:** Saying "No, because CFLs aren't closed under intersection."
</details>

<details>
<summary>16. [Advanced] How does the CYK algorithm work, and what is its space/time complexity?</summary>

- **Concise Answer:** CYK uses bottom-up dynamic programming on a CNF grammar. It fills an $n \times n$ upper-triangular table where `T[i][j]` holds all non-terminals deriving `w[i..j]`. For each length $l = 2 \dots n$, start $i$, and split $k$, if $B \in T[i][k]$ and $C \in T[k+1][i+l-1]$ and $A \to BC$, it adds $A$ to $T[i][i+l-1]$. Complexity is $O(n^3 \cdot |G|)$ time and $O(n^2 \cdot |V|)$ space.
- **Go Deeper:** Valiant's algorithm improves theoretical worst-case CFL parsing to $O(n^{2.37})$ using fast matrix multiplication, though CYK/Earley are simpler in practice.
- **Likely Follow-Up:** *How does Earley's algorithm improve on CYK?* Earley works directly on arbitrary CFGs (no CNF needed) and runs in $O(n)$ on unambiguous/LR-like grammars and $O(n^2)$ on unambiguous grammars, only hitting $O(n^3)$ on ambiguous ones.
- **Common Trap:** Forgetting CYK requires CNF.
</details>

<details>
<summary>17. [Advanced] Are equivalence ($L(G_1) = L(G_2)$) and emptiness ($L(G) = \emptyset$) decidable for CFGs?</summary>

- **Concise Answer:** **Emptiness is decidable** (mark generating non-terminals bottom-up from terminals and check if $S$ is marked), whereas **equivalence is undecidable** for arbitrary CFGs (reducible from Post Correspondence Problem / $A_{\text{TM}}$).
- **Go Deeper:** Interestingly, equivalence for **Deterministic PDAs (DPDAs)** *is* decidable—a famous 1997 theorem by Géraud Sénizergues!
- **Likely Follow-Up:** *Is $L(G) = \Sigma^*$ (universality) decidable for CFGs?* No, also undecidable.
- **Common Trap:** Assuming all CFG properties are decidable because membership and emptiness are.
</details>

---

### Topic 3: Turing Machines & Decidability (Questions 18–25)

<details>
<summary>18. [Basic] How does a Turing Machine differ from a PDA?</summary>

- **Concise Answer:** A PDA has read-only one-way input and an unbounded LIFO stack (access only at the top). A Turing Machine has an infinite **read/write tape** where the head can move arbitrarily left or right, giving it unrestricted random-access memory.
- **Go Deeper:** Because of this, a TM can make multiple passes over its input and overwrite cells, whereas a PDA consumes input strictly left-to-right.
- **Likely Follow-Up:** *What is a Linear Bounded Automaton (LBA)?* A TM whose tape head is restricted to the $O(n)$ cells occupied by the original input—recognizing Context-Sensitive Languages.
- **Common Trap:** Thinking a TM has two separate tapes (input + work)—a standard TM has one unified tape starting with the input.
</details>

<details>
<summary>19. [Basic] Explain the Church-Turing Thesis.</summary>

- **Concise Answer:** The Church-Turing Thesis states that any function computable by an intuitive step-by-step algorithm is computable by a Turing Machine. Equivalently, all general-purpose models of computation (TMs, $\lambda$-calculus, RAM machines, Python, C++) have the exact same set of computable functions.
- **Go Deeper:** It is a *thesis* (definition/hypothesis), not a mathematical theorem, because "intuitive algorithm" is informal.
- **Likely Follow-Up:** *What does "Turing-Complete" mean?* A system capable of simulating any single-tape Turing Machine (e.g., via conditional branching + unbounded memory/loops).
- **Common Trap:** Confusing computability equivalence with *time* equivalence (a single-tape TM can be polynomially slower than a RAM machine).
</details>

<details>
<summary>20. [Intermediate] Prove the Halting Problem ($\text{HALT}_{\text{TM}}$) is undecidable.</summary>

- **Concise Answer:** Suppose a decider $H(\langle M, w \rangle)$ returns `accept` if $M$ halts on $w$, and `reject` otherwise. Build $D(\langle M \rangle)$ that runs $H(\langle M, \langle M \rangle \rangle)$: if $H$ accepts, $D$ loops forever; if $H$ rejects, $D$ halts and accepts. Running $D(\langle D \rangle)$ yields a paradox: $D$ halts on $\langle D \rangle$ iff $D$ loops on $\langle D \rangle$. Thus $H$ cannot exist.
- **Go Deeper:** This is Cantor's diagonalization argument applied to the list of all TMs and their encodings.
- **Likely Follow-Up:** *Is $\text{HALT}_{\text{TM}}$ Turing-Recognizable (RE)?* Yes—a UTM simply runs $M$ on $w$ and accepts if $M$ halts.
- **Common Trap:** Forgetting the self-referential call $D(\langle D \rangle)$ in the proof.
</details>

<details>
<summary>21. [Intermediate] Prove that if both $L$ and $\overline{L}$ are Turing-Recognizable (RE), then $L$ is Decidable.</summary>

- **Concise Answer:** Let $M_1$ recognize $L$ and $M_2$ recognize $\overline{L}$. Construct a decider $M$ that on input $w$ simulates $M_1(w)$ and $M_2(w)$ **in parallel** (interleaving one step of each). Since every string $w$ is either in $L$ or $\overline{L}$, one of $M_1$ or $M_2$ is guaranteed to halt and accept—at which point $M$ accepts (if $M_1$ accepted) or rejects (if $M_2$ accepted).
- **Go Deeper:** Running them sequentially fails because $M_1(w)$ might loop forever if $w \notin L$, never letting $M_2$ start! Interleaving (dovetailing) is essential.
- **Likely Follow-Up:** *What does this imply for $\overline{\text{HALT}_{\text{TM}}}$?* Since $\text{HALT}_{\text{TM}}$ is RE and undecidable, $\overline{\text{HALT}_{\text{TM}}}$ cannot be RE.
- **Common Trap:** Saying "run $M_1(w)$ to completion, and if it doesn't accept, run $M_2(w)$."
</details>

<details>
<summary>22. [Intermediate] State Rice's Theorem and give two examples where it applies and two where it does NOT.</summary>

- **Concise Answer:** Rice's Theorem states that **every non-trivial semantic property** of the language $L(M)$ recognized by a TM is undecidable. Applies to: "Is $L(M) = \emptyset$?" and "Is $L(M)$ regular?". Does **not** apply to: "Does $M$ have 5 states?" (syntactic property of $M$, not $L(M)$) and "Does $M$ halt in $\le 100$ steps on $\epsilon$?" (step-bounded, not purely a property of $L(M)$).
- **Go Deeper:** "Trivial" properties (true for all TMs or false for all TMs) are also decidable in $O(1)$ time.
- **Likely Follow-Up:** *Can you use Rice's Theorem on a DFA?* No—Rice's Theorem is for Turing Machines; emptiness and regularity are decidable for DFAs.
- **Common Trap:** Applying Rice's Theorem to properties of the *code* of $M$ rather than the *language* $L(M)$.
</details>

<details>
<summary>23. [Intermediate] How does a Mapping Reduction ($A \le_m B$) prove undecidability?</summary>

- **Concise Answer:** If there is a computable function $f$ such that $w \in A \iff f(w) \in B$, and $A$ is known to be undecidable, then $B$ must also be undecidable—otherwise a decider for $B$ composed with $f$ would decide $A$.
- **Go Deeper:** Notice the direction: **known-undecidable $\le_m$ target-problem**.
- **Likely Follow-Up:** *Does $A \le_m B$ also preserve RE?* Yes: if $A \le_m B$ and $B$ is RE, then $A$ is RE (contrapositive: if $A$ is non-RE, $B$ is non-RE).
- **Common Trap:** Reducing in the backward direction ($B \le_m A$).
</details>

<details>
<summary>24. [Advanced] Why does a Nondeterministic Turing Machine (NTM) have the same decidability power as a Deterministic TM?</summary>

- **Concise Answer:** A deterministic TM can simulate an NTM by performing a **Breadth-First Search (BFS)** over the NTM's computation tree using a 3-tape simulator (input, simulation tape, address tape). If any branch reaches $q_{\text{accept}}$, BFS is guaranteed to find it in finite steps without getting stuck on an infinite DFS branch.
- **Go Deeper:** Note that DFS would fail because an infinite non-accepting branch could trap the simulator before it explores an accepting branch!
- **Likely Follow-Up:** *What is the time cost of this simulation?* Exponential ($2^{O(t(n))}$) in the NTM's runtime $t(n)$—which is why $\text{P} \stackrel{?}{=} \text{NP}$ is still open.
- **Common Trap:** Suggesting DFS instead of BFS to simulate an NTM.
</details>

<details>
<summary>25. [Advanced] Why is $EQ_{\text{TM}} = \{\langle M_1, M_2 \rangle \mid L(M_1) = L(M_2)\}$ neither RE nor co-RE?</summary>

- **Concise Answer:** You can reduce both $A_{\text{TM}}$ and $\overline{A_{\text{TM}}}$ to $\overline{EQ_{\text{TM}}}$ or $EQ_{\text{TM}}$ (specifically, $\overline{A_{\text{TM}}} \le_m EQ_{\text{TM}}$ and $A_{\text{TM}} \le_m \overline{EQ_{\text{TM}}}$, wait: $A_{\text{TM}} \le_m \overline{EQ_{\text{TM}}}$ shows $\overline{EQ_{\text{TM}}}$ is not co-RE if we reduce $\overline{A_{\text{TM}}} \le_m \overline{EQ_{\text{TM}}}$). More cleanly: we can map $\langle M, w \rangle$ to $(M_1, M_2)$ where $M_1$ accepts $\emptyset$ and $M_2$ accepts $\Sigma^*$ iff $M$ accepts $w$, proving $\overline{A_{\text{TM}}} \le_m EQ_{\text{TM}}$ (so $EQ_{\text{TM}} \notin \text{RE}$); and changing $M_1$ to accept $\Sigma^*$ gives $A_{\text{TM}} \le_m EQ_{\text{TM}}$ (so $EQ_{\text{TM}} \notin \text{co-RE}$).
- **Go Deeper:** Thus $EQ_{\text{TM}}$ sits strictly outside $\text{RE} \cup \text{co-RE}$ in the Arithmetic Hierarchy.
- **Likely Follow-Up:** *Is $EQ_{\text{CFG}}$ also neither RE nor co-RE?* $EQ_{\text{CFG}}$ is co-RE (you can enumerate strings and check if $M_1$ and $M_2$ disagree, so $\overline{EQ_{\text{CFG}}}$ is RE), hence $EQ_{\text{CFG}} \in \text{co-RE} \setminus \text{Decidable}$.
- **Common Trap:** Assuming every undecidable problem is at least RE or co-RE.
</details>

---

### Topic 4: Complexity Classes (P, NP, NP-Complete, NP-Hard) (Questions 26–33)

<details>
<summary>26. [Basic] Define P, NP, NP-Complete, and NP-Hard in plain terms.</summary>

- **Concise Answer:** **P** = decision problems solvable in polynomial time. **NP** = decision problems whose "yes" answers can be verified in polynomial time given a certificate. **NP-Hard** = problems at least as hard as every problem in NP (via poly-time reductions). **NP-Complete** = problems in both NP and NP-Hard.
- **Go Deeper:** Every problem in P is in NP ($\text{P} \subseteq \text{NP}$).
- **Likely Follow-Up:** *If any NP-Complete problem is solved in $O(n^{100})$, what happens?* $\text{P} = \text{NP}$, because every NP problem reduces to it in poly-time.
- **Common Trap:** Saying NP means "Non-Polynomial."
</details>

<details>
<summary>27. [Basic] Give an example of an NP-Hard problem that is NOT NP-Complete, and explain why.</summary>

- **Concise Answer:** The **Halting Problem** ($\text{HALT}_{\text{TM}}$) is NP-Hard (any NP problem can be reduced to halting) but is **not** NP-Complete because it is undecidable, hence not in NP. Another example is **TSP Optimization** ("find the shortest tour"), which is not a decision problem so it is not in NP.
- **Go Deeper:** Even among decidable decision problems, **TQBF** (True Quantified Boolean Formulas, PSPACE-complete) is NP-Hard and believed not to be in NP.
- **Likely Follow-Up:** *Can an NP-Complete problem be undecidable?* No, every problem in NP is decidable in at most $2^{O(n^k)}$ deterministic time.
- **Common Trap:** Treating NP-Hard and NP-Complete as synonyms.
</details>

<details>
<summary>28. [Intermediate] Outline the Cook-Levin Theorem and why it mattered.</summary>

- **Concise Answer:** Cook and Levin (1971) proved that **SAT (Boolean Satisfiability)** is NP-Complete by showing how to encode the computation tableau of *any* polynomial-time nondeterministic Turing Machine on input $w$ as a polynomial-size CNF Boolean formula that is satisfiable iff the NTM accepts $w$.
- **Go Deeper:** Before Cook-Levin, there were no known NP-Complete problems; once SAT was proven NP-Complete, Karp (1972) immediately proved 21 classic problems (Clique, Vertex Cover, 3-SAT, Hamiltonian Cycle, Knapsack) NP-Complete via simple reductions from SAT.
- **Likely Follow-Up:** *How do you reduce SAT to 3-SAT?* Split long clauses $(l_1 \lor l_2 \lor l_3 \lor l_4)$ by introducing auxiliary variables $z$: $(l_1 \lor l_2 \lor z) \land (\neg z \lor l_3 \lor l_4)$.
- **Common Trap:** Thinking Cook-Levin proved $\text{P} \ne \text{NP}$.
</details>

<details>
<summary>29. [Intermediate] Why is 2-SAT in P while 3-SAT is NP-Complete?</summary>

- **Concise Answer:** A 2-SAT clause $(a \lor b)$ is equivalent to two directed implications $(\neg a \implies b)$ and $(\neg b \implies a)$. Building this implication graph and checking whether any variable $x$ and $\neg x$ lie in the same Strongly Connected Component solves 2-SAT in $O(V + E)$ linear time. 3-SAT clauses cannot be expressed as binary graph edges.
- **Go Deeper:** Similarly, 2-Coloring (bipartite check via BFS) is in P, while 3-Coloring is NP-Complete!
- **Likely Follow-Up:** *What about MAX-2-SAT (maximize satisfied clauses)?* NP-Hard!
- **Common Trap:** Assuming any $k$-SAT is NP-Complete.
</details>

<details>
<summary>30. [Intermediate] Explain the difference between Weakly NP-Complete and Strongly NP-Complete.</summary>

- **Concise Answer:** A **Weakly NP-Complete** problem (like 0/1 Knapsack or Subset Sum) admits a **pseudo-polynomial** algorithm (polynomial in the numeric values, e.g., $O(nW)$) and becomes polynomial if numbers are written in unary. A **Strongly NP-Complete** problem (like 3-SAT, TSP, Clique) remains NP-Complete even if all numeric values are polynomially bounded (unary-encoded).
- **Go Deeper:** Weakly NP-Complete problems often admit **FPTAS** (Fully Polynomial-Time Approximation Schemes) by scaling/rounding the numbers!
- **Likely Follow-Up:** *Is 3-Partition weakly or strongly NP-Complete?* Strongly NP-Complete.
- **Common Trap:** Thinking $O(nW)$ makes 0/1 Knapsack in P.
</details>

<details>
<summary>31. [Intermediate] What is co-NP, and why do cryptographers care about $\text{NP} \cap \text{co-NP}$?</summary>

- **Concise Answer:** **co-NP** is the class of decision problems whose `"No"` instances have polynomial-time verifiable certificates (e.g., UNSAT). Problems in $\text{NP} \cap \text{co-NP}$ (like Integer Factorization's decision version) have short proofs for *both* yes and no, making them unlikely to be NP-Complete (since $\text{NPC} \subseteq \text{co-NP} \implies \text{NP} = \text{co-NP}$).
- **Go Deeper:** Public-key crypto (RSA) relies on Factoring being hard on average yet verifiable; if it were NP-Complete, breaking crypto would collapse $\text{NP}$ and $\text{co-NP}$.
- **Likely Follow-Up:** *Is Primality Testing in $\text{NP} \cap \text{co-NP}$?* Yes—in fact, AKS (2002) proved Primality is in **P**!
- **Common Trap:** Thinking co-NP means "complement of the set NP" ($\overline{\text{NP}}$).
</details>

<details>
<summary>32. [Advanced] What is Ladner's Theorem?</summary>

- **Concise Answer:** Ladner's Theorem proves that if $\text{P} \ne \text{NP}$, there exist **NP-Intermediate** problems in $\text{NP}$ that are neither in $\text{P}$ nor $\text{NP-Complete}$.
- **Go Deeper:** Graph Isomorphism and Integer Factorization are the two most famous natural candidates for NP-Intermediate.
- **Likely Follow-Up:** *How does Ladner's proof construct an intermediate language?* By "padding" SAT with exponentially long dummy strings in diagonalized intervals so it's too sparse to be NP-Complete yet still not in P.
- **Common Trap:** Assuming dichotomy ("every NP problem is either in P or NPC") holds for all of NP (Schaefer's Dichotomy Theorem only holds for Boolean CSPs, not all of NP).
</details>

<details>
<summary>33. [Advanced] How do Approximation Algorithms and FPT (Parameterized Complexity) cope with NP-Hardness?</summary>

- **Concise Answer:** **Approximation algorithms** run in polynomial time and guarantee a solution within a proven ratio $\rho$ of optimal (e.g., 2-approximation for Vertex Cover via maximal matching). **Parameterized algorithms (FPT)** isolate the exponential blowup to a small parameter $k$, running in $O(f(k) \cdot n^c)$ time (e.g., $O(2^k \cdot n)$ for Vertex Cover of size $k$).
- **Go Deeper:** Not all NPC problems approximate equally well: Metric TSP has a 1.5x Christofides approximation, while general TSP cannot be approximated within *any* constant factor unless $\text{P} = \text{NP}$!
- **Likely Follow-Up:** *Give a 2-approximation for Vertex Cover.* Repeatedly pick any uncovered edge $(u, v)$ and add *both* $u$ and $v$ to the cover; any optimal cover must pick at least one of $u$ or $v$, so your size is $\le 2 \cdot \text{OPT}$.
- **Common Trap:** Thinking all NP-Complete problems have constant-factor approximations.
</details>

---

### Topic 5: Compiler Phases & Lexical Analysis (Questions 34–42)

<details>
<summary>34. [Basic] List the 6 phases of a compiler and classify each into Front-End, Middle-End, or Back-End.</summary>

- **Concise Answer:** Front-End: (1) Lexical Analysis, (2) Syntax Analysis, (3) Semantic Analysis, (4) IR Generation. Middle-End: (5) Machine-Independent IR Optimization. Back-End: (6) Target Code Generation (instruction selection, register allocation, scheduling).
- **Go Deeper:** The Symbol Table and Error Handler interact across all front-end and middle-end phases.
- **Likely Follow-Up:** *Which parts must be rewritten when porting a compiler to a new CPU (e.g., RISC-V)?* Only the Back-End!
- **Common Trap:** Putting IR optimization in the back-end or type checking in the parser.
</details>

<details>
<summary>35. [Basic] Why is an Intermediate Representation (IR) essential in modern compiler toolchains?</summary>

- **Concise Answer:** A shared IR reduces building $M$ languages on $N$ targets from $M \times N$ compilers to $M + N$ components ($M$ front-ends + $N$ back-ends) and lets all languages reuse the same middle-end optimizations.
- **Go Deeper:** LLVM IR is the canonical example: Clang, `rustc`, Swift, and Julia all emit LLVM IR.
- **Likely Follow-Up:** *Why not use C as a universal IR?* C lacks explicit SSA, vector/aliasing metadata, tail-call guarantees, and precise exception/GC maps, and carries undefined-behavior baggage.
- **Common Trap:** Thinking IR is only for bytecode VMs like the JVM.
</details>

<details>
<summary>36. [Basic] Distinguish between Token, Pattern, and Lexeme.</summary>

- **Concise Answer:** A **pattern** is the regex rule (e.g., `[0-9]+`); a **lexeme** is the actual matched source substring (`"42"`); a **token** is the `(TOKEN_TYPE, value)` pair emitted to the parser (`(INT_LIT, 42)`).
- **Go Deeper:** Keywords and punctuation typically don't need an attribute value—only their token type.
- **Likely Follow-Up:** *Does whitespace produce a token?* Usually no (except in indentation-sensitive languages like Python, which emit `INDENT`/`DEDENT`).
- **Common Trap:** Using "token" and "lexeme" interchangeably.
</details>

<details>
<summary>37. [Intermediate] Explain Maximal Munch and Rule Priority in lexical analysis.</summary>

- **Concise Answer:** **Maximal Munch** forces the lexer to consume the longest valid token prefix (so `iffy` becomes `ID("iffy")`, not `IF` + `ID("fy")`). **Rule Priority** breaks ties when two patterns match the *exact same* length (so `if` matches `KEYWORD_IF` rather than `ID`).
- **Go Deeper:** Implemented by recording the last accepting state in the DFA and rewinding to it upon hitting a dead state.
- **Likely Follow-Up:** *Give a famous language bug caused by Maximal Munch.* C++98 `vector<vector<int>>` lexing `>>` as right-shift instead of two `>` tokens.
- **Common Trap:** Thinking Maximal Munch breaks equal-length ties.
</details>

<details>
<summary>38. [Intermediate] How do compilers recognize keywords efficiently without bloating the DFA?</summary>

- **Concise Answer:** Lex all alphabetic words as `ID`, then look up the lexeme in a **perfect hash table** (e.g., `gperf`) or a length-switched trie of reserved keywords in $O(1)$ time.
- **Go Deeper:** This keeps the lexer DFA small and cache-friendly while allowing contextual keywords to be handled easily in the parser.
- **Likely Follow-Up:** *What is a contextual keyword?* An identifier like `async` (in older JS/Python) or `override` (C++) that acts as a keyword only in specific grammar positions.
- **Common Trap:** Assuming every keyword must be a separate branch in the DFA state machine.
</details>

<details>
<summary>39. [Intermediate] Explain how two-buffer input buffering with sentinels optimizes scanning.</summary>

- **Concise Answer:** Instead of checking both `end_of_buffer` and `character_class` on every single character, the lexer places an `EOF` sentinel byte at the end of each 4 KB buffer half. The inner loop only checks for buffer refill when it hits `EOF`, halving branch checks in the hottest loop.
- **Go Deeper:** Two alternating buffers ensure `lexemeBegin` stays valid in Buffer 1 while `forward` crosses into Buffer 2.
- **Likely Follow-Up:** *How do modern compilers like Clang handle this?* Often by `mmap`-ing the entire source file into memory with a single trailing `\0` sentinel!
- **Common Trap:** Thinking `EOF` sentinel means reading 1 byte per syscall.
</details>

<details>
<summary>40. [Intermediate] Compare AOT, JIT, and Interpreter execution models.</summary>

- **Concise Answer:** **Interpreters** execute AST/bytecode directly (fast startup, slower loops). **AOT compilers** compile to native code before execution (fast peak speed, no warmup, static assumptions). **JIT compilers** interpret/baseline-compile first and optimize hot paths at runtime using live profiling data.
- **Go Deeper:** JITs can perform speculative devirtualization and inline caching based on observed runtime types, guarded by deoptimization bailouts.
- **Likely Follow-Up:** *What is Tiered Compilation?* Starting in an interpreter or fast baseline JIT (Tier 0/1) and promoting hot methods to an optimizing SSA JIT (Tier 2).
- **Common Trap:** Claiming JITs are always slower than AOT—on polymorphic OOP code, JITs can sometimes beat AOT!
</details>

<details>
<summary>41. [Advanced] What is the "Lexer Hack" in C/C++, and how do modern languages avoid it?</summary>

- **Concise Answer:** In C, `T * x;` is a pointer declaration if `T` is a `typedef`, or a multiplication if `T` is a variable. The lexer must query the Symbol Table (updated by the parser) to emit `TYPE_NAME` vs `ID` for `T`. Modern languages (Rust, Go, Swift) avoid this by prefixing declarations with keywords like `let`, `var`, or `type`.
- **Go Deeper:** This creates a feedback loop from Semantic Analysis/Parsing back to Lexical Analysis, breaking strict phase separation.
- **Likely Follow-Up:** *Why is C++ even harder to parse than C?* Because of templates (`A<B>::C * x;`), `typename` disambiguation, and the "most vexing parse."
- **Common Trap:** Assuming lexing never depends on the symbol table in real languages.
</details>

<details>
<summary>42. [Advanced] What is Link-Time Optimization (LTO) and ThinLTO?</summary>

- **Concise Answer:** **LTO** stores compiler IR bitcode inside `.o` object files instead of (or alongside) machine code, allowing the linker to merge all translation units and run whole-program inlining, dead-function elimination, and devirtualization. **ThinLTO** summarizes module call graphs to run cross-module inlining in parallel without loading every IR module into one process.
- **Go Deeper:** Without LTO, calling a small helper defined in `utils.c` from `main.c` cannot be inlined.
- **Likely Follow-Up:** *What is the main trade-off of full LTO?* High memory usage and slow, single-threaded link times on large C++/Rust projects.
- **Common Trap:** Thinking the linker can easily inline functions from already-compiled native machine code `.o` files.
</details>

---

### Topic 6: Parsing (Top-Down LL & Bottom-Up LR) (Questions 43–51)

<details>
<summary>43. [Basic] What is the difference between Top-Down (LL) and Bottom-Up (LR) parsing?</summary>

- **Concise Answer:** **Top-Down (LL)** starts from the start symbol $S$ and predicts productions to build a **leftmost derivation** down to the tokens. **Bottom-Up (LR)** shifts tokens onto a stack and reduces handles back to $S$, tracing a **rightmost derivation in reverse**.
- **Go Deeper:** LR recognizes a strictly larger class of grammars (all deterministic CFGs) and handles left recursion naturally.
- **Likely Follow-Up:** *What do the two L's in LL(1) and the L and R in LR(1) stand for?* First letter = **L**eft-to-right scan; second letter = **L**eftmost vs **R**ightmost derivation (in reverse for LR); number = lookahead tokens.
- **Common Trap:** Thinking LR reads the input right-to-left.
</details>

<details>
<summary>44. [Basic] Why must left recursion be eliminated for LL(1) / Recursive Descent parsers?</summary>

- **Concise Answer:** A rule like $E \to E + T$ causes a top-down parser to call `parse_E()` recursively before consuming any token, causing infinite recursion. It is rewritten to right-recursive form: $E \to T E',\; E' \to + T E' \mid \epsilon$.
- **Go Deeper:** Hand-written recursive descent parsers replace $E'$ with a `while (peek() == '+')` loop, keeping the code clean and left-associative.
- **Likely Follow-Up:** *Does left-recursion elimination change the language accepted?* No, only the parse tree structure.
- **Common Trap:** Thinking left-recursion elimination fixes ambiguity—ambiguous grammars remain ambiguous!
</details>

<details>
<summary>45. [Intermediate] How are `FIRST` and `FOLLOW` sets used to construct an LL(1) parsing table?</summary>

- **Concise Answer:** For each production $A \to \alpha$, place it in `M[A, a]` for every terminal $a \in \text{FIRST}(\alpha)$. If $\epsilon \in \text{FIRST}(\alpha)$, also place $A \to \alpha$ in `M[A, b]` for every $b \in \text{FOLLOW}(A)$. The grammar is LL(1) iff every table cell has at most one production.
- **Go Deeper:** Left-factoring ($A \to \alpha \beta_1 \mid \alpha \beta_2$) is often needed before building the table so `FIRST` sets of alternatives are disjoint.
- **Likely Follow-Up:** *Can `$` appear in `FIRST(A)`?* No, `$` only appears in `FOLLOW` sets.
- **Common Trap:** Adding $A \to \alpha$ to `FOLLOW(A)` cells when $\alpha$ cannot derive $\epsilon$.
</details>

<details>
<summary>46. [Intermediate] Explain Shift-Reduce and Reduce-Reduce conflicts in LR parsing.</summary>

- **Concise Answer:** A **Shift-Reduce conflict** occurs when the parser could either shift the next lookahead token or reduce the current stack handle (e.g., dangling `else`). A **Reduce-Reduce conflict** occurs when two different productions match the stack top with the same lookahead.
- **Go Deeper:** Bison/Yacc resolves shift-reduce by shifting (which attaches `else` to the nearest `if`), whereas reduce-reduce conflicts almost always signal a broken or ambiguous grammar.
- **Likely Follow-Up:** *How do you fix a dangling `else` shift-reduce conflict in the grammar itself?* Split statements into `MatchedStmt` (all `if`s have `else`) and `OpenStmt`.
- **Common Trap:** Thinking shift-reduce conflicts always mean the grammar is ambiguous—sometimes it just needs $>1$ token of lookahead.
</details>

<details>
<summary>47. [Intermediate] Compare SLR(1), LALR(1), and Canonical LR(1).</summary>

- **Concise Answer:** **SLR(1)** builds LR(0) states and reduces $A \to \beta$ whenever lookahead $\in \text{FOLLOW}(A)$—too coarse for some grammars. **LR(1)** stores exact lookaheads inside every LR item, giving maximum power but huge tables. **LALR(1)** merges LR(1) states with identical item cores, achieving LR(1)-like power with SLR-sized tables.
- **Go Deeper:** Merging cores in LALR(1) can never create a shift-reduce conflict, only (rarely) a reduce-reduce conflict.
- **Likely Follow-Up:** *Which one does Yacc/Bison generate by default?* LALR(1).
- **Common Trap:** Ranking SLR(1) above LALR(1).
</details>

<details>
<summary>48. [Intermediate] What is Pratt Parsing (Top-Down Operator Precedence) and why do modern compilers love it?</summary>

- **Concise Answer:** Pratt Parsing associates each token with a numeric **binding power** (precedence) and prefix/infix parselets, parsing expressions recursively without creating a separate non-terminal function per precedence level (`Expr -> Term -> Factor -> ...`).
- **Go Deeper:** It handles 15+ operator precedence levels in ~50 lines of code, supports both left- and right-associativity (`bp` vs `bp - 1`), and integrates cleanly into hand-written recursive descent (`rustc`, V8, `clang` style).
- **Likely Follow-Up:** *How does Pratt parsing handle unary vs. binary `-`?* By registering `-` in both the prefix table (unary negation) and the infix table (binary subtraction).
- **Common Trap:** Thinking Pratt parsing is bottom-up—it is top-down!
</details>

<details>
<summary>49. [Intermediate] Why do Clang, GCC, and `rustc` use hand-written Recursive Descent instead of Bison?</summary>

- **Concise Answer:** Hand-written recursive descent gives full control over **diagnostic error messages**, resilient **error recovery** for IDEs, and context-sensitive disambiguation (C++ `>>`, Rust lifetimes) without generator boilerplate.
- **Go Deeper:** GCC actually migrated *away* from Bison to a hand-written recursive descent parser in GCC 3.4/4.1 specifically for better C++ support and error reporting.
- **Likely Follow-Up:** *What parser generator DOES handle ambiguous/incremental IDE parsing well?* Tree-sitter (GLR).
- **Common Trap:** Assuming generated LR parsers are always faster or cleaner than hand-written ones.
</details>

<details>
<summary>50. [Advanced] How does GLR (Generalized LR) parsing work without exponential blowup?</summary>

- **Concise Answer:** GLR runs a standard LR state machine until a conflict occurs, at which point it forks parallel parser paths using a **Graph-Structured Stack (GSS)**—a DAG that merges identical stack prefixes and suffixes—keeping worst-case complexity at $O(n^3)$ for any CFG.
- **Go Deeper:** If all paths except one eventually error out, GLR naturally resolves local ambiguities requiring unbounded lookahead; if multiple survive, it builds a compact Shared Packed Parse Forest (SPPF).
- **Likely Follow-Up:** *Where is GLR used in practice?* Tree-sitter (GitHub/editors), Bison `%glr-parser`, and parsing C++.
- **Common Trap:** Thinking GLR clones the entire stack linearly on every fork ($O(2^n)$).
</details>

<details>
<summary>51. [Advanced] Explain Panic-Mode vs. Phrase-Level error recovery in parsers.</summary>

- **Concise Answer:** **Panic-Mode** discards tokens after a syntax error until it hits a synchronizing token (`;`, `}`) to resynchronize and avoid cascading errors. **Phrase-Level** makes local edits (inserting a missing `;` or skipping an unexpected token) to continue building a partial AST.
- **Go Deeper:** Modern IDE compilers (`rust-analyzer`, TypeScript) use resilient parsing that wraps incomplete nodes in `ERROR` AST nodes so type-checking and autocomplete keep working on broken code.
- **Likely Follow-Up:** *Why shouldn't a compiler stop on the first syntax error?* Developers want all syntax errors reported in a single build.
- **Common Trap:** Thinking error recovery is only about printing a message and exiting.
</details>

---

### Topic 7: Symbol Tables & Semantic Analysis (Questions 52–58)

<details>
<summary>52. [Basic] What responsibilities belong to Semantic Analysis?</summary>

- **Concise Answer:** Name/scope resolution (declaration before use), type checking and inference, implicit type coercion insertion, and control-flow/definiteness checks (e.g., `break` inside loop, all paths return).
- **Go Deeper:** Semantic analysis also populates AST nodes with resolved symbol pointers and types needed for IR generation.
- **Likely Follow-Up:** *Why can't the parser do type checking with a CFG?* Type compatibility and declaration-before-use are context-sensitive, not context-free.
- **Common Trap:** Putting runtime checks (like array bounds or null dereference in dynamic languages) into static semantic analysis unless statically provable.
</details>

<details>
<summary>53. [Basic] How does a Symbol Table support nested blocks and variable shadowing?</summary>

- **Concise Answer:** By organizing scopes as a **stack of hash tables** (or a **tree of scope hash tables** with parent pointers). Declarations insert into the innermost scope; lookups search from innermost to outermost, naturally finding shadowing declarations first.
- **Go Deeper:** A persistent scope tree is preferred in multi-pass compilers so later passes (IR gen, debug info) can still query local symbol metadata.
- **Likely Follow-Up:** *What happens if the same variable is declared twice in the same block?* Insertion checks only the *top* (current) scope table and reports a redeclaration error.
- **Common Trap:** Searching only the innermost scope for lookups (breaks accessing outer variables) or inserting into outer scopes.
</details>

<details>
<summary>54. [Intermediate] Compare Static (Lexical) Scoping vs. Dynamic Scoping.</summary>

- **Concise Answer:** Static scoping resolves non-local variables by walking outward through enclosing *source-code blocks* at compile time; Dynamic scoping walks backward through the *runtime call stack* to find the most recent active binding.
- **Go Deeper:** Static scoping makes code modular and allows compile-time offset calculation; dynamic scoping makes function behavior depend on callers.
- **Likely Follow-Up:** *How do closures preserve lexical scope after the outer function returns?* Via heap-allocated closure environments (closure conversion).
- **Common Trap:** Confusing dynamic scoping with dynamic typing.
</details>

<details>
<summary>55. [Intermediate] Distinguish Synthesized vs. Inherited attributes in Syntax-Directed Translation.</summary>

- **Concise Answer:** **Synthesized** attributes are computed bottom-up from children's attributes (e.g., `E.type` from `E1.type` and `E2.type`). **Inherited** attributes are passed top-down from parent or left siblings (e.g., passing `int` down to `a, b` in `int a, b;`).
- **Go Deeper:** **S-attributed** grammars (synthesized only) evaluate cleanly during bottom-up LR parsing; **L-attributed** grammars (synthesized + left-sibling/parent inherited) evaluate in one top-down DFS pass.
- **Likely Follow-Up:** *Can you evaluate an S-attributed grammar top-down?* Yes, via post-order traversal of the parse tree.
- **Common Trap:** Reversing synthesized and inherited.
</details>

<details>
<summary>56. [Intermediate] Compare Static/Dynamic, Strong/Weak, and Nominal/Structural typing.</summary>

- **Concise Answer:** **Static vs. Dynamic** = checked at compile time vs. runtime. **Strong vs. Weak** = forbids implicit unsafe conversions (Python, Rust) vs. allows silent coercions/reinterpretation (JS `"5" + 1`, C `void*`). **Nominal vs. Structural** = compatibility by declared name (Java, Rust) vs. by shape/fields (TypeScript, Go interfaces).
- **Go Deeper:** Python is Dynamic + Strong; C is Static + Weak (due to unchecked casts/unions); TypeScript is Static + Structural.
- **Likely Follow-Up:** *Is Rust nominal or structural?* Nominal (two structs with identical fields are distinct types).
- **Common Trap:** Equating "dynamic typing" with "weak typing."
</details>

<details>
<summary>57. [Advanced] How does Hindley-Milner type inference deduce types without annotations?</summary>

- **Concise Answer:** It assigns fresh type variables (`'a`, `'b`) to subexpressions, walks the AST to collect type equality constraints, and solves them via **Robinson's Unification** algorithm, supporting **let-polymorphism** (generic functions) and an **occurs check** to reject infinite types.
- **Go Deeper:** Unification fails if two concrete types conflict (`int = bool`) or if `'a = List<'a>` (occurs check).
- **Likely Follow-Up:** *Why do OOP languages with subtyping (Java, TypeScript) not use pure Hindley-Milner?* Subtyping turns type equations into *subtyping inequalities* (`T1 <: T2`), making global inference undecidable or ambiguous without local annotations.
- **Common Trap:** Confusing local `auto`/`var` inference with global Hindley-Milner inference.
</details>

<details>
<summary>58. [Advanced] Explain Escape Analysis and how it optimizes closures and allocations.</summary>

- **Concise Answer:** **Escape Analysis** determines at compile time whether a variable or allocated object's lifetime can outlive the function frame that created it (e.g., returned by pointer, stored in a global, or captured by an escaping closure). If it doesn't escape, the compiler allocates it on the **stack** (or in registers via scalar replacement) instead of the **heap**.
- **Go Deeper:** Used heavily in Go (`go build -gcflags="-m"`) and JVM HotSpot C2 (eliminating both heap allocation and synchronization locks for non-escaping objects).
- **Likely Follow-Up:** *What happens if a closure DOES escape?* Its captured variables are heap-allocated in an environment struct.
- **Common Trap:** Thinking every `new` / object allocation in Java or Go always hits the heap.
</details>

---

### Topic 8: Intermediate Code, SSA Optimisations & Code Generation (Questions 59–68)

<details>
<summary>59. [Basic] What is Three-Address Code (TAC) and why is it partitioned into Basic Blocks?</summary>

- **Concise Answer:** **TAC** is a linear IR where each instruction has at most one operator and three operands (`x = y op z`). Grouping TAC into **Basic Blocks** (maximal straight-line code with one entry and one exit) forms a **Control-Flow Graph (CFG)** where intra-block dataflow is branch-free.
- **Go Deeper:** Basic blocks are found via **leaders**: first instruction, any branch target, and any instruction immediately after a branch.
- **Likely Follow-Up:** *Can a Basic Block have a function call in the middle?* Usually yes (a `call` returns to the next instruction), unless modeling exceptions/unwind edges where a throwing call ends the block.
- **Common Trap:** Allowing a jump target in the middle of a basic block.
</details>

<details>
<summary>60. [Basic] What is SSA form, and what is a $\phi$ (phi) node?</summary>

- **Concise Answer:** In **Static Single Assignment (SSA)** form, every variable is assigned **once** in the static IR text. At CFG merge points where multiple definitions reach from different predecessors, a **$\phi$ node** (`x3 = phi(x1, x2)`) selects the value corresponding to whichever predecessor branch executed.
- **Go Deeper:** SSA gives $O(1)$ def-use chains and eliminates false anti/output dependencies, drastically simplifying dataflow passes.
- **Likely Follow-Up:** *Are $\phi$ nodes executed on the CPU?* No—they are lowered to `mov` copies in predecessor blocks (or coalesced into the same register) during SSA destruction.
- **Common Trap:** Thinking SSA means a variable is only assigned once at *runtime* inside a loop.
</details>

<details>
<summary>61. [Intermediate] Explain Constant Folding, Constant Propagation, CSE, and Dead-Code Elimination.</summary>

- **Concise Answer:** **Constant Folding** evaluates constant expressions (`3 * 4` $\to$ `12`). **Constant Propagation** substitutes known constants into uses (`x = 12; y = x + 1` $\to$ `y = 12 + 1`). **CSE** reuses previously computed identical expressions. **DCE** removes unreachable blocks and instructions with no live uses (and no side effects).
- **Go Deeper:** Combining constant folding/propagation with CFG reachability in SSA yields **Sparse Conditional Constant Propagation (SCCP)**.
- **Likely Follow-Up:** *Why do compilers run these passes repeatedly in a loop?* Each pass exposes new opportunities for the others (e.g., folding makes a branch constant $\to$ DCE deletes the dead branch $\to$ fewer uses enable more folding).
- **Common Trap:** Deleting side-effecting calls (I/O, `volatile`) during DCE.
</details>

<details>
<summary>62. [Intermediate] What is Loop-Invariant Code Motion (LICM), and when is hoisting unsafe?</summary>

- **Concise Answer:** **LICM** moves expressions whose operands never change inside a loop out to a **loop pre-header** before the loop runs. It is unsafe to hoist if the expression has side effects, writes aliased memory, or **could trap/fault** (e.g., division by zero or null dereference) when the loop might execute 0 times.
- **Go Deeper:** Loop inversion (`while` $\to$ `if + do-while`) ensures the pre-header only executes if the loop runs $\ge 1$ time, making hoisting safe.
- **Likely Follow-Up:** *What makes a computation "loop-invariant"?* Every operand is either a constant, defined outside the loop, or itself loop-invariant.
- **Common Trap:** Hoisting `a / b` out of a `while` loop without checking 0-trip safety.
</details>

<details>
<summary>63. [Intermediate] Why does Alias Analysis matter for compiler optimizations, and how do C `restrict` and Rust `&mut` help?</summary>

- **Concise Answer:** If two pointers `*p` and `*q` might point to the same memory (**alias**), the compiler cannot cache `*p` in a register across a write to `*q` or auto-vectorize loops. C's `restrict` and Rust's `&mut T` (exclusivity) statically guarantee **no aliasing**, unlocking aggressive load/store elimination and SIMD vectorization.
- **Go Deeper:** Without aliasing guarantees, even a simple loop `a[i] = b[i] + c[i]` might have `a` overlapping `b`, forcing sequential execution!
- **Likely Follow-Up:** *What is Strict Aliasing in C/C++?* Assuming pointers of incompatible types (like `int*` and `float*`) never alias, unless `char*` or `memcpy` is used.
- **Common Trap:** Thinking SSA form automatically eliminates memory aliasing issues.
</details>

<details>
<summary>64. [Intermediate] Explain Chaitin-Briggs Graph-Coloring Register Allocation.</summary>

- **Concise Answer:** Run liveness analysis to build an **interference graph** (edges connect simultaneously live variables). Repeatedly push nodes with degree $< K$ onto a stack; if all remaining nodes have degree $\ge K$, pick a low-cost node as a **potential spill** and push it. Finally, pop nodes and assign available colors—only spilling to the stack if no color remains.
- **Go Deeper:** Briggs's optimistic coloring often avoids actual spills because neighbors pushed later might share a color, freeing one up!
- **Likely Follow-Up:** *What is Register Coalescing?* Merging two non-interfering nodes connected by `a = b` to eliminate the `mov` instruction.
- **Common Trap:** Thinking Chaitin-Briggs is an exponential exact solver.
</details>

<details>
<summary>65. [Intermediate] Compare Graph Coloring vs. Linear Scan Register Allocation.</summary>

- **Concise Answer:** **Graph Coloring** builds an interference graph ($O(V^2)$) and produces high-quality assignments with easy coalescing, ideal for AOT compilers (`-O2`/`-O3`). **Linear Scan** sorts linear live intervals `[start, end]` and greedily assigns registers in $O(n \log n)$ time, ideal for JIT compilers where compile time is critical.
- **Go Deeper:** LLVM's `RegAllocGreedy` blends interval-based speed with live-range splitting for near-coloring quality.
- **Likely Follow-Up:** *How does Linear Scan handle loops?* By extending live intervals to span the entire loop body so values aren't clobbered on back-edges.
- **Common Trap:** Assuming Linear Scan can't handle control flow branches.
</details>

<details>
<summary>66. [Advanced] How does Cytron's algorithm place $\phi$ nodes in Minimal SSA?</summary>

- **Concise Answer:** It computes the **Dominator Tree** and the **Dominance Frontier ($\text{DF}$)** for each block, then places $\phi$ nodes for variable `v` at the **Iterated Dominance Frontier ($\text{DF}^+$)** of all blocks that assign to `v`, followed by a single DFS over the dominator tree to rename variable versions.
- **Go Deeper:** A block $Y$ is in $\text{DF}(X)$ if $X$ dominates a predecessor of $Y$, but $X$ does *not* strictly dominate $Y$—meaning another path merges at $Y$.
- **Likely Follow-Up:** *What is Pruned SSA?* Omitting $\phi$ nodes for variables that are not live at the merge block.
- **Common Trap:** Placing $\phi$ nodes at every CFG merge block for every variable.
</details>

<details>
<summary>67. [Advanced] Explain Instruction Selection via Maximal Munch vs. Dynamic Programming (BURS).</summary>

- **Concise Answer:** Given an IR expression tree, **Maximal Munch** greedily selects the largest target instruction tile matching at the root and recurses on children ($O(n)$). **BURS (Bottom-Up Rewrite System)** uses dynamic programming to find the globally minimum-cost instruction tiling in $O(n)$ time on trees.
- **Go Deeper:** On DAGs (shared subexpressions), optimal instruction selection becomes NP-Hard.
- **Likely Follow-Up:** *Give an example of a CISC instruction that covers multiple IR nodes.* x86 `LEA rax, [rbx + rcx*4 + 8]` covers two additions and a shift/multiply in one instruction!
- **Common Trap:** Thinking instruction selection is always 1-to-1 between IR ops and assembly ops.
</details>

<details>
<summary>68. [Advanced] Why is Register Allocation in SSA form solvable in polynomial time (when no spills occur)?</summary>

- **Concise Answer:** The interference graph of a program in **SSA form** is always a **chordal graph** (every cycle of length $\ge 4$ has a chord). Optimal $K$-coloring of a chordal graph takes $O(V + E)$ polynomial time via Maximum Cardinality Search, unlike arbitrary graphs where $K$-coloring is NP-Complete.
- **Go Deeper:** However, when the chromatic number $> K$, choosing the optimal set of variables to spill or split to minimize runtime cost remains NP-Hard.
- **Likely Follow-Up:** *Why don't all compilers just color in SSA directly?* Historically they destructed SSA first; modern SSA-based register allocators do decouple spilling (deciding what to spill first) from coloring (which is then guaranteed to succeed in poly-time!).
- **Common Trap:** Claiming chordal graph coloring eliminates the NP-Hardness of *spilling*.
</details>

---
**Navigation:** [Module Index](../README.md) | [Cheatsheets](../11-cheatsheets/README.md)
