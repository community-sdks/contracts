# Operation: Create Payment Intent

Creates a payment intent to start a payment flow.

## Request

```json
{
  "amount": {
    "amount": 1099,
    "currency": "usd"
  },
  "customer_id": "cus_123",
  "payment_method_id": "pm_123",
  "capture_method": "automatic",
  "description": "Order #1001",
  "metadata": {
    "order_id": "1001"
  },
  "idempotency_key": "unique-key-1"
}
```

## Response

```json
{
  "payment_intent": "PaymentIntent"
}
```

## Common Errors

- `missing_required_field`
- `invalid_field_value`
- `operation_not_supported`
- `idempotency_key_reused_with_different_payload`
