<!-- LK ERP submodule design -->
# M23.05 · Packing and staging

[Warehouse overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Packer** — Verify picked quantity and maintain the supporting records in `package_content`.
- **Review** — Dispatch supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Staged parcels and dispatch readiness. Filter by permitted organization, status and date. Drill through to `package` and its source evidence.

## Workflow

1. Verify picked quantity.
2. Pack and weigh.
3. Print label.
4. Seal.
5. Scan handover.

**Business rule** — A pick cannot be packed beyond its confirmed quantity. Broken seals require a new verification.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M23.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Packer"]) --> S0["Verify picked quantity"]
    S0 --> S1["Pack and weigh"]
    S1 --> S2["Print label"]
    S2 --> S3["Seal"]
    S3 --> S4["Scan handover"]
    S4 --> R(["Review outcome M23.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `warehouse.package`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Packer, Dispatch supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Packer | New or returned drafts only. System events remain append-only |
| `.submit` | Packer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Dispatch supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Warehouse service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Dispatch supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Dispatch supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `package`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, package_no)`.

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
| `package_no` | text | Required | Package no |
| `fulfilment_id` | uuid | Required | FK → [fulfilment](../Sales/Fulfilment-and-delivery.md) |
| `handling_unit_id` | uuid | Optional | FK → [handling_unit](../Warehouse/Handling-units-and-putaway.md) |
| `weight` | decimal(20,6) | Required | Weight |
| `stage_bin_id` | uuid | Required | FK → [bin](../Warehouse/Sites-zones-and-bins.md) |

### `package_content`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, package_id, line_no)`.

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
| `package_id` | uuid | Required | FK → `package` |
| `line_no` | integer | Required | Stable sequence within parent |
| `pick_task_id` | uuid | Required | FK → [pick_task](../Warehouse/Picking-waves.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `sealed_at` | timestamptz | Optional | Sealed at |
| `seal_ref` | text | Optional | Seal ref |

## Dependencies and acceptance checks

- **References** — [Sales · Fulfilment and delivery](../Sales/Fulfilment-and-delivery.md), [Warehouse · Handling units and putaway](../Warehouse/Handling-units-and-putaway.md), [Warehouse · Picking waves](../Warehouse/Picking-waves.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md)
- **M23.05-A** — Run the workflow through “Scan handover”. Confirm the outcome in the staged parcels and dispatch readiness report and inspect the actor, timestamp and source revision.
- **M23.05-B** — A pick cannot be packed beyond its confirmed quantity. Broken seals require a new verification. Verify the affected records and audit trail after this case.
- **M23.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `warehouse.package.approve`. Expect no disclosed record, no business update and a logged denial.
