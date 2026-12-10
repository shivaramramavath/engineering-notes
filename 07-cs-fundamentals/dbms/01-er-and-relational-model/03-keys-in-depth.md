# Keys in Depth (Super, Candidate, Primary, Alternate, Foreign, Composite, Surrogate)

> **Summary:** Keys are minimal or non-minimal attribute sets that uniquely identify tuples within a relation or enforce referential links across relations, forming the structural backbone of relational integrity and indexing.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [ER Model](./00-er-model.md), [ER-to-Relational Mapping](./01-er-to-relational-mapping.md) |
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
In the relational model, a **key** is a single attribute or a combination of attributes used to uniquely identify rows (tuples) in a table (relation) or to establish a relationship between two tables. Because a mathematical relation is a *set* of tuples, no two tuples can be identical; keys formalize which attribute subsets guarantee that uniqueness and how tables reference one another.

## 2. Why It Exists
Without keys, a database cannot reliably distinguish between two employees named "Aarav Sharma", prevent duplicate account creation, or guarantee that an `orders.customer_id` value actually points to an existing customer. Keys provide:
- **Entity identification:** Addressable, unambiguous row lookup.
- **Data integrity:** Enforcement of uniqueness and valid cross-table references.
- **Query performance:** Database engines automatically back `PRIMARY KEY` and `UNIQUE` constraints with indexes (typically B+ trees) for $O(\log N)$ lookups.

## 3. Intuition & Analogy
Think of a university student registry:
- **Super Key:** `{StudentID}`, `{StudentID, Name}`, `{Email}`, `{Email, Phone}` — any combination of details that uniquely pins down one student, even if it carries extra baggage like `Name`.
- **Candidate Key:** `{StudentID}` and `{Email}` and `{NationalID}` — the *minimal* unique identifiers with zero redundant attributes.
- **Primary Key:** `{StudentID}` — the one candidate key the registrar prints on ID cards and uses everywhere.
- **Alternate Key:** `{Email}` and `{NationalID}` — the runner-up candidate keys that are still unique (`UNIQUE` constraint) but not chosen as the primary key.
- **Composite Key:** `{CourseCode, Semester, Section}` in an `Enrollments` table — no single column suffices, so multiple columns together form the key.
- **Surrogate Key:** An auto-generated `student_id = 1042` with no business meaning, used instead of a mutable natural key like `Email`.
- **Foreign Key:** `Enrollments.student_id` pointing back to `Students.student_id` — like a library slip referencing a valid student card number.

## 4. How It Works
Keys form a strict subset hierarchy for uniqueness within a single relation, while Foreign Keys bridge two relations:

```mermaid
flowchart TD
    SK["Super Keys (all unique attribute sets)"] --> CK["Candidate Keys (minimal Super Keys)"]
    CK --> PK["Primary Key (chosen 1 per table, NOT NULL + UNIQUE)"]
    CK --> AK["Alternate Keys (remaining Candidate Keys, UNIQUE)"]
    PK -. "referenced by" .-> FK["Foreign Key (in child table, allows NULL/duplicates unless constrained)"]
    PK --- COMP["Composite Key (multi-attribute key)"]
    PK --- SURR["Surrogate Key (system-generated, e.g., BIGINT/UUID)"]
```

