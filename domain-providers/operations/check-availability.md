# Check Availability

## Purpose

Determine whether a domain is currently available for registration.

Canonical operation identifier: `check_availability`

## When to use

- Before registration attempts
- During search and onboarding flows
- During bulk domain suggestion workflows

## Request

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Required | Domain to evaluate, for example `example.com`. |

## Response

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `available` | boolean | Required | Whether registration appears possible now. |
| `premium` | boolean | Required | Whether provider classifies domain as premium. |
| `price` | `domain-price` or `money` | Optional | Pricing context when provider can return it. |
| `reason` | string | Optional | Provider reason for unavailable or restricted result. |
| `provider_reference` | string | Optional | Provider request/check reference. |

## Success behavior

- Returns normalized boolean availability.
- Preserves premium signal when available.
- May include pricing hints without guaranteeing final checkout price.

## Failure behavior

Common failures:

- validation failure for malformed domain
- provider communication/timeout
- provider response parsing failure
- unsupported capability (`availability_check`)

## Provider-specific notes

- Some providers cache availability checks and may return stale data.
- Premium classification and pricing are provider policy dependent.
- Reserved domains may appear unavailable without detailed reason.

