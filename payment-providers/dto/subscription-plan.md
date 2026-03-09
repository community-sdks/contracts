# DTO: Subscription Plan

Defines billing terms for a recurring subscription.

## Shape

```json
{
  "id": "plan_basic_monthly",
  "name": "Basic Monthly",
  "amount": {
    "amount": 990,
    "currency": "usd"
  },
  "interval": "month",
  "interval_count": 1,
  "trial_period_days": 14,
  "metadata": null,
  "provider_metadata": null,
  "created_at": "2026-03-09T10:00:00Z"
}
```

## Fields

- `id: string` required
- `name: string` required
- `amount: Money` required
- `interval: string` required
  - Common values: `day`, `week`, `month`, `year`
- `interval_count: integer` required
- `trial_period_days: integer | null` optional
- `metadata: object<string,string> | null` optional
- `provider_metadata: object | null` optional
- `created_at: string` required
