<!-- LK ERP submodule design -->
# M13.01 · Travel and advances

[Expenses overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Employee** — Submit itinerary and maintain the supporting records in `travel_advance`.
- **Review** — Line manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Open trips and advances. Filter by permitted organization, status and date. Drill through to `travel_request` and its source evidence.

## Workflow

1. Submit itinerary.
2. Confirm budget.
3. Approve travel.
4. Issue advance.
5. Track settlement.

**Business rule** — Do not issue against cancelled travel. An unreturned advance remains recoverable after trip cancellation.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M13.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Employee"]) --> S0["Submit itinerary"]
    S0 --> S1["Confirm budget"]
    S1 --> S2["Approve travel"]
    S2 --> S3["Issue advance"]
    S3 --> S4["Track settlement"]
    S4 --> R(["Review outcome M13.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `expenses.travel_request`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Employee, Line manager | Only assigned records and permitted fields |
| `.create`, `.update` | Employee | New or returned drafts only. System events remain append-only |
| `.submit` | Employee | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Line manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Expenses service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Line manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Line manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

An employee can create and withdraw their own pending itinerary. A manager can inspect only direct reports in the delegated scope.

## Database tables and fields


### `travel_request`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, request_no)`.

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
| `request_no` | text | Required | Request no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `destination` | text | Required | Destination |
| `purpose` | text | Required | Purpose |
| `starts` | date | Required | Starts |
| `ends` | date | Required | Ends |
| `estimated` | decimal(20,4) | Required | Estimated |

### `travel_advance`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, travel_request_id, line_no)`.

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
| `travel_request_id` | uuid | Required | FK → `travel_request` |
| `line_no` | integer | Required | Stable sequence within parent |
| `issued_on` | date | Required | Issued on |
| `amount` | decimal(20,4) | Required | Amount |
| `currency` | text | Required | Currency |
| `payment_ref` | text | Required | Payment ref |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md)
- **Used by** — [Expenses · Receipts and mileage claims](../Expenses/Receipts-and-mileage-claims.md), [Expenses · Reimbursement and recovery](../Expenses/Reimbursement-and-recovery.md)
- **M13.01-A** — Run the workflow through “Track settlement”. Confirm the outcome in the open trips and advances report and inspect the actor, timestamp and source revision.
- **M13.01-B** — Do not issue against cancelled travel. An unreturned advance remains recoverable after trip cancellation. Verify the affected records and audit trail after this case.
- **M13.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `expenses.travel_request.approve`. Expect no disclosed record, no business update and a logged denial.
