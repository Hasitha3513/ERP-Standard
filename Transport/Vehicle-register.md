<!-- LK ERP submodule design -->
# M24.01 · Vehicle register

[Transport overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Fleet officer** — Register owned or hired vehicle and maintain the supporting records in `vehicle_document`.
- **Review** — Fleet manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Fleet availability and renewal alerts. Filter by permitted organization, status and date. Drill through to `vehicle` and its source evidence.

## Workflow

1. Register owned or hired vehicle.
2. Verify documents.
3. Set payload limits.
4. Release to dispatch.

**Business rule** — Expired mandatory documents or a blocking repair remove the vehicle from available assignments.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M24.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Fleet officer"]) --> S0["Register owned or hired vehicle"]
    S0 --> S1["Verify documents"]
    S1 --> S2["Set payload limits"]
    S2 --> S3["Release to dispatch"]
    S3 --> R(["Review outcome M24.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `transport.vehicle`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Fleet officer, Fleet manager | Only assigned records and permitted fields |
| `.create`, `.update` | Fleet officer | New or returned drafts only. System events remain append-only |
| `.submit` | Fleet officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Fleet manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Transport service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Fleet manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Fleet manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `vehicle_document.reference`.

## Database tables and fields


### `vehicle`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, registration_no)`.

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
| `registration_no` | text | Required | Registration no |
| `ownership` | text | Required | Ownership |
| `make` | text | Required | Make |
| `model` | text | Required | Model |
| `year` | integer | Required | Year |
| `capacity_kg` | decimal(20,6) | Required | Capacity kg |
| `volume_m3` | decimal(20,6) | Required | Volume m3 |
| `asset_id` | uuid | Optional | FK → [asset](../Assets/Capitalization-and-asset-register.md) |

### `vehicle_document`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, vehicle_id, line_no)`.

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
| `vehicle_id` | uuid | Required | FK → `vehicle` |
| `line_no` | integer | Required | Stable sequence within parent |
| `kind` | text | Required | Kind |
| `reference` | text | Required | Reference · Restricted |
| `issued` | date | Required | Issued |
| `expires` | date | Required | Expires |
| `evidence_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Assets · Capitalization and asset register](../Assets/Capitalization-and-asset-register.md), [Documents · Attachments and versions](../Documents/Attachments-and-versions.md)
- **Used by** — [Maintenance · Equipment meters](../Maintenance/Equipment-meters.md), [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md)
- **M24.01-A** — Run the workflow through “Release to dispatch”. Confirm the outcome in the fleet availability and renewal alerts report and inspect the actor, timestamp and source revision.
- **M24.01-B** — Expired mandatory documents or a blocking repair remove the vehicle from available assignments. Verify the affected records and audit trail after this case.
- **M24.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `transport.vehicle.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Transport · Freight planning and route capacity](../Transport/Freight-planning-and-route-capacity.md)
