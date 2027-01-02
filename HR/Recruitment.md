<!-- LK ERP submodule design -->
# M14.02 · Recruitment

[HR overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Recruiter** — Register candidate and maintain the supporting records in `application`.
- **Review** — Hiring manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Hiring funnel and time to fill. Filter by permitted organization, status and date. Drill through to `candidate` and its source evidence.

## Workflow

1. Register candidate.
2. Match vacancy.
3. Shortlist.
4. Interview.
5. Select or decline.

**Business rule** — Allow only one active application per candidate and vacancy. Restrict unsuccessful profiles after retention expiry.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M14.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Recruiter"]) --> S0["Register candidate"]
    S0 --> S1["Match vacancy"]
    S1 --> S2["Shortlist"]
    S2 --> S3["Interview"]
    S3 --> D{"Selection approved?"}
    D -->|Yes| Y(["Select"])
    D -->|No| N(["Decline"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `hr.candidate`.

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

Restrict the full record to the assigned function. Require explicit field access for `candidate.name`, `candidate.email`, `candidate.phone`.

Panel members see only shortlisted applications assigned to them. They cannot view unrelated candidates or salary offers.

## Database tables and fields


### `candidate`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, candidate_no)`.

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
| `candidate_no` | text | Required | Candidate no |
| `name` | text | Required | Name · Restricted |
| `email` | text | Required | Email · Restricted |
| `phone` | text | Optional | Phone · Restricted |
| `source` | text | Required | Source |
| `retention_until` | date | Required | Retention until |

### `application`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, candidate_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, candidate_id, vacancy_id`.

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
| `candidate_id` | uuid | Required | FK → `candidate` |
| `line_no` | integer | Required | Stable sequence within parent |
| `vacancy_id` | uuid | Required | FK → [vacancy](../HR/Workforce-planning.md) |
| `applied_on` | date | Required | Applied on |
| `resume_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `stage` | text | Required | Stage |
| `outcome` | text | Optional | Outcome |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [HR · Workforce planning](../HR/Workforce-planning.md)
- **Used by** — [HR · Interviews and offers](../HR/Interviews-and-offers.md), [HR · Employment offers](../HR/Employment-offers.md)
- **M14.02-A** — Run the workflow through “Select or decline”. Confirm the outcome in the hiring funnel and time to fill report and inspect the actor, timestamp and source revision.
- **M14.02-B** — Allow only one active application per candidate and vacancy. Restrict unsuccessful profiles after retention expiry. Verify the affected records and audit trail after this case.
- **M14.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `hr.candidate.approve`. Expect no disclosed record, no business update and a logged denial.
