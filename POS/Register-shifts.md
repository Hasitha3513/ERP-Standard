<!-- LK ERP submodule design -->
# M19.01 · Register shifts

[POS overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Cashier** — Assign drawer and maintain the supporting records in `cash_count`.
- **Review** — Store manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Till overage and shortage. Filter by permitted organization, status and date. Drill through to `till_shift` and its source evidence.

## Workflow

1. Assign drawer.
2. Count opening float.
3. Record cash movements.
4. Blind count.
5. Sign variance.

**Business rule** — Allow one open shift per register. Compare counted cash against opening plus receipts less payouts.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M19.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Cashier"]) --> S0["Assign drawer"]
    S0 --> S1["Count opening float"]
    S1 --> S2["Record cash movements"]
    S2 --> S3["Blind count"]
    S3 --> S4["Sign variance"]
    S4 --> R(["Review outcome M19.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `pos.till_shift`.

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

## Database tables and fields


### `till_shift`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, shift_no)`.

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
| `shift_no` | text | Required | Shift no |
| `register_code` | text | Required | Register code |
| `cashier_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `opened_at` | timestamptz | Required | Opened at |
| `opening_cash` | decimal(20,4) | Required | Opening cash |
| `closed_at` | timestamptz | Optional | Closed at |

### `cash_count`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, till_shift_id, line_no)`.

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
| `till_shift_id` | uuid | Required | FK → `till_shift` |
| `line_no` | integer | Required | Stable sequence within parent |
| `denomination` | decimal(20,4) | Required | Denomination |
| `quantity` | integer | Required | Quantity |
| `counted_at` | timestamptz | Required | Counted at |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — [POS · Refunds and voids](../POS/Refunds-and-voids.md), [POS · Scanning and checkout](../POS/Scanning-and-checkout.md)
- **M19.01-A** — Run the workflow through “Sign variance”. Confirm the outcome in the till overage and shortage report and inspect the actor, timestamp and source revision.
- **M19.01-B** — Allow one open shift per register. Compare counted cash against opening plus receipts less payouts. Verify the affected records and audit trail after this case.
- **M19.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `pos.till_shift.approve`. Expect no disclosed record, no business update and a logged denial.
