<!-- LK ERP submodule design -->
# M14.06 · Contracts and appointments

[HR overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **HR officer** — Verify accepted terms and maintain the supporting records in `contract_revision`, `employment_assignment`.
- **Review** — HR manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Contract and probation deadlines. Filter by permitted organization, status and date. Drill through to `employment` and its source evidence.

## Workflow

1. Verify accepted terms.
2. Set effective assignment.
3. Sign agreement.
4. Schedule probation review.
5. Renew or end.

**Business rule** — Enforce valid date ranges. Block conflicting full-time contracts unless policy explicitly allows concurrent appointments.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M14.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["HR officer"]) --> S0["Verify accepted terms"]
    S0 --> S1["Set effective assignment"]
    S1 --> S2["Sign agreement"]
    S2 --> S3["Schedule probation review"]
    S3 --> D{"Extension agreed?"}
    D -->|Yes| Y(["Renew"])
    D -->|No| N(["End on agreed date"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `hr.employment`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | HR officer, HR manager | Only assigned records and permitted fields |
| `.create`, `.update` | HR officer | New or returned drafts only. System events remain append-only |
| `.submit` | HR officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | HR manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped HR service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | HR manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized HR manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `employment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, contract_no)`.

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
| `contract_no` | text | Required | Contract no |
| `employee_id` | uuid | Required | FK → [employee](../HR/Employee-profiles.md) |
| `position_id` | uuid | Required | FK → [position](../HR/Workforce-planning.md) |
| `job_offer_id` | uuid | Optional | FK → [job_offer](../HR/Employment-offers.md) |
| `start_date` | date | Required | Start date |
| `end_date` | date | Optional | End date |
| `employment_type` | text | Required | Employment type |
| `probation_end` | date | Optional | Probation end |

### `contract_revision`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, employment_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, employment_id, revision`.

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
| `employment_id` | uuid | Required | FK → `employment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `revision` | integer | Required | Revision |
| `effective_from` | date | Required | Effective from |
| `grade` | text | Required | Grade |
| `hours_week` | decimal(20,6) | Required | Hours week |
| `terms_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |

### `employment_assignment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, employment_id, line_no)`.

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
| `employment_id` | uuid | Required | FK → `employment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `position_id` | uuid | Required | FK → [position](../HR/Workforce-planning.md) |
| `branch_id` | uuid | Required | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `manager_id` | uuid | Optional | FK → `employment` |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |
| `allocation` | decimal(20,10) | Required | Allocation |

## Dependencies and acceptance checks

- **References** — [Master-Data · Companies and branches](../Master-Data/Companies-and-branches.md), [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [HR · Employee profiles](../HR/Employee-profiles.md), [HR · Employment offers](../HR/Employment-offers.md), [HR · Workforce planning](../HR/Workforce-planning.md)
- **Used by** — [Payroll · APIT](../Payroll/APIT.md), [HR · Performance reviews](../HR/Performance-reviews.md), [Attendance · Clock imports](../Attendance/Clock-imports.md), [HR · Learning and certifications](../HR/Learning-and-certifications.md), [Transport · Driver qualifications](../Transport/Driver-qualifications.md), [Expenses · Receipts and mileage claims](../Expenses/Receipts-and-mileage-claims.md), [Payroll · EPF and ETF](../Payroll/EPF-and-ETF.md), [Attendance · Leave balances and accruals](../Attendance/Leave-balances-and-accruals.md), [HR · Onboarding and probation](../HR/Onboarding-and-probation.md), [Attendance · Overtime and premiums](../Attendance/Overtime-and-premiums.md), [Payroll · Variable pay and arrears](../Payroll/Variable-pay-and-arrears.md), [Payroll · Salary structures](../Payroll/Salary-structures.md), [Payroll · Payroll processing](../Payroll/Payroll-processing.md), [Projects · Timesheets and costs](../Projects/Timesheets-and-costs.md), [Projects · Work breakdown and resources](../Projects/Work-breakdown-and-resources.md), [HR · Offboarding](../HR/Offboarding.md), [Attendance · Shifts and rosters](../Attendance/Shifts-and-rosters.md), [HR · Grievances and discipline](../HR/Grievances-and-discipline.md), [Payroll · Loans and deductions](../Payroll/Loans-and-deductions.md), [HR · Transfers and promotions](../HR/Transfers-and-promotions.md), [HR · Succession](../HR/Succession.md), [Attendance · Timesheets and corrections](../Attendance/Timesheets-and-corrections.md), [Expenses · Travel and advances](../Expenses/Travel-and-advances.md)
- **M14.06-A** — Run the workflow through “Renew or end”. Confirm the outcome in the contract and probation deadlines report and inspect the actor, timestamp and source revision.
- **M14.06-B** — Enforce valid date ranges. Block conflicting full-time contracts unless policy explicitly allows concurrent appointments. Verify the affected records and audit trail after this case.
- **M14.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `hr.employment.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Attendance · Shift swaps and coverage](../Attendance/Shift-swaps-and-coverage.md) · [Expenses · Corporate card reconciliation](../Expenses/Corporate-card-reconciliation.md) · [HR · Benefits and dependants](../HR/Benefits-and-dependants.md) · [Payroll · Annual reconciliation and employee statements](../Payroll/Annual-reconciliation-and-employee-statements.md) · [Portals · Delegated access](../Portals/Delegated-access.md) · [Portals · Employee self-service](../Portals/Employee-self-service.md)
