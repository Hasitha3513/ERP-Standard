<!-- LK ERP submodule design -->
# M16.04 · APIT

[Payroll overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Payroll tax officer** — Verify declarations and maintain the supporting records in `apit_result`.
- **Review** — Tax reviewer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Employee APIT reconciliation. Filter by permitted organization, status and date. Drill through to `apit_profile` and its source evidence.

## Workflow

1. Verify declarations.
2. Classify payment.
3. Select approved table.
4. Calculate deduction.
5. Reconcile year totals.

**Business rule** — Block missing or expired tables. Test separate regular, lump-sum and final-payment fixtures for the relevant period.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M16.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Payroll tax officer"]) --> S0["Verify declarations"]
    S0 --> S1["Classify payment"]
    S1 --> S2["Select approved table"]
    S2 --> S3["Calculate deduction"]
    S3 --> S4["Reconcile year totals"]
    S4 --> R(["Review outcome M16.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `payroll.apit_profile`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Payroll tax officer, Tax reviewer | Only assigned records and permitted fields |
| `.create`, `.update` | Payroll tax officer | New or returned drafts only. System events remain append-only |
| `.submit` | Payroll tax officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Tax reviewer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Payroll service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Tax reviewer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Tax reviewer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `apit_profile`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, profile_no)`.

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
| `profile_no` | text | Required | Profile no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `declaration_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |
| `effective_from` | date | Required | Effective from |
| `employment_category` | text | Required | Employment category |

### `apit_result`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, apit_profile_id, line_no)`.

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
| `apit_profile_id` | uuid | Required | FK → `apit_profile` |
| `line_no` | integer | Required | Stable sequence within parent |
| `pay_run_id` | uuid | Required | FK → [pay_run](../Payroll/Payroll-processing.md) |
| `table_ref` | text | Required | Table ref |
| `taxable` | decimal(20,4) | Required | Taxable |
| `prior_tax` | decimal(20,4) | Required | Prior tax |
| `deduction` | decimal(20,4) | Required | Deduction |
| `rule_revision` | integer | Required | Rule revision |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Payroll · Payroll processing](../Payroll/Payroll-processing.md)
- **Used by** — No additional direct record links.
- **M16.04-A** — Run the workflow through “Reconcile year totals”. Confirm the outcome in the employee apit reconciliation report and inspect the actor, timestamp and source revision.
- **M16.04-B** — Block missing or expired tables. Test separate regular, lump-sum and final-payment fixtures for the relevant period. Verify the affected records and audit trail after this case.
- **M16.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `payroll.apit_profile.approve`. Expect no disclosed record, no business update and a logged denial.
