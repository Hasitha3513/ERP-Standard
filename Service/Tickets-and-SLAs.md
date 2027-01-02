<!-- LK ERP submodule design -->
# M29.02 · Tickets and SLAs

[Service overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Service agent** — Log issue and maintain the supporting records in `ticket_event`.
- **Review** — Service lead handles exceptions and controlled decisions within the assigned scope.
- **Report** — First response and SLA breaches. Filter by permitted organization, status and date. Drill through to `ticket` and its source evidence.

## Workflow

1. Log issue.
2. Classify severity.
3. Start response timer.
4. Escalate breach.
5. Resolve or reopen.

**Business rule** — Count only approved pauses against service clock. Preserve original response time after reopening.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M29.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Service agent"]) --> S0["Log issue"]
    S0 --> S1["Classify severity"]
    S1 --> S2["Start response timer"]
    S2 --> S3["Escalate breach"]
    S3 --> D{"Remedy verified?"}
    D -->|Yes| Y(["Resolve"])
    D -->|No| N(["Reopen"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `service.ticket`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Service agent, Service lead | Only assigned records and permitted fields |
| `.create`, `.update` | Service agent | New or returned drafts only. System events remain append-only |
| `.submit` | Service agent | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Service lead | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Service service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Service lead | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Service lead | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `ticket_event.notes`.

## Database tables and fields


### `ticket`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, ticket_no)`.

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
| `ticket_no` | text | Required | Ticket no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `service_contract_id` | uuid | Optional | FK → [service_contract](../Service/Contracts-and-warranty.md) |
| `opened_at` | timestamptz | Required | Opened at |
| `priority` | text | Required | Priority |
| `subject` | text | Required | Subject |
| `assigned_to_id` | uuid | Optional | FK → [membership](../Identity/Memberships.md) |

### `ticket_event`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, ticket_id, line_no)`.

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
| `ticket_id` | uuid | Required | FK → `ticket` |
| `line_no` | integer | Required | Stable sequence within parent |
| `kind` | text | Required | Kind |
| `occurred_at` | timestamptz | Required | Occurred at |
| `notes` | text | Required | Notes · Restricted |
| `paused_minutes` | integer | Required | Paused minutes |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Service · Contracts and warranty](../Service/Contracts-and-warranty.md)
- **Used by** — [Service · Field visits and dispatch](../Service/Field-visits-and-dispatch.md)
- **M29.02-A** — Run the workflow through “Resolve or reopen”. Confirm the outcome in the first response and sla breaches report and inspect the actor, timestamp and source revision.
- **M29.02-B** — Count only approved pauses against service clock. Preserve original response time after reopening. Verify the affected records and audit trail after this case.
- **M29.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `service.ticket.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Service · Complaints and knowledge articles](../Service/Complaints-and-knowledge-articles.md)
