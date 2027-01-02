# M10.09 · Bank guarantees

[Treasury overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Treasury officer** — Record facility terms. Record the source, business context and supporting details.
- **Treasurer** — Verify claim, extension or release. Resolve disputed items with a documented decision.
- **Review queue** — Outstanding guarantees and renewal dates. Show status, owner, affected source and unresolved differences.

## Workflow

1. Record facility terms.
2. Reserve approved exposure.
3. Monitor expiry.
4. Verify claim, extension or release.

**Business rule** — An expiry reminder is not release evidence. Keep contingent exposure separate from cash transfers.

## V2 activity · UC-M10.09

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Treasury officer"]) --> S0["Record facility terms"]
    S0 --> S1["Reserve approved exposure"]
    S1 --> S2["Monitor expiry"]
    S2 --> S3["Verify claim, extension or release"]
    S3 --> R(["Review outcome M10.09-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `treasury.bank_guarantee`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Treasury officer, Treasurer | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Treasury officer | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Treasurer | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Treasury service | Apply the authorized outcome once |
| `.reverse` | Treasurer | Request a linked correction where permitted |
| `.export` | Separately authorized Treasurer | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `bank_guarantee`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, guarantee_no)`.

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
| `guarantee_no` | text | Required | Guarantee no |
| `bank_account_id` | uuid | Required | FK → [bank_account](../Treasury/Bank-accounts-and-beneficiaries.md) |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `purpose` | text | Required | Purpose |
| `amount` | decimal(20,4) | Required | Amount |
| `currency` | text | Required | Currency |
| `expires` | date | Required | Expires |

### `guarantee_event`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, bank_guarantee_id, line_no)`.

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
| `bank_guarantee_id` | uuid | Required | FK → `bank_guarantee` |
| `line_no` | integer | Required | Stable sequence within parent |
| `kind` | text | Required | Kind |
| `occurred_on` | date | Required | Occurred on |
| `amount` | decimal(20,4) | Required | Amount |
| `evidence_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [bank_account](../Treasury/Bank-accounts-and-beneficiaries.md), [document](../Documents/Attachments-and-versions.md), [party](../Master-Data/Parties-and-addresses.md)
- **M10.09-A** — A 100,000 guarantee partially released by 40,000 leaves 60,000 tracked against the facility.
- **M10.09-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M10.09-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
