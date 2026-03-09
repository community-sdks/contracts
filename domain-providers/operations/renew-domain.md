# Renew Domain

## Purpose

Extend an existing domain registration period.

Canonical operation identifier: `renew_domain`

## Request

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Required | Domain to renew. |
| `period` | `domain-registration-period` | Required | Renewal duration in years. |

## Response

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `result` | `operation-result` | Required | Normalized operation outcome. |
| `expiration_date` | string | Optional | Updated expiration date (`YYYY-MM-DD`) when available. |

## Success behavior

- Returns success when renewal request is accepted and processed.
- Includes new `expiration_date` when provider exposes updated value immediately.

## Failure behavior

Common failures:

- domain not found in provider context
- invalid renewal period for TLD
- unsupported capability (`domain_renewal`)
- provider communication or timeout

## Provider-specific notes

- Auto-renew settings are usually separate from one-time renewal operations.
- Some providers disallow renewal too early or too late in lifecycle.

