# Database Users & Roles

> **Summary:** DBMSs separate human and programmatic consumers into distinct user categories—DBAs, Database Designers, Application Programmers, and End Users—and enforce least privilege through Role-Based Access Control (RBAC).

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [Database Languages (DDL, DML, DCL, TCL)](./04-database-languages-ddl-dml-dcl-tcl.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 15–20 min |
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
In DBMS theory and production operations, **Database Users** are the people and software services interacting with the database at different abstraction levels:
1. **Database Administrator (DBA):** Manages installation, storage, backups, recovery, security (DCL), and performance tuning.
2. **Database Designers:** Model the conceptual (ER) and logical schemas, constraints, and normalisation.
3. **Application Programmers:** Write backend services, ORM queries, and stored procedures using DML/TCL.
4. **End Users:**
   - **Naive / Parametric Users:** Use pre-built forms/apps (bank tellers, shoppers).
   - **Sophisticated Users / Analysts:** Write ad-hoc SQL or BI queries directly.
   - **Casual Users:** Run occasional read-only queries.

In modern engines (PostgreSQL, MySQL 8+, Oracle), permissions are managed via **Roles**—named privilege bundles that can be granted to users or other roles.

## 2. Why It Exists
If every developer, analyst, and web server logged in as the database superuser (`postgres` / `root`), a single compromised microservice, accidental `DROP TABLE`, or curious analyst query could expose PII or wipe production data. Separating responsibilities into distinct user types and RBAC roles enforces **Least Privilege** and **Separation of Duties** (aligning with OWASP `A01:2025` Broken Access Control prevention).

## 3. Intuition & Analogy
Think of a **hospital**:
- The **DBA** is the hospital facilities & security director holding the master keys and backup generators.
- The **Database Designer** is the architect who planned the wards and medical-record filing rules.
- **Application Programmers** build the reception and pharmacy software.
- **Naive End Users** (patients/receptionists) only click buttons on the kiosk; **Sophisticated Users** (medical researchers) run anonymised analytical queries on a read-only view.

## 4. How It Works
```mermaid
flowchart TD
    DBA["DBA (Superuser / Admin Role)"] -->|"GRANT / REVOKE"| R_App["Role: app_rw (DML only)"]
    DBA -->|"GRANT / REVOKE"| R_Read["Role: analytics_ro (SELECT on Views)"]
    R_App --> U1["Service: checkout_svc"]
    R_Read --> U2["Analyst: bob"]
    U1 -->|"INSERT/UPDATE"| Tables["Base Tables"]
    U2 -->|"SELECT"| Views["External Views (PII Masked)"]
```

1. **Role Creation:** The DBA creates functional roles (`app_rw`, `analytics_ro`, `migrator_ddl`) rather than assigning table permissions directly to 50 individual employees.
2. **Privilege Assignment:** Roles receive only the exact `SELECT`, `INSERT`, `UPDATE`, `DELETE`, or `CREATE` rights they need.
3. **User Membership:** Individual login accounts (`bob`, `checkout_svc`) are granted membership in a role. When `bob` leaves the team, revoking his login or role membership immediately cuts access cleanly.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Database Administrator (DBA)** | Person/team responsible for availability, backups, security, and physical tuning of the DBMS. |
| **Database Designer** | Person responsible for ER modelling, schema normalisation, and constraint design. |
| **Naive (Parametric) User** | End user executing pre-canned transactions via an application UI without writing SQL. |
| **Sophisticated User** | Analyst, engineer, or data scientist writing ad-hoc SQL or using BI tools directly. |
| **Role** | A named collection of database privileges (and/or login identity) used for RBAC. |
| **Principle of Least Privilege** | Granting each user/service only the minimum permissions required for its job. |
| **Row-Level Security (RLS)** | Policy restricting which *rows* of a table a given role may read or modify. |

## 6. Worked Example / Numerical
Suppose a SaaS company has **40 backend engineers**, **10 data analysts**, and **3 microservice accounts**.
- **Without Roles (Direct User Grants):** Over `120` tables, granting `SELECT` directly to 10 analysts requires $10 \times 120 = 1,200$ `GRANT` statements; onboarding 1 new analyst requires `120` more grants.
- **With RBAC Roles:**
  ```sql
  CREATE ROLE analytics_ro NOLOGIN;
  GRANT SELECT ON ALL TABLES IN SCHEMA reporting TO analytics_ro;
  CREATE USER analyst_alice WITH PASSWORD '...';
  GRANT analytics_ro TO analyst_alice;
  ```
  - Onboarding `analyst_alice` takes **1 statement** (`GRANT analytics_ro TO analyst_alice`).
  - Offboarding takes **1 statement** (`DROP USER analyst_alice` or `REVOKE analytics_ro`).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Enforces least privilege, simplifies auditing and offboarding, isolates DDL migrations from runtime DML, and prevents accidental data loss.
- **Disadvantages / Trade-Offs:** Overly complex role hierarchies (role-of-role-of-role) can make effective permissions hard to audit; forgetting `ALTER DEFAULT PRIVILEGES` means newly created tables aren't automatically accessible to existing read-only roles.

## 8. Comparison Table
| User / Role Type | Primary Interface | Typical Sub-Languages | Example |
| :--- | :--- | :--- | :--- |
| **DBA** | CLI / Admin console | DDL, DCL, TCL, config | Backups, replication, user grants, `VACUUM` |
| **Database Designer** | Modelling tools + SQL | DDL | ER design, normalisation, constraints |
| **App Programmer** | App code / ORM / SQL | DML, TCL | Checkout API, stored procedures |
| **Sophisticated User** | SQL client / BI tool | DML (`SELECT`) | Revenue cohort queries |
| **Naive / Parametric User** | Web / Mobile UI | None directly (via app) | Customer placing an order |

## 9. Real-World Usage
- **PostgreSQL Unified Roles:** PostgreSQL uses `CREATE ROLE` for both users (`LOGIN`) and groups (`NOLOGIN`), plus **Row-Level Security (RLS)** for multi-tenant SaaS isolation.
- **Read Replicas for Analysts:** Production teams routinely route `analytics_ro` roles to a **read replica** so heavy analytical `SELECT` queries cannot starve OLTP checkout latency.
- **Cross-Link:** Practice `GRANT` and `REVOKE` in [SQL Track](../../../01-languages/sql/README.md).

## 10. Common Misconceptions
- **"Database users only mean human beings."** — In production, most database connections come from **service accounts** (microservices, cron jobs, ETL pipelines).
- **"Revoking `SELECT` on a base table also breaks views owned by a superuser."** — By default in PostgreSQL, views run with the *view owner's* permissions (`SECURITY INVOKER` vs `SECURITY DEFINER`—check engine defaults carefully so you don't accidentally bypass RLS!).
- **"A DBA is just someone who writes SQL queries."** — A DBA owns reliability, backups/PITR, concurrency/lock tuning, security, and capacity planning.

