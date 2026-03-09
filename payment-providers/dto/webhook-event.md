# DTO: Webhook Event

Normalized provider webhook payload used for asynchronous processing.

## Shape

```json
{
  "id": "evt_123",
  "type": "payment.succeeded",
  "created_at": "2026-03-09T10:00:00Z",
  "resource_type": "payment",
  "resource_id": "pay_123",
  "delivery_status": "received",
  "payload": {
    "raw": "opaque"
  },
  "signature_verified": true,
  "provider_metadata": null
}
```

## Fields

- `id: string` required
- `type: string` required
- `created_at: string` required
- `resource_type: string | null` optional
- `resource_id: string | null` optional
- `delivery_status: webhook_delivery_status` required
- `payload: object` required
- `signature_verified: boolean | null` optional
- `provider_metadata: object | null` optional

## Idempotent Processing

- Consumers should deduplicate by `id`.
- Handlers should be safe to retry.
