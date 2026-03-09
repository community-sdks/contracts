# Operation: Get Invoice

Fetches a single invoice by ID.

## Request

```json
{
  "invoice_id": "inv_123"
}
```

## Response

```json
{
  "invoice": "Invoice"
}
```

## Common Errors

- `resource_not_found`
- `permission_denied`
