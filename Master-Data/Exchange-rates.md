<!-- LK ERP submodule design -->
# M03.08 · Exchange rates

[Master-Data overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Treasury analyst** — Verify source and maintain the supporting records in `fx_quote`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — FX movements and missing rates. Filter by permitted organization, status and date. Drill through to `fx_series` and its source evidence.

## Workflow

1. Verify source.
2. Load dated quotes.
3. Check outliers.
4. Publish rate.

**Business rule** — Rate must be positive. Require explicit approval for a missing-day fallback and preserve selected quote on posting.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M03.08

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Treasury analyst"]) --> S0["Verify source"]
    S0 --> S1["Load dated quotes"]
    S1 --> S2["Check outliers"]
    S2 --> S3["Publish rate"]
    S3 --> R(["Review outcome M03.08-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `master_data.fx_series`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Treasury analyst, Controller | Only assigned records and permitted fields |
| `.create`, `.update` | Treasury analyst | New or returned drafts only. System events remain append-only |
| `.submit` | Treasury analyst | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Master-Data service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `fx_series`

Primary key `(tenant_id, id)`. Unique `(tenant_id, pair_code)`.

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
| `pair_code` | text | Required | Pair code |
| `from_currency` | text | Required | From currency |
| `to_currency` | text | Required | To currency |
| `source` | text | Required | Source |

### `fx_quote`

Primary key `(tenant_id, id)`. Unique `(tenant_id, fx_series_id, line_no)`.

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
| `fx_series_id` | uuid | Required | FK → `fx_series` |
| `line_no` | integer | Required | Stable sequence within parent |
| `effective_at` | timestamptz | Required | Effective at |
| `rate` | decimal(20,10) | Required | Rate |
| `rate_type` | text | Required | Rate type |
| `evidence_ref` | text | Required | Evidence ref |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — [Accounts · Currency revaluation](../Accounts/Currency-revaluation.md)
- **M03.08-A** — Run the workflow through “Publish rate”. Confirm the outcome in the fx movements and missing rates report and inspect the actor, timestamp and source revision.
- **M03.08-B** — Rate must be positive. Require explicit approval for a missing-day fallback and preserve selected quote on posting. Verify the affected records and audit trail after this case.
- **M03.08-C** — Repeat a read outside the assigned scope and attempt an unauthorized `master_data.fx_series.approve`. Expect no disclosed record, no business update and a logged denial.
