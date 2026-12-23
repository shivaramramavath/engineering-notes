# `modules/users/infrastructure/` — Feature Adapters

> Implements the Application Ports (`UserRepositoryPort`, `UserCachePort`, `EventPublisherPort`) using concrete technologies (Mongoose/MongoDB, Redis, BullMQ/EventBus).

```text
infrastructure/
├── persistence/
│   ├── schemas/
│   │   └── user.schema.ts              # Mongoose @Schema() definition (stays out of domain!)
│   ├── repositories/
│   │   └── mongo-user.repository.ts    # Implements UserRepositoryPort via @InjectModel()
│   └── mappers/
│       └── user-persistence.mapper.ts  # Converts UserDocument <-> User domain entity
├── cache/
│   └── redis-user.cache.ts             # Implements UserCachePort using infrastructure/cache/
└── messaging/
    └── user-event.publisher.ts         # Implements EventPublisherPort via infrastructure/messaging/
```

## Rules
- Persistence schemas (`UserDocument`) **never leak** into `application/` or `presentation/` — always map back to `User` domain entities via `UserPersistenceMapper`.
- Dependencies point **inward**: `infrastructure/` imports from `application/` and `domain/`, never the reverse.

---

**Navigation:** [application/](../application/README.md) | [presentation/](../presentation/README.md)
