# List Domains

## Purpose

List domains visible in the current provider account context.

Canonical operation identifier: `list_domains`

## When to use

- Admin dashboards and portfolio views
- Reconciliation and synchronization workflows
- Bulk reporting operations

## Request

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | Optional | Requested page number for paginated providers. |
| `page_size` | integer | Optional | Requested page size where supported. |
| `status` | string | Optional | Filter by normalized status where supported. |

## Response

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `domains` | array of `domain-info` | Required | Domain entries for current page/context. |
| `next_page` | integer | Optional | Next page indicator when pagination is supported. |
| `provider_reference` | string | Optional | Provider request/list reference. |

## Success behavior

- Returns normalized domain list for supported providers.
- May return partial fields per domain depending on provider API.

## Failure behavior

Common failures:

- unsupported capability (`domain_listing`)
- authorization scope restrictions
- provider communication/timeout

## Provider-specific notes

- Many providers do not support account-level listing.
- Pagination style varies (offset/cursor/page); SDKs should normalize to practical client-facing metadata.
