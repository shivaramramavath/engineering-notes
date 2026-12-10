# Extended ER (EER): Specialisation, Generalisation & Aggregation

> **Summary:** The Extended Entity-Relationship (EER) model adds OOP-style inheritance hierarchies—Specialisation (top-down), Generalisation (bottom-up), Disjoint/Overlapping and Total/Partial constraints—plus Aggregation for modelling relationships-of-relationships.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [ER-to-Relational Mapping](./01-er-to-relational-mapping.md) |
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
The **Extended Entity-Relationship (EER)** model enriches basic ER diagrams with three semantic abstractions:
1. **Specialisation (Top-Down):** Splitting a superclass entity into specialised subclasses based on distinguishing attributes or relationships (e.g., `Employee` → `Engineer`, `Manager`, `Technician`).
2. **Generalisation (Bottom-Up):** Combining distinct entities that share common attributes into a generalised superclass (e.g., `Car` and `Truck` → `Vehicle`).
3. **Aggregation:** Treating a relationship set (and its participating entities) as a higher-level abstract entity so it can participate in *another* relationship without redundant ternary links.

## 2. Why It Exists
Basic ER diagrams struggle with subtype hierarchies: putting `wing_span`, `license_plate`, and `hull_length` all on `Vehicle` produces `NULL`-filled columns, while creating unrelated tables duplicates `vehicle_id`, `price`, and `owner_id`. EER models subtype inheritance cleanly and gives designers four concrete strategies to map inheritance into SQL tables.

## 3. Intuition & Analogy
- **Specialisation (Top-Down):** Starting with a general "Account" form and branching into "Savings Account" (`interest_rate`) vs "Checking Account" (`overdraft_limit`).
- **Generalisation (Bottom-Up):** Noticing "Student" and "Faculty" forms both ask for `id`, `name`, and `email`, and factoring out a shared "Person" superclass.
- **Aggregation:** Wrapping a `Project + Employee (Works_On)` team assignment in a dashed box so a `Manager` can *supervise* the entire assignment rather than supervising `Employee` and `Project` separately.

## 4. How It Works
```mermaid
flowchart TD
    V["Vehicle (vehicle_id, price)"] -->|"d / Total"| Sub{"Disjoint & Total"}
    Sub --> Car["Car (num_doors)"]
    Sub --> Truck["Truck (payload_tons)"]
```

Every superclass/subclass hierarchy has two orthogonal constraints:
1. **Disjointness Constraint:**
   - **Disjoint (`d`):** An entity can belong to *at most one* subclass (e.g., `Account` is either `Savings` or `Checking`, never both).
   - **Overlapping (`o`):** An entity can belong to *multiple* subclasses simultaneously (e.g., `Person` can be both `Student` and `Employee`).
2. **Completeness (Participation) Constraint:**
   - **Total (double line):** Every superclass instance *must* belong to at least one subclass.
   - **Partial (single line):** A superclass instance may belong to *no* subclass (e.g., an `Employee` who is neither `Engineer` nor `Manager`).

**4 EER-to-Relational Mapping Strategies (for Superclass `S` + Subclasses `C1, C2`):**
- **Option A (Class Table Inheritance / Separate Tables for `S`, `C1`, `C2`):** `S(pk, shared_attrs)`, `C1(pk FK->S, c1_attrs)`, `C2(pk FK->S, c2_attrs)`. Works for *any* (Disjoint/Overlapping, Total/Partial).
- **Option B (Concrete Table Inheritance / Subclass Tables Only):** `C1(pk, shared_attrs, c1_attrs)`, `C2(pk, shared_attrs, c2_attrs)`. Valid *only* when **Disjoint + Total** (otherwise shared data duplicates or orphan instances are lost).
- **Option C (Single Table Inheritance / One Table with Type Discriminator):** `S(pk, shared_attrs, type_flag, c1_attrs, c2_attrs)`. Best for **Disjoint** with few subclass-specific attributes.
- **Option D (Single Table with Boolean Flags):** `S(pk, shared_attrs, is_c1, c1_attrs, is_c2, c2_attrs)`. Works for **Overlapping** hierarchies, at the cost of `NULL`s.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Superclass / Subclass** | Parent entity holding shared attributes vs child entity inheriting them + adding specific attributes. |
| **Attribute Inheritance** | Subclasses automatically inherit all attributes and relationships of their superclass. |
| **Specialisation** | Top-down refinement of one superclass into specialised subclasses. |
| **Generalisation** | Bottom-up synthesis of common attributes from multiple entities into a superclass. |
| **Disjoint (`d`) vs Overlapping (`o`)** | Whether subclasses are mutually exclusive (`d`) or an entity can belong to several (`o`). |
| **Total vs Partial Completeness** | Whether every superclass entity must belong to at least one subclass (`Total`) or not (`Partial`). |
| **Aggregation** | Abstraction treating a relationship set and its entities as a single higher-level entity. |

