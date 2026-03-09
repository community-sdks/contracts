# Provider Capability DTO

## Purpose

Represent a single declared provider capability.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | Required | Capability name from `capabilities.md`. |
| `supported` | boolean | Required | Whether the capability is supported. |
| `notes` | string | Optional | Provider limitations or caveats for this capability. |

## Validation notes

- `name` should use canonical snake_case identifiers.
- Unsupported capabilities should set `supported=false` and may include `notes` for context.
