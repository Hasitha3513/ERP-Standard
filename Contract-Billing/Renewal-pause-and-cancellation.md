# M38.04 · Renewal pause and cancellation

[Contract-Billing overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Contract officer** — Review notice. Record the source, business context and supporting details.
- **Commercial manager** — Notify billing. Resolve disputed items with a documented decision.
- **Review queue** — Renewal pipeline and unused service credits. Show status, owner, affected source and unresolved differences.

## Workflow

1. Review notice.
2. Estimate remaining service and credits.
3. Obtain acceptance.
4. Apply dated amendment.
5. Notify billing.

**Business rule** — Retain the original service history and avoid crediting an already refunded interval.

## V2 activity · UC-M38.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Contract officer"]) --> S0["Review notice"]
    S0 --> S1["Estimate remaining service and credits"]
    S1 --> S2["Obtain acceptance"]
    S2 --> S3["Apply dated amendment"]
    S3 --> S4["Notify billing"]
    S4 --> R(["Review outcome M38.04-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `contract_billing.contract_amendment`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Contract officer, Commercial manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Contract officer | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Commercial manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Contract-Billing service | Apply the authorized outcome once |
| `.reverse` | Commercial manager | Request a linked correction where permitted |
| `.export` | Separately authorized Commercial manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `contract_amendment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, amendment_no)`.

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
| `amendment_no` | text | Required | Amendment no |
| `customer_contract_id` | uuid | Required | FK → [customer_contract](../Contract-Billing/Customer-service-agreements.md) |
| `kind` | text | Required | Kind |
| `effective_on` | date | Required | Effective on |
| `reason` | text | Required | Reason |

### `amendment_impact`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, contract_amendment_id, line_no)`.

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
| `contract_amendment_id` | uuid | Required | FK → `contract_amendment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `billing_cycle_id` | uuid | Optional | FK → [billing_cycle](../Contract-Billing/Recurring-invoices-and-proration.md) |
| `affected_from` | date | Required | Affected from |
| `affected_to` | date | Required | Affected to |
| `credit` | decimal(20,4) | Required | Credit |
| `action` | text | Required | Action |

## Dependencies and acceptance checks

- **References** — [billing_cycle](../Contract-Billing/Recurring-invoices-and-proration.md), [customer_contract](../Contract-Billing/Customer-service-agreements.md)
- **M38.04-A** — A cancellation before the next renewal prevents a new invoice but retains unresolved amounts on the previous invoice.
- **M38.04-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M38.04-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
