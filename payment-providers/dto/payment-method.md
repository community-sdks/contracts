# DTO: Payment Method

Reusable payment method reference.

## Shape

```json
{
  "id": "pm_123",
  "customer_id": "cus_123",
  "type": "card",
  "status": "active",
  "is_default": true,
  "details": {
    "brand": "visa",
    "last4": "4242",
    "exp_month": 12,
    "exp_year": 2030
  },
  "provider_metadata": null,
  "created_at": "2026-03-09T10:00:00Z"
}
```

## Fields

- `id: string` required
- `customer_id: string | null` optional
- `type: string` required
  - Common values: `card`, `bank_debit`, `wallet`
- `status: string` required
  - Common values: `active`, `inactive`
- `is_default: boolean | null` optional
- `details: object | null` optional
  - Non-sensitive display info only.
- `provider_metadata: object | null` optional
- `created_at: string` required

## Security

- Must not include raw card numbers, CVV, or bank account secrets.
