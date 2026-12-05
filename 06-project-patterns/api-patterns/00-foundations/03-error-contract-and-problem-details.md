# Error Contract and Problem Details (RFC 9457)

- Return `Content-Type: application/problem+json` (RFC 9457, superseding RFC 7807) with standard fields:
```text
{
  "type": "https://api.example.com/errors/insufficient-stock",
  "title": "Insufficient inventory",
  "status": 409,
  "detail": "SKU-123 has 2 units available, 5 requested.",
  "instance": "/orders/req-99a",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```
- Never include raw SQL errors or stack traces in `detail`!
