# Testing with Fakes (Dual-Language Framework Note)

> Decoupling application code from live LLM vendors via `ChatProvider` (`Protocol` / `interface`) and testing both single-turn completions and multi-turn tool-calling flows offline.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core 1.9.4`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/core ^1.5.4`, Node `v24.11.1` |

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
- **What It Is:** Dependency injection of `BaseChatModel` behind a `ChatProvider` port so tests supply `FakeListChatModel` (for text responses) or scripted `AIMessage` turns (for tool calls) instead of live vendor SDKs.
- **Why It Exists:** Live LLM calls are slow, non-deterministic, rate-limited, and require secrets. Testing against `BaseChatModel` fakes verifies message assembly, tool-call dispatch, and `ToolMessage` round-trips deterministically.
- **Setup Reference:** Canonical `ChatProvider` and `EmbeddingProvider` definitions live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Test as Unit / Integration Test
    participant App as App Function (takes ChatProvider)
    participant Fake as FakeListChatModel / ScriptedTurns

    Test->>App: inject FakeChatProvider / ScriptedToolProvider
    App->>Fake: invoke([HumanMessage])
    Fake-->>App: AIMessage(tool_calls=[lookup_invoice])
    App->>Fake: invoke([..., ToolMessage])
    Fake-->>App: AIMessage("Invoice INV-7 is paid.")
    App-->>Test: assert toolsCalled & finalAnswer
```

---

## 3. Python Implementation
> **Setup:** Uses `ChatProvider`, `FakeListChatModel`, and `GenericFakeChatModel` from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from typing import Protocol
from langchain_core.language_models.chat_models import BaseChatModel
from langchain_core.language_models.fake_chat_models import FakeListChatModel, GenericFakeChatModel
from langchain_core.messages import AIMessage, HumanMessage, ToolMessage


class ChatProvider(Protocol):
    def get_chat_model(self) -> BaseChatModel: ...


class FakeChatProvider:
    def __init__(self, responses: list[str]) -> None:
        self._responses = responses

    def get_chat_model(self) -> BaseChatModel:
        return FakeListChatModel(responses=self._responses)


class ScriptedToolProvider:
    def __init__(self, turns: list[AIMessage]) -> None:
        self._turns = turns

    def get_chat_model(self) -> BaseChatModel:
        return GenericFakeChatModel(messages=iter(self._turns))


def summarize_ticket(provider: ChatProvider, text: str) -> str:
    model = provider.get_chat_model()
    return str(model.invoke([HumanMessage(content=text)]).content)


def run_two_turn_tool_flow(provider: ChatProvider, query: str) -> tuple[list[str], str]:
    model = provider.get_chat_model()
    turn1 = model.invoke([HumanMessage(content=query)])
    called = [tc["name"] for tc in getattr(turn1, "tool_calls", [])]
    turn2 = model.invoke([
        HumanMessage(content=query),
        turn1,
        ToolMessage(content='{"status":"paid"}', tool_call_id="call_1"),
    ])
    return called, str(turn2.content)


summary = summarize_ticket(FakeChatProvider(["Summary: duplicate charge."]), "Help!")
print("FakeChatProvider summary:", summary)

turns = [
    AIMessage(content="", tool_calls=[{"name": "lookup_invoice", "args": {"id": "INV-7"}, "id": "call_1"}]),
    AIMessage(content="Invoice INV-7 is paid."),
]
tools_called, final_answer = run_two_turn_tool_flow(ScriptedToolProvider(turns), "Check INV-7")
print("Tools called:", tools_called)
print("Final answer:", final_answer)
```

**Observed Output (Python, scratch-verified):**
```text
FakeChatProvider summary: Summary: duplicate charge.
Tools called: ['lookup_invoice']
Final answer: Invoice INV-7 is paid.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `ChatProvider` and `FakeListChatModel` from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import type { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { AIMessage, HumanMessage, ToolMessage } from "@langchain/core/messages";
import { FakeListChatModel } from "@langchain/core/utils/testing";

export interface ChatProvider {
  getChatModel(): BaseChatModel;
}

class FakeChatProvider implements ChatProvider {
  private readonly responses: string[];
  constructor(responses: string[]) {
    this.responses = responses;
  }
  getChatModel(): BaseChatModel {
    return new FakeListChatModel({ responses: this.responses });
  }
}

class ScriptedToolChatModel extends FakeListChatModel {
  private readonly scriptedTurns: AIMessage[];
  private idx = 0;

  constructor(turns: AIMessage[]) {
    super({ responses: ["unused"] });
    this.scriptedTurns = turns;
  }

  override async _generate(): Promise<{ generations: Array<{ text: string; message: AIMessage }> }> {
    const msg = this.scriptedTurns[this.idx] ?? new AIMessage("done");
    this.idx += 1;
    return { generations: [{ text: String(msg.content), message: msg }] };
  }
}

class ScriptedToolProvider implements ChatProvider {
  private readonly turns: AIMessage[];
  constructor(turns: AIMessage[]) {
    this.turns = turns;
  }
  getChatModel(): BaseChatModel {
    return new ScriptedToolChatModel(this.turns);
  }
}

async function summarizeTicket(provider: ChatProvider, text: string): Promise<string> {
  const res = await provider.getChatModel().invoke([new HumanMessage(text)]);
  return String(res.content);
}

async function runTwoTurnToolFlow(
  provider: ChatProvider,
  query: string
): Promise<{ toolsCalled: string[]; finalAnswer: string }> {
  const model = provider.getChatModel();
  const turn1 = (await model.invoke([new HumanMessage(query)])) as AIMessage;
  const toolsCalled = (turn1.tool_calls ?? []).map((tc) => tc.name);
  const turn2 = await model.invoke([
    new HumanMessage(query),
    turn1,
    new ToolMessage({ content: '{"status":"paid"}', tool_call_id: "call_1" }),
  ]);
  return { toolsCalled, finalAnswer: String(turn2.content) };
}

async function main(): Promise<void> {
  const summary = await summarizeTicket(new FakeChatProvider(["Summary: duplicate charge."]), "Help!");
  console.log("FakeChatProvider summary:", summary);

  const turns = [
    new AIMessage({
      content: "",
      tool_calls: [{ name: "lookup_invoice", args: { id: "INV-7" }, id: "call_1" }],
    }),
    new AIMessage("Invoice INV-7 is paid."),
  ];
  const { toolsCalled, finalAnswer } = await runTwoTurnToolFlow(new ScriptedToolProvider(turns), "Check INV-7");
  console.log("Tools called:", JSON.stringify(toolsCalled));
  console.log("Final answer:", final_answerOrString(finalAnswer));
}

function final_answerOrString(v: string): string { return v; }
main();
```

