<!-- LK ERP submodule design -->
# M10.04 · Transfers and cheques

[Treasury overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Treasury clerk** — Reserve instrument and maintain the supporting records in `instrument_event`.
- **Review** — Treasurer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Uncleared transfers and returned cheques. Filter by permitted organization, status and date. Drill through to `bank_transfer` and its source evidence.

## Workflow

1. Reserve instrument.
2. Authorize transfer.
3. Track clearing.
4. Confirm or return.

**Business rule** — Do not allow identical source and destination. A bounced cheque restores the linked open balance exactly once.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M10.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Treasury clerk"]) --> S0["Reserve instrument"]
    S0 --> S1["Authorize transfer"]
    S1 --> S2["Track clearing"]
    S2 --> D{"Clearing confirmed?"}
    D -->|Yes| Y(["Confirm"])
    D -->|No| N(["Handle verified return"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `treasury.bank_transfer`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Treasury clerk, Treasurer | Only assigned records and permitted fields |
| `.create`, `.update` | Treasury clerk | New or returned drafts only. System events remain append-only |
| `.submit` | Treasury clerk | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Treasurer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Treasury service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Treasurer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Treasurer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `bank_transfer`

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
| `source_id` | uuid | Required | FK → [bank_account](../Treasury/Bank-accounts-and-beneficiaries.md) |
| `target_id` | uuid | Required | FK → [bank_account](../Treasury/Bank-accounts-and-beneficiaries.md) |
| `value_date` | date | Required | Value date |
| `amount` | decimal(20,4) | Required | Amount |
| `method` | text | Required | Method |

### `instrument_event`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, bank_transfer_id, line_no)`.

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
| `bank_transfer_id` | uuid | Required | FK → `bank_transfer` |
| `line_no` | integer | Required | Stable sequence within parent |
| `cheque_no` | text | Optional | Cheque no |
| `event_type` | text | Required | Event type |
| `bank_ref` | text | Optional | Bank ref |
| `event_at` | timestamptz | Required | Event at |
| `reason` | text | Optional | Reason |

## Dependencies and acceptance checks

- **References** — [Treasury · Bank accounts and beneficiaries](../Treasury/Bank-accounts-and-beneficiaries.md)
- **Used by** — No additional direct record links.
- **M10.04-A** — Run the workflow through “Confirm or return”. Confirm the outcome in the uncleared transfers and returned cheques report and inspect the actor, timestamp and source revision.
- **M10.04-B** — Do not allow identical source and destination. A bounced cheque restores the linked open balance exactly once. Verify the affected records and audit trail after this case.
- **M10.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `treasury.bank_transfer.approve`. Expect no disclosed record, no business update and a logged denial.
