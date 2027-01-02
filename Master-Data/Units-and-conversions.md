<!-- LK ERP submodule design -->
# M03.05 · Units and conversions

[Master-Data overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Product steward** — Choose base unit and maintain the supporting records in `conversion`.
- **Review** — Inventory manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Unit conversion exceptions. Filter by permitted organization, status and date. Drill through to `unit` and its source evidence.

## Workflow

1. Choose base unit.
2. Enter multiplier.
3. Test conversion.
4. Activate revision.

**Business rule** — Only accept positive factors. Block ambiguous effective paths and preserve original line factors.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M03.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Product steward"]) --> S0["Choose base unit"]
    S0 --> S1["Enter multiplier"]
    S1 --> S2["Test conversion"]
    S2 --> S3["Activate revision"]
    S3 --> R(["Review outcome M03.05-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `master_data.unit`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Product steward, Inventory manager | Only assigned records and permitted fields |
| `.create`, `.update` | Product steward | New or returned drafts only. System events remain append-only |
| `.submit` | Product steward | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Inventory manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Master-Data service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Inventory manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Inventory manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `unit`

Primary key `(tenant_id, id)`. Unique `(tenant_id, unit_code)`.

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
| `unit_code` | text | Required | Unit code |
| `dimension` | text | Required | Dimension |
| `precision_digits` | integer | Required | Precision digits |

### `conversion`

Primary key `(tenant_id, id)`. Unique `(tenant_id, unit_id, line_no)`.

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
| `unit_id` | uuid | Required | FK → `unit` |
| `line_no` | integer | Required | Stable sequence within parent |
| `target_id` | uuid | Required | FK → `unit` |
| `factor` | decimal(20,6) | Required | Factor |
| `product_id` | uuid | Optional | FK → [product](../Master-Data/Products-and-variants.md) |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |

## Dependencies and acceptance checks

- **References** — [Master-Data · Products and variants](../Master-Data/Products-and-variants.md)
- **Used by** — [Manufacturing · Bills of materials](../Manufacturing/Bills-of-materials.md), [Master-Data · Pricing and currencies](../Master-Data/Pricing-and-currencies.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Manufacturing · Outputs and scrap](../Manufacturing/Outputs-and-scrap.md), [Projects · Estimates and BOQ](../Projects/Estimates-and-BOQ.md), [Procurement · Purchase agreements](../Procurement/Purchase-agreements.md), [Quality · Specifications and sampling](../Quality/Specifications-and-sampling.md), [Inventory · Stock ledger](../Inventory/Stock-ledger.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **M03.05-A** — Run the workflow through “Activate revision”. Confirm the outcome in the unit conversion exceptions report and inspect the actor, timestamp and source revision.
- **M03.05-B** — Only accept positive factors. Block ambiguous effective paths and preserve original line factors. Verify the affected records and audit trail after this case.
- **M03.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `master_data.unit.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Inventory · Kits and bundles](../Inventory/Kits-and-bundles.md) · [Quality · Instrument calibration](../Quality/Instrument-calibration.md)
