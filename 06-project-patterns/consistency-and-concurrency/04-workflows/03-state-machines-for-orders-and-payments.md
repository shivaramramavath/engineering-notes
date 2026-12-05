# State Machines for Orders and Payments

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> AUTHORIZED: PaymentAuthorized
    AUTHORIZED --> PAID: PaymentCaptured
    PENDING --> CANCELLED: Expired / UserCancelled
    PAID --> REFUNDED: RefundCompleted
```
- Enforce every transition via **1-hit guarded `UPDATE`** (`WHERE id = :id AND status = :expected_from_status RETURNING *`).
