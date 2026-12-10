# Finding Candidate Keys

> **Summary:** A candidate key is a minimal superkey whose attribute closure equals the entire relation schema $R$, and all candidate keys can be found systematically by classifying attributes into essential (never on RHS), optional (on both sides), and redundant (only on RHS).

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [00: Functional Dependencies & Closure](./00-functional-dependencies-and-closure.md), [01: Armstrong's Axioms](./01-armstrong-axioms.md) |
| **Interview Importance** | Editorial judgement: Core |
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
Given a relation schema $R$ and a set of functional dependencies $F$:
- A **superkey** is any attribute set $K \subseteq R$ such that $K^+ = R$.
- A **candidate key** is a **minimal superkey**: $K^+ = R$, and no proper subset $K' \subset K$ satisfies $(K')^+ = R$.
- An attribute is **prime** if it belongs to *at least one* candidate key of $R$, and **non-prime** otherwise.

---

## 2. Why It Exists
- **Normal form classification:** Every normal form from 2NF to BCNF is defined in terms of candidate keys and prime vs. non-prime attributes. Without finding *all* candidate keys, you can easily misclassify a relation (e.g., falsely flag a BCNF or 3NF violation).
- **Schema constraints:** Knowing all candidate keys tells database designers which columns require `PRIMARY KEY` or `UNIQUE NOT NULL` indexes.

---

## 3. Intuition & Analogy
Think of attributes as **locks** and FDs as **keys that open other locks**:
- Any attribute that **never appears on the right-hand side** of any non-trivial FD can *never* be unlocked by any other attribute—so it **must** be in every candidate key (your essential starting keyring).
- Any attribute that **only appears on the right-hand side** (never on the left) unlocks nothing—so adding it to a key only adds dead weight and violates minimality (unless it's not reachable from anything, which contradicts it being on an RHS? Wait: if it's on an RHS, whatever is on that LHS can unlock it, so it never needs to be in a minimal key!).
- Attributes appearing on **both sides** might be needed to bridge gaps, so we test combinations of them with the essential set.

---

## 4. How It Works
**The 3-Bucket Attribute Classification Algorithm:**

1. Partition all attributes of $R$ into four buckets based on non-trivial FDs in $F$ (split RHS into single attributes first for clarity):
   - **Essential ($E$):** Attributes that **never appear on the RHS** of any FD (including attributes not in any FD at all). *Every candidate key must contain $E$.*
   - **RHS-Only ($N$):** Attributes that appear **only on the RHS** and never on the LHS. *Never in any candidate key.*
   - **Both ($B$):** Attributes appearing on **both LHS and RHS**. *May or may not be in a candidate key.*
2. **Test $E$ first:** Compute $E^+$.
   - If $E^+ = R$, then $E$ is the **unique candidate key**! Stop immediately.
3. **Expand with $B$:** If $E^+ \subset R$, test subsets of $B$ of size $1, 2, 3, \dots$ added to $E$:
   - For each subset $S \subseteq B$, form $C = E \cup S$.
   - Skip $C$ if it is a superset of an already-found candidate key (minimality check).
   - Compute $C^+$. If $C^+ = R$, record $C$ as a candidate key.

```mermaid
flowchart TD
    A["Partition attributes: E (not in RHS), B (in both LHS and RHS), N (RHS only)"] --> B["Compute E+"]
    B --> C{"Is E+ = R?"}
    C -- Yes --> D["E is the ONLY candidate key!"]
    C -- No --> E["Try subsets S of B in increasing size 1, 2, ..."]
    E --> F["Form C = E union S; skip if superset of known key"]
    F --> G{"Is C+ = R?"}
    G -- Yes --> H["Record C as candidate key"]
    G -- No --> I["Continue to next subset"]
    H --> I
```

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Superkey** | Attribute set $K$ with $K^+ = R$. |
| **Candidate Key** | Minimal superkey (no proper subset is a superkey). |
| **Primary Key** | The single candidate key chosen by the DBA as the main tuple identifier. |
| **Alternate Key** | Any candidate key not chosen as the primary key. |
| **Prime Attribute** | An attribute belonging to at least one candidate key. |
| **Non-Prime Attribute** | An attribute that does not belong to any candidate key. |

