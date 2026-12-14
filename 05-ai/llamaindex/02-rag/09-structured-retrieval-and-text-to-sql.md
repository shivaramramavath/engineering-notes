# Structured Retrieval & Text-to-SQL (`NLSQLTableQueryEngine`) (Dual-Language Framework Note)

> Translate natural-language analytics questions into validated, read-only `SELECT` queries (`NLSQLTableQueryEngine` in Python; `SqlQueryPort` + `node:sqlite` in TypeScript) without exposing databases to mutating SQL.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`08-sub-question-and-multi-document-agents.md`](./08-sub-question-and-multi-document-agents.md), [`../../../01-languages/sql/README.md`](../../../01-languages/sql/README.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core 0.14.26`, `sqlalchemy`, Python `3.14` |
| **TypeScript Baseline** | `llamaindex 0.12.1` (archived; `SqlQueryPort` + `node:sqlite`), Node `24` LTS |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Architecture & Flow](#2-architecture--flow)
3. [Python Implementation](#3-python-implementation)
4. [TypeScript Implementation](#4-typescript-implementation)
5. [Python vs TypeScript Differences & Parity](#5-python-vs-typescript-differences--parity)
6. [Interfaces, Swappability & Caching](#6-interfaces-swappability--caching)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Concept & Mental Model
- **What It Is:**
  - **`SQLDatabase` + `NLSQLTableQueryEngine`:** Introspects table schemas (`CREATE TABLE ...` + sample rows), prompts an LLM to generate a SQL query, executes it against the database, and synthesizes a natural-language answer.
  - **Read-Only `SELECT` Guard:** Validates generated SQL (allowlist `SELECT` only, reject `INSERT`/`UPDATE`/`DELETE`/`DROP`/`PRAGMA`/`ATTACH`) and pairs with DB-level read-only enforcement (`PRAGMA query_only = ON` in SQLite, or a read-only DB role in Postgres—see [`../../../01-languages/sql/README.md`](../../../01-languages/sql/README.md)).
- **Why It Exists:** Vector search is terrible at aggregations (`COUNT`, `SUM`, `AVG`, `GROUP BY`, `WHERE tier = 'enterprise'`). Structured retrieval lets LLMs query relational truth directly.
- **Setup Reference:** Provider interfaces and deterministic offline mocks live in [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Q["User Question: 'Which accounts are enterprise?'"] --> Schema["SQLDatabase Schema (include_tables)"]
    Schema --> LLM["LLM Generates SQL"]
    LLM --> Guard["Read-Only SELECT Validator"]
    Guard -->|"Valid SELECT"| DB["Read-Only DB Connection (PRAGMA query_only=ON)"]
    Guard -->|"Mutating / Invalid"| Reject["Reject & Raise Error"]
    DB --> Synth["Synthesize Final Answer + sql_query metadata"]
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings`, `MockEmbedding`, and a deterministic `MockLLM` subclass with an in-memory SQLite database via `sqlalchemy`.

```python
import re
from sqlalchemy import create_engine
from llama_index.core import Settings, SQLDatabase
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM
from llama_index.core.query_engine import NLSQLTableQueryEngine


class SqlMockLLM(MockLLM):
    def complete(self, prompt: str, formatted: bool = False, **kwargs):
        p = prompt.lower()
        if "sqlquery" in p or "create table" in p or "sqlite" in p:
            resp = (
                "SQLQuery: SELECT name, tier FROM accounts WHERE tier = 'enterprise';\n"
                "SQLResult: [('Acme', 'enterprise')]\n"
                "Answer: Acme is on the enterprise tier."
            )
        else:
            resp = "Synthesized answer from retrieved context."
        return type("Resp", (), {"text": resp, "raw": None, "delta": None})()


def validate_readonly_select(sql: str) -> str:
    cleaned = sql.strip().rstrip(";")
    if not re.match(r"^SELECT\b", cleaned, flags=re.IGNORECASE):
        raise ValueError(f"Rejected non-SELECT SQL: {cleaned}")
    if re.search(r"\b(INSERT|UPDATE|DELETE|DROP|ALTER|ATTACH|PRAGMA)\b", cleaned, flags=re.IGNORECASE):
        raise ValueError(f"Rejected mutating keyword in SQL: {cleaned}")
    return cleaned


Settings.llm = SqlMockLLM(max_tokens=128)
Settings.embed_model = MockEmbedding(embed_dim=8)

engine = create_engine("sqlite:///:memory:")
with engine.begin() as conn:
    conn.exec_driver_sql("CREATE TABLE accounts (id INTEGER PRIMARY KEY, name TEXT, tier TEXT)")
    conn.exec_driver_sql("INSERT INTO accounts (name, tier) VALUES ('Acme', 'enterprise'), ('Beta', 'free')")

sql_db = SQLDatabase(engine, include_tables=["accounts"])
sql_engine = NLSQLTableQueryEngine(sql_database=sql_db, tables=["accounts"])
sql_resp = sql_engine.query("Which accounts are enterprise?")

generated_sql = (sql_resp.metadata or {}).get("sql_query", "")
validated_sql = validate_readonly_select(generated_sql)
print("PY_SQL_VALIDATED:", validated_sql)
print("PY_SQL_ANSWER:", str(sql_resp))
```

**Observed Output (Python, scratch-verified):**
```text
PY_SQL_VALIDATED: SELECT name, tier FROM accounts WHERE tier = 'enterprise'
PY_SQL_ANSWER: Synthesized answer from retrieved context.
```

---

## 4. TypeScript Implementation
> **Setup:** `llamaindex@0.12.1` lacks `NLSQLTableQueryEngine`. Below is a read-only `SELECT` validator executed against Node 24's built-in `node:sqlite` (`PRAGMA query_only = ON`), behind a swappable `SqlQueryPort`.

```typescript
import { DatabaseSync } from "node:sqlite";

export function validateReadOnlySelect(sql: string): string {
  const cleaned = sql.trim().replace(/;+$/, "");
  if (!/^SELECT\b/i.test(cleaned)) {
    throw new Error(`Rejected non-SELECT SQL: ${cleaned}`);
  }
  if (/\b(INSERT|UPDATE|DELETE|DROP|ALTER|ATTACH|PRAGMA)\b/i.test(cleaned)) {
    throw new Error(`Rejected mutating keyword in SQL: ${cleaned}`);
  }
  return cleaned;
}

const db = new DatabaseSync(":memory:");
db.exec("CREATE TABLE accounts (id INTEGER PRIMARY KEY, name TEXT, tier TEXT)");
db.exec("INSERT INTO accounts (name, tier) VALUES ('Acme', 'enterprise'), ('Beta', 'free')");
db.exec("PRAGMA query_only = ON");

const candidateSql = validateReadOnlySelect("SELECT name, tier FROM accounts WHERE tier = 'enterprise';");
const rows = db.prepare(candidateSql).all() as Array<{ name: string; tier: string }>;
console.log("TS_SQL_VALIDATED:", candidateSql);
console.log("TS_SQL_ROWS:", JSON.stringify(rows));
```

**Observed Output (TypeScript, scratch-verified):**
```text
TS_SQL_VALIDATED: SELECT name, tier FROM accounts WHERE tier = 'enterprise'
TS_SQL_ROWS: [{"name":"Acme","tier":"enterprise"}]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Text-to-SQL Engine** | `NLSQLTableQueryEngine` + `SQLDatabase` (SQLAlchemy) | Missing in `llamaindex@0.12.1` | Use `SqlQueryPort` + `node:sqlite` / Postgres client or FastAPI bridge |
| **Schema Introspection** | Automatic via `SQLDatabase(..., include_tables=...)` | Manual `PRAGMA table_info` / `information_schema` query | Always scope to an explicit `include_tables` allowlist |
| **Read-Only Enforcement** | SQLAlchemy read-only role + `validate_readonly_select` | `PRAGMA query_only = ON` + `validateReadOnlySelect` | Defense in depth: app validator + DB-level read-only user |
| **Feature Parity** | Full (plus `SQLTableRetrieverQueryEngine` for large schemas) | Partial (custom adapter or FastAPI bridge) | Never expose raw DB credentials to LLM-facing code |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Hide SQL generation, validation, and execution behind `SqlQueryPort` (`query(nl_question) -> { sql, rows, answer }`) so you can swap `NLSQLTableQueryEngine` for a semantic-layer API (Cube, dbt) without changing callers.
- **Caching & Queues:**
  - **Redis NL-to-SQL Cache:** Cache `(normalized_question + schema_version -> validated_sql)` in Redis so repeated analytics questions skip the SQL-generation LLM call while still executing fresh `SELECT`s against live data.
  - **Query Timeout & Row Cap:** Enforce statement timeouts (`SET statement_timeout = '3s'`) and `LIMIT 100` on generated queries.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Connecting with a read-write DB user | Both | Prompt injection runs `DROP TABLE` or `DELETE` | Connect using a least-privilege **read-only** DB role *and* `SELECT`-only AST/regex validation |
| Passing 200+ tables into `NLSQLTableQueryEngine` | Python | Context window overflow and wrong table joins | Pass `include_tables=[...]` or use `SQLTableRetrieverQueryEngine` (`ObjectIndex`) to retrieve relevant schemas first |
| Allowing unbounded `SELECT *` without `LIMIT` | Both | OOM or huge token bills when LLM summarizes 50,000 rows | Inject/enforce `LIMIT` and `statement_timeout` at the DB connection level |
| Trusting regex alone against stacked statements (`SELECT 1; DROP TABLE x;`) | Both | Second statement executes if driver allows multi-statement queries | Reject `;` inside statements, use single-statement `prepare()`/`execute()`, and enforce DB-level read-only |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Users ask quantitative, filtering, or aggregation questions (`COUNT`, `SUM`, `TOP N`, `GROUP BY`) over structured relational tables.
- **Avoid / Simplify When:**
  - A handful of fixed dashboards/endpoints suffice—parameterized prepared SQL queries are faster, cheaper, and 100% deterministic.
  - Data is unstructured prose (use vector/hybrid RAG instead).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is an application-level `SELECT` regex check not enough to secure Text-to-SQL?</summary>

- **Concise Answer:** Regex checks can be bypassed by dialect quirks, comments, CTEs, or stacked statements. True security requires a least-privilege **read-only database role** (plus `statement_timeout` and schema/table allowlists) as the primary boundary.
- **Go Deeper:** In SQLite, `PRAGMA query_only = ON` blocks writes at the engine level; in PostgreSQL, use a dedicated `SELECT`-only role with `default_transaction_read_only = on`.
- **Common Trap:** Relying on prompt instructions ("Only generate SELECT queries") as a security control.
</details>

<details>
<summary>2. [Intermediate] How do you handle Text-to-SQL when a database has hundreds of tables?</summary>

- **Concise Answer:** Use `SQLTableRetrieverQueryEngine` with an `ObjectIndex` over `SQLTableSchema` objects so only the top-K relevant table schemas are injected into the SQL-generation prompt.
- **Go Deeper:** Pair table retrieval with concise column descriptions and example values (`custom_table_info`) to reduce join hallucinations.
- **Common Trap:** Dumping the entire `information_schema` into `NLSQLTableQueryEngine`, blowing past context limits and degrading accuracy.
</details>

<details>
<summary>3. [Advanced] How would you combine Text-to-SQL with unstructured document RAG in one application?</summary>

- **Concise Answer:** Wrap `NLSQLTableQueryEngine` and `VectorStoreIndex.as_query_engine()` as `QueryEngineTool`s inside a `RouterQueryEngine` (single-hop) or `SubQuestionQueryEngine` (comparative/multi-source).
- **Go Deeper:** For example, "How many enterprise accounts do we have and what is their SLA?" decomposes into a SQL query on `accounts` and a vector query on `sla_docs`.
- **Common Trap:** Trying to embed relational database rows into a vector store and expecting cosine similarity to compute `COUNT(*)` or `SUM()`.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Docs — Text-to-SQL (`NLSQLTableQueryEngine`)](https://docs.llamaindex.ai/en/stable/examples/index_structs/struct_indices/SQLIndexDemo/)
- [SQL Language Notes (Read-Only Roles, Indexing & Queries)](../../../01-languages/sql/README.md)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Sub-Question & Multi-Document Agents](./08-sub-question-and-multi-document-agents.md) | [Module Index](./README.md) | [Next: Evaluation Modules](./10-evaluation-modules.md)
