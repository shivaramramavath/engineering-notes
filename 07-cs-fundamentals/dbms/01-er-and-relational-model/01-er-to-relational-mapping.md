# ER-to-Relational Mapping

> **Summary:** ER-to-Relational mapping is a deterministic 7-step algorithm that converts conceptual ER diagrams (strong/weak entities, 1:1, 1:N, M:N, multi-valued attributes, and N-ary relationships) into normalised relational tables with primary and foreign keys.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [Entity-Relationship (ER) Model](./00-er-model.md) |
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
**ER-to-Relational Mapping** is the systematic translation of an Entity-Relationship (ER) schema into a set of relational table schemas (`Relation(attr1, attr2, ...)`), preserving entity identities, cardinalities, and participation constraints via **Primary Keys**, **Foreign Keys**, and **Unique/Not-Null constraints**.

## 2. Why It Exists
An ER diagram is conceptual—relational databases do not have "diamonds," "multi-valued ovals," or "weak entity double-boxes." Without a formal mapping algorithm, developers often create duplicate tables for `1:N` relationships, forget junction tables for `M:N` relationships, or stuff comma-separated lists into columns.

## 3. Intuition & Analogy
Think of ER-to-Relational mapping as **translating a musical score into piano fingerings**: the melody (domain semantics) stays identical, but every chord and ornament is expressed using only the 88 keys the instrument actually has (tables, atomic columns, primary keys, and foreign keys).

## 4. How It Works
```mermaid
flowchart TD
    S1["1. Strong Entities -> Table + Simple Attrs + PK"] --> S2["2. Weak Entities -> Table + Owner PK (FK) + Partial Key = Composite PK"]
    S2 --> S3["3. Binary 1:1 -> FK on Total-Participation Side (+ UNIQUE)"]
    S3 --> S4["4. Binary 1:N -> FK on N-Side (+ NOT NULL if Total)"]
    S4 --> S5["5. Binary M:N -> Junction Table (PK_A + PK_B + Rel Attrs)"]
    S5 --> S6["6. Multi-Valued Attr -> Separate Table (Owner PK + Value)"]
    S6 --> S7["7. N-ary (Ternary) -> Table (All Entity PKs + Rel Attrs)"]
```

