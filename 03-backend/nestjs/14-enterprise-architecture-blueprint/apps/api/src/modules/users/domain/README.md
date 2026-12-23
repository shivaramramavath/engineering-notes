# `modules/users/domain/` — Pure Business Core

> **Zero NestJS, zero Mongoose, zero Redis.** Pure TypeScript expressing the core business invariants of `users`.

```text
domain/
├── entities/
│   └── user.entity.ts              # Rich entity enforcing invariants (e.g., activate(), changeEmail())
├── value-objects/
│   └── email.vo.ts                 # Immutable, self-validating Email value object
├── repositories/
│   └── user.repository.interface.ts # Domain-level repository contract (if owned by domain)
├── services/
│   └── user-domain.service.ts      # Pure domain logic spanning multiple entities
├── events/
│   └── user-created.event.ts       # Immutable domain event emitted on user creation
├── exceptions/
│   └── user-not-found.exception.ts # Domain exception (independent of HTTP status codes)
└── enums/
    └── user-status.enum.ts         # Domain lifecycle states (PENDING, ACTIVE, SUSPENDED)
```

## Rules
- Never import `@nestjs/*`, `mongoose`, `ioredis`, or `class-validator` here.
- Unit-testable with plain Jest/Vitest without spinning up `Test.createTestingModule()`.

---

**Navigation:** [users/](../README.md) | [application/](../application/README.md)
