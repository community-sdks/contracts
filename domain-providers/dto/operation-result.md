# Operation Result DTO

## Purpose

Provide a normalized result envelope for mutating operations.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `success` | boolean | Required | Indicates whether operation succeeded. |
| `message` | string | Optional | Human-readable operation summary. |
| `code` | string | Optional | Normalized operation result or error code. |
| `retryable` | boolean | Optional | Indicates whether retry may succeed for failures. |
| `provider_reference` | string | Optional | Provider-side request or resource reference. |
| `metadata` | object | Optional | Additional structured context relevant to operation outcome. |

## Validation notes

- `success=false` should include meaningful `code` when available.
- `retryable` is most useful for failure cases and should align with `errors.md`.
