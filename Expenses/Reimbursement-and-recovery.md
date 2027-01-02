<!-- LK ERP submodule design -->
# M13.03 · Reimbursement and recovery

[Expenses overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Expense officer** — Review approved items and maintain the supporting records in `advance_offset`.
- **Review** — Finance manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Net reimbursements and outstanding recovery. Filter by permitted organization, status and date. Drill through to `expense_settlement` and its source evidence.

## Workflow

1. Review approved items.
2. Offset advances.
3. Pay balance or collect excess.
4. Reconcile.

**Business rule** — For 4200 accepted against 5000 advanced leave 800 recoverable until returned. Lock claim against duplicate settlement.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M13.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Expense officer"]) --> S0["Review approved items"]
    S0 --> S1["Offset advances"]
    S1 --> S2["Pay balance or collect excess"]
    S2 --> S3["Reconcile"]
    S3 --> R(["Review outcome M13.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `expenses.expense_settlement`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Expense officer, Finance manager | Only assigned records and permitted fields |
| `.create`, `.update` | Expense officer | New or returned drafts only. System events remain append-only |
| `.submit` | Expense officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Finance manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Expenses service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Finance manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Finance manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `expense_settlement`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, settlement_no)`.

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
| `settlement_no` | text | Required | Settlement no |
| `expense_claim_id` | uuid | Required | FK → [expense_claim](../Expenses/Receipts-and-mileage-claims.md) |
| `accepted` | decimal(20,4) | Required | Accepted |
| `due_on` | date | Required | Due on |

### `advance_offset`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, expense_settlement_id, line_no)`.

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
| `expense_settlement_id` | uuid | Required | FK → `expense_settlement` |
| `line_no` | integer | Required | Stable sequence within parent |
| `travel_advance_id` | uuid | Required | FK → [travel_advance](../Expenses/Travel-and-advances.md) |
| `applied` | decimal(20,4) | Required | Applied |
| `returned` | decimal(20,4) | Required | Returned |
| `payment_ref` | text | Optional | Payment ref |

## Dependencies and acceptance checks

- **References** — [Expenses · Receipts and mileage claims](../Expenses/Receipts-and-mileage-claims.md), [Expenses · Travel and advances](../Expenses/Travel-and-advances.md)
- **Used by** — No additional direct record links.
- **M13.03-A** — Run the workflow through “Reconcile”. Confirm the outcome in the net reimbursements and outstanding recovery report and inspect the actor, timestamp and source revision.
- **M13.03-B** — For 4200 accepted against 5000 advanced leave 800 recoverable until returned. Lock claim against duplicate settlement. Verify the affected records and audit trail after this case.
- **M13.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `expenses.expense_settlement.approve`. Expect no disclosed record, no business update and a logged denial.
