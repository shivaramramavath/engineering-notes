# Chat with Your Docs (Production Pattern Recipe)

> Build a multi-turn document chat assistant using `VectorStoreIndex`, bounded conversation memory (`ChatMemoryBuffer` in Python, `ContextChatEngine` in TypeScript), and tenant-scoped metadata.

| Metadata | Value |
| :--- | :--- |
| **Track** | llamaindex |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md), [`../02-rag/03-retrievers-and-postprocessors.md`](../02-rag/03-retrievers-and-postprocessors.md) |
| **Time to Implement** | 20–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Problem & Goal](#1-problem--goal)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Components & Interfaces Used](#3-components--interfaces-used)
4. [Step-by-Step Implementation](#4-step-by-step-implementation)
5. [Verification & Expected Output](#5-verification--expected-output)
6. [Failure Modes, Retries & Fallbacks](#6-failure-modes-retries--fallbacks)
7. [Performance, Cost & Caching](#7-performance-cost--caching)
8. [Related Recipes & Further Reading](#8-related-recipes--further-reading)

---

## 1. Problem & Goal
- **Scenario:** Users ask follow-up questions over internal engineering docs (token rotation, rate limits) and expect the assistant to remember prior turns while grounding every answer in retrieved chunks.
- **Success Criteria:**
  - Bounded memory (`token_limit=512`) so long sessions never overflow the LLM context window.
  - Every response returns `source_nodes` / `sourceNodes` with `doc_id` metadata for auditability.
  - Works 100% offline with `MockLLM` / `FakeLLM` in CI.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    User["User Turn"] --> ChatEngine["ChatEngine (context mode)"]
    ChatEngine --> Memory["ChatMemoryBuffer (bounded tokens)"]
    ChatEngine --> Retriever["VectorIndexRetriever (top_k)"]
    Retriever --> VDB[(VectorStoreIndex)]
    ChatEngine --> LLM["LlmProvider (MockLLM / FakeLLM / MODEL_NAME)"]
```

---

## 3. Components & Interfaces Used
- **Shared Setup:** [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) (`Settings`, `MockLLM`/`FakeLLM`, `MockEmbedding`/`FakeEmbedding`).
- **Python:** `VectorStoreIndex`, `ChatMemoryBuffer.from_defaults(token_limit=512)`, `index.as_chat_engine(chat_mode="context", ...)`.
- **TypeScript:** `VectorStoreIndex`, `index.asChatEngine({ similarityTopK })` (`ContextChatEngine` manages turn history automatically).

---

## 4. Step-by-Step Implementation

### Step 1: Python Implementation
```python
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM
from llama_index.core.memory import ChatMemoryBuffer

Settings.llm = MockLLM(max_tokens=24)
Settings.embed_model = MockEmbedding(embed_dim=8)
Settings.chunk_size = 256

docs = [
    Document(
        text="Token rotation runs every 24 hours via the AuthService cron.",
        metadata={"tenant": "acme", "doc_id": "auth-01"},
    ),
    Document(
        text="Rate limits default to 120 requests per minute per API key.",
        metadata={"tenant": "acme", "doc_id": "limits-02"},
    ),
]
index = VectorStoreIndex.from_documents(docs)
memory = ChatMemoryBuffer.from_defaults(token_limit=512)
chat_engine = index.as_chat_engine(
    chat_mode="context",
    memory=memory,
    similarity_top_k=1,
)

r1 = chat_engine.chat("How often are tokens rotated?")
r2 = chat_engine.chat("And what is the API rate limit?")
print(
    "R00_PY_OK:",
    len(r1.source_nodes),
    r1.source_nodes[0].node.metadata["doc_id"],
    "turns=",
    len(memory.get_all()),
    "r2_len=",
    len(r2.response),
)
```

### Step 2: TypeScript Implementation
Uses `FakeLLM` and `FakeEmbedding` from [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```typescript
import { Document, Settings, VectorStoreIndex } from "llamaindex";
import { FakeEmbedding, FakeLLM } from "./fake_providers.mts";

Settings.llm = new FakeLLM("mock-llm");
Settings.embedModel = new FakeEmbedding(8);

const docs = [
  new Document({
    text: "Token rotation runs every 24 hours via the AuthService cron.",
    metadata: { tenant: "acme", docId: "auth-01" },
  }),
  new Document({
    text: "Rate limits default to 120 requests per minute per API key.",
    metadata: { tenant: "acme", docId: "limits-02" },
  }),
];

const index = await VectorStoreIndex.fromDocuments(docs);
const chatEngine = index.asChatEngine({ similarityTopK: 1 });
const r1 = await chatEngine.chat({ message: "How often are tokens rotated?" });
const r2 = await chatEngine.chat({ message: "And what is the API rate limit?" });
console.log(
  "R00_TS_OK:",
  r1.sourceNodes?.length ?? 0,
  r1.sourceNodes?.[0]?.node.metadata.docId,
  "r2_len=",
  String(r2.message.content).length,
);
```

---

## 5. Verification & Expected Output
Verified offline in `E:\Learning\LI-scratch\`:

```text
R00_PY_OK: 1 auth-01 turns= 4 r2_len= 119
R00_TS_OK: 1 auth-01 r2_len= 26
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Unbounded chat history | Context window overflow on turn 20+ | Enforce `ChatMemoryBuffer(token_limit=...)` in Python or sliding-window trim in TS |
| Cross-tenant document leak | User A retrieves User B's chunks | Attach `MetadataFilters` (`tenant == current_tenant`) on the retriever |
| Empty retrieval (`source_nodes == []`) | Hallucinated answer from parametric memory | Short-circuit with a deterministic fallback message when top score < threshold |

---

## 7. Performance, Cost & Caching
- **Caching:** Cache `(tenant, sha256(normalized_query))` responses in Redis (`CachePort`) for stateless single-turn FAQs, bypassing LLM calls on cache hits.
- **Queues:** Push conversation turn logs and async faithfulness evaluations to a Redis worker queue so user-facing latency stays under P95 targets.

---

## 8. Related Recipes & Further Reading
- [Next Recipe: Multi-Document QA Agent](./01-multi-document-qa-agent.md)
- [LlamaIndex Chat Engines Guide](https://docs.llamaindex.ai/en/stable/module_guides/deploying/chat_engines/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 - Multi-Document QA Agent](./01-multi-document-qa-agent.md)
