<!-- LK ERP submodule design -->
# M30.01 · Shipments and tracking

[Trade overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Trade coordinator** — Book shipment and maintain the supporting records in `shipment_milestone`, `shipment_item`.
- **Review** — Trade manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Shipment status and delay days. Filter by permitted organization, status and date. Drill through to `shipment` and its source evidence.

## Workflow

1. Book shipment.
2. Confirm packing.
3. Track departure and arrival.
4. Record release.
5. Close file.

**Business rule** — Record evidence for each mandatory milestone and flag delayed arrivals affecting supply commitments.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M30.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Trade coordinator"]) --> S0["Book shipment"]
    S0 --> S1["Confirm packing"]
    S1 --> S2["Track departure and arrival"]
    S2 --> S3["Record release"]
    S3 --> S4["Close file"]
    S4 --> R(["Review outcome M30.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `trade.shipment`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Trade coordinator, Trade manager | Only assigned records and permitted fields |
| `.create`, `.update` | Trade coordinator | New or returned drafts only. System events remain append-only |
| `.submit` | Trade coordinator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Trade manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Trade service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Trade manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Trade manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `shipment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, shipment_no)`.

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
| `shipment_no` | text | Required | Shipment no |
| `direction` | text | Required | Direction |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `origin` | text | Required | Origin |
| `destination` | text | Required | Destination |
| `incoterm` | text | Required | Incoterm |
| `currency` | text | Required | Currency |

### `shipment_milestone`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, shipment_id, line_no)`.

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
| `shipment_id` | uuid | Required | FK → `shipment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `event_type` | text | Required | Event type |
| `planned_at` | timestamptz | Required | Planned at |
| `actual_at` | timestamptz | Optional | Actual at |
| `transport_ref` | text | Optional | Transport ref |
| `document_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

### `shipment_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, shipment_id, line_no)`.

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
| `shipment_id` | uuid | Required | FK → `shipment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `po_line_id` | uuid | Optional | FK → [po_line](../Procurement/Purchase-orders.md) |
| `sales_line_id` | uuid | Optional | FK → [sales_line](../Sales/Orders-and-backorders.md) |
| `container_code` | text | Optional | Container code |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Procurement · Purchase orders](../Procurement/Purchase-orders.md), [Sales · Orders and backorders](../Sales/Orders-and-backorders.md)
- **Used by** — [Trade · Customs and duties](../Trade/Customs-and-duties.md), [Trade · Landed costs](../Trade/Landed-costs.md), [Trade · Letters of credit and insurance](../Trade/Letters-of-credit-and-insurance.md)
- **M30.01-A** — Run the workflow through “Close file”. Confirm the outcome in the shipment status and delay days report and inspect the actor, timestamp and source revision.
- **M30.01-B** — Record evidence for each mandatory milestone and flag delayed arrivals affecting supply commitments. Verify the affected records and audit trail after this case.
- **M30.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `trade.shipment.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Trade · Document discrepancies](../Trade/Document-discrepancies.md)