---

## 6. Worked Example / Numerical

**Problem:** Find all candidate keys, prime attributes, and non-prime attributes for:  
$R(A, B, C, D, E, F)$ with $F = \{ A \to B,\; B \to C,\; C \to A,\; CD \to E,\; E \to F \}$.

**Worked Steps:**
1. **Classify attributes:**
   - **RHS attributes:** $\{B, C, A, E, F\}$.
   - **Not in RHS ($E_{\text{essential}}$):** $\{D\}$ (since $D$ never appears on any RHS).
   - **RHS-only ($N$):** $\{F\}$ (appears on RHS of $E \to F$, never on LHS).
   - **Both LHS & RHS ($B_{\text{both}}$):** $\{A, B, C, E\}$.
2. **Test $E_{\text{essential}} = \{D\}$:**
   - $D^+ = \{D\} \neq R$. So $D$ alone is not a key.
3. **Add 1 attribute from $B_{\text{both}} = \{A, B, C, E\}$ to $\{D\}$:**
   - $(AD)^+$: $\{A, D\} \xrightarrow{A \to B} \{A, B, D\} \xrightarrow{B \to C} \{A, B, C, D\} \xrightarrow{CD \to E} \{A, B, C, D, E\} \xrightarrow{E \to F} \{A, B, C, D, E, F\} = R$.  
     $\implies$ **`AD` is a candidate key.**
   - $(BD)^+$: $\{B, D\} \xrightarrow{B \to C} \{B, C, D\} \xrightarrow{C \to A} \{A, B, C, D\} \xrightarrow{CD \to E} \{A, B, C, D, E\} \xrightarrow{E \to F} R$.  
     $\implies$ **`BD` is a candidate key.**
   - $(CD)^+$: $\{C, D\} \xrightarrow{C \to A} \{A, C, D\} \xrightarrow{A \to B} \{A, B, C, D\} \xrightarrow{CD \to E} \{A, B, C, D, E\} \xrightarrow{E \to F} R$.  
     $\implies$ **`CD` is a candidate key.**
   - $(ED)^+$: $\{D, E\} \xrightarrow{E \to F} \{D, E, F\} \neq R$. (Not a key.)
4. **Add 2+ attributes from $B_{\text{both}}$:**
   - Any 2-attribute subset from $\{A, B, C, E\}$ combined with $D$ either contains $A, B,$ or $C$ (already a superset of $AD, BD,$ or $CD$—not minimal) or is $DE$ (already tested). Wait: $\{D, E\}$ has no other subset without $A, B, C$.
5. **Final Answer:**
   - **Candidate Keys:** `{AD, BD, CD}`
   - **Prime Attributes:** `{A, B, C, D}`
   - **Non-Prime Attributes:** `{E, F}`

*(Verified via Python script in `E:\Learning\cs-scratch\verify_normalisation.py`.)*

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages of 3-Bucket Method:**
  - Exponentially shrinks the search space compared to testing all $2^{|R|}-1$ subsets.
  - Guarantees finding *every* candidate key, not just the first one.
- **Disadvantages / Worst Case:**
  - Finding *all* candidate keys is inherently **NP-hard / exponential** in the worst case because a relation can have exponentially many candidate keys (e.g., $R(A_1, B_1, \dots, A_n, B_n)$ with $A_i \leftrightarrow B_i$ has $2^n$ candidate keys).

---

## 8. Comparison Table

| Concept | Superkey | Candidate Key | Primary Key |
| :--- | :--- | :--- | :--- |
| **Uniquely identifies tuple ($K^+ = R$)?** | Yes | Yes | Yes |
| **Minimal (no redundant attribute)?** | Not necessarily | Yes | Yes |
| **Quantity per table** | $\ge 1$ (up to $2^{\|R\|}-1$) | $\ge 1$ | Exactly 1 (chosen by DBA) |
| **NULLs allowed in SQL?** | N/A (concept) | `UNIQUE` allows NULLs (SQL) | `PRIMARY KEY` forbids NULLs |

