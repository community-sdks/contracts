# Domain Info DTO

## Purpose

Represent normalized domain state returned by info and listing operations.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Required | Fully qualified domain name. |
| `status` | string | Required | Normalized status value from `dto/domain-status.md`. |
| `expiration_date` | string | Optional | Domain expiration date (`YYYY-MM-DD`) when available. |
| `registration_date` | string | Optional | Registration/creation date (`YYYY-MM-DD`) when available. |
| `nameservers` | array of string | Optional | Current authoritative nameserver hostnames. |
| `auth_code_supported` | boolean | Optional | Indicates whether auth/EPP code retrieval is supported by provider/API. |
| `locked` | boolean | Optional | Transfer lock state when available. |
| `privacy_enabled` | boolean | Optional | Domain privacy/proxy state when available. |
| `provider_reference` | string | Optional | Provider-side domain identifier/reference. |
| `raw_statuses` | array of string | Optional | Original provider status values for diagnostics and mapping transparency. |

## Validation notes

- `domain` should be lowercase and normalized.
- If provider status is unknown, map `status` to `unknown` and include raw values in `raw_statuses`.
- Date fields may be absent if provider does not expose them.

