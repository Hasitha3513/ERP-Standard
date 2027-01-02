# M33.07 · Interface version changes

[Integrations overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Integration analyst** — Inventory consumers. Record the source, business context and supporting details.
- **Integration owner** — Retire prior format. Resolve disputed items with a documented decision.
- **Review queue** — Consumer readiness and incompatible messages. Show status, owner, affected source and unresolved differences.

## Workflow

1. Inventory consumers.
2. Compare contract revisions.
3. Review sample messages.
4. Coordinate rollout.
5. Retire prior format.

**Business rule** — Do not silently reinterpret a field. Preserve the previous version until affected consumers have a reviewed transition.

## V2 activity · UC-M33.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Integration analyst"]) --> S0["Inventory consumers"]
    S0 --> S1["Compare contract revisions"]
    S1 --> S2["Review sample messages"]
    S2 --> S3["Coordinate rollout"]
    S3 --> S4["Retire prior format"]
    S4 --> R(["Review outcome M33.07-A"])
```

## Permissions

Scope — Selected tenant, narrowed to the organizational scope of the source record. Permission prefix — `integrations.interface_release`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Integration analyst, Integration owner | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Integration analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Integration owner | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Integrations service | Apply the authorized outcome once |
| `.reverse` | Integration owner | Request a linked correction where permitted |
| `.export` | Separately authorized Integration owner | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `interface_release`

Primary key `(tenant_id, id)`. Unique `(tenant_id, release_no)`.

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
| `release_no` | text | Required | Release no |
| `api_client_id` | uuid | Required | FK → [api_client](../Integrations/API-clients-and-scopes.md) |
| `schema_version` | integer | Required | Schema version |
| `retirement_date` | date | Required | Retirement date |

### `compatibility_test`

Primary key `(tenant_id, id)`. Unique `(tenant_id, interface_release_id, line_no)`.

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
| `interface_release_id` | uuid | Required | FK → `interface_release` |
| `line_no` | integer | Required | Stable sequence within parent |
| `consumer_ref` | text | Required | Consumer ref |
| `example_ref` | text | Required | Example ref |
| `outcome` | text | Required | Outcome |
| `reviewed_at` | timestamptz | Required | Reviewed at |

## Dependencies and acceptance checks

- **References** — [api_client](../Integrations/API-clients-and-scopes.md)
- **M33.07-A** — A quantity previously in pieces changes to cartons. Require explicit unit mapping and a new consumer test.
- **M33.07-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M33.07-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
