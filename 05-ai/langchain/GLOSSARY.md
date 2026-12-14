# LangChain v1.x Glossary (`GLOSSARY.md`)

> A–Z reference of 55+ LangChain v1.x terms across Python and TypeScript, linked to the modules (`00`–`09`) where each concept is covered in depth.

---

## A
- **Agent Loop:** Iterative cycle where a model reasons, emits tool calls, receives `ToolMessage` results, and decides whether to continue or return a final answer ([`03-agents-and-tools`](./03-agents-and-tools/01-agents-with-the-current-constructor.md)).
- **Agentic RAG:** Retrieval pattern where an agent decides *when* and *how* to query one or more retriever tools instead of running a single fixed retrieval step ([`02-retrieval`](./02-retrieval/05-rag-chain-vs-agentic-rag.md)).
- **`AgentExecutor` (Legacy):** Deprecated v0.x agent runner replaced in LangChain v1.x by `create_agent` / `createAgent` ([`00-setup`](./00-setup/01-versions-and-migration-guide.md)).
- **`AgentMiddleware`:** Composable hook abstraction (`before_model`, `modify_model_request`, `after_model`, `wrap_tool_call`) for guardrails, summarization, and HITL ([`03-agents-and-tools`](./03-agents-and-tools/02-middleware-and-guardrails.md)).
- **`AIMessage`:** Message representing a model response, optionally carrying `tool_calls` and structured `content_blocks` ([`01-core`](./01-core/00-messages-and-content-blocks.md)).
- **`astream_events` / `streamEvents`:** Event-stream API emitting fine-grained lifecycle events (`on_chat_model_stream`, `on_tool_start`, etc.) across nested Runnables ([`01-core`](./01-core/08-streaming-and-events.md), [`09-cheatsheets`](./09-cheatsheets/01-streaming-events-and-migration.md)).

## B
- **`BaseChatModel`:** Abstract base class for chat model integrations in Python and TypeScript ([`01-core`](./01-core/01-chat-models-and-providers.md)).
- **`BaseRetriever`:** Standard retrieval interface accepting a query string and returning `list[Document]` / `Document[]` ([`02-retrieval`](./02-retrieval/04-retrievers.md)).
- **`batch` / `abatch`:** Concurrent execution method on `Runnable` objects with configurable `max_concurrency` ([`01-core`](./01-core/12-rate-limits-and-concurrency.md)).
- **`bind_tools` / `bindTools`:** Method on chat models that attaches tool schemas so the model can emit structured `tool_calls` ([`01-core`](./01-core/07-tool-calling-basics.md)).

## C
- **Callback Handler:** Observer interface (`BaseCallbackHandler` / `BaseCallbackHandlerInput`) for logging, metrics, and tracing lifecycle hooks ([`01-core`](./01-core/13-callbacks-and-tracing-hooks.md)).
- **`ChatPromptTemplate`:** Parameterized multi-role prompt builder supporting `system`, `human`, `ai`, and `MessagesPlaceholder` ([`01-core`](./01-core/03-prompt-templates.md)).
- **Checkpointer:** Persistence backend (`InMemorySaver` / `MemorySaver` / Postgres) that snapshots LangGraph/agent state per `thread_id` ([`04-memory`](./04-memory/00-chat-history-stores.md)).
- **Chunking (Text Splitting):** Dividing source `Document` objects into overlapping segments sized for embedding models and context windows ([`02-retrieval`](./02-retrieval/01-text-splitters-compared.md)).
- **`Command(resume=...)`:** LangGraph primitive used to resume an agent execution paused at an `interrupt` ([`03-agents-and-tools`](./03-agents-and-tools/03-human-in-the-loop-basics.md)).
- **`content_blocks`:** Unified structured representation of multimodal message parts (text, images, tool calls, reasoning) alongside raw `content` ([`01-core`](./01-core/00-messages-and-content-blocks.md)).
- **`create_agent` / `createAgent`:** Current LangChain v1.x agent constructor replacing `AgentExecutor` and `create_react_agent` ([`03-agents-and-tools`](./03-agents-and-tools/01-agents-with-the-current-constructor.md)).

## D
- **Dataset (LangSmith):** Versioned collection of input/reference-output examples used for offline evaluations and regression tests ([`05-production`](./05-production/00-langsmith-tracing-and-datasets.md)).
- **`Document`:** Standard container holding `page_content` (`pageContent` in TS) and a `metadata` dictionary/record ([`02-retrieval`](./02-retrieval/00-document-loaders.md)).

