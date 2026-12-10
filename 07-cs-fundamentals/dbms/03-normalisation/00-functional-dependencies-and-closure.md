# Functional Dependencies and Attribute Closure

> **Summary:** A functional dependency $X \to Y$ states that attribute set $X$ uniquely determines attribute set $Y$ in a relation, and attribute closure $X^+$ is the full set of attributes functionally determined by $X$ under a given set of dependencies $F$.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [Module 01: ER & Relational Model](../01-er-and-relational-model/README.md) |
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
A **functional dependency (FD)** $X \to Y$ over a relation schema $R$ is a semantic integrity constraint stating that for every valid instance $r(R)$ and any two tuples $t_1, t_2 \in r$:

$$t_1[X] = t_2[X] \implies t_1[Y] = t_2[Y]$$

Here, $X$ is the **determinant** and $Y$ is the **dependent** attribute set.

The **attribute closure** of $X$ under a set of functional dependencies $F$, denoted $X^+$ (or $X^+_F$), is the set of all attributes $A \in R$ such that $X \to A$ can be logically inferred from $F$.

---

## 2. Why It Exists
- **Formalising business rules:** Keys alone only express uniqueness of whole tuples; FDs capture partial and transitive constraints (e.g., `zip_code -> city`).
- **Detecting redundancy & anomalies:** Whenever a non-superkey $X$ determines $Y$, tuples sharing $X$ repeat $Y$ identically, creating insertion, update, and deletion anomalies.
- **Polynomial-time inference:** Computing the full FD closure $F^+$ can take exponential time in the number of attributes, whereas computing $X^+$ for a single set $X$ runs in polynomial time ($O(|F| \cdot |R|)$) and suffices to test keys, FD entailment, and normal forms.

---

## 3. Intuition & Analogy
Think of $X \to Y$ like a **mathematical function** $y = f(x)$ or a **dictionary lookup**:
- Knowing a student's `student_id` ($X$) lets you look up exactly one `student_name` ($Y$). Two rows with the same `student_id` cannot have different names.
- **Attribute closure $X^+$** is a **chain reaction (domino effect)**: if you start by knowing $X$, which other columns can you deduce? Once you learn a new column, it might unlock another FD, which unlocks more columns, until no new attributes can be added.

---

## 4. How It Works
To compute $X^+$ given a relation $R$ and FD set $F$:

1. Initialise $\text{result} = X$.
2. Repeat until $\text{result}$ stops growing:
   - For each FD $L \to R_{\text{side}} \in F$:
     - If $L \subseteq \text{result}$, set $\text{result} = \text{result} \cup R_{\text{side}}$.
3. Return $\text{result}$ as $X^+$.

```mermaid
flowchart TD
    A["Start: result = X"] --> B["Scan each FD L -> R_side in F"]
    B --> C{"Is L subset of result?"}
    C -- Yes --> D["result = result union R_side"]
    C -- No --> E["Skip FD"]
    D --> F{"Did result grow in this pass?"}
    E --> F
    F -- Yes --> B
    F -- No --> G["Stop: return result as X+"]
```

**Testing FD entailment:** $F \models (X \to Y)$ if and only if $Y \subseteq X^+_F$.  
**Testing superkey:** $X$ is a superkey of $R$ if and only if $X^+_F = R$.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Functional Dependency ($X \to Y$)** | Constraint where equal $X$-values across tuples force equal $Y$-values. |
| **Trivial FD** | An FD $X \to Y$ where $Y \subseteq X$; always holds in every relation instance. |
| **Non-Trivial FD** | An FD $X \to Y$ where $Y \not\subseteq X$ (completely non-trivial if $X \cap Y = \emptyset$). |
| **Attribute Closure ($X^+$)** | Set of all attributes functionally determined by $X$ under $F$. |
| **FD Closure ($F^+$)** | Set of all FDs logically implied by $F$ (exponentially larger than $X^+$). |
| **Determinant** | The left-hand side ($X$) of a functional dependency $X \to Y$. |
| **Full FD** | $X \to Y$ where removing any attribute from $X$ breaks the dependency. |

---

