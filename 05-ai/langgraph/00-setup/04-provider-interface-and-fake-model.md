# Provider Interface & Fake Models for LangGraph (Dual-Language Framework Note)

> Graph-ready `ChatProvider` boundary (`Protocol` in Python, `interface` in TypeScript) with deterministic `FakeChatProvider` stubs wired into `StateGraph` for offline, zero-API-key testing.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Beginner |
| **Prerequisites** | [02-setup-python.md](./02-setup-python.md), [03-setup-typescript.md](./03-setup-typescript.md), [LangChain Provider Interface](../../langchain/00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 12–15 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph 1.3.3`, `langchain-core 1.9.4`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, `@langchain/core ^1.5.4`, Node `v24.11.1` |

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
- **What It Is:** Reuses the `ChatProvider` / `EmbeddingProvider` port-and-adapter pattern from [`../../langchain/00-setup/04-provider-interface-and-fake-model.md`](../../langchain/00-setup/04-provider-interface-and-fake-model.md) and injects it into `build_chat_graph(provider)` / `buildChatGraph(provider)` so graph nodes never import vendor SDKs directly.
- **Why It Exists:** LangGraph workflows often involve cycles, conditional branches, and `interrupt()` gates. Testing those state transitions with live LLM APIs is slow, costly, and flaky. Injecting `FakeChatProvider` makes every graph topology test deterministic and instant.
- **Setup Reference:** Full `EmbeddingProvider`, `GenericFakeProvider`, and `MODEL_NAME` live-adapter factories are defined in [`../../langchain/00-setup/04-provider-interface-and-fake-model.md`](../../langchain/00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Test as Test / App Entrypoint
    participant Builder as build_chat_graph(provider)
    participant Port as ChatProvider
    participant Node as StateGraph Node ("model")
    participant Fake as FakeListChatModel / Live Model

    Test->>Builder: Pass FakeChatProvider (or LiveChatProvider via MODEL_NAME)
    Builder->>Port: get_chat_model() / getChatModel()
    Port-->>Builder: BaseChatModel instance
    Test->>Node: graph.invoke({ messages: [HumanMessage] })
    Node->>Fake: invoke(state.messages)
    Fake-->>Node: AIMessage
    Node-->>Test: Updated graph state
```

---

## 3. Python Implementation
> **Setup:** Uses the workspace in [02-setup-python.md](./02-setup-python.md).

```python
from __future__ import annotations

import operator
from typing import Annotated, Protocol, TypedDict

from langchain_core.language_models.chat_models import BaseChatModel
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import BaseMessage, HumanMessage
from langgraph.graph import END, START, StateGraph


class ChatProvider(Protocol):
    def get_chat_model(self) -> BaseChatModel: ...


class FakeChatProvider:
    def __init__(self, responses: list[str] | None = None) -> None:
        self._responses = responses or ["[fake] Approved: proceed with deployment."]

    def get_chat_model(self) -> BaseChatModel:
        return FakeListChatModel(responses=self._responses)


class AgentState(TypedDict):
    messages: Annotated[list[BaseMessage], operator.add]


def build_chat_graph(provider: ChatProvider):
    model = provider.get_chat_model()

    def call_model(state: AgentState) -> dict[str, list[BaseMessage]]:
        reply = model.invoke(state["messages"])
        return {"messages": [reply]}

    builder = StateGraph(AgentState)
    builder.add_node("model", call_model)
    builder.add_edge(START, "model")
    builder.add_edge("model", END)
    return builder.compile()


if __name__ == "__main__":
    graph = build_chat_graph(FakeChatProvider())
    result = graph.invoke({"messages": [HumanMessage(content="Ready to deploy?")]})
    for msg in result["messages"]:
        print(f"{msg.type}: {msg.content}")
```

**Observed Output (Python, scratch-verified):**
```text
human: Ready to deploy?
ai: [fake] Approved: proceed with deployment.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the workspace in [03-setup-typescript.md](./03-setup-typescript.md).

```typescript
import { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { FakeListChatModel } from "@langchain/core/utils/testing";
import { BaseMessage, HumanMessage } from "@langchain/core/messages";
import { Annotation, END, START, StateGraph } from "@langchain/langgraph";

export interface ChatProvider {
  getChatModel(): BaseChatModel;
}

export class FakeChatProvider implements ChatProvider {
  private readonly responses: string[];

  constructor(responses?: string[]) {
    this.responses = responses ?? ["[fake] Approved: proceed with deployment."];
  }

  getChatModel(): BaseChatModel {
    return new FakeListChatModel({ responses: this.responses });
  }
}

const AgentState = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: (curr, next) => curr.concat(next),
    default: () => [],
  }),
});

function buildChatGraph(provider: ChatProvider) {
  const model = provider.getChatModel();

  const callModel = async (state: typeof AgentState.State) => {
    const reply = await model.invoke(state.messages);
    return { messages: [reply] };
  };

  return new StateGraph(AgentState)
    .addNode("model", callModel)
    .addEdge(START, "model")
    .addEdge("model", END)
    .compile();
}

