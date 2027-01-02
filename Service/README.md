# M29 · Support and field service

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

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

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Service))
    M29.01 Contracts and warranty
    M29.02 Tickets and SLAs
    M29.03 Field visits and dispatch
    M29.04 Parts and service billing
    M29.05 Complaints and knowledge articles
```

### Related end-to-end journeys

- [20 · Case to resolution](../V2/20-Case-to-resolution.md)
- [40 · Design to retire](../V2/40-Design-to-retire.md)
- [95 · Service to deliver](../V2/95-Service-to-deliver.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M29.01 · Contracts and warranty](Contracts-and-warranty.md) | Service coordinator → Service manager | Register installed unit | Remind renewal |
| [UC-M29.02 · Tickets and SLAs](Tickets-and-SLAs.md) | Service agent → Service lead | Log issue | Resolve or reopen |
| [UC-M29.03 · Field visits and dispatch](Field-visits-and-dispatch.md) | Dispatcher → Service lead | Check technician availability | Obtain sign-off |
| [UC-M29.04 · Parts and service billing](Parts-and-service-billing.md) | Service technician → Service manager | Record labour and parts | Invoice uncovered work |
| [UC-M29.05 · Complaints and knowledge articles](Complaints-and-knowledge-articles.md) | Service agent → Service manager | Acknowledge complaint | Publish sanitized learning |