## 6. Worked Example / Numerical

**Problem:** Given relation $R(A, B, C, D, E, F)$ and $F = \{ AB \to C,\; C \to D,\; D \to AE,\; E \to F \}$:
1. Compute $(AB)^+$ and check if $AB$ is a superkey.
2. Compute $C^+$ and check whether $F \models (C \to F)$.

**Worked Steps:**

1. **Compute $(AB)^+$:**
   - Start: $\text{result} = \{A, B\}$
   - Pass 1:
     - $AB \to C$: $\{A, B\} \subseteq \{A, B\} \implies \text{result} = \{A, B, C\}$
     - $C \to D$: $\{C\} \subseteq \{A, B, C\} \implies \text{result} = \{A, B, C, D\}$
     - $D \to AE$: $\{D\} \subseteq \{A, B, C, D\} \implies \text{result} = \{A, B, C, D, E\}$
     - $E \to F$: $\{E\} \subseteq \{A, B, C, D, E\} \implies \text{result} = \{A, B, C, D, E, F\}$
   - Pass 2: No new attributes added. Stop.
   - **Result:** $(AB)^+ = \{A, B, C, D, E, F\} = R$. Therefore, $AB$ is a **superkey**.

2. **Compute $C^+$:**
   - Start: $\text{result} = \{C\}$
   - Pass 1:
     - $AB \to C$: $AB \not\subseteq \{C\}$ (skip)
     - $C \to D$: $\{C\} \subseteq \{C\} \implies \text{result} = \{C, D\}$
     - $D \to AE$: $\{D\} \subseteq \{C, D\} \implies \text{result} = \{A, C, D, E\}$
     - $E \to F$: $\{E\} \subseteq \{A, C, D, E\} \implies \text{result} = \{A, C, D, E, F\}$
   - Pass 2: $AB \not\subseteq \{A, C, D, E, F\}$; no new attributes added. Stop.
   - **Result:** $C^+ = \{A, C, D, E, F\}$. Since $F \in C^+$, **$F \models (C \to F)$ holds**. (Note: $B \notin C^+$, so $C$ is not a superkey.)

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages of FD & Closure Analysis:**
  - Provides an exact, automated way to test superkeys, candidate keys, and FD equivalence.
  - Avoids computing the exponentially large $F^+$.
- **Limitations:**
  - FDs are **schema-level semantics** decided by domain rules; you cannot reliably infer FDs from a small sample table (a sample might satisfy $X \to Y$ by coincidence).
  - Standard FDs cannot capture multi-valued constraints (need MVDs/4NF) or join dependencies (5NF).

---

## 8. Comparison Table

| Concept | Attribute Closure ($X^+$) | FD Closure ($F^+$) |
| :--- | :--- | :--- |
| **Output Type** | Set of attributes | Set of functional dependencies |
| **Input** | Attribute set $X$ and FD set $F$ | FD set $F$ |
| **Worst-Case Size** | At most $\|R\|$ attributes | Up to $2^{2\|R\|}$ FDs (exponential) |
| **Time Complexity** | Polynomial: $O(\|F\| \cdot \|R\|)$ (linear with queue optimisation) | Exponential in $\|R\|$ |
| **Primary Use** | Key testing, FD entailment ($Y \subseteq X^+$), BCNF/3NF checks | Theoretical completeness proofs |

---

## 9. Real-World Usage
- **Schema Design & ER Mapping:** Database architects identify FDs from business requirements (e.g., `employee_id -> department_id`, `department_id -> department_budget`) before generating DDL tables.
- **Query Optimisers:** Modern RDBMS optimisers (PostgreSQL, Oracle, SQL Server) track functional dependencies (e.g., `CREATE STATISTICS ... (dependencies)` in PostgreSQL) to avoid underestimating row counts when two columns are correlated (such as `zip_code` and `city`), and to simplify `GROUP BY` clauses when grouping by a primary key.

---

## 10. Common Misconceptions
- **Misconception 1:** *"If $X \to Y$, then $Y \to X$."*  
  **Correction:** FDs are directional. `student_id -> major` does not mean `major -> student_id`.
