<!-- LK ERP submodule design -->
# M19.05 · Refunds and voids

[POS overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Cashier** — Locate original receipt and maintain the supporting records in `refund_item`.
- **Review** — Store manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Refunds and voids by cashier. Filter by permitted organization, status and date. Drill through to `pos_refund` and its source evidence.

## Workflow

1. Locate original receipt.
2. Verify eligible lines.
3. Authorize reversal.
4. Return funds.
5. Update stock.

**Business rule** — A void cancels an unfinished basket only. Finalized sales require a linked refund with original tender controls.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M19.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Cashier"]) --> S0["Locate original receipt"]
    S0 --> S1["Verify eligible lines"]
    S1 --> S2["Authorize reversal"]
    S2 --> S3["Return funds"]
    S3 --> S4["Update stock"]
    S4 --> R(["Review outcome M19.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `pos.pos_refund`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Cashier, Store manager | Only assigned records and permitted fields |
| `.create`, `.update` | Cashier | New or returned drafts only. System events remain append-only |
| `.submit` | Cashier | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Store manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped POS service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Store manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Store manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

The original cashier may initiate the request. The manager must review the original quantities, prior refunds and payment destination.

## Database tables and fields


### `pos_refund`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, refund_no)`.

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
| `refund_no` | text | Required | Refund no |
| `pos_sale_id` | uuid | Required | FK → [pos_sale](../POS/Scanning-and-checkout.md) |
| `till_shift_id` | uuid | Required | FK → [till_shift](../POS/Register-shifts.md) |
| `reason` | text | Required | Reason |
| `method` | text | Required | Method |

### `refund_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pos_refund_id, line_no)`.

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
| `pos_refund_id` | uuid | Required | FK → `pos_refund` |
| `line_no` | integer | Required | Stable sequence within parent |
| `pos_item_id` | uuid | Required | FK → [pos_item](../POS/Scanning-and-checkout.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `amount` | decimal(20,4) | Required | Amount |
| `restock` | boolean | Required | Restock |

## Dependencies and acceptance checks

- **References** — [POS · Scanning and checkout](../POS/Scanning-and-checkout.md), [POS · Register shifts](../POS/Register-shifts.md)
- **Used by** — No additional direct record links.
- **M19.05-A** — Run the workflow through “Update stock”. Confirm the outcome in the refunds and voids by cashier report and inspect the actor, timestamp and source revision.
- **M19.05-B** — A void cancels an unfinished basket only. Finalized sales require a linked refund with original tender controls. Verify the affected records and audit trail after this case.
- **M19.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `pos.pos_refund.approve`. Expect no disclosed record, no business update and a logged denial.
