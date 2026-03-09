# DTO: Subscription

Represents an active or historical recurring billing agreement.

## Shape

```json
{
  "id": "sub_123",
  "customer_id": "cus_123",
  "plan_id": "plan_basic_monthly",
  "status": "active",
  "current_period_start": "2026-03-01T00:00:00Z",
  "current_period_end": "2026-04-01T00:00:00Z",
  "cancel_at_period_end": false,
  "canceled_at": null,
  "paused_at": null,
  "resume_at": null,
  "metadata": null,
  "provider_metadata": null,
  "created_at": "2026-03-01T00:00:00Z",
  "updated_at": null
}
```

## Fields

- `id: string` required
- `customer_id: string` required
- `plan_id: string` required
- `status: subscription_status` required
- `current_period_start: string | null` optional
- `current_period_end: string | null` optional
- `cancel_at_period_end: boolean` required
- `canceled_at: string | null` optional
- `paused_at: string | null` optional
- `resume_at: string | null` optional
- `metadata: object<string,string> | null` optional
- `provider_metadata: object | null` optional
- `created_at: string` required
- `updated_at: string | null` optional