- **Misconception 2:** *"You can deduce all FDs just by looking at 5 sample rows."*  
  **Correction:** Sample data can only **disprove** an FD (by showing a counterexample where $t_1[X] = t_2[X]$ and $t_1[Y] \neq t_2[Y]$); it can never **prove** an FD holds for all future rows.
- **Misconception 3:** *"If $AB \to C$, then $A \to C$ and $B \to C$."*  
  **Correction:** You can split the **right-hand side** ($X \to YZ \implies X \to Y, X \to Z$), never the **left-hand side**.

---

## 11. Quick Revision
- $X \to Y$ means equal $X$-values across tuples guarantee equal $Y$-values.
- $X \to Y$ is **trivial** if $Y \subseteq X$.
- **Closure $X^+$** is computed iteratively: start with $X$, add $R_{\text{side}}$ whenever $L \subseteq \text{result}$, until fixed point.
- $X$ is a **superkey** iff $X^+ = R$.
- $F \models (X \to Y)$ iff $Y \subseteq X^+$.
- Never split the LHS of an FD; only the RHS can be decomposed.
- **1-Minute Spoken Interview Answer:** "A functional dependency $X \to Y$ is a schema rule stating that any two rows with the same $X$ value must have the same $Y$ value, like `user_id` determining `email`. To reason about dependencies without enumerating every possible rule, we compute the attribute closure $X^+$, which starts with $X$ and repeatedly adds right-hand sides of any FD whose left-hand side is already in our set. If $X^+$ equals all attributes of the table, $X$ is a superkey; if $Y$ is inside $X^+$, then $X \to Y$ is logically implied."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is a functional dependency, and how does it differ from a primary key?</summary>

- **Concise Answer (2–5 sentences):** A functional dependency $X \to Y$ means that the value of attribute set $X$ uniquely determines the value of attribute set $Y$ in a relation. A primary key is a specific minimal superkey chosen to uniquely identify every tuple—meaning $\text{PK} \to R$ for the entire relation. Thus, a primary key is a special case of an FD where the dependent is the whole table, whereas general FDs can hold between subsets of non-key columns.
- **Go Deeper:** In `Orders(order_id, customer_id, customer_email)`, `order_id` is the primary key (`order_id -> all`), while `customer_id -> customer_email` is a non-key FD that causes email duplication across multiple orders by the same customer.
- **Likely Follow-Up:** Can a table have multiple FDs that are not keys? Yes, any non-key determinant creates an FD and typically signals a need for 2NF/3NF/BCNF normalisation.
- **Common Trap:** Saying "an FD is just another name for a foreign key." A foreign key is an *inter-table* referential constraint; an FD is an *intra-table* uniqueness/determination constraint.
</details>

<details>
<summary>2. [Basic] What is the difference between a trivial and a non-trivial functional dependency?</summary>

- **Concise Answer (2–5 sentences):** An FD $X \to Y$ is trivial if $Y$ is a subset of $X$ ($Y \subseteq X$), because knowing $X$ trivially gives you any part of $X$ itself. It is non-trivial if $Y$ contains at least one attribute not in $X$, and completely non-trivial if $X \cap Y = \emptyset$. Trivial FDs always hold in every relation and never cause normalisation violations.
- **Go Deeper:** For example, `AB -> A` is trivial; `AB -> BC` is non-trivial (partially overlapping); `AB -> C` is completely non-trivial.
- **Likely Follow-Up:** Do trivial FDs count when checking BCNF? No—BCNF only checks non-trivial FDs.
- **Common Trap:** Calling `AB -> BC` trivial just because `B` appears on both sides. It is non-trivial because `C` is not in `AB`.
</details>

<details>
<summary>3. [Basic] How do you test whether an attribute set X is a superkey using closure?</summary>

