# Data Models Overview

> **Summary:** A data model is a formal collection of concepts for describing data structure, relationships, semantics, and consistency constraints—spanning Relational, ER, Hierarchical, Network, Object-Oriented, and modern NoSQL models.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [Data Independence](./02-data-independence.md) |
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
A **Data Model** is a set of abstractions used to describe the structure of a database (data types, relationships, constraints) and the operations permitted on it. Data models fall into three broad tiers:
1. **Conceptual (High-Level) Models:** Close to how humans perceive a domain—most notably the **Entity-Relationship (ER)** model.
2. **Representational (Implementation) Models:** Used directly by commercial DBMS engines—**Relational** (tables), **Document** (JSON/BSON), **Key-Value**, **Wide-Column**, **Graph**, and legacy **Hierarchical** / **Network** / **Object-Oriented** models.
3. **Physical (Low-Level) Models:** Describe how records sit on disk (page layouts, B+ trees, record headers).

## 2. Why It Exists
Different workloads have fundamentally different access patterns. Early 1960s **Hierarchical** (tree) and **Network** (graph) databases forced programmers to navigate physical pointer chains manually. Edgar Codd introduced the **Relational Model** (1970) so users could query *relations* declaratively without knowing pointer layouts. Later, massive web scale, semi-structured JSON payloads, and deep social-graph traversals motivated **NoSQL** data models optimised for horizontal sharding, flexible schemas, or O(1) edge traversal.

## 3. Intuition & Analogy
Choosing a data model is like choosing how to organise a library:
- **Relational Model:** A clean set of cross-referenced index tables (Books table, Authors table, Loans table) linked by IDs—unbeatable for ad-hoc queries and strict consistency.
- **Hierarchical Model:** A strict folder tree (`Shelf -> Category -> Book`)—fast top-down, awkward when a book belongs to two categories.
- **Document Model:** A self-contained manila folder per order holding customer info and line items together—fast to read one whole order at once, awkward if you need to update a product name across 10,000 folders.
- **Graph Model:** A corkboard of pins and strings—effortless for "friends of friends of friends."

## 4. How It Works
```mermaid
flowchart TD
    DM["Data Models"] --> Conceptual["Conceptual: ER / EER Model"]
    DM --> Legacy["Legacy Navigational: Hierarchical & Network"]
    DM --> Rel["Relational Model (Tables + Keys + SQL)"]
    DM --> NoSQL["NoSQL Models"]
    NoSQL --> KV["Key-Value (Redis)"]
    NoSQL --> Doc["Document (MongoDB)"]
    NoSQL --> Col["Wide-Column (Cassandra)"]
    NoSQL --> Graph["Graph (Neo4j)"]
```

- **Hierarchical (1:N trees):** Each child has at most one parent (e.g., IBM IMS). Many-to-many relationships require duplicating data.
- **Network (M:N graphs):** Records ("members") can have multiple parents ("owners") via pointer sets (CODASYL), requiring imperative pointer-walking code.
- **Relational (Tables):** Data is represented as mathematical relations (tables of rows/tuples and columns/attributes); relationships use **foreign keys** rather than physical pointers, queried declaratively via relational algebra / SQL.
- **NoSQL Models:** Trade joins and/or strict global ACID for horizontal scalability, flexible document shapes, or specialised graph/key-value access paths.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Data Model** | Formal framework of structures, constraints, and operations for representing data. |
| **Relational Model** | Represents data as 2D tables (relations) with rows (tuples), columns (attributes), and key-based links. |
| **ER Model** | High-level conceptual model using Entities, Attributes, and Relationships for schema design. |
| **Hierarchical Model** | Tree-structured data model where each child record has exactly one parent record. |
| **Network Model** | Graph-structured navigational model allowing a record to have multiple parent ("owner") records. |
| **Document Model** | Stores semi-structured self-describing documents (JSON/BSON) with nested arrays/objects. |
| **Graph Model** | Stores nodes (entities) and directed/labelled edges (relationships) as first-class primitives. |
| **Impedance Mismatch** | Friction between object-oriented in-memory graphs in application code and flat relational tables. |

