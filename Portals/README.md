# M37 · Customer, supplier and employee self-service

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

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

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Portals))
    M37.01 Delegated access
    M37.02 Customer self-service
    M37.03 Supplier collaboration
    M37.04 Employee self-service
```

### Related end-to-end journeys

- [20 · Case to resolution](../V2/20-Case-to-resolution.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M37.01 · Delegated access](Delegated-access.md) | Access coordinator → Relationship owner | Verify identity | Revoke |
| [UC-M37.02 · Customer self-service](Customer-self-service.md) | Customer contact → Account owner | Open own order | Review response |
| [UC-M37.03 · Supplier collaboration](Supplier-collaboration.md) | Supplier representative → Buyer | Review own purchase order | Await buyer decision |
| [UC-M37.04 · Employee self-service](Employee-self-service.md) | Employee → HR reviewer | Verify own employment | Notify employee |
