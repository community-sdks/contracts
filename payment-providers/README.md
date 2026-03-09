# Payment Provider Contracts

This folder defines language-agnostic, provider-agnostic contracts for payment integrations.

Goal:
- Let any project use a consistent API surface regardless of provider.
- Keep contracts minimal, stable, and portable across programming languages.
- Include only operations commonly available across major providers.

Out of scope:
- Provider-only features (for example: terminal-specific APIs, BNPL-only flows, virtual card issuing, marketplace split payout policies, tax engines, anti-fraud vendor rules).
- SDK implementation details (HTTP clients, retries, framework adapters).

## Structure

- `dto/`: canonical data transfer objects used by operations.
- `operations/`: request and response contracts for supported actions.
- `capabilities.md`: feature flags that providers can declare.
- `statuses.md`: normalized status enums.
- `errors.md`: normalized error model and codes.
- `glossary.md`: shared domain terminology.
- `conventions.md`: formatting and compatibility rules.

## Contract Design Principles

- Language agnostic: JSON-like shapes and primitive types only.
- Stable IDs: every core resource has a string `id`.
- Time format: UTC timestamps in RFC 3339 format.
- Money safety: never use floating point for amounts; use integer minor units.
- Extensibility: provider-specific payloads go in `provider_metadata` and must never break common fields.
- Forward compatibility: consumers must ignore unknown fields.

## Supported Common Operations

- Payment intent lifecycle:
  - Create payment intent
  - Confirm payment
  - Capture payment
  - Cancel payment
  - Refund payment
- Customer lifecycle:
  - Create customer
  - Update customer
  - Attach payment method
- Subscription lifecycle:
  - Create subscription
  - Cancel subscription
  - Pause subscription
  - Resume subscription
  - List subscriptions
- Invoicing:
  - Get invoice
  - List invoices

## Versioning

- Contract versioning should follow semantic versioning:
  - Major: breaking changes (field removal, type change, required field added).
  - Minor: backward-compatible additions.
  - Patch: clarifications and typo fixes.

Suggested package export:
- Include a `contract_version` constant in each language package.
- Keep DTO and operation names unchanged across language ports.
