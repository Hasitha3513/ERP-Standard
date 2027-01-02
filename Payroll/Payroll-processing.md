<!-- LK ERP submodule design -->
# M16.06 · Payroll processing

[Payroll overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Payroll processor** — Freeze inputs and maintain the supporting records in `pay_result`, `pay_input`.
- **Review** — Payroll manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Payroll register and variance to prior period. Filter by permitted organization, status and date. Drill through to `pay_run` and its source evidence.

## Workflow

1. Freeze inputs.
2. Calculate employee results.
3. Inspect outliers.
4. Approve totals.
5. Post accrual.

**Business rule** — A duplicate employment result in a run is invalid. Hold negative net and changed bank details for independent review.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M16.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Payroll processor"]) --> S0["Freeze inputs"]
    S0 --> S1["Calculate employee results"]
    S1 --> S2["Inspect outliers"]
    S2 --> S3["Approve totals"]
    S3 --> S4["Post accrual"]
    S4 --> R(["Review outcome M16.06-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `payroll.pay_run`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Payroll processor, Payroll manager | Only assigned records and permitted fields |
| `.create`, `.update` | Payroll processor | New or returned drafts only. System events remain append-only |
| `.submit` | Payroll processor | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Payroll manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Payroll service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Payroll manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Payroll manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `pay_result.cash_earnings`, `pay_result.deductions`, `pay_result.employer_cost`, `pay_result.net`, `pay_input.rate`, `pay_input.amount`.

Restrict access to assigned pay groups. Finance receives aggregate journal totals. Payment release is an independent Treasury action.

## Database tables and fields


### `pay_run`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, run_no, revision)`.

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
| `run_no` | text | Required | Run no |
| `pay_group` | text | Required | Pay group |
| `period_from` | date | Required | Period from |
| `period_to` | date | Required | Period to |
| `revision` | integer | Required | Revision |
| `input_hash` | text | Required | Input hash |
| `currency` | text | Required | Currency |

### `pay_result`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pay_run_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, pay_run_id, employment_id`.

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
| `pay_run_id` | uuid | Required | FK → `pay_run` |
| `line_no` | integer | Required | Stable sequence within parent |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `cash_earnings` | decimal(20,4) | Required | Cash earnings · Restricted |
| `deductions` | decimal(20,4) | Required | Deductions · Restricted |
| `employer_cost` | decimal(20,4) | Required | Employer cost · Restricted |
| `net` | decimal(20,4) | Required | Net · Restricted |

### `pay_input`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pay_run_id, line_no)`.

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
| `pay_run_id` | uuid | Required | FK → `pay_run` |
| `line_no` | integer | Required | Stable sequence within parent |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `pay_component_id` | uuid | Required | FK → [pay_component](../Payroll/Salary-structures.md) |
| `source_ref` | text | Required | Source ref |
| `units` | decimal(20,6) | Required | Units |
| `rate` | decimal(20,4) | Required | Rate · Restricted |
| `amount` | decimal(20,4) | Required | Amount · Restricted |
| `rule_ref` | text | Required | Rule ref |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Payroll · Salary structures](../Payroll/Salary-structures.md)
- **Used by** — [Payroll · APIT](../Payroll/APIT.md), [Payroll · EPF and ETF](../Payroll/EPF-and-ETF.md), [Payroll · Payslips and disbursement](../Payroll/Payslips-and-disbursement.md), [Payroll · Statutory remittances](../Payroll/Statutory-remittances.md)
- **M16.06-A** — Run the workflow through “Post accrual”. Confirm the outcome in the payroll register and variance to prior period report and inspect the actor, timestamp and source revision.
- **M16.06-B** — A duplicate employment result in a run is invalid. Hold negative net and changed bank details for independent review. Verify the affected records and audit trail after this case.
- **M16.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `payroll.pay_run.approve`. Expect no disclosed record, no business update and a logged denial.

## Handoff control

Reconcile regular runs, reversals and off-cycle corrections by employee and reporting period. A replacement run must not duplicate the original in annual totals.

See [M16.10 · Annual reconciliation and employee statements](../Payroll/Annual-reconciliation-and-employee-statements.md).
