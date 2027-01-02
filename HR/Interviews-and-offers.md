<!-- LK ERP submodule design -->
# M14.03 · Interviews and offers

[HR overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Recruiter** — Schedule panel and maintain the supporting records in `assessment`.
- **Review** — Hiring manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Candidate scorecard and pending interviews. Filter by permitted organization, status and date. Drill through to `interview` and its source evidence.

## Workflow

1. Schedule panel.
2. Collect independent scores.
3. Resolve conflicts.
4. Recommend offer.

**Business rule** — Hide other panel scores until submission. Reject out-of-range scores and require evidence for an override.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M14.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Recruiter"]) --> S0["Schedule panel"]
    S0 --> S1["Collect independent scores"]
    S1 --> S2["Resolve conflicts"]
    S2 --> S3["Recommend offer"]
    S3 --> R(["Review outcome M14.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `hr.interview`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Recruiter, Hiring manager | Only assigned records and permitted fields |
| `.create`, `.update` | Recruiter | New or returned drafts only. System events remain append-only |
| `.submit` | Recruiter | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Hiring manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped HR service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Hiring manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Hiring manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `interview.meeting_ref`, `assessment.feedback`.

## Database tables and fields


### `interview`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, interview_no)`.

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
| `interview_no` | text | Required | Interview no |
| `application_id` | uuid | Required | FK → [application](../HR/Recruitment.md) |
| `scheduled_at` | timestamptz | Required | Scheduled at |
| `panel_ref` | text | Required | Panel ref |
| `meeting_ref` | text | Required | Meeting ref · Restricted |

### `assessment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, interview_id, line_no)`.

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
| `interview_id` | uuid | Required | FK → `interview` |
| `line_no` | integer | Required | Stable sequence within parent |
| `assessor_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `criterion` | text | Required | Criterion |
| `score` | decimal(20,6) | Required | Score |
| `feedback` | text | Required | Feedback · Restricted |

## Dependencies and acceptance checks

- **References** — [HR · Recruitment](../HR/Recruitment.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — No additional direct record links.
- **M14.03-A** — Run the workflow through “Recommend offer”. Confirm the outcome in the candidate scorecard and pending interviews report and inspect the actor, timestamp and source revision.
- **M14.03-B** — Hide other panel scores until submission. Reject out-of-range scores and require evidence for an override. Verify the affected records and audit trail after this case.
- **M14.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `hr.interview.approve`. Expect no disclosed record, no business update and a logged denial.
