<!-- LK ERP submodule design -->
# M19.03 · Promotions and loyalty

[POS overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Promotions officer** — Define thresholds and maintain the supporting records in `reward_entry`.
- **Review** — Store manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Discount cost and point balances. Filter by permitted organization, status and date. Drill through to `promotion` and its source evidence.

## Workflow

1. Define thresholds.
2. Resolve competing offers.
3. Award points.
4. Reverse returned rewards.

**Business rule** — One receipt earns once. Exclusive promotions must not stack and returns cannot earn points.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M19.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Promotions officer"]) --> S0["Define thresholds"]
    S0 --> S1["Resolve competing offers"]
    S1 --> S2["Award points"]
    S2 --> S3["Reverse returned rewards"]
    S3 --> R(["Review outcome M19.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `pos.promotion`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Promotions officer, Store manager | Only assigned records and permitted fields |
| `.create`, `.update` | Promotions officer | New or returned drafts only. System events remain append-only |
| `.submit` | Promotions officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Store manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped POS service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Store manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Store manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `promotion`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, promo_code)`.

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
| `promo_code` | text | Required | Promo code |
| `starts_at` | timestamptz | Required | Starts at |
| `ends_at` | timestamptz | Required | Ends at |
| `priority` | integer | Required | Priority |
| `stacking` | boolean | Required | Stacking |

### `reward_entry`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, promotion_id, line_no)`.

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
| `promotion_id` | uuid | Required | FK → `promotion` |
| `line_no` | integer | Required | Stable sequence within parent |
| `party_id` | uuid | Optional | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `pos_sale_id` | uuid | Required | FK → [pos_sale](../POS/Scanning-and-checkout.md) |
| `reward_type` | text | Required | Reward type |
| `points` | decimal(20,6) | Required | Points |
| `value` | decimal(20,4) | Required | Value |

## Dependencies and acceptance checks

- **References** — [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [POS · Scanning and checkout](../POS/Scanning-and-checkout.md)
- **Used by** — No additional direct record links.
- **M19.03-A** — Run the workflow through “Reverse returned rewards”. Confirm the outcome in the discount cost and point balances report and inspect the actor, timestamp and source revision.
- **M19.03-B** — One receipt earns once. Exclusive promotions must not stack and returns cannot earn points. Verify the affected records and audit trail after this case.
- **M19.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `pos.promotion.approve`. Expect no disclosed record, no business update and a logged denial.
