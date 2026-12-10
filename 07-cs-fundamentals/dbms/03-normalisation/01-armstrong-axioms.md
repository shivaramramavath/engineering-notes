# Armstrong's Axioms

> **Summary:** Armstrong's axioms are a sound and complete set of three inference rules (Reflexivity, Augmentation, Transitivity) used to derive all functional dependencies logically implied by a given set $F$.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [00: Functional Dependencies & Closure](./00-functional-dependencies-and-closure.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 15–20 min |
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
**Armstrong's axioms** (introduced by William W. Armstrong in 1974) are three fundamental inference rules for deriving the closure $F^+$ from a set of functional dependencies $F$:

1. **Reflexivity:** If $Y \subseteq X$, then $X \to Y$. (Produces trivial FDs.)
2. **Augmentation:** If $X \to Y$, then $XZ \to YZ$ for any attribute set $Z$. (Here $XZ$ means $X \cup Z$.)
3. **Transitivity:** If $X \to Y$ and $Y \to Z$, then $X \to Z$.

From these three primary axioms, three convenient **derived rules** follow:
4. **Union (Additivity):** If $X \to Y$ and $X \to Z$, then $X \to YZ$.
5. **Decomposition (Projectivity):** If $X \to YZ$, then $X \to Y$ and $X \to Z$.
6. **Pseudotransitivity:** If $X \to Y$ and $WY \to Z$, then $WX \to Z$.

---

## 2. Why It Exists
- **Formal proof system:** Provides a syntactic way to prove $X \to Y \in F^+$ without testing every possible relation instance.
- **Soundness & Completeness:**
  - **Sound:** Every FD derived using Armstrong's axioms holds in every valid relation instance satisfying $F$ (no false positives).
  - **Complete:** Every FD that holds in all relation instances satisfying $F$ can be derived using Armstrong's axioms (no missed dependencies).

---

## 3. Intuition & Analogy
Think of Armstrong's axioms like **algebraic identities** (e.g., $a=b \implies a+c = b+c$):
- **Reflexivity** is "if you have a box containing $(A, B)$, you obviously know $A$."
- **Augmentation** is "adding the same extra label $Z$ to both sides of a valid rule keeps it valid."
- **Transitivity** is "if $A$ unlocks $B$ and $B$ unlocks $C$, then $A$ unlocks $C$."

---

## 4. How It Works
To prove an FD using Armstrong's axioms (or derived rules), chain rules step-by-step from the given set $F$:

```mermaid
flowchart LR
    F["Given FDs in F"] --> R1["Reflexivity: Y subset X => X -> Y"]
    F --> R2["Augmentation: X -> Y => XZ -> YZ"]
    F --> R3["Transitivity: X -> Y, Y -> Z => X -> Z"]
    R1 --> D["Derived Rules: Union, Decomposition, Pseudotransitivity"]
    R2 --> D
    R3 --> D
    D --> C["Proves any FD in F+"]
```

**Proving the Derived Rules from the 3 Primary Axioms:**
- **Union** ($X \to Y, X \to Z \implies X \to YZ$):
  1. $X \to Y \implies XX \to XY$ (Augmentation by $X$, i.e., $X \to XY$).
  2. $X \to Z \implies XY \to YZ$ (Augmentation by $Y$).
  3. $X \to XY$ and $XY \to YZ \implies X \to YZ$ (Transitivity).
- **Decomposition** ($X \to YZ \implies X \to Y$):
  1. $Y \subseteq YZ \implies YZ \to Y$ (Reflexivity).
  2. $X \to YZ$ and $YZ \to Y \implies X \to Y$ (Transitivity).
- **Pseudotransitivity** ($X \to Y, WY \to Z \implies WX \to Z$):
  1. $X \to Y \implies WX \to WY$ (Augmentation by $W$).
  2. $WX \to WY$ and $WY \to Z \implies WX \to Z$ (Transitivity).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Soundness** | Any FD derived by the axioms is guaranteed to be semantically valid in all instances satisfying $F$. |
| **Completeness** | Every semantically valid FD implied by $F$ can be syntactically derived by the axioms. |
| **Reflexivity** | $Y \subseteq X \implies X \to Y$. |
| **Augmentation** | $X \to Y \implies XZ \to YZ$. |
| **Transitivity** | $X \to Y \text{ and } Y \to Z \implies X \to Z$. |
| **Pseudotransitivity** | $X \to Y \text{ and } WY \to Z \implies WX \to Z$. |

