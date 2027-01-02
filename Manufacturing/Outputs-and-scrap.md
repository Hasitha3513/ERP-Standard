<!-- LK ERP submodule design -->
# M26.05 · Outputs and scrap

[Manufacturing overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Shop floor operator** — Report good units and maintain the supporting records in `production_output`.
- **Review** — Production supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Yield and scrap by batch. Filter by permitted organization, status and date. Drill through to `production_batch` and its source evidence.

## Workflow

1. Report good units.
2. Separate co-products and scrap.
3. Inspect lots.
4. Release or rework.

**Business rule** — Record unexplained yield loss before close. Allocate costs across eligible outputs without duplicating total job cost.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M26.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Shop floor operator"]) --> S0["Report good units"]
    S0 --> S1["Separate co-products and scrap"]
    S1 --> S2["Inspect lots"]
    S2 --> D{"Inspection passed?"}
    D -->|Yes| Y(["Release"])
    D -->|No| N(["Route to disposition review"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `manufacturing.production_batch`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Shop floor operator, Production supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Shop floor operator | New or returned drafts only. System events remain append-only |
| `.submit` | Shop floor operator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Production supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Manufacturing service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Production supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Production supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `production_batch`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, batch_no)`.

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
| `batch_no` | text | Required | Batch no |
| `production_order_id` | uuid | Required | FK → [production_order](../Manufacturing/Work-orders-and-consumption.md) |
| `completed_at` | timestamptz | Required | Completed at |
| `inspected` | boolean | Required | Inspected |

### `production_output`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, production_batch_id, line_no)`.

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
| `production_batch_id` | uuid | Required | FK → `production_batch` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `lot_id` | uuid | Optional | FK → [lot](../Inventory/Lots-serials-and-expiry.md) |
| `kind` | text | Required | Kind |
| `quantity` | decimal(20,6) | Required | Quantity |
| `unit_id` | uuid | Required | FK → [unit](../Master-Data/Units-and-conversions.md) |
| `reason` | text | Optional | Reason |
| `cost_share` | decimal(20,10) | Required | Cost share |

## Dependencies and acceptance checks

- **References** — [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Manufacturing · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md), [Master-Data · Units and conversions](../Master-Data/Units-and-conversions.md)
- **Used by** — No additional direct record links.
- **M26.05-A** — Run the workflow through “Release or rework”. Confirm the outcome in the yield and scrap by batch report and inspect the actor, timestamp and source revision.
- **M26.05-B** — Record unexplained yield loss before close. Allocate costs across eligible outputs without duplicating total job cost. Verify the affected records and audit trail after this case.
- **M26.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `manufacturing.production_batch.approve`. Expect no disclosed record, no business update and a logged denial.
