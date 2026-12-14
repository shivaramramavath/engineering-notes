# 01-core: Core LangChain Primitives (`00`–`15`)

> **Scope:** Dual-language (**Python & TypeScript**) foundations of LangChain v1.x: messages & multimodal content blocks, swappable chat model providers, parameters/retries, prompt templates, Runnables/LCEL composition, structured outputs, streaming, batching, tool calling, caching, callbacks, and error handling.
> **Prerequisites:** [`../00-setup/README.md`](../00-setup/README.md) (shared Python/TypeScript setup, `MODEL_NAME` config, and [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)).

---

## Module Index (`00`–`15`)

| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-messages-and-content-blocks.md`](./00-messages-and-content-blocks.md) | `SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`, `content_blocks` / `contentBlocks` | Complete |
| 01 | [`01-chat-models-and-providers.md`](./01-chat-models-and-providers.md) | Swappable provider interfaces, `init_chat_model` / `initChatModel` | Complete |
| 02 | [`02-model-parameters-retries-and-timeouts.md`](./02-model-parameters-retries-and-timeouts.md) | `temperature`, `max_tokens`, `timeout`, `max_retries`, `.with_retry()` / `.withRetry()` | Complete |
| 03 | [`03-prompt-templates.md`](./03-prompt-templates.md) | `ChatPromptTemplate`, `MessagesPlaceholder`, `.partial()` variables | Complete |
| 04 | [`04-runnables-and-lcel-and-where-it-fits.md`](./04-runnables-and-lcel-and-where-it-fits.md) | `Runnable`, `\|` / `.pipe()`, `RunnableParallel`, `RunnableLambda`, LCEL vs plain functions vs LangGraph | Complete |
| 05 | [`05-structured-output.md`](./05-structured-output.md) | `.with_structured_output()` (Pydantic v2 / Zod), `include_raw` / `includeRaw` | Complete |
| 06 | [`06-output-parsers.md`](./06-output-parsers.md) | String, JSON, and custom output parsers | Complete |
| 07 | [`07-tool-calling-basics.md`](./07-tool-calling-basics.md) | `.bind_tools()` / `.bindTools()`, tool call loops | Complete |
| 08 | [`08-streaming-and-events.md`](./08-streaming-and-events.md) | `.stream()`, `.astream()`, `astream_events` / `streamEvents` | Complete |
| 09 | [`09-multimodal-inputs.md`](./09-multimodal-inputs.md) | Images, audio, PDFs via standard content blocks | Complete |
| 10 | [`10-token-counting-and-message-trimming.md`](./10-token-counting-and-message-trimming.md) | Token accounting, `trim_messages` / `trimMessages` | Complete |
| 11 | [`11-caching-llm-calls.md`](./11-caching-llm-calls.md) | In-memory and Redis response caching | Complete |
| 12 | [`12-rate-limits-and-concurrency.md`](./12-rate-limits-and-concurrency.md) | `.batch()`, `max_concurrency`, rate-limit control | Complete |
| 13 | [`13-callbacks-and-tracing-hooks.md`](./13-callbacks-and-tracing-hooks.md) | Custom callback handlers and tracing hooks | Complete |
| 14 | [`14-async-patterns.md`](./14-async-patterns.md) | `asyncio`, `AbortSignal`, cooperative cancellation | Complete |
| 15 | [`15-errors-and-fallbacks.md`](./15-errors-and-fallbacks.md) | `.with_fallbacks()` / `.withFallbacks()`, circuit breakers | Complete |

---

## Learning Outcomes
After completing Part 1 (`00`–`05`), you will be able to:
1. Construct and inspect role-typed messages and normalized multimodal `content_blocks` / `contentBlocks` across Python and TypeScript.
2. Keep LLM providers swappable behind `Protocol` (Python) and `interface` (TypeScript) boundaries using `init_chat_model` / `initChatModel`.
3. Configure model parameters, timeouts, and `.with_retry()` / `.withRetry()` policies safely.
4. Compose reusable `ChatPromptTemplate` + `Runnable` pipelines and decide cleanly between LCEL, plain functions, and LangGraph.
5. Enforce typed structured outputs with Pydantic v2 and Zod, preserving raw messages and parsing diagnostics via `include_raw` / `includeRaw`.

---

**Navigation:** [Prev Module: 00-setup](../00-setup/README.md) | [LangChain Track](../README.md) | [Start: 00 Messages & Content Blocks](./00-messages-and-content-blocks.md)
