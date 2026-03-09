# Operation: List Subscriptions

Lists subscriptions using normalized filters and cursor pagination.

## Request

```json
{
  "customer_id": "cus_123",
  "status": "active",
  "limit": 20,
  "starting_after": null
}
```

## Response

```json
{
  "data": [
    "Subscription"
  ],
  "has_more": false,
  "next_cursor": null
}
```

## Filter Rules

- `customer_id` optional.
- `status` optional; must be a valid `subscription_status`.
- `limit` defaults to implementation-defined safe value.