The **7-Step Mapping Algorithm** (Elmasri & Navathe):
1. **Strong Entities:** Create a relation $R$ with all simple attributes (flatten composite attributes into component columns). Choose one primary key.
2. **Weak Entities:** Create a relation $W$ with all simple attributes of $W$, plus the **primary key of the owner entity** as a `FOREIGN KEY` (`ON DELETE CASCADE`). The primary key of $W$ = `(Owner PK, Partial Key)`.
3. **Binary `1:1` Relationships:** Three options—(a) **Foreign Key approach** (preferred): place the PK of one side as a `UNIQUE` FK in the side with **total participation**; (b) **Merged relation**: merge both entities into one table if both have total participation; (c) **Cross-reference table**: separate table (rare for `1:1`).
4. **Binary `1:N` Relationships:** Place the PK of the **`1`-side** as a `FOREIGN KEY` in the **`N`-side** table (along with any relationship attributes). Add `NOT NULL` if the `N`-side has total participation.
5. **Binary `M:N` Relationships:** Create a new **junction (associative) table** $J$ containing the PKs of both participating entities as FKs (together forming $J$'s composite PK) plus any relationship attributes.
6. **Multi-Valued Attributes:** Create a separate table $M$ with `(Owner PK [FK], attribute_value)`. The PK of $M$ is `(Owner PK, attribute_value)`.
7. **N-ary ($N \ge 3$) Relationships:** Create a relation $R$ containing the PKs of all $N$ participating entities as FKs plus any relationship attributes. The PK is usually all $N$ FKs (unless a `1` cardinality on one entity narrows it).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Junction (Associative) Table** | Bridge table created for an `M:N` relationship, holding FKs to both parent tables. |
| **Composite Primary Key** | Primary key formed by two or more columns (common in weak entities and junction tables). |
| **Foreign Key Migration** | Placing the primary key of a referenced table into another table to represent `1:1` or `1:N`. |
| **Flattening Composite Attributes** | Expanding a composite attribute like `Address` into separate columns (`street, city, zip`). |

## 6. Worked Example / Numerical
Map this university ER schema to relational tables:
- `DEPARTMENT(dept_id, name)` (Strong)
- `EMPLOYEE(emp_id, name(first, last), {phones})` (Strong; `name` composite; `phones` multi-valued)
- `DEPENDENT(dep_name, relation)` (Weak, owned by `EMPLOYEE`)
- `PROJECT(proj_id, title)` (Strong)
- Relationships:
  - `Works_In(EMPLOYEE, DEPARTMENT)` = `N:1` (Total on `EMPLOYEE`)
  - `Manages(EMPLOYEE, DEPARTMENT)` = `1:1` (Total on `DEPARTMENT`, Partial on `EMPLOYEE`, `start_date`)
  - `Works_On(EMPLOYEE, PROJECT)` = `M:N` (`hours`)

**Resulting Relational Schema (7 tables):**
1. `departments(dept_id PK, name, manager_emp_id UNIQUE FK -> employees, manage_start_date)` *(Step 1 + Step 3: `1:1` FK placed on total-participation `departments` side)*
2. `employees(emp_id PK, first_name, last_name, dept_id NOT NULL FK -> departments)` *(Step 1 + flattened composite `name` + Step 4: `1:N` FK placed on `N`-side)*
3. `employee_phones(emp_id FK -> employees, phone, PK(emp_id, phone))` *(Step 6: multi-valued attribute)*
4. `dependents(emp_id FK -> employees ON DELETE CASCADE, dep_name, relation, PK(emp_id, dep_name))` *(Step 2: weak entity)*
5. `projects(proj_id PK, title)` *(Step 1)*
6. `works_on(emp_id FK -> employees, proj_id FK -> projects, hours, PK(emp_id, proj_id))` *(Step 5: `M:N` junction table)*

*(Notice how `1` `M:N` relationship + `1` multi-valued attribute + `1` weak entity turned 4 entities into 6 tables—zero redundant `1:N` bridge tables!)*

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Deterministic, avoids `NULL`-heavy sparse tables, prevents multi-valued 1NF violations, and preserves referential integrity.
- **Disadvantages / Trade-Offs:**
  - Creating separate tables for every multi-valued attribute increases `JOIN` count on reads (sometimes PostgreSQL `TEXT[]` or `JSONB` is used deliberately when the multi-valued set is small and never queried by FK).
  - For `1:1` relationships where both sides are optional (partial participation), placing a nullable `UNIQUE` FK on one side leaves `NULL`s; a separate bridge table avoids `NULL`s at the cost of an extra table.

## 8. Comparison Table
| ER Construct | Relational Mapping | Primary Key | Extra Constraints |
| :--- | :--- | :--- | :--- |
| **Strong Entity** | 1 Table | Entity's PK | Flatten composite attrs |
| **Weak Entity** | 1 Table | `(Owner PK, Partial Key)` | `FK ON DELETE CASCADE` |
| **Binary `1:1`** | FK in 1 table (prefer total side) | Existing PK | `UNIQUE` on the FK |
| **Binary `1:N`** | FK in `N`-side table | Existing PK of `N`-side | `NOT NULL` if `N`-side is total |
| **Binary `M:N`** | New Junction Table | `(PK_A, PK_B)` | Both are FKs |
| **Multi-Valued Attr** | New Table | `(Owner PK, Value)` | `FK` to Owner |
| **Ternary `M:N:P`** | New Table | `(PK_A, PK_B, PK_C)` | All 3 are FKs |

## 9. Real-World Usage
- **ORM Schema Generators & Migrations:** Rails ActiveRecord, Django ORM, and Prisma mirror this exact mapping (`belongs_to` = `1:N` FK on N-side; `has_and_belongs_to_many` = `M:N` junction table).
- **Cross-Link:** Practice writing these `CREATE TABLE` and `JOIN` queries in [SQL Track](../../../01-languages/sql/README.md).

## 10. Common Misconceptions
- **"Every relationship becomes a new table."** — False! Only **`M:N`** and **`N`-ary** relationships require a new table. **`1:N`** and **`1:1`** relationships normally map as a foreign key column inside an existing table.
- **"In a `1:N` relationship, put the FK on the `1`-side."** — Putting `emp_id` inside `departments` would only allow 1 employee per department (or require repeating department rows). Always put the FK on the **`N`-side**!
- **"For `1:1`, any `FK` works without `UNIQUE`."** — Without a `UNIQUE` constraint on the foreign key, the database actually allows `1:N` instead of `1:1`!

## 11. Quick Revision
- **Strong Entity** → Table; flatten composite attributes; omit derived attributes.
- **Weak Entity** → Table with `Owner PK (FK) + Partial Key` as composite PK.
- **`1:1`** → Put `UNIQUE` FK on the **total-participation** side (or merge if both total).
- **`1:N`** → Put FK on the **`N`-side** (never the `1`-side!).
- **`M:N`** → New **junction table** with `(PK_A, PK_B)` + relationship attributes.
- **Multi-Valued Attribute** → Separate table `(Owner PK, Value)`.
- **1-Minute Spoken Interview Answer:** "ER-to-Relational mapping follows a 7-step process. Strong entities become tables with flattened composite attributes, and weak entities become tables whose primary key combines the owner's primary key and the partial key. For binary relationships, `1:1` places a `UNIQUE` foreign key on the total-participation side, `1:N` places the foreign key on the `N`-side, and `M:N` creates a junction table holding both primary keys plus relationship attributes. Finally, multi-valued attributes and N-ary relationships each get their own table to stay in First Normal Form."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] In a `1:N` relationship between `Department` (1) and `Employee` (N), which table gets the foreign key and why?</summary>

