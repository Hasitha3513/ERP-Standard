# M37.01 · Delegated access

[Portals overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Access coordinator** — Verify identity. Record the source, business context and supporting details.
- **Relationship owner** — Revoke. Resolve disputed items with a documented decision.
- **Review queue** — Expiring mandates and unused grants. Show status, owner, affected source and unresolved differences.

## Workflow

1. Verify identity.
2. Verify party or employee relationship.
3. Limit actions and expiry.
4. Review access.
5. Revoke.

**Business rule** — Require exactly one represented party or employment per mandate. Never infer access from an email domain.

## V2 activity · UC-M37.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Access coordinator"]) --> S0["Verify identity"]
    S0 --> S1["Verify party or employee relationship"]
    S1 --> S2["Limit actions and expiry"]
    S2 --> S3["Review access"]
    S3 --> S4["Revoke"]
    S4 --> R(["Review outcome M37.01-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `portals.portal_mandate`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Access coordinator, Relationship owner | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Access coordinator | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Relationship owner | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Portals service | Apply the authorized outcome once |
| `.reverse` | Relationship owner | Request a linked correction where permitted |
| `.export` | Separately authorized Relationship owner | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Only verified relationship administrators can issue mandates. External users may end their own access.

## Database tables and fields

Proposed logical record definitions for future design review.

### `portal_mandate`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, mandate_no)`.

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
| `mandate_no` | text | Required | Mandate no |
| `membership_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `party_id` | uuid | Optional | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `employment_id` | uuid | Optional | FK → [employment](../HR/Contracts-and-appointments.md) |
| `expires_at` | timestamptz | Required | Expires at |

### `portal_scope`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, portal_mandate_id, line_no)`.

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
| `portal_mandate_id` | uuid | Required | FK → `portal_mandate` |
| `line_no` | integer | Required | Stable sequence within parent |
| `resource` | text | Required | Resource |
| `action` | text | Required | Action |
| `source_ref` | text | Required | Scoped source document or external reference |
| `valid_until` | timestamptz | Required | Valid until |

## Dependencies and acceptance checks

- **References** — [employment](../HR/Contracts-and-appointments.md), [membership](../Identity/Memberships.md), [party](../Master-Data/Parties-and-addresses.md)
- **M37.01-A** — A new company representative receives no invoices until an explicit mandate is active.
- **M37.01-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M37.01-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.

## Related workflows

[Portals · Customer self-service](../Portals/Customer-self-service.md) · [Portals · Employee self-service](../Portals/Employee-self-service.md) · [Portals · Supplier collaboration](../Portals/Supplier-collaboration.md)
