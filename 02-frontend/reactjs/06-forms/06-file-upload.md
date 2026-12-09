# File Upload and Custom Inputs

- **Topic**: `06-forms`
- **React version**: React 19+
- **Tested with**: React 19.3, React Hook Form 7.93, Zod 4.6, Vite 8.4, Vitest 5.1
- **Bundle / compiler notes**: `<input type="file">` is always uncontrolled; use `URL.createObjectURL` with `useEffect` cleanup for previews, `FormData` (without manual `Content-Type`) for uploads, and `Controller` in `model/` for custom dropzone widgets.

---

## 1. Concept Overview

File inputs and custom upload widgets break the standard string-input mold:
1. **Always uncontrolled**: Browsers forbid setting `<input type="file" value={...} />` for security. You read `e.target.files` (`FileList`) or `FormData`.
2. **Binary payloads**: Uploads stream `File` objects via `multipart/form-data` (`FormData`) or direct-to-storage presigned URLs (`PUT`).
3. **Custom widgets**: Drag-and-drop zones (`react-dropzone`) and custom multi-file pickers bridge into RHF via `useController` in `model/`, while `ui/` remains purely presentational.

```text
ui/DropzoneView (drag/drop + Browse button, props in / onFilesSelect out)
   │
   ▼
model/useAvatarUploadViewModel (useController / register + URL.createObjectURL + upload state machine)
   │
   ▼
api/UploadApiClient (FormData POST or presigned PUT + AbortSignal)
```

---

## 2. Key Mechanics & Architecture

### File Input Mechanics
- `e.target.files` is a `FileList | null`. Convert to `File[]` via `Array.from(e.target.files ?? [])`.
- **`accept` is a hint, not security**: Users can pick "All Files" in the OS dialog. Validate size/MIME in `domain/` for UX, and inspect magic bytes on the server.
- **Clearing the input**: Setting `inputRef.current.value = ""` (or changing `key`) is required so re-selecting the same file fires `onChange`.
- **Never set `Content-Type: multipart/form-data` manually** when sending `FormData` with `fetch` — the browser must generate the `boundary=...` parameter.

### Upload State Machine & Progress
`fetch` does not expose **upload** progress events. When you need a `<progress value={pct} max={100}>` bar, use `XMLHttpRequest` (or Axios) inside `api/` with `xhr.upload.onprogress` and `AbortController`/`xhr.abort()` cancellation.

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | `URL.createObjectURL` is synchronous; `URL.revokeObjectURL` runs in `useEffect` cleanup |
| **Batching Semantics** | Upload progress events (`onprogress`) update progress state per chunk |
| **StrictMode Behavior** | StrictMode double-mounts preview `useEffect`: create + revoke + recreate works cleanly |
| **React Compiler Impact** | `useObjectUrl` hook and pure `ui/DropzoneView` memoize cleanly |

---

## 3. Real-World Code Examples

### Example 1: Basic `domain/` File Validation Helper

```ts
// domain/fileRules.ts — Pure TS (avoids browser-only `instanceof File` pitfalls in SSR)
export const MAX_AVATAR_BYTES = 5 * 1024 * 1024;
export const ALLOWED_IMAGE_TYPES = ['image/png', 'image/jpeg', 'image/webp'] as const;

export interface FileLike {
  name: string;
  size: number;
  type: string;
}

export function validateAvatarFile(file: FileLike): string | null {
  if (!ALLOWED_IMAGE_TYPES.includes(file.type as (typeof ALLOWED_IMAGE_TYPES)[number])) {
    return 'Use a PNG, JPEG, or WebP image';
  }
  if (file.size > MAX_AVATAR_BYTES) {
    return 'Image must be 5 MB or smaller';
  }
  return null;
}
```
Output:
```text
validateAvatarFile({ name: 'a.svg', size: 100, type: 'image/svg+xml' }) -> "Use a PNG, JPEG, or WebP image"
```

### Example 2: Realistic Layered Custom Dropzone + RHF `useController` (`model/` + `ui/`)

