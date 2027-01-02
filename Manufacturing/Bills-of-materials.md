<!-- LK ERP submodule design -->
# M26.02 · Bills of materials

[Manufacturing overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Production engineer** — Define batch yield and maintain the supporting records in `bom_item`.
- **Review** — Engineering manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Indented BOM and standard material cost. Filter by permitted organization, status and date. Drill through to `bom` and its source evidence.

## Workflow

1. Define batch yield.
2. Add components.
3. Check nested recipes.
4. Approve effective revision.

**Business rule** — Reject circular component chains and zero yield. Released jobs retain the original recipe revision.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M26.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Production engineer"]) --> S0["Define batch yield"]
    S0 --> S1["Add components"]
    S1 --> S2["Check nested recipes"]
    S2 --> S3["Approve effective revision"]
    S3 --> R(["Review outcome M26.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `manufacturing.bom`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Production engineer, Engineering manager | Only assigned records and permitted fields |
| `.create`, `.update` | Production engineer | New or returned drafts only. System events remain append-only |
| `.submit` | Production engineer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Engineering manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Manufacturing service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Engineering manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Engineering manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `bom`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, bom_no, revision)`.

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
| `bom_no` | text | Required | Bom no |
| `output_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `revision` | integer | Required | Revision |
| `yield_qty` | decimal(20,6) | Required | Yield qty |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |
| `engineering_change_id` | uuid | Optional | FK → [engineering_change](../Product-Lifecycle/Engineering-change-control.md) |

### `bom_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, bom_id, line_no)`.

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
| `bom_id` | uuid | Required | FK → `bom` |
| `line_no` | integer | Required | Stable sequence within parent |
| `component_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `unit_id` | uuid | Required | FK → [unit](../Master-Data/Units-and-conversions.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `scrap_rate` | decimal(20,10) | Required | Scrap rate |
| `substitute_id` | uuid | Optional | FK → [variant](../Master-Data/Products-and-variants.md) |

## Dependencies and acceptance checks

- **References** — [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Master-Data · Units and conversions](../Master-Data/Units-and-conversions.md)
- **Used by** — [Manufacturing · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md), [Manufacturing · Routing and capacity](../Manufacturing/Routing-and-capacity.md)
- **M26.02-A** — Run the workflow through “Approve effective revision”. Confirm the outcome in the indented bom and standard material cost report and inspect the actor, timestamp and source revision.
- **M26.02-B** — Reject circular component chains and zero yield. Released jobs retain the original recipe revision. Verify the affected records and audit trail after this case.
- **M26.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `manufacturing.bom.approve`. Expect no disclosed record, no business update and a logged denial.

## Handoff control

Record the approved engineering change and effective date behind each released BOM. Identify orders deliberately staying on an earlier revision before updating new work.

See [M34.03 · Engineering change control](../Product-Lifecycle/Engineering-change-control.md).