---

## 9. Real-World Usage
- **Indexing & Constraints:** Identifying all candidate keys ensures you place `UNIQUE NOT NULL` constraints on alternate keys (e.g., `email` and `ssn` alongside `user_id` PK) so data integrity isn't bypassed.
- **Automated Normalisation:** Schema design tools compute candidate keys first to determine prime attributes before checking 2NF/3NF/BCNF.

---

## 10. Common Misconceptions
- **Misconception 1:** *"A table can have only one candidate key."*  
  **Correction:** A table has only one *primary* key, but it can have many *candidate* keys.
- **Misconception 2:** *"If an attribute is on the RHS of an FD, it can never be in a candidate key."*  
  **Correction:** False! In `{A -> B, B -> C, C -> A}`, every attribute is on an RHS, yet `A`, `B`, and `C` are all candidate keys. Only attributes that are **exclusively** on the RHS (never on the LHS) are excluded from all candidate keys.
- **Misconception 3:** *"If $E_{\text{essential}} = \emptyset$, there is no candidate key."*  
  **Correction:** Every finite relation has **at least one** candidate key (in the worst case, $R$ itself is a candidate key). When $E = \emptyset$, start testing 1-attribute subsets of $B_{\text{both}}$.

---

## 11. Quick Revision
- **Superkey:** $K^+ = R$. **Candidate Key:** minimal superkey.
- **Prime attribute:** in at least one candidate key. **Non-prime:** in none.
- **Essential ($E$):** never on RHS $\implies$ must be in **every** candidate key.
- **RHS-only ($N$):** only on RHS $\implies$ in **no** candidate key.
- **Shortcut:** If $E^+ = R$, then $E$ is the *only* candidate key.
- Always check minimality so supersets of found keys aren't listed as candidate keys.
- **1-Minute Spoken Interview Answer:** "A candidate key is a minimal superkey—meaning its attribute closure covers the entire table, and removing any attribute breaks that. To find all candidate keys systematically, I partition columns into three groups: columns never on the right-hand side of any non-trivial FD must be in every key; columns only on the right-hand side are never in any key; and columns on both sides are tested in increasing subset sizes combined with the essential set, skipping supersets of keys already found."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a superkey, a candidate key, and a primary key?</summary>

- **Concise Answer (2–5 sentences):** A superkey is any set of attributes that uniquely determines every row in a table ($K^+ = R$). A candidate key is a minimal superkey—no proper subset of it is also a superkey. A primary key is simply the single candidate key selected by the database designer as the main row identifier, while the remaining candidate keys are called alternate keys.
- **Go Deeper:** For `Users(id, email, name)`, `{id}`, `{email}`, `{id, email}`, and `{id, name}` are superkeys; `{id}` and `{email}` are candidate keys; if `id` is chosen as the `PRIMARY KEY`, `email` is an alternate key.
- **Likely Follow-Up:** Can a primary key be composite? Yes, if the chosen candidate key has multiple attributes (e.g., `(student_id, course_id)` in `Enrollments`).
- **Common Trap:** Saying "a candidate key is a subset of a primary key." Both are minimal; neither is a subset of the other.
</details>

<details>
<summary>2. [Basic] Why can an attribute that appears ONLY on the right-hand side of FDs never be part of a candidate key?</summary>

- **Concise Answer (2–5 sentences):** Because an RHS-only attribute is never needed on the left-hand side to derive any other attribute, and it is already determined by some LHS attribute set. If you included it in a superkey $K$, removing it would still allow $K$ to derive everything else (including that RHS-only attribute itself), proving $K$ was not minimal.
- **Go Deeper:** Formally, suppose $X$ is an RHS-only attribute in a superkey $K$. Since $X$ appears on the RHS of some non-trivial FD $L \to X$ and never on any LHS, $K \setminus \{X\}$ still triggers every FD that $K$ triggered, so $(K \setminus \{X\})^+ = R$.
- **Likely Follow-Up:** What if an attribute doesn't appear in *any* FD at all (neither LHS nor RHS)? Then it belongs to the Essential set $E$ and *must* be in every candidate key!
- **Common Trap:** Confusing "RHS-only" with "appears on RHS at all."
</details>

