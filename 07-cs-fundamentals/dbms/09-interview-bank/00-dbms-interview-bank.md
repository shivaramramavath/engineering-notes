# DBMS Interview Question Bank

> **Target Count:** 160 graded questions + 50 rapid-fire one-liners | **Editorial Importance:** Core / Common / Advanced

---

## 1. How to Structure Your Answer
1. **Direct Answer First:** State the definition, outcome, or rule in 1–2 sentences before diving into details.
2. **Mechanism:** Explain how the engine implements it internally (e.g., MVCC tuple visibility, B+ tree page splits, ARIES `pageLSN`, or 2-pass Grace Hash Join) or walk through a concrete table/schedule example.
3. **Trade-Offs ("It Depends"):** Name the deciding factors, workload assumptions, and engine differences—especially **PostgreSQL** (default `Read Committed`, statement-level snapshots, SSI for `Serializable`, heap + `ctid` secondary indexes) vs **MySQL InnoDB** (default `Repeatable Read`, transaction-level snapshots + Next-Key Locks, clustered PK + secondary indexes storing PK).

---

## 2. Rapid-Fire One-Liners

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 1 | What is physical data independence? | Changing internal storage structures (indexes, partitioning, file layout) without altering the conceptual schema or application queries. |
| 2 | What is logical data independence? | Modifying the conceptual schema (splitting tables, adding columns) without breaking external views or application code. |
| 3 | What is the difference between a superkey and a candidate key? | A superkey uniquely identifies a tuple; a candidate key is a *minimal* superkey (no proper subset is a superkey). |
| 4 | What is a weak entity? | An entity without a sufficient primary key of its own that depends on an identifying owner entity and a partial key (discriminator). |
| 5 | What is the difference between `WHERE` and `HAVING`? | `WHERE` filters individual rows *before* grouping; `HAVING` filters groups *after* `GROUP BY` and aggregation. |
| 6 | What does `COUNT(*)` vs `COUNT(col)` do with `NULL`s? | `COUNT(*)` counts all rows including `NULL`s; `COUNT(col)` skips rows where `col` is `NULL`. |
| 7 | Why does `x = NULL` evaluate to `UNKNOWN` instead of `FALSE`? | SQL uses Three-Valued Logic (3VL: `TRUE`, `FALSE`, `UNKNOWN`), where `NULL` represents a missing/unknown value; use `IS NULL`. |
| 8 | What is the difference between `UNION` and `UNION ALL`? | `UNION` deduplicates rows (requiring a sort or hash); `UNION ALL` concatenates results directly and is faster. |
| 9 | What is the difference between `DELETE` and `TRUNCATE`? | `DELETE` is row-by-row DML that fires triggers and supports `WHERE`; `TRUNCATE` is DDL that deallocates pages minimally without `WHERE`. |
| 10 | In which engines is DDL transactional? | PostgreSQL supports transactional DDL (can `ROLLBACK` `CREATE`/`ALTER`); MySQL implicitly commits before and after DDL. |
| 11 | What is a correlated subquery? | An inner query that references columns from the outer query and is logically evaluated once per outer row (unless decorrelated by the optimiser). |
| 12 | What is a covering index? | An index that contains all columns needed by a query, enabling an **Index-Only Scan** without touching the table heap. |
| 13 | What is a prime attribute? | An attribute that belongs to at least one candidate key of the relation. |
| 14 | What is the formal definition of 2NF? | A 1NF relation where no non-prime attribute is partially functionally dependent on a proper subset of any candidate key. |
| 15 | What is the formal definition of BCNF? | Every non-trivial functional dependency $X \to A$ has a superkey on the left-hand side ($X$). |
| 16 | How does 3NF differ from BCNF? | 3NF allows $X \to A$ if $A$ is a prime attribute even when $X$ is not a superkey, guaranteeing dependency preservation. |
| 17 | What does 4NF eliminate? | Non-trivial multivalued dependencies (MVDs) where two independent multi-valued facts are stored in one table. |
| 18 | When is a binary decomposition $R \to (R_1, R_2)$ lossless? | When $(R_1 \cap R_2) \to R_1$ or $(R_1 \cap R_2) \to R_2$ holds in $F^+$. |
| 19 | What is the default isolation level in PostgreSQL? | `Read Committed` (each SQL statement gets a fresh MVCC snapshot). |
| 20 | What is the default isolation level in MySQL InnoDB? | `Repeatable Read` (MVCC snapshot at first consistent read + Next-Key Locks for locking reads). |
| 21 | How does PostgreSQL handle `Read Uncommitted`? | It treats `Read Uncommitted` identically to `Read Committed`—dirty reads are never possible in PostgreSQL. |
| 22 | What is a dirty read? | Reading uncommitted data written by another active transaction that might later roll back. |
| 23 | What is a phantom read? | Re-running a range query within a transaction returns newly inserted or deleted rows committed by another transaction. |
| 24 | What is write skew? | Two concurrent transactions read an overlapping dataset via snapshot and update *disjoint* rows, violating a cross-row invariant. |
| 25 | What is a Next-Key Lock in InnoDB? | A combination of a record lock on an index entry and a gap lock on the space before it, preventing phantom inserts during locking reads. |
| 26 | How does PostgreSQL implement `Serializable`? | Serializable Snapshot Isolation (SSI), which tracks `SIREAD` predicate locks and aborts rw-antidependency cycles (`40001`). |
| 27 | What is conflict serialisability? | A schedule is conflict-serialisable iff its precedence (serialisation) graph of conflicting operations is acyclic. |
| 28 | What is Strict 2PL? | Two-Phase Locking where all exclusive (and often shared) locks are held until `COMMIT` or `ROLLBACK`, preventing cascading aborts. |
| 29 | What is Write-Ahead Logging (WAL)? | Rule requiring log records to be flushed to durable storage *before* the corresponding dirty data pages are written to disk. |
| 30 | What does "Steal / No-Force" mean in buffer management? | *Steal* allows evicting uncommitted dirty pages (needs Undo); *No-Force* avoids flushing all dirty pages at commit (needs Redo). |
| 31 | What are the three phases of ARIES recovery? | Analysis (rebuild txn & dirty page tables), Redo (repeat history forward from `min(recLSN)`), Undo (roll back losers backward with CLRs). |
| 32 | What is a Compensation Log Record (CLR)? | A redo-only log record written during Undo describing the inverse action, preventing repeated undos if a crash occurs mid-recovery. |
| 33 | Why do databases use B+ trees instead of B-trees? | B+ trees store data/RIDs only in leaves, giving internal nodes higher fan-out (shorter height) and linked leaves for fast range scans. |
| 34 | What is the difference between a clustered and non-clustered index? | A clustered index stores rows directly in leaf order (1 per table); a non-clustered index stores pointers/PKs to rows separately. |
| 35 | What is a secondary index leaf value in InnoDB vs PostgreSQL? | InnoDB stores the Primary Key value; PostgreSQL stores the physical tuple ID (`ctid`). |
| 36 | When does a Hash Join outperform a Sort-Merge Join? | On large *unsorted* equi-joins (`=`) where the smaller relation's hash partitions fit in memory without needing sorted output. |
| 37 | What is selectivity in query optimisation? | The fraction of rows in a table that satisfy a predicate (between 0 and 1); lower selectivity (fewer rows) favours index scans. |
| 38 | What is the difference between `Estimated` and `Actual` rows in `EXPLAIN ANALYZE`? | `Estimated` comes from planner statistics/histograms; `Actual` is measured at runtime—large divergence signals stale stats or correlation. |
| 39 | What does the CAP theorem state? | During a network partition (P), a distributed data store must choose between linearisable Consistency (C) and Availability (A). |
| 40 | What does PACELC add to CAP? | Even without a partition (E), a system still trades off Latency (L) vs Consistency (C). |
| 41 | What is the difference between 2PC and the Saga pattern? | 2PC uses blocking locks for atomic distributed commits; Saga uses a sequence of local transactions with compensating actions for eventual consistency. |
| 42 | What is consistent hashing? | Mapping both keys and nodes onto a hash ring so adding/removing a node only remaps $\approx K/N$ keys instead of rehashing everything. |
| 43 | What is an LSM-tree optimised for? | High write throughput via sequential append-only memtable/WAL writes and background SSTable compaction, trading off read/space amplification. |
| 44 | What is read amplification vs write amplification? | Read amp = bytes read from disk per logical read; Write amp = bytes written to disk (WAL + compaction + page writes) per logical write. |
| 45 | What is a surrogate key vs a natural key? | A surrogate key is an artificial system-generated ID (e.g., UUID/sequence); a natural key is a domain attribute (e.g., ISBN, SSN). |
| 46 | What is an `ANTI-JOIN`? | Returning rows from the left table that have no matching row in the right table (typically via `NOT EXISTS` or `LEFT JOIN ... WHERE right.id IS NULL`). |
| 47 | Why are `NULL`s dangerous in `NOT IN (subquery)`? | If the subquery returns even one `NULL`, `x NOT IN (1, NULL)` evaluates to `UNKNOWN` for every row, returning 0 rows. |
| 48 | What is MVCC bloat / dead tuples in PostgreSQL? | Old row versions kept for active snapshots that remain in heap pages until `VACUUM` reclaims them. |
| 49 | What is a checkpoint in WAL recovery? | A recorded point bounding how far back in the WAL recovery must scan (flushing/recording dirty pages and active txns). |
| 50 | What is the difference between OLTP and OLAP? | OLTP handles high-concurrency short point reads/writes (row-oriented); OLAP handles complex analytical aggregations over many rows (columnar). |

---

## 3. Questions by Topic & Difficulty

### Foundations & ER/Keys

<details>
<summary>[Basic] 1. Why use a DBMS instead of storing application data in flat CSV or JSON files?</summary>

- **Concise Answer:** A DBMS provides ACID transactions, concurrent access control, declarative querying, schema/constraint enforcement, indexing, and crash recovery—all of which are error-prone to reimplement over flat files.
- **Go Deeper:** Flat files suffer from data redundancy, update anomalies, lack of atomic multi-record updates, coarse file-level locking (killing concurrency), $O(N)$ linear scans without secondary indexes, and corruption on mid-write crashes. A DBMS solves these via buffer pools, B+ tree/hash indexes, MVCC/locking, and Write-Ahead Logging (WAL).
- **Likely Follow-Up:** When *would* flat files (like Parquet) still be preferred? (Analytical data lakes, immutable bulk archives, or read-only ETL pipelines.)
- **Common Trap:** Saying "flat files are slower to read"—sequentially scanning a single flat file can actually be fast; the real issue is *random lookups, concurrency, atomicity, and crash safety*.
</details>

<details>
<summary>[Basic] 2. Explain the ANSI/SPARC Three-Schema Architecture and how it enables data independence.</summary>

- **Concise Answer:** It separates a database into three layers: **External** (user/app views), **Conceptual** (logical schema of all entities/relationships), and **Internal** (physical storage, indexes, compression).
- **Go Deeper:** The mapping between External and Conceptual provides **logical data independence** (you can split or normalise base tables while keeping a `VIEW` unchanged). The mapping between Conceptual and Internal provides **physical data independence** (you can add an index, change tablespaces, or partition a table without rewriting SQL queries).
- **Likely Follow-Up:** Which type of data independence is harder to maintain in practice? (Logical, because major conceptual changes often require rewriting view definitions or `INSTEAD OF` triggers.)
- **Common Trap:** Confusing the three-tier *application* architecture (UI/API/DB) with the three-schema *DBMS* architecture.
</details>

<details>
<summary>[Basic] 3. Distinguish between Superkey, Candidate Key, Primary Key, Alternate Key, and Foreign Key.</summary>

- **Concise Answer:** A **superkey** uniquely identifies a row; a **candidate key** is a minimal superkey; the **primary key** is the chosen candidate key; **alternate keys** are the remaining candidate keys; a **foreign key** references a candidate/primary key in another (or same) relation.
- **Go Deeper:** Every candidate key is a superkey, but removing any attribute from a candidate key destroys uniqueness. In SQL, `PRIMARY KEY` enforces `UNIQUE + NOT NULL`, while `UNIQUE` constraints represent alternate keys (and allow `NULL`s unless `NOT NULL` is added).
- **Likely Follow-Up:** Can a foreign key reference a `UNIQUE` column that isn't the `PRIMARY KEY`? (Yes, in standard SQL, PostgreSQL, and InnoDB, provided it is a candidate key / indexed unique constraint.)
- **Common Trap:** Claiming a table can have multiple primary keys—a table has at most *one* primary key (though it can be *composite*, spanning multiple columns).
</details>

<details>
<summary>[Basic] 4. What is a Weak Entity in an ER diagram, and how is it mapped to a relational table?</summary>

- **Concise Answer:** A weak entity cannot be uniquely identified by its own attributes alone and depends on an **identifying (owner) entity** via a total-participation identifying relationship.
- **Go Deeper:** In ER-to-relational mapping, the weak entity's table includes the owner's primary key as a `FOREIGN KEY` (usually with `ON DELETE CASCADE`) combined with the weak entity's **partial key (discriminator)** to form a composite `PRIMARY KEY`. Example: `OrderItem(order_id, line_no, sku, qty)` where `order_id` references `Order`.
- **Likely Follow-Up:** If you give `OrderItem` a surrogate `id` primary key, is it still a weak entity conceptually? (Conceptually yes—an order item cannot exist without an order—though physically the table now has a single-column PK.)
- **Common Trap:** Leaving the owner's PK nullable in the weak entity table, which breaks total participation and entity integrity.
</details>

<details>
<summary>[Basic] 5. Explain Entity Integrity and Referential Integrity.</summary>

