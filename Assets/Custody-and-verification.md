<!-- LK ERP submodule design -->
# M12.03 · Custody and verification

[Assets overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Asset custodian** — Request transfer and maintain the supporting records in `asset_check`.
- **Review** — Asset manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Custodian list and missing assets. Filter by permitted organization, status and date. Drill through to `asset_transfer` and its source evidence.

## Workflow

1. Request transfer.
2. Scan tag.
3. Obtain handover confirmation.
4. Update custody.
5. Verify condition.

**Business rule** — Reject transfer from a stale holder and flag missing tags for investigation.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M12.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Asset custodian"]) --> S0["Request transfer"]
    S0 --> S1["Scan tag"]
    S1 --> S2["Obtain handover confirmation"]
    S2 --> S3["Update custody"]
    S3 --> S4["Verify condition"]
    S4 --> R(["Review outcome M12.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `assets.asset_transfer`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Asset custodian, Asset manager | Only assigned records and permitted fields |
| `.create`, `.update` | Asset custodian | New or returned drafts only. System events remain append-only |
| `.submit` | Asset custodian | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Asset manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Assets service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Asset manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Asset manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `asset_transfer`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, transfer_no)`.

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
| `transfer_no` | text | Required | Transfer no |
| `asset_id` | uuid | Required | FK → [asset](../Assets/Capitalization-and-asset-register.md) |
| `from_holder_id` | uuid | Optional | FK → [membership](../Identity/Memberships.md) |
| `to_holder_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `transfer_date` | date | Required | Transfer date |

### `asset_check`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, asset_transfer_id, line_no)`.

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
| `asset_transfer_id` | uuid | Required | FK → `asset_transfer` |
| `line_no` | integer | Required | Stable sequence within parent |
| `location` | text | Required | Location |
| `checked_at` | timestamptz | Required | Checked at |
| `condition` | text | Required | Condition |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Assets · Capitalization and asset register](../Assets/Capitalization-and-asset-register.md), [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — No additional direct record links.
- **M12.03-A** — Run the workflow through “Verify condition”. Confirm the outcome in the custodian list and missing assets report and inspect the actor, timestamp and source revision.
- **M12.03-B** — Reject transfer from a stale holder and flag missing tags for investigation. Verify the affected records and audit trail after this case.
- **M12.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `assets.asset_transfer.approve`. Expect no disclosed record, no business update and a logged denial.

## Handoff control

Record temporary customer custody independently from permanent transfer or disposal. Require serial and condition confirmation on both handover and return.

See [M36.03 · Checkout and extensions](../Rentals/Checkout-and-extensions.md).
