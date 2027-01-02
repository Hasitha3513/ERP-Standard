<!-- LK ERP submodule design -->
# M24.04 · Trips and load manifests

[Transport overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Dispatcher** — Reserve available crew and vehicle and maintain the supporting records in `manifest_line`, `trip_assignment`.
- **Review** — Fleet manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Manifest and trip utilization. Filter by permitted organization, status and date. Drill through to `trip` and its source evidence.

## Workflow

1. Reserve available crew and vehicle.
2. Scan load.
3. Check capacity.
4. Dispatch.
5. Reconcile trip.

**Business rule** — Block overlapping reservations, duplicate active packages and excess weight or volume. Check vehicle status again at departure.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M24.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Dispatcher"]) --> S0["Reserve available crew and vehicle"]
    S0 --> S1["Scan load"]
    S1 --> S2["Check capacity"]
    S2 --> S3["Dispatch"]
    S3 --> S4["Reconcile trip"]
    S4 --> R(["Review outcome M24.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `transport.trip`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Dispatcher, Fleet manager | Only assigned records and permitted fields |
| `.create`, `.update` | Dispatcher | New or returned drafts only. System events remain append-only |
| `.submit` | Dispatcher | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Fleet manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Transport service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Fleet manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Fleet manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

Dispatchers assign drivers, drivers acknowledge only their manifest, and the fleet manager resolves load exceptions.

## Database tables and fields


### `trip`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, trip_no)`.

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
| `trip_no` | text | Required | Trip no |
| `vehicle_id` | uuid | Required | FK → [vehicle](../Transport/Vehicle-register.md) |
| `driver_id` | uuid | Required | FK → [driver](../Transport/Driver-qualifications.md) |
| `route_id` | uuid | Required | FK → [route](../Transport/Routes-and-stops.md) |
| `starts_at` | timestamptz | Required | Starts at |
| `ends_at` | timestamptz | Required | Ends at |
| `carrier_id` | uuid | Optional | FK → [party](../Master-Data/Parties-and-addresses.md) |

### `manifest_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, trip_id, line_no)`.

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
| `trip_id` | uuid | Required | FK → `trip` |
| `line_no` | integer | Required | Stable sequence within parent |
| `package_id` | uuid | Required | FK → [package](../Warehouse/Packing-and-staging.md) |
| `route_stop_id` | uuid | Required | FK → [route_stop](../Transport/Routes-and-stops.md) |
| `weight_kg` | decimal(20,6) | Required | Weight kg |
| `volume_m3` | decimal(20,6) | Required | Volume m3 |
| `loaded_at` | timestamptz | Optional | Loaded at |

### `trip_assignment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, trip_id, line_no)`.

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
| `trip_id` | uuid | Required | FK → `trip` |
| `line_no` | integer | Required | Stable sequence within parent |
| `driver_id` | uuid | Required | FK → [driver](../Transport/Driver-qualifications.md) |
| `duty` | text | Required | Duty |
| `starts_at` | timestamptz | Required | Starts at |
| `ends_at` | timestamptz | Required | Ends at |

## Dependencies and acceptance checks

- **References** — [Transport · Driver qualifications](../Transport/Driver-qualifications.md), [Warehouse · Packing and staging](../Warehouse/Packing-and-staging.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Transport · Routes and stops](../Transport/Routes-and-stops.md), [Transport · Vehicle register](../Transport/Vehicle-register.md)
- **Used by** — [Transport · Cash on delivery](../Transport/Cash-on-delivery.md), [Transport · Proof of delivery](../Transport/Proof-of-delivery.md), [Transport · Accidents and claims](../Transport/Accidents-and-claims.md), [Transport · Carrier freight](../Transport/Carrier-freight.md), [Transport · Fuel and operating costs](../Transport/Fuel-and-operating-costs.md)
- **M24.04-A** — Run the workflow through “Reconcile trip”. Confirm the outcome in the manifest and trip utilization report and inspect the actor, timestamp and source revision.
- **M24.04-B** — Block overlapping reservations, duplicate active packages and excess weight or volume. Check vehicle status again at departure. Verify the affected records and audit trail after this case.
- **M24.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `transport.trip.approve`. Expect no disclosed record, no business update and a logged denial.
