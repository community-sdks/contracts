# Operation: Pause Subscription

Pauses billing for an active subscription when supported.

## Request

```json
{
  "subscription_id": "sub_123",
  "resume_at": null,
  "idempotency_key": "unique-key-11"
}
```

## Response

```json
{
  "subscription": "Subscription"
}
```

## Notes

- Requires capability `pause_subscription=true`.
