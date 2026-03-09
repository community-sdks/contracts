# DTO: Customer

Canonical customer profile for billing and reusable payment methods.

## Shape

```json
{
  "id": "cus_123",
  "email": "user@example.com",
  "name": "Jane Doe",
  "phone": "+12025550123",
  "default_payment_method_id": "pm_123",
  "metadata": {
    "tenant_id": "acme"
  },
  "provider_metadata": null,
  "created_at": "2026-03-09T10:00:00Z",
  "updated_at": null,
  "livemode": false
}
```

## Fields

- `id: string` required
- `email: string | null` optional
- `name: string | null` optional
- `phone: string | null` optional
- `default_payment_method_id: string | null` optional
- `metadata: object<string,string> | null` optional
- `provider_metadata: object | null` optional
- `created_at: string` required
- `updated_at: string | null` optional
- `livemode: boolean | null` optional
