<!-- LK ERP submodule design -->
# M27.04 · Lot recalls

[Quality overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Quality officer** — Block affected stock and maintain the supporting records in `recall_target`.
- **Review** — Quality manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Recall coverage and unreturned quantity. Filter by permitted organization, status and date. Drill through to `recall` and its source evidence.

## Workflow

1. Block affected stock.
2. Trace consumed and shipped lots.
3. Contact affected parties.
4. Reconcile recovery.

**Business rule** — Traverse downstream finished batches as well as direct shipments. Account for all affected quantities before closure.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M27.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Quality officer"]) --> S0["Block affected stock"]
    S0 --> S1["Trace consumed and shipped lots"]
    S1 --> S2["Contact affected parties"]
    S2 --> S3["Reconcile recovery"]
    S3 --> R(["Review outcome M27.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `quality.recall`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Quality officer, Quality manager | Only assigned records and permitted fields |
| `.create`, `.update` | Quality officer | New or returned drafts only. System events remain append-only |
| `.submit` | Quality officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Quality manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Quality service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Quality manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Quality manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `recall`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, recall_no)`.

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
| `recall_no` | text | Required | Recall no |
| `lot_id` | uuid | Required | FK → [lot](../Inventory/Lots-serials-and-expiry.md) |
| `initiated_at` | timestamptz | Required | Initiated at |
| `reason` | text | Required | Reason |
| `severity` | text | Required | Severity |

### `recall_target`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, recall_id, line_no)`.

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
| `recall_id` | uuid | Required | FK → `recall` |
| `line_no` | integer | Required | Stable sequence within parent |
| `source_ref` | text | Required | Source ref |
| `party_id` | uuid | Optional | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `affected` | decimal(20,6) | Required | Affected |
| `notified_at` | timestamptz | Optional | Notified at |
| `recovered` | decimal(20,6) | Required | Recovered |
| `disposition` | text | Optional | Disposition |

## Dependencies and acceptance checks

- **References** — [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md)
- **Used by** — No additional direct record links.
- **M27.04-A** — Run the workflow through “Reconcile recovery”. Confirm the outcome in the recall coverage and unreturned quantity report and inspect the actor, timestamp and source revision.
- **M27.04-B** — Traverse downstream finished batches as well as direct shipments. Account for all affected quantities before closure. Verify the affected records and audit trail after this case.
- **M27.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `quality.recall.approve`. Expect no disclosed record, no business update and a logged denial.