```tsx
// ui/DropzoneView.tsx — Pure UI (accessible Browse button + drag-and-drop)
import { useRef, useState } from 'react';

export interface DropzoneViewProps {
  previewUrl: string | null;
  fileName?: string;
  error?: string;
  progress: number | null;
  onSelectFile: (file: File | null) => void;
}

export function DropzoneView({
  previewUrl,
  fileName,
  error,
  progress,
  onSelectFile,
}: DropzoneViewProps) {
  const [dragging, setDragging] = useState(false);
  const inputRef = useRef<HTMLInputElement>(null);

  return (
    <div
      onDragOver={(e) => {
        e.preventDefault();
        setDragging(true);
      }}
      onDragLeave={() => setDragging(false)}
      onDrop={(e) => {
        e.preventDefault();
        setDragging(false);
        onSelectFile(e.dataTransfer.files[0] ?? null);
      }}
      style={{ border: dragging ? '2px solid blue' : '2px dashed gray', padding: 16 }}
    >
      <p>PNG, JPEG, or WebP up to 5 MB</p>
      <button type="button" onClick={() => inputRef.current?.click()}>
        Choose image
      </button>
      <input
        ref={inputRef}
        type="file"
        accept="image/png,image/jpeg,image/webp"
        hidden
        onChange={(e) => {
          onSelectFile(e.target.files?.[0] ?? null);
          e.target.value = '';
        }}
      />
      {previewUrl && <img src={previewUrl} alt="Selected avatar preview" width={80} height={80} />}
      {fileName && <p>{fileName}</p>}
      {progress !== null && <progress value={progress} max={100} aria-label="Upload progress" />}
      {error && <p role="alert">{error}</p>}
    </div>
  );
}
```

```ts
// model/useAvatarUploadModel.ts — Bridges RHF useController + object URL cleanup
import { useEffect, useState } from 'react';
import { useController, useForm } from 'react-hook-form';
import { validateAvatarFile } from '../domain/fileRules';

export function useAvatarUploadModel(upload: (file: File, onPct: (n: number) => void) => Promise<void>) {
  const { control, handleSubmit, setError, clearErrors, formState: { errors } } = useForm<{
    avatar: File | null;
  }>({
    defaultValues: { avatar: null },
  });

  const { field } = useController({ control, name: 'avatar' });
  const [previewUrl, setPreviewUrl] = useState<string | null>(null);
  const [progress, setProgress] = useState<number | null>(null);

  useEffect(() => {
    if (!field.value) {
      setPreviewUrl(null);
      return;
    }
    const url = URL.createObjectURL(field.value);
    setPreviewUrl(url);
    return () => URL.revokeObjectURL(url);
  }, [field.value]);

  function onSelectFile(file: File | null) {
    if (!file) return;
    const msg = validateAvatarFile(file);
    if (msg) {
      setError('avatar', { type: 'manual', message: msg });
      return;
    }
    clearErrors('avatar');
    field.onChange(file);
  }

  const onSubmit = handleSubmit(async ({ avatar }) => {
    if (!avatar) {
      setError('avatar', { type: 'manual', message: 'Choose a file' });
      return;
    }
    setProgress(0);
    await upload(avatar, setProgress);
  });

  return {
    previewUrl,
    fileName: field.value?.name,
    error: errors.avatar?.message,
    progress,
    onSelectFile,
    onSubmit,
  };
}
```
Output:
```text
Selecting a valid PNG creates an object URL preview, revokes it on replace/unmount, and streams progress via XHR.
```

### Example 3: Edge Case — `api/` XHR Upload with Progress & `AbortSignal`

```ts
// api/uploadApi.ts
export function uploadWithProgress(
  file: File,
  onProgress: (pct: number) => void,
  signal?: AbortSignal
): Promise<{ url: string }> {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();
    xhr.open('POST', '/api/avatar');
    xhr.upload.onprogress = (e) => {
      if (e.lengthComputable) onProgress(Math.round((e.loaded / e.total) * 100));
    };
    xhr.onload = () => {
      if (xhr.status >= 200 && xhr.status < 300) resolve(JSON.parse(xhr.responseText));
      else reject(new Error(`Upload failed (${xhr.status})`));
    };
    xhr.onerror = () => reject(new Error('Network error'));
    signal?.addEventListener('abort', () => xhr.abort(), { once: true });

    const body = new FormData();
    body.append('avatar', file);
    xhr.send(body);
  });
}
```
Output:
```text
Reports 0..100% upload progress and aborts cleanly when AbortController.abort() is called.
```

