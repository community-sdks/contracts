# Conventions

## Data Types

Use these primitive contract types in every language binding:

- `string`
- `integer`
- `boolean`
- `object`
- `array<T>`
- `null`

Rules:
- IDs are `string`.
- Currency is ISO 4217 lowercase 3-letter code (`usd`, `eur`).
- Amounts are `integer` minor units.
- Timestamps are RFC 3339 UTC strings.

## Naming

- Resource names: snake_case in serialized format.
- Enum values: lowercase snake_case.
- Optional fields: nullable or omitted.
- New fields: additive only in minor versions.

## Common Resource Fields

Every major resource should include when available:

- `id: string`
- `created_at: string`
- `updated_at: string | null`
- `livemode: boolean | null`
- `metadata: object<string,string> | null`
- `provider_metadata: object | null`

`provider_metadata`:
- For provider-specific fields that are not portable.
- Must not replace or rename common fields.
- Consumers should treat it as opaque.

## Pagination

For list operations, use cursor-based pagination:

- Request:
  - `limit: integer` (recommended max 100)
  - `starting_after: string | null`
- Response:
  - `data: array<T>`
  - `has_more: boolean`
  - `next_cursor: string | null`

## Idempotency

Write operations should support idempotency through:

- Request field: `idempotency_key: string | null`

Behavior:
- Same key + same payload should return equivalent result.
- Same key + different payload should return an idempotency conflict error.

## Validation

- Reject unknown enum values on write operations.
- Accept unknown fields on read operations.
- Enforce required fields strictly.

## Serialization

- UTF-8 text.
- No binary payloads in DTOs.
- Decimal values must be represented as strings if needed, never floating point numbers.
