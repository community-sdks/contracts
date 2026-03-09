# Operation: Capture Payment

Captures funds for a previously authorized payment intent/payment.

## Request

```json
{
  "payment_intent_id": "pi_123",
  "amount_to_capture": {
    "amount": 1099,
    "currency": "usd"
  },
  "idempotency_key": "unique-key-3"
}
```

## Response

```json
{
  "payment_intent": "PaymentIntent",
  "payment": "Payment"
}
```

## Notes

- Partial capture is only valid when provider capability `partial_capture=true`.
- Currency must match original authorization currency.
