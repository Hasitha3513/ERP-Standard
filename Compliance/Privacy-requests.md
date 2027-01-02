<!-- LK ERP submodule design -->
# M31.05 · Privacy requests

[Compliance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Privacy officer** — Verify requester and maintain the supporting records in `privacy_action`.
- **Review** — Privacy lead handles exceptions and controlled decisions within the assigned scope.
- **Report** — Request queue and response times. Filter by permitted organization, status and date. Drill through to `privacy_request` and its source evidence.

## Workflow

1. Verify requester.
2. Identify records.
3. Assess restrictions.
4. Approve response.
5. Record secure delivery.

**Business rule** — Withhold third-party data from exports. Check retention obligations and holds before erasure.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M31.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Privacy officer"]) --> S0["Verify requester"]
    S0 --> S1["Identify records"]
    S1 --> S2["Assess restrictions"]
    S2 --> S3["Approve response"]
    S3 --> S4["Record secure delivery"]
    S4 --> R(["Review outcome M31.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `compliance.privacy_request`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Privacy officer, Privacy lead | Only assigned records and permitted fields |
| `.create`, `.update` | Privacy officer | New or returned drafts only. System events remain append-only |
| `.submit` | Privacy officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Privacy lead | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Compliance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Privacy lead | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Privacy lead | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `privacy_request.subject_token`.

## Database tables and fields


### `privacy_request`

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
| `subject_token` | text | Required | Subject token · Restricted |
| `purpose` | text | Required | Purpose |
| `received_at` | timestamptz | Required | Received at |
| `due` | date | Required | Due |
| `identity_verified` | boolean | Required | Identity verified |

### `privacy_action`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, privacy_request_id, line_no)`.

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
| `privacy_request_id` | uuid | Required | FK → `privacy_request` |
| `line_no` | integer | Required | Stable sequence within parent |
| `resource` | text | Required | Resource |
| `action` | text | Required | Action |
| `reason` | text | Required | Reason |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `completed_at` | timestamptz | Optional | Completed at |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md)
- **Used by** — No additional direct record links.
- **M31.05-A** — Run the workflow through “Record secure delivery”. Confirm the outcome in the request queue and response times report and inspect the actor, timestamp and source revision.
- **M31.05-B** — Withhold third-party data from exports. Check retention obligations and holds before erasure. Verify the affected records and audit trail after this case.
- **M31.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `compliance.privacy_request.approve`. Expect no disclosed record, no business update and a logged denial.
