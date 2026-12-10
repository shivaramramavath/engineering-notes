# React Dropzone (`react-dropzone`)

- **Category**: Browser APIs / Forms
- **Package**: `react-dropzone`
- **Version tested**: `14.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/` | `model/`

---

## 1. Purpose & When to Use (and Not Use)

`react-dropzone` is a lightweight hook (`useDropzone`) and component (`<Dropzone>`) that turns any element into an accessible HTML5 drag-and-drop file upload zone with click-to-browse, keyboard activation, MIME/extension filtering (`accept`), size limits (`maxSize`), and structured rejection reasons.

**Use it when:**
- Users upload documents, images, or CSVs via drag-and-drop plus file picker fallback.
- You need client-side MIME, file-count, and byte-size pre-validation with accessible keyboard and screen-reader support.

**Do NOT use it when:**
- A single native `<input type="file" accept="image/*" />` inside a `<label>` already meets the UX requirements.
- You rely on `accept` alone as a security boundary — always validate file signatures and sizes on the server as well.

---

## 2. Installation & Setup

```bash
npm install react-dropzone
```

- Bundled TypeScript types are included (`Accept`, `FileRejection`, `DropzoneOptions`).

---

## 3. Minimal Layered Example

Keep file validation rules in `domain/`, upload orchestration in `model/`, and `useDropzone` inside `ui/` (emitting selected/rejected files via props).

```ts
// src/features/attachments/domain/attachmentRules.ts — Pure TS (no React)
export const MAX_ATTACHMENT_BYTES = 5 * 1024 * 1024; // 5 MB
export const ALLOWED_MIME_TYPES = {
  'image/png': ['.png'],
  'image/jpeg': ['.jpg', '.jpeg'],
  'application/pdf': ['.pdf'],
} as const;
```

```tsx
// src/features/attachments/ui/FileDropzone.tsx — UI only (no api/ or state/ imports)
import { useDropzone, type Accept, type FileRejection } from 'react-dropzone';

export interface FileDropzoneProps {
  accept: Accept;
  maxSizeBytes: number;
  disabled?: boolean;
  onFilesAccepted: (files: File[]) => void;
  onFilesRejected?: (rejections: FileRejection[]) => void;
}

export function FileDropzone({
  accept,
  maxSizeBytes,
  disabled = false,
  onFilesAccepted,
  onFilesRejected,
}: FileDropzoneProps) {
  const { getRootProps, getInputProps, isDragActive } = useDropzone({
    accept,
    maxSize: maxSizeBytes,
    disabled,
    onDropAccepted: onFilesAccepted,
    onDropRejected: onFilesRejected,
  });

  return (
    <div
      {...getRootProps()}
      className={`cursor-pointer rounded-lg border-2 border-dashed p-6 text-center transition-colors ${
        isDragActive ? 'border-blue-500 bg-blue-50' : 'border-slate-300 bg-slate-50'
      }`}
    >
      <input {...getInputProps()} aria-label="Upload attachment" />
      <p className="text-sm font-medium text-slate-700">
        {isDragActive ? 'Drop files here…' : 'Drag & drop files here, or click to browse'}
      </p>
    </div>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useDropzone(options)` | Returns root/input prop getters & drag state | `ui/` | Manages drag counter, keyboard Enter/Space, and input reset |
| `getRootProps()` | Props for the drop container | `ui/` | Merges `onClick`, `onKeyDown`, `onDrag*`, and `role="presentation"` |
| `getInputProps()` | Props for the hidden `<input type="file">` | `ui/` | Always render inside the root element |
| `isDragActive` | Boolean while valid/any drag hovers zone | `ui/` | Also exposes `isDragAccept` and `isDragReject` |
| `onDropAccepted` / `onDropRejected` | Split callbacks for valid vs invalid files | `ui/` → `model/` | Prefer over single `onDrop` for cleaner error handling |

---

## 5. Gotchas & Common Mistakes

- **Passing `accept` as a comma-separated string (`"image/*"`):** `react-dropzone` v14+ requires an `Accept` object (`{ 'image/*': [] }`), not a string.
- **Putting `<button>` inside `getRootProps()` without `stopPropagation()`:** Clicking the inner button bubbles to `getRootProps().onClick` and opens the file dialog twice unless handled or separated.
- **Leaking `URL.createObjectURL(file)` previews:** Always revoke object URLs in a `useEffect` cleanup (`URL.revokeObjectURL(url)`) when removing previews or unmounting.
- **Running upload `fetch` inside `onDropAccepted` in `ui/`:** Keep `ui/` pure; pass `File[]` up to `model/` to invoke your `api/` upload client.

---

## 6. Layer Fit & Replaceability

`react-dropzone` belongs in `ui/` (or `shared/ui/FileDropzone.tsx`). It receives `accept` and `maxSizeBytes` constraints from `domain/` via `model/` props and emits `File[]` / `FileRejection[]` back up. Swapping it for a native `<input type="file">` or custom drag-and-drop hook affects only that single `ui/` component.

---

## 7. Official Links & Further Reading

- [Official Docs (`react-dropzone.js.org`)](https://react-dropzone.js.org/)
- Deep dive in this track: [File API, Drag-and-Drop & `react-dropzone`](../25-browser-apis-in-react/16-file-api-drag-and-drop-and-react-dropzone.md) and [File Upload](../06-forms/06-file-upload.md)
