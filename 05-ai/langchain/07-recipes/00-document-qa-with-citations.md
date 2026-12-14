# Document Q&A with Citations (Production Pattern Recipe)

> Grounded retrieval-augmented Q&A in Python and TypeScript that retrieves top-$k$ documents behind a swappable `EmbeddingProvider` and returns schema-validated `doc_id` + `snippet` citations.

| Metadata | Value |
| :--- | :--- |
| **Track** | langchain |
| **Level** | Intermediate |
| **Prerequisites** | [`../03-agents-and-tools/README.md`](../03-agents-and-tools/README.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Implement** | 25–35 minutes |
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
- **Scenario:** Internal knowledge-base assistants must answer policy and engineering questions *only* from retrieved documents and attach auditable `[doc_id, snippet]` citations to every answer.
- **Success Criteria:**
  - Deterministic retrieval behind an `EmbeddingProvider` boundary.
  - Strict schema validation (`CitedAnswer`) so missing or malformed citations fail fast rather than reaching the UI.
  - Offline testability using fake models and deterministic embeddings.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    Q[User Question] --> Embed[EmbeddingProvider]
    Embed --> Ret[Retriever / VectorStore]
    Ret -->|Top-k Docs| Prompt[Grounded Prompt]
    Prompt --> Chat[ChatProvider]
    Chat --> Val[Pydantic / Zod Validator]
    Val --> Cache[(Redis Cache)]
    Val --> Out[CitedAnswer JSON]
```

---

## 3. Components & Interfaces Used
- **Shared Setup:** [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) (`ChatProvider`, `EmbeddingProvider`, `FakeChatProvider`, `FakeEmbeddingProvider`).
- **Interfaces:** `BaseRetriever` / cosine similarity store (`InMemoryCosineRetriever` in Python without requiring `numpy`; `EmbeddingsInterface` + cosine similarity in TypeScript), Pydantic v2 `BaseModel` / Zod `z.object` for `CitedAnswer`.

---

## 4. Step-by-Step Implementation

### Step 1: Python Implementation (Retriever + CitedAnswer Validation)
> Uses `ChatProvider` / `EmbeddingProvider` from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
import math
from typing import Any
from langchain_core.documents import Document
from langchain_core.embeddings import Embeddings
from langchain_core.messages import HumanMessage
from langchain_core.retrievers import BaseRetriever
from pydantic import BaseModel


class Citation(BaseModel):
    doc_id: str
    snippet: str


class CitedAnswer(BaseModel):
    answer: str
    citations: list[Citation]


class InMemoryCosineRetriever(BaseRetriever):
    docs: list[Document]
    embeddings: Embeddings
    k: int = 2

    def _get_relevant_documents(self, query: str, **_: Any) -> list[Document]:
        q_vec = self.embeddings.embed_query(query)
        doc_vecs = self.embeddings.embed_documents([d.page_content for d in self.docs])

        def cosine(a: list[float], b: list[float]) -> float:
            dot = sum(x * y for x, y in zip(a, b, strict=True))
            norm = math.sqrt(sum(x * x for x in a)) * math.sqrt(sum(y * y for y in b))
            return dot / norm if norm else 0.0

        scored = sorted(
            zip(self.docs, doc_vecs, strict=True),
            key=lambda pair: cosine(q_vec, pair[1]),
            reverse=True,
        )
        return [doc for doc, _ in scored[: self.k]]


def answer_with_citations(
    retriever: BaseRetriever, model: Any, question: str
) -> CitedAnswer:
    retrieved = retriever.invoke(question)
    context = "\n".join(f"[{d.metadata['doc_id']}] {d.page_content}" for d in retrieved)
    raw = model.invoke([HumanMessage(content=f"Context:\n{context}\nQuestion: {question}")])
    return CitedAnswer.model_validate_json(str(raw.content))
```

### Step 2: TypeScript Implementation (Cosine Retrieval + Zod Validation)
> Uses `ChatProvider` / `FakeEmbeddingProvider` from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import type { BaseChatModel } from "@langchain/core/language_models/chat_models";
import type { EmbeddingsInterface } from "@langchain/core/embeddings";
import { Document } from "@langchain/core/documents";
import { HumanMessage } from "@langchain/core/messages";
import { z } from "zod";

const CitedAnswerSchema = z.object({
  answer: z.string(),
  citations: z.array(z.object({ doc_id: z.string(), snippet: z.string() })),
});

function cosineSimilarity(a: number[], b: number[]): number {
  let dot = 0, normA = 0, normB = 0;
  for (let i = 0; i < a.length; i++) {
    dot += a[i] * b[i];
    normA += a[i] * a[i];
    normB += b[i] * b[i];
  }
  return normA && normB ? dot / (Math.sqrt(normA) * Math.sqrt(normB)) : 0;
}

export async function answerWithCitations(
  docs: Document[],
  embeddings: EmbeddingsInterface,
  model: BaseChatModel,
  question: string
) {
  const docVecs = await embeddings.embedDocuments(docs.map((d) => d.pageContent));
  const qVec = await embeddings.embedQuery(question);
  const topDocs = docs
    .map((doc, i) => ({ doc, score: cosineSimilarity(qVec, docVecs[i]) }))
    .sort((a, b) => b.score - a.score)
    .slice(0, 2)
    .map((x) => x.doc);

  const context = topDocs.map((d) => `[${d.metadata.doc_id}] ${d.pageContent}`).join("\n");
  const raw = await model.invoke([
    new HumanMessage(`Context:\n${context}\nQuestion: ${question}`),
  ]);
  return CitedAnswerSchema.parse(JSON.parse(String(raw.content)));
}
```

---

## 5. Verification & Expected Output

**Observed Output (Python `3.14.0` + `langchain-core 1.9.4`, scratch-verified offline):**
```text
=== Recipe 00: Document Q&A with Citations ===
Answer: Annual plan refunds take 5 business days.
Citations: [{'doc_id': 'policy-01', 'snippet': 'Refunds are processed within 5 business days'}]
```

**Observed Output (TypeScript `vitest` on Node `v24.11.1`, scratch-verified offline):**
```text
ts_00_answer: Annual plan refunds take 5 business days.
ts_00_citations: [{"doc_id":"policy-01","snippet":"Refunds are processed within 5 business days"}]
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| **Hallucinated `doc_id`** | Citation points to a non-existent document | Post-check that every `citation.doc_id` exists in `retrieved` metadata |
| **Malformed JSON / schema mismatch** | `ValidationError` / `ZodError` at parse time | Use `.with_structured_output()` / `.withStructuredOutput()` on live models + 1 repair retry |
| **Empty retrieval (`k=0` or low score)** | Model guesses from parametric memory | Short-circuit before LLM call and return `"Insufficient context"` |

---

## 7. Performance, Cost & Caching
- **Caching:** Cache normalized `(corpus_version, query_hash) -> CitedAnswer` in Redis with a short TTL to avoid redundant embedding + LLM calls for repeated FAQ queries.
- **Queues:** Offload document chunking, embedding generation, and vector-index upserts to a Redis-backed worker queue when ingesting large knowledge bases.

---

## 8. Related Recipes & Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- Next: [01-sql-analytics-agent.md](./01-sql-analytics-agent.md)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: SQL Analytics Agent](./01-sql-analytics-agent.md)
