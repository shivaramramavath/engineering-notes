# LangChain v1 API Cheatsheet (Dual-Language Framework Note)

> Side-by-side Python (`langchain 1.6.0`, `langchain-core 1.9.4`) and TypeScript (`langchain ^1.6.11`, `@langchain/core ^1.5.4`) quick reference for messages, prompts, structured output, tool binding, `create_agent`/`createAgent`, middleware, and checkpointers.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain`, `langchain-core` / `@langchain/core`, `langgraph` / `@langchain/langgraph`) |
| **Level** | All Levels (Quick Reference) |
| **Prerequisites** | [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 10–15 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain 1.6.0`, `langchain-core 1.9.4`, `langgraph 1.3.3`, `pydantic 2.14.4`, Python `3.14.0` |
| **TypeScript Baseline** | `langchain ^1.6.11`, `@langchain/core ^1.5.4`, `@langchain/langgraph ^1.8.0`, `zod ^4.6.7`, Node `v24.11.1` |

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
- **What It Is:** A single-page API lookup mapping LangChain v1's core building blocks—messages, prompts, `Runnable` pipes, structured outputs, tools, `create_agent`/`createAgent`, middleware, and LangGraph checkpointers—between Python and TypeScript.
- **Why It Exists:** LangChain v1 unified agent construction around `create_agent`/`createAgent` and moved persistence to LangGraph checkpointers, while keeping `langchain-core` / `@langchain/core` `Runnable` primitives as the composition backbone.
- **Setup Reference:** Environment variables (`MODEL_NAME`), `ChatProvider` interfaces, and offline fake models live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

### Side-by-Side API Quick Reference

| Capability | Python (`langchain 1.6.0`, `langchain-core 1.9.4`) | TypeScript (`langchain ^1.6.11`, `@langchain/core ^1.5.4`) |
| :--- | :--- | :--- |
| **Messages** | `from langchain_core.messages import SystemMessage, HumanMessage, AIMessage` | `import { SystemMessage, HumanMessage, AIMessage } from "@langchain/core/messages";` |
| **Content Blocks** | `getattr(msg, "content_blocks", [])` | `msg.contentBlocks` |
| **Prompts** | `ChatPromptTemplate.from_messages([("system", "..."), MessagesPlaceholder("history"), ("human", "{q}")])` | `ChatPromptTemplate.fromMessages([["system", "..."], new MessagesPlaceholder("history"), ["human", "{q}"]])` |
| **Pipe / Compose** | `chain = prompt \| model` | `const chain = prompt.pipe(model);` |
| **Structured Output** | `model.with_structured_output(MyPydanticModel)` | `model.withStructuredOutput(myZodSchema)` |
| **Define Tool** | `@tool` (`from langchain_core.tools import tool`) | `tool(fn, { name, description, schema })` (`@langchain/core/tools`) |
| **Bind Tools** | `model.bind_tools([my_tool])` | `model.bindTools([myTool])` |
| **Create Agent** | `from langchain.agents import create_agent` | `import { createAgent } from "langchain";` |
| **Middleware** | `from langchain.agents.middleware import AgentMiddleware, SummarizationMiddleware, HumanInTheLoopMiddleware` | `import { createMiddleware, summarizationMiddleware, humanInTheLoopMiddleware } from "langchain";` |
| **Checkpointer** | `from langgraph.checkpoint.memory import InMemorySaver` | `import { MemorySaver } from "@langchain/langgraph";` |
| **Thread Config** | `{"configurable": {"thread_id": "t1"}}` | `{ configurable: { thread_id: "t1" } }` |

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Input["Prompt + MessagesPlaceholder"] -->|"invoke / stream"| Runnable["Runnable Pipe (prompt -> model)"]
    Runnable -->|"with_structured_output / bind_tools"| Model["ChatProvider.get_chat_model()"]
    Agent["create_agent / createAgent"] -->|"before_model / after_model"| MW["Middleware Stack"]
    MW --> Model
    Agent <-->|"thread_id state"| CP["LangGraph Checkpointer (InMemorySaver / Postgres)"]