---

## 6. Worked Example / Numerical

**Problem:** Given $R(A, B, C, G, H, I)$ and $F = \{ A \to B,\; A \to C,\; CG \to H,\; CG \to I,\; B \to H \}$, prove using Armstrong's axioms (and derived rules) that:
1. $A \to H$
2. $AG \to I$
3. $CG \to HI$

**Worked Proof:**
1. **Prove $A \to H$:**
   - Given $A \to B$ and $B \to H$.
   - By **Transitivity**, $A \to H$.
2. **Prove $AG \to I$:**
   - Given $A \to C$.
   - By **Augmentation** with $G$, $AG \to CG$.
   - Given $CG \to I$.
   - By **Transitivity** ($AG \to CG$ and $CG \to I$), $AG \to I$.
   - *(Shortcut: Pseudotransitivity directly on $A \to C$ and $CG \to I$ gives $AG \to I$.)*
3. **Prove $CG \to HI$:**
   - Given $CG \to H$ and $CG \to I$.
   - By **Union**, $CG \to HI$.

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Minimal, elegant 3-rule foundation that is provably sound and complete.
  - Useful for formal proofs and understanding *why* closure algorithms work.
- **Disadvantages:**
  - Computing the entire $F^+$ by blindly applying Armstrong's axioms is exponential and impractical for large schemas.
  - In practice, use the linear/polynomial **attribute closure ($X^+$)** algorithm to test entailment $Y \subseteq X^+$.

---

## 8. Comparison Table

| Rule | Type | Formula | Intuition |
| :--- | :--- | :--- | :--- |
| **Reflexivity** | Primary | $Y \subseteq X \implies X \to Y$ | Subset is always determined |
| **Augmentation** | Primary | $X \to Y \implies XZ \to YZ$ | Add same attributes to both sides |
| **Transitivity** | Primary | $X \to Y, Y \to Z \implies X \to Z$ | Chain two FDs |
| **Union** | Derived | $X \to Y, X \to Z \implies X \to YZ$ | Combine RHS with same LHS |
| **Decomposition** | Derived | $X \to YZ \implies X \to Y, X \to Z$ | Split RHS |
| **Pseudotransitivity** | Derived | $X \to Y, WY \to Z \implies WX \to Z$ | Substitute $X$ for $Y$ in LHS |

---

## 9. Real-World Usage
- **Automated Schema Tools & Verifiers:** Normalisation tools and DBMS textbooks build canonical cover and BCNF/3NF synthesis algorithms on top of Armstrong's axioms (specifically decomposition, union, and closure equivalence).
- **Multi-Valued Dependencies (4NF):** Armstrong's axioms are extended with complementation, MVD augmentation, and MVD transitivity when reasoning about 4NF.

---

## 10. Common Misconceptions
- **Misconception 1:** *"Augmentation means you can add attributes only to the left-hand side ($X \to Y \implies XZ \to Y$)."*  
  **Correction:** Wait—$XZ \to Y$ *is* also valid (by reflexivity $XZ \to X$ and transitivity $X \to Y$), and Augmentation officially adds $Z$ to **both** sides ($XZ \to YZ$). Adding $Z$ *only* to the RHS ($X \to YZ$) is **invalid**!
- **Misconception 2:** *"You can decompose the LHS just like the RHS."*  
  **Correction:** Decomposition only applies to the RHS. $AB \to C$ does not imply $A \to C$.
- **Misconception 3:** *"The 6 rules are all independent axioms."*  
  **Correction:** Only Reflexivity, Augmentation, and Transitivity are axioms; Union, Decomposition, and Pseudotransitivity are derived theorems.

---

## 11. Quick Revision
- **3 Primary Axioms:** Reflexivity ($Y \subseteq X \implies X \to Y$), Augmentation ($X \to Y \implies XZ \to YZ$), Transitivity ($X \to Y, Y \to Z \implies X \to Z$).
- **3 Derived Rules:** Union, Decomposition (RHS only!), Pseudotransitivity.
- **Sound:** Never derives a false FD.
- **Complete:** Can derive *every* implied FD in $F^+$.
- **Practical takeaway:** Use $X^+$ closure in algorithms, Armstrong's axioms in proofs.
- **1-Minute Spoken Interview Answer:** "Armstrong's axioms are three rules—Reflexivity, Augmentation, and Transitivity—that let us derive every functional dependency logically implied by a starting set $F$. Reflexivity says a set determines any subset of itself; Augmentation says we can add the same attributes to both sides of an FD; and Transitivity lets us chain $X \to Y$ and $Y \to Z$ into $X \to Z$. They are both sound and complete, and from them we derive Union, RHS Decomposition, and Pseudotransitivity."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the three primary Armstrong's axioms?</summary>

