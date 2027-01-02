<!-- LK ERP submodule design -->
# M09.06 · Returns and payments

[Tax overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Tax preparer** — Compile schedules and maintain the supporting records in `filing_event`, `tax_return_line`.
- **Review** — Authorized filer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Filing calendar and unpaid liabilities. Filter by permitted organization, status and date. Drill through to `tax_return` and its source evidence.

## Workflow

1. Compile schedules.
2. Reconcile ledger.
3. Authorize return.
4. File.
5. Record receipt and payment.

**Business rule** — A generated file alone cannot mark a return filed. Amendments link to the prior accepted return.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M09.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Tax preparer"]) --> S0["Compile schedules"]
    S0 --> S1["Reconcile ledger"]
    S1 --> S2["Authorize return"]
    S2 --> S3["File"]
    S3 --> S4["Record receipt and payment"]
    S4 --> R(["Review outcome M09.06-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `tax.tax_return`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Tax preparer, Authorized filer | Only assigned records and permitted fields |
| `.create`, `.update` | Tax preparer | New or returned drafts only. System events remain append-only |
| `.submit` | Tax preparer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Authorized filer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Tax service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Authorized filer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Authorized filer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `tax_return`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, filing_no)`.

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
| `filing_no` | text | Required | Filing no |
| `tax_registration_id` | uuid | Required | FK → [tax_registration](../Tax/Registrations-and-tax-rules.md) |
| `period_from` | date | Required | Period from |
| `period_to` | date | Required | Period to |
| `due` | date | Required | Due |
| `supersedes_id` | uuid | Optional | FK → `tax_return` |

### `filing_event`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, tax_return_id, line_no)`.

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
| `tax_return_id` | uuid | Required | FK → `tax_return` |
| `line_no` | integer | Required | Stable sequence within parent |
| `event_type` | text | Required | Event type |
| `occurred_at` | timestamptz | Required | Occurred at |
| `acknowledgement` | text | Optional | Acknowledgement |
| `amount` | decimal(20,4) | Optional | Amount |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

### `tax_return_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, tax_return_id, line_no)`.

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
| `tax_return_id` | uuid | Required | FK → `tax_return` |
| `line_no` | integer | Required | Stable sequence within parent |
| `tax_rule_id` | uuid | Required | FK → [tax_rule](../Tax/Registrations-and-tax-rules.md) |
| `source_ref` | text | Required | Source ref |
| `basis` | decimal(20,4) | Required | Basis |
| `amount` | decimal(20,4) | Required | Amount |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Tax · Registrations and tax rules](../Tax/Registrations-and-tax-rules.md)
- **Used by** — No additional direct record links.
- **M09.06-A** — Run the workflow through “Record receipt and payment”. Confirm the outcome in the filing calendar and unpaid liabilities report and inspect the actor, timestamp and source revision.
- **M09.06-B** — A generated file alone cannot mark a return filed. Amendments link to the prior accepted return. Verify the affected records and audit trail after this case.
- **M09.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `tax.tax_return.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Tax · Tax exceptions and amendments](../Tax/Tax-exceptions-and-amendments.md)
