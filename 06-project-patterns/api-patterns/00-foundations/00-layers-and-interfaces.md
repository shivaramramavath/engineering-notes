# Layers and Interfaces (Controller, Service, Repository Ports)

- **Controller (Transport Adapter):** Parses HTTP/RPC input, validates schema, calls Service, maps `Result` → HTTP status + DTO. Zero SQL!
- **Service (Use Case):** Orchestrates domain rules + `INTERFACE` ports (`UserRepository`, `Queue`, `Clock`).
- **Repository (Persistence Adapter):** Implements `INTERFACE` via 1-DB-hit SQL/store queries.
