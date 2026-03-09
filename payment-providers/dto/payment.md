# DTO: Payment

Represents a charge/transaction result associated with a payment intent.

## Shape

```json
{
  "id": "pay_123",
  "payment_intent_id": "pi_123",
  "customer_id": "cus_123",
  "amount_authorized": {
    "amount": 1099,
    "currency": "usd"
  },
  "amount_captured": {
    "amount": 1099,
    "currency": "usd"
  },
  "status": "captured",
  "payment_method_id": "pm_123",
  "failure_code": null,
  "failure_message": null,
  "provider_metadata": null,
  "created_at": "2026-03-09T10:00:00Z"
}
```

## Fields

- `id: string` required
- `payment_intent_id: string` required
- `customer_id: string | null` optional
- `amount_authorized: Money | null` optional
- `amount_captured: Money | null` optional
- `status: payment_status` required
- `payment_method_id: string | null` optional
- `failure_code: string | null` optional
- `failure_message: string | null` optional
- `provider_metadata: object | null` optional
- `created_at: string` required
