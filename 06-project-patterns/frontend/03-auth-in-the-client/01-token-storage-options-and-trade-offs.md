# Token Storage Options and Trade-Offs

| Storage | XSS Exposure | CSRF Exposure | Best For |
| :--- | :--- | :--- | :--- |
| **`HttpOnly; Secure; SameSite=Lax/Strict` Cookie** | **Protected** (JS cannot read) | Needs CSRF defence (Origin + `SameSite` + token) | Web apps & SPAs with same-site/BFF backend |
| **In-Memory Only** | Protected on page reload, readable if XSS active | Immune | Short-lived access tokens paired with `HttpOnly` refresh cookie |
| **`localStorage` / `sessionStorage`** | **High** (any XSS script steals token) | Immune | Avoid for sensitive refresh/session tokens |
