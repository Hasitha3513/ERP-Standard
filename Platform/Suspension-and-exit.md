<!-- LK ERP submodule design -->
# M01.04 · Suspension and exit

[Platform overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Provider operator** — Validate requester and maintain the supporting records in `exit_artifact`.
- **Review** — Tenant owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Exit reconciliation and outstanding holds. Filter by permitted organization, status and date. Drill through to `tenant_exit` and its source evidence.

## Workflow

1. Validate requester.
2. Freeze writes.
3. Export files and records.
4. Verify receipt.
5. Schedule purge.

**Business rule** — A retention hold blocks purge. Revoke integrations even if deletion must wait.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M01.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Provider operator"]) --> S0["Validate requester"]
    S0 --> S1["Freeze writes"]
    S1 --> S2["Export files and records"]
    S2 --> S3["Verify receipt"]
    S3 --> S4["Schedule purge"]
    S4 --> R(["Review outcome M01.04-A"])
```

## Permissions

Scope — Provider metadata for the selected tenant only. Permission prefix — `platform.tenant_exit`.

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

Require explicit field access for `exit_artifact.object_key`.

## Database tables and fields


### `tenant_exit`

Primary key `(tenant_id, id)`. Unique `(tenant_id, case_no)`.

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
| `case_no` | text | Required | Case no |
| `reason` | text | Required | Reason |
| `freeze_at` | timestamptz | Required | Freeze at |
| `retain_until` | date | Optional | Retain until |

### `exit_artifact`

Primary key `(tenant_id, id)`. Unique `(tenant_id, tenant_exit_id, line_no)`.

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
| `tenant_exit_id` | uuid | Required | FK → `tenant_exit` |
| `line_no` | integer | Required | Stable sequence within parent |
| `category` | text | Required | Category |
| `checksum` | text | Required | Checksum |
| `object_key` | text | Required | Object key · Restricted |
| `row_count` | integer | Required | Row count |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — No additional direct record links.
- **M01.04-A** — Run the workflow through “Schedule purge”. Confirm the outcome in the exit reconciliation and outstanding holds report and inspect the actor, timestamp and source revision.
- **M01.04-B** — A retention hold blocks purge. Revoke integrations even if deletion must wait. Verify the affected records and audit trail after this case.
- **M01.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `platform.tenant_exit.approve`. Expect no disclosed record, no business update and a logged denial.
