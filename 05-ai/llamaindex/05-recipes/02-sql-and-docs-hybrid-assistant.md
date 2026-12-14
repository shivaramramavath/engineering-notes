# SQL & Docs Hybrid Assistant (Production Pattern Recipe)

> Combine structured relational telemetry (via a read-only `SqlQueryPort`) with unstructured operational runbooks (`VectorStoreIndex`) to answer hybrid production questions safely.

| Metadata | Value |
| :--- | :--- |
| **Track** | llamaindex |
| **Level** | Intermediate |
| **Prerequisites** | [`../../../01-languages/sql/README.md`](../../../01-languages/sql/README.md), [`../02-rag/02-vector-store-integrations-behind-an-interface.md`](../02-rag/02-vector-store-integrations-behind-an-interface.md) |
| **Time to Implement** | 30–40 minutes |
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
- **Scenario:** An on-call engineer asks: *"Is `checkout` degraded right now, and what is the runbook threshold?"* Current `p99_ms` and `status` live in SQL (`deployments` table), while remediation thresholds live in Markdown runbooks.
- **Success Criteria:**
  - Read-only, parameterized SQL execution (zero string-interpolated SQL injection).
  - Both SQL facts and retrieved runbook `source_nodes` returned together.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    Q["Hybrid Question"] --> Orch["Hybrid Assistant"]
    Orch -->|"Parameterized SELECT"| SQL["SqlQueryPort (SQLite / Postgres)"]
    Orch -->|"Semantic Top-K"| Docs["VectorStoreIndex (Runbooks)"]
    SQL --> Synth["Unified Answer + Citations"]
    Docs --> Synth
```

---

## 3. Components & Interfaces Used
- **Shared Setup:** [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).
- **SQL Foundations:** [`../../../01-languages/sql/README.md`](../../../01-languages/sql/README.md) (parameterized queries, read-only roles, indexes).
- **Port Boundary:** `SqlQueryPort` (`Protocol` in Python, `interface` in TypeScript). Python also offers `SQLDatabase` / `NLSQLTableQueryEngine` in `llama-index-core`; `LlamaIndexTS` lacks `SQLDatabase`, so TS uses `SqlQueryPort` directly or calls a Python FastAPI service.

---

## 4. Step-by-Step Implementation

### Step 1: Python Implementation
```python
import sqlite3
from typing import Protocol

from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM

Settings.llm = MockLLM(max_tokens=24)
Settings.embed_model = MockEmbedding(embed_dim=8)


class SqlQueryPort(Protocol):
    def query_service_health(self, service: str) -> list[dict[str, object]]: ...


class ReadOnlySqliteAdapter:
    def __init__(self, conn: sqlite3.Connection) -> None:
        self._conn = conn

    def query_service_health(self, service: str) -> list[dict[str, object]]:
        cur = self._conn.execute(
            "SELECT service, region, p99_ms, status FROM deployments WHERE service = ?",
            (service,),
        )
        cols = [d[0] for d in cur.description]
        return [dict(zip(cols, row)) for row in cur.fetchall()]


conn = sqlite3.connect(":memory:")
conn.execute("CREATE TABLE deployments (service TEXT, region TEXT, p99_ms INTEGER, status TEXT)")
conn.execute("INSERT INTO deployments VALUES ('checkout', 'us-east-1', 420, 'degraded')")
sql_port: SqlQueryPort = ReadOnlySqliteAdapter(conn)

docs_index = VectorStoreIndex.from_documents([
    Document(
        text="Checkout p99 above 300ms triggers circuit-breaker fallback to cache.",
        metadata={"doc_id": "runbook-checkout"},
    )
])

sql_rows = sql_port.query_service_health("checkout")
doc_resp = docs_index.as_query_engine(similarity_top_k=1).query(
    "What is the checkout p99 threshold?"
)
print(
    "R02_PY_OK:",
    sql_rows[0]["service"],
    sql_rows[0]["p99_ms"],
    sql_rows[0]["status"],
    "doc_sources=",
    len(doc_resp.source_nodes),
)
```

### Step 2: TypeScript Implementation
```typescript
import { Document, Settings, VectorStoreIndex } from "llamaindex";
import { FakeEmbedding, FakeLLM } from "./fake_providers.mts";

Settings.llm = new FakeLLM("mock-llm");
Settings.embedModel = new FakeEmbedding(8);

interface SqlRow {
  service: string;
  region: string;
  p99Ms: number;
  status: string;
}

interface SqlQueryPort {
  queryServiceHealth(service: string): Promise<SqlRow[]>;
}

class InMemoryReadOnlySqlAdapter implements SqlQueryPort {
  private readonly rows: SqlRow[] = [
    { service: "checkout", region: "us-east-1", p99Ms: 420, status: "degraded" },
  ];
  async queryServiceHealth(service: string): Promise<SqlRow[]> {
    return this.rows.filter((r) => r.service === service);
  }
}

const sqlPort: SqlQueryPort = new InMemoryReadOnlySqlAdapter();
const docsIndex = await VectorStoreIndex.fromDocuments([
  new Document({
    text: "Checkout p99 above 300ms triggers circuit-breaker fallback to cache.",
    metadata: { docId: "runbook-checkout" },
  }),
]);

const sqlRows = await sqlPort.queryServiceHealth("checkout");
const docResp = await docsIndex
  .asQueryEngine({ similarityTopK: 1 })
  .query({ query: "What is the checkout p99 threshold?" });
console.log(
  "R02_TS_OK:",
  sqlRows[0]?.service,
  sqlRows[0]?.p99Ms,
  sqlRows[0]?.status,
  "doc_sources=",
  docResp.sourceNodes?.length ?? 0,
);
```

---

## 5. Verification & Expected Output
Verified offline in `E:\Learning\LI-scratch\`:

```text
R02_PY_OK: checkout 420 degraded doc_sources= 1
R02_TS_OK: checkout 420 degraded doc_sources= 1
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| LLM-generated `DROP`/`UPDATE` SQL | Data loss | Use a read-only DB role + parameterized `SqlQueryPort` methods (or `SELECT`-only AST check) |
| Slow analytical SQL query | API request timeout | Enforce `statement_timeout` on the DB connection and `LIMIT` clauses |
| Stale runbook vs live metrics | Conflicting advice | Display timestamp of SQL snapshot alongside runbook `doc_id` |

---

## 7. Performance, Cost & Caching
- **Caching:** Cache runbook retrieval results in Redis with a long TTL (1h+), while keeping SQL metric queries short-lived (5–30s TTL) or uncached.
- **Queues:** Export hybrid query audit trails (SQL parameters + retrieved `doc_id`s) asynchronously via a Redis queue.

---

## 8. Related Recipes & Further Reading
- [SQL & Relational Database Engineering Track](../../../01-languages/sql/README.md)
- [Next Recipe: Ingestion Pipeline Service](./03-ingestion-pipeline-service.md)

---

**Navigation:** [Prev: 01 - Multi-Document QA Agent](./01-multi-document-qa-agent.md) | [Module Index](./README.md) | [Next: 03 - Ingestion Pipeline Service](./03-ingestion-pipeline-service.md)
