<!-- LK ERP submodule design -->
# M31.04 · Audit and findings

[Compliance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Auditor** — Plan sample and maintain the supporting records in `audit_finding`.
- **Review** — Audit lead handles exceptions and controlled decisions within the assigned scope.
- **Report** — Findings by severity and due date. Filter by permitted organization, status and date. Drill through to `audit` and its source evidence.

## Workflow

1. Plan sample.
2. Test control.
3. Document finding.
4. Assign remediation.
5. Independently retest.

**Business rule** — Control owner cannot close own material finding. Preserve evidence and failed retests.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M31.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Auditor"]) --> S0["Plan sample"]
    S0 --> S1["Test control"]
    S1 --> S2["Document finding"]
    S2 --> S3["Assign remediation"]
    S3 --> S4["Independently retest"]
    S4 --> R(["Review outcome M31.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `compliance.audit`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Auditor, Audit lead | Only assigned records and permitted fields |
| `.create`, `.update` | Auditor | New or returned drafts only. System events remain append-only |
| `.submit` | Auditor | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Audit lead | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Compliance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Audit lead | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Audit lead | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `audit`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, audit_no)`.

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
| `audit_no` | text | Required | Audit no |
| `scope_text` | text | Required | Scope text |
| `lead_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `starts` | date | Required | Starts |
| `ends` | date | Required | Ends |

### `audit_finding`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, audit_id, line_no)`.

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
| `audit_id` | uuid | Required | FK → `audit` |
| `line_no` | integer | Required | Stable sequence within parent |
| `control_id` | uuid | Optional | FK → [control](../Compliance/Risk-and-controls.md) |
| `severity` | text | Required | Severity |
| `evidence_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `due` | date | Required | Due |
| `closure_reason` | text | Optional | Closure reason |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Identity · Memberships](../Identity/Memberships.md), [Compliance · Risk and controls](../Compliance/Risk-and-controls.md)
- **Used by** — No additional direct record links.
- **M31.04-A** — Run the workflow through “Independently retest”. Confirm the outcome in the findings by severity and due date report and inspect the actor, timestamp and source revision.
- **M31.04-B** — Control owner cannot close own material finding. Preserve evidence and failed retests. Verify the affected records and audit trail after this case.
- **M31.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `compliance.audit.approve`. Expect no disclosed record, no business update and a logged denial.