## 6. Worked Example / Numerical
Consider modelling **Students** and **Courses** (where a student enrolls in many courses, and a course has many students — **M:N**):
1. **Hierarchical Model:** Cannot directly express M:N without duplication. If `Course` is parent and `Student` is child, a student taking 5 courses is duplicated **5 times** (5× storage and update anomalies).
2. **Relational Model:** Uses 3 normalised tables:
   - `students(student_id, name)`
   - `courses(course_id, title)`
   - `enrollments(student_id, course_id, grade)`
   For `10,000` students taking `5` courses each (`50,000` enrollments), `student.name` is stored **10,000 times** (once per student), not `50,000` times.
3. **Document Model:** If you embed `courses` inside `student` documents, reading a student's schedule takes **1 lookup**, but renaming a course title requires updating up to `N` student documents enrolled in that course.

## 7. Advantages, Disadvantages & Trade-Offs
- **Relational:** Best general-purpose integrity, ad-hoc joins, and ACID guarantees; harder to shard horizontally across 100+ nodes for write-heavy workloads without distributed-SQL overhead.
- **Document:** Fast single-aggregate reads and flexible per-record fields; weak/expensive multi-document joins and risk of duplicated nested data drifting out of sync.
- **Graph:** Constant-time-per-hop ("index-free adjacency") for multi-hop traversals (fraud rings, recommendations); less efficient for bulk tabular aggregations.
- **Key-Value / Wide-Column:** Extreme throughput and horizontal scale for known key/partition access patterns; poor support for arbitrary ad-hoc filtering.

## 8. Comparison Table
| Data Model | Core Structure | Query Style | M:N Support | Best Workload |
| :--- | :--- | :--- | :--- | :--- |
| **Hierarchical** | Trees (1:N) | Navigational | Poor (requires duplication) | Legacy mainframes, XML/DOM trees |
| **Network** | Pointer graphs | Navigational | Native (pointer sets) | Legacy CODASYL systems |
| **Relational** | Tables + Keys | Declarative (SQL) | Clean (junction table) | OLTP, finance, general-purpose apps |
| **Document** | JSON/BSON docs | Document API / MQL | Embedding or `$lookup` | Content/catalogs, user profiles, events |
| **Key-Value** | `(key -> blob)` | `GET/PUT/DEL` | Application-managed | Caching, sessions, rate limiters |
| **Wide-Column** | Partition + clustering cols | Partition-key queries | Denormalised per query | Time-series, telemetry, write-heavy logs |
| **Graph** | Nodes + Edges | Cypher / Gremlin | Native (edges) | Social networks, fraud, knowledge graphs |

## 9. Real-World Usage
- **Relational Dominance:** PostgreSQL, MySQL, Oracle, and SQL Server still power the majority of transactional systems of record—and modern PostgreSQL even adds `JSONB` columns for hybrid relational + document needs.
- **Polyglot Persistence:** Production architectures often combine models—e.g., PostgreSQL for billing/orders, Redis (Key-Value) for session caching, and Neo4j (Graph) for fraud-ring detection.
- **Cross-Link:** Practice relational querying in [SQL Track](../../../01-languages/sql/README.md).

## 10. Common Misconceptions
- **"Relational means 'tables have relationships' (foreign keys)."** — Actually, Codd named it after mathematical **relations** (sets of tuples/tables), not foreign-key relationships!
- **"NoSQL means 'No SQL' or 'never use relational'."** — Today NoSQL stands for *"Not Only SQL"*—it complements relational databases for specialised access patterns.
- **"Document databases have zero schema."** — They have *schema-on-read*: your application code still assumes field names and types.

## 11. Quick Revision
- Three tiers: **Conceptual** (ER), **Representational** (Relational, Document, Graph, KV, Wide-Column, Hierarchical, Network), **Physical** (disk pages/indexes).
- **Hierarchical** = strict tree (1:N); **Network** = pointer graph (M:N); both are **navigational** (data-dependent).
- **Relational** = mathematical relations queried **declaratively** via SQL, linking via **keys** instead of physical pointers.
- **NoSQL models** (KV, Document, Wide-Column, Graph) optimise specific scale/access patterns by trading off joins or strict normalisation.
- **1-Minute Spoken Interview Answer:** "A data model defines how data is structured, constrained, and queried. Historically, Hierarchical and Network models used rigid physical pointers, forcing developers to navigate records imperatively. Codd's Relational Model replaced pointers with logical tables and declarative SQL, becoming the gold standard for data integrity and ad-hoc querying. Modern NoSQL models—Key-Value, Document, Wide-Column, and Graph—reintroduced specialised structures to optimise horizontal scaling, nested JSON reads, or deep graph traversals, often used alongside an RDBMS in polyglot architectures."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] What is the difference between a Conceptual Data Model and a Representational Data Model?</summary>

