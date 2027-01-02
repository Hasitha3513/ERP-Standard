<!-- LK ERP submodule design -->
# M03.03 · Parties and addresses

[Master-Data overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Data steward** — Search duplicates and maintain the supporting records in `party_address`, `party_role`.
- **Review** — Finance manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Party duplicates and address gaps. Filter by permitted organization, status and date. Drill through to `party` and its source evidence.

## Workflow

1. Search duplicates.
2. Verify identifiers.
3. Assign customer or supplier roles.
4. Publish addresses.

**Business rule** — A party may buy and sell. Preserve historical delivery and billing addresses when merging duplicates.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M03.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Data steward"]) --> S0["Search duplicates"]
    S0 --> S1["Verify identifiers"]
    S1 --> S2["Assign customer or supplier roles"]
    S2 --> S3["Publish addresses"]
    S3 --> R(["Review outcome M03.03-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `master_data.party`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Data steward, Finance manager | Only assigned records and permitted fields |
| `.create`, `.update` | Data steward | New or returned drafts only. System events remain append-only |
| `.submit` | Data steward | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Finance manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Master-Data service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Finance manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Finance manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `party.registration_no`, `party_address.address`.

## Database tables and fields


### `party`

Primary key `(tenant_id, id)`. Unique `(tenant_id, party_no)`.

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
| `party_no` | text | Required | Party no |
| `legal_name` | text | Required | Legal name |
| `party_type` | text | Required | Party type |
| `registration_no` | text | Optional | Registration no · Restricted |
| `currency` | text | Required | Currency |

### `party_address`

Primary key `(tenant_id, id)`. Unique `(tenant_id, party_id, line_no)`.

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
| `party_id` | uuid | Required | FK → `party` |
| `line_no` | integer | Required | Stable sequence within parent |
| `purpose` | text | Required | Purpose |
| `address` | text | Required | Address · Restricted |
| `district` | text | Required | District |
| `postal_code` | text | Optional | Postal code |
| `valid_from` | date | Required | Valid from |

### `party_role`

Primary key `(tenant_id, id)`. Unique `(tenant_id, party_id, line_no)`.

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
| `party_id` | uuid | Required | FK → `party` |
| `line_no` | integer | Required | Stable sequence within parent |
| `role_type` | text | Required | Role type |
| `effective_from` | date | Required | Effective from |
| `ends` | date | Optional | Ends |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — [Treasury · Bank accounts and beneficiaries](../Treasury/Bank-accounts-and-beneficiaries.md), [CRM · Campaigns and consent](../CRM/Campaigns-and-consent.md), [E-Commerce · Cart and checkout](../E-Commerce/Cart-and-checkout.md), [CRM · Contacts and activities](../CRM/Contacts-and-activities.md), [Sales · Credit control](../Sales/Credit-control.md), [Trade · Customs and duties](../Trade/Customs-and-duties.md), [Transport · Driver qualifications](../Transport/Driver-qualifications.md), [Service · Field visits and dispatch](../Service/Field-visits-and-dispatch.md), [Transport · Accidents and claims](../Transport/Accidents-and-claims.md), [Transport · Carrier freight](../Transport/Carrier-freight.md), [Sales · Fulfilment and delivery](../Sales/Fulfilment-and-delivery.md), [CRM · Leads and conversion](../CRM/Leads-and-conversion.md), [Assets · Leases](../Assets/Leases.md), [Treasury · Loans and financing](../Treasury/Loans-and-financing.md), [Quality · Nonconformance and CAPA](../Quality/Nonconformance-and-CAPA.md), [CRM · Opportunities and pipeline](../CRM/Opportunities-and-pipeline.md), [Accounts · Payables](../Accounts/Payables.md), [POS · Scanning and checkout](../POS/Scanning-and-checkout.md), [Notifications · Delivery preferences](../Notifications/Delivery-preferences.md), [Projects · Estimates and BOQ](../Projects/Estimates-and-BOQ.md), [POS · Promotions and loyalty](../POS/Promotions-and-loyalty.md), [Procurement · Purchase orders](../Procurement/Purchase-orders.md), [Sales · Quotations and discounts](../Sales/Quotations-and-discounts.md), [Quality · Lot recalls](../Quality/Lot-recalls.md), [Accounts · Receivables](../Accounts/Receivables.md), [Transport · Routes and stops](../Transport/Routes-and-stops.md), [Sales · Sales agreements](../Sales/Sales-agreements.md), [Sales · Customer invoicing](../Sales/Customer-invoicing.md), [Sales · Orders and backorders](../Sales/Orders-and-backorders.md), [Service · Contracts and warranty](../Service/Contracts-and-warranty.md), [Trade · Shipments and tracking](../Trade/Shipments-and-tracking.md), [Manufacturing · Subcontracting](../Manufacturing/Subcontracting.md), [Procurement · Supplier bills and matching](../Procurement/Supplier-bills-and-matching.md), [Procurement · Supplier qualification](../Procurement/Supplier-qualification.md), [Procurement · Supplier returns](../Procurement/Supplier-returns.md), [Service · Tickets and SLAs](../Service/Tickets-and-SLAs.md), [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md), [Tax · VAT and invoice validation](../Tax/VAT-and-invoice-validation.md), [Tax · Withholding and certificates](../Tax/Withholding-and-certificates.md)
- **M03.03-A** — Run the workflow through “Publish addresses”. Confirm the outcome in the party duplicates and address gaps report and inspect the actor, timestamp and source revision.
- **M03.03-B** — A party may buy and sell. Preserve historical delivery and billing addresses when merging duplicates. Verify the affected records and audit trail after this case.
- **M03.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `master_data.party.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Contract-Billing · Customer service agreements](../Contract-Billing/Customer-service-agreements.md) · [Inventory · Consignment ownership](../Inventory/Consignment-ownership.md) · [Master-Data · Duplicate resolution and stewardship](../Master-Data/Duplicate-resolution-and-stewardship.md) · [Portals · Delegated access](../Portals/Delegated-access.md) · [Rentals · Reservations and deposits](../Rentals/Reservations-and-deposits.md) · [Sales · Direct shipment](../Sales/Direct-shipment.md) · [Treasury · Bank guarantees](../Treasury/Bank-guarantees.md)
