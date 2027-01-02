<!-- LK ERP submodule design -->
# M07.04 · Collections and grace periods

[Billing overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Collections agent** — Notify overdue account and maintain the supporting records in `collection_action`.
- **Review** — Provider controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Overdue accounts and reinstatements. Filter by permitted organization, status and date. Drill through to `collection_case` and its source evidence.

## Workflow

1. Notify overdue account.
2. Reconcile payment.
3. Evaluate grace period.
4. Restrict or restore access.

**Business rule** — A confirmed payment before the restriction job runs cancels pending suspension.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M07.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Collections agent"]) --> S0["Notify overdue account"]
    S0 --> S1["Reconcile payment"]
    S1 --> S2["Evaluate grace period"]
    S2 --> D{"Paid and otherwise eligible?"}
    D -->|Yes| Y(["Restore access"])
    D -->|No| N(["Review restrictions under grace policy"])
```

## Permissions

Scope — Provider metadata for the selected tenant only. Permission prefix — `billing.collection_case`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Collections agent, Provider controller | Only assigned records and permitted fields |
| `.create`, `.update` | Collections agent | New or returned drafts only. System events remain append-only |
| `.submit` | Collections agent | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Provider controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Billing service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Provider controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Provider controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `collection_case`

Primary key `(tenant_id, id)`. Unique `(tenant_id, collection_no)`.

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
| `collection_no` | text | Required | Collection no |
| `provider_invoice_id` | uuid | Required | FK → [provider_invoice](../Billing/Provider-invoices-and-credits.md) |
| `grace_until` | date | Required | Grace until |
| `balance` | decimal(20,4) | Required | Balance |

### `collection_action`

Primary key `(tenant_id, id)`. Unique `(tenant_id, collection_case_id, line_no)`.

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
| `collection_case_id` | uuid | Required | FK → `collection_case` |
| `line_no` | integer | Required | Stable sequence within parent |
| `action_type` | text | Required | Action type |
| `occurred_at` | timestamptz | Required | Occurred at |
| `provider_ref` | text | Optional | Provider ref |
| `amount` | decimal(20,4) | Optional | Amount |

## Dependencies and acceptance checks

- **References** — [Billing · Provider invoices and credits](../Billing/Provider-invoices-and-credits.md)
- **Used by** — No additional direct record links.
- **M07.04-A** — Run the workflow through “Restrict or restore access”. Confirm the outcome in the overdue accounts and reinstatements report and inspect the actor, timestamp and source revision.
- **M07.04-B** — A confirmed payment before the restriction job runs cancels pending suspension. Verify the affected records and audit trail after this case.
- **M07.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `billing.collection_case.approve`. Expect no disclosed record, no business update and a logged denial.