## 6. Worked Example / Numerical
Consider `Payment(payment_id, amount, created_at)` with subclasses `CardPayment(last4, brand)` and `BankTransfer(iban, bank_code)` (**Disjoint + Total**), storing **1,000,000** payments (`700k` Card, `300k` Bank):
- **Option A (Class Table Inheritance — 3 tables):**
  - `payments`: `1,000,000` rows.
  - `card_payments`: `700,000` rows.
  - `bank_transfers`: `300,000` rows.
  - **0 `NULL`s**, clean FKs, but reading all payment details requires a `LEFT JOIN` across 3 tables.
- **Option C (Single Table Inheritance — 1 table):**
  - `payments`: `1,000,000` rows with `type` (`'CARD'`/`'BANK'`), `last4`, `brand`, `iban`, `bank_code`.
  - Every `CardPayment` row has `2` `NULL` columns (`iban`, `bank_code`); every `BankTransfer` row has `2` `NULL` columns (`last4`, `brand`).
  - **0 joins** on read, and `CHECK` constraints enforce `type = 'CARD' -> last4 IS NOT NULL`.

## 7. Advantages, Disadvantages & Trade-Offs
- **Option A (Table per Class):** Zero `NULL`s, clean normalisation, supports overlapping/partial; requires `JOIN`s to reconstruct full subclass rows.
- **Option B (Table per Subclass):** No joins when querying one specific subclass; breaks foreign-key references to the superclass (no single parent table!) and fails if overlapping.
- **Option C/D (Single Table Inheritance):** Fastest queries (zero joins); accumulates `NULL`s if subclasses have many distinct columns, and `NOT NULL` column constraints cannot be applied directly without `CHECK` clauses.

## 8. Comparison Table
| Mapping Strategy | Works for Overlapping? | Works for Partial? | `NULL` Waste | Read Joins | FK to Superclass? |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **A: Table per Class (`S`, `C1`, `C2`)** | Yes | Yes | None | 1+ `JOIN` | Yes (`S`) |
| **B: Table per Subclass (`C1`, `C2`)** | No (duplicates) | No (loses rows) | None | 0 (per subtype) | No (needs `UNION`) |
| **C: Single Table + Type Flag** | No (only Disjoint) | Yes | Medium–High | 0 | Yes (`S`) |
| **D: Single Table + Bool Flags** | Yes | Yes | Medium–High | 0 | Yes (`S`) |

## 9. Real-World Usage
- **ORMs (Django, Rails, Hibernate, SQLAlchemy):** Explicitly implement Option A (`Joined Table Inheritance`), Option B (`Concrete Table Inheritance`), and Option C (`Single Table Inheritance` / STI).
- **Fintech & Polymorphic Entities:** Payment methods (`Card`, `ACH`, `Wallet`), notifications (`Email`, `SMS`, `Push`), and user accounts (`Individual`, `Business`) almost always use **Option A** (when subtypes are complex) or **Option C** (when subtypes are small).

## 10. Common Misconceptions
- **"Specialisation and Generalisation map differently to SQL."** — They represent the exact same superclass/subclass hierarchy—the difference is purely the *design direction* (top-down vs bottom-up)!
- **"Table-per-Subclass (Option B) is always cleanest."** — Option B has a major SQL flaw: you cannot easily create a `FOREIGN KEY` pointing to "any `Vehicle`" because there is no `vehicles` table!
- **"Aggregation is the same as Composition in OOP."** — In EER, Aggregation specifically means wrapping a *relationship set* so it can participate in another relationship; in OOP, aggregation means a "has-a" object reference.

## 11. Quick Revision
- **Specialisation** = top-down (`Employee` → `Engineer/Manager`); **Generalisation** = bottom-up (`Car/Truck` → `Vehicle`).
- Hierarchy constraints: **Disjoint (`d`) vs Overlapping (`o`)** and **Total vs Partial**.
- **4 SQL Mapping Options:** (A) Table per class, (B) Table per subclass (Disjoint+Total only), (C) Single table + type column (Disjoint), (D) Single table + boolean flags (Overlapping).
- **Aggregation** treats a relationship-plus-entities as an abstract entity so another relationship can link to it (mapped as a table with a FK to the inner relationship's composite PK).
- **1-Minute Spoken Interview Answer:** "Extended ER adds inheritance hierarchies and aggregation to basic ER. Specialisation splits a superclass top-down into subclasses, while generalisation merges common entities bottom-up—both governed by Disjoint vs Overlapping and Total vs Partial constraints. When mapping to SQL, we choose between Table-per-Class (cleanest normalisation, supports overlapping, needs joins), Single-Table Inheritance with a type discriminator (fast reads, some `NULL`s), or Table-per-Subclass (only valid for disjoint total hierarchies and lacks a single parent table for foreign keys). Aggregation lets a relationship itself participate in another relationship."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] What is the difference between Specialisation and Generalisation in EER?</summary>

