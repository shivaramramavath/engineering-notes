# File Upload Risks

> **Summary:** Unvalidated file uploads can lead to stored XSS, path traversal, denial of service, or server-side code execution; mitigated by strict extension/MIME/magic-byte allowlists, random filenames, image re-encoding, non-executable storage outside the webroot, and serving downloads from a separate sandboxed domain.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Cross-Site Scripting (XSS)](./02-xss.md), [Security Misconfiguration](./06-security-misconfiguration.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20–25 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
**File Upload Risks** (CWE-434, spanning **`A01:2025` Broken Access Control**, **`A02:2025` Security Misconfiguration**, and **`A05:2025` Injection**) arise when a web application accepts user-uploaded files (avatars, invoices, CSVs, attachments) without strictly validating their type, size, filename, and storage/serving context. Uncontrolled uploads can overwrite critical files via path traversal, execute server-side scripts if placed in an executable webroot, trigger **Stored XSS** via SVG/HTML files, or exhaust disk/CPU via zip bombs.

---

## 2. Why It Exists
Accepting binary files crosses multiple trust boundaries at once:
1. **Filename boundary:** User-supplied filenames may contain `../` path traversal sequences or special characters.
2. **Content boundary:** HTTP `Content-Type` headers and file extensions can be trivially spoofed.
3. **Storage & Serving boundary:** Storing uploads inside the web server's executable directory or serving `.svg`/`.html` from the app's primary origin turns uploaded data into active code.

---

## 3. Intuition & Analogy
Think of airport checked baggage screening. You don't trust the paper luggage tag the passenger wrote ("Clothes Only")—you X-ray the bag's actual contents (magic bytes / image re-encoding), replace their handwritten tag with a barcode ID (random UUID filename), cap the weight (file size limit), and store it in a locked cargo hold separate from the cockpit (object storage outside the webroot).

---

## 4. How It Works
```mermaid
flowchart TD
    U["User Uploads File"] --> S1["1. Enforce Max Size & Rate Limit"]
    S1 --> S2["2. Allowlist Extension + Inspect Magic Bytes"]
    S2 --> S3["3. Re-encode Images / Strip Metadata (EXIF)"]
    S3 --> S4["4. Generate Random UUID Filename (Ignore User Path)"]
    S4 --> S5["5. Store in Private Object Storage (Non-Executable)"]
    S5 --> S6["6. Serve via Separate Sandboxed Domain +<br/>Content-Disposition: attachment + nosniff"]
```

### Core Threat Categories in File Uploads
- **Server-Side Execution:** Uploading an executable script (e.g., `.php`, `.jsp`) into a webroot where the server executes it.
- **Stored XSS via Uploads:** Uploading `.svg` or `.html` files served inline on the main application origin (`app.example`).
- **Path Traversal:** Using filenames like `../../config/settings` to overwrite existing files.
- **Denial of Service (DoS):** Uploading multi-gigabyte files, zip bombs (tiny `.zip` expanding to gigabytes), or "pixel flood" images (tiny PNG declaring 100,000 × 100,000 dimensions).
- **Metadata / Privacy Leaks:** Uploaded photos retaining GPS coordinates and camera info in EXIF metadata.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Magic Bytes (File Signature)** | The initial bytes of a file (e.g., `%PDF-` or PNG's `89 50 4E 47`) identifying its true format regardless of extension. |
| **Image Re-encoding** | Decoding an uploaded image and re-saving it via a safe image library, stripping EXIF metadata and any hidden trailing data. |
| **`Content-Disposition: attachment`** | HTTP header instructing the browser to download the file rather than render it inline in the browser tab. |
| **`X-Content-Type-Options: nosniff`** | Header preventing browsers from MIME-sniffing a text/plain or binary file into executable HTML/JS. |
| **Sandboxed Origin** | Serving user uploads from a separate domain (e.g., `usercontent.example`) so any active content cannot access `app.example` cookies/DOM. |

---

## 6. Worked Example / Numerical
Consider hardening an avatar upload endpoint (`POST /api/profile/avatar`):

1. **Size limit:** Reject payloads $> 2\text{ MB}$ at the reverse proxy/API gateway before buffering into memory.
2. **Allowlist:** Accept *only* `.jpg`, `.jpeg`, `.png`, `.webp` (note: **exclude `.svg`** for avatars because SVG is XML and can contain `<script>`!).
3. **Content verification & re-encoding:**
   ```pseudo
   if file.size > 2_000_000: return 413
   if not magic_bytes_match(file.header, ["JPEG", "PNG", "WEBP"]): return 415
   img = safe_image_decode(file.bytes, max_pixels=4096*4096)
   clean_bytes = reencode_as_webp(img)  # strips EXIF GPS & embedded chunks
   ```
4. **Storage:** Save to private S3/object storage as `avatars/<uuidv4>.webp` (never use the user-supplied filename in the filesystem path).
5. **Serving:** Serve from `https://cdn-usercontent.example/avatars/<uuid>.webp` with:
   ```http
   Content-Type: image/webp
   X-Content-Type-Options: nosniff
   Content-Disposition: inline
   ```
   (For non-image downloads like PDFs/CSVs, add `Content-Disposition: attachment; filename="report.pdf"`.)

---

## 7. Advantages, Disadvantages & Trade-Offs
| Control | Benefit | Trade-Off |
| :--- | :--- | :--- |
| **Separate Sandboxed Domain (`usercontent`)** | Isolates SOP/cookies even if an HTML/SVG slips through | Requires extra DNS/CDN/TLS setup |
| **Image Re-encoding** | Strips EXIF privacy leaks and embedded payloads | Adds CPU work; may slightly alter image quality |
| **Direct-to-Object-Storage Presigned URLs** | Offloads bandwidth from app servers; avoids webroot completely | Must still trigger async validation/scanning before publishing |
| **Extension Allowlist Only** | Simple | Insufficient alone because extensions can be spoofed |

---

## 8. Comparison Table
| Aspect | Weak Upload Handling | Hardened Upload Pipeline |
| :--- | :--- | :--- |
| **Filename** | Uses `file.originalname` directly | Generates random UUID; original name stored only as DB metadata |
| **Type Check** | Trusts `Content-Type` header or `.ext` blocklist | Allowlist extension + magic bytes + parser/re-encoding |
| **Storage** | Local `./public/uploads/` inside webroot | Private object storage outside webroot |
| **Serving** | Same origin (`app.example/uploads/...`) | Separate sandboxed domain + `nosniff` + `Content-Disposition` |

---

## 9. Real-World Usage
- **Large Platforms:** Major web platforms serve all user-uploaded media from an isolated domain (e.g., `*.googleusercontent.com`, `*.githubusercontent.com`) so uploaded files never share an origin with authenticated app sessions.
- **Presigned S3 Uploads:** Modern SaaS apps issue short-lived presigned upload URLs with strict `Content-Length-Range` conditions, then run an asynchronous serverless worker (antivirus + magic-byte/re-encoding check) before moving the file from a quarantine bucket to the serving bucket.

---

## 10. Common Misconceptions
1. **"Checking the HTTP `Content-Type` header (`image/png`) is enough."** — False. The client controls `Content-Type` completely and can set `image/png` on an HTML or PHP file.
2. **"Blocking `.php` and `.exe` with a blocklist is safe."** — False. Blocklists miss alternative extensions (`.phtml`, `.php5`, `.svg`, `.html`) and case/OS variations. Always use an **allowlist**.
3. **"`.svg` is just a harmless image format."** — False. SVG is an XML document format that supports embedded `<script>` tags and event handlers—serving user-uploaded SVGs inline on your main origin causes Stored XSS.

---

## 11. Quick Revision
- **File uploads** introduce risks of **code execution**, **Stored XSS (SVG/HTML)**, **path traversal**, **DoS (zip/pixel bombs)**, and **EXIF privacy leaks**.
- **Never trust** client `Content-Type` or user-supplied filenames.
- **Primary defences:** **Allowlist** extensions + **magic bytes** + **re-encode images**, enforce **size/pixel limits**, generate **UUID filenames**, and store **outside the webroot** (object storage).
- **Serving defences:** Serve from a **separate sandboxed origin**, set **`X-Content-Type-Options: nosniff`**, and use **`Content-Disposition: attachment`** for downloadable documents.
- **1-Minute Spoken Interview Answer:** "Unvalidated file uploads can lead to stored XSS, path traversal, DoS, or server-side code execution. Because client-provided filenames and Content-Type headers are untrusted, we defend in layers: enforce strict file size limits, use an allowlist of extensions paired with magic-byte verification, re-encode images to strip EXIF metadata and embedded payloads, and save files under random UUID names in non-executable object storage outside the webroot. Finally, serve user uploads from a separate sandboxed domain with `X-Content-Type-Options: nosniff` and `Content-Disposition: attachment` for non-image files."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is trusting the `Content-Type` header or file extension alone unsafe for uploads?</summary>

- **Concise Answer (2–5 sentences):** Both the filename extension and the `Content-Type` header in a `multipart/form-data` request are supplied by the client and can be trivially changed before sending. An attacker can upload an HTML or script file while labelling it `avatar.png` and `image/png`. You must inspect the actual file bytes (magic bytes) and ideally parse/re-encode the file on the server.
- **Go Deeper:** Even magic bytes can be prepended to a polyglot file, which is why re-encoding images and storing files outside executable webroots are also required.
- **Likely Follow-Up:** *Should you use an allowlist or a blocklist for extensions?* — Always an allowlist of only the specific formats the feature needs.
- **Common Trap:** Relying on browser `<input accept="image/*">` for security—that is only a UI hint.
</details>

<details>
<summary>2. [Basic] Why is allowing `.svg` uploads dangerous if served inline on the main domain?</summary>

- **Concise Answer (2–5 sentences):** SVG is an XML-based vector format that can legally contain `<script>` elements and `onload` event handlers. If a user uploads a malicious SVG and the server serves it inline with `Content-Type: image/svg+xml` on the main application origin, opening that image URL executes JavaScript in the victim's browser—causing Stored XSS.
- **Go Deeper:** If SVGs are truly needed, either sanitise them with a strict XML/SVG sanitiser, rasterise them to PNG/WebP on upload, or serve them from a separate sandboxed domain with `Content-Disposition: attachment`.
- **Likely Follow-Up:** *What about `.html` or `.htm` uploads?* — Same issue; never serve user-uploaded HTML inline on your main origin.
- **Common Trap:** Grouping `.svg` with `.png` and `.jpg` in an "safe image" allowlist.
</details>

<details>
<summary>3. [Basic] How do you prevent Path Traversal in file uploads?</summary>

- **Concise Answer (2–5 sentences):** Never use the user-supplied filename when constructing the storage path on disk. Instead, generate a fresh server-side identifier (such as a UUIDv4) with a safe extension from your allowlist, and store the user's original display name purely as a database metadata field.
- **Go Deeper:** If you ever must preserve part of a filename, strip all directory components (`basename`), reject `..` and null bytes, and verify the canonicalised path stays strictly inside the target directory.
- **Likely Follow-Up:** *Where should uploaded files be stored?* — In private cloud object storage (S3/GCS) or a non-executable directory completely outside the web server's document root.
- **Common Trap:** Doing `filename.replace("../", "")` once (which can be bypassed by `....//`).
</details>

<details>
<summary>4. [Intermediate] Why should user-uploaded files be served from a separate domain (e.g., `usercontent.example`)?</summary>

- **Concise Answer (2–5 sentences):** Browsers isolate cookies, `localStorage`, and DOM access by **origin** (scheme + host + port). If an uploaded file ever manages to execute script (like an SVG or HTML file), serving it from a completely separate domain prevents that script from reading session cookies or making authenticated `fetch()` requests to the main application (`app.example`).
- **Go Deeper:** Note that a sibling subdomain (`cdn.app.example`) still shares the registrable domain for cookies scoped to `.app.example`, so a truly separate domain (like `googleusercontent.com`) provides stronger isolation.
- **Likely Follow-Up:** *What headers should accompany downloads?* — `X-Content-Type-Options: nosniff` and `Content-Disposition: attachment`.
- **Common Trap:** Serving uploads from `app.example/uploads/` on the exact same origin.
</details>

<details>
<summary>5. [Intermediate] What does `X-Content-Type-Options: nosniff` do for uploaded files?</summary>

- **Concise Answer (2–5 sentences):** Some browsers historically used "MIME sniffing"—inspecting the first bytes of a response and treating a file served as `text/plain` as `text/html` if it looked like HTML. `X-Content-Type-Options: nosniff` forces the browser to strictly obey the server's declared `Content-Type` header and refuse to execute scripts/stylesheets with mismatched MIME types.
- **Go Deeper:** Always pair `nosniff` with an explicit, accurate `Content-Type` header (never omit `Content-Type`).
- **Likely Follow-Up:** *Does `nosniff` help if the server itself sends `Content-Type: text/html`?* — No; if the server sends `text/html`, the browser obeys it and renders HTML.
- **Common Trap:** Relying on `nosniff` without setting `Content-Disposition: attachment` on user-uploaded HTML/SVG files.
</details>

<details>
<summary>6. [Intermediate] How does image re-encoding improve both security and privacy?</summary>

- **Concise Answer (2–5 sentences):** Decoding an uploaded image into raw pixels and re-encoding it into a clean PNG/WebP/JPEG discards any trailing polyglot payloads, malformed chunks, or steganographic/comment scripts, and strips EXIF metadata (which often contains sensitive GPS coordinates and device details).
- **Go Deeper:** Ensure the image decoder itself is kept patched (e.g., `libwebp`, `ImageMagick`) and configured with strict pixel-dimension limits to prevent decompression bombs.
- **Likely Follow-Up:** *What is a "pixel flood" attack?* — A tiny compressed image whose header claims enormous dimensions (e.g., 65,000 × 65,000), causing the server to allocate gigabytes of RAM while decoding it.
- **Common Trap:** Running `ImageMagick` with default `policy.xml` on untrusted files without memory/time/coder restrictions.
</details>

<details>
<summary>7. [Advanced] What are the risks of allowing `.zip` uploads and extracting them on the server?</summary>

- **Concise Answer (2–5 sentences):** Server-side archive extraction introduces **Zip Slip** (archive entries containing `../../` paths that write outside the target extraction folder), **symlink attacks** (extracting a symlink pointing to `/etc/passwd`), and **Zip Bombs** (small compressed archives that expand to terabytes of disk/memory).
- **Go Deeper:** Defend by validating every entry's canonical target path starts with the intended extraction directory, rejecting symlinks, and tracking total decompressed bytes and file counts—aborting immediately if thresholds are exceeded.
- **Likely Follow-Up:** *Does checking the compressed upload size prevent a zip bomb?* — No; a 42 KB zip bomb can decompress to several gigabytes.
- **Common Trap:** Calling `zipfile.extractall()` directly on untrusted archives.
</details>

<details>
<summary>8. [Advanced] How do you secure direct-to-S3 presigned URL uploads?</summary>

- **Concise Answer (2–5 sentences):** Issue short-lived presigned `POST`/`PUT` policies restricted to a server-generated UUID object key, a strict `Content-Length-Range`, and an allowed `Content-Type`. Upload into a private **quarantine** bucket first, trigger an asynchronous Lambda/worker to verify magic bytes, re-encode/scan for malware, and only then promote the clean file to the serving bucket.
- **Go Deeper:** Never let the client choose the S3 key name directly in the presigned URL, or they could overwrite another user's object.
- **Likely Follow-Up:** *What if the client uploads a `.html` file despite `Content-Type: image/png`?* — The quarantine worker detects the magic-byte mismatch and deletes/rejects the object before it is ever published.
- **Common Trap:** Allowing direct client uploads straight into a public serving bucket with no post-upload validation.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** An app stores user-uploaded resumes in `/var/www/html/uploads/<original_filename>` and serves them at `https://app.example/uploads/<original_filename>`. Identify three vulnerabilities.
- **Solution:**
  1. **Path Traversal:** `<original_filename>` could contain `../../` to overwrite server files.
  2. **Stored XSS / Code Execution:** Uploading `.html`, `.svg`, or `.php` inside `/var/www/html/` allows execution on the server or in the main browser origin.
  3. **IDOR / Enumeration:** Predictable filenames in a shared public folder allow anyone to guess and download other applicants' resumes.

**Problem 2:** A developer checks `if file.filename.endswith(".png") and file.content_type == "image/png"` before saving an upload. How can this be bypassed, and what is the fix?
- **Solution:** A client can rename an HTML file to `test.png` and set `Content-Type: image/png`. **Fix:** Inspect magic bytes, decode and re-encode the image with strict pixel limits, store with a UUID filename outside the webroot, and serve with `nosniff` from a sandboxed domain.

---

## 14. Further Reading
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [CWE-434: Unrestricted Upload of File with Dangerous Type](https://cwe.mitre.org/data/definitions/434.html)
- [MDN: X-Content-Type-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options)

---
**Navigation:** [Previous: Insecure Deserialisation](./07-insecure-deserialisation.md) | [Module Index](./README.md) | [Next: Clickjacking](./09-clickjacking.md)
