# `modules/users/presentation/` — Transport Layer (HTTP, WebSocket, Consumers)

> Thin delivery layer that translates external transport protocols (REST, Socket.IO, queue messages) into Application Use Case calls.

```text
presentation/
├── http/
│   ├── controllers/
│   │   └── users.controller.ts     # Route decorators, Swagger, calls CreateUserUseCase / GetUserUseCase
│   ├── dto/
│   │   ├── create-user.request.ts  # class-validator / Zod transport validation
│   │   └── update-user.request.ts
│   └── responses/                  # Serialized HTTP response shapes
├── websocket/
│   └── users.gateway.ts            # Real-time Socket.IO event handlers
└── consumers/                      # Feature-specific queue/event consumers delegating to Use Cases
```

## Rules
- **No business logic in controllers.**
- **No database queries in controllers** (never inject `@InjectModel()` here).
- Controllers only validate input, invoke a Use Case, and format the response.

---

**Navigation:** [infrastructure/](../infrastructure/README.md) | [users/](../README.md)
