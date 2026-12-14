# AI in Applications Blockers (`AIA_BLOCKERS.md`)

> External services (Docker Redis / BullMQ / arq / Celery workers, Docker Postgres/pgvector, live gRPC servers, OTLP collector, LangSmith cloud, paid LLM API keys) are not running in the offline local scratch environment:
> - All HTTP endpoints (FastAPI + Express), SSE streams, port contract tests (fake vs in-memory/sklearn adapters), `onnxruntime-node`, and composition workflows are verified offline in `E:\Learning\AIA-scratch\`.
> - Live Redis, BullMQ/arq/Celery workers, pgvector, gRPC transport, and OTLP/LangSmith cloud exports are marked `"unverified (requires external service)"`.
