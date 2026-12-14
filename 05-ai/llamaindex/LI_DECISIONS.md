# LlamaIndex Track Decisions (`LI_DECISIONS.md`)

| ID | Decision | Rationale | Alternative Considered |
| :--- | :--- | :--- | :--- |
| LI-ADR-001 | Verify all offline Python & TS examples in `E:\Learning\LI-scratch\` using `MockLLM` / `MockEmbedding` (Python) and interface-conforming fake LLM/embedder + `llamaindex` / `@llamaindex/workflow` (TS); mark LlamaParse, Docker vector DBs, Redis, and live LLM judges `"unverified (requires API key / external service)"`. | Ensures deterministic offline verification without paid keys or Docker containers. | Requiring live OpenAI/LlamaCloud keys. |
| LI-ADR-002 | Document `LlamaIndexTS` upstream deprecation/archive status (`0.12.x`) honestly in `00-setup/01-python-vs-typescript-feature-parity-table.md` and in every topic note's parity section, providing TS `interface`-backed equivalents or hybrid FastAPI-service patterns where TS lacks native support. | Fulfills the prompt's honest parity requirement and prevents learners from assuming 1:1 parity. | Pretending TS has `PropertyGraphIndex` or `BM25Retriever`. |
| LI-ADR-003 | Render references to removed `05-ai/rag/` as plain text `` `05-ai/rag/` (planned) `` so relative links stay 100% valid. | Keeps link checks at `0` errors. | Adding dead links to `../rag/`. |
