# Canonical Cover and Minimal Cover

> **Summary:** A canonical (or minimal) cover $F_c$ is a simplified, irredundant set of functional dependencies equivalent to $F$ ($F_c^+ = F^+$) with singleton right-hand sides, no extraneous attributes on any left-hand side, and no redundant dependencies.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [00: Functional Dependencies & Closure](./00-functional-dependencies-and-closure.md), [05: Lossless-Join & Dependency Preservation](./05-lossless-join-and-dependency-preservation.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20–25 min |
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
A **canonical cover** (also called a **minimal cover**) $F_c$ of an FD set $F$ satisfies four conditions:
1. **Equivalence:** $F_c^+ = F^+$.
2. **Singleton RHS:** Every FD in $F_c$ has a single attribute on the right-hand side ($X \to A$). *(Note: Some textbooks combine FDs with the same LHS at the very end via Union; both conventions represent the same minimal information.)*
3. **No extraneous LHS attributes:** For every $X \to A \in F_c$, no proper subset $X' \subset X$ gives $A \in (X')^+_{F_c}$.
4. **No redundant FDs:** Removing any FD $X \to A$ from $F_c$ changes the closure (i.e., $A \notin X^+_{F_c \setminus \{X \to A\}}$).

---

## 2. Why It Exists
- **Minimising constraint checks:** Enforcing 10 redundant FDs wastes CPU and index overhead; $F_c$ gives the smallest equivalent rule set.
- **Bernstein's 3NF Synthesis Algorithm:** To synthesise a **lossless, dependency-preserving 3NF** schema automatically, you *must* start from a canonical cover $F_c$ (otherwise you create unnecessary, unnormalised tables).

---

## 3. Intuition & Analogy
Think of computing $F_c$ like **simplifying a list of directions**:
1. Break compound instructions into one step each ("Turn left and go 2 blocks" $\to$ two steps).
2. Trim unnecessary prerequisites ("If you have a ticket and ID, you can enter" $\to$ if ID alone already gets you a ticket, drop "ticket").
3. Delete duplicate or implied steps ("If A implies B and B implies C, delete 'A implies C'").

---

## 4. How It Works
**Three-Step Minimal Cover Algorithm:**

1. **Step 1 — Split RHS (Singleton Decomposition):**  
   Replace every $X \to A_1 A_2 \dots A_m$ with $X \to A_1, X \to A_2, \dots, X \to A_m$.
2. **Step 2 — Remove Extraneous LHS Attributes:**  
   For each FD $X \to A$ with $|X| > 1$ and each attribute $B \in X$:
   - Check if $B$ is extraneous: compute $(X \setminus \{B\})^+$ using the current FD set.
   - If $A \in (X \setminus \{B\})^+$, then $B$ is extraneous—replace $X \to A$ with $(X \setminus \{B\}) \to A$.
