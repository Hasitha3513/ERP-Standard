<!-- LK ERP submodule design -->
# M10.07 · Cash forecasts

[Treasury overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Treasury analyst** — Load open balances and maintain the supporting records in `cash_projection`.
- **Review** — Treasurer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Projected daily cash and funding gaps. Filter by permitted organization, status and date. Drill through to `cash_forecast` and its source evidence.

## Workflow

1. Load open balances.
2. Add committed and expected flows.
3. Apply scenario.
4. Publish cash gaps.

**Business rule** — Replace forecast entries with actuals by source reference to avoid double counting.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M10.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Treasury analyst"]) --> S0["Load open balances"]
    S0 --> S1["Add committed and expected flows"]
    S1 --> S2["Apply scenario"]
    S2 --> S3["Publish cash gaps"]
    S3 --> R(["Review outcome M10.07-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `treasury.cash_forecast`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Treasury analyst, Treasurer | Only assigned records and permitted fields |
| `.create`, `.update` | Treasury analyst | New or returned drafts only. System events remain append-only |
| `.submit` | Treasury analyst | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Treasurer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Treasury service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Treasurer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Treasurer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `cash_forecast`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, forecast_no)`.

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
| `forecast_no` | text | Required | Forecast no |
| `as_of` | date | Required | As of |
| `currency` | text | Required | Currency |
| `opening` | decimal(20,4) | Required | Opening |
| `scenario` | text | Required | Scenario |

### `cash_projection`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, cash_forecast_id, line_no)`.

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
| `cash_forecast_id` | uuid | Required | FK → `cash_forecast` |
| `line_no` | integer | Required | Stable sequence within parent |
| `expected_on` | date | Required | Expected on |
| `source_ref` | text | Required | Source ref |
| `direction` | text | Required | Direction |
| `amount` | decimal(20,4) | Required | Amount |
| `probability` | decimal(20,10) | Required | Probability |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — No additional direct record links.
- **M10.07-A** — Run the workflow through “Publish cash gaps”. Confirm the outcome in the projected daily cash and funding gaps report and inspect the actor, timestamp and source revision.
- **M10.07-B** — Replace forecast entries with actuals by source reference to avoid double counting. Verify the affected records and audit trail after this case.
- **M10.07-C** — Repeat a read outside the assigned scope and attempt an unauthorized `treasury.cash_forecast.approve`. Expect no disclosed record, no business update and a logged denial.
