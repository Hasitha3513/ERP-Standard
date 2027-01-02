<!-- LK ERP submodule design -->
# M17.02 · Leads and conversion

[CRM overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Sales representative** — Capture enquiry and maintain the supporting records in `qualification`, `lead_consent`.
- **Review** — Sales manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Lead conversion and ageing. Filter by permitted organization, status and date. Drill through to `lead` and its source evidence.

## Workflow

1. Capture enquiry.
2. Deduplicate.
3. Qualify need.
4. Convert or disqualify.

**Business rule** — Repeated conversion returns the same party. Preserve lost reason for disqualified leads.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M17.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Sales representative"]) --> S0["Capture enquiry"]
    S0 --> S1["Deduplicate"]
    S1 --> S2["Qualify need"]
    S2 --> D{"Qualification satisfied?"}
    D -->|Yes| Y(["Convert"])
    D -->|No| N(["Record disqualification"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `crm.lead`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Sales representative, Sales manager | Only assigned records and permitted fields |
| `.create`, `.update` | Sales representative | New or returned drafts only. System events remain append-only |
| `.submit` | Sales representative | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Sales manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped CRM service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Sales manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Sales manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `lead.contact_name`, `lead.phone`.

Sales users may convert leads assigned to their team. Marketing exports additionally require a valid purpose and channel preference.

## Database tables and fields


### `lead`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, lead_no)`.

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
| `lead_no` | text | Required | Lead no |
| `source` | text | Required | Source |
| `campaign_id` | uuid | Optional | FK → [campaign](../CRM/Campaigns-and-consent.md) |
| `contact_name` | text | Required | Contact name · Restricted |
| `phone` | text | Optional | Phone · Restricted |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `qualification`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, lead_id, line_no)`.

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
| `lead_id` | uuid | Required | FK → `lead` |
| `line_no` | integer | Required | Stable sequence within parent |
| `checked_at` | timestamptz | Required | Checked at |
| `need` | text | Required | Need |
| `budget` | decimal(20,4) | Optional | Budget |
| `outcome` | text | Required | Outcome |
| `party_id` | uuid | Optional | FK → [party](../Master-Data/Parties-and-addresses.md) |

### `lead_consent`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, lead_id, line_no)`.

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
| `lead_id` | uuid | Required | FK → `lead` |
| `line_no` | integer | Required | Stable sequence within parent |
| `purpose` | text | Required | Purpose |
| `channel` | text | Required | Channel |
| `recorded_at` | timestamptz | Required | Recorded at |
| `allowed` | boolean | Required | Allowed |

## Dependencies and acceptance checks

- **References** — [CRM · Campaigns and consent](../CRM/Campaigns-and-consent.md), [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md)
- **Used by** — No additional direct record links.
- **M17.02-A** — Run the workflow through “Convert or disqualify”. Confirm the outcome in the lead conversion and ageing report and inspect the actor, timestamp and source revision.
- **M17.02-B** — Repeated conversion returns the same party. Preserve lost reason for disqualified leads. Verify the affected records and audit trail after this case.
- **M17.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `crm.lead.approve`. Expect no disclosed record, no business update and a logged denial.
