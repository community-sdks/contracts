# Errors

Define a single normalized error model so every language package and provider adapter behaves consistently.

## Error Object

```json
{
  "code": "string",
  "message": "string",
  "type": "validation_error",
  "retryable": false,
  "operation": "create_payment_intent",
  "resource_id": "string",
  "details": {
    "field": "amount",
    "reason": "must_be_positive"
  },
  "provider_code": "string",
  "provider_message": "string",
  "request_id": "string"
}
```

## Error Types

- `validation_error`
- `authentication_error`
- `authorization_error`
- `not_found_error`
- `conflict_error`
- `rate_limit_error`
- `network_error`
- `provider_error`
- `idempotency_error`
- `unknown_error`

## Recommended Common Error Codes

- `invalid_request`
- `missing_required_field`
- `invalid_field_value`
- `resource_not_found`
- `resource_conflict`
- `payment_method_declined`
- `insufficient_funds`
- `authentication_failed`
- `permission_denied`
- `rate_limited`
- `operation_not_supported`
- `idempotency_key_reused_with_different_payload`
- `provider_unavailable`
- `timeout`
- `internal_error`

## Mapping Rules

- Preserve provider diagnostics in `provider_code` and `provider_message`.
- Map provider-native categories into the normalized `type`.
- Set `retryable=true` for transient failures only.
- Never leak secrets (tokens, full PAN, credentials) in messages or details.
