<!-- LK ERP submodule design -->
# M23.04 · Picking waves

[Warehouse overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Picker** — Group dispatch lines and maintain the supporting records in `pick_task`.
- **Review** — Warehouse supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Pick accuracy and short picks. Filter by permitted organization, status and date. Drill through to `pick_wave` and its source evidence.

## Workflow

1. Group dispatch lines.
2. Allocate bins by policy.
3. Scan item and lot.
4. Report short picks.
5. Stage.

**Business rule** — Respect first-expiry policy for eligible stock. Never substitute a quarantined batch to fill a shortage.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M23.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Picker"]) --> S0["Group dispatch lines"]
    S0 --> S1["Allocate bins by policy"]
    S1 --> S2["Scan item and lot"]
    S2 --> S3["Report short picks"]
    S3 --> S4["Stage"]
    S4 --> R(["Review outcome M23.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `warehouse.pick_wave`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Picker, Warehouse supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Picker | New or returned drafts only. System events remain append-only |
| `.submit` | Picker | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Warehouse supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Warehouse service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Warehouse supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Warehouse supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `pick_wave`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, wave_no)`.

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
| `wave_no` | text | Required | Wave no |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `cutoff` | timestamptz | Required | Cutoff |
| `priority` | text | Required | Priority |

### `pick_task`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pick_wave_id, line_no)`.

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
| `pick_wave_id` | uuid | Required | FK → `pick_wave` |
| `line_no` | integer | Required | Stable sequence within parent |
| `fulfilment_line_id` | uuid | Required | FK → [fulfilment_line](../Sales/Fulfilment-and-delivery.md) |
| `bin_id` | uuid | Required | FK → [bin](../Warehouse/Sites-zones-and-bins.md) |
| `lot_id` | uuid | Optional | FK → [lot](../Inventory/Lots-serials-and-expiry.md) |
| `assigned_to_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `planned` | decimal(20,6) | Required | Planned |
| `picked` | decimal(20,6) | Required | Picked |

## Dependencies and acceptance checks

- **References** — [Sales · Fulfilment and delivery](../Sales/Fulfilment-and-delivery.md), [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md), [Identity · Memberships](../Identity/Memberships.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — [Warehouse · Packing and staging](../Warehouse/Packing-and-staging.md)
- **M23.04-A** — Run the workflow through “Stage”. Confirm the outcome in the pick accuracy and short picks report and inspect the actor, timestamp and source revision.
- **M23.04-B** — Respect first-expiry policy for eligible stock. Never substitute a quarantined batch to fill a shortage. Verify the affected records and audit trail after this case.
- **M23.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `warehouse.pick_wave.approve`. Expect no disclosed record, no business update and a logged denial.
