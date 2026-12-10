# Entity-Relationship (ER) Model

> **Summary:** The Entity-Relationship (ER) model is a high-level conceptual data model that represents a domain as Entities, Attributes, and Relationships with cardinality and participation constraints before writing any SQL.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [Data Models Overview](../00-foundations/03-data-models-overview.md) |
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
Introduced by Peter Chen (1976), the **Entity-Relationship (ER) Model** is a conceptual blueprint for database design. It models a domain using three building blocks:
1. **Entities (Entity Sets):** Distinguishable real-world objects (`Student`, `Course`, `Order`), either **Strong** (have their own key) or **Weak** (depend on an identifying owner entity + partial key).
2. **Attributes:** Properties describing entities or relationships—**Simple vs Composite**, **Single-Valued vs Multi-Valued**, **Stored vs Derived**, and **Key**.
3. **Relationships (Relationship Sets):** Associations among entities (`Enrolls_In`, `Works_For`), governed by **Degree** (unary, binary, ternary), **Cardinality Ratio** (`1:1`, `1:N`, `M:N`), and **Participation** (Total vs Partial).

## 2. Why It Exists
Jumping straight into `CREATE TABLE` statements for a complex domain often leads to missing constraints, awkward foreign keys, and mixed-up entities. An ER diagram provides a **DBMS-independent** visual contract that both non-technical stakeholders and database engineers can verify before committing to tables.

## 3. Intuition & Analogy
An ER diagram is like an **architectural floor plan** before pouring concrete:
- **Entities** are the rooms (`Kitchen`, `Bedroom`).
- **Attributes** are the room specs (`area_sqft`, `window_count`).
- **Relationships** are the doorways connecting rooms (`1:1` private bath, `1:N` hallway to bedrooms).
- Fixing a doorway on paper takes 10 seconds; knocking down concrete walls (`ALTER TABLE` in production) is expensive.

## 4. How It Works
```mermaid
erDiagram
    DEPARTMENT ||--|{ EMPLOYEE : "employs (1:N, Total)"
    EMPLOYEE ||--o{ DEPENDENT : "supports (Weak Entity)"
    STUDENT }o--o{ COURSE : "enrolls_in (M:N)"
    EMPLOYEE {
        int emp_id PK
        string name
        date dob
        int age "Derived"
    }
    DEPENDENT {
        string dep_name "Partial Key"
        string relation
    }
```

