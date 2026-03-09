# Provider Capabilities

## Purpose

Define how providers declare what they support so consumers can safely build capability-aware workflows.

## Capability model

A capability is a normalized feature flag with optional notes.

- `name`: stable capability identifier
- `supported`: boolean support indicator
- `notes`: optional limitations or provider-specific behavior

Capabilities should be published by each provider integration at startup or through an explicit metadata operation.

## v1 capability catalog

| Capability | v1 level | Description | Common limitations |
| --- | --- | --- | --- |
| `availability_check` | Core | Check if a domain can be registered. | Some providers do not return premium or reason details. |
| `domain_registration` | Core | Register a new domain. | Contact requirements vary by TLD and provider. |
| `domain_renewal` | Core | Renew an existing domain. | Renewal period ranges differ by TLD. |
| `domain_transfer` | Core | Initiate domain transfer. | May require unlocked state and EPP/auth code. |
| `domain_info` | Core | Retrieve normalized domain details. | Privacy and lock fields may be partial. |
| `domain_listing` | Optional | List account domains. | Many providers do not expose account-level listing APIs. |
| `nameserver_read` | Core | Get current nameservers. | Some providers delay newly applied values. |
| `nameserver_update` | Core | Set nameservers. | Validation and minimum/maximum count vary. |
| `dns_record_list` | Core | List DNS records in a zone. | Record IDs may be absent or unstable in some APIs. |
| `dns_record_create` | Core | Create DNS records. | TTL/routing options vary by record type. |
| `dns_record_update` | Core | Update existing DNS records. | Partial update support differs by provider. |
| `dns_record_delete` | Core | Delete DNS records. | Some providers are eventually consistent after deletion. |
| `pricing_lookup` | Optional | Return registration/renewal/transfer pricing. | Pricing may be unavailable for all TLDs or account tiers. |

## Behavior expectations

- Unsupported operations must fail with an `unsupported_capability` contract error.
- Supported capabilities may still include limits documented in `notes`.
- SDKs should avoid hiding capability gaps with silent fallbacks.

## Cross-language consistency

Language-specific repositories may expose capabilities through enums, constants, or typed objects.
The canonical capability names above must remain stable across languages.

## Related documents

- `dto/provider-capability.md`
- `dto/provider-metadata.md`
- `operations/list-domains.md`

