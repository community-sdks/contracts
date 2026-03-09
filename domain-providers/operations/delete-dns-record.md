# Delete DNS Record

## Purpose

Delete an existing DNS record from the target domain zone.

Canonical operation identifier: `delete_dns_record`

## Request

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Required | Target domain/zone. |
| `record_id` | string | Optional | Provider record identifier when supported. |
| `record` | `dns-record` | Optional | Record matching context when ID is unavailable. |

## Response

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `result` | `operation-result` | Required | Normalized operation outcome. |

## Success behavior

- Record is removed from provider zone configuration.
- Deletion may propagate with delay even after success response.

## Failure behavior

Common failures:

- record not found
- unsupported capability (`dns_record_delete`)
- provider communication/timeout

## Provider-specific notes

- Some providers treat repeated deletion as success if resource is already absent.
- Some APIs require record type/name/value matching when record ID is not available.