In Chen's notation vs Crow's Foot notation:
- **Strong Entity:** Single rectangle (Chen) / Table box (Crow's Foot).
- **Weak Entity:** Double rectangle, connected via a double diamond (identifying relationship) to its **Owner Entity**; its **Partial Key** (discriminator) is dashed-underlined.
- **Cardinality Ratio (`1:1`, `1:N`, `M:N`):** Maximum number of relationship instances an entity can participate in.
- **Participation (Minimum Cardinality):**
  - **Total Participation (Double line / `||`):** Every entity instance *must* participate in at least one relationship (e.g., every `EMPLOYEE` must belong to a `DEPARTMENT`).
  - **Partial Participation (Single line / `o|`):** Participation is optional (e.g., an `EMPLOYEE` may or may not manage a `DEPARTMENT`).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Entity & Entity Set** | A single distinguishable object (`Alice`) vs the collection of similar entities (`STUDENT`). |
| **Strong Entity** | Entity set that possesses a primary key of its own. |
| **Weak Entity** | Entity set lacking a standalone key; identified by an **Owner Entity**'s key + its own **Partial Key** (discriminator). |
| **Composite Attribute** | Attribute divisible into sub-parts (e.g., `Address -> Street, City, Zip`). |
| **Multi-Valued Attribute** | Attribute holding multiple values for one entity (e.g., `phone_numbers`). |
| **Derived Attribute** | Attribute computed from another stored attribute (e.g., `age` from `dob`). |
| **Cardinality Ratio** | Maximum multiplicity of a binary relationship: `1:1`, `1:N`, `N:1`, or `M:N`. |
| **Total vs Partial Participation** | Whether *every* entity must participate (`min = 1`, total) or participation is optional (`min = 0`, partial). |
| **Ternary Relationship** | Relationship simultaneously linking three entity sets (e.g., `SUPPLIER - supplies - PART - to - PROJECT`). |

## 6. Worked Example / Numerical
Design an ER model for a university:
1. `DEPARTMENT(dept_id [PK], name)`
2. `INSTRUCTOR(inst_id [PK], name, {phones} [Multi-valued], dob, age [Derived])`
3. `COURSE(course_id [PK], title, credits)`
4. `SECTION(sec_id [Partial Key], semester, year)` — **Weak Entity** owned by `COURSE` (because `Section 1` alone is ambiguous without `CS101`).
5. Relationships:
   - `Works_In(INSTRUCTOR, DEPARTMENT)`: **N:1**, **Total** on `INSTRUCTOR` (every instructor works in 1 department), **Partial** on `DEPARTMENT` (a new department may have 0 instructors initially).
   - `Teaches(INSTRUCTOR, SECTION)`: **M:N**, **Partial** on `INSTRUCTOR`, **Total** on `SECTION` (every section has at least one instructor).
- **Count check:** How many strong entities? **3** (`DEPARTMENT`, `INSTRUCTOR`, `COURSE`). How many weak entities? **1** (`SECTION`).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Intuitive visual communication, DBMS-agnostic, catches cardinality/participation bugs early, and maps mechanically to relational tables.
- **Disadvantages / Trade-Offs:** Standard ER lacks built-in notation for inheritance/subclasses (solved by **EER**), and over-detailed ER diagrams for 200+ tables become unreadable unless split into bounded-context sub-diagrams.

## 8. Comparison Table
| Attribute Type | Meaning | Example | Chen ER Symbol |
| :--- | :--- | :--- | :--- |
| **Simple (Atomic)** | Cannot be subdivided | `age`, `salary` | Single oval |
| **Composite** | Subdivides into components | `name (first, last)` | Oval branching to sub-ovals |
| **Single-Valued** | At most one value per entity | `dob`, `ssn` | Single oval |
| **Multi-Valued** | Set of values per entity | `phone_numbers` | Double oval |
| **Derived** | Computed from stored attributes | `age` (from `dob`) | Dashed oval |
| **Key** | Uniquely identifies entity | `student_id` | Underlined label |

## 9. Real-World Usage
- **Schema Design & Reviews:** Engineering teams draw Crow's Foot ER diagrams in tools like dbdiagram.io, Lucidchart, or DBeaver during RFC/design reviews before writing Flyway/Alembic DDL migrations.
- **Cross-Link:** Once mapped to tables, practice writing SQL against them in [SQL Track](../../../01-languages/sql/README.md).

## 10. Common Misconceptions
- **"A Weak Entity is just any table with a foreign key."** — False! A `Student` with a foreign key `dept_id` is still a **Strong Entity** if `student_id` uniquely identifies it. A Weak Entity *cannot* be uniquely identified without combining its owner's primary key and its own partial key.
- **"Cardinality and Participation are the same thing."** — Cardinality (`1:1`, `1:N`, `M:N`) specifies the **maximum** count; Participation (Total vs Partial) specifies the **minimum** count (`1` vs `0`).
- **"Derived attributes must be stored as columns."** — Usually they are *not* stored in base tables (to avoid staleness); instead they are computed in queries or views.

## 11. Quick Revision
- **ER Model** = Entities (Strong/Weak) + Attributes (Simple/Composite, Single/Multi-valued, Stored/Derived, Key) + Relationships.
- **Weak Entity** needs an **Owner Entity** + **Identifying Relationship** + **Partial Key**.
- **Cardinality** = max multiplicity (`1:1`, `1:N`, `M:N`); **Participation** = min multiplicity (Total = `1`, Partial = `0`).
- **Degree** of relationship = number of participating entity sets (Unary/Recursive = 1, Binary = 2, Ternary = 3).
- **1-Minute Spoken Interview Answer:** "The Entity-Relationship model is a conceptual blueprint used to design databases before writing SQL. It represents domain objects as Entities—either Strong with their own primary key, or Weak depending on an owner entity plus a partial key—described by Attributes (simple, composite, multi-valued, or derived). Entities connect through Relationships annotated with degree, cardinality (`1:1`, `1:N`, `M:N`) for maximum multiplicity, and participation (total vs partial) for minimum multiplicity. Getting this right upfront prevents structural anomalies before we map to relational tables."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] What is a Weak Entity, and how is it identified?</summary>

