<!-- LK ERP submodule design -->
# M09.03 · SSCL assessment

[Tax overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Tax preparer** — Group turnover by activity and maintain the supporting records in `levy_base`.
- **Review** — Tax reviewer handles exceptions and controlled decisions within the assigned scope.
- **Report** — SSCL turnover bridge. Filter by permitted organization, status and date. Drill through to `levy_assessment` and its source evidence.

## Workflow

1. Group turnover by activity.
2. Verify exclusions.
3. Apply effective basis.
4. Reconcile levy.

**Business rule** — Prevent the same turnover line entering two activity buckets. Keep exclusions traceable to source documents.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M09.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Tax preparer"]) --> S0["Group turnover by activity"]
    S0 --> S1["Verify exclusions"]
    S1 --> S2["Apply effective basis"]
    S2 --> S3["Reconcile levy"]
    S3 --> R(["Review outcome M09.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `tax.levy_assessment`.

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


### `levy_assessment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, assessment_no)`.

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
| `assessment_no` | text | Required | Assessment no |
| `tax_registration_id` | uuid | Required | FK → [tax_registration](../Tax/Registrations-and-tax-rules.md) |
| `period_start` | date | Required | Period start |
| `period_end` | date | Required | Period end |

### `levy_base`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, levy_assessment_id, line_no)`.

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
| `levy_assessment_id` | uuid | Required | FK → `levy_assessment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `activity` | text | Required | Activity |
| `tax_rule_id` | uuid | Required | FK → [tax_rule](../Tax/Registrations-and-tax-rules.md) |
| `turnover` | decimal(20,4) | Required | Turnover |
| `excluded` | decimal(20,4) | Required | Excluded |
| `assessable` | decimal(20,4) | Required | Assessable |
| `levy` | decimal(20,4) | Required | Levy |

## Dependencies and acceptance checks

- **References** — [Tax · Registrations and tax rules](../Tax/Registrations-and-tax-rules.md)
- **Used by** — No additional direct record links.
- **M09.03-A** — Run the workflow through “Reconcile levy”. Confirm the outcome in the sscl turnover bridge report and inspect the actor, timestamp and source revision.
- **M09.03-B** — Prevent the same turnover line entering two activity buckets. Keep exclusions traceable to source documents. Verify the affected records and audit trail after this case.
- **M09.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `tax.levy_assessment.approve`. Expect no disclosed record, no business update and a logged denial.