- **Concise Answer (2–5 sentences):** Compute the attribute closure $X^+$ under the relation's FD set $F$. If $X^+$ contains every attribute in the relation schema $R$ (i.e., $X^+ = R$), then $X$ functionally determines the entire tuple and is a superkey. If any attribute of $R$ is missing from $X^+$, then $X$ is not a superkey.
- **Go Deeper:** To check if $X$ is also a *candidate key*, you must additionally verify minimality: no proper subset $X' \subset X$ has $(X')^+ = R$.
- **Likely Follow-Up:** What is the time complexity of computing $X^+$? Standard iterative scanning takes $O(|F| \cdot |R|)$, and using a queue with attribute-to-FD counts achieves $O(|F| + |R|)$ linear time.
- **Common Trap:** Stopping after checking $X^+ = R$ and calling $X$ a candidate key without testing proper subsets.
</details>

<details>
<summary>4. [Intermediate] Can you determine all functional dependencies of a table from its current data?</summary>

- **Concise Answer (2–5 sentences):** No. Current data can only *falsify* an FD—if two rows have the same $X$ and different $Y$, then $X \to Y$ definitely does not hold. However, if no violation appears in the current snapshot, it might just be a coincidence of small data, not a business rule. FDs must come from domain semantics.
- **Go Deeper:** For instance, if a small `Employees` table happens to have 3 employees with unique first names, `first_name -> salary` holds on that snapshot, but will break as soon as a second "Alice" is hired.
- **Likely Follow-Up:** When is data-driven FD discovery useful? In data profiling and legacy schema reverse-engineering, tools discover *candidate* FDs from data, which a domain expert must then validate.
- **Common Trap:** Claiming "if no duplicates exist in the sample table, the FD is proven."
</details>

<details>
<summary>5. [Intermediate] Why is it invalid to split the left-hand side of AB -> C into A -> C and B -> C?</summary>

- **Concise Answer (2–5 sentences):** Because $AB \to C$ only states that the *combination* $(A, B)$ uniquely determines $C$; neither $A$ alone nor $B$ alone necessarily determines $C$. For example, `(student_id, course_id) -> grade` does not imply `student_id -> grade` (a student has different grades in different courses). Splitting is only valid on the right-hand side ($X \to YZ \implies X \to Y$ and $X \to Z$).
- **Go Deeper:** In relational terms, $A \to C$ is a much stronger constraint than $AB \to C$ (though $A \to C$ does imply $AB \to C$ by augmentation).
- **Likely Follow-Up:** What if $AB \to C$ holds and $A \to B$ also holds? Then by pseudotransitivity/closure, $A^+ \supseteq \{A, B, C\}$, so $A \to C$ *does* hold—not from splitting, but because $A$ determines $B$.
- **Common Trap:** Confusing RHS decomposition with LHS decomposition.
</details>

<details>
<summary>6. [Intermediate] How do you test whether two sets of functional dependencies F and G are equivalent?</summary>

- **Concise Answer (2–5 sentences):** Two FD sets $F$ and $G$ are equivalent ($F^+ = G^+$) if $F$ covers $G$ and $G$ covers $F$. To check if $F$ covers $G$, compute $X^+_F$ for every FD $X \to Y \in G$ and verify $Y \subseteq X^+_F$. Then repeat in reverse: compute $X^+_G$ for every FD $X \to Y \in F$ and verify $Y \subseteq X^+_G$.
- **Go Deeper:** This avoids materialising $F^+$ and $G^+$, running in polynomial time. It is the exact check used to validate canonical/minimal covers.
- **Likely Follow-Up:** What if $F$ has $AB \to C$ and $G$ has $A \to C$? $G$ covers $F$, but $F$ does not cover $G$ unless $A^+_F$ includes $C$.
- **Common Trap:** Checking only one direction ($F$ covers $G$) and forgetting to check $G$ covers $F$.
</details>

<details>
<summary>7. [Intermediate] How do PostgreSQL and other optimisers use functional dependencies in practice?</summary>

