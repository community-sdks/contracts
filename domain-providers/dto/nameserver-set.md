# Nameserver Set DTO

## Purpose

Represent normalized nameserver configuration for get/set nameserver operations.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `nameservers` | array of string | Required | Ordered set of nameserver hostnames. |

## Count rules

- Common provider minimum is 2 nameservers.
- Maximum count varies by provider (often 2 to 13).
- Providers may reject duplicates.

## Normalization

- Hostnames should be lowercase.
- Trailing dots should be removed in normalized output unless provider requires preserving them.

## Validation notes

- Each hostname must be syntactically valid.
- Private/internal hostnames should only be accepted where provider policy allows.
- Implementations should surface clear validation or provider errors for invalid sets.
