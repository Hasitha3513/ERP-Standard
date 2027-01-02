<!-- LK ERP submodule design -->
# M24.02 · Driver qualifications

[Transport overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Fleet officer** — Verify internal or contracted driver and maintain the supporting records in `driver_class`, `driver_availability`.
- **Review** — Fleet manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Qualified drivers and upcoming renewals. Filter by permitted organization, status and date. Drill through to `driver` and its source evidence.

## Workflow

1. Verify internal or contracted driver.
2. Check licence classes.
3. Review assignment calendar.
4. Activate.

**Business rule** — Require a current matching class for the whole trip and prevent overlapping driver assignments.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M24.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Fleet officer"]) --> S0["Verify internal or contracted driver"]
    S0 --> S1["Check licence classes"]
    S1 --> S2["Review assignment calendar"]
    S2 --> S3["Activate"]
    S3 --> R(["Review outcome M24.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `transport.driver`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Fleet officer, Fleet manager | Only assigned records and permitted fields |
| `.create`, `.update` | Fleet officer | New or returned drafts only. System events remain append-only |
| `.submit` | Fleet officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Fleet manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Transport service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Fleet manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Fleet manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `driver.licence_token`, `driver.phone`.

## Database tables and fields


### `driver`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, driver_no)`.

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
| `driver_no` | text | Required | Driver no |
| `employment_id` | uuid | Optional | FK → [employment](../HR/Contracts-and-appointments.md) |
| `carrier_id` | uuid | Optional | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `licence_token` | text | Required | Licence token · Restricted |
| `phone` | text | Required | Phone · Restricted |

### `driver_class`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, driver_id, line_no)`.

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
| `driver_id` | uuid | Required | FK → `driver` |
| `line_no` | integer | Required | Stable sequence within parent |
| `category` | text | Required | Category |
| `starts` | date | Required | Starts |
| `expires` | date | Required | Expires |
| `evidence_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |

### `driver_availability`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, driver_id, line_no)`.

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
| `driver_id` | uuid | Required | FK → `driver` |
| `line_no` | integer | Required | Stable sequence within parent |
| `starts_at` | timestamptz | Required | Starts at |
| `ends_at` | timestamptz | Required | Ends at |
| `reason` | text | Required | Reason |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md)
- **Used by** — [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md)
- **M24.02-A** — Run the workflow through “Activate”. Confirm the outcome in the qualified drivers and upcoming renewals report and inspect the actor, timestamp and source revision.
- **M24.02-B** — Require a current matching class for the whole trip and prevent overlapping driver assignments. Verify the affected records and audit trail after this case.
- **M24.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `transport.driver.approve`. Expect no disclosed record, no business update and a logged denial.