## 11. Quick Revision
- Four classic user groups: **DBA**, **Database Designers**, **Application Programmers**, and **End Users** (Naive, Sophisticated, Casual).
- **RBAC (Roles)** groups privileges into reusable bundles (`analytics_ro`, `app_rw`, `migrator_ddl`) instead of per-user table grants.
- **Principle of Least Privilege:** Runtime apps get DML (`SELECT/INSERT/UPDATE/DELETE`), not DDL (`DROP/ALTER`) or superuser.
- **Row-Level Security (RLS)** and **Views** restrict *which* rows/columns a role sees.
- **1-Minute Spoken Interview Answer:** "Database users fall into four main categories: DBAs who manage availability, backups, tuning, and security; Database Designers who model schemas and constraints; Application Programmers who write transactional DML; and End Users—ranging from naive users clicking an app UI to sophisticated analysts writing ad-hoc SQL. In practice, we enforce least privilege using RBAC roles: separating a privileged DDL migration role, a DML-only runtime application role, and a read-only analytics role on views or read replicas."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] What are the main responsibilities of a Database Administrator (DBA)?</summary>

- **Concise Answer (2–5 sentences):** A DBA is responsible for installing and upgrading the DBMS, managing storage and backups/recovery, enforcing security and user privileges (DCL), and monitoring/tuning performance (indexes, buffer pool, query plans).
- **Go Deeper:** In cloud-managed databases (RDS, Cloud SQL), the cloud provider handles OS patching and automated snapshots, while DBAs/platform engineers still own schema tuning, role design, and replication topology.
- **Likely Follow-Up:** *How does a DBA differ from a Database Designer?* A designer focuses on logical data modelling (ER diagrams, normalisation), while a DBA owns physical operations, reliability, and security.
- **Common Trap:** Saying a DBA's main job is writing application CRUD code.
</details>

