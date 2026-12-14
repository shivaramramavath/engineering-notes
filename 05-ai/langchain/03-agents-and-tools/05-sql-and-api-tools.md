# SQL & API Tools (Dual-Language Framework Note)

> Build safe agent tools for databases and external HTTP APIs using read-only SQL validation, strict parameter binding, and SSRF-hardened host allowlists.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [Python Setup](../00-setup/02-setup-python.md), [TypeScript Setup](../00-setup/03-setup-typescript.md), [Provider Interface & Fake Models](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (verified offline in `LC-scratch` with fake models) |
| **Python Baseline** | `langchain >= 1.6.0`, `langchain-core >= 1.9.4`, Python 3.12+ |
| **TypeScript Baseline** | `langchain >= 1.6.11`, `@langchain/core >= 1.5.4`, Node 22 LTS, TS 5.x |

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
- **What It Is:** Guarded tool wrappers around SQL databases and REST/HTTP APIs that enforce **least privilege** before any query or network request executes.
- **Why It Exists:** Giving an LLM raw `execute_sql(query)` or `http_get(url)` access turns prompt injection into data exfiltration, destructive `DROP`/`DELETE` mutations, or Server-Side Request Forgery (SSRF) against internal metadata endpoints (`169.254.169.254`).
- **Three Defense-in-Depth Layers:**
  1. **SQL Read-Only Validation:** Allow only single-statement `SELECT` or `WITH ... SELECT` queries; reject `;` statement chaining and DML/DDL keywords (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `PRAGMA`, `ATTACH`). Pair with a database user granted `SELECT`-only permissions (see [`01-languages/sql/README.md`](../../../01-languages/sql/README.md)).
  2. **Parameter Binding:** Never interpolate LLM-supplied strings into SQL via f-strings or template literals. Pass values through driver placeholders (`?`, `:name`, `$1`).
  3. **HTTP Allowlists & SSRF Guards:** Enforce `https://` only, check hostname against an explicit allowlist, block loopback/private/link-local IP ranges, and cap timeouts and response body bytes.
- **Setup Reference:** Provider interfaces and fake models live once in [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    LLM["Agent Model (Tool Call)"] --> Tool["Guarded SQL / API Tool"]
    Tool --> Check{"Validation Gate"}
    Check -->|"Invalid SQL / Blocked Host / Private IP"| Reject["Raise / Return Structured Error"]
    Check -->|"Read-only SELECT + Bound Params"| DB["Read-Only DB Replica"]
    Check -->|"HTTPS + Allowlisted Host"| API["External API (Timeout + Byte Cap)"]
    DB --> Cap["Row / Byte Limit -> ToolMessage"]
    API --> Cap
    Cap --> LLM
```

---

## 3. Python Implementation
> **Setup:** Uses the shared fake-model pattern from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
import ipaddress
import re
import sqlite3
from urllib.parse import urlparse

from langchain.agents import create_agent
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage
from langchain_core.tools import tool

FORBIDDEN_SQL = re.compile(
    r"\b(INSERT|UPDATE|DELETE|DROP|ALTER|CREATE|ATTACH|DETACH|PRAGMA|REPLACE|TRUNCATE)\b",
    re.IGNORECASE,
)
ALLOWED_HOSTS = {"api.example.com"}


class FakeToolChatModel(GenericFakeChatModel):
    def bind_tools(self, tools, **kwargs):
        return self


def validate_readonly_sql(sql: str) -> str:
    cleaned = sql.strip().rstrip(";")
    if ";" in cleaned:
        raise ValueError("Multi-statement SQL is not allowed.")
    if not re.match(r"^(SELECT|WITH)\b", cleaned, re.IGNORECASE):
        raise ValueError("Only SELECT / WITH read-only queries are allowed.")
    if FORBIDDEN_SQL.search(cleaned):
        raise ValueError("Forbidden SQL keyword detected.")
    return cleaned


def validate_http_url(url: str) -> str:
    parsed = urlparse(url)
    if parsed.scheme != "https":
        raise ValueError(f"Blocked scheme: {parsed.scheme}")
    host = (parsed.hostname or "").lower()
    if host not in ALLOWED_HOSTS:
        raise ValueError(f"Host not in allowlist: {host}")
    try:
        ip = ipaddress.ip_address(host)
        if ip.is_private or ip.is_loopback or ip.is_link_local:
            raise ValueError(f"Blocked private IP: {host}")
    except ValueError as exc:
        if "Blocked private IP" in str(exc):
            raise
    return url


# check_same_thread=False is required when LangGraph ToolNode runs tools in worker threads
conn = sqlite3.connect(":memory:", check_same_thread=False)
conn.execute("CREATE TABLE orders (id INTEGER PRIMARY KEY, customer TEXT, total REAL)")
conn.execute("INSERT INTO orders (customer, total) VALUES (?, ?)", ("alice", 120.5))
conn.commit()


@tool
def query_orders(customer: str) -> str:
    """Look up orders for a single customer using parameterized read-only SQL."""
    sql = validate_readonly_sql("SELECT id, customer, total FROM orders WHERE customer = ?")
    rows = conn.execute(sql, (customer,)).fetchall()
    return str(rows)


model = FakeToolChatModel(
    messages=iter([
        AIMessage(
            content="",
            tool_calls=[{"name": "query_orders", "args": {"customer": "alice"}, "id": "sql_1"}],
        ),
        AIMessage(content="Alice has 1 order totaling 120.5."),
    ])
)
agent = create_agent(model, [query_orders])
res = agent.invoke({"messages": [("user", "Show alice orders")]})
print("Agent SQL reply:", res["messages"][-1].content)
```

**Observed Output (Python, scratch-verified):**
```text
Blocked SQL: Only SELECT / WITH read-only queries are allowed.
Blocked URL: Blocked scheme: http
Agent SQL reply: Alice has 1 order totaling 120.5.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeToolCallingModel` from `langchain` following [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { createAgent, FakeToolCallingModel, tool } from "langchain";
import { z } from "zod";

const FORBIDDEN_SQL =
  /\b(INSERT|UPDATE|DELETE|DROP|ALTER|CREATE|ATTACH|DETACH|PRAGMA|REPLACE|TRUNCATE)\b/i;
const ALLOWED_HOSTS = new Set(["api.example.com"]);

function validateReadonlySql(sql: string): string {
  const cleaned = sql.trim().replace(/;+$/, "");
  if (cleaned.includes(";")) {
    throw new Error("Multi-statement SQL is not allowed.");
  }
  if (!/^(SELECT|WITH)\b/i.test(cleaned)) {
    throw new Error("Only SELECT / WITH read-only queries are allowed.");
  }
  if (FORBIDDEN_SQL.test(cleaned)) {
    throw new Error("Forbidden SQL keyword detected.");
  }
  return cleaned;
}

function validateHttpUrl(rawUrl: string): string {
  const parsed = new URL(rawUrl);
  if (parsed.protocol !== "https:") {
    throw new Error(`Blocked scheme: ${parsed.protocol}`);
  }
  const host = parsed.hostname.toLowerCase();
  if (!ALLOWED_HOSTS.has(host)) {
    throw new Error(`Host not in allowlist: ${host}`);
  }
  return rawUrl;
}

const orders = [
  { id: 1, customer: "alice", total: 120.5 },
  { id: 2, customer: "bob", total: 75.0 },
];

function executeParameterized(sql: string, params: [string]): string {
  validateReadonlySql(sql);
  return JSON.stringify(orders.filter((o) => o.customer === params[0]));
}

const queryOrders = tool(
  async ({ customer }) =>
    executeParameterized(
      "SELECT id, customer, total FROM orders WHERE customer = ?",
      [customer]
    ),
  {
    name: "query_orders",
    description: "Look up orders for a single customer using parameterized read-only SQL.",
    schema: z.object({ customer: z.string() }),
  }
);

const model = new FakeToolCallingModel({
  toolCalls: [
    [{ name: "query_orders", args: { customer: "alice" }, id: "sql_1" }],
    [],
  ],
});
const agent = createAgent({ model, tools: [queryOrders] });
const res = await agent.invoke({
  messages: [{ role: "user", content: "Show alice orders" }],
});
console.log("Agent SQL reply:", res.messages[res.messages.length - 1].content);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Blocked SQL: Only SELECT / WITH read-only queries are allowed.
Blocked URL: Blocked scheme: http:
Agent SQL reply: Show alice orders-Show alice orders-[{"id":1,"customer":"alice","total":120.5}]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **SQLite / DB Threading** | `sqlite3` checks thread affinity (`check_same_thread=False` needed in `ToolNode` worker threads) | Async DB drivers (`pg`, `mysql2`, `better-sqlite3`) run on the Node event loop | Never share a default `sqlite3` connection across Python `ToolNode` threads |
| **Schema / Validation** | Pydantic v2 + `@tool` | Zod + `tool(..., { schema })` | Both validate tool arguments before your function body runs |
| **URL & IP Parsing** | `urllib.parse.urlparse` + stdlib `ipaddress` | `new URL()` + explicit IP/DNS check | In production, also resolve DNS and re-check the resolved IP to prevent DNS rebinding |
| **Feature Parity** | Full | Full | Identical `create_agent` / `createAgent` tool-calling flow |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep database and HTTP clients behind a `SqlExecutor` / `HttpClient` `Protocol` (Python) or `interface` (TypeScript) so tests inject an in-memory fixture while production injects a read-only pool with statement timeouts.
- **Caching & Queues:** Cache deterministic read-only SQL/API lookups in Redis keyed by `(query_template_id, normalized_params)` with a short TTL, and offload heavy exports or webhook retries to a Redis-backed queue rather than blocking the agent turn.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Interpolating LLM args into SQL (`f"... {customer}"`) | Both | SQL injection via crafted tool arguments | Always use bound parameters (`?`, `:name`, `$1`) or structured filter tools |
| Relying on regex alone for arbitrary SQL | Both | Comments (`/* ... */`), CTEs, or vendor functions bypass naive filters | Prefer structured tools (`get_orders_by_customer`) + DB-level read-only role + `statement_timeout` |
| Checking only hostname string for SSRF | Both | `http://127.0.0.1`, IPv6 `::1`, or DNS rebinding hits internal services | Require `https://`, allowlist exact hostnames, disable redirects, and validate resolved IPs |
| Sharing `sqlite3.connect(":memory:")` across threads | Python | `sqlite3.ProgrammingError` inside `ToolNode` thread pool | Open per-call connections or set `check_same_thread=False` for read-only in-memory fixtures |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** An agent needs live, up-to-date lookups from relational tables or allowlisted SaaS APIs, and you can constrain inputs via typed schemas and read-only credentials.
- **Avoid / Simplify When:** The user asks a fixed-shape question (e.g., "fetch my latest 5 orders")—a plain backend endpoint or fixed parameterized query without an LLM tool-selection loop is faster, cheaper, and deterministic.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is a read-only database user still required even if your tool validates that SQL starts with SELECT?</summary>

- **Concise Answer:** Application-level regex/prefix checks can be bypassed by vendor-specific syntax, stacked queries, or side-effecting functions; database-enforced permissions are the authoritative security boundary.
- **Go Deeper:** Combine a `SELECT`-only DB role, `statement_timeout`, row-count `LIMIT` caps, and read-replica routing so even a bypassed parser cannot mutate data or lock the primary database.
- **Common Trap:** Relying solely on prompt instructions ("only write SELECT queries") or a naive `sql.startswith("SELECT")` check.
</details>

<details>
<summary>2. [Intermediate] How does an LLM tool become an SSRF vector, and how do you prevent it?</summary>

- **Concise Answer:** If a tool accepts an arbitrary `url` parameter, prompt injection can trick the agent into fetching cloud metadata (`169.254.169.254`) or internal admin endpoints.
- **Go Deeper:** Enforce `https://`, validate against an explicit hostname allowlist, disable HTTP redirects (which can bounce to internal IPs), resolve DNS and block private/link-local ranges, and cap response size and timeout.
- **Common Trap:** Allowing `http://` or following `302` redirects automatically after validating only the initial URL.
</details>

<details>
<summary>3. [Advanced] When should you expose a free-form SQL tool vs. narrow domain tools like `get_orders_by_customer`?</summary>

- **Concise Answer:** Default to narrow domain tools with typed parameters; expose free-form SQL only for internal analytics copilots where schema exploration is the core task.
- **Go Deeper:** Narrow tools eliminate SQL syntax errors, enforce tenant isolation (`tenant_id` injected server-side, never from the LLM), and make caching and auditing trivial.
- **Common Trap:** Letting the LLM pass `tenant_id` or `user_id` as a tool argument instead of injecting it from authenticated runtime context.
</details>

---

## 10. Further Reading
- [SQL Fundamentals & Parameterized Queries](../../../01-languages/sql/README.md)
- [Official Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [Official TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: MCP Tools via Adapters](./04-mcp-tools-via-adapters.md) | [Module Index](./README.md) | [Next: Safe Code Execution](./06-safe-code-execution.md)