```

---

## 3. Python Implementation
> **Setup:** Imports shared `ChatProvider` / fake model patterns from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from pydantic import BaseModel
from langchain_core.messages import AIMessage, HumanMessage
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.tools import tool
from langchain_core.language_models.fake_chat_models import (
    FakeListChatModel,
    GenericFakeChatModel,
)
from langchain.agents import create_agent
from langchain.agents.middleware import AgentMiddleware
from langgraph.checkpoint.memory import InMemorySaver


class Answer(BaseModel):
    summary: str
    score: int


@tool
def add(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b


class ToolAwareFakeModel(GenericFakeChatModel):
    def bind_tools(self, tools, **kwargs):  # type: ignore[override]
        return self


# 1. Messages & content_blocks
msg = HumanMessage(content="hi")
print("content_blocks:", getattr(msg, "content_blocks", []))

# 2. Prompt + Runnable pipe
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are concise."),
    MessagesPlaceholder("history"),
    ("human", "{question}"),
])
chain = prompt | FakeListChatModel(responses=["42"])
res = chain.invoke({"history": [], "question": "What is the answer?"})
print("chain.invoke:", res.content)

# 3. create_agent + middleware + checkpointer
agent = create_agent(
    model=ToolAwareFakeModel(messages=iter([AIMessage(content="Agent ready.")])),
    tools=[add],
    middleware=[AgentMiddleware()],
    checkpointer=InMemorySaver(),
)
out = agent.invoke(
    {"messages": [HumanMessage(content="ping")]},
    config={"configurable": {"thread_id": "t1"}},
)
print("create_agent:", out["messages"][-1].content)
```

> **Note:** On a real `ChatProvider` model from `MODEL_NAME`, call `model.with_structured_output(Answer)` for Pydantic v2 schema enforcement and `model.bind_tools([add])` for native tool calling.

**Observed Output (Python, scratch-verified):**
```text
content_blocks: [{'type': 'text', 'text': 'hi'}]
chain.invoke: 42
create_agent: Agent ready.
```

---

## 4. TypeScript Implementation
> **Setup:** Imports shared `ChatProvider` / fake model patterns from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { z } from "zod";
import { HumanMessage } from "@langchain/core/messages";
import {
  ChatPromptTemplate,
  MessagesPlaceholder,
} from "@langchain/core/prompts";
import { tool } from "@langchain/core/tools";
import { FakeListChatModel } from "@langchain/core/utils/testing";
import { createAgent, createMiddleware } from "langchain";
import { MemorySaver } from "@langchain/langgraph";

const AnswerSchema = z.object({
  summary: z.string(),
  score: z.number(),
});

const add = tool(async ({ a, b }) => String(a + b), {
  name: "add",
  description: "Add two numbers.",
  schema: z.object({ a: z.number(), b: z.number() }),
});

class ToolAwareFakeModel extends FakeListChatModel {
  override bindTools(_tools: unknown[]) {
    return this;
  }
}

async function main() {
  // 1. Messages & contentBlocks
  const msg = new HumanMessage("hi");
  console.log("contentBlocks:", JSON.stringify(msg.contentBlocks));

  // 2. Prompt + Runnable pipe
  const prompt = ChatPromptTemplate.fromMessages([
    ["system", "You are concise."],
    new MessagesPlaceholder("history"),
    ["human", "{question}"],
  ]);
  const chain = prompt.pipe(new FakeListChatModel({ responses: ["42"] }));
  const res = await chain.invoke({
    history: [],
    question: "What is the answer?",
  });
  console.log("chain.invoke:", res.content);

  // 3. createAgent + middleware + checkpointer
  const logMiddleware = createMiddleware({
    name: "LogMiddleware",
    beforeModel: (state) => state,
  });

  const agent = createAgent({
    model: new ToolAwareFakeModel({ responses: ["Agent ready."] }),
    tools: [add],
    middleware: [logMiddleware],
    checkpointer: new MemorySaver(),
  });

  const out = await agent.invoke(
    { messages: [new HumanMessage("ping")] },
    { configurable: { thread_id: "t1" } }
  );
  const last = out.messages[out.messages.length - 1];
  console.log("createAgent:", last?.content);
}