<details>
<summary>3. [Intermediate] What is a prime attribute, and why does it matter?</summary>

- **Concise Answer (2–5 sentences):** A prime attribute is any attribute that belongs to at least one candidate key of the relation; all other attributes are non-prime. This distinction is critical for 2NF and 3NF: 2NF forbids partial dependencies of *non-prime* attributes on a candidate key, and 3NF allows $X \to A$ if $A$ is *prime*.
- **Go Deeper:** If a relation has candidate keys `{AB}` and `{BC}`, then `A`, `B`, and `C` are all prime—even though `A` is not in `{BC}` and `C` is not in `{AB}`.
- **Likely Follow-Up:** Does BCNF care about prime vs. non-prime attributes? No! BCNF requires $X$ to be a superkey for *every* non-trivial FD $X \to A$, regardless of whether $A$ is prime.
- **Common Trap:** Defining a prime attribute as "an attribute in the *primary* key only," which misses attributes in *alternate* candidate keys.
</details>

<details>
<summary>4. [Intermediate] If a relation has no FDs (F = empty), what are its candidate keys?</summary>

- **Concise Answer (2–5 sentences):** If $F = \emptyset$, no attribute is on any RHS, so the Essential set $E$ is the entire relation $R$. Computing $R^+ = R$ gives the single candidate key: $R$ itself (all attributes combined).
- **Go Deeper:** This happens in pure many-to-many junction tables with no extra attributes, such as `StudentCourse(student_id, course_id)`.
- **Likely Follow-Up:** What normal form is a table with $F = \emptyset$ in? It is automatically in BCNF (though it might still violate 4NF if it has MVDs).
- **Common Trap:** Saying "it has no candidate keys." Every relation has at least one candidate key because rows in a mathematical relation are a set (no duplicates).
</details>

<details>
<summary>5. [Intermediate] Given R(A, B, C, D) and F = {AB -> C, C -> D, D -> A}, find all candidate keys.</summary>

- **Concise Answer (2–5 sentences):** $B$ never appears on any RHS, so $B$ is essential ($E = \{B\}$). $B^+ = \{B\} \neq R$. Testing 1-attribute additions from $\{A, C, D\}$: $(AB)^+ = ABCD$, $(BC)^+ = ABCD$, and $(BD)^+ = ABCD$. Thus, the candidate keys are `AB`, `BC`, and `BD`.
- **Go Deeper:** Notice how $A \leftarrow D \leftarrow C \leftarrow AB$ forms a cycle with $B$ anchoring every key.
- **Likely Follow-Up:** Which attributes are prime here? All four (`A, B, C, D`) are prime!
- **Common Trap:** Missing `BC` or `BD` because you stopped after finding `AB`.
</details>

<details>
<summary>6. [Intermediate] What is the maximum number of candidate keys a relation with n attributes can have?</summary>

