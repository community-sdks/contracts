# DNS Record DTO

## Purpose

Represent a normalized DNS record for listing, creation, update, and deletion workflows.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Optional | Provider record identifier; required for update/delete workflows when provider uses record IDs. |
| `type` | string | Required | DNS record type (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `SRV`). |
| `name` | string | Required | Record name/host label relative to zone or absolute hostname, provider-dependent. |
| `value` | string | Required | Record target/value. |
| `ttl` | integer | Required | Time to live in seconds. |
| `priority` | integer | Optional | Priority for records that require it (commonly `MX`, sometimes `SRV`). |
| `proxied` | boolean | Optional | Routing/proxy toggle for providers that support proxy mode. |
| `metadata` | object | Optional | Provider-specific record metadata not normalized in core fields. |

## Validation notes

- `type` must use uppercase canonical names.
- `ttl` must be a positive integer and may be restricted by provider limits.
- `priority` should be provided for `MX` and when required by provider for `SRV`.
- `name` and `value` formats vary by `type`.

## Record-type notes

- `A`: `value` should be IPv4.
- `AAAA`: `value` should be IPv6.
- `CNAME`: `value` should be hostname; `name` must not conflict with other record types at same label.
- `MX`: `value` should be mail host and usually requires `priority`.
- `TXT`: `value` may include quoted segments; providers may split long values.
- `NS`: often restricted to delegation contexts.
- `SRV`: provider-specific formatting may combine weight/port/target in `value` or metadata.

