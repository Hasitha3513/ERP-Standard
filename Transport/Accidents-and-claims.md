<!-- LK ERP submodule design -->
# M24.09 · Accidents and claims

[Transport overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Fleet officer** — Record incident and maintain the supporting records in `insurance_claim`.
- **Review** — Safety manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Incident losses and unresolved claims. Filter by permitted organization, status and date. Drill through to `fleet_incident` and its source evidence.

## Workflow

1. Record incident.
2. Restrict vehicle.
3. Notify responsible parties.
4. Track claim.
5. Confirm repair clearance.

**Business rule** — Closing an insurance claim cannot independently clear an unsafe vehicle for dispatch.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M24.09

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Fleet officer"]) --> S0["Record incident"]
    S0 --> S1["Restrict vehicle"]
    S1 --> S2["Notify responsible parties"]
    S2 --> S3["Track claim"]
    S3 --> S4["Confirm repair clearance"]
    S4 --> R(["Review outcome M24.09-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `transport.fleet_incident`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Fleet officer, Safety manager | Only assigned records and permitted fields |
| `.create`, `.update` | Fleet officer | New or returned drafts only. System events remain append-only |
| `.submit` | Fleet officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Safety manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Transport service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Safety manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Safety manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `fleet_incident.location`, `fleet_incident.summary`.

## Database tables and fields


### `fleet_incident`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, incident_no)`.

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
| `incident_no` | text | Required | Incident no |
| `trip_id` | uuid | Required | FK → [trip](../Transport/Trips-and-load-manifests.md) |
| `occurred_at` | timestamptz | Required | Occurred at |
| `location` | text | Required | Location · Restricted |
| `severity` | text | Required | Severity |
| `summary` | text | Required | Summary · Restricted |

### `insurance_claim`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, fleet_incident_id, line_no)`.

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
| `fleet_incident_id` | uuid | Required | FK → `fleet_incident` |
| `line_no` | integer | Required | Stable sequence within parent |
| `insurer_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `policy_ref` | text | Required | Policy ref |
| `claim_ref` | text | Optional | Claim ref |
| `estimated` | decimal(20,4) | Required | Estimated |
| `recovered` | decimal(20,4) | Required | Recovered |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md)
- **Used by** — No additional direct record links.
- **M24.09-A** — Run the workflow through “Confirm repair clearance”. Confirm the outcome in the incident losses and unresolved claims report and inspect the actor, timestamp and source revision.
- **M24.09-B** — Closing an insurance claim cannot independently clear an unsafe vehicle for dispatch. Verify the affected records and audit trail after this case.
- **M24.09-C** — Repeat a read outside the assigned scope and attempt an unauthorized `transport.fleet_incident.approve`. Expect no disclosed record, no business update and a logged denial.
