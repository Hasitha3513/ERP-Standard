<!-- LK ERP submodule design -->
# M10.05 · Bank reconciliation

[Treasury overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Reconciliation officer** — Import statement and maintain the supporting records in `statement_line`, `bank_match`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Outstanding deposits and unmatched withdrawals. Filter by permitted organization, status and date. Drill through to `statement` and its source evidence.

## Workflow

1. Import statement.
2. Verify totals.
3. Suggest matches.
4. Resolve exceptions.
5. Sign reconciliation.

**Business rule** — Opening plus signed movements must equal closing. Split matches cannot exceed either remaining side.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M10.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Reconciliation officer"]) --> S0["Import statement"]
    S0 --> S1["Verify totals"]
    S1 --> S2["Suggest matches"]
    S2 --> S3["Resolve exceptions"]
    S3 --> S4["Sign reconciliation"]
    S4 --> R(["Review outcome M10.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `treasury.statement`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Reconciliation officer, Controller | Only assigned records and permitted fields |
| `.create`, `.update` | Reconciliation officer | New or returned drafts only. System events remain append-only |
| `.submit` | Reconciliation officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Treasury service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `statement`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, statement_no)`.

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
| `statement_no` | text | Required | Statement no |
| `bank_account_id` | uuid | Required | FK → [bank_account](../Treasury/Bank-accounts-and-beneficiaries.md) |
| `opening` | decimal(20,4) | Required | Opening |
| `closing` | decimal(20,4) | Required | Closing |
| `as_of` | date | Required | As of |

### `statement_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, statement_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, statement_id, bank_ref`.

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
| `statement_id` | uuid | Required | FK → `statement` |
| `line_no` | integer | Required | Stable sequence within parent |
| `bank_ref` | text | Required | Bank ref |
| `value_date` | date | Required | Value date |
| `signed_amount` | decimal(20,4) | Required | Signed amount |
| `match_ref` | text | Optional | Match ref |
| `matched` | decimal(20,4) | Required | Matched |

### `bank_match`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, statement_id, line_no)`.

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
| `statement_id` | uuid | Required | FK → `statement` |
| `line_no` | integer | Required | Stable sequence within parent |
| `statement_line_id` | uuid | Required | FK → `statement_line` |
| `journal_line_id` | uuid | Required | FK → [journal_line](../Accounts/Journals-and-reversals.md) |
| `amount` | decimal(20,4) | Required | Amount |
| `matched_at` | timestamptz | Required | Matched at |

## Dependencies and acceptance checks

- **References** — [Treasury · Bank accounts and beneficiaries](../Treasury/Bank-accounts-and-beneficiaries.md), [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md)
- **Used by** — No additional direct record links.
- **M10.05-A** — Run the workflow through “Sign reconciliation”. Confirm the outcome in the outstanding deposits and unmatched withdrawals report and inspect the actor, timestamp and source revision.
- **M10.05-B** — Opening plus signed movements must equal closing. Split matches cannot exceed either remaining side. Verify the affected records and audit trail after this case.
- **M10.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `treasury.statement.approve`. Expect no disclosed record, no business update and a logged denial.
