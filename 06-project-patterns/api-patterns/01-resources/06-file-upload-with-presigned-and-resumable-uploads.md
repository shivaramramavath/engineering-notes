# File Upload with Presigned and Resumable Uploads

> **Intent:** Keep large binary payloads off API application servers by issuing short-lived, strictly constrained presigned object-storage URLs (`POST /uploads/init`) and finalizing via `POST /uploads/:id/complete` for async virus and magic-byte verification.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate–Advanced |
| **Area** | Both (Backend Control Plane + Object Storage + Client Uploader) |
| **Prerequisites** | [Long-Running Operations with `202` and Polling](./05-long-running-operations-with-202-and-polling.md), [Upload Progress and Resumable Uploads](../../frontend/04-realtime-and-media/03-upload-progress-and-resumable-uploads.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Object Storage (S3/GCS/R2), Redis, Client State |
| **Estimated Time** | 30–40 min |
| **Status** | Complete |

---

## Table of Contents
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode & JavaScript Implementation](#5-pseudocode--javascript-implementation)
- [6. Sequence Diagram](#6-sequence-diagram)
- [7. Data Model & Constraints Required](#7-data-model--constraints-required)
- [8. Trace Tables (Naive vs Fixed)](#8-trace-tables-naive-vs-fixed)
- [9. Round Trips, Locks & Consistency Level](#9-round-trips-locks--consistency-level)
- [10. Failure Modes & Edge Cases](#10-failure-modes--edge-cases)
- [11. Security & Privacy Notes](#11-security--privacy-notes)
- [12. Datastore Variants](#12-datastore-variants)
- [13. Test Checklist](#13-test-checklist)
- [14. When NOT to Use It](#14-when-not-to-use-it)
- [15. Related Patterns](#15-related-patterns)
- [16. Interview Questions](#16-interview-questions)
- [17. Exercises](#17-exercises)
- [18. Summary](#18-summary)
- [19. Further Reading](#19-further-reading)

---

## 1. Problem

A web or mobile client needs to upload 50 MB PDFs or 500 MB videos. If the client `POST`s `multipart/form-data` directly to your Node/API server:
1. **Bandwidth & Memory Exhaustion:** 200 concurrent 500 MB uploads saturate your API servers' NICs, disk `/tmp`, and Node heap, starving lightweight JSON endpoints (`/login`, `/orders`).
2. **Gateway Timeouts:** Slow mobile connections take > 60s to upload 500 MB, hitting ALB/Nginx proxy timeouts and forcing the user to restart from byte 0.
3. **Unverified uploads:** Trusting client-supplied `Content-Type: image/png` without checking magic bytes or scanning for malware allows attackers to host malicious HTML/executables.

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Buffering/proxying 500 MB files through the API application server
async function uploadFileNaive(req, res) {
  const fileBuffer = await readWholeMultipartBody(req); // OOMs API process on 500 MB!
  const key = `uploads/${req.body.filename}`;          // Path traversal / overwrite risk!
  await s3.putObject({ Bucket: 'app-files', Key: key, Body: fileBuffer });
  await db.query('INSERT INTO files (id, key) VALUES ($1, $2)', [req.id, key]);
  res.status(201).json({ key });
}
```

Why this fails:
- **Double network hop:** Every byte travels Client -> Load Balancer -> API Server -> S3, doubling ingress/egress cost and tying up API workers.
- **No resumability:** A dropped Wi-Fi packet at 95% forces a full re-upload.
- **Client-controlled keys & types:** Using `req.body.filename` directly allows overwriting another user's object key.

## 3. Forces and Constraints

- **Control plane vs data plane:** The API server acts only as the **control plane** (metadata, authz, quota, presigned URL generation, state transitions); Object Storage (S3/GCS/R2) handles the **data plane**.
- **Strict signed conditions:** Presigned URLs / POST policies must expire quickly (e.g., 5–15 minutes) and bind exact `Content-Length`, `Content-Type`, and server-generated `object_key`.
- **Two-phase commit + quarantine:** An upload is `PENDING` until `POST /uploads/:id/complete` verifies the object exists in storage (`HeadObject`) and transitions it to `SCANNING` -> `READY` (or `REJECTED`) after async virus & magic-byte verification.
- **Resumable multipart for large files:** Files > 5–10 MB should use S3 Multipart Upload (presigned part URLs) or `tus` protocol so failed chunks retry individually.

## 4. The Pattern

1. **Init (`POST /uploads/init`):** Client sends `{ filename, contentType, sizeBytes }`. Server validates MIME allow-list and size quota, generates a UUID `uploadId` and quarantine `objectKey` (`quarantine/<tenantId>/<uploadId>`), inserts an `uploads` row (`status = 'PENDING'`), and returns a short-lived presigned `PUT` URL (or multipart part URLs) locked to `Content-Length` and `Content-Type`.
2. **Direct Upload:** Client `PUT`s bytes directly to Object Storage (zero bytes touch the API server).
3. **Complete (`POST /uploads/:id/complete`):** Client notifies the API. Server runs `HeadObject` on Object Storage to verify actual size/ETag, atomically transitions `PENDING` -> `SCANNING` (via `WHERE id = $1 AND status = 'PENDING'`), enqueues an async verification job (magic-byte check + ClamAV/malware scan), and returns `202 Accepted`.

```mermaid
flowchart LR
    C["Client"] -- "1. POST /uploads/init" --> API["API Control Plane"]
    API -- "2. Presigned PUT URL (5 min, exact Content-Length & Type)" --> C
    C -- "3. Direct PUT bytes" --> S3["Object Storage (Quarantine Bucket)"]
    C -- "4. POST /uploads/:id/complete" --> API
    API -- "5. HeadObject + Enqueue Scan (202)" --> W["Async Scanner Worker"]
    W -- "6. Magic-byte + AV Pass -> Move to Clean Bucket (READY)" --> S3
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
CONSTANT ALLOWED_TYPES = { "application/pdf", "image/png", "image/jpeg" }
CONSTANT MAX_FILE_BYTES = 524288000 // 500 MB

FUNCTION handleInitUpload(uploadStore, signer, request)
    { filename, contentType, sizeBytes } = request.body
    IF contentType NOT IN ALLOWED_TYPES THEN
        RETURN { status: 415, problem: "Unsupported media type" }
    END IF
    IF sizeBytes <= 0 OR sizeBytes > MAX_FILE_BYTES THEN
        RETURN { status: 400, problem: "Invalid file size" }
    END IF

    uploadId = generateUuid()
    objectKey = "quarantine/" + request.tenantId + "/" + uploadId
    uploadStore.createPending(uploadId, request.tenantId, objectKey, contentType, sizeBytes)

    presignedUrl = signer.createPresignedPutUrl({
        key: objectKey,
        contentType: contentType,
        contentLength: sizeBytes,
        expiresInSeconds: 300
    })

    RETURN { status: 201, body: { uploadId, uploadUrl: presignedUrl, expiresInSeconds: 300 } }
END FUNCTION

FUNCTION handleCompleteUpload(uploadStore, storageClient, request)
    upload = uploadStore.findById(request.tenantId, request.params.id)
    IF upload IS NULL THEN RETURN { status: 404 } END IF

    head = storageClient.headObject(upload.objectKey)
    IF NOT head.exists OR head.contentLength != upload.sizeBytes THEN
        RETURN { status: 409, problem: "Uploaded object missing or size mismatch" }
    END IF

    transitioned = uploadStore.markScanningAndEnqueue(upload.id, head.etag)
    IF NOT transitioned THEN
        RETURN { status: 409, problem: "Upload already completed or expired" }
    END IF

    RETURN { status: 202, headers: { "Location": "/uploads/" + upload.id }, body: { uploadId: upload.id, status: "SCANNING" } }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

const ALLOWED_CONTENT_TYPES = new Set([
  'application/pdf',
  'image/png',
  'image/jpeg',
  'video/mp4'
]);
const MAX_UPLOAD_BYTES = 500 * 1024 * 1024; // 500 MB
const PRESIGN_TTL_SECONDS = 300; // 5 minutes

export async function handleInitUpload({ uploadStore, objectSigner, idGenerator }, req) {
  const { filename, contentType, sizeBytes } = req.body ?? {};

  if (typeof filename !== 'string' || filename.trim() === '' || filename.length > 255) {
    return { status: 400, body: { title: 'Bad Request', status: 400, detail: 'Valid filename is required.' } };
  }
  if (!ALLOWED_CONTENT_TYPES.has(contentType)) {
    return {
      status: 415,
      body: { title: 'Unsupported Media Type', status: 415, detail: `Content-Type '${contentType}' is not allowed.` }
    };
  }
  if (!Number.isInteger(sizeBytes) || sizeBytes <= 0 || sizeBytes > MAX_UPLOAD_BYTES) {
    return {
      status: 400,
      body: { title: 'Bad Request', status: 400, detail: `sizeBytes must be between 1 and ${MAX_UPLOAD_BYTES}.` }
    };
  }

  const uploadId = idGenerator();
  const objectKey = `quarantine/${req.tenantId}/${uploadId}`;
  const expiresAt = new Date(Date.now() + PRESIGN_TTL_SECONDS * 1000).toISOString();

  await uploadStore.createPending({
    id: uploadId,
    tenantId: req.tenantId,
    originalFilename: filename.trim(),
    objectKey,
    contentType,
    sizeBytes,
    expiresAt
  });

  const presigned = await objectSigner.presignPut({
    key: objectKey,
    contentType,
    contentLength: sizeBytes,
    expiresInSeconds: PRESIGN_TTL_SECONDS
  });

  return {
    status: 201,
    body: {
      uploadId,
      uploadUrl: presigned.url,
      requiredHeaders: {
        'Content-Type': contentType,
        'Content-Length': String(sizeBytes)
      },
      expiresAt
    }
  };
}

export async function handleCompleteUpload({ uploadStore, objectStorage }, req) {
  const upload = await uploadStore.findById(req.tenantId, req.params.id);
  if (!upload) {
    return { status: 404, body: { title: 'Not Found', status: 404, detail: 'Upload not found.' } };
  }
  if (upload.status === 'SCANNING' || upload.status === 'READY') {
    return {
      status: 202,
      headers: { Location: `/uploads/${upload.id}` },
      body: { uploadId: upload.id, status: upload.status }
    };
  }
  if (upload.status !== 'PENDING') {
    return { status: 409, body: { title: 'Conflict', status: 409, detail: `Upload is in state '${upload.status}'.` } };
  }

  const head = await objectStorage.headObject(upload.objectKey);
  if (!head || head.contentLength !== upload.sizeBytes) {
    return {
      status: 409,
      body: {
        title: 'Conflict',
        status: 409,
        detail: 'Object not found in storage or uploaded byte count does not match declared sizeBytes.'
      }
    };
  }

  const transitioned = await uploadStore.transitionToScanningAndEnqueue({
    id: upload.id,
    tenantId: req.tenantId,
    storageEtag: head.etag
  });

  if (!transitioned) {
    return { status: 409, body: { title: 'Conflict', status: 409, detail: 'Upload state changed concurrently.' } };
  }

  return {
    status: 202,
    headers: { Location: `/uploads/${upload.id}`, 'Retry-After': '2' },
    body: { uploadId: upload.id, status: 'SCANNING' }
  };
}
```

### Step-by-Step Explanation

1. **Strict `POST /uploads/init`:** Validates `contentType` against an explicit allow-list (`415` on mismatch) and `sizeBytes` against `MAX_UPLOAD_BYTES`, then generates a server-owned `objectKey` (`quarantine/<tenantId>/<uploadId>`).
2. **Constrained Presigned URL:** Signs `Content-Type` and `Content-Length` into the presigned `PUT` URL with a 300-second TTL so the client cannot upload a 10 GB executable using a URL issued for a 100 KB PNG.
3. **`POST /uploads/:id/complete`:** Performs `HeadObject` to confirm the file actually landed in storage with the exact declared byte length, then atomically transitions `PENDING` -> `SCANNING` (with outbox job) and returns `202 Accepted`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Upload API
    participant DB as PostgreSQL
    participant S3 as Object Storage
    participant W as Scanner Worker

    C->>API: POST /uploads/init { filename, contentType, sizeBytes }
    API->>DB: INSERT uploads (status='PENDING', object_key='quarantine/...')
    API-->>C: 201 Created { uploadId, uploadUrl, expiresAt }

    C->>S3: PUT <uploadUrl> (Content-Length, Content-Type, binary body)
    S3-->>C: 200 OK (ETag)

    C->>API: POST /uploads/:id/complete
    API->>S3: HeadObject(quarantine/...)
    S3-->>API: contentLength matches
    API->>DB: UPDATE uploads SET status='SCANNING' WHERE status='PENDING' + outbox
    API-->>C: 202 Accepted, Location: /uploads/:id

    W->>S3: Read header magic bytes & run AV scan
    W->>S3: Copy to clean/<tenant>/<id> & delete quarantine
    W->>DB: UPDATE uploads SET status='READY'
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE uploads (
    id                TEXT PRIMARY KEY,
    tenant_id         TEXT NOT NULL,
    original_filename TEXT NOT NULL,
    object_key        TEXT NOT NULL UNIQUE,
    content_type      TEXT NOT NULL,
    size_bytes        BIGINT NOT NULL CHECK (size_bytes > 0),
    storage_etag      TEXT NULL,
    status            TEXT NOT NULL CHECK (status IN ('PENDING', 'SCANNING', 'READY', 'REJECTED', 'EXPIRED')),
    expires_at        TIMESTAMPTZ NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_uploads_pending_expiry
    ON uploads (expires_at)
    WHERE status = 'PENDING';
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Proxy 500 MB through API server):**

| Step | Action | API Server Memory/Network | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | 50 clients `POST` 500 MB files | 25 GB buffered/streamed through API | API workers starve; health checks fail |
| 2 | Client #12 drops Wi-Fi at 450 MB | Partial temp file leaked on API disk | Must restart from byte 0 |

**Fixed (Presigned URL + Quarantine + Async Verification):**

| Step | Action | API Server Load | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | `POST /uploads/init` | ~1 KB JSON, 1 DB `INSERT` | `201` with 5-min presigned URL |
| 2 | Client `PUT`s 500 MB directly to S3 | **0 bytes** touch API server | S3 absorbs 500 MB at edge |
| 3 | `POST /uploads/:id/complete` | `HeadObject` + 1 DB `UPDATE` | `202 Accepted`; worker verifies magic bytes & AV |

## 9. Round Trips, Locks & Consistency Level

- **API round trips:** 2 lightweight JSON calls (`init` + `complete`) plus async `GET /uploads/:id` poll.
- **Data-plane round trips:** 1 `PUT` (or $K$ parallel resumable `UploadPart` `PUT`s for > 10 MB files) directly to Object Storage.
- **Locking / Isolation:** `UPDATE uploads SET status = 'SCANNING' WHERE id = $1 AND tenant_id = $2 AND status = 'PENDING'` guarantees idempotent single-enqueue even if the client double-clicks `complete`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client abandons upload after `init`** | Orphaned `PENDING` DB row (or partial S3 multipart parts) | S3 Lifecycle rule aborts incomplete multipart uploads after 24h; DB reaper marks expired `PENDING` rows `EXPIRED` |
| **Spoofed `Content-Type` (exe renamed `.pdf`)** | S3 accepts bytes matching signed `Content-Type` header | Scanner worker reads first bytes (magic bytes `%PDF-`) and marks `REJECTED` + deletes object on mismatch |
| **Presigned URL expires mid-upload** | S3 returns `403 Request has expired` | For large files (> 10 MB), use S3 Multipart Upload and let client request refreshed part URLs for remaining parts |
| **Duplicate `complete` call** | Client retries `POST /uploads/:id/complete` | `handleCompleteUpload` returns `202` idempotently when already `SCANNING`/`READY` |

## 11. Security & Privacy Notes

- **Never trust `original_filename` as an S3 key:** Always generate a server-side UUID `object_key` to prevent path traversal (`../../`) and object overwrites.
- **Quarantine before serving:** Never expose or serve files from the `quarantine/` prefix; only serve from `clean/` after magic-byte + malware scan passes, with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`.
- **Short TTLs & strict CORS:** Set presigned URL TTL to 5–15 minutes and restrict bucket CORS `AllowedOrigins` to your exact frontend origins.

## 12. Datastore Variants

| Datastore / Storage | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **AWS S3 / Cloudflare R2** | `PutObjectCommand` presigned URL (<= 5 GB) or `CreateMultipartUpload` + `UploadPart` | Presigning `Content-Length` + `Content-Type` forces S3 to reject mismatched uploads with `403` |
| **Google Cloud Storage** | Signed URL v4 with `x-goog-content-length-range` or `tus` resumable protocol | GCS XML/JSON resumable session URI allows `Content-Range` chunk resume |
| **PostgreSQL** | `uploads` metadata table + `outbox_events` in 1 TX | Partial index on `WHERE status = 'PENDING'` makes expiry cleanup fast |
| **Redis** | Optional short-lived upload session cache `SET upload:<id> ... EX 300` | Keep durable `uploads` state in SQL so completed file metadata isn't lost on eviction |
| **Client State** | Track `{ uploadId, bytesUploaded, totalBytes, partETags[] }` in IndexedDB/state | Supports pause/resume and `XMLHttpRequest.upload.onprogress` / `tus-js-client` |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Disallowed MIME type | `POST /uploads/init` with `application/x-msdownload` | `415 Unsupported Media Type` |
| Oversized file | `POST /uploads/init` with `sizeBytes: 9999999999` | `400 Bad Request` |
| Tampered upload size | Client uploads 10 bytes when `init` declared 1000 bytes | S3 rejects `PUT` (`403`) or `complete` rejects (`409`) |
| Complete before uploading | Call `POST /uploads/:id/complete` without `PUT` to S3 | `409 Conflict` (`HeadObject` missing) |
| Idempotent complete | Call `POST /uploads/:id/complete` twice after S3 `PUT` | Both return `202 Accepted`; only 1 scan job enqueued |
| Spoofed magic bytes | Upload ELF binary with `Content-Type: image/png` | Scanner marks `REJECTED` and deletes quarantined object |

## 14. When NOT to Use It

- **Tiny payloads (< 100 KB):** Small JSON payloads or tiny user avatars where the extra `init` + `complete` round trips add more latency than direct upload, and API server memory impact is negligible.
- **Server-generated files:** Reports generated by your own backend workers should be written directly to S3 by the worker.

## 15. Related Patterns

- [Long-Running Operations with `202` and Polling](./05-long-running-operations-with-202-and-polling.md)
- [Upload Progress and Resumable Uploads](../../frontend/04-realtime-and-media/03-upload-progress-and-resumable-uploads.md)
- [Enqueue via Outbox](../../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md)

## 16. Interview Questions

<details>
<summary>1. Why should you never stream 500 MB file uploads through your API application servers?</summary>

Streaming large files through API servers consumes worker threads/event-loop memory, saturates API network interfaces, risks load-balancer timeouts (e.g., 60s), and doubles bandwidth costs. Presigned URLs offload the entire binary data plane directly to Object Storage.

</details>

<details>
<summary>2. If the client uploads directly to S3, how do you stop an attacker from uploading a 10 GB malware binary?</summary>

1) Sign exact `Content-Length` (or `content-length-range` in POST policy) and `Content-Type` into the short-lived presigned URL so S3 rejects mismatched sizes/types with `403`. 2) Upload into a private `quarantine/` prefix. 3) On `POST /uploads/:id/complete`, verify `HeadObject` and run an async worker to inspect magic bytes and scan for malware before promoting to `clean/`.

</details>

<details>
<summary>3. How do you handle resumable uploads for a 500 MB video on flaky mobile networks?</summary>

Use S3 Multipart Upload (or the `tus` resumable upload protocol). Split the file into 5–10 MB parts, request presigned `UploadPart` URLs from the API, persist completed `{ partNumber, etag }` pairs on the client, and call `CompleteMultipartUpload` once all parts succeed.

</details>

## 17. Exercises

<details>
<summary>Exercise 1: Design the multipart init/complete flow for files > 10 MB</summary>

```pseudo
FUNCTION handleInitMultipart(uploadStore, s3Client, request)
    uploadId = generateUuid()
    key = "quarantine/" + request.tenantId + "/" + uploadId
    s3UploadId = s3Client.createMultipartUpload(key, request.body.contentType)
    partCount = ceil(request.body.sizeBytes / 10485760) // 10 MB parts

    partUrls = []
    FOR partNumber = 1 TO partCount DO
        partUrls.push({
            partNumber: partNumber,
            url: s3Client.presignUploadPart(key, s3UploadId, partNumber, 900)
        })
    END FOR

    uploadStore.createPendingMultipart(uploadId, key, s3UploadId, partCount)
    RETURN { status: 201, body: { uploadId, partUrls } }
END FUNCTION
```

</details>

## 18. Summary

- **Never stream large files through API app servers;** use the API strictly as a control plane.
- Issue short-lived presigned URLs (`POST /uploads/init`) with strict `Content-Length`, `Content-Type`, and server-generated `quarantine/` keys.
- Verify existence via `HeadObject` in `POST /uploads/:id/complete`, transition to `SCANNING` (`202 Accepted`), and run async magic-byte + malware verification before marking `READY`.

## 19. Further Reading

- [AWS S3 — Uploading Objects Using Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [tus — Open Protocol for Resumable File Uploads](https://tus.io/protocols/resumable-upload)

---

**Navigation:** [Previous: Long-Running Operations with 202 and Polling](./05-long-running-operations-with-202-and-polling.md) | [Section Index](./README.md) | [Next: Versioning and Compatibility](./07-versioning-and-compatibility.md)
