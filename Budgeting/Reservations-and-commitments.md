<!-- LK ERP submodule design -->
# M11.02 · Reservations and commitments

[Budgeting overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Budget officer** — Check headroom and maintain the supporting records in `commitment_event`.
- **Review** — Budget holder handles exceptions and controlled decisions within the assigned scope.
- **Report** — Available budget and outstanding commitments. Filter by permitted organization, status and date. Drill through to `commitment` and its source evidence.

## Workflow

1. Check headroom.
2. Reserve order.
3. Consume on invoice.
4. Release unused balance.

**Business rule** — Lock the budget line before comparing ceiling less actuals and live commitments. Reject overspend under a hard limit.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M11.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Budget officer"]) --> S0["Check headroom"]
    S0 --> S1["Reserve order"]
    S1 --> S2["Consume on invoice"]
    S2 --> S3["Release unused balance"]
    S3 --> R(["Review outcome M11.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `budgeting.commitment`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Budget officer, Budget holder | Only assigned records and permitted fields |
| `.create`, `.update` | Budget officer | New or returned drafts only. System events remain append-only |
| `.submit` | Budget officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Budget holder | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Budgeting service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Budget holder | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Budget holder | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `commitment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, commitment_no)`.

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
| `commitment_no` | text | Required | Commitment no |
| `budget_line_id` | uuid | Required | FK → [budget_line](../Budgeting/Budget-scenarios.md) |
| `source_ref` | text | Required | Source ref |
| `reserved` | decimal(20,4) | Required | Reserved |
| `expires` | date | Optional | Expires |

### `commitment_event`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, commitment_id, line_no)`.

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
| `commitment_id` | uuid | Required | FK → `commitment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `kind` | text | Required | Kind |
| `event_date` | date | Required | Event date |
| `amount` | decimal(20,4) | Required | Amount |
| `journal_id` | uuid | Optional | FK → [journal](../Accounts/Journals-and-reversals.md) |

## Dependencies and acceptance checks

- **References** — [Budgeting · Budget scenarios](../Budgeting/Budget-scenarios.md), [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md)
- **Used by** — No additional direct record links.
- **M11.02-A** — Run the workflow through “Release unused balance”. Confirm the outcome in the available budget and outstanding commitments report and inspect the actor, timestamp and source revision.
- **M11.02-B** — Lock the budget line before comparing ceiling less actuals and live commitments. Reject overspend under a hard limit. Verify the affected records and audit trail after this case.
- **M11.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `budgeting.commitment.approve`. Expect no disclosed record, no business update and a logged denial.
