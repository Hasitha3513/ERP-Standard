<!-- LK ERP submodule design -->
# M24.06 · Fuel and operating costs

[Transport overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Assigned driver** — Record starting meter and maintain the supporting records in `trip_charge`.
- **Review** — Fleet manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Fuel consumption and trip cost per km. Filter by permitted organization, status and date. Drill through to `trip_log` and its source evidence.

## Workflow

1. Record starting meter.
2. Capture fuel and tolls.
3. Record return meter.
4. Review anomalies.

**Business rule** — Reject decreasing meter readings. Exclude zero-distance logs from cost per km and flag missing fuel evidence.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M24.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Assigned driver"]) --> S0["Record starting meter"]
    S0 --> S1["Capture fuel and tolls"]
    S1 --> S2["Record return meter"]
    S2 --> S3["Review anomalies"]
    S3 --> R(["Review outcome M24.06-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `transport.trip_log`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Assigned driver, Fleet manager | Only assigned records and permitted fields |
| `.create`, `.update` | Assigned driver | New or returned drafts only. System events remain append-only |
| `.submit` | Assigned driver | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Fleet manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Transport service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Fleet manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Fleet manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `trip_log`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, log_no)`.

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
| `log_no` | text | Required | Log no |
| `trip_id` | uuid | Required | FK → [trip](../Transport/Trips-and-load-manifests.md) |
| `odometer_start` | decimal(20,6) | Required | Odometer start |
| `odometer_end` | decimal(20,6) | Required | Odometer end |

### `trip_charge`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, trip_log_id, line_no)`.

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
| `trip_log_id` | uuid | Required | FK → `trip_log` |
| `line_no` | integer | Required | Stable sequence within parent |
| `category` | text | Required | Category |
| `litres` | decimal(20,6) | Optional | Litres |
| `cost` | decimal(20,4) | Required | Cost |
| `receipt_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `incurred_at` | timestamptz | Required | Incurred at |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md)
- **Used by** — No additional direct record links.
- **M24.06-A** — Run the workflow through “Review anomalies”. Confirm the outcome in the fuel consumption and trip cost per km report and inspect the actor, timestamp and source revision.
- **M24.06-B** — Reject decreasing meter readings. Exclude zero-distance logs from cost per km and flag missing fuel evidence. Verify the affected records and audit trail after this case.
- **M24.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `transport.trip_log.approve`. Expect no disclosed record, no business update and a logged denial.
