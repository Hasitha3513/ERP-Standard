# M31.07 · Business continuity and recovery exercises

[Compliance overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Continuity coordinator** — Rank critical services. Record the source, business context and supporting details.
- **Risk manager** — Assign improvements. Resolve disputed items with a documented decision.
- **Review queue** — Recovery target gaps and retest dates. Show status, owner, affected source and unresolved differences.

## Workflow

1. Rank critical services.
2. Define fallback and recovery targets.
3. Rehearse outage.
4. Reconcile restored work.
5. Assign improvements.

**Business rule** — Restoration time and missing data are separate tests. Include tenant isolation in recovery evidence.

## V2 activity · UC-M31.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Continuity coordinator"]) --> S0["Rank critical services"]
    S0 --> S1["Define fallback and recovery targets"]
    S1 --> S2["Rehearse outage"]
    S2 --> S3["Reconcile restored work"]
    S3 --> S4["Assign improvements"]
    S4 --> R(["Review outcome M31.07-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `compliance.continuity_plan`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Continuity coordinator, Risk manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Continuity coordinator | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Risk manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Compliance service | Apply the authorized outcome once |
| `.reverse` | Risk manager | Request a linked correction where permitted |
| `.export` | Separately authorized Risk manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `continuity_plan`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, plan_no)`.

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
| `plan_no` | text | Required | Plan no |
| `process` | text | Required | Process |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `recovery_minutes` | integer | Required | Recovery minutes |
| `loss_minutes` | integer | Required | Loss minutes |

### `recovery_test`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, continuity_plan_id, line_no)`.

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
| `continuity_plan_id` | uuid | Required | FK → `continuity_plan` |
| `line_no` | integer | Required | Stable sequence within parent |
| `exercised_at` | timestamptz | Required | Exercised at |
| `elapsed_minutes` | integer | Required | Elapsed minutes |
| `observed_loss_minutes` | integer | Required | Observed loss minutes |
| `outcome` | text | Required | Outcome |
| `corrective_action_ref` | text | Optional | Corrective action ref |

## Dependencies and acceptance checks

- **References** — [membership](../Identity/Memberships.md)
- **M31.07-A** — Restore in 90 minutes against 120 target but lose 20 minutes of data against 15 allowed. Mark the exercise failed.
- **M31.07-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M31.07-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
