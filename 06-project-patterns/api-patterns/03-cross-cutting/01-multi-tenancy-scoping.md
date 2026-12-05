# Multi-Tenancy Scoping

- Derive `tenantId` from the **verified auth session/token** (or verified path org membership), never from an unverified request body field!
- Enforce `WHERE tenant_id = :auth_tenant_id` in every repository query + optional PostgreSQL RLS.
