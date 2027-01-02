<!-- LK ERP submodule design -->
# M05.01 · Attachments and versions

[Documents overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Records clerk** — Upload to quarantine and maintain the supporting records in `file_revision`.
- **Review** — Records officer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Quarantined files and version history. Filter by permitted organization, status and date. Drill through to `document` and its source evidence.

## Workflow

1. Upload to quarantine.
2. Verify type and scan.
3. Link clean revision.
4. Authorize retrieval.

**Business rule** — Block downloads until clean. Recheck access to the parent even for a previously issued link.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M05.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Records clerk"]) --> S0["Upload to quarantine"]
    S0 --> S1["Verify type and scan"]
    S1 --> S2["Link clean revision"]
    S2 --> S3["Authorize retrieval"]
    S3 --> R(["Review outcome M05.01-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `documents.document`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Records clerk, Records officer | Only assigned records and permitted fields |
| `.create`, `.update` | Records clerk | New or returned drafts only. System events remain append-only |
| `.submit` | Records clerk | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Records officer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Documents service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Records officer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Records officer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `file_revision.object_key`.

## Database tables and fields


### `document`

Primary key `(tenant_id, id)`. Unique `(tenant_id, document_no)`.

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
| `document_no` | text | Required | Document no |
| `company_id` | uuid | Optional | FK → [company](../Master-Data/Companies-and-branches.md) |
| `resource` | text | Required | Resource |
| `source_ref` | text | Required | Source ref |
| `classification` | text | Required | Classification |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `file_revision`

Primary key `(tenant_id, id)`. Unique `(tenant_id, document_id, line_no)`. Also enforce uniqueness on `tenant_id, document_id, revision`.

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
| `document_id` | uuid | Required | FK → `document` |
| `line_no` | integer | Required | Stable sequence within parent |
| `revision` | integer | Required | Revision |
| `object_key` | text | Required | Object key · Restricted |
| `checksum` | text | Required | Checksum |
| `media_type` | text | Required | Media type |
| `size_bytes` | integer | Required | Size bytes |
| `scan_result` | text | Required | Scan result |

## Dependencies and acceptance checks

- **References** — [Master-Data · Companies and branches](../Master-Data/Companies-and-branches.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — [Payroll · APIT](../Payroll/APIT.md), [Assets · Custody and verification](../Assets/Custody-and-verification.md), [Compliance · Audit and findings](../Compliance/Audit-and-findings.md), [Budgeting · Budget scenarios](../Budgeting/Budget-scenarios.md), [HR · Recruitment](../HR/Recruitment.md), [Treasury · Cashbooks and petty cash](../Treasury/Cashbooks-and-petty-cash.md), [Projects · Milestones retention and handover](../Projects/Milestones-retention-and-handover.md), [HR · Learning and certifications](../HR/Learning-and-certifications.md), [Trade · Customs and duties](../Trade/Customs-and-duties.md), [Transport · Proof of delivery](../Transport/Proof-of-delivery.md), [Transport · Driver qualifications](../Transport/Driver-qualifications.md), [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Expenses · Receipts and mileage claims](../Expenses/Receipts-and-mileage-claims.md), [Service · Field visits and dispatch](../Service/Field-visits-and-dispatch.md), [Payroll · Final pay and gratuity](../Payroll/Final-pay-and-gratuity.md), [Accounts · Period close and statements](../Accounts/Period-close-and-statements.md), [Transport · Accidents and claims](../Transport/Accidents-and-claims.md), [Integrations · CSV imports and mapping](../Integrations/CSV-imports-and-mapping.md), [Compliance · Incidents and safety](../Compliance/Incidents-and-safety.md), [Tax · Income tax workpapers](../Tax/Income-tax-workpapers.md), [Quality · Inspections](../Quality/Inspections.md), [HR · Employment offers](../HR/Employment-offers.md), [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md), [Attendance · Leave requests and absence](../Attendance/Leave-requests-and-absence.md), [Compliance · Policies and obligations](../Compliance/Policies-and-obligations.md), [HR · Onboarding and probation](../HR/Onboarding-and-probation.md), [Payroll · Payslips and disbursement](../Payroll/Payslips-and-disbursement.md), [Compliance · Privacy requests](../Compliance/Privacy-requests.md), [Payroll · Statutory remittances](../Payroll/Statutory-remittances.md), [Documents · Retention and legal holds](../Documents/Retention-and-legal-holds.md), [Sales · Sales agreements](../Sales/Sales-agreements.md), [Service · Parts and service billing](../Service/Parts-and-service-billing.md), [Procurement · Service acceptance](../Procurement/Service-acceptance.md), [Trade · Shipments and tracking](../Trade/Shipments-and-tracking.md), [Documents · Signatures](../Documents/Signatures.md), [HR · Grievances and discipline](../HR/Grievances-and-discipline.md), [Procurement · Supplier qualification](../Procurement/Supplier-qualification.md), [Tax · Returns and payments](../Tax/Returns-and-payments.md), [Procurement · Tenders and bid evaluation](../Procurement/Tenders-and-bid-evaluation.md), [Trade · Letters of credit and insurance](../Trade/Letters-of-credit-and-insurance.md), [Transport · Fuel and operating costs](../Transport/Fuel-and-operating-costs.md), [Projects · Variations](../Projects/Variations.md), [Transport · Vehicle register](../Transport/Vehicle-register.md)
- **M05.01-A** — Run the workflow through “Authorize retrieval”. Confirm the outcome in the quarantined files and version history report and inspect the actor, timestamp and source revision.
- **M05.01-B** — Block downloads until clean. Recheck access to the parent even for a previously issued link. Verify the affected records and audit trail after this case.
- **M05.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `documents.document.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Accounts · Impairment and write-offs](../Accounts/Impairment-and-write-offs.md) · [Billing · Provider disputes and adjustments](../Billing/Provider-disputes-and-adjustments.md) · [Documents · Inbound capture and classification](../Documents/Inbound-capture-and-classification.md) · [E-Commerce · Chargebacks and disputes](../E-Commerce/Chargebacks-and-disputes.md) · [Maintenance · Shutdown planning](../Maintenance/Shutdown-planning.md) · [Payroll · Annual reconciliation and employee statements](../Payroll/Annual-reconciliation-and-employee-statements.md) · [Portals · Customer self-service](../Portals/Customer-self-service.md) · [Portals · Employee self-service](../Portals/Employee-self-service.md) · [Portals · Supplier collaboration](../Portals/Supplier-collaboration.md) · [Product-Lifecycle · Design revisions](../Product-Lifecycle/Design-revisions.md) · [Product-Lifecycle · Launch and retirement](../Product-Lifecycle/Launch-and-retirement.md) · [Quality · Instrument calibration](../Quality/Instrument-calibration.md) · [Rentals · Checkout and extensions](../Rentals/Checkout-and-extensions.md) · [Rentals · Return inspection and settlement](../Rentals/Return-inspection-and-settlement.md) · [Sales · Direct shipment](../Sales/Direct-shipment.md) · [Strategy · Benefits review](../Strategy/Benefits-review.md) · [Tax · Tax exceptions and amendments](../Tax/Tax-exceptions-and-amendments.md) · [Trade · Document discrepancies](../Trade/Document-discrepancies.md) · [Treasury · Bank guarantees](../Treasury/Bank-guarantees.md) · [Workflow · Exception handling and substitutes](../Workflow/Exception-handling-and-substitutes.md)
