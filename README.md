# Community SDK Contracts

This repository is the contract source of truth for building consistent, multi-language SDKs across provider domains.

It defines implementation-agnostic operations, DTOs, statuses, errors, and capability models so SDKs can stay aligned even when providers expose different APIs.

## What This Repo Is For

- Define stable contracts before writing SDK implementation code.
- Keep behavior consistent across language ecosystems (`php`, `javascript`, `csharp`, `go`, etc.).
- Enable provider adapters (for example GoDaddy) to map into one shared domain model.
- Reduce one-off integration logic in downstream products.

## Quick Navigation

- Domain Providers Contracts: [`domain-providers/README.md`](domain-providers/README.md)
- Payment Providers Contracts: [`payment-providers/README.md`](payment-providers/README.md)

### Domain Providers Docs

- Capabilities: [`domain-providers/capabilities.md`](domain-providers/capabilities.md)
- Conventions: [`domain-providers/conventions.md`](domain-providers/conventions.md)
- Errors: [`domain-providers/errors.md`](domain-providers/errors.md)
- Statuses: [`domain-providers/statuses.md`](domain-providers/statuses.md)
- Operations: [`domain-providers/operations/`](domain-providers/operations/)
- DTOs: [`domain-providers/dto/`](domain-providers/dto/)
- Future scope: [`domain-providers/future/`](domain-providers/future/)
- Roadmap: [`domain-providers/roadmap.md`](domain-providers/roadmap.md)

### Payment Providers Docs

- Capabilities: [`payment-providers/capabilities.md`](payment-providers/capabilities.md)
- Conventions: [`payment-providers/conventions.md`](payment-providers/conventions.md)
- Errors: [`payment-providers/errors.md`](payment-providers/errors.md)
- Statuses: [`payment-providers/statuses.md`](payment-providers/statuses.md)
- Operations: [`payment-providers/operations/`](payment-providers/operations/)
- DTOs: [`payment-providers/dto/`](payment-providers/dto/)

## How To Build SDKs From These Contracts

Use this workflow for each topic (domain, payment, and future topics like mail).

1. Choose a topic contract.
2. Implement DTOs exactly from `dto/` docs.
3. Implement operation request/response shapes from `operations/` docs.
4. Implement normalized errors and statuses from `errors.md` and `statuses.md`.
5. Add capability discovery so consumers can detect supported features.
6. Keep provider-specific fields isolated under metadata/extension fields.
7. Add contract conformance tests (golden request/response fixtures).
8. Version the SDK with semantic versioning aligned to contract changes.

## Topic Guides

### 1) Domain Providers SDKs (GoDaddy, Namecheap, Cloudflare Registrar, etc.)

Base contracts:

- [`domain-providers/README.md`](domain-providers/README.md)
- [`domain-providers/operations/`](domain-providers/operations/)
- [`domain-providers/dto/`](domain-providers/dto/)

Recommended package/repo naming:

- `domain-providers-<language>` for shared contract SDK
- `domain-provider-<provider>-<language>` for provider adapter SDK

Example mapping:

- GoDaddy adapter maps GoDaddy API models into contract DTOs such as `domain-info`, `domain-price`, `dns-record`.
- Unsupported provider features must be reflected through capabilities, not hidden runtime failures.

### 2) Payment Providers SDKs (Stripe, Adyen, Paddle, etc.)

Base contracts:

- [`payment-providers/README.md`](payment-providers/README.md)
- [`payment-providers/operations/`](payment-providers/operations/)
- [`payment-providers/dto/`](payment-providers/dto/)

Implementation notes:

- Use integer minor units for money.
- Normalize payment lifecycle statuses and refund semantics.
- Keep provider-only payloads in metadata fields without breaking common DTO contracts.

### 3) Mail Provider SDKs (Mailcow, etc.)

There is currently no `mail-providers/` contract package in this repository yet.

If you want Mailcow SDKs built under the same model, create a new topic folder similar to existing ones:

- `mail-providers/README.md`
- `mail-providers/capabilities.md`
- `mail-providers/conventions.md`
- `mail-providers/errors.md`
- `mail-providers/statuses.md`
- `mail-providers/dto/`
- `mail-providers/operations/`

Then apply the same contract-to-SDK workflow used by domain and payment topics.

## Suggested SDK Repository Layout (Per Language)

```text
sdk-<topic>-<language>/
	src/
		dto/
		operations/
		errors/
		statuses/
		capabilities/
		providers/
	tests/
		conformance/
	CONTRACT_VERSION
	README.md
```

## Contributing

- Domain topic contribution guide: [`domain-providers/contributing.md`](domain-providers/contributing.md)
- Open changes as contract-first proposals before SDK implementation.
- Prefer additive, backward-compatible changes; mark breaking changes clearly.

## License

Add the intended license for this repository (for example `MIT`) in a `LICENSE` file.
