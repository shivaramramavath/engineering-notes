# Output Parsers (`StrOutputParser`, `JsonOutputParser`) (Dual-Language Framework Note)

> Transform raw `AIMessage` responses into strings, JSON objects, or streams—and know when `.with_structured_output()` / `.withStructuredOutput()` replaces standalone parsers.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain |
| **Level** | Beginner |
| **Prerequisites** | [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md), [Structured Output](./05-structured-output.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core >= 1.9.4`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/core >= 1.5.4`, Node 22 LTS, TS 5.x |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Architecture & Flow](#2-architecture--flow)
3. [Python Implementation](#3-python-implementation)
4. [TypeScript Implementation](#4-typeScript-implementation)
5. [Python vs TypeScript Differences & Parity](#5-python-vs-typescript-differences--parity)
6. [Interfaces, Swappability & Caching](#6-interfaces-swappability--caching)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Concept & Mental Model
- **What It Is:** Output parsers are `Runnable` components that accept an `AIMessage` (or `AIMessageChunk` stream) from a chat model and convert `.content` into a typed application value (`str`/`string`, `dict`/plain object, or partial JSON deltas).
- **Why It Exists:** Chat models return `AIMessage` envelopes carrying metadata, token usage, and raw text (often wrapped in Markdown fences like ```` ```json ````). Parsers normalize that payload in a composable pipeline (`model | parser` / `model.pipe(parser)`) and support incremental streaming.
- **When `.with_structured_output()` Replaces Parsers:** For schema-enforced extraction (Pydantic v2 in Python, Zod in TypeScript), `.with_structured_output()` / `.withStructuredOutput()` uses native provider JSON Schema or tool calling at the model boundary—eliminating prompt-injected format instructions and regex/fence stripping. Use `StrOutputParser` for plain text and `JsonOutputParser` only when streaming partial JSON or targeting models without native structured output.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Model as Chat Model (Swappable)
    participant Parser as Output Parser (Runnable)
    App->>Model: invoke / stream prompt
    Model-->>Parser: AIMessage / AIMessageChunk
    alt Plain Text
        Parser-->>App: str / string
    else JSON Text (with optional fences)
        Parser-->>App: Parsed dict / JS object
    end
```

---

## 3. Python Implementation
> **Setup:** Uses shared fake model pattern from [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

```python
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage
from langchain_core.output_parsers import JsonOutputParser, StrOutputParser

# 1. Plain string extraction
fake_str = GenericFakeChatModel(messages=iter([AIMessage(content="Hello from LangChain!")]))
str_chain = fake_str | StrOutputParser()
print("StrOutputParser:", repr(str_chain.invoke("hi")))

# 2. JSON extraction (automatically strips ```json markdown fences)
fake_json = GenericFakeChatModel(
    messages=iter([AIMessage(content='```json\n{"topic": "parsers", "ok": true}\n```')])
)
json_chain = fake_json | JsonOutputParser()
print("JsonOutputParser:", json_chain.invoke("give json"))
```

**Observed Output (Python, scratch-verified):**
```text
StrOutputParser: 'Hello from LangChain!'
JsonOutputParser: {'topic': 'parsers', 'ok': True}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses shared fake model pattern from [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { FakeListChatModel } from "@langchain/core/utils/testing";
import { JsonOutputParser, StringOutputParser } from "@langchain/core/output_parsers";

// 1. Plain string extraction
const fakeStr = new FakeListChatModel({ responses: ["Hello from LangChain!"] });
const strChain = fakeStr.pipe(new StringOutputParser());
console.log("StringOutputParser:", JSON.stringify(await strChain.invoke("hi")));

// 2. JSON extraction (automatically strips ```json markdown fences)
const fakeJson = new FakeListChatModel({
  responses: ['```json\n{"topic": "parsers", "ok": true}\n```'],
});
const jsonChain = fakeJson.pipe(new JsonOutputParser());
console.log("JsonOutputParser:", await jsonChain.invoke("give json"));
```

**Observed Output (TypeScript, scratch-verified):**
```text
StringOutputParser: "Hello from LangChain!"
JsonOutputParser: { topic: 'parsers', ok: true }
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **String Parser Name** | `StrOutputParser` | `StringOutputParser` | Different class name (`Str` vs `String`); identical behavior |
| **Pipeline Composition** | `model \| StrOutputParser()` | `model.pipe(new StringOutputParser())` | Python uses `\|` operator overloading; TS uses `.pipe()` |
| **Schema Integration** | `JsonOutputParser(pydantic_object=...)` | `JsonOutputParser<MyType>()` (TS generic only) | Python can emit Pydantic format instructions; TS generic is compile-time only |
| **Feature Parity** | Full | Full | Both support streaming partial JSON chunks |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep the chat model behind a `Protocol` (Python) or `interface` (TypeScript) that returns `AIMessage` / `Runnable`. Output parsers sit downstream of that port, so swapping OpenAI, Anthropic, or `FakeListChatModel` requires zero parser changes.
- **Caching & Queues:** Cache parsed outputs in Redis keyed by `(prompt_hash, MODEL_NAME, parser_version)` to avoid re-running both the LLM and JSON validation on identical inputs. Offload schema-failure dead-letter logging to a Redis-backed queue for offline prompt tuning.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `JsonOutputParser` for strict contracts | Both | `OutputParserException` when model adds prose or drops required keys | Use `.with_structured_output()` / `.withStructuredOutput()` instead |
| Assuming TS `JsonOutputParser<T>` validates at runtime | TypeScript | Invalid fields pass through with `T` compile-time type | Validate with Zod via `.withStructuredOutput(schema)` |
| Forgetting `StrOutputParser` before text consumers | Both | Downstream expects `str`/`string` but receives `AIMessage` | Append `StrOutputParser()` / `StringOutputParser()` to text chains |
| Using legacy `PydanticOutputParser` on modern models | Both | Extra prompt tokens and higher parse-failure rate | Prefer native `.with_structured_output()` / `.withStructuredOutput()` |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - You need a plain string from a chat model (`StrOutputParser` / `StringOutputParser`), especially for streaming text tokens to a UI.
  - You need streaming partial JSON objects (`JsonOutputParser`) or are targeting a model/endpoint without native tool calling or JSON Schema support.
- **Avoid / Simplify When:**
  - You need guaranteed schema adherence (types, enums, nested objects)—use `.with_structured_output()` / `.withStructuredOutput()` (see [Structured Output](./05-structured-output.md)).
  - You need `AIMessage` metadata (`usage_metadata`, `tool_calls`, `response_metadata`)—do not pipe into `StrOutputParser`, which discards the message envelope.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between StrOutputParser and reading response.content directly?</summary>

- **Concise Answer:** `StrOutputParser` / `StringOutputParser` is a `Runnable`, so it composes into chains (`prompt | model | parser`), works seamlessly with `.stream()` and `.batch()`, and normalizes `AIMessageChunk` streams into string chunks.
- **Go Deeper:** When a model returns multimodal content blocks (list of dicts), `StrOutputParser` extracts text rather than forcing callers to inspect `content` types manually.
- **Common Trap:** Piping into `StrOutputParser` too early when you still need `tool_calls` or `usage_metadata` from the `AIMessage`.
</details>

<details>
<summary>2. [Intermediate] When should you replace JsonOutputParser with .with_structured_output()?</summary>

- **Concise Answer:** Replace `JsonOutputParser` with `.with_structured_output()` whenever your model supports native JSON Schema or tool calling and you want schema-validated objects rather than best-effort text parsing.
- **Go Deeper:** `JsonOutputParser` relies on prompt instructions and strips Markdown fences, whereas `.with_structured_output()` constrains generation at the provider API level and validates against Pydantic/Zod.
- **Common Trap:** Using `JsonOutputParser<MyType>()` in TypeScript thinking it performs runtime Zod validation—it only provides a TypeScript type cast.
</details>

<details>
<summary>3. [Advanced] How does JsonOutputParser handle streaming?</summary>

- **Concise Answer:** During `.stream()` / `.astream()`, `JsonOutputParser` buffers incoming `AIMessageChunk` text, repairs incomplete JSON structures (closing open braces/quotes), and yields progressively complete partial dicts/objects.
- **Go Deeper:** This enables responsive UIs (e.g., streaming table rows or form fields as they arrive) without waiting for the entire response to finish.
- **Common Trap:** Mutating or persisting partial intermediate objects as final state without checking for stream completion.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Structured Output](./05-structured-output.md) | [Module Index](./README.md) | [Next: Tool Calling Basics](./07-tool-calling-basics.md)
