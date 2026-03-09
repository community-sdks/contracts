# Domain Status DTO

## Purpose

Define normalized status values used by domain-related operations and DTOs.

## Allowed normalized values

- `draft`
- `pending`
- `active`
- `expired`
- `transfer_pending`
- `transferred`
- `suspended`
- `deleted`
- `unknown`

## Mapping notes

- Providers often expose multiple raw statuses.
- Implementations should map provider statuses to one normalized value for primary logic.
- Original statuses should be retained in `raw_statuses` where supported.
- If mapping is ambiguous, use `unknown`.

## Validation notes

- Status values are lowercase snake_case.
- Consumers should not assume providers support every lifecycle transition.
