# Statuses

This file defines normalized enums shared by DTOs and operations.

## Payment Intent Status

- `requires_payment_method`
- `requires_confirmation`
- `requires_action`
- `processing`
- `requires_capture`
- `succeeded`
- `canceled`

## Payment Status

- `pending`
- `authorized`
- `captured`
- `failed`
- `canceled`
- `refunded`
- `partially_refunded`

## Refund Status

- `pending`
- `succeeded`
- `failed`
- `canceled`

## Subscription Status

- `incomplete`
- `trialing`
- `active`
- `past_due`
- `paused`
- `canceled`
- `unpaid`

## Invoice Status

- `draft`
- `open`
- `paid`
- `void`
- `uncollectible`

## Webhook Delivery Status

- `received`
- `processed`
- `failed`
- `ignored`
