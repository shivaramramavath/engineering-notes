# Citations and Sources (Dual-Language Framework Note)

> Enforcing grounded, verifiable citations using structured `CitedAnswer` schemas (Pydantic v2 / Zod) and post-generation `doc_id` verification against retrieved context.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [`05-rag-chain-vs-agentic-rag.md`](./05-rag-chain-vs-agentic-rag.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core 1.9.4`, `pydantic 2.14.4`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/core ^1.5.4`, `zod ^4.6.7`, Node `v24.11.1` |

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
- **What It Is:** Passing explicit `[doc_id]` tags into the prompt, forcing the model to return a structured `CitedAnswer(answer, cited_ids)` via `.with_structured_output()`, and **programmatically verifying** that every `cited_id` exists in the retrieved `Document` set.
- **Why It Exists:** Prompting "please cite sources" alone does not stop an LLM from inventing `[doc_99]` or citing a URL from pretraining memory. A deterministic post-check catches hallucinated citations before they reach users.

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Ret["Retrieved Docs ([d1], [d2])"] --> Prompt["Prompt + Structured CitedAnswer"]
    Prompt --> Guard{"All cited_ids in retrieved?"}
    Guard -->|Yes| Resolve["Resolve d1 -> source URL / title"]
    Guard -->|No| Reject["Strip invalid IDs / Retry / Abstain"]
```

---

## 3. Python Implementation
> **Setup:** Uses `Document` and Pydantic v2 from the shared workspace ([`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)). In production, bind `CitedAnswer` with `model.with_structured_output(CitedAnswer)`.

```python
from __future__ import annotations

from collections.abc import Sequence
from langchain_core.documents import Document
from pydantic import BaseModel, Field


class CitedAnswer(BaseModel):
    answer: str
    cited_ids: list[str] = Field(default_factory=list)


def verify_citations(ans: CitedAnswer, retrieved: Sequence[Document]) -> tuple[bool, list[str]]:
    valid_ids = {str(d.metadata["doc_id"]) for d in retrieved}
    hallucinated = [cid for cid in ans.cited_ids if cid not in valid_ids]
    return len(hallucinated) == 0, hallucinated


retrieved = corpus[:2]
good = CitedAnswer(answer="Redis caches embeddings [d1].", cited_ids=["d1"])
bad = CitedAnswer(answer="See doc [d99].", cited_ids=["d1", "d99"])
print("[06] Good citations valid:", verify_citations(good, retrieved))
print("[06] Bad citations valid:", verify_citations(bad, retrieved))
```

**Observed Output (Python, scratch-verified with `python`, `mypy`, and `ruff`):**
```text
[06] Good citations valid: (True, [])
[06] Bad citations valid: (False, ['d99'])
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `Document` and Zod from the shared workspace ([`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)). In production, bind `CitedAnswerSchema` with `model.withStructuredOutput(CitedAnswerSchema)`.

```typescript
import { z } from "zod";
import type { Document } from "@langchain/core/documents";

const CitedAnswerSchema = z.object({
  answer: z.string(),
  cited_ids: z.array(z.string()),
});
type CitedAnswer = z.infer<typeof CitedAnswerSchema>;

function verifyCitations(
  ans: CitedAnswer,
  retrieved: Document[]
): { valid: boolean; hallucinated: string[] } {
  const validIds = new Set(retrieved.map((d) => String(d.metadata.doc_id)));
  const hallucinated = ans.cited_ids.filter((id) => !validIds.has(id));
  return { valid: hallucinated.length === 0, hallucinated };
}

const retrieved = corpus.slice(0, 2);
const good = CitedAnswerSchema.parse({ answer: "Redis caches embeddings [d1].", cited_ids: ["d1"] });
const bad = CitedAnswerSchema.parse({ answer: "See doc [d99].", cited_ids: ["d1", "d99"] });
console.log("[06] Good citations valid:", JSON.stringify(verifyCitations(good, retrieved)));
console.log("[06] Bad citations valid:", JSON.stringify(verifyCitations(bad, retrieved)));
```

**Observed Output (TypeScript, scratch-verified on Node `v24.11.1` and `tsc`):**
```text
[06] Good citations valid: {"valid":true,"hallucinated":[]}
[06] Bad citations valid: {"valid":false,"hallucinated":["d99"]}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Schema Definition** | `pydantic.BaseModel` (`CitedAnswer`) | `zod` (`CitedAnswerSchema`) | Both compile to JSON Schema for `.with_structured_output()` |
| **Verification** | `set` comprehension over `doc.metadata["doc_id"]` | `Set<string>` over `doc.metadata.doc_id` | Identical deterministic guard |
| **Feature Parity** | Full | Full | Zero parity gaps |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep citation formatting and `verify_citations` in pure domain functions independent of `ChatProvider`, so switching models never changes your citation contract.
- **Caching & Queues:** Store resolved `doc_id -> {source, title, url}` metadata in Redis or Postgres so the UI renders rich clickable cards from compact `cited_ids` without passing long URLs through the LLM.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Passing raw URLs to the LLM to echo back | Both | LLM corrupts query params or invents 404 URLs | Pass short opaque IDs (`[d1]`, `[d2]`) and resolve URLs server-side |
| Trusting `cited_ids` without checking retrieved docs | Both | Hallucinated IDs (`[d99]`) shown to users | Always run `verify_citations(ans, retrieved)` before returning |
| Requiring citations when `retrieved` is empty | Both | Model fabricates a citation to satisfy schema | Allow `cited_ids: []` and instruct the model to abstain when context is empty |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Building enterprise search, legal/medical/support assistants, or any RAG UI where users must audit claims.
- **Avoid / Simplify When:** Creative writing or brainstorming where no external knowledge base is consulted.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should you pass short doc_ids ([d1]) instead of full URLs into the LLM prompt?</summary>

- **Concise Answer:** Short IDs save tokens, reduce copy-paste typos in URLs, and let the server resolve verified `source` URLs and page numbers deterministically from `metadata`.
- **Go Deeper:** It also prevents prompt-injection or leaked internal paths if you map internal IDs to public display titles after generation.
- **Common Trap:** Asking the LLM to output Markdown links directly, which often produces broken or hallucinated URLs.
</details>

<details>
<summary>2. [Intermediate] What is the difference between a valid citation ID and a faithful citation?</summary>

- **Concise Answer:** `verify_citations` proves the `doc_id` was in the retrieved set (structural validity), whereas faithfulness checks whether the cited document actually *supports* the claim made in `answer`.
- **Go Deeper:** Pair structural `verify_citations` at runtime with faithfulness evaluation (LLM-as-judge or NLI) in your eval suite.
- **Common Trap:** Assuming a valid `doc_id` guarantees the answer didn't distort what the document said.
</details>

<details>
<summary>3. [Advanced] How do you handle quote-level highlighting in a RAG UI?</summary>

- **Concise Answer:** Extend `CitedAnswer` with `quotes: list[{doc_id, exact_quote}]` and verify both that `doc_id` is in `retrieved` and that `exact_quote` is a substring (normalized whitespace) of `doc.page_content`.
- **Go Deeper:** Substring verification gives users exact scroll-to-highlight anchors with zero hallucinated quotes.
- **Common Trap:** Expecting character-for-character match without normalizing whitespace/newlines first.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: RAG Chain vs Agentic RAG](./05-rag-chain-vs-agentic-rag.md) | [Module Index](./README.md) | [Next: Evaluating RAG](./07-evaluating-rag.md)
