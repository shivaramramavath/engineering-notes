# Upload Progress and Resumable Uploads

> **Intent:** Upload large files directly from the browser to object storage using presigned URLs, byte-level progress tracking, and persisted multipart part `ETag`s so dropped 500 MB uploads resume from the last completed chunk.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate–Advanced |
| **Area** | Both |
| **Prerequisites** | [File Upload with Presigned and Resumable Uploads](../../api-patterns/01-resources/06-file-upload-with-presigned-and-resumable-uploads.md) |
| **Datastores** | Client State (`localStorage`/`IndexedDB`), Object Storage (S3/GCS), SQL (`uploads` table) |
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

Uploading a 500 MB video or dataset through your application server (`Browser -> API Server -> S3`) saturates API worker memory, ties up load balancer connections, and hits gateway request-size/timeout limits (e.g., 100 MB Cloudflare cap or 60s ALB timeout). Worse, if Wi-Fi drops at 92%, a single-request upload restarts from 0%.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: single multipart/form-data POST through the API server with no chunking or resume
async function uploadNaive(file) {
  const form = new FormData();
  form.append('file', file);
  // 1. Proxies 500 MB through your Node/Python API server
  // 2. fetch() provides no upload progress events
  // 3. A drop at 480 MB forces restarting from byte 0
  return fetch('/api/upload', { method: 'POST', body: form });
}
```

**Why this fails:**
- **API bottleneck:** Buffering or proxying 500 MB per user through application servers causes OOM crashes and starves normal API traffic.
- **No upload progress:** `fetch()` does not expose upload `progress` events (only `XMLHttpRequest.upload.onprogress` or chunk-level tracking does).
- **Zero resumability:** Any transient network drop or laptop sleep forces the user to re-upload the entire file from 0%.

## 3. Forces and Constraints

- **S3 Minimum Part Size:** S3 Multipart Upload requires every part except the last to be at least **5 MiB** (`5 * 1024 * 1024` bytes).
- **CORS & ETag Exposure:** Object storage buckets must expose `ETag` in `Access-Control-Expose-Headers: ETag` or the browser cannot read the part `ETag` needed to complete the upload.
- **Concurrency vs. Bandwidth:** Uploading 3–4 chunks in parallel saturates broadband links, whereas 20 parallel chunks cause TCP contention and timeouts.
- **State Persistence:** Storing `{ uploadId, completedParts }` in `localStorage` (keyed by file fingerprint `name + size + lastModified`) lets a user resume even after refreshing the tab.

## 4. The Pattern

Combine **Direct-to-Object-Storage Presigned URLs** with **Chunked Resumable Multipart Upload**:

1. **Initiate:** Client sends file metadata (`name`, `size`, `contentType`) to `POST /uploads/init`. Server creates an `uploadId` in S3/GCS, persists an upload record, and returns `{ uploadId, partSize }`.
2. **Slice & Upload Chunks:** Client slices the `File` via `file.slice(start, end)` (zero-copy `Blob` view). For each incomplete part number:
   - Request a short-lived presigned URL for `partNumber` (or batch of parts).
   - `PUT` the chunk directly to S3/GCS using `XMLHttpRequest` to get smooth byte-level `upload.onprogress` (`bytesSent / totalBytes`).
   - Save `{ partNumber, etag }` to `localStorage` immediately as each chunk finishes.
3. **Complete:** Once all parts are uploaded, client calls `POST /uploads/:id/complete` with `{ parts }`. Server verifies ownership, calls `CompleteMultipartUpload`, and marks the upload `COMPLETED`.

```mermaid
flowchart LR
    A[Select File] --> B{Saved uploadId in localStorage?}
    B -->|Yes| C[Load completedParts]
    B -->|No| D[POST /uploads/init -> uploadId]
    C --> E[Loop remaining parts]
    D --> E
    E --> F[PUT chunk to Presigned URL via XHR]
    F --> G[Save partNumber + ETag to localStorage]
    G --> H{More parts?}
    H -->|Yes| E
    H -->|No| I[POST /uploads/:id/complete]
    I --> J[Clear localStorage + Done]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION uploadResumable(api, file, partSize = 5 * 1024 * 1024)
    fingerprint = file.name + ":" + file.size + ":" + file.lastModified
    session = loadFromStorage(fingerprint)

    IF session == NULL THEN
        session = api.post("/uploads/init", { name: file.name, size: file.size })
        session.completedParts = {}
        saveToStorage(fingerprint, session)
    END IF

    totalParts = CEIL(file.size / partSize)
    FOR partNumber = 1 TO totalParts
        IF session.completedParts[partNumber] EXISTS THEN
            CONTINUE // Already uploaded in previous attempt
        END IF
        chunk = file.slice((partNumber - 1) * partSize, partNumber * partSize)
        presignedUrl = api.get("/uploads/" + session.uploadId + "/part-url?part=" + partNumber)
        etag = putChunkWithProgress(presignedUrl, chunk)
        session.completedParts[partNumber] = etag
        saveToStorage(fingerprint, session)
    END FOR

    result = api.post("/uploads/" + session.uploadId + "/complete", { parts: session.completedParts })
    removeFromStorage(fingerprint)
    RETURN result
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free resumable multipart uploader with XHR byte-level progress
// and localStorage checkpointing.
const DEFAULT_PART_SIZE = 5 * 1024 * 1024; // 5 MiB (S3 minimum)