const graph = buildChatGraph(new FakeChatProvider());
const result = await graph.invoke({
  messages: [new HumanMessage("Ready to deploy?")],
});

for (const msg of result.messages) {
  console.log(`${msg.getType()}: ${msg.content}`);
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
human: Ready to deploy?
ai: [fake] Approved: proceed with deployment.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Fake Model Import** | `langchain_core.language_models.fake_chat_models.FakeListChatModel` | `@langchain/core/utils/testing` `FakeListChatModel` | Different module path for the same fake model |
| **Message Type Accessor** | `msg.type` (property) | `msg.getType()` (method) | Calling `msg.type` in TS is deprecated/inconsistent; use `getType()` |
| **Provider Boundary** | `Protocol` (structural typing) | `interface` (structural typing) | Both allow zero-inheritance swapping |
| **Feature Parity** | Full | Full | Identical graph-injection pattern |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Because `build_chat_graph(provider)` accepts `ChatProvider` rather than instantiating a concrete model inside the node, swapping `FakeChatProvider` for a live `MODEL_NAME`-backed provider requires zero changes to graph topology or node logic.
- **Caching & Queues:** Combine `FakeChatProvider` in CI with `CachePolicy` on deterministic graph nodes in staging/production, and offload evaluation runs to Redis-backed queues.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Putting `ChatProvider` inside `AgentState` | Both | Msgpack/JSON checkpoint serialization error | Inject `ChatProvider` via graph builder closure or `RunnableConfig` (`configurable`), never in state |
| Hard-coding model IDs inside nodes | Both | Tests require live API keys and hit rate limits | Always read `MODEL_NAME` in the live `ChatProvider` adapter; pass `FakeChatProvider` in tests |
| Exhausting `FakeListChatModel` in cyclic graphs | Both | `IndexError` / empty response after N loop iterations | Provide enough responses for all expected supersteps or set `recursion_limit` |
| Using `FakeListChatModel` when tool calls are needed | Python | `FakeListChatModel` only emits plain text `AIMessage`s | Use `GenericFakeChatModel` (see LangChain `04-provider-interface-and-fake-model.md`) for tool-call `AIMessage`s |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Building any `StateGraph` or `@entrypoint` workflow that should be unit-tested offline in `pytest` / `vitest` and deployed with swappable LLM providers.
- **Avoid / Simplify When:** Writing a one-off throwaway script (though even there, `FakeChatProvider` keeps examples runnable without keys).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should `ChatProvider` be injected into `build_chat_graph` instead of stored in `StateGraph` state?</summary>

- **Concise Answer:** Graph state must be JSON/msgpack-serializable so checkpointers can snapshot it across supersteps and `interrupt()` boundaries. Model clients and `ChatProvider` instances hold HTTP pools and credentials that cannot be serialized.
- **Go Deeper:** Injecting the provider at compile time (closure) or passing a key/selector in `config["configurable"]` keeps state pure data.
- **Common Trap:** Storing an instantiated `BaseChatModel` inside `AgentState` and crashing as soon as `SqliteSaver` or `PostgresSaver` is attached.
</details>

<details>
<summary>2. [Intermediate] How do you test a cyclic tool-calling graph offline when `FakeListChatModel` only returns text?</summary>

- **Concise Answer:** Return `AIMessage` objects with `tool_calls` populated via `GenericFakeChatModel` (Python) or a custom `BaseChatModel` stub (TypeScript) behind the same `ChatProvider` interface.
- **Go Deeper:** Because nodes only depend on `BaseChatModel`, you can script exact multi-turn sequences: Turn 1 returns `tool_calls`, Turn 2 returns the final answer.
- **Common Trap:** Skipping unit tests for conditional routing edges because "LLMs are non-deterministic."
</details>

<details>
<summary>3. [Advanced] How does `FakeChatProvider` help catch `interrupt()` re-execution bugs?</summary>

- **Concise Answer:** By supplying a deterministic sequence of responses and counting invocations on the fake provider, tests can prove whether a node re-executed from its start on `Command(resume=...)` and verify that side effects before `interrupt()` were properly wrapped in `@task` / `task`.
- **Go Deeper:** Deterministic fakes turn subtle checkpoint/replay edge cases into fast, repeatable `pytest` and `vitest` assertions.
- **Common Trap:** Testing `interrupt()` only manually in a notebook without automated replay assertions.
</details>

---

## 10. Further Reading
- [LangChain Provider Interface & Fake Models (Full Reference)](../../langchain/00-setup/04-provider-interface-and-fake-model.md)
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)

---

**Navigation:** [Prev: 03 TypeScript Setup](./03-setup-typescript.md) | [Module Index](./README.md) | [Next: 05 Dev Tooling & Visualisation](./05-dev-tooling-and-visualisation.md)
