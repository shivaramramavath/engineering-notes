# Structured Output (Dual-Language Framework Note)

> Enforcing typed schemas via `.with_structured_output()` (Pydantic v2 in Python, Zod in TypeScript) and capturing raw messages + parsing diagnostics with `include_raw=True` / `includeRaw: true`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`./01-chat-models-and-providers.md`](./01-chat-models-and-providers.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core >= 1.9.4`, `pydantic >= 2.x`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/core >= 1.5.4`, `zod >= 3.23 / 4.x`, Node 22 LTS / 24, TS 5.x+ |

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
- **What It Is:** `.with_structured_output(Schema)` (Python) and `.withStructuredOutput(Schema)` (TypeScript) return a `Runnable` that constrains a chat model to emit data matching a Pydantic v2 `BaseModel` (Python) or Zod schema (TypeScript) and parses/validates the result automatically.
- **Why It Exists:** Prompting an LLM with *"please return valid JSON"* is brittle—models wrap JSON in markdown fences, omit fields, or hallucinate types. `.with_structured_output()` uses the provider's native tool-calling or JSON-schema constrained decoding under the hood.
- **`include_raw=True` / `includeRaw: true`:** Returns both the raw `AIMessage` (including `usage_metadata`, `tool_calls`, and `response_metadata`) and the `parsed` object so you can log token usage, inspect failures, or recover gracefully without throwing away the model's raw response.
- **Setup Reference:** Shared provider interfaces live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Struct as model.with_structured_output(Schema, include_raw=True)
    participant Model as ChatModel (Tool Call / JSON Schema)
    App->>Struct: invoke(prompt)
    Struct->>Model: Request with bound Schema
    Model-->>Struct: Raw AIMessage / AIMessageChunk
    Struct->>Struct: Validate against Pydantic v2 / Zod
    Struct-->>App: { raw, parsed, (parsing_error in Py) }
```

---

## 3. Python Implementation
> **Setup:** Uses shared fake model conventions from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from typing import Any
from pydantic import BaseModel, Field
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage


class MovieReview(BaseModel):
    title: str = Field(description="Movie title")
    rating: int = Field(ge=1, le=10, description="Rating from 1 to 10")


class FakeStructuredChatModel(GenericFakeChatModel):
    def bind_tools(self, tools: Any, **kwargs: Any) -> Any:
        return self


model = FakeStructuredChatModel(
    messages=iter([
        AIMessage(
            content="",
            tool_calls=[
                {"name": "MovieReview", "args": {"title": "Inception", "rating": 9}, "id": "call_1"}
            ],
        )
    ])
)

structured = model.with_structured_output(MovieReview, include_raw=True)
res = structured.invoke("Rate Inception 9/10")

print("parsed:", repr(res["parsed"]))
print("parsing_error:", res["parsing_error"])
print("raw tool_calls:", res["raw"].tool_calls)
```

**Observed Output (Python, scratch-verified):**
```text
parsed: MovieReview(title='Inception', rating=9)
parsing_error: None
raw tool_calls: [{'name': 'MovieReview', 'args': {'title': 'Inception', 'rating': 9}, 'id': 'call_1', 'type': 'tool_call'}]
```

---

## 4. TypeScript Implementation
> **Setup:** Uses shared fake model conventions from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { z } from "zod";
import { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { AIMessage, AIMessageChunk, type BaseMessage } from "@langchain/core/messages";
import type { ChatResult } from "@langchain/core/outputs";

const MovieReview = z.object({
  title: z.string().describe("Movie title"),
  rating: z.number().int().min(1).max(10).describe("Rating from 1 to 10"),
});

class FakeStructuredChatModel extends BaseChatModel {
  _llmType() { return "fake-structured"; }
  override bindTools(_tools: unknown[]) { return this; }
  async _generate(_messages: BaseMessage[]): Promise<ChatResult> {
    const message = new AIMessageChunk({
      content: "",
      tool_calls: [{ name: "extract", args: { title: "Inception", rating: 9 }, id: "call_1" }],
    });
    return { generations: [{ text: "", message }] };
  }
}

const model = new FakeStructuredChatModel({});
const structured = model.withStructuredOutput(MovieReview, { includeRaw: true });
const res = await structured.invoke("Rate Inception 9/10");

console.log("parsed:", res.parsed);
console.log("raw tool_calls:", (res.raw as AIMessage).tool_calls);
```

**Observed Output (TypeScript, scratch-verified):**
```text
parsed: { title: 'Inception', rating: 9 }
raw tool_calls: [
  {
    name: 'extract',
    args: { title: 'Inception', rating: 9 },
    id: 'call_1'
  }
]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Schema Library** | Pydantic v2 (`BaseModel`, `Field`) | Zod (`z.object`, `.describe()`) | Always add `Field(description=...)` / `.describe(...)` so the LLM knows field semantics. |
| **`include_raw` Return Shape** | `{"raw": AIMessage, "parsed": Model \| None, "parsing_error": Exception \| None}` | `{ raw: BaseMessage, parsed: T }` | Python includes an explicit `parsing_error` key; TS returns `{ raw, parsed }` (where `parsed` is typed as inferred Zod output). |
| **Fake Model Requirement** | `GenericFakeChatModel` subclass with `bind_tools` | `BaseChatModel` subclass returning `AIMessageChunk` + `bindTools` | `@langchain/core` checks `AIMessageChunk.isInstance` in its default tool-output parser. |
| **Feature Parity** | Full | Full | Both support `method="json_schema"` / `method: "jsonSchema"` for strict provider-native decoding where supported. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep extraction behind a typed domain interface (e.g., `extract_review(text: str) -> MovieReview`) so callers receive the validated Pydantic/Zod type without knowing whether tool-calling or `json_schema` mode produced it.
- **Caching & Queues:** Store the validated JSON (`model_dump_json()` / `JSON.stringify(parsed)`) in Redis keyed on `(schema_version, model_name, input_hash)`, and enqueue failed `raw` responses into a Redis review queue for prompt debugging.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Omitting `Field(description=...)` / `.describe(...)` | Both | Model guesses ambiguous field meanings or formats | Document every non-obvious field and constraint in the schema description. |
| Using `include_raw=False` in production pipelines | Both | Token `usage_metadata` is lost and parsing errors crash without raw diagnostics | Enable `include_raw=True` / `includeRaw: true` in production services for observability and retry recovery. |
| Deeply nested or recursive schemas | Both | Provider rejects schema (`400 Invalid schema`) | Keep extraction schemas flat and shallow; split complex extractions into two focused calls. |
| Using `AIMessage` instead of `AIMessageChunk` in custom TS fake models | TypeScript | `Error: Input is not an AIMessageChunk.` | Return `AIMessageChunk` from `_generate` in custom TS fake chat models. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Extracting entities, classification labels, structured summaries, or form fields that downstream code consumes programmatically.
- **Avoid / Simplify When:** Generating free-form prose, streaming markdown to a UI, or when a model needs to *choose* between multiple different tools (use `.bind_tools()` / `.bindTools()` instead).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does .with_structured_output() differ from asking the LLM for JSON in the prompt?</summary>

- **Concise Answer:** `.with_structured_output()` compiles your Pydantic/Zod schema into provider-native tool-calling or constrained JSON-schema parameters, then validates the response into a typed object.
- **Go Deeper:** Providers with native `json_schema` / structured outputs enforce grammar-level token masking so invalid JSON cannot be emitted.
- **Common Trap:** Relying on regex to strip ` ```json ` fences instead of using `.with_structured_output()`.
</details>

<details>
<summary>2. [Intermediate] Why enable include_raw=True / includeRaw: true in production?</summary>

- **Concise Answer:** Without `include_raw`, `.with_structured_output()` returns only the parsed object and discards `AIMessage.usage_metadata` (token counts) and raw `tool_calls` needed for cost tracking and debugging validation failures.
- **Go Deeper:** In Python, `include_raw=True` also catches `ValidationError` into `parsing_error` instead of raising immediately, letting you feed the error back into a repair step.
- **Common Trap:** Trying to read `.usage_metadata` from a Pydantic/Zod return value.
</details>

<details>
<summary>3. [Advanced] How do you handle validation failures when the LLM violates a Pydantic/Zod constraint (e.g., rating=15)?</summary>

- **Concise Answer:** Capture the raw output and error (`include_raw=True`), then either retry with the validation error appended as a correction message or fall back to a stronger model via `.with_fallbacks()`.
- **Go Deeper:** Keep hard business invariants (like `rating` range) in Pydantic/Zod validators and use `Field(description=...)` so the schema itself communicates the constraint to the model.
- **Common Trap:** Blindly retrying the exact same prompt with `temperature=0`—it will usually reproduce the exact same invalid output.
</details>

---

## 10. Further Reading
- [Official Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [Official TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Documentation](https://docs.langchain.com/)

---

**Navigation:** [Prev: 04 Runnables, LCEL & Where It Fits](./04-runnables-and-lcel-and-where-it-fits.md) | [Module Index](./README.md) | [Next: 06 Output Parsers](./06-output-parsers.md)
