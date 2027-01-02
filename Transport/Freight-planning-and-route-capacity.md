# M24.10 · Freight planning and route capacity

[Transport overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Route planner** — Combine pickups and drop-offs. Record the source, business context and supporting details.
- **Fleet manager** — Publish trip. Resolve disputed items with a documented decision.
- **Review queue** — Route conflicts and peak load by leg. Show status, owner, affected source and unresolved differences.

## Workflow

1. Combine pickups and drop-offs.
2. Calculate each leg load.
3. Validate time windows.
4. Reassign excess.
5. Publish trip.

**Business rule** — Test load after each stop, including collections and returns. A feasible starting load may become overloaded.

## V2 activity · UC-M24.10

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Route planner"]) --> S0["Combine pickups and drop-offs"]
    S0 --> S1["Calculate each leg load"]
    S1 --> S2["Validate time windows"]
    S2 --> S3["Reassign excess"]
    S3 --> S4["Publish trip"]
    S4 --> R(["Review outcome M24.10-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `transport.load_plan`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Route planner, Fleet manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Route planner | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Fleet manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Transport service | Apply the authorized outcome once |
| `.reverse` | Fleet manager | Request a linked correction where permitted |
| `.export` | Separately authorized Fleet manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `load_plan`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, plan_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `plan_no` | text | Required | Plan no |
| `vehicle_id` | uuid | Required | FK → [vehicle](../Transport/Vehicle-register.md) |
| `planned_start` | timestamptz | Required | Planned start |
| `planned_end` | timestamptz | Required | Planned end |

### `load_leg`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, load_plan_id, line_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `load_plan_id` | uuid | Required | FK → `load_plan` |
| `line_no` | integer | Required | Stable sequence within parent |
| `route_stop_id` | uuid | Required | FK → [route_stop](../Transport/Routes-and-stops.md) |
| `onboard_kg` | decimal(20,6) | Required | Onboard kg |
| `onboard_volume` | decimal(20,6) | Required | Onboard volume |
| `eta` | timestamptz | Required | Eta |
| `departure` | timestamptz | Required | Departure |

## Dependencies and acceptance checks

- **References** — [route_stop](../Transport/Routes-and-stops.md), [vehicle](../Transport/Vehicle-register.md)
- **M24.10-A** — A vehicle starts with 800 kg, drops 100 and collects 400. Reject the resulting 1,100 against a 1,000 kg limit.
- **M24.10-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M24.10-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
