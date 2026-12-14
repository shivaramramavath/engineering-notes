# Runnables, LCEL & Where It Fits (Dual-Language Framework Note)

> The `Runnable` protocol, sequential (`|` / `.pipe()`) and parallel (`RunnableParallel`) composition, `RunnableLambda`, and clear architectural boundaries between LCEL, plain functions, and LangGraph.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`./03-prompt-templates.md`](./03-prompt-templates.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core >= 1.9.4`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/core >= 1.5.4`, Node 22 LTS / 24, TS 5.x+ |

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
- **What It Is:**
  - `Runnable`: The universal execution interface in LangChain (`invoke`, `batch`, `stream`, plus `ainvoke`/`abatch`/`astream` in Python). Prompts, chat models, output parsers, and retrievers all implement `Runnable`.
  - **LCEL (LangChain Expression Language):** Declarative composition of `Runnable`s using `|` (Python) or `.pipe()` (TypeScript) for `RunnableSequence`, `RunnableParallel` for concurrent fan-out, and `RunnableLambda` to wrap custom functions.
- **Why It Exists:** Composing `Runnable`s gives you automatic streaming propagation, bounded concurrency via `.batch()`, unified `RunnableConfig` (callbacks, tags, metadata), and end-to-end LangSmith tracing without writing glue code.
- **Where It Fits (Crucial Architectural Rule):**
  - **Use LCEL** for linear or simple fan-out/fan-in pipelines (e.g., `prompt | model | parser` or `RunnableParallel` retrieval + generation).
  - **Use Plain Functions** (`def` / `async function`) for complex branching, data transformations, or business logic—LCEL's `RunnableBranch` / `RunnablePassthrough.assign` quickly becomes unreadable compared to standard `if/else` in Python/TS.
  - **Use LangGraph** (`StateGraph` / `create_agent`) for cyclic agent loops, persistent state/checkpoints (`thread_id`), and human-in-the-loop interrupts. (Legacy `LLMChain` / `RetrievalQA` are deprecated in `langchain-classic`.)

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Input["Input"] --> Par["RunnableParallel (Fan-Out)"]
    Par --> BranchA["modelA | extractText (RunnableLambda)"]
    Par --> BranchB["modelB | extractText (RunnableLambda)"]
    BranchA --> Merge["Combined Dict / Object ({ summary, keywords })"]
    BranchB --> Merge
```

---

## 3. Python Implementation
> **Setup:** Uses shared fake model conventions from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage
from langchain_core.runnables import RunnableLambda, RunnableParallel

model_a = GenericFakeChatModel(messages=iter([AIMessage(content="Summary: Fast")]))
model_b = GenericFakeChatModel(messages=iter([AIMessage(content="Keywords: python, lcel")]))

parallel = RunnableParallel(
    summary=model_a | RunnableLambda(lambda m: m.content),
    keywords=model_b | RunnableLambda(lambda m: m.content),
)

out = parallel.invoke("Analyze LangChain Runnables")
print("parallel output:", out)
```

**Observed Output (Python, scratch-verified):**
```text
parallel output: {'summary': 'Summary: Fast', 'keywords': 'Keywords: python, lcel'}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses shared fake model conventions from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { AIMessage } from "@langchain/core/messages";
import { RunnableLambda, RunnableParallel } from "@langchain/core/runnables";
import { FakeListChatModel } from "@langchain/core/utils/testing";

const modelA = new FakeListChatModel({ responses: ["Summary: Fast"] });
const modelB = new FakeListChatModel({ responses: ["Keywords: typescript, lcel"] });

const parallel = RunnableParallel.from({
  summary: modelA.pipe(RunnableLambda.from((m: AIMessage) => m.content)),
  keywords: modelB.pipe(RunnableLambda.from((m: AIMessage) => m.content)),
});

const out = await parallel.invoke("Analyze LangChain Runnables");
console.log("parallel output:", out);
```

**Observed Output (TypeScript, scratch-verified):**
```text
parallel output: { summary: 'Summary: Fast', keywords: 'Keywords: typescript, lcel' }
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Pipe Operator** | `a \| b` (overloaded `__or__`) | `a.pipe(b)` | JS/TS has no operator overloading; `.pipe()` is required. |
| **Sync vs Async** | `.invoke()` (sync) and `await .ainvoke()` (async) | `await .invoke()` (always async `Promise`) | Never block Python's `asyncio` event loop with sync `.invoke()` inside `async def`. |
| **Parallel Constructor** | `RunnableParallel(k=r)` or `{"k": r}` inside `\|` | `RunnableParallel.from({ k: r })` | TS uses `.from({ ... })` for clean type inference. |
| **Lambda Wrapper** | `RunnableLambda(fn)` | `RunnableLambda.from(fn)` | Both auto-propagate `RunnableConfig` and callbacks. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Type application-facing pipelines behind a narrow `Protocol` / `interface` (e.g., `Analyzer.analyze(text: str) -> AnalysisResult`) so callers are insulated from `Runnable` generics.
- **Caching & Queues:** Cache expensive `RunnableParallel` outputs in Redis keyed on input hash, and use Redis queues for background `.batch()` processing of bulk document pipelines.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Calling sync `.invoke()` inside `async def` | Python | Blocks the `asyncio` event loop and starves concurrent requests | Always use `await chain.ainvoke(...)` / `async for ... in chain.astream(...)` in async handlers. |
| Over-engineering complex `if/else` logic in LCEL | Both | Unreadable nested `RunnableBranch` / `RunnablePassthrough` chains | Put branching/loops in a plain Python/TS function (or `RunnableLambda`) or use LangGraph. |
| Using legacy `LLMChain` / `RetrievalQA` | Both | Deprecation warnings; missing in `langchain` v1 without `langchain-classic` | Compose `prompt \| model \| parser` or use `create_agent` / LangGraph. |
| Ignoring `RunnableConfig` in custom `RunnableLambda` | Both | Broken tracing or missing `callbacks` propagation | Accept optional `config` in `RunnableLambda` when invoking child `Runnable`s manually. |

---

## 8. When to Use (and When NOT to Use)
- **Use LCEL When:** You have a clean DAG of 2–5 `Runnable` steps (prompt → model → parser, or `RunnableParallel` fan-out) and want automatic streaming, batching, and tracing.
- **Use Plain Functions When:** You need conditionals, loops, retries with custom state, or complex data shaping—just call `await model.invoke(...)` inside normal code.
- **Use LangGraph When:** You need cycles (tool-calling agents), durable checkpoints (`thread_id`), or human-in-the-loop interrupts.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What methods does every LangChain Runnable expose?</summary>

- **Concise Answer:** `invoke`, `batch`, and `stream` (plus `ainvoke`, `abatch`, `astream`, and `astream_events` / `streamEvents` for async/event streaming).
- **Go Deeper:** Because prompts, models, retrievers, and parsers all implement `Runnable`, composing them produces a new `Runnable` with the exact same interface.
- **Common Trap:** Assuming `|` in Python executes immediately—it only builds a `RunnableSequence` graph; execution happens on `.invoke()` / `.stream()`.
</details>

<details>
<summary>2. [Intermediate] How does RunnableParallel execute branches?</summary>

- **Concise Answer:** It fans out the same input to all branches concurrently (using threads in sync Python, `asyncio.gather` in async Python, and `Promise.all` in TypeScript) and merges their outputs into a single dict/object.
- **Go Deeper:** This cuts total latency to `max(branch_latencies)` instead of `sum(branch_latencies)` for independent LLM or retriever calls.
- **Common Trap:** Sharing mutable state or a single exhausted `GenericFakeChatModel` iterator across parallel branches in tests.
</details>

<details>
<summary>3. [Advanced] When should a team migrate from LCEL to LangGraph or plain functions?</summary>

- **Concise Answer:** Migrate to plain functions when LCEL becomes mostly `RunnableLambda` glue for `if/else` logic; migrate to LangGraph when you need cycles, persistent memory/checkpoints, or human-in-the-loop pauses.
- **Go Deeper:** LangGraph nodes can still contain small LCEL chains internally (e.g., `prompt | structured_model`), combining the best of both abstractions.
- **Common Trap:** Trying to build a multi-turn cyclic agent solely with LCEL `|` pipes.
</details>

---

## 10. Further Reading
- [Official Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [Official TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Documentation](https://docs.langchain.com/)

---

**Navigation:** [Prev: 03 Prompt Templates](./03-prompt-templates.md) | [Module Index](./README.md) | [Next: 05 Structured Output](./05-structured-output.md)
