<!-- LK ERP submodule design -->
# M06.01 · Message templates

[Notifications overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Communications editor** — Define event and maintain the supporting records in `message_revision`, `message_binding`.
- **Review** — Communications lead handles exceptions and controlled decisions within the assigned scope.
- **Report** — Language and channel coverage. Filter by permitted organization, status and date. Drill through to `message_template` and its source evidence.

## Workflow

1. Define event.
2. Translate content.
3. Test substitutions.
4. Publish.

**Business rule** — Fail safely on missing mandatory translations or unapproved sensitive placeholders.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M06.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Communications editor"]) --> S0["Define event"]
    S0 --> S1["Translate content"]
    S1 --> S2["Test substitutions"]
    S2 --> S3["Publish"]
    S3 --> R(["Review outcome M06.01-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `notifications.message_template`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Communications editor, Communications lead | Only assigned records and permitted fields |
| `.create`, `.update` | Communications editor | New or returned drafts only. System events remain append-only |
| `.submit` | Communications editor | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Communications lead | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Notifications service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Communications lead | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Communications lead | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `message_template`

Primary key `(tenant_id, id)`. Unique `(tenant_id, template_code)`.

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
| `template_code` | text | Required | Template code |
| `channel` | text | Required | Channel |
| `locale` | text | Required | Locale |
| `purpose` | text | Required | Purpose |

### `message_revision`

Primary key `(tenant_id, id)`. Unique `(tenant_id, message_template_id, line_no)`. Also enforce uniqueness on `tenant_id, message_template_id, revision`.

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
| `message_template_id` | uuid | Required | FK → `message_template` |
| `line_no` | integer | Required | Stable sequence within parent |
| `revision` | integer | Required | Revision |
| `subject` | text | Optional | Subject |
| `body_ref` | text | Required | Body ref |
| `placeholders` | jsonb | Required | Placeholders |

### `message_binding`

Primary key `(tenant_id, id)`. Unique `(tenant_id, message_template_id, line_no)`.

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
| `message_template_id` | uuid | Required | FK → `message_template` |
| `line_no` | integer | Required | Stable sequence within parent |
| `resource` | text | Required | Resource |
| `event_type` | text | Required | Event type |
| `enabled` | boolean | Required | Enabled |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — [Notifications · Dispatch and receipts](../Notifications/Dispatch-and-receipts.md)
- **M06.01-A** — Run the workflow through “Publish”. Confirm the outcome in the language and channel coverage report and inspect the actor, timestamp and source revision.
- **M06.01-B** — Fail safely on missing mandatory translations or unapproved sensitive placeholders. Verify the affected records and audit trail after this case.
- **M06.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `notifications.message_template.approve`. Expect no disclosed record, no business update and a logged denial.