- **Concise Answer (2–5 sentences):** Specialisation is a top-down process of dividing a general entity (e.g., `Account`) into specialised subclasses (`Savings`, `Checking`) based on distinguishing traits. Generalisation is a bottom-up process of factoring shared attributes from existing entities (`Car`, `Truck`) into a common superclass (`Vehicle`).
- **Go Deeper:** In the resulting EER diagram and relational mapping, both produce an identical superclass-subclass hierarchy; the distinction is strictly the direction of design thinking.
- **Likely Follow-Up:** *What do subclasses inherit from their superclass?* All attributes and all relationships of the superclass.
- **Common Trap:** Claiming Specialisation and Generalisation produce different SQL table structures.
</details>

<details>
<summary>2. [Basic] Explain Disjoint vs Overlapping and Total vs Partial constraints.</summary>

- **Concise Answer (2–5 sentences):** Disjoint (`d`) means an entity can belong to at most one subclass, whereas Overlapping (`o`) allows membership in multiple subclasses simultaneously. Total means every superclass entity must belong to at least one subclass, whereas Partial allows entities in the superclass that belong to no subclass.
- **Go Deeper:** Example: `Person -> {Student, Employee}` is **Overlapping & Partial** (a person can be both a student and an employee, or neither). `Account -> {Savings, Checking}` is **Disjoint & Total**.
- **Likely Follow-Up:** *Which combination allows dropping the superclass table (Option B)?* Only **Disjoint + Total**.
- **Common Trap:** Confusing Disjoint/Overlapping (how many subclasses) with Total/Partial (whether at least one subclass is mandatory).
</details>

<details>
<summary>3. [Intermediate] Compare Single Table Inheritance (Option C) vs Class Table Inheritance (Option A).</summary>

- **Concise Answer (2–5 sentences):** Single Table Inheritance stores the superclass and all subclasses in one table with a `type` discriminator column, giving fast zero-join reads at the cost of `NULL` columns for inapplicable subtype fields. Class Table Inheritance creates one base table plus one table per subclass sharing the same PK, avoiding `NULL`s and supporting overlapping subtypes, at the cost of joins on read.
- **Go Deeper:** Single Table Inheritance is ideal when subclasses differ by only 1–3 attributes; Class Table Inheritance is better when subclasses have many distinct attributes or distinct foreign keys.
- **Likely Follow-Up:** *How do you prevent a `Savings` row in Single Table Inheritance from having an `overdraft_limit`?* With a table-level `CHECK` constraint: `CHECK (type <> 'SAVINGS' OR overdraft_limit IS NULL)`.
- **Common Trap:** Using Single Table Inheritance with a single `type` column for an *Overlapping* hierarchy.
</details>

<details>
<summary>4. [Intermediate] Why is Table-per-Subclass (Option B) problematic when another table needs a Foreign Key to the superclass?</summary>

- **Concise Answer (2–5 sentences):** In Option B, there is no unified superclass table (`vehicles`), only separate `cars` and `trucks` tables. Because SQL `FOREIGN KEY` constraints can only reference a single target table, another table like `insurance_policies` cannot enforce a single FK to "any vehicle."
- **Go Deeper:** Workarounds like polymorphic `(owner_type, owner_id)` columns lose native database `FOREIGN KEY` referential integrity. Option A (`vehicles` base table) solves this cleanly because `insurance_policies.vehicle_id` simply references `vehicles(vehicle_id)`.
- **Likely Follow-Up:** *When is Option B acceptable?* When subclasses are queried independently and no external table needs a polymorphic FK to the superclass.
- **Common Trap:** Using polymorphic `(entity_type, entity_id)` columns without realising you just gave up DBMS-enforced foreign keys.
</details>

<details>
<summary>5. [Intermediate] What is Aggregation in EER, and when do you use it?</summary>

- **Concise Answer (2–5 sentences):** Aggregation treats a relationship set along with its participating entities as a single higher-level abstract entity so it can participate in another relationship. For example, `Employee` `Works_On` `Project` is aggregated so a `Manager` can `Monitor` that specific `(Employee, Project)` assignment.
- **Go Deeper:** Without aggregation, you would have to draw a redundant ternary relationship or lose the constraint that a manager only monitors existing `(Employee, Project)` assignments.
- **Likely Follow-Up:** *How do you map Aggregation to relational tables?* Map the inner relationship `works_on(emp_id, proj_id)` first, then create `monitors(emp_id, proj_id, manager_id)` with a composite foreign key `(emp_id, proj_id)` referencing `works_on(emp_id, proj_id)`.
- **Common Trap:** Confusing EER Aggregation with SQL aggregate functions (`SUM`, `COUNT`, `AVG`).
</details>

