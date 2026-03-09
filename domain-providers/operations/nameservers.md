# Nameservers

## Purpose

Define normalized operations for reading and updating domain nameserver delegation.

Canonical operation identifiers:

- `get_nameservers`
- `set_nameservers`

## When to use

- Reading current delegation state
- Switching DNS hosting providers
- Restoring default provider nameservers

## Get nameservers request

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Required | Target domain. |

## Get nameservers response

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Required | Target domain. |
| `nameserver_set` | `nameserver-set` | Required | Current normalized nameserver list. |
| `provider_reference` | string | Optional | Provider request/resource reference. |

## Set nameservers request

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | Required | Target domain. |
| `nameserver_set` | `nameserver-set` | Required | New nameserver configuration. |

## Set nameservers response

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `result` | `operation-result` | Required | Normalized operation outcome. |

## Success behavior

- `get_nameservers` returns normalized lowercase hostnames.
- `set_nameservers` validates required nameserver count when known.
- Successful update may still require propagation time.

## Failure behavior

Common failures:

- domain not found
- nameserver validation error
- unsupported capability (`nameserver_read` or `nameserver_update`)
- provider communication/timeout

## Provider-specific notes

- Some providers enforce registry-level restrictions by TLD.
- Some providers apply updates asynchronously.
- Some APIs return nameserver objects instead of host strings; SDKs should normalize to string hostnames.

