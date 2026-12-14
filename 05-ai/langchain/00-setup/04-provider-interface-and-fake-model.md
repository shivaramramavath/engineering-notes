# Provider Interface & Fake Models (Dual-Language Framework Note)

> Swappable `ChatProvider` and `EmbeddingProvider` interfaces (`Protocol` in Python, `interface` in TypeScript) paired with verified offline fake models and embeddings for deterministic testing.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Beginner |
| **Prerequisites** | [02-setup-python.md](./02-setup-python.md), [03-setup-typescript.md](./03-setup-typescript.md) |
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
- **What It Is:** A tiny port-and-adapter boundary (`ChatProvider` and `EmbeddingProvider`) that decouples your application and tests from any specific LLM vendor SDK.
- **Why It Exists:** Importing `ChatOpenAI` or `ChatAnthropic` directly in chains, agents, and tests couples your codebase to live API keys, network latency, and non-deterministic outputs.
- **Setup Reference:** Environment, `pyproject.toml`, and `tsconfig.json` baselines live in [02-setup-python.md](./02-setup-python.md) and [03-setup-typescript.md](./03-setup-typescript.md). All later notes import this pattern.

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application / Agent
    participant Port as ChatProvider / EmbeddingProvider
    participant Fake as Fake Adapter (Tests / Offline)
    participant Live as Live Adapter (MODEL_NAME)

    App->>Port: get_chat_model() / getChatModel()
    alt Offline / CI Test
        Port-->>App: FakeListChatModel / GenericFakeChatModel
    else Production / Staging
        Port-->>App: Provider Adapter (from MODEL_NAME env)
    end
    App->>App: invoke() / stream() against BaseChatModel
```

---

## 3. Python Implementation
> **Setup:** Uses the workspace defined in [02-setup-python.md](./02-setup-python.md).

```python
from __future__ import annotations

import hashlib
from collections.abc import Sequence
from typing import Protocol

from langchain_core.embeddings import Embeddings
from langchain_core.language_models.chat_models import BaseChatModel
from langchain_core.language_models.fake_chat_models import (
    FakeListChatModel,
    GenericFakeChatModel,
)
from langchain_core.messages import AIMessage, BaseMessage, HumanMessage


class ChatProvider(Protocol):
    def get_chat_model(self) -> BaseChatModel: ...


class EmbeddingProvider(Protocol):
    def get_embeddings(self) -> Embeddings: ...


class FakeChatProvider:
    def __init__(self, responses: list[str] | None = None) -> None:
        self._responses = responses or ["[fake] Hello from ChatProvider!"]

    def get_chat_model(self) -> BaseChatModel:
        return FakeListChatModel(responses=self._responses)


class GenericFakeProvider:
    def __init__(self, messages: list[AIMessage]) -> None:
        self._messages = iter(messages)

    def get_chat_model(self) -> BaseChatModel:
        return GenericFakeChatModel(messages=self._messages)


class HashFakeEmbeddings(Embeddings):
    """Zero-dependency deterministic fake embeddings (no numpy required)."""

    def __init__(self, size: int = 4) -> None:
        self.size = size

    def embed_documents(self, texts: list[str]) -> list[list[float]]:
        return [self.embed_query(t) for t in texts]

    def embed_query(self, text: str) -> list[float]:
        digest = hashlib.sha256(text.encode("utf-8")).digest()
        return [round((digest[i % len(digest)] / 255.0) * 2 - 1, 4) for i in range(self.size)]


class FakeEmbeddingProvider:
    def __init__(self, size: int = 4) -> None:
        self._size = size

    def get_embeddings(self) -> Embeddings:
        return HashFakeEmbeddings(size=self._size)


def run_chat(provider: ChatProvider, prompt: str) -> BaseMessage:
    model = provider.get_chat_model()
    return model.invoke([HumanMessage(content=prompt)])


def run_embed(provider: EmbeddingProvider, texts: Sequence[str]) -> list[list[float]]:
    embedder = provider.get_embeddings()
    return embedder.embed_documents(list(texts))


if __name__ == "__main__":
    chat_reply = run_chat(FakeChatProvider(["Parity verified!"]), "Ping")
    print("FakeListChatModel:", chat_reply.content)

    generic_provider = GenericFakeProvider(
        [AIMessage(content="", tool_calls=[{"name": "lookup", "args": {"id": "42"}, "id": "call_1"}])]
    )
    tool_reply = run_chat(generic_provider, "Look up 42")
    print("GenericFakeChatModel tool_calls:", getattr(tool_reply, "tool_calls", []))

    vectors = run_embed(FakeEmbeddingProvider(size=4), ["hello", "hello", "world"])
    print("HashFakeEmbeddings same-text equal:", vectors[0] == vectors[1])
    print("HashFakeEmbeddings diff-text equal:", vectors[0] == vectors[2])
    print("Vector[0]:", vectors[0])
