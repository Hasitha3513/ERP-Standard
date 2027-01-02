<!-- LK ERP submodule design -->
# M29.01 · Contracts and warranty

[Service overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Service coordinator** — Register installed unit and maintain the supporting records in `covered_unit`.
- **Review** — Service manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Coverage expiry and renewals. Filter by permitted organization, status and date. Drill through to `service_contract` and its source evidence.

## Workflow

1. Register installed unit.
2. Check warranty.
3. Assign response terms.
4. Remind renewal.

**Business rule** — Check eligibility at incident date. Later contract changes cannot rewrite previous claim decisions.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M29.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Service coordinator"]) --> S0["Register installed unit"]
    S0 --> S1["Check warranty"]
    S1 --> S2["Assign response terms"]
    S2 --> S3["Remind renewal"]
    S3 --> R(["Review outcome M29.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `service.service_contract`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Service coordinator, Service manager | Only assigned records and permitted fields |
| `.create`, `.update` | Service coordinator | New or returned drafts only. System events remain append-only |
| `.submit` | Service coordinator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Service manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Service service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Service manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Service manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `service_contract`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, contract_no)`.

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
| `contract_no` | text | Required | Contract no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `starts` | date | Required | Starts |
| `ends` | date | Required | Ends |
| `response_minutes` | integer | Required | Response minutes |
| `renewal_due` | date | Required | Renewal due |

### `covered_unit`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, service_contract_id, line_no)`.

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
| `service_contract_id` | uuid | Required | FK → `service_contract` |
| `line_no` | integer | Required | Stable sequence within parent |
| `serial_id` | uuid | Optional | FK → [serial](../Inventory/Lots-serials-and-expiry.md) |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `coverage` | text | Required | Coverage |
| `exclusions` | text | Optional | Exclusions |
| `visit_limit` | integer | Optional | Visit limit |

## Dependencies and acceptance checks

- **References** — [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md)
- **Used by** — [Service · Tickets and SLAs](../Service/Tickets-and-SLAs.md)
- **M29.01-A** — Run the workflow through “Remind renewal”. Confirm the outcome in the coverage expiry and renewals report and inspect the actor, timestamp and source revision.
- **M29.01-B** — Check eligibility at incident date. Later contract changes cannot rewrite previous claim decisions. Verify the affected records and audit trail after this case.
- **M29.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `service.service_contract.approve`. Expect no disclosed record, no business update and a logged denial.

## Handoff control

A service entitlement determines covered work. A recurring charge describes the payment arrangement. Cancelling an agreement requires a decision about open visits and warranty obligations before stopping them.

See [M38.04 · Renewal pause and cancellation](../Contract-Billing/Renewal-pause-and-cancellation.md).
