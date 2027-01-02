<!-- LK ERP submodule design -->
# M03.01 · Companies and branches

[Master-Data overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Company administrator** — Verify registration and maintain the supporting records in `branch`, `company_registration`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Company and branch directory. Filter by permitted organization, status and date. Drill through to `company` and its source evidence.

## Workflow

1. Verify registration.
2. Create company.
3. Assign branches.
4. Activate local calendar.

**Business rule** — Enforce unique branch code within company. Refuse base currency edits after first posting.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M03.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Company administrator"]) --> S0["Verify registration"]
    S0 --> S1["Create company"]
    S1 --> S2["Assign branches"]
    S2 --> S3["Activate local calendar"]
    S3 --> R(["Review outcome M03.01-A"])
```

## Permissions

Scope — Tenant company directory. Limit each record and its branches to explicitly authorized companies. Permission prefix — `master_data.company`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Company administrator, Controller | Only assigned records and permitted fields |
| `.create`, `.update` | Company administrator | New or returned drafts only. System events remain append-only |
| `.submit` | Company administrator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Master-Data service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `company.registration_no`, `branch.address`, `company_registration.identifier`.

## Database tables and fields


### `company`

Primary key `(tenant_id, id)`. Unique `(tenant_id, company_code)`.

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
| `company_code` | text | Required | Company code |
| `legal_name` | text | Required | Legal name |
| `registration_no` | text | Required | Registration no · Restricted |
| `base_currency` | text | Required | Base currency |
| `fiscal_start` | date | Required | Fiscal start |

### `branch`

Primary key `(tenant_id, id)`. Unique `(tenant_id, company_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, branch_code`. Use a unique tenant, company and id tuple for company-aware branch references.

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
| `company_id` | uuid | Required | FK → `company` |
| `line_no` | integer | Required | Stable sequence within parent |
| `branch_code` | text | Required | Branch code |
| `name` | text | Required | Name |
| `address` | text | Required | Address · Restricted |
| `timezone` | text | Required | Timezone |

### `company_registration`

Primary key `(tenant_id, id)`. Unique `(tenant_id, company_id, line_no)`.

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
| `company_id` | uuid | Required | FK → `company` |
| `line_no` | integer | Required | Stable sequence within parent |
| `kind` | text | Required | Kind |
| `identifier` | text | Required | Identifier · Restricted |
| `effective_from` | date | Required | Effective from |
| `expires` | date | Optional | Expires |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — [Workflow · Approval inbox](../Workflow/Approval-inbox.md), [Assets · Capitalization and asset register](../Assets/Capitalization-and-asset-register.md), [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Identity · Memberships](../Identity/Memberships.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **M03.01-A** — Run the workflow through “Activate local calendar”. Confirm the outcome in the company and branch directory report and inspect the actor, timestamp and source revision.
- **M03.01-B** — Enforce unique branch code within company. Refuse base currency edits after first posting. Verify the affected records and audit trail after this case.
- **M03.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `master_data.company.approve`. Expect no disclosed record, no business update and a logged denial.
