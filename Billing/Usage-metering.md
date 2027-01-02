<!-- LK ERP submodule design -->
# M07.02 · Usage metering

[Billing overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Metering analyst** — Collect usage and maintain the supporting records in `usage_sample`.
- **Review** — Provider controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Seats and usage above allowance. Filter by permitted organization, status and date. Drill through to `meter` and its source evidence.

## Workflow

1. Collect usage.
2. Deduplicate sample.
3. Aggregate period.
4. Apply allowance.

**Business rule** — Reject duplicate event references within a meter. Late samples enter a visible adjustment batch.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M07.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Metering analyst"]) --> S0["Collect usage"]
    S0 --> S1["Deduplicate sample"]
    S1 --> S2["Aggregate period"]
    S2 --> S3["Apply allowance"]
    S3 --> R(["Review outcome M07.02-A"])
```

## Permissions

Scope — Provider metadata for the selected tenant only. Permission prefix — `billing.meter`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Metering analyst, Provider controller | Only assigned records and permitted fields |
| `.create`, `.update` | Metering analyst | New or returned drafts only. System events remain append-only |
| `.submit` | Metering analyst | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Provider controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Billing service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Provider controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Provider controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `meter`

Primary key `(tenant_id, id)`. Unique `(tenant_id, meter_code)`.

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
| `meter_code` | text | Required | Meter code |
| `subscription_id` | uuid | Required | FK → [subscription](../Billing/Plans-and-subscriptions.md) |
| `unit_label` | text | Required | Unit label |
| `included` | decimal(20,6) | Required | Included |

### `usage_sample`

Primary key `(tenant_id, id)`. Unique `(tenant_id, meter_id, line_no)`. Also enforce uniqueness on `tenant_id, meter_id, event_ref`.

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
| `meter_id` | uuid | Required | FK → `meter` |
| `line_no` | integer | Required | Stable sequence within parent |
| `event_ref` | text | Required | Event ref |
| `measured_at` | timestamptz | Required | Measured at |
| `quantity` | decimal(20,6) | Required | Quantity |
| `source` | text | Required | Source |

## Dependencies and acceptance checks

- **References** — [Billing · Plans and subscriptions](../Billing/Plans-and-subscriptions.md)
- **Used by** — No additional direct record links.
- **M07.02-A** — Run the workflow through “Apply allowance”. Confirm the outcome in the seats and usage above allowance report and inspect the actor, timestamp and source revision.
- **M07.02-B** — Reject duplicate event references within a meter. Late samples enter a visible adjustment batch. Verify the affected records and audit trail after this case.
- **M07.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `billing.meter.approve`. Expect no disclosed record, no business update and a logged denial.
