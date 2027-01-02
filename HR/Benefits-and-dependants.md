# M14.14 · Benefits and dependants

[HR overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Benefits officer** — Check eligibility. Record the source, business context and supporting details.
- **HR manager** — End coverage. Resolve disputed items with a documented decision.
- **Review queue** — Benefit uptake and expiring elections. Show status, owner, affected source and unresolved differences.

## Workflow

1. Check eligibility.
2. Record employee election.
3. Verify supporting documents.
4. Notify payroll.
5. End coverage.

**Business rule** — Collect only necessary dependant details. Use dated approved elections for payroll deductions.

## V2 activity · UC-M14.14

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Benefits officer"]) --> S0["Check eligibility"]
    S0 --> S1["Record employee election"]
    S1 --> S2["Verify supporting documents"]
    S2 --> S3["Notify payroll"]
    S3 --> S4["End coverage"]
    S4 --> R(["Review outcome M14.14-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `hr.benefit_plan`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Benefits officer, HR manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Benefits officer | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | HR manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped HR service | Apply the authorized outcome once |
| `.reverse` | HR manager | Request a linked correction where permitted |
| `.export` | Separately authorized HR manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Employees may view their own election only. Restrict dependant evidence to benefits reviewers. Separate field access is required for `benefit_enrolment.dependent_token`.

## Database tables and fields

Proposed logical record definitions for future design review.

### `benefit_plan`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, plan_no)`.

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
| `plan_no` | text | Required | Plan no |
| `name` | text | Required | Name |
| `eligibility` | text | Required | Eligibility |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |

### `benefit_enrolment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, benefit_plan_id, line_no)`.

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
| `benefit_plan_id` | uuid | Required | FK → `benefit_plan` |
| `line_no` | integer | Required | Stable sequence within parent |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `coverage_type` | text | Required | Coverage type |
| `dependent_token` | text | Optional | Dependent token · Restricted |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |
| `employee_cost` | decimal(20,4) | Required | Employee cost |

## Dependencies and acceptance checks

- **References** — [employment](../HR/Contracts-and-appointments.md)
- **M14.14-A** — An employee changes cover midyear. Earlier payslips remain unchanged and future eligibility follows effective dates.
- **M14.14-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M14.14-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
