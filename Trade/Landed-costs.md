<!-- LK ERP submodule design -->
# M30.04 · Landed costs

[Trade overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Cost accountant** — Collect eligible charges and maintain the supporting records in `landed_allocation`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Landed unit cost and late adjustments. Filter by permitted organization, status and date. Drill through to `landed_charge` and its source evidence.

## Workflow

1. Collect eligible charges.
2. Choose weight, volume or value.
3. Calculate shares.
4. Assign residual.
5. Post adjustment.

**Business rule** — Reject zero total allocation driver. Total distributed value must equal converted charge including rounding.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M30.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Cost accountant"]) --> S0["Collect eligible charges"]
    S0 --> S1["Choose weight, volume or value"]
    S1 --> S2["Calculate shares"]
    S2 --> S3["Assign residual"]
    S3 --> S4["Post adjustment"]
    S4 --> R(["Review outcome M30.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `trade.landed_charge`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Cost accountant, Controller | Only assigned records and permitted fields |
| `.create`, `.update` | Cost accountant | New or returned drafts only. System events remain append-only |
| `.submit` | Cost accountant | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Trade service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `landed_charge`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, charge_no)`.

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
| `charge_no` | text | Required | Charge no |
| `shipment_id` | uuid | Required | FK → [shipment](../Trade/Shipments-and-tracking.md) |
| `kind` | text | Required | Kind |
| `amount` | decimal(20,4) | Required | Amount |
| `allocation_basis` | text | Required | Allocation basis |
| `currency` | text | Required | Currency |
| `fx` | decimal(20,10) | Required | Fx |

### `landed_allocation`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, landed_charge_id, line_no)`.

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
| `landed_charge_id` | uuid | Required | FK → `landed_charge` |
| `line_no` | integer | Required | Stable sequence within parent |
| `grn_line_id` | uuid | Required | FK → [grn_line](../Procurement/Goods-receipts.md) |
| `driver_value` | decimal(20,6) | Required | Driver value |
| `allocated` | decimal(20,4) | Required | Allocated |
| `sold_share` | decimal(20,4) | Required | Sold share |
| `journal_id` | uuid | Optional | FK → [journal](../Accounts/Journals-and-reversals.md) |

## Dependencies and acceptance checks

- **References** — [Procurement · Goods receipts](../Procurement/Goods-receipts.md), [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md), [Trade · Shipments and tracking](../Trade/Shipments-and-tracking.md)
- **Used by** — No additional direct record links.
- **M30.04-A** — Run the workflow through “Post adjustment”. Confirm the outcome in the landed unit cost and late adjustments report and inspect the actor, timestamp and source revision.
- **M30.04-B** — Reject zero total allocation driver. Total distributed value must equal converted charge including rounding. Verify the affected records and audit trail after this case.
- **M30.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `trade.landed_charge.approve`. Expect no disclosed record, no business update and a logged denial.
