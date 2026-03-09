# Capabilities

Providers should expose capability flags so applications can adapt at runtime.

## Capability Shape

```json
{
  "provider": "string",
  "supports": {
    "payment_intents": true,
    "manual_capture": true,
    "partial_capture": true,
    "refunds": true,
    "partial_refunds": true,
    "customers": true,
    "saved_payment_methods": true,
    "subscriptions": true,
    "pause_subscription": true,
    "invoices": true,
    "webhooks": true,
    "idempotency_keys": true,
    "metadata": true
  },
  "limitations": [
    "string"
  ]
}
```

## Notes

- `supports` should include only common feature flags used by this contract package.
- `limitations` can document known caveats (for example: "partial_capture only for card payments").
- Do not encode provider-exclusive features here; keep this contract provider-neutral.
