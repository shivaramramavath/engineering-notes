# `src/shared/domain/` — Shared Domain Building Blocks

> Framework-free base classes (`entities/`, `value-objects/`, `events/`, `exceptions/`) inherited by business modules.

- `entities/`: Base `Entity<TId>` with identity equality.
- `value-objects/`: Base `ValueObject<TProps>` with structural equality and immutability.
- `events/`: Base `DomainEvent` interface (`eventId`, `occurredAt`, `aggregateId`).
- `exceptions/`: Base `DomainException` hierarchy mapped to HTTP/WS status codes in `shared/common/filters/`.

---

**Navigation:** [shared/](../README.md) | [shared/application/](../application/README.md)
