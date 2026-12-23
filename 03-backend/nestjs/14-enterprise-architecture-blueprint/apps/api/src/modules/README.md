# `src/modules/` — Feature-Based Business Modules

> Each folder inside `modules/` represents a cohesive **bounded context** (e.g., `auth/`, `users/`, `organizations/`, `notifications/`, `payments/`). Every module is structured internally using Clean / Hexagonal Architecture (`domain/`, `application/`, `infrastructure/`, `presentation/`).

## Module Isolation Rules
1. **Feature Isolation:** Each module owns its domain entities, use cases, schemas, and controllers.
2. **Explicit Exports:** A module exports **only** the Use Cases or Port interfaces other modules genuinely need — never export raw Mongoose models.
3. **No Circular Dependencies:** Modules communicate via `shared/application/contracts/` or domain/integration events (`infrastructure/messaging/events/`), never circular `forwardRef()` spaghetti.
4. **Reference Feature Walkthrough:** See [`users/`](./users/README.md) for the complete internal layout and NestJS DI wiring.

---

**Navigation:** [Blueprint Home](../../../../README.md) | [users/](./users/README.md)
