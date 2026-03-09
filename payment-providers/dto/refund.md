# DTO: Refund

Represents a refund against a captured payment.

## Shape

```json
{
  "id": "ref_123",
  "payment_id": "pay_123",
  "amount": {
    "amount": 500,
    "currency": "usd"
  },
  "reason": "requested_by_customer",
  "status": "succeeded",
  "provider_metadata": null,
  "created_at": "2026-03-09T10:05:00Z"
}
```

## Fields

- `id: string` required
- `payment_id: string` required
- `amount: Money` required
- `reason: string | null` optional
  - Common values: `requested_by_customer`, `duplicate`, `fraudulent`
- `status: refund_status` required
- `provider_metadata: object | null` optional
- `created_at: string` required
