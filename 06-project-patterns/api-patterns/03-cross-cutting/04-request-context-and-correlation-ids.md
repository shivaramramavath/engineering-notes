# Request Context and Correlation IDs

- Accept or generate `X-Request-Id` / W3C `traceparent` at the API edge, attach it to all structured logs, Problem Details `traceId`, Outbox events, and outbound HTTP calls.
