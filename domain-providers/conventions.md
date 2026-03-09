# Conventions

## Purpose

Define neutral documentation conventions and data formatting rules used across this contract.

## Naming

- Operation files use kebab-case names, for example `check-availability.md`.
- Canonical operation identifiers use snake_case, for example `check_availability`.
- DTO file names use kebab-case, for example `domain-info.md`.
- DTO field names in this documentation use snake_case.

Language SDKs may adapt naming style (camelCase, PascalCase) but must preserve field meaning and semantics.

## Required vs optional fields

- Required fields are labeled `Required` in field tables.
- Optional fields are labeled `Optional`.
- Optional fields should be omitted when unknown, not fabricated.

## Timestamps

- Use RFC 3339 / ISO 8601 timestamps in UTC when time-of-day is relevant.
- For date-only values (registration expiration), use `YYYY-MM-DD`.

## Currencies and money

- Use ISO 4217 currency codes (for example `USD`, `EUR`).
- Represent monetary amounts as decimal strings to avoid binary floating-point issues.
- Use `dto/money.md` for normalized amount representation.

## Registration/renewal period

- Registration periods are in whole years.
- Use `dto/domain-registration-period.md` for normalized period fields.
- Provider and TLD limits may constrain minimum/maximum years.

## Domain formatting

- Domains should be normalized to lowercase.
- Domain values must not include protocol (`https://`) or path segments.
- Internationalized domains should support punycode representation.

## Hostname formatting

- Hostnames should be lowercase.
- Fully qualified hostnames may include a trailing dot internally, but normalized output should omit trailing dots unless provider behavior requires explicit preservation.

## DNS TTL values

- TTL is represented in seconds.
- TTL must be a positive integer.
- Providers may enforce minimum/maximum TTL values; implementations should validate or surface provider errors clearly.

## DNS record types

- Record types use uppercase canonical names: `A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `SRV`.
- Type-specific requirements (for example `priority` for `MX`) are documented in `dto/dns-record.md` and DNS operation files.
