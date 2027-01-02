<!-- LK ERP submodule design -->
# M08.07 · Intercompany and consolidation

[Accounts overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Group accountant** — Authorize company scope and maintain the supporting records in `consolidation_entry`.
- **Review** — Group controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Group statements and elimination differences. Filter by permitted organization, status and date. Drill through to `consolidation` and its source evidence.

## Workflow

1. Authorize company scope.
2. Map local balances.
3. Translate.
4. Match reciprocal balances.
5. Eliminate.
6. Consolidate.

**Business rule** — Require explicit membership in every participating company. Flag unmatched reciprocal entries before group release.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M08.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Group accountant"]) --> S0["Authorize company scope"]
    S0 --> S1["Map local balances"]
    S1 --> S2["Translate"]
    S2 --> S3["Match reciprocal balances"]
    S3 --> S4["Eliminate"]
    S4 --> S5["Consolidate"]
    S5 --> R(["Review outcome M08.07-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `accounts.consolidation`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Group accountant, Group controller | Only assigned records and permitted fields |
| `.create`, `.update` | Group accountant | New or returned drafts only. System events remain append-only |
| `.submit` | Group accountant | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Group controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Accounts service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Group controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Group controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

Permit only authorized group members. Recheck every participating company before viewing, exporting or posting eliminations.

## Database tables and fields


### `consolidation`

Primary key `(tenant_id, id)`. Unique `(tenant_id, group_run_no)`.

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
| `group_run_no` | text | Required | Group run no |
| `reporting_currency` | text | Required | Reporting currency |
| `period_end` | date | Required | Period end |
| `framework` | text | Required | Framework |

### `consolidation_entry`

Primary key `(tenant_id, id)`. Unique `(tenant_id, consolidation_id, line_no)`.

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
| `consolidation_id` | uuid | Required | FK → `consolidation` |
| `line_no` | integer | Required | Stable sequence within parent |
| `company_ref` | text | Required | Company ref |
| `partner_company_ref` | text | Optional | Partner company ref |
| `source_ref` | text | Required | Source ref |
| `group_account` | text | Required | Group account |
| `translated` | decimal(20,4) | Required | Translated |
| `elimination` | decimal(20,4) | Required | Elimination |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — No additional direct record links.
- **M08.07-A** — Run the workflow through “Consolidate”. Confirm the outcome in the group statements and elimination differences report and inspect the actor, timestamp and source revision.
- **M08.07-B** — Require explicit membership in every participating company. Flag unmatched reciprocal entries before group release. Verify the affected records and audit trail after this case.
- **M08.07-C** — Repeat a read outside the assigned scope and attempt an unauthorized `accounts.consolidation.approve`. Expect no disclosed record, no business update and a logged denial.
