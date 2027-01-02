<!-- LK ERP submodule design -->
# M07.01 · Plans and subscriptions

[Billing overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Subscription officer** — Start trial and maintain the supporting records in `plan_change`.
- **Review** — Tenant owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Trial conversion and renewal schedule. Filter by permitted organization, status and date. Drill through to `subscription` and its source evidence.

## Workflow

1. Start trial.
2. Select paid plan.
3. Calculate change preview.
4. Activate or cancel renewal.

**Business rule** — A scheduled downgrade must preserve paid access until its effective date.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M07.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Subscription officer"]) --> S0["Start trial"]
    S0 --> S1["Select paid plan"]
    S1 --> S2["Calculate change preview"]
    S2 --> D{"Renewal authorized?"}
    D -->|Yes| Y(["Activate"])
    D -->|No| N(["Cancel renewal"])
```

## Permissions

Scope — Provider metadata for the selected tenant only. Permission prefix — `billing.subscription`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Subscription officer, Tenant owner | Only assigned records and permitted fields |
| `.create`, `.update` | Subscription officer | New or returned drafts only. System events remain append-only |
| `.submit` | Subscription officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Tenant owner | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Billing service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Tenant owner | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Tenant owner | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `subscription`

Primary key `(tenant_id, id)`. Unique `(tenant_id, subscription_no)`.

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
| `subscription_no` | text | Required | Subscription no |
| `plan_code` | text | Required | Plan code |
| `trial_end` | date | Optional | Trial end |
| `renew_on` | date | Required | Renew on |
| `currency` | text | Required | Currency |

### `plan_change`

Primary key `(tenant_id, id)`. Unique `(tenant_id, subscription_id, line_no)`.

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
| `subscription_id` | uuid | Required | FK → `subscription` |
| `line_no` | integer | Required | Stable sequence within parent |
| `previous_plan` | text | Optional | Previous plan |
| `new_plan` | text | Required | New plan |
| `effective_at` | timestamptz | Required | Effective at |
| `proration_basis` | text | Required | Proration basis |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — [Platform · Module entitlements](../Platform/Module-entitlements.md), [Billing · Usage metering](../Billing/Usage-metering.md), [Billing · Provider invoices and credits](../Billing/Provider-invoices-and-credits.md)
- **M07.01-A** — Run the workflow through “Activate or cancel renewal”. Confirm the outcome in the trial conversion and renewal schedule report and inspect the actor, timestamp and source revision.
- **M07.01-B** — A scheduled downgrade must preserve paid access until its effective date. Verify the affected records and audit trail after this case.
- **M07.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `billing.subscription.approve`. Expect no disclosed record, no business update and a logged denial.

## Handoff control

This subscription covers the ERP provider’s own service to its tenant. A tenant’s charges to its customers use a separate agreement, invoice series, approval scope and ledger.

See [M38.01 · Customer service agreements](../Contract-Billing/Customer-service-agreements.md).
