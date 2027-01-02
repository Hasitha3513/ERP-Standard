# M38.03 · Recurring invoices and proration

[Contract-Billing overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Billing officer** — Select due contracts. Record the source, business context and supporting details.
- **Finance manager** — Link Sales invoice. Resolve disputed items with a documented decision.
- **Review queue** — Billed, skipped and failed contract lines. Show status, owner, affected source and unresolved differences.

## Workflow

1. Select due contracts.
2. Exclude pauses.
3. Preview fees and tax.
4. Approve invoice run.
5. Link Sales invoice.

**Business rule** — One active charge per contract component and service interval. Replays return the issued reference.

## V2 activity · UC-M38.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Billing officer"]) --> S0["Select due contracts"]
    S0 --> S1["Exclude pauses"]
    S1 --> S2["Preview fees and tax"]
    S2 --> S3["Approve invoice run"]
    S3 --> S4["Link Sales invoice"]
    S4 --> R(["Review outcome M38.03-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `contract_billing.billing_cycle`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Billing officer, Finance manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Billing officer | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Finance manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Contract-Billing service | Apply the authorized outcome once |
| `.reverse` | Finance manager | Request a linked correction where permitted |
| `.export` | Separately authorized Finance manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `billing_cycle`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, cycle_no)`.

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
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `cycle_no` | text | Required | Cycle no |
| `customer_contract_id` | uuid | Required | FK → [customer_contract](../Contract-Billing/Customer-service-agreements.md) |
| `service_from` | date | Required | Service from |
| `service_to` | date | Required | Service to |
| `sales_invoice_id` | uuid | Optional | FK → [sales_invoice](../Sales/Customer-invoicing.md) |

### `cycle_charge`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, billing_cycle_id, line_no)`.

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
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `billing_cycle_id` | uuid | Required | FK → `billing_cycle` |
| `line_no` | integer | Required | Stable sequence within parent |
| `contract_charge_id` | uuid | Required | FK → [contract_charge](../Contract-Billing/Customer-service-agreements.md) |
| `usage_period_id` | uuid | Optional | FK → [usage_period](../Contract-Billing/Usage-and-allowances.md) |
| `billable_days` | integer | Required | Billable days |
| `amount` | decimal(20,4) | Required | Amount |
| `source_revision` | integer | Required | Source revision |
| `interval_start` | date | Required | First included day of this charge |
| `interval_end` | date | Required | Last included day of this charge |

## Dependencies and acceptance checks

- **References** — [contract_charge](../Contract-Billing/Customer-service-agreements.md), [customer_contract](../Contract-Billing/Customer-service-agreements.md), [sales_invoice](../Sales/Customer-invoicing.md), [usage_period](../Contract-Billing/Usage-and-allowances.md)
- **M38.03-A** — Five paused days in a thirty-day 3,000 plan reduce the illustrative charge to 2,500 before tax.
- **M38.03-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M38.03-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.

## Related workflows

[Contract-Billing · Renewal pause and cancellation](../Contract-Billing/Renewal-pause-and-cancellation.md)