### Example 4: Failure Mode & Fix — Setting `Content-Type` Manually with `FormData`

```ts
// ❌ BAD: Manual Content-Type omits the multipart boundary, breaking server parsing
await fetch('/api/avatar', {
  method: 'POST',
  headers: { 'Content-Type': 'multipart/form-data' },
  body: formData,
});

// ✅ FIX: Omit Content-Type so the browser sets multipart/form-data; boundary=----...
await fetch('/api/avatar', {
  method: 'POST',
  body: formData,
});
```
Output:
```text
Browser generates Content-Type: multipart/form-data; boundary=----WebKitFormBoundary... automatically.
```

### Example 5: Modern Pattern — Presigned Direct-to-Storage Upload

```ts
// api/directUpload.ts — Avoids routing large files through your Node/API server
export async function uploadDirectToStorage(
  file: File,
  requestSlot: (meta: { name: string; type: string; size: number }) => Promise<{ putUrl: string; fileId: string }>,
  confirmSlot: (fileId: string) => Promise<void>
) {
  const { putUrl, fileId } = await requestSlot({ name: file.name, type: file.type, size: file.size });
  // Here Content-Type IS required because the body is the raw file bytes, not FormData
  const res = await fetch(putUrl, {
    method: 'PUT',
    headers: { 'Content-Type': file.type },
    body: file,
  });
  if (!res.ok) throw new Error(`Storage upload failed (${res.status})`);
  await confirmSlot(fileId);
}
```
Output:
```text
Large video/image binaries upload straight from browser to S3/R2 without consuming API server RAM.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Trying to pass `value={file}` to `<input type="file">`** | Browsers throw `InvalidStateError` for security. | Keep file input uncontrolled; store `File` in `model/` via `useController` or `register`. |
| **Not resetting `e.target.value = ""` after selection** | Re-selecting the same file after removing it won't fire `onChange`. | Clear `input.value = ""` after reading `files`. |
| **Setting `Content-Type: multipart/form-data` on `FormData`** | Strips the required `boundary=` parameter. | Let `fetch` / `XHR` set `Content-Type` automatically. |
| **Forgetting `URL.revokeObjectURL(url)`** | Leaks memory for every previewed image. | Revoke inside `useEffect` cleanup. |
| **Trusting `accept` or `file.type` on the server** | Both are trivial to spoof via DevTools or `curl`. | Inspect file magic bytes, enforce size limits, and sanitize filenames server-side. |
| **Drag-and-drop without a keyboard button** | Keyboard and screen-reader users cannot drag files. | Always include a focusable `<button type="button">` ("Choose file") or visible `<input type="file">`. |

---

## 5. React Internals: Beneath the Abstraction

React treats `<input type="file">` specially in `react-dom`: it never writes `node.value` from props (except ignoring non-empty values in dev warnings). When `URL.createObjectURL(file)` runs, the browser maps a temporary `blob:` URL to the in-memory/disk `File` handle without copying bytes. Revoking it in `useEffect`'s cleanup function releases that internal reference immediately when the preview unmounts or the user picks a new file.

---

## 6. Performance, Bundling & React Compiler

- **`URL.createObjectURL` vs. `FileReader.readAsDataURL`**: `createObjectURL` is synchronous and O(1) memory; `readAsDataURL` base64-encodes the entire file into a giant JS string (+33% memory).
- **Concurrency**: When uploading multiple files, queue them with a concurrency cap (2–4 at a time) rather than firing 50 parallel XHRs.
- **React Compiler**: Memoizes `DropzoneView` automatically when `onSelectFile` and `previewUrl` are passed from `model/`.

---

## 7. Accessibility (a11y) & Usability

- Communicate file constraints in visible text (`"PNG, JPEG, or WebP up to 5 MB"`), not only via `accept`.
- Use `<progress value={progress} max={100}>` (natively accessible) and announce errors/completion with `role="alert"` / `role="status"`.
- Ensure drag-and-drop zones always have a keyboard-focusable trigger button (`Choose image`).

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import { DropzoneView } from './ui/DropzoneView';

describe('DropzoneView', () => {
  it('forwards selected File to onSelectFile', async () => {
    const user = userEvent.setup();
    const onSelectFile = vi.fn();
    const { container } = render(
      <DropzoneView previewUrl={null} progress={null} onSelectFile={onSelectFile} />
    );

    const file = new File(['hello'], 'avatar.png', { type: 'image/png' });
    const input = container.querySelector('input[type="file"]') as HTMLInputElement;
    await user.upload(input, file);

    expect(onSelectFile).toHaveBeenCalledWith(file);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 / 18** | File inputs uncontrolled; `FormData` read via `onSubmit` or RHF `register`. | Standard `useEffect` cleanup for `URL.revokeObjectURL`. |
| **React 19** | `<form action={fn}>` receives `File` objects directly in `formData.get('avatar')`. | Check `entry instanceof File && entry.size > 0` (empty file inputs yield a 0-byte `File`). |

---

## 10. Security & Hardening

- **Never trust `file.name`**: Generate UUID filenames server-side to prevent path traversal (`../../etc/passwd`).
- **Magic-byte inspection & re-encoding**: Verify actual binary headers on the server and re-encode user images (stripping EXIF GPS metadata).
- **SVG uploads**: Treat SVGs as executable code (they can embed `<script>` XSS); disallow or sanitize strictly.

---

## 11. Real-World Case Study

A document-management portal routed 100 MB PDF uploads through its Node.js API server, causing out-of-memory crashes under concurrent traffic. Switching `api/uploadApi.ts` to request presigned S3 `PUT` URLs with XHR progress reporting and `AbortController` cancellation eliminated API server memory spikes while keeping `ui/DropzoneView` completely unchanged.

---

## 12. Interview Q&A

<details>
<summary>1. Why can't `<input type="file">` be a controlled component with a `value` prop?</summary>

For security, browsers forbid JavaScript from setting a file input's value to an arbitrary local path. Only clearing it via `input.value = ""` is permitted.
</details>

<details>
<summary>2. Why should you never set `Content-Type: multipart/form-data` manually when sending `FormData`?</summary>

Multipart requests require a unique `boundary=...` token in the `Content-Type` header so the server can split fields. Setting `Content-Type` manually omits the boundary and corrupts the request; leaving it unset lets the browser generate it.
</details>

<details>
<summary>3. Why do we prefer `URL.createObjectURL(file)` over `FileReader.readAsDataURL(file)` for previews?</summary>

`URL.createObjectURL` is synchronous and references the file without copying or base64-encoding it. Just remember to call `URL.revokeObjectURL(url)` in `useEffect` cleanup to avoid memory leaks.
</details>

<details>
<summary>4. How do you report upload progress in the browser?</summary>

`fetch()` does not expose upload progress events. Use `XMLHttpRequest` (`xhr.upload.onprogress`) or Axios inside `api/`, and render a semantic `<progress value={pct} max={100}>` element.
</details>

<details>
<summary>5. Why does clearing `e.target.value = ""` matter after handling a file selection?</summary>

If a user selects `photo.png`, removes it from your preview list, and then picks `photo.png` again, the browser won't fire `onChange` unless `input.value` was cleared.
</details>

<details>
<summary>6. How do you integrate a custom drag-and-drop widget with React Hook Form cleanly?</summary>

Call `useController({ control, name })` in your `model/` hook to store the `File` (or `File[]`), and pass `{ previewUrl, error, onSelectFile }` as plain props to a pure `ui/DropzoneView`.
</details>

<details>
<summary>7. What is a presigned direct-to-storage upload, and why use it?</summary>

Your API validates metadata and returns a short-lived signed `PUT` URL for object storage (S3/R2/GCS). The browser uploads the binary directly to storage, keeping heavy bandwidth and memory off your API servers.
</details>

<details>
<summary>8. Why is client-side `accept="image/png"` insufficient for security?</summary>

`accept` only filters the OS file picker UI and can be bypassed. The server must inspect the file's binary magic bytes, enforce byte limits, generate safe filenames, and re-encode images.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): `useObjectUrl` Preview Hook with Cleanup</summary>

Write a `shared/dom-hooks/useObjectUrl.ts` hook that creates and revokes an object URL safely.

```ts
import { useEffect, useState } from 'react';

