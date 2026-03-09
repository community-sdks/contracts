# Register Domain

## Purpose

Register a new domain under the target provider account.

Canonical operation identifier: `register_domain`

## Request

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Required | Domain to register. |
| `period` | `domain-registration-period` | Required | Registration duration in years. |
| `registrant_contact` | `domain-contact` | Required | Registrant/contact data required by provider/TLD policy. |
| `nameserver_set` | `nameserver-set` | Optional | Nameservers to set during registration, where supported. |
| `privacy_enabled` | boolean | Optional | Request WHOIS privacy/proxy where supported. |

## Response

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `result` | `operation-result` | Required | Normalized operation outcome. |
| `domain_info` | `domain-info` | Optional | Updated domain details when available immediately. |

## Success behavior

- Returns `result.success=true` for accepted registrations.
- Includes provider reference for traceability.
- May return `pending` semantic status when final registry confirmation is asynchronous.

## Failure behavior

Common failures:

- invalid domain/contact/period input
- domain already registered or unavailable
- unsupported capability (`domain_registration`)
- provider authentication/authorization issues

## Provider-specific notes

- Contact requirements vary widely by TLD and region.
- Some providers require pre-validated contact handles instead of raw contact payloads.
- Privacy support may differ by TLD.

