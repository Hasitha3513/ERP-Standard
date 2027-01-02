<!-- LK ERP submodule design -->
# M05.02 · Print templates

[Documents overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Template editor** — Choose layout and maintain the supporting records in `template_revision`.
- **Review** — Process owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Template revision register. Filter by permitted organization, status and date. Drill through to `print_template` and its source evidence.

## Workflow

1. Choose layout.
2. Bind approved fields.
3. Preview localized output.
4. Publish.

**Business rule** — Reject unknown or restricted placeholders. Reprinting an issued document uses its stored revision.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M05.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Template editor"]) --> S0["Choose layout"]
    S0 --> S1["Bind approved fields"]
    S1 --> S2["Preview localized output"]
    S2 --> S3["Publish"]
    S3 --> R(["Review outcome M05.02-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `documents.print_template`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Template editor, Process owner | Only assigned records and permitted fields |
| `.create`, `.update` | Template editor | New or returned drafts only. System events remain append-only |
| `.submit` | Template editor | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Process owner | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Documents service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Process owner | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Process owner | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `print_template`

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
| `resource` | text | Required | Resource |
| `locale` | text | Required | Locale |
| `paper_size` | text | Required | Paper size |

### `template_revision`

Primary key `(tenant_id, id)`. Unique `(tenant_id, print_template_id, line_no)`.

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
| `print_template_id` | uuid | Required | FK → `print_template` |
| `line_no` | integer | Required | Stable sequence within parent |
| `revision` | integer | Required | Revision |
| `layout_ref` | text | Required | Layout ref |
| `allowed_fields` | jsonb | Required | Allowed fields |
| `starts` | date | Required | Starts |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — [Tax · VAT and invoice validation](../Tax/VAT-and-invoice-validation.md)
- **M05.02-A** — Run the workflow through “Publish”. Confirm the outcome in the template revision register report and inspect the actor, timestamp and source revision.
- **M05.02-B** — Reject unknown or restricted placeholders. Reprinting an issued document uses its stored revision. Verify the affected records and audit trail after this case.
- **M05.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `documents.print_template.approve`. Expect no disclosed record, no business update and a logged denial.
