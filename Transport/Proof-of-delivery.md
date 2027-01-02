<!-- LK ERP submodule design -->
# M24.05 · Proof of delivery

[Transport overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Assigned driver** — Confirm arrival and maintain the supporting records in `delivery_detail`.
- **Review** — Dispatch supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Delivery success and outstanding proof. Filter by permitted organization, status and date. Drill through to `delivery_stop` and its source evidence.

## Workflow

1. Confirm arrival.
2. Capture quantities and signature.
3. Queue offline evidence.
4. Sync.
5. Route returns.

**Business rule** — 17 accepted, 2 refused and 1 damaged account for 20 loaded. Quarantine damaged goods on return.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M24.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Assigned driver"]) --> S0["Confirm arrival"]
    S0 --> S1["Capture quantities and signature"]
    S1 --> S2["Queue offline evidence"]
    S2 --> S3["Sync"]
    S3 --> S4["Route returns"]
    S4 --> R(["Review outcome M24.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `transport.delivery_stop`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Assigned driver, Dispatch supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Assigned driver | New or returned drafts only. System events remain append-only |
| `.submit` | Assigned driver | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Dispatch supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Transport service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Dispatch supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Dispatch supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `delivery_stop.recipient`.

Drivers may submit only stops on their active assignments. Customer access is limited to the authorized delivery receipt.

## Database tables and fields


### `delivery_stop`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, stop_no)`.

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
| `stop_no` | text | Required | Stop no |
| `trip_id` | uuid | Required | FK → [trip](../Transport/Trips-and-load-manifests.md) |
| `route_stop_id` | uuid | Required | FK → [route_stop](../Transport/Routes-and-stops.md) |
| `arrived_at` | timestamptz | Required | Arrived at |
| `recipient` | text | Required | Recipient · Restricted |
| `proof_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

### `delivery_detail`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, delivery_stop_id, line_no)`.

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
| `delivery_stop_id` | uuid | Required | FK → `delivery_stop` |
| `line_no` | integer | Required | Stable sequence within parent |
| `fulfilment_line_id` | uuid | Required | FK → [fulfilment_line](../Sales/Fulfilment-and-delivery.md) |
| `loaded` | decimal(20,6) | Required | Loaded |
| `accepted` | decimal(20,6) | Required | Accepted |
| `refused` | decimal(20,6) | Required | Refused |
| `damaged` | decimal(20,6) | Required | Damaged |
| `reason` | text | Optional | Reason |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Sales · Fulfilment and delivery](../Sales/Fulfilment-and-delivery.md), [Transport · Routes and stops](../Transport/Routes-and-stops.md), [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md)
- **Used by** — [Transport · Cash on delivery](../Transport/Cash-on-delivery.md)
- **M24.05-A** — Run the workflow through “Route returns”. Confirm the outcome in the delivery success and outstanding proof report and inspect the actor, timestamp and source revision.
- **M24.05-B** — 17 accepted, 2 refused and 1 damaged account for 20 loaded. Quarantine damaged goods on return. Verify the affected records and audit trail after this case.
- **M24.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `transport.delivery_stop.approve`. Expect no disclosed record, no business update and a logged denial.
