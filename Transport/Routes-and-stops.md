<!-- LK ERP submodule design -->
# M24.03 · Routes and stops

[Transport overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Route planner** — Group destinations and maintain the supporting records in `route_stop`.
- **Review** — Dispatch supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Route distance and late-stop risk. Filter by permitted organization, status and date. Drill through to `route` and its source evidence.

## Workflow

1. Group destinations.
2. Set time windows.
3. Order stops.
4. Estimate distance and service time.

**Business rule** — Reject duplicate sequence numbers and flag arrival estimates outside customer windows.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M24.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Route planner"]) --> S0["Group destinations"]
    S0 --> S1["Set time windows"]
    S1 --> S2["Order stops"]
    S2 --> S3["Estimate distance and service time"]
    S3 --> R(["Review outcome M24.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `transport.route`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Route planner, Dispatch supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Route planner | New or returned drafts only. System events remain append-only |
| `.submit` | Route planner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Dispatch supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Transport service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Dispatch supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Dispatch supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `route`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, route_code, revision)`.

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
| `route_code` | text | Required | Route code |
| `origin_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `planned_km` | decimal(20,6) | Required | Planned km |
| `revision` | integer | Required | Revision |

### `route_stop`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, route_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, route_id, sequence_no`.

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
| `route_id` | uuid | Required | FK → `route` |
| `line_no` | integer | Required | Stable sequence within parent |
| `sequence_no` | integer | Required | Sequence no |
| `address_id` | uuid | Required | FK → [party_address](../Master-Data/Parties-and-addresses.md) |
| `window_start` | timestamptz | Required | Window start |
| `window_end` | timestamptz | Required | Window end |
| `service_minutes` | integer | Required | Service minutes |

## Dependencies and acceptance checks

- **References** — [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — [Transport · Proof of delivery](../Transport/Proof-of-delivery.md), [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md)
- **M24.03-A** — Run the workflow through “Estimate distance and service time”. Confirm the outcome in the route distance and late-stop risk report and inspect the actor, timestamp and source revision.
- **M24.03-B** — Reject duplicate sequence numbers and flag arrival estimates outside customer windows. Verify the affected records and audit trail after this case.
- **M24.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `transport.route.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Transport · Freight planning and route capacity](../Transport/Freight-planning-and-route-capacity.md)
