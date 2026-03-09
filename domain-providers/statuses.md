# Statuses

## Purpose

Define normalized status values so SDKs can provide predictable behavior across providers.

Providers may expose richer or different status sets. Implementations should map provider values into the normalized statuses below whenever possible.

## Domain lifecycle statuses

| Status | Meaning |
| --- | --- |
| `draft` | Known internally but not confirmed as registered at provider. |
| `pending` | Operation in progress, final state not yet confirmed. |
| `active` | Registered and currently operational. |
| `expired` | Registration period ended and domain is no longer active. |
| `transfer_pending` | Transfer initiated but not completed yet. |
| `transferred` | Transfer completed successfully. |
| `suspended` | Domain exists but has restricted service/state. |
| `deleted` | Domain has been removed or is no longer recoverable in provider scope. |
| `unknown` | Provider state could not be reliably mapped. |

## Operation result statuses

| Status | Meaning |
| --- | --- |
| `success` | Operation completed and expected state was applied. |
| `failed` | Operation completed with a definitive error. |
| `pending` | Operation accepted but final result is asynchronous. |
| `partial` | Operation succeeded for some targets/records only. |

## Transfer statuses

| Status | Meaning |
| --- | --- |
| `not_applicable` | Transfer flow is not relevant for current context. |
| `ready` | Domain appears eligible for transfer initiation. |
| `blocked` | Transfer cannot proceed due to lock/policy/state constraints. |
| `initiated` | Transfer request submitted to provider. |
| `in_progress` | Transfer in progress and awaiting completion. |
| `completed` | Transfer completed successfully. |
| `failed` | Transfer failed with a definitive error. |

## Processing statuses

| Status | Meaning |
| --- | --- |
| `queued` | Request accepted and waiting to execute. |
| `running` | Request is currently being processed. |
| `completed` | Processing finished successfully. |
| `failed` | Processing finished with an error. |

## Sync statuses

| Status | Meaning |
| --- | --- |
| `in_sync` | Local normalized data matches provider state. |
| `out_of_sync` | Local normalized data is known to be stale or divergent. |
| `sync_pending` | Synchronization requested but not completed yet. |
| `sync_failed` | Synchronization attempted but failed. |

## Mapping guidance

- Preserve original provider statuses when available using `raw_statuses` fields.
- Prefer stable normalized values for cross-provider logic.
- If no reliable mapping exists, return `unknown` and include provider status in metadata.
