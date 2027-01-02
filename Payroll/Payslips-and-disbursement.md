<!-- LK ERP submodule design -->
# M16.07 · Payslips and disbursement

[Payroll overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Payroll officer** — Generate private payslips and maintain the supporting records in `pay_advice`, `payslip_line`.
- **Review** — Payment releaser handles exceptions and controlled decisions within the assigned scope.
- **Report** — Paid wages and failed disbursements. Filter by permitted organization, status and date. Drill through to `pay_distribution` and its source evidence.

## Workflow

1. Generate private payslips.
2. Match batch total.
3. Authorize release.
4. Confirm settlements.
5. Reissue failed lines.

**Business rule** — Restrict employee downloads to their own released advice. Prevent a second payment on a successful line.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M16.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Payroll officer"]) --> S0["Generate private payslips"]
    S0 --> S1["Match batch total"]
    S1 --> S2["Authorize release"]
    S2 --> S3["Confirm settlements"]
    S3 --> S4["Reissue failed lines"]
    S4 --> R(["Review outcome M16.07-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `payroll.pay_distribution`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Payroll officer, Payment releaser | Only assigned records and permitted fields |
| `.create`, `.update` | Payroll officer | New or returned drafts only. System events remain append-only |
| `.submit` | Payroll officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Payment releaser | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Payroll service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Payment releaser | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Payment releaser | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `pay_advice.bank_ref`, `payslip_line.amount`.

Employees may download only their own released payslip using a fresh, scoped link. Bank instructions stay hidden.

## Database tables and fields


### `pay_distribution`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, distribution_no)`.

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
| `distribution_no` | text | Required | Distribution no |
| `pay_run_id` | uuid | Required | FK → [pay_run](../Payroll/Payroll-processing.md) |
| `payment_batch_id` | uuid | Optional | FK → [payment_batch](../Treasury/Payment-batches.md) |
| `scheduled_on` | date | Required | Scheduled on |

### `pay_advice`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pay_distribution_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, pay_distribution_id, pay_result_id`.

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
| `pay_distribution_id` | uuid | Required | FK → `pay_distribution` |
| `line_no` | integer | Required | Stable sequence within parent |
| `pay_result_id` | uuid | Required | FK → [pay_result](../Payroll/Payroll-processing.md) |
| `file_revision_id` | uuid | Required | FK → [file_revision](../Documents/Attachments-and-versions.md) |
| `bank_ref` | text | Optional | Bank ref · Restricted |
| `outcome` | text | Required | Outcome |
| `paid_at` | timestamptz | Optional | Paid at |

### `payslip_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pay_distribution_id, line_no)`.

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
| `pay_distribution_id` | uuid | Required | FK → `pay_distribution` |
| `line_no` | integer | Required | Stable sequence within parent |
| `pay_result_id` | uuid | Required | FK → [pay_result](../Payroll/Payroll-processing.md) |
| `pay_component_id` | uuid | Required | FK → [pay_component](../Payroll/Salary-structures.md) |
| `units` | decimal(20,6) | Required | Units |
| `amount` | decimal(20,4) | Required | Amount · Restricted |
| `category` | text | Required | Category |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Payroll · Salary structures](../Payroll/Salary-structures.md), [Payroll · Payroll processing](../Payroll/Payroll-processing.md), [Treasury · Payment batches](../Treasury/Payment-batches.md)
- **Used by** — No additional direct record links.
- **M16.07-A** — Run the workflow through “Reissue failed lines”. Confirm the outcome in the paid wages and failed disbursements report and inspect the actor, timestamp and source revision.
- **M16.07-B** — Restrict employee downloads to their own released advice. Prevent a second payment on a successful line. Verify the affected records and audit trail after this case.
- **M16.07-C** — Repeat a read outside the assigned scope and attempt an unauthorized `payroll.pay_distribution.approve`. Expect no disclosed record, no business update and a logged denial.