```

> **Note on `DeterministicFakeEmbedding`:** `langchain_core.embeddings.fake.DeterministicFakeEmbedding` is built in, but internally imports `numpy` (`NameError: name 'np' is not defined` if `numpy` is not installed). Use `HashFakeEmbeddings` above when keeping dependencies minimal, or install `numpy` if you prefer `DeterministicFakeEmbedding(size=4)`.

**Observed Output (Python, scratch-verified with `python`, `mypy`, and `ruff`):**
```text
FakeListChatModel: Parity verified!
GenericFakeChatModel tool_calls: [{'name': 'lookup', 'args': {'id': '42'}, 'id': 'call_1', 'type': 'tool_call'}]
HashFakeEmbeddings same-text equal: True
HashFakeEmbeddings diff-text equal: False
Vector[0]: [-0.6549, 0.898, -0.3961, 0.4588]
Success: no issues found in 1 source file
All checks passed!
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the workspace defined in [03-setup-typescript.md](./03-setup-typescript.md).

```typescript
import type { BaseChatModel } from "@langchain/core/language_models/chat_models";
import type { EmbeddingsInterface } from "@langchain/core/embeddings";
import { HumanMessage } from "@langchain/core/messages";
import {
  FakeListChatModel,
  SyntheticEmbeddings,
} from "@langchain/core/utils/testing";

export interface ChatProvider {
  getChatModel(): BaseChatModel;
}

export interface EmbeddingProvider {
  getEmbeddings(): EmbeddingsInterface;
}

export class FakeChatProvider implements ChatProvider {
  private readonly responses: string[];

  constructor(responses: string[] = ["[fake] Hello from ChatProvider!"]) {
    this.responses = responses;
  }

  getChatModel(): BaseChatModel {
    return new FakeListChatModel({ responses: this.responses });
  }
}

export class FakeEmbeddingProvider implements EmbeddingProvider {
  private readonly vectorSize: number;

  constructor(vectorSize = 4) {
    this.vectorSize = vectorSize;
  }

  getEmbeddings(): EmbeddingsInterface {
    return new SyntheticEmbeddings({ vectorSize: this.vectorSize });
  }
}

async function runChat(provider: ChatProvider, prompt: string): Promise<string> {
  const model = provider.getChatModel();
  const reply = await model.invoke([new HumanMessage(prompt)]);
  return typeof reply.content === "string"
    ? reply.content
    : JSON.stringify(reply.content);
}

async function runEmbed(
  provider: EmbeddingProvider,
  texts: string[]
): Promise<number[][]> {
  const embedder = provider.getEmbeddings();
  return embedder.embedDocuments(texts);
}

async function main() {
  const chatReply = await runChat(
    new FakeChatProvider(["Parity verified!"]),
    "Ping"
  );
  console.log("FakeListChatModel:", chatReply);

  const vectors = await runEmbed(new FakeEmbeddingProvider(4), [
    "hello",
    "hello",
    "world",
  ]);
  const sameEqual = JSON.stringify(vectors[0]) === JSON.stringify(vectors[1]);
  const diffEqual = JSON.stringify(vectors[0]) === JSON.stringify(vectors[2]);
  console.log("SyntheticEmbeddings same-text equal:", sameEqual);
  console.log("SyntheticEmbeddings diff-text equal:", diffEqual);
  console.log(
    "Vector[0]:",
    vectors[0]?.map((v) => Number(v.toFixed(4)))
  );
}

main().catch(console.error);
```

