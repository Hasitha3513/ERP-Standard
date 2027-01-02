# M27.05 · Instrument calibration

[Quality overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Quality technician** — Identify measuring device. Record the source, business context and supporting details.
- **Quality manager** — Review affected inspections. Resolve disputed items with a documented decision.
- **Review queue** — Overdue calibration and affected inspection list. Show status, owner, affected source and unresolved differences.

## Workflow

1. Identify measuring device.
2. Schedule verification.
3. Capture result.
4. Restrict failed instruments.
5. Review affected inspections.

**Business rule** — A failed device requires review of measurements since the last confirmed valid check.

## V2 activity · UC-M27.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Quality technician"]) --> S0["Identify measuring device"]
    S0 --> S1["Schedule verification"]
    S1 --> S2["Capture result"]
    S2 --> S3["Restrict failed instruments"]
    S3 --> S4["Review affected inspections"]
    S4 --> R(["Review outcome M27.05-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `quality.instrument`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Quality technician, Quality manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Quality technician | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Quality manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Quality service | Apply the authorized outcome once |
| `.reverse` | Quality manager | Request a linked correction where permitted |
| `.export` | Separately authorized Quality manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `instrument`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, instrument_code)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `instrument_code` | text | Required | Instrument code |
| `equipment_id` | uuid | Required | FK → [equipment](../Maintenance/Equipment-meters.md) |
| `tolerance` | decimal(20,6) | Required | Tolerance |
| `unit_id` | uuid | Required | FK → [unit](../Master-Data/Units-and-conversions.md) |

### `calibration_result`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, instrument_id, line_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `instrument_id` | uuid | Required | FK → `instrument` |
| `line_no` | integer | Required | Stable sequence within parent |
| `checked_on` | date | Required | Checked on |
| `due` | date | Required | Due |
| `observed_error` | decimal(20,6) | Required | Observed error |
| `certificate_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |
| `outcome` | text | Required | Outcome |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [equipment](../Maintenance/Equipment-meters.md), [unit](../Master-Data/Units-and-conversions.md)
- **M27.05-A** — A device fails after four inspections. List all four for disposition and prevent new use until release.
- **M27.05-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M27.05-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
