<!-- LK ERP submodule design -->
# M19.04 · Split tenders and vouchers

[POS overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Cashier** — Accept multiple tenders and maintain the supporting records in `pos_tender`, `voucher_use`.
- **Review** — Store manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Tender mix and unsettled card sales. Filter by permitted organization, status and date. Drill through to `pos_payment` and its source evidence.

## Workflow

1. Accept multiple tenders.
2. Confirm authorizations.
3. Compute cash change.
4. Reconcile receipt.

**Business rule** — Confirmed tenders less change must equal total. Prevent concurrent redemption of the same voucher balance.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M19.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Cashier"]) --> S0["Accept multiple tenders"]
    S0 --> S1["Confirm authorizations"]
    S1 --> S2["Compute cash change"]
    S2 --> S3["Reconcile receipt"]
    S3 --> R(["Review outcome M19.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `pos.pos_payment`.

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

Require explicit field access for `pos_tender.voucher_ref`, `voucher_use.voucher_token`.

## Database tables and fields


### `pos_payment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, payment_no)`.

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
| `payment_no` | text | Required | Payment no |
| `pos_sale_id` | uuid | Required | FK → [pos_sale](../POS/Scanning-and-checkout.md) |
| `amount_due` | decimal(20,4) | Required | Amount due |
| `change_due` | decimal(20,4) | Required | Change due |

### `pos_tender`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pos_payment_id, line_no)`.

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
| `pos_payment_id` | uuid | Required | FK → `pos_payment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `method` | text | Required | Method |
| `amount` | decimal(20,4) | Required | Amount |
| `provider_ref` | text | Optional | Provider ref |
| `voucher_ref` | text | Optional | Voucher ref · Restricted |
| `outcome` | text | Required | Outcome |

### `voucher_use`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pos_payment_id, line_no)`.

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
| `pos_payment_id` | uuid | Required | FK → `pos_payment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `voucher_token` | text | Required | Voucher token · Restricted |
| `amount` | decimal(20,4) | Required | Amount |
| `balance_after` | decimal(20,4) | Required | Balance after |
| `redeemed_at` | timestamptz | Required | Redeemed at |

## Dependencies and acceptance checks

- **References** — [POS · Scanning and checkout](../POS/Scanning-and-checkout.md)
- **Used by** — No additional direct record links.
- **M19.04-A** — Run the workflow through “Reconcile receipt”. Confirm the outcome in the tender mix and unsettled card sales report and inspect the actor, timestamp and source revision.
- **M19.04-B** — Confirmed tenders less change must equal total. Prevent concurrent redemption of the same voucher balance. Verify the affected records and audit trail after this case.
- **M19.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `pos.pos_payment.approve`. Expect no disclosed record, no business update and a logged denial.
