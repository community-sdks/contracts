# Contributing

## Purpose

Keep this repository consistent, implementation-agnostic, and stable for all language ecosystems.

## Contribution rules

- Keep all content language-agnostic and framework-agnostic.
- Do not add provider implementation code.
- Prefer small, focused pull requests.
- Update related files when changing contracts.
- Preserve backward compatibility where possible.
- Document provider variability without overfitting to one vendor.

## Expected workflow

1. Propose contract changes with clear rationale and scope.
2. Update affected DTO/operation/status/error documents together.
3. Ensure terminology remains consistent with `glossary.md` and `conventions.md`.
4. Add or update examples only when they improve clarity.

## Review checklist

- Is the change implementation-neutral?
- Does it affect capability requirements?
- Are error and status impacts documented?
- Is the change compatible with existing SDK adapters?

## Out of scope for this repository

- SDK source code
- provider-specific adapter logic
- framework-specific integration examples
