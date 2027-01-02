<!-- LK ERP submodule design -->
# M14.11 · Grievances and discipline

[HR overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Employee relations officer** — Receive confidential report and maintain the supporting records in `case_hearing`, `case_access`.
- **Review** — Independent HR reviewer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Restricted case ageing. Filter by permitted organization, status and date. Drill through to `staff_case` and its source evidence.

## Workflow

1. Receive confidential report.
2. Check conflicts.
3. Investigate.
4. Hear response.
5. Record outcome and appeal.

**Business rule** — Exclude any named respondent from reviewing their own case. Keep narrative out of general HR reports.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M14.11

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Employee relations officer"]) --> S0["Receive confidential report"]
    S0 --> S1["Check conflicts"]
    S1 --> S2["Investigate"]
    S2 --> S3["Hear response"]
    S3 --> S4["Record outcome and appeal"]
    S4 --> R(["Review outcome M14.11-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `hr.staff_case`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Employee relations officer, Independent HR reviewer | Only assigned records and permitted fields |
| `.create`, `.update` | Employee relations officer | New or returned drafts only. System events remain append-only |
| `.submit` | Employee relations officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Independent HR reviewer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped HR service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Independent HR reviewer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Independent HR reviewer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `staff_case.allegation`, `case_hearing.notes`, `case_hearing.outcome`.

Only unconflicted members explicitly listed in case_access may open this case. General HR and manager roles confer no case access.

## Database tables and fields


### `staff_case`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, case_no)`.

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
| `case_no` | text | Required | Case no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `category` | text | Required | Category |
| `opened_on` | date | Required | Opened on |
| `allegation` | text | Required | Allegation · Restricted |
| `case_owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `case_hearing`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, staff_case_id, line_no)`.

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
| `staff_case_id` | uuid | Required | FK → `staff_case` |
| `line_no` | integer | Required | Stable sequence within parent |
| `hearing_at` | timestamptz | Required | Hearing at |
| `notes` | text | Required | Notes · Restricted |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `outcome` | text | Optional | Outcome · Restricted |

### `case_access`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, staff_case_id, line_no)`.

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
| `staff_case_id` | uuid | Required | FK → `staff_case` |
| `line_no` | integer | Required | Stable sequence within parent |
| `membership_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `purpose` | text | Required | Purpose |
| `valid_to` | date | Required | Valid to |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — No additional direct record links.
- **M14.11-A** — Run the workflow through “Record outcome and appeal”. Confirm the outcome in the restricted case ageing report and inspect the actor, timestamp and source revision.
- **M14.11-B** — Exclude any named respondent from reviewing their own case. Keep narrative out of general HR reports. Verify the affected records and audit trail after this case.
- **M14.11-C** — Repeat a read outside the assigned scope and attempt an unauthorized `hr.staff_case.approve`. Expect no disclosed record, no business update and a logged denial.
