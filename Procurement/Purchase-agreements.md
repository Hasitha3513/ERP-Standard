<!-- LK ERP submodule design -->
# M21.04 · Purchase agreements

[Procurement overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Buyer** — Negotiate terms and maintain the supporting records in `purchase_rate`.
- **Review** — Procurement manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Contract utilization and price compliance. Filter by permitted organization, status and date. Drill through to `purchase_agreement` and its source evidence.

## Workflow

1. Negotiate terms.
2. Verify award.
3. Sign agreement.
4. Release call-offs.
5. Monitor expiry.

**Business rule** — Do not consume a rate outside its validity. Include open orders when checking value ceiling.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M21.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Buyer"]) --> S0["Negotiate terms"]
    S0 --> S1["Verify award"]
    S1 --> S2["Sign agreement"]
    S2 --> S3["Release call-offs"]
    S3 --> S4["Monitor expiry"]
    S4 --> R(["Review outcome M21.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `procurement.purchase_agreement`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Buyer, Procurement manager | Only assigned records and permitted fields |
| `.create`, `.update` | Buyer | New or returned drafts only. System events remain append-only |
| `.submit` | Buyer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Procurement manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Procurement service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Procurement manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Procurement manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `purchase_agreement`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, agreement_no)`.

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
| `agreement_no` | text | Required | Agreement no |
| `supplier_profile_id` | uuid | Required | FK → [supplier_profile](../Procurement/Supplier-qualification.md) |
| `starts` | date | Required | Starts |
| `ends` | date | Required | Ends |
| `ceiling` | decimal(20,4) | Required | Ceiling |
| `currency` | text | Required | Currency |

### `purchase_rate`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, purchase_agreement_id, line_no)`.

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
| `purchase_agreement_id` | uuid | Required | FK → `purchase_agreement` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `unit_id` | uuid | Required | FK → [unit](../Master-Data/Units-and-conversions.md) |
| `price` | decimal(20,4) | Required | Price |
| `min_order` | decimal(20,6) | Required | Min order |
| `lead_days` | integer | Required | Lead days |

## Dependencies and acceptance checks

- **References** — [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Procurement · Supplier qualification](../Procurement/Supplier-qualification.md), [Master-Data · Units and conversions](../Master-Data/Units-and-conversions.md)
- **Used by** — [Procurement · Purchase orders](../Procurement/Purchase-orders.md)
- **M21.04-A** — Run the workflow through “Monitor expiry”. Confirm the outcome in the contract utilization and price compliance report and inspect the actor, timestamp and source revision.
- **M21.04-B** — Do not consume a rate outside its validity. Include open orders when checking value ceiling. Verify the affected records and audit trail after this case.
- **M21.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `procurement.purchase_agreement.approve`. Expect no disclosed record, no business update and a logged denial.