- **Concise Answer (2–5 sentences):** The three primary axioms are Reflexivity (if $Y \subseteq X$, then $X \to Y$), Augmentation (if $X \to Y$, then $XZ \to YZ$), and Transitivity (if $X \to Y$ and $Y \to Z$, then $X \to Z$). Together, they are sufficient to derive all implied functional dependencies.
- **Go Deeper:** Other rules like Union and Decomposition are convenience shortcuts derived from these three.
- **Likely Follow-Up:** Why are they called "axioms"? Because they are the minimal foundational rules assumed without proof within the formal system.
- **Common Trap:** Listing Union or Decomposition as one of the three primary axioms instead of Reflexivity or Augmentation.
</details>

<details>
<summary>2. [Basic] What does it mean for Armstrong's axioms to be "sound and complete"?</summary>

- **Concise Answer (2–5 sentences):** Soundness means every FD derived by the axioms is guaranteed to be true in every relation instance that satisfies the original FD set $F$. Completeness means that every FD that holds across all valid instances of $F$ can actually be derived using the axioms. Together, syntactic derivation matches semantic truth.
- **Go Deeper:** Completeness is proven by showing that if an FD $X \to Y$ cannot be derived, one can construct a two-tuple counterexample relation satisfying $F$ where $t_1[X] = t_2[X]$ (on $X^+$) but $t_1[Y] \neq t_2[Y]$.
- **Likely Follow-Up:** Are Armstrong's axioms also complete for multi-valued dependencies (MVDs)? No; MVDs require additional axioms (complementation, MVD augmentation, MVD transitivity).
- **Common Trap:** Confusing soundness ("no wrong results") with completeness ("no missing results").
</details>

<details>
<summary>3. [Intermediate] Prove the Union rule using only the three primary axioms.</summary>

- **Concise Answer (2–5 sentences):** Given $X \to Y$ and $X \to Z$: first augment $X \to Y$ with $X$ to get $X \to XY$ (since $XX = X$). Next, augment $X \to Z$ with $Y$ to get $XY \to YZ$. Finally, apply Transitivity to $X \to XY$ and $XY \to YZ$ to obtain $X \to YZ$.
- **Go Deeper:** Notice how Augmentation + Transitivity does all the heavy lifting here.
- **Likely Follow-Up:** Can you also prove Decomposition ($X \to YZ \implies X \to Y$)? Yes: $YZ \to Y$ by Reflexivity (since $Y \subseteq YZ$), then Transitivity with $X \to YZ$ yields $X \to Y$.
- **Common Trap:** Trying to use Decomposition to prove Union (circular reasoning).
</details>

<details>
<summary>4. [Intermediate] Is "if X -> Y, then X -> YZ" a valid rule? Why or why not?</summary>

- **Concise Answer (2–5 sentences):** No, it is invalid. Knowing $X$ determines $Y$ tells you nothing about an unrelated attribute $Z$. For example, `emp_id -> name` does not imply `emp_id -> (name, random_attribute)` if `random_attribute` can vary independently for the same employee.
- **Go Deeper:** Augmentation requires adding $Z$ to **both** sides ($XZ \to YZ$), or adding $Z$ only to the **LHS** ($XZ \to Y$ is valid, because $XZ \to X \to Y$).
- **Likely Follow-Up:** When *is* $X \to YZ$ valid? Only if $X \to Z$ also holds (by the Union rule).
- **Common Trap:** Misremembering Augmentation as adding $Z$ only to the RHS.
</details>

<details>
<summary>5. [Intermediate] Explain Pseudotransitivity and give a concrete example.</summary>

- **Concise Answer (2–5 sentences):** Pseudotransitivity states that if $X \to Y$ and $WY \to Z$, then $WX \to Z$. Intuitively, if $X$ determines $Y$, you can substitute $X$ in place of $Y$ on the left-hand side of another FD. For example, if `zip -> city` and `(city, street) -> tax_zone`, then `(zip, street) -> tax_zone`.
- **Go Deeper:** It is derived by augmenting $X \to Y$ with $W$ to get $WX \to WY$, then applying Transitivity with $WY \to Z$.
- **Likely Follow-Up:** Why do we rarely use Pseudotransitivity manually when solving interview problems? Because computing attribute closure $(WX)^+$ automatically captures it.
- **Common Trap:** Dropping $W$ and concluding $X \to Z$ directly.
</details>

