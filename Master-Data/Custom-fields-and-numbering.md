<!-- LK ERP submodule design -->
# M03.09 · Custom fields and numbering

[Master-Data overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Application administrator** — Choose document type and maintain the supporting records in `field_definition`.
- **Review** — Process owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Active extensions by document type. Filter by permitted organization, status and date. Drill through to `record_profile` and its source evidence.

## Workflow

1. Choose document type.
2. Define fields and numbering policy.
3. Validate existing drafts.
4. Publish version.

**Business rule** — Block field keys that shadow standard fields. Migrate old values explicitly when type changes.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M03.09

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Application administrator"]) --> S0["Choose document type"]
    S0 --> S1["Define fields and numbering policy"]
    S1 --> S2["Validate existing drafts"]
    S2 --> S3["Publish version"]
    S3 --> R(["Review outcome M03.09-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `master_data.record_profile`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Application administrator, Process owner | Only assigned records and permitted fields |
| `.create`, `.update` | Application administrator | New or returned drafts only. System events remain append-only |
| `.submit` | Application administrator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Process owner | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Master-Data service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Process owner | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Process owner | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `record_profile`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, profile_code, revision)`.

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
| `profile_code` | text | Required | Profile code |
| `resource` | text | Required | Resource |
| `revision` | integer | Required | Revision |
| `effective_from` | date | Required | Effective from |

### `field_definition`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, record_profile_id, line_no)`.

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
| `record_profile_id` | uuid | Required | FK → `record_profile` |
| `line_no` | integer | Required | Stable sequence within parent |
| `field_key` | text | Required | Field key |
| `data_type` | text | Required | Data type |
| `required` | boolean | Required | Required |
| `constraints` | jsonb | Required | Constraints |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — No additional direct record links.
- **M03.09-A** — Run the workflow through “Publish version”. Confirm the outcome in the active extensions by document type report and inspect the actor, timestamp and source revision.
- **M03.09-B** — Block field keys that shadow standard fields. Migrate old values explicitly when type changes. Verify the affected records and audit trail after this case.
- **M03.09-C** — Repeat a read outside the assigned scope and attempt an unauthorized `master_data.record_profile.approve`. Expect no disclosed record, no business update and a logged denial.
