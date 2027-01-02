<!-- LK ERP submodule design -->
# M08.06 · Currency revaluation

[Accounts overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **GL accountant** — Freeze open foreign balances and maintain the supporting records in `revaluation_item`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Unrealized FX by account. Filter by permitted organization, status and date. Drill through to `revaluation` and its source evidence.

## Workflow

1. Freeze open foreign balances.
2. Apply closing quote.
3. Review gains and losses.
4. Post adjustment.

**Business rule** — Exclude settled amounts. Repeating a run requires reversal or a documented incremental adjustment.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M08.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["GL accountant"]) --> S0["Freeze open foreign balances"]
    S0 --> S1["Apply closing quote"]
    S1 --> S2["Review gains and losses"]
    S2 --> S3["Post adjustment"]
    S3 --> R(["Review outcome M08.06-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `accounts.revaluation`.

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


### `revaluation`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, run_no)`.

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
| `run_no` | text | Required | Run no |
| `fiscal_period_id` | uuid | Required | FK → [fiscal_period](../Accounts/Period-close-and-statements.md) |
| `currency` | text | Required | Currency |
| `fx_quote_id` | uuid | Required | FK → [fx_quote](../Master-Data/Exchange-rates.md) |
| `valuation_date` | date | Required | Valuation date |

### `revaluation_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, revaluation_id, line_no)`.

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
| `revaluation_id` | uuid | Required | FK → `revaluation` |
| `line_no` | integer | Required | Stable sequence within parent |
| `source_ref` | text | Required | Source ref |
| `carrying` | decimal(20,4) | Required | Carrying |
| `translated` | decimal(20,4) | Required | Translated |
| `difference` | decimal(20,4) | Required | Difference |
| `journal_id` | uuid | Optional | FK → [journal](../Accounts/Journals-and-reversals.md) |

## Dependencies and acceptance checks

- **References** — [Accounts · Period close and statements](../Accounts/Period-close-and-statements.md), [Master-Data · Exchange rates](../Master-Data/Exchange-rates.md), [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md)
- **Used by** — No additional direct record links.
- **M08.06-A** — Run the workflow through “Post adjustment”. Confirm the outcome in the unrealized fx by account report and inspect the actor, timestamp and source revision.
- **M08.06-B** — Exclude settled amounts. Repeating a run requires reversal or a documented incremental adjustment. Verify the affected records and audit trail after this case.
- **M08.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `accounts.revaluation.approve`. Expect no disclosed record, no business update and a logged denial.
