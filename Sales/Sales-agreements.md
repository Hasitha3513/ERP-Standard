<!-- LK ERP submodule design -->
# M18.02 · Sales agreements

[Sales overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Account executive** — Negotiate terms and maintain the supporting records in `agreement_line`.
- **Review** — Sales manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Contract utilization and renewal dates. Filter by permitted organization, status and date. Drill through to `sales_agreement` and its source evidence.

## Workflow

1. Negotiate terms.
2. Sign agreement.
3. Track call-off orders.
4. Renew or expire.

**Business rule** — An order beyond the remaining ceiling must use a new approved variation.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M18.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Account executive"]) --> S0["Negotiate terms"]
    S0 --> S1["Sign agreement"]
    S1 --> S2["Track call-off orders"]
    S2 --> D{"Renewal signed?"}
    D -->|Yes| Y(["Renew"])
    D -->|No| N(["Expire"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `sales.sales_agreement`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Account executive, Sales manager | Only assigned records and permitted fields |
| `.create`, `.update` | Account executive | New or returned drafts only. System events remain append-only |
| `.submit` | Account executive | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Sales manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Sales service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Sales manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Sales manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `sales_agreement`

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
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `starts` | date | Required | Starts |
| `ends` | date | Required | Ends |
| `terms_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |
| `currency` | text | Required | Currency |

### `agreement_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, sales_agreement_id, line_no)`.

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
| `sales_agreement_id` | uuid | Required | FK → `sales_agreement` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `committed` | decimal(20,6) | Required | Committed |
| `ceiling` | decimal(20,6) | Required | Ceiling |
| `price` | decimal(20,4) | Required | Price |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md)
- **Used by** — [Sales · Orders and backorders](../Sales/Orders-and-backorders.md)
- **M18.02-A** — Run the workflow through “Renew or expire”. Confirm the outcome in the contract utilization and renewal dates report and inspect the actor, timestamp and source revision.
- **M18.02-B** — An order beyond the remaining ceiling must use a new approved variation. Verify the affected records and audit trail after this case.
- **M18.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `sales.sales_agreement.approve`. Expect no disclosed record, no business update and a logged denial.
