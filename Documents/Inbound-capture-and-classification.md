# M05.05 · Inbound capture and classification

[Documents overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Capture operator** — Scan incoming file. Record the source, business context and supporting details.
- **Records reviewer** — Correct and route. Resolve disputed items with a documented decision.
- **Review queue** — Recognition exceptions and review workload. Show status, owner, affected source and unresolved differences.

## Workflow

1. Scan incoming file.
2. Suggest document type and values.
3. Compare with original.
4. Correct and route.

**Business rule** — Recognition results are suggestions. Never treat extracted bank details as verified.

## V2 activity · UC-M05.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Capture operator"]) --> S0["Scan incoming file"]
    S0 --> S1["Suggest document type and values"]
    S1 --> S2["Compare with original"]
    S2 --> S3["Correct and route"]
    S3 --> R(["Review outcome M05.05-A"])
```

## Permissions

Scope — Selected tenant, narrowed to the organizational scope of the source record. Permission prefix — `documents.capture_batch`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Capture operator, Records reviewer | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Capture operator | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Records reviewer | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Documents service | Apply the authorized outcome once |
| `.reverse` | Records reviewer | Request a linked correction where permitted |
| `.export` | Separately authorized Records reviewer | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review. Separate field access is required for `captured_value.proposed_value`.

## Database tables and fields

Proposed logical record definitions for future design review.

### `capture_batch`

Primary key `(tenant_id, id)`. Unique `(tenant_id, batch_no)`.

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
| `batch_no` | text | Required | Batch no |
| `channel` | text | Required | Channel |
| `received_at` | timestamptz | Required | Received at |
| `source_ref` | text | Required | Scoped source document or external reference |

### `captured_value`

Primary key `(tenant_id, id)`. Unique `(tenant_id, capture_batch_id, line_no)`.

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
| `capture_batch_id` | uuid | Required | FK → `capture_batch` |
| `line_no` | integer | Required | Stable sequence within parent |
| `document_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |
| `field_name` | text | Required | Field name |
| `proposed_value` | text | Required | Proposed value · Restricted |
| `confidence` | decimal(20,10) | Required | Confidence |
| `verified` | boolean | Required | Verified |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md)
- **M05.05-A** — A total of 18,000 is read as 13,000. Hold until source comparison and retain correction evidence.
- **M05.05-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M05.05-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
