# When NOT to Defer

**Never** use Redis write-behind for:
- Financial balances, payments, or invoices
- Inventory / seat reservations
- Password changes, permission grants, or session revocations
- Compliance audit logs
Those require **synchronous ACID commits** (plus Outbox for downstream side effects).
