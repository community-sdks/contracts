# Domain Name DTO

## Purpose

Define the normalized representation of a domain name and its components.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `full` | string | Required | Full domain string, for example `example.com`. |
| `label` | string | Required | Second-level label portion, for example `example`. |
| `tld` | string | Required | Top-level domain portion, for example `com`. |
| `punycode` | string | Optional | ASCII/punycode representation for internationalized domains. |
| `unicode` | string | Optional | Unicode representation when available and valid. |

## Validation notes

- `full` should be normalized to lowercase.
- `full` must not include protocol, path, query, or trailing spaces.
- For IDN domains, implementations should preserve normalized punycode and may include unicode representation.
- `label` and `tld` extraction should follow provider/TLD parsing expectations.
