# DTO: Payment Intent

Tracks the lifecycle of a planned payment.

## Shape

```json
{
  "id": "pi_123",
  "customer_id": "cus_123",
  "amount": {
    "amount": 1099,
    "currency": "usd"
  },
  "status": "requires_confirmation",
  "capture_method": "automatic",
  "payment_method_id": "pm_123",
  "description": "Order #1001",
  "metadata": {
    "order_id": "1001"
  },
  "provider_metadata": null,
  "created_at": "2026-03-09T10:00:00Z",
  "updated_at": null,
  "livemode": false
}
```

## Fields

- `id: string` required
- `customer_id: string | null` optional
- `amount: Money` required
- `status: payment_intent_status` required
- `capture_method: string` required
  - `automatic` or `manual`
- `payment_method_id: string | null` optional
- `description: string | null` optional
- `metadata: object<string,string> | null` optional
- `provider_metadata: object | null` optional
- `created_at: string` required
- `updated_at: string | null` optional
- `livemode: boolean | null` optional