<details>
<summary>2. [Basic] Distinguish between Naive (Parametric) Users and Sophisticated Users.</summary>

- **Concise Answer (2–5 sentences):** Naive (parametric) users interact with the database indirectly through pre-built application forms and canned transactions—like an ATM user or e-commerce shopper. Sophisticated users—like data analysts or engineers—write their own ad-hoc SQL queries or use BI tools directly against the DBMS.
- **Go Deeper:** Naive users are shielded from schema complexity by the application tier, whereas sophisticated users often query external views or read replicas.
- **Likely Follow-Up:** *Which group needs `GRANT SELECT` directly on database views?* Sophisticated users.
- **Common Trap:** Calling naive users "incompetent"—"naive" in DBMS literature simply means *unaware of SQL/schema internals*.
</details>

<details>
<summary>3. [Basic] Why use Database Roles instead of granting permissions directly to individual user accounts?</summary>

- **Concise Answer (2–5 sentences):** Roles bundle privileges by job function (`app_rw`, `analytics_ro`), making onboarding, auditing, and offboarding O(1) operations. Instead of running hundreds of `GRANT` statements per new hire, you grant one role membership.
- **Go Deeper:** Roles also reduce configuration drift—every analyst in `analytics_ro` has identical, auditable permissions.
- **Likely Follow-Up:** *In PostgreSQL, what is the difference between `CREATE USER` and `CREATE ROLE`?* `CREATE USER` is simply `CREATE ROLE ... WITH LOGIN`.
- **Common Trap:** Granting `ALL PRIVILEGES` to a role "just to make it work."
</details>

<details>
<summary>4. [Intermediate] What is the Principle of Least Privilege in database user design?</summary>

- **Concise Answer (2–5 sentences):** Every user or service account should receive only the minimal privileges required for its function and nothing more. For example, a reporting service gets `SELECT` on specific views, and a web API gets DML on app tables without DDL (`DROP`, `ALTER`) or superuser rights.
- **Go Deeper:** Least privilege limits the blast radius of bugs, credential leaks, and SQL injection vulnerabilities.
- **Likely Follow-Up:** *Why shouldn't an app role own the tables it queries?* Because the table owner in PostgreSQL/MySQL can `DROP` or `ALTER` the table and bypass Row-Level Security by default.
- **Common Trap:** Thinking network firewalling alone makes DB user permissions unnecessary (defence in depth requires both).
</details>

<details>
<summary>5. [Intermediate] How do Views and Row-Level Security (RLS) complement DCL (`GRANT`/`REVOKE`)?</summary>

- **Concise Answer (2–5 sentences):** Standard `GRANT`/`REVOKE` operates at the table or column level, whereas Views and RLS enforce fine-grained access. Views hide sensitive columns or pre-filter data, and RLS policies filter which *rows* a role can see or modify based on session context (e.g., `tenant_id = current_setting('app.tenant_id')`).
- **Go Deeper:** RLS moves multi-tenant isolation down into the DBMS engine, catching bugs even if a developer forgets a `WHERE tenant_id = ...` clause in application code.
- **Likely Follow-Up:** *Who can bypass RLS by default?* Superusers and table owners (unless `FORCE ROW LEVEL SECURITY` is enabled).
- **Common Trap:** Relying on RLS without testing `EXPLAIN`—complex RLS predicates run on every row and need proper indexes.
</details>

