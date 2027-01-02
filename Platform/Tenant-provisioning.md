<!-- LK ERP submodule design -->
# M01.01 · Tenant provisioning

[Platform overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Provider operator** — Verify owner domain and maintain the supporting records in `provision_step`, `tenant_locale`.
- **Review** — Tenant owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Provisioning status by step. Filter by permitted organization, status and date. Drill through to `tenant` and its source evidence.

## Workflow

1. Verify owner domain.
2. Reserve slug.
3. Initialize storage and roles.
4. Send activation invite.

**Business rule** — Resume a failed initialization at the last successful task. Never expose an incomplete workspace.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M01.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Provider operator"]) --> S0["Verify owner domain"]
    S0 --> S1["Reserve slug"]
    S1 --> S2["Initialize storage and roles"]
    S2 --> S3["Send activation invite"]
    S3 --> R(["Review outcome M01.01-A"])
```

## Permissions

Scope — Provider registry. The tenant record is the root of its own partition. Permission prefix — `platform.tenant`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Provider operator, Tenant owner | Only assigned records and permitted fields |
| `.create`, `.update` | Provider operator | New or returned drafts only. System events remain append-only |
| `.submit` | Provider operator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Tenant owner | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Platform service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Tenant owner | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Tenant owner | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `tenant.owner_email`.

The provider operator can view provisioning metadata only. Owner consent does not grant access to customer invoices or payroll.

## Database tables and fields


### `tenant`

Primary key `(tenant_id, id)`. Unique `(slug)`. Require tenant_id = id and globally unique id.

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
| `slug` | text | Required | Slug |
| `legal_name` | text | Required | Legal name |
| `owner_email` | text | Required | Owner email · Restricted |
| `region` | text | Required | Region |
| `locale` | text | Required | Locale |

### `provision_step`

Primary key `(tenant_id, id)`. Unique `(tenant_id, line_no)`. Also enforce uniqueness on `tenant_id, task_key, attempt`.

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
| `line_no` | integer | Required | Stable sequence within parent |
| `task_key` | text | Required | Task key |
| `attempt` | integer | Required | Attempt |
| `completed_at` | timestamptz | Optional | Completed at |
| `error_code` | text | Optional | Error code |

### `tenant_locale`

Primary key `(tenant_id, id)`. Unique `(tenant_id, line_no)`.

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
| `line_no` | integer | Required | Stable sequence within parent |
| `locale` | text | Required | Locale |
| `active` | boolean | Required | Active |
| `default_currency` | text | Required | Default currency |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — No additional direct record links.
- **M01.01-A** — Run the workflow through “Send activation invite”. Confirm the outcome in the provisioning status by step report and inspect the actor, timestamp and source revision.
- **M01.01-B** — Resume a failed initialization at the last successful task. Never expose an incomplete workspace. Verify the affected records and audit trail after this case.
- **M01.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `platform.tenant.approve`. Expect no disclosed record, no business update and a logged denial.
