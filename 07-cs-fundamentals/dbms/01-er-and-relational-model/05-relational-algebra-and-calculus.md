# Relational Algebra and Relational Calculus

> **Summary:** Relational Algebra is a procedural query language of operators on relations that underpins SQL query plans, whereas Relational Calculus is a non-procedural (declarative) logic-based language specifying *what* to retrieve rather than *how*.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Keys in Depth](./03-keys-in-depth.md), [Integrity Constraints](./04-integrity-constraints.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 25–30 min |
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
**Relational Algebra (RA)** and **Relational Calculus (RC)** are the two mathematical query languages defined by E. F. Codd for the relational model:
- **Relational Algebra** is **procedural**: you write an expression tree of operators ($\sigma, \pi, \bowtie, \cup, -, \times, \div$) that transform input relations into an output relation.
- **Relational Calculus** is **declarative** (based on first-order predicate logic): you describe the properties of the desired result tuples without specifying an execution order. It comes in two forms: **Tuple Relational Calculus (TRC)** and **Domain Relational Calculus (DRC)**.

## 2. Why It Exists
SQL is a declarative language, so a database engine cannot execute SQL directly. Instead, the **query optimizer** parses SQL into an internal **Relational Algebra tree**, applies algebraic equivalence rules (like pushing selections $\sigma$ below joins $\bowtie$) to find a fast execution plan, and executes it. Knowing RA and RC explains *why* SQL behaves the way it does and *how* query optimizers rewrite queries.

## 3. Intuition & Analogy
- **Relational Algebra** is like giving **turn-by-turn GPS directions**: "Take the `Employees` table, filter ($\sigma$) where `dept = 'Eng'`, join ($\bowtie$) with `Projects`, and pick ($\pi$) only `name`."
- **Relational Calculus** is like telling a **taxi driver the destination**: "Give me every tuple $t$ such that $t$ is an employee in `'Eng'` who works on some project." You specify *what* you want, not *how* to compute it.

## 4. How It Works

```mermaid
flowchart LR
    SQL["SQL Query (Declarative)"] --> RC["Logical Meaning (Relational Calculus)"]
    SQL --> RA1["Initial Relational Algebra Tree"]
    RA1 -- "Algebraic Equivalence Rules (e.g., Push Selection Down)" --> RA2["Optimized Relational Algebra Plan"]
    RA2 --> EXEC["Execution Engine (Scan, Filter, Hash Join)"]
```

### Core Relational Algebra Operators
**1. Basic (Minimal) Set (6 operators):**
- **Selection ($\sigma_p(R)$):** Filters rows satisfying predicate $p$ (like SQL `WHERE`).
- **Projection ($\pi_{A_1, \dots, A_k}(R)$):** Keeps only specified columns and removes duplicates (like SQL `SELECT DISTINCT`).
- **Union ($R \cup S$):** Tuples in $R$ or $S$ (requires union-compatibility: same degree and compatible column domains).
- **Set Difference ($R - S$):** Tuples in $R$ but not in $S$.
- **Cartesian Product ($R \times S$):** Every pair $(r, s)$ for $r \in R, s \in S$.
- **Rename ($\rho_{S(B_1, \dots, B_n)}(R)$):** Renames relation/attributes.

**2. Derived Operators (expressible using the basic 6):**
- **Intersection ($R \cap S$):** $R - (R - S)$.
- **Theta Join ($R \bowtie_\theta S$):** $\sigma_\theta(R \times S)$.
- **Natural Join ($R \bowtie S$):** Joins on all identically named attributes and deduplicates them.
- **Division ($R \div S$):** Finds $A$-values in $R(A, B)$ paired with *every* $B$-value in $S(B)$ — used for **"for all"** queries:
  $$R \div S = \pi_A(R) - \pi_A\big((\pi_A(R) \times S) - R\big)$$

### Relational Calculus Forms
- **Tuple Relational Calculus (TRC):** Variables range over *tuples*:
  $$\{ t \mid P(t) \} \quad \text{e.g., } \{ e.\text{name} \mid e \in \text{Employee} \land e.\text{salary} > 90000 \}$$
- **Domain Relational Calculus (DRC):** Variables range over *attribute domains* (individual scalar values):
  $$\{ \langle n \rangle \mid \exists i, s\; (\langle i, n, s \rangle \in \text{Employee} \land s > 90000) \}$$

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Relationally Complete** | A query language that can express every query expressible in basic Relational Algebra (and safe TRC/DRC). |
| **Union-Compatibility** | Two relations having the same number of attributes with matching domains in order; required for $\cup, \cap, -$. |
| **Selection ($\sigma$)** | Horizontal subsetting of a relation based on a row predicate. |
| **Projection ($\pi$)** | Vertical subsetting of attributes (with duplicate elimination in pure set-based RA). |
| **Division ($\div$)** | Operator answering universal quantification ("find X related to ALL Y"). |
| **Safe Expression (RC)** | A relational calculus query guaranteed to return a finite number of tuples (e.g., $\{t \mid \neg(t \in R)\}$ is *unsafe* because it is infinite). |

## 6. Worked Example / Numerical
Consider:
- `Enrolled(sid, cid)` = `{(1, C1), (1, C2), (2, C1), (3, C1), (3, C2)}`
- `CoreCourses(cid)` = `{(C1), (C2)}`

**Goal:** Find `sid` of students enrolled in **all** core courses (`Enrolled ÷ CoreCourses`).

Using the division identity $\pi_{sid}(E) - \pi_{sid}((\pi_{sid}(E) \times C) - E)$:
1. $\pi_{sid}(E) = \{(1), (2), (3)\}$.
2. $\pi_{sid}(E) \times C = \{(1, C1), (1, C2), (2, C1), (2, C2), (3, C1), (3, C2)\}$ (all required pairs).
3. $(\pi_{sid}(E) \times C) - E = \{(2, C2)\}$ (missing pairs—student 2 missed `C2`).
4. $\pi_{sid}(\text{missing}) = \{(2)\}$ (disqualified students).
5. $\pi_{sid}(E) - \{(2)\} = \{(1), (3)\}$.

**Result:** Students `1` and `3` are enrolled in all core courses.

## 7. Advantages, Disadvantages & Trade-Offs
- **Relational Algebra:**
  - *Pros:* Directly maps to physical execution trees; algebraic rewrite rules enable cost-based optimization.
  - *Cons:* Procedural order must be written; pure RA lacks aggregates/sorting (extended RA adds $\gamma$ for grouping/aggregation).
- **Relational Calculus:**
  - *Pros:* Declarative, concise, mirrors human logic and SQL; ideal for expressing "for all" ($\forall$) via quantifiers.
  - *Cons:* Cannot be executed directly without translating to RA; unsafe expressions can yield infinite results.

## 8. Comparison Table
| Feature | Relational Algebra (RA) | Tuple Relational Calculus (TRC) | Domain Relational Calculus (DRC) |
| :--- | :--- | :--- | :--- |
| **Paradigm** | Procedural (step-by-step) | Declarative (logic) | Declarative (logic) |
| **Variables** | Relations (tables) | Tuple variables | Domain (scalar) variables |
| **Operators** | $\sigma, \pi, \cup, -, \times, \bowtie, \div$ | $\land, \lor, \neg, \exists, \forall$ | $\land, \lor, \neg, \exists, \forall$ |
| **Inspired** | Query optimizer execution plans | **SQL** | **QBE** (Query By Example) |
| **Expressive Power** | Equivalent to safe TRC/DRC | Equivalent to RA | Equivalent to RA |

## 9. Real-World Usage
- **PostgreSQL / MySQL / Spark SQL Optimizers:** Every SQL query is compiled into a logical plan (an extended Relational Algebra tree), transformed via algebraic equivalences (selection pushdown, projection pushdown, join reordering), and lowered to physical operators (`SeqScan`, `IndexScan`, `HashJoin`, `MergeJoin`).
- **SQL vs Pure RA (Sets vs Bags):** Pure RA operates on **sets** (no duplicate rows, so $\pi$ deduplicates automatically). SQL operates on **multisets/bags** for performance—`SELECT` does *not* deduplicate unless you write `SELECT DISTINCT`, and `UNION ALL` preserves duplicates while `UNION` deduplicates.

## 10. Common Misconceptions
1. **"SQL is pure Relational Algebra."** — False. SQL is closer to Tuple Relational Calculus (declarative) with bag (multiset) semantics, aggregates, and `NULL`s; the optimizer translates SQL *into* extended Relational Algebra.
2. **"Intersection ($\cap$) and Join ($\bowtie$) are fundamental operators."** — False. They are *derived* operators: $R \cap S = R - (R - S)$ and $R \bowtie_\theta S = \sigma_\theta(R \times S)$.
3. **"SQL has a built-in `DIVIDE` keyword."** — False. SQL expresses relational division using double `NOT EXISTS` or `GROUP BY ... HAVING COUNT(DISTINCT ...) = (SELECT COUNT(*) ...)`.

## 11. Quick Revision
- **RA = Procedural** ($\sigma$ rows, $\pi$ columns, $\cup, -, \times, \rho$ are the 6 minimal operators).
- **RC = Declarative** (TRC uses tuple variables -> inspired SQL; DRC uses domain variables -> inspired QBE).
- **Codd's Theorem:** RA, safe TRC, and safe DRC have **identical expressive power** (relationally complete).
- **Division ($\div$):** Answers "for all" queries; implemented via $\pi_A(R) - \pi_A((\pi_A(R) \times S) - R)$.
- **Optimizer Connection:** Pushing $\sigma$ and $\pi$ down below $\bowtie$ shrinks intermediate relation sizes dramatically.
- **1-Minute Spoken Interview Answer:** "Relational Algebra is a procedural query language where you combine relations using operators like selection, projection, union, difference, Cartesian product, and join. Relational Calculus is declarative—you describe the properties of the desired result using predicate logic, either over tuple variables in TRC or scalar domain variables in DRC. By Codd's theorem, basic Relational Algebra and safe Relational Calculus have the exact same expressive power. In practice, SQL is inspired by Tuple Relational Calculus, and database query optimizers translate SQL into an internal Relational Algebra tree so they can apply equivalence rules—like pushing filters below joins—to pick a fast execution plan."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the core difference between Relational Algebra and Relational Calculus?</summary>

- **Concise Answer (2–5 sentences):** Relational Algebra is procedural—it specifies *how* to compute a result using a sequence of operators like $\sigma$, $\pi$, and $\bowtie$. Relational Calculus is declarative—it specifies *what* result is wanted using predicate logic, without prescribing an execution order.
- **Go Deeper:** TRC inspired SQL, while RA serves as the internal representation inside query optimizers.
- **Likely Follow-Up:** Which one has greater expressive power? *Answer:* Neither—by Codd's theorem, basic RA and safe RC are equivalently expressive.
- **Common Trap:** Thinking RA is "harder SQL" with more power; pure RA actually lacks recursion/transitive closure and requires extensions for `GROUP BY`.
</details>

<details>
<summary>2. [Basic] Which operators form the minimal (fundamental) set of Relational Algebra?</summary>

- **Concise Answer (2–5 sentences):** The six fundamental operators are Selection ($\sigma$), Projection ($\pi$), Union ($\cup$), Set Difference ($-$), Cartesian Product ($\times$), and Rename ($\rho$). All other standard RA operators—such as Intersection ($\cap$), Joins ($\bowtie$), and Division ($\div$)—can be derived from these six.
- **Go Deeper:** For example, $R \cap S = R - (R - S)$ and $R \bowtie_\theta S = \sigma_\theta(R \times S)$.
- **Likely Follow-Up:** Why do we still define $\bowtie$ and $\div$ if they are derived? *Answer:* They are far more concise to write and allow the optimizer to use dedicated algorithms like Hash Join instead of materializing a huge Cartesian product.
- **Common Trap:** Listing Intersection ($\cap$) or Natural Join ($\bowtie$) as fundamental operators.
</details>

<details>
<summary>3. [Basic] What is Union-Compatibility, and which operators require it?</summary>

- **Concise Answer (2–5 sentences):** Two relations are union-compatible if they have the same number of attributes (same degree/arity) and corresponding attributes have compatible domains. It is required by the binary set operators: Union ($\cup$), Intersection ($\cap$), and Set Difference ($-$).
- **Go Deeper:** In SQL, `UNION`, `INTERSECT`, and `EXCEPT` enforce the same rule (matching column count and compatible types).
- **Likely Follow-Up:** Does Cartesian product ($R \times S$) require union-compatibility? *Answer:* No, $R$ and $S$ can have completely different schemas.
- **Common Trap:** Thinking column *names* must match in SQL `UNION`—only column count and compatible types must match (the first query's column names are used).
</details>

<details>
<summary>4. [Intermediate] How do you express Relational Division ("for all") in SQL?</summary>

- **Concise Answer (2–5 sentences):** Since SQL has no `DIVIDE` operator, you express "students enrolled in all core courses" either using double `NOT EXISTS` ("there is no core course that the student is not enrolled in") or using `GROUP BY sid HAVING COUNT(DISTINCT cid) = (SELECT COUNT(*) FROM CoreCourses)`.
- **Go Deeper:** Double `NOT EXISTS` directly mirrors the TRC/RA division formula $\pi_{sid}(E) - \pi_{sid}((\pi_{sid}(E) \times C) - E)$, while `GROUP BY ... HAVING` is often easier to read when `Enrolled` is filtered to `CoreCourses` first.
- **Likely Follow-Up:** What edge case breaks `GROUP BY ... HAVING COUNT(*) = (SELECT COUNT(*) ...)`? *Answer:* Duplicate rows in `Enrolled` (must use `COUNT(DISTINCT cid)`) or enrolling in non-core courses (must filter `WHERE cid IN (SELECT cid FROM CoreCourses)` first).
- **Common Trap:** Forgetting `DISTINCT` or forgetting to filter out non-target courses before counting.
</details>

<details>
<summary>5. [Intermediate] Why do query optimizers push Selection ($\sigma$) and Projection ($\pi$) down below Joins ($\bowtie$)?</summary>

- **Concise Answer (2–5 sentences):** Pushing $\sigma$ and $\pi$ down reduces the number of rows and columns entering the join, which drastically shrinks memory usage, disk I/O, and CPU comparisons. Because $\sigma_p(R \bowtie S) \equiv \sigma_p(R) \bowtie S$ (when $p$ only references attributes of $R$), the result is guaranteed to be identical.
- **Go Deeper:** Suppose $R$ has 1M rows and $S$ has 1M rows, and $\sigma_p(R)$ leaves 100 rows. Joining first could process $10^{12}$ pairs (or hash 1M rows), whereas filtering first joins 100 rows with $S$.
- **Likely Follow-Up:** When *can't* you push a `WHERE` filter below an `OUTER JOIN`? *Answer:* Filtering on the nullable (inner) side of a `LEFT JOIN` in `WHERE` turns it into an `INNER JOIN`; pushing it into the `ON` clause changes semantics!
- **Common Trap:** Assuming all predicates can be pushed past outer joins.
</details>

<details>
<summary>6. [Intermediate] What is the difference between Tuple Relational Calculus (TRC) and Domain Relational Calculus (DRC)?</summary>

- **Concise Answer (2–5 sentences):** In TRC, variables represent entire tuples (rows) from relations, and attributes are accessed via dot notation (e.g., `e.name`). In DRC, variables represent individual scalar attribute values from domains, and predicates test tuple membership like $\langle i, n, s \rangle \in \text{Employee}$.
- **Go Deeper:** SQL evolved from TRC (via SEQUEL/System R), while IBM's Query-By-Example (QBE) evolved from DRC.
- **Likely Follow-Up:** Which is more expressive? *Answer:* Both have identical expressive power (equivalent to basic RA when restricted to safe expressions).
- **Common Trap:** Mixing up which one inspired SQL (TRC, not DRC).
</details>

<details>
<summary>7. [Advanced] What is an "unsafe" expression in Relational Calculus?</summary>

- **Concise Answer (2–5 sentences):** An unsafe RC expression is one that can produce an infinite set of tuples because it references values outside the finite active domain of the database. For example, $\{t \mid \neg(t \in \text{Employee})\}$ matches every possible tuple in the universe that is not in `Employee`, which is infinite.
- **Go Deeper:** To guarantee equivalence with Relational Algebra (Codd's theorem), RC must be restricted to **safe** formulas where every returned value is constrained to come from the active domain of the involved relations or constants in the query.
- **Likely Follow-Up:** How do you make negation safe in TRC? *Answer:* Guard it with a positive relation membership, e.g., $\{t \mid t \in \text{AllPeople} \land \neg(t \in \text{Employee})\}$.
- **Common Trap:** Thinking every syntactically valid first-order logic formula is valid as a database query.
</details>

<details>
<summary>8. [Advanced] Can Relational Algebra express transitive closure (e.g., "find all ancestors of person X")?</summary>

- **Concise Answer (2–5 sentences):** No—basic Relational Algebra (and first-order Relational Calculus) cannot express unbounded recursion or transitive closure because it can only compose a fixed number of joins. That is why SQL-99 added recursive Common Table Expressions (`WITH RECURSIVE`) to support graph/hierarchy traversal.
- **Go Deeper:** A fixed RA query with $k$ self-joins can only find paths up to length $k$, never arbitrary-depth paths.
- **Likely Follow-Up:** How does `WITH RECURSIVE` work? *Answer:* It combines a base-case anchor query with a recursive term using `UNION` / `UNION ALL` until a fixed point (no new rows) is reached.
- **Common Trap:** Claiming basic RA is Turing-complete.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** Translate `SELECT DISTINCT name FROM Employees WHERE dept = 'Eng' AND salary > 80000` into Relational Algebra.
- **Solution:**
  $$\pi_{\text{name}}\big(\sigma_{\text{dept}='Eng' \land \text{salary} > 80000}(\text{Employees})\big)$$

**Problem 2:** Given `R(A, B)` with 3 rows and `S(B, C)` with 4 rows, what is the maximum and minimum number of rows in: (a) $R \times S$, (b) $R \bowtie S$ (natural join)?
- **Solution:**
  - (a) $R \times S$: always $3 \times 4 = 12$ rows.
  - (b) $R \bowtie S$: minimum $0$ rows (no matching `B` values); maximum $12$ rows (if all rows in `R` and `S` share the exact same `B` value).

## 14. Further Reading
- [PostgreSQL Documentation: Planner / Optimizer](https://www.postgresql.org/docs/current/planner-optimizer.html)
- [Wikipedia: Relational Algebra](https://en.wikipedia.org/wiki/Relational_algebra)

---
**Navigation:** [Previous: Integrity Constraints](./04-integrity-constraints.md) | [Module Index](./README.md) | [Next: —](.)