export async function uploadResumable({
  file,
  api,
  storage = window.localStorage,
  partSize = DEFAULT_PART_SIZE,
  concurrency = 3,
  onProgress = () => {},
  signal,
}) {
  const fingerprint = `upload:${file.name}:${file.size}:${file.lastModified}`;
  const totalParts = Math.max(1, Math.ceil(file.size / partSize));

  let session = JSON.parse(storage.getItem(fingerprint) || 'null');
  if (!session) {
    const init = await api.initUpload({
      filename: file.name,
      size: file.size,
      contentType: file.type || 'application/octet-stream',
    });
    session = { uploadId: init.uploadId, completedParts: {} };
    storage.setItem(fingerprint, JSON.stringify(session));
  }

  // Track bytes uploaded per part for smooth aggregate progress
  const partBytesLoaded = new Map();
  for (const partNumStr of Object.keys(session.completedParts)) {
    const partNum = Number(partNumStr);
    const start = (partNum - 1) * partSize;
    const end = Math.min(file.size, partNum * partSize);
    partBytesLoaded.set(partNum, end - start);
  }

  function emitProgress() {
    let loaded = 0;
    for (const bytes of partBytesLoaded.values()) loaded += bytes;
    onProgress({
      bytesSent: Math.min(loaded, file.size),
      totalBytes: file.size,
      percent: file.size === 0 ? 100 : Math.round((loaded / file.size) * 100),
    });
  }

  emitProgress();

  const pendingParts = [];
  for (let p = 1; p <= totalParts; p++) {
    if (!session.completedParts[p]) pendingParts.push(p);
  }

  async function uploadSinglePart(partNumber) {
    if (signal?.aborted) throw new DOMException('Aborted', 'AbortError');
    const start = (partNumber - 1) * partSize;
    const end = Math.min(file.size, partNumber * partSize);
    const chunk = file.slice(start, end);

    const { url } = await api.getPartUrl(session.uploadId, partNumber);
    const etag = await putChunkWithXhr(url, chunk, signal, (loaded) => {
      partBytesLoaded.set(partNumber, loaded);
      emitProgress();
    });

    session.completedParts[partNumber] = etag;
    storage.setItem(fingerprint, JSON.stringify(session));
  }

  // Bounded worker pool for parallel chunk uploads
  let cursor = 0;
  async function worker() {
    while (cursor < pendingParts.length) {
      const partNumber = pendingParts[cursor++];
      await uploadSinglePart(partNumber);
    }
  }

  await Promise.all(
    Array.from({ length: Math.min(concurrency, pendingParts.length) }, worker)
  );

  const parts = Object.entries(session.completedParts)
    .map(([partNumber, etag]) => ({ partNumber: Number(partNumber), etag }))
    .sort((a, b) => a.partNumber - b.partNumber);

  const completed = await api.completeUpload(session.uploadId, parts);
  storage.removeItem(fingerprint);
  return completed;
}

