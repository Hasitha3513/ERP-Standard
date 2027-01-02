<!-- LK ERP submodule design -->
# M10.06 · Loans and financing

[Treasury overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Treasury analyst** — Register drawdown and maintain the supporting records in `instalment`.
- **Review** — Treasurer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Debt maturity and finance charges. Filter by permitted organization, status and date. Drill through to `loan` and its source evidence.

## Workflow

1. Register drawdown.
2. Generate debt schedule.
3. Approve repayments.
4. Reconcile outstanding principal.

**Business rule** — Principal slices equal funded capital after amendments. Separate fees from principal reductions.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M10.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Treasury analyst"]) --> S0["Register drawdown"]
    S0 --> S1["Generate debt schedule"]
    S1 --> S2["Approve repayments"]
    S2 --> S3["Reconcile outstanding principal"]
    S3 --> R(["Review outcome M10.06-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `treasury.loan`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Treasury analyst, Treasurer | Only assigned records and permitted fields |
| `.create`, `.update` | Treasury analyst | New or returned drafts only. System events remain append-only |
| `.submit` | Treasury analyst | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Treasurer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Treasury service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Treasurer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Treasurer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `loan`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, facility_no)`.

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
| `facility_no` | text | Required | Facility no |
| `lender_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `principal` | decimal(20,4) | Required | Principal |
| `currency` | text | Required | Currency |
| `maturity` | date | Required | Maturity |

### `instalment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, loan_id, line_no)`.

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
| `loan_id` | uuid | Required | FK → `loan` |
| `line_no` | integer | Required | Stable sequence within parent |
| `due` | date | Required | Due |
| `principal_due` | decimal(20,4) | Required | Principal due |
| `interest` | decimal(20,4) | Required | Interest |
| `fees` | decimal(20,4) | Required | Fees |
| `settled` | decimal(20,4) | Required | Settled |

## Dependencies and acceptance checks

- **References** — [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md)
- **Used by** — No additional direct record links.
- **M10.06-A** — Run the workflow through “Reconcile outstanding principal”. Confirm the outcome in the debt maturity and finance charges report and inspect the actor, timestamp and source revision.
- **M10.06-B** — Principal slices equal funded capital after amendments. Separate fees from principal reductions. Verify the affected records and audit trail after this case.
- **M10.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `treasury.loan.approve`. Expect no disclosed record, no business update and a logged denial.
