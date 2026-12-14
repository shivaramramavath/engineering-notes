# Tools & Function Tools (Dual-Language Framework Note)

> Wrapping deterministic Python functions (`FunctionTool`) and TypeScript functions (`tool()` + `zod`) with typed schemas so LLM agents can validate arguments and invoke external capabilities safely.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core >= 0.14.0` (`0.14.26` verified), `pydantic >= 2.x`, Python 3.12+ |
| **TypeScript Baseline** | `llamaindex >= 0.12.1` (`@llamaindex/core >= 0.6.22`), `zod >= 4.x`, Node 22+ LTS, TS 5.x |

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
- **What It Is:** A `FunctionTool` (Python) or `tool()` (TypeScript) pairs an executable function with a JSON-schema-backed parameter contract (`Pydantic` in Python, `Zod` in TypeScript) and natural-language `name` + `description` metadata.
- **Why It Exists:** LLMs only emit text or structured tool-call JSON. LlamaIndex's tool abstraction converts your typed schema into the provider's function-calling schema, validates arguments at runtime before execution, and wraps the return value (or exception) in a `ToolOutput` / string result the agent loop can feed back to the model.
- **Setup Reference:** Shared offline `MockLLM` / `FakeLLM` and environment setup live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant LLM as Function-Calling LLM
    participant Tool as FunctionTool / tool()
    participant Schema as Pydantic / Zod Validator
    participant Fn as Application Function
    LLM->>Tool: ToolSelection(name, kwargs)
    Tool->>Schema: Validate & coerce arguments
    Schema-->>Tool: Typed payload (or validation error)
    Tool->>Fn: Execute sync / async function
    Fn-->>Tool: Raw return value
    Tool-->>LLM: ToolOutput(content, is_error)
```

---

## 3. Python Implementation
> **Setup:** Uses standard `FunctionTool.from_defaults` and Pydantic v2 from the shared Python environment in [`00-setup/03-setup-python.md`](../00-setup/03-setup-python.md).

```python
from pydantic import BaseModel, Field
from llama_index.core.tools import FunctionTool


class AddInput(BaseModel):
    a: int = Field(description="First integer")
    b: int = Field(description="Second integer")


def add_numbers(a: int, b: int) -> int:
    """Add two integers together."""
    return a + b


tool = FunctionTool.from_defaults(
    fn=add_numbers,
    name="add_numbers",
    description="Add two integers together.",
    fn_schema=AddInput,
)

out = tool.call(a=7, b=5)
print("00_TOOL:", tool.metadata.name, "| out:", out.content, "| is_error:", out.is_error)
```

**Observed Output (Python, scratch-verified):**
```text
00_TOOL: add_numbers | out: 12 | is_error: False
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `tool()` from `llamaindex` and `zod` from the shared TypeScript environment in [`00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md).

```typescript
import { tool } from "llamaindex";
import { z } from "zod";

const addNumbers = tool({
  name: "add_numbers",
  description: "Add two integers together.",
  parameters: z.object({
    a: z.number().int().describe("First integer"),
    b: z.number().int().describe("Second integer"),
  }),
  execute: ({ a, b }) => String(a + b),
});

const out = await addNumbers.call({ a: 7, b: 5 });
console.log("00_TOOL_TS:", addNumbers.metadata.name, "| out:", out);
```

