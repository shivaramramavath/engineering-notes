# DBMS Quick-Reference Cheatsheets

> **Summary:** High-density revision tables and formulas for ACID, isolation levels, concurrency anomalies, normal forms, index types, SQL sub-languages, B+ trees, functional dependencies, join algorithms, ARIES recovery, and distributed data.

---

## Table of Contents
1. [ACID Properties](#1-acid-properties)
2. [Isolation Levels: SQL-92 vs PostgreSQL vs MySQL InnoDB](#2-isolation-levels-sql-92-vs-postgresql-vs-mysql-innodb)
3. [Concurrency Anomaly Matrix](#3-concurrency-anomaly-matrix)
4. [Normal Forms (1NF–5NF & BCNF)](#4-normal-forms-1nf5nf--bcnf)
5. [FD Closure, Armstrong's Axioms & Decomposition Formulas](#5-fd-closure-armstrongs-axioms--decomposition-formulas)
6. [Index Types Comparison](#6-index-types-comparison)
7. [B+ Tree Capacity & Height Formulas](#7-b-tree-capacity--height-formulas)
8. [SQL Command Categories (DDL, DML, DCL, TCL)](#8-sql-command-categories-ddl-dml-dcl-tcl)
9. [Join Algorithms & Query Execution](#9-join-algorithms--query-execution)
10. [WAL & ARIES Recovery Phases](#10-wal--aries-recovery-phases)
11. [CAP, PACELC & NoSQL Data Models](#11-cap-pacelc--nosql-data-models)

---

## 1. ACID Properties

| Property | Meaning | Primary Mechanism | What It Prevents |
| :--- | :--- | :--- | :--- |
| **Atomicity** | All operations in a transaction succeed or none take effect | **Undo log** / WAL rollback (abort reverts partial writes) | Partial updates on crash or `ROLLBACK` |
| **Consistency** | Transaction moves DB from one valid state to another | Constraints (`PK`, `FK`, `CHECK`, `UNIQUE`, triggers) + application invariants | Constraint violations and broken invariants |
| **Isolation** | Concurrent transactions do not interfere with each other | **MVCC** (snapshots) and/or **2PL** (locks, gap/next-key locks), **SSI** | Dirty reads, lost updates, phantom reads, write skew |
| **Durability** | Once committed, changes survive crashes and power loss | **WAL** (`fsync` redo log records before `COMMIT` returns) + checkpoints | Lost committed data after crash |

---

## 2. Isolation Levels: SQL-92 vs PostgreSQL vs MySQL InnoDB

| Isolation Level | SQL-92 Standard Definition | PostgreSQL Behaviour | MySQL (InnoDB) Behaviour |
| :--- | :--- | :--- | :--- |
| **Read Uncommitted** | Allows dirty reads, non-repeatable reads, phantoms | **Behaves identically to Read Committed** (no dirty reads) | Allows dirty reads (reads uncommitted changes without locks) |
| **Read Committed** | Prevents dirty reads; allows non-repeatable & phantoms | **Default.** Fresh **MVCC snapshot per SQL statement** | Fresh **MVCC consistent read snapshot per SQL statement** |
| **Repeatable Read** | Prevents dirty & non-repeatable reads; SQL-92 allows phantoms | **Snapshot Isolation** (snapshot at first statement of txn); **prevents phantoms** too, but allows **write skew** | **Default.** MVCC snapshot at first consistent read; **Next-Key Locking** (record + gap lock) prevents phantoms on **locking reads** (`SELECT ... FOR UPDATE`) |
| **Serializable** | Full serialisability (equivalent to some serial order) | **Serializable Snapshot Isolation (SSI)** — optimistic conflict detection via `SIREAD` locks; aborts with `40001` on rw-antidependency cycles | **Strict 2PL** — plain `SELECT`s implicitly become `SELECT ... FOR SHARE` (locking reads) |

> **Key Interview Distinction:**
> - **PostgreSQL Default:** `Read Committed` (statement-level MVCC snapshot).
> - **MySQL InnoDB Default:** `Repeatable Read` (transaction-level MVCC snapshot + Next-Key Locks for locking reads).

---

## 3. Concurrency Anomaly Matrix

| Anomaly | Definition | Read Uncommitted | Read Committed | Repeatable Read (SQL-92 / PG / MySQL) | Serializable |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Dirty Read** | Reading uncommitted data from another active txn | Possible (SQL-92, MySQL) / **No** (PG) | Prevented | Prevented | Prevented |
| **Non-Repeatable (Fuzzy) Read** | Re-reading the same row yields different values after another txn commits | Possible | Possible | Prevented | Prevented |
| **Phantom Read** | Re-running a range query returns new/deleted rows committed by another txn | Possible | Possible | **SQL-92:** Possible<br>**PG:** Prevented<br>**MySQL:** Prevented on locking reads (snapshot protects plain reads) | Prevented |
| **Lost Update** | Two txns read-modify-write same row; second overwrites first | Possible | Possible (unless atomic `UPDATE` or `FOR UPDATE`) | **PG:** Prevented (first-committer-wins abort)<br>**MySQL:** Prevented for locking reads; possible with plain snapshot read + blind update | Prevented |
| **Write Skew** | Two txns read overlapping set via snapshot and update **disjoint** rows, violating invariant | Possible | Possible | **Possible** in Snapshot Isolation (PG `Repeatable Read`) & MySQL `Repeatable Read` plain reads | Prevented (**PG SSI** aborts; **MySQL** locks) |

---

## 4. Normal Forms (1NF–5NF & BCNF)

| Normal Form | Formal Condition | Eliminates | Dependency Preserving? | Lossless Join? |
| :--- | :--- | :--- | :---: | :---: |
| **1NF** | Every attribute domain is **atomic** (no repeating groups / multi-valued cells) | Repeating groups, nested tables | Yes | Yes |
| **2NF** | In 1NF + **no partial dependency** (no non-prime attribute depends on a proper subset of any candidate key) | Partial dependencies on composite keys | Yes | Yes |
| **3NF** | In 2NF + for every non-trivial FD $X \to A$, either $X$ is a **superkey** OR $A$ is a **prime attribute** | Transitive dependencies of non-prime attributes | **Always Yes** | **Always Yes** |
| **BCNF** | For every non-trivial FD $X \to A$, $X$ **must be a superkey** | All FD-based redundancy (including prime-attribute dependencies) | **Not always** | **Always Yes** |
| **4NF** | In BCNF + for every non-trivial **MVD** $X \twoheadrightarrow Y$, $X$ is a superkey | Independent multi-valued facts stored together | Not always | Always Yes |
| **5NF (PJNF)** | Every non-trivial **join dependency** is implied by candidate keys | Cyclic 3-way+ join anomalies | Not always | Always Yes |

> **Prime vs Non-Prime Attribute:** A **prime attribute** belongs to *at least one* candidate key; a **non-prime attribute** belongs to *none*.

---

## 5. FD Closure, Armstrong's Axioms & Decomposition Formulas

### Armstrong's Axioms (Sound & Complete)
- **Reflexivity:** If $Y \subseteq X$, then $X \to Y$.
- **Augmentation:** If $X \to Y$, then $XZ \to YZ$.
- **Transitivity:** If $X \to Y$ and $Y \to Z$, then $X \to Z$.
- **Derived Rules:** Union ($X \to Y, X \to Z \implies X \to YZ$), Decomposition ($X \to YZ \implies X \to Y, X \to Z$), Pseudotransitivity ($X \to Y, WY \to Z \implies WX \to Z$).

### Attribute Closure $X^+$ Algorithm
```pseudo
result = X
repeat until no change:
    for each FD (A -> B) in F:
        if A is a subset of result:
            result = result union B
return result
```
- **$X$ is a superkey** iff $X^+ = R$ (all attributes).
- **$X$ is a candidate key** iff $X^+ = R$ and no proper subset $Y \subset X$ has $Y^+ = R$.

### Shortcut for Finding Candidate Keys
1. Classify attributes of $R$:
   - **L-only** (only on LHS of FDs) or **Neither** (not in any FD) $\implies$ **Must be in every candidate key** (core attributes).
   - **R-only** (only on RHS of FDs) $\implies$ **Never in any candidate key** (unless all attributes are R-only, impossible for non-trivial FDs).
   - **Both (LR)** $\implies$ May or may not be in candidate keys.
2. Compute $(\text{Core})^+$. If $(\text{Core})^+ = R$, then **Core is the unique candidate key**. Otherwise, test Core + subsets of LR attributes in increasing size.

### Lossless Join Test (Binary Decomposition $R \to R_1, R_2$)
Decomposition is **lossless** iff:
$$(R_1 \cap R_2) \to R_1 \quad \text{OR} \quad (R_1 \cap R_2) \to R_2 \quad \text{holds in } F^+$$
*(Equivalently: $(R_1 \cap R_2)^+$ contains all attributes of $R_1$ or all attributes of $R_2$.)*

### Dependency Preservation Test
Decomposition $R \to \{R_1, R_2, \dots, R_k\}$ preserves $F$ iff for every $X \to Y \in F$, $Y \subseteq X^+$ when computing closure using only projections of $F$ onto each $R_i$.

---

## 6. Index Types Comparison

| Index Type | Structure | Lookup Cost | Range Scan? | Write Overhead | Best Use Case |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Clustered (Primary)** | Table rows stored directly in B+ tree leaf order (max 1 per table) | $O(\log_B N)$ | **Excellent** (sequential I/O) | High on random PK inserts (page splits) | Primary key / range-heavy access (e.g., InnoDB `PRIMARY KEY`) |
| **Secondary (Non-Clustered)** | B+ tree leaves store `(key, PK)` (InnoDB) or `(key, TID/ctid)` (PG) | $O(\log_B N)$ + heap/PK lookup | Good (random I/O unless covering) | Moderate (extra tree maintained) | Filtering on non-PK columns |
| **Covering Index** | Secondary B+ tree containing all columns needed by query (`INCLUDE`) | $O(\log_B N)$ (**Index-Only Scan**) | **Excellent** | Slightly higher (wider leaf entries) | Eliminating heap/PK table lookups |
| **Partial / Filtered** | B+ tree built only on rows matching `WHERE` predicate | Smaller $O(\log_B N')$ | Good (within predicate) | Lower (skips non-matching rows) | Skewed data (e.g., `WHERE status = 'PENDING'`) |
| **Hash Index** | Bucketed hash table on search key | $O(1)$ avg | **No** (equality `=` only) | Low–Moderate | Exact equality lookups (or in-memory hash join) |
| **Bitmap Index** | Bit array per distinct value (`1` = row has value) | Bitwise `AND`/`OR`/`NOT` | Poor | **Very High** (row lock contention) | Read-mostly OLAP / data warehouses, low-cardinality columns |
| **GIN / Inverted Index** | Maps tokens/elements $\to$ posting lists of row IDs | Fast token lookup | No (token/array/JSONB) | High (batched via pending list in PG) | Full-text search, `JSONB`, array containment (`@>`) |

---

## 7. B+ Tree Capacity & Height Formulas

Let:
- $B$ = Page / Block size (bytes)
- $K$ = Search key size (bytes)
- $P$ = Block pointer size (bytes)
- $R$ = Record pointer / RID size (bytes)

### Order $p$ (Max Children per Internal Node)
$$p \cdot P + (p - 1) \cdot K \le B \implies p = \left\lfloor \frac{B + K}{P + K} \right\rfloor$$

### Leaf Node Capacity ($p_{\text{leaf}}$ entries, with 1 sibling pointer $P$)
$$p_{\text{leaf}} \cdot (K + R) + P \le B \implies p_{\text{leaf}} = \left\lfloor \frac{B - P}{K + R} \right\rfloor$$

### Min / Max Constraints (Order $p$, Leaf capacity $L$)
| Node Type | Min Children | Max Children | Min Keys | Max Keys |
| :--- | :---: | :---: | :---: | :---: |
| **Root (if non-leaf)** | $2$ | $p$ | $1$ | $p - 1$ |
| **Internal Node** | $\lceil p / 2 \rceil$ | $p$ | $\lceil p / 2 \rceil - 1$ | $p - 1$ |
| **Leaf Node** | — | — | $\lceil L / 2 \rceil$ (or $\lfloor (p_{\text{leaf}})/2 \rfloor$) | $L$ |

### Worst-Case Tree Height $h$ for $N$ Records
- **Minimum fan-out** per internal node (below root) = $f_{\min} = \lceil p / 2 \rceil$.
- **Minimum leaf entries** per leaf = $l_{\min}$.
- Maximum records at height $h$ (counting root at level 1, leaves at level $h$):
  - **Best case (full):** $N_{\max} = p^{h-1} \cdot L$
  - **Worst case (sparse):** $N_{\min} = 2 \cdot f_{\min}^{h-2} \cdot l_{\min}$ (for $h \ge 2$)
- **Approximate height:** $h \approx \lceil \log_{f}(N / L) \rceil + 1$

---

## 8. SQL Command Categories (DDL, DML, DCL, TCL)

| Category | Full Name | Commands | Auto-Commit Behaviour |
| :--- | :--- | :--- | :--- |
| **DDL** | Data Definition Language | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`, `COMMENT` | **PostgreSQL:** Transactional (can `ROLLBACK`).<br>**MySQL:** Implicitly commits active transaction! |
| **DML** | Data Manipulation Language | `SELECT` (*DQL*), `INSERT`, `UPDATE`, `DELETE`, `MERGE` | Transactional (subject to `COMMIT` / `ROLLBACK`) |
| **DCL** | Data Control Language | `GRANT`, `REVOKE` | **PostgreSQL:** Transactional.<br>**MySQL:** Implicitly commits. |
| **TCL** | Transaction Control Language | `BEGIN` / `START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `SET TRANSACTION` | Controls transaction boundaries |

### `DELETE` vs `TRUNCATE` vs `DROP`
| Aspect | `DELETE` | `TRUNCATE` | `DROP` |
| :--- | :--- | :--- | :--- |
| **Category** | DML | DDL | DDL |
| **Scope** | Row-by-row (supports `WHERE`) | All rows (no `WHERE`) | Entire table + schema + indexes |
| **Logging** | Logs every deleted row | Logs page/extent deallocation (minimal) | Logs catalog/data-file removal |
| **Triggers** | Fires `ON DELETE` triggers | Does **not** fire row triggers | No |
| **Space / Identity** | Marks space reusable; keeps `AUTO_INCREMENT`/sequence | Reclaims pages; resets `AUTO_INCREMENT` (MySQL) / optional `RESTART IDENTITY` (PG) | Removes table completely |

---

## 9. Join Algorithms & Query Execution

| Algorithm | Best When | Time / I/O Cost (Pages $M, N$) | Memory Requirement | Output Sorted? |
| :--- | :--- | :---: | :---: | :---: |
| **Block Nested Loop Join** | Small outer table or non-equi joins (`<`, `!=`) | $O(M + \lceil M / (B-2) \rceil \cdot N)$ | $B$ buffer pages | No |
| **Index Nested Loop Join** | Small outer table + index on inner join key | $O(M + |R| \cdot c_{\text{index}})$ | Small | No |
| **Hash Join** | Unsorted tables, **equi-joins (`=`)**, large inputs | $O(3(M + N))$ (2-pass Grace Hash Join) | $\approx \sqrt{M}$ pages to avoid recursive partitioning | No |
| **Sort-Merge Join** | Inputs pre-sorted (e.g., clustered index) or output needs `ORDER BY` | $O(M + N)$ if pre-sorted; else sort + merge | Enough for merge runs | **Yes** |

### SQL Logical Execution Order vs Written Order
- **Written:** `SELECT` $\to$ `FROM` $\to$ `WHERE` $\to$ `GROUP BY` $\to$ `HAVING` $\to$ `ORDER BY` $\to$ `LIMIT`
- **Logical Evaluation:** `FROM` / `JOIN` $\to$ `WHERE` $\to$ `GROUP BY` $\to$ `HAVING` $\to$ `SELECT` (incl. Window Functions) $\to$ `DISTINCT` $\to$ `ORDER BY` $\to$ `LIMIT / OFFSET`

---

## 10. WAL & ARIES Recovery Phases

| Phase | Direction | Purpose | Key Data Structures Used |
| :--- | :---: | :--- | :--- |
| **1. Analysis** | Forward (from last checkpoint) | Reconstructs **Transaction Table** (active/in-flight txns at crash) and **Dirty Page Table (DPT)** (`recLSN` of dirty pages); finds `RedoLSN = min(recLSN)` | Master record $\to$ Checkpoint $\to$ WAL forward |
| **2. Redo** | Forward (from `RedoLSN`) | **Repeats history** for *all* logged updates (even uncommitted ones) where `pageLSN < logRecord.LSN` | Dirty Page Table + WAL |
| **3. Undo** | Backward (from end of WAL) | Rolls back all **loser** (uncommitted) transactions in reverse LSN order, writing **Compensation Log Records (CLRs)** with `UndoNextLSN` | Transaction Table (`lastLSN`) + `prevLSN` chain |

> **ARIES Golden Rules:**
> - **WAL Rule:** Log record must be flushed to disk *before* the dirty data page is flushed (`pageLSN <= flushedLSN`).
> - **Force-at-Commit? No** (No-Force: dirty pages stay in buffer pool; WAL guarantees durability).
> - **Steal? Yes** (Steal: buffer pool can evict uncommitted dirty pages; Undo log / WAL guarantees atomicity).

---

## 11. CAP, PACELC & NoSQL Data Models

### CAP & PACELC
- **CAP Theorem:** Under a **Network Partition (P)**, a distributed store must choose between **Consistency (C)** (linearisability — every read sees the latest write or errors) and **Availability (A)** (every non-failing node responds, possibly stale).
- **PACELC:**
  - **If P (Partition):** choose **A** or **C**.
  - **Else (E — normal operation):** choose **L** (lower Latency) or **C** (strong Consistency).
  - Examples: **Dynamo / Cassandra** = `PA/EL`; **Spanner / CockroachDB / HBase** = `PC/EC`; **MongoDB (default majority write/read)** = `PC/EC` (configurable).

### NoSQL Data Models
| Model | Examples | Core Access Pattern | Strength | Weakness |
| :--- | :--- | :--- | :--- | :--- |
| **Key-Value** | Redis, DynamoDB | `GET/PUT` by key | Sub-ms latency, trivial sharding | No ad-hoc multi-attribute queries |
| **Document** | MongoDB, Couchbase | Query by doc fields / nested JSON | Flexible schema, rich secondary indexes | Cross-document joins & multi-doc txns costlier |
| **Wide-Column** | Cassandra, HBase | Partition key + clustering columns | Massive write throughput, linear scale | Schema tied strictly to query patterns |
| **Graph** | Neo4j, Amazon Neptune | Multi-hop traversals | $O(1)$ per edge hop (index-free adjacency) | Harder to shard cleanly at web scale |

---

**Navigation:** [Previous: Module 09 (DBMS Interview Question Bank)](../09-interview-bank/README.md) | [Module Index](./README.md) | [DBMS Track Index](../README.md)
