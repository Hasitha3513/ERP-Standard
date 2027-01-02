<!-- LK ERP submodule design -->
# M13.02 · Receipts and mileage claims

[Expenses overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Employee** — Attach evidence and maintain the supporting records in `expense_item`.
- **Review** — Line manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Policy exceptions and employee spend. Filter by permitted organization, status and date. Drill through to `expense_claim` and its source evidence.

## Workflow

1. Attach evidence.
2. Enter mileage or actual cost.
3. Validate policy limits.
4. Submit for review.

**Business rule** — Prevent duplicate receipts across claims. Mileage requires dated rate and positive distance.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M13.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Employee"]) --> S0["Attach evidence"]
    S0 --> S1["Enter mileage or actual cost"]
    S1 --> S2["Validate policy limits"]
    S2 --> S3["Submit for review"]
    S3 --> R(["Review outcome M13.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `expenses.expense_claim`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Employee, Line manager | Only assigned records and permitted fields |
| `.create`, `.update` | Employee | New or returned drafts only. System events remain append-only |
| `.submit` | Employee | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Line manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Expenses service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Line manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Line manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

Claimants access only their own expenses. Finance reviewers may inspect receipt evidence after manager approval.

## Database tables and fields


### `expense_claim`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, claim_no)`.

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
| `claim_no` | text | Required | Claim no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `travel_request_id` | uuid | Optional | FK → [travel_request](../Expenses/Travel-and-advances.md) |
| `project_id` | uuid | Optional | FK → [project](../Projects/Estimates-and-BOQ.md) |
| `currency` | text | Required | Currency |

### `expense_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, expense_claim_id, line_no)`.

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
| `expense_claim_id` | uuid | Required | FK → `expense_claim` |
| `line_no` | integer | Required | Stable sequence within parent |
| `category` | text | Required | Category |
| `incurred` | date | Required | Incurred |
| `receipt_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `distance` | decimal(20,6) | Optional | Distance |
| `rate` | decimal(20,10) | Optional | Rate |
| `amount` | decimal(20,4) | Required | Amount |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Projects · Estimates and BOQ](../Projects/Estimates-and-BOQ.md), [Expenses · Travel and advances](../Expenses/Travel-and-advances.md)
- **Used by** — [Expenses · Reimbursement and recovery](../Expenses/Reimbursement-and-recovery.md)
- **M13.02-A** — Run the workflow through “Submit for review”. Confirm the outcome in the policy exceptions and employee spend report and inspect the actor, timestamp and source revision.
- **M13.02-B** — Prevent duplicate receipts across claims. Mileage requires dated rate and positive distance. Verify the affected records and audit trail after this case.
- **M13.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `expenses.expense_claim.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Expenses · Corporate card reconciliation](../Expenses/Corporate-card-reconciliation.md)
