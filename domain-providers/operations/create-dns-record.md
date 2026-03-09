# Create DNS Record

## Purpose

Create a DNS record in the target domain zone.

Canonical operation identifier: `create_dns_record`

## Request

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Required | Target domain/zone. |
| `record` | `dns-record` | Required | Record payload to create. |

## Response

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `result` | `operation-result` | Required | Normalized operation outcome. |
| `record` | `dns-record` | Optional | Created record as returned by provider (often includes `id`). |

## Success behavior

- Valid record is created and result indicates success.
- Provider record identifier should be returned when available.

## Failure behavior

Common failures:

- invalid record payload for type/zone
- duplicate or conflicting record constraints
- unsupported capability (`dns_record_create`)
- provider communication/timeout

## Provider-specific notes

- Some providers auto-assign TTL defaults.
- Some providers enforce unique-record rules per type/name pair.
