<!-- LK ERP submodule design -->
# M21.01 · Purchase requisitions

[Procurement overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Requester** — Identify need and maintain the supporting records in `request_item`.
- **Review** — Budget holder handles exceptions and controlled decisions within the assigned scope.
- **Report** — Pending demand and estimated spend. Filter by permitted organization, status and date. Drill through to `requisition` and its source evidence.

## Workflow

1. Identify need.
2. Check available stock.
3. Validate budget.
4. Submit requisition.
5. Release for sourcing.

**Business rule** — Reject zero quantity and prevent conversion of the same remaining request twice.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M21.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Requester"]) --> S0["Identify need"]
    S0 --> S1["Check available stock"]
    S1 --> S2["Validate budget"]
    S2 --> S3["Submit requisition"]
    S3 --> S4["Release for sourcing"]
    S4 --> R(["Review outcome M21.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `procurement.requisition`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Requester, Budget holder | Only assigned records and permitted fields |
| `.create`, `.update` | Requester | New or returned drafts only. System events remain append-only |
| `.submit` | Requester | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Budget holder | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Procurement service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Budget holder | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Budget holder | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `requisition`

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
| `requester_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `cost_centre_id` | uuid | Required | FK → [cost_centre](../Master-Data/Cost-centres.md) |
| `required_by` | date | Required | Required by |
| `justification` | text | Required | Justification |

### `request_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, requisition_id, line_no)`.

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
| `requisition_id` | uuid | Required | FK → `requisition` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Optional | FK → [variant](../Master-Data/Products-and-variants.md) |
| `description` | text | Required | Description |
| `quantity` | decimal(20,6) | Required | Quantity |
| `estimate` | decimal(20,4) | Required | Estimate |
| `budget_line_id` | uuid | Optional | FK → [budget_line](../Budgeting/Budget-scenarios.md) |

## Dependencies and acceptance checks

- **References** — [Budgeting · Budget scenarios](../Budgeting/Budget-scenarios.md), [Master-Data · Cost centres](../Master-Data/Cost-centres.md), [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md)
- **Used by** — [Procurement · Purchase orders](../Procurement/Purchase-orders.md), [Procurement · Tenders and bid evaluation](../Procurement/Tenders-and-bid-evaluation.md)
- **M21.01-A** — Run the workflow through “Release for sourcing”. Confirm the outcome in the pending demand and estimated spend report and inspect the actor, timestamp and source revision.
- **M21.01-B** — Reject zero quantity and prevent conversion of the same remaining request twice. Verify the affected records and audit trail after this case.
- **M21.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `procurement.requisition.approve`. Expect no disclosed record, no business update and a logged denial.
