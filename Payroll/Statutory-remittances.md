<!-- LK ERP submodule design -->
# M16.09 · Statutory remittances

[Payroll overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Payroll officer** — Consolidate liabilities and maintain the supporting records in `remittance_payment`.
- **Review** — Finance manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Outstanding statutory liabilities. Filter by permitted organization, status and date. Drill through to `remittance` and its source evidence.

## Workflow

1. Consolidate liabilities.
2. Validate submission file.
3. Approve payment.
4. Match acknowledgement.

**Business rule** — A payment without an acknowledgement remains pending confirmation. Preserve correction batches separately.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M16.09

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Payroll officer"]) --> S0["Consolidate liabilities"]
    S0 --> S1["Validate submission file"]
    S1 --> S2["Approve payment"]
    S2 --> S3["Match acknowledgement"]
    S3 --> R(["Review outcome M16.09-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `payroll.remittance`.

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

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `remittance`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, remittance_no)`.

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
| `remittance_no` | text | Required | Remittance no |
| `scheme` | text | Required | Scheme |
| `pay_run_id` | uuid | Required | FK → [pay_run](../Payroll/Payroll-processing.md) |
| `due` | date | Required | Due |
| `liability` | decimal(20,4) | Required | Liability |

### `remittance_payment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, remittance_id, line_no)`.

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
| `remittance_id` | uuid | Required | FK → `remittance` |
| `line_no` | integer | Required | Stable sequence within parent |
| `amount` | decimal(20,4) | Required | Amount |
| `paid_on` | date | Required | Paid on |
| `bank_ref` | text | Required | Bank ref |
| `acknowledgement` | text | Optional | Acknowledgement |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Payroll · Payroll processing](../Payroll/Payroll-processing.md)
- **Used by** — No additional direct record links.
- **M16.09-A** — Run the workflow through “Match acknowledgement”. Confirm the outcome in the outstanding statutory liabilities report and inspect the actor, timestamp and source revision.
- **M16.09-B** — A payment without an acknowledgement remains pending confirmation. Preserve correction batches separately. Verify the affected records and audit trail after this case.
- **M16.09-C** — Repeat a read outside the assigned scope and attempt an unauthorized `payroll.remittance.approve`. Expect no disclosed record, no business update and a logged denial.
