# DTO: Money

Represents a monetary value with currency using minor units.

## Shape

```json
{
  "amount": 1099,
  "currency": "usd"
}
```

## Fields

- `amount: integer` required
  - Integer in minor units (cents for USD, yen units for JPY).
  - Must be non-negative unless explicitly documented otherwise for balance deltas.
- `currency: string` required
  - ISO 4217 lowercase code.

## Validation

- Reject floating point numbers.
- Reject unknown or malformed currency codes.
