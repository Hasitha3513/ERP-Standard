<!-- LK ERP submodule design -->
# M09.04 · Withholding and certificates

[Tax overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **AP tax officer** — Identify payment type and maintain the supporting records in `withholding_item`.
- **Review** — Tax reviewer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Withholding by beneficiary. Filter by permitted organization, status and date. Drill through to `withholding` and its source evidence.

## Workflow

1. Identify payment type.
2. Resolve AIT or WHT treatment.
3. Deduct approved amount.
4. Issue certificate.

**Business rule** — Certificate lines must reconcile to liability and beneficiary payment. Cancelled certificates retain their number.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M09.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["AP tax officer"]) --> S0["Identify payment type"]
    S0 --> S1["Resolve AIT or WHT treatment"]
    S1 --> S2["Deduct approved amount"]
    S2 --> S3["Issue certificate"]
    S3 --> R(["Review outcome M09.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `tax.withholding`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | AP tax officer, Tax reviewer | Only assigned records and permitted fields |
| `.create`, `.update` | AP tax officer | New or returned drafts only. System events remain append-only |
| `.submit` | AP tax officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Tax reviewer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Tax service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Tax reviewer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Tax reviewer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `withholding`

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
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `payment_ref` | text | Required | Payment ref |
| `paid_on` | date | Required | Paid on |
| `currency` | text | Required | Currency |

### `withholding_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, withholding_id, line_no)`.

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
| `withholding_id` | uuid | Required | FK → `withholding` |
| `line_no` | integer | Required | Stable sequence within parent |
| `tax_rule_id` | uuid | Required | FK → [tax_rule](../Tax/Registrations-and-tax-rules.md) |
| `income_type` | text | Required | Income type |
| `gross` | decimal(20,4) | Required | Gross |
| `withheld` | decimal(20,4) | Required | Withheld |
| `net` | decimal(20,4) | Required | Net |

## Dependencies and acceptance checks

- **References** — [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Tax · Registrations and tax rules](../Tax/Registrations-and-tax-rules.md)
- **Used by** — No additional direct record links.
- **M09.04-A** — Run the workflow through “Issue certificate”. Confirm the outcome in the withholding by beneficiary report and inspect the actor, timestamp and source revision.
- **M09.04-B** — Certificate lines must reconcile to liability and beneficiary payment. Cancelled certificates retain their number. Verify the affected records and audit trail after this case.
- **M09.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `tax.withholding.approve`. Expect no disclosed record, no business update and a logged denial.
