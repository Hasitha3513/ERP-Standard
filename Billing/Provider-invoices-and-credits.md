<!-- LK ERP submodule design -->
# M07.03 · Provider invoices and credits

[Billing overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Billing clerk** — Freeze period and maintain the supporting records in `billing_line`.
- **Review** — Provider controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Subscription invoice ageing. Filter by permitted organization, status and date. Drill through to `provider_invoice` and its source evidence.

## Workflow

1. Freeze period.
2. Calculate fees.
3. Issue invoice.
4. Apply approved credits.

**Business rule** — Credits cannot exceed remaining original charge. Keep provider entries outside customer accounting.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M07.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Billing clerk"]) --> S0["Freeze period"]
    S0 --> S1["Calculate fees"]
    S1 --> S2["Issue invoice"]
    S2 --> S3["Apply approved credits"]
    S3 --> R(["Review outcome M07.03-A"])
```

## Permissions

Scope — Provider metadata for the selected tenant only. Permission prefix — `billing.provider_invoice`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Billing clerk, Provider controller | Only assigned records and permitted fields |
| `.create`, `.update` | Billing clerk | New or returned drafts only. System events remain append-only |
| `.submit` | Billing clerk | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Provider controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Billing service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Provider controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Provider controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `provider_invoice`

Primary key `(tenant_id, id)`. Unique `(tenant_id, invoice_no)`.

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
| `invoice_no` | text | Required | Invoice no |
| `subscription_id` | uuid | Required | FK → [subscription](../Billing/Plans-and-subscriptions.md) |
| `period_from` | date | Required | Period from |
| `period_to` | date | Required | Period to |
| `due` | date | Required | Due |

### `billing_line`

Primary key `(tenant_id, id)`. Unique `(tenant_id, provider_invoice_id, line_no)`.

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
| `provider_invoice_id` | uuid | Required | FK → `provider_invoice` |
| `line_no` | integer | Required | Stable sequence within parent |
| `charge_type` | text | Required | Charge type |
| `quantity` | decimal(20,6) | Required | Quantity |
| `price` | decimal(20,4) | Required | Price |
| `amount` | decimal(20,4) | Required | Amount |
| `original_line_id` | uuid | Optional | FK → `billing_line` |

## Dependencies and acceptance checks

- **References** — [Billing · Plans and subscriptions](../Billing/Plans-and-subscriptions.md)
- **Used by** — [Billing · Collections and grace periods](../Billing/Collections-and-grace-periods.md)
- **M07.03-A** — Run the workflow through “Apply approved credits”. Confirm the outcome in the subscription invoice ageing report and inspect the actor, timestamp and source revision.
- **M07.03-B** — Credits cannot exceed remaining original charge. Keep provider entries outside customer accounting. Verify the affected records and audit trail after this case.
- **M07.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `billing.provider_invoice.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Billing · Provider disputes and adjustments](../Billing/Provider-disputes-and-adjustments.md)
