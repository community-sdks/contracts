# Transfer Domain

## Purpose

Initiate domain transfer into the provider account when eligibility requirements are met.

Canonical operation identifier: `transfer_domain`

## Request

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Required | Domain to transfer. |
| `auth_code` | string | Required | Transfer authorization/EPP code where required. |
| `registrant_contact` | `domain-contact` | Optional | Contact payload for providers/TLDs that require it. |

## Response

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `result` | `operation-result` | Required | Normalized operation outcome. |
| `transfer_status` | string | Optional | Transfer state (`initiated`, `in_progress`, `completed`, `failed`). |

## Success behavior

- Successful call indicates transfer initiation was accepted.
- Final transfer completion may happen asynchronously and requires follow-up status checks.

## Failure behavior

Common failures:

- transfer blocked by lock or policy
- invalid or missing auth/EPP code
- unsupported capability (`domain_transfer`)
- provider communication/timeout

## Provider-specific notes

- Some providers separate transfer pre-check from transfer initiation.
- Transfer completion windows vary by registry policy.
- Some TLDs require extra forms or identity checks not modeled in v1 core fields.

