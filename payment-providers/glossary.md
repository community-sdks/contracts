# Glossary

- `Payment Intent`: A pre-payment object that represents the plan to collect money and tracks confirmation/capture flow.
- `Payment`: A successful or attempted charge record tied to a payment intent.
- `Capture`: Finalizing funds for a previously authorized payment.
- `Refund`: Returning all or part of captured funds.
- `Customer`: Reusable profile for billing identity and saved payment methods.
- `Payment Method`: A reusable funding instrument token (card, bank debit, wallet token).
- `Subscription`: Recurring billing agreement linked to a plan.
- `Subscription Plan`: Billing rules for subscription cadence and amount.
- `Invoice`: Billing document for one charge cycle.
- `Webhook Event`: Provider callback notification normalized for internal processing.
- `Idempotency Key`: Client-generated key to safely retry mutation requests.
- `Provider Metadata`: Opaque provider-specific shape for non-portable fields.
