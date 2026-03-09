# domain-providers/contracts

## Purpose

`domain-providers/contracts` defines a shared, implementation-agnostic contract for domain provider integrations.

This repository is the source of truth for behavior and data expectations that should be implemented by language-specific SDKs and adapters, including `php`, `javascript`, `csharp`, and future ecosystems.

This repository does not contain provider implementation code.

## Why this exists

Domain providers expose different APIs, capabilities, naming conventions, and error behaviors.
Without a shared contract, each SDK tends to diverge and downstream products must handle provider differences repeatedly.

This repository solves that by defining:

- normalized operations
- normalized DTOs
- capability declaration model
- shared status and error semantics
- conventions for naming and data formatting

## Who should use this repository

- SDK maintainers implementing `domain-providers` in any language
- teams building registrar integrations
- SaaS products with custom-domain onboarding
- hosting and control panel developers
- DNS automation and marketplace platforms

## Repository structure

- `capabilities.md`: provider capability model and v1 capability list
- `errors.md`: standard error categories and retryability expectations
- `statuses.md`: normalized status vocabulary
- `conventions.md`: naming and data-format conventions
- `glossary.md`: shared terminology
- `dto/`: normalized data transfer object contracts
- `operations/`: operation-level contracts
- `future/`: proposed extensions that are not required in v1
- `roadmap.md`: phased ecosystem direction
- `contributing.md`: contribution rules

## v1 scope

V1 focuses on practical SaaS use cases:

- domain availability checking
- domain registration
- domain renewal
- transfer readiness and transfer initiation
- domain info retrieval
- nameserver management
- DNS record management
- capability declaration
- standardized statuses and errors
- basic pricing representation

V1 intentionally avoids modeling every registrar-specific feature.

## Capability-based model

The contract assumes providers are heterogeneous.
Not every provider supports every operation.

Implementations should expose explicit capability declarations so consumers can:

- detect supported operations
- avoid unsupported requests
- surface provider limitations clearly

## Relationship to language-specific repositories

Language repositories should map this contract into idiomatic SDK shapes while preserving meaning.

- `domain-providers/php`: PHP-native types, naming, and exceptions
- `domain-providers/javascript`: JS/TS-native models and error handling
- `domain-providers/csharp`: .NET-native models and exception types

Future repositories (`go`, `rust`, `cpp`, `laravel`, others) should follow the same contract semantics.

## Conceptual example: Check Availability

Contract intent (implementation-neutral):

```yaml
operation: check_availability
request:
	domain: "example.com"
response:
	available: true
	premium: false
	price:
		amount: "12.99"
		currency: "USD"
```

Any language implementation may represent this with different type systems and naming style, but the semantic meaning must remain consistent with `operations/check-availability.md` and related DTOs.

## Ecosystem vision

The long-term goal is a stable contract used across:

- SaaS website builders
- hosting control panels
- domain marketplaces
- DNS automation tools
- multi-tenant platforms
- registrar integrations
- admin dashboards

As the ecosystem grows, new capabilities should be introduced through versioned, backward-compatible contract updates.
