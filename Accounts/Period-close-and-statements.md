<!-- LK ERP submodule design -->
# M08.08 · Period close and statements

[Accounts overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **GL accountant** — Reconcile subledgers and maintain the supporting records in `close_check`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Financial position, profit and loss, cash flows, equity changes and notes. Filter by permitted organization, status and date. Drill through to `fiscal_period` and its source evidence.

## Workflow

1. Reconcile subledgers.
2. Review exceptions.
3. Produce financial statements.
4. Lock period.
5. Archive report versions.

**Business rule** — Block lock with unresolved mandatory checks. Reopening requires independent reasoned approval and a new close version.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M08.08

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["GL accountant"]) --> S0["Reconcile subledgers"]
    S0 --> S1["Review exceptions"]
    S1 --> S2["Produce financial statements"]
    S2 --> S3["Lock period"]
    S3 --> S4["Archive report versions"]
    S4 --> R(["Review outcome M08.08-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `accounts.fiscal_period`.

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


### `fiscal_period`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, period_code)`.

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
| `period_code` | text | Required | Period code |
| `book` | text | Required | Book |
| `start_date` | date | Required | Start date |
| `end_date` | date | Required | End date |
| `locked_at` | timestamptz | Optional | Locked at |

### `close_check`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, fiscal_period_id, line_no)`.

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
| `fiscal_period_id` | uuid | Required | FK → `fiscal_period` |
| `line_no` | integer | Required | Stable sequence within parent |
| `control_name` | text | Required | Control name |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `variance` | decimal(20,4) | Required | Variance |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `signed_at` | timestamptz | Optional | Signed at |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — [Assets · Depreciation books](../Assets/Depreciation-books.md), [Budgeting · Budget scenarios](../Budgeting/Budget-scenarios.md), [Accounts · Accruals and prepayments](../Accounts/Accruals-and-prepayments.md), [Manufacturing · WIP and production costing](../Manufacturing/WIP-and-production-costing.md), [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md), [Accounts · Currency revaluation](../Accounts/Currency-revaluation.md)
- **M08.08-A** — Run the workflow through “Archive report versions”. Confirm the outcome in the financial position, profit and loss, cash flows, equity changes and notes report and inspect the actor, timestamp and source revision.
- **M08.08-B** — Block lock with unresolved mandatory checks. Reopening requires independent reasoned approval and a new close version. Verify the affected records and audit trail after this case.
- **M08.08-C** — Repeat a read outside the assigned scope and attempt an unauthorized `accounts.fiscal_period.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Accounts · Cost allocation and overheads](../Accounts/Cost-allocation-and-overheads.md)
