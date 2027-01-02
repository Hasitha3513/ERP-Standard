<!-- LK ERP submodule design -->
# M31.03 · Incidents and safety

[Compliance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Safety officer** — Record incident and maintain the supporting records in `incident_action`.
- **Review** — Safety manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Safety checks and unresolved actions. Filter by permitted organization, status and date. Drill through to `incident` and its source evidence.

## Workflow

1. Record incident.
2. Escalate severity.
3. Contain risk.
4. Inspect site.
5. Verify remediation.

**Business rule** — A failed safety inspection leaves the relevant restriction active. Limit identity details to the investigation team.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M31.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Safety officer"]) --> S0["Record incident"]
    S0 --> S1["Escalate severity"]
    S1 --> S2["Contain risk"]
    S2 --> S3["Inspect site"]
    S3 --> S4["Verify remediation"]
    S4 --> R(["Review outcome M31.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `compliance.incident`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Safety officer, Safety manager | Only assigned records and permitted fields |
| `.create`, `.update` | Safety officer | New or returned drafts only. System events remain append-only |
| `.submit` | Safety officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Safety manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Compliance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Safety manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Safety manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `incident.narrative`.

## Database tables and fields


### `incident`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, incident_no)`.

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
| `incident_no` | text | Required | Incident no |
| `occurred_at` | timestamptz | Required | Occurred at |
| `category` | text | Required | Category |
| `location` | text | Required | Location |
| `severity` | text | Required | Severity |
| `narrative` | text | Required | Narrative · Restricted |

### `incident_action`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, incident_id, line_no)`.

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
| `incident_id` | uuid | Required | FK → `incident` |
| `line_no` | integer | Required | Stable sequence within parent |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `due` | date | Required | Due |
| `containment` | text | Required | Containment |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `verified_at` | timestamptz | Optional | Verified at |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — No additional direct record links.
- **M31.03-A** — Run the workflow through “Verify remediation”. Confirm the outcome in the safety checks and unresolved actions report and inspect the actor, timestamp and source revision.
- **M31.03-B** — A failed safety inspection leaves the relevant restriction active. Limit identity details to the investigation team. Verify the affected records and audit trail after this case.
- **M31.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `compliance.incident.approve`. Expect no disclosed record, no business update and a logged denial.
