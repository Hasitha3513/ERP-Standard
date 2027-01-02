# M30.05 · Document discrepancies

[Trade overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Trade officer** — Compare packing list, invoice and shipment evidence. Record the source, business context and supporting details.
- **Trade manager** — Record clearance decision. Resolve disputed items with a documented decision.
- **Review queue** — Open trade document holds. Show status, owner, affected source and unresolved differences.

## Workflow

1. Compare packing list, invoice and shipment evidence.
2. Identify mismatch.
3. Request corrected evidence.
4. Record clearance decision.

**Business rule** — Do not infer external clearance from a corrected internal record.

## V2 activity · UC-M30.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Trade officer"]) --> S0["Compare packing list, invoice and shipment evidence"]
    S0 --> S1["Identify mismatch"]
    S1 --> S2["Request corrected evidence"]
    S2 --> S3["Record clearance decision"]
    S3 --> R(["Review outcome M30.05-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `trade.trade_discrepancy`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Trade officer, Trade manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Trade officer | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Trade manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Trade service | Apply the authorized outcome once |
| `.reverse` | Trade manager | Request a linked correction where permitted |
| `.export` | Separately authorized Trade manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `trade_discrepancy`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, case_no)`.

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
| `case_no` | text | Required | Case no |
| `shipment_id` | uuid | Required | FK → [shipment](../Trade/Shipments-and-tracking.md) |
| `discovered_on` | date | Required | Discovered on |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `document_check`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, trade_discrepancy_id, line_no)`.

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
| `trade_discrepancy_id` | uuid | Required | FK → `trade_discrepancy` |
| `line_no` | integer | Required | Stable sequence within parent |
| `document_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |
| `expected_value` | text | Required | Expected value |
| `observed_value` | text | Required | Observed value |
| `decision` | text | Required | Decision |
| `release_ref` | text | Optional | Release ref |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [membership](../Identity/Memberships.md), [shipment](../Trade/Shipments-and-tracking.md)
- **M30.05-A** — Packing list shows 12 cartons and transport evidence shows 11. Maintain the hold until resolved with evidence.
- **M30.05-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M30.05-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
