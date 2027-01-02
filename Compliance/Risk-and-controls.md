<!-- LK ERP submodule design -->
# M31.01 · Risk and controls

[Compliance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Risk analyst** — Identify risk and maintain the supporting records in `control`.
- **Review** — Risk manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Risk heatmap and missing controls. Filter by permitted organization, status and date. Drill through to `risk` and its source evidence.

## Workflow

1. Identify risk.
2. Score exposure.
3. Assign mitigating controls.
4. Reassess residual risk.

**Business rule** — Use one approved scoring scale. Escalate exposure above tolerance and retain review rationale.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M31.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Risk analyst"]) --> S0["Identify risk"]
    S0 --> S1["Score exposure"]
    S1 --> S2["Assign mitigating controls"]
    S2 --> S3["Reassess residual risk"]
    S3 --> R(["Review outcome M31.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `compliance.risk`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Risk analyst, Risk manager | Only assigned records and permitted fields |
| `.create`, `.update` | Risk analyst | New or returned drafts only. System events remain append-only |
| `.submit` | Risk analyst | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Risk manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Compliance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Risk manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Risk manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `risk`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, risk_no)`.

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
| `risk_no` | text | Required | Risk no |
| `process` | text | Required | Process |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `likelihood` | integer | Required | Likelihood |
| `impact` | integer | Required | Impact |
| `review_due` | date | Required | Review due |

### `control`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, risk_id, line_no)`.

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
| `risk_id` | uuid | Required | FK → `risk` |
| `line_no` | integer | Required | Stable sequence within parent |
| `control_code` | text | Required | Control code |
| `description` | text | Required | Description |
| `frequency` | text | Required | Frequency |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `residual_score` | integer | Required | Residual score |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — [Compliance · Audit and findings](../Compliance/Audit-and-findings.md)
- **M31.01-A** — Run the workflow through “Reassess residual risk”. Confirm the outcome in the risk heatmap and missing controls report and inspect the actor, timestamp and source revision.
- **M31.01-B** — Use one approved scoring scale. Escalate exposure above tolerance and retain review rationale. Verify the affected records and audit trail after this case.
- **M31.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `compliance.risk.approve`. Expect no disclosed record, no business update and a logged denial.
