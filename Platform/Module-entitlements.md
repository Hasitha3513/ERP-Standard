<!-- LK ERP submodule design -->
# M01.02 · Module entitlements

[Platform overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Subscription administrator** — Select plan revision and maintain the supporting records in `quota`.
- **Review** — Provider manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Enabled modules and quota headroom. Filter by permitted organization, status and date. Drill through to `entitlement` and its source evidence.

## Workflow

1. Select plan revision.
2. Resolve included modules.
3. Set quotas.
4. Activate grants.

**Business rule** — Reject overlapping grants for the same module. A downgrade preserves existing records for authorized export.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M01.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Subscription administrator"]) --> S0["Select plan revision"]
    S0 --> S1["Resolve included modules"]
    S1 --> S2["Set quotas"]
    S2 --> S3["Activate grants"]
    S3 --> R(["Review outcome M01.02-A"])
```

## Permissions

Scope — Provider metadata for the selected tenant only. Permission prefix — `platform.entitlement`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Subscription administrator, Provider manager | Only assigned records and permitted fields |
| `.create`, `.update` | Subscription administrator | New or returned drafts only. System events remain append-only |
| `.submit` | Subscription administrator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Provider manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Platform service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Provider manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Provider manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `entitlement`

Primary key `(tenant_id, id)`. Unique `(tenant_id, grant_no)`.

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
| `grant_no` | text | Required | Grant no |
| `subscription_id` | uuid | Required | FK → [subscription](../Billing/Plans-and-subscriptions.md) |
| `module_code` | text | Required | Module code |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |

### `quota`

Primary key `(tenant_id, id)`. Unique `(tenant_id, entitlement_id, line_no)`.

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
| `entitlement_id` | uuid | Required | FK → `entitlement` |
| `line_no` | integer | Required | Stable sequence within parent |
| `metric` | text | Required | Metric |
| `limit` | decimal(20,6) | Required | Limit |
| `period` | text | Required | Period |
| `enforcement` | text | Required | Enforcement |

## Dependencies and acceptance checks

- **References** — [Billing · Plans and subscriptions](../Billing/Plans-and-subscriptions.md)
- **Used by** — No additional direct record links.
- **M01.02-A** — Run the workflow through “Activate grants”. Confirm the outcome in the enabled modules and quota headroom report and inspect the actor, timestamp and source revision.
- **M01.02-B** — Reject overlapping grants for the same module. A downgrade preserves existing records for authorized export. Verify the affected records and audit trail after this case.
- **M01.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `platform.entitlement.approve`. Expect no disclosed record, no business update and a logged denial.
