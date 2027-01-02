<!-- LK ERP submodule design -->
# M18.03 · Credit control

[Sales overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Credit analyst** — Calculate exposure and maintain the supporting records in `credit_review`.
- **Review** — Credit controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Available credit and held orders. Filter by permitted organization, status and date. Drill through to `credit_profile` and its source evidence.

## Workflow

1. Calculate exposure.
2. Check overdue items.
3. Hold excess orders.
4. Approve limited override.

**Business rule** — Concurrent orders must reserve credit against the same exposure balance. Bind overrides to amount and revision.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M18.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Credit analyst"]) --> S0["Calculate exposure"]
    S0 --> S1["Check overdue items"]
    S1 --> S2["Hold excess orders"]
    S2 --> S3["Approve limited override"]
    S3 --> R(["Review outcome M18.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `sales.credit_profile`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Credit analyst, Credit controller | Only assigned records and permitted fields |
| `.create`, `.update` | Credit analyst | New or returned drafts only. System events remain append-only |
| `.submit` | Credit analyst | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Credit controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Sales service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Credit controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Credit controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `credit_profile`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, credit_no)`.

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
| `credit_no` | text | Required | Credit no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `ceiling` | decimal(20,4) | Required | Ceiling |
| `terms_days` | integer | Required | Terms days |
| `currency` | text | Required | Currency |

### `credit_review`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, credit_profile_id, line_no)`.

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
| `credit_profile_id` | uuid | Required | FK → `credit_profile` |
| `line_no` | integer | Required | Stable sequence within parent |
| `source_ref` | text | Required | Source ref |
| `outstanding` | decimal(20,4) | Required | Outstanding |
| `pending` | decimal(20,4) | Required | Pending |
| `proposed` | decimal(20,4) | Required | Proposed |
| `decision` | text | Required | Decision |
| `reason` | text | Optional | Reason |

## Dependencies and acceptance checks

- **References** — [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md)
- **Used by** — No additional direct record links.
- **M18.03-A** — Run the workflow through “Approve limited override”. Confirm the outcome in the available credit and held orders report and inspect the actor, timestamp and source revision.
- **M18.03-B** — Concurrent orders must reserve credit against the same exposure balance. Bind overrides to amount and revision. Verify the affected records and audit trail after this case.
- **M18.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `sales.credit_profile.approve`. Expect no disclosed record, no business update and a logged denial.