**Observed Output (TypeScript, scratch-verified on Node `v24.11.1`):**
```text
FakeListChatModel: Parity verified!
SyntheticEmbeddings same-text equal: true
SyntheticEmbeddings diff-text equal: false
Vector[0]: [ 0.8846, 0.3077, 0.5, 0.4615 ]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Provider Contract** | `typing.Protocol` (`ChatProvider`, `EmbeddingProvider`) | `interface` (`ChatProvider`, `EmbeddingProvider`) | Both use structural typing—no inheritance required |
| **Fake Chat (Text)** | `FakeListChatModel` (`langchain_core.language_models.fake_chat_models`) | `FakeListChatModel` (`@langchain/core/utils/testing`) | Full parity for string responses |
| **Fake Chat (Tool Calls)** | `GenericFakeChatModel(messages=iter([...]))` | `FakeListChatModel` / custom `BaseChatModel` subclass | `GenericFakeChatModel` handles `AIMessage(tool_calls=...)` cleanly in Python |
| **Fake Embeddings** | `DeterministicFakeEmbedding` (needs `numpy`) or `HashFakeEmbeddings` | `SyntheticEmbeddings({ vectorSize })` (zero extra deps) | TS `SyntheticEmbeddings` works out of the box; Python built-in needs `numpy` |
| **Feature Parity** | Full | Full (custom `BaseChatModel` for tool-call mocks) | Wrap both behind `ChatProvider` so callers stay identical |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Domain services accept `ChatProvider` / `EmbeddingProvider` via dependency injection. Swapping from `FakeChatProvider` to an OpenAI/Anthropic/Ollama adapter (reading `MODEL_NAME` from env) requires changing only the composition root.
- **Caching & Queues:** Wrap `BaseChatModel` or `Embeddings` calls with a Redis cache (keyed by `model_name + prompt_hash` or `text_hash`) to eliminate duplicate inference/embedding cost in production. Offload batch embedding ingestion to Redis-backed worker queues.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `DeterministicFakeEmbedding` without `numpy` | Python | `NameError: name 'np' is not defined` at runtime | Install `numpy` or use `HashFakeEmbeddings` |
|Exhausting `GenericFakeChatModel` iterator across tests | Python | `StopIteration` on second test call | Construct a fresh `iter(messages)` per test or provider call |
| Using `FakeListChatModel` when testing tool-calling agents | Both | `tool_calls` is empty because `FakeListChatModel` emits plain text | Use `GenericFakeChatModel` (Py) or a custom `BaseChatModel` returning `AIMessage` with `tool_calls` |
| Importing fake models into production bundles | Both | Unnecessary test code in prod entrypoints | Keep fake providers in test/dev factories behind `ChatProvider` |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Writing unit/integration tests, developing offline without API keys, or building CI pipelines that must be fast and deterministic.
- **Avoid / Simplify When:** Evaluating prompt quality, reasoning accuracy, or real provider rate-limit behavior—those require live model evaluations (tracked in LangSmith).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why use Protocol (Python) and interface (TypeScript) instead of subclassing BaseChatModel everywhere?</summary>

- **Concise Answer:** `ChatProvider` and `EmbeddingProvider` decouple configuration and model instantiation (API keys, `MODEL_NAME`, timeouts, fake vs live selection) from business logic. Callers receive a ready-to-use `BaseChatModel` or `Embeddings` without knowing which vendor or fake produced it.
- **Go Deeper:** Structural typing (`Protocol` / `interface`) means adapters don't need to inherit from a shared base class to satisfy the contract.
- **Common Trap:** Hard-coding `ChatOpenAI(model=...)` inside service functions, which makes offline unit testing impossible without monkeypatching.
</details>

<details>
<summary>2. [Intermediate] What is the difference between FakeListChatModel and GenericFakeChatModel in Python?</summary>

- **Concise Answer:** `FakeListChatModel` cycles through a list of plain strings, whereas `GenericFakeChatModel` yields full `AIMessage` objects from an iterator—including `tool_calls`, `additional_kwargs`, and `content_blocks`.
- **Go Deeper:** For testing `create_agent` tool loops, `GenericFakeChatModel` lets you script turn 1 as a tool call and turn 2 as the final answer.
- **Common Trap:** Reusing the same `GenericFakeChatModel` instance across multiple test cases after its iterator is exhausted.
</details>

<details>
<summary>3. [Advanced] How do you test structured output and streaming reliably offline?</summary>

- **Concise Answer:** Script a fake `BaseChatModel` (like `GenericFakeChatModel` or a custom `FakeStreamingChatModel` in TS) that emits valid JSON matching your Pydantic/Zod schema or tool-call schema, and verify parsing, retry, and streaming chunk aggregation in `pytest` / `vitest`.
- **Go Deeper:** Pair offline contract tests with a small nightly LangSmith evaluation against the real `MODEL_NAME` to catch provider-specific schema drift.
- **Common Trap:** Assuming a passing fake-model test proves the real LLM will follow your prompt instructions.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: TypeScript Setup](./03-setup-typescript.md) | [Module Index](./README.md) | [Next: Environment & Secrets](./05-environment-and-secrets.md)
