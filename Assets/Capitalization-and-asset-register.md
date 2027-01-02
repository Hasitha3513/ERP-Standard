<!-- LK ERP submodule design -->
# M12.01 · Capitalization and asset register

[Assets overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Asset accountant** — Collect project and purchase costs and maintain the supporting records in `capital_cost`, `asset_location`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Capital work in progress and asset register. Filter by permitted organization, status and date. Drill through to `asset` and its source evidence.

## Workflow

1. Collect project and purchase costs.
2. Identify components.
3. Assign tags.
4. Put into service.

**Business rule** — Ensure a cost source cannot be capitalized twice. Component totals must reconcile to assigned acquisition cost.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M12.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Asset accountant"]) --> S0["Collect project and purchase costs"]
    S0 --> S1["Identify components"]
    S1 --> S2["Assign tags"]
    S2 --> S3["Put into service"]
    S3 --> R(["Review outcome M12.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `assets.asset`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Asset accountant, Controller | Only assigned records and permitted fields |
| `.create`, `.update` | Asset accountant | New or returned drafts only. System events remain append-only |
| `.submit` | Asset accountant | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Assets service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `asset`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, tag)`.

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
| `tag` | text | Required | Tag |
| `description` | text | Required | Description |
| `asset_class` | text | Required | Asset class |
| `cost` | decimal(20,4) | Required | Cost |
| `in_service` | date | Required | In service |
| `custodian_id` | uuid | Optional | FK → [membership](../Identity/Memberships.md) |
| `parent_id` | uuid | Optional | FK → `asset` |

### `capital_cost`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, asset_id, line_no)`.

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
| `asset_id` | uuid | Required | FK → `asset` |
| `line_no` | integer | Required | Stable sequence within parent |
| `source_ref` | text | Required | Source ref |
| `category` | text | Required | Category |
| `amount` | decimal(20,4) | Required | Amount |
| `capitalized_on` | date | Required | Capitalized on |

### `asset_location`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, asset_id, line_no)`.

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
| `asset_id` | uuid | Required | FK → `asset` |
| `line_no` | integer | Required | Stable sequence within parent |
| `branch_id` | uuid | Required | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |
| `site_name` | text | Required | Site name |

## Dependencies and acceptance checks

- **References** — [Master-Data · Companies and branches](../Master-Data/Companies-and-branches.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — [Assets · Depreciation books](../Assets/Depreciation-books.md), [Assets · Impairment and disposal](../Assets/Impairment-and-disposal.md), [Assets · Custody and verification](../Assets/Custody-and-verification.md), [Maintenance · Equipment meters](../Maintenance/Equipment-meters.md), [Assets · Leases](../Assets/Leases.md), [Transport · Vehicle register](../Transport/Vehicle-register.md)
- **M12.01-A** — Run the workflow through “Put into service”. Confirm the outcome in the capital work in progress and asset register report and inspect the actor, timestamp and source revision.
- **M12.01-B** — Ensure a cost source cannot be capitalized twice. Component totals must reconcile to assigned acquisition cost. Verify the affected records and audit trail after this case.
- **M12.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `assets.asset.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Assets · Physical inventory and missing assets](../Assets/Physical-inventory-and-missing-assets.md) · [Rentals · Rental pool and rates](../Rentals/Rental-pool-and-rates.md)
