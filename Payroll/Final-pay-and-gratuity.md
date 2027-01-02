<!-- LK ERP submodule design -->
# M16.08 · Final pay and gratuity

[Payroll overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Payroll officer** — Verify service periods and maintain the supporting records in `termination_line`.
- **Review** — HR and finance reviewer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Final settlement breakdown. Filter by permitted organization, status and date. Drill through to `final_pay` and its source evidence.

## Workflow

1. Verify service periods.
2. Assess gratuity and leave.
3. Resolve authorized offsets.
4. Approve final run.

**Business rule** — Require explicit eligibility decision even when no benefit is payable. Reconcile earlier advances and late adjustments.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M16.08

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Payroll officer"]) --> S0["Verify service periods"]
    S0 --> S1["Assess gratuity and leave"]
    S1 --> S2["Resolve authorized offsets"]
    S2 --> S3["Approve final run"]
    S3 --> R(["Review outcome M16.08-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `payroll.final_pay`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Payroll officer, HR and finance reviewer | Only assigned records and permitted fields |
| `.create`, `.update` | Payroll officer | New or returned drafts only. System events remain append-only |
| `.submit` | Payroll officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | HR and finance reviewer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Payroll service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | HR and finance reviewer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized HR and finance reviewer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `final_pay.eligibility_reason`.

## Database tables and fields


### `final_pay`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, settlement_no)`.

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
| `settlement_no` | text | Required | Settlement no |
| `separation_id` | uuid | Required | FK → [separation](../HR/Offboarding.md) |
| `assessment_date` | date | Required | Assessment date |
| `service_days` | integer | Required | Service days |
| `eligibility_reason` | text | Required | Eligibility reason · Restricted |

### `termination_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, final_pay_id, line_no)`.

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
| `final_pay_id` | uuid | Required | FK → `final_pay` |
| `line_no` | integer | Required | Stable sequence within parent |
| `category` | text | Required | Category |
| `basis` | decimal(20,4) | Required | Basis |
| `amount` | decimal(20,4) | Required | Amount |
| `rule_ref` | text | Required | Rule ref |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [HR · Offboarding](../HR/Offboarding.md)
- **Used by** — No additional direct record links.
- **M16.08-A** — Run the workflow through “Approve final run”. Confirm the outcome in the final settlement breakdown report and inspect the actor, timestamp and source revision.
- **M16.08-B** — Require explicit eligibility decision even when no benefit is payable. Reconcile earlier advances and late adjustments. Verify the affected records and audit trail after this case.
- **M16.08-C** — Repeat a read outside the assigned scope and attempt an unauthorized `payroll.final_pay.approve`. Expect no disclosed record, no business update and a logged denial.