Formally, for a relation schema $R(A_1, A_2, \dots, A_n)$:
1. **Super Key ($S \subseteq R$):** $S^+ = R$ (the attribute closure of $S$ determines all attributes of $R$). No two distinct tuples $t_1, t_2$ can have $t_1[S] = t_2[S]$.
2. **Candidate Key ($K \subseteq R$):** $K$ is a super key AND no proper subset $K' \subset K$ is a super key (irreducibility/minimality).
3. **Primary Key ($PK$):** One designated candidate key; must satisfy `UNIQUE` and `NOT NULL` (entity integrity).
4. **Alternate Key ($AK$):** Any candidate key $\in CK \setminus \{PK\}$.
5. **Foreign Key ($FK$):** An attribute set in child relation $R_1$ whose non-null values must match existing values of a candidate key (usually the $PK$) in parent relation $R_2$.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Super Key** | Any set of attributes that uniquely identifies every tuple in a relation (may contain redundant attributes). |
| **Candidate Key** | A minimal super key; removing any attribute from it destroys the uniqueness property. |
| **Primary Key** | The single candidate key selected as the main row identifier; cannot contain `NULL`. |
| **Alternate Key** | Any candidate key not selected as the primary key (enforced via `UNIQUE`). |
| **Composite Key** | A key (super, candidate, primary, or foreign) composed of two or more attributes. |
| **Natural Key** | A key formed from attributes with real-world business meaning (e.g., ISBN, SSN, email). |
| **Surrogate Key** | An artificial, system-generated identifier (e.g., `BIGSERIAL`, `UUID`) with no business meaning. |
| **Foreign Key** | An attribute (or set) in one table referencing a `PRIMARY KEY` or `UNIQUE` key in another (or same) table. |
| **Prime Attribute** | An attribute that belongs to *at least one* candidate key of the relation. |

## 6. Worked Example / Numerical
Consider relation `R(A, B, C, D)` with functional dependencies:
$$F = \{ A \to B,\; BC \to D,\; D \to A \}$$

**Step 1: Classify attributes.**
- Left-hand side only / never on RHS: `C` never appears on the RHS of any FD, so `C` **must** be in every candidate key.
- Let's compute closures starting with `C`:
  - $\{C\}^+ = \{C\}$ (not all attributes).
  - $\{A, C\}^+ = \{A, C, B, D\} = R$ (since $A \to B$ and $BC \to D$). Thus `AC` is a **Candidate Key**.
  - $\{B, C\}^+ = \{B, C, D, A\} = R$ (since $BC \to D$ and $D \to A$). Thus `BC` is a **Candidate Key**.
  - $\{D, C\}^+ = \{D, C, A, B\} = R$ (since $D \to A$ and $A \to B$). Thus `DC` is a **Candidate Key**.

**Step 2: Count Super Keys.**
Any superset of `AC`, `BC`, or `DC` in $\{A, B, C, D\}$ is a super key. Since `C` must be present, let's list all subsets containing `C` (total $2^3 = 8$ subsets of $\{A,B,D\}$ paired with `C`):
- Size 1: `{C}` (not a super key)
- Size 2: `{AC}`, `{BC}`, `{DC}` (all 3 are candidate keys & super keys)
- Size 3: `{ABC}`, `{ACD}`, `{BCD}` (all 3 are super keys)
- Size 4: `{ABCD}` (super key)

Total **Candidate Keys** = 3 (`AC`, `BC`, `DC` — all are **Composite Keys**).
Total **Super Keys** = 7.
If we choose `AC` as the **Primary Key**, then `BC` and `DC` are **Alternate Keys**.
**Prime attributes** = $\{A, B, C, D\}$ (all attributes belong to at least one candidate key).

## 7. Advantages, Disadvantages & Trade-Offs
| Design Choice | Advantages | Disadvantages | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Natural Key** | Self-documenting; avoids extra column and index; prevents business-level duplicates natively | Business values can change (e.g., user changes email), cascading updates across FKs; often wide strings (slower joins/indexes) | Good for immutable, compact codes (e.g., ISO country codes `IN`, `US`) |
| **Surrogate Key (`INT`/`BIGINT`)** | Immutable, compact (4–8 bytes), fast B+ tree joins, sequential inserts minimize page splits | Requires an extra `UNIQUE` index on natural key if business uniqueness is needed; reveals insertion rate/count if exposed externally | Default choice for most OLTP entity tables |
| **Surrogate Key (`UUIDv4` vs `UUIDv7`)** | Globally unique across shards without central coordination | `UUIDv4` (random) causes B+ tree index fragmentation and poor buffer-pool locality; 16 bytes wide | Use time-ordered `UUIDv7` or `ULID` in distributed systems to preserve index locality |
| **Composite Primary Key** | Naturally models M:N junction tables (`(student_id, course_id)`) without an artificial ID | Every child table referencing it must carry all composite columns as FKs | Great for pure junction/weak-entity tables; avoid if the table has many children |

