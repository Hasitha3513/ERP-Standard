<!-- LK ERP submodule design -->
# M16.02 · Loans and deductions

[Payroll overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Payroll officer** — Authorize loan and maintain the supporting records in `loan_recovery`.
- **Review** — Finance manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Loan recovery and arrears. Filter by permitted organization, status and date. Drill through to `staff_loan` and its source evidence.

## Workflow

1. Authorize loan.
2. Schedule deductions.
3. Apply permitted recovery.
4. Carry unpaid portion.
5. Close.

**Business rule** — Stop at outstanding principal plus approved charges. Do not silently deduct a disputed balance from final pay.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M16.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Payroll officer"]) --> S0["Authorize loan"]
    S0 --> S1["Schedule deductions"]
    S1 --> S2["Apply permitted recovery"]
    S2 --> S3["Carry unpaid portion"]
    S3 --> S4["Close"]
    S4 --> R(["Review outcome M16.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `payroll.staff_loan`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Payroll officer, Finance manager | Only assigned records and permitted fields |
| `.create`, `.update` | Payroll officer | New or returned drafts only. System events remain append-only |
| `.submit` | Payroll officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Finance manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Payroll service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Finance manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Finance manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `staff_loan.principal`.

## Database tables and fields


### `staff_loan`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, loan_no)`.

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
| `loan_no` | text | Required | Loan no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `principal` | decimal(20,4) | Required | Principal · Restricted |
| `issued_on` | date | Required | Issued on |
| `instalments` | integer | Required | Instalments |

### `loan_recovery`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, staff_loan_id, line_no)`.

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
| `staff_loan_id` | uuid | Required | FK → `staff_loan` |
| `line_no` | integer | Required | Stable sequence within parent |
| `due` | date | Required | Due |
| `scheduled` | decimal(20,4) | Required | Scheduled |
| `recovered` | decimal(20,4) | Required | Recovered |
| `run_ref` | text | Optional | Run ref |
| `balance` | decimal(20,4) | Required | Balance |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md)
- **Used by** — No additional direct record links.
- **M16.02-A** — Run the workflow through “Close”. Confirm the outcome in the loan recovery and arrears report and inspect the actor, timestamp and source revision.
- **M16.02-B** — Stop at outstanding principal plus approved charges. Do not silently deduct a disputed balance from final pay. Verify the affected records and audit trail after this case.
- **M16.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `payroll.staff_loan.approve`. Expect no disclosed record, no business update and a logged denial.