function putChunkWithXhr(url, chunk, signal, onChunkProgress) {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();
    xhr.open('PUT', url);

    const onAbort = () => xhr.abort();
    signal?.addEventListener('abort', onAbort, { once: true });

    xhr.upload.onprogress = (e) => {
      if (e.lengthComputable) onChunkProgress(e.loaded);
    };

    xhr.onload = () => {
      signal?.removeEventListener('abort', onAbort);
      if (xhr.status >= 200 && xhr.status < 300) {
        const etag = xhr.getResponseHeader('ETag');
        if (!etag) return reject(new Error('Missing ETag header (check bucket CORS)'));
        resolve(etag.replaceAll('"', ''));
      } else {
        reject(new Error(`Chunk PUT failed with HTTP ${xhr.status}`));
      }
    };

    xhr.onerror = () => {
      signal?.removeEventListener('abort', onAbort);
      reject(new Error('Network error during chunk upload'));
    };

    xhr.onabort = () => reject(new DOMException('Aborted', 'AbortError'));
    xhr.send(chunk);
  });
}
```

### Step-by-Step Explanation

1. **Zero-Copy Slicing (`file.slice`):** Creating a 5 MiB slice from a 2 GB `File` only creates a lightweight `Blob` pointer—it does not read 2 GB into JavaScript heap memory.
2. **Resume Checkpointing (`fingerprint`):** Saving `uploadId` and `completedParts` in `localStorage` after *each* chunk means a dropped connection or browser refresh skips all previously completed 5 MiB chunks.
3. **Smooth Aggregate Progress (`partBytesLoaded`):** Because `XHR.upload.onprogress` fires frequently during each chunk's transfer, summing `partBytesLoaded` across all completed and in-flight parts yields a smooth `0% -> 100%` progress bar.
4. **Bounded Concurrency (`concurrency = 3`):** A lightweight worker pool uploads up to 3 chunks concurrently without spawning 100 simultaneous requests.
5. **Explicit Completion (`completeUpload`):** Parts are sorted numerically by `partNumber` and sent to the API, which finalizes the object in S3/GCS and removes the `localStorage` checkpoint.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant B as Browser
    participant API as App API
    participant S3 as Object Storage (S3/GCS)

    B->>API: POST /uploads/init { filename, size }
    API->>S3: CreateMultipartUpload
    S3-->>API: uploadId
    API-->>B: { uploadId }
    loop For each missing 5MB part
        B->>API: GET /uploads/:id/part-url?part=N
        API-->>B: Presigned PUT URL (TTL 5m)
        B->>S3: PUT chunk N (XHR progress)
        S3-->>B: 200 OK + ETag header
        Note over B: Persist { partNumber: N, etag }
    end
    B->>API: POST /uploads/:id/complete { parts }
    API->>S3: CompleteMultipartUpload
    S3-->>API: 200 OK
    API-->>B: { fileUrl, status: "COMPLETED" }
```

## 7. Data Model & Constraints Required

```sql
-- Server-side upload tracking (PostgreSQL)
CREATE TABLE uploads (
    upload_id       UUID PRIMARY KEY,
    owner_id        UUID NOT NULL,
    object_key      TEXT NOT NULL UNIQUE,
    s3_upload_id    TEXT NOT NULL,
    expected_size   BIGINT NOT NULL CHECK (expected_size > 0),
    status          TEXT NOT NULL CHECK (status IN ('INITIATED', 'COMPLETED', 'ABORTED')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at    TIMESTAMPTZ
);
```

