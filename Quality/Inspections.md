<!-- LK ERP submodule design -->
# M27.02 · Inspections

[Quality overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Inspector** — Hold lot and maintain the supporting records in `sample_result`, `lot_disposition`.
- **Review** — Quality manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Pass rates and held lots. Filter by permitted organization, status and date. Drill through to `inspection` and its source evidence.

## Workflow

1. Hold lot.
2. Draw samples.
3. Enter results.
4. Assess limits.
5. Release or quarantine.

**Business rule** — Missing mandatory observations or a failed critical test blocks normal release.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M27.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Inspector"]) --> S0["Hold lot"]
    S0 --> S1["Draw samples"]
    S1 --> S2["Enter results"]
    S2 --> S3["Assess limits"]
    S3 --> D{"All mandatory tests passed?"}
    D -->|Yes| Y(["Release"])
    D -->|No| N(["Quarantine"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `quality.inspection`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Inspector, Quality manager | Only assigned records and permitted fields |
| `.create`, `.update` | Inspector | New or returned drafts only. System events remain append-only |
| `.submit` | Inspector | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Quality manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Quality service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Quality manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Quality manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `inspection`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, inspection_no)`.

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
| `inspection_no` | text | Required | Inspection no |
| `specification_id` | uuid | Required | FK → [specification](../Quality/Specifications-and-sampling.md) |
| `lot_id` | uuid | Optional | FK → [lot](../Inventory/Lots-serials-and-expiry.md) |
| `source_ref` | text | Required | Source ref |
| `inspector_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `inspected_at` | timestamptz | Required | Inspected at |

### `sample_result`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, inspection_id, line_no)`.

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
| `inspection_id` | uuid | Required | FK → `inspection` |
| `line_no` | integer | Required | Stable sequence within parent |
| `quality_limit_id` | uuid | Required | FK → [quality_limit](../Quality/Specifications-and-sampling.md) |
| `sample_no` | integer | Required | Sample no |
| `observed` | decimal(20,6) | Optional | Observed |
| `outcome` | text | Required | Outcome |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `instrument_id` | uuid | Optional | FK → [instrument](../Quality/Instrument-calibration.md) |

### `lot_disposition`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, inspection_id, line_no)`.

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
| `inspection_id` | uuid | Required | FK → `inspection` |
| `line_no` | integer | Required | Stable sequence within parent |
| `lot_id` | uuid | Required | FK → [lot](../Inventory/Lots-serials-and-expiry.md) |
| `decision` | text | Required | Decision |
| `quantity` | decimal(20,6) | Required | Quantity |
| `decided_by_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `decided_at` | timestamptz | Required | Decided at |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md), [Identity · Memberships](../Identity/Memberships.md), [Quality · Specifications and sampling](../Quality/Specifications-and-sampling.md)
- **Used by** — [Quality · Nonconformance and CAPA](../Quality/Nonconformance-and-CAPA.md)
- **M27.02-A** — Run the workflow through “Release or quarantine”. Confirm the outcome in the pass rates and held lots report and inspect the actor, timestamp and source revision.
- **M27.02-B** — Missing mandatory observations or a failed critical test blocks normal release. Verify the affected records and audit trail after this case.
- **M27.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `quality.inspection.approve`. Expect no disclosed record, no business update and a logged denial.

## Handoff control

Record the measuring instrument and last valid calibration for applicable sample results. Quarantine disputed results for review if the instrument later fails a check.

See [M27.05 · Instrument calibration](../Quality/Instrument-calibration.md).