- **Concise Answer (2–5 sentences):** `Employee` (the `N`-side) gets the foreign key `dept_id` referencing `Department(dept_id)`. Because each employee belongs to at most one department, storing one `dept_id` column per employee row keeps values atomic; putting `emp_id` in `Department` would fail since a department has many employees.
- **Go Deeper:** If every employee *must* have a department (total participation on `Employee`), add `NOT NULL` to `dept_id`.
- **Likely Follow-Up:** *What if we also need to record `since_date` on `Works_In`?* Put `since_date` in the `Employee` table alongside `dept_id`.
- **Common Trap:** Creating an unnecessary junction table for `1:N` or putting the FK on the `1`-side.
</details>

<details>
<summary>2. [Basic] How do you enforce a true `1:1` relationship in SQL rather than `1:N`?</summary>

- **Concise Answer (2–5 sentences):** Place the foreign key on one of the two tables (preferably the side with total participation) and add a `UNIQUE` constraint on that foreign key column. The `FOREIGN KEY` guarantees existence, and `UNIQUE` prevents two rows from pointing to the same parent.
- **Go Deeper:** For example, `departments(dept_id PK, manager_id INT UNIQUE REFERENCES employees(emp_id))` ensures one employee cannot manage two departments.
- **Likely Follow-Up:** *When should you merge two `1:1` entities into a single table?* When both sides have total participation and are always queried together (e.g., `User` and `UserProfile` if every user always has one profile).
- **Common Trap:** Forgetting `UNIQUE` on the foreign key, which silently allows `1:N`.
</details>

<details>
<summary>3. [Basic] How do you map a multi-valued attribute (e.g., `Employee.skills`) to a relational schema?</summary>

- **Concise Answer (2–5 sentences):** Create a separate table `employee_skills(emp_id, skill)` where `emp_id` is a foreign key to `employees(emp_id)` and the primary key is the composite `(emp_id, skill)`. This satisfies First Normal Form (atomic columns) without arbitrary column limits like `skill1, skill2, skill3`.
- **Go Deeper:** Fixed columns (`skill1..skill3`) waste space and break when an employee has 4 skills; comma-separated strings break indexing and foreign-key checks.
- **Likely Follow-Up:** *Could `skills` be its own lookup table too?* Yes—if skills have metadata or need typo-free validation, `skills(skill_id, name)` + junction `employee_skills(emp_id, skill_id)` is even cleaner.
- **Common Trap:** Storing `skills` as a comma-separated `VARCHAR` in `employees`.
</details>

<details>
<summary>4. [Intermediate] How does a Weak Entity map to a relational table?</summary>

- **Concise Answer (2–5 sentences):** A weak entity becomes a table containing all its own attributes plus the primary key of its owner entity as a foreign key (typically with `ON DELETE CASCADE`). Its primary key is the composite `(Owner_PK, Partial_Key)`.
- **Go Deeper:** For example, `order_items(order_id, line_no, sku, qty)` has PK `(order_id, line_no)` and FK `order_id REFERENCES orders(order_id) ON DELETE CASCADE`.
- **Likely Follow-Up:** *What if a weak entity itself owns another weak entity?* The second weak entity's PK includes the first weak entity's full composite PK plus its own partial key.
- **Common Trap:** Giving the weak entity's partial key (`line_no`) a standalone `PRIMARY KEY`—`line_no = 1` repeats across every order!
</details>

<details>
<summary>5. [Intermediate] How do you map an `M:N` relationship with attributes (e.g., `Student` enrolls in `Course` with `grade`)?</summary>

- **Concise Answer (2–5 sentences):** Create a junction table `enrollments(student_id, course_id, grade)` where `student_id` and `course_id` are foreign keys to `students` and `courses`, their pair `(student_id, course_id)` forms the composite primary key, and `grade` sits as a column in `enrollments`.
- **Go Deeper:** If a student can re-take the same course across different semesters, `(student_id, course_id)` is no longer unique—you must add `semester` to the composite PK `(student_id, course_id, semester)` or introduce a surrogate `enrollment_id` PK with a `UNIQUE(student_id, course_id, semester)` constraint.
- **Likely Follow-Up:** *Why not put `grade` in `students` or `courses`?* Because `grade` depends on the specific `(student, course)` pair, not on either entity alone.
- **Common Trap:** Forgetting that re-enrollments/multiple historical links break a 2-column `(A_id, B_id)` PK.
</details>

