# Domain Price DTO

## Purpose

Represent normalized pricing data for registration, renewal, transfer, and optional restore scenarios.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `currency` | string | Required | ISO 4217 currency code. |
| `registration_price` | string | Required | Registration amount as decimal string. |
| `renewal_price` | string | Required | Renewal amount as decimal string. |
| `transfer_price` | string | Required | Transfer amount as decimal string. |
| `restore_price` | string | Optional | Restore/redemption amount when supported. |
| `premium` | boolean | Required | Indicates premium pricing classification. |
| `billing_period_years` | integer | Required | Pricing period in years. |
| `provider_reference` | string | Optional | Provider/tariff reference used to obtain pricing. |

## Validation notes

- Amount fields should be non-negative decimal strings.
- `billing_period_years` should align with provider-supported periods.
- `premium=true` does not imply a fixed threshold; provider policy determines premium classification.

