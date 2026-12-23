# `modules/users/` — Internal Feature Architecture (Ports & Adapters)

> Reference Clean / Hexagonal layout for a single NestJS feature module. Every business feature (`auth/`, `organizations/`, `payments/`, etc.) follows this same 4-layer structure.

```text
modules/users/
├── users.module.ts     # NestJS DI wiring: binds Symbol tokens to concrete infrastructure adapters
├── domain/             # Pure business rules, Entities, Value Objects, Events, Exceptions
├── application/        # One-operation Use Cases, Ports (*Port), DI tokens, DTOs, Mappers
├── infrastructure/     # MongoDB persistence, Redis cache adapter, BullMQ/Event publisher
└── presentation/       # REST Controllers, Request/Response DTOs, WebSocket Gateway, Consumers
```

## Layer Summary

| Layer | Responsibility | Guide |
| :--- | :--- | :--- |
| **Domain** | Business rules, entities, value objects (zero NestJS/DB imports) | [domain/README.md](./domain/README.md) |
| **Application** | Use cases, workflows, and Port interfaces | [application/README.md](./application/README.md) |
| **Infrastructure** | MongoDB, Redis, queues, and external adapters implementing Ports | [infrastructure/README.md](./infrastructure/README.md) |
| **Presentation** | REST controllers, WebSockets, queue consumers | [presentation/README.md](./presentation/README.md) |

## Module DI Wiring (`users.module.ts`)
```typescript
@Module({
  providers: [
    CreateUserUseCase,
    { provide: USER_REPOSITORY, useClass: MongoUserRepository },
  ],
  exports: [CreateUserUseCase],
})
export class UsersModule {}
```
Swapping MongoDB for PostgreSQL only requires writing `PostgresUserRepository implements UserRepositoryPort` and changing `useClass` in `users.module.ts`.

---

**Navigation:** [modules/](../README.md) | [domain/](./domain/README.md)
