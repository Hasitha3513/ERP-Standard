<!-- LK ERP submodule design -->
# M08.04 · Payables

[Accounts overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **AP officer** — Validate supplier liability and maintain the supporting records in `ap_allocation`.
- **Review** — Finance manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Supplier ageing and payment calendar. Filter by permitted organization, status and date. Drill through to `payable` and its source evidence.

## Workflow

1. Validate supplier liability.
2. Check holds.
3. Schedule settlement.
4. Match payment.
5. Close balance.

**Business rule** — Reject duplicate supplier references per supplier. Withholding and net payment must clear the intended gross amount.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M08.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["AP officer"]) --> S0["Validate supplier liability"]
    S0 --> S1["Check holds"]
    S1 --> S2["Schedule settlement"]
    S2 --> S3["Match payment"]
    S3 --> S4["Close balance"]
    S4 --> R(["Review outcome M08.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `accounts.payable`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | AP officer, Finance manager | Only assigned records and permitted fields |
| `.create`, `.update` | AP officer | New or returned drafts only. System events remain append-only |
| `.submit` | AP officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Finance manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Accounts service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Finance manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Finance manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `payable`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, payable_no)`.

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
| `payable_no` | text | Required | Payable no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `supplier_bill_id` | uuid | Optional | FK → [supplier_bill](../Procurement/Supplier-bills-and-matching.md) |
| `due` | date | Required | Due |
| `currency` | text | Required | Currency |
| `gross` | decimal(20,4) | Required | Gross |
| `on_hold` | boolean | Required | On hold |

### `ap_allocation`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, payable_id, line_no)`.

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
| `payable_id` | uuid | Required | FK → `payable` |
| `line_no` | integer | Required | Stable sequence within parent |
| `payment_ref` | text | Required | Payment ref |
| `paid_on` | date | Required | Paid on |
| `applied` | decimal(20,4) | Required | Applied |
| `withholding` | decimal(20,4) | Required | Withholding |
| `fx_delta` | decimal(20,4) | Required | Fx delta |

## Dependencies and acceptance checks

- **References** — [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Procurement · Supplier bills and matching](../Procurement/Supplier-bills-and-matching.md)
- **Used by** — [Treasury · Payment batches](../Treasury/Payment-batches.md)
- **M08.04-A** — Run the workflow through “Close balance”. Confirm the outcome in the supplier ageing and payment calendar report and inspect the actor, timestamp and source revision.
- **M08.04-B** — Reject duplicate supplier references per supplier. Withholding and net payment must clear the intended gross amount. Verify the affected records and audit trail after this case.
- **M08.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `accounts.payable.approve`. Expect no disclosed record, no business update and a logged denial.

## Handoff control

Before releasing a payment, calculate accepted gross less approved credits, previous settlements and applied advances. Run the check again when the batch is released.

See [M21.11 · Advance payments](../Procurement/Advance-payments.md).