## 8. Comparison Table
| Key Type | Uniqueness | Allows `NULL`? | Max per Table | Purpose |
| :--- | :---: | :---: | :---: | :--- |
| **Super Key** | Yes | Depends (if minimal PK, No) | Up to $2^n - 1$ | Theoretical superset of unique identifiers |
| **Candidate Key** | Yes (minimal) | Optional (unless PK) | $\ge 1$ | Minimal unique row identifiers |
| **Primary Key** | Yes (minimal) | **No** | **1** | Canonical row identifier & entity integrity |
| **Alternate Key** | Yes (minimal) | Yes (SQL allows `NULL` in `UNIQUE`) | $0$ or more | Secondary unique identifiers |
| **Foreign Key** | **No** (duplicates allowed) | **Yes** (unless `NOT NULL`) | $0$ or more | Referential integrity to parent table |
| **Composite Key** | Yes (combined) | No (if PK) | Depends on role | Multi-column identification |
| **Surrogate Key** | Yes | No (if PK) | Typically 1 | System-generated immutable ID |

## 9. Real-World Usage
- **PostgreSQL & MySQL InnoDB:** Declaring `PRIMARY KEY` automatically creates a `UNIQUE` index (`NOT NULL` enforced). In MySQL InnoDB, the **Primary Key *is* the clustered index**—table rows are physically stored in the B+ tree leaf pages ordered by the primary key. If no PK is defined, InnoDB picks the first `UNIQUE NOT NULL` index or creates a hidden 6-byte `ROW_ID`.
- **PostgreSQL Heap + Indexes:** PostgreSQL stores rows in an unordered heap and creates a separate B+ tree index for the `PRIMARY KEY` and each `UNIQUE` constraint.
- **SQL `NULL` in `UNIQUE` Constraints:** Both PostgreSQL and MySQL allow multiple `NULL` values in a `UNIQUE` (alternate key) column because `NULL != NULL` in SQL's three-valued logic (PostgreSQL 15+ adds `UNIQUE NULLS NOT DISTINCT` to treat `NULL`s as equal if desired).

## 10. Common Misconceptions
1. **"Every candidate key is a primary key."** — False. A table can have multiple candidate keys, but only **one** is designated as the primary key; the rest become alternate keys.
2. **"A foreign key must always reference a primary key."** — False. In SQL, a foreign key can reference *any* `PRIMARY KEY` or `UNIQUE` key (candidate/alternate key) in the parent table.
3. **"A foreign key cannot be `NULL` or contain duplicates."** — False. A foreign key in a child table allows duplicates (1:N relationship, e.g., many orders per customer) and allows `NULL` (optional relationship, e.g., an employee with `manager_id = NULL`).
4. **"A composite primary key allows `NULL` in one of its columns."** — False. Entity integrity forbids `NULL` in *any* part of a primary key.

