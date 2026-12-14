# Multimodal Inputs (`content_blocks` / `contentBlocks`) (Dual-Language Framework Note)

> Send images, audio, and PDFs using LangChain v1 standard `content_blocks` / `contentBlocks`, choosing safely between URLs and base64 across providers.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain |
| **Level** | Intermediate |
| **Prerequisites** | [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md), [Streaming and Events](./08-streaming-and-events.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core >= 1.9.4`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/core >= 1.5.4`, Node 22 LTS, TS 5.x |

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
- **What It Is:** Instead of passing a plain string to `HumanMessage`, multimodal messages accept a list of structured content blocks (`text`, `image`, `audio`, `file`). LangChain v1 exposes a unified `content_blocks` (Python) / `contentBlocks` (TypeScript) representation that provider integrations translate into native wire formats.
- **Why It Exists:** Every provider formats media differently (OpenAI `image_url` / `input_audio`, Anthropic `image` / `document` with `source.type="base64"`, Gemini `inline_data` / `file_uri`). Standard content blocks keep application code provider-agnostic.
- **Base64 vs URL:**
  - **URL (`url`):** Smallest request payload and zero client-side encoding overhead, but the provider must be able to fetch the URL (no private VPC/localhost URLs) and some providers restrict URLs for PDFs or audio.
  - **Base64 (`base64` / `data` + `mime_type` / `mimeType`):** Works for private files and local uploads, but inflates payload size by ~33% and hits request body limits on large files (use provider File APIs for large PDFs/audio).
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    App["App: HumanMessage with content_blocks"] --> Adapter["Provider ChatModel Adapter"]
    Adapter -->|OpenAI| OAI["image_url / input_audio / file"]
    Adapter -->|Anthropic| ANT["image / document (base64 or url)"]
    Adapter -->|Gemini| GEM["inline_data / file_uri"]
```

---

## 3. Python Implementation
> **Setup:** Uses shared fake model pattern from [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

```python
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage, HumanMessage

mm_msg = HumanMessage(
    content=[
        {"type": "text", "text": "Summarize this image and PDF."},
        {"type": "image", "url": "https://example.com/chart.png"},
        {"type": "file", "base64": "JVBERi0xLjQK", "mime_type": "application/pdf"},
    ]
)

print("content_blocks types:", [b["type"] for b in mm_msg.content_blocks])

# Offline verification with fake chat model
fake_mm = GenericFakeChatModel(
    messages=iter([AIMessage(content="Chart shows +18% growth; PDF confirms Q4 targets.")])
)
print("Model reply:", fake_mm.invoke([mm_msg]).content)
```

**Observed Output (Python, scratch-verified):**
```text
content_blocks types: ['text', 'image', 'file']
```
*(Live provider multimodal calls require a real vision/audio-capable `MODEL_NAME` and API key: unverified without external service.)*

---

## 4. TypeScript Implementation
> **Setup:** Uses shared fake model pattern from [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { FakeListChatModel } from "@langchain/core/utils/testing";
import { HumanMessage } from "@langchain/core/messages";

const mmMsg = new HumanMessage({
  contentBlocks: [
    { type: "text", text: "Summarize this image and PDF." },
    { type: "image", url: "https://example.com/chart.png" },
    { type: "file", data: "JVBERi0xLjQK", mimeType: "application/pdf" },
  ],
});

console.log(
  "contentBlocks types:",
  mmMsg.contentBlocks.map((b) => b.type)
);

// Offline verification with fake chat model
const fakeMm = new FakeListChatModel({
  responses: ["Chart shows +18% growth; PDF confirms Q4 targets."],
});
console.log("Model reply:", (await fakeMm.invoke([mmMsg])).content);
```

**Observed Output (TypeScript, scratch-verified):**
```text
contentBlocks types: [ 'text', 'image', 'file' ]
```
*(Live provider multimodal calls require a real vision/audio-capable `MODEL_NAME` and API key: unverified without external service.)*

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Property Name** | `msg.content_blocks` | `msg.contentBlocks` | Snake_case vs camelCase |
| **Base64 & MIME Keys** | `{"type": "file", "base64": "...", "mime_type": "application/pdf"}` | `{ type: "file", data: "...", mimeType: "application/pdf" }` | Python uses `base64`/`mime_type`; TS standard block uses `data`/`mimeType` |
| **Provider Differences** | Same adapters per provider package | Same adapters per provider package | Audio/PDF support varies by `MODEL_NAME` (check provider docs) |
| **Feature Parity** | Full | Full | Both normalize legacy `content` lists into `content_blocks` / `contentBlocks` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep your media ingestion behind a `MediaPreprocessor` / `ChatModel` port (`Protocol` in Python, `interface` in TypeScript) that emits standard `content_blocks` / `contentBlocks`, isolating callers from provider-specific `image_url` vs `document` formats.
- **Caching & Queues:** Never store raw base64 payloads inside Redis chat-history keys—store blobs in object storage (S3/GCS), keep only content-addressed hashes/URIs in Redis, and offload heavy PDF/audio transcoding or OCR to a Redis-backed worker queue.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Passing `localhost` or presigned private URLs | Both | Provider API returns fetch timeout or 403 error | Use base64 (for small files) or provider File APIs |
| Omitting `mime_type` / `mimeType` on base64 blocks | Both | Provider rejects payload or misidentifies file format | Always include explicit MIME type (`image/png`, `application/pdf`, `audio/mp3`) |
| Sending large PDFs/audio inline as base64 | Both | Exceeds HTTP body limits or inflates token/latency cost | Extract text/pages first or upload via provider Files API |
| Mixing Python `base64` key in TS `contentBlocks` | TypeScript | Type error or missing payload at runtime | Use `data` and `mimeType` in TypeScript `contentBlocks` |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - The task requires visual understanding (charts, UI screenshots, scanned forms), native audio comprehension, or native PDF layout inspection.
- **Avoid / Simplify When:**
  - A PDF is pure selectable text—extract text with a document loader and send plain text to save cost and tokens.
  - You only need deterministic OCR/transcription at scale—use a dedicated OCR/ASR pipeline and feed text to the LLM.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] When should you use a URL vs base64 for multimodal inputs?</summary>

