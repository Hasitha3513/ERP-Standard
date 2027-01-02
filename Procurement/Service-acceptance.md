<!-- LK ERP submodule design -->
# M21.07 · Service acceptance

[Procurement overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Service requester** — Confirm deliverables and maintain the supporting records in `accepted_service`.
- **Review** — Department head handles exceptions and controlled decisions within the assigned scope.
- **Report** — Completed services awaiting invoice. Filter by permitted organization, status and date. Drill through to `service_receipt` and its source evidence.

## Workflow

1. Confirm deliverables.
2. Attach evidence.
3. Certify completed portion.
4. Release for billing.

**Business rule** — Reject certification beyond contracted units and prevent stock movement for service-only lines.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M21.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Service requester"]) --> S0["Confirm deliverables"]
    S0 --> S1["Attach evidence"]
    S1 --> S2["Certify completed portion"]
    S2 --> S3["Release for billing"]
    S3 --> R(["Review outcome M21.07-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `procurement.service_receipt`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Service requester, Department head | Only assigned records and permitted fields |
| `.create`, `.update` | Service requester | New or returned drafts only. System events remain append-only |
| `.submit` | Service requester | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Department head | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Procurement service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Department head | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Department head | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `service_receipt`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, certificate_no)`.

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
| `certificate_no` | text | Required | Certificate no |
| `purchase_order_id` | uuid | Required | FK → [purchase_order](../Procurement/Purchase-orders.md) |
| `service_from` | date | Required | Service from |
| `service_to` | date | Required | Service to |

### `accepted_service`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, service_receipt_id, line_no)`.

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
| `service_receipt_id` | uuid | Required | FK → `service_receipt` |
| `line_no` | integer | Required | Stable sequence within parent |
| `po_line_id` | uuid | Required | FK → [po_line](../Procurement/Purchase-orders.md) |
| `completed` | decimal(20,6) | Required | Completed |
| `approved_value` | decimal(20,4) | Required | Approved value |
| `evidence_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Procurement · Purchase orders](../Procurement/Purchase-orders.md)
- **Used by** — [Procurement · Supplier bills and matching](../Procurement/Supplier-bills-and-matching.md)
- **M21.07-A** — Run the workflow through “Release for billing”. Confirm the outcome in the completed services awaiting invoice report and inspect the actor, timestamp and source revision.
- **M21.07-B** — Reject certification beyond contracted units and prevent stock movement for service-only lines. Verify the affected records and audit trail after this case.
- **M21.07-C** — Repeat a read outside the assigned scope and attempt an unauthorized `procurement.service_receipt.approve`. Expect no disclosed record, no business update and a logged denial.
