<!-- LK ERP submodule design -->
# M14.04 · Employment offers

[HR overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Recruiter** — Prepare salary package and maintain the supporting records in `offer_response`.
- **Review** — HR manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Offer acceptance and expiry. Filter by permitted organization, status and date. Drill through to `job_offer` and its source evidence.

## Workflow

1. Prepare salary package.
2. Approve grade exception.
3. Issue letter.
4. Capture acceptance.
5. Initiate hire.

**Business rule** — An expired or superseded offer cannot create an employment contract. Recheck open capacity before hire.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M14.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Recruiter"]) --> S0["Prepare salary package"]
    S0 --> S1["Approve grade exception"]
    S1 --> S2["Issue letter"]
    S2 --> S3["Capture acceptance"]
    S3 --> S4["Initiate hire"]
    S4 --> R(["Review outcome M14.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `hr.job_offer`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Recruiter, HR manager | Only assigned records and permitted fields |
| `.create`, `.update` | Recruiter | New or returned drafts only. System events remain append-only |
| `.submit` | Recruiter | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | HR manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped HR service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | HR manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized HR manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `job_offer.salary`.

## Database tables and fields


### `job_offer`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, offer_no)`.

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
| `offer_no` | text | Required | Offer no |
| `application_id` | uuid | Required | FK → [application](../HR/Recruitment.md) |
| `position_id` | uuid | Required | FK → [position](../HR/Workforce-planning.md) |
| `proposed_start` | date | Required | Proposed start |
| `salary` | decimal(20,4) | Required | Salary · Restricted |
| `currency` | text | Required | Currency |
| `expires` | date | Required | Expires |

### `offer_response`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, job_offer_id, line_no)`.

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
| `job_offer_id` | uuid | Required | FK → `job_offer` |
| `line_no` | integer | Required | Stable sequence within parent |
| `revision` | integer | Required | Revision |
| `response` | text | Required | Response |
| `received_at` | timestamptz | Required | Received at |
| `letter_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [HR · Recruitment](../HR/Recruitment.md), [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [HR · Workforce planning](../HR/Workforce-planning.md)
- **Used by** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md)
- **M14.04-A** — Run the workflow through “Initiate hire”. Confirm the outcome in the offer acceptance and expiry report and inspect the actor, timestamp and source revision.
- **M14.04-B** — An expired or superseded offer cannot create an employment contract. Recheck open capacity before hire. Verify the affected records and audit trail after this case.
- **M14.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `hr.job_offer.approve`. Expect no disclosed record, no business update and a logged denial.