- **Concise Answer (2–5 sentences):** A weak entity is an entity set that does not have enough attributes to form a primary key on its own. It is uniquely identified by combining the primary key of its **identifying (owner) entity** with its own **partial key (discriminator)** across an identifying relationship.
- **Go Deeper:** Classic examples are `DEPENDENT(dep_name)` owned by `EMPLOYEE(emp_id)`, or `PAYMENT(payment_no)` owned by `LOAN(loan_id)`. A weak entity always has **total participation** in its identifying relationship.
- **Likely Follow-Up:** *Can a weak entity exist without its owner?* No—cascading deletion (`ON DELETE CASCADE`) applies if the owner is deleted.
- **Common Trap:** Calling any child entity in a `1:N` relationship a weak entity.
</details>

<details>
<summary>2. [Basic] Distinguish between Cardinality Ratio and Participation Constraint.</summary>

- **Concise Answer (2–5 sentences):** Cardinality ratio (`1:1`, `1:N`, `M:N`) defines the *maximum* number of relationship instances an entity can participate in. Participation (Total vs Partial) defines the *minimum*—whether every entity must participate in at least one relationship (`min = 1`, Total) or can participate in zero (`min = 0`, Partial).
- **Go Deeper:** In `(min, max)` notation, a `1:N` relationship where every employee must have a department and a department can have 0 or more employees is `(1, 1)` on `Employee` and `(0, N)` on `Department`.
- **Likely Follow-Up:** *How do you enforce Total Participation in SQL?* Often with a `NOT NULL` foreign key on the mandatory side (e.g., `dept_id INT NOT NULL REFERENCES departments`).
- **Common Trap:** Mixing up which side of a `1:N` relationship gets `NOT NULL`.
</details>

<details>
<summary>3. [Basic] What is a Recursive (Unary) Relationship? Give an example.</summary>

- **Concise Answer (2–5 sentences):** A recursive (unary) relationship is a relationship between instances of the *same* entity set. A classic example is `EMPLOYEE` `Manages` `EMPLOYEE`, where one employee plays the role of *manager* and others play the role of *subordinate*.
- **Go Deeper:** Role names (`supervisor`, `subordinate`) are essential in recursive relationships to disambiguate the two ends of the relationship.
- **Likely Follow-Up:** *How does a recursive `1:N` relationship map to SQL?* As a self-referencing foreign key (`manager_id REFERENCES employees(emp_id)`).
- **Common Trap:** Creating two separate tables `Managers` and `Employees` unnecessarily when both are employees.
</details>

<details>
<summary>4. [Intermediate] Explain Composite, Multi-Valued, and Derived attributes with examples.</summary>

- **Concise Answer (2–5 sentences):** A composite attribute has sub-parts (e.g., `FullName` = `FirstName + LastName`). A multi-valued attribute can hold multiple values for one entity (e.g., `skills` or `phone_numbers`). A derived attribute is calculated from stored attributes (e.g., `age` from `date_of_birth`, or `order_total` from line items).
- **Go Deeper:** In relational mapping, composite attributes are flattened into separate columns, multi-valued attributes become their own child table (1NF requirement), and derived attributes are usually omitted from base tables and computed via views/queries.
- **Likely Follow-Up:** *When might you actually store a derived attribute?* When computing it on the fly is too expensive (e.g., `account_balance` or `comment_count` cached for read performance).
- **Common Trap:** Storing comma-separated values in one column for a multi-valued attribute (violates 1NF).
</details>

<details>
<summary>5. [Intermediate] Can a relationship itself have attributes? Give an example.</summary>

- **Concise Answer (2–5 sentences):** Yes—an attribute belongs on a relationship when it describes the *association* rather than either entity alone. For example, in `STUDENT` `Enrolls_In` `COURSE`, `grade` and `enrollment_date` belong on the `Enrolls_In` relationship.
- **Go Deeper:** In `1:N` relationships, a relationship attribute can migrate to the `N`-side entity (e.g., `start_date` on `Works_In(Employee, Dept)` moves to `Employee`), whereas in `M:N` relationships it *must* sit on the relationship (and later the junction table).
- **Likely Follow-Up:** *What happens if you put `grade` on `STUDENT` instead?* A student could only have one grade across all courses!
- **Common Trap:** Forcing every attribute onto an entity when it clearly depends on the pair of entities.
</details>

<details>
<summary>6. [Intermediate] When is a Ternary Relationship truly needed instead of three Binary Relationships?</summary>

