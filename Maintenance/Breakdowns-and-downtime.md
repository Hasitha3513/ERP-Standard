<!-- LK ERP submodule design -->
# M25.03 · Breakdowns and downtime

[Maintenance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Equipment operator** — Report failure and maintain the supporting records in `downtime`.
- **Review** — Maintenance supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Downtime and mean repair duration. Filter by permitted organization, status and date. Drill through to `breakdown` and its source evidence.

## Workflow

1. Report failure.
2. Isolate equipment.
3. Diagnose fault.
4. Record downtime.
5. Confirm restoration.

**Business rule** — A blocking unresolved fault prevents operational release. Merge overlapping outages for availability metrics.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M25.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Equipment operator"]) --> S0["Report failure"]
    S0 --> S1["Isolate equipment"]
    S1 --> S2["Diagnose fault"]
    S2 --> S3["Record downtime"]
    S3 --> S4["Confirm restoration"]
    S4 --> R(["Review outcome M25.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `maintenance.breakdown`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Equipment operator, Maintenance supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Equipment operator | New or returned drafts only. System events remain append-only |
| `.submit` | Equipment operator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Maintenance supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Maintenance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Maintenance supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Maintenance supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `breakdown`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, fault_no)`.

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
| `fault_no` | text | Required | Fault no |
| `equipment_id` | uuid | Required | FK → [equipment](../Maintenance/Equipment-meters.md) |
| `reported_at` | timestamptz | Required | Reported at |
| `severity` | text | Required | Severity |
| `symptom` | text | Required | Symptom |

### `downtime`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, breakdown_id, line_no)`.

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
| `breakdown_id` | uuid | Required | FK → `breakdown` |
| `line_no` | integer | Required | Stable sequence within parent |
| `starts_at` | timestamptz | Required | Starts at |
| `ends_at` | timestamptz | Optional | Ends at |
| `cause` | text | Required | Cause |
| `lost_minutes` | integer | Optional | Lost minutes |

## Dependencies and acceptance checks

- **References** — [Maintenance · Equipment meters](../Maintenance/Equipment-meters.md)
- **Used by** — [Maintenance · Work orders and spares](../Maintenance/Work-orders-and-spares.md)
- **M25.03-A** — Run the workflow through “Confirm restoration”. Confirm the outcome in the downtime and mean repair duration report and inspect the actor, timestamp and source revision.
- **M25.03-B** — A blocking unresolved fault prevents operational release. Merge overlapping outages for availability metrics. Verify the affected records and audit trail after this case.
- **M25.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `maintenance.breakdown.approve`. Expect no disclosed record, no business update and a logged denial.
