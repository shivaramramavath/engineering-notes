# Batch Structured Extraction Pipeline (Production Pattern Recipe)

> Concurrent document-to-schema extraction pipeline using `RunnableLambda.batch()` with `max_concurrency` bounds and Pydantic v2 / Zod validation.

| Metadata | Value |
| :--- | :--- |
| **Track** | langchain |
| **Level** | Intermediate |
| **Prerequisites** | [`../01-core/README.md`](../01-core/README.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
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
- **Scenario:** Back-office ingestion receives hundreds of unstructured invoices/receipts and must extract validated `(vendor, amount, currency)` records without exceeding provider rate limits.
- **Success Criteria:**
  - Bounded concurrency (`max_concurrency=2` / `maxConcurrency: 2`) via `RunnableLambda.batch()`.
  - Strict schema validation (`amount > 0`, `currency in {"USD", "EUR"}`) on every extracted record.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    Docs[Raw Text Batch] --> Queue[(Redis Ingestion Queue)]
    Queue --> Run[RunnableLambda.batch max_concurrency=N]
    Run --> Model[ChatProvider]
    Model --> Val[Pydantic v2 / Zod Parse]
    Val -->|Valid| DB[(Structured Store)]
    Val -->|Invalid| DLQ[(Dead-Letter Queue)]
```

---

## 3. Components & Interfaces Used
- **Shared Setup:** [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) (`ChatProvider`, `FakeChatProvider`).
- **Interfaces:** `RunnableLambda`, `.batch()` with `max_concurrency` / `maxConcurrency`, Pydantic `BaseModel` / Zod `z.object`.

---

## 4. Step-by-Step Implementation

### Step 1: Python Implementation (`RunnableLambda.batch` + Pydantic v2)

```python
from collections.abc import Sequence
from typing import Literal
from langchain_core.language_models.chat_models import BaseChatModel
from langchain_core.messages import HumanMessage
from langchain_core.runnables import RunnableLambda
from pydantic import BaseModel, Field


class InvoiceRecord(BaseModel):
    vendor: str
    amount: float = Field(gt=0)
    currency: Literal["USD", "EUR"]


def extract_batch(model: BaseChatModel, raw_texts: list[str]) -> Sequence[InvoiceRecord]:
    def extract_one(text: str) -> InvoiceRecord:
        msg = model.invoke([HumanMessage(content=f"Extract invoice JSON: {text}")])
        return InvoiceRecord.model_validate_json(str(msg.content))

    pipeline = RunnableLambda(extract_one)
    return pipeline.batch(raw_texts, config={"max_concurrency": 2})
```

### Step 2: TypeScript Implementation (`RunnableLambda.batch` + Zod)

```typescript
import type { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { HumanMessage } from "@langchain/core/messages";
import { RunnableLambda } from "@langchain/core/runnables";
import { z } from "zod";

const InvoiceSchema = z.object({
  vendor: z.string(),
  amount: z.number().positive(),
  currency: z.enum(["USD", "EUR"]),
});

export async function extractBatch(model: BaseChatModel, rawTexts: string[]) {
  const extractOne = RunnableLambda.from(async (text: string) => {
    const msg = await model.invoke([new HumanMessage(`Extract invoice JSON: ${text}`)]);
    return InvoiceSchema.parse(JSON.parse(String(msg.content)));
  });

  return extractOne.batch(rawTexts, { maxConcurrency: 2 });
}
```

---

## 5. Verification & Expected Output

**Observed Output (Python `3.14.0` + `langchain-core 1.9.4`, scratch-verified offline):**
```text
=== Recipe 04: Structured Extraction Pipeline ===
Extracted batch: [{'vendor': 'Acme Cloud', 'amount': 199.5, 'currency': 'USD'}, {'vendor': 'EuroHost', 'amount': 89.0, 'currency': 'EUR'}]
```

**Observed Output (TypeScript `vitest` on Node `v24.11.1`, scratch-verified offline):**
```text
ts_04_batch: [{"vendor":"Acme Cloud","amount":199.5,"currency":"USD"},{"vendor":"EuroHost","amount":89,"currency":"EUR"}]
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| **Provider 429 rate limits on large batches** | Partial batch failure | Cap `max_concurrency` and wrap `model` with `.with_retry()` |
| **One malformed record aborts whole batch** | Lost progress on valid items | Use `return_exceptions=True` (Py) / `returnExceptions: true` (TS) and route failures to DLQ |
| **Schema drift over time** | Silent wrong field types | Version schemas (`InvoiceRecordV1`) and validate in CI against golden fixtures |

---

## 7. Performance, Cost & Caching
- **Caching:** Hash each document (`sha256(text) + schema_version`) in Redis so re-processed files skip LLM extraction.
- **Queues:** Split >100-document jobs into chunks dispatched via a Redis-backed worker queue.

---

## 8. Related Recipes & Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- Prev: [03-research-assistant.md](./03-research-assistant.md) | Next: [05-streaming-chat-api.md](./05-streaming-chat-api.md)

---

**Navigation:** [Prev: Research Assistant](./03-research-assistant.md) | [Module Index](./README.md) | [Next: Streaming Chat API](./05-streaming-chat-api.md)
