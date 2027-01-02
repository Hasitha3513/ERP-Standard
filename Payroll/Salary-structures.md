<!-- LK ERP submodule design -->
# M16.01 · Salary structures

[Payroll overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Payroll officer** — Define earnings and deductions and maintain the supporting records in `salary_term`.
- **Review** — Payroll manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Salary history and component eligibility. Filter by permitted organization, status and date. Drill through to `pay_component` and its source evidence.

## Workflow

1. Define earnings and deductions.
2. Assign dated values.
3. Test calculation bases.
4. Activate contract terms.

**Business rule** — For one component and contract prevent overlapping active dates. Keep benefit value separate from cash entitlement.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M16.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Payroll officer"]) --> S0["Define earnings and deductions"]
    S0 --> S1["Assign dated values"]
    S1 --> S2["Test calculation bases"]
    S2 --> S3["Activate contract terms"]
    S3 --> R(["Review outcome M16.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `payroll.pay_component`.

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

Restrict the full record to the assigned function. Require explicit field access for `salary_term.amount`.

## Database tables and fields


### `pay_component`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, component_code)`.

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
| `component_code` | text | Required | Component code |
| `name` | text | Required | Name |
| `component_type` | text | Required | Component type |
| `taxable` | boolean | Required | Taxable |
| `cash` | boolean | Required | Cash |
| `formula_ref` | text | Required | Formula ref |

### `salary_term`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pay_component_id, line_no)`.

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
| `pay_component_id` | uuid | Required | FK → `pay_component` |
| `line_no` | integer | Required | Stable sequence within parent |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |
| `amount` | decimal(20,4) | Required | Amount · Restricted |
| `currency` | text | Required | Currency |
| `basis_flags` | jsonb | Required | Basis flags |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md)
- **Used by** — [Payroll · Variable pay and arrears](../Payroll/Variable-pay-and-arrears.md), [Payroll · Payslips and disbursement](../Payroll/Payslips-and-disbursement.md), [Payroll · Payroll processing](../Payroll/Payroll-processing.md)
- **M16.01-A** — Run the workflow through “Activate contract terms”. Confirm the outcome in the salary history and component eligibility report and inspect the actor, timestamp and source revision.
- **M16.01-B** — For one component and contract prevent overlapping active dates. Keep benefit value separate from cash entitlement. Verify the affected records and audit trail after this case.
- **M16.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `payroll.pay_component.approve`. Expect no disclosed record, no business update and a logged denial.
