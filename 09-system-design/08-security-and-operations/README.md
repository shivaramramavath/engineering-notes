# Module 08: Security & Operations

> Designing production systems that remain **secure, observable, auditable, and operable** under 10x–100x traffic spikes, credential storms, logging explosions, and high-stakes deployments.

---

## Learning Outcomes
By completing this module, you will be able to:
- Architect **high-scale authentication and authorization** (stateless JWTs, JWKS caching, Bloom-filter revocation, RBAC/ABAC/ReBAC) without creating an auth-DB bottleneck or login storm meltdown.
- Design **Zero Trust networks with mTLS** (SPIFFE/SPIRE identities, sidecar/eBPF meshes, TLS 1.3 session resumption) and **envelope-encrypted secrets & key rotation** that survive 100x fleet cold starts.
- Build **tamper-evident audit logging** and **encryption at rest/in transit** pipelines that satisfy compliance (SOC 2, PCI-DSS, GDPR) without blocking the hot request path.
- Operate **metrics, logs, and distributed tracing** at scale—preventing cardinality explosions, outage-induced log storms, and tail-sampling OOMs.
- Define **SLIs, SLOs, SLAs, and multi-window error-budget burn-rate alerts**, pair them with actionable **runbooks**, and execute **safe deployments and instant rollbacks**.

---

## Prerequisites & Cross-References
- **Module 07 (Reliability & Unexpected Traffic):** [`../07-reliability-and-unexpected-traffic/README.md`](../07-reliability-and-unexpected-traffic/README.md) — Load shedding, circuit breakers, retry storms, and spike playbooks.
- **Auth Implementation Patterns:** [`../../06-project-patterns/auth/README.md`](../../06-project-patterns/auth/README.md) — JWT, OAuth2, session, and RBAC recipes.
- **DevOps & Infrastructure (Nginx, Docker, AWS, Linux):** [`../../04-devops/README.md`](../../04-devops/README.md)
- **CS & System Design Summary:** [`../../07-cs-fundamentals/system-design-fundamentals/README.md`](../../07-cs-fundamentals/system-design-fundamentals/README.md)

---

## Module Contents (10 Notes)

### Part 1: Security, Identity & Compliance (`00`–`04`)
| # | Topic | Level | Focus | Status |
| :-: | :--- | :--- | :--- | :-: |
| `00` | [Authentication & Authorization at Scale](./00-authentication-and-authorization-at-scale.md) | Intermediate | JWT vs opaque tokens, JWKS caching, Bloom revocation, RBAC/ABAC/ReBAC, auth storms | Complete |
| `01` | [Zero Trust & mTLS](./01-zero-trust-and-mtls.md) | Advanced | BeyondCorp/SPIFFE, sidecar vs eBPF mTLS, TLS 1.3 resumption, reconnect storms | Complete |
| `02` | [Secrets Management & Key Rotation](./02-secrets-management-and-key-rotation.md) | Intermediate | Vault/KMS leases, dual-key zero-downtime rotation, cold-start thundering herd | Complete |
| `03` | [Encryption at Rest & in Transit](./03-encryption-at-rest-and-in-transit.md) | Intermediate | Envelope encryption (KEK/DEK), TLS 1.3, crypto-shredding, KMS quota math | Complete |
| `04` | [Audit Logging & Compliance](./04-audit-logging-and-compliance.md) | Intermediate | Append-only WORM storage, Merkle hash chains, PII redaction, 7-year sizing | Complete |

### Part 2: Observability, SLOs & Production Operations (`05`–`09`)
| # | Topic | Level | Focus | Status |
| :-: | :--- | :--- | :--- | :-: |
| `05` | [Observability: Metrics, Logs & Traces](./05-observability-metrics-logs-traces.md) | Intermediate | Three pillars + OpenTelemetry, cardinality bombs, outage log-storm shedding | Complete |
| `06` | [Distributed Tracing & Context Propagation](./06-distributed-tracing-and-context-propagation.md) | Advanced | W3C `traceparent`, head vs tail sampling, 30s collector RAM math, async queues | Complete |
| `07` | [SLIs, SLOs, SLAs & Error Budgets](./07-slis-slos-slas-and-error-budgets.md) | Intermediate | Nines math, good-events/valid-events SLIs, error budget freeze policies | Complete |
| `08` | [Alerting, Runbooks & Incident Management](./08-alerting-runbooks-and-incident-management.md) | Intermediate | Multi-window multi-burn-rate alerts, ICS roles, blameless postmortems | Complete |
| `09` | [Deployment Strategies & Rollbacks](./09-deployment-strategies-and-rollbacks.md) | Intermediate | Blue-green, canary sample-size math, rolling surge, DB expand-contract | Complete |

---

**Navigation:** [Prev: Module 07](../07-reliability-and-unexpected-traffic/README.md) | [Next: 00 Authentication & Authorization at Scale](./00-authentication-and-authorization-at-scale.md)