- **Concise Answer (2–5 sentences):** A conceptual data model (like the ER model) captures business entities, attributes, and relationships in a human-friendly diagram independent of any DBMS. A representational model (like the Relational or Document model) translates those concepts into the concrete structures (tables, JSON documents) that a DBMS actually stores and queries.
- **Go Deeper:** Designers typically draw an ER diagram first with domain stakeholders, then mechanically map it into relational tables (`CREATE TABLE`) before tuning physical indexes.
- **Likely Follow-Up:** *Where does the Physical Data Model fit?* Below the representational model—describing disk pages, B+ trees, and compression.
- **Common Trap:** Mixing ER diagrams up with physical table schemas—an M:N ER relationship has no junction table yet, whereas a relational schema requires one.
</details>

<details>
<summary>2. [Basic] Why did the Relational Model replace Hierarchical and Network models?</summary>

- **Concise Answer (2–5 sentences):** Hierarchical and Network models exposed physical pointer navigation to application developers, creating tight data dependence and brittle code. The Relational Model introduced logical tables and declarative querying (SQL), letting the DBMS optimiser choose physical access paths automatically.
- **Go Deeper:** Hierarchical models also struggled with many-to-many relationships without duplicating records, whereas relational models handle M:N cleanly via a junction table.
- **Likely Follow-Up:** *What does "declarative" mean here?* You specify *what* result set you want (`SELECT ... WHERE`), not *how* to loop through pointers.
- **Common Trap:** Saying Hierarchical databases were slow—point-to-point pointer chasing was actually fast, just inflexible and hard to maintain.
</details>

<details>
<summary>3. [Basic] Why is the Relational Model called "relational"?</summary>

- **Concise Answer (2–5 sentences):** It is named after the mathematical concept of a **relation**—a subset of the Cartesian product of attribute domains, represented visually as a table of rows (tuples) and columns (attributes).
- **Go Deeper:** Because a relation is mathematically a *set* of tuples, true relational theory forbids duplicate rows and treats row order as insignificant (though SQL tables are multisets/bags unless constrained by a primary key).
- **Likely Follow-Up:** *What is the formal name for rows and columns in relational theory?* Rows = tuples, columns = attributes, number of columns = degree/arity, number of rows = cardinality.
- **Common Trap:** Answering "because tables have foreign-key relationships to each other."
</details>

<details>
<summary>4. [Intermediate] What is "Object-Relational Impedance Mismatch"? </summary>

- **Concise Answer (2–5 sentences):** Object-Relational Impedance Mismatch is the structural friction between in-memory object-oriented programming (inheritance, object references, nested collections) and flat relational tables (atomic columns, foreign keys, set-based joins).
- **Go Deeper:** Object-Relational Mappers (ORMs like Hibernate, SQLAlchemy, Prisma) bridge this gap, though naive ORM usage can cause N+1 query problems when traversing object graphs lazily.
- **Likely Follow-Up:** *How did Object-Relational DBMSs (like PostgreSQL) address this?* By adding rich types (`ARRAY`, `JSONB`, custom composite types) directly inside relational columns.
- **Common Trap:** Thinking ORMs eliminate the need to understand SQL or relational joins.
</details>

<details>
<summary>5. [Intermediate] Compare the Document Model and Relational Model for an e-commerce Order.</summary>

- **Concise Answer (2–5 sentences):** In a Document model, an order and its line items sit in one JSON document, making single-order reads and writes fast and atomic. In a Relational model, `orders` and `order_items` live in separate tables joined by `order_id`, making cross-order analytics (e.g., "total revenue per SKU") and product-metadata updates cleaner and free of duplication.
- **Go Deeper:** If product prices or names are embedded in order documents, that's actually *good* for historical invoices (snapshot at purchase time), whereas embedding mutable customer profiles causes update headaches.
- **Likely Follow-Up:** *Can PostgreSQL store JSON documents too?* Yes, `JSONB` columns with GIN indexes support hybrid relational + document patterns.
- **Common Trap:** Claiming Document DBs cannot do transactions—modern MongoDB supports multi-document ACID transactions, though single-document atomicity remains the sweet spot.
</details>

