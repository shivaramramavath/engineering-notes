# Citation-First Research Assistant (Production Pattern Recipe)

> Enforce verifiable `[doc_id]` source citations on every research answer by extracting `source_nodes` metadata (`doc_id`, `title`, `page`) and running a deterministic citation verification gate that flags fabricated IDs.

| Metadata | Value |
| :--- | :--- |
| **Track** | llamaindex |
| **Level** | Intermediate |
| **Prerequisites** | [`../02-rag/07-metadata-filtering-and-auto-retrieval.md`](../02-rag/07-metadata-filtering-and-auto-retrieval.md), [`../02-rag/10-evaluation-modules.md`](../02-rag/10-evaluation-modules.md) |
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
- **Scenario:** An LLM synthesizing a research summary may hallucinate plausible-looking citations like `[fake-99]` that were never in the retrieved context.
- **Success Criteria:**
  - Every `Document` carries `doc_id`, `title`, and `page` metadata.
  - A post-generation verifier (`verify_citations` / `verifyCitations`) partitions cited IDs into `verified` (present in `source_nodes`) and `unverified` (hallucinated).

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    Q["Research Query"] --> QE["QueryEngine (top_k=2)"]
    QE -->|"answer + source_nodes"| Gate["Citation Verifier (allowlist = source_nodes.doc_id)"]
    Gate -->|"unverified == []"| Pass["Return Answer + Verified Metadata"]
    Gate -->|"unverified != []"| Reject["Strip / Retry / Flag Hallucinated Citations"]
```

---

## 3. Components & Interfaces Used
- **Shared Setup:** [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).
- **Python & TypeScript (Full Parity):** `Document` metadata, `VectorStoreIndex.as_query_engine` / `asQueryEngine`, `source_nodes` / `sourceNodes`, and regex + set-membership verification.

---

## 4. Step-by-Step Implementation

### Step 1: Python Implementation
```python
import re
from dataclasses import dataclass

from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM

Settings.llm = MockLLM(max_tokens=24)
Settings.embed_model = MockEmbedding(embed_dim=8)


@dataclass(frozen=True)
class CitationReport:
    verified_ids: list[str]
    unverified_ids: list[str]


def verify_citations(answer_text: str, allowed_ids: set[str]) -> CitationReport:
    cited = re.findall(r"\[([a-zA-Z0-9_-]+)\]", answer_text)
    return CitationReport(
        verified_ids=[c for c in cited if c in allowed_ids],
        unverified_ids=[c for c in cited if c not in allowed_ids],
    )


index = VectorStoreIndex.from_documents([
    Document(
        text="PostgreSQL MVCC keeps tuple versions for snapshot isolation.",
        metadata={"doc_id": "pg-mvcc-01", "title": "PG Internals", "page": 14},
    ),
    Document(
        text="B-Tree indexes support range scans and equality predicates.",
        metadata={"doc_id": "pg-btree-02", "title": "Index Guide", "page": 3},
    ),
])
resp = index.as_query_engine(similarity_top_k=2).query("How does PostgreSQL snapshot isolation work?")
allowed = {n.node.metadata["doc_id"] for n in resp.source_nodes}
draft_answer = "Snapshot isolation relies on MVCC tuple versions [pg-mvcc-01] and not [fake-99]."
report = verify_citations(draft_answer, allowed)
print("R05_PY_OK:", "allowed=", sorted(allowed), "verified=", report.verified_ids, "unverified=", report.unverified_ids)
```

### Step 2: TypeScript Implementation
```typescript
import { Document, Settings, VectorStoreIndex } from "llamaindex";
import { FakeEmbedding, FakeLLM } from "./fake_providers.mts";

Settings.llm = new FakeLLM("mock-llm");
Settings.embedModel = new FakeEmbedding(8);

function verifyCitations(answerText: string, allowedIds: Set<string>) {
  const cited = [...answerText.matchAll(/\[([a-zA-Z0-9_-]+)\]/g)].map((m) => m[1]!);
  return {
    verifiedIds: cited.filter((id) => allowedIds.has(id)),
    unverifiedIds: cited.filter((id) => !allowedIds.has(id)),
  };
}

const index = await VectorStoreIndex.fromDocuments([
  new Document({
    text: "PostgreSQL MVCC keeps tuple versions for snapshot isolation.",
    metadata: { doc_id: "pg-mvcc-01", title: "PG Internals", page: 14 },
  }),
  new Document({
    text: "B-Tree indexes support range scans and equality predicates.",
    metadata: { doc_id: "pg-btree-02", title: "Index Guide", page: 3 },
  }),
]);
const resp = await index
  .asQueryEngine({ similarityTopK: 2 })
  .query({ query: "How does PostgreSQL snapshot isolation work?" });
const allowed = new Set((resp.sourceNodes ?? []).map((n) => String(n.node.metadata.doc_id)));
const draft = "Snapshot isolation relies on MVCC tuple versions [pg-mvcc-01] and not [fake-99].";
const report = verifyCitations(draft, allowed);
console.log(
  "R05_TS_OK:",
  "allowed=",
  [...allowed].sort(),
  "verified=",
  report.verifiedIds,
  "unverified=",
  report.unverifiedIds,
);
```

---

## 5. Verification & Expected Output
Verified offline in `E:\Learning\LI-scratch\`:

```text
R05_PY_OK: allowed= ['pg-btree-02', 'pg-mvcc-01'] verified= ['pg-mvcc-01'] unverified= ['fake-99']
R05_TS_OK: allowed= [ 'pg-btree-02', 'pg-mvcc-01' ] verified= [ 'pg-mvcc-01' ] unverified= [ 'fake-99' ]
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Fabricated citation ID (`[fake-99]`) | User trusts non-existent source | Reject/strip unverified IDs and trigger a single repair prompt with `allowed` IDs |
| Missing `doc_id` in node metadata | Verifier throws `KeyError` / `undefined` | Enforce `doc_id` presence in ingestion validation before indexing |
| Answer has zero citations | Unverifiable claims | Require at least one `[doc_id]` per paragraph or fall back to `"Insufficient evidence"` |

---

## 7. Performance, Cost & Caching
- **Caching:** Cache `(query_hash, corpus_version)` verified answers + citation payloads in Redis (`CachePort`) so repeated research lookups return instantly.
- **Queues:** Push citation-audit failures and `FaithfulnessEvaluator` checks to a Redis queue for async quality monitoring.

---

## 8. Related Recipes & Further Reading
- [RAG Evaluation Note](../02-rag/10-evaluation-modules.md)
- [Interview Prep Module](../06-interview/README.md)

---

**Navigation:** [Prev: 04 - Workflow-Based Support Agent](./04-workflow-based-support-agent.md) | [Module Index](./README.md) | [Next: Interview Prep](../06-interview/README.md)
