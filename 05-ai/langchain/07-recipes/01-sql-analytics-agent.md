# Read-Only SQL Analytics Agent (Production Pattern Recipe)

> Natural-language analytics agent built with `create_agent` / `createAgent` that enforces `SELECT`-only queries, table allowlists, and thread-safe DB execution.

| Metadata | Value |
| :--- | :--- |
| **Track** | langchain |
| **Level** | Intermediate |
| **Prerequisites** | [`../03-agents-and-tools/05-sql-and-api-tools.md`](../03-agents-and-tools/05-sql-and-api-tools.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Problem & Goal](#1-problem--goal)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Components & Interfaces Used](#3-components--interfaces-used)
4. [Step-by-Step Implementation](#4-step-by-step-implementation)
5. [Verification & Expected Output](#5-verification--expected-output)
6. [Failure Modes, Retries & Fallbacks](#6-failure-modes-retries--fallbacks)
7. [Performance, Cost & Caching](#7-performance-cost--caching)
8. [Related Recipes & Further Reading](#8-related-recipes--further-reading)

---

## 1. Problem & Goal
- **Scenario:** Analysts ask natural-language questions over operational tables (`orders`, `customers`), and the agent must translate them into SQL without ever mutating data or reading restricted tables.
- **Success Criteria:**
  - Reject non-`SELECT` statements, statement chaining (`;`), and DDL/DML keywords before hitting the database.
  - Restrict queries to an explicit `ALLOWED_TABLES` allowlist.
  - Keep the database adapter swappable (`sqlite3` in-memory for offline tests, read-only Postgres pool in production).

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    User[Analyst Query] --> Agent[create_agent / createAgent]
    Agent --> Tool[run_readonly_sql Tool]
    Tool --> Guard{SELECT + Allowlist?}
    Guard -- No --> Err[Return Safe Error String]
    Guard -- Yes --> DB[(Read-Only DB Replica)]
    DB --> Cache[(Redis Query Cache)]
    DB --> Agent
```

---

## 3. Components & Interfaces Used
- **Shared Setup:** [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) (`GenericFakeProvider` in Python; `FakeToolCallingModel` in TypeScript).
- **Interfaces:** `create_agent` / `createAgent`, `@tool` / `tool()` with Pydantic/Zod `query: str` schema.

---

## 4. Step-by-Step Implementation

### Step 1: Python Implementation (`create_agent` + Guarded `sqlite3` Tool)
> Note: LangGraph's `ToolNode` runs tools in a worker thread pool; pass `check_same_thread=False` for in-memory `sqlite3` or open a connection per call.

```python
import json
import sqlite3
from langchain.agents import create_agent
from langchain_core.messages import HumanMessage
from langchain_core.tools import tool

ALLOWED_TABLES = {"orders"}


def build_sql_agent(model: object):
    conn = sqlite3.connect(":memory:", check_same_thread=False)
    conn.execute("CREATE TABLE orders (id INTEGER, region TEXT, total_usd REAL)")
    conn.executemany(
        "INSERT INTO orders VALUES (?, ?, ?)",
        [(1, "US", 120.0), (2, "EU", 80.0), (3, "US", 200.0)],
    )

    @tool
    def run_readonly_sql(query: str) -> str:
        """Execute a read-only SELECT query against the orders table."""
        normalized = query.strip().lower()
        if not normalized.startswith("select "):
            return "ERROR: Only SELECT queries are allowed."
        if any(bad in normalized for bad in ("drop ", "delete ", "insert ", "update ", ";")):
            return "ERROR: Unsafe SQL keyword or statement chaining detected."
        if not any(tbl in normalized for tbl in ALLOWED_TABLES):
            return f"ERROR: Query must reference allowed tables: {sorted(ALLOWED_TABLES)}."
        rows = conn.execute(query).fetchall()
        return json.dumps(rows)

    return create_agent(model=model, tools=[run_readonly_sql]), run_readonly_sql
```

### Step 2: TypeScript Implementation (`createAgent` + Guarded `tool()`)

```typescript
import { createAgent, tool } from "langchain";
import type { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { z } from "zod";

const ALLOWED_TABLES = new Set(["orders"]);

export function buildSqlAgent(model: BaseChatModel) {
  const mockOrders = [
    { region: "US", total_usd: 320.0 },
    { region: "EU", total_usd: 80.0 },
  ];

  const runReadonlySql = tool(
    async ({ query }) => {
      const normalized = query.trim().toLowerCase();
      if (!normalized.startsWith("select ")) {
        return "ERROR: Only SELECT queries are allowed.";
      }
      if (/(drop |delete |insert |update |;)/.test(normalized)) {
        return "ERROR: Unsafe SQL keyword or statement chaining detected.";
      }
      if (![...ALLOWED_TABLES].some((t) => normalized.includes(t))) {
        return `ERROR: Query must reference allowed tables: ${[...ALLOWED_TABLES].join(", ")}.`;
      }
      return JSON.stringify(mockOrders);
    },
    {
      name: "run_readonly_sql",
      description: "Execute a read-only SELECT query against the orders table.",
      schema: z.object({ query: z.string() }),
    }
  );

  return { agent: createAgent({ model, tools: [runReadonlySql] }), runReadonlySql };
}
```

---

## 5. Verification & Expected Output

**Observed Output (Python `3.14.0` + `langchain 1.6.0`, scratch-verified offline):**
```text
=== Recipe 01: SQL Analytics Agent ===
Agent response: Total revenue by region: US = $320.0, EU = $80.0.
Blocked mutation check: ERROR: Only SELECT queries are allowed.
```

**Observed Output (TypeScript `vitest` on Node `v24.11.1`, scratch-verified offline):**
```text
ts_01_agent: Summarize revenue by region-Summarize revenue by region-[{"region":"US","total_usd":320},{"region":"EU","total_usd":80}]
ts_01_blocked: ERROR: Only SELECT queries are allowed.
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| **SQL injection / DML attempt** | Potential data corruption | Enforce DB-level read-only role *in addition* to tool-level `SELECT` + allowlist checks |
| **`sqlite3.ProgrammingError` across threads** | Tool crashes inside `ToolNode` thread pool | Use `check_same_thread=False` (tests) or a thread-safe connection pool (prod) |
| **Unbounded `SELECT *` result** | Context window overflow | Automatically append `LIMIT 100` if no `LIMIT` clause is present |

---

## 7. Performance, Cost & Caching
- **Caching:** Cache normalized SQL query hashes in Redis (`sql:{sha256(query)}`) with a 60–300s TTL for repeated dashboard questions.
- **Queues:** Export large CSV/Parquet analytics results asynchronously via a Redis-backed worker queue rather than stuffing thousands of rows into model context.

---

## 8. Related Recipes & Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- Prev: [00-document-qa-with-citations.md](./00-document-qa-with-citations.md) | Next: [02-support-ticket-triage.md](./02-support-ticket-triage.md)

---

**Navigation:** [Prev: Document Q&A with Citations](./00-document-qa-with-citations.md) | [Module Index](./README.md) | [Next: Support Ticket Triage](./02-support-ticket-triage.md)
