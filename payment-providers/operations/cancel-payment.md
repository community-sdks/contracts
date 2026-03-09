# Operation: Cancel Payment

Cancels a payment intent that is not fully captured.

## Request

```json
{
  "payment_intent_id": "pi_123",
  "reason": "requested_by_customer",
  "idempotency_key": "unique-key-4"
}
```

## Response

```json
{
  "payment_intent": "PaymentIntent"
}
```

## Notes

- Canceling a fully captured payment is not supported; use refund instead.
