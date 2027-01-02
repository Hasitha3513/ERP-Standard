<!-- LK ERP submodule design -->
# M22.04 · Transfers and transit

[Inventory overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Stock clerk** — Request movement and maintain the supporting records in `transfer_line`.
- **Review** — Stock controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Transit ageing and discrepancies. Filter by permitted organization, status and date. Drill through to `stock_transfer` and its source evidence.

## Workflow

1. Request movement.
2. Dispatch to transit.
3. Count at destination.
4. Investigate differences.
5. Close.

**Business rule** — Sending 12 and receiving 11 leaves one in transit until resolved. Use reciprocal documents between companies.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M22.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Stock clerk"]) --> S0["Request movement"]
    S0 --> S1["Dispatch to transit"]
    S1 --> S2["Count at destination"]
    S2 --> S3["Investigate differences"]
    S3 --> S4["Close"]
    S4 --> R(["Review outcome M22.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `inventory.stock_transfer`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Stock clerk, Stock controller | Only assigned records and permitted fields |
| `.create`, `.update` | Stock clerk | New or returned drafts only. System events remain append-only |
| `.submit` | Stock clerk | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Stock controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Inventory service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Stock controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Stock controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `stock_transfer`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, transfer_no)`.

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
| `transfer_no` | text | Required | Transfer no |
| `origin_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `destination_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `dispatched_at` | timestamptz | Optional | Dispatched at |
| `received_at` | timestamptz | Optional | Received at |

### `transfer_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, stock_transfer_id, line_no)`.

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
| `stock_transfer_id` | uuid | Required | FK → `stock_transfer` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `lot_id` | uuid | Optional | FK → [lot](../Inventory/Lots-serials-and-expiry.md) |
| `sent` | decimal(20,6) | Required | Sent |
| `received` | decimal(20,6) | Required | Received |
| `loss` | decimal(20,6) | Required | Loss |

## Dependencies and acceptance checks

- **References** — [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — No additional direct record links.
- **M22.04-A** — Run the workflow through “Close”. Confirm the outcome in the transit ageing and discrepancies report and inspect the actor, timestamp and source revision.
- **M22.04-B** — Sending 12 and receiving 11 leaves one in transit until resolved. Use reciprocal documents between companies. Verify the affected records and audit trail after this case.
- **M22.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `inventory.stock_transfer.approve`. Expect no disclosed record, no business update and a logged denial.
