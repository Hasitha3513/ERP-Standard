<!-- LK ERP submodule design -->
# M02.02 · Memberships

[Identity overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Tenant administrator** — Invite verified address and maintain the supporting records in `membership_scope`.
- **Review** — Access reviewer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Active memberships and expiry. Filter by permitted organization, status and date. Drill through to `membership` and its source evidence.

## Workflow

1. Invite verified address.
2. Bind principal.
3. Assign scope.
4. Activate.
5. Review or revoke.

**Business rule** — Reject a branch from another company. Removing a member invalidates sessions and queued exports.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M02.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Tenant administrator"]) --> S0["Invite verified address"]
    S0 --> S1["Bind principal"]
    S1 --> S2["Assign scope"]
    S2 --> S3["Activate"]
    S3 --> D{"Membership still required?"}
    D -->|Yes| Y(["Record review"])
    D -->|No| N(["Revoke"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `identity.membership`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Tenant administrator, Access reviewer | Only assigned records and permitted fields |
| `.create`, `.update` | Tenant administrator | New or returned drafts only. System events remain append-only |
| `.submit` | Tenant administrator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Access reviewer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Identity service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Access reviewer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Access reviewer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `membership.subject_ref`, `membership.invited_email`.

## Database tables and fields


### `membership`

Primary key `(tenant_id, id)`. Unique `(tenant_id, member_no)`. One active membership per tenant and bound subject.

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
| `member_no` | text | Required | Member no |
| `subject_ref` | text | Optional | Subject ref · Restricted |
| `invited_email` | text | Required | Invited email · Restricted |
| `valid_from` | date | Required | Valid from |
| `valid_to` | date | Optional | Valid to |

### `membership_scope`

Primary key `(tenant_id, id)`. Unique `(tenant_id, membership_id, line_no)`. Also enforce uniqueness on `tenant_id, membership_id, company_id, branch_id, scope_kind`.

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
| `membership_id` | uuid | Required | FK → `membership` |
| `line_no` | integer | Required | Stable sequence within parent |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `scope_kind` | text | Required | Scope kind |

## Dependencies and acceptance checks

- **References** — [Master-Data · Companies and branches](../Master-Data/Companies-and-branches.md)
- **Used by** — [Integrations · API clients and scopes](../Integrations/API-clients-and-scopes.md), [HR · Performance reviews](../HR/Performance-reviews.md), [Workflow · Approval inbox](../Workflow/Approval-inbox.md), [Assets · Capitalization and asset register](../Assets/Capitalization-and-asset-register.md), [Assets · Custody and verification](../Assets/Custody-and-verification.md), [Compliance · Audit and findings](../Compliance/Audit-and-findings.md), [Treasury · Bank accounts and beneficiaries](../Treasury/Bank-accounts-and-beneficiaries.md), [Warehouse · Bin replenishment](../Warehouse/Bin-replenishment.md), [Budgeting · Budget scenarios](../Budgeting/Budget-scenarios.md), [Treasury · Cashbooks and petty cash](../Treasury/Cashbooks-and-petty-cash.md), [Transport · Cash on delivery](../Transport/Cash-on-delivery.md), [CRM · Contacts and activities](../CRM/Contacts-and-activities.md), [Master-Data · Cost centres](../Master-Data/Cost-centres.md), [Warehouse · Cycle counts](../Warehouse/Cycle-counts.md), [Workflow · Delegation](../Workflow/Delegation.md), [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [HR · Employee profiles](../HR/Employee-profiles.md), [Service · Field visits and dispatch](../Service/Field-visits-and-dispatch.md), [Accounts · Period close and statements](../Accounts/Period-close-and-statements.md), [Warehouse · Handling units and putaway](../Warehouse/Handling-units-and-putaway.md), [Compliance · Incidents and safety](../Compliance/Incidents-and-safety.md), [Quality · Inspections](../Quality/Inspections.md), [HR · Interviews and offers](../HR/Interviews-and-offers.md), [CRM · Leads and conversion](../CRM/Leads-and-conversion.md), [Reporting · Metrics and models](../Reporting/Metrics-and-models.md), [Quality · Nonconformance and CAPA](../Quality/Nonconformance-and-CAPA.md), [Compliance · Policies and obligations](../Compliance/Policies-and-obligations.md), [HR · Onboarding and probation](../HR/Onboarding-and-probation.md), [CRM · Opportunities and pipeline](../CRM/Opportunities-and-pipeline.md), [Warehouse · Picking waves](../Warehouse/Picking-waves.md), [Notifications · Delivery preferences](../Notifications/Delivery-preferences.md), [Manufacturing · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md), [Projects · Estimates and BOQ](../Projects/Estimates-and-BOQ.md), [Procurement · Purchase orders](../Procurement/Purchase-orders.md), [Sales · Quotations and discounts](../Sales/Quotations-and-discounts.md), [Maintenance · Work orders and spares](../Maintenance/Work-orders-and-spares.md), [Reporting · Schedules and exports](../Reporting/Schedules-and-exports.md), [Procurement · Purchase requisitions](../Procurement/Purchase-requisitions.md), [Compliance · Risk and controls](../Compliance/Risk-and-controls.md), [Identity · Role assignments](../Identity/Role-assignments.md), [HR · Offboarding](../HR/Offboarding.md), [Identity · Service accounts](../Identity/Service-accounts.md), [HR · Grievances and discipline](../HR/Grievances-and-discipline.md), [HR · Transfers and promotions](../HR/Transfers-and-promotions.md), [Inventory · Physical counts](../Inventory/Physical-counts.md), [Service · Tickets and SLAs](../Service/Tickets-and-SLAs.md), [POS · Register shifts](../POS/Register-shifts.md), [Identity · Devices and sessions](../Identity/Devices-and-sessions.md)
- **M02.02-A** — Run the workflow through “Review or revoke”. Confirm the outcome in the active memberships and expiry report and inspect the actor, timestamp and source revision.
- **M02.02-B** — Reject a branch from another company. Removing a member invalidates sessions and queued exports. Verify the affected records and audit trail after this case.
- **M02.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `identity.membership.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Accounts · Collections and payment promises](../Accounts/Collections-and-payment-promises.md) · [Assets · Physical inventory and missing assets](../Assets/Physical-inventory-and-missing-assets.md) · [CRM · Territories and quotas](../CRM/Territories-and-quotas.md) · [Compliance · Business continuity and recovery exercises](../Compliance/Business-continuity-and-recovery-exercises.md) · [Identity · Access recertification](../Identity/Access-recertification.md) · [Maintenance · Shutdown planning](../Maintenance/Shutdown-planning.md) · [Platform · Configuration releases and rollback](../Platform/Configuration-releases-and-rollback.md) · [Portals · Customer self-service](../Portals/Customer-self-service.md) · [Portals · Delegated access](../Portals/Delegated-access.md) · [Portals · Employee self-service](../Portals/Employee-self-service.md) · [Product-Lifecycle · Concept and feasibility](../Product-Lifecycle/Concept-and-feasibility.md) · [Product-Lifecycle · Design revisions](../Product-Lifecycle/Design-revisions.md) · [Product-Lifecycle · Engineering change control](../Product-Lifecycle/Engineering-change-control.md) · [Projects · Project risks and dependencies](../Projects/Project-risks-and-dependencies.md) · [Reporting · Data lineage and quality](../Reporting/Data-lineage-and-quality.md) · [Strategy · Benefits review](../Strategy/Benefits-review.md) · [Strategy · Investment proposals](../Strategy/Investment-proposals.md) · [Strategy · Objectives and targets](../Strategy/Objectives-and-targets.md) · [Trade · Document discrepancies](../Trade/Document-discrepancies.md) · [Treasury · Customer receipts and unapplied cash](../Treasury/Customer-receipts-and-unapplied-cash.md) · [Workflow · Exception handling and substitutes](../Workflow/Exception-handling-and-substitutes.md)

## Handoff control

Check active membership and represented party together. Ending either relationship invalidates related sessions, queued exports and prior temporary file links.

See [M37.01 · Delegated access](../Portals/Delegated-access.md).
