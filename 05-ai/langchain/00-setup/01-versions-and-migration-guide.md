# Versions & Migration Guide (LangChain v1.x)

> How LangChain v1.x replaces legacy chains, `AgentExecutor`, and `ConversationBufferMemory` with `create_agent` / `createAgent`, `AgentMiddleware`, LCEL `Runnable`s, and LangGraph checkpointers.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain / LangGraph |
| **Level** | Beginner |
| **Prerequisites** | [00-langchain-ecosystem-map.md](./00-langchain-ecosystem-map.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain 1.6.0`, `langchain-core 1.9.4`, `langgraph 1.3.3` |
| **TypeScript Baseline** | `langchain ^1.6.11`, `@langchain/core ^1.5.4`, `@langchain/langgraph ^1.8.0` |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Legacy vs LangChain v1.x Migration Matrix](#2-legacy-vs-langchain-v1x-migration-matrix)
3. [Architecture Shift: `AgentExecutor` → `create_agent` + Middleware](#3-architecture-shift-agentexecutor--create_agent--middleware)
4. [LCEL `Runnable` Role Today](#4-lcel-runnable-role-today)
5. [Memory Deprecation & LangGraph Checkpointers](#5-memory-deprecation--langgraph-checkpointers)
6. [Messages & `content_blocks`](#6-messages--content_blocks)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [Interview Questions](#8-interview-questions)
9. [Further Reading](#9-further-reading)

---

## 1. Concept & Mental Model
- **What Changed in v1.x:** LangChain v1.x standardized agent execution on top of LangGraph, replaced ad-hoc chain classes with `Runnable` composition, and introduced structured middleware hooks for cross-cutting concerns (summarization, PII redaction, human-in-the-loop, tool error handling).
- **Why Legacy Patterns Were Retired:** `AgentExecutor`, `LLMChain`, and `ConversationBufferMemory` hid state mutations inside opaque Python/JS objects, making streaming, checkpointing, and human-in-the-loop pauses brittle.
- **`langchain-classic`:** In Python, deprecated v0.x/v0.3 monolithic abstractions (`LLMChain`, `RetrievalQA`, `ConversationalRetrievalChain`, `AgentExecutor`, `ConversationBufferMemory`) were moved to `langchain-classic` so legacy codebases can migrate incrementally without blocking v1.x upgrades.

---

## 2. Legacy vs LangChain v1.x Migration Matrix

| Legacy Pattern (Do NOT Use in New Code) | Current LangChain v1.x Pattern | Notes |
| :--- | :--- | :--- |
| `AgentExecutor` / `initialize_agent` | `create_agent` (Python) / `createAgent` (TS) | Built on LangGraph; supports checkpointers and middleware |
| `langgraph.prebuilt.create_react_agent` | `create_agent` (Python) / `createAgent` (TS) | Unified agent constructor in `langchain` package |
| `LLMChain` | `prompt \| model` (Python) / `prompt.pipe(model)` (TS) | `RunnableSequence` in `langchain-core` / `@langchain/core` |
| `RetrievalQA` / `ConversationalRetrievalChain` | `Runnable` RAG pipeline or `create_agent` with retriever tool | Explicit retrieval + prompt + structured output |
| `ConversationBufferMemory` / `ConversationSummaryMemory` | LangGraph checkpointer (`InMemorySaver` / `MemorySaver` / Postgres) + `thread_id` | Thread-scoped durable state; `SummarizationMiddleware` for long threads |
| Custom pre/post agent callbacks for mutation | `AgentMiddleware` (`before_model`, `modify_model_request`, `after_model`, `wrap_tool_call`) | Composable, typed middleware pipeline |

---

## 3. Architecture Shift: `AgentExecutor` → `create_agent` + Middleware

```mermaid
flowchart LR
    Input["User Input + thread_id"] --> CP_Load["Checkpointer Load State"]
    CP_Load --> MW_Before["Middleware: before_model / modify_model_request"]
    MW_Before --> Model["BaseChatModel (Swappable Provider)"]
    Model --> Decision{"Tool Calls?"}
    Decision -- Yes --> MW_Tool["Middleware: wrap_tool_call / HITL interrupt"]
    MW_Tool --> Tools["Execute Tools"]
    Tools --> MW_Before
    Decision -- No --> MW_After["Middleware: after_model"]
    MW_After --> CP_Save["Checkpointer Save State"]
    CP_Save --> Output["Final Response"]
```

- **Built-in Middleware:**
  - **Summarization:** `SummarizationMiddleware` (Python) / `summarizationMiddleware` (TS) trims or summarizes older messages when context grows.
  - **Human-in-the-Loop:** `HumanInTheLoopMiddleware` (Python) / `humanInTheLoopMiddleware` (TS) surfaces pauses as LangGraph `interrupt` + `Command(resume=...)`.
  - **PII & Errors:** `piiRedactionMiddleware`, `ToolErrorMiddleware` handle redaction and graceful tool failure recovery.

---

## 4. LCEL `Runnable` Role Today
- **Still Core:** `Runnable` primitives (`RunnableSequence`, `RunnableParallel`, `RunnableLambda`, `RunnablePassthrough`, `.with_retry()`, `.with_fallbacks()`) remain the foundation of `langchain-core` and `@langchain/core`.
- **Where LCEL Shines:** Deterministic, non-cyclic workflows (prompt formatting → chat model → structured output parser, or parallel retrieval).
- **Where Agents/Graphs Take Over:** Whenever execution requires conditional loops, multi-turn tool calling, or durable persistence, use `create_agent` / `createAgent` or `StateGraph` rather than nesting complex `RunnableBranch` trees.

---

## 5. Memory Deprecation & LangGraph Checkpointers
- **Why `ConversationBufferMemory` Failed:** In-memory Python/JS objects tied to a single process cannot survive restarts, horizontal scaling, or concurrent user threads.
- **v1.x Standard:** Pass a LangGraph checkpointer (`InMemorySaver` / `MemorySaver` for local dev, Postgres/Redis checkpointer for production) and pass `{"configurable": {"thread_id": "..."}}` at invocation time.
- **Long-Term / Cross-Thread Memory:** Use a LangGraph `Store` or external vector/Redis store keyed by `user_id` rather than cramming everything into one message buffer.

---

## 6. Messages & `content_blocks`
- Modern multimodal messages (`AIMessage`, `HumanMessage`) expose structured `content_blocks` (`getattr(msg, "content_blocks", [])` in Python) alongside `content` so text, reasoning blocks, tool calls, and image/audio parts can be inspected uniformly across providers.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Installing `langchain-classic` for new projects | Python | Pulls legacy `LLMChain`/`AgentExecutor` patterns into new code | Use `langchain-classic` only when migrating an existing v0.x codebase |
| Passing `memory=` kwarg to chains/agents | Both | `TypeError` or deprecation warnings in v1.x | Pass a LangGraph checkpointer and `thread_id` in `config.configurable` |
| Using `create_react_agent` from `langgraph.prebuilt` | Both | Deprecated in favor of unified `create_agent` / `createAgent` | Import `create_agent` from `langchain.agents` (Py) or `createAgent` from `"langchain"` (TS) |
| Assuming `msg.content` is always a `str` | Both | Multimodal or reasoning models return a list of content blocks | Read `content_blocks` or normalize `str \| list` safely |

---

## 8. Interview Questions

<details>
<summary>1. [Basic] Why were LLMChain and AgentExecutor deprecated in LangChain v1.x?</summary>

- **Concise Answer:** They coupled prompt formatting, model calls, and state management into opaque classes that didn't support native streaming, durable checkpointing, or clean middleware composition. LCEL `Runnable`s replaced `LLMChain`, and `create_agent` / `createAgent` on LangGraph replaced `AgentExecutor`.
- **Go Deeper:** `langchain-classic` exists in Python purely as a migration bridge.
- **Common Trap:** Saying LCEL itself was deprecated—`Runnable` composition in `langchain-core` is still actively supported for linear/parallel pipelines.
</details>

<details>
<summary>2. [Intermediate] How does state persistence work in LangChain v1.x without ConversationBufferMemory?</summary>

- **Concise Answer:** Agents run on LangGraph and accept a checkpointer (`InMemorySaver`/`MemorySaver` or Postgres). Each conversation is isolated by `thread_id` in `configurable`, and state is automatically loaded before and saved after each turn.
- **Go Deeper:** Checkpointers also enable `interrupt` + `Command(resume=...)` for human-in-the-loop approvals.
- **Common Trap:** Using `InMemorySaver` in a multi-worker production API—in-memory state is lost across processes and restarts.
</details>

<details>
<summary>3. [Advanced] What problem does AgentMiddleware solve compared to wrapping models manually?</summary>

- **Concise Answer:** `AgentMiddleware` provides lifecycle hooks (`before_model`, `modify_model_request`, `after_model`, `wrap_tool_call`) directly inside the agent loop, allowing cross-cutting concerns like PII redaction, summarization, and tool error handling to compose cleanly without modifying agent core logic.
- **Go Deeper:** Because middleware runs inside the compiled LangGraph loop, it interacts cleanly with checkpointers and interrupts.
- **Common Trap:** Trying to mutate messages inside a passive LangSmith/logging callback instead of using `modify_model_request` or `before_model`.
</details>

---

## 9. Further Reading
- [LangChain v1 Migration & Middleware](https://docs.langchain.com/)
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Ecosystem Map](./00-langchain-ecosystem-map.md) | [Module Index](./README.md) | [Next: Python Setup](./02-setup-python.md)
