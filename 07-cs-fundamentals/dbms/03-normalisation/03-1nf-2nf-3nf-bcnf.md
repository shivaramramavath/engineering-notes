# 1NF, 2NF, 3NF, and BCNF

> **Summary:** Normal forms progressively eliminate data redundancy and update anomalies by restricting functional dependencies: 1NF requires atomic values, 2NF removes partial dependencies, 3NF removes transitive dependencies of non-prime attributes, and BCNF requires every non-trivial determinant to be a superkey.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [02: Finding Candidate Keys](./02-finding-candidate-keys.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
Normalisation is a systematic process of decomposing relations to eliminate redundant data and modification anomalies. Each normal form adds a stricter condition on functional dependencies (for every non-trivial FD $X \to A$ in $F^+$):

- **1NF (First Normal Form):** Every attribute domain contains only **atomic (indivisible)** values—no repeating groups, arrays, or nested tables.
- **2NF (Second Normal Form):** In 1NF, and **no non-prime attribute is partially dependent** on any candidate key (i.e., no $X \to A$ where $X$ is a *proper subset* of a candidate key and $A$ is non-prime).
- **3NF (Third Normal Form):** In 2NF, and for every non-trivial FD $X \to A$: **either $X$ is a superkey OR $A$ is a prime attribute**. (Eliminates transitive dependencies of non-prime attributes.)
- **BCNF (Boyce-Codd Normal Form):** For every non-trivial FD $X \to A$: **$X$ MUST be a superkey**. (No exception for prime attributes!)

---

## 2. Why It Exists
Unnormalised tables suffer from three classic **modification anomalies**:
1. **Insertion Anomaly:** Cannot record a new fact (e.g., a new department) without fabricating a dummy dependent entity (e.g., a fake employee).
2. **Update Anomaly:** Updating one fact (e.g., a department's location) requires updating $N$ rows; missing one leaves the database inconsistent.
3. **Deletion Anomaly:** Deleting the last employee in a department unintentionally erases the department's existence.

---

## 3. Intuition & Analogy
Bill Kent's classic mnemonic for 1NF–3NF/BCNF:
> *"Every non-key attribute must provide a fact about **the key** (1NF), **the whole key** (2NF), and **nothing but the key** (3NF/BCNF), so help me Codd."*

- **1NF:** One value per cell (no comma-separated lists like `"Math, CS"` in a single `courses` column).
- **2NF:** Don't attach a fact about *half* of a composite key (e.g., storing `student_name` in `(student_id, course_id) -> grade`).
- **3NF:** Don't chain a fact through another non-key column (e.g., `emp_id -> dept_id -> dept_head`).
- **BCNF:** Even if the dependent column happens to be part of *another* candidate key, still don't let a non-superkey determine it!

---

## 4. How It Works

```mermaid
flowchart TD
    U["Unnormalised Table"] --> NF1["1NF: Atomic values only (no repeating groups)"]
    NF1 --> NF2["2NF: Remove partial FDs (proper subset of CK -> non-prime)"]
    NF2 --> NF3["3NF: For every X -> A, X is superkey OR A is prime"]
    NF3 --> BCNF["BCNF: For every X -> A, X MUST be a superkey"]
```

### 3NF vs. BCNF — The Exact Contrast
Why isn't 3NF enough? Suppose a table has **overlapping candidate keys**:
- **Example:** `Address(Street, City, Zip)` with FDs:
  1. `{Street, City} -> Zip`
  2. `Zip -> City`
- **Candidate keys:** `{Street, City}` and `{Street, Zip}`.
- **Prime attributes:** `Street`, `City`, `Zip` (all three are prime!).
- **Check 3NF:**
  - In `{Street, City} -> Zip`: LHS is a superkey. OK.
  - In `Zip -> City`: LHS `Zip` is NOT a superkey, **but RHS `City` is a prime attribute**. So **it IS in 3NF!**
- **Check BCNF:**
  - In `Zip -> City`: `Zip` is NOT a superkey. **Violates BCNF!**
  - And indeed, `Address` has redundancy: `(78701, Austin)` is repeated for every street in Austin!
- **Why 3NF exists alongside BCNF:** If you decompose `Address` into `R1(Zip, City)` and `R2(Street, Zip)` to achieve BCNF, you **lose dependency preservation** for `{Street, City} -> Zip` (you can no longer enforce it with a single-table `UNIQUE` constraint—you'd need a cross-table join/trigger). Thus:
  - **BCNF:** Zero FD redundancy, lossless join always achievable, **may lose dependency preservation**.
  - **3NF:** Always lossless-join **and** dependency-preserving, **may retain minor redundancy** when overlapping candidate keys exist.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Atomicity (1NF)** | Each cell holds a single indivisible value, not a list or nested relation. |
| **Partial Dependency** | $X \to A$ where $X$ is a proper subset of some candidate key and $A$ is non-prime. |
| **Transitive Dependency** | $X \to Y \to A$ where $X$ is a candidate key, $Y$ is not a superkey, and $A$ is non-prime. |
| **BCNF Violation** | Any non-trivial FD $X \to A$ where $X$ is not a superkey. |
| **3NF Exception** | Allows $X \to A$ with non-superkey $X$ *only* when $A$ is a prime attribute. |

---

## 6. Worked Example / Numerical

**Problem:** Normalise `Enroll(StudentID, CourseID, StudentName, Dept, DeptHead, Grade)` with FDs:
- $F_1: \text{StudentID, CourseID} \to \text{Grade}$
- $F_2: \text{StudentID} \to \text{StudentName, Dept}$
- $F_3: \text{Dept} \to \text{DeptHead}$

**Step 1: Find Candidate Keys**
- `StudentID` and `CourseID` never appear on any RHS $\implies$ essential set = `{StudentID, CourseID}`.
- $(\text{StudentID, CourseID})^+ = \text{all 6 attributes}$.
- **Unique Candidate Key:** `{StudentID, CourseID}`.
- **Prime:** `{StudentID, CourseID}`. **Non-prime:** `{StudentName, Dept, DeptHead, Grade}`.

**Step 2: Check 2NF (Partial Dependencies)**
- $F_2: \text{StudentID} \to \text{StudentName, Dept}$ has a proper subset of the candidate key determining non-prime attributes $\implies$ **violates 2NF**.
- **Decompose for 2NF:**
  - `Grades(StudentID, CourseID, Grade)` — PK: `(StudentID, CourseID)` (now in 2NF & BCNF).
  - `Students(StudentID, StudentName, Dept, DeptHead)` — PK: `StudentID` (in 2NF).

**Step 3: Check 3NF (Transitive Dependencies)**
- In `Students`, `StudentID -> Dept -> DeptHead` (`Dept` is not a superkey and `DeptHead` is non-prime) $\implies$ **violates 3NF**.
- **Decompose for 3NF:**
  - `Students(StudentID, StudentName, Dept)` — PK: `StudentID`, FK: `Dept`.
  - `Departments(Dept, DeptHead)` — PK: `Dept`.

**Step 4: Check BCNF**
- `Grades`: only FD is `(StudentID, CourseID) -> Grade` (LHS is superkey) $\implies$ BCNF.
- `Students`: only FD is `StudentID -> StudentName, Dept` (LHS is superkey) $\implies$ BCNF.
- `Departments`: only FD is `Dept -> DeptHead` (LHS is superkey) $\implies$ BCNF.

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Eliminates update, insertion, and deletion anomalies.
  - Minimises storage waste from repeated text/attributes.
  - Simplifies write-heavy OLTP consistency (update a department head in 1 row, not 10,000).
- **Disadvantages:**
  - Increases the number of tables and `JOIN`s required for read queries.
  - BCNF decomposition can break dependency preservation, forcing expensive cross-table checks.

---

## 8. Comparison Table

| Normal Form | Condition on Non-Trivial $X \to A$ | Eliminates | Always Lossless? | Always Dependency-Preserving? |
| :--- | :--- | :--- | :---: | :---: |
| **1NF** | Atomic values only | Repeating groups, nested sets | N/A | N/A |
| **2NF** | No proper subset of CK $\to$ non-prime | Partial dependencies | Yes | Yes |
| **3NF** | $X$ is superkey **OR** $A$ is prime | Transitive dependencies (non-prime) | Yes | **Yes** |
| **BCNF** | $X$ **must** be superkey | **All** FD-based redundancy | Yes | **No** (not always) |

---

## 9. Real-World Usage
- **OLTP Systems (Banking, E-commerce, SaaS):** Typically designed to **3NF or BCNF** so every write updates a single source of truth without lock contention across duplicated rows.
- **Practical SQL Compromise:** When a schema hits the rare 3NF-vs-BCNF conflict (like `Street, City, Zip`), teams often keep **3NF** (with a composite `UNIQUE(Street, City)` constraint) or use a normalised `ZipCodes(Zip, City)` lookup table and drop `City` from `Addresses`.

---

## 10. Common Misconceptions
- **Misconception 1:** *"2NF only applies to tables with composite keys? No—wait, if a table has a single-attribute key, is it always in 2NF?"*  
  **Correction:** Yes! If *every* candidate key has only 1 attribute, there is no non-empty proper subset of a candidate key, so a partial dependency is impossible—the table is automatically in 2NF (assuming 1NF).
- **Misconception 2:** *"3NF and BCNF are identical."*  
  **Correction:** They differ whenever a non-superkey determines a **prime** attribute (which happens only when there are multiple overlapping candidate keys).
- **Misconception 3:** *"BCNF guarantees zero redundancy of any kind."*  
  **Correction:** BCNF eliminates all *FD-based* redundancy, but a table in BCNF can still have redundancy from **Multi-Valued Dependencies** (solved by 4NF).

---

## 11. Quick Revision
- **Hierarchy:** $\text{BCNF} \subset \text{3NF} \subset \text{2NF} \subset \text{1NF}$.
- **1NF:** Atomic cells, no arrays/repeating groups.
- **2NF:** No partial FD (proper subset of CK $\to$ non-prime).
- **3NF:** $X \to A$ requires $X$ superkey **OR** $A$ prime.
- **BCNF:** $X \to A$ requires $X$ superkey (stricter, no prime exception).
- **Key trade-off:** 3NF always preserves all FDs; BCNF may sacrifice dependency preservation.
- **1-Minute Spoken Interview Answer:** "1NF requires atomic column values with no repeating groups. 2NF removes partial dependencies where a non-prime column depends on only part of a composite candidate key. 3NF removes transitive dependencies by requiring that for every non-trivial FD $X \to A$, either $X$ is a superkey or $A$ is a prime attribute. BCNF is stricter: it drops the prime-attribute exception and requires $X$ to be a superkey in every case. We prefer 3NF when BCNF would break dependency preservation across overlapping candidate keys."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are insertion, update, and deletion anomalies? Give an example of each.</summary>

- **Concise Answer (2–5 sentences):** An insertion anomaly occurs when you cannot insert a valid entity without unrelated dummy data (e.g., adding a new department when no employee works there yet). An update anomaly occurs when changing one fact requires updating multiple rows, risking inconsistency (e.g., changing a department's building in an unnormalised employee table). A deletion anomaly occurs when deleting a row accidentally erases an unrelated fact (e.g., firing the last employee deletes the department).
- **Go Deeper:** All three anomalies stem from storing two distinct entities/relationships in one unnormalised table.
- **Likely Follow-Up:** Which normal form eliminates these anomalies? 3NF/BCNF eliminates all FD-caused anomalies.
- **Common Trap:** Mixing up update anomalies with concurrency anomalies (dirty reads/lost updates), which are transaction issues, not schema issues.
</details>

<details>
<summary>2. [Basic] Explain 1NF, 2NF, and 3NF in plain English.</summary>

- **Concise Answer (2–5 sentences):** 1NF means every column holds a single atomic value—no lists or nested tables. 2NF means every non-key column depends on the *entire* primary/candidate key, not just part of a composite key. 3NF means non-key columns depend *directly* on the key and not transitively through another non-key column.
- **Go Deeper:** In SQL, storing `"tag1, tag2"` in a `tags` column violates 1NF; storing `product_name` in `OrderItems(order_id, product_id, qty, product_name)` violates 2NF; storing `dept_budget` in `Employees(emp_id, dept_id, dept_budget)` violates 3NF.
- **Likely Follow-Up:** Does PostgreSQL's `ARRAY` or `JSONB` column violate 1NF? Technically yes if treated as repeating attributes, though modern RDBMSs intentionally support them for semi-structured data.
- **Common Trap:** Saying 2NF checks only the *primary* key; it actually checks *every* candidate key.
</details>

<details>
<summary>3. [Intermediate] What is the exact difference between 3NF and BCNF? Give a concrete example.</summary>

- **Concise Answer (2–5 sentences):** In 3NF, a non-trivial FD $X \to A$ is allowed if $X$ is a superkey *or* $A$ is a prime attribute. In BCNF, $X$ *must* be a superkey—no exception for prime attributes. A classic example is `Address(Street, City, Zip)` with `{Street, City} -> Zip` and `Zip -> City`: `Zip` is not a superkey, but `City` is prime (part of `{Street, City}`), so it is in **3NF** but **not BCNF**.
- **Go Deeper:** Note that if a relation has only one candidate key (or non-overlapping candidate keys), 3NF and BCNF are equivalent. They only diverge when candidate keys overlap.
- **Likely Follow-Up:** How do you fix the `Address` table to reach BCNF? Decompose into `ZipCities(Zip, City)` and `StreetZips(Street, Zip)`, though you lose the single-table enforcement of `{Street, City} -> Zip`.
- **Common Trap:** Thinking 3NF allows transitive dependencies on *any* attribute—it only allows $X \to A$ when $A$ is *prime*.
</details>

<details>
<summary>4. [Intermediate] If a relation has only single-attribute candidate keys, is it guaranteed to be in 2NF? What about 3NF?</summary>

- **Concise Answer (2–5 sentences):** Yes, it is guaranteed to be in 2NF (assuming 1NF), because a single-attribute key has no non-empty proper subset, making partial dependencies impossible. However, it is *not* guaranteed to be in 3NF, because two non-prime attributes can still have a transitive dependency ($K \to B \to C$).
- **Go Deeper:** For example, `Emp(emp_id, dept_id, dept_name)` has single-attribute key `emp_id`, so it is in 2NF, but `dept_id -> dept_name` violates 3NF.
- **Likely Follow-Up:** What if a relation has only 2 attributes, $R(A, B)$? Any 2-attribute relation in 1NF is **always in BCNF** (check all possible FDs: $A \to B$, $B \to A$, both, or none—in every case, the LHS is a superkey!).
- **Common Trap:** Assuming single-attribute keys also guarantee 3NF.
</details>

<details>
<summary>5. [Intermediate] Why might you intentionally stop at 3NF instead of decomposing to BCNF?</summary>

- **Concise Answer (2–5 sentences):** Because BCNF decomposition is not always dependency-preserving. When a table has overlapping candidate keys, decomposing to BCNF can split a functional dependency across two tables, meaning you can no longer enforce that rule with a fast local `UNIQUE` constraint and would need expensive cross-table joins or triggers on every write.
- **Go Deeper:** 3NF guarantees *both* lossless join and dependency preservation via Bernstein's synthesis algorithm, making it the pragmatic sweet spot when overlapping keys occur.
- **Likely Follow-Up:** Can you always achieve a lossless-join BCNF decomposition? Yes, lossless join is always achievable for BCNF; only dependency preservation may be lost.
- **Common Trap:** Saying "BCNF is never lossless" (it *is* always lossless!).
</details>

<details>
<summary>6. [Intermediate] Check whether R(A, B, C, D) with F = {AB -> CD, C -> A} is in 3NF and/or BCNF.</summary>

- **Concise Answer (2–5 sentences):** First find candidate keys: `B` is essential. $(AB)^+ = ABCD$ and $(BC)^+ = BCAD = ABCD$, so candidate keys are `AB` and `BC`. Prime attributes are `{A, B, C}`; `D` is non-prime. Checking `C -> A`: `C` is not a superkey (violates **BCNF**), but `A` is prime (satisfies **3NF**). Checking `AB -> CD`: `AB` is a superkey. Thus, $R$ is in **3NF** but **not BCNF**.
- **Go Deeper:** Notice how finding *all* candidate keys (`AB` and `BC`) was essential—if you had missed `BC`, you would have falsely thought `A` was non-prime and misclassified $R$ as 2NF/1NF!
- **Likely Follow-Up:** Decompose $R$ into BCNF. Split on `C -> A`: `R1(C, A)` and `R2(B, C, D)`. Both are in BCNF, lossless (common attribute `C` is key of `R1`), but `AB -> CD` is no longer preserved.
- **Common Trap:** Stopping after finding `AB` and claiming `C -> A` violates 3NF.
</details>

<details>
<summary>7. [Advanced] Is every binary (2-attribute) relation guaranteed to be in BCNF? What about 4NF?</summary>

- **Concise Answer (2–5 sentences):** Yes, every 2-attribute relation $R(A, B)$ in 1NF is automatically in BCNF—and in fact in 4NF as well. With only two attributes, any non-trivial FD must be $A \to B$ or $B \to A$, and in either case the determinant is a superkey of $R$. Similarly, any MVD $A \twoheadrightarrow B$ has $R \setminus AB = \emptyset$, making it trivial.
- **Go Deeper:** This is a classic theorem in relational database theory and serves as the base case for BCNF decomposition termination.
- **Likely Follow-Up:** What about a 3-attribute relation? A 3-attribute relation can violate 2NF, 3NF, BCNF, and 4NF (e.g., `Course, Instructor, Textbook` violates 4NF).
- **Common Trap:** Thinking `A -> B` in $R(A, B)$ could somehow violate BCNF.
</details>

<details>
<summary>8. [Advanced] What is the BCNF decomposition algorithm, and why does the order of decomposing FDs matter?</summary>

- **Concise Answer (2–5 sentences):** The BCNF decomposition algorithm repeatedly picks a violating FD $X \to Y$ (where $X$ is not a superkey and $X \cap Y = \emptyset$) and splits $R$ into $R_1 = X \cup Y$ and $R_2 = R \setminus Y$ (or $X^+ $ and $R \setminus (X^+ \setminus X)$), repeating until all sub-relations are in BCNF. Different choices of violating FDs can produce different final decompositions—some preserving more dependencies than others.
- **Go Deeper:** When projecting $F$ onto $R_1$ and $R_2$, you must project $F^+$ (not just the original $F$), otherwise you may miss hidden FDs inside $R_2$.
- **Likely Follow-Up:** Does BCNF decomposition always terminate in a lossless join? Yes, because $R_1 \cap R_2 = X$, and $X \to Y$ guarantees $X$ is a superkey of $R_1$.
- **Common Trap:** Projecting only the surface FDs in $F$ onto $R_2$ instead of $F^+$ (missing transitive FDs like $A \to C$ when $B$ was removed).
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Given $R(A, B, C, D)$ and $F = \{ A \to B,\; B \to C,\; C \to D \}$:
1. Identify the highest normal form of $R$ (among 1NF, 2NF, 3NF, BCNF).
2. Decompose $R$ into BCNF.

<details>
<summary>Solution</summary>

1. **Candidate key:** `A` ($A^+ = ABCD$). Prime: `{A}`. Non-prime: `{B, C, D}`.
   - Partial dependencies? No (key has 1 attribute), so $R$ is in **2NF**.
   - `B -> C` has non-superkey `B` and non-prime `C`, violating 3NF.
   - **Highest normal form:** **2NF**.
2. **BCNF Decomposition:**
   - Split on `C -> D`: $R_1(C, D)$ (BCNF, key `C`) and $R'(A, B, C)$.
   - In $R'(A, B, C)$, split on `B -> C`: $R_2(B, C)$ (BCNF, key `B`) and $R_3(A, B)$ (BCNF, key `A`).
   - **Result:** $R_1(C, D), R_2(B, C), R_3(A, B)$ — all in BCNF, lossless, and dependency-preserving!

</details>

**Problem 2:** Given $R(P, Q, R, S)$ with $F = \{ PQ \to R,\; R \to S,\; S \to P \}$:
1. Find all candidate keys.
2. Determine the highest normal form.

<details>
<summary>Solution</summary>

1. `Q` is essential. $(PQ)^+ = PQRS$, $(RQ)^+ = RQSP$, $(SQ)^+ = SQPR$.  
   **Candidate keys:** `PQ`, `RQ`, `SQ`. Prime: `{P, Q, R, S}` (all attributes are prime!).
2. **Normal form check:**
   - `R -> S`: `R` is not a superkey (violates BCNF), but `S` is prime (satisfies 3NF).
   - `S -> P`: `S` is not a superkey (violates BCNF), but `P` is prime (satisfies 3NF).
   - **Highest normal form:** **3NF**.

</details>

---

## 14. Further Reading
- Silberschatz, Korth, Sudarshan — *Database System Concepts*, Chapter 7 (Normal Forms: 1NF, 2NF, 3NF, BCNF)
- William Kent (1983), *A Simple Guide to Five Normal Forms in Relational Database Theory*, Communications of the ACM

---
**Navigation:** [Previous: Finding Candidate Keys](./02-finding-candidate-keys.md) | [Module Index](./README.md) | [Next: MVD, 4NF, and 5NF Overview](./04-mvd-4nf-and-5nf-overview.md)