<details>
<summary>6. [Intermediate] How should you separate roles for CI/CD schema migrations vs runtime application traffic?</summary>

- **Concise Answer (2–5 sentences):** Create a dedicated `migrator` role that owns tables and holds DDL rights (`CREATE`, `ALTER`, `DROP`), used only during deployment pipelines. Create a separate `app_user` role with only DML (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) for the live application servers.
- **Go Deeper:** This prevents runtime application exploits from modifying schemas or dropping tables, and ensures all schema changes go through version-controlled migration scripts.
- **Likely Follow-Up:** *What happens when `migrator` creates a new table—can `app_user` query it automatically?* Only if `ALTER DEFAULT PRIVILEGES FOR ROLE migrator GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_user;` is configured.
- **Common Trap:** Forgetting default privileges and breaking production right after a migration creates a new table.
</details>

<details>
<summary>7. [Advanced] What is the security risk of `SECURITY DEFINER` stored functions or views?</summary>

- **Concise Answer (2–5 sentences):** A `SECURITY DEFINER` function runs with the privileges of the user who *created* it (often a DBA/owner) rather than the caller (`SECURITY INVOKER`). If the function contains dynamic SQL or an unsafe `search_path`, a low-privilege caller can escalate privileges.
- **Go Deeper:** In PostgreSQL, best practice for `SECURITY DEFINER` functions is to pin `SET search_path = pg_catalog, public` (or specific schemas) and validate all inputs strictly.
- **Likely Follow-Up:** *When is `SECURITY DEFINER` legitimately useful?* When you want a restricted user to perform one narrow, audited action (like resetting a password token) without granting direct `UPDATE` on the underlying table.
- **Common Trap:** Assuming functions always run with the caller's permissions.
</details>

<details>
<summary>8. [Advanced] Why do high-scale systems avoid creating one DB user per end-user of a web app?</summary>

- **Concise Answer (2–5 sentences):** DBMS connection pools and memory per connection do not scale to millions of distinct DB logins, and managing millions of catalog role entries slows down authentication and privilege checks. Instead, the web app authenticates end-users itself and connects to the DBMS via a pooled service role (optionally passing `tenant_id` via session variables for RLS).
- **Go Deeper:** In PostgreSQL, each connection spawns a backend OS process (~5–10 MB RAM); pooling via PgBouncer over a few service roles keeps connection counts bounded.
- **Likely Follow-Up:** *How do you audit which human user performed an action if the DB only sees one service role?* By passing an application user ID in transaction-local settings (`SET LOCAL app.user_id = ...`) for audit triggers/logs.
- **Common Trap:** Confusing end-user application authentication (JWT/OAuth) with DBMS role authentication.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** Design a minimal 3-role RBAC setup for a fintech app with tables `ledger`, `users`, and a view `v_public_users` (hiding `ssn`). We have: (a) CI/CD migration pipeline, (b) payment API service, and (c) BI analyst team.

**Solution:**
1. **`migrator_role`:** Table owner; holds DDL (`CREATE`, `ALTER`, `DROP`) on schema `core`; used only in CI/CD.
2. **`payment_api_role`:** Holds `SELECT, INSERT, UPDATE` on `core.ledger` and `core.users` (no `DELETE`, no `TRUNCATE`, no DDL).
3. **`bi_analyst_role`:** Holds `SELECT` on `core.v_public_users` and `core.ledger` only (cannot read `core.users.ssn`).

## 14. Further Reading
- [PostgreSQL Documentation — Database Roles](https://www.postgresql.org/docs/current/user-manag.html)
- [PostgreSQL Documentation — Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [OWASP Top 10:2025 — A01 Broken Access Control](https://owasp.org/Top10/)

---
**Navigation:** [Previous: Database Languages (DDL, DML, DCL, TCL)](./04-database-languages-ddl-dml-dcl-tcl.md) | [Module Index](./README.md) | [Next: —](#)
