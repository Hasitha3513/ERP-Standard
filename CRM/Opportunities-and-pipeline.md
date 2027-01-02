<!-- LK ERP submodule design -->
# M17.04 · Opportunities and pipeline

[CRM overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Sales representative** — Estimate value and maintain the supporting records in `deal_stage`.
- **Review** — Sales manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Weighted forecast by owner. Filter by permitted organization, status and date. Drill through to `opportunity` and its source evidence.

## Workflow

1. Estimate value.
2. Advance stage.
3. Prepare proposal.
4. Mark won or lost.

**Business rule** — Require a reason for lost deals. Exclude closed opportunities from weighted open pipeline.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M17.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Sales representative"]) --> S0["Estimate value"]
    S0 --> S1["Advance stage"]
    S1 --> S2["Prepare proposal"]
    S2 --> D{"Customer accepted?"}
    D -->|Yes| Y(["Mark won"])
    D -->|No| N(["Record loss reason"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `crm.opportunity`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Sales representative, Sales manager | Only assigned records and permitted fields |
| `.create`, `.update` | Sales representative | New or returned drafts only. System events remain append-only |
| `.submit` | Sales representative | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Sales manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped CRM service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Sales manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Sales manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `opportunity`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, deal_no)`.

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
| `deal_no` | text | Required | Deal no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `expected_close` | date | Required | Expected close |
| `value` | decimal(20,4) | Required | Value |
| `currency` | text | Required | Currency |

### `deal_stage`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, opportunity_id, line_no)`.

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
| `opportunity_id` | uuid | Required | FK → `opportunity` |
| `line_no` | integer | Required | Stable sequence within parent |
| `stage` | text | Required | Stage |
| `probability` | decimal(20,10) | Required | Probability |
| `entered_at` | timestamptz | Required | Entered at |
| `reason` | text | Optional | Reason |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md)
- **Used by** — [Sales · Quotations and discounts](../Sales/Quotations-and-discounts.md)
- **M17.04-A** — Run the workflow through “Mark won or lost”. Confirm the outcome in the weighted forecast by owner report and inspect the actor, timestamp and source revision.
- **M17.04-B** — Require a reason for lost deals. Exclude closed opportunities from weighted open pipeline. Verify the affected records and audit trail after this case.
- **M17.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `crm.opportunity.approve`. Expect no disclosed record, no business update and a logged denial.