- **Concise Answer:** **Entity integrity** requires that no primary key attribute can be `NULL`; **referential integrity** requires that every non-null foreign key value must match an existing primary/candidate key value in the referenced table.
- **Go Deeper:** Engines enforce referential integrity on `DELETE`/`UPDATE` of the parent row via `RESTRICT`/`NO ACTION`, `CASCADE`, `SET NULL`, or `SET DEFAULT`. `NO ACTION` (the SQL standard default) checks the constraint at the end of the statement/transaction, whereas `RESTRICT` checks immediately.
- **Likely Follow-Up:** Why do some high-throughput systems omit `FOREIGN KEY` constraints? (Cross-shard FKs aren't supported in sharded DBs, and FK checks add lock/lookup overhead on bulk writes.)
- **Common Trap:** Thinking a foreign key cannot be `NULL`—unless declared `NOT NULL`, a nullable FK is valid and represents an optional relationship.
</details>

<details>
<summary>[Intermediate] 6. How do you map a Many-to-Many (M:N) relationship and a 1:1 relationship in ER-to-relational mapping?</summary>

- **Concise Answer:** An **M:N** relationship always becomes a separate **junction (associative) table** whose PK is the composite of both FKs; a **1:1** relationship is usually merged into one table or linked by placing a `UNIQUE` FK on the side with total participation.
- **Go Deeper:** For `Student` (M) – `Course` (N), creating `Enrollment(student_id, course_id, grade)` avoids multi-valued columns and stores relationship attributes (`grade`). For 1:1, placing the `UNIQUE` FK on the mandatory (total participation) side eliminates `NULL`s. Only use a separate table for 1:1 if both sides are sparse/optional.
- **Likely Follow-Up:** How do you model a recursive (self-referencing) M:N relationship, like `Employee` mentoring `Employee`? (A junction table `Mentorship(mentor_id, mentee_id)` with both FKs referencing `Employee(id)`.)
- **Common Trap:** Trying to put a comma-separated list of IDs or fixed `course1, course2` columns in `Student`, violating 1NF.
</details>

<details>
<summary>[Intermediate] 7. Compare Natural Keys vs Surrogate Keys (Auto-Increment vs UUIDv4 vs UUIDv7).</summary>

- **Concise Answer:** **Natural keys** carry business meaning (e.g., `email`, `country_code`) and avoid extra joins, while **surrogate keys** are meaningless system IDs (`BIGINT` sequence or `UUID`) that stay immutable when business attributes change.
- **Go Deeper:** In clustered-PK engines like InnoDB, sequential `BIGINT` or time-ordered **UUIDv7** appends to the rightmost B+ tree leaf, minimising page splits and buffer-pool thrashing. Random **UUIDv4** causes random B+ tree inserts, severe fragmentation, and poor cache locality, plus wider 16-byte keys bloat every secondary index.
- **Likely Follow-Up:** When is UUIDv4 still justified? (Client-side ID generation or preventing ID enumeration attacks, though UUIDv7 or external public IDs + internal `BIGINT` PKs often give the best of both worlds.)
- **Common Trap:** Using a mutable natural key like `email` as a PK—changing a user's email then forces cascading updates across every referencing table.
</details>

<details>
<summary>[Intermediate] 8. Compare DDL, DML, DCL, and TCL, including transactional DDL differences.</summary>

- **Concise Answer:** **DDL** defines schema (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`); **DML** manipulates data (`SELECT`, `INSERT`, `UPDATE`, `DELETE`); **DCL** manages permissions (`GRANT`, `REVOKE`); **TCL** controls transactions (`BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`).
- **Go Deeper:** `SELECT` is sometimes sub-classified as **DQL** (Data Query Language). A critical engine difference: **PostgreSQL** supports transactional DDL (you can `ROLLBACK` a `CREATE TABLE` or `ALTER TABLE`), whereas **MySQL** issues an implicit `COMMIT` before and after DDL statements.
- **Likely Follow-Up:** What happens in MySQL if a migration script fails halfway after an `ALTER TABLE`? (Earlier DDL statements are already committed and cannot be rolled back automatically.)
- **Common Trap:** Calling `TRUNCATE` a DML command because it deletes rows—it is DDL because it deallocates storage pages and resets metadata without row-by-row logging.
</details>

<details>
<summary>[Intermediate] 9. What is the difference between Procedural and Declarative query languages (Relational Algebra vs Relational Calculus)?</summary>

- **Concise Answer:** **Relational Algebra** is *procedural*—it specifies *how* to compute the result via ordered operators ($\sigma, \pi, \bowtie$); **Relational Calculus** (and SQL) is *declarative*—it specifies *what* properties the result must satisfy.
- **Go Deeper:** SQL is inspired by Tuple Relational Calculus, while the query optimiser translates SQL into an internal **Relational Algebra** operator tree to apply algebraic rewrites (like pushing $\sigma$ selections below $\bowtie$ joins). By Codd's Theorem, Relational Algebra and safe Relational Calculus have equivalent expressive power.
- **Likely Follow-Up:** Why is declarative SQL better for application developers? (Physical data independence: the optimiser can choose new indexes or join algorithms without changing the query.)
- **Common Trap:** Thinking SQL is pure Relational Algebra—SQL uses *bag (multiset)* semantics by default (duplicates allowed) and 3VL `NULL`s, whereas pure Relational Algebra uses *set* semantics.
</details>

<details>
<summary>[Intermediate] 10. Explain Specialization/Generalization (EER) mapping strategies in relational tables.</summary>

- **Concise Answer:** An inheritance hierarchy (e.g., `Vehicle` $\to$ `Car`, `Truck`) can be mapped via **Single-Table (STI)**, **Class-Table (CTI)**, or **Concrete-Table (Table-per-Concrete-Class)** inheritance.
- **Go Deeper:**
  1. **STI** (one table with `type` discriminator + nullable subclass columns): zero joins, fast reads, but wastes space with `NULL`s and prevents `NOT NULL` constraints on subclass columns.
  2. **CTI** (parent table + one table per subclass sharing PK/FK): clean normalisation and `NOT NULL` constraints, but requires `JOIN`s on reads.
  3. **Concrete-Table** (separate full tables for `Car` and `Truck`): no joins for subclass queries, but polymorphic queries over all `Vehicle`s require `UNION ALL`.
- **Likely Follow-Up:** Which strategy would you choose if subclasses share 90% of columns? (STI with `CHECK` constraints enforcing subclass-specific `NOT NULL` rules.)
- **Common Trap:** Recommending CTI blindly without considering join overhead for high-read polymorphic queries.
</details>

<details>
<summary>[Basic] 11. What is the difference between Schema and Instance (State) in a DBMS?</summary>

- **Concise Answer:** The **schema** is the structural blueprint (table definitions, data types, constraints) that changes infrequently; the **instance** (or database state) is the actual snapshot of rows stored at a specific moment.
- **Go Deeper:** When a database is first created, it has an empty instance conforming to its schema. Every `INSERT`/`UPDATE`/`DELETE` moves the database from one valid instance to another (enforced by Consistency in ACID).
- **Likely Follow-Up:** How does a DBMS store schema metadata? (In the **System Catalog / Data Dictionary**, e.g., `pg_catalog` in PostgreSQL or `information_schema` / `mysql` tables in MySQL.)
- **Common Trap:** Confusing "database instance" in relational theory (data snapshot) with "database instance" in cloud/ops terminology (a running server process + memory).
</details>

<details>
<summary>[Intermediate] 12. Compare `RESTRICT`, `NO ACTION`, `CASCADE`, and `SET NULL` for Foreign Key actions.</summary>

- **Concise Answer:** `CASCADE` propagates parent deletes/updates to children; `SET NULL` nulls out child FKs; `RESTRICT` and `NO ACTION` reject the change if matching children exist—differing only in *when* the check runs.
- **Go Deeper:** `RESTRICT` checks immediately before row modification and cannot be deferred. `NO ACTION` (the SQL default) checks at the end of the statement—or at `COMMIT` if the constraint is declared `DEFERRABLE INITIALLY DEFERRED` (supported in PostgreSQL, not InnoDB).
- **Likely Follow-Up:** Why is `ON DELETE CASCADE` risky in production? (Deleting one parent row can silently wipe millions of child/grandchild rows, holding massive locks and saturating WAL/replication.)
- **Common Trap:** Assuming `RESTRICT` and `NO ACTION` are 100% identical in all engines—`NO ACTION` allows deferred checks in PostgreSQL.
</details>

<details>
<summary>[Intermediate] 13. What is the difference between a Relational Database and an Object-Relational / Document Database?</summary>

- **Concise Answer:** Relational DBs store flat tuples in normalised tables joined by keys; Object-Relational DBs (like PostgreSQL) add user-defined types, arrays, and `JSONB` while keeping relational integrity; Document DBs store self-contained nested JSON/BSON documents.
- **Go Deeper:** The "object-relational impedance mismatch" arises because in-memory objects have nested hierarchies and references, whereas relational tables are flat. Document DBs embed child data for single-read locality, while ORDBMSs like PostgreSQL offer `JSONB` with GIN indexes inside ACID tables.
- **Likely Follow-Up:** When should you use `JSONB` inside PostgreSQL vs normal relational columns? (Use `JSONB` for sparse, dynamic, or user-defined attributes; use relational columns for core entities, FKs, and frequent aggregations.)
- **Common Trap:** Storing everything in one giant `JSONB` blob and losing foreign keys, type safety, and compact column statistics.
</details>

<details>
<summary>[Basic] 14. What is the difference between `CHAR(N)` and `VARCHAR(N)`?</summary>

- **Concise Answer:** `CHAR(N)` is fixed-length (padded with spaces to $N$ characters), whereas `VARCHAR(N)` is variable-length (storing only actual characters plus a 1–2 byte length prefix).
- **Go Deeper:** `CHAR(N)` is only beneficial for truly fixed-width codes (e.g., 2-letter ISO country codes) where avoiding the length byte saves space and avoids row-length changes on updates. In PostgreSQL, `CHAR(N)`, `VARCHAR(N)`, and `TEXT` share the same underlying `varlena` representation, so `VARCHAR(N)` has no speed penalty over `CHAR(N)` and `TEXT` is often preferred with a `CHECK (length(col) <= N)` constraint.
- **Likely Follow-Up:** Does `VARCHAR(255)` allocate 255 bytes on disk for every row? (No, only the actual string length + 1–2 bytes, though memory buffers for sorting/temp tables in MySQL may allocate up to the declared max width.)
- **Common Trap:** Thinking `CHAR(100)` is faster than `VARCHAR(100)` in modern engines—the extra space padding actually wastes I/O and buffer pool cache.
</details>

<details>
<summary>[Advanced] 15. How do Relational Algebra Division ($\div$) and Universal Quantification ($\forall$) work?</summary>

- **Concise Answer:** Relational division $R(A, B) \div S(B)$ returns all $A$ values that are paired with **every** $B$ value in $S$ (e.g., "students who completed *all* required courses").
- **Go Deeper:** Since SQL has no `DIVIDE` keyword, it is expressed using **double negation** (`NOT EXISTS`): "select students for whom there does NOT exist a required course that the student has NOT completed," or via `GROUP BY student_id HAVING COUNT(DISTINCT course_id) = (SELECT COUNT(*) FROM RequiredCourses)`.
- **Likely Follow-Up:** What happens if $S$ is empty in double-negation `NOT EXISTS` vs `GROUP BY ... HAVING`? (`NOT EXISTS` vacuously returns all students; `GROUP BY` returns 0 rows if `R` has no matching rows.)
- **Common Trap:** Forgetting `DISTINCT` inside `COUNT(DISTINCT course_id)` when a student can have duplicate/retake rows.
</details>

<details>
<summary>[Intermediate] 16. How do you enforce Role-Based Access Control (RBAC) in a DBMS?</summary>

- **Concise Answer:** Create roles with least-privilege permissions (`GRANT SELECT, INSERT ON ... TO app_role`) and assign users to roles rather than granting privileges directly to individual users.
- **Go Deeper:** Best practice separates at least three roles: a **migration/owner role** (DDL only during deploys), an **app runtime role** (DML only—cannot `DROP` tables if SQL injection occurs), and a **read-only analytics role** (ideally routed to a read replica). PostgreSQL also supports **Row-Level Security (RLS)** policies to restrict which rows a role can see.
- **Likely Follow-Up:** Why shouldn't the application connect as the table owner or superuser (`postgres`/`root`)? (Any SQL injection or bug could drop tables, read system catalogs, or bypass RLS.)
- **Common Trap:** Granting `ALL PRIVILEGES` in production for convenience and never auditing `PUBLIC` schema permissions.
</details>

---

### SQL & 3VL

<details>
<summary>[Basic] 17. What is the logical execution order of a SQL `SELECT` query?</summary>

- **Concise Answer:** `FROM` / `JOIN` $\to$ `WHERE` $\to$ `GROUP BY` $\to$ `HAVING` $\to$ `SELECT` (and window functions) $\to$ `DISTINCT` $\to$ `ORDER BY` $\to$ `LIMIT`/`OFFSET`.
- **Go Deeper:** This explains why column aliases defined in `SELECT` cannot be referenced in `WHERE` or `GROUP BY` (in standard SQL), why `WHERE` cannot contain aggregate functions (`COUNT`, `SUM`), and why `ORDER BY` *can* reference `SELECT` aliases. Note that window functions (`OVER (...)`) execute logically *after* `GROUP BY`/`HAVING` and *before* `ORDER BY`.
- **Likely Follow-Up:** Can `ORDER BY` use a column not listed in `SELECT`? (Yes, unless `DISTINCT` is used, in which case `ORDER BY` columns must appear in the `SELECT` list.)
- **Common Trap:** Filtering aggregated values in `WHERE` instead of `HAVING`, or filtering non-aggregated rows in `HAVING` instead of `WHERE` (which prevents early index/row filtering).
</details>

<details>
<summary>[Basic] 18. Explain Three-Valued Logic (3VL) in SQL and how `NULL` behaves in `WHERE`, `AND`/`OR`, and `NOT IN`.</summary>

- **Concise Answer:** SQL predicates evaluate to `TRUE`, `FALSE`, or `UNKNOWN`. `WHERE` keeps only rows that evaluate to `TRUE` (discarding both `FALSE` and `UNKNOWN`).
- **Go Deeper:**
  - `TRUE AND UNKNOWN = UNKNOWN`; `FALSE AND UNKNOWN = FALSE`.
  - `TRUE OR UNKNOWN = TRUE`; `FALSE OR UNKNOWN = UNKNOWN`.
  - `NOT UNKNOWN = UNKNOWN`.
  - **The `NOT IN` trap:** `x NOT IN (1, NULL)` expands to `x != 1 AND x != NULL`, which is `x != 1 AND UNKNOWN` $\to$ `UNKNOWN` (or `FALSE` if `x=1`), returning **0 rows**. Use `NOT EXISTS` instead.
- **Likely Follow-Up:** How do `GROUP BY` and `UNIQUE` constraints treat `NULL`s? (`GROUP BY` groups all `NULL`s together into one bucket; `UNIQUE` allows multiple `NULL`s because `NULL != NULL`, though PostgreSQL 15+ supports `NULLS NOT DISTINCT`.)
- **Common Trap:** Writing `WHERE col != 'A'` and expecting `NULL` rows to be included—`NULL != 'A'` is `UNKNOWN`, so `NULL` rows are excluded!
</details>

<details>
<summary>[Basic] 19. Compare `INNER JOIN`, `LEFT JOIN`, `FULL OUTER JOIN`, and `CROSS JOIN`.</summary>

- **Concise Answer:** `INNER JOIN` returns matching pairs; `LEFT JOIN` returns all left rows plus matched right rows (`NULL`s if unmatched); `FULL OUTER JOIN` preserves unmatched rows from both sides; `CROSS JOIN` produces the Cartesian product ($M \times N$).
- **Go Deeper:** A subtle `LEFT JOIN` pitfall: placing a filter on the right table in the `WHERE` clause (e.g., `WHERE r.status = 'ACTIVE'`) turns the `LEFT JOIN` into an `INNER JOIN` because unmatched `NULL` right rows fail the `WHERE` check. Put right-table filters in the `ON` clause if you want to preserve unmatched left rows.
- **Likely Follow-Up:** Does MySQL support `FULL OUTER JOIN` natively? (No, MySQL lacks `FULL OUTER JOIN` syntax—you emulate it with `LEFT JOIN ... UNION ALL RIGHT JOIN ... WHERE left.id IS NULL`.)
- **Common Trap:** Putting `r.col = 'x'` in `WHERE` instead of `ON` on a `LEFT JOIN`.
</details>

<details>
<summary>[Basic] 20. Compare `DELETE`, `TRUNCATE`, and `DROP`.</summary>

- **Concise Answer:** `DELETE` removes selected rows via DML (fires triggers, fully logged per row); `TRUNCATE` removes all rows via DDL (deallocates pages, minimal logging, no row triggers); `DROP` removes the table structure, data, and indexes completely.
- **Go Deeper:** In PostgreSQL, `TRUNCATE` is transactional (can be rolled back) and takes an `ACCESS EXCLUSIVE` lock, while `RESTART IDENTITY` is optional. In MySQL, `TRUNCATE` implicitly commits any open transaction and resets `AUTO_INCREMENT`.
- **Likely Follow-Up:** Which one reclaims disk space back to the OS immediately? (`DROP` and `TRUNCATE` reclaim data pages to the OS/tablespace; `DELETE` only marks tuples/space as dead/reusable inside existing pages until `VACUUM FULL` or `OPTIMIZE TABLE`.)
- **Common Trap:** Using `TRUNCATE` when `ON DELETE` triggers or audit logs must fire—`TRUNCATE` skips row-level triggers.
</details>

<details>
<summary>[Intermediate] 21. Compare `RANK()`, `DENSE_RANK()`, and `ROW_NUMBER()`.</summary>

- **Concise Answer:** For tied values `[100, 100, 90]`, `ROW_NUMBER()` assigns `[1, 2, 3]`, `RANK()` assigns `[1, 1, 3]` (leaves gaps), and `DENSE_RANK()` assigns `[1, 1, 2]` (no gaps).
- **Go Deeper:** Window functions require an `OVER (PARTITION BY ... ORDER BY ...)` clause and do **not** collapse rows like `GROUP BY`. For "Top-N per group" queries, `ROW_NUMBER()` gives exactly $N$ rows per group (breaking ties arbitrarily unless tie-breakers are in `ORDER BY`), whereas `DENSE_RANK()` is used when you want all tied 2nd-highest salaries.
- **Likely Follow-Up:** How do you filter on the result of `ROW_NUMBER()`? (Wrap it in a CTE or subquery and filter in the outer `WHERE`, since window functions run after `WHERE`—or use `QUALIFY` in dialects like Snowflake/DuckDB/BigQuery.)
- **Common Trap:** Using `RANK()` for "2nd highest salary" when two employees tie for 1st—`RANK()` skips `2` and returns nothing for `rank = 2`!
</details>

<details>
<summary>[Intermediate] 22. Compare `EXISTS` vs `IN` vs `JOIN` for filtering rows based on another table.</summary>

- **Concise Answer:** `EXISTS` checks for at least one matching row and short-circuits on the first match; `IN` checks membership in a value list/subquery; `JOIN` combines columns and can multiply rows on 1:N matches.
- **Go Deeper:** Modern optimisers often rewrite uncorrelated `IN` and `EXISTS` into the same **Semi-Join** plan. However, `EXISTS` is immune to `NULL` traps (unlike `NOT IN`), and avoids duplicate rows that a naive `INNER JOIN` on a 1:N relationship would produce without `DISTINCT`.
- **Likely Follow-Up:** When is `JOIN` better than `EXISTS`? (When you actually need columns from the second table in your `SELECT` list, or when the relationship is 1:1 / N:1.)
- **Common Trap:** Using `INNER JOIN` to check existence on a 1:N table and accidentally inflating `SUM()` or `COUNT()` aggregates due to row multiplication.
</details>

<details>
<summary>[Intermediate] 23. What is a CTE (`WITH` clause), and how do Recursive CTEs work?</summary>

- **Concise Answer:** A CTE is a named temporary result set scoped to a single query; a **Recursive CTE** (`WITH RECURSIVE`) iterates over an anchor (base) query unioned with a recursive step until no new rows are produced.
- **Go Deeper:** Recursive CTEs are ideal for hierarchical trees (org charts, category trees, BOMs) and graph traversals. Use `UNION ALL` in the recursive step when cycles are impossible (faster), or `UNION` / cycle tracking (`CYCLE` clause or path array) to prevent infinite loops on cyclic graphs. Note: in PostgreSQL 12+, non-recursive CTEs are inlined by default unless `MATERIALIZED` is specified.
- **Likely Follow-Up:** How do you prevent an infinite loop in a recursive CTE on dirty graph data? (Maintain a visited `path` array and filter `WHERE NOT (next_id = ANY(path))`, or cap `depth < 100`.)
- **Common Trap:** Assuming a CTE is always materialised and evaluated once—modern optimisers inline single-use CTEs into the main plan.
</details>

<details>
<summary>[Intermediate] 24. What is the difference between a standard `VIEW` and a `MATERIALIZED VIEW`?</summary>

- **Concise Answer:** A **standard view** is a stored query evaluated dynamically on every read; a **materialised view** physically stores the query's result set on disk and must be refreshed.
- **Go Deeper:** Standard views provide logical data independence and access control with zero storage overhead, but complex aggregations still run at query time. Materialised views give fast $O(1)$ / indexed reads for expensive analytical queries, at the cost of stale data between refreshes (`REFRESH MATERIALIZED VIEW [CONCURRENTLY]` in PostgreSQL) and extra disk space.
- **Likely Follow-Up:** Does MySQL have native `MATERIALIZED VIEW`s? (No—MySQL lacks native `CREATE MATERIALIZED VIEW`; teams emulate it with summary tables updated via triggers or scheduled jobs.)
- **Common Trap:** Thinking a standard view caches results or speeds up a slow query—it is just a macro unless the optimiser merges/simplifies predicates.
</details>

<details>
<summary>[Intermediate] 25. Explain `GROUP BY` with `ROLLUP`, `CUBE`, and `GROUPING SETS`.</summary>

- **Concise Answer:** They compute multiple levels of aggregation in a single table scan: `GROUPING SETS` lets you list exact grouping combinations; `ROLLUP(a, b)` computes `(a, b)`, `(a)`, and `()`; `CUBE(a, b)` computes all $2^n$ subsets `(a, b)`, `(a)`, `(b)`, and `()`.
- **Go Deeper:** Using `GROUPING SETS` avoids scanning a multi-million-row table multiple times with `UNION ALL`. Use the `GROUPING(col)` function (returns `1` if `col` is aggregated/rolled up, `0` otherwise) to distinguish a subtotal `NULL` from an actual `NULL` data value.
- **Likely Follow-Up:** How many grouping sets does `CUBE(a, b, c)` produce? ($2^3 = 8$ grouping sets.)
- **Common Trap:** Confusing a subtotal `NULL` generated by `ROLLUP` with a genuine `NULL` in the source column without checking `GROUPING(col)`.
</details>

<details>
<summary>[Intermediate] 26. How do Window Frames (`ROWS BETWEEN` vs `RANGE BETWEEN`) differ?</summary>

- **Concise Answer:** `ROWS` defines the frame by physical row offsets relative to the current row; `RANGE` defines it by logical value offsets based on the `ORDER BY` column (grouping peers with equal values together).
- **Go Deeper:** By default, if you write `SUM(x) OVER (ORDER BY dt)` without specifying a frame, SQL uses `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`—meaning ties on `dt` are all summed together at once! If you want a strict row-by-row running total or a 7-row moving average, explicitly use `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`.
- **Likely Follow-Up:** Why can `RANGE` be slower than `ROWS`? (`RANGE` must inspect peer values ahead of the current row before emitting a result.)
- **Common Trap:** Omitting `ROWS BETWEEN` when computing a running total on a column with duplicate timestamps, causing unexpected jumps on tied rows.
</details>

<details>
<summary>[Intermediate] 27. What are Triggers, and when should you avoid them?</summary>

- **Concise Answer:** A trigger is a stored procedure automatically executed `BEFORE` or `AFTER` an `INSERT`, `UPDATE`, or `DELETE` (per `ROW` or per `STATEMENT`).
- **Go Deeper:** Triggers are useful for low-level audit trails or enforcing cross-row invariants that `CHECK` constraints cannot express. However, they hide business logic inside the database, cause surprising cascading writes/latencies, complicate debugging, and are bypassed by `TRUNCATE` or bulk-load modes.
- **Likely Follow-Up:** When is a `BEFORE` trigger better than an `AFTER` trigger? (When you want to modify/normalise `NEW.col` values before the row is written, avoiding a second `UPDATE`.)
- **Common Trap:** Writing a trigger that updates the same table it is attached to, causing infinite recursion unless guarded.
</details>

<details>
<summary>[Intermediate] 28. Explain `UPSERT` (`INSERT ... ON CONFLICT` / `ON DUPLICATE KEY UPDATE`) and its concurrency caveats.</summary>

- **Concise Answer:** `UPSERT` atomically inserts a row or updates it if a unique/primary key conflict occurs, avoiding the race condition of a separate `SELECT`-then-`INSERT/UPDATE`.
- **Go Deeper:** PostgreSQL uses `INSERT ... ON CONFLICT (key) DO UPDATE SET ...` (or `DO NOTHING`), while MySQL uses `INSERT ... ON DUPLICATE KEY UPDATE ...`. Note that `UPSERT` still increments `SERIAL`/`AUTO_INCREMENT` sequences even when a conflict triggers the `UPDATE` path.
- **Likely Follow-Up:** In MySQL `ON DUPLICATE KEY UPDATE`, what happens if a table has *two* unique indexes and a row conflicts on both? (InnoDB updates only *one* matching row, which can be non-deterministic—avoid multiple unique keys with `ON DUPLICATE KEY UPDATE`.)
- **Common Trap:** Implementing upsert in application code as `SELECT` $\to$ `if not found INSERT else UPDATE`, which fails with duplicate-key errors under concurrent requests.
</details>

<details>
<summary>[Intermediate] 29. Why is `SELECT *` considered an anti-pattern in production queries?</summary>

- **Concise Answer:** `SELECT *` breaks covering (index-only) scans, wastes network/memory bandwidth on unused columns (especially wide `TEXT`/`BLOB`s), and breaks applications if column order/schema changes.
- **Go Deeper:** In PostgreSQL, wide columns are stored out-of-line in **TOAST** tables—selecting them unnecessarily forces extra TOAST table lookups. In columnar stores (OLAP), `SELECT *` defeats column pruning entirely, reading every column file from disk.
- **Likely Follow-Up:** Is `SELECT *` inside `EXISTS (SELECT * FROM ...)` also bad? (No—the SQL optimiser ignores the `SELECT` list inside `EXISTS` and only checks row existence.)
- **Common Trap:** Assuming `SELECT *` only costs a few extra bytes—it can turn an Index-Only Scan into a full Heap/Clustered lookup + TOAST fetch.
</details>

<details>
<summary>[Intermediate] 30. Compare `OFFSET/LIMIT` pagination vs Keyset (Cursor) pagination.</summary>

- **Concise Answer:** `OFFSET N LIMIT K` scans and discards $N$ rows ($O(N + K)$), slowing down on deep pages and drifting if rows are inserted; **Keyset pagination** (`WHERE id > last_seen_id ORDER BY id LIMIT K`) uses an index seek in $O(\log N + K)$.
- **Go Deeper:** With `OFFSET 100000`, the engine still fetches and counts 100,000 rows before returning 20. Keyset pagination requires a deterministic, indexed sort key (e.g., `(created_at, id)`) and prevents duplicate/skipped items when new rows arrive mid-scroll.
- **Likely Follow-Up:** What is the downside of keyset pagination? (You cannot jump directly to "Page 47" without knowing the cursor of page 46.)
- **Common Trap:** Using `created_at` alone as a cursor when two rows share the same timestamp—always include a unique tie-breaker like `id`.
</details>

<details>
<summary>[Advanced] 31. How do you find and delete duplicate rows in SQL while keeping one copy?</summary>

- **Concise Answer:** Use `ROW_NUMBER() OVER (PARTITION BY dup_cols ORDER BY id)` to identify duplicates (`rn > 1`), or self-join / `ctid` / `GROUP BY` `MIN(id)` to delete all but the lowest/highest `id`.
- **Go Deeper:**
  ```sql
  -- Standard SQL / PostgreSQL (using ctid or PK id)
  DELETE FROM users
  WHERE id IN (
      SELECT id FROM (
          SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
          FROM users
      ) t WHERE t.rn > 1
  );
  ```
  In MySQL, you can also use a self-join `DELETE u1 FROM users u1 JOIN users u2 ON u1.email = u2.email AND u1.id > u2.id;`.
- **Likely Follow-Up:** What if the table has no primary key? (In PostgreSQL, use the hidden physical `ctid` system column; in MySQL, add a temporary auto-increment PK or copy `DISTINCT` rows to a new table.)
- **Common Trap:** Deleting directly from a CTE in MySQL (MySQL doesn't allow `DELETE` referencing the target table directly inside a subquery without a derived-table wrapper or join).
</details>

<details>
<summary>[Intermediate] 32. Explain `COALESCE` vs `NULLIF` and how `NULLIF` prevents division-by-zero.</summary>

- **Concise Answer:** `COALESCE(a, b, ...)` returns the first non-`NULL` argument; `NULLIF(a, b)` returns `NULL` if `a = b`, otherwise `a`.
- **Go Deeper:** `a / NULLIF(b, 0)` turns a `0` denominator into `NULL`, so the division evaluates cleanly to `NULL` instead of throwing a division-by-zero runtime error. Combine them as `COALESCE(a / NULLIF(b, 0), 0)` to default to `0`.
- **Likely Follow-Up:** Does `COALESCE` short-circuit evaluation? (Yes—standard SQL and PostgreSQL/MySQL stop evaluating arguments once a non-`NULL` value is found.)
- **Common Trap:** Using `COALESCE(col, '')` in a `WHERE` clause (`WHERE COALESCE(col, '') = 'foo'`), which prevents using a regular B+ tree index on `col`.
</details>

<details>
<summary>[Advanced] 33. Explain `LATERAL` joins (`CROSS APPLY`) and when you need them.</summary>

- **Concise Answer:** A `LATERAL` join allows a subquery in the `FROM` clause to reference columns from preceding tables in the same `FROM` clause, acting like a correlated `for-each` loop.
- **Go Deeper:** The classic use case is **Top-N per group** using an index: for each `user`, fetch their 3 most recent `orders` (`SELECT u.*, o.* FROM users u LEFT JOIN LATERAL (SELECT * FROM orders WHERE user_id = u.id ORDER BY created_at DESC LIMIT 3) o ON true`). Unlike `ROW_NUMBER()`, `LATERAL` can stop after 3 index entries per user!
- **Likely Follow-Up:** What is the SQL Server equivalent of `LATERAL`? (`CROSS APPLY` / `OUTER APPLY`.)
- **Common Trap:** Using `JOIN LATERAL` when a simple `GROUP BY` or window function is faster for scanning the whole `orders` table.
</details>

<details>
<summary>[Basic] 34. What is the difference between `WHERE col IS NULL` and `WHERE col = NULL`?</summary>

- **Concise Answer:** `col IS NULL` checks whether the value is missing and returns `TRUE`/`FALSE`; `col = NULL` always evaluates to `UNKNOWN`, so `WHERE col = NULL` returns zero rows.
- **Go Deeper:** Because `NULL` means "unknown", comparing two unknowns (`NULL = NULL`) is itself `UNKNOWN`. If you want `NULL`-safe equality between two columns (treating `NULL = NULL` as `TRUE`), use standard SQL `a IS NOT DISTINCT FROM b` (PostgreSQL) or `a <=> b` (MySQL).
- **Likely Follow-Up:** Can a B+ tree index in PostgreSQL satisfy `WHERE col IS NULL`? (Yes, PostgreSQL indexes `NULL`s in B+ trees and can use an index scan for `IS NULL`.)
- **Common Trap:** Writing `WHERE col <> NULL` expecting non-null rows—it also evaluates to `UNKNOWN` and returns 0 rows.
</details>

---

### Normalisation (FDs/BCNF/Lossless)

<details>
<summary>[Basic] 35. What are Update, Insertion, and Deletion Anomalies, and how does normalisation fix them?</summary>

- **Concise Answer:** Mixing multiple entities in one table causes **insertion anomalies** (can't add a department without a student), **update anomalies** (changing dept phone requires updating many rows), and **deletion anomalies** (deleting the last student erases the department).
- **Go Deeper:** Normalisation decomposes the relation along functional dependencies so each fact is stored in *one* place, eliminating redundancy while preserving lossless reconstruction via joins.
- **Likely Follow-Up:** What is the cost of normalising? (More tables and more `JOIN`s on reads, which is why read-heavy analytics sometimes selectively denormalise.)
- **Common Trap:** Thinking normalisation only saves disk space—its primary goal is *data integrity* (preventing contradictory states).
</details>

<details>
<summary>[Basic] 36. Define Functional Dependency (FD) and Armstrong's Axioms.</summary>

- **Concise Answer:** $X \to Y$ means that if two tuples agree on attribute set $X$, they must agree on $Y$. **Armstrong's Axioms** are the three sound and complete inference rules: **Reflexivity**, **Augmentation**, and **Transitivity**.
- **Go Deeper:**
  - *Reflexivity:* $Y \subseteq X \implies X \to Y$ (trivial FD).
  - *Augmentation:* $X \to Y \implies XZ \to YZ$.
  - *Transitivity:* $X \to Y \land Y \to Z \implies X \to Z$.
  From these, we derive Union, Decomposition, and Pseudotransitivity, allowing us to compute the full closure $F^+$ or attribute closure $X^+$.
- **Likely Follow-Up:** Can you infer FDs from a single table snapshot (instance)? (No—you can *disprove* an FD with a counterexample row, but you can only *prove* an FD from domain semantics/schema rules.)
- **Common Trap:** Assuming $X \to Y$ implies $Y \to X$ (FDs are directional, not symmetric).
</details>

<details>
<summary>[Basic] 37. Walk through 1NF, 2NF, 3NF, and BCNF with one concrete progression.</summary>

- **Concise Answer:** **1NF** enforces atomic values; **2NF** removes partial dependencies on composite keys; **3NF** removes transitive dependencies of non-prime attributes; **BCNF** requires every non-trivial FD's LHS to be a superkey.
- **Go Deeper:**
  - *1NF:* Split `phones = "111, 222"` into separate rows/table.
  - *2NF:* In `(student_id, course_id, student_name)`, `student_id -> student_name` is a partial dependency $\to$ move `student_name` to `Students`.
  - *3NF:* In `(emp_id, dept_id, dept_name)`, `emp_id -> dept_id -> dept_name` is transitive $\to$ move `dept_name` to `Departments`.
  - *BCNF:* In `(student, subject, teacher)` where `(student, subject) -> teacher` and `teacher -> subject`, `teacher` is not a superkey (violates BCNF even though `subject` is prime, so it was in 3NF).
- **Likely Follow-Up:** Is a table with only single-attribute candidate keys automatically in 2NF? (Yes, because a single-attribute key has no proper non-empty subset to partially depend on.)
- **Common Trap:** Thinking 2NF means "no composite keys"—composite keys are completely fine in 2NF/BCNF as long as non-prime attributes depend on the *whole* key.
</details>

<details>
<summary>[Intermediate] 38. Compare 3NF vs BCNF: what is the fundamental trade-off?</summary>

- **Concise Answer:** **BCNF** eliminates *all* FD-based redundancy, whereas **3NF** allows a small amount of redundancy (when the RHS is a prime attribute) in order to guarantee **both lossless join and dependency preservation**.
- **Go Deeper:** Every relation has a lossless, dependency-preserving 3NF decomposition (via Bernstein's synthesis algorithm). By contrast, some schemas (like `(student, subject, teacher)` with `(student, subject) -> teacher` and `teacher -> subject`) *cannot* be decomposed into BCNF without breaking dependency preservation—checking `(student, subject) -> teacher` now requires joining two tables.
- **Likely Follow-Up:** Which one do practitioners usually prefer when that conflict occurs? (Often 3NF with an extra constraint/index, or BCNF if update anomalies on `teacher -> subject` are worse than join-checking the uniqueness constraint.)
- **Common Trap:** Claiming BCNF is *always* dependency-preserving.
</details>

<details>
<summary>[Intermediate] 39. What is a Lossless-Join Decomposition, and how do you test it?</summary>

- **Concise Answer:** A decomposition of $R$ into $(R_1, R_2)$ is **lossless** if $R_1 \bowtie R_2 = R$ (no spurious extra tuples are created). It is lossless iff $(R_1 \cap R_2) \to R_1$ or $(R_1 \cap R_2) \to R_2$ holds in $F^+$.
- **Go Deeper:** Notice the condition requires the common attributes ($R_1 \cap R_2$) to be a **superkey** of at least one of the decomposed tables. If $R_1 \cap R_2 = \emptyset$, the join becomes a Cartesian product and is lossy! For $k$-way decompositions, use the **Chase algorithm** (tableau test).
- **Likely Follow-Up:** Does "lossless" mean "no rows are lost"? (Actually, lossy joins *gain* fake/spurious rows when joining back, losing the exact information of which pairs belonged together!)
- **Common Trap:** Thinking a lossy decomposition drops rows—it actually generates *spurious* rows on natural join.
</details>

<details>
<summary>[Intermediate] 40. What is a Dependency-Preserving Decomposition, and why does it matter?</summary>

- **Concise Answer:** A decomposition preserves $F$ if every FD in $F$ can be checked within a single decomposed table (i.e., $(F_1 \cup F_2 \cup \dots \cup F_k)^+ = F^+$) without performing expensive joins on every write.
- **Go Deeper:** If an FD spans two tables after decomposition, the DBMS cannot enforce it with a local `UNIQUE` constraint; it would need cross-table triggers or assertions, which are slow and hard to maintain.
- **Likely Follow-Up:** How do you test dependency preservation without computing the entire $F^+$? (For each $X \to Y \in F$, compute $X^+$ using only the projected FDs $F_i$ iteratively; if $Y \subseteq X^+$, that FD is preserved.)
- **Common Trap:** Checking only $F_i \subseteq F$ instead of $( \bigcup F_i )^+ = F^+$—an FD doesn't have to appear verbatim in one $R_i$ as long as it is *implied* by the union of local FDs.
</details>

<details>
<summary>[Intermediate] 41. What is a Canonical Cover (Minimal Cover) $F_c$ of a set of FDs, and how do you compute it?</summary>

- **Concise Answer:** A canonical cover $F_c$ is an equivalent, minimal set of FDs with single-attribute RHS, no extraneous attributes on the LHS, and no redundant FDs.
- **Go Deeper:** Three steps:
  1. **Decompose RHS:** Turn $A \to BC$ into $A \to B, A \to C$.
  2. **Remove extraneous LHS attributes:** For $AB \to C$, if $A^+ \supseteq C$ (using current $F$), then $B$ is extraneous; drop it.
  3. **Remove redundant FDs:** For each $X \to Y$, temporarily delete it and compute $X^+$; if $Y \subseteq X^+$ still holds, the FD is redundant.
- **Likely Follow-Up:** Is the canonical cover unique? (No—the order in which you test redundant FDs can yield different, equally valid minimal covers.)
- **Common Trap:** Removing an extraneous attribute from the LHS without checking closure against the *current* FD set.
</details>

<details>
<summary>[Intermediate] 42. What is 4NF and a Multivalued Dependency (MVD)?</summary>

- **Concise Answer:** An **MVD** $X \twoheadrightarrow Y$ occurs when $X$ determines a set of $Y$ values independently of $Z$ (the rest of the table). **4NF** requires that for every non-trivial MVD $X \twoheadrightarrow Y$, $X$ is a superkey.
- **Go Deeper:** Classic example: `Employee(emp_id, skill, language)` where an employee's skills and spoken languages are independent. To avoid storing the Cartesian product (`skills × languages`), `emp_id ->> skill` and `emp_id ->> language` violate 4NF (since `emp_id` is not a superkey). Decompose into `EmpSkill(emp_id, skill)` and `EmpLang(emp_id, language)`.
- **Likely Follow-Up:** Is every 4NF table also in BCNF? (Yes, because every FD $X \to Y$ is also an MVD $X \twoheadrightarrow Y$.)
- **Common Trap:** Confusing a composite primary key `(emp_id, skill, language)` (which is already in BCNF!) with being free of anomalies—all-key tables can still violate 4NF.
</details>

<details>
<summary>[Advanced] 43. What is 5NF (Project-Join Normal Form / PJNF)?</summary>

- **Concise Answer:** A relation is in **5NF** if every non-trivial **join dependency** $*(R_1, R_2, \dots, R_n)$ is implied by its candidate keys.
- **Go Deeper:** 5NF handles rare cyclic 3-way constraints—for example, `Agent–Company–Product` where "if Agent $A$ represents Company $C$, Company $C$ makes Product $P$, and Agent $A$ sells Product $P$, then $(A, C, P)$ must be in the table." You cannot decompose it into 2 tables losslessly, only into 3 binary projections: `(Agent, Company)`, `(Company, Product)`, `(Agent, Product)`.
- **Likely Follow-Up:** Why do we rarely go beyond BCNF/4NF in practice? (5NF cyclic join dependencies are rare in business domains and 3-way joins on every read are costly.)
- **Common Trap:** Thinking 5NF is just "splitting a 3-column table into 2 tables"—that's 4NF; 5NF specifically addresses *3+ way* join dependencies that cannot be decomposed in pairs.
</details>

<details>
<summary>[Intermediate] 44. How do you find all Candidate Keys of a relation $R$ given FDs $F$?</summary>

- **Concise Answer:** Identify **Core attributes** (attributes appearing *only on the LHS* or *not at all* in $F$), which must belong to every candidate key; compute $\text{Core}^+$, and if $\ne R$, test adding subsets of mixed (LR) attributes.
- **Go Deeper:** Attributes appearing *only on the RHS* (R-only) can never be part of any minimal candidate key because they don't determine anything else. Once a superkey $K$ is found, never test supersets of $K$ (since they won't be minimal).
- **Likely Follow-Up:** What is the maximum number of candidate keys a relation with $n$ attributes can have? ($\binom{n}{\lfloor n/2 \rfloor}$, by Sperner's theorem.)
- **Common Trap:** Stopping after finding *one* candidate key—a prime attribute belongs to *any* candidate key, so missing a second candidate key breaks 2NF/3NF classification.
</details>

<details>
<summary>[Intermediate] 45. When is controlled Denormalisation justified?</summary>

- **Concise Answer:** Denormalisation is justified when read latency on hot paths is dominated by multi-table joins or aggregations, and the application can tolerate either stale/eventual consistency or higher write complexity.
- **Go Deeper:** Common patterns include storing pre-computed aggregates (`order_total` on `Orders`), duplicating immutable snapshots (`unit_price` on `OrderItems` at purchase time—which is actually *required* domain modelling, not even denormalisation!), or maintaining materialised views. Always measure with `EXPLAIN ANALYZE` and try indexing/covering indexes *before* denormalising.
- **Likely Follow-Up:** How do you keep denormalised counters (like `comment_count`) consistent? (Transactional updates in the same DB transaction, triggers, or async CDC/event consumers with periodic reconciliation.)
- **Common Trap:** Denormalising prematurely before adding proper indexes or testing query plans.
</details>

<details>
<summary>[Basic] 46. What is a Transitive Dependency?</summary>

- **Concise Answer:** A dependency $X \to Z$ derived via $X \to Y$ and $Y \to Z$, where $Y$ is not a candidate key and $Z$ is a non-prime attribute (and $Y \not\to X$).
- **Go Deeper:** 3NF specifically forbids transitive dependencies of non-prime attributes on candidate keys. For example, `emp_id -> zip_code -> city` allows updating `city` for one employee without updating others, creating update anomalies.
- **Likely Follow-Up:** If $Y$ *is* a candidate key (e.g., `emp_id -> ssn -> name`), does it violate 3NF? (No, because `ssn` is a superkey!)
- **Common Trap:** Calling `A -> B -> C` a violation of 3NF when `C` is a prime attribute—3NF explicitly permits $Y \to C$ if $C$ is prime.
</details>

<details>
<summary>[Basic] 47. What is a Partial Dependency?</summary>

- **Concise Answer:** A functional dependency $X \to A$ where $A$ is a non-prime attribute and $X$ is a *proper subset* of some candidate key.
- **Go Deeper:** Partial dependencies can only exist when at least one candidate key is composite (2+ attributes). Eliminating them moves a 1NF table into 2NF.
- **Likely Follow-Up:** If $X$ is a proper subset of candidate key $K_1$, *and* $X$ is itself a candidate key $K_2$? (Impossible—by definition, no candidate key can be a proper subset of another candidate key!)
- **Common Trap:** Calling $A \to B$ a partial dependency when $A$ is not part of *any* candidate key (that's a transitive dependency, a 3NF violation, not a 2NF violation).
</details>

<details>
<summary>[Intermediate] 48. What is the BCNF Decomposition Algorithm, and why can it lose dependencies?</summary>

- **Concise Answer:** Repeatedly find a violating FD $X \to Y$ (where $X$ is not a superkey), split $R$ into $R_1 = X^+$ (or $XY$) and $R_2 = R - (Y - X)$, and recurse on both until all tables are in BCNF.
- **Go Deeper:** Because $X$ is common to both $R_1$ and $R_2$ and $X \to R_1$, every split is guaranteed **lossless**. However, if another FD's attributes get split across $R_1$ and $R_2$ without its LHS residing in one table, that FD is no longer locally checkable.
- **Likely Follow-Up:** Does choosing a different violating FD first change the final BCNF tables? (Yes—different split orders can produce different valid BCNF schemas.)
- **Common Trap:** Splitting into $X \cup Y$ and $R - Y$ *without keeping $X$* in the second table—that loses the join key and makes the decomposition lossy!
</details>

<details>
<summary>[Intermediate] 49. What is Bernstein's 3NF Synthesis Algorithm?</summary>

- **Concise Answer:** Compute a canonical cover $F_c$, create one relation $XY$ for each FD $X \to Y \in F_c$ (grouping same LHS), and if no relation contains a candidate key of $R$, add one relation containing any candidate key.
- **Go Deeper:** Grouping by identical LHS ($X \to A$ and $X \to B$ become $XAB$) reduces table count, and eliminating redundant subset relations keeps the schema minimal. Adding a candidate key table guarantees **losslessness**, while keeping every FD in $F_c$ inside its own table guarantees **dependency preservation**.
- **Likely Follow-Up:** Why do we need a canonical cover *before* synthesising 3NF tables? (Without a canonical cover, extraneous attributes or redundant FDs would create unnecessary tables or leave partial/transitive dependencies.)
- **Common Trap:** Forgetting the final step: adding a candidate key relation when none of the FD-derived tables contains a candidate key of $R$.
</details>

<details>
<summary>[Advanced] 50. How do you compute the projection of FDs $F$ onto a decomposed relation $R_i$?</summary>

- **Concise Answer:** For every non-empty subset $X \subseteq R_i$, compute $X^+$ under $F$, and emit $X \to (X^+ \cap R_i) - X$.
- **Go Deeper:** Simply filtering FDs in $F$ whose attributes all lie in $R_i$ is **wrong**! For example, if $F = \{A \to B, B \to C\}$ and $R_1 = (A, C)$, neither FD in $F$ lies inside $(A, C)$, yet $A \to C$ holds in $R_1$ via transitivity ($A^+ = ABC$, $A^+ \cap AC = AC \implies A \to C$).
- **Likely Follow-Up:** How do you optimise this exponential $2^{|R_i|}$ check by hand? (Skip $X$ if $X^+$ contains no new attributes in $R_i$, or if a subset of $X$ already determines all of $R_i$.)
- **Common Trap:** Checking dependency preservation by only looking at the original FDs in $F$ that fit inside $R_i$, missing transitive FDs like $A \to C$.
</details>

<details>
<summary>[Basic] 51. Is every binary (2-attribute) relation automatically in BCNF?</summary>

- **Concise Answer:** Yes! Any 2-attribute relation $R(A, B)$ is always in BCNF (and therefore also 3NF, 2NF, 1NF).
- **Go Deeper:** The only possible non-trivial FDs are $A \to B$, $B \to A$, both, or neither. If $A \to B$, then $A$ is a superkey; if $B \to A$, $B$ is a superkey; if neither, $(A, B)$ is the key and there are no non-trivial FDs. In all cases, every non-trivial FD has a superkey on the LHS.
- **Likely Follow-Up:** What about 4NF for a 2-attribute relation? (Also always in 4NF, since an MVD $A \twoheadrightarrow B$ on 2 attributes is trivial because $A \cup B = R$.)
- **Common Trap:** Trying to "normalise" a 2-column junction table further—it's already in 5NF.
</details>

<details>
<summary>[Intermediate] 52. What is the difference between a Trivial FD and a Non-Trivial FD?</summary>

- **Concise Answer:** $X \to Y$ is **trivial** if $Y \subseteq X$ (always holds in every relation), **non-trivial** if $Y \not\subseteq X$, and **completely non-trivial** if $X \cap Y = \emptyset$.
- **Go Deeper:** Normal form definitions (3NF, BCNF) only check *non-trivial* FDs—otherwise, trivial FDs like $AB \to A$ would trivially satisfy or break rules when $AB$ isn't a superkey.
- **Likely Follow-Up:** Why does $AB \to BC$ count as non-trivial? (Because $C \notin AB$, even though $B \in AB$; decomposing it gives trivial $AB \to B$ and non-trivial $AB \to C$.)
- **Common Trap:** Forgetting that 3NF/BCNF rules apply to *non-trivial* FDs only.
</details>

---

### Transactions, MVCC & Isolation

<details>
<summary>[Basic] 53. Explain ACID properties and which DBMS subsystem implements each.</summary>

- **Concise Answer:** **Atomicity** (all-or-nothing, via Undo/WAL), **Consistency** (valid state transitions, via constraints + app logic), **Isolation** (concurrent txns don't interfere, via MVCC/2PL/SSI), **Durability** (committed writes survive crashes, via WAL `fsync` + checkpoints).
- **Go Deeper:** Note that **Consistency** in ACID is largely an *invariant* property relying on Atomicity + Isolation + schema constraints (`PK`, `FK`, `CHECK`), whereas **Consistency** in CAP means *linearisability* (single-copy recency).
- **Likely Follow-Up:** Can a database have Atomicity and Durability without Isolation? (Yes, if you run all transactions serially one-by-one, though throughput would be terrible.)
- **Common Trap:** Conflating ACID Consistency (constraint/invariant validity) with CAP Consistency (linearisable reads across replicas).
</details>

<details>
<summary>[Basic] 54. Describe the lifecycle states of a transaction.</summary>

- **Concise Answer:** **Active** $\to$ **Partially Committed** (after final statement) $\to$ **Committed** (WAL flushed), or **Failed** $\to$ **Aborted** (rolled back).
- **Go Deeper:** A transaction is only *Committed* once its commit log record is durably `fsync`ed to the WAL. If a crash or `ROLLBACK` occurs while *Active* or *Partially Committed*, it transitions to *Failed* and then *Aborted* after undoing its changes.
- **Likely Follow-Up:** Can a *Committed* transaction ever be rolled back? (No—once committed, durability guarantees it persists; you must issue a new *compensating transaction*.)
- **Common Trap:** Thinking a transaction is committed as soon as the `UPDATE` statement finishes, before `COMMIT` flushes the WAL.
</details>

<details>
<summary>[Basic] 55. Compare Dirty Read, Non-Repeatable Read, Phantom Read, Lost Update, and Write Skew.</summary>

- **Concise Answer:**
  - **Dirty Read:** Reading uncommitted data.
  - **Non-Repeatable Read:** Re-reading the same row sees a newly committed update.
  - **Phantom Read:** Re-running a range query sees newly committed inserts/deletes.
  - **Lost Update:** Two txns read-modify-write the same row; second overwrites first.
  - **Write Skew:** Two txns read overlapping snapshot rows and update *disjoint* rows, breaking an invariant.
- **Go Deeper:** SQL-92 only defined the first three, which is why Snapshot Isolation (SI) was later shown by Berenson et al. (1995) to prevent dirty/non-repeatable/phantom reads while still allowing **Write Skew**!
- **Likely Follow-Up:** Give a real-world example of Write Skew. (Two on-call doctors both check `SELECT COUNT(*) WHERE on_call = true` (sees 2), and each updates *their own* row to `false`, leaving 0 doctors on call.)
- **Common Trap:** Assuming `Repeatable Read` prevents Write Skew—in Snapshot Isolation (PostgreSQL `Repeatable Read`), Write Skew is still possible!
</details>

<details>
<summary>[Intermediate] 56. Compare PostgreSQL vs MySQL (InnoDB) default isolation levels and behaviours.</summary>

- **Concise Answer:** **PostgreSQL** defaults to **Read Committed** (fresh MVCC snapshot per SQL statement); **MySQL InnoDB** defaults to **Repeatable Read** (MVCC snapshot at first consistent read + Next-Key Locks on locking reads).
- **Go Deeper:**
  - In PostgreSQL, `Read Uncommitted` behaves identically to `Read Committed` (no dirty reads); `Repeatable Read` uses Snapshot Isolation (prevents phantoms too, but allows write skew); `Serializable` uses **SSI**.
  - In MySQL InnoDB, `Repeatable Read` uses a transaction-level snapshot for plain `SELECT`s, while locking reads (`SELECT ... FOR UPDATE`, `UPDATE`, `DELETE`) use **Next-Key Locks** (record + gap lock) to prevent phantoms. `Serializable` converts plain `SELECT`s into `SELECT ... FOR SHARE` (Strict 2PL).
- **Likely Follow-Up:** In MySQL `Repeatable Read`, if Txn A does a plain `SELECT` (sees 5 rows), Txn B inserts row 6 and commits, and Txn A does `UPDATE ...` (touching row 6) and then `SELECT` again, what happens? (InnoDB's `UPDATE` locks and updates row 6, changing its `trx_id` to Txn A's ID, so Txn A's subsequent `SELECT` *now sees* row 6—a subtle InnoDB phantom quirk!)
- **Common Trap:** Claiming "Repeatable Read allows phantom reads in PostgreSQL"—PostgreSQL's Snapshot Isolation actually prevents phantom reads, though SQL-92 doesn't require it.
</details>

<details>
<summary>[Intermediate] 57. How does MVCC (Multi-Version Concurrency Control) work internally in PostgreSQL vs InnoDB?</summary>

- **Concise Answer:** MVCC keeps multiple versions of a row so readers never block writers and writers never block readers; each transaction reads only versions visible to its snapshot.
- **Go Deeper:**
  - **PostgreSQL (Append-only heap):** Updates/deletes insert a new tuple version in the heap with `xmin` (creating `xid`) and set `xmax` on the old version. Dead tuples stay in the heap until `VACUUM` reclaims them.
  - **MySQL InnoDB (In-place + Undo Log):** Updates modify the clustered index row *in place* and write the prior version into the **Undo Log**, linked via a `roll_pointer`. Old versions are purged automatically once no active snapshot needs them.
- **Likely Follow-Up:** What is the downside of PostgreSQL's append-only MVCC? (Table/index bloat and **Write Amplification**—updating one unindexed column still creates a new tuple and updates all secondary indexes unless **HOT (Heap-Only Tuple)** applies.)
- **Common Trap:** Thinking MVCC eliminates *all* locks—two writers updating the *same* row still serialise via row-level write locks!
</details>

<details>
<summary>[Intermediate] 58. What is Conflict Serialisability vs View Serialisability?</summary>

- **Concise Answer:** A schedule is **conflict-serialisable** if it can be transformed into a serial schedule by swapping non-conflicting operations (tested via an acyclic precedence graph); **view-serialisable** is slightly broader (allows blind writes) but is NP-complete to test.
- **Go Deeper:** Two operations conflict if they belong to different transactions, access the same data item, and at least one is a **write** (RW, WR, WW). Draw a directed edge $T_i \to T_j$ for each conflict where $T_i$ precedes $T_j$. If the graph has no cycles, a topological sort gives the equivalent serial order.
- **Likely Follow-Up:** Every conflict-serialisable schedule is view-serialisable, but when is the reverse false? (When a schedule has a **blind write**—writing without reading—that breaks a precedence cycle while preserving the final state and reads-from mapping.)
- **Common Trap:** Drawing precedence edges between two `READ` operations on the same item—`R-R` never conflicts!
</details>

<details>
<summary>[Intermediate] 59. What are Cascading Aborts, and what is a Strict (or Cascadeless) Schedule?</summary>

- **Concise Answer:** A **cascading abort** happens when $T_1$ aborts after $T_2$ read $T_1$'s uncommitted write, forcing $T_2$ to abort too. A **Strict schedule** prevents this by forbidding any transaction from reading or writing an item written by $T_1$ until $T_1$ commits or aborts.
- **Go Deeper:** **Recoverable** means $T_2$ commits only after $T_1$ commits; **Cascadeless (ACA)** means $T_2$ reads only committed data; **Strict** means $T_2$ neither reads nor writes uncommitted data. Strict schedules are essential in practice because they also allow simple Undo logging (restoring before-images).
- **Likely Follow-Up:** Does basic 2PL guarantee a Strict schedule? (No—basic 2PL allows releasing exclusive locks early during the shrinking phase, which can cause cascading aborts; **Strict 2PL** holds X-locks until commit.)
- **Common Trap:** Confusing *Recoverable* with *Cascadeless*—a recoverable schedule can still suffer cascading aborts if $T_2$ reads dirty data and hasn't committed yet.
</details>

<details>
<summary>[Intermediate] 60. Explain Two-Phase Locking (2PL), Strict 2PL, and Rigorous 2PL.</summary>

- **Concise Answer:** **2PL** has a *growing phase* (acquire locks, release none) and a *shrinking phase* (release locks, acquire none), guaranteeing conflict serialisability. **Strict 2PL** holds all exclusive (X) locks until commit/abort; **Rigorous 2PL** holds *all* (S and X) locks until commit/abort.
- **Go Deeper:** Holding locks until commit in Strict/Rigorous 2PL eliminates cascading aborts and guarantees that the commit order equals the serialisation order. However, 2PL does **not** prevent deadlocks, and row-level 2PL alone does not prevent **phantom reads** (which require predicate/gap locks).
- **Likely Follow-Up:** Does 2PL prevent deadlocks? (No—two transactions can acquire S-locks and both try to upgrade to X-locks, deadlocking.)
- **Common Trap:** Thinking 2PL is the same as 2PC (Two-Phase Commit)—2PL is single-node *concurrency control*; 2PC is distributed *atomic commit*.
</details>

<details>
<summary>[Intermediate] 61. How do databases detect and prevent Deadlocks?</summary>

- **Concise Answer:** Databases either **detect** deadlocks via a **Wait-For Graph** (cycle detection) and abort a victim transaction, or **prevent** them via lock timeouts, consistent lock ordering, or timestamp schemes (**Wait-Die** / **Wound-Wait**).
- **Go Deeper:**
  - **Wait-Die (non-preemptive):** Older txn waits for younger; younger dies (aborts) if requesting from older.
  - **Wound-Wait (preemptive):** Older txn wounds (aborts) younger; younger waits for older.
  Both guarantee no cycles and avoid starvation (aborted txns keep their original timestamp). PostgreSQL and InnoDB use background/on-demand Wait-For Graph cycle detection plus `lock_timeout`/`innodb_lock_wait_timeout`.
- **Likely Follow-Up:** How do you prevent deadlocks in application code? (Always lock rows/tables in a deterministic canonical order, e.g., ascending `account_id`, and keep transactions short.)
- **Common Trap:** Retrying an aborted transaction with a *brand-new* timestamp in Wait-Die/Wound-Wait—that causes **starvation**!
</details>

<details>
<summary>[Intermediate] 62. Explain Optimistic Concurrency Control (OCC) vs Pessimistic Locking (2PL).</summary>

- **Concise Answer:** **Pessimistic (2PL)** acquires locks *before* reading/writing to prevent conflicts; **OCC** lets transactions execute without locks (reading + buffering writes) and validates at commit time, aborting on conflict.
- **Go Deeper:** OCC works best under **low contention** (read-heavy workloads) because it avoids lock manager overhead and deadlocks. Under **high contention** (hot rows), OCC suffers high abort/retry storms (wasted work), making pessimistic `SELECT ... FOR UPDATE` faster.
- **Likely Follow-Up:** How do you implement OCC in a stateless web API (e.g., REST)? (Add a `version` column to the row: `UPDATE items SET qty = 5, version = version + 1 WHERE id = 1 AND version = 3`, checking `affected_rows == 1`.)
- **Common Trap:** Using OCC on a high-contention inventory counter—under flash sales, 90% of requests will fail validation and thrash.
</details>

<details>
<summary>[Intermediate] 63. Compare `SELECT ... FOR UPDATE`, `FOR SHARE`, `NOWAIT`, and `SKIP LOCKED`.</summary>

- **Concise Answer:** `FOR UPDATE` acquires exclusive row locks on selected rows; `FOR SHARE` acquires shared locks (blocks writers, allows other readers); `NOWAIT` fails immediately if locked; `SKIP LOCKED` skips already-locked rows.
- **Go Deeper:** `FOR UPDATE SKIP LOCKED` is the canonical pattern for building a **SQL-backed job queue**—multiple worker processes can concurrently pop the next available `PENDING` job without blocking each other or double-processing.
- **Likely Follow-Up:** What happens if you run `SELECT ... FOR UPDATE` inside PostgreSQL `Repeatable Read` and a selected row was already modified by another committed transaction? (PostgreSQL aborts with `ERROR: could not serialize access due to concurrent update`!)
- **Common Trap:** Using `SELECT ... FOR UPDATE` without `SKIP LOCKED` for worker queues, which serialises all workers behind the first row's lock.
</details>

<details>
<summary>[Advanced] 64. How does InnoDB's Gap Lock and Next-Key Lock prevent Phantom Reads?</summary>

- **Concise Answer:** A **Record Lock** locks an existing index entry; a **Gap Lock** locks the open interval *between* index entries; a **Next-Key Lock** combines both (interval + record), blocking concurrent inserts into the scanned range.
- **Go Deeper:** If a table has IDs `10, 20, 30` and Txn A runs `SELECT * FROM t WHERE id > 15 FOR UPDATE` under `Repeatable Read`, InnoDB places Next-Key Locks on `(10, 20]`, `(20, 30]`, and `(30, +∞)`. A concurrent `INSERT (18)` is blocked because `18` falls inside the locked gap `(10, 20)`.
- **Likely Follow-Up:** What happens if you lock by a **unique index** with an exact match (`WHERE id = 20 FOR UPDATE`)? (InnoDB downgrades the Next-Key Lock to a simple **Record Lock** on `20`, because uniqueness already prevents a duplicate `20`!)
- **Common Trap:** Thinking Gap Locks block other Gap Locks—two transactions *can* hold Gap Locks on the same gap simultaneously; Gap Locks only block *inserts* into that gap (which can still cause deadlocks when both try to insert!).
</details>

<details>
<summary>[Advanced] 65. Explain Serializable Snapshot Isolation (SSI) in PostgreSQL.</summary>

- **Concise Answer:** SSI runs on top of Snapshot Isolation without blocking readers, tracking read-write antidependencies (`SIREAD` predicate locks) and aborting transactions that form a dangerous structure (two consecutive `rw`-edges).
- **Go Deeper:** In a serialisation graph of Snapshot Isolation, any non-serialisable execution (like Write Skew) must contain a cycle with at least two adjacent **rw-antidependency** edges ($T_1 \xrightarrow{rw} T_2 \xrightarrow{rw} T_3$, meaning $T_1$ read something $T_2$ overwrote, and $T_2$ read something $T_3$ overwrote). When SSI detects this "dangerous structure" and $T_3$ commits first, it aborts one transaction with SQLSTATE `40001` (`serialization_failure`).
- **Likely Follow-Up:** What must the application do when using `Serializable` in PostgreSQL? (Implement an automatic **retry loop** for SQLSTATE `40001`, because SSI is optimistic and aborts false positives too.)
- **Common Trap:** Assuming `Serializable` in PostgreSQL uses heavy blocking locks like MySQL—PostgreSQL's SSI is non-blocking for reads and trades occasional `40001` aborts for high concurrency.
</details>

<details>
<summary>[Intermediate] 66. How do you fix a Lost Update anomaly in `Read Committed`?</summary>

- **Concise Answer:** Replace the read-modify-write pattern with an **atomic relative update** (`UPDATE accounts SET balance = balance - 100 WHERE id = 1`), use **`SELECT ... FOR UPDATE`**, or use **optimistic locking** (`WHERE version = v`).
- **Go Deeper:** In `Read Committed`, a plain `SELECT balance` followed by `UPDATE ... SET balance = 900` loses updates because two concurrent transactions both read `1000`. An atomic `UPDATE` acquires a row lock and re-reads the latest committed tuple before computing `balance - 100`.
- **Likely Follow-Up:** Does PostgreSQL's `Repeatable Read` prevent Lost Update automatically? (Yes—if two txns try to update the same row, the second one aborts with `could not serialize access due to concurrent update`—first-committer-wins.)
- **Common Trap:** Relying on `Repeatable Read` in *MySQL* with a plain `SELECT` + blind `UPDATE ... SET balance = 900`—MySQL's `Repeatable Read` does *not* abort on first-committer-wins; the second `UPDATE` waits for the lock and then overwrites the first!
</details>

<details>
<summary>[Intermediate] 67. What is Intention Locking (`IS`, `IX`, `SIX`) in Multiple Granularity Locking?</summary>

- **Concise Answer:** Intention locks are lightweight table-level markers indicating a transaction intends to acquire row/page-level Shared (`IS`) or Exclusive (`IX`) locks below, allowing fast conflict checks without scanning all row locks.
- **Go Deeper:** If $T_1$ holds a row X-lock, it first acquires `IX` on the table. If $T_2$ wants a table-wide `S` lock (`LOCK TABLE ... IN SHARE MODE`), it checks the table-level compatibility matrix: `S` conflicts with `IX`, so $T_2$ immediately waits without inspecting millions of rows.
- **Likely Follow-Up:** Are `IX` and `IX` compatible at the table level? (Yes! Two transactions can both hold `IX` on a table while locking *different* rows.)
- **Common Trap:** Thinking `IS`/`IX` locks block row-level operations—they only coordinate *coarse* (table) vs *fine* (row) locks.
</details>

<details>
<summary>[Intermediate] 68. What is Transaction ID (XID) Wraparound in PostgreSQL?</summary>

- **Concise Answer:** PostgreSQL uses 32-bit unsigned transaction IDs ($\sim 4.2$ billion, with half in the past/future); if old tuples aren't **frozen** by `VACUUM` within ~2 billion transactions, new transactions would appear "older" than old data, making data vanish.
- **Go Deeper:** To prevent wraparound, `autovacuum` freezes old committed tuples (`HEAP_XMIN_FROZEN`), marking them unconditionally visible to all future transactions. If `autovacuum` falls behind, PostgreSQL emits warnings and eventually refuses new writes to protect data integrity.
- **Likely Follow-Up:** How do long-running idle-in-transaction sessions worsen XID wraparound? (They pin the oldest active `xmin`, preventing `VACUUM` from reclaiming or freezing newer tuples.)
- **Common Trap:** Disabling `autovacuum` in PostgreSQL to "save CPU"—it eventually leads to massive bloat and forced emergency shutdowns for XID wraparound.
</details>

<details>
<summary>[Basic] 69. What is a `SAVEPOINT` and how does it differ from nested transactions?</summary>

- **Concise Answer:** A `SAVEPOINT` marks a named point inside a transaction to which you can partially roll back (`ROLLBACK TO SAVEPOINT sp`), whereas true nested transactions would commit independently.
- **Go Deeper:** Even after `ROLLBACK TO SAVEPOINT sp`, nothing is durable until the outer transaction executes `COMMIT`. In PostgreSQL, excessive `SAVEPOINT`s (subtransactions) inside a single transaction can hurt performance once a session exceeds 64 active subtransactions (`SubtransSLRU` contention).
- **Likely Follow-Up:** What happens if the outer transaction executes `ROLLBACK`? (All changes, including work before and after the savepoint, are discarded.)
- **Common Trap:** Using `SAVEPOINT` inside tight loops in PostgreSQL (e.g., 10,000 `BEGIN...EXCEPTION` blocks in PL/pgSQL), causing severe `Subtrans` lock contention.
</details>

<details>
<summary>[Intermediate] 70. Explain Timestamp Ordering (T/O) Concurrency Control and Thomas's Write Rule.</summary>

- **Concise Answer:** Each transaction gets a unique timestamp $TS(T_i)$ at start; conflicting operations that violate timestamp order ($TS(T_i) < W\text{-}TS(X)$ or $R\text{-}TS(X)$) cause $T_i$ to abort and restart.
- **Go Deeper:** **Thomas's Write Rule** optimises obsolete writes: if $T_i$ tries to write $X$ when $TS(T_i) < W\text{-}TS(X)$ (a newer write already happened) and $TS(T_i) \ge R\text{-}TS(X)$, $T_i$'s write can be *safely ignored* instead of aborting $T_i$ (yielding view-serialisable schedules).
- **Likely Follow-Up:** Why do pure Timestamp Ordering protocols still need Strictness or Commit-Wait? (Because reading an uncommitted write from an older transaction can cause cascading aborts.)
- **Common Trap:** Confusing Timestamp Ordering (non-locking, aborts on out-of-order access) with 2PL (locking, waits on conflicts).
</details>

<details>
<summary>[Advanced] 71. Why do long-running `SELECT` queries hurt OLTP write performance in MVCC?</summary>

- **Concise Answer:** A long-running `SELECT` holds an open snapshot with an old `xmin`, preventing `VACUUM` (PostgreSQL) or Purge (InnoDB) from cleaning up dead tuples/undo logs created after that snapshot started.
- **Go Deeper:** This causes heap bloat, larger index scans (visiting dead tuples), and undo tablespace growth—degrading latency for *all* concurrent OLTP queries. Solution: route analytical queries to a **read replica**, or set `statement_timeout` / `idle_in_transaction_session_timeout`.
- **Likely Follow-Up:** In PostgreSQL streaming replication, what happens if a long query runs on a *read replica*? (Either replication pauses/lags, or the primary's `hot_standby_feedback` retains dead tuples, or the replica cancels the query after `max_standby_streaming_delay`.)
- **Common Trap:** Assuming a read-only `SELECT` is "free" in MVCC because it takes no row locks.
</details>

<details>
<summary>[Intermediate] 72. What is Snapshot Isolation (SI), and why is it NOT equivalent to Serializable?</summary>

- **Concise Answer:** Snapshot Isolation gives each transaction a consistent snapshot from its start time and enforces **first-committer-wins** on write-write conflicts, preventing dirty, non-repeatable, and phantom reads—but it still allows **Write Skew**.
- **Go Deeper:** Because first-committer-wins only checks *write-write* intersections, two transactions reading the same snapshot and writing *disjoint* rows never collide on a write lock, producing a non-serialisable state.
- **Likely Follow-Up:** How can you prevent Write Skew *without* switching to `Serializable`? (Use `SELECT ... FOR UPDATE` on the read set, or materialise a shared parent/lock row so both transactions write to the same row.)
- **Common Trap:** Assuming `Repeatable Read` in PostgreSQL is `Serializable` just because it prevents phantoms.
</details>

<details>
<summary>[Intermediate] 73. What is the difference between `READ COMMITTED` snapshot behaviour in PostgreSQL and `UPDATE` re-evaluation (`EvalPlanQual`)?</summary>

- **Concise Answer:** In PostgreSQL `Read Committed`, if an `UPDATE` waits on a locked row and the lock holder commits, the `UPDATE` re-evaluates its `WHERE` clause against the **newly committed** version of that row (`EvalPlanQual`).
- **Go Deeper:** If the newly committed row still matches the `WHERE` predicate, it is updated; if it no longer matches (e.g., `status` changed from `'PENDING'` to `'DONE'`), it is skipped. Note that PostgreSQL does *not* restart the entire statement—only that specific row is re-checked.
- **Likely Follow-Up:** What happens in `Repeatable Read` in the exact same scenario? (Instead of re-evaluating, PostgreSQL immediately throws `could not serialize access due to concurrent update` and aborts.)
- **Common Trap:** Assuming `UPDATE ... WHERE status = 'PENDING'` in `Read Committed` uses stale snapshot values for the row it just locked.
</details>

<details>
<summary>[Basic] 74. Why should database connections be pooled (e.g., PgBouncer, HikariCP)?</summary>

- **Concise Answer:** Creating a new DB connection involves TCP/TLS handshakes, authentication, and backend process/thread allocation; pooling reuses warm connections and caps concurrency to avoid CPU/lock thrashing.
- **Go Deeper:** In PostgreSQL, each connection spawns a dedicated OS process (~5–10 MB RAM + context-switching overhead). Running 2,000 active connections on a 16-core DB degrades throughput severely compared to 50–100 pooled connections via PgBouncer in **transaction pooling** mode.
- **Likely Follow-Up:** What breaks in PgBouncer *transaction pooling* mode? (Session-level state like `SET` variables, prepared statements unless configured, `LISTEN`/`NOTIFY`, and advisory session locks.)
- **Common Trap:** Setting the pool size too high (`max_connections = 1000`) instead of keeping active connections proportional to `(2 * CPU_cores) + disk_spindles`.
</details>

---

### WAL & ARIES Recovery

<details>
<summary>[Basic] 75. What is Write-Ahead Logging (WAL), and why does it make commits fast?</summary>

- **Concise Answer:** WAL requires that every modification's log record be flushed to durable storage *before* its dirty data page is written to disk. This turns random page writes at commit time into a fast, sequential append-only log flush.
- **Go Deeper:** Without WAL, committing a transaction that modified 20 scattered B+ tree pages would require 20 synchronous random disk writes (and partial-write tearing on crash). With WAL, only the sequential WAL buffer needs `fsync` on `COMMIT`; the 20 dirty pages stay in the buffer pool and are flushed lazily in the background.
- **Likely Follow-Up:** What is `pageLSN` and `flushedLSN`? (Every data page stores `pageLSN` = LSN of the latest log record that modified it; the buffer pool manager ensures a page cannot be evicted/flushed until `pageLSN <= flushedLSN`.)
- **Common Trap:** Thinking WAL *replaces* the data files—WAL is an append-only redo/undo journal; dirty pages still get checkpointed/flushed to data files asynchronously.
</details>

<details>
<summary>[Basic] 76. Explain the Steal / No-Force buffer pool policy and how it maps to Undo and Redo.</summary>

- **Concise Answer:** **Steal** allows the buffer pool to evict uncommitted dirty pages to disk (requiring **Undo** on crash/abort); **No-Force** avoids flushing all dirty pages at `COMMIT` (requiring **Redo** on crash).
- **Go Deeper:**
  - *Force* at commit would kill commit latency with random I/O.
  - *No-Steal* would pin uncommitted pages in RAM, failing if a large transaction exceeds buffer pool size.
  Therefore, almost all modern RDBMSs (PostgreSQL, InnoDB, SQL Server, Oracle) use **Steal + No-Force**, paired with WAL/ARIES for both Undo and Redo.
- **Likely Follow-Up:** Does PostgreSQL need an Undo phase in WAL recovery? (No! Because PostgreSQL's MVCC keeps old tuple versions in the heap and marks uncommitted `xmin`s as invisible via the commit log `pg_xact`, PostgreSQL only needs **Redo** on crash recovery—no Undo log!)
- **Common Trap:** Assuming *No-Force* means nothing is written to disk on `COMMIT`—the **WAL** *must* be forced (`fsync`ed) on `COMMIT`, just not the dirty data pages!
</details>

<details>
<summary>[Intermediate] 77. Walk through the three phases of ARIES crash recovery.</summary>

- **Concise Answer:**
  1. **Analysis:** Scans forward from the last checkpoint to rebuild the **Transaction Table** (active/loser txns) and **Dirty Page Table** (`recLSN`s).
  2. **Redo:** Scans forward from `min(recLSN)` and **repeats history** for *all* logged updates (even uncommitted ones) where `pageLSN < LSN`.
  3. **Undo:** Scans backward from the end of the WAL, rolling back all **loser** transactions and writing **CLRs**.
- **Go Deeper:** Why does ARIES Redo *even uncommitted* transactions ("repeating history")? Because it restores the exact physical page state at the moment of the crash, making physical/physiological Undo safe and allowing CLRs to work cleanly even if another crash occurs mid-recovery.
- **Likely Follow-Up:** What is `RedoLSN`? (`min(recLSN)` across all entries in the Dirty Page Table reconstructed during Analysis—the earliest point where a dirty page might not have been flushed to disk.)
- **Common Trap:** Thinking Redo only replays *committed* transactions—in ARIES, Redo replays *everything* since `RedoLSN`, and Undo then reverses the losers.
</details>

<details>
<summary>[Intermediate] 78. What is a Compensation Log Record (CLR), and why does `UndoNextLSN` prevent infinite recovery loops?</summary>

- **Concise Answer:** A **CLR** is a redo-only log record written when undoing an update; its `UndoNextLSN` points directly to the `prevLSN` of the undone record, skipping already-undone work if the system crashes again during recovery.
- **Go Deeper:** Suppose $T_1$ wrote LSNs `10 -> 20 -> 30` and crashed. During Undo, recovery undoes `30` and writes CLR `40` with `UndoNextLSN = 20`. If power fails right after `40` is flushed, the next recovery's Redo replays `40` (restoring the undone state), and its Undo jumps directly from `40` to `20` via `UndoNextLSN`, never undoing `30` twice!
- **Likely Follow-Up:** Are CLRs ever undone? (Never—CLRs are redo-only records.)
- **Common Trap:** Thinking Undo erases log records from the WAL—WAL is strictly append-only; Undo *appends* CLRs.
</details>

<details>
<summary>[Intermediate] 79. Compare Sharp Checkpoints vs Fuzzy Checkpoints in ARIES.</summary>

- **Concise Answer:** A **sharp checkpoint** pauses all transactions and flushes every dirty page before writing the checkpoint record; a **fuzzy checkpoint** (ARIES) writes `BEGIN_CHECKPOINT` and `END_CHECKPOINT` containing only the Transaction Table and Dirty Page Table *without* freezing active transactions or flushing all dirty pages at once.
- **Go Deeper:** Dirty pages are flushed gradually in the background by page-cleaner threads. The fuzzy checkpoint simply records the current `DirtyPageTable` (`recLSN`s) and `TransactionTable` so Analysis knows where to start. The WAL `MasterRecord` is updated only after `END_CHECKPOINT` is written.
- **Likely Follow-Up:** How does checkpoint frequency affect recovery time vs normal runtime? (Frequent checkpoints keep `RedoLSN` recent so crash recovery is fast, at the cost of extra background page-flushing I/O.)
- **Common Trap:** Thinking a fuzzy checkpoint guarantees all dirty pages up to that LSN are on disk—it only records *which* pages are dirty and their `recLSN`.
</details>

<details>
<summary>[Intermediate] 80. Explain Physical vs Logical vs Physiological Logging.</summary>

- **Concise Answer:** **Physical logging** records exact byte-level before/after page images; **logical logging** records high-level operations (e.g., "insert key 42"); **physiological logging** (used by ARIES) is physical-to-a-page and logical-within-a-page (e.g., "page 17, slot 3: insert tuple").
- **Go Deeper:** Pure logical logging fails if a crash leaves a B+ tree page split half-done (structural inconsistency). Pure physical logging bloats the WAL when a compact B+ tree slot shift moves dozens of tuples. Physiological logging avoids both: page-level addressing keeps recovery local to one page, while intra-page slot operations stay compact.
- **Likely Follow-Up:** Why does PostgreSQL enable `full_page_writes = on` after a checkpoint? (To prevent **torn pages**—if an 8 KB OS/disk write tears mid-4 KB sector on crash, a physiological delta cannot be applied to a corrupted page, so the first modification after a checkpoint logs the full 8 KB page image!)
- **Common Trap:** Disabling `full_page_writes` in PostgreSQL without battery-backed/atomic 8 KB hardware—a power loss mid-page-write will silently corrupt the database.
</details>

<details>
<summary>[Intermediate] 81. What is a Torn Page (Partial Page Write), and how do PostgreSQL and MySQL InnoDB prevent it?</summary>

- **Concise Answer:** A **torn page** occurs when a crash interrupts flushing an 8 KB/16 KB DB page to 4 KB OS/disk sectors, leaving half-new, half-old bytes on disk. PostgreSQL prevents it via **`full_page_writes`** in WAL; InnoDB prevents it via the **Doublewrite Buffer**.
- **Go Deeper:**
  - **PostgreSQL:** Logs a Full-Page Image (FPI) into WAL the *first* time a page is dirtied after each checkpoint. On crash, Redo overwrites the torn page with the intact FPI first.
  - **InnoDB:** Writes dirty 16 KB pages sequentially to a contiguous **doublewrite buffer** on disk (`fsync`), and *then* writes them to their scattered tablespace locations. On crash, if a page checksum fails, InnoDB restores the intact copy from the doublewrite buffer.
- **Likely Follow-Up:** When is it safe to disable the Doublewrite Buffer in InnoDB? (Only on filesystems with atomic 16 KB writes or copy-on-write semantics like ZFS, though verify hardware/driver guarantees first.)
- **Common Trap:** Thinking `fsync()` alone prevents torn pages—`fsync()` flushes OS buffers, but a power loss mid-write across multiple 512B/4KB sectors can still tear a 16 KB page.
</details>

<details>
<summary>[Intermediate] 82. What is Shadow Paging, and why don't modern OLTP DBMSs use it?</summary>

- **Concise Answer:** **Shadow paging** maintains a *current* page table and an immutable *shadow* page table; updates copy-on-write to new disk pages, and `COMMIT` atomically flips the root pointer. Modern OLTP engines prefer WAL because shadow paging fragments contiguous data and struggles with high concurrency.
- **Go Deeper:** While shadow paging needs no Undo/Redo logs for single-user crashes, every update scatters modified pages across disk (destroying sequential clustering for range scans) and requires copying/updating internal page-table directories on every commit. (Note: **LMDB** and **Btrfs/ZFS** use modern B+ tree copy-on-write variants, often for read-heavy or filesystem workloads.)
- **Likely Follow-Up:** How does shadow paging handle concurrent transactions? (Poorly—if two transactions modify different rows on the same page or share a page table, committing one risks committing or stalling the other.)
- **Common Trap:** Claiming shadow paging is completely obsolete—it's rare in general RDBMSs, but copy-on-write B-trees are actively used in embedded K/V stores like LMDB and BoltDB.
</details>

<details>
<summary>[Intermediate] 83. Explain Point-in-Time Recovery (PITR) using Base Backups and WAL Archiving.</summary>

- **Concise Answer:** PITR combines a periodic **physical base backup** (`pg_basebackup` / `xtrabackup`) with continuous **archived WAL/binlog segments**, allowing recovery to any exact timestamp or LSN before a disaster (e.g., accidental `DROP TABLE`).
- **Go Deeper:** To restore to `14:05:00`, you restore the last base backup taken *before* `14:05:00`, configure `recovery_target_time = '14:05:00'`, and replay archived WAL segments forward until that timestamp, stopping just before the bad transaction.
- **Likely Follow-Up:** Why doesn't logical `pg_dump` / `mysqldump` alone give you PITR? (A dump is a single snapshot—any writes between the nightly dump and a crash at 3 PM would be lost without archived WAL/binlogs.)
- **Common Trap:** Relying on replication alone as a "backup"—an accidental `DROP TABLE` or `DELETE` without `WHERE` replicates to all replicas in milliseconds!
</details>

<details>
<summary>[Intermediate] 84. What is `fsync` vs OS Page Cache, and what happens if `synchronous_commit = off` (PG) or `innodb_flush_log_at_trx_commit = 2` (MySQL)?</summary>

- **Concise Answer:** Normally `COMMIT` calls `fsync()` to flush the WAL from OS cache to physical disk. Relaxing this (`synchronous_commit = off` or `innodb_flush_log_at_trx_commit = 2` or `0`) returns `COMMIT` immediately after writing to the OS buffer, trading up to ~1 second of recent commits for much higher write throughput.
- **Go Deeper:** Crucially, even with `synchronous_commit = off` in PostgreSQL, the database **never corrupts**—you only risk losing the last ~200–600 ms of committed transactions on a power failure (atomicity and consistency remain intact). With `innodb_flush_log_at_trx_commit = 2`, if *mysqld* crashes (OS stays up), 0 commits are lost because they're in the OS page cache; only an *OS/power crash* loses up to 1s.
- **Likely Follow-Up:** When is `synchronous_commit = off` acceptable? (High-volume telemetry, clickstreams, or session caches—never for financial ledgers.)
- **Common Trap:** Thinking `synchronous_commit = off` causes database corruption—it only relaxes **Durability** (last few hundred milliseconds of commits), not Atomicity.
</details>

<details>
<summary>[Intermediate] 85. What is Group Commit in WAL?</summary>

- **Concise Answer:** **Group Commit** batches WAL flush (`fsync`) calls from multiple concurrently committing transactions into a single physical disk `fsync`, amortising disk latency across dozens of commits.
- **Go Deeper:** If a single `fsync` takes 1 ms, sequential commits cap at 1,000 TPS. With Group Commit, 50 concurrent sessions writing to the WAL buffer share *one* `fsync` call, jumping throughput to 50,000 TPS while keeping full ACID durability.
- **Likely Follow-Up:** What happens in MySQL when both `innodb_flush_log_at_trx_commit = 1` and `sync_binlog = 1` are enabled? (MySQL uses **Binary Log Group Commit (BLGC)** to group-flush both the InnoDB redo log and the server binary log together.)
- **Common Trap:** Assuming you must disable `fsync` to scale concurrent `COMMIT`s—Group Commit scales concurrent ACID commits without sacrificing durability.
</details>

<details>
<summary>[Advanced] 86. Compare InnoDB Redo Log vs MySQL Binary Log (binlog) and why 2-Phase Commit is needed internally.</summary>

- **Concise Answer:** The **InnoDB Redo Log** is engine-level physical/physiological logging for crash recovery; the **MySQL Binlog** is server-level logical/row event logging for replication and PITR. Internal **XA/2PC** keeps them consistent on crash.
- **Go Deeper:** Without internal 2PC, if InnoDB flushed the Redo Log and crashed before writing the Binlog, the primary would have the transaction while replicas would never receive it (or vice versa). During `COMMIT`: (1) InnoDB prepares redo log, (2) server writes + `fsync`s binlog, (3) InnoDB writes commit mark in redo log.
- **Likely Follow-Up:** How does PostgreSQL avoid this two-log problem? (PostgreSQL has *one* unified **WAL** used for both crash recovery and physical streaming replication—and logical decoding reads directly from WAL!)
- **Common Trap:** Confusing MySQL's `binlog` (replication/PITR) with InnoDB's `redo log` (crash recovery).
</details>

<details>
<summary>[Basic] 87. What is a `LSN` (Log Sequence Number), and how is it used?</summary>

- **Concise Answer:** An LSN is a monotonically increasing byte offset/identifier assigned to each WAL record, used to order log entries, track `pageLSN` on data pages, and measure replication lag.
- **Go Deeper:** By comparing `pageLSN` against a log record's `LSN` during Redo, recovery achieves **idempotency**: if `pageLSN >= record.LSN`, that update is already on the page and is safely skipped.
- **Likely Follow-Up:** How can you check replication lag using LSNs in PostgreSQL? (Compare `pg_current_wal_lsn()` on the primary against `pg_last_wal_replay_lsn()` on the replica.)
- **Common Trap:** Thinking LSNs are reset to 0 after each checkpoint—LSNs increase monotonically across checkpoints.
</details>

<details>
<summary>[Intermediate] 88. How does PostgreSQL crash recovery differ from textbook ARIES?</summary>

- **Concise Answer:** Textbook ARIES has Analysis, Redo, and Undo phases; PostgreSQL has **only Redo** (from the last checkpoint's `REDO` pointer), because MVCC leaves old tuple versions in the heap and uncommitted `xmin`s are simply ignored via `pg_xact` (CLOG).
- **Go Deeper:** If a PostgreSQL transaction updates 10,000 rows and crashes before `COMMIT`, PostgreSQL replays the WAL records (restoring the pages), sees no `COMMIT` record in `pg_xact` for that `xid`, and treats the uncommitted tuples as dead—to be cleaned up later by `VACUUM`. No backward Undo pass or CLR chain is needed!
- **Likely Follow-Up:** Does PostgreSQL still have `ROLLBACK`? (Yes—`ROLLBACK` simply marks the `xid` as aborted in `pg_xact` in $O(1)$ time, making even huge rollbacks instant!)
- **Common Trap:** Claiming PostgreSQL uses an Undo log—InnoDB uses an Undo log; PostgreSQL uses append-only MVCC heap tuples + `pg_xact`.
</details>

<details>
<summary>[Intermediate] 89. What happens during Redo if a transaction updated a page, and then a *later* transaction deleted that page or dropped the table?</summary>

- **Concise Answer:** ARIES Redo still replays history in LSN order (unless the file/table was physically unlinked and recorded), and subsequent drop/delete log records in the WAL replay in order to bring the state back to the exact crash point.
- **Go Deeper:** In PostgreSQL, if `DROP TABLE` committed before the crash, the table's relation files may be unlinked; during Redo, if a page for a dropped/truncated relation is missing, recovery handles it cleanly without crashing.
- **Likely Follow-Up:** Why must Redo be **idempotent**? (Because a crash *during* recovery will restart Redo from the same `RedoLSN`; checking `pageLSN >= LSN` ensures no operation is applied twice.)
- **Common Trap:** Thinking Redo skips operations on pages that don't belong to committed transactions—Redo always repeats all logged history from `RedoLSN` forward.
</details>

<details>
<summary>[Advanced] 90. Explain `RPO` (Recovery Point Objective) and `RTO` (Recovery Time Objective) in DBMS disaster recovery.</summary>

- **Concise Answer:** **RPO** is the maximum acceptable data loss measured in time (e.g., 0 for synchronous replication, 5 minutes for async WAL shipping); **RTO** is the maximum acceptable downtime to restore service.
- **Go Deeper:** Achieving `RPO = 0` requires **synchronous replication** (`synchronous_commit = remote_apply/on` in PG or semi-sync in MySQL), which adds network RTT to every `COMMIT`. Achieving low `RTO` (< 30s) requires automated failover (e.g., Patroni, Orchestrator) with warm standbys rather than restoring a multi-terabyte base backup from S3.
- **Likely Follow-Up:** Why can't you get `RPO = 0` with asynchronous replication? (Because the primary crashes before shipping the last committed WAL bytes to the replica.)
- **Common Trap:** Confusing RPO (how much *data* you can lose) with RTO (how long *downtime* lasts).
</details>

---

### B+ Trees & Indexing

<details>
<summary>[Basic] 91. Why do databases use B+ Trees instead of Binary Search Trees (AVL/Red-Black) or standard B-Trees?</summary>

- **Concise Answer:** B+ trees match disk/SSD page sizes with high fan-out (keeping height $\le 3\text{–}4$ for millions of rows), store data/RIDs **only in leaf nodes** (maximising internal-node fan-out), and link leaves in a doubly-linked list for fast range scans.
- **Go Deeper:** A binary tree of 10M rows has height $\approx 24$ (24 random disk seeks!). A B+ tree with fan-out 500 has height $\approx 3$ ($\log_{500}(10^7) \approx 2.6$), and the root + level-1 nodes stay pinned in RAM—meaning most lookups take **1–2 disk I/Os**. Standard B-trees store record pointers in internal nodes, reducing fan-out and requiring expensive in-order tree traversal for range queries.
- **Likely Follow-Up:** Why don't we make B+ tree node size 1 MB instead of 8 KB / 16 KB? (Larger pages increase I/O transfer time, lock/latch contention, and binary-search CPU cost inside a page.)
- **Common Trap:** Saying B+ trees are $O(1)$—they are $O(\log_B N)$, though with $h \le 4$ it *feels* nearly constant-time.
</details>

<details>
<summary>[Basic] 92. Compare Clustered vs Non-Clustered (Secondary) Indexes.</summary>

- **Concise Answer:** A **clustered index** stores table rows directly in its B+ tree leaves in key order (max 1 per table); a **non-clustered index** stores `(index_key, row_pointer)` in its leaves and requires a second lookup into the table/clustered index.
- **Go Deeper:**
  - **MySQL InnoDB:** Every table *must* have a clustered index (the `PRIMARY KEY`, or first `UNIQUE NOT NULL`, or hidden 6-byte `DB_ROW_ID`). Secondary index leaves store `(sec_key, PK)`, so non-covering secondary lookups traverse **two** B+ trees!
  - **PostgreSQL:** Heap tables are *unclustered* (unordered); **all** indexes (including PK) are secondary indexes whose leaves store `(key, ctid)` pointing directly to `(page, slot)` in the heap.
- **Likely Follow-Up:** What is the downside of a wide `PRIMARY KEY` (like `VARCHAR(64)` or `UUID`) in InnoDB? (Every secondary index repeats the full PK in every leaf entry, inflating secondary index size and reducing buffer-pool efficiency.)
- **Common Trap:** Thinking PostgreSQL's `PRIMARY KEY` is a clustered index—PostgreSQL `CLUSTER` is a one-time manual sort, not a continuously maintained clustered index like InnoDB.
</details>

<details>
<summary>[Intermediate] 93. Explain the Leftmost Prefix Rule for Composite B+ Tree Indexes.</summary>

- **Concise Answer:** A composite index on `(A, B, C)` is sorted lexicographically by `A`, then `B`, then `C`, so it can efficiently satisfy queries filtering on `(A)`, `(A, B)`, or `(A, B, C)`—but **not** `(B)` or `(C)` alone (without a full index scan).
- **Go Deeper:** Once a **range predicate** (`>`, `<`, `BETWEEN`, `LIKE 'abc%'`) is used on a column, subsequent columns in the index cannot be used for B+ tree seeking. For `WHERE A = 1 AND B > 10 AND C = 5`, the engine seeks to `(A=1, B=10)` and scans forward, filtering `C = 5` on the fly (it cannot seek directly to `C = 5` across varying `B`s).
- **Likely Follow-Up:** What column order should you choose for `WHERE status = 'OPEN' AND created_at > '2026-01-01'`? (**Equality first, Range second:** `(status, created_at)`, because `status = 'OPEN'` narrows to one contiguous range sorted by `created_at`.)
- **Common Trap:** Putting the range column first (`(created_at, status)`) or thinking "highest cardinality always goes first" regardless of equality vs range predicates!
</details>

<details>
<summary>[Intermediate] 94. What is a Covering Index (Index-Only Scan), and what is PostgreSQL's Visibility Map caveat?</summary>

- **Concise Answer:** A **covering index** contains every column referenced in `SELECT`, `WHERE`, `JOIN`, and `ORDER BY`, allowing the engine to answer the query solely from the index without touching the table heap/clustered index.
- **Go Deeper:** In PostgreSQL, MVCC visibility (`xmin`/`xmax`) is stored *only* in the heap, not in index entries! To still support **Index-Only Scans**, PostgreSQL checks its **Visibility Map (VM)**: if a heap page's "all-visible" bit is set, the index-only scan skips the heap fetch; otherwise, it falls back to checking the heap. Running `VACUUM` updates the Visibility Map.
- **Likely Follow-Up:** What is the `INCLUDE` clause (`CREATE INDEX idx ON orders(customer_id) INCLUDE (total)`)? (It adds `total` only to B+ tree *leaf* pages so it covers queries without bloating *internal* branch nodes or affecting sort order.)
- **Common Trap:** Adding `INCLUDE` columns in InnoDB—InnoDB doesn't support `INCLUDE` syntax, and secondary indexes already include the `PRIMARY KEY` automatically.
</details>

<details>
<summary>[Intermediate] 95. Explain Partial (Filtered) Indexes and Expression (Functional) Indexes.</summary>

- **Concise Answer:** A **partial index** (`WHERE` clause on `CREATE INDEX`) indexes only rows matching a predicate (e.g., `WHERE status = 'PENDING'`); an **expression index** indexes a computed value (e.g., `LOWER(email)`).
- **Go Deeper:** Partial indexes dramatically shrink index size and write overhead on skewed columns (e.g., 99% of orders are `'COMPLETED'`, 1% are `'PENDING'`). Expression indexes let queries like `WHERE LOWER(email) = 'a@b.com'` use an index seek instead of a sequential scan. (In MySQL 8.0+, functional indexes use `CREATE INDEX idx ON t ((LOWER(email)))` or generated columns.)
- **Likely Follow-Up:** When will the planner *use* a partial index? (Only when the query's `WHERE` clause logically implies the partial index's predicate, e.g., `WHERE status = 'PENDING' AND user_id = 5`.)
- **Common Trap:** Creating a normal index on `email` and querying `WHERE LOWER(email) = ...`—the function call prevents using the raw `email` index!
</details>

<details>
<summary>[Intermediate] 96. Compare B+ Tree Indexes vs Hash Indexes.</summary>

- **Concise Answer:** **Hash indexes** support $O(1)$ average equality (`=`) lookups but cannot handle range queries (`<`, `>`, `BETWEEN`), prefix `LIKE 'abc%'`, or `ORDER BY`; **B+ trees** support all of those in $O(\log_B N)$.
- **Go Deeper:** Hash indexes also suffer from hash collisions, bucket splits/rehashes, and historically poor WAL/crash-safety in older PostgreSQL versions (fixed in PG 10+). In InnoDB, hash indexes aren't user-created on disk tables—InnoDB maintains an internal **Adaptive Hash Index (AHI)** in memory for hot B+ tree pages.
- **Likely Follow-Up:** When *would* you create an explicit Hash index in PostgreSQL 10+? (Very large equality-only lookup keys like long URLs or hashes where a B+ tree would be huge and range scans are never needed.)
- **Common Trap:** Trying to use a Hash index for `ORDER BY` or `WHERE x > 10`.
</details>

<details>
<summary>[Intermediate] 97. What is a Bitmap Index, and why is it terrible for OLTP?</summary>

- **Concise Answer:** A **bitmap index** stores a bit array per distinct column value (`1` = row matches, `0` = doesn't), enabling ultra-fast bitwise `AND`/`OR` combinations in read-mostly OLAP—but terrible for OLTP because updating one row locks an entire compressed bitmap chunk/page.
- **Go Deeper:** Bitmaps shine on low-cardinality analytical columns (`gender`, `region`, `tier`) combined with `AND`/`OR` filters. Note that **PostgreSQL** does *not* store persistent bitmap indexes on disk; instead, its **Bitmap Index Scan** dynamically builds an in-memory bitmap of TIDs from B+ tree/GIN indexes at query time to combine multiple indexes and sort heap I/O!
- **Likely Follow-Up:** How does PostgreSQL's dynamic Bitmap Index Scan help even with a *single* index? (It collects matching TIDs, sorts them by physical heap page order, and reads each heap page sequentially at most once!)
- **Common Trap:** Confusing on-disk *Bitmap Indexes* (Oracle/OLAP) with PostgreSQL's runtime *Bitmap Index Scan / Bitmap Heap Scan* execution node.
</details>

<details>
<summary>[Intermediate] 98. What is a GIN (Generalized Inverted Index), and when do you use it?</summary>

- **Concise Answer:** A **GIN** index maps composite values' elements (words in `tsvector`, keys/values in `JSONB`, array elements) to posting lists/trees of matching row IDs, making containment (`@>`) and full-text queries fast.
- **Go Deeper:** Because a single row (like a document with 500 words) updates 500 index entries, GIN writes are expensive. PostgreSQL mitigates this with `fastupdate = on`, batching new entries into a **pending list** and merging them into the main tree later (or during `VACUUM`).
- **Likely Follow-Up:** Compare `jsonb_ops` vs `jsonb_path_ops` in PostgreSQL GIN indexes. (`jsonb_path_ops` hashes full paths to values, producing much smaller, faster indexes for `@>` containment, though it doesn't support key-existence operators like `?`.)
- **Common Trap:** Putting a standard B+ tree index on a `JSONB` column and expecting `data @> '{"role":"admin"}'` to use it—B+ trees only index the whole JSONB blob for `=`/`<`, not containment `@>`.
</details>

<details>
<summary>[Intermediate] 99. Why does `LIKE '%foo'` (leading wildcard) not use a standard B+ Tree index, and how can you fix it?</summary>

- **Concise Answer:** A B+ tree sorts strings left-to-right; `'foo%'` narrows to a contiguous prefix range, whereas `'%foo'` can start with any character and forces a full scan.
- **Go Deeper:** Three fixes:
  1. **Trigram index (`pg_trgm` GIN/GiST):** Breaks strings into 3-character grams (`'foo'` $\to$ `'  f', ' fo', 'foo', 'oo '`), accelerating arbitrary `%foo%` substring and regex searches.
  2. **Reversed-string index:** Index `REVERSE(col)` and query `REVERSE(col) LIKE REVERSE('%foo')` (turns suffix search into prefix search!).
  3. **Full-Text Search (`tsvector` + GIN)** for word/token matching.
- **Likely Follow-Up:** What about `LIKE 'foo%'` in a non-`C` locale in PostgreSQL? (In non-`C` locales, B+ trees use locale collation rather than byte order, so `LIKE 'foo%'` requires an operator class like `varchar_pattern_ops` / `text_pattern_ops`!)
- **Common Trap:** Creating a normal B+ tree on `TEXT` in a `en_US.UTF-8` database and wondering why `LIKE 'abc%'` does a Sequential Scan.
</details>

<details>
<summary>[Intermediate] 100. What is Write Amplification in B+ Trees, and what is PostgreSQL's HOT (Heap-Only Tuple) optimisation?</summary>

- **Concise Answer:** Updating *any* column in a row typically forces updating every secondary index on that table; PostgreSQL's **HOT** avoids updating secondary indexes if (1) no indexed column changed, and (2) the new tuple fits on the **same heap page**.
- **Go Deeper:** With HOT, the old heap tuple points to the new heap tuple on the same page (`t_ctid` chain), so secondary indexes keep pointing to the original `ctid` and follow the intra-page chain at read time. Leaving `fillfactor = 80` or `90` on update-heavy tables reserves free space on each heap page so HOT updates succeed more often!
- **Likely Follow-Up:** What happens if you create an index on `updated_at`? (Every row update now modifies an indexed column, **disabling HOT** for every update!)
- **Common Trap:** Indexing `updated_at` or `status` unnecessarily on high-churn tables and destroying HOT update efficiency.
</details>

<details>
<summary>[Intermediate] 101. Explain B+ Tree Page Splits, Fill Factor, and Index Fragmentation.</summary>

- **Concise Answer:** When inserting into a full B+ tree leaf page, the page splits into two (~50% full each) and promotes a separator key up to the parent. Repeated random inserts/deletes leave pages half-empty (**fragmentation**).
- **Go Deeper:** Sequential inserts (like auto-increment PKs or UUIDv7) append at the rightmost leaf, keeping pages ~90–100% full. Random inserts (like UUIDv4) cause 50/50 splits everywhere, doubling index size and halving buffer-pool hit rates. Setting `FILLFACTOR` (e.g., 70–80%) leaves room for future updates/inserts to delay splits.
- **Likely Follow-Up:** How do you fix severe index bloat in production without locking writes? (`REINDEX INDEX CONCURRENTLY` in PostgreSQL, or `ALTER TABLE ... ENGINE=InnoDB` / `pt-online-schema-change` in MySQL.)
- **Common Trap:** Running `VACUUM FULL` or `REINDEX` (without `CONCURRENTLY`) in production—both acquire an `ACCESS EXCLUSIVE` lock, blocking all reads and writes!
</details>

<details>
<summary>[Basic] 102. Why shouldn't you index every column in a table?</summary>

- **Concise Answer:** Every index slows down `INSERT`, `UPDATE`, and `DELETE` (must maintain all B+ trees + WAL), consumes disk/RAM (buffer pool), and adds planning overhead.
- **Go Deeper:** On an `INSERT` into a table with 10 indexes, the engine must perform 10 B+ tree traversals and log 10 index modifications in WAL. Additionally, redundant indexes (e.g., having both `(a)` and `(a, b)`) waste space because `(a, b)` already serves queries on `(a)`.
- **Likely Follow-Up:** How do you find unused indexes in PostgreSQL? (Query `pg_stat_user_indexes` where `idx_scan = 0`, checking over a full business cycle including monthly jobs before dropping.)
- **Common Trap:** Dropping an index with `idx_scan = 0` that is actually enforcing a `UNIQUE` constraint or only used by a quarterly audit job.
</details>

<details>
<summary>[Intermediate] 103. When does the Query Planner choose a Sequential Scan even when an index exists?</summary>

- **Concise Answer:** When the predicate matches a large fraction of the table (low selectivity, typically > 5–15% of rows), when the table is tiny (1–2 pages), or when the query wraps the indexed column in a non-sargable expression.
- **Go Deeper:** An Index Scan does random I/O (index page $\to$ heap page $\to$ index page), whereas a Sequential Scan does fast sequential read-ahead I/O. If 20% of rows match and they are scattered across 100% of heap pages, reading every heap page sequentially *once* is far cheaper than bouncing back and forth via the index.
- **Likely Follow-Up:** What does **SARGable** mean? (Search ARGument-able: `WHERE created_at >= '2026-01-01' AND created_at < '2026-02-01'` is sargable; `WHERE YEAR(created_at) = 2026` is **not** sargable.)
- **Common Trap:** Thinking "Index Scan is always faster than Sequential Scan" and forcing index hints blindly.
</details>

<details>
<summary>[Intermediate] 104. How do you index Foreign Keys, and why do engines differ?</summary>

- **Concise Answer:** **MySQL InnoDB** automatically creates an index on Foreign Key columns if none exists; **PostgreSQL** does **not** automatically index Foreign Keys.
- **Go Deeper:** Leaving an FK unindexed in PostgreSQL makes joins slower, *and* causes a full sequential scan on the child table whenever a parent row is `DELETE`d or its PK is `UPDATE`d (to check referential integrity), holding locks for much longer!
- **Likely Follow-Up:** Does PostgreSQL create an index automatically for `PRIMARY KEY` and `UNIQUE` constraints? (Yes—both automatically create unique B+ tree indexes; only `FOREIGN KEY` does not.)
- **Common Trap:** Assuming PostgreSQL auto-indexes Foreign Keys like MySQL does.
</details>

<details>
<summary>[Advanced] 105. Compare B+ Trees vs LSM-Trees (Log-Structured Merge Trees).</summary>

- **Concise Answer:** **B+ trees** update pages *in place* (great read latency, higher random write amplification); **LSM-trees** (RocksDB, Cassandra, LevelDB) buffer writes in an in-memory **MemTable** + WAL and flush sorted **SSTables** sequentially, optimising write throughput at the cost of read and compaction amplification.
- **Go Deeper:** An LSM read may have to check the MemTable plus multiple SSTable levels—mitigated by **Bloom filters** (which tell you in $O(1)$ if a key is *definitely not* in an SSTable). Background **compaction** merges SSTables to reclaim overwritten/deleted keys (tombstones) and bound read amplification.
- **Likely Follow-Up:** Compare *Size-Tiered* vs *Leveled* compaction in LSM-trees. (Size-Tiered has lower write amplification and suits write-heavy workloads, but higher space/read amplification; Leveled compaction bounds space to ~10% and improves point reads at higher write amplification.)
- **Common Trap:** Thinking LSM-trees have zero read penalty—without Bloom filters and compaction, point reads degrade across many SSTable files.
</details>

<details>
<summary>[Intermediate] 106. What is a BRIN (Block Range Index) in PostgreSQL, and when does it beat a B+ Tree?</summary>

- **Concise Answer:** A **BRIN** index stores only the `min` and `max` value for each contiguous range of heap pages (default 128 pages = 1 MB), making it 1000x smaller than a B+ tree for naturally ordered append-only data (e.g., `created_at` in time-series logs).
- **Go Deeper:** If `created_at` correlates physically with insertion order on disk, querying a 1-day range lets BRIN skip 99% of page ranges and scan only the matching 1 MB blocks. If data is randomly ordered (or `UPDATE`d/scattered), every block range spans `min..max` and BRIN becomes useless.
- **Likely Follow-Up:** How big is a BRIN index on a 100 GB table? (Typically a few kilobytes to a couple megabytes, vs 10+ GB for a B+ tree!)
- **Common Trap:** Using BRIN on a random-order column like `user_id` or `email`—BRIN only works when physical heap order correlates with column value.
</details>

<details>
<summary>[Intermediate] 107. How does an Index support `ORDER BY` without an explicit Sort step?</summary>

- **Concise Answer:** Because B+ tree leaves are already stored in sorted order (and doubly linked), scanning the index forward or backward (`Index Scan Backward`) yields pre-sorted rows, avoiding an expensive $O(N \log N)$ memory/disk sort.
- **Go Deeper:** For `WHERE status = 'OPEN' ORDER BY created_at DESC LIMIT 10`, an index on `(status, created_at)` seeks directly to the end of `'OPEN'` and reads 10 rows backward in milliseconds! Note that mixed sort directions (`ORDER BY a ASC, b DESC`) require an index created with matching directions `(a ASC, b DESC)`.
- **Likely Follow-Up:** Can a B+ tree index eliminate `Sort` if the query filters on `status IN ('OPEN', 'PENDING') ORDER BY created_at`? (Usually no, because `'OPEN'` and `'PENDING'` live in separate ranges of `(status, created_at)`, so their `created_at` values are interleaved—unless the planner uses a merge-append or skip scan.)
- **Common Trap:** Creating `(a, b)` and expecting `ORDER BY a ASC, b DESC` to skip sorting without declaring `b DESC` in the index (or in older engines that lack backward/mixed-direction index scans).
</details>

<details>
<summary>[Basic] 108. What is Index Cardinality / Selectivity, and why does a Boolean column rarely benefit from a standalone B+ Tree?</summary>

- **Concise Answer:** **Cardinality** is the number of distinct values; **selectivity** is the fraction of rows matched. A Boolean column has cardinality 2 (~50% selectivity), so a sequential scan is almost always cheaper than a B+ tree lookup.
- **Go Deeper:** The *exception* is heavily skewed Booleans (e.g., `is_processed = false` is 0.1% of rows)—in that case, a **Partial Index** `WHERE is_processed = false` is tiny and ultra-fast!
- **Likely Follow-Up:** Should a low-cardinality column *ever* be in a composite B+ tree? (Yes! As an equality prefix `(is_active, created_at)` when `is_active = true` + range on `created_at` narrows the scan.)
- **Common Trap:** Indexing `is_deleted` with a full B+ tree instead of a partial index `WHERE is_deleted = false`.
</details>

<details>
<summary>[Intermediate] 109. Explain Buffer Pool eviction policies (Clock-Sweep / LRU-K) and why naive LRU fails on Sequential Scans.</summary>

- **Concise Answer:** Naive **LRU** suffers from **sequential flooding**: a single full table scan evicts the entire hot working set of B+ tree pages from RAM. Databases use **LRU-K** (InnoDB's midpoint insertion) or **Clock-Sweep** (PostgreSQL) to protect hot pages.
- **Go Deeper:** InnoDB splits its buffer pool LRU list into a *young* (5/8) and *old* (3/8) sublist: newly read pages enter at the midpoint (head of *old*) and are only promoted to *young* if accessed again after `innodb_old_blocks_time` (default 1s). PostgreSQL uses a **ring buffer** for large sequential scans and `VACUUM`, capping them to a tiny slice of `shared_buffers`.
- **Likely Follow-Up:** Why does PostgreSQL rely on *both* `shared_buffers` (~25% RAM) and the OS page cache, while InnoDB sets `innodb_buffer_pool_size` to ~70–80% RAM? (InnoDB uses `O_DIRECT` to bypass double-buffering in the OS cache; PostgreSQL uses buffered OS I/O.)
- **Common Trap:** Setting PostgreSQL `shared_buffers` to 80% of RAM, starving the OS page cache and causing double-buffering memory pressure.
</details>

<details>
<summary>[Advanced] 110. Explain Index Skip Scan (Loose Index Scan) and when it works.</summary>

- **Concise Answer:** **Index Skip Scan** lets the engine use a composite index `(A, B)` for a query filtering only on `B` (missing `A`) by jumping ("skipping") across each distinct value of `A` and seeking `B` within each group.
- **Go Deeper:** Supported natively in Oracle, SQLite, MySQL 8.0+ (for range/group queries), and PostgreSQL 18+. It is only profitable when `A` has **very low cardinality** (e.g., `gender` or 5 `tenant_id`s); if `A` has 100,000 distinct values, 100,000 index probes are slower than a sequential scan.
- **Likely Follow-Up:** How can you emulate Index Skip Scan in older PostgreSQL versions? (With a `LATERAL` recursive CTE that jumps `> prev_a` one distinct value at a time.)
- **Common Trap:** Relying on Skip Scan when the leading column `A` has high cardinality.
</details>

---

### Query Processing & Optimisation

<details>
<summary>[Basic] 111. Walk through the stages of the DBMS Query Processing Pipeline.</summary>

- **Concise Answer:** **Parser/Lexer** (syntax + AST) $\to$ **Binder/Analyser** (resolve tables, columns, types, permissions via system catalog) $\to$ **Rewriter** (view expansion, constant folding, predicate pushdown) $\to$ **Cost-Based Optimiser** (pick cheapest physical plan) $\to$ **Executor** (Volcano/iterator or vectorised execution).
- **Go Deeper:** The **Cost-Based Optimiser (CBO)** enumerates logical equivalences (join orderings, join algorithms, access paths) using dynamic programming (System-R style) and estimates I/O + CPU cost from table statistics (row counts, histograms, MCVs).
- **Likely Follow-Up:** What is the **Volcano (Iterator) Execution Model**? (Each operator implements `open()`, `next()`, `close()`, pulling one tuple at a time up the tree lazily—supporting `LIMIT` early termination without materialising intermediate results.)
- **Common Trap:** Confusing *parsing* errors (syntax) with *binding* errors (unknown column or type mismatch).
</details>

<details>
<summary>[Intermediate] 112. Compare Nested Loop Join, Hash Join, and Sort-Merge Join.</summary>

- **Concise Answer:**
  - **Index Nested Loop Join:** Best when the outer input is small and the inner table has an index on the join key.
  - **Hash Join:** Best for large *unsorted* equi-joins (`=`), building a hash table on the smaller input and probing with the larger.
  - **Sort-Merge Join:** Best when inputs are *already sorted* (e.g., clustered indexes) or the query needs sorted output (`ORDER BY`).
- **Go Deeper:** Note that **Hash Join** only works for **equi-joins** (`=`)—non-equi joins (`<`, `BETWEEN`, `OR`) fall back to Block Nested Loop Join (or Sort-Merge for certain range predicates). If the build-side hash table exceeds `work_mem` (PG) / `join_buffer_size`, **Grace Hash Join** partitions both inputs to disk using a hash function and joins matching partitions.
- **Likely Follow-Up:** Why does the optimiser put the *smaller* table on the build side of a Hash Join? (To fit the hash table in RAM and avoid spilling partitions to temp disk!)
- **Common Trap:** Thinking MySQL doesn't support Hash Joins—MySQL 8.0.18+ *does* support Hash Joins (older MySQL 5.7 only had Nested Loop variants).
</details>

<details>
<summary>[Intermediate] 113. How do you read `EXPLAIN` vs `EXPLAIN ANALYZE` output, and what red flags do you look for?</summary>

- **Concise Answer:** `EXPLAIN` shows the *planned* operator tree and **estimated** costs/rows without running the query; `EXPLAIN ANALYZE` *actually executes* the query and prints **actual** runtime, loops, and row counts alongside estimates.
- **Go Deeper:** Key red flags in `EXPLAIN ANALYZE`:
  1. **Large Est vs Actual row mismatch** (e.g., Est: 10, Actual: 500,000) $\to$ stale statistics (`ANALYZE` needed) or correlated columns.
  2. **Nested Loop over huge actual rows** (high `loops=50000`) $\to$ misestimated cardinality caused Nested Loop instead of Hash Join.
  3. **`Sort Method: external merge Disk`** $\to$ `work_mem` too small, spilling sort to disk.
  4. **High `Buffers: shared read` vs `hit`** $\to$ cold cache or missing covering index.
- **Likely Follow-Up:** Why is `EXPLAIN ANALYZE` dangerous on `INSERT`/`UPDATE`/`DELETE` in production? (Because it *executes* the write! Wrap it in `BEGIN; EXPLAIN ANALYZE DELETE ...; ROLLBACK;` so changes are rolled back.)
- **Common Trap:** Optimising based on `EXPLAIN` cost numbers alone without running `EXPLAIN ANALYZE` to verify actual row counts and buffer hits.
</details>

<details>
<summary>[Intermediate] 114. What statistics does the Query Optimiser store, and why do correlated columns fool it?</summary>

- **Concise Answer:** The optimiser stores `pg_statistic` / `ANALYZE` stats per column: row count (`reltuples`), distinct values (`n_distinct`), **Most Common Values (MCVs)**, **equi-depth histograms**, `null_frac`, and physical **correlation**.
- **Go Deeper:** By default, optimisers assume **column independence**: if `make = 'Honda'` has 10% selectivity and `model = 'Civic'` has 2%, it multiplies $0.10 \times 0.02 = 0.002$ (0.2%)—even though *every* Civic is a Honda (true selectivity = 2%, a 10x underestimate!). PostgreSQL fixes this via **Extended Statistics** (`CREATE STATISTICS ... ON make, model FROM cars`).
- **Likely Follow-Up:** What does `correlation` close to `1.0` or `-1.0` tell the planner? (The column's values align physically with heap page order, making B+ tree Index Scans much cheaper than random I/O!)
- **Common Trap:** Never running `ANALYZE` after a massive bulk load, leaving the planner thinking a 10M-row table has 100 rows.
</details>

<details>
<summary>[Intermediate] 115. Explain Predicate Pushdown and Projection Pushdown.</summary>

- **Concise Answer:** **Predicate pushdown** moves `WHERE` filters as close to the base table scan (below joins/views) as possible; **Projection pushdown** discards unneeded columns early so intermediate operators carry narrower tuples.
- **Go Deeper:** Pushing `WHERE o.status = 'SHIPPED'` below `orders JOIN customers` shrinks the `orders` input before hashing/joining, cutting memory and CPU dramatically. Similarly, pushing filters into Parquet/ORC columnar storage lets the reader skip entire row groups via min/max zone maps!
- **Likely Follow-Up:** When can the optimiser *not* push a predicate into a `LEFT JOIN`? (Filtering the *inner/nullable* side in `WHERE` changes semantics, and filtering inside a window function's partition can change `RANK()`/`SUM()` results.)
- **Common Trap:** Wrapping an `ORDER BY` or `LIMIT` inside a CTE/view and expecting outer predicates to always push through cleanly.
</details>

<details>
<summary>[Intermediate] 116. Why is Join Ordering (Join Enumeration) an NP-hard problem, and how does the optimiser solve it?</summary>

- **Concise Answer:** For $N$ tables, there are $\frac{(2(N-1))!}{(N-1)!}$ bushy join trees (and $N!$ left-deep trees). Optimisers use **System-R dynamic programming** (restricted to left-deep or limited bushy trees) for $N \le 12$, and **genetic/greedy heuristics** (e.g., PostgreSQL GEQO) for larger $N$.
- **Go Deeper:** Left-deep trees keep the right input of every join as a base table (enabling pipelined Index Nested Loop Joins without materialising intermediate results). Dynamic programming builds optimal plans for 1-table, 2-table, ..., $N$-table subsets, pruning suboptimal plans per subset while keeping **interesting orders** (plans sorted on a join/group key).
- **Likely Follow-Up:** What are **interesting orders** in System-R? (A plan that is slightly costlier for a single scan, like an Index Scan vs Seq Scan, is kept in DP if its sorted output eliminates a later `Sort` for Sort-Merge Join or `ORDER BY`.)
- **Common Trap:** Joining 20+ tables in one query and hitting heuristic planner timeouts or suboptimal GEQO plans.
</details>

<details>
<summary>[Intermediate] 117. What is Parameter Sniffing / Plan Caching, and when does it backfire?</summary>

- **Concise Answer:** Prepared statements cache the query plan to skip repeated parsing/optimisation, but if the plan is built using the *first* parameter value (e.g., a rare `tenant_id` $\to$ Index Scan), it can be disastrous for a skewed `tenant_id` with 90% of rows.
- **Go Deeper:** PostgreSQL tries up to 5 **custom plans** (bound to actual parameter values) and then compares against a **generic plan**; if the generic plan isn't much costlier, it switches to the generic plan (controllable via `plan_cache_mode = force_custom_plan`). SQL Server caches the very first parameter's plan ("parameter sniffing").
- **Likely Follow-Up:** How do you fix parameter sniffing on heavily skewed tenants? (Use `force_custom_plan`, `OPTION (RECOMPILE)` in SQL Server, or separate queries/partial indexes for giant tenants.)
- **Common Trap:** Assuming prepared statements are *always* faster—for skewed data, a generic cached plan can be 100x slower than a custom plan!
</details>

<details>
<summary>[Intermediate] 118. Explain `work_mem` (PostgreSQL) / `sort_buffer_size` (MySQL) and Temp Disk Spills.</summary>

- **Concise Answer:** `work_mem` caps the RAM each *individual* sort or hash operation in a query can use before spilling temporary files to disk (`external merge Disk`).
- **Go Deeper:** A single complex query with 4 sorts/hashes across 8 parallel workers can allocate $4 \times 8 \times \text{work\_mem}$ simultaneously! Setting `work_mem` too low causes slow disk spills; setting it globally too high risks **OOM** under concurrent load. Tune `work_mem` moderately globally (e.g., 16–64 MB) and bump it per-session (`SET LOCAL work_mem = '512MB'`) for heavy reporting queries.
- **Likely Follow-Up:** How do you spot a disk spill in PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)`? (Look for `Sort Method: external merge Disk: ...kB` or `Batches: 16` in Hash nodes, plus `temp read/written` buffers.)
- **Common Trap:** Setting `work_mem = 2GB` globally on a server with 200 concurrent connections and crashing with OOM.
</details>

<details>
<summary>[Intermediate] 119. How does Parallel Query Execution work in modern RDBMSs?</summary>

- **Concise Answer:** A **Gather** (or Gather Merge) coordinator node spawns worker processes/threads that scan disjoint ranges of heap/index pages in parallel, perform partial aggregations/joins, and merge results back to the leader.
- **Go Deeper:** In PostgreSQL, workers perform **Parallel Seq Scan**, **Parallel Hash Join**, and **Partial `Aggregate`** (each worker computes partial `SUM`/`COUNT`, and the leader runs `Finalize Aggregate`). Note that queries inside `SERIALIZABLE` or using volatile/parallel-unsafe functions cannot use parallel workers.
- **Likely Follow-Up:** Why can't every query scale linearly with 16 parallel workers? (Amdahl's Law: I/O bandwidth saturation, Gather IPC overhead, and non-parallelisable final sorts/limits.)
- **Common Trap:** Setting `max_parallel_workers_per_gather` too high on an OLTP system, letting one analytical query starve OLTP CPU cores.
</details>

<details>
<summary>[Advanced] 120. Compare Row-Oriented Execution vs Vectorised Execution vs JIT Compilation.</summary>

- **Concise Answer:** **Row-at-a-time (Volcano)** has high virtual-call overhead per tuple; **Vectorised execution** (DuckDB, ClickHouse, Snowflake) processes batches of ~1,024–4,096 column values per call for CPU cache/SIMD efficiency; **JIT compilation** (LLVM in PostgreSQL/Hyper) compiles expressions/loops into native machine code.
- **Go Deeper:** Vectorised execution fits column arrays inside L1/L2 CPU cache, eliminates per-row branch mispredictions, and leverages SIMD instructions. PostgreSQL's LLVM JIT helps long-running analytical queries with heavy expression evaluation, but adds ~50–100 ms compilation overhead—which is why `jit_above_cost` prevents it on short OLTP queries.
- **Likely Follow-Up:** Why do OLTP databases still use Volcano row-at-a-time? (OLTP queries touch 1–10 rows via index seeks, where batching 1,024 values adds no benefit and latency matters more.)
- **Common Trap:** Enabling JIT with low cost thresholds on OLTP workloads, adding 50 ms LLVM compile time to 2 ms queries.
</details>

<details>
<summary>[Intermediate] 121. Explain Semi-Join and Anti-Join execution strategies.</summary>

- **Concise Answer:** A **Semi-Join** (`EXISTS` / `IN`) returns left rows that have *at least one* match on the right without duplicating left rows; an **Anti-Join** (`NOT EXISTS` / `LEFT JOIN ... WHERE right.id IS NULL`) returns left rows with *no* match on the right.
- **Go Deeper:** Optimisers implement Semi/Anti-Joins using **Hash Semi/Anti-Join** (build hash table on right, probe left and emit on first match/no-match) or **Nested Loop Semi-Join** (stop scanning inner right side on the first match). Notice `NOT IN` often *cannot* be converted to a Hash Anti-Join if the column is nullable, because of 3VL `NULL` semantics!
- **Likely Follow-Up:** Why is `NOT EXISTS` usually faster and safer than `NOT IN`? (`NOT EXISTS` ignores `NULL`s cleanly and compiles directly to an efficient Hash/Merge/Index Anti-Join.)
- **Common Trap:** Writing `WHERE id NOT IN (SELECT user_id FROM bans)` when `bans.user_id` is nullable—besides returning 0 rows if any `NULL` exists, it also blocks the Anti-Join optimisation.
</details>

<details>
<summary>[Intermediate] 122. What is Subquery Decorrelation (Flattening)? </summary>

- **Concise Answer:** **Decorrelation** rewrites a correlated subquery (which logically runs once per outer row) into an equivalent `JOIN` or `Hash Aggregate + Join` so the inner table is scanned only once.
- **Go Deeper:** Example: `SELECT * FROM emp e WHERE salary > (SELECT AVG(salary) FROM emp WHERE dept_id = e.dept_id)` can be decorrelated into joining `emp` with `(SELECT dept_id, AVG(salary) AS avg_sal FROM emp GROUP BY dept_id)`. Complex correlated subqueries inside `OR` or `CASE` sometimes defeat decorrelation, causing $O(N^2)$ nested-loop execution!
- **Likely Follow-Up:** How do you spot a failed decorrelation in `EXPLAIN ANALYZE`? (Look for a **`SubPlan`** node executed with `loops=100000` inside a filter!)
- **Common Trap:** Assuming the optimiser can *always* decorrelate any nested subquery—manually rewriting a `SubPlan` into a CTE + `JOIN` is a classic SQL tuning win.
</details>

<details>
<summary>[Intermediate] 123. Why is `SELECT COUNT(*) FROM large_table` slow in PostgreSQL (and InnoDB) compared to MyISAM?</summary>

- **Concise Answer:** Under MVCC (PostgreSQL and InnoDB), different concurrent transactions see different row counts, so there is no single global row counter—`COUNT(*)` must scan the table or a covering/Visibility-Map index.
- **Go Deeper:** Older MyISAM kept a cached row count (instant `COUNT(*)`), but only because it used table-level locks without MVCC! In PostgreSQL, if the **Visibility Map** is up-to-date (`VACUUM` ran), `COUNT(*)` can do a fast **Index-Only Scan** on the PK; InnoDB scans the smallest secondary index. For approximate counts in UIs, query `pg_class.reltuples` or maintain a trigger/summary counter.
- **Likely Follow-Up:** Does `COUNT(1)` run faster than `COUNT(*)`? (No—modern optimisers in PostgreSQL, MySQL, and Oracle treat `COUNT(*)` and `COUNT(1)` identically.)
- **Common Trap:** Believing the myth that `COUNT(1)` is faster than `COUNT(*)`, or thinking `SELECT COUNT(*)` is $O(1)$ in MVCC engines.
</details>

<details>
<summary>[Intermediate] 124. How does `GROUP BY` execute: Hash Aggregate vs Group/Sort Aggregate?</summary>

- **Concise Answer:** **Hash Aggregate** hashes grouping keys into an in-memory hash table in $O(N)$ (doesn't need sorted input, fast, needs RAM); **Group/Sort Aggregate** sorts rows first (or uses a pre-sorted index) and streams groups with $O(1)$ extra memory.
- **Go Deeper:** If `GROUP BY` has millions of distinct groups that don't fit in `work_mem`, Hash Aggregate either spills batches to disk (PG 13+) or the planner switches to **Sort + GroupAggregate** (`external merge`). If an index already provides the `GROUP BY` order, GroupAggregate wins without sorting or hashing!
- **Likely Follow-Up:** Which one preserves `ORDER BY` on the grouping key for free? (**Group/Sort Aggregate**—Hash Aggregate outputs groups in arbitrary hash order.)
- **Common Trap:** Adding `ORDER BY NULL` (historically in MySQL 5.7) or forgetting that `GROUP BY` in PostgreSQL/MySQL 8.0 does *not* guarantee sorted output without an explicit `ORDER BY`.
</details>

<details>
<summary>[Basic] 125. What is Partition Pruning (Static vs Dynamic)?</summary>

- **Concise Answer:** **Partition pruning** skips scanning irrelevant partitions of a partitioned table when the query's `WHERE` clause restricts the partition key (e.g., `created_at >= '2026-12-01'` skips Jan–Nov partitions).
- **Go Deeper:** **Static pruning** happens at plan time using literal constants. **Dynamic (runtime) pruning** happens during execution when the partition key comes from a parameter (`$1`), subquery, or nested-loop join key. Partitioning improves manageability (instant `DROP PARTITION` instead of slow `DELETE`s) and cache locality for hot recent partitions.
- **Likely Follow-Up:** When does partitioning *hurt* performance? (When queries don't include the partition key in `WHERE`, forcing the engine to scan 100 partitions instead of 1 table, or when there are thousands of tiny partitions bloating planning time.)
- **Common Trap:** Creating 5,000 daily partitions without testing planner overhead, or querying by `id` when the table is partitioned by `created_at`.
</details>

<details>
<summary>[Advanced] 126. Compare Partitioning (Single-Node) vs Sharding (Multi-Node).</summary>

- **Concise Answer:** **Partitioning** splits a large table into smaller physical segments *inside a single DB instance* (transparent to SQL, ACID joins/FKs intact); **Sharding** horizontally splits data *across independent DB servers* (scales writes/storage horizontally, but loses cross-shard ACID joins and FKs).
- **Go Deeper:** Always exhaust vertical scaling, indexing, read replicas, and single-node partitioning *before* sharding. Sharding introduces distributed transactions (2PC/Saga), cross-shard scatter-gather queries, resharding complexity, and hot-shard skew.
- **Likely Follow-Up:** What makes a good **shard key**? (High cardinality, even write/read distribution, and aligns with 95%+ of queries so they hit a single shard—e.g., `tenant_id` in multi-tenant SaaS or `user_id`.)
- **Common Trap:** Choosing a monotonically increasing `created_at` as a shard key for an OLTP app—100% of new writes hit the single "today" shard (write hotspot)!
</details>

---

### Distributed Data, CAP & NoSQL

<details>
<summary>[Basic] 127. Explain the CAP Theorem and PACELC with concrete database examples.</summary>

- **Concise Answer:** **CAP** says under a network partition (**P**), a distributed store must choose **Consistency** (linearisability, **C**) or **Availability** (**A**). **PACELC** adds that even *else* (**E**, no partition), a system trades off **Latency** (**L**) vs **Consistency** (**C**).
- **Go Deeper:** Note that **P** is not optional in distributed systems—networks *will* partition.
  - **CP / EC:** Google Spanner, CockroachDB, ZooKeeper/etcd, HBase (refuse writes/reads on minority partition; pay cross-node consensus latency on normal writes).
  - **AP / EL:** Cassandra, DynamoDB (default eventual), Riak (accept writes on both sides of a partition; low local write latency, resolve conflicts later).
- **Likely Follow-Up:** Can a single-node RDBMS be "CA"? (Only trivially—a single node has no network partitions, so CAP doesn't meaningfully apply to non-distributed systems.)
- **Common Trap:** Defining CAP "C" as ACID Consistency—CAP "C" specifically means **Linearisability** (every read returns the most recent committed write or an error).
</details>

<details>
<summary>[Intermediate] 128. Compare Asynchronous, Semi-Synchronous, and Synchronous Replication.</summary>

- **Concise Answer:** **Async** commits on primary immediately (lowest latency, risk of data loss on primary crash); **Sync** waits for replica(s) to flush WAL before `COMMIT` (zero data loss `RPO=0`, higher latency); **Semi-Sync** waits for *at least one* replica to acknowledge receipt before returning `COMMIT`.
- **Go Deeper:** In PostgreSQL, `synchronous_commit` has granular modes: `local` (primary disk only), `remote_write` (replica OS cache), `on` (replica WAL `fsync`), and `remote_apply` (replica actually applied WAL and it's visible to replica reads—eliminating read-your-own-writes lag on replicas!).
- **Likely Follow-Up:** What happens in strict 1-replica Synchronous Replication if the *only* standby crashes? (The primary **hangs all commits** indefinitely until the standby returns or you have `N >= 2` standbys with quorum!)
- **Common Trap:** Running synchronous replication with only 1 standby and wondering why a standby reboot takes down primary writes.
</details>

<details>
<summary>[Intermediate] 129. Compare Statement-Based, Row-Based, and Logical Replication.</summary>

- **Concise Answer:** **Statement-based** replicates SQL text (compact, but breaks on non-deterministic functions like `NOW()`/`UUID()`); **Row-based / Physical** replicates exact changed rows or WAL bytes (deterministic, larger); **Logical** replicates decoded row changes per table across versions/schemas.
- **Go Deeper:** PostgreSQL **Physical Streaming Replication** ships raw WAL byte-for-byte (requires identical major version and OS/architecture; whole-cluster). PostgreSQL **Logical Replication** (via `pgoutput` decoding WAL) lets you replicate a subset of tables, filter rows, or perform **zero-downtime major version upgrades** (e.g., PG 14 $\to$ PG 17).
- **Likely Follow-Up:** Why does MySQL default to `binlog_format = ROW` instead of `STATEMENT`? (Because `STATEMENT` causes replica drift on `LIMIT` without `ORDER BY`, `UUID()`, `RAND()`, and triggers.)
- **Common Trap:** Thinking you can use PostgreSQL *physical* replication to upgrade from PG 14 to PG 16—physical WAL is binary-incompatible across major versions; use *logical* replication.
</details>

<details>
<summary>[Intermediate] 130. How do you handle Read Replica Lag (Read-Your-Own-Writes consistency)?</summary>

- **Concise Answer:** Route a user's reads to the **primary** for a short window after they write, pass a **session LSN/GTID token** so the replica waits until it catches up (`pg_last_wal_replay_lsn() >= token`), or use `synchronous_commit = remote_apply`.
- **Go Deeper:** A common bug: a user updates their profile (`POST /profile` $\to$ primary), gets redirected (`GET /profile` $\to$ lagging read replica), and sees old data! Routing "read-your-own-writes" to primary for 2–5 seconds (via a cookie/Redis flag) or pinning LSN watermarks solves this cleanly without sacrificing replica offload for general reads.
- **Likely Follow-Up:** What if a replica falls 30 seconds behind during a bulk batch job? (Circuit-break the replica out of the read pool temporarily, or throttle the batch job into small 1,000-row chunks.)
- **Common Trap:** Routing *all* reads to replicas blindly and blaming "caching" when users report disappearing writes.
</details>

<details>
<summary>[Intermediate] 131. Compare Two-Phase Commit (2PC) vs the Saga Pattern for distributed transactions.</summary>

- **Concise Answer:** **2PC** achieves *atomic* distributed commits via a coordinator (`Prepare` $\to$ `Commit`), but is **blocking** if the coordinator crashes after `Prepare`. **Saga** breaks a workflow into local ACID transactions paired with **compensating transactions** for rollback, trading isolation for high availability.
- **Go Deeper:** In 2PC, if a participant votes `YES` in Phase 1 and the coordinator dies before sending Phase 2 `COMMIT`, that participant must hold locks indefinitely ("in-doubt" state). Sagas avoid distributed locks, using either **Choreography** (domain events) or **Orchestration** (central state machine), and pair with the **Transactional Outbox Pattern** to publish events atomically.
- **Likely Follow-Up:** What is the **lack of Isolation (I)** problem in Sagas, and how do you mitigate it? (Intermediate committed states are visible to other requests—mitigate with **semantic locks** like `status = 'PENDING'`, idempotency keys, and commutative operations.)
- **Common Trap:** Using 2PC across microservices over HTTP/WAN—network blips lock up database connections across services.
</details>

<details>
<summary>[Intermediate] 132. Explain Consistent Hashing and Virtual Nodes (vnodes).</summary>

- **Concise Answer:** **Consistent hashing** maps both nodes and keys onto a circular hash ring $[0, 2^{32}-1]$; each key is owned by the first node clockwise, so adding/removing a node only moves $\approx K/N$ keys instead of rehashing all $K$ keys.
- **Go Deeper:** With only a few physical nodes, random placement on the ring causes uneven load skew. Assigning each physical node **virtual nodes (vnodes)** (e.g., 100–256 tokens per server) smooths key distribution and lets heterogeneous servers hold proportional vnode counts.
- **Likely Follow-Up:** What happens to *range queries* under consistent hashing? (Hashing scatters adjacent keys across all nodes, so range queries require scatter-gather—unlike **range-based sharding**, which keeps adjacent keys together!)
- **Common Trap:** Using `hash(key) % N` in a dynamic cluster—changing $N$ from 10 to 11 remaps ~91% of all keys!
</details>

<details>
<summary>[Intermediate] 133. Explain Dynamo-style Quorums ($R + W > N$) and Sloppy Quorums / Hinted Handoff.</summary>

- **Concise Answer:** With replication factor $N$, setting read quorum $R$ and write quorum $W$ such that $R + W > N$ ensures at least one overlapping node holds the latest version (e.g., $N=3, W=2, R=2$).
- **Go Deeper:** Even with $R + W > N$, **strict linearisability is not guaranteed** without read-repair / synchronous coordination if a concurrent write fails partway or clocks drift. Under **Sloppy Quorum**, if primary nodes are unreachable, writes go to temporary fallback nodes with a **hinted handoff** to forward later—preserving availability ($A$) at the cost of stale reads until healed.
- **Likely Follow-Up:** How does Cassandra reconcile divergent replicas? (Timestamp-based Last-Write-Wins (LWW) + **Read Repair** on reads + background **Anti-Entropy Repair** via Merkle trees.)
- **Common Trap:** Assuming $R + W > N$ gives full ACID serialisability—it only guarantees quorum overlap for single-key versions, not multi-key transactions.
</details>

<details>
<summary>[Intermediate] 134. Compare ACID vs BASE.</summary>

- **Concise Answer:** **ACID** (Atomicity, Consistency, Isolation, Durability) prioritises strong consistency and correctness on every transaction; **BASE** (Basically Available, Soft state, Eventual consistency) prioritises high availability and partition tolerance by allowing temporary divergence that converges over time.
- **Go Deeper:** Modern "NewSQL" systems (Spanner, CockroachDB, YugabyteDB) bridge this gap by running Raft/Paxos consensus per shard plus 2PC/MVCC, delivering distributed **ACID** while surviving node/AZ failures (as long as a majority quorum is reachable).
- **Likely Follow-Up:** When is Eventual Consistency (BASE) *unacceptable*? (Financial balances, double-spend prevention, unique username/seat reservation, inventory oversell.)
- **Common Trap:** Treating NoSQL as synonymous with "no transactions"—modern MongoDB and DynamoDB support multi-document/multi-item ACID transactions (at higher latency).
</details>

<details>
<summary>[Basic] 135. Compare the 4 main NoSQL categories (Key-Value, Document, Wide-Column, Graph) and when to pick each.</summary>

- **Concise Answer:**
  - **Key-Value** (Redis, DynamoDB): Sub-ms `GET/PUT` by key (caching, sessions, carts).
  - **Document** (MongoDB): Hierarchical JSON/BSON with secondary indexes (catalogs, CMS, user profiles).
  - **Wide-Column** (Cassandra, HBase): Partition key + clustering columns for massive write throughput (IoT time-series, logs, messaging).
  - **Graph** (Neo4j): Index-free adjacency for deep multi-hop traversals (fraud rings, social graphs, recommendations).
- **Go Deeper:** Choose based on **access patterns**, not hype. If your data is relational with complex ad-hoc joins and multi-entity ACID invariants, a **Relational DB (PostgreSQL/MySQL)** is still the best default!
- **Likely Follow-Up:** Why are Wide-Column databases like Cassandra bad at ad-hoc filtering? (Data is physically clustered by partition key + clustering key; you must design one table *per query pattern*.)
- **Common Trap:** Picking MongoDB just to "avoid migrations" when the data is actually heavily relational (orders, invoices, payments).
</details>

<details>
<summary>[Basic] 136. Compare OLTP vs OLAP workloads and Row-Oriented vs Columnar Storage.</summary>

- **Concise Answer:** **OLTP** (PostgreSQL, MySQL) serves high-concurrency short point reads/writes using **row-oriented** storage (all columns of a row together); **OLAP** (ClickHouse, DuckDB, Snowflake, BigQuery) serves analytical scans/aggregations using **columnar** storage (each column stored contiguously).
- **Go Deeper:** Columnar storage skips unread columns entirely (**column pruning**), achieves 5–10x better **compression** (RLE, dictionary encoding, delta encoding on homogeneous data), and feeds **SIMD/vectorised** CPU pipelines. However, updating a single row in columnar storage is expensive (must rewrite column segments), making it poor for OLTP.
- **Likely Follow-Up:** What is **HTAP** (Hybrid Transactional/Analytical Processing)? (Systems like TiDB or AlloyDB that maintain both a row store and an in-memory/replicated columnar store to run real-time analytics without ETL lag.)
- **Common Trap:** Running heavy `GROUP BY` analytics over 100M rows directly on the primary OLTP database, thrashing the buffer pool and CPU.
</details>

<details>
<summary>[Intermediate] 137. Compare Strong Consistency, Linearisability, Sequential Consistency, Causal Consistency, and Eventual Consistency.</summary>

- **Concise Answer:**
  - **Linearisability:** Single-copy illusion in real time (every read sees the latest completed write globally).
  - **Sequential:** All nodes see writes in the same global order, though not necessarily real-time.
  - **Causal:** Causally related operations (e.g., comment after post) are seen in order by everyone; concurrent operations may differ.
  - **Eventual:** If writes stop, all replicas eventually converge to the same value.
- **Go Deeper:** Linearisability requires cross-node coordination (Raft/Paxos) and cannot survive minority network partitions (CAP "C"). **Causal consistency** is provably the strongest consistency model achievable while remaining **Always Available (AP)** during partitions!
- **Likely Follow-Up:** Give a bug caused by Eventual Consistency without Causal Consistency. (Bob replies to Alice's post; Carol sees Bob's reply *before* Alice's original post!)
- **Common Trap:** Using "Strong Consistency" loosely when you mean Linearisability vs ACID Serialisability.
</details>

<details>
<summary>[Intermediate] 138. Explain the Transactional Outbox Pattern and Change Data Capture (CDC).</summary>

- **Concise Answer:** To atomically update a database and publish an event (e.g., to Kafka) without 2PC, write the event to an `outbox` table in the **same local ACID transaction**, and have a relay (polling or **CDC** like Debezium) publish it with at-least-once delivery.
- **Go Deeper:** Writing to DB and then calling `kafka.send()` suffers from **dual-write failure** (DB commits, Kafka fails $\to$ lost event; or Kafka succeeds, DB rolls back $\to$ phantom event). Using **Debezium** to tail PostgreSQL's WAL / MySQL's binlog turns the DB transaction log into a reliable, ordered event stream with zero polling load.
- **Likely Follow-Up:** Since Outbox + CDC gives **at-least-once** delivery, how do consumers handle duplicates? (Make consumers **idempotent** using an `event_id` deduplication table or natural idempotency keys.)
- **Common Trap:** Publishing to Kafka inside a DB transaction *before* `COMMIT`—if the DB commit fails, Kafka already received an event that never happened!
</details>

<details>
<summary>[Intermediate] 139. How do you solve the "Hot Shard / Celebrity Problem" in a sharded database?</summary>

- **Concise Answer:** Append a bounded random/hashed suffix (**key salting**, e.g., `celebrity_id#0`..`#9`) to spread writes across 10 shards, and aggregate/fan-in on reads—or cache hot read keys in Redis/CDN.
- **Go Deeper:** For read-heavy hot keys (a celebrity profile), an in-memory cache with **singleflight / request coalescing** absorbs 99.9% of traffic. For write-heavy hot keys (likes/views on one viral post), **salting** or **write-behind batching** (aggregating counts in Redis/Kafka for 1 second before flushing to DB) avoids locking one shard.
- **Likely Follow-Up:** What is the trade-off of key salting? (Point reads now have to scatter-gather all $K$ salted buckets and merge them.)
- **Common Trap:** Resharding to more nodes when the bottleneck is a *single* hot partition key—adding 100 shards doesn't help if 80% of traffic hashes to 1 key!
</details>

<details>
<summary>[Advanced] 140. Explain Vector Clocks / Lamport Clocks and how they detect concurrent conflicts.</summary>

- **Concise Answer:** A **Lamport Clock** gives a partial causal order ($A \to B \implies L(A) < L(B)$, but not the converse); a **Vector Clock** (array of counters per node) detects both causal precedence *and* **concurrent conflicting writes** ($V_1 \parallel V_2$).
- **Go Deeper:** If $V_1 \le V_2$ element-wise, $V_2$ causally supersedes $V_1$. If neither $V_1 \le V_2$ nor $V_2 \le V_1$, the two writes occurred **concurrently** during a partition/race, producing **siblings** that the application must merge (like Dynamo's shopping cart union) or resolve via CRDTs.
- **Likely Follow-Up:** Why do physical wall-clock timestamps (`Last-Write-Wins`) lose data in distributed databases? (NTP clock skew can make an *older* write have a higher timestamp, silently overwriting a newer write!)
- **Common Trap:** Assuming `L(A) < L(B)` in a Lamport Clock proves $A$ caused $B$—only the reverse ($A \to B \implies L(A) < L(B)$) is guaranteed.
</details>

<details>
<summary>[Intermediate] 141. What is Split-Brain in database replication, and how is it prevented?</summary>

- **Concise Answer:** **Split-brain** occurs when a network partition causes two nodes to both believe they are the **Primary** and accept divergent writes. It is prevented using **quorum consensus** (Raft/Paxos/etcd with $N \ge 3$ odd nodes) and **fencing** (STONITH / epoch tokens).
- **Go Deeper:** In a 2-node primary-standby pair without an external witness, if the network link breaks, *neither* node can distinguish "peer is dead" from "network is cut". Always use an odd-numbered consensus quorum (e.g., Patroni + 3-node etcd/Consul) plus **watchdog/fencing** so an isolated old primary demotes itself immediately before a new primary is promoted.
- **Likely Follow-Up:** What is a **fencing token**? (A monotonically increasing epoch/term number issued by the lock/consensus service so storage/clients reject stale writes from a zombie old primary.)
- **Common Trap:** Deploying a 2-node active-passive cluster with auto-failover and *no* external arbiter/quorum.
</details>

<details>
<summary>[Intermediate] 142. Compare Star Schema vs Snowflake Schema in Data Warehousing.</summary>

- **Concise Answer:** A **Star Schema** has a central **Fact table** (metrics/events) joined directly to *denormalised* **Dimension tables** (1 join hop); a **Snowflake Schema** normalises dimension tables into sub-dimensions (more joins, less redundancy).
- **Go Deeper:** Star schemas dominate analytical warehouses because fewer joins mean simpler BI queries and faster execution, and dimension tables are tiny compared to fact tables anyway (so denormalisation storage cost is negligible). Snowflake schemas are used when dimensions are huge and have strict hierarchies updated independently.
- **Likely Follow-Up:** What is a **Slowly Changing Dimension (SCD Type 2)**? (Tracking historical dimension changes—like a customer's old address—by inserting a new dimension row with `effective_from`, `effective_to`, and `is_current`.)
- **Common Trap:** Over-normalising dimensions into a deep Snowflake schema in a columnar warehouse, hurting query speed for negligible storage savings.
</details>

---

### Scenario & Numerical Questions

<details>
<summary>[Intermediate] 143. (Numerical) Given Block size = 4,096 B, Key = 12 B, Block pointer = 8 B, Record pointer = 10 B, find the B+ Tree internal order $p$ and leaf capacity $L$.</summary>

- **Concise Answer:** Internal order **$p = 205$** (max 204 keys), and leaf capacity **$L = 185$** entries.
- **Go Deeper:**
  - **Internal node:** $p \cdot P + (p - 1) \cdot K \le B \implies 8p + 12(p - 1) \le 4096 \implies 20p \le 4108 \implies p = \lfloor 4108 / 20 \rfloor = 205$. Min children (non-root) $= \lceil 205/2 \rceil = 103$.
  - **Leaf node (with 1 sibling pointer $P$):** $L \cdot (K + R) + P \le B \implies L(12 + 10) + 8 \le 4096 \implies 22L \le 4088 \implies L = \lfloor 4088 / 22 \rfloor = 185$.
- **Likely Follow-Up:** What if the leaf *also* stores the full 200-byte row directly (clustered index)? (Then $R$ becomes 200 B, so $L = \lfloor 4088 / 212 \rfloor = 19$ rows per leaf!)
- **Common Trap:** Forgetting the sibling pointer $P$ in the leaf capacity formula, or using $(p+1)$ instead of $p$ pointers for $p-1$ keys.
</details>

<details>
<summary>[Intermediate] 144. (Numerical) Using $p = 205$ and $L = 185$ from Q143, what is the best-case and worst-case B+ Tree height for $N = 10{,}000{,}000$ records?</summary>

- **Concise Answer:** **Best-case height = 4**; **worst-case height = 5** (counting root at level 1, leaves at level $h$).
- **Go Deeper:**
  - **Best case (100% full):** $N_{\max}(h) = p^{h-1} \cdot L$.
    - $h=3$: $205^2 \times 185 = 7{,}774{,}625 < 10^7$.
    - $h=4$: $205^3 \times 185 \approx 1.59 \times 10^9 \ge 10^7 \implies \mathbf{h = 4}$.
  - **Worst case (minimum fill):** $f_{\min} = \lceil 205/2 \rceil = 103$, $l_{\min} = \lceil 185/2 \rceil = 93$, root has $\ge 2$ children.
    - $h=4$: $2 \times 103^2 \times 93 = 1{,}973{,}274 < 10^7$.
    - $h=5$: $2 \times 103^3 \times 93 \approx 2.03 \times 10^8 \ge 10^7 \implies \mathbf{h = 5}$.
- **Likely Follow-Up:** How many disk I/Os does a point lookup take if levels 1 and 2 are pinned in the buffer pool? (Only 2–3 disk I/Os!)
- **Common Trap:** Using $f_{\min}^{h-1}$ instead of $2 \cdot f_{\min}^{h-2}$—the root is allowed to have as few as **2** children, not $\lceil p/2 \rceil$.
</details>

<details>
<summary>[Intermediate] 145. (Numerical) Find all Candidate Keys of $R(A, B, C, D, E)$ with $F = \{A \to B, BC \to D, D \to E, E \to A\}$.</summary>

- **Concise Answer:** There are **4 candidate keys**: **`AC`, `BC`, `DC`, and `EC`**.
- **Go Deeper:**
  1. `C` appears only on the LHS $\implies$ `C` must be in every candidate key.
  2. `C`+ $= \{C\} \ne R$.
  3. Test adding each remaining attribute `{A, B, D, E}`:
     - `AC`+ $= \{A, C, B, D, E\} = R$ (via $A \to B, BC \to D, D \to E$).
     - `BC`+ $= \{B, C, D, E, A\} = R$ (via $BC \to D, D \to E, E \to A$).
     - `DC`+ $= \{D, C, E, A, B\} = R$ (via $D \to E, E \to A, A \to B$).
     - `EC`+ $= \{E, C, A, B, D\} = R$ (via $E \to A, A \to B, BC \to D$).
  Since all 4 are size 2 and `C`+ is not $R$, all 4 are minimal candidate keys!
- **Likely Follow-Up:** Which attributes are *prime*? (`A, B, C, D, E`—all 5 attributes are prime!)
- **Common Trap:** Stopping after finding `AC` and missing `BC`, `DC`, `EC`.
</details>

<details>
<summary>[Intermediate] 146. (Numerical) Determine the highest Normal Form of $R(A, B, C, D)$ with $F = \{AB \to C, C \to D, D \to A\}$.</summary>

- **Concise Answer:** **$R$ is in 3NF, but NOT in BCNF.**
- **Go Deeper:**
  1. `B` is L-only $\implies$ must be in every key.
  2. Candidate keys: `AB`+ $= ABCD$, `BC`+ $= ABCD$, `BD`+ $= ABCD$. So keys are **`AB`, `BC`, `BD`**.
  3. All attributes `{A, B, C, D}` are **prime**.
  4. Check **BCNF**: $C \to D$ has LHS `C` (`C`+ $= \{C, D, A\} \ne R$), so `C` is not a superkey $\implies$ **fails BCNF**.
  5. Check **3NF**: For $C \to D$ and $D \to A$, the RHS (`D` and `A`) are **prime attributes** $\implies$ **satisfies 3NF**!
- **Likely Follow-Up:** Decompose $R$ into BCNF. Does it preserve all FDs? (Split on $C \to D$: $R_1(C, D)$ and $R_2(A, B, C)$, then $D \to A$ is lost unless you decompose differently—in fact, *no* BCNF decomposition of this $R$ preserves all 3 FDs!)
- **Common Trap:** Saying $R$ fails 3NF because of `C -> D` without checking whether `D` is a prime attribute.
</details>

<details>
<summary>[Intermediate] 147. (Numerical) Test whether decomposing $R(A, B, C, D, E)$ with $F = \{A \to BC, CD \to E, B \to D, E \to A\}$ into $R_1(A, B, C)$ and $R_2(A, D, E)$ is Lossless.</summary>

- **Concise Answer:** **Yes, it is lossless**, because $(R_1 \cap R_2) = \{A\}$ and $A^+ = \{A, B, C, D, E\} \supseteq R_1$ (and $R_2$).
- **Go Deeper:**
  - $R_1 \cap R_2 = \{A\}$.
  - Compute $A^+$: $A \to BC \implies \{A, B, C\}$, $B \to D \implies \{A, B, C, D\}$, $CD \to E \implies \{A, B, C, D, E\}$.
  - Since $A \to R_1$ (and $A \to R_2$), the common attribute `A` is a superkey of $R_1$, guaranteeing a lossless join.
- **Likely Follow-Up:** What if we had split into $R_1(A, B, C)$ and $R_2(B, D, E)$ instead? ($R_1 \cap R_2 = \{B\}$; $B^+ = \{B, D\}$, which contains neither $R_1$ nor $R_2$, so that split would be **lossy**!)
- **Common Trap:** Checking only whether $R_1 \cap R_2 \ne \emptyset$—a non-empty intersection is necessary, *not* sufficient; the intersection must be a superkey of at least one piece!
</details>

<details>
<summary>[Intermediate] 148. (Numerical) Test this schedule for Conflict Serialisability: $S = R_1(X), R_2(X), W_1(X), R_2(Y), W_2(Y), W_1(Y)$.</summary>

- **Concise Answer:** **Not conflict-serialisable**, because the precedence graph has a cycle $T_1 \leftrightarrow T_2$.
- **Go Deeper:** Check all conflicting pairs (same item, different txns, at least one Write):
  - On $X$: $R_2(X)$ precedes $W_1(X) \implies \mathbf{T_2 \to T_1}$.
  - On $X$: $R_1(X)$ precedes $W_1(X)$ (same txn, no edge).
  - On $Y$: $R_2(Y)$ precedes $W_1(Y) \implies T_2 \to T_1$.
  - Wait—what about $W_2(Y)$ and $W_1(Y)$? $W_2(Y)$ precedes $W_1(Y) \implies T_2 \to T_1$.
  - Wait: check if there is *any* $T_1 \to T_2$ edge! $R_1(X)$ precedes $R_2(X)$ (R-R doesn't conflict!). No $W_1$ precedes any $R_2$ or $W_2$!
  - Therefore, the ONLY edge is $T_2 \to T_1$, which is **acyclic**! So $S$ **IS conflict-serialisable**, equivalent to **$T_2 \to T_1$**!
- **Likely Follow-Up:** What if we add $W_1(X)$ *before* $R_2(X)$? (Then $W_1(X) \to R_2(X)$ adds $T_1 \to T_2$, creating cycle $T_1 \leftrightarrow T_2$ and making it non-serialisable!)
- **Common Trap:** Drawing a precedence edge for $R_1(X)$ before $R_2(X)$—two reads **never** conflict! Always verify every edge carefully.
</details>

<details>
<summary>[Intermediate] 149. (Numerical) Given a 2-pass Grace Hash Join of $R$ ($M = 1{,}000$ pages) and $S$ ($N = 5{,}000$ pages) with $B = 52$ buffer pages, will it finish in 2 passes, and what is the I/O cost?</summary>

- **Concise Answer:** **Yes**, it finishes in 2 passes with total I/O cost **$3 \times (M + N) = 18{,}000$ page I/Os**.
- **Go Deeper:**
  - **Pass 1 (Partition):** Use 1 input buffer + $B - 1 = 51$ output buffers to hash-partition $R$ and $S$ into $51$ buckets on disk.
  - Each partition of $R$ has average size $\lceil 1000 / 51 \rceil \approx 20$ pages.
  - **Pass 2 (Build & Probe):** Since $20 \le B - 2 = 50$ pages, each $R_i$ partition fits completely in memory!
  - **I/O Cost:** Read $R, S$ ($6{,}000$) + Write partitions ($6{,}000$) + Read partitions ($6{,}000$) $= \mathbf{18{,}000}$ I/Os.
- **Likely Follow-Up:** What if $M = 10{,}000$ pages with $B = 52$? (Each partition is $\approx 196 > 50$ pages, requiring recursive partitioning—or a 3rd pass!)
- **Common Trap:** Partitioning the *larger* table $S$ to fit in memory instead of the *smaller* table $R$.
</details>

<details>
<summary>[Scenario] 150. (Scenario) A query `SELECT * FROM orders WHERE user_id = 42 AND status = 'SHIPPED' ORDER BY created_at DESC LIMIT 20` takes 2.5 seconds on a 50M-row table. How do you fix it?</summary>

- **Concise Answer:** Create a composite index on **`(user_id, status, created_at DESC)`** (equality columns first, sort/range column last) and select only needed columns instead of `SELECT *`.
- **Go Deeper:** With `(user_id, status, created_at)`, the engine seeks directly to the end of `(42, 'SHIPPED')` and reads the first 20 entries in index order—cutting latency from 2.5s to < 2 ms without any `Sort` node! If only a few columns are needed (e.g., `id, total, created_at`), add `INCLUDE (total)` in PostgreSQL for an Index-Only Scan.
- **Likely Follow-Up:** Why shouldn't `created_at` come *first* in the index? (Because `created_at` is an `ORDER BY`/range column—putting it first would scan all users' recent orders and filter `user_id = 42`.)
- **Common Trap:** Creating 3 separate single-column indexes on `(user_id)`, `(status)`, and `(created_at)` instead of one composite index.
</details>

<details>
<summary>[Scenario] 151. (Scenario) Two concurrent transactions run `SELECT balance FROM accounts WHERE id = 1` (sees `100`) and both run `UPDATE accounts SET balance = balance - 80 WHERE id = 1`. What happens in PostgreSQL vs MySQL InnoDB?</summary>

- **Concise Answer:** Because the `UPDATE` uses relative `balance - 80` (atomic), in **PostgreSQL `Read Committed`** the second txn waits, re-evaluates on the committed `20`, and sets `-60`; in **PostgreSQL `Repeatable Read`** it **aborts** (`40001`). In **MySQL `Repeatable Read`** it waits and sets `-60` (unless `CHECK (balance >= 0)` rejects it).
- **Go Deeper:** Notice the critical difference if the code instead did `new_bal = old_bal - 80; UPDATE ... SET balance = :new_bal`: in both engines' `Read Committed` (and MySQL's `Repeatable Read`!), the second `UPDATE` would blindly overwrite `20` with `20`, causing a **Lost Update**! Always use `SELECT ... FOR UPDATE` or `CHECK (balance >= 0)` + atomic `SET balance = balance - 80 WHERE balance >= 80`.
- **Likely Follow-Up:** How do you prevent negative balances cleanly? (Use `UPDATE accounts SET balance = balance - 80 WHERE id = 1 AND balance >= 80` and check `affected_rows == 1`, plus a `CHECK (balance >= 0)` safety net.)
- **Common Trap:** Relying on MySQL's default `Repeatable Read` to catch a read-then-blind-write Lost Update—it won't!
</details>

<details>
<summary>[Scenario] 152. (Scenario) Your `orders` table has 200M rows, and 99.5% have `status = 'COMPLETED'`, while 0.5% have `status = 'PENDING'`. A background worker polls `WHERE status = 'PENDING' LIMIT 100`. How do you index it?</summary>

- **Concise Answer:** Create a **Partial Index** (`CREATE INDEX idx_orders_pending ON orders(created_at) WHERE status = 'PENDING'`) and use **`FOR UPDATE SKIP LOCKED`** in the worker query.
- **Go Deeper:** A full index on `status` would index all 200M rows (~4 GB) and bloat on every insert. The partial index indexes only the ~1M `'PENDING'` rows (~20 MB), fits entirely in RAM, and automatically shrinks as orders move to `'COMPLETED'`. Adding `FOR UPDATE SKIP LOCKED` lets multiple workers poll concurrently without lock contention.
- **Likely Follow-Up:** Does MySQL InnoDB support partial indexes? (Not directly—in MySQL 8.0, you can emulate it with a virtual generated column `pending_id` that is `NULL` when `status != 'PENDING'` and index `pending_id`, or use a separate `pending_orders` queue table.)
- **Common Trap:** Indexing a 2-value status column with a normal B+ tree and forgetting `SKIP LOCKED` on multi-worker polling.
</details>

<details>
<summary>[Scenario] 153. (Scenario) An `EXPLAIN ANALYZE` shows `Seq Scan on events` even though `idx_events_created_at` exists. The query is `WHERE created_at::date = '2026-12-01'`. Why, and how do you fix it?</summary>

- **Concise Answer:** Casting `created_at::date` wraps the indexed column in a function/expression, making the predicate **non-sargable** so the B+ tree on `created_at` cannot be used.
- **Go Deeper:** Rewrite it as a half-open range predicate:
  ```sql
  WHERE created_at >= '2026-12-01 00:00:00+00'
    AND created_at <  '2026-12-02 00:00:00+00'
  ```
  Half-open intervals (`>=` and `<`) also avoid `BETWEEN` midnight precision bugs (`23:59:59.999999`).
- **Likely Follow-Up:** What if the application query *cannot* be changed? (Create an **expression index** on `(created_at::date)`—provided the cast is `IMMUTABLE`, e.g., `((created_at AT TIME ZONE 'UTC')::date)`!)
- **Common Trap:** Using `BETWEEN '2026-12-01' AND '2026-12-01 23:59:59'` and missing events at `23:59:59.500`.
</details>

<details>
<summary>[Scenario] 154. (Scenario) Production PostgreSQL latency suddenly spikes, and `pg_stat_activity` shows `autovacuum` stuck and `dead_tuples` growing into tens of millions. What is the likely cause?</summary>

- **Concise Answer:** A **long-running open transaction** (or `idle in transaction` session, or an abandoned **replication slot**) is pinning the oldest `xmin` horizon, preventing `VACUUM` from reclaiming dead tuples.
- **Go Deeper:** Check `pg_stat_activity` for old `backend_xmin` / `xact_start` and `pg_replication_slots` for `active = false` slots with huge `xmin` or retained WAL. Terminate the culprit (`pg_terminate_backend`), drop unused replication slots, and configure `idle_in_transaction_session_timeout = '5min'` to prevent recurrence.
- **Likely Follow-Up:** Why does a dead logical/physical replication slot with `hot_standby_feedback` or `wal_keep` cause disk exhaustion too? (The primary retains all WAL segments needed by the disconnected slot until disk fills 100%!)
- **Common Trap:** Restarting PostgreSQL or running `VACUUM FULL` without killing the idle transaction/slot first—the bloat will immediately return.
</details>

<details>
<summary>[Scenario] 155. (Scenario) You need to add a `NOT NULL` column with a default value and a `FOREIGN KEY` to a 500M-row table in production with zero downtime. How do you do it safely?</summary>

- **Concise Answer:** Avoid long `ACCESS EXCLUSIVE` locks: in PostgreSQL 11+, `ADD COLUMN ... DEFAULT ... NOT NULL` is instant (metadata-only) if the default is non-volatile; for `CHECK`/`FOREIGN KEY`, add it as **`NOT VALID`** first, then **`VALIDATE CONSTRAINT`** (which takes only a `SHARE UPDATE EXCLUSIVE` lock allowing concurrent reads/writes!).
- **Go Deeper:** Always set `SET lock_timeout = '2s'` before any DDL so a blocked `ALTER TABLE` doesn't queue behind a long `SELECT` and pile up *every* subsequent read/write behind it! For indexes, always use `CREATE INDEX CONCURRENTLY`. In MySQL 8.0, use `ALGORITHM=INSTANT` for adding nullable/default columns, or `gh-ost` / `pt-online-schema-change` for heavy table rebuilds.
- **Likely Follow-Up:** Why is `lock_timeout` critical even for a "fast metadata-only" `ALTER TABLE`? (Because `ALTER TABLE` needs a brief `ACCESS EXCLUSIVE` lock; if a 30-second reporting query holds `ACCESS SHARE`, the waiting `ALTER` blocks *all* new `SELECT`/`INSERT` queries behind it in the lock queue!)
- **Common Trap:** Running `ALTER TABLE big_table ADD CONSTRAINT fk_...` directly in production and locking out all writes for 20 minutes while scanning 500M rows.
</details>

<details>
<summary>[Scenario] 156. (Scenario) A user reports: "I updated my bio and hit refresh, and my old bio reappeared!" Your architecture uses 1 Primary + 3 Async Read Replicas. Diagnose and fix.</summary>

- **Concise Answer:** Classic **replication lag** violating **Read-Your-Own-Writes** consistency: the `POST` hit the primary, and the immediate `GET` hit an async replica that hadn't replayed the WAL/binlog yet.
- **Go Deeper:** Fix options in order of practicality:
  1. **Session-pinned primary reads:** Set a short-lived cookie/Redis flag (`wrote_at`) on writes; route that user's reads to the primary for the next 3–5 seconds.
  2. **Causal LSN/GTID token:** Return the primary's commit LSN to the client/session and have the replica wait until `pg_last_wal_replay_lsn() >= token` (with timeout fallback to primary).
  3. **Synchronous `remote_apply`** (only if latency budget allows cross-AZ RTT on every write).
- **Likely Follow-Up:** Why shouldn't you fix this by turning off read replicas and sending 100% of reads to the primary? (You lose horizontal read scaling and risk overloading the primary.)
- **Common Trap:** Blaming browser cache when the `GET` actually hit a lagging replica.
</details>

<details>
<summary>[Scenario] 157. (Scenario) Design a database schema for a Multi-Tenant SaaS app: Shared DB/Shared Schema vs Shared DB/Separate Schemas vs Separate DBs.</summary>

- **Concise Answer:** **Shared Schema** (`tenant_id` column + composite indexes + RLS) scales to 10,000+ tenants with lowest ops cost; **Separate Schemas** gives logical isolation for 10–500 tenants; **Separate DBs** gives full noisy-neighbour, compliance, and per-tenant backup isolation for enterprise tiers.
- **Go Deeper:** In Shared Schema, put `tenant_id` first in composite indexes `(tenant_id, ...)` and enforce **Row-Level Security (RLS)** (`USING (tenant_id = current_setting('app.tenant_id')::uuid)`) so a missing `WHERE` clause can never leak cross-tenant data. Separate DBs per tenant hit connection-pool and migration-orchestration bottlenecks past a few hundred DBs.
- **Likely Follow-Up:** How do you handle one giant enterprise tenant in a Shared Schema? (Use **hybrid/pod sharding**: keep SMBs in shared DB pods, and give enterprise tenants dedicated DB instances/shards.)
- **Common Trap:** Using Separate Schemas in PostgreSQL for 50,000 tenants—50,000 × 30 tables = 1.5M catalog entries, bloating `pg_catalog`, autovacuum, and connection memory!
</details>

<details>
<summary>[Scenario] 158. (Scenario) An e-commerce site has a flash sale: 10,000 users click "Buy" simultaneously for 50 units of `SKU-123`. How do you prevent overselling without deadlocking or crashing the DB?</summary>

- **Concise Answer:** Use an **atomic conditional update** (`UPDATE inventory SET stock = stock - 1 WHERE sku = 'SKU-123' AND stock >= 1`) or decrement atomically in **Redis** (`DECR`/Lua script) and persist async orders—never `SELECT stock` then `UPDATE`.
- **Go Deeper:** On a single hot row (`SKU-123`), 10,000 concurrent `UPDATE`s serialise on one row lock (queueing connections). Mitigate by: (1) bounding DB pool size (PgBouncer), (2) rejecting early in Redis/rate-limiter once 50 units are claimed, or (3) **sharding the inventory row** into 10 buckets (`SKU-123#0..#9`, 5 units each) to 10x DB row-lock concurrency!
- **Likely Follow-Up:** What if a user's payment fails after reserving 1 unit? (Use a short-lived `reservations` row with `expires_at` and release stock via a compensating transaction/expiry sweep.)
- **Common Trap:** Using `SELECT stock ...` in `Read Committed` and checking `if stock > 0` in application code—guaranteed oversell under concurrency.
</details>

<details>
<summary>[Scenario] 159. (Numerical) Suppose a table has 10M rows, 200 bytes/row, 8 KB pages (with ~8,000 B usable). How many heap pages does it occupy, and how fast is a Seq Scan vs a 10% selectivity Index Scan?</summary>

- **Concise Answer:** It occupies **250,000 heap pages** (~2 GB). A **Seq Scan** reads 250,000 pages sequentially; a **10% Index Scan** (1M random row lookups) can touch up to **1M random page I/Os** (if uncached), making the Seq Scan far faster!
- **Go Deeper:**
  - Rows per page $= 8000 / 200 = 40$ rows/page.
  - Total pages $= 10{,}000{,}000 / 40 = 250{,}000$ pages.
  - With 10% random rows scattered across 250,000 pages, almost *every* page has $\approx 4$ matching rows ($1 - (1 - 0.1)^{40} \approx 98.5\%$ of pages!). Reading 98.5% of pages via random index pointers is much slower than a single sequential scan (or a **Bitmap Heap Scan**, which reads each page once in physical order).
- **Likely Follow-Up:** At what selectivity does a pure Index Scan usually beat a Seq Scan? (Typically < 1–5% for uncorrelated heap order, or higher if `correlation ≈ 1.0` or it's an Index-Only Scan.)
- **Common Trap:** Assuming 10% selectivity = 10% of heap pages! Because each page holds 40 rows, 10% of rows touches ~98.5% of pages.
</details>

<details>
<summary>[Scenario] 160. (Scenario) You need to delete 80 million old rows out of a 100-million-row `audit_logs` table in production without downtime or replication lag spikes. How do you do it?</summary>

- **Concise Answer:** Never run one giant `DELETE FROM audit_logs WHERE created_at < ...`. Either **create a new table** with the 20M kept rows and swap names, **partition by month** and `DROP` old partitions, or **batch-delete** in chunks of 5,000–10,000 rows with `COMMIT` + short sleeps between batches.
- **Go Deeper:** A single 80M-row `DELETE` holds a massive transaction open for hours, generates tens of GBs of WAL (spiking replication lag), bloats undo/dead tuples, and prevents `VACUUM`. If keeping 20% of rows, `CREATE TABLE audit_logs_new AS SELECT * ...` + index + atomic `ALTER TABLE RENAME` inside a brief lock is often 10x faster; going forward, convert `audit_logs` to **time-range partitioning** so retention is an instant `DROP TABLE old_partition`.
- **Likely Follow-Up:** After batch-deleting 80M rows in PostgreSQL, why doesn't disk usage (`df -h`) drop immediately? (`DELETE` + `VACUUM` marks dead space reusable *inside* existing table files; only `VACUUM FULL` or `pg_repack`—online!—shrinks files back to the OS.)
- **Common Trap:** Running `VACUUM FULL` in production to reclaim space—it locks the entire table exclusively for hours! Use **`pg_repack`** for online table compaction.
</details>

---

**Navigation:** [Previous: Module 08 (Distributed & NoSQL)](../08-distributed-and-nosql/README.md) | [Module Index](./README.md) | [Next: Module 10 (DBMS Cheatsheets)](../10-cheatsheets/README.md)
