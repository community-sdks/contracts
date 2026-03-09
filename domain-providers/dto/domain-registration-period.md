# Domain Registration Period DTO

## Purpose

Represent requested registration or renewal duration in normalized form.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `years` | integer | Required | Number of years for registration or renewal period. |

## Validation notes

- `years` must be a positive integer.
- Minimum and maximum years vary by TLD and provider.
- Implementations should validate known limits or surface provider validation errors.
