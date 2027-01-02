<!-- LK ERP submodule design -->
# M08.02 · Journals and reversals

[Accounts overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **GL accountant** — Import or enter lines and maintain the supporting records in `journal_line`, `journal_evidence`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — General ledger and trial balance. Filter by permitted organization, status and date. Drill through to `journal` and its source evidence.

## Workflow

1. Import or enter lines.
2. Validate account and period.
3. Approve balanced batch.
4. Post or reverse.

**Business rule** — Each line needs exactly one positive side. Sum debits and credits in book currency before committing any line.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M08.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["GL accountant"]) --> S0["Import or enter lines"]
    S0 --> S1["Validate account and period"]
    S1 --> S2["Approve balanced batch"]
    S2 --> D{"Correcting a posted batch?"}
    D -->|Yes| Y(["Post linked reversal"])
    D -->|No| N(["Post authorized journal"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `accounts.journal`.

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

Only the posting service may commit approved lines. A journal preparer cannot bypass review through imports or API calls.

## Database tables and fields


### `journal`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, journal_no)`.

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
| `journal_no` | text | Required | Journal no |
| `book` | text | Required | Book |
| `period_id` | uuid | Required | FK → [fiscal_period](../Accounts/Period-close-and-statements.md) |
| `posting_date` | date | Required | Posting date |
| `source_ref` | text | Required | Source ref |
| `currency` | text | Required | Currency |
| `fx` | decimal(20,10) | Required | Fx |
| `reverses_id` | uuid | Optional | FK → `journal` |

### `journal_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, journal_id, line_no)`.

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
| `journal_id` | uuid | Required | FK → `journal` |
| `line_no` | integer | Required | Stable sequence within parent |
| `gl_account_id` | uuid | Required | FK → [gl_account](../Accounts/Chart-of-accounts.md) |
| `cost_centre_id` | uuid | Optional | FK → [cost_centre](../Master-Data/Cost-centres.md) |
| `project_id` | uuid | Optional | FK → [project](../Projects/Estimates-and-BOQ.md) |
| `debit` | decimal(20,4) | Required | Debit |
| `credit` | decimal(20,4) | Required | Credit |
| `base_amount` | decimal(20,4) | Required | Base amount |
| `memo` | text | Required | Memo |

### `journal_evidence`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, journal_id, line_no)`.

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
| `journal_id` | uuid | Required | FK → `journal` |
| `line_no` | integer | Required | Stable sequence within parent |
| `document_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |
| `purpose` | text | Required | Purpose |

## Dependencies and acceptance checks

- **References** — [Master-Data · Cost centres](../Master-Data/Cost-centres.md), [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Accounts · Period close and statements](../Accounts/Period-close-and-statements.md), [Accounts · Chart of accounts](../Accounts/Chart-of-accounts.md), [Projects · Estimates and BOQ](../Projects/Estimates-and-BOQ.md)
- **Used by** — [Assets · Depreciation books](../Assets/Depreciation-books.md), [Assets · Impairment and disposal](../Assets/Impairment-and-disposal.md), [Budgeting · Reservations and commitments](../Budgeting/Reservations-and-commitments.md), [Accounts · Accruals and prepayments](../Accounts/Accruals-and-prepayments.md), [Manufacturing · WIP and production costing](../Manufacturing/WIP-and-production-costing.md), [Trade · Landed costs](../Trade/Landed-costs.md), [Accounts · Receivables](../Accounts/Receivables.md), [Accounts · Currency revaluation](../Accounts/Currency-revaluation.md), [Sales · Returns and credit notes](../Sales/Returns-and-credit-notes.md), [Treasury · Bank reconciliation](../Treasury/Bank-reconciliation.md)
- **M08.02-A** — Run the workflow through “Post or reverse”. Confirm the outcome in the general ledger and trial balance report and inspect the actor, timestamp and source revision.
- **M08.02-B** — Each line needs exactly one positive side. Sum debits and credits in book currency before committing any line. Verify the affected records and audit trail after this case.
- **M08.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `accounts.journal.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Accounts · Cost allocation and overheads](../Accounts/Cost-allocation-and-overheads.md) · [Accounts · Impairment and write-offs](../Accounts/Impairment-and-write-offs.md) · [Accounts · Revenue recognition schedules](../Accounts/Revenue-recognition-schedules.md)
