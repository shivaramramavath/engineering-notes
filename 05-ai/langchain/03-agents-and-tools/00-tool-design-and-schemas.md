# Tool Design & Schemas (`@tool` / `tool()`, `ToolRuntime`) (Dual-Language Framework Note)

> Designing deterministic, LLM-friendly tools in Python and TypeScript using `@tool` / `tool()`, Pydantic v2 / Zod schemas, clear descriptions, and injected `ToolRuntime` context.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain` / `@langchain/core`) |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [../01-core/07-tool-calling-basics.md](../01-core/07-tool-calling-basics.md), [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 20–25 minutes |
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
- **What It Is:** A LangChain tool wraps an executable function with a JSON Schema contract (derived from Pydantic v2 in Python or Zod in TypeScript), a concise natural-language description, and optional runtime injection (`ToolRuntime` / `config`) hidden from the LLM.
- **Why It Exists:** LLMs only see a tool's `name`, `description`, and parameter JSON Schema. Ambiguous field names, missing constraints, or leaking internal auth/user IDs into the LLM schema cause hallucinated arguments and security bugs. Separating **LLM-visible arguments** from **runtime-injected context** (`ToolRuntime`) keeps tool calls safe and predictable.
- **Setup Reference:** Environment, `MODEL_NAME` config, and fake models live in [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant LLM as Chat Model
    participant Schema as Pydantic v2 / Zod Validator
    participant Runtime as ToolRuntime / Config
    participant Fn as Tool Implementation

    LLM->>Schema: Emit tool_call {name, args}
    Schema->>Schema: Validate types, enums, bounds
    alt Validation fails
        Schema-->>LLM: ToolException / validation error
    else Validation succeeds
        Schema->>Runtime: Merge LLM args + hidden context/tool_call_id
        Runtime->>Fn: Execute business logic
        Fn-->>LLM: Return ToolMessage string/artifact
    end
```

---

