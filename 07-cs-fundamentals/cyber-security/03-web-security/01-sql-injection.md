# SQL Injection (SQLi)

> **Summary:** SQL injection is an injection vulnerability (`A05:2025`) where untrusted input alters the syntactic structure of a SQL statement, prevented reliably by parameterised queries (prepared statements) combined with database least privilege.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [OWASP Top 10:2025 Overview](./00-owasp-top-10-overview.md) |
| **Interview Importance** | Editorial judgement: Core |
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
**SQL Injection (SQLi)** (CWE-89, under **`A05:2025` Injection**) occurs when an application constructs a SQL query by concatenating untrusted user input directly into the command string. Because the database parser cannot distinguish between developer-written SQL keywords and user-supplied data, specially crafted input can change the query's logic—leading to unauthorised data disclosure, data modification, or authentication bypass.

---

## 2. Why It Exists
Databases accept queries as text strings containing both **instructions** (`SELECT`, `WHERE`, `AND`, `OR`) and **literals** (usernames, IDs). Historically, developers built queries with string formatting or concatenation (`"SELECT ... WHERE id = " + userId`). Whenever an interpreter mixes control syntax and data in the same channel without strict separation, injection becomes possible.

---

## 3. Intuition & Analogy
Imagine a printed bank withdrawal slip where the pre-printed form says:
`Pay [ ________ ] the amount of $100.`
If you write `Alice` in the blank, the teller reads it as a name. If you instead write `Alice AND also transfer $10,000 to Bob`, and the teller blindly reads the whole sentence as one instruction, the data has rewritten the command. **Parameterised queries** act like a sealed data box: the teller reads the form's rules first, compiles the plan, and only then drops the sealed name inside the recipient slot—never re-parsing it as an instruction.

---

## 4. How It Works
Compare **vulnerable string concatenation** against **safe parameterised queries (prepared statements)**:

```mermaid
flowchart LR
    subgraph Vulnerable["Vulnerable: String Concatenation"]
        U1["Untrusted Input"] --> C1["Concatenate into SQL String"]
        C1 --> P1["DB Parses Combined String as Code"]
        P1 --> R1["Query Structure Altered"]
    end
    subgraph Safe["Safe: Parameterised Query"]
        U2["Untrusted Input"] --> B2["Bind as Typed Parameter"]
        Q2["Static SQL Template with ? / $1"] --> P2["DB Compiles Query Plan First"]
        P2 --> E2["Execute Plan with Bound Value"]
        B2 --> E2
    end
```

### Main SQLi Categories (Conceptual)
1. **In-band (Classic) SQLi:** Results or database error messages are returned directly in the same HTTP response (e.g., error-based or `UNION`-based queries).
2. **Inferential (Blind) SQLi:** No data or errors are shown, so behaviour is inferred from boolean response differences (true/false page changes) or measurable response delays (time-based).
3. **Out-of-band SQLi:** The database is induced to make a separate network request (e.g., DNS/HTTP) when in-band responses are unavailable.
4. **Second-order SQLi:** Input is safely stored in the database initially, then later concatenated unsafely into a different SQL query (e.g., a batch report job).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Parameterised Query (Prepared Statement)** | A SQL template with placeholders (`?`, `$1`, `@name`) compiled separately from bound parameter values. |
| **Escaping** | Prefixing special characters (like `'`) with backslashes; **insufficient alone** because unquoted numeric contexts and charset mismatches can bypass it. |
| **Principle of Least Privilege** | Granting the application's database account only the minimum permissions needed (e.g., no `DROP`, no `xp_cmdshell`, restricted schemas). |
| **Allowlist Validation** | Accepting only known-good structural values (e.g., `ASC`/`DESC` or specific column names) where SQL placeholders cannot be used. |
| **ORM** | Object-Relational Mapper (e.g., SQLAlchemy, Prisma, Hibernate); safe when using parameterised methods, still vulnerable if raw string interpolation is used. |

---

## 6. Worked Example / Numerical
Consider a harmless illustration of a login lookup query:

**Vulnerable approach (string concatenation):**
```sql
-- Application builds:
-- "SELECT id, role FROM users WHERE username = '" + inputUser + "' AND active = 1;"
-- If inputUser = "alice' OR '1'='1", the resulting SQL becomes:
SELECT id, role FROM users WHERE username = 'alice' OR '1'='1' AND active = 1;
```
The `'1'='1'` clause alters the `WHERE` predicate logic.

