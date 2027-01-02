# M08.10 · Impairment and write-offs

[Accounts overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Credit analyst** — Review exposure. Record the source, business context and supporting details.
- **Controller** — Track write-off or recovery. Resolve disputed items with a documented decision.
- **Review queue** — Allowance movement, write-offs and recoveries. Show status, owner, affected source and unresolved differences.

## Workflow

1. Review exposure.
2. Estimate allowance under approved policy.
3. Authorize adjustment.
4. Track write-off or recovery.

**Business rule** — Distinguish estimates from balance removal and preserve original debt and subsequent recoveries.

## V2 activity · UC-M08.10

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Credit analyst"]) --> S0["Review exposure"]
    S0 --> S1["Estimate allowance under approved policy"]
    S1 --> S2["Authorize adjustment"]
    S2 --> D{"Recovery confirmed?"}
    D -->|Yes| Y(["Record recovery"])
    D -->|No| N(["Track authorized write-off"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `accounts.debt_assessment`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Credit analyst, Controller | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Credit analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Controller | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Accounts service | Apply the authorized outcome once |
| `.reverse` | Controller | Request a linked correction where permitted |
| `.export` | Separately authorized Controller | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

The reviewer authorizes the accounting treatment. Only the posting service may commit the approved journal.

## Database tables and fields

Proposed logical record definitions for future design review.

### `debt_assessment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, assessment_no)`.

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
| `assessment_no` | text | Required | Assessment no |
| `receivable_id` | uuid | Required | FK → [receivable](../Accounts/Receivables.md) |
| `assessed_on` | date | Required | Assessed on |
| `basis` | text | Required | Basis |
| `evidence_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |

### `debt_action`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, debt_assessment_id, line_no)`.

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
| `debt_assessment_id` | uuid | Required | FK → `debt_assessment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `kind` | text | Required | Kind |
| `proposed` | decimal(20,4) | Required | Proposed |
| `approved` | decimal(20,4) | Required | Approved |
| `journal_id` | uuid | Optional | FK → [journal](../Accounts/Journals-and-reversals.md) |
| `reason` | text | Required | Reason |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [journal](../Accounts/Journals-and-reversals.md), [receivable](../Accounts/Receivables.md)
- **M08.10-A** — A 2,000 allowance on 10,000 leaves gross open debt at 10,000. An authorized write-off needs a separate action.
- **M08.10-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M08.10-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