- **Concise Answer (2–5 sentences):** A ternary relationship `R(A, B, C)` is needed when the association depends on all three entities *simultaneously* and cannot be reconstructed from pairwise binary relationships. For example, `SUPPLIER` supplies `PART` to `PROJECT` (`quantity`): knowing `(S1 supplies P1)`, `(P1 used by J1)`, and `(S1 supplies J1)` does not prove `S1` supplied `P1` specifically to `J1`.
- **Go Deeper:** Breaking a true ternary relationship into three binary relationships loses information (a **lossy decomposition** / connection trap).
- **Likely Follow-Up:** *How does a ternary relationship map to SQL?* As a single table containing the primary keys of all three entities plus any relationship attributes (`quantity`).
- **Common Trap:** Assuming any 3-way diagram can always be decomposed into binary `1:N` links.
</details>

<details>
<summary>7. [Advanced] Why can't SQL `NOT NULL` + `FOREIGN KEY` enforce Total Participation on the "1" side of a `1:N` relationship?</summary>

- **Concise Answer (2–5 sentences):** In a `1:N` relationship like `DEPARTMENT (1) — (N) EMPLOYEE`, the foreign key `dept_id` sits on `EMPLOYEE`. Making `dept_id NOT NULL` enforces total participation for `EMPLOYEE` (every employee has a department), but nothing prevents a `DEPARTMENT` row from existing with zero matching `EMPLOYEE` rows.
- **Go Deeper:** Enforcing total participation on the `1`-side ("every department must have at least one employee") requires deferred constraint triggers or application-level unit-of-work checks, because you cannot insert the first department and first employee simultaneously without deferrable constraints.
- **Likely Follow-Up:** *How do `DEFERRABLE INITIALLY DEFERRED` constraints help?* They postpone constraint checking until `COMMIT`, allowing circular or parent-must-have-child invariants to be satisfied within one transaction.
- **Common Trap:** Claiming `FOREIGN KEY ... NOT NULL` enforces total participation on *both* sides of a relationship.
</details>

<details>
<summary>8. [Advanced] Compare Chen's ER Notation and Crow's Foot Notation in practice.</summary>

- **Concise Answer (2–5 sentences):** Chen's notation separates entities (rectangles), relationships (diamonds), and attributes (ovals), making it great for academic conceptual modelling—especially ternary relationships and weak entities. Crow's Foot notation embeds attributes inside entity boxes and encodes `(min, max)` multiplicity directly on connector lines (`||`, `o|`, `|<`, `o<`), making it much more compact for large production schemas.
- **Go Deeper:** Because Crow's Foot omits relationship diamonds, `M:N` relationships are often resolved directly into associative/junction entity boxes as designers transition toward relational tables.
- **Likely Follow-Up:** *Which notation is better for showing a derived or multi-valued attribute?* Chen's notation (dashed oval / double oval) expresses attribute semantics more explicitly.
- **Common Trap:** Confusing the Crow's Foot `o|` symbol (zero or one) with `||` (exactly one).
</details>

## 13. Practice Problems with Solutions
**Problem 1:** In a hospital domain:
- Each `DOCTOR` has `doc_id`, `name`, and multiple `specialisations`.
- Each `PATIENT` has `patient_id`, `name`, `dob`, and `age`.
- A `PATIENT` can have many `APPOINTMENT`s, and each `DOCTOR` can have many `APPOINTMENT`s; each `APPOINTMENT` has `appt_date` and `diagnosis`.
Identify: (a) entities, (b) multi-valued and derived attributes, and (c) cardinality of `DOCTOR — PATIENT` (or `APPOINTMENT`).

**Solution:**
- **(a) Entities:** `DOCTOR`, `PATIENT` (Strong). `APPOINTMENT` can be modelled as an `M:N` relationship between `DOCTOR` and `PATIENT` with attributes `(appt_date, diagnosis)`—or as an associative entity if it has its own `appt_id` key.
- **(b) Attributes:** `specialisations` = **Multi-valued**; `age` = **Derived** (from `dob`).
- **(c) Cardinality:** `M:N` between `DOCTOR` and `PATIENT`.

## 14. Further Reading
- [Peter Chen (1976) — *The Entity-Relationship Model: Toward a Unified View of Data* (ACM)](https://dl.acm.org/doi/10.1145/320434.320440)
- [Entity-Relationship Model — Wikipedia](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model)

---
**Navigation:** [Previous: —](#) | [Module Index](./README.md) | [Next: ER-to-Relational Mapping](./01-er-to-relational-mapping.md)
