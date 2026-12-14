# Tools & Toolkits Quick Table (Dual-Language Framework Note)

> Side-by-side Python and TypeScript guide to MCP adapters, SQL toolkits, HTTP/API tools, web search, and sandboxed code execution, with typed schemas and safety boundaries.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`, MCP Adapters) |
| **Level** | Intermediate |
| **Prerequisites** | [`../03-agents-and-tools/README.md`](../03-agents-and-tools/README.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain 1.6.0`, `langchain-core 1.9.4`, `pydantic 2.14.4`, Python `3.14.0` |
| **TypeScript Baseline** | `langchain ^1.6.11`, `@langchain/core ^1.5.4`, `zod ^4.6.7`, Node `v24.11.1` |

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
- **What It Is:** Standardized tool contracts (`BaseTool` / `StructuredToolInterface`) that expose external capabilities—MCP servers, SQL databases, REST APIs, search engines, and code sandboxes—to `create_agent` / `createAgent`.
- **Why It Exists:** Wrapping external side effects behind validated schemas (Pydantic v2 in Python, Zod in TypeScript) and middleware (`HumanInTheLoopMiddleware`, `ToolErrorMiddleware`) prevents malformed inputs, SQL injection, and uncontrolled code execution.

### Tools & Toolkits Quick-Reference Table

| Category | Python Package / Pattern | TypeScript Package / Pattern | Auth & Safety Boundary | Production Notes |
| :--- | :--- | :--- | :--- | :--- |
| **MCP Adapters** | `langchain-mcp-adapters` (`MultiServerMCPClient`) / `langchain[mcp]` | `@langchain/mcp-adapters` v2.x (`MultiServerMCPClient`) | Default `{server}_{tool}` prefix; elicitation maps to LangGraph `interrupt` | Preferred standard for connecting external SaaS/internal tool servers without writing custom wrappers |
| **SQL Toolkit** | `langchain-community` (`SQLDatabase`, `SQLDatabaseToolkit`) | `@langchain/community` / custom `tool()` over read-only DB pool | **Read-only DB role**, row-limit (`LIMIT 50`), allowlisted tables, `HumanInTheLoopMiddleware` for writes | Prefer narrow parameterized `tool()` functions over open-ended raw SQL generation in production |
| **HTTP / API** | Custom `@tool` + `httpx` / `langchain-community` | Custom `tool()` + `fetch` | Typed Pydantic/Zod schema, base-URL allowlist (SSRF guard), timeout + retry | Never pass raw URLs from LLM directly to `fetch`/`httpx` without domain allowlisting |
| **Web Search** | `langchain-tavily` (`TavilySearch`), `langchain-community` | `@langchain/tavily` (`TavilySearch`), `@langchain/community` | API key in env; strip/sanitize untrusted HTML against prompt injection | Treat search snippets as untrusted data, not system instructions |
| **Sandboxed Code Execution** | `langchain-sandbox` / E2B (`e2b-code-interpreter`) / Modal | E2B (`@e2b/code-interpreter`) / Docker microVM | **Never** run `exec()` or `eval()` in-process; isolate network, CPU, memory, and filesystem | Required whenever agents execute generated Python/JS or data-analysis scripts |

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Agent["create_agent / createAgent"] --> MW["Middleware (HITL / Error / Timeout)"]
    MW --> Tool["Typed Tool Contract (Pydantic / Zod)"]
    Tool --> MCP["MCP Server (MultiServerMCPClient)"]
    Tool --> API["Allowlisted HTTP / Read-Only SQL"]
    Tool --> Sandbox["Isolated Sandbox (E2B / Container)"]
```

---

## 3. Python Implementation
> **Setup:** Uses `@tool` and `pydantic.BaseModel` from the shared setup in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md).

```python
from typing import Any

from langchain_core.tools import tool
from pydantic import BaseModel, Field


class TicketLookupInput(BaseModel):
    ticket_id: str = Field(description="Support ticket identifier")


@tool(args_schema=TicketLookupInput)
def lookup_ticket(ticket_id: str) -> dict[str, Any]:
    """Look up a support ticket status from an internal API."""
    # Replace with allowlisted httpx call or MCP-backed client in production
    return {"ticket_id": ticket_id, "status": "open", "priority": "high"}


out = lookup_ticket.invoke({"ticket_id": "TCK-104"})
print("02:", out)
```

**Observed Output (Python, scratch-verified):**
```text
02: {'ticket_id': 'TCK-104', 'status': 'open', 'priority': 'high'}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `tool()` and `zod` from the shared setup in [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md).

```typescript
import { tool } from "@langchain/core/tools";
import { z } from "zod";

const lookupTicket = tool(
  async ({ ticketId }) => {
    // Replace with allowlisted fetch() or @langchain/mcp-adapters client in production
    return JSON.stringify({ ticketId, status: "open", priority: "high" });
  },
  {
    name: "lookup_ticket",
    description: "Look up a support ticket status from an internal API.",
    schema: z.object({ ticketId: z.string().describe("Support ticket identifier") }),
  }
);

const out = await lookupTicket.invoke({ ticketId: "TCK-104" });
console.log("02:", out);
```

