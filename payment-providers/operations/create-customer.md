# Operation: Create Customer

Creates a reusable customer profile.

## Request

```json
{
  "email": "user@example.com",
  "name": "Jane Doe",
  "phone": "+12025550123",
  "metadata": {
    "tenant_id": "acme"
  },
  "idempotency_key": "unique-key-6"
}
```

## Response

```json
{
  "customer": "Customer"
}
```
