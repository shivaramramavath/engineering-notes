# End-to-End Flow 05: Invite and Onboard Team Member

1. Admin submits `POST /orgs/:orgId/invites` → inserts hashed token `(token_hash, org_id, invited_email, role)` + Outbox email.
2. Invitee opens link, signs in/up as `invited_email`, and submits `POST /invites/accept`.
3. In **1 transaction**: `DELETE FROM invitations WHERE token_hash = :h AND expires_at > NOW() RETURNING *` → verify `LOWER(user.email) == LOWER(invite.invited_email)` → `INSERT INTO memberships ... ON CONFLICT DO NOTHING`.
