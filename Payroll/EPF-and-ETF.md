<!-- LK ERP submodule design -->
# M16.05 · EPF and ETF

[Payroll overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Payroll officer** — Validate scheme eligibility and maintain the supporting records in `fund_result`.
- **Review** — Payroll manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Member schedules and employer expense. Filter by permitted organization, status and date. Drill through to `fund_membership` and its source evidence.

## Workflow

1. Validate scheme eligibility.
2. Compute separate bases.
3. Calculate shares.
4. Reconcile liability schedules.

**Business rule** — Do not subtract employer-only amounts from employee net cash. Reconcile each fund independently.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M16.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Payroll officer"]) --> S0["Validate scheme eligibility"]
    S0 --> S1["Compute separate bases"]
    S1 --> S2["Calculate shares"]
    S2 --> S3["Reconcile liability schedules"]
    S3 --> R(["Review outcome M16.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `payroll.fund_membership`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Payroll officer, Payroll manager | Only assigned records and permitted fields |
| `.create`, `.update` | Payroll officer | New or returned drafts only. System events remain append-only |
| `.submit` | Payroll officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Payroll manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Payroll service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Payroll manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Payroll manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `fund_membership.member_ref`, `fund_membership.employer_ref`.

## Database tables and fields


### `fund_membership`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, fund_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable record identifier |
| `state` | text | Required | Lifecycle status |
| `version` | integer | Required | Optimistic lock, starts at 1 |
| `created_at` | timestamptz | Required | Creation time in UTC |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Last change in UTC |
| `updated_by` | uuid | Required | Last principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `fund_no` | text | Required | Fund no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `scheme` | text | Required | Scheme |
| `member_ref` | text | Required | Member ref · Restricted |
| `employer_ref` | text | Required | Employer ref · Restricted |
| `starts` | date | Required | Starts |

### `fund_result`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, fund_membership_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, fund_membership_id, pay_run_id`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable record identifier |
| `state` | text | Required | Lifecycle status |
| `version` | integer | Required | Optimistic lock, starts at 1 |
| `created_at` | timestamptz | Required | Creation time in UTC |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Last change in UTC |
| `updated_by` | uuid | Required | Last principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `fund_membership_id` | uuid | Required | FK → `fund_membership` |
| `line_no` | integer | Required | Stable sequence within parent |
| `pay_run_id` | uuid | Required | FK → [pay_run](../Payroll/Payroll-processing.md) |
| `eligible_pay` | decimal(20,4) | Required | Eligible pay |
| `employee_share` | decimal(20,4) | Required | Employee share |
| `employer_share` | decimal(20,4) | Required | Employer share |
| `rule_ref` | text | Required | Rule ref |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Payroll · Payroll processing](../Payroll/Payroll-processing.md)
- **Used by** — No additional direct record links.
- **M16.05-A** — Run the workflow through “Reconcile liability schedules”. Confirm the outcome in the member schedules and employer expense report and inspect the actor, timestamp and source revision.
- **M16.05-B** — Do not subtract employer-only amounts from employee net cash. Reconcile each fund independently. Verify the affected records and audit trail after this case.
- **M16.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `payroll.fund_membership.approve`. Expect no disclosed record, no business update and a logged denial.
