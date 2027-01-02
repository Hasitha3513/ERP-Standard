<!-- LK ERP submodule design -->
# M28.04 · Variations

[Projects overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Quantity surveyor** — Request change and maintain the supporting records in `variation_item`.
- **Review** — Contract manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Change orders and revised contract value. Filter by permitted organization, status and date. Drill through to `variation` and its source evidence.

## Workflow

1. Request change.
2. Price impact.
3. Obtain client decision.
4. Adjust approved baseline.

**Business rule** — Pending variations remain separate from certified contract value. Preserve negative adjustments and prior approvals.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M28.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Quantity surveyor"]) --> S0["Request change"]
    S0 --> S1["Price impact"]
    S1 --> S2["Obtain client decision"]
    S2 --> S3["Adjust approved baseline"]
    S3 --> R(["Review outcome M28.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `projects.variation`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Quantity surveyor, Contract manager | Only assigned records and permitted fields |
| `.create`, `.update` | Quantity surveyor | New or returned drafts only. System events remain append-only |
| `.submit` | Quantity surveyor | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Contract manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Projects service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Contract manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Contract manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `variation`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, change_no)`.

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
| `change_no` | text | Required | Change no |
| `project_id` | uuid | Required | FK → [project](../Projects/Estimates-and-BOQ.md) |
| `requested_on` | date | Required | Requested on |
| `reason` | text | Required | Reason |
| `signed_copy_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

### `variation_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, variation_id, line_no)`.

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
| `variation_id` | uuid | Required | FK → `variation` |
| `line_no` | integer | Required | Stable sequence within parent |
| `boq_item_id` | uuid | Optional | FK → [boq_item](../Projects/Estimates-and-BOQ.md) |
| `description` | text | Required | Description |
| `quantity_delta` | decimal(20,6) | Required | Quantity delta |
| `rate` | decimal(20,4) | Required | Rate |
| `days_delta` | integer | Required | Days delta |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Projects · Estimates and BOQ](../Projects/Estimates-and-BOQ.md)
- **Used by** — No additional direct record links.
- **M28.04-A** — Run the workflow through “Adjust approved baseline”. Confirm the outcome in the change orders and revised contract value report and inspect the actor, timestamp and source revision.
- **M28.04-B** — Pending variations remain separate from certified contract value. Preserve negative adjustments and prior approvals. Verify the affected records and audit trail after this case.
- **M28.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `projects.variation.approve`. Expect no disclosed record, no business update and a logged denial.
