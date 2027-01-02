<!-- LK ERP submodule design -->
# M03.07 · Pricing and currencies

[Master-Data overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Pricing officer** — Set currency and maintain the supporting records in `price_band`.
- **Review** — Sales manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Current prices and upcoming changes. Filter by permitted organization, status and date. Drill through to `price_list` and its source evidence.

## Workflow

1. Set currency.
2. Define quantity breaks.
3. Compare competing lists.
4. Activate prices.

**Business rule** — Select the highest applicable minimum quantity. Block tied active bands for one SKU and unit.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M03.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Pricing officer"]) --> S0["Set currency"]
    S0 --> S1["Define quantity breaks"]
    S1 --> S2["Compare competing lists"]
    S2 --> S3["Activate prices"]
    S3 --> R(["Review outcome M03.07-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `master_data.price_list`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Pricing officer, Sales manager | Only assigned records and permitted fields |
| `.create`, `.update` | Pricing officer | New or returned drafts only. System events remain append-only |
| `.submit` | Pricing officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Sales manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Master-Data service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Sales manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Sales manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `price_list`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, list_code)`.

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
| `list_code` | text | Required | List code |
| `currency` | text | Required | Currency |
| `customer_group` | text | Required | Customer group |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |

### `price_band`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, price_list_id, line_no)`.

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
| `price_list_id` | uuid | Required | FK → `price_list` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `unit_id` | uuid | Required | FK → [unit](../Master-Data/Units-and-conversions.md) |
| `minimum` | decimal(20,6) | Required | Minimum |
| `unit_price` | decimal(20,4) | Required | Unit price |

## Dependencies and acceptance checks

- **References** — [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Master-Data · Units and conversions](../Master-Data/Units-and-conversions.md)
- **Used by** — No additional direct record links.
- **M03.07-A** — Run the workflow through “Activate prices”. Confirm the outcome in the current prices and upcoming changes report and inspect the actor, timestamp and source revision.
- **M03.07-B** — Select the highest applicable minimum quantity. Block tied active bands for one SKU and unit. Verify the affected records and audit trail after this case.
- **M03.07-C** — Repeat a read outside the assigned scope and attempt an unauthorized `master_data.price_list.approve`. Expect no disclosed record, no business update and a logged denial.
