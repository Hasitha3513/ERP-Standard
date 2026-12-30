# M37 · Customer, supplier and employee self-service

[ERP index](../README.md) · [Common requirements](../Design/Rules.md) · [Worked example](Field-Guide.md)

**Responsible roles** — Portal administrator / business record owner

## Functional scope

Expiring mandates and unused grants • Customer response time and open disputes • Supplier acknowledgements and pending exceptions • Employee request turnaround and pending verification.

## Main workflow

Delegated access → Customer self-service → Supplier collaboration → Employee self-service.

## Data and interfaces

[Identity](../Identity/README.md) · [HR](../HR/README.md) · [Procurement](../Procurement/README.md) · [Sales](../Sales/README.md)

Preview access from the external person's perspective. Distinguish a submitted request from an accepted change.

## Acceptance scenario M37-01

Two buyers share an email domain but represent different parties. Each sees only authorized orders. Ending one mandate cancels its pending downloads without removing the other. Match active external identities to verified relationships and recent access reviews.

## Submodule specifications

[Data catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M37.01 | [Delegated access](Delegated-access.md) | `portal_mandate`, `portal_scope` | Access coordinator → Relationship owner |
| M37.02 | [Customer self-service](Customer-self-service.md) | `customer_request`, `customer_reply` | Customer contact → Account owner |
| M37.03 | [Supplier collaboration](Supplier-collaboration.md) | `supplier_submission`, `supplier_response` | Supplier representative → Buyer |
| M37.04 | [Employee self-service](Employee-self-service.md) | `staff_request`, `staff_request_step` | Employee → HR reviewer |
