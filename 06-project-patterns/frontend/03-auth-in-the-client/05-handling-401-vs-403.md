# Handling 401 vs 403 in the Client

| Status | Meaning | Client Action |
| :--- | :--- | :--- |
| **`401 Unauthorized`** | Missing, expired, or invalid credentials | Attempt **single-flight refresh** once; if still 401 → redirect to `/login` |
| **`403 Forbidden`** | Authenticated, but lacks permission (or needs step-up) | Do **NOT** refresh/retry! Show "Access Denied" or open Step-Up modal if `type == "step_up_required"` |
