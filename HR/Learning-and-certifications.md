<!-- LK ERP submodule design -->
# M14.10 · Learning and certifications

[HR overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Training officer** — Identify skill gap and maintain the supporting records in `enrolment`.
- **Review** — Department head handles exceptions and controlled decisions within the assigned scope.
- **Report** — Training gaps and renewals. Filter by permitted organization, status and date. Drill through to `course` and its source evidence.

## Workflow

1. Identify skill gap.
2. Enrol staff.
3. Verify completion.
4. Issue record.
5. Schedule renewal.

**Business rule** — Attendance alone cannot qualify a failed assessment. Expired competency cannot satisfy an active requirement.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M14.10

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Training officer"]) --> S0["Identify skill gap"]
    S0 --> S1["Enrol staff"]
    S1 --> S2["Verify completion"]
    S2 --> S3["Issue record"]
    S3 --> S4["Schedule renewal"]
    S4 --> R(["Review outcome M14.10-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `hr.course`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Training officer, Department head | Only assigned records and permitted fields |
| `.create`, `.update` | Training officer | New or returned drafts only. System events remain append-only |
| `.submit` | Training officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Department head | Independent review where required. Record reasons for returns |
| `.execute` | Scoped HR service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Department head | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Department head | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `course`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, course_code)`.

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
| `course_code` | text | Required | Course code |
| `name` | text | Required | Name |
| `provider` | text | Required | Provider |
| `validity_months` | integer | Optional | Validity months |
| `mandatory` | boolean | Required | Mandatory |

### `enrolment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, course_id, line_no)`.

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
| `course_id` | uuid | Required | FK → `course` |
| `line_no` | integer | Required | Stable sequence within parent |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `enrolled_on` | date | Required | Enrolled on |
| `completed_on` | date | Optional | Completed on |
| `result` | text | Optional | Result |
| `certificate_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `expires` | date | Optional | Expires |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [HR · Contracts and appointments](../HR/Contracts-and-appointments.md)
- **Used by** — No additional direct record links.
- **M14.10-A** — Run the workflow through “Schedule renewal”. Confirm the outcome in the training gaps and renewals report and inspect the actor, timestamp and source revision.
- **M14.10-B** — Attendance alone cannot qualify a failed assessment. Expired competency cannot satisfy an active requirement. Verify the affected records and audit trail after this case.
- **M14.10-C** — Repeat a read outside the assigned scope and attempt an unauthorized `hr.course.approve`. Expect no disclosed record, no business update and a logged denial.
