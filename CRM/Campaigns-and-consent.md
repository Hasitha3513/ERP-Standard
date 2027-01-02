<!-- LK ERP submodule design -->
# M17.01 · Campaigns and consent

[CRM overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Marketing officer** — Select segment and maintain the supporting records in `campaign_member`.
- **Review** — Marketing manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Response rate and cost per lead. Filter by permitted organization, status and date. Drill through to `campaign` and its source evidence.

## Workflow

1. Select segment.
2. Check purpose and consent.
3. Release campaign.
4. Record responses.

**Business rule** — A withdrawn preference between selection and delivery must suppress dispatch. Deduplicate contacts per campaign.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M17.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Marketing officer"]) --> S0["Select segment"]
    S0 --> S1["Check purpose and consent"]
    S1 --> S2["Release campaign"]
    S2 --> S3["Record responses"]
    S3 --> R(["Review outcome M17.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `crm.campaign`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Marketing officer, Marketing manager | Only assigned records and permitted fields |
| `.create`, `.update` | Marketing officer | New or returned drafts only. System events remain append-only |
| `.submit` | Marketing officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Marketing manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped CRM service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Marketing manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Marketing manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `campaign`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, campaign_code)`.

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
| `campaign_code` | text | Required | Campaign code |
| `channel` | text | Required | Channel |
| `purpose` | text | Required | Purpose |
| `starts` | date | Required | Starts |
| `ends` | date | Required | Ends |
| `budget` | decimal(20,4) | Required | Budget |

### `campaign_member`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, campaign_id, line_no)`.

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
| `campaign_id` | uuid | Required | FK → `campaign` |
| `line_no` | integer | Required | Stable sequence within parent |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `preference_id` | uuid | Optional | FK → [preference](../Notifications/Delivery-preferences.md) |
| `eligibility` | text | Required | Eligibility |
| `checked_at` | timestamptz | Required | Checked at |
| `response` | text | Optional | Response |

## Dependencies and acceptance checks

- **References** — [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Notifications · Delivery preferences](../Notifications/Delivery-preferences.md)
- **Used by** — [CRM · Leads and conversion](../CRM/Leads-and-conversion.md)
- **M17.01-A** — Run the workflow through “Record responses”. Confirm the outcome in the response rate and cost per lead report and inspect the actor, timestamp and source revision.
- **M17.01-B** — A withdrawn preference between selection and delivery must suppress dispatch. Deduplicate contacts per campaign. Verify the affected records and audit trail after this case.
- **M17.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `crm.campaign.approve`. Expect no disclosed record, no business update and a logged denial.
