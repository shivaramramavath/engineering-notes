# `src/shared/common/` — NestJS Cross-Cutting Transport Utilities

> NestJS-aware request/response primitives shared across presentation layers.

| Folder | Responsibility |
| :--- | :--- |
| `constants/` | Global header keys, metadata keys, injection constants. |
| `decorators/` | Custom parameter/route decorators (`@CurrentUser()`, `@Public()`, `@Roles()`). |
| `enums/` | Truly global enums (e.g., `Environment`, `SortOrder`). |
| `filters/` | Global exception filters mapping `DomainException` -> structured HTTP/WS error responses. |
| `guards/` | Global/reusable auth & RBAC guards. |
| `interceptors/` | Request logging, correlation ID, timeout, and response-envelope interceptors. |
| `pipes/` | Custom validation/parsing pipes (e.g., `ObjectIdPipe`, `ZodValidationPipe`). |
| `utils/` | Pure, stateless helper functions. |

---

**Navigation:** [shared/application/](../application/README.md) | [shared/kernel/](../kernel/README.md)
