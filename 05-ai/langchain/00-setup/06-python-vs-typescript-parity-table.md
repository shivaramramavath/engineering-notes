# Python vs TypeScript Parity Table

> Feature-by-feature comparison of LangChain v1.x in Python and TypeScript, highlighting exact API names, parity gaps, and practical workarounds.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain / LangGraph / LangSmith |
| **Level** | Beginner |
| **Prerequisites** | [04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md) |
| **Time to Read** | 10 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain 1.6.0`, `langchain-core 1.9.4`, `langgraph 1.3.3` |
| **TypeScript Baseline** | `langchain ^1.6.11`, `@langchain/core ^1.5.4`, `@langchain/langgraph ^1.8.0` |

---

## Table of Contents
1. [Parity Matrix](#1-parity-matrix)
2. [Key Structural Differences](#2-key-structural-differences)
3. [Pitfalls & Best Practices](#3-pitfalls--best-practices)
4. [Further Reading](#4-further-reading)

---

## 1. Parity Matrix

| Feature | Python Status | TypeScript Status | Workaround / Gotcha |
| :--- | :--- | :--- | :--- |
| **Agent Constructor** | Full: `create_agent` (`langchain.agents`) | Full: `createAgent` (`langchain`) | Both compile to LangGraph; avoid `AgentExecutor` & `create_react_agent` |
| **Middleware** | Full: `AgentMiddleware`, `SummarizationMiddleware`, `HumanInTheLoopMiddleware`, `ToolErrorMiddleware` | Full: `summarizationMiddleware`, `humanInTheLoopMiddleware`, `piiRedactionMiddleware` | Python uses PascalCase classes; TS uses camelCase factory functions |
| **Universal Model Init** | Full: `init_chat_model` (`langchain.chat_models`) | Full: `initChatModel` (`langchain/chat_models/universal`) | Always read `MODEL_NAME` from env; wrap behind `ChatProvider` |
| **LCEL / Runnables** | Full: `prompt \| model` (`\|` operator) | Full: `prompt.pipe(model)` (`.pipe()` method) | JS lacks operator overloading; use `.pipe()` or `RunnableSequence.from([...])` |
| **Structured Output** | Full: `model.with_structured_output(PydanticModel)` | Full: `model.withStructuredOutput(zodSchema)` | Python uses Pydantic v2; TS uses Zod (`zod ^4.6.7`) |
| **Multimodal `content_blocks`** | Full: `getattr(msg, "content_blocks", [])` | Full: `msg.contentBlocks` / `content` array | Normalize `str \| list` when reading `msg.content` directly |
| **Fake Chat (Text)** | Full: `FakeListChatModel` | Full: `FakeListChatModel` (`@langchain/core/utils/testing`) | Identical behavior for list-based string responses |
| **Fake Chat (Tool Calls)** | Full: `GenericFakeChatModel(messages=iter([...]))` | Partial: no `GenericFakeChatModel` | In TS, subclass `BaseChatModel` or use `FakeChatModel` returning `AIMessage` with `tool_calls` |
| **Fake Embeddings** | Partial: `DeterministicFakeEmbedding` needs `numpy` | Full: `SyntheticEmbeddings` (zero extra deps) | In Python without `numpy`, use `HashFakeEmbeddings` ([04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md)) |
| **LangGraph Checkpointers** | Full: `InMemorySaver`, Postgres, Redis | Full: `MemorySaver`, Postgres, Redis | Note naming: `InMemorySaver` (Py) vs `MemorySaver` (TS) |
| **Human-in-the-Loop** | Full: `interrupt()` + `Command(resume=...)` | Full: `interrupt()` + `new Command({ resume: ... })` | Requires a checkpointer and `thread_id` in `configurable` |
| **MCP Adapters** | Full: `langchain-mcp-adapters` (`v0.3.x+`) | Full: `@langchain/mcp-adapters` (`v2.0.1+`) | TS v2 defaults to `{server}_{tool}` prefix and maps elicitation to LangGraph interrupts |
| **Legacy Bridge** | `langchain-classic` package | Deprecated exports in main packages | Never use `langchain-classic` / `LLMChain` / `ConversationBufferMemory` in new code |

---

## 2. Key Structural Differences
1. **Sync vs Async:** Python `Runnable`s expose both `.invoke()` (sync) and `.ainvoke()` (async); TypeScript `Runnable`s are **async-only** (`.invoke()`, `.stream()`, `.batch()` all return `Promise`s or `AsyncIterable`s).
2. **Pipe Syntax:** Python supports `a | b | c` via `__or__`; TypeScript uses `a.pipe(b).pipe(c)` or `RunnableSequence.from([a, b, c])`.
3. **Schema Validation:** Python standardizes on **Pydantic v2** (`BaseModel`); TypeScript standardizes on **Zod** (`z.object(...)`).

---

## 3. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Calling `.invoke()` synchronously in TS | TypeScript | Receiving an unresolved `[object Promise]` | Always `await model.invoke(...)` in TS |
| Looking for `InMemorySaver` in TS | TypeScript | Import error from `@langchain/langgraph` | Import `MemorySaver` in TypeScript (`InMemorySaver` in Python) |
| Using `|` pipe operator in TS | TypeScript | Bitwise OR `number` coercion error | Use `.pipe(...)` or `RunnableSequence.from([...])` |
| Expecting `GenericFakeChatModel` in `@langchain/core/utils/testing` | TypeScript | Missing export error | Subclass `BaseChatModel` or use `FakeListChatModel` behind `ChatProvider` |

---

## 4. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Docs & Migration](https://docs.langchain.com/)

---

**Navigation:** [Prev: Environment & Secrets](./05-environment-and-secrets.md) | [Module Index](./README.md) | [Next Module: 01-core-runnables](../01-core-runnables/README.md)