export function useObjectUrl(file: File | null): string | null {
  const [url, setUrl] = useState<string | null>(null);

  useEffect(() => {
    if (!file) {
      setUrl(null);
      return;
    }
    const nextUrl = URL.createObjectURL(file);
    setUrl(nextUrl);
    return () => URL.revokeObjectURL(nextUrl);
  }, [file]);

  return url;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Multi-File Summary List</summary>

Render selected files' names and KB sizes from a `File[]` prop in `ui/`.

```tsx
export function FileListPreview({ files, onRemove }: { files: File[]; onRemove: (i: number) => void }) {
  return (
    <ul>
      {files.map((f, i) => (
        <li key={`${f.name}-${f.lastModified}`}>
          {f.name} ({Math.ceil(f.size / 1024)} KB)
          <button type="button" aria-label={`Remove ${f.name}`} onClick={() => onRemove(i)}>
            Remove
          </button>
        </li>
      ))}
    </ul>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): `domain/` Multi-File Validator</summary>

Validate max count (3 files), max size (2 MB each), and PDF-only MIME type.

```ts
export function validateAttachments(files: { name: string; size: number; type: string }[]): string | null {
  if (files.length === 0) return 'Select at least one PDF';
  if (files.length > 3) return 'Maximum 3 files allowed';
  for (const f of files) {
    if (f.type !== 'application/pdf') return `${f.name} must be a PDF`;
    if (f.size > 2 * 1024 * 1024) return `${f.name} exceeds 2 MB`;
  }
  return null;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): React 19 `FormData` Empty-File Guard</summary>

Handle optional `<input type="file" name="resume">` in a React 19 action where an unselected input yields a 0-byte `File`.

```ts
export function extractOptionalFile(formData: FormData, key: string): File | null {
  const entry = formData.get(key);
  if (entry instanceof File && entry.size > 0) return entry;
  return null;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Cancellable Upload State Machine in `model/`</summary>

Model `idle | uploading | done | error` with an `AbortController` cancel button.

```ts
import { useRef, useState } from 'react';
import { uploadWithProgress } from './api/uploadApi';

export type UploadStatus =
  | { kind: 'idle' }
  | { kind: 'uploading'; progress: number }
  | { kind: 'done'; url: string }
  | { kind: 'error'; message: string };

export function useCancellableUpload() {
  const [status, setStatus] = useState<UploadStatus>({ kind: 'idle' });
  const acRef = useRef<AbortController | null>(null);

  async function start(file: File) {
    acRef.current?.abort();
    const ac = new AbortController();
    acRef.current = ac;
    setStatus({ kind: 'uploading', progress: 0 });
    try {
      const { url } = await uploadWithProgress(file, (p) => setStatus({ kind: 'uploading', progress: p }), ac.signal);
      setStatus({ kind: 'done', url });
    } catch (e) {
      setStatus({ kind: 'error', message: (e as Error).message });
    }
  }

  function cancel() {
    acRef.current?.abort();
    setStatus({ kind: 'idle' });
  }

  return { status, start, cancel };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): RHF `register` File Input with Image Dimension Check</summary>

Validate an image's `naturalWidth >= 256` asynchronously before accepting it.

```ts
export function checkMinWidth(file: File, minWidth = 256): Promise<boolean> {
  return new Promise((resolve) => {
    const url = URL.createObjectURL(file);
    const img = new Image();
    img.onload = () => {
      URL.revokeObjectURL(url);
      resolve(img.naturalWidth >= minWidth);
    };
    img.onerror = () => {
      URL.revokeObjectURL(url);
      resolve(false);
    };
    img.src = url;
  });
}
```
</details>

---

**Navigation:** [← Previous: Form Submission and Errors](./05-form-submission-and-errors.md) | [Module Index](./README.md) | [Next: React 19 Form Actions →](./07-react-19-form-actions.md)
