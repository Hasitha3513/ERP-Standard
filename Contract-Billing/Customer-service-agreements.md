# M38.01 · Customer service agreements

[Contract-Billing overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Contract officer** — Capture signed terms. Record the source, business context and supporting details.
- **Commercial manager** — Activate. Resolve disputed items with a documented decision.
- **Review queue** — Active agreements and renewal exposure. Show status, owner, affected source and unresolved differences.

## Workflow

1. Capture signed terms.
2. Assign service periods.
3. Establish charges.
4. Confirm renewal conditions.
5. Activate.

**Business rule** — Record price changes as dated amendments. Do not change the ERP provider subscription.

## V2 activity · UC-M38.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Contract officer"]) --> S0["Capture signed terms"]
    S0 --> S1["Assign service periods"]
    S1 --> S2["Establish charges"]
    S2 --> S3["Confirm renewal conditions"]
    S3 --> S4["Activate"]
    S4 --> R(["Review outcome M38.01-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `contract_billing.customer_contract`.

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

### `customer_contract`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, contract_no)`.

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
| `contract_no` | text | Required | Contract no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |
| `renewal_notice_days` | integer | Required | Renewal notice days |
| `currency` | text | Required | Currency |
| `signed_terms_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |

### `contract_charge`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, customer_contract_id, line_no)`.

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
| `customer_contract_id` | uuid | Required | FK → `customer_contract` |
| `line_no` | integer | Required | Stable sequence within parent |
| `description` | text | Required | Description |
| `frequency` | text | Required | Frequency |
| `unit_price` | decimal(20,4) | Required | Unit price |
| `quantity` | decimal(20,6) | Required | Quantity |
| `proration_basis` | text | Required | Proration basis |
| `effective_from` | date | Required | Start of agreed rate |
| `effective_to` | date | Optional | End of agreement component |

## Dependencies and acceptance checks

- **References** — [party](../Master-Data/Parties-and-addresses.md)
- **M38.01-A** — One tenant sells three maintenance plans while paying for one ERP plan. Keep the four relationships separate.
- **M38.01-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M38.01-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.

## Related workflows

[Contract-Billing · Recurring invoices and proration](../Contract-Billing/Recurring-invoices-and-proration.md) · [Contract-Billing · Renewal pause and cancellation](../Contract-Billing/Renewal-pause-and-cancellation.md) · [Contract-Billing · Usage and allowances](../Contract-Billing/Usage-and-allowances.md)