## 3. Python Implementation
> **Setup:** Uses shared fake/provider setup from [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

```python
from dataclasses import dataclass
from langchain.tools import ToolRuntime, tool
from pydantic import BaseModel, Field


class WeatherInput(BaseModel):
    city: str = Field(description="Target city name, e.g. 'Tokyo'.")
    unit: str = Field(default="celsius", description="Temperature unit: 'celsius' or 'fahrenheit'.")


@dataclass
class UserContext:
    user_id: str


@tool(args_schema=WeatherInput)
def get_weather(city: str, unit: str = "celsius", runtime: ToolRuntime[UserContext] = None) -> str:  # type: ignore[assignment]
    """Look up current weather for a city (read-only)."""
    uid = runtime.context.user_id if runtime and runtime.context else "anon"
    call_id = runtime.tool_call_id if runtime else "none"
    return f"[{uid} | {call_id}] {city}: 22 {unit}"


print("schema_props:", list(get_weather.args_schema.model_json_schema()["properties"].keys()))
print("direct_call:", get_weather.invoke({"city": "Tokyo", "unit": "celsius"}))
```

**Observed Output (Python, scratch-verified):**
```text
schema_props: ['city', 'unit']
direct_call: [anon | none] Tokyo: 22 celsius
```

> Notice `runtime` is **excluded** from `schema_props` (`['city', 'unit']`) so the LLM never sees or fabricates `user_id` or `tool_call_id`. Inside `create_agent(..., context_schema=UserContext)`, `runtime` is populated automatically.

---

## 4. TypeScript Implementation
> **Setup:** Uses shared fake/provider setup from [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { tool } from "langchain";
import { z } from "zod";

const getWeather = tool(
  async ({ city, unit }, config) => {
    const callId = (config as { toolCall?: { id?: string } })?.toolCall?.id ?? "none";
    return `[${callId}] ${city}: 22 ${unit}`;
  },
  {
    name: "get_weather",
    description: "Look up current weather for a city (read-only).",
    schema: z.object({
      city: z.string().describe("Target city name, e.g. 'Tokyo'."),
      unit: z.enum(["celsius", "fahrenheit"]).default("celsius"),
    }),
  }
);

const direct = await getWeather.invoke({ city: "Tokyo", unit: "celsius" });
console.log("ts_direct_call:", direct);
```

**Observed Output (TypeScript, scratch-verified):**
```text
ts_direct_call: [none] Tokyo: 22 celsius
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Decorator / Factory** | `@tool(args_schema=...)` from `langchain.tools` | `tool(fn, { name, description, schema })` from `langchain` / `@langchain/core/tools` | Python uses docstring as description if omitted; TS requires `description` in config |
| **Schema / Validation** | Pydantic v2 `BaseModel` (`Field(description=...)`) | Zod `z.object(...)` (`.describe(...)`) | Both compile to JSON Schema for `.bind_tools()` / `create_agent` |
| **Runtime Injection** | `runtime: ToolRuntime[Ctx]` parameter | Second `config` / `runtime` parameter (`ToolRuntime` in `langchain`) | Annotate Python `runtime: ToolRuntime[Ctx]` directly (not `Union[ToolRuntime, None]`) so LangChain strips it from LLM schema |
| **Feature Parity** | Full | Full | Both support `ToolException` / error throwing, artifacts, and streaming writers |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep external APIs/DBs behind a `Protocol` (Python) or `interface` (TypeScript) injected via `ToolRuntime.context` or closure factory (`make_weather_tool(client: WeatherClient)`), never hard-coding HTTP clients inside the tool body.
- **Caching & Queues:** Cache idempotent read-only tool results (e.g., weather, catalog lookups) in Redis keyed by `(tool_name, canonical_args_hash)` with short TTLs; offload slow write side effects (audit logs, webhooks) to a Redis-backed queue and return an immediate job ID.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| `runtime: ToolRuntime \| None = None` | Python | `ToolRuntime` not injected inside `create_agent` | Use `runtime: ToolRuntime[Ctx] = None  # type: ignore` or non-optional `runtime: ToolRuntime[Ctx]` |
| Vague tool descriptions | Both | Model picks wrong tool or passes wrong units | State purpose, side-effect level (`read-only` vs `mutating`), and arg format examples |
| Passing `user_id` / auth tokens in LLM schema | Both | Prompt injection can spoof another user's ID | Inject auth/tenant context via `ToolRuntime` / `context_schema`, never as an LLM parameter |
| Unbounded string/array inputs | Both | Huge payloads or SQL/path injection | Constrain with `z.enum(...)`, `Field(max_length=...)`, or `Literal[...]` |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** The model must dynamically choose *whether* and *with what arguments* to call external functions, APIs, or lookups.
- **Avoid / Simplify When:** The step is deterministic and always runs on every request—call the function directly in application code or a `RunnableLambda` instead of paying tool-selection tokens.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does an LLM know what arguments to pass to a LangChain tool?</summary>

- **Concise Answer:** LangChain serializes the tool's `name`, `description`, and Pydantic v2 / Zod schema into JSON Schema and sends it to the model's tool-calling API.
- **Go Deeper:** Field-level `.describe()` / `Field(description=...)` strings and enums (`Literal` / `z.enum`) directly improve argument accuracy.
- **Common Trap:** Assuming the LLM sees Python/TypeScript function body code or comments—it only sees the schema and description.
</details>

<details>
<summary>2. [Intermediate] Why use ToolRuntime instead of putting user_id in the tool's Pydantic/Zod schema?</summary>

- **Concise Answer:** Anything in the tool schema is controlled by the LLM and vulnerable to prompt injection or hallucination; `ToolRuntime` injects trusted server-side state, context, and `tool_call_id` outside the LLM's view.
- **Go Deeper:** `ToolRuntime` also provides `stream_writer` for custom progress events and `store` for cross-thread memory.
- **Common Trap:** Typing `runtime: ToolRuntime | None = None` in Python breaks LangChain's `ToolRuntime` annotation detection.
</details>

<details>
<summary>3. [Advanced] How do you test tool schemas and execution deterministically without a live LLM?</summary>

- **Concise Answer:** Unit-test `tool.invoke(args)` directly for validation/business logic, and test full agent loops with `GenericFakeChatModel` (Python) or `FakeToolCallingModel` (TypeScript) emitting scripted `tool_calls`.
- **Go Deeper:** Inspect `args_schema.model_json_schema()` (Python) or `z.toJSONSchema(schema)` (TS) in CI to catch accidental schema breaking changes.
- **Common Trap:** Only testing the happy-path function call and skipping invalid-arg / `ToolException` paths.
</details>

---

## 10. Further Reading
- [LangChain Python Tools Docs](https://python.langchain.com/docs/introduction/)
- [LangChain JS/TS Tools Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Documentation](https://docs.langchain.com/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 Agents with the Current Constructor](./01-agents-with-the-current-constructor.md)
