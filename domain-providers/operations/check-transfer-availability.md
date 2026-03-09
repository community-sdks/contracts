# Check Transfer Availability

## Purpose

Check whether a domain appears eligible for transfer initiation.

Canonical operation identifier: `check_transfer_availability`

## Request

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Required | Domain to evaluate for transfer readiness. |

## Response

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `transfer_status` | string | Required | Normalized transfer readiness (`ready`, `blocked`, `not_applicable`). |
| `locked` | boolean | Optional | Current transfer lock signal when available. |
| `auth_code_required` | boolean | Optional | Indicates if auth/EPP code is required. |
| `reasons` | array of string | Optional | Eligibility blockers or policy reasons. |
| `provider_reference` | string | Optional | Provider check reference. |

## Success behavior

- Returns normalized readiness outcome and major blockers where available.

## Failure behavior

Common failures:

- unsupported capability (`domain_transfer`)
- domain not found or not transferable in current account context
- provider communication/timeout

## Provider-specific notes

- Some providers do not expose full transfer eligibility diagnostics.
- Registry lock and age restrictions may apply even when provider API appears ready.
