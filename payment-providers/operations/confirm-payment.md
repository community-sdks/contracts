# Operation: Confirm Payment

Confirms a payment intent to attempt authorization or immediate capture depending on `capture_method`.

## Request

```json
{
  "payment_intent_id": "pi_123",
  "payment_method_id": "pm_123",
  "idempotency_key": "unique-key-2"
}
```

## Response

```json
{
  "payment_intent": "PaymentIntent",
  "payment": "Payment | null"
}
```

## Notes

- If additional customer action is required, payment intent status should become `requires_action`.
- For automatic capture flows, a `payment` can already be `captured`.
