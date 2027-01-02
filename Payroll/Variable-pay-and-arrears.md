<!-- LK ERP submodule design -->
# M16.03 · Variable pay and arrears

[Payroll overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Payroll officer** — Load commissions and overtime and maintain the supporting records in `pay_delta`.
- **Review** — Payroll manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Back pay and variable earnings. Filter by permitted organization, status and date. Drill through to `pay_adjustment` and its source evidence.

## Workflow

1. Load commissions and overtime.
2. Compare frozen history.
3. Compute delta.
4. Authorize off-cycle or next run.

**Business rule** — A retroactive increase pays the difference exactly once. Never edit the original payslip.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M16.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Payroll officer"]) --> S0["Load commissions and overtime"]
    S0 --> S1["Compare frozen history"]
    S1 --> S2["Compute delta"]
    S2 --> D{"Separate run approved?"}
    D -->|Yes| Y(["Use off-cycle run"])
    D -->|No| N(["Queue next authorized run"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `payroll.pay_adjustment`.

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

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `pay_adjustment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, adjustment_no)`.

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
| `adjustment_no` | text | Required | Adjustment no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `pay_component_id` | uuid | Required | FK → [pay_component](../Payroll/Salary-structures.md) |
| `source_ref` | text | Required | Source ref |
| `reason` | text | Required | Reason |
| `effective_on` | date | Required | Effective on |

### `pay_delta`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pay_adjustment_id, line_no)`.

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
| `pay_adjustment_id` | uuid | Required | FK → `pay_adjustment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `original_period` | text | Required | Original period |
| `previous` | decimal(20,4) | Required | Previous |
| `corrected` | decimal(20,4) | Required | Corrected |
| `difference` | decimal(20,4) | Required | Difference |
| `target_period` | text | Required | Target period |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Payroll · Salary structures](../Payroll/Salary-structures.md)
- **Used by** — No additional direct record links.
- **M16.03-A** — Run the workflow through “Authorize off-cycle or next run”. Confirm the outcome in the back pay and variable earnings report and inspect the actor, timestamp and source revision.
- **M16.03-B** — A retroactive increase pays the difference exactly once. Never edit the original payslip. Verify the affected records and audit trail after this case.
- **M16.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `payroll.pay_adjustment.approve`. Expect no disclosed record, no business update and a logged denial.
