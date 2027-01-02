<!-- LK ERP submodule design -->
# M09.05 · Income tax workpapers

[Tax overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Tax accountant** — Import signed profit and maintain the supporting records in `tax_adjustment`.
- **Review** — Tax reviewer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Profit to taxable income reconciliation. Filter by permitted organization, status and date. Drill through to `income_workpaper` and its source evidence.

## Workflow

1. Import signed profit.
2. Classify adjustments.
3. Derive taxable result.
4. Review provision.

**Business rule** — Require evidence for overrides and reconcile every adjustment to the approved accounts snapshot.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M09.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Tax accountant"]) --> S0["Import signed profit"]
    S0 --> S1["Classify adjustments"]
    S1 --> S2["Derive taxable result"]
    S2 --> S3["Review provision"]
    S3 --> R(["Review outcome M09.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `tax.income_workpaper`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Tax accountant, Tax reviewer | Only assigned records and permitted fields |
| `.create`, `.update` | Tax accountant | New or returned drafts only. System events remain append-only |
| `.submit` | Tax accountant | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Tax reviewer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Tax service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Tax reviewer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Tax reviewer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `income_workpaper`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, workpaper_no)`.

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
| `workpaper_no` | text | Required | Workpaper no |
| `year_end` | date | Required | Year end |
| `accounting_profit` | decimal(20,4) | Required | Accounting profit |
| `framework` | text | Required | Framework |

### `tax_adjustment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, income_workpaper_id, line_no)`.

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
| `income_workpaper_id` | uuid | Required | FK → `income_workpaper` |
| `line_no` | integer | Required | Stable sequence within parent |
| `category` | text | Required | Category |
| `source_ref` | text | Required | Source ref |
| `adjustment` | decimal(20,4) | Required | Adjustment |
| `reason` | text | Required | Reason |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md)
- **Used by** — No additional direct record links.
- **M09.05-A** — Run the workflow through “Review provision”. Confirm the outcome in the profit to taxable income reconciliation report and inspect the actor, timestamp and source revision.
- **M09.05-B** — Require evidence for overrides and reconcile every adjustment to the approved accounts snapshot. Verify the affected records and audit trail after this case.
- **M09.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `tax.income_workpaper.approve`. Expect no disclosed record, no business update and a logged denial.
