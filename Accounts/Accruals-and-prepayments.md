<!-- LK ERP submodule design -->
# M08.05 · Accruals and prepayments

[Accounts overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **GL accountant** — Classify expense and maintain the supporting records in `deferral_slice`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Unreleased accruals and prepaid balances. Filter by permitted organization, status and date. Drill through to `deferral` and its source evidence.

## Workflow

1. Classify expense.
2. Build period schedule.
3. Approve releases.
4. Post each period.

**Business rule** — Allocate rounding residue to the final slice. Sum of releases cannot exceed approved amount.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M08.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["GL accountant"]) --> S0["Classify expense"]
    S0 --> S1["Build period schedule"]
    S1 --> S2["Approve releases"]
    S2 --> S3["Post each period"]
    S3 --> R(["Review outcome M08.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `accounts.deferral`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | GL accountant, Controller | Only assigned records and permitted fields |
| `.create`, `.update` | GL accountant | New or returned drafts only. System events remain append-only |
| `.submit` | GL accountant | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Accounts service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `deferral`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, schedule_no)`.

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
| `schedule_no` | text | Required | Schedule no |
| `source_ref` | text | Required | Source ref |
| `total` | decimal(20,4) | Required | Total |
| `start_date` | date | Required | Start date |
| `end_date` | date | Required | End date |
| `expense_id` | uuid | Required | FK → [gl_account](../Accounts/Chart-of-accounts.md) |
| `offset_id` | uuid | Required | FK → [gl_account](../Accounts/Chart-of-accounts.md) |

### `deferral_slice`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, deferral_id, line_no)`.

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
| `deferral_id` | uuid | Required | FK → `deferral` |
| `line_no` | integer | Required | Stable sequence within parent |
| `period_id` | uuid | Required | FK → [fiscal_period](../Accounts/Period-close-and-statements.md) |
| `amount` | decimal(20,4) | Required | Amount |
| `journal_id` | uuid | Optional | FK → [journal](../Accounts/Journals-and-reversals.md) |

## Dependencies and acceptance checks

- **References** — [Accounts · Period close and statements](../Accounts/Period-close-and-statements.md), [Accounts · Chart of accounts](../Accounts/Chart-of-accounts.md), [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md)
- **Used by** — No additional direct record links.
- **M08.05-A** — Run the workflow through “Post each period”. Confirm the outcome in the unreleased accruals and prepaid balances report and inspect the actor, timestamp and source revision.
- **M08.05-B** — Allocate rounding residue to the final slice. Sum of releases cannot exceed approved amount. Verify the affected records and audit trail after this case.
- **M08.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `accounts.deferral.approve`. Expect no disclosed record, no business update and a logged denial.