## E
- **Embeddings:** Dense vector representations of text produced by `Embeddings` implementations for semantic similarity search ([`02-retrieval`](./02-retrieval/02-embeddings.md)).

## F
- **Fake Chat Model (`GenericFakeChatModel` / `FakeListChatModel`):** Deterministic in-memory chat model for offline tests and CI without API keys ([`00-setup`](./00-setup/04-provider-interface-and-fake-model.md), [`05-production`](./05-production/02-testing-with-fakes.md)).
- **Fallback (`with_fallbacks` / `withFallbacks`):** Resilience wrapper that switches to backup models or chains when the primary fails ([`01-core`](./01-core/15-errors-and-fallbacks.md)).

## G
- **Guardrails:** Input, model-request, or output checks (often implemented via `AgentMiddleware`) that block PII leaks, unsafe tools, or prompt injection ([`03-agents-and-tools`](./03-agents-and-tools/02-middleware-and-guardrails.md), [`05-production`](./05-production/05-security-and-prompt-injection.md)).

## H
- **Human-in-the-Loop (HITL):** Pattern pausing agent execution before sensitive tool calls via `HumanInTheLoopMiddleware` and `interrupt` ([`03-agents-and-tools`](./03-agents-and-tools/03-human-in-the-loop-basics.md)).
- **`HumanMessage`:** Message representing user input in a conversation ([`01-core`](./01-core/00-messages-and-content-blocks.md)).

## I
- **`InMemorySaver` / `MemorySaver`:** Ephemeral in-process checkpointer suitable for local development and tests ([`04-memory`](./04-memory/00-chat-history-stores.md)).
- **`interrupt`:** LangGraph pause signal surfaced when HITL middleware or MCP elicitation requires external approval ([`03-agents-and-tools`](./03-agents-and-tools/03-human-in-the-loop-basics.md)).

## L
- **`langchain-classic`:** Python compatibility package housing deprecated v0.x APIs (`LLMChain`, `RetrievalQA`, `ConversationBufferMemory`) ([`00-setup`](./00-setup/01-versions-and-migration-guide.md)).
- **`langchain-core` / `@langchain/core`:** Foundational package defining `Runnable`, messages, prompts, tools, and output parsers ([`00-setup`](./00-setup/00-langchain-ecosystem-map.md)).
- **LangGraph:** Stateful graph runtime powering LangChain v1.x agents, checkpointers, and `interrupt` / `Command` workflows ([`03-agents-and-tools`](./03-agents-and-tools/07-memory-and-state-link-to-langgraph.md), [`../langgraph/README.md`](../langgraph/README.md)).
- **LangSmith:** Observability, tracing, prompt hub, and evaluation platform for LangChain and LangGraph ([`05-production`](./05-production/00-langsmith-tracing-and-datasets.md)).
- **LCEL (LangChain Expression Language):** Declarative `Runnable` composition syntax (`|` in Python, `.pipe()` in TypeScript) ([`01-core`](./01-core/04-runnables-and-lcel-and-where-it-fits.md)).

## M
- **MCP (Model Context Protocol):** Open protocol for exposing external tools/resources to agents via `langchain-mcp-adapters` / `@langchain/mcp-adapters` ([`03-agents-and-tools`](./03-agents-and-tools/04-mcp-tools-via-adapters.md), [`07-recipes`](./07-recipes/06-mcp-tool-client.md)).
- **`MessagesPlaceholder`:** Prompt slot that injects a dynamic list of conversation messages into a `ChatPromptTemplate` ([`01-core`](./01-core/03-prompt-templates.md)).
- **MMR (Maximal Marginal Relevance):** Retrieval ranking strategy balancing query relevance against result diversity ([`02-retrieval`](./02-retrieval/04-retrievers.md)).
- **`MODEL_NAME`:** Environment variable convention used across this track so model IDs are never hard-coded ([`00-setup`](./00-setup/05-environment-and-secrets.md)).

## O
- **Output Parser:** `Runnable` that transforms raw model text/messages into strings, JSON, or typed structures ([`01-core`](./01-core/06-output-parsers.md)).

