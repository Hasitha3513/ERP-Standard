<!-- LK ERP submodule design -->
# M08.01 · Chart of accounts

[Accounts overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **GL accountant** — Design account hierarchy and maintain the supporting records in `account_mapping`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Chart hierarchy and unmapped events. Filter by permitted organization, status and date. Drill through to `gl_account` and its source evidence.

## Workflow

1. Design account hierarchy.
2. Assign posting profiles.
3. Simulate sample journals.
4. Activate.

**Business rule** — Prevent cycles and posting to summary accounts. Restrict control accounts to approved source modules.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M08.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["GL accountant"]) --> S0["Design account hierarchy"]
    S0 --> S1["Assign posting profiles"]
    S1 --> S2["Simulate sample journals"]
    S2 --> S3["Activate"]
    S3 --> R(["Review outcome M08.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `accounts.gl_account`.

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


### `gl_account`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, account_code)`.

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
| `account_code` | text | Required | Account code |
| `title` | text | Required | Title |
| `account_type` | text | Required | Account type |
| `normal_side` | text | Required | Normal side |
| `parent_id` | uuid | Optional | FK → `gl_account` |
| `control` | boolean | Required | Control |

### `account_mapping`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, gl_account_id, line_no)`.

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
| `gl_account_id` | uuid | Required | FK → `gl_account` |
| `line_no` | integer | Required | Stable sequence within parent |
| `event_code` | text | Required | Event code |
| `dimension_filter` | jsonb | Required | Dimension filter |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — [Treasury · Bank accounts and beneficiaries](../Treasury/Bank-accounts-and-beneficiaries.md), [Budgeting · Budget scenarios](../Budgeting/Budget-scenarios.md), [Treasury · Cashbooks and petty cash](../Treasury/Cashbooks-and-petty-cash.md), [Accounts · Accruals and prepayments](../Accounts/Accruals-and-prepayments.md), [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md)
- **M08.01-A** — Run the workflow through “Activate”. Confirm the outcome in the chart hierarchy and unmapped events report and inspect the actor, timestamp and source revision.
- **M08.01-B** — Prevent cycles and posting to summary accounts. Restrict control accounts to approved source modules. Verify the affected records and audit trail after this case.
- **M08.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `accounts.gl_account.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Accounts · Cost allocation and overheads](../Accounts/Cost-allocation-and-overheads.md)
