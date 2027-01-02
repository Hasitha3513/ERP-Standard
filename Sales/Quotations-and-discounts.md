<!-- LK ERP submodule design -->
# M18.01 · Quotations and discounts

[Sales overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Sales representative** — Select price list and maintain the supporting records in `quote_line`, `quote_approval`.
- **Review** — Sales manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Quote conversion and discount variance. Filter by permitted organization, status and date. Drill through to `quotation` and its source evidence.

## Workflow

1. Select price list.
2. Add items.
3. Apply permitted discounts.
4. Approve exceptions.
5. Issue revision.

**Business rule** — Reject expired acceptance and discounts above extended value. Keep accepted line prices immutable.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M18.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Sales representative"]) --> S0["Select price list"]
    S0 --> S1["Add items"]
    S1 --> S2["Apply permitted discounts"]
    S2 --> S3["Approve exceptions"]
    S3 --> S4["Issue revision"]
    S4 --> R(["Review outcome M18.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `sales.quotation`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Sales representative, Sales manager | Only assigned records and permitted fields |
| `.create`, `.update` | Sales representative | New or returned drafts only. System events remain append-only |
| `.submit` | Sales representative | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Sales manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Sales service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Sales manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Sales manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `quotation`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, quote_no, revision)`.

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
| `quote_no` | text | Required | Quote no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `opportunity_id` | uuid | Optional | FK → [opportunity](../CRM/Opportunities-and-pipeline.md) |
| `valid_until` | date | Required | Valid until |
| `currency` | text | Required | Currency |
| `revision` | integer | Required | Revision |

### `quote_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, quotation_id, line_no)`.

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
| `quotation_id` | uuid | Required | FK → `quotation` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `unit_price` | decimal(20,4) | Required | Unit price |
| `discount` | decimal(20,4) | Required | Discount |
| `tax_code` | text | Required | Tax code |

### `quote_approval`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, quotation_id, line_no)`.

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
| `quotation_id` | uuid | Required | FK → `quotation` |
| `line_no` | integer | Required | Stable sequence within parent |
| `revision` | integer | Required | Revision |
| `discount_total` | decimal(20,4) | Required | Discount total |
| `reason` | text | Required | Reason |
| `approved_by_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md), [CRM · Opportunities and pipeline](../CRM/Opportunities-and-pipeline.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md)
- **Used by** — [Sales · Orders and backorders](../Sales/Orders-and-backorders.md)
- **M18.01-A** — Run the workflow through “Issue revision”. Confirm the outcome in the quote conversion and discount variance report and inspect the actor, timestamp and source revision.
- **M18.01-B** — Reject expired acceptance and discounts above extended value. Keep accepted line prices immutable. Verify the affected records and audit trail after this case.
- **M18.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `sales.quotation.approve`. Expect no disclosed record, no business update and a logged denial.
