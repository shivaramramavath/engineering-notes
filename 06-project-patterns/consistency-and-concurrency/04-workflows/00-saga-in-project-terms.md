# Saga in Project Terms

> **Intent:** Coordinate multi-step workflows across external APIs or separate services (`ReserveStock -> ChargeCard -> CreateShipment`) without distributed 2PC locks.

- Run each step as a local ACID transaction; record step state (`PENDING -> RESERVED -> CHARGED`).
- On failure at step $k$, execute **idempotent compensating actions** ($C_{k-1} \dots C_1$) in reverse.
- See abstract pattern: [Saga Pattern](../../../08-solid-design-patterns/11-distributed-and-cloud-patterns/07-saga-pattern.md).
