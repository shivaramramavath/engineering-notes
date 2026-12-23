# `src/infrastructure/database/` — Database Connections, Migrations & Transactions

> Manages MongoDB/Mongoose connections, schema migrations, database health checks, and transaction/Unit-of-Work helpers.

```text
database/
├── mongodb/
│   ├── mongodb.module.ts       # Registers MongooseModule.forRootAsync using typed databaseConfig
│   ├── connection.factory.ts   # Configures connection pooling, retry/timeout options, and plugins
│   └── database.health.ts      # MongooseHealthIndicator for src/health/
├── migrations/                 # Idempotent schema/index migration scripts
└── transactions/               # MongoDB ClientSession / Unit-of-Work wrapper for multi-repo atomicity
```

**Rule:** Feature modules own their own Mongoose schemas and repository implementations inside `modules/<feature>/infrastructure/persistence/` and import `MongodbModule` only for connection infrastructure.

---

**Navigation:** [infrastructure/](../README.md) | [cache/](../cache/README.md)
