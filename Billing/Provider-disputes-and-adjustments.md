# M07.05 · Provider disputes and adjustments

[Billing overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Provider billing analyst** — Register tenant dispute. Record the source, business context and supporting details.
- **Provider controller** — Reconcile collection. Resolve disputed items with a documented decision.
- **Review queue** — Dispute ageing and corrected subscription fees. Show status, owner, affected source and unresolved differences.

## Workflow

1. Register tenant dispute.
2. Separate contested fee.
3. Reconstruct usage.
4. Decide adjustment.
5. Reconcile collection.

**Business rule** — Provider credits cannot modify customer trading ledgers or affect unrelated tenant subscriptions.

## V2 activity · UC-M07.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Provider billing analyst"]) --> S0["Register tenant dispute"]
    S0 --> S1["Separate contested fee"]
    S1 --> S2["Reconstruct usage"]
    S2 --> S3["Decide adjustment"]
    S3 --> S4["Reconcile collection"]
    S4 --> R(["Review outcome M07.05-A"])
```

## Permissions

Scope — Provider metadata for the target tenant only. Permission prefix — `billing.provider_dispute`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Provider billing analyst, Provider controller | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Provider billing analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Provider controller | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Billing service | Apply the authorized outcome once |
| `.reverse` | Provider controller | Request a linked correction where permitted |
| `.export` | Separately authorized Provider controller | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

The tenant billing contact may submit evidence and see the resolution for their own subscription only.

## Database tables and fields

Proposed logical record definitions for future design review.

### `provider_dispute`

Primary key `(tenant_id, id)`. Unique `(tenant_id, dispute_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `dispute_no` | text | Required | Dispute no |
| `provider_invoice_id` | uuid | Required | FK → [provider_invoice](../Billing/Provider-invoices-and-credits.md) |
| `opened_on` | date | Required | Opened on |
| `disputed` | decimal(20,4) | Required | Disputed |

### `billing_resolution`

Primary key `(tenant_id, id)`. Unique `(tenant_id, provider_dispute_id, line_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `provider_dispute_id` | uuid | Required | FK → `provider_dispute` |
| `line_no` | integer | Required | Stable sequence within parent |
| `charge_ref` | text | Required | Charge ref |
| `outcome` | text | Required | Outcome |
| `adjustment` | decimal(20,4) | Required | Adjustment |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [provider_invoice](../Billing/Provider-invoices-and-credits.md)
- **M07.05-A** — Two excess seats are contested and one is validated. Credit only the unsupported seat.
- **M07.05-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M07.05-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
