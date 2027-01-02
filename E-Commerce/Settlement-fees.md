<!-- LK ERP submodule design -->
# M20.05 · Settlement fees

[E-Commerce overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Reconciliation officer** — Import payout and maintain the supporting records in `payout_line`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Channel margin and unreconciled payouts. Filter by permitted organization, status and date. Drill through to `payout` and its source evidence.

## Workflow

1. Import payout.
2. Match orders and refunds.
3. Recognize fees.
4. Match bank deposit.

**Business rule** — Gross less fees and refunds equals net for each simple line. Hold unexplained differences.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M20.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Reconciliation officer"]) --> S0["Import payout"]
    S0 --> S1["Match orders and refunds"]
    S1 --> S2["Recognize fees"]
    S2 --> S3["Match bank deposit"]
    S3 --> R(["Review outcome M20.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `e_commerce.payout`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Reconciliation officer, Controller | Only assigned records and permitted fields |
| `.create`, `.update` | Reconciliation officer | New or returned drafts only. System events remain append-only |
| `.submit` | Reconciliation officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped E-Commerce service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `payout`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, payout_no)`.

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
| `payout_no` | text | Required | Payout no |
| `channel_id` | uuid | Required | FK → [channel](../E-Commerce/Online-catalogue.md) |
| `paid_on` | date | Required | Paid on |
| `bank_ref` | text | Required | Bank ref |
| `amount` | decimal(20,4) | Required | Amount |

### `payout_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, payout_id, line_no)`.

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
| `payout_id` | uuid | Required | FK → `payout` |
| `line_no` | integer | Required | Stable sequence within parent |
| `channel_order_id` | uuid | Optional | FK → [channel_order](../E-Commerce/Marketplace-orders.md) |
| `gross` | decimal(20,4) | Required | Gross |
| `refund` | decimal(20,4) | Required | Refund |
| `fee` | decimal(20,4) | Required | Fee |
| `net` | decimal(20,4) | Required | Net |

## Dependencies and acceptance checks

- **References** — [E-Commerce · Online catalogue](../E-Commerce/Online-catalogue.md), [E-Commerce · Marketplace orders](../E-Commerce/Marketplace-orders.md)
- **Used by** — No additional direct record links.
- **M20.05-A** — Run the workflow through “Match bank deposit”. Confirm the outcome in the channel margin and unreconciled payouts report and inspect the actor, timestamp and source revision.
- **M20.05-B** — Gross less fees and refunds equals net for each simple line. Hold unexplained differences. Verify the affected records and audit trail after this case.
- **M20.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `e_commerce.payout.approve`. Expect no disclosed record, no business update and a logged denial.
