# DNS Records

## Purpose

Define shared DNS record management expectations and provide an index for DNS-specific operations.

Canonical DNS operation identifiers:

- `list_dns_records`
- `create_dns_record`
- `update_dns_record`
- `delete_dns_record`

## DNS operations index

- `operations/create-dns-record.md`
- `operations/update-dns-record.md`
- `operations/delete-dns-record.md`

## Shared request context

Most DNS operations include:

- `domain`: target zone/domain
- one `dns-record` payload for create/update
- record identifier or matching context for update/delete

## Shared normalization rules

- Record types use canonical uppercase names.
- TTL is seconds and should be positive.
- Provider-specific extensions are placed in `metadata`.
- Implementations should preserve provider record IDs when available.

## Success behavior

- List returns a normalized array of `dns-record` DTOs.
- Create/update/delete return a normalized `operation-result`.
- Asynchronous propagation should be documented as a post-success behavior where relevant.

## Failure behavior

Common failures:

- unsupported capability (`dns_record_list`, `dns_record_create`, `dns_record_update`, `dns_record_delete`)
- domain not found
- record not found (for update/delete)
- provider validation errors by record type
- provider communication or timeout

## Provider-specific notes

- Providers differ in whether record IDs are stable.
- Some providers apply zone-level locking during updates.
- Some APIs normalize TXT quoting differently; implementations should document output normalization.

