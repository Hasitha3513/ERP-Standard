<!-- LK ERP submodule design -->
# M12.04 · Leases

[Assets overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Lease accountant** — Capture terms and maintain the supporting records in `lease_payment`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Lease maturity schedule. Filter by permitted organization, status and date. Drill through to `lease` and its source evidence.

## Workflow

1. Capture terms.
2. Assess accounting policy.
3. Build schedule.
4. Recognize approved amounts.
5. Reassess modifications.

**Business rule** — Keep revised cash flows separate from the historic schedule and reconcile liability movements.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M12.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Lease accountant"]) --> S0["Capture terms"]
    S0 --> S1["Assess accounting policy"]
    S1 --> S2["Build schedule"]
    S2 --> S3["Recognize approved amounts"]
    S3 --> S4["Reassess modifications"]
    S4 --> R(["Review outcome M12.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `assets.lease`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Lease accountant, Controller | Only assigned records and permitted fields |
| `.create`, `.update` | Lease accountant | New or returned drafts only. System events remain append-only |
| `.submit` | Lease accountant | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Assets service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `lease`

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
| `lessor_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `starts` | date | Required | Starts |
| `ends` | date | Required | Ends |
| `discount_rate` | decimal(20,10) | Required | Discount rate |
| `asset_id` | uuid | Optional | FK → [asset](../Assets/Capitalization-and-asset-register.md) |

### `lease_payment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, lease_id, line_no)`.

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
| `lease_id` | uuid | Required | FK → `lease` |
| `line_no` | integer | Required | Stable sequence within parent |
| `due` | date | Required | Due |
| `amount` | decimal(20,4) | Required | Amount |
| `interest` | decimal(20,4) | Required | Interest |
| `principal` | decimal(20,4) | Required | Principal |
| `paid` | decimal(20,4) | Required | Paid |

## Dependencies and acceptance checks

- **References** — [Assets · Capitalization and asset register](../Assets/Capitalization-and-asset-register.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md)
- **Used by** — No additional direct record links.
- **M12.04-A** — Run the workflow through “Reassess modifications”. Confirm the outcome in the lease maturity schedule report and inspect the actor, timestamp and source revision.
- **M12.04-B** — Keep revised cash flows separate from the historic schedule and reconcile liability movements. Verify the affected records and audit trail after this case.
- **M12.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `assets.lease.approve`. Expect no disclosed record, no business update and a logged denial.