<details>
<summary>6. [Intermediate] Why don't DBMS tools compute F+ using Armstrong's axioms at runtime?</summary>

- **Concise Answer (2–5 sentences):** Because the size of $F^+$ can be exponential in the number of attributes ($O(2^{2|R|})$), generating every possible implied FD is computationally infeasible for wide tables. Instead, algorithms compute the attribute closure $X^+$ on demand in $O(|F| \cdot |R|)$ polynomial time, which answers membership and key questions without enumerating $F^+$.
- **Go Deeper:** For a table with 20 attributes, $F^+$ could contain millions of FDs, whereas $X^+$ has at most 20 attributes.
- **Likely Follow-Up:** When do we ever need a compact representation of $F^+$? When computing a **canonical/minimal cover** $F_c$, which is a minimal equivalent subset of FDs.
- **Common Trap:** Thinking you must list all of $F^+$ to find candidate keys or check BCNF.
</details>

<details>
<summary>7. [Advanced] Can Armstrong's axioms infer an FD X -> Y if F is empty?</summary>

- **Concise Answer (2–5 sentences):** Yes, but only trivial FDs where $Y \subseteq X$, via the Reflexivity axiom. Augmentation and Transitivity require at least one existing FD to operate on, so no non-trivial FD can ever be derived from an empty set $F = \emptyset$.
- **Go Deeper:** In that case, the only superkey of $R$ is $R$ itself, and $R$ is automatically in BCNF (since there are no non-trivial FDs to violate it).
- **Likely Follow-Up:** What is $X^+$ when $F = \emptyset$? Simply $X$ itself.
- **Common Trap:** Saying "nothing can be derived from an empty $F$" and forgetting trivial FDs from Reflexivity.
</details>

<details>
<summary>8. [Advanced] How does the soundness/completeness proof of Armstrong's axioms connect to the attribute closure algorithm?</summary>

- **Concise Answer (2–5 sentences):** The attribute closure algorithm is a direct constructive implementation of Armstrong's axioms. Starting with $X^+ = X$ uses Reflexivity; adding $R_{\text{side}}$ when $L \subseteq X^+$ uses Augmentation, Transitivity, and Union; and the fixed-point stopping condition proves completeness by showing any attribute outside $X^+$ can differ across two tuples that agree on $X^+$.
- **Go Deeper:** Specifically, construct a two-tuple relation where $t_1$ and $t_2$ have `0` for all attributes in $X^+$ and `0` vs `1` for all attributes in $R \setminus X^+$. Every FD in $F$ is satisfied, proving no attribute outside $X^+$ can be determined by $X$.
- **Likely Follow-Up:** Does this mean $Y \subseteq X^+ \iff (X \to Y) \in F^+$? Yes, they are mathematically equivalent.
- **Common Trap:** Treating attribute closure and Armstrong's axioms as unrelated mechanisms.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Given $F = \{ A \to B,\; BC \to D,\; D \to E \}$, prove $AC \to E$ using Armstrong's axioms.

<details>
<summary>Solution</summary>

1. $A \to B \implies AC \to BC$ (Augmentation with $C$).
2. $AC \to BC$ and $BC \to D \implies AC \to D$ (Transitivity).
3. $AC \to D$ and $D \to E \implies AC \to E$ (Transitivity).

</details>

**Problem 2:** Given $F = \{ A \to BC,\; B \to D,\; C \to E \}$, prove $A \to DE$.

<details>
<summary>Solution</summary>

1. $A \to BC \implies A \to B$ and $A \to C$ (Decomposition).
2. $A \to B$ and $B \to D \implies A \to D$ (Transitivity).
3. $A \to C$ and $C \to E \implies A \to E$ (Transitivity).
4. $A \to D$ and $A \to E \implies A \to DE$ (Union).

</details>

---

## 14. Further Reading
- W. W. Armstrong (1974), *Dependency Structures of Data Base Relationships*, IFIP Congress.
- Silberschatz, Korth, Sudarshan — *Database System Concepts*, Chapter 7 (Functional-Dependency Theory).

---
**Navigation:** [Previous: Functional Dependencies & Closure](./00-functional-dependencies-and-closure.md) | [Module Index](./README.md) | [Next: Finding Candidate Keys](./02-finding-candidate-keys.md)
