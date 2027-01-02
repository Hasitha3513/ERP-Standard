<!-- LK ERP submodule design -->
# M09.02 · VAT and invoice validation

[Tax overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Tax preparer** — Resolve supply and registration and maintain the supporting records in `vat_line`.
- **Review** — Tax reviewer handles exceptions and controlled decisions within the assigned scope.
- **Report** — VAT schedules and control differences. Filter by permitted organization, status and date. Drill through to `vat_record` and its source evidence.

## Workflow

1. Resolve supply and registration.
2. Classify lines.
3. Validate invoice format.
4. Record tax and adjustments.

**Business rule** — Recoverable input cannot exceed eligible input on a positive line. Original invoice references are mandatory for credits.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M09.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Tax preparer"]) --> S0["Resolve supply and registration"]
    S0 --> S1["Classify lines"]
    S1 --> S2["Validate invoice format"]
    S2 --> S3["Record tax and adjustments"]
    S3 --> R(["Review outcome M09.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `tax.vat_record`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Tax preparer, Tax reviewer | Only assigned records and permitted fields |
| `.create`, `.update` | Tax preparer | New or returned drafts only. System events remain append-only |
| `.submit` | Tax preparer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Tax reviewer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Tax service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Tax reviewer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Tax reviewer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `vat_record`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, vat_no)`.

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
| `vat_no` | text | Required | Vat no |
| `source_ref` | text | Required | Source ref |
| `tax_point` | date | Required | Tax point |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `supply_type` | text | Required | Supply type |
| `direction` | text | Required | Direction |
| `template_revision_id` | uuid | Required | FK → [template_revision](../Documents/Print-templates.md) |

### `vat_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, vat_record_id, line_no)`.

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
| `vat_record_id` | uuid | Required | FK → `vat_record` |
| `line_no` | integer | Required | Stable sequence within parent |
| `tax_rule_id` | uuid | Required | FK → [tax_rule](../Tax/Registrations-and-tax-rules.md) |
| `source_line` | text | Required | Source line |
| `taxable_base` | decimal(20,4) | Required | Taxable base |
| `tax` | decimal(20,4) | Required | Tax |
| `recoverable` | decimal(20,4) | Required | Recoverable |

## Dependencies and acceptance checks

- **References** — [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Documents · Print templates](../Documents/Print-templates.md), [Tax · Registrations and tax rules](../Tax/Registrations-and-tax-rules.md)
- **Used by** — No additional direct record links.
- **M09.02-A** — Run the workflow through “Record tax and adjustments”. Confirm the outcome in the vat schedules and control differences report and inspect the actor, timestamp and source revision.
- **M09.02-B** — Recoverable input cannot exceed eligible input on a positive line. Original invoice references are mandatory for credits. Verify the affected records and audit trail after this case.
- **M09.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `tax.vat_record.approve`. Expect no disclosed record, no business update and a logged denial.