**Observed Output (TypeScript, scratch-verified):**
```text
02: {"ticketId":"TCK-104","status":"open","priority":"high"}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Tool Definition** | `@tool(args_schema=PydanticModel)` | `tool(fn, { name, description, schema: z.object(...) })` | Both validate arguments before executing the tool function |
| **MCP Adapters** | `langchain-mcp-adapters` (`v0.3.x+`) / `langchain[mcp]` | `@langchain/mcp-adapters` v2.x (`2.0.1+`, Node `>= 20.10`) | TS v2.x prefixes tools `{server}_{tool}` by default and maps MCP elicitation to LangGraph interrupts |
| **Return Types** | Dicts/strings serialized by tool runner | Typically `string` (JSON-stringified) or `[content, artifact]` | Keep tool outputs concise and structured so they do not bloat the context window |
| **Feature Parity** | Broad `langchain-community` toolkit catalog | Focused core + MCP + custom `tool()` | In TypeScript, prefer MCP adapters or narrow `tool()` wrappers over legacy community toolkits |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep external clients (HTTP, SQL, MCP) behind a `Protocol` (Python) or `interface` (TypeScript) injected into the tool factory so unit tests can pass in-memory stubs.
- **Caching & Queues:** Cache idempotent read-only tool responses (e.g., search results, static catalog lookups) in Redis with short TTLs; offload long-running or mutating side effects (webhooks, bulk exports) to Redis-backed queues after `HumanInTheLoopMiddleware` approval.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Running `PythonREPL` / `exec()` in-process | Python | Arbitrary host code execution / credential theft | Run generated code only in isolated microVMs/containers (E2B, Modal, Docker with no host mounts) |
| Giving SQL agents write credentials | Both | Accidental `DROP` / `UPDATE` from prompt injection | Use a read-only DB role, `LIMIT` enforcement, and `HumanInTheLoopMiddleware` for mutations |
| Unbounded HTTP / API responses | Both | Context window overflow and token spikes | Truncate/project JSON fields inside the tool before returning to the model |
| Tool name collisions across MCP servers | Both | Agent invokes the wrong server's tool | Keep `{server}_{tool}` prefixing enabled in `MultiServerMCPClient` |

---

## 8. When to Use (and When NOT to Use)
- **Use MCP Adapters:** Integrating multiple external/internal services that already expose MCP servers.
- **Use Narrow Custom `tool()`:** Production business APIs where strict parameter validation, RBAC, and minimal payloads matter.
- **Avoid Generic Toolkits When:** A single deterministic `Runnable` step can fetch the data before the model call without giving the LLM tool-calling freedom.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should production agents prefer narrow parameterized tools over a generic SQL or HTTP tool?</summary>

- **Concise Answer:** Narrow tools enforce strict Pydantic/Zod schemas, least-privilege queries, and bounded output shapes, drastically reducing injection risk and hallucinated parameters.
- **Go Deeper:** A generic `run_sql` tool forces the LLM to guess schema joins and exposes the database to expensive full-table scans unless heavily guarded.
- **Common Trap:** Giving an agent a raw `fetch(url)` tool without SSRF allowlisting, allowing it to probe internal metadata endpoints.
</details>

<details>
<summary>2. [Intermediate] How do MCP adapters change how teams build LangChain tool integrations?</summary>

- **Concise Answer:** MCP standardizes tool discovery and invocation over a single protocol, so `MultiServerMCPClient` can load tools from any MCP server into `create_agent` / `createAgent` without writing per-vendor glue code.
- **Go Deeper:** In `@langchain/mcp-adapters` v2.x, server-side elicitation requests map directly to LangGraph `interrupt` pauses, integrating cleanly with human-in-the-loop workflows.
- **Common Trap:** Disabling tool name prefixes across multiple MCP servers and causing silent name collisions.
</details>

<details>
<summary>3. [Advanced] What security controls are mandatory before enabling a code-execution tool?</summary>

- **Concise Answer:** Isolate execution in an ephemeral sandbox (microVM/container), disable outbound network access by default, enforce CPU/memory/timeout limits, and never mount host secrets.
- **Go Deeper:** Even with sandboxing, treat any data returned from the sandbox as untrusted before passing it to downstream tools or users.
- **Common Trap:** Using an in-process `PythonREPLTool` in a web server, which exposes environment variables and the local filesystem to prompt injection.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [MCP Adapters (JS)](https://www.npmjs.com/package/@langchain/mcp-adapters)

---

**Navigation:** [Prev: 01 Vector Stores Quick Table](./01-vector-stores-quick-table.md) | [Module Index](./README.md) | [Next: 03 Choosing Components](./03-choosing-components.md)
