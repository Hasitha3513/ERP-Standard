# M20.06 · Chargebacks and disputes

[E-Commerce overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Payment analyst** — Receive provider case. Record the source, business context and supporting details.
- **Finance reviewer** — Settle outcome. Resolve disputed items with a documented decision.
- **Review queue** — Dispute deadlines and settlement impact. Show status, owner, affected source and unresolved differences.

## Workflow

1. Receive provider case.
2. Verify previous refunds.
3. Gather delivery evidence.
4. Submit response.
5. Settle outcome.

**Business rule** — Do not refund a disputed amount twice. Track processor fees separately.

## V2 activity · UC-M20.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Payment analyst"]) --> S0["Receive provider case"]
    S0 --> S1["Verify previous refunds"]
    S1 --> S2["Gather delivery evidence"]
    S2 --> S3["Submit response"]
    S3 --> S4["Settle outcome"]
    S4 --> R(["Review outcome M20.06-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `e_commerce.chargeback`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Payment analyst, Finance reviewer | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Payment analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Finance reviewer | Independent of preparer. Record reason and revision |
| `.execute` | Scoped E-Commerce service | Apply the authorized outcome once |
| `.reverse` | Finance reviewer | Request a linked correction where permitted |
| `.export` | Separately authorized Finance reviewer | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `chargeback`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, case_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `case_no` | text | Required | Case no |
| `gateway_payment_id` | uuid | Required | FK → [gateway_payment](../E-Commerce/Gateway-payments-and-refunds.md) |
| `received_on` | date | Required | Received on |
| `respond_by` | date | Required | Respond by |
| `disputed` | decimal(20,4) | Required | Disputed |

### `chargeback_step`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, chargeback_id, line_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `chargeback_id` | uuid | Required | FK → `chargeback` |
| `line_no` | integer | Required | Stable sequence within parent |
| `outcome` | text | Required | Outcome |
| `event_ref` | text | Required | Event ref |
| `occurred_at` | timestamptz | Required | Occurred at |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `fee` | decimal(20,4) | Required | Fee |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [gateway_payment](../E-Commerce/Gateway-payments-and-refunds.md)
- **M20.06-A** — A 5,000 dispute overlaps a prior 2,000 refund. Flag the overlap before any new credit.
- **M20.06-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M20.06-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
