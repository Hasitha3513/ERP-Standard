# M12.06 · Physical inventory and missing assets

[Assets overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Asset verifier** — Freeze expected register. Record the source, business context and supporting details.
- **Asset manager** — Approve corrections. Resolve disputed items with a documented decision.
- **Review queue** — Missing, unexpected and misplaced assets. Show status, owner, affected source and unresolved differences.

## Workflow

1. Freeze expected register.
2. Scan tags.
3. Compare location and custody.
4. Investigate missing items.
5. Approve corrections.

**Business rule** — A missing scan alone cannot trigger disposal. Deduplicate repeat scans.

## V2 activity · UC-M12.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Asset verifier"]) --> S0["Freeze expected register"]
    S0 --> S1["Scan tags"]
    S1 --> S2["Compare location and custody"]
    S2 --> S3["Investigate missing items"]
    S3 --> S4["Approve corrections"]
    S4 --> R(["Review outcome M12.06-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `assets.asset_survey`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Asset verifier, Asset manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Asset verifier | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Asset manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Assets service | Apply the authorized outcome once |
| `.reverse` | Asset manager | Request a linked correction where permitted |
| `.export` | Separately authorized Asset manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `asset_survey`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, survey_no)`.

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
| `survey_no` | text | Required | Survey no |
| `cutoff` | date | Required | Cutoff |
| `site_ref` | text | Required | Site ref |
| `lead_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `survey_scan`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, asset_survey_id, line_no)`.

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
| `asset_survey_id` | uuid | Required | FK → `asset_survey` |
| `line_no` | integer | Required | Stable sequence within parent |
| `asset_id` | uuid | Required | FK → [asset](../Assets/Capitalization-and-asset-register.md) |
| `observed_at` | timestamptz | Required | Observed at |
| `observed_location` | text | Required | Observed location |
| `condition` | text | Required | Condition |
| `discrepancy` | text | Optional | Discrepancy |

## Dependencies and acceptance checks

- **References** — [asset](../Assets/Capitalization-and-asset-register.md), [membership](../Identity/Memberships.md)
- **M12.06-A** — 100 expected tags, 97 distinct expected tags seen and one unknown tag give three missing and one unidentified.
- **M12.06-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M12.06-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