<details>
<summary>6. [Intermediate] When does a Graph Data Model outperform a Relational Model?</summary>

- **Concise Answer (2–5 sentences):** A Graph model outperforms a Relational model on deep, variable-length multi-hop traversals (3+ hops), such as fraud rings, shortest-path routing, or "friends of friends" queries. Graph engines use index-free adjacency (direct node-to-edge pointers), whereas relational databases must perform repeated expensive self-joins or recursive CTEs.
- **Go Deeper:** For 1-hop or 2-hop lookups with predictable schemas, an indexed relational join is often just as fast or faster; graph DBs shine when traversal depth is unbounded or highly connected.
- **Likely Follow-Up:** *What query languages do graph databases use?* Cypher (Neo4j), Gremlin (Apache TinkerPop), or openCypher/GQL.
- **Common Trap:** Using a Graph DB for simple tabular CRUD or heavy financial aggregations.
</details>

<details>
<summary>7. [Advanced] How does a Wide-Column store (e.g., Cassandra) differ from a Relational table?</summary>

- **Concise Answer (2–5 sentences):** Although both look like rows and columns, a Wide-Column store groups rows by a **partition key** for distributed hashing and sorts them by **clustering columns** on disk, without supporting arbitrary joins or foreign keys. Schemas are designed *query-first* (one denormalised table per query pattern) rather than normalised *entity-first*.
- **Go Deeper:** Different rows in the same Cassandra partition can even omit columns without reserving null space, and writes append to an immutable commit log + memtable (LSM-tree) for massive write throughput.
- **Likely Follow-Up:** *Why can't you just `WHERE` filter on any non-indexed column in Cassandra?* Without the partition key, the coordinator would have to scatter-gather across every node in the cluster.
- **Common Trap:** Confusing Wide-Column NoSQL stores (Cassandra/HBase) with Columnar OLAP databases (ClickHouse/Parquet), which store each column contiguously for analytical scans.
</details>

<details>
<summary>8. [Advanced] Why did pure Object-Oriented DBMSs (OODBMS) fail to displace RDBMSs in the 1990s?</summary>

- **Concise Answer (2–5 sentences):** Pure OODBMSs tightly coupled persistent storage to a specific OOP language's class hierarchy (e.g., C++ or Smalltalk), breaking data independence when multiple apps in different languages needed the same data, and they lacked a mature declarative query language and optimiser comparable to SQL.
- **Go Deeper:** Instead, RDBMSs absorbed useful object features (user-defined types, JSON/XML, inheritance-like extensions) to become Object-Relational DBMSs (ORDBMS), while ORMs handled language-level mapping.
- **Likely Follow-Up:** *What legacy of OODBMS survives today?* Object IDs (OIDs), ORMs, and document/object stores that persist nested object graphs.
- **Common Trap:** Saying OODBMSs failed because they were slow—they were actually fast for CAD/CAM pointer traversals, but failed on interoperability and ad-hoc querying.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** Match each requirement to the most fitting data model:
1. Storing user session tokens with a 30-minute TTL at 200,000 req/s.
2. Detecting 5-hop money-laundering rings across bank accounts.
3. Managing double-entry accounting ledgers with strict ACID constraints.
4. Storing heterogeneous IoT sensor payloads where each device firmware adds custom nested JSON fields.

**Solution:**
1. **Key-Value** (e.g., Redis).
2. **Graph** (e.g., Neo4j).
3. **Relational** (e.g., PostgreSQL).
4. **Document** (e.g., MongoDB or PostgreSQL `JSONB`).

## 14. Further Reading
- [E. F. Codd (1970) — *A Relational Model of Data for Large Shared Data Banks* (ACM)](https://dl.acm.org/doi/10.1145/362384.362685)
- [PostgreSQL Documentation — JSON Types (`JSONB`)](https://www.postgresql.org/docs/current/datatype-json.html)
- [Data Model — Wikipedia](https://en.wikipedia.org/wiki/Data_model)

---
**Navigation:** [Previous: Data Independence](./02-data-independence.md) | [Module Index](./README.md) | [Next: Database Languages (DDL, DML, DCL, TCL)](./04-database-languages-ddl-dml-dcl-tcl.md)
