# LLM & Embedding Providers Quick Table (Dual-Language Framework Note)

> Side-by-side Python and TypeScript package matrix for OpenAI, Anthropic, Google GenAI, Ollama, AWS Bedrock, and Azure OpenAI, covering structured output, streaming, and `MODEL_NAME` environment configuration.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain 1.6.0`, `langchain-core 1.9.4`, Python `3.14.0` |
| **TypeScript Baseline** | `langchain ^1.6.11`, `@langchain/core ^1.5.4`, Node `v24.11.1` |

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
- **What It Is:** A vendor-neutral adapter layer where every provider package implements `BaseChatModel` (and `Embeddings` where supported), allowing chains and agents to swap providers via configuration rather than code rewrites.
- **Why It Exists:** Hard-coding vendor SDKs or model IDs scatters API assumptions across your codebase and blocks offline testing, canary rollouts, and multi-region failover.
- **`MODEL_NAME` Env Var Rule:** Never hard-code model IDs in application code or documentation. Always read `MODEL_NAME` (and `MODEL_PROVIDER` / `EMBEDDING_MODEL_NAME`) from environment configuration, falling back to a fake model in offline tests (see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)).

### Provider Quick-Reference Table

| Provider | Python Package & Class | TypeScript Package & Class | Structured Output (`with_structured_output` / `withStructuredOutput`) | Streaming (`stream` / `astream`) | Notes & Auth Env |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OpenAI** | `langchain-openai` (`ChatOpenAI`, `OpenAIEmbeddings`) | `@langchain/openai` (`ChatOpenAI`, `OpenAIEmbeddings`) | Native JSON schema / tool-calling | Full token + tool-call chunking | Reads `OPENAI_API_KEY`; pass `model=os.getenv("MODEL_NAME")` |
| **Anthropic** | `langchain-anthropic` (`ChatAnthropic`) | `@langchain/anthropic` (`ChatAnthropic`) | Tool-calling / native JSON mode | Full token + tool-call chunking | No native Anthropic embeddings; pair with another `Embeddings` adapter; `ANTHROPIC_API_KEY` |
| **Google GenAI** | `langchain-google-genai` (`ChatGoogleGenerativeAI`, `GoogleGenerativeAIEmbeddings`) | `@langchain/google-genai` (`ChatGoogleGenerativeAI`, `GoogleGenerativeAIEmbeddings`) | Tool-calling / schema mode | Full token streaming | Uses `GOOGLE_API_KEY`; Vertex AI uses `langchain-google-vertexai` / `@langchain/google-vertexai` |
| **Ollama (Local)** | `langchain-ollama` (`ChatOllama`, `OllamaEmbeddings`) | `@langchain/ollama` (`ChatOllama`, `OllamaEmbeddings`) | JSON mode / tool-calling (model-dependent) | Full local token streaming | Local/air-gapped via `OLLAMA_BASE_URL`; verify target `MODEL_NAME` supports tool calls |
| **AWS Bedrock** | `langchain-aws` (`ChatBedrockConverse`, `BedrockEmbeddings`) | `@langchain/aws` (`ChatBedrockConverse`, `BedrockEmbeddings`) | Converse tool-calling | Full Converse stream | Prefer `ChatBedrockConverse` over legacy `ChatBedrock`; uses IAM / `AWS_REGION` |
| **Azure OpenAI** | `langchain-openai` (`AzureChatOpenAI`, `AzureOpenAIEmbeddings`) | `@langchain/openai` (`AzureChatOpenAI`, `AzureOpenAIEmbeddings`) | Native JSON schema / tool-calling | Full token + tool-call chunking | Requires `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_KEY`, deployment `MODEL_NAME`, and `api_version` |

> **Unified Loader Note:** LangChain also provides `init_chat_model(model=MODEL_NAME, model_provider=...)` (Python, `langchain.chat_models`) and `initChatModel(MODEL_NAME, { modelProvider })` (TypeScript, `langchain/chat_models/universal`) for dynamic routing across installed provider packages.

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Chain / Agent
    participant Factory as ChatProvider (Env Router)
    participant Fake as FakeListChatModel (Offline)
    participant Live as Provider Adapter (MODEL_NAME)

    App->>Factory: get_chat_model() / getChatModel()
    alt MODEL_PROVIDER == "fake" (Tests / CI)
        Factory-->>App: FakeListChatModel
    else MODEL_PROVIDER == "openai" / "anthropic" / ...
        Factory-->>App: BaseChatModel configured via MODEL_NAME
    end
    App->>App: invoke() / stream() / with_structured_output()
```

---

