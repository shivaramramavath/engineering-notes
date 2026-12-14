# 06-integrations-guide: Providers, Vector Stores, Toolkits & Component Selection (`00`–`03`)

> **Scope:** Dual-language (**Python & TypeScript**) quick-reference tables and architectural decision matrices for LangChain v1.x integrations: chat/embedding providers, vector stores, toolkits & MCP adapters, and framework/component selection.
> **Prerequisites:** [`../02-retrieval/README.md`](../02-retrieval/README.md) and [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) (`MODEL_NAME` configuration and swappable `Protocol` / `interface` boundaries).

---

## Module Index (`00`–`03`)

| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-providers-quick-table.md`](./00-providers-quick-table.md) | OpenAI, Anthropic, Google GenAI, Ollama, Bedrock, Azure — Python & TS packages, structured output, streaming, `MODEL_NAME` rule | Complete |
| 01 | [`01-vector-stores-quick-table.md`](./01-vector-stores-quick-table.md) | In-memory, pgvector, Qdrant, Chroma, Pinecone — Python & TS packages, hybrid search & metadata filtering | Complete |
| 02 | [`02-tools-and-toolkits-quick-table.md`](./02-tools-and-toolkits-quick-table.md) | MCP adapters, SQL, HTTP/API, search, sandboxed code execution — Python & TS packages and safety boundaries | Complete |
| 03 | [`03-choosing-components.md`](./03-choosing-components.md) | Decision matrix for picking providers, vector stores, and frameworks (LangChain vs LangGraph vs LlamaIndex) | Complete |

---

## Learning Outcomes
After completing `06-integrations-guide/`, you will be able to:
1. Select the right Python and TypeScript integration packages for major LLM providers without hard-coding model IDs or coupling business logic to vendor SDKs.
2. Compare vector stores (`InMemory`, `pgvector`, `Qdrant`, `Chroma`, `Pinecone`) on hybrid search, metadata filtering, and operational footprint.
3. Choose between MCP adapters, typed HTTP/SQL tools, search APIs, and sandboxed code execution with strict security boundaries.
4. Justify architectural choices across **LangChain**, **LangGraph**, and **LlamaIndex** in system design reviews and interviews.

---

**Navigation:** [Prev Module: 05-testing-evals](../05-testing-evals/README.md) | [LangChain Track](../README.md) | [Start: 00 Providers Quick Table](./00-providers-quick-table.md)
