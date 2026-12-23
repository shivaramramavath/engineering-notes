# `src/shared/` — Cross-Cutting Primitives (Strict Anti-Bloat Rule)

> Holds genuinely reusable, cross-cutting primitives used by multiple modules. **Warning:** Never turn `shared/` into a dumping ground for business logic from unrelated modules.

## Subfolders

| Subfolder | Responsibility | Guide |
| :--- | :--- | :--- |
| `domain/` | Base `Entity`, `ValueObject`, `DomainEvent`, and base `DomainException` classes (zero NestJS imports). | [domain/README.md](./domain/README.md) |
| `application/` | Shared cross-module `interfaces/` and integration `contracts/` so modules communicate without importing each other's internals. | [application/README.md](./application/README.md) |
| `common/` | NestJS transport cross-cutting utilities: `constants/`, `decorators/`, `enums/`, `filters/`, `guards/`, `interceptors/`, `pipes/`, `utils/`. | [common/README.md](./common/README.md) |
| `kernel/` | Framework-agnostic functional/data primitives: `result/` (`Result<T, E>`), `pagination/`, `types/`. | [kernel/README.md](./kernel/README.md) |

---

**Navigation:** [Blueprint Home](../../../../README.md) | [infrastructure/](../infrastructure/README.md)
