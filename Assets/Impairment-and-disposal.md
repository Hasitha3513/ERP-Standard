<!-- LK ERP submodule design -->
# M12.05 · Impairment and disposal

[Assets overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Asset accountant** — Assess evidence and maintain the supporting records in `asset_adjustment`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Impairments and disposal gains. Filter by permitted organization, status and date. Drill through to `asset_event` and its source evidence.

## Workflow

1. Assess evidence.
2. Compare book value.
3. Approve write-down or disposal.
4. Post adjustments.
5. Retire if sold.

**Business rule** — A disposed asset cannot receive later depreciation. Reconcile proceeds less net carrying amount to disposal result.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M12.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Asset accountant"]) --> S0["Assess evidence"]
    S0 --> S1["Compare book value"]
    S1 --> S2["Approve write-down or disposal"]
    S2 --> S3["Post adjustments"]
    S3 --> D{"Disposal completed?"}
    D -->|Yes| Y(["Retire asset"])
    D -->|No| N(["Maintain active book"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `assets.asset_event`.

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


### `asset_event`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, event_no)`.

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
| `event_no` | text | Required | Event no |
| `asset_id` | uuid | Required | FK → [asset](../Assets/Capitalization-and-asset-register.md) |
| `kind` | text | Required | Kind |
| `event_date` | date | Required | Event date |
| `proceeds` | decimal(20,4) | Required | Proceeds |
| `carrying_value` | decimal(20,4) | Required | Carrying value |

### `asset_adjustment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, asset_event_id, line_no)`.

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
| `asset_event_id` | uuid | Required | FK → `asset_event` |
| `line_no` | integer | Required | Stable sequence within parent |
| `asset_book_id` | uuid | Required | FK → [asset_book](../Assets/Depreciation-books.md) |
| `change` | decimal(20,4) | Required | Change |
| `reason` | text | Required | Reason |
| `journal_id` | uuid | Optional | FK → [journal](../Accounts/Journals-and-reversals.md) |

## Dependencies and acceptance checks

- **References** — [Assets · Capitalization and asset register](../Assets/Capitalization-and-asset-register.md), [Assets · Depreciation books](../Assets/Depreciation-books.md), [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md)
- **Used by** — No additional direct record links.
- **M12.05-A** — Run the workflow through “Retire if sold”. Confirm the outcome in the impairments and disposal gains report and inspect the actor, timestamp and source revision.
- **M12.05-B** — A disposed asset cannot receive later depreciation. Reconcile proceeds less net carrying amount to disposal result. Verify the affected records and audit trail after this case.
- **M12.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `assets.asset_event.approve`. Expect no disclosed record, no business update and a logged denial.