```text
// Client localStorage checkpoint shape
// Key: "upload:demo.mp4:524288000:1733400000000"
{
  "uploadId": "a1b2c3d4-...",
  "completedParts": {
    "1": "9b2cf535f27731c974343645a3985328",
    "2": "4d186321c1a7f0f354b297e8914ab240"
  }
}
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Single `POST` through API):**
| Step | File Size | Network Event | API Server | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 500 MB | Upload reaches 450 MB | Worker buffers 450 MB RAM | High memory pressure |
| 2 | 500 MB | Wi-Fi drops for 3s | Connection resets | Progress lost; restarts at 0 MB |

**Fixed (Direct Presigned Multipart + Checkpoints):**
| Step | File Size | Network Event | Client Storage | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 500 MB (100 parts) | Parts 1–90 finish, Wi-Fi drops on 91 | `completedParts` has 1..90 | 450 MB safely in S3 |
| 2 | User resumes | Re-runs `uploadResumable` | Skips parts 1..90 | Uploads only parts 91..100, completes |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 1 giant `POST` to API + 1 `PUT` from API to S3 (double bandwidth).
- **Fixed round trips:** 1 `init` + `N` presigned `PUT`s directly to S3 + 1 `complete` (or batch-sign 10 part URLs per API call to cut API round trips by 10x).
- **Locking / Isolation:** `uploads` row updated atomically on `complete` (`WHERE status = 'INITIATED'`).
- **Consistency:** S3 multipart upload is atomic on `CompleteMultipartUpload`—the object does not exist at `object_key` until all parts are assembled.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Missing `ETag` in CORS** | `xhr.getResponseHeader('ETag')` returns `null` | Configure bucket CORS `ExposeHeaders: ["ETag"]` |
| **Presigned URL expires mid-pause** | User pauses for 20 min; old part URL returns `403` | Fetch part URLs just-in-time before each chunk rather than pre-signing all 100 at `init` |
| **Abandoned multipart uploads** | User closes tab at 40% forever, incurring S3 storage cost | Set an S3 Bucket Lifecycle Rule to `AbortIncompleteMultipartUpload` after 7 days |
| **User edits file locally** | Same filename, different content | Include `file.lastModified` and `file.size` in the `localStorage` fingerprint |
| **0-byte file** | `Math.ceil(0 / partSize)` = 0 parts | Use single presigned `PUT` for files `< 5 MiB` instead of multipart |

## 11. Security & Privacy Notes

- **Enforce `owner_id` on `/part-url` and `/complete`:** Always verify the authenticated user owns `uploadId` before signing part URLs or completing the upload.
- **Short-lived presigned URLs (1–5 min):** Limits blast radius if a URL leaks.
- **Content-Type & Size Constraints:** Sign `Content-Length` / `Content-Type` conditions where supported, and verify actual object size via `HeadObject` on `/complete` before marking `COMPLETED`.
- **Clean up `localStorage`:** Clear upload checkpoints on logout.

## 12. Datastore Variants

| Provider / Store | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **AWS S3 / R2 / MinIO** | `CreateMultipartUpload` -> `UploadPart` -> `CompleteMultipartUpload` | Every part except the last must be `>= 5 MiB` |
| **Google Cloud Storage** | Resumable Upload URI (`POST ?uploadType=resumable`) + `Content-Range` `PUT`s | Chunk size must be a multiple of `256 KiB` |
| **tus Protocol** | Standardized `PATCH` + `Upload-Offset` resumable protocol | Great if self-hosting `tusd` or using Cloudflare Stream |
| **Client State** | `localStorage` or `IndexedDB` | `localStorage` is synchronous and plenty for ~100 part ETags |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Upload 12 MiB file with 5 MiB partSize | 3 parts uploaded (`5, 5, 2 MiB`), `completeUpload` called with sorted parts |
| Resume after failure | Fail part 2, re-run `uploadResumable` with same file | Part 1 skipped; only part 2 & 3 uploaded |
| Progress reporting | Mock XHR `onprogress` events | `percent` increases monotonically from `0` to `100` |
| Abort mid-upload | Trigger `AbortController.abort()` | In-flight XHR aborted, rejects with `AbortError`, checkpoint preserved |
| Missing ETag header | Omit `ETag` from mock XHR response | Rejects with explicit CORS `ETag` error |

## 14. When NOT to Use It

- **Small files (< 5 MiB)** (avatars, thumbnails, PDFs): A single presigned `PUT` URL is simpler and avoids the extra `init` and `complete` round trips.
- **Tiny JSON/text payloads:** Standard `POST` with `Content-Encoding: gzip` suffices.

## 15. Related Patterns

- [File Upload with Presigned and Resumable Uploads](../../api-patterns/01-resources/06-file-upload-with-presigned-and-resumable-uploads.md)
- [Long-Running Operations with 202 and Polling](../../api-patterns/01-resources/05-long-running-operations-with-202-and-polling.md)
- [Accessibility for Async UI](../05-resilience-and-performance/05-accessibility-for-async-ui.md)

## 16. Interview Questions

<details>
<summary>1. Why use presigned URLs directly from the browser instead of uploading through the API server?</summary>
Uploading through the API server doubles network bandwidth (Client -> API -> S3), consumes API worker threads/memory, and hits gateway payload or timeout limits. Presigned URLs offload 100% of the binary transfer directly to S3/GCS while keeping authorization in your API.
</details>

<details>
<summary>2. Why does the S3 bucket CORS configuration need `ExposeHeaders: ["ETag"]` for multipart uploads?</summary>
By default, browsers hide response headers other than CORS-safelisted headers from JavaScript. S3 returns the MD5 `ETag` of each uploaded part in the `ETag` response header, and the client must collect every `(partNumber, ETag)` pair to pass to `CompleteMultipartUpload`. Without `ExposeHeaders: ["ETag"]`, `xhr.getResponseHeader('ETag')` returns `null`.
</details>

<details>
<summary>3. How do you prevent orphaned multipart parts from inflating your S3 bill when users abandon uploads?</summary>
Configure an S3 Bucket Lifecycle rule (`AbortIncompleteMultipartUpload`) to automatically delete uncompleted multipart upload parts after a retention window (e.g., 7 days).
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Add exponential retry per chunk</summary>
Wrap `putChunkWithXhr` in a per-chunk retry helper (up to 3 attempts) so a single transient 503 or socket reset doesn't abort the whole 500 MB upload.

```pseudo
FUNCTION uploadPartWithRetry(url, chunk, maxRetries = 3)
    FOR attempt = 0 TO maxRetries
        TRY
            RETURN putChunkWithXhr(url, chunk)
        CATCH err
            IF err.name == "AbortError" OR attempt == maxRetries THEN THROW err
            SLEEP(1000 * (2 ^ attempt))
        END TRY
    END FOR
END FUNCTION
```
</details>

## 18. Summary

- Upload large files **directly to object storage** via short-lived presigned URLs to keep binary traffic off your API servers.
- Slice files with `file.slice()` (5 MiB+ parts), track byte-level progress via `XHR.upload.onprogress`, and persist `{ uploadId, completedParts }` in `localStorage`.
- Always expose `ETag` in bucket CORS and configure an S3 lifecycle rule to clean up abandoned multipart uploads.

## 19. Further Reading

- [AWS S3 Documentation: Uploading and copying objects using multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [MDN: Using files from web applications](https://developer.mozilla.org/en-US/docs/Web/API/File_API/Using_files_from_web_applications)

---

**Navigation:** [Previous: Optimistic Chat Send with Ack](./02-optimistic-chat-send-with-ack.md) | [Section Index](./README.md) | [Next: Notifications and Badges](./04-notifications-and-badges.md)
