# Operation: Update Customer

Updates mutable fields on a customer profile.

## Request

```json
{
  "customer_id": "cus_123",
  "email": "new@example.com",
  "name": "Jane D.",
  "phone": "+12025550124",
  "default_payment_method_id": "pm_123",
  "metadata": {
    "segment": "pro"
  },
  "idempotency_key": "unique-key-7"
}
```

## Response

```json
{
  "customer": "Customer"
}
```