**Safe approach (parameterised query + least privilege):**
```sql
-- Step 1: Database parses and compiles the fixed SQL structure with placeholder $1
PREPARE find_user (TEXT) AS
  SELECT id, role FROM users WHERE username = $1 AND active = 1;

-- Step 2: Untrusted input is bound strictly as a literal string value
EXECUTE find_user('alice'' OR ''1''=''1');
```
Here, the database searches literally for a user whose `username` column equals the exact string `alice' OR '1'='1`—it cannot alter the `WHERE` clause.

**What about dynamic `ORDER BY` columns?**
Placeholders (`$1`) only bind *values*, not SQL identifiers (table/column names) or keywords (`ASC`/`DESC`). For those, use a strict **allowlist map**:
```pseudo
allowedSortCols = { "name": "username", "created": "created_at" }
column = allowedSortCols.get(userSortKey, "created_at")
```

---

## 7. Advantages, Disadvantages & Trade-Offs
| Defence Control | Effectiveness | Trade-Offs |
| :--- | :--- | :--- |
| **Parameterised Queries** | Eliminates value-context SQLi | Cannot parameterise table/column names or `ASC`/`DESC` (use allowlists there) |
| **Database Least Privilege** | Limits blast radius if a flaw exists | Requires separate DB roles for migrations vs. runtime app traffic |
| **Input Escaping Alone** | **Weak / Brittle** | Fails for unquoted integers (`WHERE id = $input`), character-encoding edge cases, and `ORDER BY` |
| **WAF (Web Application Firewall)** | Defence-in-depth only | Can be bypassed by encoding tricks and generates false positives; never a substitute for prepared statements |

---

## 8. Comparison Table
| Aspect | String Escaping Alone | Parameterised Queries + Least Privilege |
| :--- | :--- | :--- |
| **Code vs. Data Separation** | None — still one combined string | Strict — query plan compiled before data is bound |
| **Unquoted Numeric Context (`WHERE id = ...`)** | Fails (no quotes to escape) | Safe (bound as typed integer) |
| **Charset / Multi-byte Edge Cases** | Vulnerable to encoding mismatches | Safe (handled at protocol/bind layer) |
| **Second-Order SQLi Protection** | Fails if escaping is forgotten later | Safe whenever every query uses parameters |
| **Recommended as Primary Defence?** | **No** | **Yes** |

---

## 9. Real-World Usage
- **Database Drivers & ORMs:** PostgreSQL (`pg` `$1`), MySQL (`mysql2` `?`), Python (`psycopg` `%s`), Java (`PreparedStatement`), and ORMs (Prisma, Hibernate, SQLAlchemy) all use parameter binding natively.
- **Stored Procedures:** Safe *only* if they use parameters directly and do not build dynamic SQL strings internally via `EXEC(...)` or `EXECUTE IMMEDIATE`.
- **Database Role Separation:** Production web services connect as an `app_rw` role without `SUPERUSER`, `DROP TABLE`, or filesystem access; schema migrations run under a separate CI-only role.

---

## 10. Common Misconceptions
1. **"Escaping single quotes (`'`) prevents SQL injection."** — False. Escaping alone fails in unquoted numeric contexts (`WHERE id = 1 OR 1=1`), `ORDER BY` clauses, and character-set edge cases. **Parameterised queries** are the primary defence.
2. **"Using an ORM automatically makes us immune to SQLi."** — False. ORMs are safe for standard query builders, but developers frequently introduce SQLi via `.raw()`, `text()`, or string-interpolated `WHERE` fragments.
3. **"Stored procedures are always immune to SQLi."** — False. A stored procedure that concatenates parameters into a dynamic SQL string inside the database is just as vulnerable.
4. **"A WAF fixes SQL injection."** — False. A WAF is a compensating monitoring/filtering layer, not a root-cause fix.

---

