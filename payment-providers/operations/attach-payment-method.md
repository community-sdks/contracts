# Operation: Attach Payment Method

Associates an existing payment method token with a customer and optionally sets it as default.

## Request

```json
{
  "customer_id": "cus_123",
  "payment_method_id": "pm_123",
  "set_as_default": true,
  "idempotency_key": "unique-key-8"
}
```

## Response

```json
{
  "customer": "Customer",
  "payment_method": "PaymentMethod"
}
```
