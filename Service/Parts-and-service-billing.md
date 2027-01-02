<!-- LK ERP submodule design -->
# M29.04 · Parts and service billing

[Service overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Service technician** — Record labour and parts and maintain the supporting records in `service_charge`.
- **Review** — Service manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Warranty cost and service margin. Filter by permitted organization, status and date. Drill through to `service_job` and its source evidence.

## Workflow

1. Record labour and parts.
2. Apply coverage.
3. Review charges.
4. Obtain acceptance.
5. Invoice uncovered work.

**Business rule** — Covered parts still consume stock but cannot generate customer charges. Avoid duplicate billing across visits.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M29.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Service technician"]) --> S0["Record labour and parts"]
    S0 --> S1["Apply coverage"]
    S1 --> S2["Review charges"]
    S2 --> S3["Obtain acceptance"]
    S3 --> S4["Invoice uncovered work"]
    S4 --> R(["Review outcome M29.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `service.service_job`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Service technician, Service manager | Only assigned records and permitted fields |
| `.create`, `.update` | Service technician | New or returned drafts only. System events remain append-only |
| `.submit` | Service technician | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Service manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Service service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Service manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Service manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

The assigned technician records work. Customers can confirm their own job sheet without access to internal cost lines.

## Database tables and fields


### `service_job`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, job_no)`.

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
| `job_no` | text | Required | Job no |
| `field_visit_id` | uuid | Required | FK → [field_visit](../Service/Field-visits-and-dispatch.md) |
| `signoff_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `sales_invoice_id` | uuid | Optional | FK → [sales_invoice](../Sales/Customer-invoicing.md) |

### `service_charge`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, service_job_id, line_no)`.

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
| `service_job_id` | uuid | Required | FK → `service_job` |
| `line_no` | integer | Required | Stable sequence within parent |
| `category` | text | Required | Category |
| `stock_line_id` | uuid | Optional | FK → [stock_line](../Inventory/Stock-ledger.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `rate` | decimal(20,4) | Required | Rate |
| `covered` | boolean | Required | Covered |
| `customer_amount` | decimal(20,4) | Required | Customer amount |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Service · Field visits and dispatch](../Service/Field-visits-and-dispatch.md), [Sales · Customer invoicing](../Sales/Customer-invoicing.md), [Inventory · Stock ledger](../Inventory/Stock-ledger.md)
- **Used by** — No additional direct record links.
- **M29.04-A** — Run the workflow through “Invoice uncovered work”. Confirm the outcome in the warranty cost and service margin report and inspect the actor, timestamp and source revision.
- **M29.04-B** — Covered parts still consume stock but cannot generate customer charges. Avoid duplicate billing across visits. Verify the affected records and audit trail after this case.
- **M29.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `service.service_job.approve`. Expect no disclosed record, no business update and a logged denial.
