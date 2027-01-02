<!-- LK ERP submodule design -->
# M26.06 · Subcontracting

[Manufacturing overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Production buyer** — Send owned materials and maintain the supporting records in `subcontract_move`.
- **Review** — Production manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Materials at subcontractors. Filter by permitted organization, status and date. Drill through to `subcontract` and its source evidence.

## Workflow

1. Send owned materials.
2. Track external custody.
3. Receive output.
4. Match service charge.
5. Reconcile residuals.

**Business rule** — Materials sent remain owned until consumed or otherwise resolved. Keep subcontractor stock separate from purchases.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M26.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Production buyer"]) --> S0["Send owned materials"]
    S0 --> S1["Track external custody"]
    S1 --> S2["Receive output"]
    S2 --> S3["Match service charge"]
    S3 --> S4["Reconcile residuals"]
    S4 --> R(["Review outcome M26.06-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `manufacturing.subcontract`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Production buyer, Production manager | Only assigned records and permitted fields |
| `.create`, `.update` | Production buyer | New or returned drafts only. System events remain append-only |
| `.submit` | Production buyer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Production manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Manufacturing service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Production manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Production manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `subcontract`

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
| `production_order_id` | uuid | Required | FK → [production_order](../Manufacturing/Work-orders-and-consumption.md) |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `purchase_order_id` | uuid | Required | FK → [purchase_order](../Procurement/Purchase-orders.md) |
| `due` | date | Required | Due |

### `subcontract_move`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, subcontract_id, line_no)`.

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
| `subcontract_id` | uuid | Required | FK → `subcontract` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `sent` | decimal(20,6) | Required | Sent |
| `returned` | decimal(20,6) | Required | Returned |
| `consumed` | decimal(20,6) | Required | Consumed |
| `rejected` | decimal(20,6) | Required | Rejected |
| `reference` | text | Required | Reference |

## Dependencies and acceptance checks

- **References** — [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Manufacturing · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md), [Procurement · Purchase orders](../Procurement/Purchase-orders.md)
- **Used by** — No additional direct record links.
- **M26.06-A** — Run the workflow through “Reconcile residuals”. Confirm the outcome in the materials at subcontractors report and inspect the actor, timestamp and source revision.
- **M26.06-B** — Materials sent remain owned until consumed or otherwise resolved. Keep subcontractor stock separate from purchases. Verify the affected records and audit trail after this case.
- **M26.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `manufacturing.subcontract.approve`. Expect no disclosed record, no business update and a logged denial.
