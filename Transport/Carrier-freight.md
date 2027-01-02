<!-- LK ERP submodule design -->
# M24.08 · Carrier freight

[Transport overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Transport officer** — Agree carrier rate and maintain the supporting records in `freight_charge`.
- **Review** — Fleet manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Carrier cost and disputed charges. Filter by permitted organization, status and date. Drill through to `freight_contract` and its source evidence.

## Workflow

1. Agree carrier rate.
2. Verify completed trip.
3. Compute freight.
4. Match carrier bill.
5. Release payable.

**Business rule** — Separate company vehicle costs from carrier invoices. Flag billed distance above agreed tolerance.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M24.08

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Transport officer"]) --> S0["Agree carrier rate"]
    S0 --> S1["Verify completed trip"]
    S1 --> S2["Compute freight"]
    S2 --> S3["Match carrier bill"]
    S3 --> S4["Release payable"]
    S4 --> R(["Review outcome M24.08-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `transport.freight_contract`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Transport officer, Fleet manager | Only assigned records and permitted fields |
| `.create`, `.update` | Transport officer | New or returned drafts only. System events remain append-only |
| `.submit` | Transport officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Fleet manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Transport service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Fleet manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Fleet manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `freight_contract`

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
| `carrier_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `starts` | date | Required | Starts |
| `ends` | date | Required | Ends |
| `currency` | text | Required | Currency |

### `freight_charge`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, freight_contract_id, line_no)`.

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
| `freight_contract_id` | uuid | Required | FK → `freight_contract` |
| `line_no` | integer | Required | Stable sequence within parent |
| `trip_id` | uuid | Required | FK → [trip](../Transport/Trips-and-load-manifests.md) |
| `basis` | text | Required | Basis |
| `units` | decimal(20,6) | Required | Units |
| `rate` | decimal(20,4) | Required | Rate |
| `surcharge` | decimal(20,4) | Required | Surcharge |
| `bill_id` | uuid | Optional | FK → [supplier_bill](../Procurement/Supplier-bills-and-matching.md) |

## Dependencies and acceptance checks

- **References** — [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Procurement · Supplier bills and matching](../Procurement/Supplier-bills-and-matching.md), [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md)
- **Used by** — No additional direct record links.
- **M24.08-A** — Run the workflow through “Release payable”. Confirm the outcome in the carrier cost and disputed charges report and inspect the actor, timestamp and source revision.
- **M24.08-B** — Separate company vehicle costs from carrier invoices. Flag billed distance above agreed tolerance. Verify the affected records and audit trail after this case.
- **M24.08-C** — Repeat a read outside the assigned scope and attempt an unauthorized `transport.freight_contract.approve`. Expect no disclosed record, no business update and a logged denial.
