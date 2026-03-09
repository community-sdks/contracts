# DTO: Invoice

Represents a bill for one payment or subscription cycle.

## Shape

```json
{
  "id": "inv_123",
  "customer_id": "cus_123",
  "subscription_id": "sub_123",
  "status": "open",
  "currency": "usd",
  "amount_due": 990,
  "amount_paid": 0,
  "amount_remaining": 990,
  "due_date": "2026-03-15T00:00:00Z",
  "paid_at": null,
  "hosted_invoice_url": "https://example.com/invoices/inv_123",
  "invoice_pdf_url": null,
  "provider_metadata": null,
  "created_at": "2026-03-09T10:00:00Z"
}
```

## Fields

- `id: string` required
- `customer_id: string | null` optional
- `subscription_id: string | null` optional
- `status: invoice_status` required
- `currency: string` required
- `amount_due: integer` required
- `amount_paid: integer` required
- `amount_remaining: integer` required
- `due_date: string | null` optional
- `paid_at: string | null` optional
- `hosted_invoice_url: string | null` optional
- `invoice_pdf_url: string | null` optional
- `provider_metadata: object | null` optional
- `created_at: string` required
