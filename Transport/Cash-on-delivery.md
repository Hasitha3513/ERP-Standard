<!-- LK ERP submodule design -->
# M24.07 · Cash on delivery

[Transport overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Assigned driver** — Confirm collectible invoice and maintain the supporting records in `cod_event`.
- **Review** — Cash supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Unsettled driver cash. Filter by permitted organization, status and date. Drill through to `cod_sheet` and its source evidence.

## Workflow

1. Confirm collectible invoice.
2. Issue receipt.
3. Record cash.
4. Obtain cashier handover.
5. Investigate shortage.

**Business rule** — Do not count card receipts as physical cash. Close only when collections minus refunds equal verified handovers.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M24.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Assigned driver"]) --> S0["Confirm collectible invoice"]
    S0 --> S1["Issue receipt"]
    S1 --> S2["Record cash"]
    S2 --> S3["Obtain cashier handover"]
    S3 --> S4["Investigate shortage"]
    S4 --> R(["Review outcome M24.07-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `transport.cod_sheet`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Assigned driver, Cash supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Assigned driver | New or returned drafts only. System events remain append-only |
| `.submit` | Assigned driver | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Cash supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Transport service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Cash supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Cash supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `cod_sheet`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, sheet_no)`.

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
| `sheet_no` | text | Required | Sheet no |
| `trip_id` | uuid | Required | FK → [trip](../Transport/Trips-and-load-manifests.md) |
| `collector_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `cash_due` | decimal(20,4) | Required | Cash due |

### `cod_event`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, cod_sheet_id, line_no)`.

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
| `cod_sheet_id` | uuid | Required | FK → `cod_sheet` |
| `line_no` | integer | Required | Stable sequence within parent |
| `delivery_stop_id` | uuid | Required | FK → [delivery_stop](../Transport/Proof-of-delivery.md) |
| `kind` | text | Required | Kind |
| `amount` | decimal(20,4) | Required | Amount |
| `occurred_at` | timestamptz | Required | Occurred at |
| `receipt_ref` | text | Required | Receipt ref |
| `handover_to_id` | uuid | Optional | FK → [membership](../Identity/Memberships.md) |

## Dependencies and acceptance checks

- **References** — [Transport · Proof of delivery](../Transport/Proof-of-delivery.md), [Identity · Memberships](../Identity/Memberships.md), [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md)
- **Used by** — No additional direct record links.
- **M24.07-A** — Run the workflow through “Investigate shortage”. Confirm the outcome in the unsettled driver cash report and inspect the actor, timestamp and source revision.
- **M24.07-B** — Do not count card receipts as physical cash. Close only when collections minus refunds equal verified handovers. Verify the affected records and audit trail after this case.
- **M24.07-C** — Repeat a read outside the assigned scope and attempt an unauthorized `transport.cod_sheet.approve`. Expect no disclosed record, no business update and a logged denial.
