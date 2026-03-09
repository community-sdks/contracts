# Update DNS Record

## Purpose

Update an existing DNS record in the target domain zone.

Canonical operation identifier: `update_dns_record`

## Request

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Required | Target domain/zone. |
| `record_id` | string | Optional | Provider record identifier when supported. |
| `record` | `dns-record` | Required | Updated record payload. |

## Response

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `result` | `operation-result` | Required | Normalized operation outcome. |
| `record` | `dns-record` | Optional | Updated normalized record state where available. |

## Success behavior

- Existing record is updated and returned as success.
- If provider supports partial updates, unchanged fields may be omitted in provider payload but should be normalized in response when possible.

## Failure behavior

Common failures:

- record not found
- invalid record update constraints
- unsupported capability (`dns_record_update`)
- provider communication/timeout

## Provider-specific notes

- Some providers require full replacement instead of partial update.
- Some APIs identify records by composite keys rather than explicit ID.
