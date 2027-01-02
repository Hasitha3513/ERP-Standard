# M09.07 · Tax exceptions and amendments

[Tax overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Tax analyst** — Investigate inconsistent classification. Record the source, business context and supporting details.
- **Tax reviewer** — Record acceptance. Resolve disputed items with a documented decision.
- **Review queue** — Unresolved tax differences and amendment status. Show status, owner, affected source and unresolved differences.

## Workflow

1. Investigate inconsistent classification.
2. Quantify difference.
3. Determine affected period.
4. Review correction.
5. Record acceptance.

**Business rule** — Do not silently change filed schedules. Require current Sri Lanka source review for the relevant period.

## V2 activity · UC-M09.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Tax analyst"]) --> S0["Investigate inconsistent classification"]
    S0 --> S1["Quantify difference"]
    S1 --> S2["Determine affected period"]
    S2 --> S3["Review correction"]
    S3 --> S4["Record acceptance"]
    S4 --> R(["Review outcome M09.07-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `tax.tax_exception`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Tax analyst, Tax reviewer | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Tax analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Tax reviewer | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Tax service | Apply the authorized outcome once |
| `.reverse` | Tax reviewer | Request a linked correction where permitted |
| `.export` | Separately authorized Tax reviewer | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `tax_exception`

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
| `tax_registration_id` | uuid | Required | FK → [tax_registration](../Tax/Registrations-and-tax-rules.md) |
| `source_ref` | text | Required | Scoped source document or external reference |
| `detected_on` | date | Required | Detected on |
| `issue` | text | Required | Issue |

### `tax_resolution`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, tax_exception_id, line_no)`.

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
| `tax_exception_id` | uuid | Required | FK → `tax_exception` |
| `line_no` | integer | Required | Stable sequence within parent |
| `tax_return_id` | uuid | Optional | FK → [tax_return](../Tax/Returns-and-payments.md) |
| `tax_rule_id` | uuid | Optional | FK → [tax_rule](../Tax/Registrations-and-tax-rules.md) |
| `effect` | decimal(20,4) | Required | Effect |
| `evidence_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |
| `action` | text | Required | Action |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [tax_registration](../Tax/Registrations-and-tax-rules.md), [tax_return](../Tax/Returns-and-payments.md), [tax_rule](../Tax/Registrations-and-tax-rules.md)
- **M09.07-A** — A source credit is issued after filing. Preserve the original return and identify its approved adjustment route.
- **M09.07-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M09.07-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
