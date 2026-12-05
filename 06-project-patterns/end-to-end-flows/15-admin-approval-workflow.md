# End-to-End Flow 15: Admin Approval Workflow

1. Two admins open the same pending request (`version = 4`).
2. Admin A clicks **Approve** (`POST /requests/:id/approve` with `version: 4`).
3. API runs 1-hit guarded transition + audit log in 1 TX: `UPDATE requests SET status = 'APPROVED', version = version + 1 WHERE id = :id AND status = 'PENDING' AND version = 4 RETURNING *` + `INSERT INTO audit_logs`.
4. Admin B clicks **Reject** (`version: 4`) → 0 rows updated → **`409 Conflict`**; Admin B's UI shows `"Already approved by Admin A"`.