main().catch(console.error);
```

> **Note:** On a real `ChatProvider` model from `MODEL_NAME`, call `model.withStructuredOutput(AnswerSchema)` for Zod schema enforcement and `model.bindTools([add])` for native tool calling.

**Observed Output (TypeScript, scratch-verified on Node `v24.11.1`):**
```text
contentBlocks: [{"type":"text","text":"hi"}]
chain.invoke: 42
createAgent: Agent ready.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Composition Syntax** | Pipe operator `prompt \| model` | Method chaining `prompt.pipe(model)` | JavaScript lacks operator overloading; `.pipe()` is required |
| **Schema / Validation** | `pydantic.BaseModel` (v2) | `zod` (`z.object(...)`) | Both serialize to JSON Schema for `with_structured_output` / `withStructuredOutput` |
| **Checkpointer Class** | `InMemorySaver` (`langgraph.checkpoint.memory`) | `MemorySaver` (`@langchain/langgraph`) | Different class names for the same in-memory dev checkpointer |
| **Middleware Authoring** | Subclass `AgentMiddleware` | Call `createMiddleware({ name, ... })` | Both expose `beforeModel`/`before_model`, `afterModel`/`after_model`, `wrapToolCall`/`wrap_tool_call` |
| **Feature Parity** | Full | Full | Core v1 APIs (`create_agent`/`createAgent`, `content_blocks`/`contentBlocks`, middleware) match closely |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep model construction behind `ChatProvider` (`Protocol` in Python, `interface` in TypeScript) from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) so `create_agent` / `createAgent` can run against `FakeListChatModel` in CI and a live provider (`MODEL_NAME`) in production.
- **Caching & Queues:** Place Redis response/embedding caches behind the `ChatProvider` / `EmbeddingProvider` adapter boundary, and offload async post-processing (evaluations, trace exports, document ingestion) to Redis-backed queues rather than blocking the agent loop.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Passing `GenericFakeChatModel` / `FakeListChatModel` directly to `create_agent` with tools | Both | `NotImplementedError` or missing `bindTools` error when agent binds tools | Subclass the fake model to implement `bind_tools` / `bindTools` returning `self` / `this` |
| Mixing `InMemorySaver` and `MemorySaver` imports | Both | `ImportError` in Python or missing export in TS | Python uses `InMemorySaver` (`langgraph.checkpoint.memory`); TS uses `MemorySaver` (`@langchain/langgraph`) |
| Calling `agent.invoke` with a checkpointer but no `thread_id` | Both | `ValueError` / runtime error requiring `configurable.thread_id` | Always pass `{"configurable": {"thread_id": "..."}}` when `checkpointer` is set |
| Reading only `msg.content` for multimodal replies | Both | Raw provider-specific dicts/arrays instead of normalized blocks | Read `getattr(msg, "content_blocks", [])` (Py) or `msg.contentBlocks` (TS) |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** You need a quick syntax check across Python and TypeScript for LangChain v1 primitives, agent wiring, or checkpointer configuration.
- **Avoid / Simplify When:** A single-turn prompt with no tools, memory, or middleware is sufficient—prefer a direct `ChatProvider` `.invoke()` call over `create_agent` / `createAgent`.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why did LangChain v1 replace `AgentExecutor` with `create_agent` / `createAgent`?</summary>

- **Concise Answer:** `create_agent` / `createAgent` builds on LangGraph's stateful graph runtime, giving native checkpointer persistence, streaming, and human-in-the-loop interrupts out of the box.
- **Go Deeper:** Instead of ad-hoc callback hooks, `create_agent` accepts a composable `middleware` list (`before_model`, `after_model`, `wrap_tool_call`) to intercept model requests and tool execution cleanly.
- **Common Trap:** Importing `langgraph.prebuilt.create_react_agent` or `AgentExecutor` in new v1 code instead of `langchain.agents.create_agent` / `createAgent`.
</details>

<details>
<summary>2. [Intermediate] How do you test a `create_agent` / `createAgent` workflow offline without calling a live LLM?</summary>

- **Concise Answer:** Inject a fake chat model (`GenericFakeChatModel` / `FakeListChatModel`) through your `ChatProvider` interface, overriding `bind_tools` / `bindTools` to return `self` / `this` when tools are attached.
- **Go Deeper:** Pair it with `InMemorySaver` (Python) or `MemorySaver` (TypeScript) to verify multi-turn `thread_id` state transitions deterministically in CI.
- **Common Trap:** Forgetting `bind_tools` / `bindTools` on the fake model, which raises `NotImplementedError` inside the agent's model node.
</details>

<details>
<summary>3. [Advanced] How does `content_blocks` / `contentBlocks` improve portability across providers?</summary>

- **Concise Answer:** It normalizes heterogeneous provider payloads (text, tool calls, reasoning, multimodal parts) into a consistent typed list of blocks across models.
- **Go Deeper:** Application code can inspect `content_blocks` / `contentBlocks` without writing provider-specific parsers for Anthropic vs OpenAI vs Gemini message shapes.
- **Common Trap:** Assuming `msg.content` is always a plain `str` / `string` when multimodal or reasoning blocks are enabled.
</details>

---

## 10. Further Reading
- [Official Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [Official TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Migration & Middleware Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: 08-interview](../08-interview/README.md) | [Module Index](./README.md) | [Next: Streaming Events & Migration](./01-streaming-events-and-migration.md)
