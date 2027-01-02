<!-- LK ERP submodule design -->
# M30.03 · Customs and duties

[Trade overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Trade coordinator** — Collect commercial evidence and maintain the supporting records in `declaration_line`.
- **Review** — Trade reviewer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Duty summary and pending entries. Filter by permitted organization, status and date. Drill through to `customs_entry` and its source evidence.

## Workflow

1. Collect commercial evidence.
2. Verify classification.
3. Submit declaration.
4. Record assessed charges.
5. Confirm clearance.

**Business rule** — Distinguish assessed values from supplier prices. Require clearance evidence before marking shipment released.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M30.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Trade coordinator"]) --> S0["Collect commercial evidence"]
    S0 --> S1["Verify classification"]
    S1 --> S2["Submit declaration"]
    S2 --> S3["Record assessed charges"]
    S3 --> S4["Confirm clearance"]
    S4 --> R(["Review outcome M30.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `trade.customs_entry`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Trade coordinator, Trade reviewer | Only assigned records and permitted fields |
| `.create`, `.update` | Trade coordinator | New or returned drafts only. System events remain append-only |
| `.submit` | Trade coordinator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Trade reviewer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Trade service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Trade reviewer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Trade reviewer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `customs_entry`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, entry_no)`.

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
| `entry_no` | text | Required | Entry no |
| `shipment_id` | uuid | Required | FK → [shipment](../Trade/Shipments-and-tracking.md) |
| `declared_on` | date | Required | Declared on |
| `broker_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `currency` | text | Required | Currency |

### `declaration_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, customs_entry_id, line_no)`.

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
| `customs_entry_id` | uuid | Required | FK → `customs_entry` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `tariff_code` | text | Required | Tariff code |
| `quantity` | decimal(20,6) | Required | Quantity |
| `customs_value` | decimal(20,4) | Required | Customs value |
| `duty` | decimal(20,4) | Required | Duty |
| `tax` | decimal(20,4) | Required | Tax |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Trade · Shipments and tracking](../Trade/Shipments-and-tracking.md)
- **Used by** — No additional direct record links.
- **M30.03-A** — Run the workflow through “Confirm clearance”. Confirm the outcome in the duty summary and pending entries report and inspect the actor, timestamp and source revision.
- **M30.03-B** — Distinguish assessed values from supplier prices. Require clearance evidence before marking shipment released. Verify the affected records and audit trail after this case.
- **M30.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `trade.customs_entry.approve`. Expect no disclosed record, no business update and a logged denial.
