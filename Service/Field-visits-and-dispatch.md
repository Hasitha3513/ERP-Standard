<!-- LK ERP submodule design -->
# M29.03 · Field visits and dispatch

[Service overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Dispatcher** — Check technician availability and maintain the supporting records in `visit_task`.
- **Review** — Service lead handles exceptions and controlled decisions within the assigned scope.
- **Report** — Visit completion and repeat callouts. Filter by permitted organization, status and date. Drill through to `field_visit` and its source evidence.

## Workflow

1. Check technician availability.
2. Assign route.
3. Confirm arrival.
4. Complete checklist.
5. Obtain sign-off.

**Business rule** — Block overlapping appointments and restrict technicians to their assigned cases. Record reason for failed visit.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M29.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Dispatcher"]) --> S0["Check technician availability"]
    S0 --> S1["Assign route"]
    S1 --> S2["Confirm arrival"]
    S2 --> S3["Complete checklist"]
    S3 --> S4["Obtain sign-off"]
    S4 --> R(["Review outcome M29.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `service.field_visit`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Dispatcher, Service lead | Only assigned records and permitted fields |
| `.create`, `.update` | Dispatcher | New or returned drafts only. System events remain append-only |
| `.submit` | Dispatcher | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Service lead | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Service service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Service lead | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Service lead | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `field_visit`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, visit_no)`.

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
| `visit_no` | text | Required | Visit no |
| `ticket_id` | uuid | Required | FK → [ticket](../Service/Tickets-and-SLAs.md) |
| `technician_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `starts_at` | timestamptz | Required | Starts at |
| `ends_at` | timestamptz | Required | Ends at |
| `address_id` | uuid | Required | FK → [party_address](../Master-Data/Parties-and-addresses.md) |

### `visit_task`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, field_visit_id, line_no)`.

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
| `field_visit_id` | uuid | Required | FK → `field_visit` |
| `line_no` | integer | Required | Stable sequence within parent |
| `description` | text | Required | Description |
| `completed_at` | timestamptz | Optional | Completed at |
| `result` | text | Optional | Result |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Service · Tickets and SLAs](../Service/Tickets-and-SLAs.md)
- **Used by** — [Service · Parts and service billing](../Service/Parts-and-service-billing.md)
- **M29.03-A** — Run the workflow through “Obtain sign-off”. Confirm the outcome in the visit completion and repeat callouts report and inspect the actor, timestamp and source revision.
- **M29.03-B** — Block overlapping appointments and restrict technicians to their assigned cases. Record reason for failed visit. Verify the affected records and audit trail after this case.
- **M29.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `service.field_visit.approve`. Expect no disclosed record, no business update and a logged denial.
