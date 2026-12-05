# End-to-End Flow 09: File Upload and Processing

> **Intent:** Offload binary bytes from the API server using short-lived presigned Object Storage URLs, transition `PENDING -> PROCESSING` atomically with an Outbox event (`202 Accepted`), and validate magic bytes asynchronously in a worker.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Browser, API, Object Storage, Primary DB, Queue/Worker) |
| **Prerequisites** | [File Upload with Presigned & Resumable Uploads](../api-patterns/01-resources/06-file-upload-with-presigned-and-resumable-uploads.md), [Long-Running Operations with 202 & Polling](../api-patterns/01-resources/05-long-running-operations-with-202-and-polling.md), [Upload Progress & Resumable Uploads](../frontend/04-realtime-and-media/03-upload-progress-and-resumable-uploads.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Object Storage (S3/GCS/R2), Message Queue |
| **Estimated Time** | 25–35 min |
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

Accepting user-uploaded images, PDFs, or videos directly through your API server breaks down quickly in production:

1. **API memory & worker exhaustion:** Streaming 50 MB files through Node.js/Python API workers ties up event loops, memory buffers, and load-balancer connections.
2. **Synchronous processing timeouts:** Generating thumbnails, scanning for malware, or transcoding video inline causes HTTP `504 Gateway Timeout` errors.
3. **Spoofed MIME types:** Trusting the client's `Content-Type: image/png` header lets an attacker upload an HTML/SVG script or executable disguised as an image.
4. **Duplicate completion jobs:** A client retrying `POST /uploads/:id/complete` triggers two thumbnail/transcode jobs if the `PENDING -> PROCESSING` transition isn't guarded.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Buffers entire upload in API memory and processes thumbnails synchronously
async function naiveUpload(req, res, db, s3, sharp) {
  const fileBuffer = req.file.buffer; // Ties up API RAM & bandwidth!
  await s3.putObject({ Key: req.file.originalname, Body: fileBuffer });
  const thumb = await sharp(fileBuffer).resize(200, 200).toBuffer(); // Blocks HTTP!
  await s3.putObject({ Key: `thumb_${req.file.originalname}`, Body: thumb });
  await db.query('INSERT INTO uploads (key, status) VALUES ($1, $2)', [req.file.originalname, 'READY']);
  return res.status(201).json({ status: 'READY' });
}
```

**Why this fails:**
- **Double bandwidth & RAM:** Every byte travels Client -> API -> S3, saturating API servers.
- **No `PENDING` tracking:** Crashed or abandoned uploads leave orphaned objects in S3 with no metadata.
- **Unsafe filename & MIME trust:** Using `originalname` risks path traversal and overwrites; trusting `req.file.mimetype` skips magic-byte verification.

---

## 3. Forces and Constraints

- **Direct-to-storage bytes:** The browser must upload bytes directly to Object Storage (S3/GCS/R2) using a short-lived presigned `PUT` URL (e.g., 5-minute TTL) scoped to a server-generated `object_key`.
- **Signed size & content-type constraints:** Enforce `maxBytes` and `contentLength` / `Content-Type` in the presigned policy so clients cannot upload a 5 GB file on a 5 MB avatar URL.
- **Guarded completion + Outbox:** `POST /uploads/:id/complete` must atomically transition `PENDING -> PROCESSING` (`WHERE id = $1 AND user_id = $2 AND status = 'PENDING'`) and write `'media.uploaded'` to `outbox` in 1 TX, returning `202 Accepted`.
- **Async magic-byte validation:** The worker inspects the actual file header bytes (magic bytes), strips EXIF metadata, generates derivatives, and marks `'READY'` (or `'FAILED'`).

---

## 4. The Pattern

1. **Init (`POST /uploads/init`):** Validate `filename`, `sizeBytes <= MAX_SIZE`, and `mimeType` against an allowlist. Generate a UUID `uploadId` and server-controlled `objectKey` (`uploads/<userId>/<uploadId>`). Insert `uploads (id, user_id, object_key, status = 'PENDING')` and return `{ uploadId, putUrl }` (5-min presigned URL).
2. **Direct Upload:** Browser `PUT`s the file directly to `putUrl` (emitting upload progress events; using S3 multipart for large files).
3. **Complete (`POST /uploads/:id/complete`):** Verify the object exists in Object Storage (HEAD request outside DB TX), then in **1 ACID transaction**:
   - `UPDATE uploads SET status = 'PROCESSING', completed_at = NOW() WHERE id = $1 AND user_id = $2 AND status = 'PENDING' RETURNING *`
   - `INSERT INTO outbox ('media.uploaded', { uploadId, objectKey })`
   Return **`202 Accepted`** with a polling URL (`GET /uploads/:id`).
4. **Worker:** Consumes `'media.uploaded'`, verifies magic bytes, generates thumbnails, and runs `UPDATE uploads SET status = 'READY' WHERE id = $1 AND status = 'PROCESSING'`.

```mermaid
flowchart LR
    B[Browser] -->|1. POST /uploads/init| API
    API -->|INSERT PENDING + Sign PUT URL| DB[(Primary DB)]
    API -->|201 uploadId + putUrl| B
    B -->|2. PUT bytes directly| S3[(Object Storage)]
    B -->|3. POST /uploads/:id/complete| API
    API -->|1 TX: PENDING->PROCESSING + Outbox| DB
    API -->|202 Accepted| B
    W[Media Worker] -->|4. Read bytes, check magic bytes, resize| S3
    W -->|5. PROCESSING->READY| DB
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE UploadRepo
    createPending(uploadId, userId, objectKey, declaredMime, declaredSize) -> Upload
    markProcessingWithOutbox(uploadId, userId, now) -> Upload | NULL
END INTERFACE

INTERFACE ObjectStorageSigner
    createPresignedPut(objectKey, mimeType, maxBytes, ttlSeconds) -> Url
    headObject(objectKey) -> { exists: Boolean, sizeBytes: Number }
END INTERFACE

FUNCTION initUpload(repo, signer, idGen, userId, filename, sizeBytes, mimeType)
    IF sizeBytes <= 0 OR sizeBytes > 10_485_760 OR mimeType NOT IN ["image/png", "image/jpeg", "image/webp"]
        RETURN { status: 400, error: "Unsupported file type or size" }
    END IF

    uploadId = CALL idGen.uuid()
    objectKey = "uploads/" + userId + "/" + uploadId
    CALL repo.createPending(uploadId, userId, objectKey, mimeType, sizeBytes)
    putUrl = CALL signer.createPresignedPut(objectKey, mimeType, sizeBytes, 300)

    RETURN { status: 201, uploadId: uploadId, putUrl: putUrl }
END FUNCTION

FUNCTION completeUpload(repo, storage, clock, uploadId, userId)
    // Optional HEAD check outside DB TX to confirm bytes landed in Object Storage
    upload = CALL repo.markProcessingWithOutbox(uploadId, userId, CALL clock.now())
    IF upload == NULL
        RETURN { status: 409, error: "Upload not found or already completed" }
    END IF

    RETURN { status: 202, uploadId: upload.id, statusUrl: "/uploads/" + upload.id }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Ports & Adapters implementation (ES2024+)
const ALLOWED_MIME_TYPES = new Set(['image/png', 'image/jpeg', 'image/webp']);
const MAX_UPLOAD_BYTES = 10 * 1024 * 1024; // 10 MiB

export async function initUpload(
  { uploadRepo, objectSigner, randomUuid },
  { userId, sizeBytes, mimeType }
) {
  if (!ALLOWED_MIME_TYPES.has(mimeType)) {
    return { status: 400, body: { error: 'Unsupported MIME type' } };
  }
  if (!Number.isInteger(sizeBytes) || sizeBytes <= 0 || sizeBytes > MAX_UPLOAD_BYTES) {
    return { status: 400, body: { error: 'File size out of allowed bounds' } };
  }

  const uploadId = randomUuid();
  const objectKey = `uploads/${userId}/${uploadId}`;

  await uploadRepo.insertPending({
    id: uploadId,
    userId,
    objectKey,
    declaredMime: mimeType,
    declaredSize: sizeBytes,
  });

  // Signing is purely local cryptography (HMAC-SHA256 SigV4), 0 network calls.
  const putUrl = await objectSigner.signPutUrl({
    objectKey,
    contentType: mimeType,
    contentLength: sizeBytes,
    expiresInSeconds: 300,
  });

  return {
    status: 201,
    body: { uploadId, putUrl, expiresInSeconds: 300 },
  };
}

export async function completeUpload(
  { uploadRepo, objectStorage, clock },
  { uploadId, userId }
) {
  const record = await uploadRepo.findOwnedById({ uploadId, userId });
  if (!record) {
    return { status: 404, body: { error: 'Upload not found' } };
  }

  // Verify object actually landed in S3/GCS *outside* any DB transaction.
  const head = await objectStorage.headObject(record.objectKey);
  if (!head.exists || head.sizeBytes > MAX_UPLOAD_BYTES) {
    return { status: 400, body: { error: 'Uploaded object missing or exceeds size limit' } };
  }

  // 1 ACID TX: transition PENDING -> PROCESSING + enqueue 'media.uploaded'
  const transitioned = await uploadRepo.transitionPendingToProcessingWithOutbox({
    uploadId,
    userId,
    now: clock.now(),
    outboxPayload: { uploadId, userId, objectKey: record.objectKey },
  });

  if (!transitioned) {
    return { status: 409, body: { error: 'Upload already completed or invalid state' } };
  }

  return {
    status: 202,
    body: { uploadId, status: 'PROCESSING', pollUrl: `/uploads/${uploadId}` },
  };
}
```

### Step-by-Step Explanation
1. **Allowlist & server-owned `objectKey`:** Never use the user's raw `filename` as the storage key; generate `uploads/<userId>/<uploadId>` to prevent path traversal and collisions.
2. **Exact-size presigned `PUT`:** Binding `Content-Type` and `Content-Length` into the presigned URL stops a user from requesting a 1 MB URL and uploading 5 GB.
3. **External `headObject` outside TX:** Confirming the object exists in S3 happens before opening the DB transaction.
4. **Guarded `PENDING -> PROCESSING` + Outbox:** `WHERE id = $1 AND user_id = $2 AND status = 'PENDING'` guarantees that retrying `/complete` cannot emit duplicate `'media.uploaded'` worker jobs.
5. **`202 Accepted`:** Signals to the client that async processing has started and provides `pollUrl` (or SSE/WebSocket updates) to watch for `'READY'`.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant D as Primary DB
    participant S as Object Storage
    participant W as Media Worker

    B->>A: POST /uploads/init (size, mimeType)
    A->>D: INSERT uploads (status='PENDING')
    A->>A: Sign 5-min presigned PUT URL
    A-->>B: 201 { uploadId, putUrl }

    B->>S: PUT <putUrl> (binary bytes + progress)
    S-->>B: 200 OK

    B->>A: POST /uploads/:id/complete
    A->>S: HEAD uploads/<uid>/<id>
    S-->>A: 200 OK (exists, size)
    A->>D: TX: UPDATE uploads SET status='PROCESSING' WHERE status='PENDING' + INSERT outbox
    D-->>A: Committed
    A-->>B: 202 Accepted { status: 'PROCESSING', pollUrl }

    W->>D: Poll outbox ('media.uploaded')
    W->>S: GET object -> check magic bytes -> resize -> PUT thumbnail
    W->>D: UPDATE uploads SET status='READY' WHERE status='PROCESSING'
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE uploads (
    id            UUID PRIMARY KEY,
    user_id       BIGINT NOT NULL REFERENCES users(id),
    object_key    TEXT NOT NULL UNIQUE,
    declared_mime TEXT NOT NULL,
    declared_size BIGINT NOT NULL,
    status        TEXT NOT NULL CHECK (status IN ('PENDING', 'PROCESSING', 'READY', 'FAILED')),
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at  TIMESTAMPTZ NULL
);

CREATE INDEX ix_uploads_user_status ON uploads (user_id, status);
```

```sql
-- Guarded transition inside /complete TX
UPDATE uploads
SET status = 'PROCESSING',
    completed_at = $3
WHERE id = $1
  AND user_id = $2
  AND status = 'PENDING'
RETURNING id, object_key;
```

---

## 8. Trace Tables (Naive vs Fixed)

**Naive (Double `/complete` Call Without Guard):**

| Step | Request 1 | Request 2 | `uploads.status` | Outbox Jobs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE status='PROCESSING'` | — | `'PROCESSING'` | `media.uploaded` #1 |
| 2 | — | `UPDATE status='PROCESSING'` | `'PROCESSING'` | **`media.uploaded` #2 (duplicate!)** |

**Fixed (`WHERE status = 'PENDING'` Guard):**

| Step | Request 1 | Request 2 | `uploads.status` | Outbox Jobs |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE status='PENDING'` (1 row) | `UPDATE ... WHERE status='PENDING'` (waits on lock) | `'PROCESSING'` | `media.uploaded` #1 |
| 2 | Returns `202 Accepted` | Resumes `UPDATE`, sees `'PROCESSING'` -> `0` rows | `'PROCESSING'` | **0 extra jobs; returns `409`** |

---

## 9. Round Trips, Locks & Consistency Level

- **Init round trips:** 1 DB `INSERT` (signing is local CPU crypto).
- **Complete round trips:** 1 S3 `HEAD` (outside TX) + **1 ACID DB transaction** (`UPDATE` + Outbox `INSERT`).
- **Locking / Isolation:** Row lock on `uploads(id)` held only for the single `UPDATE` under `READ COMMITTED`.

---

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **User abandons upload after `/init`** | `PENDING` row sits in DB; maybe partial object in S3 | S3 lifecycle rule deletes unreferenced objects after 24h; DB cleanup sweeps `PENDING` rows older than 24h |
| **Spoofed MIME type (`evil.html` as `image/png`)** | Passes `/init` | Worker reads magic bytes (`file-type` check); if mismatch, marks `'FAILED'` and deletes object from S3 |
| **Large file (> 100 MB) drops mid-upload** | Single `PUT` restarts from 0% | Use S3 Multipart Upload (`/init` returns `uploadId` + part URLs) or tus resumable protocol |

---

## 11. Security & Privacy Notes

- **Magic-byte verification & EXIF stripping:** Always verify file headers in the worker and re-encode images to strip GPS/EXIF metadata and embedded payloads.
- **Separate CDN/bucket domain:** Serve user-uploaded files from a separate origin (e.g., `cdn.example-usercontent.com`) with `Content-Disposition: attachment` or strict `CSP: default-src 'none'` to prevent stored XSS.
- **Ownership check:** Every `/complete` and `GET /uploads/:id` must filter by `user_id = currentUser.id`.

---

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE uploads SET status = 'PROCESSING' WHERE id = $1 AND user_id = $2 AND status = 'PENDING' RETURNING *` | Shares TX with `outbox` |
| **MySQL** | `UPDATE uploads SET status = 'PROCESSING' WHERE id = ? AND user_id = ? AND status = 'PENDING'` | Check `affectedRows === 1` |
| **SQLite** | `UPDATE uploads ... WHERE id = ? AND status = 'PENDING' RETURNING *` inside `BEGIN IMMEDIATE` | Good for single-node apps |
| **MongoDB** | `findOneAndUpdate({ _id, userId, status: 'PENDING' }, { $set: { status: 'PROCESSING' } })` | Wrap with `outbox` in multi-doc TX |
| **DynamoDB** | `TransactWriteItems`: `Update` upload (`#s = :pending AND userId = :uid`) + `Put` outbox | Atomic transition + event |
| **Object Storage** | S3 Presigned `PUT` / GCS Signed URL / Cloudflare R2 | Configure CORS on the bucket for browser `PUT`s |

---

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Init validation | `mimeType = 'text/html'` or `sizeBytes = 50MB` | `400 Bad Request`, 0 DB rows |
| Happy path | `/init` -> `PUT` to S3 -> `/complete` -> worker | `/complete` returns `202`, worker marks `'READY'` |
| `/complete` before S3 `PUT` | Call `/complete` without uploading bytes | `headObject` returns `exists: false` -> `400`, status stays `'PENDING'` |
| Duplicate `/complete` | 2 concurrent `POST /uploads/:id/complete` | 1 returns `202` (1 outbox row), 1 returns `409` |
| Spoofed PNG | Upload text file with `image/png` header | Worker detects invalid magic bytes -> marks `'FAILED'` |

---

## 14. When NOT to Use It

- **Tiny configuration JSON or < 50 KB payloads:** Direct `POST` to the API is simpler when files are tiny and require no async transcoding.

---

## 15. Related Patterns

- [File Upload with Presigned and Resumable Uploads](../api-patterns/01-resources/06-file-upload-with-presigned-and-resumable-uploads.md)
- [Long-Running Operations with 202 and Polling](../api-patterns/01-resources/05-long-running-operations-with-202-and-polling.md)
- [Upload Progress and Resumable Uploads](../frontend/04-realtime-and-media/03-upload-progress-and-resumable-uploads.md)
- [State Transitions in One Statement](../data-access/02-update/02-state-transitions-in-one-statement.md)
- [Flow 10: Chat Message Send](./10-chat-message-send.md)

---

## 16. Interview Questions

<details>
<summary>1. Why use presigned Object Storage URLs instead of streaming uploads through the API server?</summary>
Streaming large files through the API server doubles network bandwidth, consumes worker memory/connections, and hits reverse-proxy timeouts. Presigned URLs let the browser upload directly to S3/GCS while the API only handles lightweight metadata and authorization.
</details>

<details>
<summary>2. Why isn't checking `Content-Type` during `/uploads/init` enough for security?</summary>
`Content-Type` is an untrusted client-supplied string. An attacker can declare `image/png` and upload an HTML file or polyglot payload. The async worker must inspect the actual file magic bytes and re-encode images.
</details>

<details>
<summary>3. How do you clean up abandoned `PENDING` uploads where the user closed the browser mid-upload?</summary>
Attach an Object Storage lifecycle rule (e.g., delete uncompleted multipart uploads or temporary prefix objects after 24 hours) and run a periodic DB sweep for `PENDING` rows older than 24 hours.
</details>

---

## 17. Exercises

<details>
<summary>Exercise 1: Make `POST /uploads/:id/complete` idempotent if already `PROCESSING` or `READY`</summary>

```pseudo
// If transitionPendingToProcessingWithOutbox returns NULL:
existing = CALL uploadRepo.findOwnedById(uploadId, userId)
IF existing != NULL AND existing.status IN ["PROCESSING", "READY"]
    RETURN { status: 202, uploadId: existing.id, currentStatus: existing.status }
END IF
RETURN { status: 409, error: "Cannot complete upload in state " + existing.status }
```
</details>

---

## 18. Summary

- Issue short-lived presigned `PUT` URLs with server-generated `object_key`s and strict size/MIME bounds.
- Run `headObject` outside DB transactions, then atomically transition `PENDING -> PROCESSING` + write `'media.uploaded'` to `outbox` in 1 TX (`202 Accepted`).
- Validate magic bytes, strip EXIF, and generate thumbnails asynchronously in a worker.

---

## 19. Further Reading

- [AWS S3: Uploading Objects with Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)

---

**Navigation:** [Previous: Seat or Slot Booking](./08-seat-or-slot-booking.md) | [Section Index](./README.md) | [Next: Chat Message Send](./10-chat-message-send.md)
