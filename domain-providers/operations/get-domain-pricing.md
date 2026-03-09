# Get Domain Pricing

## Purpose

Retrieve normalized pricing details for a domain or TLD context where provider supports pricing APIs.

Canonical operation identifier: `get_domain_pricing`

## Request

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Optional | Specific domain for premium-aware pricing checks. |
| `tld` | string | Optional | TLD pricing lookup when domain-specific query is not required. |
| `period` | `domain-registration-period` | Optional | Pricing period in years. |

At least one of `domain` or `tld` should be provided.

## Response

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `price` | `domain-price` | Required | Normalized pricing details. |

## Success behavior

- Returns normalized registration/renewal/transfer prices for requested context.
- Marks premium domains when provider classifies them as premium.

## Failure behavior

Common failures:

- unsupported capability (`pricing_lookup`)
- unavailable pricing for requested TLD/domain/account tier
- provider communication/timeout

## Provider-specific notes

- Pricing may vary by account, region, promotion, and time.
- Returned pricing should be treated as informative unless provider guarantees quote locks.