## 11. Quick Revision
- **Super Key:** Any attribute set that uniquely identifies a tuple (may have extra attributes).
- **Candidate Key:** Minimal super key (no proper subset is a super key).
- **Primary Key:** The 1 chosen candidate key (`UNIQUE` + `NOT NULL`).
- **Alternate Key:** Unchosen candidate keys (`UNIQUE`).
- **Composite Key:** A key with $\ge 2$ attributes.
- **Surrogate vs Natural:** Surrogate is system-generated & immutable (`BIGINT`/`UUIDv7`); natural has business meaning.
- **Foreign Key:** Child attribute(s) referencing a parent `PRIMARY KEY` or `UNIQUE` key; enforces referential integrity.
- **1-Minute Spoken Interview Answer:** "A super key is any set of attributes that uniquely identifies a row, and a candidate key is a minimal super key with no redundant attributes. From the candidate keys, we pick one as the primary key—which must be unique and non-null—while the remaining candidate keys become alternate keys. A composite key simply means any of these keys spans multiple columns, and a surrogate key is an artificial, immutable ID like an auto-incrementing integer or UUID used instead of a mutable business attribute. Finally, a foreign key is a column or set of columns in a child table that references a primary or unique key in a parent table to enforce referential integrity."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a Super Key and a Candidate Key?</summary>

- **Concise Answer (2–5 sentences):** A super key is any set of attributes that uniquely identifies every row in a table, even if it includes unnecessary extra attributes. A candidate key is a *minimal* super key—meaning if you remove any single attribute from it, it no longer guarantees uniqueness. Therefore, every candidate key is a super key, but not every super key is a candidate key.
- **Go Deeper:** In `Users(user_id, email, name)`, `{user_id}`, `{email}`, `{user_id, name}`, and `{user_id, email, name}` are all super keys. Only `{user_id}` and `{email}` are candidate keys because `{user_id, name}` still works if you drop `name`.
- **Likely Follow-Up:** How many super keys exist if a table has $n$ attributes and a single-attribute candidate key $A$? *Answer:* $2^{n-1}$ (every subset containing $A$).
- **Common Trap:** Saying "a candidate key is a subset of a primary key." It's the other way around: the primary key is chosen *from* the set of candidate keys.
</details>

<details>
<summary>2. [Basic] Can a table have multiple Primary Keys or multiple Unique Keys?</summary>

