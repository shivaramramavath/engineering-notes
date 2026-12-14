# SQL Analyst Agent (Production Pattern Recipe)

> Inspect database schema, generate read-only SQL queries, enforce `SELECT`-only safety guardrails, self-correct SQL errors in a bounded retry loop, and summarize query results.

| Metadata | Value |
| :--- | :--- |
| **Track** | langgraph |
| **Level** | Intermediate |
| **Prerequisites** | [Provider Interface](../00-setup/04-provider-interface-and-fake-model.md), [Patterns Module](../04-patterns/README.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete (Python & TypeScript verified offline with in-memory SQLite) |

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
- **Scenario:** Business users ask natural-language analytics questions against a relational database. The agent must inspect the schema, generate valid `SELECT` queries, block destructive statements (`DROP`, `DELETE`, `INSERT`, `UPDATE`, `ALTER`), and automatically repair syntax/column errors up to `max_attempts`.
- **Success Criteria:** Zero mutating SQL execution, bounded retry loop (`attempt < max_attempts` + `recursion_limit`), and no DB connection objects stored in graph state.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    START((START)) --> Schema[inspect_schema]
    Schema --> Gen[generate_sql]
    Gen --> Exec[validate_and_execute]
    Exec -->|SQL error & attempt < max| Gen
    Exec -->|Unsafe SQL or max attempts| END((END))
    Exec -->|Success| Sum[summarize]
    Sum --> END
```

---

## 3. Components & Interfaces Used
- **Shared Setup & Provider Port:** `ChatProvider` / `FakeChatProvider` from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).
- **Database Port:** `SqlExecutor` (`Protocol` in Python, `interface` in TypeScript) backed by `InMemorySqliteExecutor` (`sqlite3` in Python, `node:sqlite` `DatabaseSync` in Node 24). Injected via closure—never stored in graph state.

---

## 4. Step-by-Step Implementation

### Python Implementation

```python
from __future__ import annotations

import re
import sqlite3
from typing import Literal, Protocol, TypedDict

from langchain_core.messages import HumanMessage
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command


class SqlExecutor(Protocol):
    def get_schema(self) -> str: ...
    def query(self, sql: str) -> list[dict]: ...


class InMemorySqliteExecutor:
    def __init__(self) -> None:
        self._conn = sqlite3.connect(":memory:")
        self._conn.row_factory = sqlite3.Row
        self._conn.execute(
            "CREATE TABLE orders (id INTEGER PRIMARY KEY, customer TEXT, region TEXT, amount REAL)"
        )
        self._conn.executemany(
            "INSERT INTO orders (customer, region, amount) VALUES (?, ?, ?)",
            [("Acme", "US", 1200.0), ("Beta", "EU", 850.0), ("Gamma", "US", 450.0)],
        )
        self._conn.commit()

    def get_schema(self) -> str:
        rows = self._conn.execute("SELECT sql FROM sqlite_master WHERE type='table'").fetchall()
        return "\n".join(r["sql"] for r in rows)

    def query(self, sql: str) -> list[dict]:
        rows = self._conn.execute(sql).fetchall()
        return [dict(r) for r in rows]


FORBIDDEN_SQL = re.compile(r"\b(DROP|DELETE|INSERT|UPDATE|ALTER|ATTACH)\b", re.IGNORECASE)


class SqlAgentState(TypedDict):
    question: str
    schema: str
    sql: str
    rows: list[dict]
    error: str
    attempt: int
    max_attempts: int
    answer: str


def build_sql_graph(provider: ChatProvider, db: SqlExecutor):
    model = provider.get_chat_model()

    def inspect_schema(state: SqlAgentState) -> dict:
        return {"schema": db.get_schema()}

    def generate_sql(state: SqlAgentState) -> dict:
        prompt = f"Schema:\n{state['schema']}\nQuestion: {state['question']}\nError: {state['error']}"
        reply = model.invoke([HumanMessage(content=prompt)])
        return {"sql": str(reply.content).strip(), "error": ""}

    def validate_and_execute(
        state: SqlAgentState,
    ) -> Command[Literal["generate_sql", "summarize", "__end__"]]:
        sql = state["sql"]
        if not sql.upper().startswith("SELECT") or FORBIDDEN_SQL.search(sql):
            return Command(update={"error": "Blocked non-SELECT or unsafe SQL."}, goto=END)
        try:
            rows = db.query(sql)
            return Command(update={"rows": rows, "error": ""}, goto="summarize")
        except Exception as exc:
            next_attempt = state["attempt"] + 1
            if next_attempt < state["max_attempts"]:
                return Command(
                    update={"attempt": next_attempt, "error": str(exc)},
                    goto="generate_sql",
                )
            return Command(
                update={"attempt": next_attempt, "error": f"Failed after {next_attempt} attempts: {exc}"},
                goto=END,
            )

    def summarize(state: SqlAgentState) -> dict:
        reply = model.invoke(
            [HumanMessage(content=f"Summarize rows for '{state['question']}': {state['rows']}")]
        )
        return {"answer": str(reply.content)}

    builder = StateGraph(SqlAgentState)
    builder.add_node("inspect_schema", inspect_schema)
    builder.add_node("generate_sql", generate_sql)
    builder.add_node("validate_and_execute", validate_and_execute)
    builder.add_node("summarize", summarize)

    builder.add_edge(START, "inspect_schema")
    builder.add_edge("inspect_schema", "generate_sql")
    builder.add_edge("generate_sql", "validate_and_execute")
    builder.add_edge("summarize", END)
    return builder.compile()
```

### TypeScript Implementation

```typescript
import { DatabaseSync } from "node:sqlite";
import { HumanMessage } from "@langchain/core/messages";
import { Annotation, Command, END, START, StateGraph } from "@langchain/langgraph";

export interface SqlExecutor {
  getSchema(): string;
  query(sql: string): Record<string, unknown>[];
}

export class InMemorySqliteExecutor implements SqlExecutor {
  private readonly db: DatabaseSync;
  constructor() {
    this.db = new DatabaseSync(":memory:");
    this.db.exec(
      "CREATE TABLE orders (id INTEGER PRIMARY KEY, customer TEXT, region TEXT, amount REAL)",
    );
    const insert = this.db.prepare(
      "INSERT INTO orders (customer, region, amount) VALUES (?, ?, ?)",
    );
    insert.run("Acme", "US", 1200.0);
    insert.run("Beta", "EU", 850.0);
    insert.run("Gamma", "US", 450.0);
  }

  getSchema(): string {
    const rows = this.db
      .prepare("SELECT sql FROM sqlite_master WHERE type='table'")
      .all() as { sql: string }[];
    return rows.map((r) => r.sql).join("\n");
  }

  query(sql: string): Record<string, unknown>[] {
    return this.db.prepare(sql).all() as Record<string, unknown>[];
  }
}

const FORBIDDEN_SQL = /\b(DROP|DELETE|INSERT|UPDATE|ALTER|ATTACH)\b/i;

const SqlAgentState = Annotation.Root({
  question: Annotation<string>(),
  schema: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
  sql: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
  rows: Annotation<Record<string, unknown>[]>({ reducer: (_, y) => y, default: () => [] }),
  error: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
  attempt: Annotation<number>({ reducer: (_, y) => y, default: () => 0 }),
  maxAttempts: Annotation<number>({ reducer: (_, y) => y, default: () => 3 }),
  answer: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
});

export function buildSqlGraph(provider: ChatProvider, db: SqlExecutor) {
  const model = provider.getChatModel();

  const inspectSchema = async () => ({ schema: db.getSchema() });

  const generateSql = async (state: typeof SqlAgentState.State) => {
    const prompt = `Schema:\n${state.schema}\nQuestion: ${state.question}\nError: ${state.error}`;
    const reply = await model.invoke([new HumanMessage(prompt)]);
    return { sql: String(reply.content).trim(), error: "" };
  };

  const validateAndExecute = async (state: typeof SqlAgentState.State) => {
    const sql = state.sql;
    if (!sql.toUpperCase().startsWith("SELECT") || FORBIDDEN_SQL.test(sql)) {
      return new Command({ update: { error: "Blocked non-SELECT or unsafe SQL." }, goto: END });
    }
    try {
      const rows = db.query(sql);
      return new Command({ update: { rows, error: "" }, goto: "summarize" });
    } catch (err) {
      const nextAttempt = state.attempt + 1;
      const msg = err instanceof Error ? err.message : String(err);
      if (nextAttempt < state.maxAttempts) {
        return new Command({ update: { attempt: nextAttempt, error: msg }, goto: "generate_sql" });
      }
      return new Command({
        update: { attempt: nextAttempt, error: `Failed after ${nextAttempt} attempts: ${msg}` },
        goto: END,
      });
    }
  };

  const summarize = async (state: typeof SqlAgentState.State) => {
    const reply = await model.invoke([
      new HumanMessage(`Summarize rows for '${state.question}': ${JSON.stringify(state.rows)}`),
    ]);
    return { answer: String(reply.content) };
  };

  return new StateGraph(SqlAgentState)
    .addNode("inspect_schema", inspectSchema)
    .addNode("generate_sql", generateSql)
    .addNode("validate_and_execute", validateAndExecute, {
      ends: ["generate_sql", "summarize", END],
    })
    .addNode("summarize", summarize)
    .addEdge(START, "inspect_schema")
    .addEdge("inspect_schema", "generate_sql")
    .addEdge("generate_sql", "validate_and_execute")
    .addEdge("summarize", END)
    .compile();
}
```

---

## 5. Verification & Expected Output

**Python (scratch-verified):**
```text
Attempts: 1
SQL: SELECT region, SUM(amount) AS total FROM orders GROUP BY region
Rows: [{'region': 'EU', 'total': 850.0}, {'region': 'US', 'total': 1650.0}]
Answer: US leads with $1,650.00 in total orders; EU has $850.00.
```

**TypeScript (scratch-verified):**
```text
Attempts: 1
SQL: SELECT region, SUM(amount) AS total FROM orders GROUP BY region
Rows: [{"region":"EU","total":850},{"region":"US","total":1650}]
Answer: US leads with $1,650.00 in total orders; EU has $850.00.
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Prompt injection into SQL | Data exfiltration or mutation | Enforce read-only DB role + `SELECT`-only regex/AST check |
| Infinite SQL repair loop | Runaway token cost | Cap `max_attempts = 3` and set `recursion_limit = 12` |
| Massive result set | Context window overflow | Inject `LIMIT 100` in `SqlExecutor.query()` |

---

## 7. Performance, Cost & Caching
- **Schema Caching:** Cache `db.get_schema()` in-process or in Redis with a schema-version TTL so every query doesn't re-scan `information_schema`.
- **State Hygiene:** Keep `db` connection outside state; store only serializable `rows` and `sql`.

---

## 8. Related Recipes & Further Reading
- [Customer Support Agent with Escalation](./00-customer-support-agent-with-escalation.md)
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)

---

**Navigation:** [Prev: Research Agent with Human Approval](./01-research-agent-with-human-approval.md) | [Module Index](./README.md) | [Next: Multi-Agent Content Pipeline](./03-multi-agent-content-pipeline.md)
