# Operation: Refund Payment

Creates a refund for a captured payment.

## Request

```json
{
  "payment_id": "pay_123",
  "amount": {
    "amount": 500,
    "currency": "usd"
  },
  "reason": "requested_by_customer",
  "idempotency_key": "unique-key-5"
}
```

## Response

```json
{
  "refund": "Refund",
  "payment": "Payment"
}
```

## Notes

- Omitting `amount` should mean full refund when supported by implementation policy.
- Partial refunds require capability `partial_refunds=true`.
