# Operation: List Invoices

Lists invoices with common filters and pagination.

## Request

```json
{
  "customer_id": "cus_123",
  "subscription_id": "sub_123",
  "status": "open",
  "limit": 20,
  "starting_after": null
}
```

## Response

```json
{
  "data": [
    "Invoice"
  ],
  "has_more": false,
  "next_cursor": null
}
```

## Filter Rules

- All filters are optional.
- Unknown filter fields should be rejected with `invalid_request`.
