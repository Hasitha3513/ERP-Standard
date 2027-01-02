# M38.02 · Usage and allowances

[Contract-Billing overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Usage analyst** — Collect verified readings. Record the source, business context and supporting details.
- **Billing lead** — Freeze total. Resolve disputed items with a documented decision.
- **Review queue** — Usage exceptions and excess units. Show status, owner, affected source and unresolved differences.

## Workflow

1. Collect verified readings.
2. Remove duplicates.
3. Check period boundaries.
4. Apply allowance.
5. Freeze total.

**Business rule** — A late reading enters a reviewed adjustment after close. Reject repeated event IDs for the same meter.

## V2 activity · UC-M38.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Usage analyst"]) --> S0["Collect verified readings"]
    S0 --> S1["Remove duplicates"]
    S1 --> S2["Check period boundaries"]
    S2 --> S3["Apply allowance"]
    S3 --> S4["Freeze total"]
    S4 --> R(["Review outcome M38.02-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `contract_billing.usage_period`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Usage analyst, Billing lead | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Usage analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Billing lead | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Contract-Billing service | Apply the authorized outcome once |
| `.reverse` | Billing lead | Request a linked correction where permitted |
| `.export` | Separately authorized Billing lead | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `usage_period`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, period_no)`.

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
| `period_no` | text | Required | Period no |
| `customer_contract_id` | uuid | Required | FK → [customer_contract](../Contract-Billing/Customer-service-agreements.md) |
| `starts` | date | Required | Starts |
| `ends` | date | Required | Ends |
| `allowance` | decimal(20,6) | Required | Allowance |

### `usage_reading`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, usage_period_id, line_no)`.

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
| `usage_period_id` | uuid | Required | FK → `usage_period` |
| `line_no` | integer | Required | Stable sequence within parent |
| `source_event` | text | Required | Source event |
| `observed_at` | timestamptz | Required | Observed at |
| `units` | decimal(20,6) | Required | Units |
| `evidence_ref` | text | Required | Evidence ref |
| `meter_code` | text | Required | Meter namespace for source event deduplication |

## Dependencies and acceptance checks

- **References** — [customer_contract](../Contract-Billing/Customer-service-agreements.md)
- **M38.02-A** — 120 measured units with 100 included produce 20 billable units. A duplicate reading cannot increase the charge.
- **M38.02-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M38.02-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.

## Related workflows

[Contract-Billing · Recurring invoices and proration](../Contract-Billing/Recurring-invoices-and-proration.md)
