# M01.05 · Configuration releases and rollback

[Platform overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Platform operator** — Prepare isolated preview. Record the source, business context and supporting details.
- **Change reviewer** — Restore compatible settings if needed. Resolve disputed items with a documented decision.
- **Review queue** — Deployment exceptions and configuration drift. Show status, owner, affected source and unresolved differences.

## Workflow

1. Prepare isolated preview.
2. Compare tenant settings.
3. Approve release window.
4. Verify activation.
5. Restore compatible settings if needed.

**Business rule** — Separate provider deployment authority from customer configuration consent. Rollback must preserve business records.

## V2 activity · UC-M01.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Platform operator"]) --> S0["Prepare isolated preview"]
    S0 --> S1["Compare tenant settings"]
    S1 --> S2["Approve release window"]
    S2 --> S3["Verify activation"]
    S3 --> D{"Activation verified?"}
    D -->|Yes| Y(["Keep approved release"])
    D -->|No| N(["Restore compatible settings"])
```

## Permissions

Scope — Provider metadata for the target tenant only. Permission prefix — `platform.config_release`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Platform operator, Change reviewer | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Platform operator | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Change reviewer | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Platform service | Apply the authorized outcome once |
| `.reverse` | Change reviewer | Request a linked correction where permitted |
| `.export` | Separately authorized Change reviewer | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Provider operators see release metadata only. Tenant business data is outside this permission.

## Database tables and fields

Proposed logical record definitions for future design review.

### `config_release`

Primary key `(tenant_id, id)`. Unique `(tenant_id, release_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `release_no` | text | Required | Release no |
| `environment` | text | Required | Environment |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `planned_at` | timestamptz | Required | Planned at |

### `config_change`

Primary key `(tenant_id, id)`. Unique `(tenant_id, config_release_id, line_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `config_release_id` | uuid | Required | FK → `config_release` |
| `line_no` | integer | Required | Stable sequence within parent |
| `module_code` | text | Required | Module code |
| `previous_revision` | integer | Required | Previous revision |
| `target_revision` | integer | Required | Target revision |
| `recovery_note` | text | Required | Recovery note |

## Dependencies and acceptance checks

- **References** — [membership](../Identity/Memberships.md)
- **M01.05-A** — A feature fails in one pilot tenant. Disable that entitlement without changing another tenant or removing issued invoices.
- **M01.05-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M01.05-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