## P
- **`piiRedactionMiddleware`:** Built-in middleware that masks sensitive entities before or after model invocation ([`03-agents-and-tools`](./03-agents-and-tools/02-middleware-and-guardrails.md)).
- **Prompt Injection:** Adversarial input attempting to override system instructions or exfiltrate data via tools ([`05-production`](./05-production/05-security-and-prompt-injection.md)).
- **`Protocol` / `interface` Boundary:** Language-native structural/nominal contracts keeping LLM providers, vector stores, and caches swappable ([`00-setup`](./00-setup/04-provider-interface-and-fake-model.md)).
- **Pydantic v2 / Zod:** Runtime schema validation libraries used in Python (`BaseModel`) and TypeScript (`z.object`) for structured output and tool args ([`01-core`](./01-core/05-structured-output.md)).

## R
- **RAG (Retrieval-Augmented Generation):** Grounding model responses in retrieved external `Document` chunks with optional citations ([`02-retrieval`](./02-retrieval/05-rag-chain-vs-agentic-rag.md), [`07-recipes`](./07-recipes/00-document-qa-with-citations.md)).
- **`recursion_limit` / `recursionLimit`:** Maximum step count protecting agent graphs from infinite tool-calling loops ([`03-agents-and-tools`](./03-agents-and-tools/08-loop-limits-and-agent-errors.md)).
- **Redis Cache / Queue:** Infrastructure pattern for caching LLM responses/embeddings and offloading async evals or ingestion ([`05-production`](./05-production/03-cost-latency-and-caching-with-redis.md), [`05-production`](./05-production/04-background-jobs-with-redis-queues.md)).
- **`Runnable`:** Core composable unit supporting `invoke`, `batch`, `stream`, `with_retry`, and `with_fallbacks` ([`01-core`](./01-core/04-runnables-and-lcel-and-where-it-fits.md)).
- **`RunnableParallel`:** Executes multiple `Runnable` branches concurrently on the same input and merges outputs into a dict/object ([`01-core`](./01-core/04-runnables-and-lcel-and-where-it-fits.md)).
- **`RunnableSequence`:** Sequential pipeline where each `Runnable`'s output feeds the next `Runnable`'s input ([`01-core`](./01-core/04-runnables-and-lcel-and-where-it-fits.md)).

## S
- **Structured Output (`with_structured_output` / `withStructuredOutput`):** Constraining a chat model to return schema-validated Pydantic v2 or Zod objects ([`01-core`](./01-core/05-structured-output.md)).
- **`SummarizationMiddleware` / `summarizationMiddleware`:** Middleware that condenses older conversation turns when token counts cross a threshold ([`04-memory`](./04-memory/01-summarisation-memory.md)).
- **`SystemMessage`:** High-priority instruction message setting persona, rules, and constraints ([`01-core`](./01-core/00-messages-and-content-blocks.md)).

## T
- **`thread_id`:** Configuration key (`configurable.thread_id`) isolating conversation state across sessions/users ([`04-memory`](./04-memory/02-session-management.md)).
- **`Tool` (`@tool` / `tool()`):** Callable function paired with a name, description, and Pydantic/Zod argument schema ([`03-agents-and-tools`](./03-agents-and-tools/00-tool-design-and-schemas.md)).
- **`ToolErrorMiddleware`:** Middleware hook that catches tool exceptions and formats safe recovery messages back to the model ([`03-agents-and-tools`](./03-agents-and-tools/02-middleware-and-guardrails.md)).
- **`ToolMessage`:** Message carrying the output (or error) of a tool execution linked by `tool_call_id` ([`01-core`](./01-core/00-messages-and-content-blocks.md)).
- **`trim_messages` / `trimMessages`:** Utility that slices message history to fit within a token or message-count budget ([`01-core`](./01-core/10-token-counting-and-message-trimming.md)).

## V
- **`VectorStore`:** Swappable interface for storing embeddings and executing similarity/MMR queries ([`02-retrieval`](./02-retrieval/03-vector-store-interface-and-adapters.md), [`06-integrations-guide`](./06-integrations-guide/01-vector-stores-quick-table.md)).

---

**Navigation:** [Track README](./README.md) | [Track Index](./INDEX.md) | [Roadmap](./ROADMAP.md) | [Contributing](./CONTRIBUTING.md) | [Interview Bank](./08-interview/README.md) | [Cheatsheets](./09-cheatsheets/README.md)
