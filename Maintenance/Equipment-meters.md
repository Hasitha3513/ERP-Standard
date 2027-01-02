<!-- LK ERP submodule design -->
# M25.01 · Equipment meters

[Maintenance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Technician** — Register equipment and maintain the supporting records in `meter_reading`.
- **Review** — Maintenance supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Usage since last service. Filter by permitted organization, status and date. Drill through to `equipment` and its source evidence.

## Workflow

1. Register equipment.
2. Establish baseline.
3. Record readings.
4. Review abnormal changes.

**Business rule** — A lower reading requires an approved replacement record with prior meter history retained.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M25.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Technician"]) --> S0["Register equipment"]
    S0 --> S1["Establish baseline"]
    S1 --> S2["Record readings"]
    S2 --> S3["Review abnormal changes"]
    S3 --> R(["Review outcome M25.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `maintenance.equipment`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Technician, Maintenance supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Technician | New or returned drafts only. System events remain append-only |
| `.submit` | Technician | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Maintenance supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Maintenance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Maintenance supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Maintenance supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `equipment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, equipment_no)`.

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
| `equipment_no` | text | Required | Equipment no |
| `asset_id` | uuid | Optional | FK → [asset](../Assets/Capitalization-and-asset-register.md) |
| `vehicle_id` | uuid | Optional | FK → [vehicle](../Transport/Vehicle-register.md) |
| `location` | text | Required | Location |
| `meter_unit` | text | Required | Meter unit |
| `criticality` | text | Required | Criticality |

### `meter_reading`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, equipment_id, line_no)`.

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
| `equipment_id` | uuid | Required | FK → `equipment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `read_at` | timestamptz | Required | Read at |
| `reading` | decimal(20,6) | Required | Reading |
| `source` | text | Required | Source |
| `replacement_reason` | text | Optional | Replacement reason |

## Dependencies and acceptance checks

- **References** — [Assets · Capitalization and asset register](../Assets/Capitalization-and-asset-register.md), [Transport · Vehicle register](../Transport/Vehicle-register.md)
- **Used by** — [Maintenance · Breakdowns and downtime](../Maintenance/Breakdowns-and-downtime.md), [Maintenance · Work orders and spares](../Maintenance/Work-orders-and-spares.md), [Maintenance · Preventive schedules](../Maintenance/Preventive-schedules.md)
- **M25.01-A** — Run the workflow through “Review abnormal changes”. Confirm the outcome in the usage since last service report and inspect the actor, timestamp and source revision.
- **M25.01-B** — A lower reading requires an approved replacement record with prior meter history retained. Verify the affected records and audit trail after this case.
- **M25.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `maintenance.equipment.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Quality · Instrument calibration](../Quality/Instrument-calibration.md)
