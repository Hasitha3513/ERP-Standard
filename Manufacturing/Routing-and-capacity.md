<!-- LK ERP submodule design -->
# M26.03 · Routing and capacity

[Manufacturing overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Production engineer** — Define work centres and maintain the supporting records in `routing_step`.
- **Review** — Production manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Work centre load and bottlenecks. Filter by permitted organization, status and date. Drill through to `work_centre` and its source evidence.

## Workflow

1. Define work centres.
2. Sequence operations.
3. Estimate setup and run time.
4. Check shift capacity.

**Business rule** — Deduct scheduled maintenance from capacity. Flag operations requiring unavailable skills or overloaded shifts.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M26.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Production engineer"]) --> S0["Define work centres"]
    S0 --> S1["Sequence operations"]
    S1 --> S2["Estimate setup and run time"]
    S2 --> S3["Check shift capacity"]
    S3 --> R(["Review outcome M26.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `manufacturing.work_centre`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Production engineer, Production manager | Only assigned records and permitted fields |
| `.create`, `.update` | Production engineer | New or returned drafts only. System events remain append-only |
| `.submit` | Production engineer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Production manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Manufacturing service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Production manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Production manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `work_centre`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, centre_code)`.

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
| `centre_code` | text | Required | Centre code |
| `calendar_id` | uuid | Required | FK → [calendar](../Master-Data/Calendars-and-holidays.md) |
| `capacity_minutes` | integer | Required | Capacity minutes |
| `hourly_cost` | decimal(20,4) | Required | Hourly cost |

### `routing_step`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, work_centre_id, line_no)`.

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
| `work_centre_id` | uuid | Required | FK → `work_centre` |
| `line_no` | integer | Required | Stable sequence within parent |
| `bom_id` | uuid | Required | FK → [bom](../Manufacturing/Bills-of-materials.md) |
| `sequence_no` | integer | Required | Sequence no |
| `setup_minutes` | integer | Required | Setup minutes |
| `run_minutes` | decimal(20,6) | Required | Run minutes |
| `skill_code` | text | Required | Skill code |

## Dependencies and acceptance checks

- **References** — [Manufacturing · Bills of materials](../Manufacturing/Bills-of-materials.md), [Master-Data · Calendars and holidays](../Master-Data/Calendars-and-holidays.md)
- **Used by** — [Manufacturing · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md)
- **M26.03-A** — Run the workflow through “Check shift capacity”. Confirm the outcome in the work centre load and bottlenecks report and inspect the actor, timestamp and source revision.
- **M26.03-B** — Deduct scheduled maintenance from capacity. Flag operations requiring unavailable skills or overloaded shifts. Verify the affected records and audit trail after this case.
- **M26.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `manufacturing.work_centre.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Manufacturing · Finite scheduling and sequencing](../Manufacturing/Finite-scheduling-and-sequencing.md)