- **Concise Answer (2–5 sentences):** A table can have at most **one** `PRIMARY KEY` (though that single primary key can be composite, spanning multiple columns). However, a table can have **multiple** `UNIQUE` constraints (alternate keys).
- **Go Deeper:** In SQL, `PRIMARY KEY (col1, col2)` defines *one* composite primary key, not two separate primary keys. Meanwhile, `email VARCHAR UNIQUE` and `ssn VARCHAR UNIQUE` create two separate alternate keys.
- **Likely Follow-Up:** Does `UNIQUE` allow `NULL`? *Answer:* Yes, in standard SQL, PostgreSQL, and MySQL, `UNIQUE` allows multiple `NULL`s (unless `NOT NULL` or PostgreSQL's `UNIQUE NULLS NOT DISTINCT` is specified).
- **Common Trap:** Confusing a composite primary key `(a, b)` with "two primary keys."
</details>

<details>
<summary>3. [Basic] What is a Foreign Key, and can it be NULL or duplicate?</summary>

- **Concise Answer (2–5 sentences):** A foreign key is a column (or set of columns) in a child table whose non-null values must match an existing `PRIMARY KEY` or `UNIQUE` key value in a parent table. Yes, a foreign key can contain duplicates (modeling a one-to-many relationship) and can be `NULL` (modeling an optional relationship) unless explicitly constrained with `UNIQUE` or `NOT NULL`.
- **Go Deeper:** Adding `UNIQUE` to a foreign key turns a 1:N relationship into a 1:1 relationship. Adding `NOT NULL` turns a partial participation into total participation.
- **Likely Follow-Up:** Can a foreign key reference a table's own primary key? *Answer:* Yes, that's a self-referencing foreign key (e.g., `employees.manager_id -> employees.employee_id`).
- **Common Trap:** Claiming foreign keys must always be unique or non-null.
</details>

<details>
<summary>4. [Intermediate] Surrogate Key vs Natural Key — which should you choose and why?</summary>

- **Concise Answer (2–5 sentences):** Surrogate keys (`BIGINT` identity/serial or `UUIDv7`) are preferred in most OLTP tables because they are immutable, compact, and never change when business rules shift. Natural keys are useful for small, truly immutable reference tables (like ISO country codes) or when you want to avoid an extra index lookup.
- **Go Deeper:** If you use `email` as a primary key and 10 child tables reference it via foreign keys, changing a user's email requires cascading updates across 10 tables and bloats every child index with wide strings. With a surrogate `user_id`, only the `users` row changes; `email` still gets a `UNIQUE` constraint to enforce business uniqueness.
- **Likely Follow-Up:** What is the downside of using a random `UUIDv4` as a surrogate primary key in MySQL InnoDB? *Answer:* InnoDB clusters rows by PK; random UUIDv4 inserts land in random B+ tree pages, causing frequent page splits, fragmentation, and poor buffer-pool hit rates. Time-ordered `UUIDv7` solves this.
- **Common Trap:** Thinking surrogate keys eliminate the need for `UNIQUE` constraints on natural attributes—without a `UNIQUE` constraint on `email`, duplicate users can still be inserted!
</details>

<details>
<summary>5. [Intermediate] What is a Composite Key, and when is it appropriate vs harmful?</summary>

- **Concise Answer (2–5 sentences):** A composite key is any key made up of two or more attributes. It is ideal for M:N junction tables (e.g., `(student_id, course_id)` in `enrollments`) and weak-entity tables where the parent key plus a partial key naturally identify the row. It becomes cumbersome when the table itself is referenced by many child tables, forcing every child to carry all composite columns.
- **Go Deeper:** In `order_items(order_id, product_id)`, `(order_id, product_id)` as a composite PK prevents adding the same product twice as separate rows and clusters all items of an order together in InnoDB.
- **Likely Follow-Up:** Can part of a composite primary key be `NULL`? *Answer:* No—entity integrity requires every column of a primary key to be `NOT NULL`.
- **Common Trap:** Creating a surrogate `id` on an M:N junction table and forgetting to add `UNIQUE(student_id, course_id)`, which accidentally allows duplicate enrollments.
</details>

<details>
<summary>6. [Intermediate] Does a Foreign Key automatically create an index in PostgreSQL and MySQL?</summary>

- **Concise Answer (2–5 sentences):** In **MySQL InnoDB**, declaring a `FOREIGN KEY` automatically creates an index on the referencing columns (if one doesn't already exist). In **PostgreSQL**, a `FOREIGN KEY` does **not** automatically create an index on the child table—you must create it manually.
- **Go Deeper:** Without an index on the child's foreign key column in PostgreSQL, deleting or updating a parent row triggers a full sequential scan of the child table to check referential integrity, causing severe locking and latency spikes.
- **Likely Follow-Up:** Does the *parent* referenced column need an index? *Answer:* Yes, both PostgreSQL and MySQL require the referenced column(s) in the parent table to have a `PRIMARY KEY` or `UNIQUE` constraint (which always has an index).
- **Common Trap:** Assuming all RDBMS engines auto-index foreign key columns on the child table.
</details>

<details>
<summary>7. [Advanced] How do you find all Candidate Keys given a set of Functional Dependencies?</summary>

- **Concise Answer (2–5 sentences):** Classify attributes into those that never appear on the RHS of any FD (essential attributes that *must* be in every candidate key), those only on the RHS (never in any candidate key unless trivial), and those on both sides. Start with the essential set, compute its attribute closure ($X^+$), and if it doesn't cover all attributes, systematically add attributes from the "both-sides" group while checking minimality.
- **Go Deeper:** Once a minimal set $K$ has $K^+ = R$, no superset of $K$ can be a candidate key (only super keys). This pruning avoids checking all $2^n$ subsets.
- **Likely Follow-Up:** What if *no* attribute is missing from the RHS? *Answer:* Then the essential set is empty, and you test single attributes, then pairs, etc., using FD closures.
- **Common Trap:** Stopping after finding *one* candidate key—a relation can have many candidate keys, and missing one can cause you to misclassify a prime attribute during 3NF/BCNF normalization.
</details>

<details>
<summary>8. [Advanced] Why does SQL allow multiple `NULL`s in a `UNIQUE` (alternate key) column, and how can you prevent it?</summary>

- **Concise Answer (2–5 sentences):** Under SQL's three-valued logic, `NULL = NULL` evaluates to `UNKNOWN`, not `TRUE`, so two `NULL` rows are not considered duplicates by standard `UNIQUE` constraints. To allow at most one `NULL` (or none), you add `NOT NULL`, use a partial unique index (`WHERE col IS NOT NULL` doesn't allow multiple nulls—Wait: to allow *zero* nulls use `NOT NULL`; to allow *at most one* `NULL`, PostgreSQL 15+ supports `UNIQUE NULLS NOT DISTINCT`).
- **Go Deeper:** A partial unique index `CREATE UNIQUE INDEX ... ON t(col) WHERE col IS NOT NULL` enforces uniqueness only for non-null values (which standard `UNIQUE` already does, but with smaller index size). To treat `NULL`s as equal so only one `NULL` can exist, PostgreSQL 15+ introduced `UNIQUE NULLS NOT DISTINCT`.
- **Likely Follow-Up:** What happens in a composite `UNIQUE(a, b)` if `a = 1` and `b = NULL` twice? *Answer:* Standard SQL allows both `(1, NULL)` rows because `NULL` makes the tuple comparison `UNKNOWN`; `NULLS NOT DISTINCT` rejects the second `(1, NULL)`.
- **Common Trap:** Assuming `UNIQUE` means "at most one `NULL` is allowed."
</details>

## 13. Practice Problems with Solutions
**Problem 1:** Given $R(A, B, C, D, E)$ and $F = \{A \to B,\; BC \to D,\; D \to E,\; E \to A\}$, find all candidate keys.
- **Solution:**
  - `C` never appears on the RHS, so `C` is in every candidate key.
  - $\{C\}^+ = \{C\}$.
  - Try `AC`: $\{AC\}^+ = \{A, C, B, D, E\} = R$ ($A \to B$, $BC \to D$, $D \to E$). So `AC` is a candidate key.
  - Try `EC`: $\{EC\}^+ = \{E, C, A, B, D\} = R$ ($E \to A$, etc.). So `EC` is a candidate key.
  - Try `DC`: $\{DC\}^+ = \{D, C, E, A, B\} = R$ ($D \to E \to A$, etc.). So `DC` is a candidate key.
  - Try `BC`: $\{BC\}^+ = \{B, C, D, E, A\} = R$ ($BC \to D \to E \to A$). So `BC` is a candidate key.
  - **Candidate Keys:** `AC`, `BC`, `DC`, `EC` (4 candidate keys).

**Problem 2:** Design keys for a table `FlightBookings(booking_ref, passenger_id, flight_id, seat_no, booked_at)` where a passenger can book a flight once, and a seat on a flight can only be occupied once.
- **Solution:**
  - **Surrogate Primary Key:** `booking_id` (or `booking_ref` if immutable and compact).
  - **Alternate Keys (`UNIQUE`):** `(flight_id, seat_no)` and `(flight_id, passenger_id)`.
  - **Foreign Keys:** `passenger_id -> Passengers(passenger_id)`, `flight_id -> Flights(flight_id)`.

## 14. Further Reading
- [PostgreSQL Documentation: Constraints (Primary, Unique, Foreign Keys)](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [MySQL 8.4 Reference Manual: PRIMARY KEY and FOREIGN KEY Constraints](https://dev.mysql.com/doc/refman/8.4/en/constraints.html)

---
**Navigation:** [Previous: Extended ER (EER)](./02-extended-er-specialisation-generalisation-aggregation.md) | [Module Index](./README.md) | [Next: Integrity Constraints](./04-integrity-constraints.md)
