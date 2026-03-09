# Money DTO

## Purpose

Provide a normalized, precision-safe representation of monetary values.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `amount` | string | Required | Decimal string amount, for example `12.99`. |
| `currency` | string | Required | ISO 4217 currency code, for example `USD`. |

## Validation notes

- `amount` should use dot (`.`) as decimal separator.
- `amount` should not use floating-point binary serialization.
- `currency` should be uppercase.
