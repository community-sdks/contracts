# Get Domain Info

## Purpose

Retrieve current normalized information for a specific domain.

Canonical operation identifier: `get_domain_info`

## Request

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Required | Target domain. |

## Response

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain_info` | `domain-info` | Required | Normalized domain details. |

## Success behavior

- Returns normalized domain status, key dates, nameservers, and related metadata when available.

## Failure behavior

Common failures:

- domain not found
- unsupported capability (`domain_info`)
- provider communication/timeout
- provider response parsing

## Provider-specific notes

- Some providers expose partial fields only.
- Some status fields may be stale due to delayed provider synchronization.
