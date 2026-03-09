# Operation: Create Subscription

Creates a recurring subscription for a customer and plan.

## Request

```json
{
  "customer_id": "cus_123",
  "plan_id": "plan_basic_monthly",
  "default_payment_method_id": "pm_123",
  "trial_end": null,
  "metadata": {
    "workspace_id": "w_123"
  },
  "idempotency_key": "unique-key-9"
}
```

## Response

```json
{
  "subscription": "Subscription",
  "latest_invoice": "Invoice | null"
}
```
