<!-- LK ERP submodule design -->
# M30.02 · Letters of credit and insurance

[Trade overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Trade finance officer** — Arrange cover or bank facility and maintain the supporting records in `trade_condition`.
- **Review** — Treasurer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Expiring facilities and document discrepancies. Filter by permitted organization, status and date. Drill through to `trade_facility` and its source evidence.

## Workflow

1. Arrange cover or bank facility.
2. Verify conditions.
3. Present documents.
4. Settle or renew.

**Business rule** — Do not mark an instrument discharged while a mandatory condition or bank discrepancy is outstanding.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M30.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Trade finance officer"]) --> S0["Arrange cover or bank facility"]
    S0 --> S1["Verify conditions"]
    S1 --> S2["Present documents"]
    S2 --> D{"Extension approved?"}
    D -->|Yes| Y(["Renew"])
    D -->|No| N(["Review settlement"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `trade.trade_facility`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Trade finance officer, Treasurer | Only assigned records and permitted fields |
| `.create`, `.update` | Trade finance officer | New or returned drafts only. System events remain append-only |
| `.submit` | Trade finance officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Treasurer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Trade service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Treasurer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Treasurer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `trade_facility`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, facility_no)`.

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
| `facility_no` | text | Required | Facility no |
| `shipment_id` | uuid | Required | FK → [shipment](../Trade/Shipments-and-tracking.md) |
| `bank_account_id` | uuid | Optional | FK → [bank_account](../Treasury/Bank-accounts-and-beneficiaries.md) |
| `kind` | text | Required | Kind |
| `insured_value` | decimal(20,4) | Required | Insured value |
| `expires` | date | Required | Expires |

### `trade_condition`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, trade_facility_id, line_no)`.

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
| `trade_facility_id` | uuid | Required | FK → `trade_facility` |
| `line_no` | integer | Required | Stable sequence within parent |
| `requirement` | text | Required | Requirement |
| `due` | date | Required | Due |
| `fulfilled_on` | date | Optional | Fulfilled on |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Treasury · Bank accounts and beneficiaries](../Treasury/Bank-accounts-and-beneficiaries.md), [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Trade · Shipments and tracking](../Trade/Shipments-and-tracking.md)
- **Used by** — No additional direct record links.
- **M30.02-A** — Run the workflow through “Settle or renew”. Confirm the outcome in the expiring facilities and document discrepancies report and inspect the actor, timestamp and source revision.
- **M30.02-B** — Do not mark an instrument discharged while a mandatory condition or bank discrepancy is outstanding. Verify the affected records and audit trail after this case.
- **M30.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `trade.trade_facility.approve`. Expect no disclosed record, no business update and a logged denial.
