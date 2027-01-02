<!-- LK ERP submodule design -->
# M28.05 · Milestones retention and handover

[Projects overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Quantity surveyor** — Verify progress and maintain the supporting records in `retention_release`.
- **Review** — Contract manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Certified work and retention ageing. Filter by permitted organization, status and date. Drill through to `certificate` and its source evidence.

## Workflow

1. Verify progress.
2. Certify incremental work.
3. Invoice agreed amount.
4. Record handover.
5. Release due retention.

**Business rule** — Previously certified work cannot be billed again. A 100000 certificate less 5000 retained leaves 95000 currently collectible.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M28.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Quantity surveyor"]) --> S0["Verify progress"]
    S0 --> S1["Certify incremental work"]
    S1 --> S2["Invoice agreed amount"]
    S2 --> S3["Record handover"]
    S3 --> S4["Release due retention"]
    S4 --> R(["Review outcome M28.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `projects.certificate`.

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


### `certificate`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, certificate_no)`.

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
| `certificate_no` | text | Required | Certificate no |
| `project_id` | uuid | Required | FK → [project](../Projects/Estimates-and-BOQ.md) |
| `certified_on` | date | Required | Certified on |
| `gross` | decimal(20,4) | Required | Gross |
| `retained` | decimal(20,4) | Required | Retained |
| `sales_invoice_id` | uuid | Optional | FK → [sales_invoice](../Sales/Customer-invoicing.md) |

### `retention_release`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, certificate_id, line_no)`.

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
| `certificate_id` | uuid | Required | FK → `certificate` |
| `line_no` | integer | Required | Stable sequence within parent |
| `due` | date | Required | Due |
| `condition` | text | Required | Condition |
| `amount` | decimal(20,4) | Required | Amount |
| `released_on` | date | Optional | Released on |
| `handover_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Projects · Estimates and BOQ](../Projects/Estimates-and-BOQ.md), [Sales · Customer invoicing](../Sales/Customer-invoicing.md)
- **Used by** — No additional direct record links.
- **M28.05-A** — Run the workflow through “Release due retention”. Confirm the outcome in the certified work and retention ageing report and inspect the actor, timestamp and source revision.
- **M28.05-B** — Previously certified work cannot be billed again. A 100000 certificate less 5000 retained leaves 95000 currently collectible. Verify the affected records and audit trail after this case.
- **M28.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `projects.certificate.approve`. Expect no disclosed record, no business update and a logged denial.
