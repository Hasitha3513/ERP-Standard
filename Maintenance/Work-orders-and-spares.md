<!-- LK ERP submodule design -->
# M25.04 · Work orders and spares

[Maintenance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Technician** — Assign job and maintain the supporting records in `repair_cost`.
- **Review** — Maintenance supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Job cost, spares consumption and warranty recovery. Filter by permitted organization, status and date. Drill through to `repair_order` and its source evidence.

## Workflow

1. Assign job.
2. Issue parts.
3. Log labour.
4. Claim warranty.
5. Inspect repair.
6. Release equipment.

**Business rule** — Return unused parts through linked stock reversals. Require inspection before release and separate recoverable warranty costs.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M25.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Technician"]) --> S0["Assign job"]
    S0 --> S1["Issue parts"]
    S1 --> S2["Log labour"]
    S2 --> S3["Claim warranty"]
    S3 --> S4["Inspect repair"]
    S4 --> S5["Release equipment"]
    S5 --> R(["Review outcome M25.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `maintenance.repair_order`.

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


### `repair_order`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, job_no)`.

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
| `job_no` | text | Required | Job no |
| `equipment_id` | uuid | Required | FK → [equipment](../Maintenance/Equipment-meters.md) |
| `breakdown_id` | uuid | Optional | FK → [breakdown](../Maintenance/Breakdowns-and-downtime.md) |
| `assigned_to_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `planned_at` | timestamptz | Required | Planned at |

### `repair_cost`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, repair_order_id, line_no)`.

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
| `repair_order_id` | uuid | Required | FK → `repair_order` |
| `line_no` | integer | Required | Stable sequence within parent |
| `kind` | text | Required | Kind |
| `stock_line_id` | uuid | Optional | FK → [stock_line](../Inventory/Stock-ledger.md) |
| `hours` | decimal(20,6) | Optional | Hours |
| `amount` | decimal(20,4) | Required | Amount |
| `warranty_ref` | text | Optional | Warranty ref |
| `result` | text | Optional | Result |

## Dependencies and acceptance checks

- **References** — [Maintenance · Breakdowns and downtime](../Maintenance/Breakdowns-and-downtime.md), [Maintenance · Equipment meters](../Maintenance/Equipment-meters.md), [Identity · Memberships](../Identity/Memberships.md), [Inventory · Stock ledger](../Inventory/Stock-ledger.md)
- **Used by** — No additional direct record links.
- **M25.04-A** — Run the workflow through “Release equipment”. Confirm the outcome in the job cost, spares consumption and warranty recovery report and inspect the actor, timestamp and source revision.
- **M25.04-B** — Return unused parts through linked stock reversals. Require inspection before release and separate recoverable warranty costs. Verify the affected records and audit trail after this case.
- **M25.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `maintenance.repair_order.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Maintenance · Shutdown planning](../Maintenance/Shutdown-planning.md)
