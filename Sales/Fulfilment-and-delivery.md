<!-- LK ERP submodule design -->
# M18.05 · Fulfilment and delivery

[Sales overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Dispatch clerk** — Release pick and maintain the supporting records in `fulfilment_line`.
- **Review** — Dispatch supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Delivery exceptions and order progress. Filter by permitted organization, status and date. Drill through to `fulfilment` and its source evidence.

## Workflow

1. Release pick.
2. Verify pack.
3. Handover goods.
4. Record delivery outcome.
5. Resolve shortage.

**Business rule** — Cumulative accepted quantity cannot exceed shipment. Return unresolved stock through the transit register.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M18.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Dispatch clerk"]) --> S0["Release pick"]
    S0 --> S1["Verify pack"]
    S1 --> S2["Handover goods"]
    S2 --> S3["Record delivery outcome"]
    S3 --> S4["Resolve shortage"]
    S4 --> R(["Review outcome M18.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `sales.fulfilment`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Dispatch clerk, Dispatch supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Dispatch clerk | New or returned drafts only. System events remain append-only |
| `.submit` | Dispatch clerk | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Dispatch supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Sales service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Dispatch supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Dispatch supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `fulfilment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, dispatch_no)`.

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
| `dispatch_no` | text | Required | Dispatch no |
| `sales_order_id` | uuid | Required | FK → [sales_order](../Sales/Orders-and-backorders.md) |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `promised_on` | date | Required | Promised on |
| `ship_to_id` | uuid | Required | FK → [party_address](../Master-Data/Parties-and-addresses.md) |

### `fulfilment_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, fulfilment_id, line_no)`.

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
| `fulfilment_id` | uuid | Required | FK → `fulfilment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `sales_line_id` | uuid | Required | FK → [sales_line](../Sales/Orders-and-backorders.md) |
| `staged` | decimal(20,6) | Required | Staged |
| `shipped` | decimal(20,6) | Required | Shipped |
| `accepted` | decimal(20,6) | Required | Accepted |
| `returned` | decimal(20,6) | Required | Returned |

## Dependencies and acceptance checks

- **References** — [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Sales · Orders and backorders](../Sales/Orders-and-backorders.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — [Transport · Proof of delivery](../Transport/Proof-of-delivery.md), [Warehouse · Packing and staging](../Warehouse/Packing-and-staging.md), [Warehouse · Picking waves](../Warehouse/Picking-waves.md), [Sales · Customer invoicing](../Sales/Customer-invoicing.md)
- **M18.05-A** — Run the workflow through “Resolve shortage”. Confirm the outcome in the delivery exceptions and order progress report and inspect the actor, timestamp and source revision.
- **M18.05-B** — Cumulative accepted quantity cannot exceed shipment. Return unresolved stock through the transit register. Verify the affected records and audit trail after this case.
- **M18.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `sales.fulfilment.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Warehouse · Cross docking](../Warehouse/Cross-docking.md)
