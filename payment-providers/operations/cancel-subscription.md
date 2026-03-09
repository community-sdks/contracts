# Operation: Cancel Subscription

Cancels a subscription immediately or at period end.

## Request

```json
{
  "subscription_id": "sub_123",
  "cancel_at_period_end": true,
  "idempotency_key": "unique-key-10"
}
```

## Response

```json
{
  "subscription": "Subscription"
}
```
