# Lossless-Join and Dependency Preservation

> **Summary:** A decomposition of $R$ into $(R_1, \dots, R_k)$ is lossless-join if natural joining the projections reconstructs $R$ with zero spurious tuples, and dependency-preserving if all original functional dependencies can be enforced locally on individual decomposed tables without joining.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [03: 1NF, 2NF, 3NF, and BCNF](./03-1nf-2nf-3nf-bcnf.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–30 min |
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
When decomposing a relation $R$ with FD set $F$ into $\{R_1, R_2, \dots, R_k\}$ (where $\bigcup R_i = R$), two correctness properties are checked:

1. **Lossless-Join (Non-Additive Join) Decomposition:**  
   For every valid instance $r(R)$ satisfying $F$:
   $$\pi_{R_1}(r) \bowtie \pi_{R_2}(r) \bowtie \dots \bowtie \pi_{R_k}(r) = r$$
   ("Lossless" means **no loss of information**—no spurious/phantom rows appear when joining back.)

2. **Dependency-Preserving Decomposition:**  
   Let $F_i = \pi_{R_i}(F^+)$ be the projection of $F^+$ onto $R_i$ (all FDs $X \to Y \in F^+$ with $X \cup Y \subseteq R_i$). The decomposition is dependency-preserving if:
   $$(F_1 \cup F_2 \cup \dots \cup F_k)^+ = F^+$$

---

## 2. Why It Exists
- **Preventing corrupt data on joins (Lossless Join):** A *lossy* decomposition creates fake/spurious tuples when you `JOIN` the tables back together—permanently destroying which facts belonged together. Lossless join is **mandatory** for any valid decomposition.
- **Preventing expensive constraint checks (Dependency Preservation):** If an FD is lost across tables, enforcing it on every `INSERT`/`UPDATE` requires joining multiple tables (or triggers), hurting write throughput.

---

## 3. Intuition & Analogy
- **Lossless vs. Lossy Join:** Suppose you split `(Employee, Dept, City)` into `(Employee, City)` and `(Dept, City)`. If Alice works in Austin and Bob works in Austin, joining on `City` pairs Alice with Bob's department and Bob with Alice's department—creating **spurious rows**! You *lost* the information of who works in which department. Splitting on a **key** (`Employee -> Dept`) prevents this because each join value maps uniquely.
- **Dependency Preservation:** Imagine splitting a rulebook across two departments so each department can check its own rules locally. If a rule mentions columns split across both departments, neither department can enforce it alone without calling a joint meeting (`JOIN`).

---

## 4. How It Works

### Test 1: Binary Lossless-Join Test (for 2 tables $R_1, R_2$)
A decomposition of $R$ into $R_1$ and $R_2$ is lossless **if and only if** their intersection $R_1 \cap R_2$ is a superkey of at least one of them:
$$(R_1 \cap R_2) \to R_1 \quad \text{OR} \quad (R_1 \cap R_2) \to R_2 \quad \text{(in } F^+\text{)}$$

### Test 2: Chase Test (for $k \ge 2$ tables $R_1, \dots, R_k$)
1. Build a tableau table with $k$ rows (one per $R_i$) and $|R|$ columns.
2. In row $i$, put $a_j$ (distinguished symbol) if attribute $A_j \in R_i$, else $b_{ij}$.
3. Repeatedly apply each FD $X \to Y \in F$: if two rows match on all attributes in $X$, equate their $Y$ symbols (always preferring $a_j$ over $b_{ij}$, or smaller $b$-index).
4. **Result:** If any row becomes **all $a$'s** ($a_1, a_2, \dots, a_n$), the decomposition is **lossless**. Otherwise, it is **lossy**.

### Test 3: Dependency Preservation Test (Polynomial Algorithm)
To check if $X \to Y \in F$ is preserved without computing $F^+$:
1. Set $\text{result} = X$.
2. Repeat until $\text{result}$ stops growing:
   - For each sub-relation $R_i$:
     - Compute $T = (\text{result} \cap R_i)^+_{F} \cap R_i$.
     - Set $\text{result} = \text{result} \cup T$.
3. $X \to Y$ is preserved iff $Y \subseteq \text{result}$. Repeat for every FD in $F$.

```mermaid
flowchart TD
    D["Decomposition R1, R2, ..., Rk"] --> L{"Lossless Join Check"}
    L -- "k=2: (R1 intersect R2)+ contains R1 or R2?" --> LY["Lossless"]
    L -- "k>2: Chase yields all-a row?" --> LY
    L -- No --> LN["LOSSY (Reject!)"]
    D --> P{"Dependency Preservation Check"}
    P -- "For each X->Y in F, Y in local-closure(X)?" --> PY["Dependency Preserving"]
    P -- No --> PN["Not Preserving (Trade-off in BCNF)"]
```

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Lossless-Join** | $\pi_{R_1}(r) \bowtie \dots \bowtie \pi_{R_k}(r) = r$ (zero spurious tuples). |
| **Lossy-Join** | Joining projections produces extra, false tuples ($r \subset \bowtie \pi_{R_i}(r)$). |
| **Chase Algorithm** | Tableau-based test for lossless join across $k \ge 2$ relations. |
| **Dependency Preservation** | $(F_1 \cup \dots \cup F_k)^+ = F^+$; all FDs checkable within single tables. |
| **FD Projection ($F_i$)** | Subset of $F^+$ whose LHS and RHS attributes are all contained in $R_i$. |

---

## 6. Worked Example / Numerical

**Problem:** Given $R(A, B, C, D)$ and $F = \{ A \to B,\; B \to C,\; C \to D,\; D \to A \}$, test the decomposition:
$R_1(A, B)$, $R_2(B, C)$, $R_3(C, D)$.

**Part 1: Lossless-Join (Chase Test)**

Initial tableau:

| | $A$ | $B$ | $C$ | $D$ |
| :--- | :---: | :---: | :---: | :---: |
| $R_1(A, B)$ | $a_1$ | $a_2$ | $b_{13}$ | $b_{14}$ |
| $R_2(B, C)$ | $b_{21}$ | $a_2$ | $a_3$ | $b_{24}$ |
| $R_3(C, D)$ | $b_{31}$ | $b_{32}$ | $a_3$ | $a_4$ |

- Apply $B \to C$: Rows 1 and 2 match on $B$ ($a_2$). Equate $C$: $b_{13} \to a_3$.
- Apply $C \to D$: Rows 1, 2, 3 now all have $a_3$ on $C$! Equate $D$: $b_{14}, b_{24} \to a_4$.
- Now Row 1 is $(a_1, a_2, a_3, a_4)$ — **all $a$'s!**
- **Conclusion:** **Lossless-join!**

**Part 2: Dependency Preservation**
- $F_1$ on $R_1(A, B)$: $A \to B$, $B \to A$ (since $B \to C \to D \to A$ in $F^+$!).
- $F_2$ on $R_2(B, C)$: $B \to C$, $C \to B$.
- $F_3$ on $R_3(C, D)$: $C \to D$, $D \to C$.
- Check $D \to A \in F$:
  - Start $\text{result} = \{D\}$.
  - On $R_3(C, D)$: $\{D\}^+ \cap R_3 = \{C, D\} \implies \text{result} = \{C, D\}$.
  - On $R_2(B, C)$: $\{C\}^+ \cap R_2 = \{B, C\} \implies \text{result} = \{B, C, D\}$.
  - On $R_1(A, B)$: $\{B\}^+ \cap R_1 = \{A, B\} \implies \text{result} = \{A, B, C, D\}$.
  - $A \in \text{result}$, so $D \to A$ **is preserved** (via $D \to C \to B \to A$ across the local FDs)!
- **Conclusion:** **Dependency-preserving!**

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Lossless Join** is **non-negotiable**: a lossy decomposition corrupts query results.
- **Dependency Preservation** is **highly desirable** (fast single-table `UNIQUE` / `CHECK` constraints) but **optional** when BCNF's zero-redundancy guarantee is prioritised over write-time constraint checking.

---

## 8. Comparison Table

| Property | Lossless Join | Dependency Preservation |
| :--- | :--- | :--- |
| **What it guarantees** | Natural join recovers exact original rows | All FDs enforceable without cross-table joins |
| **Always achievable for 3NF?** | Yes | Yes |
| **Always achievable for BCNF?** | Yes | **No** |
| **Binary shortcut** | $(R_1 \cap R_2) \to R_1$ or $R_2$ | Check each $X \to Y \in F$ via local closures |
| **General test** | Chase algorithm | Local-closure fixed-point algorithm |

---

## 9. Real-World Usage
- **Foreign Keys & Joins:** Every normalised OLTP schema ensures lossless joins by placing the **primary key** of the parent table (`dept_id`) as a **foreign key** in the child table—which guarantees $(R_1 \cap R_2)$ is a superkey of the parent table!
- **Cross-Table Constraints:** When BCNF breaks dependency preservation (like `Street, City, Zip`), developers either accept 3NF or enforce the cross-table FD via application logic, triggers, or materialised views.

---

## 10. Common Misconceptions
- **Misconception 1:** *"Lossless join means no attributes are lost."*  
  **Correction:** Attribute preservation ($\bigcup R_i = R$) is trivial; *lossless* means **no information about tuple pairings is lost** (no spurious rows on join).
- **Misconception 2:** *"If an FD spans two tables, it is automatically not preserved."*  
  **Correction:** False! As shown in the worked example, $D \to A$ spanned $R_3$ and $R_1$, yet it was preserved because $(D \to C) \in F_3$, $(C \to B) \in F_2$, and $(B \to A) \in F_1$ together imply $D \to A$. You must check $(F_1 \cup \dots \cup F_k)^+ = F^+$, not just $F_1 \cup \dots \cup F_k = F$.
- **Misconception 3:** *"You can apply the binary intersection rule pairwise for 3+ tables."*  
  **Correction:** For 3+ tables, you can do sequential binary joins if each step satisfies the binary rule, or use the **Chase test** directly.

---

## 11. Quick Revision
- **Attribute preservation:** $\bigcup R_i = R$ (always required).
- **Lossless join:** $\bowtie \pi_{R_i}(r) = r$ (zero spurious tuples).
- **Binary lossless rule:** $(R_1 \cap R_2)^+$ contains $R_1$ or $R_2$.
- **3+ tables:** Use the **Chase test** (look for an all-$a$ row).
- **Dependency preservation:** $(F_1 \cup \dots \cup F_k)^+ = F^+$.
- **3NF:** Always lossless + dependency-preserving. **BCNF:** Always lossless, not always dependency-preserving.
- **1-Minute Spoken Interview Answer:** "A lossless-join decomposition ensures that joining the decomposed tables back together produces the exact original rows with no spurious tuples; for two tables, this holds iff their shared columns form a superkey of at least one table. Dependency preservation ensures every functional dependency in $F^+$ can be enforced locally on individual tables without joining. 3NF always achieves both, whereas BCNF always achieves lossless join but can occasionally sacrifice dependency preservation."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What does "lossless" mean in lossless-join decomposition?</summary>

- **Concise Answer (2–5 sentences):** "Lossless" means no *information* is lost—specifically, when you natural-join the decomposed tables back together, you get the exact original relation with zero spurious (phantom) rows. Ironically, a *lossy* decomposition actually produces *more* rows on join than the original table, because you lost track of which values belonged together.
- **Go Deeper:** Mathematically, $\pi_{R_1}(r) \bowtie \pi_{R_2}(r) \supseteq r$ always holds; lossless means equality ($=$), while lossy means strict superset ($\supset$).
- **Likely Follow-Up:** How do you test lossless join for two tables? Check if $(R_1 \cap R_2)^+$ contains $R_1$ or $R_2$.
- **Common Trap:** Thinking "lossy" means rows disappear when you join the tables back.
</details>

<details>
<summary>2. [Basic] If R1 and R2 have no common attributes (R1 intersect R2 = empty), can the decomposition be lossless?</summary>

- **Concise Answer (2–5 sentences):** Almost never—only in the degenerate case where at least one of $R_1$ or $R_2$ has at most one possible tuple (i.e., $\emptyset \to R_1$ or $\emptyset \to R_2$, meaning all columns in that table are constant). For any normal table with non-trivial data, an empty intersection produces a Cartesian product $R_1 \times R_2$ on join, which is lossy.
- **Go Deeper:** In practice, $R_1 \cap R_2 \neq \emptyset$ is a basic sanity check before even computing closures.
- **Likely Follow-Up:** What if $R_1 \cap R_2$ is non-empty, is that enough for lossless join? No—the intersection must be a **superkey** of $R_1$ or $R_2$.
- **Common Trap:** Assuming any shared column (even a non-key column like `city`) makes a join lossless.
</details>

<details>
<summary>3. [Intermediate] Check if R(A, B, C) with F = {A -> B} decomposed into R1(A, B) and R2(B, C) is lossless.</summary>

- **Concise Answer (2–5 sentences):** $R_1 \cap R_2 = \{B\}$. Under $F = \{A \to B\}$, $B^+ = \{B\}$, which contains neither $R_1 = \{A, B\}$ nor $R_2 = \{B, C\}$. Therefore, the decomposition is **lossy**. (For example, `(1, x, 10)` and `(2, x, 20)` join on `B = x` to produce 4 rows instead of 2.)
- **Go Deeper:** To make it lossless, decompose into $R_1(A, B)$ and $R_2(A, C)$ so the intersection $\{A\}$ is a key of $R_1$.
- **Likely Follow-Up:** Is $R_1(A, B), R_2(A, C)$ dependency-preserving? Yes, $A \to B$ is in $R_1$.
- **Common Trap:** Seeing `A -> B` and `B` in both tables and assuming that's enough without checking which side of the arrow `B` is on.
</details>

<details>
<summary>4. [Intermediate] Why does dependency preservation matter in production databases?</summary>

- **Concise Answer (2–5 sentences):** Because every preserved FD can be enforced on a single table using standard `PRIMARY KEY` or `UNIQUE` constraints, which are checked with a fast index lookup on insert/update. If an FD is not preserved, enforcing it requires a cross-table join or trigger on every write, adding latency and lock contention.
- **Go Deeper:** SQL databases don't natively support `ASSERTION` (cross-table `CHECK` constraints) in mainstream engines like PostgreSQL or MySQL, making non-preserved FDs painful to enforce declaratively.
- **Likely Follow-Up:** What do teams do when BCNF loses a dependency? Either stay in 3NF or enforce the lost FD in the application/service layer.
- **Common Trap:** Thinking dependency preservation only matters for `SELECT` queries (it actually matters for `INSERT`/`UPDATE` integrity!).
</details>

<details>
<summary>5. [Intermediate] Explain the Chase test in 3 steps.</summary>

- **Concise Answer (2–5 sentences):** First, create a table with one row per decomposed relation $R_i$ and one column per attribute, placing $a_j$ where $A_j \in R_i$ and $b_{ij}$ otherwise. Second, for each FD $X \to Y \in F$, whenever two rows agree on all $X$ columns, unify their $Y$ columns (replacing $b$'s with $a_j$ if present). Third, if any row becomes all $a$'s, the decomposition is lossless; otherwise it is lossy.
- **Go Deeper:** The Chase test works for any number of relations $k \ge 2$ and can even be extended to MVDs and Join Dependencies.
- **Likely Follow-Up:** What does a row of all $a$'s prove? It proves that joining the projections forces a unique reconstruction of the original tuple.
- **Common Trap:** Overwriting an $a_j$ with a $b_{ij}$ during unification (always keep $a_j$!).
</details>

<details>
<summary>6. [Advanced] Can a decomposition be dependency-preserving without every FD of F appearing verbatim inside a single Ri?</summary>

- **Concise Answer (2–5 sentences):** Yes! Dependency preservation requires $(F_1 \cup \dots \cup F_k)^+ = F^+$, not $F_1 \cup \dots \cup F_k = F$. An FD $X \to Y \in F$ might not fit inside any single $R_i$, yet still be implied by the transitive closure of FDs projected onto $R_1, \dots, R_k$ (e.g., $D \to A$ implied by $D \to C \in R_3$, $C \to B \in R_2$, $B \to A \in R_1$).
- **Go Deeper:** That is why you must project $F^+$ (or run the polynomial local-closure test) rather than just checking if $X \cup Y \subseteq R_i$ for each $X \to Y \in F$.
- **Likely Follow-Up:** How fast is the local-closure test? Polynomial in $|F|$ and $|R|$, avoiding the exponential computation of $F^+$.
- **Common Trap:** Falsely declaring a decomposition non-preserving just because one FD in $F$ spans multiple $R_i$'s.
</details>

<details>
<summary>7. [Advanced] Can a relation always be decomposed into BCNF with lossless join AND dependency preservation?</summary>

- **Concise Answer (2–5 sentences):** No. While a lossless-join BCNF decomposition always exists, there are schemas (such as `R(A, B, C)` with `{AB -> C, C -> B}`) where *every* BCNF decomposition fails to preserve `AB -> C`. In contrast, a 3NF decomposition that is both lossless-join and dependency-preserving *always* exists (via Bernstein's synthesis).
- **Go Deeper:** This fundamental impossibility theorem is the exact reason 3NF remains important alongside BCNF.
- **Likely Follow-Up:** Verify why `R(A, B, C)` with `{AB -> C, C -> B}` cannot be both BCNF and dependency-preserving. Its only BCNF split is on `C -> B` into `R1(C, B)` and `R2(C, A)`, which separates `A` and `B`, losing `AB -> C`.
- **Common Trap:** Claiming BCNF is always strictly better than 3NF in all criteria.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Given $R(A, B, C, D)$ and $F = \{ A \to B,\; C \to D \}$, test whether $R_1(A, B, C)$ and $R_2(C, D)$ is (a) lossless-join and (b) dependency-preserving.

<details>
<summary>Solution</summary>

- **Lossless-join:** $R_1 \cap R_2 = \{C\}$. Compute $C^+ = \{C, D\} = R_2$. Since $R_2 \subseteq (R_1 \cap R_2)^+$, it is **lossless-join**.
- **Dependency-preserving:** $A \to B$ is in $R_1(A, B, C)$ and $C \to D$ is in $R_2(C, D)$. Both FDs are directly preserved. **Dependency-preserving.**

</details>

---

## 14. Further Reading
- Silberschatz, Korth, Sudarshan — *Database System Concepts*, Chapter 7 (Decomposition Using Functional Dependencies)
- Ullman, Widom — *A First Course in Database Systems*, Chapter 3 (Chase Algorithm)

---
**Navigation:** [Previous: MVD, 4NF, and 5NF Overview](./04-mvd-4nf-and-5nf-overview.md) | [Module Index](./README.md) | [Next: Canonical Cover & Minimal Cover](./06-canonical-cover-and-minimal-cover.md)