**Observed Output (TypeScript, scratch-verified):**
```text
FakeChatProvider summary: Summary: duplicate charge.
Tools called: ["lookup_invoice"]
Final answer: Invoice INV-7 is paid.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Fake Model Imports** | `langchain_core.language_models.fake_chat_models` | `@langchain/core/utils/testing` | Different subpaths for `FakeListChatModel`. |
| **Scripted `AIMessage` Turns** | Built-in `GenericFakeChatModel(messages=iter(...))` | Subclass `FakeListChatModel._generate()` to return `AIMessage` with `tool_calls` | TS `FakeListChatModel` only accepts `string[]`, so tool-call tests need a 10-line `_generate` override. |
| **Node 24 Native TS** | N/A | Avoid `constructor(private x: T)` parameter properties | Node's strip-only TS mode rejects parameter properties; declare fields explicitly. |
| **Feature Parity** | Full | Full (with `_generate` helper) | Both test single-turn, streaming, and multi-turn tool calls offline. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Every service function accepts `ChatProvider` (`Protocol` / `interface`), never a concrete vendor class. Swapping `FakeChatProvider` for a live `MODEL_NAME` provider requires zero changes to application code.
- **Caching & Queues:** Combine `FakeChatProvider` with `InMemoryLlmCache` ([`03-cost-latency-and-caching-with-redis.md`](./03-cost-latency-and-caching-with-redis.md)) and `InMemoryJobQueue` ([`04-background-jobs-with-redis-queues.md`](./04-background-jobs-with-redis-queues.md)) so your entire production stack runs in-process during tests.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Reusing exhausted `GenericFakeChatModel` iterator across tests | Python | `StopIteration` on second test | Construct a fresh `GenericFakeChatModel` per test case. |
| Using `FakeListChatModel` when testing `tool_calls` | Both | `tool_calls` list is always empty | Use `GenericFakeChatModel` (Python) or `_generate` override returning `AIMessage` (TS). |
| Using TS parameter properties with Node 24 `.mts` | TypeScript | `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX` | Declare class fields explicitly instead of `constructor(private ...)`. |
| Mocking `requests` / `fetch` instead of `ChatProvider` | Both | Tests break on internal SDK HTTP refactors | Mock at the `ChatProvider` / `BaseChatModel` boundary. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Writing unit tests, integration tests for tool loops, and CI regression suites.
- **Avoid / Simplify When:** Benchmarking real-world model accuracy or latency (use live staging runs with LangSmith datasets).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why inject a `ChatProvider` interface instead of monkeypatching `ChatOpenAI.invoke`?</summary>

- **Concise Answer:** Injecting `ChatProvider` makes dependencies explicit, type-checked, and resilient to internal SDK refactors.
- **Go Deeper:** Monkeypatching private methods couples tests to implementation details and can leak state across parallel test workers.
- **Common Trap:** Creating a `ChatProvider` wrapper that still instantiates a live vendor client in `__init__` when no API key is present.
</details>

<details>
<summary>2. [Intermediate] How do you test a multi-turn tool-calling agent offline without calling an LLM?</summary>

- **Concise Answer:** Script a sequence of `AIMessage` objects where turn 1 contains `tool_calls`, execute your real tool locally, feed the `ToolMessage` back, and have turn 2 return the final `AIMessage`.
- **Go Deeper:** This exercises tool argument validation, error handling, and `tool_call_id` matching end-to-end.
- **Common Trap:** Forgetting to match `ToolMessage.tool_call_id` with `AIMessage.tool_calls[0]["id"]`.
</details>

<details>
<summary>3. [Advanced] What can fake-model tests NOT catch, and how do you cover that gap?</summary>

- **Concise Answer:** Fakes cannot catch model-side instruction drift, hallucinated tool arguments, or real token/rate-limit behavior.
- **Go Deeper:** Cover those with nightly live-model evaluations against a versioned LangSmith dataset plus strict Pydantic/Zod validation at runtime.
- **Common Trap:** Assuming 100% fake-test pass rate guarantees production accuracy.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)

---

**Navigation:** [Prev: 01 Offline Evals & Regression Tests](./01-offline-evals-and-regression-tests.md) | [Module Index](./README.md) | [Next: 03 Cost, Latency & Caching with Redis](./03-cost-latency-and-caching-with-redis.md)