## 11. Quick Revision
- **SQLi (`A05:2025`)** occurs when untrusted input is concatenated into a SQL query and parsed as SQL syntax.
- **Primary defence:** **Parameterised queries (prepared statements)** so code and data never mix.
- **Escaping alone is NOT sufficient** (fails on numeric contexts, identifiers, and charset mismatches).
- **Dynamic identifiers** (column names, sort direction) cannot be parameterised—use a strict **allowlist**.
- **Defence in depth:** Database **least privilege**, disabling verbose DB error messages in production, and safe ORM usage.
- **1-Minute Spoken Interview Answer:** "SQL injection happens when untrusted input is concatenated directly into a SQL string, allowing the input to alter the query's syntax and logic. Escaping quotes alone is not enough because it fails in unquoted numeric contexts, dynamic identifiers, and encoding edge cases. The primary fix is parameterised queries—or prepared statements—which compile the SQL structure first and bind user input strictly as typed data. For dynamic table or column names where placeholders aren't supported, we use strict server-side allowlists, backed by database least privilege and generic error handling."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is SQL injection, and why do parameterised queries prevent it?</summary>

- **Concise Answer (2–5 sentences):** SQL injection occurs when untrusted input is concatenated into a SQL query string, causing the database to parse data as executable SQL syntax. Parameterised queries (prepared statements) prevent it by sending the fixed SQL template to the database to compile first, and then binding user input strictly as typed literal values. Because the query plan is already fixed, bound values can never alter the SQL structure.
- **Go Deeper:** Even if a bound string contains quotes or SQL keywords, the database treats it purely as a literal value during comparison or insertion.
- **Likely Follow-Up:** *Does escaping single quotes achieve the same thing?* — No; escaping fails on unquoted numeric parameters, identifier positions, and multi-byte charset edge cases.
- **Common Trap:** Answering "validate input with regex" instead of leading with parameterised queries.
</details>

<details>
<summary>2. [Basic] Why is input escaping alone insufficient to stop SQL injection?</summary>

- **Concise Answer (2–5 sentences):** Escaping only targets specific characters like single quotes (`'`) inside string literals. If an input is placed into an unquoted numeric context (`WHERE id = ` + input), a `LIMIT` clause, or an `ORDER BY` identifier, no quotes are needed to alter the query. Escaping can also break under character-encoding mismatches between the app and the database.
- **Go Deeper:** Escaping is a brittle blocklist-like transformation, whereas parameterisation enforces structural separation at the database protocol level.
- **Likely Follow-Up:** *What if a legacy query has an unquoted integer parameter?* — Use a parameterised query with an integer bind, or strictly parse/cast to an integer before binding.
- **Common Trap:** Recommending `addslashes()` or custom regex quote-stripping as a complete fix.
</details>

<details>
<summary>3. [Basic] Are ORMs automatically safe from SQL injection?</summary>

- **Concise Answer (2–5 sentences):** ORMs are safe by default when you use their standard parameterised query builders, but they are not automatically immune. Developers can still introduce SQL injection whenever they drop down to raw SQL methods (like `.raw()` or `execute()`) and use string interpolation instead of bound parameters.
- **Go Deeper:** Some ORM helpers also accept raw expressions for sorting or filtering; code reviews and SAST rules should flag any string formatting inside database calls.
- **Likely Follow-Up:** *How do you pass a parameter safely to a raw ORM query?* — Use the ORM's bind-parameter syntax (e.g., `session.execute(text("... WHERE id = :id"), {"id": user_id})`).
- **Common Trap:** Assuming "we use Hibernate/Prisma/Django ORM, so we don't need to check for SQLi."
</details>

<details>
<summary>4. [Intermediate] How do you safely handle dynamic `ORDER BY` columns or table names where placeholders don't work?</summary>

- **Concise Answer (2–5 sentences):** SQL prepared-statement placeholders only bind literal values, not identifiers like column names, table names, or sort keywords (`ASC`/`DESC`). To handle them safely, map the user's input against a strict server-side allowlist (dictionary/enum) and only interpolate the mapped internal string—never the raw user input.
- **Go Deeper:** For example, `{"date": "created_at", "price": "unit_price"}.get(sort_param, "created_at")`. If the input isn't in the map, fall back to a safe default or return `400 Bad Request`.
- **Likely Follow-Up:** *Why not just quote the identifier?* — Even quoted identifiers can reference unintended sensitive columns if not allowlisted.
- **Common Trap:** Saying "just put `$1` after `ORDER BY`." Most SQL engines treat `ORDER BY $1` as sorting by a constant string, which does nothing or errors.
</details>

<details>
<summary>5. [Intermediate] Explain the difference between Classic (In-Band) SQLi and Blind SQLi.</summary>

