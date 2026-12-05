# Upload Progress and Resumable Uploads

- **Direct-to-Object-Storage:** Request a short-lived **presigned upload URL** from the API, upload chunks directly from browser → S3/GCS (tracking `bytesSent / totalBytes`), then call `POST /uploads/:id/complete`.
- **Resumable Multipart:** Persist `uploadId` + completed part `ETag`s so a dropped 500 MB upload resumes from the last completed 5 MB chunk instead of 0%.