- **Concise Answer:** Use URLs when the media is publicly reachable and the provider supports URL fetching; use base64 for private/local files under payload size limits.
- **Go Deeper:** Base64 adds ~33% byte overhead and increases request latency; for large PDFs or audio files, provider File APIs (upload once, reference by `file_id`) are preferred.
- **Common Trap:** Passing an internal S3/VPC URL that the external LLM provider cannot reach.
</details>

<details>
<summary>2. [Intermediate] Why did LangChain v1 introduce content_blocks / contentBlocks alongside content?</summary>

- **Concise Answer:** `content` historically mixed plain strings with provider-specific dict formats (`image_url`, `tool_use`, `thinking`); `content_blocks` / `contentBlocks` provides a single normalized, typed representation across providers.
- **Go Deeper:** Reading `getattr(msg, "content_blocks", [])` (Python) or `msg.contentBlocks` (TS) works uniformly even when a model returns mixed reasoning, text, and tool blocks.
- **Common Trap:** Hardcoding OpenAI's `{"type": "image_url", "image_url": {"url": ...}}` format and then failing when switching `MODEL_NAME` to Anthropic or Gemini.
</details>

<details>
<summary>3. [Advanced] How do you prevent multimodal chat history from blowing up memory and token budgets?</summary>

- **Concise Answer:** Store media externally (object store), summarize or drop older media blocks before subsequent turns, and trim history with `trim_messages` / `trimMessages`.
- **Go Deeper:** Image/audio tokens are expensive and rarely needed verbatim 5 turns later; replace historical media blocks with a short text summary in state while keeping the original URI in metadata.
- **Common Trap:** Re-sending the same base64 PDF on every turn of a 10-turn conversation.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Streaming and Events](./08-streaming-and-events.md) | [Module Index](./README.md) | [Next: Token Counting and Message Trimming](./10-token-counting-and-message-trimming.md)
