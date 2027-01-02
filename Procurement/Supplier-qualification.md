<!-- LK ERP submodule design -->
# M21.02 · Supplier qualification

[Procurement overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Vendor officer** — Register supplier and maintain the supporting records in `supplier_check`.
- **Review** — Procurement manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Approved suppliers and expiring credentials. Filter by permitted organization, status and date. Drill through to `supplier_profile` and its source evidence.

## Workflow

1. Register supplier.
2. Verify credentials.
3. Assess risk.
4. Approve category.
5. Reassess.

**Business rule** — Suspend new commitments for failed mandatory qualifications without blocking settlement of accepted liabilities.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M21.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Vendor officer"]) --> S0["Register supplier"]
    S0 --> S1["Verify credentials"]
    S1 --> S2["Assess risk"]
    S2 --> S3["Approve category"]
    S3 --> S4["Reassess"]
    S4 --> R(["Review outcome M21.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `procurement.supplier_profile`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Vendor officer, Procurement manager | Only assigned records and permitted fields |
| `.create`, `.update` | Vendor officer | New or returned drafts only. System events remain append-only |
| `.submit` | Vendor officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Procurement manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Procurement service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Procurement manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Procurement manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `supplier_profile`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, supplier_no)`.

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
| `supplier_no` | text | Required | Supplier no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `category` | text | Required | Category |
| `terms_days` | integer | Required | Terms days |
| `review_due` | date | Required | Review due |

### `supplier_check`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, supplier_profile_id, line_no)`.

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
| `supplier_profile_id` | uuid | Required | FK → `supplier_profile` |
| `line_no` | integer | Required | Stable sequence within parent |
| `criterion` | text | Required | Criterion |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `expires` | date | Optional | Expires |
| `outcome` | text | Required | Outcome |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md)
- **Used by** — [Procurement · Purchase agreements](../Procurement/Purchase-agreements.md), [Procurement · Tenders and bid evaluation](../Procurement/Tenders-and-bid-evaluation.md)
- **M21.02-A** — Run the workflow through “Reassess”. Confirm the outcome in the approved suppliers and expiring credentials report and inspect the actor, timestamp and source revision.
- **M21.02-B** — Suspend new commitments for failed mandatory qualifications without blocking settlement of accepted liabilities. Verify the affected records and audit trail after this case.
- **M21.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `procurement.supplier_profile.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Planning · Safety stock and sourcing](../Planning/Safety-stock-and-sourcing.md) · [Procurement · Supplier performance](../Procurement/Supplier-performance.md)
