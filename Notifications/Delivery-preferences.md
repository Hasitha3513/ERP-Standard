<!-- LK ERP submodule design -->
# M06.02 · Delivery preferences

[Notifications overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Communications officer** — Identify recipient and maintain the supporting records in `channel_choice`, `consent_history`.
- **Review** — Privacy lead handles exceptions and controlled decisions within the assigned scope.
- **Report** — Suppressed communications by purpose. Filter by permitted organization, status and date. Drill through to `preference` and its source evidence.

## Workflow

1. Identify recipient.
2. Capture channel choice.
3. Verify destination.
4. Apply latest choice.

**Business rule** — Require exactly one recipient type. Recheck marketing preferences immediately before sending.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M06.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Communications officer"]) --> S0["Identify recipient"]
    S0 --> S1["Capture channel choice"]
    S1 --> S2["Verify destination"]
    S2 --> S3["Apply latest choice"]
    S3 --> R(["Review outcome M06.02-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `notifications.preference`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Communications officer, Privacy lead | Only assigned records and permitted fields |
| `.create`, `.update` | Communications officer | New or returned drafts only. System events remain append-only |
| `.submit` | Communications officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Privacy lead | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Notifications service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Privacy lead | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Privacy lead | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `preference`

Primary key `(tenant_id, id)`. Unique `(tenant_id, preference_no)`.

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
| `preference_no` | text | Required | Preference no |
| `party_id` | uuid | Optional | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `membership_id` | uuid | Optional | FK → [membership](../Identity/Memberships.md) |
| `purpose` | text | Required | Purpose |

### `channel_choice`

Primary key `(tenant_id, id)`. Unique `(tenant_id, preference_id, line_no)`. Also enforce uniqueness on `tenant_id, preference_id, channel`.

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
| `preference_id` | uuid | Required | FK → `preference` |
| `line_no` | integer | Required | Stable sequence within parent |
| `channel` | text | Required | Channel |
| `enabled` | boolean | Required | Enabled |
| `changed_at` | timestamptz | Required | Changed at |
| `evidence_ref` | text | Optional | Evidence ref |

### `consent_history`

Primary key `(tenant_id, id)`. Unique `(tenant_id, preference_id, line_no)`.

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
| `preference_id` | uuid | Required | FK → `preference` |
| `line_no` | integer | Required | Stable sequence within parent |
| `channel_choice_id` | uuid | Required | FK → `channel_choice` |
| `changed_at` | timestamptz | Required | Changed at |
| `prior_value` | boolean | Required | Prior value |
| `new_value` | boolean | Required | New value |
| `evidence_ref` | text | Required | Evidence ref |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md)
- **Used by** — [CRM · Campaigns and consent](../CRM/Campaigns-and-consent.md)
- **M06.02-A** — Run the workflow through “Apply latest choice”. Confirm the outcome in the suppressed communications by purpose report and inspect the actor, timestamp and source revision.
- **M06.02-B** — Require exactly one recipient type. Recheck marketing preferences immediately before sending. Verify the affected records and audit trail after this case.
- **M06.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `notifications.preference.approve`. Expect no disclosed record, no business update and a logged denial.
