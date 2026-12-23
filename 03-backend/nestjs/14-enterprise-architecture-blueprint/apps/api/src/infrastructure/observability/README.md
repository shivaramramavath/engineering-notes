# `src/infrastructure/observability/` — Logging, Metrics & Tracing

> Provides unified telemetry across HTTP, WebSockets, BullMQ workers, and database adapters.

```text
observability/
├── logging/    # Pino structured JSON logger + redaction (passwords, tokens) + correlationId
├── metrics/    # Prometheus / OTel counters & histograms (latency, cache hit ratio, queue depth)
└── tracing/    # OpenTelemetry SDK instrumentation propagating traceparent across HTTP & BullMQ
```

---

**Navigation:** [storage/](../storage/README.md) | [infrastructure/](../README.md)
