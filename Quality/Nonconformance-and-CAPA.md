<!-- LK ERP submodule design -->
# M27.03 · Nonconformance and CAPA

[Quality overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Quality officer** — Contain issue and maintain the supporting records in `corrective_action`.
- **Review** — Independent verifier handles exceptions and controlled decisions within the assigned scope.
- **Report** — Corrective actions and supplier defect rates. Filter by permitted organization, status and date. Drill through to `nonconformance` and its source evidence.

## Workflow

1. Contain issue.
2. Analyze cause.
3. Assign corrective and preventive actions.
4. Verify effectiveness.

**Business rule** — Action owner cannot approve effectiveness. Reopen the case when verification fails.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M27.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Quality officer"]) --> S0["Contain issue"]
    S0 --> S1["Analyze cause"]
    S1 --> S2["Assign corrective and preventive actions"]
    S2 --> S3["Verify effectiveness"]
    S3 --> R(["Review outcome M27.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `quality.nonconformance`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Quality officer, Independent verifier | Only assigned records and permitted fields |
| `.create`, `.update` | Quality officer | New or returned drafts only. System events remain append-only |
| `.submit` | Quality officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Independent verifier | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Quality service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Independent verifier | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Independent verifier | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `nonconformance`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, case_no)`.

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
| `case_no` | text | Required | Case no |
| `inspection_id` | uuid | Optional | FK → [inspection](../Quality/Inspections.md) |
| `severity` | text | Required | Severity |
| `root_cause` | text | Optional | Root cause |
| `supplier_id` | uuid | Optional | FK → [party](../Master-Data/Parties-and-addresses.md) |

### `corrective_action`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, nonconformance_id, line_no)`.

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
| `nonconformance_id` | uuid | Required | FK → `nonconformance` |
| `line_no` | integer | Required | Stable sequence within parent |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `due` | date | Required | Due |
| `action` | text | Required | Action |
| `verification` | text | Optional | Verification |
| `closed_at` | timestamptz | Optional | Closed at |

## Dependencies and acceptance checks

- **References** — [Quality · Inspections](../Quality/Inspections.md), [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md)
- **Used by** — No additional direct record links.
- **M27.03-A** — Run the workflow through “Verify effectiveness”. Confirm the outcome in the corrective actions and supplier defect rates report and inspect the actor, timestamp and source revision.
- **M27.03-B** — Action owner cannot approve effectiveness. Reopen the case when verification fails. Verify the affected records and audit trail after this case.
- **M27.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `quality.nonconformance.approve`. Expect no disclosed record, no business update and a logged denial.