3. **Step 3 — Remove Redundant FDs:**  
   For each FD $X \to A$ in the current set $F'$:
   - Compute $X^+$ using $F' \setminus \{X \to A\}$.
   - If $A \in X^+_{F' \setminus \{X \to A\}}$, delete $X \to A$ from $F'$.

*(Optional Step 4 — Union: Combine FDs with identical LHS, e.g., $A \to B$ and $A \to D$ into $A \to BD$, if the textbook/interviewer prefers grouped canonical form.)*

```mermaid
flowchart LR
    S0["Input FD set F"] --> S1["Step 1: Split RHS into singletons"]
    S1 --> S2["Step 2: Remove extraneous LHS attributes"]
    S2 --> S3["Step 3: Delete redundant FDs"]
    S3 --> S4["Output: Minimal Cover Fc"]
```

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Extraneous Attribute** | An attribute in the LHS (or RHS) of an FD that can be removed without changing $F^+$. |
| **Redundant FD** | An FD derivable from the remaining FDs in the set. |
| **Canonical / Minimal Cover ($F_c$)** | Irredundant, equivalent FD set with minimal LHSs and no redundant FDs. |
| **Bernstein's Algorithm** | 3NF synthesis algorithm that turns each FD in $F_c$ into a relation and adds a candidate key if none is contained. |

---

## 6. Worked Example / Numerical

**Problem:** Find a canonical/minimal cover for $R(A, B, C, D)$ with:  
$F = \{ A \to BC,\; B \to C,\; A \to B,\; AB \to C,\; AC \to D \}$.

**Worked Steps:**

- **Step 1: Split RHS into singletons:**
  1. $A \to B$
  2. $A \to C$
  3. $B \to C$
  4. $A \to B$ *(duplicate—drop immediately)*
  5. $AB \to C$
  6. $AC \to D$
  Current set: $\{ A \to B,\; A \to C,\; B \to C,\; AB \to C,\; AC \to D \}$.

- **Step 2: Remove extraneous LHS attributes:**
  - Check $AB \to C$:
    - Is $B$ extraneous? $(AB \setminus \{B\})^+ = A^+ = \{A, B, C, D\}$. Since $C \in A^+$, **$B$ is extraneous**. Replace $AB \to C$ with $A \to C$ (already in set, so $AB \to C$ merges into $A \to C$).
  - Check $AC \to D$:
    - Is $C$ extraneous? $(AC \setminus \{C\})^+ = A^+ = \{A, B, C, D\}$. Since $D \in A^+$, **$C$ is extraneous**. Replace $AC \to D$ with $A \to D$.
  - Current set: $\{ A \to B,\; A \to C,\; B \to C,\; A \to D \}$.

- **Step 3: Remove redundant FDs:**
  - Check $A \to B$: Without it, $A^+ = \{A, C, D\}$ ($B \notin A^+$). **Keep $A \to B$.**
  - Check $A \to C$: Without it ($F' = \{A \to B, B \to C, A \to D\}$), $A^+ = \{A, B, C, D\}$. Since $C \in A^+$, **$A \to C$ is redundant — delete it!**
  - Check $B \to C$: Without it, $B^+ = \{B\}$ ($C \notin B^+$). **Keep $B \to C$.**
  - Check $A \to D$: Without it, $A^+ = \{A, B, C\}$ ($D \notin A^+$). **Keep $A \to D$.**

- **Final Minimal Cover:**
  $$F_c = \{ A \to B,\; B \to C,\; A \to D \}$$
  *(Or grouped: $\{ A \to BD,\; B \to C \}$.)*

*(Verified equivalent to $F$ via Python script in `E:\Learning\cs-scratch\verify_normalisation.py`.)*

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Eliminates duplicate/implied rules before schema synthesis.
  - Feeds directly into Bernstein's 3NF algorithm (guaranteed lossless + dependency-preserving in polynomial time).
- **Disadvantages:**
  - **Not unique:** Depending on the order in which you test redundant FDs, you can get different (equally valid) minimal covers!

---

## 8. Comparison Table

| Property | Original $F$ | Canonical / Minimal Cover $F_c$ | Full Closure $F^+$ |
| :--- | :--- | :--- | :--- |
| **Size** | Arbitrary | Minimal | Exponential |
| **Redundant FDs?** | Possible | None | Many |
| **Extraneous LHS attrs?** | Possible | None | Many |
| **Unique?** | N/A | **No** (order-dependent) | **Yes** (unique for a given $F$) |

---

## 9. Real-World Usage
- **3NF Schema Synthesis (Bernstein's Algorithm):**
  1. Compute $F_c$ (with grouped RHS).
  2. Create a table $R_i = X \cup Y$ for each $X \to Y \in F_c$.
  3. If no $R_i$ contains a candidate key of $R$, add one table containing a candidate key.
  4. Remove any table $R_i$ that is a subset of another $R_j$.
  - Using our worked example $F_c = \{A \to BD, B \to C\}$: tables are $R_1(A, B, D)$ (contains key `A`) and $R_2(B, C)$ — lossless, dependency-preserving, and in 3NF (here even BCNF!).

---

## 10. Common Misconceptions
- **Misconception 1:** *"The canonical cover of $F$ is unique."*  
  **Correction:** False! For $F = \{A \to B, B \to A, A \to C, B \to C\}$, removing $A \to C$ gives $\{A \to B, B \to A, B \to C\}$, whereas removing $B \to C$ gives $\{A \to B, B \to A, A \to C\}$. Both are valid minimal covers.
- **Misconception 2:** *"You can remove redundant FDs before splitting RHS and removing extraneous LHS attributes."*  
  **Correction:** Always follow the order: **1. Split RHS $\to$ 2. Remove extraneous LHS $\to$ 3. Remove redundant FDs**. Skipping Step 2 first can leave partially redundant FDs behind.
- **Misconception 3:** *"If you delete an FD in Step 3, you still use the original $F$ to test the remaining FDs."*  
  **Correction:** You must test each remaining FD against the **currently surviving** set $F' \setminus \{f\}$, not the old set $F$ (otherwise you might delete two mutually redundant FDs like $A \to B$ and $B \to A$? Wait: if $A \to C$ and $B \to C$ are both derivable via $A \leftrightarrow B$, testing both against the *original* $F$ would delete *both*!).

---

## 11. Quick Revision
- **Minimal Cover $F_c$:** Equivalent to $F$, singleton RHS, no extraneous LHS attributes, no redundant FDs.
- **Order of steps:** (1) Split RHS $\to$ (2) Trim LHS $\to$ (3) Delete redundant FDs.
- **Not unique:** Testing order can yield different valid minimal covers.
- **Must update $F'$ in-place** as soon as an FD is deleted in Step 3.
- **Main application:** Input to **Bernstein's 3NF synthesis algorithm**.
- **1-Minute Spoken Interview Answer:** "A canonical or minimal cover $F_c$ is the smallest equivalent representation of a functional dependency set $F$. We compute it in three steps: first, split every right-hand side into single attributes; second, remove any extraneous attribute from a composite left-hand side if the remaining attributes still determine the right-hand side; and third, delete any FD that can be derived from the remaining FDs. Canonical covers are not unique, and their primary use is feeding Bernstein's algorithm to synthesise a lossless, dependency-preserving 3NF schema."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the three properties of a minimal cover?</summary>

- **Concise Answer (2–5 sentences):** A minimal cover $F_c$ of $F$ is equivalent to $F$ ($F_c^+ = F^+$) and has: (1) a single attribute on the right-hand side of every FD, (2) no extraneous attributes on any left-hand side, and (3) no redundant FDs (removing any FD changes the closure).
- **Go Deeper:** Some definitions also allow grouping FDs with the same LHS at the end (e.g., $A \to B$ and $A \to D$ written as $A \to BD$).
- **Likely Follow-Up:** Is a minimal cover unique? No, the order in which you eliminate redundant FDs can produce different valid minimal covers.
- **Common Trap:** Forgetting to state that $F_c$ must be equivalent to $F$ ($F_c^+ = F^+$).
</details>

<details>
<summary>2. [Basic] Why must you split the RHS into single attributes in Step 1?</summary>

- **Concise Answer (2–5 sentences):** Because one part of a composite RHS might be redundant while another part is not. For example, in $A \to BC$, $C$ might be derivable via $A \to B$ and $B \to C$, whereas $B$ is essential. Splitting into $A \to B$ and $A \to C$ lets Step 3 delete $A \to C$ cleanly while keeping $A \to B$.
- **Go Deeper:** Similarly, an attribute on the LHS might be extraneous for one RHS attribute ($AB \to C$) but required for another ($AB \to D$).
- **Likely Follow-Up:** Can you re-combine RHSs with the same LHS afterward? Yes, that's often done right before Bernstein's 3NF synthesis so each LHS becomes one table.
- **Common Trap:** Leaving $A \to BC$ unsplit and failing to notice $C$ is redundant.
</details>

<details>
<summary>3. [Intermediate] Why must Step 2 (extraneous LHS) be done BEFORE Step 3 (redundant FDs)?</summary>

- **Concise Answer (2–5 sentences):** Because an FD with an extraneous LHS attribute might look non-redundant until its LHS is shrunk, or conversely, shrinking an LHS might make another FD redundant. For instance, if you have $AB \to C$ and $A \to B$, shrinking $AB \to C$ to $A \to C$ might then reveal that another FD $A \to C$ (or $D \to C$ via $A$) is redundant.
- **Go Deeper:** Even more critically, if you have $\{A \to B, AB \to C, A \to C\}$, $AB \to C$ is redundant in Step 3, whereas if you only had $\{A \to B, AB \to C\}$, Step 3 wouldn't delete $AB \to C$—only Step 2 shrinks it to $A \to C$.
- **Likely Follow-Up:** What if you re-check Step 2 after Step 3? It's safe, though mathematically unnecessary if Step 2 was done exhaustively first.
- **Common Trap:** Deleting FDs in Step 3 using the *original* $F$ instead of updating $F'$ as you go.
</details>

<details>
<summary>4. [Intermediate] Give an example where a relation has two different minimal covers.</summary>

- **Concise Answer (2–5 sentences):** Consider $F = \{ A \to B,\; B \to A,\; A \to C,\; B \to C \}$. Both $A \to C$ and $B \to C$ are individually derivable from the other three FDs, but you cannot delete both. Deleting $A \to C$ first yields $\{A \to B, B \to A, B \to C\}$; deleting $B \to C$ first yields $\{A \to B, B \to A, A \to C\}$.
- **Go Deeper:** Notice both minimal covers have the exact same closure $F^+$ and the same number of FDs (3), even though their rules differ.
- **Likely Follow-Up:** Do all minimal covers of $F$ have the same number of FDs? Not necessarily in general, though they always represent the same $F^+$.
- **Common Trap:** Deleting both $A \to C$ and $B \to C$ because each looked redundant against the original $F$.
</details>

<details>
<summary>5. [Intermediate] How does Bernstein's 3NF synthesis algorithm use the canonical cover?</summary>

- **Concise Answer (2–5 sentences):** Bernstein's algorithm computes a canonical cover $F_c$ (with grouped RHSs), creates one relation schema $R_i = X \cup Y$ for each FD $X \to Y \in F_c$, and if none of those relations contains a candidate key of $R$, adds one extra relation containing a candidate key. Finally, it drops any relation that is a subset of another.
- **Go Deeper:** This guarantees **3NF**, **lossless join** (via the candidate-key relation), and **dependency preservation** (every FD in $F_c$ lives in its own relation $R_i$) in polynomial time!
- **Likely Follow-Up:** Why do we need the extra candidate-key table if none exists? Without it, the decomposition could be **lossy** when $F_c$ doesn't cover all attributes in a single connected key.
- **Common Trap:** Applying Bernstein's algorithm directly to $F$ instead of $F_c$, which can violate 3NF (e.g., if $F$ had extraneous attributes).
</details>

<details>
<summary>6. [Advanced] How do you test if an attribute B in X -> A is extraneous without checking the entire F+?</summary>

- **Concise Answer (2–5 sentences):** Compute the attribute closure $(X \setminus \{B\})^+$ under the current FD set $F'$. Attribute $B$ is extraneous if and only if $A \in (X \setminus \{B\})^+_{F'}$. Because closure runs in $O(|F'| \cdot |R|)$ time, this check is fast and exact.
- **Go Deeper:** Note that you do *not* remove $X \to A$ from $F'$ when testing if $B$ is extraneous (though $X \to A$ cannot trigger anyway since $B \notin X \setminus \{B\}$!).
- **Likely Follow-Up:** Can an attribute on the RHS ever be called extraneous? Yes—in textbooks that keep composite RHSs ($X \to AY$), $A$ is extraneous on the RHS if $A \in X^+_{F' \setminus \{X \to AY\} \cup \{X \to Y\}}$, which is equivalent to Step 3 after splitting RHSs.
- **Common Trap:** Forgetting to re-test the remaining attributes in $X$ after removing one extraneous attribute.
</details>

<details>
<summary>8. [Advanced] Why does Bernstein's 3NF synthesis algorithm require a canonical cover as input?</summary>

- **Concise Answer (2–5 sentences):** Bernstein's synthesis creates one relation $R_i = XY$ for each dependency $X \to Y$ in the cover. Without a minimal/canonical cover, redundant FDs and extraneous LHS attributes would produce unnecessary tables, extra columns, and non-minimal candidate keys. Starting from a canonical cover guarantees dependency preservation and lossless join (after ensuring a superkey table is present).
- **Go Deeper:** If two FDs share the same LHS ($A \to B$ and $A \to C$), merging them into $A \to BC$ via Union prevents creating two separate tables for the same determinant $A$.
- **Likely Follow-Up:** Does Bernstein's algorithm always produce BCNF? No—it guarantees 3NF, lossless join, and dependency preservation, whereas BCNF decomposition is lossless but not always dependency-preserving.
- **Common Trap:** Assuming any equivalent FD set works identically in 3NF synthesis without minimizing first.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Find a minimal cover for $F = \{ A \to BC,\; B \to C,\; AB \to D \}$.

<details>
<summary>Solution</summary>

1. **Split RHS:** $\{ A \to B,\; A \to C,\; B \to C,\; AB \to D \}$.
2. **Extraneous LHS:** In $AB \to D$, $(AB \setminus \{B\})^+ = A^+ = \{A, B, C, D\}$. Since $D \in A^+$, $B$ is extraneous $\implies$ replace $AB \to D$ with $A \to D$.  
   Set: $\{ A \to B,\; A \to C,\; B \to C,\; A \to D \}$.
3. **Redundant FDs:** $A \to C$ is derivable from $A \to B$ and $B \to C$ $\implies$ delete $A \to C$.
4. **Minimal Cover:** $\{ A \to B,\; B \to C,\; A \to D \}$.

</details>

---

## 14. Further Reading
- P. A. Bernstein (1976), *Synthesizing Third Normal Form Relations from Functional Dependencies*, ACM TODS.
- Silberschatz, Korth, Sudarshan — *Database System Concepts*, Chapter 7 (Canonical Cover).

---
**Navigation:** [Previous: Lossless-Join & Dependency Preservation](./05-lossless-join-and-dependency-preservation.md) | [Module Index](./README.md) | [Next: Denormalisation & When to Use It](./07-denormalisation-and-when-to-use.md)