**Observed Output (TypeScript, scratch-verified):**
```text
00_TOOL_TS: add_numbers | out: 12
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `from llama_index.core.tools import FunctionTool` | `import { tool } from "llamaindex"` | Python uses class factory `FunctionTool.from_defaults(...)`; TS uses `tool({ ... })` helper. |
| **Schema / Validation** | Pydantic v2 (`fn_schema=BaseModel` or inferred from type hints) | Zod (`parameters: z.object(...)`) | Always attach `.describe(...)` / `Field(description=...)` so the LLM knows field semantics. |
| **Sync vs Async** | `fn=` (sync) and/or `async_fn=` (async) with `.acall()` | `execute:` can return `T` or `Promise<T>`; `.call()` is `async` | In Python `AgentWorkflow`, prefer `async_fn` for I/O-bound tools to avoid blocking the event loop. |
| **Direct Return** | `return_direct=True` short-circuits agent synthesis | Supported via tool metadata/config | Use `return_direct=True` when tool output is already user-ready (e.g., formatted table). |
| **Feature Parity** | Full (`FunctionTool`, `ToolOutput`, `partial_params`) | High (`tool()` + `zod` works natively; `llamaindex@0.12.x` archived upstream) | Core tool definition and Zod schema conversion are solid in TS. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep domain logic behind a clean `Protocol` (Python) or `interface` (TypeScript) such as `PricingCalculator` or `TicketLookupPort`, and have `FunctionTool` / `tool()` act only as a thin adapter. That way your business logic is unit-testable without importing LlamaIndex.
- **Caching & Queues:**
  - **Read-only deterministic tools** (e.g., currency conversion, catalog lookup): cache `(tool_name, canonical_args_hash)` in **Redis** with a short TTL to avoid duplicate external API calls when an agent retries.
  - **Mutating / slow side-effect tools** (e.g., sending emails, triggering webhooks): have the tool enqueue a job to a **Redis-backed queue** (BullMQ / Celery / RQ) and immediately return a `job_id` so the LLM turn does not block or time out.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Vague `name` or `description` | Both | LLM picks the wrong tool or invents arguments | Write action-oriented descriptions stating **when** to use the tool and **what** it returns. |
| Missing `Field(description=...)` / `.describe()` | Both | LLM passes wrong units or formats (e.g., `"2026"` vs `"2026-12-14"`) | Document format, units, and constraints on every parameter in Pydantic/Zod. |
| Blocking I/O inside sync `fn` | Python | Async `AgentWorkflow` stalls other concurrent workflow steps | Provide `async_fn` with `httpx.AsyncClient` / async DB drivers instead of `requests`. |
| Unhandled exceptions crashing agent loop | Both | Workflow aborts instead of letting the LLM self-correct | Return structured error strings or let `FunctionTool` catch and set `is_error=True` with an actionable message. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - An LLM needs to invoke deterministic calculations, internal APIs, database queries, or validated mutations.
  - You want runtime argument validation (Pydantic / Zod) before executing code.
- **Avoid / Simplify When:**
  - The step is deterministic and always runs in a fixed order—call the function directly in a `Workflow` `@step` (or plain TypeScript function) instead of paying LLM tokens for tool selection.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does LlamaIndex expose a Python or TypeScript function to an LLM?</summary>

- **Concise Answer:** `FunctionTool.from_defaults` (Python) and `tool()` (TS) inspect or accept a Pydantic/Zod schema, convert it into JSON Schema for the LLM's tool-calling API, validate incoming tool-call arguments at runtime, and return a structured `ToolOutput` / string back to the agent.
- **Go Deeper:** In Python, if `fn_schema` is omitted, LlamaIndex dynamically builds a Pydantic model from the function's type annotations and docstring. Explicitly passing `fn_schema` gives stricter validation and custom field descriptions.
- **Common Trap:** Assuming the LLM enforces your types—LLMs only treat JSON Schema as guidance and can still emit invalid arguments, so runtime Pydantic/Zod validation is mandatory.
</details>

<details>
<summary>2. [Intermediate] When should you set `return_direct=True` on a `FunctionTool`?</summary>

- **Concise Answer:** Set `return_direct=True` when the tool's output is already the final answer for the user and does not need another LLM synthesis pass.
- **Go Deeper:** This saves an entire LLM round-trip (latency + cost) and prevents the LLM from hallucinating or altering exact numbers/links returned by the tool.
- **Common Trap:** Enabling `return_direct=True` on intermediate lookup tools (like `fetch_user_id`)—doing so terminates the agent loop immediately with raw IDs instead of letting the agent complete the multi-step task.
</details>

<details>
<summary>3. [Advanced] How do you design tools safely for production agents with side effects?</summary>

- **Concise Answer:** Keep tools thin over a `Protocol`/`interface`, enforce idempotency keys, cache read-only calls in Redis, and offload slow or mutating side effects to a Redis-backed job queue.
- **Go Deeper:** If an agent retries a step or loops, an unguarded `charge_card` or `send_email` tool can fire twice. Returning a queued `job_id` or requiring an explicit human-in-the-loop approval step (`04-human-in-the-loop-workflows.md`) prevents accidental duplicate mutations.
- **Common Trap:** Executing long-running synchronous HTTP calls inside a tool without timeouts, which blocks the async workflow event loop.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Tools Docs](https://docs.llamaindex.ai/en/stable/module_guides/deploying/agents/tools/)
- [LlamaIndex.TS Tools Docs (archived reference)](https://ts.llamaindex.ai/docs/llamaindex/modules/agents/tools)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 - Query Engine Tools](./01-query-engine-tools.md)
