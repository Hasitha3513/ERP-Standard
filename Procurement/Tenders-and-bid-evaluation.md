<!-- LK ERP submodule design -->
# M21.03 · Tenders and bid evaluation

[Procurement overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Buyer** — Issue RFQ and maintain the supporting records in `bid`.
- **Review** — Tender committee handles exceptions and controlled decisions within the assigned scope.
- **Report** — Bid comparison and award log. Filter by permitted organization, status and date. Drill through to `tender` and its source evidence.

## Workflow

1. Issue RFQ.
2. Receive sealed responses.
3. Close submissions.
4. Compare normalized bids.
5. Award.

**Business rule** — Keep competing offers hidden before deadline. Require recorded rationale when overriding evaluation rank.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M21.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Buyer"]) --> S0["Issue RFQ"]
    S0 --> S1["Receive sealed responses"]
    S1 --> S2["Close submissions"]
    S2 --> S3["Compare normalized bids"]
    S3 --> S4["Award"]
    S4 --> R(["Review outcome M21.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `procurement.tender`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Buyer, Tender committee | Only assigned records and permitted fields |
| `.create`, `.update` | Buyer | New or returned drafts only. System events remain append-only |
| `.submit` | Buyer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Tender committee | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Procurement service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Tender committee | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Tender committee | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `bid.amount`.

## Database tables and fields


### `tender`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, tender_no)`.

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
| `tender_no` | text | Required | Tender no |
| `requisition_id` | uuid | Required | FK → [requisition](../Procurement/Purchase-requisitions.md) |
| `closes_at` | timestamptz | Required | Closes at |
| `evaluation_method` | text | Required | Evaluation method |

### `bid`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, tender_id, line_no)`.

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
| `tender_id` | uuid | Required | FK → `tender` |
| `line_no` | integer | Required | Stable sequence within parent |
| `supplier_profile_id` | uuid | Required | FK → [supplier_profile](../Procurement/Supplier-qualification.md) |
| `submitted_at` | timestamptz | Required | Submitted at |
| `amount` | decimal(20,4) | Required | Amount · Restricted |
| `currency` | text | Required | Currency |
| `score` | decimal(20,6) | Optional | Score |
| `evidence_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Procurement · Purchase requisitions](../Procurement/Purchase-requisitions.md), [Procurement · Supplier qualification](../Procurement/Supplier-qualification.md)
- **Used by** — No additional direct record links.
- **M21.03-A** — Run the workflow through “Award”. Confirm the outcome in the bid comparison and award log report and inspect the actor, timestamp and source revision.
- **M21.03-B** — Keep competing offers hidden before deadline. Require recorded rationale when overriding evaluation rank. Verify the affected records and audit trail after this case.
- **M21.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `procurement.tender.approve`. Expect no disclosed record, no business update and a logged denial.
