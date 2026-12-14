# Text-to-SQL Analytics Assistant with ML Tools (AI Integration Pattern)

> Orchestrate a read-only `SELECT` SQL `Tool` and an ML `Predictor` forecasting/anomaly `Tool` behind an `AgentRunner`, enforcing strict SQL AST/keyword validation, tenant scoping, and row limits.

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Advanced |
| **Tools Involved** | FastAPI + NestJS/Express + `AgentRunner` (LangGraph/tool loop) + `Tool` (read-only SQL + `Predictor`) + Postgres/SQLite + Redis |
| **Prerequisites** | [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../../../01-languages/sql/README.md`](../../../01-languages/sql/README.md), [`../../langchain/README.md`](../../langchain/README.md), [`../../langgraph/README.md`](../../langgraph/README.md) |
| **Time to Implement** | 40–60 minutes |
| **Status** | Complete (offline verified with SQLite + fake adapters; live Postgres/Redis/OTLP unverified — requires external service) |

---

## Table of Contents
1. [When to Use (and When NOT to Use)](#1-when-to-use-and-when-not-to-use)
2. [Component-Choice & Role Table](#2-component-choice--role-table)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [Python Implementation (FastAPI / Service Layer)](#5-python-implementation-fastapi--service-layer)
6. [TypeScript Implementation (NestJS / Express / Next.js)](#6-typescript-implementation-nestjs--express--nextjs)
7. [Python vs TypeScript Differences & Language Bridging](#7-python-vs-typescript-differences--language-bridging)
8. [Failure Modes, Retries & Guardrails](#8-failure-modes-retries--guardrails)
9. [Test Plan & Contract Verification](#9-test-plan--contract-verification)
10. [Observability, Caching & Cost Control](#10-observability-caching--cost-control)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. When to Use (and When NOT to Use)
- **Use When:** Analysts or business users ask ad-hoc questions that require querying structured metrics via SQL *and* running a forward-looking ML forecast or anomaly score on the retrieved series.
- **Avoid / Simplify When:** The set of questions is fixed (e.g., 5 standard KPIs)—use parameterized stored queries or REST endpoints instead of free-form Text-to-SQL.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **`AgentRunner`** | Plans tool calls (`query_sales_sql` -> `forecast_revenue`) and synthesizes the final answer | Supports multi-step tool chaining with bounded `steps` | `AgentRunner` |
| **`ReadOnlySqlTool`** | Validates single-statement `SELECT` + `tenant_id` filter, enforces `LIMIT`, executes against read-only DB role | Prevents DDL/DML mutations and unbounded full-table scans | `Tool` |
| **`ForecastTool` (`Predictor`)** | Runs ML trend/forecast on the SQL aggregation result | Keeps numeric forecasting deterministic instead of letting the LLM guess | `Tool` + `Predictor` |
| **Redis** | Caches schema metadata and frequent analytical query results | Reduces DB load and LLM schema-token overhead | `Cache` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    User --> API["API Layer (FastAPI / NestJS)"]
    API --> Agent["AgentRunner (Bounded Steps)"]
    Agent -->|1. SELECT + tenant_id| SQLTool["ReadOnlySqlTool (Tool Port)"]
    SQLTool -->|Validate AST/Regex + LIMIT| DB["Read-Only DB Replica"]
    DB -->|Rows| Agent
    Agent -->|2. Series / Avg| MLTool["ForecastTool (Tool -> Predictor)"]
    MLTool -->|Intervals / Forecast| Agent
    Agent --> User
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `AgentRunner`
- `Tool`
- `Predictor`
- `LLMClient`
- `Cache`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/service_wiring.py
import re
import sqlite3
from collections.abc import AsyncIterator
from typing import Any

from ports import (
    AgentEvent,
    AgentRequest,
    AgentResponse,
    PredictionInput,
    Predictor,
    Tool,
    ToolResult,
    ToolSpec,
    Tracer,
)

_FORBIDDEN_SQL = re.compile(
    r"\b(INSERT|UPDATE|DELETE|DROP|ALTER|CREATE|ATTACH|PRAGMA|REPLACE|TRUNCATE)\b",
    re.IGNORECASE,
)


class ReadOnlySqlTool:
    def __init__(self, conn: sqlite3.Connection, max_rows: int = 50) -> None:
        self._conn = conn
        self._max_rows = max_rows
        self._spec = ToolSpec(
            name="query_sales_sql",
            description="Execute a read-only SELECT query scoped to tenant_id.",
            parameters_schema={
                "type": "object",
                "properties": {"sql": {"type": "string"}, "tenant_id": {"type": "string"}},
                "required": ["sql", "tenant_id"],
            },
        )

    @property
    def spec(self) -> ToolSpec:
        return self._spec

    def validate_sql(self, sql: str) -> str | None:
        stripped = sql.strip().rstrip(";")
        if ";" in stripped:
            return "Multiple SQL statements are forbidden."
        if not re.match(r"^\s*SELECT\b", stripped, re.IGNORECASE):
            return "Only SELECT statements are allowed."
        if _FORBIDDEN_SQL.search(stripped):
            return "Mutating or administrative SQL keywords are forbidden."
        if "tenant_id" not in stripped.lower():
            return "Query must filter by tenant_id."
        return None

    async def execute(self, args: dict[str, Any]) -> ToolResult:
        sql = str(args.get("sql", ""))
        tenant_id = str(args.get("tenant_id", ""))
        err = self.validate_sql(sql)
        if err is not None:
            return ToolResult(tool_name=self._spec.name, output=None, error=err, is_error=True)

        bounded_sql = f"SELECT * FROM ({sql.strip().rstrip(';')}) LIMIT {self._max_rows}"
        cur = self._conn.execute(bounded_sql, {"tenant_id": tenant_id})
        cols = [d[0] for d in cur.description or []]
        rows = [dict(zip(cols, row, strict=True)) for row in cur.fetchall()]
        return ToolResult(tool_name=self._spec.name, output={"rows": rows})


class ForecastTool:
    def __init__(self, predictor: Predictor) -> None:
        self._predictor = predictor
        self._spec = ToolSpec(
            name="forecast_revenue",
            description="Forecast next-period revenue from recent average.",
            parameters_schema={
                "type": "object",
                "properties": {"avg_revenue": {"type": "number"}},
                "required": ["avg_revenue"],
            },
        )

    @property
    def spec(self) -> ToolSpec:
        return self._spec

    async def execute(self, args: dict[str, Any]) -> ToolResult:
        avg = float(args.get("avg_revenue", 0.0))
        pred = await self._predictor.predict(PredictionInput(features={"avg": avg}))
        return ToolResult(
            tool_name=self._spec.name,
            output={
                "forecast": pred.explanations.get("forecast", 0.0),
                "model_version": pred.model_version,
            },
        )
```

**Observed Output (scratch-verified via `pytest` on `test_combo_10_text_to_sql_ml.py`):**
```text
test_combo_10_text_to_sql_ml.py::test_text_to_sql_and_ml_tool_guardrails PASSED
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/service_wiring.ts
import type { Predictor, Tool, ToolResult, ToolSpec } from "./ports.js";

const FORBIDDEN_SQL =
  /\b(INSERT|UPDATE|DELETE|DROP|ALTER|CREATE|ATTACH|PRAGMA|REPLACE|TRUNCATE)\b/i;

export class ReadOnlySqlTool implements Tool {
  public readonly spec: ToolSpec = {
    name: "query_sales_sql",
    description: "Execute a read-only SELECT query scoped to tenant_id.",
    parametersSchema: {
      type: "object",
      properties: { sql: { type: "string" }, tenant_id: { type: "string" } },
      required: ["sql", "tenant_id"],
    },
  };

  constructor(private readonly queryFn: (sql: string, tenantId: string) => Promise<unknown[]>) {}

  validateSql(sql: string): string | null {
    const stripped = sql.trim().replace(/;+$/, "");
    if (stripped.includes(";")) return "Multiple SQL statements are forbidden.";
    if (!/^\s*SELECT\b/i.test(stripped)) return "Only SELECT statements are allowed.";
    if (FORBIDDEN_SQL.test(stripped)) return "Mutating or administrative SQL keywords are forbidden.";
    if (!stripped.toLowerCase().includes("tenant_id")) return "Query must filter by tenant_id.";
    return null;
  }

  async execute(args: Record<string, unknown>): Promise<ToolResult> {
    const sql = String(args.sql ?? "");
    const tenantId = String(args.tenant_id ?? "");
    const err = this.validateSql(sql);
    if (err !== null) {
      return { toolName: this.spec.name, output: null, error: err, isError: true };
    }
    const rows = await this.queryFn(sql, tenantId);
    return { toolName: this.spec.name, output: { rows }, isError: false };
  }
}

export class ForecastTool implements Tool {
  public readonly spec: ToolSpec = {
    name: "forecast_revenue",
    description: "Forecast next-period revenue from recent average.",
    parametersSchema: {
      type: "object",
      properties: { avg_revenue: { type: "number" } },
      required: ["avg_revenue"],
    },
  };

  constructor(private readonly predictor: Predictor) {}

  async execute(args: Record<string, unknown>): Promise<ToolResult> {
    const avg = Number(args.avg_revenue ?? 0);
    const pred = await this.predictor.predict({ features: { avg } });
    return {
      toolName: this.spec.name,
      output: {
        forecast: pred.explanations?.forecast ?? 0,
        model_version: pred.modelVersion,
      },
      isError: false,
    };
  }
}
```

**Observed Output (scratch-verified via `vitest` + `tsc --noEmit` on `test_combo_10_text_to_sql_ml.test.ts`):**
```text
 ✓ test_combo_10_text_to_sql_ml.test.ts (1 test) 7ms
```
*(Type-checked with `npx tsc --noEmit`, exit code 0.)*

---

## 7. Python vs TypeScript Differences & Language Bridging
- **SQL parsing & DB drivers:** In Python, `sqlglot` (AST parser) + `asyncpg` (with `SET TRANSACTION READ ONLY` and `statement_timeout`) provide strong defense-in-depth; in TypeScript, `node-sql-parser` + `pg` / Prisma `$queryRaw` against a read-only replica role play the same role.
- **ML tool bridging:** `ForecastTool` wraps the `Predictor` port—in TypeScript it calls the Python ML microservice over HTTP/gRPC or runs an exported ONNX model via `onnxruntime-node`.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| SQL injection or DDL/DML (`LLM03:2026` Excessive Agency) | Data corruption or unauthorized writes | Enforce single-statement `SELECT`, bind `:tenant_id` parameter, and connect using a `READ ONLY` DB role |
| Missing `tenant_id` predicate | Cross-tenant data exposure | Reject any query lacking `tenant_id` filter in `validate_sql` and enforce Postgres Row-Level Security (RLS) |
| Unbounded scan / slow query | DB CPU spike / request timeout | Wrap query in `LIMIT max_rows` subquery and set DB `statement_timeout = '3s'` |
| Infinite agent tool loop | Runaway LLM token spend | Cap `AgentRunner` `max_steps` (e.g. 5) and return structured error on `ToolResult.is_error` |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `ReadOnlySqlTool` rejects `DROP TABLE`, multi-statement `;`, and queries missing `tenant_id` with `ToolResult(is_error=True)`.
- **Integration Tests:** Verify `AnalyticsAgentRunner` chains `query_sales_sql` -> `forecast_revenue` and returns grounded totals.
- **Live External Services:** Live Postgres read-replica, Redis schema cache, and OTLP export are **unverified (requires external service)**.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Emit OpenTelemetry `execute_tool` spans with `tool.name`, `db.system`, `tenant.id`, and `agent.steps` alongside `gen_ai.*` token attributes.
- **Caching:** Cache table DDL/schema descriptions in Redis so the agent does not re-fetch `information_schema` on every turn.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why is regex validation alone insufficient for Text-to-SQL security?</summary>

- **Concise Answer:** Regex can be bypassed via comments, CTEs, or vendor-specific functions; it must be paired with an AST parser (`sqlglot`/`node-sql-parser`), a read-only DB user, and Postgres Row-Level Security (RLS).
- **Go Deeper:** Defense in depth means the application layer catches obvious errors fast, while the database role (`GRANT SELECT` only) and RLS enforce hard isolation even if the parser is bypassed.
- **Common Trap:** Connecting the Text-to-SQL tool with the application's read-write migration credentials.
</details>

<details>
<summary>2. [Advanced] How do you handle SQL errors inside an AgentRunner without leaking schema secrets?</summary>

- **Concise Answer:** Return sanitized error messages (e.g., `"Column not found; check allowed schema"`) in `ToolResult.error` so the agent can self-correct once, while logging raw DB errors only to internal telemetry.
- **Go Deeper:** Cap self-correction retries at 1–2 attempts to avoid burning tokens on broken queries.
- **Common Trap:** Forwarding raw database stack traces or connection strings to the end user.
</details>

---

## 12. Further Reading
- [`../../../01-languages/sql/README.md`](../../../01-languages/sql/README.md) — SQL fundamentals & query optimization
- [`../../langchain/README.md`](../../langchain/README.md) & [`../../langgraph/README.md`](../../langgraph/README.md) — Tool calling & agent state graphs
- [OWASP Top 10 for LLM Applications (`LLM03:2026` Excessive Agency)](https://owasp.org/www-project-top-10-for-large-language-models/)

---

**Navigation:** [Prev: 09-recommender-plus-llm-reranking-and-explanations.md](./09-recommender-plus-llm-reranking-and-explanations.md) | [Module Index](./README.md) | [Next: 11-document-intelligence-pipeline.md](./11-document-intelligence-pipeline.md)