- **Concise Answer (2–5 sentences):** Query optimisers use FDs to improve cardinality estimation and simplify `GROUP BY` queries. If a query filters on `WHERE city = 'Austin' AND zip = '78701'`, an optimiser unaware of `zip -> city` multiplies their selectivities as independent events, severely underestimating row counts. With extended FD statistics, it knows `zip` already implies `city`.
- **Go Deeper:** In PostgreSQL, `CREATE STATISTICS stats_name (dependencies) ON zip, city FROM addresses;` collects functional dependency degree estimates for the planner. Similarly, SQL standard allows `SELECT name, dept FROM emp GROUP BY emp_id` when `emp_id` is a primary key because `emp_id -> name, dept`.
- **Likely Follow-Up:** Does PostgreSQL enforce FDs between non-key columns automatically? No, FDs in `CREATE STATISTICS` are planner hints, not enforced constraints unless backed by a `UNIQUE` index or separate normalised table.
- **Common Trap:** Thinking FDs only matter during table design and have zero runtime impact.
</details>

<details>
<summary>8. [Advanced] Given R(A, B, C, D) and F = {A -> B, B -> C, C -> D, D -> A}, what can you say about the closures of A, B, C, and D?</summary>

- **Concise Answer (2–5 sentences):** Every single attribute has closure $\{A, B, C, D\} = R$. Because each attribute forms a cycle ($A \to B \to C \to D \to A$), knowing any one attribute immediately unlocks all four. Consequently, $A$, $B$, $C$, and $D$ are all single-attribute candidate keys.
- **Go Deeper:** This illustrates that a relation can have multiple candidate keys of size 1, and every attribute in $R$ is a prime attribute.
- **Likely Follow-Up:** Is this relation in BCNF? Yes, because every non-trivial FD's determinant ($A$, $B$, $C$, $D$) is a superkey.
- **Common Trap:** Assuming a cyclic FD set means there is no key or infinite loop in closure computation (the closure algorithm stops as soon as `result` stops growing).
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Given $R(A, B, C, D, E)$ and $F = \{ A \to BC,\; CD \to E,\; B \to D,\; E \to A \}$:
1. Compute $A^+$, $B^+$, and $(CD)^+$.
2. Does $F \models (B \to E)$?

<details>
<summary>Solution</summary>

1. **Closures:**
   - $A^+$: Start $\{A\} \xrightarrow{A \to BC} \{A, B, C\} \xrightarrow{B \to D} \{A, B, C, D\} \xrightarrow{CD \to E} \{A, B, C, D, E\}$. So $A^+ = \{A, B, C, D, E\}$.
   - $B^+$: Start $\{B\} \xrightarrow{B \to D} \{B, D\}$. No other LHS is a subset of $\{B, D\}$. So $B^+ = \{B, D\}$.
   - $(CD)^+$: Start $\{C, D\} \xrightarrow{CD \to E} \{C, D, E\} \xrightarrow{E \to A} \{A, C, D, E\} \xrightarrow{A \to BC} \{A, B, C, D, E\}$. So $(CD)^+ = \{A, B, C, D, E\}$.
2. **Does $F \models (B \to E)$?**  
   Check if $E \in B^+$. Since $B^+ = \{B, D\}$, $E \notin B^+$, so **no**, $B \to E$ is not implied by $F$.

</details>

**Problem 2:** Check if $F_1 = \{ A \to B,\; B \to C,\; A \to C \}$ and $F_2 = \{ A \to B,\; B \to C \}$ are equivalent.

<details>
<summary>Solution</summary>

- **$F_2$ covers $F_1$?** We need to check $A \to C$ under $F_2$: $A^+_{F_2} = \{A, B, C\}$, and $C \subseteq \{A, B, C\}$. Yes.
- **$F_1$ covers $F_2$?** Every FD in $F_2$ is literally in $F_1$. Yes.
- Therefore, **$F_1$ and $F_2$ are equivalent** ($A \to C$ is redundant in $F_1$).

</details>

---

## 14. Further Reading
- [PostgreSQL Documentation: Extended Statistics (Functional Dependencies)](https://www.postgresql.org/docs/current/planner-stats.html#PLANNER-STATS-EXTENDED)
- [MIT OpenCourseWare: Database Systems — Relational Design & Functional Dependencies](https://ocw.mit.edu/)
- Silberschatz, Korth, Sudarshan — *Database System Concepts*, Chapter 7 (Relational Database Design)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Armstrong's Axioms](./01-armstrong-axioms.md)
