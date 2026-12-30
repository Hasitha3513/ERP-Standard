# M29 · Support and field service

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Service desk / field engineer

**Practical example** — [Warranty split](Field-Guide.md)

## Functional scope

Ticket intake, entitlements, SLAs, dispatch, warranty, parts, customer sign-off and renewals.

## Main workflow

Log → triage → assign → resolve → confirm → charge or apply warranty → close.

## Data and interfaces

- Key business fields include case, customer, installed serial, priority, response target, visit.
- Coordinate with [Sales](../Sales/README.md), [Inventory](../Inventory/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include First response, SLA breaches, repeat repairs.

## Acceptance scenario M29-01

A covered repair issues parts but excludes covered lines from customer billing.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M29.01 | [Contracts and warranty](Contracts-and-warranty.md) | `service_contract`, `covered_unit` | Service coordinator → Service manager |
| M29.02 | [Tickets and SLAs](Tickets-and-SLAs.md) | `ticket`, `ticket_event` | Service agent → Service lead |
| M29.03 | [Field visits and dispatch](Field-visits-and-dispatch.md) | `field_visit`, `visit_task` | Dispatcher → Service lead |
| M29.04 | [Parts and service billing](Parts-and-service-billing.md) | `service_job`, `service_charge` | Service technician → Service manager |
| M29.05 | [Complaints and knowledge articles](Complaints-and-knowledge-articles.md) | `complaint`, `resolution_note` | Service agent → Service manager |
