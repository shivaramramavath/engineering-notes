# `modules/users/application/` — Use Cases & Ports

> Orchestrates business workflows (`create-user`, `get-user`, `update-user`, `delete-user`) using Domain entities and **Port interfaces** instead of concrete databases or caches.

```text
application/
├── use-cases/                      # One use case per business operation (no 1,000-line UserService!)
│   ├── create-user/
│   │   ├── create-user.use-case.ts
│   │   ├── create-user.command.ts
│   │   └── create-user.handler.ts
│   ├── get-user/
│   │   └── get-user.use-case.ts
│   ├── update-user/
│   │   └── update-user.use-case.ts
│   └── delete-user/
│       └── delete-user.use-case.ts
├── interfaces/                     # Outbound Ports + DI Symbol tokens (user.tokens.ts)
│   ├── user.repository.port.ts
│   ├── user-cache.port.ts
│   └── event-publisher.port.ts
├── dto/                            # Application-level input/output contracts
├── mappers/                        # Domain <-> Application DTO mappers
└── services/                       # Coordinating application services (only when genuinely needed)
```

## Dependency Inversion Sketch
```typescript
// application/interfaces/user.repository.port.ts
export const USER_REPOSITORY = Symbol('USER_REPOSITORY');

export interface UserRepositoryPort {
  create(user: User): Promise<User>;
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
  update(user: User): Promise<User>;
  delete(id: string): Promise<void>;
}

// application/use-cases/create-user/create-user.use-case.ts
@Injectable()
export class CreateUserUseCase {
  constructor(
    @Inject(USER_REPOSITORY)
    private readonly userRepository: UserRepositoryPort,
  ) {}
}
```

---

**Navigation:** [domain/](../domain/README.md) | [infrastructure/](../infrastructure/README.md)
