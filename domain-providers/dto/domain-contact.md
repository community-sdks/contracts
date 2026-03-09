# Domain Contact DTO

## Purpose

Represent normalized domain contact details used during registration and transfer-related flows.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `full_name` | string | Required | Contact person full legal name. |
| `organization` | string | Optional | Company or organization name. |
| `email` | string | Required | Contact email address. |
| `phone` | string | Required | Contact phone number in international format when possible. |
| `address_line_1` | string | Required | Primary street address line. |
| `address_line_2` | string | Optional | Secondary address line. |
| `city` | string | Required | City/locality. |
| `state_or_region` | string | Optional | State, province, or region. |
| `postal_code` | string | Required | Postal or ZIP code. |
| `country_code` | string | Required | Two-letter ISO 3166-1 alpha-2 country code. |
| `tax_id` | string | Optional | Tax/VAT or local tax identifier where required. |
| `contact_type` | string | Optional | Contact role (`registrant`, `admin`, `tech`, `billing`) when provider distinguishes roles. |

## Validation notes

- Providers and TLD policies differ in required fields and accepted formats.
- `email` should be syntactically valid and routable.
- `phone` format requirements are provider-specific; preserve canonical country prefix when available.
- `country_code` should be uppercase ISO code.

## Provider-specific notes

- Some providers require separate role-specific contacts instead of one contact object.
- Some ccTLDs require additional local presence or identity fields outside this base DTO.

