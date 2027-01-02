<!-- LK ERP submodule design -->
# M12.02 · Depreciation books

[Assets overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Asset accountant** — Set book policy and maintain the supporting records in `depreciation`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Book value and depreciation schedule. Filter by permitted organization, status and date. Drill through to `asset_book` and its source evidence.

## Workflow

1. Set book policy.
2. Calculate eligible months.
3. Review charges.
4. Post period.

**Business rule** — Only one active charge per book and period. Do not depreciate below the approved residual floor.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M12.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Asset accountant"]) --> S0["Set book policy"]
    S0 --> S1["Calculate eligible months"]
    S1 --> S2["Review charges"]
    S2 --> S3["Post period"]
    S3 --> R(["Review outcome M12.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `assets.asset_book`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Asset accountant, Controller | Only assigned records and permitted fields |
| `.create`, `.update` | Asset accountant | New or returned drafts only. System events remain append-only |
| `.submit` | Asset accountant | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Assets service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `asset_book`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, book_ref)`.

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
| `book_ref` | text | Required | Book ref |
| `asset_id` | uuid | Required | FK → [asset](../Assets/Capitalization-and-asset-register.md) |
| `method` | text | Required | Method |
| `life_months` | integer | Required | Life months |
| `residual` | decimal(20,4) | Required | Residual |
| `basis` | decimal(20,4) | Required | Basis |

### `depreciation`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, asset_book_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, asset_book_id, period_id`.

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
| `asset_book_id` | uuid | Required | FK → `asset_book` |
| `line_no` | integer | Required | Stable sequence within parent |
| `period_id` | uuid | Required | FK → [fiscal_period](../Accounts/Period-close-and-statements.md) |
| `charge` | decimal(20,4) | Required | Charge |
| `accumulated` | decimal(20,4) | Required | Accumulated |
| `journal_id` | uuid | Optional | FK → [journal](../Accounts/Journals-and-reversals.md) |

## Dependencies and acceptance checks

- **References** — [Assets · Capitalization and asset register](../Assets/Capitalization-and-asset-register.md), [Accounts · Period close and statements](../Accounts/Period-close-and-statements.md), [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md)
- **Used by** — [Assets · Impairment and disposal](../Assets/Impairment-and-disposal.md)
- **M12.02-A** — Run the workflow through “Post period”. Confirm the outcome in the book value and depreciation schedule report and inspect the actor, timestamp and source revision.
- **M12.02-B** — Only one active charge per book and period. Do not depreciate below the approved residual floor. Verify the affected records and audit trail after this case.
- **M12.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `assets.asset_book.approve`. Expect no disclosed record, no business update and a logged denial.
