<!-- LK ERP submodule design -->
# M17.03 · Contacts and activities

[CRM overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Account executive** — Verify contact and maintain the supporting records in `interaction`.
- **Review** — Sales manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Overdue follow-ups and activity timeline. Filter by permitted organization, status and date. Drill through to `contact` and its source evidence.

## Workflow

1. Verify contact.
2. Log meeting.
3. Assign follow-up.
4. Complete or reschedule.

**Business rule** — Suppress marketing follow-ups after opt-out. Keep conversation notes scoped to the account team.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M17.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Account executive"]) --> S0["Verify contact"]
    S0 --> S1["Log meeting"]
    S1 --> S2["Assign follow-up"]
    S2 --> D{"Follow-up finished?"}
    D -->|Yes| Y(["Complete"])
    D -->|No| N(["Reschedule"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `crm.contact`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Account executive, Sales manager | Only assigned records and permitted fields |
| `.create`, `.update` | Account executive | New or returned drafts only. System events remain append-only |
| `.submit` | Account executive | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Sales manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped CRM service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Sales manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Sales manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `contact.name`, `contact.email`, `contact.phone`, `interaction.notes`.

## Database tables and fields


### `contact`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, contact_no)`.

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
| `contact_no` | text | Required | Contact no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `name` | text | Required | Name · Restricted |
| `job_title` | text | Required | Job title |
| `email` | text | Optional | Email · Restricted |
| `phone` | text | Optional | Phone · Restricted |

### `interaction`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, contact_id, line_no)`.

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
| `contact_id` | uuid | Required | FK → `contact` |
| `line_no` | integer | Required | Stable sequence within parent |
| `kind` | text | Required | Kind |
| `occurred_at` | timestamptz | Required | Occurred at |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `notes` | text | Required | Notes · Restricted |
| `next_action_at` | timestamptz | Optional | Next action at |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md)
- **Used by** — No additional direct record links.
- **M17.03-A** — Run the workflow through “Complete or reschedule”. Confirm the outcome in the overdue follow-ups and activity timeline report and inspect the actor, timestamp and source revision.
- **M17.03-B** — Suppress marketing follow-ups after opt-out. Keep conversation notes scoped to the account team. Verify the affected records and audit trail after this case.
- **M17.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `crm.contact.approve`. Expect no disclosed record, no business update and a logged denial.
