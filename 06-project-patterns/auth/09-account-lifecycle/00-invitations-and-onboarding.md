# Invitations and Onboarding

> **Intent:** Invite team members safely using single-use hashed invite tokens, explicit role binding, and atomic acceptance in one transaction.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Backend + Frontend) |
| **Prerequisites** | [Atomic One-Time Token Consumption](../03-tokens/10-atomic-one-time-token-consumption.md) |
| **Datastores** | SQL, Queue (email) |
| **Estimated Time** | 20 min |

---

## 1. Problem & Pattern
Admin invites `bob@acme.com` as `editor` in `org_1`. Two risks: (1) invite link is replayed twice, or (2) a logged-in user `eve@evil.com` clicks Bob's leaked invite link and gets added to `org_1`!

## 2. Pseudocode
```pseudo
FUNCTION acceptInvite(inviteStore, membershipRepo, hasher, clock, rawToken, authenticatedUser)
    now = CALL clock.now()
    invite = CALL inviteStore.consumeAtomically(CALL hasher.sha256(rawToken), now)
    IF invite IS NULL
        RETURN error(400, "Invalid or expired invitation")
    END IF
    IF LOWERCASE(authenticatedUser.email) != LOWERCASE(invite.invitedEmail)
        RETURN error(403, "Invitation email does not match signed-in account")
    END IF
    CALL membershipRepo.upsertMember(invite.orgId, authenticatedUser.id, invite.role)
    RETURN ok(invite.orgId)
END FUNCTION
```

## 3. Data Model & Checklist
- `invitations(token_hash PRIMARY KEY, org_id, invited_email, role, expires_at)`
- Consume with `DELETE ... RETURNING` inside the same transaction as `INSERT INTO memberships ... ON CONFLICT DO NOTHING`.
- **Never** let a mismatched email accept an invite silently unless explicitly configured as an open invite link.

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| — | [09 Account Lifecycle](./README.md) | [Email Change & Reverification](./01-email-change-and-reverification.md) |