<details>
<summary>6. [Intermediate] How do you map a recursive `1:N` vs recursive `M:N` relationship?</summary>

- **Concise Answer (2–5 sentences):** A recursive `1:N` relationship (e.g., `Employee` has one `manager`) maps as a nullable self-referencing foreign key `manager_id REFERENCES employees(emp_id)` in the same table. A recursive `M:N` relationship (e.g., `Course` has many `prerequisites`, or `Part` contains many `subparts`) requires a separate junction table `prerequisites(course_id, prereq_id)` where both columns reference `courses(course_id)`.
- **Go Deeper:** In the `employees` self-FK, `manager_id` must be nullable (or self-pointing) for the CEO at the root of the hierarchy.
- **Likely Follow-Up:** *How do you query an arbitrary-depth hierarchy in SQL?* Using a Recursive Common Table Expression (`WITH RECURSIVE ...`).
- **Common Trap:** Trying to put a comma-separated `prereq_ids` column on `courses` for recursive `M:N`.
</details>

<details>
<summary>7. [Advanced] In a `1:1` relationship where *both* sides have Partial Participation, what is the trade-off between FK-in-one-table vs a separate bridge table?</summary>

- **Concise Answer (2–5 sentences):** Placing a nullable `UNIQUE` FK in one table avoids an extra table and join, but leaves `NULL` values for all unlinked rows (e.g., if only 5% of employees are assigned a company car). A separate bridge table `car_assignments(emp_id PK/FK, car_id UNIQUE/FK)` eliminates `NULL`s completely at the cost of one extra join when looking up assignments.
- **Go Deeper:** Keeping `NULL`s low and separating sparse optional relationships into their own table also reduces row width and lock contention on the main `employees` table when car assignments change frequently.
- **Likely Follow-Up:** *Why must both FKs in the bridge table be unique?* To preserve `1:1`—one is the PK (`emp_id`), and the other (`car_id`) has a `UNIQUE` constraint.
- **Common Trap:** Assuming `1:1` *always* means merging into one table—if participation is partial, merging creates lots of `NULL` columns.
</details>

<details>
<summary>8. [Advanced] Suppose a Ternary relationship `R(A, B, C)` has cardinality `1` on `C` (meaning each `(A, B)` pair relates to at most one `C`, while `(A, C)` and `(B, C)` can repeat). What is the primary key of the mapped table?</summary>

- **Concise Answer (2–5 sentences):** Because `(A, B)` uniquely determines `C`, the minimal primary key of the mapped table `R(a_id, b_id, c_id)` is `(a_id, b_id)`, not `(a_id, b_id, c_id)`. Making all three columns the PK would mistakenly allow the same `(A, B)` pair to associate with multiple `C`s.
- **Go Deeper:** Always derive the primary key of an N-ary relationship table from functional dependencies / cardinality constraints rather than blindly including all $N$ foreign keys.
- **Likely Follow-Up:** *What if `A`, `B`, `C` are all `M:N:P`?* Then `(a_id, b_id, c_id)` is the primary key.
- **Common Trap:** Automatically making all three FKs the PK regardless of cardinality.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** Map the following ER elements into relational tables with PKs and FKs:
- `USER(user_id, email)`
- `ORDER(order_id, created_at)`
- `PRODUCT(prod_id, name, price)`
- `Places(USER, ORDER)` = `1:N` (Total on `ORDER`)
- `Contains(ORDER, PRODUCT)` = `M:N` with `qty`

**Solution:**
1. `users(user_id PK, email UNIQUE)`
2. `orders(order_id PK, user_id NOT NULL FK -> users, created_at)`
3. `products(prod_id PK, name, price)`
4. `order_items(order_id FK -> orders, prod_id FK -> products, qty, PK(order_id, prod_id))`

## 14. Further Reading
- [Elmasri & Navathe — *Fundamentals of Database Systems* (Ch. 9: Relational Database Design by ER- and EER-to-Relational Mapping)](https://www.pearson.com/)
- [PostgreSQL Documentation — Constraints (PK, FK, UNIQUE)](https://www.postgresql.org/docs/current/ddl-constraints.html)

---
**Navigation:** [Previous: Entity-Relationship (ER) Model](./00-er-model.md) | [Module Index](./README.md) | [Next: Extended ER (Specialisation, Generalisation & Aggregation)](./02-extended-er-specialisation-generalisation-aggregation.md)