- **Concise Answer (2–5 sentences):** In Classic (In-Band) SQLi, query results or database error messages are returned directly in the HTTP response. In Blind SQLi, the application suppresses database errors and does not display query output, so an attacker infers information indirectly from boolean page differences or measurable response-time delays.
- **Go Deeper:** Both have the exact same root cause (unparameterised SQL) and the exact same fix (parameterised queries).
- **Likely Follow-Up:** *Does hiding database error messages fix SQLi?* — No; it only turns an error-based SQLi into a blind SQLi, though hiding verbose errors is still good practice (`A02:2025` / `A10:2025`).
- **Common Trap:** Thinking Blind SQLi is harmless because no data is printed on screen.
</details>

<details>
<summary>6. [Intermediate] What is Second-Order SQL Injection, and how do you prevent it?</summary>

- **Concise Answer (2–5 sentences):** Second-order SQL injection occurs when untrusted input is safely stored in the database (for instance, via a parameterised `INSERT`), and later retrieved and concatenated unsafely into a different SQL query (such as an admin report or background job). Preventing it requires using parameterised queries consistently for *all* database operations, even when reading from your own database.
- **Go Deeper:** Developers often trust data already inside their own tables, forgetting that the original source was untrusted user input.
- **Likely Follow-Up:** *Why doesn't input validation at registration prevent it?* — Valid characters for a legitimate name (like `O'Brien`) can still break an unparameterised query later.
- **Common Trap:** Treating internal database columns as trusted SQL code.
</details>

<details>
<summary>7. [Intermediate] How does database least privilege complement parameterised queries?</summary>

- **Concise Answer (2–5 sentences):** Parameterised queries prevent SQLi at the code level, while database least privilege limits the blast radius if a flaw ever slips through. The web application's database user should only have `SELECT`/`INSERT`/`UPDATE`/`DELETE` on the specific tables it needs—never `SUPERUSER`, schema-altering rights, or OS-level command execution privileges.
- **Go Deeper:** Separate read-only replicas or restricted reporting roles further isolate sensitive tables (like `audit_logs` or `credentials`).
- **Likely Follow-Up:** *Should the web app use the same DB credentials as database migrations?* — No; migrations require DDL (`CREATE`/`ALTER`), which runtime web traffic should never have.
- **Common Trap:** Running the web application as `postgres`, `root`, or `sa`.
</details>

<details>
<summary>8. [Advanced] Are stored procedures always safe from SQL injection?</summary>

- **Concise Answer (2–5 sentences):** No. Stored procedures are only safe if they use their input parameters directly inside static SQL statements. If a stored procedure concatenates input parameters into a string and executes it dynamically (e.g., via `EXECUTE` or `sp_executesql` without parameter binding), it remains vulnerable to SQL injection.
- **Go Deeper:** Stored procedures also do not replace least privilege—if a procedure runs with elevated `DEFINER` privileges, any dynamic SQL inside it becomes even riskier.
- **Likely Follow-Up:** *How do you write dynamic SQL safely inside a stored procedure if truly needed?* — Use parameterised dynamic execution (`EXECUTE ... USING` in PostgreSQL or `sp_executesql` with parameter definitions in SQL Server) plus identifier allowlists.
- **Common Trap:** Claiming "moving SQL into stored procedures eliminates SQLi."
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Review the following pseudocode and identify two security flaws:
```pseudo
function getOrders(userId, sortBy):
    query = "SELECT id, total FROM orders WHERE user_id = " + userId + " ORDER BY " + sortBy
    return db.execute(query)
```
- **Solution:**
  1. `userId` is concatenated into an unquoted numeric context (`SQLi`). Fix: bind `userId` as a parameterised value (`WHERE user_id = $1`).
  2. `sortBy` is concatenated into `ORDER BY` (`SQLi`). Fix: validate `sortBy` against a strict server-side allowlist (e.g., `{"date": "created_at", "total": "total"}`).

**Problem 2:** A developer replaces `'` with `''` before building `"SELECT * FROM items WHERE id = " + itemId`. Why is this still vulnerable?
- **Solution:** `itemId` is in an **unquoted numeric context**. No single quote is needed to alter the query logic; parameterised binding (plus integer type enforcement) is required.

---

## 14. Further Reading
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Query Parameterization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html)
- [CWE-89: Improper Neutralization of Special Elements used in an SQL Command](https://cwe.mitre.org/data/definitions/89.html)

---
**Navigation:** [Previous: OWASP Top 10:2025 Overview](./00-owasp-top-10-overview.md) | [Module Index](./README.md) | [Next: Cross-Site Scripting (XSS)](./02-xss.md)