- **Concise Answer (2–5 sentences):** A relation with $n$ attributes can have up to $\binom{n}{\lfloor n/2 \rfloor}$ candidate keys, which is exponential in $n$ (by Sperner's theorem, since no candidate key can be a subset of another). For example, if $n=4$, the maximum is $\binom{4}{2} = 6$ candidate keys of size 2.
- **Go Deeper:** Sperner's theorem states that the largest antichain in the power set of $n$ elements has size $\binom{n}{\lfloor n/2 \rfloor}$.
- **Likely Follow-Up:** Does this affect BCNF/3NF algorithms? Yes—checking whether a relation is in 3NF is NP-complete in general because it depends on knowing prime attributes across potentially exponentially many candidate keys, whereas checking BCNF is polynomial!
- **Common Trap:** Saying the maximum is $2^n$ (that's the total number of subsets, which includes non-minimal superkeys).
</details>

<details>
<summary>7. [Advanced] Why is testing if a relation is in BCNF polynomial-time, whereas testing 3NF is NP-complete?</summary>

- **Concise Answer (2–5 sentences):** To test BCNF, you only need to check each given FD $X \to Y \in F$ and verify if $X^+ = R$ (i.e., $X$ is a superkey), which takes polynomial time and never requires finding all candidate keys. To test 3NF, if $X$ is not a superkey, you must check whether every attribute in $Y \setminus X$ is *prime*—which requires knowing whether an attribute belongs to *some* candidate key, an NP-complete problem.
- **Go Deeper:** Note that *synthesising* a 3NF schema via Bernstein's algorithm is still polynomial-time; it's only *deciding* whether an arbitrary given schema is already in 3NF that is NP-complete.
- **Likely Follow-Up:** In practice, do real tables hit this NP-completeness? Rarely, because real-world tables typically have 1–3 candidate keys.
- **Common Trap:** Thinking 3NF is "simpler" than BCNF in every computational aspect.
</details>

<details>
<summary>8. [Advanced] Can a candidate key contain an attribute that is functionally determined by another attribute inside the same key?</summary>

- **Concise Answer (2–5 sentences):** No! If $K$ is a candidate key and $A, B \in K$ with $A \to B$ (or $(K \setminus \{B\}) \to B$), then $(K \setminus \{B\})^+ = K^+ = R$, which means $K \setminus \{B\}$ is already a superkey and $K$ is not minimal.
- **Go Deeper:** In fact, no proper subset of a candidate key can functionally determine any other attribute of that candidate key.
- **Likely Follow-Up:** What if $A \to B$ holds, can $A$ and $B$ appear in *different* candidate keys? Yes—for example, `AB` and `BC` can both be candidate keys if $A \to C$ and $C \to A$.
- **Common Trap:** Forgetting that internal FDs inside a key violate minimality.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Find all candidate keys for $R(A, B, C, D, E, F)$ with $F = \{ AB \to C,\; C \to D,\; D \to AE,\; E \to F \}$.

<details>
<summary>Solution</summary>

- RHS attributes: $\{C, D, A, E, F\}$.
- Essential ($E$): $\{B\}$ (never on RHS). $B^+ = \{B\} \neq R$.
- RHS-only ($N$): $\{F\}$.
- Both ($B_{\text{both}}$): $\{A, C, D, E\}$.
- Test $B$ + 1 attribute:
  - $(AB)^+ = \{A, B, C, D, E, F\} = R$ $\implies$ **`AB` is a candidate key.**
  - $(BC)^+ = \{B, C, D, A, E, F\} = R$ $\implies$ **`BC` is a candidate key.**
  - $(BD)^+ = \{B, D, A, E, F, C\} = R$ $\implies$ **`BD` is a candidate key.**
  - $(BE)^+ = \{B, E, F\} \neq R$.
- **Candidate Keys:** `{AB, BC, BD}`. Prime: `{A, B, C, D}`. Non-prime: `{E, F}`.

</details>

**Problem 2:** Find all candidate keys for $R(A, B, C, D)$ with $F = \{ A \to B,\; B \to C,\; C \to D \}$.

<details>
<summary>Solution</summary>

- RHS attributes: $\{B, C, D\}$.
- Essential ($E$): $\{A\}$.
- Compute $A^+ = \{A, B, C, D\} = R$.
- Since $E^+ = R$, **`A` is the unique candidate key.**

</details>

---

## 14. Further Reading
- Silberschatz, Korth, Sudarshan — *Database System Concepts*, Chapter 7 (Candidate Keys & Closure)
- Elmasri & Navathe — *Fundamentals of Database Systems*, Chapter 14 (Functional Dependencies & Normalisation)

---
**Navigation:** [Previous: Armstrong's Axioms](./01-armstrong-axioms.md) | [Module Index](./README.md) | [Next: 1NF, 2NF, 3NF, and BCNF](./03-1nf-2nf-3nf-bcnf.md)
