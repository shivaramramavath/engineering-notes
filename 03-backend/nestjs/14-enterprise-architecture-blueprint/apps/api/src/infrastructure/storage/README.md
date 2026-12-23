# `src/infrastructure/storage/` — Object & Blob Storage Adapter

> Wraps S3 / MinIO / GCS SDKs behind a storage port for presigned upload/download URLs, multipart uploads, and object deletion.

- Keeps AWS/S3 SDK types out of business modules.
- Enforces bucket naming, MIME/size validation, and key prefixing (`tenants/{orgId}/...`) in one place.

---

**Navigation:** [email/](../email/README.md) | [observability/](../observability/README.md)
