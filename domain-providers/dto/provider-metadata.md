# Provider Metadata DTO

## Purpose

Describe provider identity and high-level support metadata for capability-aware consumers.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `provider_name` | string | Required | Human-readable provider display name. |
| `provider_key` | string | Required | Stable machine-readable provider identifier. |
| `environment` | string | Required | Runtime environment, for example `production` or `sandbox`. |
| `account_reference` | string | Optional | Provider account identifier/context key. |
| `supported_tlds` | array of string | Optional | TLD list known to be supported in current account/environment. |
| `capability_summary` | array of `provider-capability` | Required | Declared capability list and support flags. |

## Validation notes

- `provider_key` should remain stable across releases.
- `supported_tlds` may be partial or omitted if provider does not expose reliable discovery.
