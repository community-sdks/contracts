# Error Model

## Purpose

Define a shared error meaning across implementations, regardless of language-specific exception classes or error object shapes.

## Error structure

Recommended normalized fields:

- `code`: stable machine-readable error code
- `category`: high-level error group
- `message`: human-readable explanation
- `retryable`: indicates whether retry may succeed
- `provider_reference`: optional upstream request ID or error token
- `details`: optional structured context

## Error categories

| Category | Description | Retryable |
| --- | --- | --- |
| `validation` | Contract input is invalid before calling provider API. | No |
| `authentication` | Invalid or missing provider credentials. | No |
| `authorization` | Authenticated but not allowed for requested action. | No |
| `unsupported_capability` | Provider does not support requested operation. | No |
| `provider_communication` | Network or transport failure to provider API. | Usually yes |
| `provider_timeout` | Provider did not respond in allowed time. | Usually yes |
| `provider_response_parsing` | Provider responded, but payload could not be parsed/mapped. | No |
| `rate_limit` | Provider throttled request volume. | Yes, after backoff |
| `domain_not_found` | Domain does not exist in provider account/context. | No |
| `domain_already_registered` | Registration requested for a domain already taken. | No |
| `domain_unavailable` | Domain cannot be registered now (reserved/restricted/premium policy). | No |
| `dns_record_not_found` | DNS record does not exist for update/delete request. | No |
| `unknown` | Unexpected failure not mapped to another category. | Depends |

## Operation-specific naming guidance

Use predictable codes with operation context:

- `check_availability.domain_unavailable`
- `register_domain.domain_already_registered`
- `renew_domain.domain_not_found`
- `update_dns_record.dns_record_not_found`

Language SDKs may adapt casing, but the semantic code should remain equivalent.

## Retryability model

- Retryable errors are primarily transient infrastructure or provider-state conditions.
- Non-retryable errors are typically validation, capability, auth, or definitive domain state results.
- If retryable, SDKs should preserve original error context so callers can apply backoff and tracing.

## Validation vs provider errors

- Validation errors should be generated before provider API calls when possible.
- Provider-origin errors should retain upstream context (`provider_reference`, original message when safe).
- Parsing errors should clearly indicate mapping failure to help maintainers update adapters.

## Examples

```yaml
code: "register_domain.domain_already_registered"
category: "domain_already_registered"
message: "The domain is already registered."
retryable: false
provider_reference: "req_7Y3A8"
```

```yaml
code: "create_dns_record.provider_timeout"
category: "provider_timeout"
message: "Timed out waiting for provider response."
retryable: true
provider_reference: "trace_12890"
```

