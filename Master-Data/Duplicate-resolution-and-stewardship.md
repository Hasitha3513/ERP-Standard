# M03.11 · Duplicate resolution and stewardship

[Master-Data overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Data steward** — Compare candidates. Record the source, business context and supporting details.
- **Independent data owner** — Reconcile downstream references. Resolve disputed items with a documented decision.
- **Review queue** — Unresolved duplicates and alias history. Show status, owner, affected source and unresolved differences.

## Workflow

1. Compare candidates.
2. Inspect open documents.
3. Verify identity.
4. Approve aliases.
5. Reconcile downstream references.

**Business rule** — Do not merge on name or phone alone. Preserve original issued names, bank verification and old IDs.

## V2 activity · UC-M03.11

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Data steward"]) --> S0["Compare candidates"]
    S0 --> S1["Inspect open documents"]
    S1 --> S2["Verify identity"]
    S2 --> S3["Approve aliases"]
    S3 --> S4["Reconcile downstream references"]
    S4 --> R(["Review outcome M03.11-A"])
```

## Permissions

Scope — Selected tenant, narrowed to the organizational scope of the source record. Permission prefix — `master_data.merge_case`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Data steward, Independent data owner | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Data steward | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Independent data owner | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Master-Data service | Apply the authorized outcome once |
| `.reverse` | Independent data owner | Request a linked correction where permitted |
| `.export` | Separately authorized Independent data owner | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review. Separate field access is required for `merge_alias.previous_name`.

## Database tables and fields

Proposed logical record definitions for future design review.

### `merge_case`

Primary key `(tenant_id, id)`. Unique `(tenant_id, case_no)`.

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
| `case_no` | text | Required | Case no |
| `survivor_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `duplicate_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `confidence` | decimal(20,10) | Required | Confidence |
| `reason` | text | Required | Reason |

### `merge_alias`

Primary key `(tenant_id, id)`. Unique `(tenant_id, merge_case_id, line_no)`.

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
| `merge_case_id` | uuid | Required | FK → `merge_case` |
| `line_no` | integer | Required | Stable sequence within parent |
| `source_system` | text | Required | Source system |
| `legacy_key` | text | Required | Legacy key |
| `previous_name` | text | Required | Previous name · Restricted |
| `verified_at` | timestamptz | Required | Verified at |

## Dependencies and acceptance checks

- **References** — [party](../Master-Data/Parties-and-addresses.md)
- **M03.11-A** — Two suppliers share a contact number but have different registration evidence. Reject automatic consolidation.
- **M03.11-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M03.11-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
