# M16.10 · Annual reconciliation and employee statements

[Payroll overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Payroll analyst** — Collect regular and off-cycle results. Record the source, business context and supporting details.
- **Payroll manager** — Release employee summaries. Resolve disputed items with a documented decision.
- **Review queue** — Annual payroll differences and statement status. Show status, owner, affected source and unresolved differences.

## Workflow

1. Collect regular and off-cycle results.
2. Match reversals.
3. Reconcile statutory schedules.
4. Review exceptions.
5. Release employee summaries.

**Business rule** — Use the employer and reporting year specified by reviewed local rules. Restrict employee-level detail.

## V2 activity · UC-M16.10

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Payroll analyst"]) --> S0["Collect regular and off-cycle results"]
    S0 --> S1["Match reversals"]
    S1 --> S2["Reconcile statutory schedules"]
    S2 --> S3["Review exceptions"]
    S3 --> S4["Release employee summaries"]
    S4 --> R(["Review outcome M16.10-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `payroll.pay_year_review`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Payroll analyst, Payroll manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Payroll analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Payroll manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Payroll service | Apply the authorized outcome once |
| `.reverse` | Payroll manager | Request a linked correction where permitted |
| `.export` | Separately authorized Payroll manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Each employee may retrieve only their own released statement. Export of the full register requires a separate payroll grant. Separate field access is required for `annual_total.gross`, `annual_total.deductions`, `annual_total.net`.

## Database tables and fields

Proposed logical record definitions for future design review.

### `pay_year_review`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, review_no)`.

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
| `review_no` | text | Required | Review no |
| `pay_group` | text | Required | Pay group |
| `starts` | date | Required | Starts |
| `ends` | date | Required | Ends |

### `annual_total`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pay_year_review_id, line_no)`.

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
| `pay_year_review_id` | uuid | Required | FK → `pay_year_review` |
| `line_no` | integer | Required | Stable sequence within parent |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `gross` | decimal(20,4) | Required | Gross · Restricted |
| `deductions` | decimal(20,4) | Required | Deductions · Restricted |
| `net` | decimal(20,4) | Required | Net · Restricted |
| `discrepancy` | decimal(20,4) | Required | Discrepancy |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [employment](../HR/Contracts-and-appointments.md)
- **M16.10-A** — Add one adjustment of 2,000 to twelve 10,000 gross runs. The yearly total is 122,000 with no double-counted replacement run.
- **M16.10-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M16.10-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