## 3. Python Implementation
> **Setup:** Uses the shared environment and provider pattern from [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md) and [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
import os
from typing import Protocol

from langchain_core.language_models.chat_models import BaseChatModel
from langchain_core.language_models.fake_chat_models import FakeListChatModel


class ChatProvider(Protocol):
    def get_chat_model(self) -> BaseChatModel: ...


class EnvChatProvider:
    def __init__(self) -> None:
        self.provider = os.getenv("MODEL_PROVIDER", "fake")
        self.model_name = os.getenv("MODEL_NAME", "offline-fake-model")

    def get_chat_model(self) -> BaseChatModel:
        if self.provider == "fake":
            return FakeListChatModel(responses=[f"ok from {self.model_name}"])
        # Production: route to init_chat_model(self.model_name, model_provider=self.provider)
        raise ValueError(f"Unsupported offline provider: {self.provider}")


model = EnvChatProvider().get_chat_model()
res = model.invoke("ping")
chunks = [c.content for c in model.stream("ping")]
print("00:", res.content, "| stream:", chunks)
```

**Observed Output (Python, scratch-verified):**
```text
00: ok from offline-fake-model | stream: ['o', 'k', ' ', 'f', 'r', 'o', 'm', ' ', 'o', 'f', 'f', 'l', 'i', 'n', 'e', '-', 'f', 'a', 'k', 'e', '-', 'm', 'o', 'd', 'e', 'l']
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the shared environment and provider pattern from [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md) and [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import type { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { FakeListChatModel } from "@langchain/core/utils/testing";

interface ChatProvider {
  getChatModel(): BaseChatModel;
}

class EnvChatProvider implements ChatProvider {
  private readonly provider = process.env.MODEL_PROVIDER ?? "fake";
  private readonly modelName = process.env.MODEL_NAME ?? "offline-fake-model";

  getChatModel(): BaseChatModel {
    if (this.provider === "fake") {
      return new FakeListChatModel({ responses: [`ok from ${this.modelName}`] });
    }
    // Production: route to initChatModel(this.modelName, { modelProvider: this.provider })
    throw new Error(`Unsupported offline provider: ${this.provider}`);
  }
}

const model = new EnvChatProvider().getChatModel();
const res = await model.invoke("ping");
const chunks: string[] = [];
for await (const chunk of await model.stream("ping")) {
  chunks.push(String(chunk.content));
}
console.log("00:", res.content, "| stream:", chunks);
```

**Observed Output (TypeScript, scratch-verified):**
```text
00: ok from offline-fake-model | stream: [
  'o', 'k', ' ', 'f', 'r', 'o',
  'm', ' ', 'o', 'f', 'f', 'l',
  'i', 'n', 'e', '-', 'f', 'a',
  'k', 'e', '-', 'm', 'o', 'd',
  'e', 'l'
]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package Naming** | `langchain-<provider>` (PyPI) | `@langchain/<provider>` (npm) | Universal loader `init_chat_model` / `initChatModel` requires the target provider package to be installed |
| **Structured Output** | `.with_structured_output(PydanticModel)` | `.withStructuredOutput(zodSchema)` | Some local Ollama models lack native tool-calling; test JSON schema reliability before rollout |
| **Async / Streaming** | `model.stream()` / `await model.astream()` | `await model.stream()` (`for await...of`) | TypeScript `stream()` is always async; Python separates sync `stream` and async `astream` |
| **Feature Parity** | Full across all 6 listed providers | Full across all 6 listed providers | Bedrock Converse API (`ChatBedrockConverse`) is the recommended cross-language class |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Expose `ChatProvider` (`Protocol` in Python, `interface` in TypeScript) at your service boundary so application code only depends on `BaseChatModel`.
- **Caching & Queues:** Wrap deterministic `invoke()` calls or `Embeddings` calls with a Redis cache keyed by `(model_name, prompt_hash, temperature=0)` to cut latency and cost; offload batch inference and evals to Redis-backed worker queues.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Hard-coding model IDs in source | Both | Painful migrations when models deprecate | Read `MODEL_NAME` and `MODEL_PROVIDER` from env/config |
| Using legacy `ChatBedrock` instead of `ChatBedrockConverse` | Both | Inconsistent tool-calling and streaming behavior | Standardize on `ChatBedrockConverse` for AWS Bedrock |
| Assuming Anthropic provides embeddings | Both | `ImportError` / missing class | Pair `ChatAnthropic` with OpenAI, Bedrock, Google, or local `Embeddings` |
| Missing `api_version` / deployment name on Azure | Both | `404 Resource not found` from Azure endpoint | Set `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_KEY`, `api_version`, and deployment `MODEL_NAME` |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Building multi-provider apps, supporting air-gapped Ollama alongside cloud APIs, or enforcing deterministic offline CI tests via `FakeListChatModel`.
- **Avoid / Simplify When:** You have a single-vendor prototype that only needs one raw REST call and no streaming, structured output, or agent/tool abstractions.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should LLM provider instantiation live behind a ChatProvider factory reading MODEL_NAME?</summary>

- **Concise Answer:** It decouples business logic from vendor SDKs, prevents hard-coded model IDs from leaking across modules, and lets CI/CD inject `FakeListChatModel` offline.
- **Go Deeper:** In production, a single env change can route traffic between Azure OpenAI, Bedrock, or a fallback region without redeploying application logic.
- **Common Trap:** Importing `ChatOpenAI` directly inside every chain or tool module, making unit tests require live API keys.
</details>

<details>
<summary>2. [Intermediate] What happens if you swap from OpenAI to Ollama with the same agent code?</summary>

- **Concise Answer:** The `BaseChatModel` interface remains identical, but `with_structured_output` and tool-calling reliability depend on whether the local `MODEL_NAME` supports native tool-calling.
- **Go Deeper:** Some local models fall back to raw JSON mode or prompt-based extraction, requiring stricter Pydantic/Zod validation and retry middleware.
- **Common Trap:** Assuming every open-weight model served by Ollama supports parallel tool calls or strict JSON schemas out of the box.
</details>

<details>
<summary>3. [Advanced] How do you handle embeddings when your primary chat provider (e.g., Anthropic) has no embedding model?</summary>

- **Concise Answer:** Separate `ChatProvider` and `EmbeddingProvider` interfaces so chat and embeddings can use independent vendors (e.g., `ChatAnthropic` + `OpenAIEmbeddings` or `BedrockEmbeddings`).
- **Go Deeper:** Because vector dimensions and semantic spaces are tied to the embedding model, changing `EMBEDDING_MODEL_NAME` requires re-indexing the vector store, whereas changing the chat `MODEL_NAME` does not.
- **Common Trap:** Coupling chat and embedding configuration to a single `MODEL_NAME` env var.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Migration & Middleware](https://docs.langchain.com/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 Vector Stores Quick Table](./01-vector-stores-quick-table.md)