<details>
<summary>6. [Intermediate] How do you map an Overlapping + Partial hierarchy cleanly without `NULL`s?</summary>

- **Concise Answer (2–5 sentences):** Use Option A (Class Table Inheritance): create the superclass table `persons(person_id PK, name)` and separate subclass tables `students(person_id PK/FK, major)` and `employees(person_id PK/FK, salary)`. A person who is both has rows in both subclass tables; a person who is neither has a row only in `persons`.
- **Go Deeper:** Notice how the exact same `person_id` serves as both the `PRIMARY KEY` and `FOREIGN KEY` in each subclass table (a `1:0..1` inheritance link).
- **Likely Follow-Up:** *How do you query all `Person`s with their optional roles?* `SELECT ... FROM persons LEFT JOIN students USING (person_id) LEFT JOIN employees USING (person_id)`.
- **Common Trap:** Thinking a subclass table needs its own auto-increment ID separate from `person_id`.
</details>

<details>
<summary>7. [Advanced] In Single Table Inheritance, how do you enforce Disjoint + Total constraints in PostgreSQL/SQL?</summary>

- **Concise Answer (2–5 sentences):** Add a `type VARCHAR(20) NOT NULL CHECK (type IN ('SAVINGS', 'CHECKING'))` column—this guarantees Disjoint (one value per row) and Total (cannot be `NULL` or outside the enum). Then add `CHECK` constraints tying each subclass's mandatory columns to its `type` value.
- **Go Deeper:** For example: `CHECK ((type = 'SAVINGS' AND interest_rate IS NOT NULL AND overdraft_limit IS NULL) OR (type = 'CHECKING' AND overdraft_limit IS NOT NULL AND interest_rate IS NULL))`.
- **Likely Follow-Up:** *Can Class Table Inheritance (Option A) easily enforce Disjointness in SQL?* Not with simple column checks alone—Option A requires a composite `(id, type)` FK trick or triggers to prevent the same `id` from appearing in two subclass tables.
- **Common Trap:** Assuming Option A automatically enforces Disjointness—by default, nothing stops an `id` from being inserted into both `cars` and `trucks`.
</details>

<details>
<summary>8. [Advanced] Explain the "superclass-subclass `(id, type)` composite FK pattern" used to enforce Disjointness in Class Table Inheritance.</summary>

- **Concise Answer (2–5 sentences):** Add a `type` column to the superclass table `vehicles(id PK, type, UNIQUE(id, type))`, and add a generated/constant `type` column to each subclass (`cars(id PK, type CHECK (type = 'CAR'), FOREIGN KEY (id, type) REFERENCES vehicles(id, type))`). Because `(id, type)` in `vehicles` can only have one `type` per `id`, the database physically forbids inserting the same `id` into both `cars` and `trucks`.
- **Go Deeper:** This is a purely declarative SQL constraint trick (no triggers needed) that enforces **Disjointness** in Option A!
- **Likely Follow-Up:** *Does this also enforce Total completeness?* No—for Total completeness, you still need deferred triggers or application-level unit-of-work checks.
- **Common Trap:** Thinking you need triggers for everything—composite `(id, type)` FKs enforce disjointness declaratively.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** A university models `Person(id, name)` with subclasses `Student(major)` and `Staff(dept)`. A person can be both a `Student` and `Staff`, and some visitors in `Person` are neither.
1. Classify the hierarchy (`Disjoint/Overlapping`, `Total/Partial`).
2. Which mapping option (A, B, C, or D) is best if `Student` and `Staff` each have 10+ specific columns? Write the table schemas.

**Solution:**
1. **Overlapping & Partial.**
2. **Option A (Class Table Inheritance)**—avoids 20+ `NULL` columns and supports overlapping membership:
   - `persons(id PK, name)`
   - `students(id PK/FK -> persons, major, ...)`
   - `staff(id PK/FK -> persons, dept, ...)`

## 14. Further Reading
- [Martin Fowler — Single Table Inheritance & Class Table Inheritance](https://martinfowler.com/eaaCatalog/singleTableInheritance.html)
- [Enhanced Entity-Relationship Model — Wikipedia](https://en.wikipedia.org/wiki/Enhanced_entity%E2%80%93relationship_model)

---
**Navigation:** [Previous: ER-to-Relational Mapping](./01-er-to-relational-mapping.md) | [Module Index](./README.md) | [Next: Keys in Depth](./03-keys-in-depth.md)
